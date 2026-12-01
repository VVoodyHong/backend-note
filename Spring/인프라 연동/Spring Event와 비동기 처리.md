---
category: "Spring/인프라 연동"
tags: ["spring", "spring-event", "applicationeventpublisher", "비동기", "transactionaleventlistener", "spring-modulith"]
updated: 2026-12-01
---

# Spring Event와 비동기 처리

## 핵심 정의
Spring 이벤트는 발행자가 처리할 리스너를 직접 참조하지 않고 일을 알리는 방식이다. `ApplicationEventPublisher`의 `publishEvent()`를 호출하면 등록된 `@EventListener`가 이벤트를 받는다. 기본 구성에서는 발행한 스레드에서 리스너가 동기적으로 실행된다.

`@Async`는 리스너 작업을 실행기에 위임한다. `@TransactionalEventListener`는 커밋 이후처럼 트랜잭션의 특정 단계까지 실행을 미룬다. 이벤트를 받은 스레드와 실제 리스너가 실행되는 시점은 각각의 설정을 확인한다.

## 동작 원리 / 구조

같은 스레드에서 트랜잭션을 시작하고 기본 동기 멀티캐스터로 이벤트를 발행했다. 아래의 비동기 경로는 `@EnableAsync`를 활성화하고 실행기가 별도 워커에 작업을 배정한 경우다.

| 등록한 리스너 | 실행 시점 |
|---|---|
| 일반 `@EventListener` | `publishEvent()` 도중 발행 스레드에서 호출한다. |
| `@Async` 이벤트 리스너 | 발행 도중 실행기에 작업을 제출한다. `publishEvent()`는 워커의 완료를 기다리지 않는다. |
| `AFTER_COMMIT` 리스너 | 발행 때 동기화만 등록한다. 커밋하면 호출하고 롤백하면 생략한다. `@Async`도 붙였다면 커밋 뒤에 실행기로 제출한다. |

```mermaid
sequenceDiagram
    accTitle: 주문이 커밋된 뒤 워커에 제출하는 알림
    accDescr: 주문 42의 이벤트 발행 때 트랜잭션에 리스너를 등록한다. 커밋에 성공하면 알림 작업을 워커에 제출하며 워커에서 전송한다. 롤백하면 작업을 제출하지 않는다.
    participant S as 서비스
    participant T as 트랜잭션
    participant W as 알림 워커
    S->>T: 주문 42 저장·발행
    Note over T: 커밋 후 알림 등록
    alt 커밋 성공
        T-->>W: 작업 제출
        W->>W: 알림 처리
    else 롤백
        Note over T: 알림 작업 미제출
    end
```

그림은 아래 `onOrderPlaced`가 `AFTER_COMMIT`과 `@Async`를 함께 쓰는 경우다. 커밋 뒤 작업을 제출해도 워커가 알림 전송을 마치는 시점은 별개다.

- 멀티캐스터가 타입에 맞는 리스너에 전달하며 @Order로 상대 순서를 제어할 수 있다. 순서를 지정하지 않은 리스너 간 실행 순서를 업무 규칙으로 의존하지 않는다. 여러 발행 스레드나 비동기 리스너의 완료 순서는 발행 순서와 같지 않을 수 있다.
- **동기 vs 비동기**: 기본 멀티캐스터는 동기 실행이다. `@Async`를 리스너 메서드에 붙이면 AOP 프록시가 해당 호출을 executor에 위임한다. `@EnableAsync`가 선행 조건이다. Boot 4.1.1의 자동 구성이 적용되고 사용자 executor 선택이 없는 경우에는 자동 구성한 실행기를 사용한다. 가상 스레드를 활성화하면 `SimpleAsyncTaskExecutor`, 그 밖에는 `ThreadPoolTaskExecutor`가 기본 자동 구성 대상이며 `@Async("이름")`·`AsyncConfigurer` 등으로 선택을 바꿀 수 있다.
- **트랜잭션 결합** — `@TransactionalEventListener`는 트랜잭션 동기화에 리스너를 등록하고 지정한 단계에서 실행한다. 단계는 `BEFORE_COMMIT`, `AFTER_COMMIT`(기본값), `AFTER_ROLLBACK`, `AFTER_COMPLETION`이다. 활성 트랜잭션이 없으면 `fallbackExecution=true`를 지정한 경우에만 실행한다.
- **멀티캐스터의 실행기와 리스너의 실행기** — Framework 7.1의 `SimpleApplicationEventMulticaster`에 실행기를 설정해도 트랜잭션 동기화 리스너의 등록 경로는 발행 스레드에서 실행한다. 실제 리스너 본문을 `@Async`로 위임하는 것은 해당 단계에서 수행하는 별도 동작이다. 두 설정의 예외 처리, 스레드, 트랜잭션 참여를 구분한다.
- `@Async` + `@TransactionalEventListener`가 워커 스레드에서 실행되면 발행 스레드의 트랜잭션 컨텍스트(영속성 컨텍스트, 트랜잭션 동기화 자원)를 공유하지 않는다. 리스너 안에서 지연 로딩(lazy loading) 엔티티에 접근하면 `LazyInitializationException`이 발생할 수 있어 이벤트에는 ID와 필요한 불변 값을 담는다. `@Async`의 실제 실행 위치는 아래 실행기 정책도 확인한다.

