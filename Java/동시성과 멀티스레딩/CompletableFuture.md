---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "completablefuture", "async", "concurrency", "java8"]
updated: 2026-12-01
---

# CompletableFuture

## 핵심 정의
`CompletableFuture<T>`는 나중에 도착하는 결과에 다음 작업을 연결하는 Java 8 API다. 예를 들어 사용자 조회가 끝난 뒤 이름을 꺼낼 수 있고, 별도로 시작한 두 조회가 모두 끝나면 결과를 합칠 수도 있다.

`CompletionStage`가 이런 단계의 연결을 표현한다. 앞 단계가 값을 내놓으면 `thenApply`가 그 값을 변환하고, 중간에 실패하면 `handle` 같은 콜백에서 실패를 관찰할 수 있다.

## 동작 원리 / 구조

### Future의 타임아웃과 공급자 작업 종료

`supplyAsync()`로 제출한 작업이 이미 시작된 상태에서 `orTimeout(100, TimeUnit.MILLISECONDS)`으로 시간 제한을 건다. 이 예에서는 타임아웃 처리가 먼저 실행되고, 별도의 취소 신호 없이 진행 중인 작업이 나중에 값을 반환한다.

```mermaid
sequenceDiagram
    accTitle: 100ms 시간 초과와 공급자 종료
    accDescr: 공급자가 실행 중일 때 Future가 TimeoutException으로 완료되고, join은 CompletionException을 던진다. 공급자가 나중에 값을 반환해도 Future의 실패 결과는 유지된다.
    participant C as 호출자
    participant F as CompletableFuture
    participant W as 공급자 작업
    Note over W: 공급자 작업 시작
    C->>F: orTimeout으로 100ms 한도 설정
    C->>F: join으로 결과 대기
    Note over F: 타임아웃 처리 시 TimeoutException으로 완료
    F-->>C: CompletionException으로 실패 전달
    Note over W: 작업 계속 실행
    W-->>F: 작업 종료 후 값 반환
    Note over F: 이미 확정된 시간 초과 결과 유지
```

`join()`이 시간 초과를 관찰한 뒤에도 공급자는 계속 실행할 수 있다. 이때 공급자가 돌아와도 먼저 확정된 Future 결과는 바뀌지 않는다. Java 9부터 `orTimeout()`은 시간 초과로 예외 완료하고, `completeOnTimeout()`은 같은 상황에 지정한 값으로 완료한다. 진행 중인 I/O까지 중단해야 하면 해당 클라이언트의 타임아웃과 [[인터럽트와 작업 취소|취소 경로]]를 함께 사용한다.

### 주요 메서드

| 메서드 | 반환된 단계가 나타내는 일 |
|---|---|
| `supplyAsync` / `runAsync` | 작업을 제출한다. 앞은 값을, 뒤는 `Void`를 반환하는 Future를 만든다. |
| `thenApply` | 성공 값을 함수로 변환한다. 비동기 접미사가 없으면 완료 스레드 등에서 실행될 수 있다. |
| `thenCompose` | 함수가 돌려준 다음 단계의 결과로 이어진다. 중첩 Future를 만들지 않는다. |
| `thenCombine` | 두 단계가 정상 완료하면 두 결과를 결합한다. |
| `allOf` / `anyOf` | 전체의 완료(`Void`) 또는 먼저 완료한 단계의 결과·예외를 전달한다. |
| `exceptionally` / `handle` | 앞은 실패했을 때 대체 값을 만들고, 뒤는 성공·실패 모두를 받아 새 결과를 만들 수 있다. |
| `whenComplete` | 결과를 관찰한다. 원본과 관찰 콜백이 모두 실패하면 원본의 실패가 우선한다. |

문자열 `" han "`에서 양끝 공백을 떼고 대문자로 바꾼다. Java 21 이상 JShell에서 실행하면 `HAN`이 출력된다. `Async`가 붙은 단계는 지정한 실행기에 위임한다.

```java
try (var worker = Executors.newSingleThreadExecutor()) {
    CompletableFuture<String> user = CompletableFuture.supplyAsync(() -> " han ", worker);
    var name = user.thenApply(String::strip)
        .thenApplyAsync(s -> s.toUpperCase(Locale.ROOT), worker)
        .exceptionally(failure -> "UNKNOWN");
    System.out.println(name.join()); // HAN
}
```

