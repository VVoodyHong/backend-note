---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "executorservice", "threadpool", "concurrency", "spring"]
aliases: ["ExecutorService", "Thread Pool"]
updated: 2026-12-01
---

# ExecutorService와 스레드 풀

## 핵심 정의
`ExecutorService`는 호출자가 작업을 제출하고 실행기가 실행 방식과 종료를 관리하도록 역할을 나눈다. 제출한 작업의 결과나 실패는 반환된 `Future`에서 확인할 수 있다.

`ThreadPoolExecutor`는 스레드 풀(thread pool)의 워커를 재사용하고 대기 작업은 큐에 둔다. 풀 크기와 큐 크기를 정해 동시에 실행할 작업 수와 밀렸을 때 대기할 작업 수를 조절한다.

Java 21부터 `Executors`의 `newVirtualThreadPerTaskExecutor()`는 작업마다 [[가상 스레드]]를 하나 만든다. 오래 기다리는 I/O 작업에서 스레드를 재사용할 필요가 줄어든다. 동시에 사용할 DB 연결 수와 같은 제한은 별도로 둔다.

## 동작 원리 / 구조

작업을 한 건 기다리게 하고 최대 두 건을 동시에 실행하는 풀을 만든다. 아래 표에서는 이 설정에 A, B, C, D를 차례로 제출한다.

```java
static ThreadPoolExecutor newPool() {
    return new ThreadPoolExecutor(
        1, 2,                       // 기본 워커 1, 최대 워커 2
        30, TimeUnit.SECONDS,       // 기본 수를 넘는 워커의 유휴 기한
        new ArrayBlockingQueue<>(1),
        Executors.defaultThreadFactory(),
        new ThreadPoolExecutor.AbortPolicy());
}
```

A와 C가 네 번째 제출 시점까지 끝나지 않고, 풀은 계속 실행 중이라고 가정한다.

| 제출 | 실행 중 / 대기 큐 | 제출 결과 |
|---|---|---|
| A | A / 비어 있음 | 첫 워커가 A를 맡는다. |
| B | A / B | 큐에 B를 넣는다. |
| C | A·C / B | 큐가 꽉 차 두 번째 워커가 C를 맡는다. |
| D | A·C / B | 큐와 워커가 모두 차 D를 거부한다. |

`C`는 이미 큐에서 기다리던 `B`보다 먼저 실행을 시작할 수 있다. 이때 `D`를 제출한 호출자는 `AbortPolicy`에서 던진 `RejectedExecutionException`을 받는다.

실행 중인 풀은 코어 워커 수에 도달하면 먼저 작업 큐의 `offer()`를 시도한다. 유한 버퍼 큐에서 자리가 없거나 `SynchronousQueue`에 즉시 받을 워커가 없어 `offer()`가 실패하면 `maximumPoolSize` 범위에서 새 워커를 만들 수 있다. 기본 `LinkedBlockingQueue`는 상한이 `Integer.MAX_VALUE`여서 실제로는 큐가 차기 전에 메모리가 부족해질 수 있다. 큐에 작업을 계속 받아들이는 동안에는 포화를 계기로 한 워커 증설도 일어나지 않는다.

### Executors 팩토리 메서드의 워커와 대기열

공장 메서드별로 제출한 작업이 어디서 기다리는지도 달라진다.

- `newFixedThreadPool(n)`은 워커 `n`개 뒤에 용량을 따로 제한하지 않은 `LinkedBlockingQueue`를 둔다. `newSingleThreadExecutor()`는 워커 한 개가 대기 작업을 하나씩 실행한다.
- `newCachedThreadPool()`은 코어 워커가 0개다. `SynchronousQueue`로 바로 인계할 워커가 없으면 `Integer.MAX_VALUE` 한도까지 새 워커를 만든다.
- `newScheduledThreadPool(n)`은 지연·주기 작업을 무제한 지연 큐에 예약하고 코어 워커 `n`개로 실행한다. `maximumPoolSize`를 높여도 큐가 차서 워커가 늘어나는 경로는 열리지 않는다.
- `newVirtualThreadPerTaskExecutor()`는 작업마다 가상 스레드를 시작한다. 실행기 안에 워커 풀이나 대기 큐를 두지 않는다.

`RejectedExecutionHandler`의 4가지 기본 정책: `AbortPolicy`(예외 던짐, 기본값), `CallerRunsPolicy`(종료 전에는 제출 스레드가 실행, shutdown 후에는 버림), `DiscardPolicy`(조용히 버림), `DiscardOldestPolicy`(큐 head를 버리고 다시 제출 시도; FIFO가 아니면 가장 오래된 작업과 다를 수 있음).

