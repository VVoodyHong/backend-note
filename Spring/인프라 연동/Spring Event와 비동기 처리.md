---
category: "Spring/인프라 연동"
tags: ["spring", "spring-event", "applicationeventpublisher", "async", "transactionaleventlistener", "spring-modulith", "transaction"]
aliases: ["EventListener", "TransactionalEventListener"]
updated: 2026-12-20
---

# Spring Event와 비동기 처리

## 핵심 정의
Spring 이벤트는 발행자가 처리할 리스너를 직접 참조하지 않고 일을 알리는 방식이다. `ApplicationEventPublisher`의 `publishEvent()`를 호출하면 등록된 `@EventListener`가 이벤트를 받는다. 기본 구성에서는 발행한 스레드에서 리스너가 동기적으로 실행된다.

`@Async`는 리스너 작업을 실행기에 위임한다. `@TransactionalEventListener`는 커밋 이후처럼 트랜잭션의 특정 단계까지 실행을 미룬다. 둘을 함께 쓴다면 작업을 **언제 제출하는지** 확인한다. 실행기가 알림을 거절했을 때 [[#제출이 거부된 주문은 DB에 남을까?|주문 42가 DB에 남는지]]가 달라진다.

## 동작 원리 / 구조

주문 42를 저장하는 트랜잭션에서 기본 동기 멀티캐스터로 `OrderPlacedEvent`를 발행했다. 트랜잭션 단계에 맞춰 호출하는 경로는 `@EnableTransactionManagement`로 리스너 팩토리를 등록했다. 비동기 경로는 `@EnableAsync`를 켜고 `eventExecutor` 워커를 쓴다.

| 리스너 | 발행 중에 하는 일 | 알림 본문 |
|---|---|---|
| 일반 `@EventListener` | 발행 스레드에서 실행 | 호출이 반환되기 전 완료 |
| `@Async` 이벤트 리스너 | 실행기에 작업 제출 | 워커가 실행 |
| `AFTER_COMMIT` 리스너 | 동기화 등록 | 커밋 뒤 실행. 롤백 시 생략 |

마지막 두 설정을 함께 쓰면 어떨까? `@Async`와 `@TransactionalEventListener`를 함께 붙인 아래 리스너는 **커밋 뒤에 작업을 제출하고, 워커에서 알림을 보낸다.** `publishEvent()`가 반환됐을 때는 아직 주문의 커밋 여부도 정해지지 않았다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 24
---
sequenceDiagram
    accTitle: 주문이 커밋된 뒤 워커에 제출하는 알림
    accDescr: 주문 42의 이벤트를 발행할 때 트랜잭션 동기화를 등록한다. 커밋에 성공하면 알림 작업을 워커에 제출하고 워커가 전송한다. 롤백하면 작업을 제출하지 않는다.
    participant S as 서비스
    participant T as 트랜잭션
    participant W as 알림 워커
    S->>T: 주문 42 저장·발행
    Note over T: 동기화 등록
    alt 커밋 성공
        T-->>W: 작업 제출
        W->>W: 알림 전송
    else 롤백
        Note over T: 제출 없음
    end
```

아래 메서드는 `notificationService`를 주입받은 리스너 빈에 둔다. `OrderPlacedEvent`는 `orderId()`로 주문 번호를 제공한다. Spring Framework 단독 구성에서는 설정 클래스에 `@EnableTransactionManagement`와 `@EnableAsync`를 붙인다. 트랜잭션 관리자와 `eventExecutor`라는 이름이나 한정자를 가진 `Executor`를 빈으로 등록한다.

```java
@Async("eventExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderPlaced(OrderPlacedEvent event) {
    notificationService.send(event.orderId());
}
```

**주문이 커밋됐는데 실행기에 제출된 작업이 없다면** 리스너 등록부터 확인한다. Framework 7.1.1과 H2에서 `TransactionTemplate`으로 JDBC 트랜잭션을 열고 주문 42의 이벤트를 발행했다. `@EnableAsync`만 켰을 때는 `TransactionalEventListenerFactory` 빈이 없어 커밋해도 제출이 0회였다. `@EnableTransactionManagement`를 추가하자 커밋하면 1회, 롤백하면 0회였다.

### 호출 순서와 작업 제출 시점

멀티캐스터는 이벤트 타입에 맞는 리스너를 호출한다. `@Order`로 호출 순서를 지정할 수 있다. 순서를 지정하지 않은 리스너 사이에 선후 관계를 가정하지 않는다. 여러 스레드가 발행하거나 리스너가 비동기로 처리하면 발행 순서와 완료 순서도 달라질 수 있다.

- **트랜잭션 결합** — `@TransactionalEventListener`는 트랜잭션 동기화에 리스너를 등록하고 지정한 단계에서 실행한다. 단계는 `BEFORE_COMMIT`, `AFTER_COMMIT`(기본값), `AFTER_ROLLBACK`, `AFTER_COMPLETION`이다. 활성 트랜잭션이 없으면 `fallbackExecution=true`를 지정한 경우에만 실행한다. 트랜잭션이 활성 상태여도 [[#Q. 커밋 직전에 다시 발행한 이벤트는 언제 처리될까?|발행 위치에 따라 실행되는 단계가 달라진다]].
- **멀티캐스터의 실행기와 리스너의 실행기** — Framework 7.1의 `SimpleApplicationEventMulticaster`에 실행기를 설정해도 트랜잭션 동기화 리스너의 등록 경로는 발행 스레드에서 실행한다. 실제 리스너 본문을 `@Async`로 위임하는 것은 해당 단계에서 수행하는 별도 동작이다. 두 설정의 예외 처리, 스레드, 트랜잭션 참여를 구분한다.

## 실무 관점

### 주문을 저장한 뒤 프로세스가 종료된다면

Spring 이벤트는 [[ApplicationContext#부모·자식 컨텍스트의 이벤트 전달|같은 컨텍스트와 부모 컨텍스트의 리스너]]에 전달된다. 일반 이벤트를 주고받는 빈이 같은 트랜잭션 매니저를 쓸 필요는 없다. 메모리에만 있는 이벤트는 프로세스가 종료되면 재전달을 보장할 수 없다.

위 예제에서 주문 42가 커밋된 직후 워커를 실행하기 전에 프로세스가 종료되면 **주문은 남고 알림은 빠진다.** 워커를 실행하고도 발송에 실패할 수 있다.

주문과 발행할 이벤트를 함께 남겨야 한다면 **주문을 커밋하기 전에 같은 트랜잭션에서** [[트랜잭셔널 아웃박스|아웃박스 행]]을 기록한다. 커밋 후 리스너에서 쓰면 주문 커밋과 행 기록 사이에 실패할 수 있다. 별도 릴레이는 커밋된 행을 읽어 발행을 재시도한다. Spring Modulith의 이벤트 발행 등록(event publication registry) 기능으로도 미완료 발행을 추적할 수 있다.

### 워커가 주문 번호는 읽었는데 요청 ID가 없다면

Framework 7.1.0에서 주문 42를 `@Async @EventListener`에 전달했다. 발행 스레드의 로그 문맥을 복사하는 `TaskDecorator`를 실행기에 적용한 경우와 생략한 경우를 비교했다.

| 워커가 읽은 값 | 복사 생략 | 복사 적용 |
|---|---|---|
| 이벤트의 `orderId()` | 42 | 42 |
| 로그의 `requestId` | 없음 | 발행자의 요청 ID |

작업 뒤 [[Micrometer와 분산 트레이싱 연동#제출자가 값을 바꾸면 워커에서도 바뀔까?|워커의 이전 문맥을 복원]]했다. 같은 워커가 주문 43을 처리할 때는 42의 요청 ID가 남지 않았다.

별도 워커는 발행 스레드의 영속성 컨텍스트와 트랜잭션 동기화 자원을 공유하지 않는다. 엔티티의 지연 로딩(lazy loading)이 `LazyInitializationException`으로 실패할 수 있다. 이벤트에 ID와 필요한 불변 값을 담고, DB 작업은 워커에서 여는 트랜잭션으로 관리한다.

### 가상 스레드를 켰는데도 사용자 풀에서 실행된다면

먼저 `@Async`에 실행기 이름을 적었는지 확인한다. Framework 단독에서는 별도 기본 설정이 없을 때 타입으로 `TaskExecutor`를 하나 고를 수 있는지, 없으면 `taskExecutor`라는 이름의 `Executor`가 있는지 본다. 어느 쪽도 찾지 못하면 `SimpleAsyncTaskExecutor`를 쓴다.

Boot 4.2.1·Framework 7.1.1에서 `@EnableAsync`와 작업 실행 자동 구성을 켰다. `spring.threads.virtual.enabled=true`로 두고 직접 만든 `ThreadPoolTaskExecutor`를 `taskExecutor`라는 이름으로 등록했다. 사용자 `AsyncConfigurer`는 없다. 다른 빈에서 두 메서드를 호출하고 작업 안에서 `Thread.currentThread().isVirtual()`을 읽었다.

`spring.task.execution.mode`를 생략한 경우와 `force`로 설정한 경우다. 이름을 지정한 메서드에는 `@Async("taskExecutor")`를 붙였다.

| 실행 모드 | `@Async` | 이름 지정 |
|---|---|---|
| 설정 생략 | 사용자 풀 | 사용자 풀 |
| `force` | 가상 스레드 | 사용자 풀 |

기본 설정에서는 사용자 풀 때문에 Boot가 실행기를 추가하지 않았다. `force`에서는 Boot가 `applicationTaskExecutor`도 만들고, 이름을 생략한 작업을 이 실행기에 맡겼다. 이름을 지정한 작업은 두 경우 모두 사용자 풀에서 실행됐다. 사용자 풀을 빼면 이 이름을 찾지 못해 제출 전에 `NoSuchBeanDefinitionException`이 발생했다.

가상 스레드 설정을 끄면 Boot가 자동 구성하는 실행기는 `SimpleAsyncTaskExecutor`에서 `ThreadPoolTaskExecutor`로 바뀌었다. 기본 실행기를 직접 정할 때는 `AsyncConfigurer`를 사용할 수 있다.

### 워커가 모두 바쁘면 어느 스레드가 실행할까?

느린 리스너가 같은 풀을 쓰는 다른 작업까지 지연시킬 수 있다. 격리가 필요한 업무별로 실행기와 용량, 제출 거부 정책(rejection policy)을 정한다. 가상 스레드에서는 DB 연결·동시 요청 수처럼 하위 시스템이 감당할 자원을 제한한다.

`CallerRunsPolicy`가 제출 스레드에서 `@Async` 작업을 실행하면 그 스레드의 트랜잭션과 `ThreadLocal`을 볼 수 있다. [[Transactional 동작 원리#실행기가 꽉 찰 때만 주문과 영수증이 함께 롤백된다면|주문과 영수증이 함께 롤백된 예]]에서는 포화 때만 영수증 저장이 호출자의 트랜잭션에 참여했다. 이 차이가 위험하면 [[ExecutorService와 스레드 풀|제출 거부 정책]]과 재처리 방법을 함께 정한다.

### 알림 본문에서 던진 예외는 누가 받는가?

Framework 7.1.1에서 주문 42의 알림 코드가 `IllegalStateException`을 던지게 했다. 이벤트는 기본 동기 멀티캐스터로 발행했다. 별도 워커에 제출한 두 경우에는 호출이 반환된 뒤에야 워커가 알림 코드를 실행하도록 했다.

| 호출 경로 | 첫 호출 결과 | 실패를 확인한 곳 |
|---|---|---|
| 동기 이벤트 리스너 | 예외 | 발행자 |
| 비동기 이벤트 리스너 | 정상 반환 | 워커의 예외 처리기 |
| 비동기 서비스 직접 호출 | Future 반환 | 호출자의 `join()` |

첫 행은 [[#Q. 첫 리스너가 실패하면 다음 리스너도 멈출까?|멀티캐스터의 오류 처리]]를 바꾸면 결과도 달라진다.

둘째 행은 `@Async`를 붙인 `void` 리스너다. 등록한 `AsyncUncaughtExceptionHandler`에 원래 예외가 전달됐다. `publishEvent()`는 리스너의 Future를 돌려주지 않으므로 실패 기록과 재처리 방법을 별도로 정한다.

셋째 행은 같은 실행기를 쓰는 `@Async` 서비스를 직접 불렀다. 호출자가 받은 `CompletableFuture`에 `join()`을 호출하자 원래 예외를 원인으로 가진 `CompletionException`이 발생했다.

### 커밋은 됐는데 알림 워커가 실행되지 않는다면
먼저 프록시가 실행기를 찾았는지 확인한다. Framework 7.1.1과 H2 2.5.252에서 `@Async("eventExecutor")`를 붙인 커밋 후 리스너를 두고, 한정자가 없는 `ThreadPoolTaskExecutor` 빈 하나의 이름만 바꿨다. 두 경우 모두 주문 42는 커밋됐고 호출자는 정상 반환을 받았다.

- `eventExecutor`로 등록하자 워커가 주문 42를 받았다.
- `taskExecutor`로 등록하자 `afterCompletion`에서 `NoSuchBeanDefinitionException`이 기록됐다. 프록시가 `eventExecutor`를 찾지 못해 작업을 제출하지도 못했다.

### 실행기가 제출을 거부하면 리스너는 실행될까?

Boot 4.2.0과 Framework 7.1.0에서 보고서 요청 42를 발행했다. 이 비교에는 종료 후 제출하면 `RejectedExecutionException`을 던지는 실행기를 사용했다. 실행기를 어디에 연결했는지만 바꿨다.

| 실행기를 연결한 곳 | 리스너 본문 | 발행자가 본 결과 |
|---|---|---|
| 멀티캐스터의 `setTaskExecutor` | 발행 스레드에서 1회 | 정상 반환 |
| 리스너 메서드의 `@Async` | 0회 | 제출 거부 예외 |

첫 구성에서는 `SimpleApplicationEventMulticaster`가 거부를 받아 리스너를 직접 호출했다. 두 번째 구성에서는 별도 실행기를 지정하지 않은 멀티캐스터가 `@Async` 프록시를 호출했다. 프록시의 작업 제출 중 발생한 `TaskRejectedException`은 발행자까지 전파됐다. 발행 로그를 볼 때 어느 계층에서 실행기에 제출했는지 확인한다.

#### 거부해도 예외가 없으면 어떻게 될까?

멀티캐스터에 Java 25의 `ThreadPoolExecutor`를 연결했다. 워커 하나를 사용 중이고 대기열에 저장할 수 없는 상태에서 한 번, 풀을 종료한 뒤 한 번 더 발행했다. Framework 7.1.1의 일반 리스너 호출 횟수다.

| 거부 정책 | 풀 포화 | 풀 종료 뒤 |
|---|---|---|
| `AbortPolicy` | 1회 | 1회 |
| `CallerRunsPolicy` | 1회 | 0회 |

네 번 모두 발행은 정상 반환했다. 첫 정책에서는 멀티캐스터가 거부 예외를 받아 직접 호출했다. 둘째 정책은 포화 시 제출 스레드에서 실행하지만 **종료 뒤에는 예외 없이 작업을 버린다.** 이때는 멀티캐스터가 직접 호출할 기회가 없다. 종료 중에는 [[Bean 생명주기#종료 콜백이 늦으면 자원은 언제 닫힐까?|컨텍스트 종료 이벤트와 워커의 완료 통지]]도 구분한다.

#### 제출이 거부된 주문은 DB에 남을까?

주문 42를 저장하는 JDBC 트랜잭션 안에서 `OrderPlacedEvent`를 발행했다. Framework 7.0.9·7.1.0과 H2 2.5.252에서 기본 동기 멀티캐스터와 제출을 항상 거부하는 `eventExecutor`를 썼다. 같은 `@Async` 작업을 발행 중에 제출하는 설정과 `AFTER_COMMIT`에서 제출하는 설정을 비교했다.

| 리스너 | 제출 시점 · 새 연결에서 확인한 주문 42 |
|---|---|
| 일반 `@EventListener` | 발행 중 제출 거부 → 롤백 · 0행 |
| `AFTER_COMMIT` | 발행 반환 → 커밋 → 제출 거부 · 1행 |

두 경우 모두 리스너 본문은 실행되지 않았다. 발행 중 거부는 `TaskRejectedException`으로 호출자에게 전파됐다. 커밋 뒤 거부는 `afterCompletion`에서 로그로 남았고 트랜잭션 호출은 정상 반환했다.

## 심화 Q&A

### Q. 트랜잭션 없이 발행해도 커밋 후 리스너가 실행될까?
기본 `AFTER_COMMIT` 리스너는 이벤트를 발행한 트랜잭션이 커밋돼야 호출된다. 같은 이벤트에 `AFTER_ROLLBACK` 리스너를 하나 더 붙이고 그 리스너에만 `fallbackExecution=true`를 설정하면 두 설정의 차이가 보인다. Framework 7.1.0의 동기 발행에서 다음 결과를 얻었다.

| 발행과 종료 | 호출된 리스너 |
|---|---|
| 트랜잭션 없이 발행 | `AFTER_ROLLBACK`만 발행 도중 호출 |
| 트랜잭션 안에서 발행 후 커밋 | `AFTER_COMMIT`만 호출 |
| 트랜잭션 안에서 발행 후 롤백 | `AFTER_ROLLBACK`만 호출 |

첫 행에는 롤백할 트랜잭션 자체가 없다. `fallbackExecution`이 트랜잭션 없이 발행한 이벤트의 처리를 허용한 결과다. 리액티브 트랜잭션에서는 6.1부터 `TransactionalEventPublisher`로 Reactor의 트랜잭션 컨텍스트를 이벤트 source에 담을 수 있다.

JDBC 중첩 작업은 롤백해도 `AFTER_COMMIT`이 실행될 수 있다. Framework 7.1.1과 H2 2.5.252에서 바깥이 주문 41을 넣고 안쪽이 42를 넣은 뒤 `OrderPlacedEvent(42)`를 발행했다. 안쪽에서만 `setRollbackOnly()`를 호출하고 바깥은 커밋했다.

| 안쪽 전파 | DB에 남은 주문 | 커밋 후 리스너 |
|---|---|---|
| `NESTED` | 41 | 42 수신 |
| `REQUIRES_NEW` | 41 | 호출 없음 |

`NESTED`는 저장점까지 DB 변경을 되돌려도 바깥 물리 트랜잭션에 등록한 리스너가 남는다. `REQUIRES_NEW`는 안쪽 트랜잭션 자체가 롤백된다. 주문과 이벤트가 함께 남아야 한다면 같은 트랜잭션에서 아웃박스 행을 기록한다.

### Q. 커밋 직전에 다시 발행한 이벤트는 언제 처리될까?

커밋 전 리스너 안에서 영수증 이벤트를 발행하면 이 예에서는 영수증의 커밋 후 리스너만 실행된다.

Framework 7.1.0과 H2 2.5.252에서 JDBC 트랜잭션으로 주문 42를 저장했다. 기본 동기 멀티캐스터를 쓰고, 42번의 `ReceiptRequested`를 발행하는 위치만 바꿨다. 두 경우 모두 주문 42는 커밋됐다.

영수증 이벤트를 받는 리스너는 두 개다. 커밋 전은 `BEFORE_COMMIT`, 커밋 후는 `AFTER_COMMIT`이다.

| 영수증 이벤트 발행 위치 | 커밋 전 | 커밋 후 |
|---|---:|---:|
| 주문을 저장한 트랜잭션 본문 | 1회 | 1회 |
| 주문 이벤트의 커밋 전 리스너 안 | 0회 | 1회 |

커밋 전 콜백을 실행할 때 매니저는 이미 등록된 목록의 사본을 순회한다. 그동안 추가된 리스너는 새 목록을 읽는 `afterCompletion` 단계에서 `AFTER_COMMIT` 조건을 확인한다. 커밋 전 검증이 필요하다면 해당 이벤트를 트랜잭션 본문에서 발행한다.

### Q. 첫 리스너가 실패하면 다음 리스너도 멈출까?
기본 동기 멀티캐스터는 앞 리스너의 예외를 발행자에게 전달한다. 오류 처리기가 그 실패를 기록하고 정상 반환하면 뒤 리스너를 이어서 호출한다.

Framework 7.0.9·7.1.0에서 주문 42의 `OrderPlacedEvent`를 발행했다. 순서가 앞선 알림 리스너는 같은 예외를 던졌고, 뒤 리스너는 주문 번호를 기록한다. 둘 다 일반 동기 `@EventListener`이며 멀티캐스터의 `ErrorHandler`만 바꿨다.

| 멀티캐스터의 오류 처리 | 뒤 리스너 | 발행자가 본 결과 |
|---|---|---|
| 기본값 · 처리기 없음 | 0회 | 알림 예외 |
| 예외 기록 뒤 정상 반환 | 주문 42 기록 · 1회 | 정상 반환 |

두 경우 모두 알림은 실패했다. 비동기 리스너에서는 제출 거부와 작업 안에서 발생한 실패도 구분해 관측한다.

Framework 7.0.9의 명령형 트랜잭션에서 동기 리스너가 같은 예외를 던져도 단계에 따라 관찰 지점이 달라진다.

| 리스너 단계 | 원래 트랜잭션은 어떻게 되는가? |
|---|---|
| `BEFORE_COMMIT` | 예외가 커밋 경로로 전파되어 롤백될 수 있다. |
| `AFTER_COMMIT` | 이미 커밋됐다. 리스너 예외는 기록되고 다음 동기화 콜백이 진행된다. |

이 구현의 `AFTER_COMMIT` 리스너는 `TransactionSynchronization`의 `afterCompletion` 콜백에서 실행된다. 주문 저장의 정상 반환과 후속 알림의 성공을 독립적으로 관찰해야 실패한 알림을 다시 처리할 수 있다.

### Q. 주문 알림을 언제 메시지 큐로 분리할까?
별도 서비스가 자기 속도에 맞춰 알림을 처리하고 장애 뒤에 이어 받아야 한다면 메시지 큐를 검토한다. 주문 42의 알림을 재시작 뒤에도 처리해야 한다면 주문과 함께 발행 기록을 남긴다. [[Kafka 아키텍처|메시지 브로커]]의 보존 기간과 소비 위치, 중복 처리, 순서 보장 범위도 정한다.

같은 프로세스의 부가 작업이고 재시작 때 유실을 허용하면 Spring 이벤트로 분리할 수 있다.

### Q. 커밋 후 리스너가 쓴 값은 새 트랜잭션에 저장될까?
동기 `AFTER_COMMIT` 리스너가 호출됐다는 사실만으로 새 트랜잭션이 생기지는 않는다. 연결이 스레드에 남아 있어도 원래 커밋은 끝났다. `DataSourceTransactionManager`와 H2에서 같은 연결에 추가로 썼을 때 정리 과정에서 `autoCommit`을 true로 복원하면 변경이 남았고, 처음부터 false인 연결에서는 남지 않았다.

저장을 보장하려면 별도 빈의 `REQUIRES_NEW`로 쓰기 경계를 연다. 기존 트랜잭션이 없는 별도 워커라면 별도 서비스의 `REQUIRED`도 새 트랜잭션을 시작한다.

Framework 7.0.9의 리스너 팩토리는 `BEFORE_COMMIT` 외의 단계에 직접 붙인 `@Transactional`에서 `REQUIRES_NEW` 또는 `NOT_SUPPORTED`만 허용한다. `@Async`를 붙여도 이 검사는 적용된다.

### Q. 비동기 리스너에 엔티티를 그대로 넘겨도 될까?
발행 시점의 값을 보존해야 한다면 필요한 필드만 불변 DTO에 담는다. 다른 스레드에서 원래 `EntityManager`를 함께 쓰면 안전하지 않다. 영속성 컨텍스트가 닫힌 뒤 연관 객체를 처음 읽으면 지연 로딩에 실패할 수도 있다. 처리 시점의 최신 값이 필요하면 ID를 전달하고 별도 트랜잭션에서 조회한다.

### Q. 기동 중 두 번 발행한 이벤트를 리스너는 몇 번 받을까?
발행 시점에 따라 0회, 1회, 2회가 모두 가능하다. Spring Framework 7.1.1의 `AnnotationConfigApplicationContext`에 두 빈을 등록했다. 하나는 `ApplicationListener<Order>` 구현체이고 다른 하나는 `@EventListener` 메서드를 갖는다.

`Order`는 `ApplicationEvent`를 상속하고 `equals`를 재정의하지 않았다. 같은 주문 42의 **동일한 이벤트 객체**를 두 번 발행했다. 각 행은 새 컨텍스트에서 시작한다.

| 발행 위치 | 구현체 | 메서드 |
|---|---:|---:|
| 빈 팩토리 후처리기 | 1회 | 0회 |
| 일반 싱글톤 생성 중 | 2회 | 0회 |
| `refresh()` 반환 뒤 | 2회 | 2회 |

첫 행에서 `BeanFactoryPostProcessor`가 발행한 이벤트는 임시 집합에 들어간다. 동일 객체는 한 건만 남는다. 주문 번호는 그대로 두고 매번 새 이벤트를 만들자 첫 행의 구현체도 두 건을 받았다.

컨텍스트는 리스너 구현체를 등록한 뒤 임시 집합을 비우며 이벤트를 전달한다. 메서드를 리스너로 연결하는 작업은 일반 싱글톤 초기화 뒤에 진행된다. 그래서 앞의 두 행에서 메서드는 한 번도 호출되지 않았다. Boot의 `ApplicationRunner`와 `CommandLineRunner`가 모두 끝난 시점이 필요하면 `ApplicationReadyEvent`를 사용한다.

## 관련 개념
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [트랜잭션 전파와 격리](../데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [트랜잭셔널 아웃박스](../../메시지%20큐/이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md) — 업무 커밋 직후 프로세스가 종료돼도 후속 메시지를 복구해야 할 때 읽는다.
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [Bean 생명주기](../IoC와%20DI/Bean%20생명주기.md) — `ContextClosedEvent`는 작업 정지와 자원 정리 앞에서 발행된다.

## 참고 자료

이벤트와 비동기 처리는 Spring Framework 7.0.9·7.1.0·7.1.1과 Boot 4.2.0·4.2.1 기준이다. 리액티브 트랜잭션 이벤트는 Framework 6.1부터 지원한다.

### 이벤트 발행과 리스너 호출

- [ApplicationEventPublisher 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/ApplicationEventPublisher.java) — void 발행 계약과 실행·완료 경계.
- [이벤트 멀티캐스터 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/event/SimpleApplicationEventMulticaster.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/event/SimpleApplicationEventMulticaster.java) · [7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/event/SimpleApplicationEventMulticaster.java) — 동기 예외 처리, 비동기 실행 조건, 작업 거부 때의 직접 실행.
- Spring Framework 7.1.1 [초기 이벤트 보류](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L433-L439) · [집합 초기화](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L686-L692) · [리스너 등록과 재전달](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L904-L925) · [메서드 탐색](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/event/EventListenerMethodProcessor.java#L96-L132) — 구현체와 메서드가 이벤트를 받기 시작하는 시점.
- [Spring Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html) · [ApplicationEventPublisher 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/ApplicationEventPublisher.java) — 비동기 void·Future 예외, 실행기 선택과 이벤트 발행의 반환 계약.
- [Boot 4.2 애플리케이션 이벤트](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.application-events-and-listeners) — 실행기 호출과 `ApplicationReadyEvent` 발행 순서.

### 트랜잭션 단계와 리스너 등록

- [Framework 7.1.1 트랜잭션 관리 설정](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/annotation/AbstractTransactionManagementConfiguration.java#L83-L87) — 트랜잭션 이벤트 리스너 팩토리의 빈 등록.
- [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — phase·fallback·리액티브 컨텍스트.
- [Spring 7.1.0 트랜잭션 이벤트 어댑터 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/event/TransactionalApplicationListenerMethodAdapter.java) — 트랜잭션 동기화 등록 실패 시 fallback 리스너 실행.
- [Spring 7.0.9 이벤트 리스너 팩토리 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/annotation/RestrictedTransactionalEventListenerFactory.java) — 리스너 메서드·타입의 Transactional 검사와 허용 전파 속성.
- [TransactionPhase 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/transaction/event/TransactionPhase.html) — AFTER_COMMIT의 afterCompletion 실행 단계.
- [Spring 7.0.9 이벤트 동기화 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/event/TransactionalApplicationListenerSynchronization.java) — 명령형 트랜잭션 리스너의 단계별 호출과 등록 경계.
- [Framework 7.1.1 TransactionalApplicationListenerSynchronization](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/event/TransactionalApplicationListenerSynchronization.java) — 동기화 등록과 물리 트랜잭션 종료 상태에 따른 리스너 호출.

### 커밋 콜백과 자원 정리

- [TransactionSynchronizationUtils 7.0.9](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationUtils.java) — 트랜잭션 동기화 콜백 예외의 전파·기록 경계.
- Framework 7.1.0의 [커밋 전 콜백](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationUtils.java)과 [커밋 단계 처리](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java) — 단계마다 동기화 목록을 얻는 위치.
- [DataSourceTransactionManager 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java) — 물리 트랜잭션 커밋과 연결 정리 중 autoCommit 복원.
- [JDBC Connection Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Connection.html#setAutoCommit(boolean)) — autoCommit 변경 시 현재 트랜잭션의 커밋.
- [Spring Modulith events](https://docs.spring.io/spring-modulith/reference/events.html) — 이벤트 발행 기록과 재전송.

### 비동기 실행기와 제출 거부

- [AsyncExecutionAspectSupport 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/interceptor/AsyncExecutionAspectSupport.java) — 지정한 실행기를 한정자나 빈 이름으로 찾는 경로와 기본 실행기 선택 조건.
- [EnableAsync 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/annotation/EnableAsync.html) — Framework 기본 실행기 탐색과 AsyncConfigurer.
- [ThreadPoolTaskExecutor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java) — 작업을 워커에 넘기기 전에 `TaskDecorator`를 적용하는 위치.
- [Boot Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html) — Boot 4.2.1의 실행기 자동 구성, `force`와 사용자 실행기, 가상 스레드.
- [Java 25 CallerRunsPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.CallerRunsPolicy.html) — 포화 시 호출자 실행과 종료 후 폐기.
