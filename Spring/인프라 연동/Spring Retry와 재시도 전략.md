---
category: "Spring/인프라 연동"
tags: ["spring", "spring-retry", "재시도", "회복탄력성", "aop", "resilience4j"]
updated: 2026-12-01
---

# Spring Retry와 재시도 전략

## 핵심 정의
재시도(retry)는 일시적인 네트워크 단절이나 연결 부족 등으로 실패한 작업을 다시 시도하는 회복탄력성(resilience) 기법이다. 원인이 일시적인지와 이미 실행됐을 가능성을 확인한 뒤, 다시 호출할 예외·횟수·간격을 제한한다.

별도 라이브러리 Spring Retry(`org.springframework.retry`)는 `@Retryable`, `@Recover`, `RetryTemplate`을 제공해 왔다. 이 프로젝트는 오픈소스 유지보수를 종료하고 저장소를 spring-attic으로 옮겼다. Spring Framework 7(Spring Boot 4)에서는 프레임워크 자체의 `@Retryable`과 `@ConcurrencyLimit` 등을 사용할 수 있다. 두 방식의 애노테이션과 프로그래밍 API는 패키지와 동작 계약을 확인해 구별한다.

## 동작 원리 / 구조

```mermaid
sequenceDiagram
    accTitle: 최초 시도에서 재시도와 복구로 이어지는 조건
    accDescr: Spring Retry 프록시는 재시도할 예외이고 횟수가 남았을 때만 대기한 뒤 다시 호출한다. 성공하면 값을 반환한다. 최종 실패 시 유효한 Recover 메서드가 있으면 복구 결과를 돌려주고, 없으면 실패를 전파한다.
    participant C as 호출자
    participant P as Spring Retry 프록시
    participant M as 대상 메서드
    C->>P: callExternalApi()
    P->>M: 최초 시도
    M-->>P: 결과 또는 예외
    loop 재시도할 예외이며 남은 횟수가 있는 동안
        P->>P: BackOffPolicy 대기
        P->>M: 다시 호출
        M-->>P: 결과 또는 예외
    end
    alt 메서드 성공
        P-->>C: 메서드 결과
    else 실패로 종료하고 유효한 복구 메서드 있음
        P->>P: @Recover 처리
        P-->>C: 복구 결과
    else 처리할 복구 메서드 없음
        P-->>C: 실패 전파
    end
```

- 애노테이션 방식은 프록시를 통과해야 하며 self-invocation에는 적용되지 않는다. spring-retry의 RetryOperationsInterceptor와 Framework 7의 RetryAnnotationBeanPostProcessor 등은 다른 구현이다. 아래 정책 클래스·Recover·코드 예제는 spring-retry 2.x 기준이다.
- **RetryPolicy**: 어떤 예외에 대해 몇 번까지 재시도할지 결정. `SimpleRetryPolicy`(횟수 기반), `TimeoutRetryPolicy`(제한 시간 기반) 등.
- **BackOffPolicy**: 재시도 사이 대기 전략. 고정 지연(`FixedBackOffPolicy`), 지수 백오프(`ExponentialBackOffPolicy`), 지터를 섞은 랜덤 백오프 등. 외부 서비스가 이미 과부하 상태일 때 즉시 재시도를 반복하면 부하를 더 키우므로(retry storm) 지수 백오프 + 지터 조합이 기본 권장이다.
- `@Recover`는 Spring Retry의 복구 메서드를 표시한다. 반환 타입과 원래 인자로 선택하며 첫 `Throwable` 인자는 선택 사항이다. Framework 7에서 다음 패키지의 재시도를 사용한다면 Spring Retry의 `@Recover`를 같은 방식으로 쓸 수 없다.

  ```java
  import org.springframework.resilience.annotation.Retryable;
  ```

아래는 Spring Retry 2.0.13 예제다. 주입된 `gateway`는 재고 상태를 반환하거나 `RemoteCallException`을 던진다.

```java
@Retryable(
    retryFor = RemoteCallException.class,
    maxAttempts = 4,
    backoff = @Backoff(delay = 500, multiplier = 2, maxDelay = 5000)
)
public String availability() {
    return gateway.readStatus();
}

@Recover
public String fallback(RemoteCallException cause) {
    return "UNKNOWN";
}
```

같은 빈을 프록시를 통해 호출해 처음 두 번만 실패시키자 세 번째 호출이 `IN_STOCK`을 반환했다. 계속 실패시키면 호출은 네 번에서 멈추고 `@Recover`가 `UNKNOWN`을 반환했다. 계속 실패한 경우 시도 사이 대기는 0.5초, 1초, 2초로 총 3.5초이며 외부 호출에 걸린 시간은 별도다.

**spring-retry와 Framework 7 네이티브 차이**

