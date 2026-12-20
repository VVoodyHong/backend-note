---
category: "Spring/인프라 연동"
tags: ["spring", "spring-retry", "retry", "resilience", "aop", "resilience4j"]
aliases: ["@Retryable"]
updated: 2026-12-20
---

# Spring Retry와 재시도 전략

## 핵심 정의
재시도(retry)는 일시적인 네트워크 단절이나 연결 부족 등으로 실패한 작업을 다시 시도하는 회복탄력성(resilience) 기법이다. 원인이 일시적인지와 이미 실행됐을 가능성을 확인한 뒤, 다시 호출할 예외·횟수·간격을 제한한다.

`@Retryable`은 패키지에 따라 같은 숫자의 의미가 다르다. 별도 라이브러리 Spring Retry의 `maxAttempts = 3`은 처음부터 세어 총 3회다. Spring Framework 7의 `maxRetries = 3`은 첫 호출 뒤 세 번을 더 허용해 총 4회다. [[#Spring Retry와 Framework 7의 시도 횟수와 복구|재고 조회가 계속 실패할 때 호출자가 받는 결과]]도 비교한다.

## 동작 원리 / 구조

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 24
---
sequenceDiagram
    accTitle: 최초 시도에서 재시도와 복구로 이어지는 조건
    accDescr: Spring Retry 프록시는 재시도할 예외이고 횟수가 남았을 때만 백오프 뒤 대상 메서드를 다시 호출한다. 성공하면 값을 반환한다. 최종 실패 시 유효한 Recover 메서드가 있으면 복구 결과를 돌려주고, 없으면 실패를 전파한다.
    participant C as 호출자
    participant P as 재시도 프록시
    participant M as 대상 메서드
    C->>P: 재고 조회
    P->>M: 첫 시도
    M-->>P: 값 또는 예외
    loop 재시도 예외 · 횟수 남음
        P->>M: 백오프 뒤 재호출
        M-->>P: 값 또는 예외
    end
    alt 성공
        P-->>C: 결과 반환
    else 최종 실패 · 복구 가능
        P-->>C: @Recover 결과
    else 최종 실패 · 복구 없음
        P-->>C: 실패 전파
    end
```

그림과 첫 예제는 별도 라이브러리 Spring Retry 2.x(`org.springframework.retry`)를 사용한다. 이 프로젝트는 오픈소스 유지보수를 종료해 저장소가 `spring-attic`으로 옮겨졌다.

- `RetryPolicy`는 예외와 남은 기회를 보고 다시 시도할지 정한다. `SimpleRetryPolicy`는 횟수, `TimeoutRetryPolicy`는 경과 시간을 본다.
- `BackOffPolicy`는 다음 시도까지 얼마나 기다릴지 정한다. 대기 시간을 고정하거나 실패할 때마다 늘릴 수 있다. 여러 요청이 동시에 실패하면 대기에 무작위 편차(지터, jitter)를 더해 다음 호출이 한꺼번에 몰리는 것을 줄인다.
- `@Recover`는 최종 실패를 처리할 복구 메서드를 표시한다. 반환 타입과 원래 인자로 선택하며 첫 `Throwable` 인자는 선택 사항이다.

### 재고 조회가 실패했을 때의 복구

Spring Retry 2.0.13과 AOP를 준비하고 설정 클래스에 `@EnableRetry`를 붙인다. 이 예제의 `Retryable`, `Backoff`, `Recover`는 모두 `org.springframework.retry.annotation` 패키지에 있다.

같은 서비스 빈의 아래 두 메서드 중 `availability()`를 프록시를 통해 한 번 호출했다. 주입받은 `gateway`가 몇 번째 시도까지 `RemoteCallException`을 던지는지만 바꿨다. 예제의 `RemoteCallException`은 `RuntimeException`을 직접 상속한 업무 예외다.

| `gateway`의 시도 결과 | 호출자가 받은 값 |
|---|---|
| 1·2회 실패, 3회 성공 | 세 번째 조회의 `IN_STOCK` |
| 1~4회 모두 실패 | 네 번째 실패 뒤 `@Recover`의 `UNKNOWN` |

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

위 설정으로 네 번 모두 실패하면 시도 사이 대기는 0.5초, 1초, 2초로 총 3.5초다. 외부 호출에 걸린 시간은 별도다.

### Spring Retry와 Framework 7의 시도 횟수와 복구

Framework 7의 `@Retryable`은 `org.springframework.resilience.annotation` 패키지에 있다. `spring-context`·`spring-core`와 AOP를 사용하고 `@EnableResilientMethods`로 활성화한다. 앞 예제의 `@Recover`는 이 재시도에 적용되지 않는다.

같은 동기 메서드가 매번 실패한다고 하자. `maxAttempts`는 첫 호출을 포함한 총횟수이고 `maxRetries`는 첫 호출 뒤 재시도 횟수다.

| 설정 | Spring Retry | Framework 7 |
|---|---|---|
| 기본 총 시도 | 3회 | 4회 |
| 총 3회로 지정 | `maxAttempts`에 3 | `maxRetries`에 2 |
| 끝까지 실패 | 복구 메서드·콜백 가능 | 마지막 원본 예외 전파 |

사용하는 패키지에 따라 실패를 관측하고 복구하는 위치가 달라진다.

- **Spring Retry**(`org.springframework.retry`)는 `RetryListener`로 시도를 관측하고 `@Recover`나 `RecoveryCallback`으로 복구한다. Boot 3에서는 `spring-boot-starter-aop`로 AOP 인프라를 구성할 수 있다.
- **Spring Framework 7**은 애너테이션 재시도를 `MethodRetryEvent`로, 템플릿 재시도를 `RetryListener`로 관측한다. 이 리스너는 `org.springframework.core.retry` 패키지에 있다. 동기 애너테이션 호출이 최종 실패하면 호출자가 복구 정책을 적용한다.

서드파티 조회가 두 번 실패하고 세 번째에 성공했다면 업무 요청 1건에 외부 호출 3회, 재시도 2회다. 대시보드에서도 최종 요청의 성공률과 외부 호출 시도별 실패율은 분모가 다르다. [[Micrometer와 분산 트레이싱 연동#Q. 첫 호출 실패 뒤 두 번 더 시도하면 `@Observed`는 몇 건을 셀까?|전체 요청과 개별 시도의 타이머]]에서 실제 집계를 비교한다.

Framework 7.0.9의 `@ConcurrencyLimit`는 기본적으로 한도 초과 호출을 대기시키며, 7.0.3부터 `policy=REJECT`로 `InvocationRejectedException`을 즉시 발생시킬 수 있다. 타입 수준 제한을 상속하는 메서드들은 같은 프록시 인스턴스의 제한을 공유하고, 메서드에 직접 선언한 제한은 그 메서드의 별도 카운터를 사용한다. JVM 전체나 모든 파드의 전역 제한은 아니다.

### 비동기 반환값에서 실제로 재시도되는 범위

Framework 7.0.9 네이티브 `@Retryable`은 반환 타입에 따라 처리 경계가 다르다. 동기 호출을 비동기로 바꿀 때 애노테이션이 그대로 있다고 같은 장애 복구가 유지되는 것은 아니다.

| 반환 형태 | 장애 후 다시 실행되는 단위 |
|---|---|
| 일반 값 | 메서드 호출 |
| `CompletableFuture` | 이미 반환한 Future의 예외 완료는 재시도하지 않음 |
| `Mono` 또는 `Flux` | 메서드가 반환한 Publisher에 대한 구독 |

외부 쓰기 호출을 실제로 반복한다면 처음과 같은 업무 멱등키를 사용한다. 비동기 작업에서는 구독할 때 새 호출을 만드는지, 기존 작업의 결과만 돌려주는지 확인한다.

같은 `Mono`라도 어떤 단계까지 처리하는지는 어드바이스마다 다르다. `@Observed`가 메서드 반환과 구독 중 어느 시점에 끝나는지는 [[Micrometer와 분산 트레이싱 연동#비동기 반환형에 따른 관측 종료 시점|비동기 반환형별 관측 결과]]에서 비교한다.

#### 두 번 구독했는데 실제 조회는 한 번인 이유

재고 조회 함수 `get()`은 첫 호출에서 실패한 `CompletableFuture`를, 이후 호출에서 성공한 Future를 반환한다. **각 행을 시작할 때 호출 횟수를 0으로 초기화했다.** Framework 7.1.1과 Reactor 3.9.1에서 `@Retryable(maxRetries = 1)`을 붙인 메서드의 반환식만 바꿨다. 호출자는 프록시를 한 번 호출하고 결과를 한 번 구독했다.

```java
@Retryable(maxRetries = 1)
public Mono<String> check(boolean fresh) {
    return fresh ? Mono.fromFuture(() -> get())
                 : Mono.fromFuture(get());
}
```

| 반환식에 넘긴 것 | `get()` 호출 | 최종 결과 |
|---|---:|---|
| 함수 (`true`) | 2회 | 두 번째 조회 성공 |
| 만든 Future (`false`) | 1회 | 재시도 소진 예외 |

두 경우 모두 메서드 본문은 한 번 실행됐고 재시도 연산자는 원본 `Mono`에 두 번 구독했다. 횟수를 초기화하지 않고 `true` 다음에 `false`로 호출하면 이미 세 번째 조회라 `false`도 바로 성공한다.

**재구독이 새 호출로 이어지는지는 `get()`을 실행하는 위치가 결정했다.** `false`인 경로에서 `get()`이 Future를 주기도 전에 예외를 던지면 재구독할 `Mono` 자체를 얻지 못한다. 동기 경로의 마지막 원본 예외와 Reactor가 감싸는 소진 예외도 구분한다.

#### 첫 구독에서 이미 받은 주문은 어떻게 될까?

같은 재시도 설정으로 `Flux<Integer>`를 반환했다. 원본은 구독할 때마다 처음부터 읽는다. 첫 구독은 주문 41번을 보낸 뒤 실패했고 두 번째 구독은 41·42번을 모두 보냈다.

```text
첫 구독     41 → 오류
다시 구독   41 → 42 → 완료
호출자 수신 41 → 41 → 42
```

메서드 본문은 한 번만 실행됐지만 호출자의 `collectList()`에는 41번이 두 번 담겼다. 이미 전달한 항목은 재구독으로 취소되지 않는다. 주문별로 쓰기를 실행한다면 처리한 ID를 확인하거나 마지막 처리 위치부터 이어 읽을 수 있게 설계한다.

## 실무 관점
- HTTP 클라이언트의 자동 재시도는 중복 실행이 안전하거나 앞선 시도가 적용되지 않았음을 확인할 수 있는 요청에 한정한다. 처리 여부가 불명확한 결제·주문에는 멱등키와 처리 결과 조회를 함께 설계한다.
- `429`·`503` 응답에 `Retry-After`가 있으면 대기 시간이 남은 예산에 들어오는지 확인한다. 상태 코드·타임아웃별 재시도 조건은 [[HTTP 호출 타임아웃과 재시도 예산]]을 참고한다.
- **서킷 브레이커** — 외부 서비스의 장애가 지속되면 재시도까지 더해져 호출이 몰린다. 회로를 열어 호출을 차단했다면 이 거부를 다시 시도하지 않도록 예외 분류를 확인한다.

### 재시도마다 새 트랜잭션이 필요한 경우

이미 롤백만 가능한 상태(`rollback-only`)라면 같은 트랜잭션에서 조회와 변경을 반복해도 커밋할 수 없다. 커밋할 때 난 오류까지 재시도하려면 [[Advice 종류와 실행 순서|재시도 어드바이스가 트랜잭션의 시작부터 커밋까지 감싸는지]] 확인한다.

```text
시도 1  시작 → 조회·변경 → 롤백
        대기
시도 2  시작 → 다시 조회 → 변경 → 커밋
```

바깥 트랜잭션이 없으면 다른 빈의 `REQUIRED` 메서드를 호출할 때마다 새 트랜잭션을 열 수 있다. 이미 바깥 트랜잭션이 있다면 `REQUIRES_NEW`의 독립 커밋과 [[트랜잭션 전파와 격리#안쪽 트랜잭션에서 커넥션을 빌릴 수 있는가?|추가 연결을 얻을 수 있는지]]도 확인한다. [[트랜잭션 전파와 격리#UPDATE가 한 행을 바꿨는데 커밋에서 실패했다면|두 창고의 동시 출고]]처럼 같은 DB 오류도 UPDATE 중에 났는지 커밋 중에 났는지에 따라 Spring 예외가 달라질 수 있다.

## 심화 Q&A

### Q. 왜 같은 빈에서 직접 호출하면 한 번만 실행될까?
기본 프록시 모드에서 `this.availability()`는 재시도 프록시를 통과하지 않는다. [[#재고 조회가 실패했을 때의 복구|재고 조회]]가 첫 호출에서 예외를 던지면 그 자리에서 호출자에게 전달된다. 재고 조회를 다른 빈으로 분리하고 주입받은 빈을 통해 호출하면 재시도와 복구가 적용된다.

### Q. `timeout=100`이면 호출이 100ms 안에 끝날까?
반환형에 따라 100ms가 지나도 성공할 수 있다. Framework 7.1.1에서 `@Retryable(maxRetries = 1, delay = 20, timeout = 100)`을 붙였다. 시간 단위는 ms다.

- **동기 호출**은 이미 시작한 작업을 강제로 끊지 않는다. 첫 호출이 130ms 뒤 성공하면 그 값을 받았고, 같은 시간이 걸린 뒤 실패하면 두 번째 호출 없이 원래 예외를 받았다.
- `Mono`와 `Flux`는 재시도 연산자를 적용한 뒤 `timeout`으로 감싼다. Reactor 3.9.1의 가상 시계로 구독 시점부터 경과 시간을 밀리초(ms)로 쟀다.

```text
Mono
  0  구독
 60  첫 시도 실패
 80  재구독
100  시간 초과
     두 번째 결과는 120에 나올 예정

Flux
  0  구독
 60  주문 41 → 다음 기한 160
120  주문 42 → 완료
```

`Mono`는 20ms 대기와 재구독이 끝나도 첫 구독에서 시작한 기한을 유지했다. `Flux`는 **항목을 받은 시점부터** 다음 신호를 기다린다. 주문 42를 180ms에 보내도록 바꾸면 160ms에 시간 초과가 났고 원본 구독은 한 번뿐이었다.

Spring Retry 2.0.13의 `TimeoutRetryPolicy`도 후속 시도를 허용할지 판단한다. 호출 자체의 제한은 [[HTTP 호출 타임아웃과 재시도 예산|각 I/O와 상위 요청에 남은 시간]]을 기준으로 별도 설정한다.

### Q. 서킷 브레이커가 시도마다 실패를 셀까?
서킷 브레이커가 개별 시도를 감싸면 실패할 때마다 센다. 재고 조회가 두 번 실패한 뒤 성공하면 실패 2건과 성공 1건이다. 재시도 전체를 감싸면 성공 1건이다. [[서킷 브레이커와 장애 격리#Q. 재시도와 서킷 브레이커를 함께 쓸 때 주의할 점은?|Resilience4j의 적용 순서]]를 확인하고 회로가 열려 거부된 요청은 재시도에서 제외한다.

### Q. 재시도에서 제외한 예외도 `@Recover`로 복구할까?
Spring Retry 2.0.13에서 재시도를 건너뛰어도 일치하는 복구 메서드를 찾으면 호출한다. 반환 타입과 원래 인자를 확인하고, 예외 인자가 있으면 해당 예외 계층에 더 가까운 메서드를 찾는다. 예외 인자가 없는 기본 복구 메서드도 지원한다.

[[#재고 조회가 실패했을 때의 복구|재고 조회 예제]]에서 `gateway`가 첫 시도에 `IllegalArgumentException`을 던지도록 했다. `retryFor`에 지정한 타입과 달라 세 경우 모두 조회는 1회로 끝났다.

- 원래 `fallback`은 이 예외를 받지 못했다. 호출자는 원인을 담은 `ExhaustedRetryException`을 받았다.
- `fallback`의 인자만 `RuntimeException`으로 넓히자 `UNKNOWN`이 반환됐다.
- 원래 설정의 `@Retryable`에 `notRecoverable = IllegalArgumentException.class`를 추가하자 원래 예외가 그대로 전달됐다.

입력 오류를 일시적인 재고 조회 실패로 처리하지 않으려면 재시도 대상과 복구 대상 양쪽을 확인한다.

### Q. `RetryTemplate`에서 세 번 실패하면 어떤 예외를 받을까?
Framework 7.1.1의 `org.springframework.core.retry.RetryTemplate`에서 `execute()`와 `invoke()`가 전달하는 예외가 다르다. `maxRetries(2)`로 설정하고 시도마다 `IllegalStateException`을 던졌다. 메시지는 순서대로 `error1`, `error2`, `error3`이다.

- `execute()`는 체크 예외 `RetryException`을 던졌다. `getRetryCount()`는 2였고 `getExceptions()`에는 첫 시도부터 예외가 3건 담겼다. 마지막 원인은 `error3`였다.
- `invoke()`는 `error3`를 담은 `IllegalStateException`을 그대로 던졌다. 마지막 원인이 런타임 예외나 `Error`이면 그 원인을 다시 던진다.

Framework 7.1은 성공·실패 콜백에 `RetryState`를 받는 오버로드를 추가했다. 기본 구현이 이전 시그니처에 위임하므로 기존 리스너도 호출된다. 최초 시도까지 보려면 `onRetryableExecution`을 사용한다.

### Q. 재시도와 다른 정책을 함께 적용하려면 무엇을 고를까?
외부 재고 조회에 서킷 브레이커와 재시도를 함께 걸고 싶다면 Resilience4j의 데코레이터로 두 정책의 순서를 정할 수 있다. Spring Framework 7에서 특정 빈의 메서드에 재시도와 동시성 제한만 필요하면 `@Retryable`과 `@ConcurrencyLimit`을 검토한다. 기존 Spring Retry 코드가 `@Recover`로 대체값을 반환한다면 그 동작을 옮길 위치도 정해야 한다.

### Q. Framework 7로 옮겨 총 4회를 유지하면 복구 결과도 같을까?
시도 횟수가 같아도 Spring Retry의 `@Recover`가 돌려주던 `UNKNOWN`은 자동으로 따라오지 않는다. [[#재고 조회가 실패했을 때의 복구|재고 조회 예제]]의 `maxAttempts=4`를 Framework의 `maxRetries=3`으로 바꿨다. 같은 재고 조회가 계속 실패하도록 두고 **호출 횟수 → 최종 결과 → 기록된 이벤트**를 비교했다.

| 프록시 구성 | 조회 본문 실행 | 호출자가 받은 결과 |
|---|---:|---|
| Spring Retry 2.0.13 | 4회 | `UNKNOWN` |
| Framework 7.1.0 | 4회 | 마지막 조회 예외 |

Spring Retry의 `onError` 콜백은 4회 호출됐다. Framework의 애너테이션 경로에서는 실패한 시도의 `MethodRetryEvent`가 4건, `isRetryAborted()`가 참인 소진 이벤트가 1건 기록됐다. 외부 호출 실패를 셀 때는 시도 이벤트와 소진 이벤트를 구분한다. `RetryTemplate`을 직접 실행한다면 Framework의 `RetryListener`에서 관찰한다.

### Q. `@ConcurrencyLimit(1)`이면 활성 `Mono` 구독도 하나일까?
활성 구독은 두 개 이상일 수 있다. Framework 7.0.9·7.1.1에서 제한은 메서드가 반환할 때 풀린다. 7.1.1에서 `@ConcurrencyLimit(1)`을 붙인 메서드가 구독 후 끝나지 않는 `Mono`를 반환하도록 했다.

1. 첫 호출의 반환값을 구독했다. 활성 구독은 1개다.
2. 첫 구독이 끝나기 전에 같은 메서드의 반환값을 한 번 더 구독했다. 활성 구독은 **2개**가 됐다.
3. 두 구독을 취소하자 활성 구독은 0개가 됐다.

구독 중인 외부 호출을 한 개로 제한하려면 구독부터 종료·취소까지 동시 실행 수를 관리한다. 기본 `BLOCK` 정책으로 이벤트 루프를 대기시키지 않도록 한다.

## 관련 개념
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [Advice 종류와 실행 순서](../AOP/Advice%20종류와%20실행%20순서.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [트랜잭션 전파와 격리](../데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [HTTP 호출 타임아웃과 재시도 예산](../웹%20심화/HTTP%20호출%20타임아웃과%20재시도%20예산.md)
- [Bulkhead 패턴](../../시스템%20설계/안정성%20패턴/Bulkhead%20패턴.md) — 일시 실패 뒤 다시 부를 횟수와 동시에 진행시킬 호출 수를 따로 제한한다.

## 참고 자료

Spring Retry 2.0.13과 Spring Framework 7.0.9·7.1.0·7.1.1의 회복탄력성 API를 다룬다. 메서드가 반환할 때 동시성 제한을 해제하는 예제는 Framework 7.0.9·7.1.1 기준이다.

### Spring Retry의 재시도와 복구

- [Spring Retry 저장소](https://github.com/spring-attic/spring-retry) — Spring Retry의 유지보수 상태와 Retry/Recover 계약.
- [Spring Retry 2.0.13의 Retryable](https://raw.githubusercontent.com/spring-attic/spring-retry/v2.0.13/src/main/java/org/springframework/retry/annotation/Retryable.java) · [Framework 7.1.1의 Retryable](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/resilience/annotation/Retryable.java) — 서로 다른 패키지와 시도 횟수 설정, Spring Retry에서 `notRecoverable`로 복구를 제외하는 조건.
- [Recover — Spring Retry 2.0.13](https://raw.githubusercontent.com/spring-attic/spring-retry/v2.0.13/src/main/java/org/springframework/retry/annotation/Recover.java) — 복구 메서드의 선택적 Throwable 인자.
- [Recovery handler — Spring Retry 2.0.13](https://raw.githubusercontent.com/spring-attic/spring-retry/v2.0.13/src/main/java/org/springframework/retry/annotation/RecoverAnnotationRecoveryHandler.java) — 복구 메서드 미발견 시 예외.
- [TimeoutRetryPolicy 소스](https://raw.githubusercontent.com/spring-attic/spring-retry/v2.0.13/src/main/java/org/springframework/retry/policy/TimeoutRetryPolicy.java) — 후속 시도 허용 시간과 현재 호출 제한의 구분.

### Framework 7의 재시도와 비동기 결과

- [Resilience Features — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/resilience.adoc) — 동기 재시도 소진, `maxRetries`, 리액티브 반환 적응과 `RetryTemplate`의 예외 계약.
- [RetryTemplate 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java/org/springframework/core/retry/RetryTemplate.java) · [RetryException](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java/org/springframework/core/retry/RetryException.java) — 동기 호출의 시간 제한 검사, 소진 시 전달할 예외와 실패 목록.
- [RetryListener 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-core/src/main/java/org/springframework/core/retry/RetryListener.java) — RetryState를 받는 재시도 성공·실패 콜백과 기본 위임.
- [AbstractRetryInterceptor 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/resilience/retry/AbstractRetryInterceptor.java) — Future 제외, Publisher 생성·재구독 위치와 동기 예외 경계.
- [Reactor 3.9.1 Flux](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Flux.java) — `retryWhen()`의 원본 재구독과 `timeout()`이 기다리는 신호 간격.
- [Reactor 3.9.1 Mono](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java) — `fromFuture()`의 직접 전달과 구독별 함수 호출.
- [재시도 이벤트 발행 소스 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/resilience/retry/AbstractRetryInterceptor.java) · [7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/resilience/retry/AbstractRetryInterceptor.java) — 리액티브 반환에서 재구독과 시간 제한을 적용하는 순서, 시도 실패·소진 이벤트와 마지막 예외 전달.

### 동시성 제한과 복원력 도구

- [ConcurrencyLimit API 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/resilience/annotation/ConcurrencyLimit.html) — 타입·메서드 제한 범위와 7.0.3 이후 REJECT.
- [ConcurrencyLimitBeanPostProcessor 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/resilience/annotation/ConcurrencyLimitBeanPostProcessor.java) — 프록시별 카운터와 인터셉터 선택.
- [ConcurrencyThrottleInterceptor 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-aop/src/main/java/org/springframework/aop/interceptor/ConcurrencyThrottleInterceptor.java) — 메서드 반환 시 카운터 해제.
- [ConcurrencyThrottleInterceptor 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/interceptor/ConcurrencyThrottleInterceptor.java) — 메서드 호출 종료 후 동시 실행 수 차감.
- [Resilience4j Introduction](https://resilience4j.readme.io/docs/getting-started) — 데코레이터로 재시도와 서킷 브레이커를 조합하는 방법.

### HTTP 재시도 조건과 대기 시간

- [RFC 9110 §9.2.2·§10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html) — 멱등성과 자동 재시도 조건, Retry-After.
- [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) — 429와 Retry-After.