```java
@Async("eventExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderPlaced(OrderPlacedEvent event) {
    notificationService.send(event.orderId());
}
```

## 실무 관점
- Spring Event는 같은 애플리케이션 컨텍스트와 부모 컨텍스트 안에서 결합을 줄인다. 같은 트랜잭션 매니저를 공유해야만 사용할 수 있는 기능은 아니며 분산 메시징을 대체하지 않는다. 일반 메모리 이벤트에는 프로세스 장애 후 재전달 보장이 없다.
- 기본 `AFTER_COMMIT`의 `@Async @TransactionalEventListener`로 주문 저장 후 알림 발송을 분리할 수 있다. 주문이 커밋됐어도 리스너가 실행되기 전에 프로세스가 종료되거나, 실행된 뒤 발송에 실패할 수 있다.
- 주문과 발행할 이벤트를 함께 남겨야 한다면 **주문을 커밋하기 전에 같은 트랜잭션에서** [[트랜잭셔널 아웃박스|아웃박스 행]]을 기록한다. 별도 릴레이는 커밋된 기록에서 발행을 재시도한다. 커밋 후 리스너에서 아웃박스 행을 쓰면 주문 커밋과 행 기록 사이에 실패할 수 있다. Spring Modulith에서는 이벤트 발행 등록(event publication registry) 기능으로 미완료 발행을 추적할 수도 있다.
- 여러 비동기 작업이 같은 풀을 공유하면 느린 리스너가 다른 작업의 대기열·스레드까지 점유할 수 있다. 가상 스레드 실행기에는 같은 풀 크기 논리를 그대로 적용하지 말고 DB 연결·동시 요청 수 등 하류 자원을 제한한다. 격리가 필요한 업무 경계에는 이름 있는 executor와 용량·거부 정책(rejection policy)을 명시한다. Spring Framework 단독의 기본 실행기 탐색·fallback은 Boot 자동 구성과 구분한다.
- **CallerRuns의 트랜잭션 경계**: 풀 포화 시 `CallerRunsPolicy`는 제출 스레드에서 작업을 실행한다. 따라서 같은 `@Async` 호출도 워커에서는 호출자의 명령형 트랜잭션을 공유하지 않다가 포화 시에는 호출자의 트랜잭션·ThreadLocal을 볼 수 있다. 이는 트랜잭션이 다른 스레드로 전파된 결과가 아니다. 부하에 따라 지연·트랜잭션 참여가 바뀌면 안 되는 작업에는 호출자 실행 정책을 사용하지 말고 거부·재처리 방법을 명시한다. 정책 자체의 원리는 [[ExecutorService와 스레드 풀]] 참고.
- 발행 도중 호출되는 일반 동기 `@EventListener`의 예외는 기본 멀티캐스터에서 발행자에게 전파되지만 사용자 ErrorHandler가 바꿀 수 있다. `@Async` void 메서드는 `AsyncUncaughtExceptionHandler`로, Future를 직접 받는 `@Async` 호출은 결과의 예외로 실패를 관측한다. 그러나 `publishEvent`는 리스너의 Future를 돌려주거나 비동기 완료를 기다리는 API가 아니므로 이벤트 처리 실패의 관측·재처리는 별도로 설계한다. executor 제출 거부는 호출자에서 발생할 수도 있다.

## 심화 Q&A