Spring Retry의 애너테이션은 `@EnableRetry`로 활성화하며, `spring-retry`와 AOP가 필요하다. Framework 7에서는 spring-context·spring-core와 AOP를 사용하고 `@EnableResilientMethods`로 애너테이션 기반 재시도를 활성화한다. 동시 실행 수를 제한하는 `@ConcurrencyLimit`도 제공한다.

같은 동기 메서드가 매번 실패한다고 하자. `maxAttempts`는 첫 호출을 포함한 총횟수이고 `maxRetries`는 첫 호출 뒤 재시도 횟수다.

| 설정 | Spring Retry | Framework 7 |
|---|---|---|
| 기본 총 시도 | 3회 | 4회 |
| 총 3회로 지정 | `maxAttempts`에 3 | `maxRetries`에 2 |
| 끝까지 실패 | 복구 메서드·콜백 가능 | 마지막 원본 예외 전파 |

Spring Retry는 첫 시도를 포함한 횟수를 세고 Framework 7은 첫 실패 뒤 다시 시도할 횟수를 센다.

사용하는 패키지에 따라 실패를 관측하고 복구하는 위치가 달라진다.

- **Spring Retry**(`org.springframework.retry`)는 `RetryListener`로 시도를 관측하고 `@Recover`나 `RecoveryCallback`으로 복구한다. Boot 3에서는 `spring-boot-starter-aop`로 AOP 인프라를 구성할 수 있다.
- **Spring Framework 7**은 애너테이션 재시도를 `MethodRetryEvent`로, 템플릿 재시도를 `RetryListener`로 관측한다. 이 리스너는 `org.springframework.core.retry` 패키지에 있다. 동기 애너테이션 호출이 최종 실패하면 호출자가 복구 정책을 적용한다.

서드파티 조회가 두 번 실패하고 세 번째에 성공했다면 업무 요청 1건에 외부 호출 3회, 재시도 2회다. Spring Retry의 `maxAttempts=3`에 해당하는 Framework 설정은 `maxRetries=2`다. 대시보드에서도 최종 요청의 성공률과 외부 호출 시도별 실패율은 분모가 다르다. 실제 타이머 집계는 [[Micrometer와 분산 트레이싱 연동]]에서 비교한다.

Framework 7.0.9의 `@ConcurrencyLimit`는 기본적으로 한도 초과 호출을 대기시키며, 7.0.3부터 `policy=REJECT`로 `InvocationRejectedException`을 즉시 발생시킬 수 있다. 타입 수준 제한을 상속하는 메서드들은 같은 프록시 인스턴스의 제한을 공유하고, 메서드에 직접 선언한 제한은 그 메서드의 별도 카운터를 사용한다. JVM 전체나 모든 파드의 전역 제한은 아니다.

### 비동기 반환값에서 실제로 재시도되는 범위

Framework 7.0.9 네이티브 `@Retryable`은 반환 타입에 따라 처리 경계가 다르다. 동기 호출을 비동기로 바꿀 때 애노테이션이 그대로 있다고 같은 장애 복구가 유지되는 것은 아니다.

| 반환 형태 | 장애 후 다시 실행되는 단위 |
|---|---|
| 일반 값 | 메서드 호출 |
| `CompletableFuture` | 이미 반환한 Future의 예외 완료는 재시도하지 않음 |
| `Mono` 또는 `Flux` | 메서드가 반환한 Publisher에 대한 구독 |

외부 쓰기 호출을 실제로 반복한다면 처음과 같은 업무 멱등키를 사용한다. 비동기 작업에서는 구독할 때 새 호출을 만드는지, 기존 작업의 결과만 돌려주는지 확인한다.

예를 들어 이미 실행한 Future를 `Mono.fromFuture(future)`로 감싸면 재구독해도 같은 실패 결과를 다시 받는다. 새 호출이 필요하면 `Mono.defer(...)` 또는 supplier 기반 생성처럼 구독마다 작업을 만드는 구조를 사용한다. `Mono`를 반환하기 전에 메서드 본문에서 동기 예외가 발생하면 이 버전의 리액티브 재시도 경로에 들어가지 않는다. 재시도 소진 예외도 일반 동기 경로의 원본 예외와 Reactor 경로의 래핑 예외를 구분해 처리한다.