첫 단계의 람다를 `() -> { throw new IllegalStateException(); }`로 바꾸면 두 문자열 변환을 건너뛰고 `UNKNOWN`을 출력한다. `join()`은 복구까지 끝난 결과를 읽는다.

`Async` 접미사가 없는 콜백(`thenApply` 등)은 이전 단계를 완료시킨 스레드에서 그대로 실행될 수도 있고, 이미 완료된 `CompletableFuture`에 콜백을 등록하면 호출한 스레드에서 즉시 실행되기도 한다. 실행 정책을 제어하려면 `Async` 버전에 `Executor`를 명시한다. 다만 `Executor`는 호출 스레드에서 직접 실행해도 되는 계약이다. `Runnable::run` 같은 직접 실행기나 포화 시 `CallerRunsPolicy`를 쓰는 풀에서는 `Async`여도 같은 스레드에서 실행될 수 있다. 이벤트 루프를 블로킹에서 격리해야 한다면 실행기의 거부 정책까지 함께 확인한다.

### 조합 결과와 실제 작업 종료
아직 끝나지 않은 A·B에 `allOf(A, B)`와 `anyOf(A, B)`를 각각 연결한다. 같은 두 입력에서 A가 먼저 실패하고 B가 나중에 값 2를 반환하면 다음과 같다.

| 사건 직후 | `allOf` | `anyOf` |
|---|---|---|
| A 실패, B 진행 중 | B를 기다림 | A의 실패로 완료 |
| B가 2를 반환 | A의 실패로 완료 | 먼저 정해진 실패 유지 |