### Q. 커밋 뒤에 실행하도록 등록한 리스너는 어떤 경우에 호출을 건너뛰는가?
A. 기본 `AFTER_COMMIT` 리스너는 이벤트를 발행한 트랜잭션이 커밋돼야 호출된다. 같은 이벤트에 `AFTER_ROLLBACK` 리스너를 하나 더 붙이고 그 리스너에만 `fallbackExecution=true`를 설정하면 두 설정의 차이가 보인다. Framework 7.1.0의 동기 발행에서 다음 결과를 얻었다.

| 발행과 종료 | 호출된 리스너 |
|---|---|
| 트랜잭션 없이 발행 | `AFTER_ROLLBACK`만 발행 도중 호출 |
| 트랜잭션 안에서 발행 후 커밋 | `AFTER_COMMIT`만 호출 |
| 트랜잭션 안에서 발행 후 롤백 | `AFTER_ROLLBACK`만 호출 |

첫 행에는 롤백할 트랜잭션 자체가 없다. `fallbackExecution`이 트랜잭션 없이 발행한 이벤트의 처리를 허용한 결과다. 리액티브 트랜잭션에서는 6.1부터 `TransactionalEventPublisher`로 Reactor의 트랜잭션 컨텍스트를 이벤트 source에 담을 수 있다.

JDBC `NESTED`의 세이브포인트 롤백은 바깥 물리 트랜잭션에 등록한 리스너를 제거하지 않는다. Framework 7.0.9·7.1.0에서는 중첩 작업의 DB 변경을 되돌린 뒤에도 바깥 트랜잭션이 커밋하면 `AFTER_COMMIT`이 실행된다. 중첩 작업의 변경과 이벤트가 함께 남아야 한다면 성공한 작업의 결과로 발행하거나 같은 DB 트랜잭션에 아웃박스 행을 기록한다.

### Q. 같은 이벤트를 여러 리스너가 구독할 때, 리스너 하나가 예외를 던지면 다른 리스너 실행에 영향을 주는가?
A. 일반 동기 `@EventListener`를 기본 멀티캐스터로 호출하면 앞선 리스너의 예외가 발행자에게 전파되어 뒤 리스너가 호출되지 않을 수 있다. `@Async`로 분리하더라도 제출 거부·공유 실행기 고갈과 실패 관측은 별도로 다룬다.

Framework 7.0.9의 명령형 트랜잭션에서 동기 리스너가 같은 예외를 던져도 단계에 따라 관찰 지점이 달라진다.

| 리스너 단계 | 원래 트랜잭션은 어떻게 되는가? |
|---|---|
| `BEFORE_COMMIT` | 예외가 커밋 경로로 전파되어 롤백될 수 있다. |
| `AFTER_COMMIT` | 이미 커밋됐다. 리스너 예외는 기록되고 다음 동기화 콜백이 진행된다. |

이 구현의 `AFTER_COMMIT` 리스너는 `TransactionSynchronization`의 `afterCompletion` 콜백에서 실행된다. 주문 저장의 정상 반환과 후속 알림의 성공을 독립적으로 관찰해야 실패한 알림을 다시 처리할 수 있다.

### Q. Spring Event 기반 비동기 처리와 메시지 큐(Kafka/RabbitMQ) 기반 이벤트 처리는 언제 갈라 써야 하는가?
A. 같은 애플리케이션(모놀리스 또는 모듈러 모놀리스) 내부에서 관심사를 분리하고 싶을 뿐이고 프로세스 재시작 시 유실돼도 치명적이지 않은 부가 로직(캐시 무효화, 로그성 알림 등)이라면 Spring Event로 충분하다. 서비스 경계를 넘나들거나, 컨슈머가 다운돼도 메시지가 보존돼야 하거나, 처리량 조절/재처리/순서 보장이 필요한 경우에는 [[Kafka 아키텍처]] 같은 외부 메시지 브로커를 쓰는 것이 맞다. 두 방식을 조합해 "내부는 Spring Event, 서비스 경계는 아웃박스+Kafka"로 계층을 나누는 구성도 흔하다.

### Q. 리스너에서 새로운 트랜잭션을 시작하고 싶다면 어떻게 해야 하는가?
A. 동기 `AFTER_COMMIT`에서 연결이 스레드에 남아 있어도 원래 커밋은 끝났다. `DataSourceTransactionManager`와 H2에서 같은 연결에 추가로 썼을 때 정리 과정에서 `autoCommit`을 true로 복원하면 변경이 남았고, 처음부터 false인 연결에서는 남지 않았다.