## 실무 관점
- HTTP 클라이언트의 자동 재시도는 중복 실행이 안전하거나 앞선 시도가 적용되지 않았음을 확인할 수 있는 요청에 한정한다. 처리 여부가 불명확한 결제·주문에는 멱등키와 처리 결과 조회를 함께 설계한다.
- `429`·`503` 응답에 `Retry-After`가 있으면 대기 시간이 남은 예산에 들어오는지 확인한다. 상태 코드·타임아웃별 재시도 조건은 [[HTTP 호출 타임아웃과 재시도 예산]]을 참고한다.
- 재시도 로직과 서킷 브레이커(circuit breaker, 예: Resilience4j)는 함께 쓰이는 경우가 많다. 재시도만 있으면 장애가 지속되는 하위 시스템에 계속 트래픽을 보내 회복을 방해할 수 있으므로, 일정 실패율을 넘으면 회로를 차단(open)해 즉시 실패시키는 서킷 브레이커와 조합해 "재시도 → 실패 누적 → 회로 차단 → 반개방 상태로 점진적 복구 확인" 흐름을 만든다.
- 백오프 없이 즉시 재시도(no backoff)를 여러 인스턴스가 동시에 수행하면, 장애 발생 직후 오히려 부하가 폭증하는 재시도 폭풍(retry storm)이 발생해 장애를 악화시키는 사례가 흔하다.
- **트랜잭션 재시도 경계**: rollback-only가 된 같은 트랜잭션 안에서 메서드 일부만 다시 실행하지 않는다. 재시도 루프가 매 시도의 트랜잭션 시작·커밋까지 감싸게 하고, 새 트랜잭션에서 필요한 데이터를 다시 읽는다. 외부 트랜잭션이 없는 별도 서비스의 `REQUIRED`도 매번 새 경계를 만들 수 있으며, 이미 외부 트랜잭션이 있다면 `REQUIRES_NEW`의 독립 커밋·추가 연결 비용을 검토한다. 커밋 시 발생한 예외까지 어느 Advisor가 관찰하는지 확인한다.

## 심화 Q&A

### Q. `@Retryable`이 붙은 메서드를 같은 클래스의 다른 메서드에서 호출했는데 재시도가 동작하지 않는다. 원인은?
A. Spring AOP는 기본적으로 프록시 기반이라 외부에서 빈을 통해 호출할 때만 인터셉터를 거친다. 같은 클래스 내부에서 `this.retryableMethod()`처럼 자기 자신을 직접 호출하면 프록시를 우회하므로 재시도 로직이 적용되지 않는다. 재시도가 필요한 메서드는 별도의 빈으로 분리해 외부에서 주입받아 호출해야 한다.

### Q. 재시도와 타임아웃을 함께 설정할 때 흔히 하는 실수는 무엇인가?
A. 전체 시간은 최초 시도를 포함한 모든 호출 시간과 백오프·큐 대기의 합이다. TimeoutRetryPolicy는 시간이 지난 뒤 새 시도를 허용할지 판단하며 이미 실행 중인 호출을 중단하는 강제 deadline이 아니다. 각 I/O 타임아웃과 상위 요청의 남은 예산을 함께 적용한다.

### Q. 재시도 정책과 서킷 브레이커를 함께 쓸 때 적용 순서는 왜 중요한가?
A. Retry가 바깥이면 개별 시도가 서킷 통계에 반영되며, open 거부 예외를 retry 대상에서 제외해야 한다. CircuitBreaker가 바깥이면 재시도 전체가 하나의 논리 호출로 관측된다. 어떤 실패를 집계할지와 예산에 따라 정하며 하나의 순서를 보편적 표준으로 고정하지 않는다.

### Q. `@Recover` 메서드가 여러 개일 때 어떤 기준으로 매칭되는가?
A. Spring Retry 2.0.13은 반환 타입·원본 인자·선택적 Throwable 인자를 고려하고 해당 예외 계층에 더 가까운 복구 메서드를 찾는다. Throwable 인자가 없는 기본 복구 메서드도 지원한다. 복구를 구성했는데 적합한 메서드를 찾지 못하면 `ExhaustedRetryException`이 발생할 수 있다. Framework 7.0.9·7.1.0의 동기 `@Retryable`은 소진 시 마지막 원본 예외를 전달한다.

### Q. Framework의 `RetryTemplate`에서 재시도 소진을 어떻게 처리하는가?
A. Framework의 `org.springframework.core.retry` 패키지에서 `RetryTemplate.execute()`는 마지막 실패·실패 목록·재시도 횟수를 담은 체크 예외 `RetryException`을 던진다. `invoke()`는 마지막 원인이 런타임 예외나 `Error`이면 그 원인을 다시 던진다. Spring Retry의 `RecoveryCallback`에서 수행하던 복구는 최종 결과나 예외를 받은 호출자가 결정한다.

Framework 7.1은 성공·실패 콜백에 `RetryState`를 받는 오버로드를 추가했다. 기본 구현이 이전 시그니처에 위임하므로 기존 리스너도 호출된다. 최초 시도까지 보려면 `onRetryableExecution`을 사용한다.