## 실무 관점
- `newFixedThreadPool`에서 소비가 밀리면 대기 작업 수가, `newCachedThreadPool`에서 받을 워커가 부족하면 플랫폼 스레드 수가 늘어난다. 둘 중 무엇이 늘고 있는지 먼저 확인한다. 작업 수와 워커 수 모두에 상한이 필요하면 위 예제처럼 큐 용량과 거부 정책을 함께 정한다.
- Spring 환경에서는 `ThreadPoolTaskExecutor`(`@Async` 처리용)가 `corePoolSize`, `maxPoolSize`, `queueCapacity`, `keepAliveSeconds`를 설정으로 노출한다. `queueCapacity`를 기본값(무제한에 가까운 `Integer.MAX_VALUE`)으로 두면 `maxPoolSize`가 무의미해지는 동일한 함정이 있다.
- CPU 연산이 대부분이면 JVM이 인식한 프로세서 수를 워커 수의 출발점으로 삼는다. I/O 대기가 길면 더 많은 작업을 겹쳐 실행할 수 있다. 워커를 늘리기 전에는 DB 연결처럼 실제 자원의 대기 시간을 살핀다.
- 스레드 풀을 애플리케이션 종료 시 `shutdown()`/`shutdownNow()`로 명시적으로 종료하지 않으면 스레드가 살아남아 애플리케이션이 종료되지 않거나 리소스가 누수된다. `awaitTermination()`으로 정상 종료를 기다리는 그레이스풀 셧다운(graceful shutdown) 로직이 필요하다.
- `submit()`으로 제출한 작업의 예외는 일반적으로 반환 `Future`에 보관된다. 작업이나 실행기에서 따로 기록하지 않으면 `get()` 등으로 관측하기 전에는 드러나지 않는다. 반면 `ThreadPoolExecutor` 워커에서 직접 실행하는 일반 `Runnable`의 미처리 RuntimeException·Error는 워커를 종료시키고 `UncaughtExceptionHandler`로 전달될 수 있다. `execute(new FutureTask<>(...))`처럼 작업 자체가 예외를 보관하거나 `CallerRunsPolicy`가 제출 스레드에서 실행하는 경우는 구분한다. 이 차이를 모르면 예외가 로그에도 안 남고 사라지는 상황을 겪는다.
- 스레드 풀 크기를 무작정 늘리는 것이 항상 성능을 개선하지는 않는다. CPU 코어 수에 비해 지나치게 많은 CPU 바운드 스레드는 스케줄링 비용을 늘릴 수 있다. DB 커넥션 풀이 병목인 상태에서 실행 스레드만 늘리면, 실행기 큐에서 기다리던 작업이 커넥션 획득을 기다리는 스레드로 바뀔 수 있다. 하류 처리량은 그대로인데 대기 중인 스레드와 메모리 사용만 늘 수 있으므로 두 풀의 용량과 타임아웃을 함께 설계한다.

Java 19부터 `ExecutorService`는 `AutoCloseable`이다. `close()`는 정상 종료를 시작하고 작업 완료를 기다리므로, 짧은 메서드 안에서 새 풀을 만들고 닫으면 비동기 응답 자체를 기다리게 될 수 있다. `ThreadPoolExecutor.submit()`에 `DiscardPolicy`를 사용하면 거부한 작업을 실행하지 않고도 호출자에게 미완료 `Future`가 반환될 수 있다. 이 `Future`를 시간 제한 없이 기다리면 대기가 끝나지 않을 수 있다. 결과가 필요한 작업은 예외로 거부를 전달하거나 폐기 시점에 Future의 취소·실패 상태를 확정한다.

### 종료 대기의 상한과 주기 작업
Java SE 25의 `ExecutorService.close()`는 기다리던 스레드가 인터럽트되어도 즉시 반환하지 않는다. `shutdownNow()`처럼 중단을 요청한 뒤 실행 중 작업이 끝날 때까지 계속 기다리고, 반환 전에 인터럽트 상태를 복원한다. 취소를 무시하는 작업이 있으면 try-with-resources 종료도 무기한 대기할 수 있다. 종료 시간 예산이 필요한 서비스는 제한 시간이 있는 `awaitTermination`과 종료 실패 관측을 설계하고, 워커 자신이 속한 실행기의 `close()`를 호출해 자기 종료를 기다리지 않게 한다.