두 조합 모두 진행 중인 B를 그대로 둔다. 같은 A·B를 Reactor의 `Mono.zip`으로 조합하고 둘 다 구독한 뒤 A를 실패시키면, 조합은 즉시 실패하고 B의 구독에 취소 신호를 보낸다. [[Spring WebFlux와 리액티브 스트림#Q. Mono.zip()으로 여러 리액티브 소스를 조합할 때 그중 하나가 에러를 던지면 나머지 소스는 어떻게 되는가?|한 소스가 비거나 실패할 때 zip의 동작]]에서 구독 시점에 따른 차이도 볼 수 있다.

입력이 하나도 없으면 `allOf()`는 `null`로 정상 완료하고 `anyOf()`는 미완료 상태다. `applyToEither()` 역시 입력 하나가 먼저 실패하면 다른 쪽의 성공 전에 예외로 완료될 수 있다.

기본 `CompletableFuture`의 `cancel(true)`는 Future를 취소 상태로 완료한다. 기본 구현은 `mayInterruptIfRunning` 인자를 무시하므로 이미 시작한 공급자 작업은 계속 실행할 수 있다. JDK 기본 `HttpClient.sendAsync()`가 돌려준 Future는 `cancel(true)`로 HTTP 교환의 취소를 시도한다. 취소가 적용되는 시점과 서버에서 이미 시작한 작업의 종료는 HTTP 클라이언트와 서버의 동작에 달려 있다.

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

원본의 취소가 복사본에 전파되면 `CompletionException`으로 감싸질 수 있으므로 `isCancelled()`까지 동일하다고 가정하지 않는다. 호출자에게 조합 API를 제공하려면 `minimalCompletionStage()`를 반환할 수 있다. 이 뷰의 `toCompletableFuture()`가 돌려준 객체는 호출자가 직접 완료해도 생산자의 원본과 독립적이다.

OpenJDK 25·27에서는 `orTimeout()`이 타임아웃으로 Future를 완료할 때 공통 풀의 지연 스케줄러에서 동기 `whenComplete()` 콜백도 실행될 수 있다. 그 콜백이 블로킹하면 같은 스케줄러를 쓰는 다른 타임아웃과 `delayedExecutor()`의 작업 제출이 밀릴 수 있다. 오래 걸릴 수 있는 후속 작업은 `whenCompleteAsync(..., executor)`로 별도로 실행한다.

## 실무 관점
- 독립적인 외부 호출을 각자 먼저 시작하고 `thenCombine` 또는 `allOf`로 결과를 조합한다. 조합 메서드는 입력 작업의 완료를 연결하는 역할을 한다. 입력을 만들 때 이미 호출 스레드에서 블로킹했다면 조합을 추가해도 그 호출들이 겹쳐 실행되지 않는다.
- JDBC 대기가 긴 콜백과 CPU 연산이 같은 공통 풀을 쓰면, 조회 때문에 무관한 병렬 스트림까지 늦어질 수 있다. 블로킹 호출을 별도 실행기로 보낼 때는 DB 커넥션 수처럼 실제 외부 자원이 감당하는 동시 요청 수도 함께 정한다.
- **실패를 관찰하는 경계** — 실패는 Future에 기록된다. 체인에서는 `exceptionally`·`handle` 등에서 처리하고, 결과를 기다리는 호출자는 `join()`의 `CompletionException`이나 `get()`의 `ExecutionException`을 확인한다. 취소된 Future는 두 메서드에서 `CancellationException`이 발생한다. 대기 중 인터럽트로 빠져나와야 하면 `InterruptedException`을 선언하는 `get()`을 사용한다.
- 콜백이 사용자 이름을 반환하면 `thenApply`로 그 값을 받는다. 콜백이 조회 결과를 기다리는 Future를 반환하면 `thenCompose`로 이어야 최종 결과가 사용자 이름이 된다. 같은 함수를 `thenApply`에 주면 바깥 Future의 결과가 또 하나의 Future다.
- Spring MVC 컨트롤러가 미완료 Future를 반환하면 서블릿 요청 스레드를 먼저 돌려줄 수 있다. 그 뒤 조회가 어느 스레드에서 실행되는지는 Future를 만든 코드가 정한다. WebFlux 이벤트 루프에서도 블로킹 호출의 실행 위치를 확인한다.

## 심화 Q&A

### Q. `thenApply`와 `thenApplyAsync`는 언제 실행 스레드가 실제로 달라지는가?
원본이 이미 완료되어 있으면 등록 스레드에서 실행될 수 있고, 미완료 상태라면 완료시키는 스레드 또는 완료 메서드를 호출하는 다른 스레드가 콜백을 수행할 수 있다. 등록 시점만으로 특정 스레드를 보장하지 않는다. `Async` 메서드는 명시한 실행기 또는 기본 실행기에 위임하지만, 직접 실행기나 `CallerRunsPolicy`처럼 호출 스레드에서 실행하는 정책이면 스레드가 바뀌지 않는다. 실행 위치를 격리할 필요가 있을 때는 콜백 API와 실행기 정책을 함께 선택한다.

### Q. `allOf()`가 `List<CompletableFuture<T>>`의 결과 리스트를 직접 반환하지 않는 이유와 실무 우회 방법은?
`allOf(CompletableFuture<?>... cfs)`는 서로 다른 값 타입도 받아 `CompletableFuture<Void>`로 완료를 알린다. 입력이 `List<CompletableFuture<T>> futures`라면 정상 값을 이렇게 모을 수 있다(Java 16+).

```java
var inputs = List.copyOf(futures);
CompletableFuture<List<T>> result = CompletableFuture
    .allOf(inputs.toArray(CompletableFuture[]::new))
    .thenApply(ignored -> inputs.stream().map(CompletableFuture::join).toList());
```

조합을 만들 때 Future 목록을 복사해 기다리는 작업과 결과를 읽는 작업을 일치시킨다. 복사 없이 조합을 시작한 뒤 원본 목록의 B를 C로 바꾸면, B까지 기다리고도 결과는 C에서 읽게 된다.

조합 결과가 예외이면 위 `thenApply`도 건너뛴다. 성공과 실패를 함께 수집하려면 입력별 `handle()`에서 두 결과를 값으로 변환한 다음 그 Future들을 조합한다.

### Q. `CompletableFuture` 체인에서 예외가 발생하면 이후 `thenApply` 콜백들은 어떻게 되는가?
체인 중간에서 예외가 발생하면 그 이후에 연결된 `thenApply`/`thenAccept`/`thenCompose` 등 정상 흐름 콜백들은 모두 건너뛰어지고, 예외가 그대로 다음 단계로 전파된다. `exceptionally`나 `handle`을 만나야 비로소 예외가 처리(또는 복구)되고, 그 이후에 연결된 정상 콜백이 다시 실행될 수 있다. `whenComplete`는 원래 결과를 관찰한다. 정상 완료 후 콜백이 예외를 던지면 반환된 stage가 콜백 예외로 실패한다. 원본과 콜백이 모두 실패하면 원본 예외가 우선한다.

### Q. 기본 `ForkJoinPool.commonPool()`을 쓰는 것이 왜 위험할 수 있는가?
기본 비동기 메서드와 병렬 스트림이 같은 풀을 사용할 수 있다. 오래 기다리는 JDBC 호출이 워커를 점유하면 짧은 CPU 계산까지 밀린다. 명시적 실행기로 분리하면 어떤 작업이 같은 워커를 쓰는지 결정할 수 있다. 하위 클래스는 인스턴스 메서드가 사용하는 기본 실행기를 재정의할 수도 있다.

Java 21은 공통 풀 병렬성이 2 미만이면 비동기 작업마다 스레드를 만들 수 있었다. OpenJDK 25·27은 병렬성이 1이어도 공통 풀을 쓰고, 시작 시 0으로 지정하면 `CompletableFuture` 초기화 과정에서 목표가 2로 바뀔 수 있다. 설정과 워커 수의 차이는 [[Fork-Join 프레임워크|공통 풀의 목표 병렬성]]에서 확인한다.

### Q. 가상 스레드가 도입된 이후에도 `CompletableFuture`가 여전히 유용한 이유는 무엇인가?
가상 스레드는 블로킹 코드를 그대로 두고도 확장성을 확보하게 해주지만, 여러 비동기 작업의 결과를 조합·변환하고 실패를 선언적으로 처리하는 흐름 제어 자체를 대체하지는 않는다. 예를 들어 여러 외부 호출 결과를 합쳐야 하는 로직은 가상 스레드 환경에서도 `CompletableFuture`의 `thenCombine`, `allOf` 같은 조합 API로 표현하는 것이 명시적이고 읽기 쉽다. 다만 실행 매체(executor)로 가상 스레드 기반 `Executor`를 지정하면 블로킹 콜백을 넣어도 많은 블로킹 대기를 적은 캐리어로 처리할 수 있다는 점이 달라진다.

## 관련 개념
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md)
- [가상 스레드](가상%20스레드.md)
- [스레드 생명주기와 상태](스레드%20생명주기와%20상태.md)

## 참고 자료
- [Reactor Core 3.8.7 Mono](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Mono.html) — `zip` 입력 하나가 실패하거나 비었을 때 다른 구독에 보내는 취소 신호.

- [Java SE 25 CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — 실행 정책, 완료 조합, `get`·`join`의 실패·취소·인터럽트 경계, `copy`·`cancel`과 Java 9 타임아웃. defaultExecutor의 잔존 fallback 문구는 JDK 25+ 실행 정책과 구분.
- [Java SE 25 ForkJoinPool](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html) — 공통 풀 병렬성·블로킹 보상.
- [Java SE 27 CompletableFuture](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — `allOf`·`anyOf`, `minimalCompletionStage`와 `toCompletableFuture`, 취소와 타임아웃.
- [Java SE 25 CompletionStage](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletionStage.html) — `applyToEither`의 실패 완료 가능성과 `whenComplete` 예외 우선순위.
- [OpenJDK 27 CompletableFuture 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java) — `arrangeTimeout`과 `DelayedExecutor`의 지연 스케줄러 사용.
- [OpenJDK 27 DelayScheduler 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/DelayScheduler.java) — 지연 스케줄러에서 즉시 처리할 작업의 실행 경로.
- [Java SE 21 CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — 공통 풀 병렬성이 낮을 때의 Java 21 실행 정책.
- [JDK 25 Release Notes: Updates to ForkJoinPool and CompletableFuture](https://www.oracle.com/java/technologies/javase/25-relnote-issues.html) — JDK-8319447의 실행 정책 변경과 적용 시작 버전.
- [OpenJDK 25 ForkJoinPool 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java) — `asyncCommonPool()`의 병렬성 0 기본 실행기 경로.
- [OpenJDK 27 ForkJoinPool 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java) — JDK 27의 같은 공통 풀 병렬성 보정.
- [Java SE 27 HttpClient.sendAsync](https://docs.oracle.com/en/java/javase/27/docs/api/java.net.http/java/net/http/HttpClient.html#sendAsync(java.net.http.HttpRequest,java.net.http.HttpResponse.BodyHandler,java.net.http.HttpResponse.PushPromiseHandler)) — JDK 기본 클라이언트가 반환하는 Future의 HTTP 교환 취소 범위.
- [Java SE 25 Executor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executor.html) — 직접 실행을 허용하는 Executor 계약.
- [Java SE 25 ThreadPoolExecutor.CallerRunsPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.CallerRunsPolicy.html) — 포화 시 호출 스레드 실행과 종료 후 작업 폐기.
