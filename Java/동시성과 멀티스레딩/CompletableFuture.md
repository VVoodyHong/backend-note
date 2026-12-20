---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "completablefuture", "async", "concurrency", "java8"]
updated: 2026-12-20
---

# CompletableFuture

## 핵심 정의
`CompletableFuture<T>`는 나중에 도착하는 결과에 다음 작업을 연결하는 Java 8 API다. 예를 들어 사용자 조회가 끝난 뒤 이름을 꺼낼 수 있고, 별도로 시작한 두 조회가 모두 끝나면 [[#Q. `allOf()`로 기다린 결과를 입력 순서대로 모으려면?|입력 순서대로 결과를 모을 수도 있다]].

`CompletionStage`는 이런 단계의 연결을 표현한다. `thenApply`로 앞 단계의 결과를 변환할 수 있다. [[#주요 메서드|조회한 이름의 양끝 공백을 지우는 예]]가 그렇다. 성공과 실패를 모두 처리하려면 `handle`을 쓴다.

## 동작 원리 / 구조

### Future의 타임아웃과 공급자 작업 종료

`supplyAsync()`에 넘겨 결과를 만드는 작업을 **공급자**라고 하자. 공급자가 이미 실행 중일 때 호출자가 `orTimeout(100, TimeUnit.MILLISECONDS)`으로 100ms 한도를 정한다. 이 예에서는 시간 초과로 Future의 실패가 먼저 확정되고 공급자가 나중에 값을 반환한다.

```mermaid
---
config:
  sequence:
    messageMargin: 20
    noteMargin: 5
    mirrorActors: false
---
sequenceDiagram
    accTitle: 100ms 시간 초과와 공급자 종료
    accDescr: 공급자가 실행 중일 때 Future가 TimeoutException으로 완료되고, join은 CompletionException을 던진다. 공급자가 나중에 값을 반환해도 Future의 실패 결과는 유지된다.
    participant C as 호출자
    participant F as CompletableFuture
    participant W as 공급자
    Note over W: 작업 시작
    C->>F: orTimeout으로 100ms 설정
    C->>F: join으로 결과 대기
    Note over F: TimeoutException으로 완료
    F-->>C: CompletionException 던짐
    W-->>F: 계속 실행한 뒤 값 반환
    Note over F: 시간 초과 결과 유지
```

`join()`이 시간 초과를 관찰한 뒤에도 공급자는 계속 실행할 수 있다. Java 9부터 `orTimeout()`은 시간 초과로 예외 완료하고, `completeOnTimeout()`은 같은 상황에 지정한 값으로 완료한다. 진행 중인 I/O까지 중단해야 하면 해당 클라이언트의 타임아웃과 [[인터럽트와 작업 취소#비동기 HTTP 요청을 취소하면|HTTP 교환에 중단 신호를 보내는 조건]]을 함께 확인한다.

동시 작업을 허가증으로 제한했다면 [[Semaphore와 CountDownLatch와 CyclicBarrier#비동기 작업에서는 실제 자원 사용 수명에 맞춰 반환한다|공급자가 자원을 다 쓴 뒤에 허가증을 돌려준다]]. 여러 요청이 한 조회를 공유한다면 [[#공유 결과와 호출자별 타임아웃|한 요청의 시간 제한이 다른 요청에도 적용되는지]] 확인한다.

### 주요 메서드

문자열 `" han "`에서 양끝 공백을 떼고 대문자로 바꾼다. Java 21 이상 JShell에서 실행하면 `HAN`이 출력된다. `Async`가 붙은 단계는 지정한 실행기에 위임한다.

```java
try (var worker = Executors.newSingleThreadExecutor()) {
    CompletableFuture<String> user =
        CompletableFuture.supplyAsync(() -> " han ", worker);
    var name = user.thenApply(String::strip)
        .thenApplyAsync(s -> s.toUpperCase(Locale.ROOT), worker)
        .exceptionally(failure -> "UNKNOWN");
    System.out.println(name.join()); // HAN
}
```

첫 단계의 람다를 `() -> { throw new IllegalStateException(); }`로 바꾸면 [[#Q. 예외가 난 뒤 `thenApply`는 언제 다시 실행되는가?|두 문자열 변환을 건너뛰고]] `UNKNOWN`을 출력한다. `join()`은 복구까지 끝난 결과를 읽는다.

#### 조회 함수가 다시 Future를 돌려준다면 어디까지 기다릴까?

ID 1은 이미 준비됐고 이름은 아직 모른다. 두 조합이 같은 시점에 이름을 받도록 `loadName`이 매번 같은 `pendingName`을 돌려주게 했다.

```java
var userId = CompletableFuture.completedFuture(1L);
var pendingName = new CompletableFuture<String>();
java.util.function.Function<Long, CompletableFuture<String>> loadName =
    id -> pendingName;

var nested = userId.thenApply(loadName);
var chained = userId.thenCompose(loadName);
System.out.println(nested.isDone());  // true: 이름을 돌려줄 Future까지 도착
System.out.println(chained.isDone()); // false: 이름을 계속 기다림

pendingName.complete("수진");
System.out.println(nested.join().join()); // 수진
System.out.println(chained.join());       // 수진
```

`nested`는 `pendingName`을 받으면 완료된다. 첫 `join()`은 그 Future를 꺼내고, 두 번째 `join()`이 이름을 기다린다. `chained`는 이름이 도착해야 정상 완료되므로 `join()` 한 번이면 된다.

이 예에서 `loadName`은 **두 번** 호출된다. 매번 HTTP 요청을 시작하는 함수라면 같은 ID로 요청도 두 번 보낸다. 이미 시작한 요청을 공유하고 싶다면 그 Future를 보관해 두고 각 단계를 연결한다.

문자열 변환 예제에서 `thenApplyAsync`에 넘긴 `worker`를 `Runnable::run`으로 바꾸면 [[#Q. `thenApplyAsync`도 콜백을 등록한 스레드에서 실행될 수 있는가?|실행기가 작업을 받은 스레드]]에서 대문자로 변환한다. `Async`가 붙어도 별도 스레드로 넘어간다는 보장은 없다.

| 메서드 | 다음 단계로 넘기는 결과 |
|---|---|
| `supplyAsync` / `runAsync` | 작업 성공 시 공급한 값 / `Void` 타입의 `null` |
| `thenApply` | 성공 값을 함수로 변환한 값 |
| `thenCompose` | 함수가 반환한 다음 단계의 결과 |
| `thenCombine` | 둘 다 성공하면 두 값을 결합한 결과 |
| `allOf` / `anyOf` | 전체 완료(`Void`) / 먼저 끝난 단계의 값 또는 예외 |
| `exceptionally` | 성공 값은 유지하고 실패하면 대체 값 |
| `handle` | 성공·실패를 처리한 새 결과 |
| `whenComplete` | 원래 결과를 관찰한다. 원본과 콜백이 모두 실패하면 원본의 실패가 우선한다. |

### 조합 결과와 실제 작업 종료
아직 끝나지 않은 A·B에 `allOf(A, B)`와 `anyOf(A, B)`를 각각 연결한다. 같은 두 입력에서 A가 먼저 실패하고 B가 나중에 값 2를 반환하면 다음과 같다.

| 사건 직후 | `allOf` | `anyOf` |
|---|---|---|
| A 실패, B 진행 중 | B를 기다림 | A의 실패로 완료 |
| B가 2를 반환 | A의 실패로 완료 | 먼저 정해진 실패 유지 |

두 조합 모두 진행 중인 B를 그대로 둔다. 같은 A·B를 Reactor의 `Mono.zip`으로 조합하고 둘 다 구독한 뒤 A를 실패시키면, 조합은 즉시 실패하고 B의 구독에 취소 신호를 보낸다. [[Spring WebFlux와 리액티브 스트림#Q. `Mono.zip()`에서 재고 조회가 실패하면 다른 조회는?|한 소스가 비거나 실패할 때 zip의 동작]]에서 구독 시점에 따른 차이도 볼 수 있다.

입력이 하나도 없으면 `allOf()`는 `null`로 정상 완료하고 `anyOf()`는 미완료 상태다.

`A.applyToEither(B, n -> n + 1)`의 연결 시점만 바꿨다. 두 경우 모두 B가 `2`로 완료한 뒤 A가 실패했다. JBR 25와 Oracle JDK 27에서 다음과 같이 관찰했다.

| 연결 시점 | 조합 결과 | 함수 호출 |
|---|---|---:|
| A·B 모두 미완료 | B가 끝나자 `3`으로 완료 | 1회 |
| A·B 모두 완료 | A의 예외로 완료 | 0회 |

첫 행에서는 A가 나중에 실패해도 이미 확정된 `3`이 유지됐다. OpenJDK 25·27에서 두 입력이 이미 완료된 뒤 조합하면 `applyToEither`를 호출한 쪽인 A의 결과를 먼저 본다. `CompletionStage`는 입력 하나가 실패했을 때 다른 쪽의 성공을 기다린다고 보장하지 않는다.

기본 `CompletableFuture`의 `cancel(true)`는 Future를 취소 상태로 완료한다. `mayInterruptIfRunning` 인자를 무시하므로 이미 시작한 공급자 작업은 계속 실행될 수 있다.

JDK 기본 `HttpClient.sendAsync()`가 반환한 Future의 `cancel(true)`는 HTTP 교환 취소도 시도한다. 실제 취소 시점과 서버에서 시작한 작업의 종료는 클라이언트와 서버의 동작에 달려 있다.

원본을 취소하면 그때까지 기다리던 `thenApply`는 함수를 건너뛴다. Java 21 이상 JShell에서 두 단계가 남긴 상태를 비교할 수 있다.

```java
var original = new CompletableFuture<Integer>();
var next = original.thenApply(n -> n + 1);
original.cancel(false);
System.out.println(original.state()); // CANCELLED
System.out.println(next.state());     // FAILED
```

`original.join()`은 `CancellationException`을 던진다. `next.join()`은 그 취소를 원인으로 담은 `CompletionException`을 던진다. `next.isCancelled()`는 `false`이므로 체인의 실패를 기록할 때는 예외 원인도 살핀다.

### 공유 결과와 호출자별 타임아웃
`orTimeout()`과 `completeOnTimeout()`은 타임아웃을 호출 대상에 등록하고 그 Future를 반환한다(Java SE 25). 하나의 조회 Future를 공유할 때 한 요청이 짧은 타임아웃을 붙이면 다른 요청도 그 실패나 대체 값을 볼 수 있다. 호출자별 대기 정책은 `shared.copy().orTimeout(timeout, unit)`처럼 복사본에 적용한다.

같은 이름 조회에 100ms 한도를 둔 호출만 시간 초과로 끝나는 경우다. 예제에서는 공유 조회를 직접 완료해 타임아웃 직후의 상태를 확인한다.

```java
var shared = new CompletableFuture<String>();
var shortWait = shared.copy().orTimeout(
    100, TimeUnit.MILLISECONDS);
try {
    shortWait.join();
} catch (CompletionException e) {
    var type = e.getCause().getClass();
    System.out.println(type.getSimpleName());
}
System.out.println(shared.isDone()); // false
shared.complete("수진");
System.out.println(shared.join());   // 수진
```

첫 출력은 `TimeoutException`이다. `shortWait`은 이 실패로 끝났지만 공유 조회를 기다리던 다른 호출자는 나중에 `"수진"`을 받을 수 있다. 현재 스레드의 대기에만 시간 제한이 필요하면 `shared.get(timeout, unit)`으로 기다릴 수 있다.

#### 큐에서 기다리던 중에 시간 제한이 지나면

한 스레드짜리 풀을 다른 작업으로 막아 두고, 카운터를 `0`에서 `1`로 올리는 `supplyAsync`를 제출했다. 40ms 제한이 만료된 것을 먼저 확인하고 워커를 풀었다. JBR 25와 Oracle JDK 27의 결과는 같았다.

- 원본에 `orTimeout`을 걸면 원본이 이미 예외로 완료돼 워커가 `Supplier` 호출을 건너뛰었다. 카운터는 `0`이다.
- `copy()`에만 걸면 원본은 미완료 상태라 워커가 `Supplier`를 호출했다. 카운터는 `1`이다.

OpenJDK의 `AsyncSupply.run()`이 호출 직전에 원본의 완료 여부를 검사한다. 이 검사를 이미 지나 실행 중인 작업을 시간 초과가 멈춰 주지는 않는다.

복사본을 만들고 원본을 취소하면 어떨까? 아직 완료되지 않은 새 `shared`와 `copy = shared.copy()`를 준비하고 `shared.cancel(true)`를 호출했다. JBR 25와 Oracle JDK 27에서 다음 결과를 얻었다.

```text
원본   isCancelled() → true
  join → CancellationException

복사본 isCancelled() → false
  join → CompletionException
  원인 → CancellationException
```

복사본은 원본의 취소를 원인으로 **예외 완료**됐다. `isCancelled()`만으로 정상·실패를 나눌 수 없다. 호출자에게 조합 API를 제공하려면 `minimalCompletionStage()`를 반환할 수 있다. 이 뷰의 `toCompletableFuture()`가 돌려준 객체는 호출자가 직접 완료해도 생산자의 원본과 독립적이다.

OpenJDK 25·27에서 `orTimeout()`의 제한 시간이 먼저 지나면 공통 풀의 지연 스케줄러가 Future를 완료한다. 동기 `whenComplete()` 콜백도 여기서 실행될 수 있다.

이 콜백이 블로킹되면 다른 타임아웃 처리와 `delayedExecutor()`의 작업 제출이 밀릴 수 있다. 긴 후속 작업은 `whenCompleteAsync(..., executor)`로 분리한다.

## 실무 관점
- **두 호출을 겹쳐서 실행하려면** 각각 먼저 시작한 다음 `thenCombine`으로 두 결과를 합치거나 `allOf`로 전체 완료를 기다린다. 첫 입력을 만들면서 호출 스레드가 응답까지 기다리면 두 번째 요청은 그만큼 늦어진다.
- JDBC 대기로 [[#Q. 짧은 계산도 공통 풀에서 밀릴 수 있을까?|같은 공통 풀을 쓰는 계산도 지연되면]] 블로킹 호출을 별도 실행기로 분리한다. DB 연결 수처럼 실제 자원이 감당할 동시 요청 수도 함께 정한다.
- **실패는 Future에 기록된다.** 체인 안에서는 `exceptionally`·`handle`로 처리한다. 대기하는 호출자는 `join()`의 `CompletionException`, `get()`의 `ExecutionException`을 확인한다. 취소된 Future에서는 둘 다 `CancellationException`을 던진다. 인터럽트로 대기를 중단하려면 `InterruptedException`을 선언하는 `get()`을 쓴다.
- Spring MVC 컨트롤러가 미완료 Future를 반환하면 서블릿 요청 스레드를 먼저 돌려줄 수 있다. 그 뒤 조회가 어느 스레드에서 실행되는지는 Future를 만든 코드가 정한다. WebFlux 이벤트 루프에서도 블로킹 호출의 실행 위치를 확인한다.

## 심화 Q&A

### Q. `thenApplyAsync`도 콜백을 등록한 스레드에서 실행될 수 있는가?
실행기가 제출받은 작업을 직접 실행한다면 가능하다. `main`에서 콜백을 등록하고 콜백이 현재 스레드 이름을 반환하게 했다. JBR 25와 Oracle JDK 27에서 확인한 결과다.

| 등록한 단계 | 등록 시점과 실행기 | 관찰한 스레드 |
|---|---|---|
| `thenApply` | 원본 완료 후 | `main` |
| `thenApply` | 등록 후 워커가 원본 완료 | `worker` |
| `thenApplyAsync` | 완료 후 직접 실행기 | `main` |
| `thenApplyAsync` | 완료 후 단일 워커 풀 | `worker` |

앞 두 행은 가능한 실행 예다. 비동기 실행기를 지정하지 않은 `thenApply`에서는 원본을 완료한 스레드나 완료 메서드를 호출한 다른 스레드가 콜백을 수행할 수 있다.

`thenApplyAsync`에서 큐 크기를 제한하고 [[ExecutorService와 스레드 풀#Q. `CallerRunsPolicy`가 배압 제어 수단으로 동작하는 원리는 무엇인가?|CallerRunsPolicy를 설정한 풀]]을 쓴다면 포화 시 제출자가 직접 실행할 수 있다. 이벤트 루프에서 오래 걸리는 작업을 분리하려면 거부 정책도 확인한다.

### Q. `allOf()`로 기다린 결과를 입력 순서대로 모으려면?

모두 성공하면 원래 `List<CompletableFuture<T>>` 순서대로 `join()`해 `List<T>`로 모은다. `allOf()`는 서로 다른 타입의 작업도 받을 수 있지만 반환값은 완료를 알리는 `CompletableFuture<Void>`다.

Java 16 이상 기본 JShell에서 두 이름을 **입력과 반대 순서**로 완료한다. 두 번째 이름만 준비됐을 때는 결과가 아직 없고, 둘 다 준비되면 목록의 첫 번째 이름부터 출력된다.

```java
var first = new CompletableFuture<String>();
var second = new CompletableFuture<String>();
var futures = new ArrayList<>(List.of(first, second));
var inputs = List.copyOf(futures);
var all = CompletableFuture.allOf(inputs.toArray(CompletableFuture[]::new));
var result = all.thenApply(ignored -> inputs.stream()
    .map(CompletableFuture::join)
    .toList());

second.complete("지수");
System.out.println(result.isDone()); // false
first.complete("수진");
System.out.println(result.join());   // [수진, 지수]
```

`List.copyOf`로 조합 시점의 목록을 고정하면 `allOf`가 기다린 작업에서 `thenApply`가 값을 읽는다.

두 곳 모두 가변 목록 `futures`를 쓴다고 하자. 조합 직후 두 번째 항목을 새 Future로 바꾸면 `allOf`는 원래 `second`를 기다리지만 `thenApply`는 새 Future에서 값을 읽는다.

조합 결과가 예외이면 위 `thenApply`도 건너뛴다. 성공과 실패를 함께 수집하려면 입력별 `handle()`에서 두 결과를 값으로 변환한 다음 그 Future들을 조합한다.

### Q. 예외가 난 뒤 `thenApply`는 언제 다시 실행되는가?
`exceptionally`나 `handle`이 정상 값을 반환하면 **그 뒤에 연결한** `thenApply`가 실행된다. 앞 단계의 실패로 이미 건너뛴 `thenApply`·`thenAccept`·`thenCompose` 콜백을 다시 실행하지는 않는다.

기본 JShell에서 아래 중괄호까지 함께 실행한다. 실패한 결과에 `+9`와 `+1`을 차례로 연결하고, 그 사이에서 `4`로 복구한다. 앞서 이름 목록으로 쓴 `result`는 그대로 남는다.

```java
{
    var failed = CompletableFuture.<Integer>failedFuture(
            new IllegalStateException());
    int recovered = failed.thenApply(n -> n + 9)
            .exceptionally(error -> 4)
            .thenApply(n -> n + 1)
            .join();
    System.out.println(recovered);
}
```

`+9`는 건너뛰고, 복구 뒤 `+1`을 적용해 `5`를 출력한다. `whenComplete`로 실패를 기록만 하면 다음 단계도 실패한다. 원본과 `whenComplete`가 모두 실패하면 원본 예외가 우선한다. 원본이 성공했다면 콜백이 던진 예외로 다음 단계가 실패한다.

### Q. 짧은 계산도 공통 풀에서 밀릴 수 있을까?
기본 비동기 메서드와 병렬 스트림이 `ForkJoinPool.commonPool()`을 함께 쓰면 오래 기다리는 JDBC 호출이 워커를 점유해 짧은 계산까지 밀릴 수 있다. 실행기를 명시하면 워커를 분리할 수 있다. 하위 클래스에서는 인스턴스 메서드의 기본 실행기를 재정의할 수도 있다.

Java 21은 공통 풀 병렬성이 2 미만이면 비동기 작업마다 스레드를 만들 수 있었다. OpenJDK 25·27은 병렬성이 1이어도 공통 풀을 쓰고, 시작 시 0으로 지정하면 `CompletableFuture` 초기화 과정에서 목표가 2로 바뀔 수 있다.

이 풀을 공유하는 병렬 스트림은 목표 병렬성이 1이어도 [[Stream API#병렬 스트림|워커 외에 호출자도 일을 나눠 맡을 수 있다]].

### Q. 가상 스레드는 어느 단계에서 쓸까?
블로킹 콜백을 실행할 비동기 단계에 가상 스레드 실행기를 지정한다. 앞의 `thenApply`처럼 실행기를 지정하지 않은 단계까지 같은 스레드에서 실행된다는 보장은 없다.

## 관련 개념
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md)
- [가상 스레드](가상%20스레드.md)
- [Fork-Join 프레임워크](Fork-Join%20프레임워크.md) — 병렬 스트림이 공용 풀을 차지하면 `supplyAsync()` 작업은 언제 시작할 수 있을까?

## 참고 자료

### 완료 결과와 실패 처리

- [Java SE 25 CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — 실행 정책, 완료 조합, `get`·`join`의 실패와 취소, `copy`와 Java 9 타임아웃.
- [Java SE 27 CompletableFuture](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — `allOf`·`anyOf`, `minimalCompletionStage`와 `toCompletableFuture`, 취소와 타임아웃.
- [Java SE 25 CompletionStage](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletionStage.html) — 정상 콜백의 실행 조건, `exceptionally`의 복구, `applyToEither`의 실패 완료 가능성과 `whenComplete` 예외 우선순위.
- [OpenJDK 25 `OrApply`·`orApplyStage`](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L1577-L1627) — 이미 완료된 입력에서 확인하는 순서와 예외 전달.
- [Reactor Core 3.8.7 Mono](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Mono.html) — `zip` 입력 하나가 실패하거나 비었을 때 다른 구독에 보내는 취소 신호.

### 시간 초과와 작업 종료

- OpenJDK [25](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L1772-L1801)·[27](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L1772-L1801)의 `AsyncSupply.run()` — `Supplier`를 호출하기 전 원본 완료 여부 검사.
- OpenJDK 27 CompletableFuture의 [`OrApply`·`orApplyStage`](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L1577-L1627) · [`arrangeTimeout`](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L2845-L2857) · [`DelayedExecutor`](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L2938-L2951) — 완료 결과의 확인 순서와 시간 제한·지연 실행에 쓰는 스케줄러.
- [OpenJDK 27 DelayScheduler 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/DelayScheduler.java) — 지연 스케줄러에서 즉시 처리할 작업의 실행 경로.
- [Java SE 27 HttpClient.sendAsync](https://docs.oracle.com/en/java/javase/27/docs/api/java.net.http/java/net/http/HttpClient.html#sendAsync(java.net.http.HttpRequest,java.net.http.HttpResponse.BodyHandler,java.net.http.HttpResponse.PushPromiseHandler)) — JDK 기본 클라이언트가 반환하는 Future의 HTTP 교환 취소 범위.

### 콜백을 실행하는 스레드

- [Java SE 25 Executor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executor.html) — 직접 실행을 허용하는 Executor 계약.
- [Java SE 25 ThreadPoolExecutor.CallerRunsPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.CallerRunsPolicy.html) — 포화 시 호출 스레드 실행과 종료 후 작업 폐기.
- [Java SE 25 ForkJoinPool](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html) — 공통 풀 병렬성·블로킹 보상.
- [Java SE 21 CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — 공통 풀 병렬성이 낮을 때의 Java 21 실행 정책.
- [JDK 25 Release Notes: Updates to ForkJoinPool and CompletableFuture](https://www.oracle.com/java/technologies/javase/25-relnote-issues.html) — JDK-8319447로 바뀐 공통 풀 사용 정책. Java SE 25·27의 `defaultExecutor()` 설명에는 병렬성이 낮을 때 작업마다 스레드를 쓰던 문구가 남아 있다.
- [OpenJDK 25의 기본 풀](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L474-L478) · [27의 기본 풀](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L474-L478) · [defaultExecutor()](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L2702-L2704) — `CompletableFuture`의 정적 초기화에서 호출하는 `ForkJoinPool.asyncCommonPool()`과 기본 실행기로 반환하는 값.
- [OpenJDK 25 ForkJoinPool 소스](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java#L3117-L3125) — `asyncCommonPool()`에서 목표 병렬성이 0일 때만 2로 변경하는 조건.
- [OpenJDK 27 ForkJoinPool 소스](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java#L3117-L3125) — `asyncCommonPool()`의 동일한 0 → 2 조건.