`ScheduledThreadPoolExecutor`에서 `scheduleAtFixedRate()`는 최초 예정 시각에 주기를 더해 다음 실행 시각을 정하고, `scheduleWithFixedDelay()`는 앞선 실행이 끝난 시점부터 일정 시간을 기다린다. 같은 주기 작업의 실행끼리는 겹치지 않으며, 앞선 실행의 효과는 다음 실행에 전달된다. 한 번의 예외는 다음 실행을 막으므로 마지막 성공 시각과 반환된 Future의 실패를 관측한다.

`ScheduledThreadPoolExecutor`에서 지연된 작업을 취소해도 기본적으로 원래 예약 시각까지 큐에 남을 수 있다. `shutdown()`은 일회성 예약의 실행을 허용하고 주기 작업의 다음 실행을 취소한다. 한 시간 뒤로 예약한 일회성 작업 때문에 종료까지 한 시간을 기다릴 수 있다. 아래 두 정책은 각각 취소 시점과 실행기 종료 시점에 적용된다.

```java
try (var timer = new ScheduledThreadPoolExecutor(1)) { // Java 19 이상
    timer.setRemoveOnCancelPolicy(true);
    timer.setExecuteExistingDelayedTasksAfterShutdownPolicy(false);
    var later = timer.schedule(() -> {}, 1, TimeUnit.HOURS);
    timer.shutdown();
    System.out.println(later.isCancelled()); // true
}
```

첫 설정은 취소한 작업을 큐에서 즉시 빼고, 둘째 설정은 정상 종료를 시작할 때 실행 시각이 아직 오지 않은 일회성 예약을 취소한다. 기본값은 각각 `false`와 `true`다.

## 심화 Q&A

### Q. `corePoolSize`와 `maximumPoolSize`를 같게 설정하고 큐도 무제한으로 두면 실질적으로 어떤 문제가 생기는가?
`newFixedThreadPool`이 바로 이 구성이다. 부하가 몰리면 고정된 스레드 수를 넘는 모든 작업이 무제한 큐에 쌓이기만 하고 거부되지 않으므로, 순간적으로는 안정적으로 보이지만 처리 속도보다 유입 속도가 빠른 상황이 지속되면 큐에 쌓인 작업 객체들이 힙 메모리를 계속 잠식해 결국 `OutOfMemoryError`로 이어진다. 배압(backpressure)이 없는 것이 근본 원인이므로, 큐 용량을 유한하게 잡고 `RejectedExecutionHandler`로 명시적인 거부/재시도 전략을 두는 것이 안전하다.

### Q. `CallerRunsPolicy`가 배압 제어 수단으로 동작하는 원리는 무엇인가?
큐와 풀이 모두 가득 찬 상태에서 `CallerRunsPolicy`가 걸리면, 작업을 제출한 스레드(예: 웹 요청을 받은 스레드) 자신이 그 작업을 직접 실행하게 된다. 제출 스레드는 작업이 끝난 뒤 다음 작업을 제출할 수 있어서 그 스레드의 유입 속도가 느려진다. 여러 제출 스레드가 각각 작업을 실행할 수 있으므로 `maximumPoolSize`는 워커 수만 제한한다. OpenJDK 25·27에서는 호출자 실행 경로가 워커의 `beforeExecute`·`afterExecute`를 거치지 않는다. 문맥 정리나 실패 관측을 두 훅에 두었다면 [[ThreadLocal]]처럼 작업 자체를 감싼 경계에서도 처리한다.

### Q. `Future.get()`을 호출하지 않으면 작업 중 발생한 예외가 왜 조용히 사라지는가?
`submit()`은 작업 결과나 실패를 `Future`에 저장한다. 호출자가 `get()`을 호출하면 실패가 `ExecutionException`으로 전달된다. 결과를 기다리지 않는 경로에서는 작업 경계나 완료 콜백이 실패를 관찰해야 한다.

`ThreadPoolExecutor.afterExecute`에서는 `Throwable`뿐 아니라 완료된 `Future`의 결과도 확인한다. `ScheduledThreadPoolExecutor.execute()`는 내부에서 `ScheduledFuture`로 감싸기 때문에 실패해도 이 콜백의 `Throwable` 인자는 `null`이다. 주기 작업은 한 차례 정상 실행으로 완료되지 않는다. `isDone()` 확인 없이 `get()`을 부르면 다음 실패나 취소까지 워커가 기다릴 수 있다. `CompletableFuture`를 쓴다면 `exceptionally()`·`whenComplete()` 등에서 완료를 관찰할 수 있다.

