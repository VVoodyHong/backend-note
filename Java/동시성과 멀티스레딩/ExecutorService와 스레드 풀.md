---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "executorservice", "threadpool", "concurrency", "spring"]
aliases: ["ExecutorService", "Thread Pool"]
updated: 2026-12-20
---

# ExecutorService와 스레드 풀

## 핵심 정의
`ExecutorService`는 작업 제출과 실행, 종료를 관리하는 인터페이스다. `submit()`을 쓰면 호출자는 `Future`로 [[#Q. `submit()`한 작업의 예외는 어디에서 확인하는가?|결과나 실패를 확인]]할 수 있다.

`ThreadPoolExecutor`에서 작업을 실행하는 스레드를 워커(worker)라고 한다. 워커가 실행 중인 작업과 큐에서 기다리는 작업은 따로 센다. **먼저 제출한 B가 기다리는데 나중에 제출한 C가 실행될 수 있을까?** 워커를 늘리는 시점과 큐에 넣는 순서를 보면 알 수 있다.

Java 21부터 `Executors`는 가상 스레드용 실행기도 제공한다. DB 연결을 동시에 쓰는 작업 수와 연결을 기다리는 요청 수는 [[가상 스레드#실행 중 동시성과 대기 중 요청 수를 나눠 제한한다|가상 스레드 실행기에서도 따로 관리한다]].

## 동작 원리 / 구조

기본 JShell에서 아래 `newPool()`을 선언한다. 워커 스레드 수는 기본 1개, 최대 2개다. 워커는 한 번에 한 건씩 실행하고 큐에는 한 건만 보관할 수 있다.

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

이 풀에 A, B, C, D를 차례로 제출한다. D를 제출할 때까지 A와 C가 워커를 점유하는 경우다.

| 제출 | 실행 중 / 대기 큐 | 제출 결과 |
|---|---|---|
| A | A / 비어 있음 | 첫 워커가 A를 맡는다. |
| B | A / B | 큐에 B를 넣는다. |
| C | A·C / B | 큐가 꽉 차 두 번째 워커가 C를 맡는다. |
| D | A·C / B | 큐와 워커가 모두 차 D를 거부한다. |

**B보다 늦게 제출한 C가 먼저 실행된다.** C는 큐에 들어가는 대신 두 번째 워커가 맡을 첫 작업이 됐다. 같은 JShell에서 두 [[Semaphore와 CountDownLatch와 CyclicBarrier#초기화 세 건의 완료와 성공 확인하기|래치]]로 이 순서를 재현할 수 있다. `started`로 A·C의 시작을 확인하고 `release`로 두 작업을 붙잡아 둔다.

```java
var pool = newPool();
var started = new CountDownLatch(2);
var release = new CountDownLatch(1);
Callable<String> hold = () -> {
    started.countDown();
    release.await();
    return "끝";
};
try {
    pool.submit(hold);             // A
    var b = pool.submit(() -> "B");
    pool.submit(hold);             // C
    started.await();
    System.out.println(b.isDone()); // false
    pool.submit(() -> "D");
} catch (RejectedExecutionException e) {
    System.out.println("D 거부");
} finally {
    release.countDown();
    pool.shutdown();
}
```

`false`에 이어 `D 거부`가 출력된다. `finally`가 두 워커를 풀어 주면 B도 실행될 수 있다. `shutdown()`은 새 작업을 받지 않고 이미 받은 작업은 마치도록 둔다. [[#Q. 실행기를 종료하면 대기 중인 B의 Future는 누가 완료하는가?|대기 중인 B를 실행하지 않고 종료하면]] B의 Future를 어떻게 처리할지도 정해야 한다.

실행 중인 풀이 코어 워커 수에 도달하면 먼저 작업 큐의 `offer()`를 시도한다.

- **거부**할 때는 `maximumPoolSize` 범위에서 새 워커를 만들 수 있다. 유한 큐에 자리가 없거나 `SynchronousQueue`에서 즉시 받을 워커가 없는 경우다.
- **수락**하는 동안에는 큐 포화에 따른 워커 증설이 없다. 기본 `LinkedBlockingQueue`의 상한은 `Integer.MAX_VALUE`여서 큐가 차기 전에 메모리가 부족해질 수 있다.

### Executors 팩토리 메서드의 워커와 대기열

같은 A·B·C·D를 제출해도 [[#Q. 고정 크기 풀에서 큐 용량을 제한하지 않으면 어디에 작업이 쌓이는가?|워커가 둘인 고정 크기 풀]]에서는 B가 C보다 먼저 끝날 수 있다. 작업이 어디서 기다리는지 비교해 보자.

- `newFixedThreadPool(n)`은 워커 `n`개 뒤에 용량을 따로 제한하지 않은 `LinkedBlockingQueue`를 둔다. `newSingleThreadExecutor()`는 워커 한 개가 대기 작업을 하나씩 실행한다.
- `newCachedThreadPool()`은 코어 워커가 0개다. `SynchronousQueue`로 바로 인계할 워커가 없으면 `Integer.MAX_VALUE` 한도까지 [[#Q. 캐시형 풀에서 워커가 급증하는 이유는?|새 워커를 만든다]].
- `newScheduledThreadPool(n)`은 지연·주기 작업을 무제한 지연 큐에 예약하고 코어 워커 `n`개로 실행한다. `maximumPoolSize`를 높여도 큐가 차서 워커가 늘어나는 경로는 열리지 않는다.
- `newVirtualThreadPerTaskExecutor()`는 작업마다 가상 스레드를 시작한다. 실행기 안에 워커 풀이나 대기 큐를 두지 않는다.

#### D를 거부할 때 B의 Future에도 영향이 있을까?

`RejectedExecutionHandler`는 실행기가 작업을 받을 수 없을 때 동작한다. 실행 중인 풀이 포화돼 새 작업을 거부한 경우를 비교한다.

| 정책 | 새 작업 처리 |
|---|---|
| `AbortPolicy` · 기본 | 제출자에게 거부 예외 전달 |
| `CallerRunsPolicy` | 제출 스레드가 직접 실행 |
| `DiscardPolicy` | 알림 없이 버림 |
| `DiscardOldestPolicy` | 큐 맨 앞을 버리고 재제출 |

선입선출(FIFO) 큐라면 맨 앞이 가장 먼저 들어온 작업이다. 실행기가 이미 종료 절차에 들어갔다면 `CallerRunsPolicy`와 `DiscardOldestPolicy`도 새 작업을 버린다.

처음 예제처럼 A와 C가 두 워커를 점유하고 B가 큐에 있을 때 D를 `submit()`으로 제출한다. 거부 정책만 바꿨다.

- `DiscardPolicy`는 D를 버려 **D의 Future**가 미완료로 남는다.
- `DiscardOldestPolicy`는 B를 빼고 D를 다시 제출한다. 이번에는 이미 접수된 **B의 Future**가 미완료로 남는다.

실행기가 종료돼도 버린 작업의 Future는 자동으로 완료되지 않는다. 결과가 필요한 작업은 예외로 거부를 알리거나, 버릴 때 취소·실패로 기록한다. [[#Q. `CallerRunsPolicy`가 배압 제어 수단으로 동작하는 원리는 무엇인가?|제출자가 직접 실행하는 정책]]은 다음 제출까지 늦춘다.

### invokeAny로 성공한 결과 받기

`invokeAny()`는 성공한 작업 하나의 값을 반환한다. 성공한 작업이 없으면 `ExecutionException`을 던진다. 정상 반환과 예외 종료 모두에서 아직 완료되지 않은 작업을 취소한다.

JBR 25.0.3과 Oracle JDK 27.0.1.1에서 워커 3개인 `ThreadPoolExecutor`에 A·B·C를 맡겼다. 세 작업이 시작한 뒤 A부터 실행을 마치게 하고, A의 실패를 확인한 뒤에만 B의 래치를 풀었다. C는 별도 래치에서 대기했다.

| 작업 | 관찰한 결과 |
|---|---|
| A | `IllegalStateException`으로 먼저 완료. 호출자는 계속 대기 |
| B | 정상 완료. `invokeAny()`가 `"B"` 반환 |
| C | 대기 중 `InterruptedException`을 받고 `finally`에서 정리 중 |

호출자가 `"B"`를 받은 뒤에도 C는 정리 중이었고 실행기의 `isShutdown()`은 `false`였다. C의 정리용 래치를 풀고, `shutdown()`과 `awaitTermination()`으로 실행기의 종료를 따로 기다렸다.

## 실무 관점
- **워커 수를 정할 때** CPU 연산이 많으면 JVM이 인식한 프로세서 수에서 시작한다. 실행 가능한 워커가 많아지면 스케줄링 비용도 커질 수 있다. I/O 대기가 길면 더 많은 작업을 겹쳐 실행할 여지가 있다.
- **DB 연결 대기가 늘었다면** 실행기 큐가 짧아져도 요청은 더 오래 걸릴 수 있다. [[힙덤프와 스레드덤프 분석#DB 연결 대기와 쿼리 응답 대기|연결이 하나인 풀에서 대여 1건·대기 1건]]이라면 워커를 늘려도 두 번째 작업은 반납을 기다린다. 대여한 작업이 SQL을 실행 중인지, 이미 끝내고 연결을 잡아 두었는지 확인한다.
- **큐와 워커 수를 모두 제한하려면** 최대 워커 수와 함께 큐 용량과 거부 정책도 정한다. Spring의 `@Async`용 `ThreadPoolTaskExecutor`도 `corePoolSize`, `maxPoolSize`, `queueCapacity`, `keepAliveSeconds`를 제공한다. `queueCapacity` 기본값이 `Integer.MAX_VALUE`라 큐가 꽉 차서 워커가 늘어나는 상황은 드물다.
- **실패한 작업**을 [[#Q. `submit()`한 작업의 예외는 어디에서 확인하는가?|submit으로 제출했거나]] `execute(new FutureTask<>(...))`로 감쌌다면 `Future`에서 예외를 찾는다. 워커가 일반 `Runnable`을 직접 실행했다면 처리되지 않은 `RuntimeException`이나 `Error`가 워커를 종료시키고 `UncaughtExceptionHandler`로 전달될 수 있다.
- **종료할 때** 워커가 살아남으면 JVM이 종료되지 않을 수 있다. `shutdown()`과 `awaitTermination()`으로 접수한 작업의 완료를 기다린다. Java 19부터 `ExecutorService`는 `AutoCloseable`이다. 메서드 안에서 풀을 만들고 바로 닫으면 `close()`가 작업 종료를 기다려 응답도 늦어진다.

### 종료 대기의 상한과 주기 작업
Java SE 25의 `ExecutorService.close()`는 기다리던 스레드가 인터럽트되어도 실행 중인 작업이 끝나야 반환한다. `shutdownNow()`처럼 작업 중단을 요청하고, 기다렸다가 반환 직전에 호출자의 인터럽트 상태를 복원한다.

종료를 기다릴 시간을 제한하려면 `shutdown()` 뒤 `awaitTermination()`의 결과를 확인한다. `false`면 기한 안에 실행기가 종료되지 않았다. 이때도 try-with-resources 블록을 나가면 `close()`가 다시 기다리므로 전체 대기 시간에는 상한이 생기지 않는다. 워커가 자신이 속한 실행기의 `close()`를 호출하면 자기 종료를 기다릴 수도 있다.

`ScheduledThreadPoolExecutor`에서 `scheduleAtFixedRate()`는 최초 예정 시각에 일정한 주기를 더한다. `scheduleWithFixedDelay()`는 직전 실행이 끝난 시각부터 일정한 간격을 둔다. 같은 주기 작업의 실행끼리는 겹치지 않으며, 앞선 실행의 효과는 다음 실행에 전달된다. 예외가 작업 밖으로 전파되면 후속 실행이 중단되므로 마지막 성공 시각과 반환된 Future의 실패를 확인한다.

첫 실행이 0ms에 시작해 150ms에 끝났다고 하자. 스케줄러 지연과 다른 작업은 빼고, 두 방식 모두 시간 간격을 100ms로 지정한다.

| 방식 | 두 번째 예정 시각 | 가장 이른 시작 |
|---|---|---:|
| 고정 주기 | 0 + 100 = 100ms | 150ms |
| 종료 뒤 고정 간격 | 150 + 100 = 250ms | 250ms |

고정 주기에서는 첫 실행 도중에 다음 예정 시각이 지났다. 150ms에 첫 실행이 끝나면 두 번째 실행을 곧바로 시작할 수 있다.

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

### Q. 고정 크기 풀에서 큐 용량을 제한하지 않으면 어디에 작업이 쌓이는가?
모든 워커가 바쁘면 새 작업은 큐에서 기다린다. 처리 속도보다 빨리 유입되는 상황이 계속되면 대기 시간과 힙 사용량이 늘어 `OutOfMemoryError`가 날 수 있다.

[[#동작 원리 / 구조|A부터 D까지 제출한 예제]]를 `var pool = Executors.newFixedThreadPool(2);`로 시작한다. 두 래치와 `hold`도 새로 만든다. `started.await()`가 끝나면 A와 C가 워커를 차지하고 B는 이미 끝나 `b.isDone()`이 `true`다. D를 제출하면 D만 큐에서 기다린다.

이번에는 B도 기다리도록 `var b = pool.submit(hold);`로 바꾸고 풀 생성부터 다시 실행한다. `started.await()`가 돌아왔을 때 두 워커를 차지한 작업은 A와 B다. `b.isDone()`은 `false`이고, D까지 제출하면 C와 D가 큐에서 기다린다.

A와 B가 기다리는 상태에서 큐가 한 칸이면 C만 들어간다. `newPool()`의 기본·최대 워커 수를 모두 2로 바꿔 다시 선언하고 `var pool = newPool();`부터 실행한다. 이번에는 `AbortPolicy`가 제출자에게 `RejectedExecutionException`을 던져 `false` 뒤에 `D 거부`도 출력된다.

### Q. `CallerRunsPolicy`가 배압 제어 수단으로 동작하는 원리는 무엇인가?
제출자가 거부된 작업을 직접 실행하느라 다음 제출이 늦어진다. 처음 예제처럼 워커를 기본 1개, 최대 2개로 되돌린다. `newPool()`의 거부 정책만 `CallerRunsPolicy`로 바꾸면 A와 C는 워커가, D는 제출자가 실행한다. 세 작업이 동시에 실행돼도 `maximumPoolSize`는 워커 두 개에만 적용된다.

OpenJDK 25·27에서 호출자가 직접 실행할 때는 워커의 `beforeExecute`·`afterExecute`를 거치지 않는다. 두 훅에서 실패를 기록한다면 D의 실패가 빠질 수 있다. D가 직접 `ThreadLocal.remove()`를 호출한다면 [[ThreadLocal#풀이 가득 찼을 때만 요청 ID가 사라진다면|제출자의 요청 ID까지 지울 수 있다]].

D가 `IllegalStateException`을 던지면 `execute(D)`는 호출자에게 바로 전달한다. `submit(D)`는 같은 스레드에서 실행해도 실패를 `Future`에 보관하고 `get()`이 `ExecutionException`으로 전달한다.

이미 종료 절차에 들어간 풀에서는 `CallerRunsPolicy`도 D를 버리므로 `submit(D)`의 `Future`가 미완료로 남을 수 있다.

### Q. `submit()`한 작업의 예외는 어디에서 확인하는가?
`submit()`은 작업 결과나 실패를 `Future`에 저장한다. 호출자가 `get()`을 호출하면 실패가 `ExecutionException`으로 전달된다. 결과를 기다리지 않는 경로에서는 작업 경계나 완료 콜백이 실패를 관찰해야 한다.

`ThreadPoolExecutor.afterExecute()`에서는 `Throwable`과 **완료된** `Future`의 결과를 함께 본다.

- `ScheduledThreadPoolExecutor.execute()`는 작업을 `ScheduledFuture`로 감싼다. 작업이 실패해도 `afterExecute()`의 `Throwable` 인자는 `null`이다.
- 주기 작업은 한 번 정상 실행돼도 완료 상태가 되지 않는다. `isDone()` 확인 없이 `get()`을 호출하면 다음 실패나 취소까지 워커가 기다릴 수 있다.
- `CompletableFuture`의 결과는 `exceptionally()`·`whenComplete()` 등에서 관찰할 수 있다.

### Q. 가상 스레드를 고정 크기 풀에 넣으면 어떤 제약이 생기는가?
풀의 워커 수만큼만 작업을 시작할 수 있다. 플랫폼 스레드는 OS 스레드의 생성 비용과 스택 메모리 때문에 재사용할 이유가 있다. 가상 스레드는 생성 비용이 낮고 지원되는 블로킹 경로에서는 캐리어(carrier)를 다른 작업에 돌려줄 수 있다. 제한할 대상이 DB 연결이라면 그 자원에 맞춰 동시 사용량을 정한다.

### Q. 캐시형 풀에서 워커가 급증하는 이유는?
`newCachedThreadPool()`에 제출한 작업 세 건을 모두 시작한 채로 멈춰 두자 **대기열은 0건인데 워커는 3개**였다. `SynchronousQueue`로 작업을 바로 넘길 워커가 없으면 새 워커를 만들기 때문이다. OpenJDK 25·27의 상한(`maximumPoolSize`)은 `Integer.MAX_VALUE`다.

앞의 `hold`를 새로 만들되 `started`는 3, `release`는 1로 시작했다. JDK 25·27에서 새 캐시형 풀에 `hold`를 세 번 제출하고 `started.await()`로 세 작업이 모두 시작될 때까지 기다렸다. `release`를 열기 전에 워커 수와 대기열을 확인했다.

외부 호출이 느려져도 큐 길이만 보면 포화를 놓치기 쉽다. 워커 수를 제한하려면 상한을 둔 `ThreadPoolExecutor`를 쓴다.

### Q. 실행기를 종료하면 대기 중인 B의 Future는 누가 완료하는가?
`shutdown()`이면 워커가 B를 실행하지만 `shutdownNow()`로 큐에서 꺼낸 B는 호출자가 처리해야 한다. [[#동작 원리 / 구조|한 칸짜리 큐를 둔 실행기]]에서 두 워커가 A와 C를 맡고 B가 큐에 남은 상황이다. 두 메서드 모두 새 제출은 막는다.

| 종료 호출 | 실행 중인 A·C | 대기 중인 B |
|---|---|---|
| `shutdown()` | 계속 실행 | 워커가 비면 실행 |
| `shutdownNow()` | 인터럽트 시도 | 큐에서 빼서 호출자에게 반환 |

OpenJDK 25·27에서 B를 `ThreadPoolExecutor.submit()`으로 제출하고 `shutdownNow()`로 꺼냈다. A·C가 인터럽트에 응답해 `awaitTermination()`이 성공한 뒤에도 B의 `Future.isDone()`은 `false`, `state()`는 `RUNNING`이었다.

B를 실행한 워커는 없다. `RUNNING`은 **Future가 아직 완료되지 않았다**는 뜻이다. B를 폐기하기로 하고 원래 Future에 `cancel(false)`를 호출하자 `CANCELLED`가 됐다.

같은 배치에서 별도 스레드가 `close()`를 기다리는 동안 그 스레드에 인터럽트를 보내면 A·C에도 중단이 요청된다. A·C가 정리 중일 때는 `close()`도 계속 대기했고, 정리가 끝나 반환된 뒤 호출자의 인터럽트 상태는 복원돼 있었다.

종료 시간에 상한이 있다면 두 번의 대기 시간을 합쳐 그 안에 들어가도록 정한다.

1. `shutdown()` 후 `awaitTermination(timeout, unit)`으로 정상 종료를 기다린다.
2. 첫 대기가 만료되면 `shutdownNow()`로 중단을 요청한다. 이 호출 자체는 종료를 기다리지 않는다.
3. 남은 시간으로 `awaitTermination()`을 다시 호출해 종료 여부를 확인한다.

작업이 [[인터럽트와 작업 취소|중단 신호]]에 응답하거나 스스로 처리를 마쳐야 실행기가 종료될 수 있다. 예약 작업에는 앞의 `ScheduledThreadPoolExecutor` 종료 정책이 적용된다.

## 관련 개념
- [가상 스레드](가상%20스레드.md)
- [CompletableFuture](CompletableFuture.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md)
- [스레드 생명주기와 상태](스레드%20생명주기와%20상태.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)

## 참고 자료

### 워커 수와 큐, 거부 정책

- [Java SE 25 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 스레드 생성·큐·거부 정책과 `afterExecute`의 `Runnable`·`FutureTask` 실패 관측 범위.
- [Java SE 27 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 작업 큐에 자리가 없을 때 워커를 더 만들거나 작업을 거부하는 조건.
- [Java SE 25 Executors](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html) — 고정 풀의 대기열과 Java 21 가상 스레드 팩토리.
- [OpenJDK 25 Executors](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/Executors.java#L211-L215)와 [27 구현](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/Executors.java#L211-L215) — `newCachedThreadPool()`의 최대 워커 수와 `SynchronousQueue`.
- [Java SE 25 DiscardOldestPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.DiscardOldestPolicy.html) — 다음에 실행할 대기 작업을 제거하고 재시도하는 조건과 실행기 종료 시 동작.
- [OpenJDK 25 ThreadPoolExecutor.runWorker](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java#L1069-L1100) · [CallerRunsPolicy](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java#L1993-L2006) — 워커에서 실행 전후 훅을 부르는 경로와 거부된 작업을 직접 실행하는 경로.

### 작업의 완료와 실행기 종료

- [Java SE 25 CountDownLatch](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html) — 카운트가 0에 도달할 때까지의 대기와 해제.
- [Java SE 25 Future.State](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Future.State.html) — `RUNNING`과 세 가지 완료 상태.
- [Java SE 25 invokeAny](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html#invokeAny(java.util.Collection)) · [Java SE 27 invokeAny](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ExecutorService.html#invokeAny(java.util.Collection)) — 성공한 결과 반환과 미완료 작업 취소.
- [Java SE 25 ExecutorService](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html) — `shutdownNow`의 최선 노력 중단, Java 19+ `close`의 대기와 인터럽트 상태 복원.
- [Java SE 25 ScheduledThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ScheduledThreadPoolExecutor.html) — 지연 큐·core 크기, 주기 실행 간 관계와 실패 처리, `ScheduledFuture` 기반 예외 관측, 예약 종료·취소 정책.