### Q. Resilience4j의 재시도 기능과 Spring Retry/네이티브 재시도의 근본적인 차이는 무엇인가?
A. Resilience4j는 재시도·서킷 브레이커·벌크헤드·레이트 리미터를 하나의 일관된 데코레이터 체인으로 조합하도록 설계된 반면, Spring Retry(또는 Framework 7 네이티브)는 재시도(및 동시성 제한) 자체에 집중한 경량 기능이다. 여러 회복탄력성 패턴을 함께 조합해야 하는 복잡한 마이크로서비스 환경에서는 Resilience4j 쪽이 정책 조합의 일관성을 관리하기 유리하고, 단순히 특정 메서드에 재시도만 걸고 싶은 경우에는 어노테이션 하나로 끝나는 Spring 쪽이 더 가볍다.

### Q. spring-retry에서 Framework 7 네이티브 재시도로 마이그레이션할 때 가장 먼저 점검해야 할 것은?
A. `maxAttempts`(총 실행 횟수 기준)를 `maxRetries`(재시도 횟수만 기준)로 그대로 옮기면 실제 재시도 동작 횟수가 하나 어긋난다. 또한 `RetryListener` 기반의 관측 로직을 쓰고 있었다면 `MethodRetryEvent` 기반 이벤트 리스너로 전환해야 하고, `@EnableRetry`를 `@EnableResilientMethods`로 바꿔야 한다는 점도 함께 확인해야 한다.

### Q. Framework 7의 @ConcurrencyLimit를 붙이면 반환된 Mono의 외부 호출 수도 제한되는가?
A. Framework 7.0.9 구현은 메서드 진입부터 반환까지 제한하고, 반환된 Publisher가 구독·완료될 때까지 카운터를 유지하지 않는다. 빠르게 Mono를 반환하는 메서드는 한도가 1이어도 여러 구독이 동시에 실행될 수 있다. 리액티브 작업은 구독부터 종료·취소까지 permit을 관리하는 제한 수단을 사용한다. 기본 BLOCK 정책으로 이벤트 루프를 대기시키는 것도 피한다.

## 관련 개념
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [Advice 종류와 실행 순서](../AOP/Advice%20종류와%20실행%20순서.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [트랜잭션 전파와 격리](../데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [HTTP 호출 타임아웃과 재시도 예산](../웹%20심화/HTTP%20호출%20타임아웃과%20재시도%20예산.md)
- [Bulkhead 패턴](../../시스템%20설계/안정성%20패턴/Bulkhead%20패턴.md) — 일시 실패 뒤 다시 부를 횟수와 동시에 진행시킬 호출 수를 따로 제한한다.

## 참고 자료

적용 범위: Spring Retry 2.0.13과 Spring Framework 7.0.9·7.1.0 resilience API. 동시성 제한 구현은 Framework 7.0.9 기준.

- [Spring Retry 저장소](https://github.com/spring-attic/spring-retry) — Spring Retry의 유지보수 상태와 Retry/Recover 계약.
- [Recover — Spring Retry 2.0.13](https://raw.githubusercontent.com/spring-attic/spring-retry/v2.0.13/src/main/java/org/springframework/retry/annotation/Recover.java) — 복구 메서드의 선택적 Throwable 인자.
- [Recovery handler — Spring Retry 2.0.13](https://raw.githubusercontent.com/spring-attic/spring-retry/v2.0.13/src/main/java/org/springframework/retry/annotation/RecoverAnnotationRecoveryHandler.java) — 복구 메서드 미발견 시 예외.
- [TimeoutRetryPolicy 소스](https://raw.githubusercontent.com/spring-attic/spring-retry/main/src/main/java/org/springframework/retry/policy/TimeoutRetryPolicy.java) — 후속 시도 허용 시간과 현재 호출 제한의 구분.
- [Resilience Features — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/resilience.adoc) — 동기 재시도 소진, `maxRetries`, 리액티브 반환 적응과 `RetryTemplate`의 예외 계약.
- [RetryListener 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-core/src/main/java/org/springframework/core/retry/RetryListener.java) — RetryState를 받는 재시도 성공·실패 콜백과 기본 위임.
- [AbstractRetryInterceptor 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/resilience/retry/AbstractRetryInterceptor.java) — Future 제외, Publisher 생성·재구독 위치와 동기 예외 경계.
- [ConcurrencyLimit API 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/resilience/annotation/ConcurrencyLimit.html) — 타입·메서드 제한 범위와 7.0.3 이후 REJECT.
- [ConcurrencyLimitBeanPostProcessor 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/resilience/annotation/ConcurrencyLimitBeanPostProcessor.java) — 프록시별 카운터와 인터셉터 선택.
- [ConcurrencyThrottleInterceptor 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-aop/src/main/java/org/springframework/aop/interceptor/ConcurrencyThrottleInterceptor.java) — 메서드 반환 시 카운터 해제.
- [RFC 9110 §9.2.2·§10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html) — 멱등성과 자동 재시도 조건, Retry-After.
- [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) — 429와 Retry-After.