### Q. 가상 스레드 환경에서 왜 스레드 풀링 자체를 지양하라고 권장하는가?
플랫폼 스레드는 OS 스레드 하나당 스택 메모리(수백 KB~1MB 이상)와 생성/소멸 비용이 크기 때문에 재사용(풀링)이 합리적이다. 반면 가상 스레드는 생성 비용이 매우 낮고(필요에 따라 커지는 힙 스택), 지원되는 블로킹 경로에서 캐리어(carrier)를 반환하므로 애초에 재사용할 이유가 적다. 오히려 가상 스레드를 고정 크기 풀에 넣으면 동시성 수준이 풀 크기로 제한되어 가상 스레드의 이점(수만~수십만 동시 작업)을 스스로 없애는 결과가 된다.

### Q. `newCachedThreadPool()`이 실무에서 위험할 수 있는 시나리오는 무엇인가?
`newCachedThreadPool`은 `maximumPoolSize`가 `Integer.MAX_VALUE`이고 큐가 `SynchronousQueue`(적재 없이 즉시 전달)이므로, 유휴 스레드가 없으면 작업마다 새 스레드를 계속 생성한다. 순간적으로 요청이 폭주하면 스레드가 통제 없이 급증해 컨텍스트 스위칭 비용 폭증과 메모리 고갈로 이어질 수 있다. 예측 가능한 리소스 사용을 위해서는 명시적으로 상한을 둔 `ThreadPoolExecutor`를 쓰는 것이 안전하다.

### Q. `shutdown()`과 `shutdownNow()`의 차이, 그리고 왜 그레이스풀 셧다운 로직이 별도로 필요한가?
앞의 풀에서 A와 C가 실행 중이고 B는 큐에 있다. 두 메서드 모두 이후 제출을 막는다. 차이는 **이미 받아 놓은 B의 결과를 누가 마무리하는가**다.

| 종료 호출 | 실행 중인 A·C | 대기 중인 B |
|---|---|---|
| `shutdown()` | 계속 실행 | 워커가 비면 실행 |
| `shutdownNow()` | 인터럽트 시도 | 큐에서 빼서 호출자에게 반환 |

OpenJDK 25·27의 `ThreadPoolExecutor.submit()`으로 B를 제출했다. A·C가 인터럽트에 응답하고 `awaitTermination()`이 성공한 뒤에도, 한 번도 시작하지 않은 B의 `Future.isDone()`은 `false`, `state()`는 `RUNNING`이었다. 이 열거값은 **Future가 아직 완료되지 않았다**는 뜻이다. B를 실행 중인 워커가 있다는 뜻으로 읽으면 안 된다. 반환된 B를 폐기하기로 하고 원래 Future에 `cancel(false)`를 호출하자 `CANCELLED`가 됐다.

같은 배치에서 별도 스레드가 `close()`를 기다리는 동안 그 스레드에 인터럽트를 보내면 A·C에도 중단이 요청된다. A·C가 정리 중일 때는 `close()`도 계속 대기했고, 정리가 끝나 반환된 뒤 호출자의 인터럽트 상태는 복원돼 있었다.

종료 시간 예산을 두려면 `shutdown()` 후 `awaitTermination(timeout, unit)`으로 기다리고, 기한을 넘기면 `shutdownNow()`를 호출한다. `shutdownNow()`도 작업 종료를 기다리지는 않는다. 남은 기한으로 `awaitTermination` 결과를 다시 확인한다. 작업이 [[인터럽트와 작업 취소|중단 신호]]에 응답하거나 자체 처리를 마쳐야 실행기가 종료될 수 있다. 예약 작업에는 위에서 다룬 `ScheduledThreadPoolExecutor`의 별도 종료 정책이 적용된다.

## 관련 개념
- [가상 스레드](가상%20스레드.md)
- [CompletableFuture](CompletableFuture.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md)
- [스레드 생명주기와 상태](스레드%20생명주기와%20상태.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)

## 참고 자료

- [OpenJDK 25 ThreadPoolExecutor 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java) — 워커 훅 호출과 `CallerRunsPolicy`가 작업을 직접 실행하는 경로.
- [Java SE 25 Future.State](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Future.State.html) — `RUNNING`과 세 가지 완료 상태.
- [Java SE 25 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 스레드 생성·큐·거부 정책과 `afterExecute`의 `Runnable`·`FutureTask` 실패 관측 범위.
- [Java SE 25 ExecutorService](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html) — `shutdownNow`의 최선 노력 중단, Java 19+ `close`의 대기와 인터럽트 상태 복원.
- [Java SE 25 Executors](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html) — 팩토리 구성·Java 21 가상 스레드.
- [Java SE 27 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 큐와 풀 크기의 상호작용.
- [Java SE 25 ScheduledThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ScheduledThreadPoolExecutor.html) — 지연 큐·core 크기, 주기 실행 간 관계와 실패 처리, `ScheduledFuture` 기반 예외 관측, 예약 종료·취소 정책.