저장을 보장하려면 별도 빈의 `REQUIRES_NEW`로 쓰기 경계를 연다. 기존 트랜잭션이 없는 별도 워커라면 별도 서비스의 `REQUIRED`도 새 트랜잭션을 시작한다.

Framework 7.0.9의 리스너 팩토리는 `BEFORE_COMMIT` 외의 단계에 직접 붙인 `@Transactional`에서 `REQUIRES_NEW` 또는 `NOT_SUPPORTED`만 허용한다. `@Async`를 붙여도 이 검사는 적용된다.

### Q. 이벤트 리스너 안에서 원본 트랜잭션의 엔티티를 그대로 참조하면 왜 위험한가?
A. 다른 스레드에서 엔티티/EntityManager를 공유하면 스레드 안전성과 트랜잭션 가시성이 깨진다. 컨텍스트가 이미 닫혔다면 지연 로딩 예외가 날 수 있고, 항상 닫혀 있다는 전제도 틀리다. 필요한 시점의 값을 불변 DTO로 담고 별도 트랜잭션 조회가 필요하면 ID로 다시 읽는다.

### Q. `ApplicationEventPublisher`로 발행한 이벤트가 스프링 컨텍스트 시작 초기에 유실되는 경우가 있는가?
A. 컨텍스트는 refresh 초기에 발행된 일부 이벤트를 earlyApplicationEvents에 보관했다가 리스너 등록 시 전달한다. 따라서 ContextRefreshedEvent 이전이면 모두 유실되는 것은 아니다. 다만 EventListener 메서드 어댑터 등록·조기 빈 생성 등 순서 차이가 있어 초기화 이벤트를 일반 업무 이벤트처럼 의존하지 않는다. Boot runner까지 완료돼야 하는 작업은 ApplicationReadyEvent에 연결한다.

## 관련 개념
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [트랜잭션 전파와 격리](../데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [트랜잭셔널 아웃박스](../../메시지%20큐/이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md) — 업무 커밋 직후 프로세스가 종료돼도 후속 메시지를 복구해야 할 때 읽는다.
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)

## 참고 자료

적용 범위: Spring Framework 7.0.9·7.1.0, Boot 4.1.1. 리액티브 트랜잭션 이벤트는 Framework 6.1 이후 지원.

- [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — phase·fallback·리액티브 컨텍스트.
- [Spring 7.1.0 트랜잭션 이벤트 어댑터 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/event/TransactionalApplicationListenerMethodAdapter.java) — 트랜잭션 동기화 등록 실패 시 fallback 리스너 실행.
- [Spring 7.0.9 이벤트 리스너 팩토리 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/annotation/RestrictedTransactionalEventListenerFactory.java) — 리스너 메서드·타입의 Transactional 검사와 허용 전파 속성.
- [ApplicationEventPublisher 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/ApplicationEventPublisher.java) — void 발행 계약과 실행·완료 경계.
- [SimpleApplicationEventMulticaster API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/SimpleApplicationEventMulticaster.html) — Framework 7.1의 실행기 설정, `supportsAsyncExecution()`과 트랜잭션 동기화 리스너.
- [AbstractApplicationContext 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/7.0.x/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java) — 초기 이벤트 보류와 리스너 등록.
- [Spring Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html) — Async void/Future 예외와 실행기 정책.
- [EnableAsync 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/annotation/EnableAsync.html) — Framework 기본 실행기 탐색과 AsyncConfigurer.
- [Boot Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html) — Boot 자동 구성 조건·실행기 선택·가상 스레드.
- [Spring Modulith events](https://docs.spring.io/spring-modulith/reference/events.html) — 이벤트 발행 기록과 재전송.
- [TransactionPhase 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/transaction/event/TransactionPhase.html) — AFTER_COMMIT의 afterCompletion 실행 단계.
- [Spring 7.0.9 이벤트 동기화 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/event/TransactionalApplicationListenerSynchronization.java) — 명령형 트랜잭션 리스너의 단계별 호출과 등록 경계.
- [DataSourceTransactionManager 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java) — 물리 트랜잭션 커밋과 연결 정리 중 autoCommit 복원.
- [JDBC Connection Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Connection.html#setAutoCommit(boolean)) — autoCommit 변경 시 현재 트랜잭션의 커밋.
- [TransactionSynchronizationUtils 7.0.9](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationUtils.java) — 트랜잭션 동기화 콜백 예외의 전파·기록 경계.
