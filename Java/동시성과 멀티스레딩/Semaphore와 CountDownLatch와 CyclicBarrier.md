---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "semaphore", "countdownlatch", "cyclicbarrier", "concurrency"]
aliases: ["세마포어"]
updated: 2026-12-20
---

# Semaphore와 CountDownLatch와 CyclicBarrier

## 핵심 정의
`java.util.concurrent`의 세 클래스는 스레드가 언제 진행할지 조율한다. 동시 연결을 제한할 때는 세마포어(`Semaphore`)의 허가증(permit)을 쓴다. [[#초기화 세 건의 완료와 성공 확인하기|준비 작업이 모두 끝날 때까지 기다릴 때]]는 래치(`CountDownLatch`)에 남은 작업 수를 둔다.

배리어(`CyclicBarrier`)는 참여 스레드가 같은 지점에 모두 도착한 뒤 [[#네 작업자가 다음 라운드로 함께 넘어가기|다음 단계로 넘어가게 한다]]. 같은 참가자들이 이런 단계를 반복할 때 재사용할 수 있다.

## 동작 원리 / 구조

| 도구 | 대기에서 풀리는 조건 |
|---|---|
| `Semaphore` | 필요한 수만큼 허가증 확보. 다른 스레드도 `release()` 가능 |
| `CountDownLatch` | `countDown()`으로 카운트가 0이 되면 전원 통과 |
| `CyclicBarrier` | 정해진 수의 참가자가 `await()`에 도착하면 함께 통과 |

래치는 한 번 0이 되면 열린 상태로 남는다. 배리어는 마지막 도착자가 선택적인 배리어 액션을 마치면 다음 라운드에 재사용할 수 있다.

### 동시 DB 사용을 세 건으로 제한하기

DB 작업을 맡는 객체에 아래 필드와 메서드를 둔다. `java.util.concurrent.Semaphore`를 가져오고 모든 작업이 같은 `semaphore`를 사용한다. 세 작업이 허가증을 하나씩 얻으면 네 번째 작업은 `acquire()`에서 기다린다. 먼저 끝난 작업이 허가증 하나를 돌려준 뒤에야 한 작업이 더 들어갈 수 있다.

```java
Semaphore semaphore = new Semaphore(3);
void query() throws InterruptedException {
    semaphore.acquire();
    try {
        // 자원 사용
    } finally {
        semaphore.release(); // 반드시 짝을 맞춰 반환
    }
}
```

JBR 25와 Oracle JDK 27에서 A·B·C의 DB 사용을 래치로 흉내 내 세 허가증을 계속 보유하게 했다. 기다리던 D를 인터럽트하자 두 경우 모두 `InterruptedException`으로 끝났다. A·B·C가 아직 허가증을 가진 상태에서 새 작업 E가 `tryAcquire()`로 진입을 시도했다.

| D의 `acquire()` | 남은 허가증 | E의 진입과 동시 사용량 |
|---|---:|---|
| `try` 밖 (위 코드) | 0 | `false` (3건) |
| `try` 안 | 1 | `true` (4건) |

`acquire()`를 `try` 안으로 옮기면 D가 허가증을 얻기 전에 실패해도 `finally`가 실행된다. D가 받지 않은 허가증 하나가 추가돼 E까지 진입한다.

### 초기화 세 건의 완료와 성공 확인하기

준비된 `executor`에 캐시·DB·설정 초기화 작업을 각각 제출한다. 그림과 코드는 세 작업 모두 제출에 성공한 경우다. 그림은 `main`이 대기를 시작한 뒤 30초 안에 캐시·DB·설정 순으로 완료를 알린 경우다. 래치는 작업 순서나 워커 수와 관계없이 `countDown()` 세 번을 센다.

```mermaid
sequenceDiagram
    accTitle: 작업 세 건이 끝나야 풀리는 래치
    accDescr: main이 카운트 3인 래치에서 최대 30초 기다린다. 캐시, DB, 설정 초기화가 차례로 countDown을 호출해 카운트가 2, 1, 0이 된다. 이 예에서 await는 true를 반환하고 main은 초기화 실패가 있었는지 확인한다.
    participant M as main
    participant L as 래치
    participant W as 초기화 작업
    M->>L: await · 최대 30초
    W->>L: 캐시 완료 · 2 남음
    W->>L: DB 완료 · 1 남음
    W->>L: 설정 완료 · 0 도달
    L-->>M: true 반환
```

`java.util.concurrent.*`를 가져오고 다음 코드를 `void start(Executor executor) throws InterruptedException`의 본문에 넣는다. `initCache()`, `initDb()`, `initConfig()`는 성공하면 반환하고 실패하면 런타임 예외를 던진다. `startService()`는 세 작업이 모두 성공했을 때 실행할 메서드다.

```java
CountDownLatch latch = new CountDownLatch(3);
java.util.concurrent.atomic.AtomicReference<Throwable> failure =
    new java.util.concurrent.atomic.AtomicReference<>();
for (Runnable init : java.util.List.<Runnable>of(
        () -> initCache(), () -> initDb(), () -> initConfig())) {
    executor.execute(() -> {
        try { init.run(); }
        catch (Throwable ex) { failure.compareAndSet(null, ex); }
        finally { latch.countDown(); }
    });
}
if (!latch.await(30, TimeUnit.SECONDS)) {
    throw new IllegalStateException("초기화 시간 초과");
}
if (failure.get() != null) {
    throw new IllegalStateException("초기화 실패", failure.get());
}
startService();
```

캐시와 설정 초기화는 성공하고 DB 초기화의 결과만 바꿔 보자. 30초는 세 작업을 제출한 뒤 `main`이 `latch.await(30, TimeUnit.SECONDS)`를 호출할 때부터 센다. DB 작업이 예외를 던져도 `finally`에서 카운트를 줄이므로, 대기가 풀린 뒤 `failure`까지 확인한다.

| DB 초기화 | `await()` | 이후 동작 |
|---|---|---|
| 성공 | `true` | `startService()` 호출 |
| 예외 발생 | `true` | `초기화 실패` |
| 30초가 지나도 진행 중 | `false` | `초기화 시간 초과` |

실패하면 `IllegalStateException`을 던진다. `초기화 실패`에는 DB 예외가 원인으로 남는다. `초기화 시간 초과`는 대기만 끝낸다. DB 작업은 계속 실행될 수 있어 실행기를 만든 쪽에서 작업 취소와 종료를 관리한다.

작업이 `countDown()` 전에 남긴 값은 대기가 성공한 뒤에 읽을 수 있다. 제출 자체가 거부되면 세 작업이 모두 참여한다는 전제가 깨지므로 시작 실패로 처리한다.

### 네 작업자가 다음 라운드로 함께 넘어가기

같은 객체의 `worker()`를 네 스레드에서 한 번씩 실행한다. `java.util.concurrent.*`를 가져오고, 각 라운드에서 작업 일부를 처리하는 `doPartialWork(round)`는 이미 구현했다고 가정한다. 모두 정상적으로 도착하면 취합 메시지는 열 번 출력된다.

```java
CyclicBarrier barrier = new CyclicBarrier(4,
    () -> System.out.println("라운드 종료, 결과 취합"));
void worker() throws Exception {
    for (int round = 0; round < 10; round++) {
        doPartialWork(round);
        barrier.await(30, TimeUnit.SECONDS);
    }
}
```

한 라운드의 마지막 참가자가 배리어 액션(barrier action)을 실행한 뒤 대기자들이 다음 라운드로 갈 수 있다. 먼저 온 세 작업자는 마지막 한 작업자를 기다린다. 네 작업자가 CPU에서 동시에 재개될 필요는 없다.

고정 풀의 워커가 **세 개**뿐이면 첫 라운드부터 막힌다. 세 워커는 `await()`에서 네 번째 작업을 기다리고 그 작업은 큐에서 빈 워커를 기다린다.

대기 제한을 450ms로 줄였다. 앞의 래치에서는 제한 시간이 지나면 `false`가 돌아왔다. 배리어에서는 먼저 시간이 만료된 작업이 `TimeoutException`을 받았다. 이때 배리어가 깨져 나머지 세 작업은 뒤늦게 시작한 네 번째 작업까지 모두 `BrokenBarrierException`을 받았다.

네 작업이 모두 끝난 뒤 **워커가 네 개인 풀**에서 다시 실행했다. JBR 25와 Oracle JDK 27에서 취합 횟수는 재시도 직전의 배리어 상태에 따라 달랐다.

- 깨진 배리어를 그대로 쓰면 네 작업 모두 첫 `await()`에서 `BrokenBarrierException`을 받아 한 번도 취합하지 못했다.
- 새 배리어를 만들거나 이전 배리어를 `reset()`하고 시작하면 10라운드 모두 취합했다.

한 작업자가 `doPartialWork()`에서 실패해 도착하지 못하면 배리어는 그 실패를 알 수 없다. 배리어가 다른 이유로 먼저 깨지지 않았다면 30초를 먼저 채운 참가자는 `TimeoutException`, 같은 세대의 다른 대기자는 `BrokenBarrierException`을 받는다.

세 참가자가 기다릴 때 네 번째가 도착하고 배리어 액션이 `IllegalStateException("취합 실패")`를 던지게 했다. JBR 25와 Oracle JDK 27에서 배리어는 깨졌고 참가자별 `await()` 결과는 달랐다.

- 마지막 참가자는 액션이 던진 예외 객체를 그대로 받았다.
- 먼저 기다리던 세 참가자는 `BrokenBarrierException`을 받았다. 각 예외의 `getCause()`는 `null`이었다.

취합 실패 원인을 남기려면 액션을 실행한 참가자의 원래 예외를 기록한다.

## 실무 관점
- `Semaphore`의 허가증 3개는 동시 사용량을 제한한다. 세 작업이 바로 끝나면 같은 초에 더 많은 작업도 실행될 수 있다. 획득에 성공한 작업은 자원 사용을 마치면 예외가 나도 허가증을 돌려준다.
- `CountDownLatch`는 0이 되면 계속 열린다. 다음 준비 작업까지 기다리려면 새 래치를 사용한다.
- `CyclicBarrier`에서 기다리다가 인터럽트나 시간 초과가 발생하면 해당 세대가 깨지고 나머지 대기자도 실패할 수 있다. 다음 라운드에 참여할 작업자들이 준비됐는지 확인한다.

**`reset()`을 호출한 직후에도 배리어가 깨져 있을까?** 네 자리 배리어에 세 작업자가 도착해 대기하는 동안 관리 스레드에서 초기화했다. JBR 25와 Oracle JDK 27에서 이전 참가자와 새 참가자의 결과를 비교했다.

```text
이전 세대 · 세 명 대기
  reset() → 세 명 모두
  BrokenBarrierException

새 세대 · isBroken() → false
  네 명 도착 → 네 명 통과
```

기존 대기자는 실패하지만 새 세대는 바로 시작된다. 이전 라운드의 네 번째 작업자가 뒤늦게 도착하면 새 세대에 끼어들 수 있다. 라운드를 확실히 분리해야 한다면 새 배리어를 준비하는 방법도 있다.

### 비동기 작업에서는 실제 자원 사용 수명에 맞춰 반환한다
`Semaphore(1)`로 동시에 소켓을 읽는 작업을 한 건으로 제한한다. `supplyAsync()`의 작업이 허가증 하나를 얻어 `read()`에 들어갈 때 호출자가 [[CompletableFuture#Future의 타임아웃과 공급자 작업 종료|Future에 100ms 한도]]를 걸었다. [[소켓 프로그래밍 기초#읽기 타임아웃과 요청 전체 마감은 다르다|소켓 읽기 한도]]는 3초다.

Oracle JDK 25·27에서 로컬 서버의 응답을 보류하고 허가증을 돌려주는 위치만 바꿔 각각 실행했다. Future가 시간 초과로 끝나고 완료 콜백까지 돌아온 직후에 다른 작업이 `tryAcquire()`를 호출했다.

- `whenComplete`가 허가증을 돌려주자 다음 작업의 `tryAcquire()`는 `true`였다. 첫 작업은 여전히 읽는 중이었다.
- 첫 작업이 `read()`를 마치고 `finally`에서 허가증을 돌려주도록 바꾸자 같은 시점의 `tryAcquire()`는 `false`였다.

두 실행 모두 확인을 마친 뒤 읽기 한도 3초가 지나기 전에 서버가 `A`를 보냈다. `read()`는 65를 반환했고 Future에는 시간 초과가 남았다.

- **작업이 시작됐다면** DB 연결도 마찬가지로 다 쓴 뒤 `finally`에서 허가증을 반환하거나, 클라이언트가 보장하는 실제 종료 신호에 연결한다.
- **획득에 실패했다면** 돌려줄 허가증이 없다. `tryAcquire()`가 `false`를 반환하거나 `acquire()`가 인터럽트로 실패했는데 `release()`하면 초기 개수보다 허가증이 많아질 수 있다. [[#동시 DB 사용을 세 건으로 제한하기|세 건만 허용한 예제]]에서 `acquire()`를 `try` 바깥에 둔 이유다.
- **제출 전에 확보했다면** 제출 거부나 시작 전 취소 때 누가 반환할지 정한다. 작업과 호출자가 중복 반환하지 않도록 한다.

## 심화 Q&A

### Q. 다른 스레드가 대신 반환할 수 있는 것은 락인가, 허가증인가?
`Semaphore(1)`은 허가증을 얻은 A와 돌려주는 B가 달라도 된다. 소유 스레드가 없고 재진입을 허용하는 기능도 없다. A가 자원을 준비하고 B가 다 쓴 뒤 반환하는 경우에 쓸 수 있다.

`ReentrantLock`은 소유 스레드만 해제할 수 있고 재진입(reentrancy)과 `Condition`을 지원한다. 같은 스레드가 임계 구역을 보호하고 해제할 때는 `ReentrantLock`이나 `synchronized`를 쓴다.

### Q. `finally`에서 `countDown()`을 호출해도 래치가 안 열리는 경우는?
작업이 시작되지 않으면 본문의 `finally`도 실행되지 않는다. JBR 25와 Oracle JDK 27에서 카운트 1인 래치를 만들고, `finally`에서 `countDown()`하는 작업을 `FutureTask`로 감쌌다.

1. `run()` 전에 `cancel(false)`를 호출하자 `true`가 돌아왔다.
2. 이후 `run()`을 호출해도 본문은 실행되지 않아 카운트가 1이었다.
3. `await(0, TimeUnit.NANOSECONDS)`는 `false`를 반환했다.

[[인터럽트와 작업 취소#취소 신호가 자원에 미치는 영향|작업 본문에 진입한 뒤]]에는 `cancel(false)`가 `true`여도 작업이 계속될 수 있다. 본문이 끝나 `finally`까지 실행되면 카운트는 0이 되지만 `get()`은 취소를 알린다.

제출 거부와 미시작 취소를 누가 처리할지 정하고 대기에는 상한을 둔다. 카운트가 0이 되더라도 성공 여부는 각 작업의 결과로 확인한다.

### Q. `CyclicBarrier`의 취합 작업은 누가 실행하는가?
마지막에 도착한 참가자가 취합 작업(`barrierAction`)을 실행한다. 매 라운드 마지막 워커가 달라지면 그 안에서 읽은 `ThreadLocal`도 달라질 수 있다. 네 명의 결과가 필요하다면 각자 `await()` 전에 공유 결과에 기록하고 액션에서 네 값을 모은다.

### Q. 공정한 세마포어에서도 앞지를 수 있을까?
시간 제한 없는 `tryAcquire()`·`tryAcquire(n)`은 공정 모드(fair)에서도 대기자를 앞지를 수 있다. 즉시 시도에도 공정성을 적용하려면 `tryAcquire(0, TimeUnit.SECONDS)`처럼 시간 제한형을 쓴다. 이 호출은 인터럽트도 확인한다.

공정 모드는 내부 순서 결정 지점에서 먼저 기다린 요청을 우선한다. 비공정 모드에서는 새 요청이 앞지르는 일(barging)이 반복돼 오래 기다린 스레드가 계속 밀릴 수 있다.

각 경우에 허가증 2개로 시작하고, 먼저 3개를 요청한 작업을 대기열에 넣는다. 새 작업이 2개를 즉시 요청하면 다음처럼 달라진다. `SECONDS`는 `TimeUnit.SECONDS`다.

| 새 작업의 호출 | 공정 모드 | 비공정 모드 |
|---|---|---|
| `tryAcquire(2)` | 성공 | 성공 |
| `tryAcquire(2, 0, SECONDS)` | 실패 | 성공 |

공정 모드의 시간 제한형 호출은 먼저 기다린 작업을 앞지르지 않으므로, 지금 쓸 수 있는 허가증이 두 개 남아 있어도 실패한다.

### Q. 매 라운드와 최종 정리는 누가 기다릴까?
네 작업자가 열 라운드를 함께 진행한다면 매 라운드는 작업자끼리, 마지막 정리는 메인 스레드가 기다린다.

- 작업자는 매 라운드 `CyclicBarrier(4)`에서 네 명이 모두 도착할 때까지 기다린다.
- 각자 마지막 정리를 마치면 `CountDownLatch(4)`의 `countDown()`을 한 번씩 호출한다. 메인 스레드는 이 래치만 기다리고 성공 여부는 작업별 결과로 확인한다.

## 관련 개념
- [synchronized와 Lock](synchronized와%20Lock.md)
- [BlockingQueue](BlockingQueue.md)
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)

## 참고 자료

- [Java SE 25 Semaphore](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html) — 다중 허가증과 공정성, 소유권, 획득 실패, 무시간 제한 `tryAcquire` 예외.
- [Java SE 25 CountDownLatch](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html) — 일회성·완료 신호·대기 시간 초과 시 반환값·happens-before.
- [Java SE 25 CyclicBarrier](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html) — 시간 초과로 깨진 배리어에서 다시 `await()`할 때의 예외, 배리어 액션의 실행·실패 조건.
- [OpenJDK 25 CyclicBarrier 소스](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/CyclicBarrier.java#L192-L253) — 배리어 액션 실패 전파와 대기자 예외 생성.
- [Java SE 27 CyclicBarrier](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CyclicBarrier.html#reset()) — reset 시 대기자의 BrokenBarrierException과 장벽 재사용.
- [Java SE 25 CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — cancel·orTimeout의 결과 완료와 실제 작업 종료의 구분.
- [Java SE 25 Socket.setSoTimeout](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/Socket.html#setSoTimeout(int)) — 소켓 입력 스트림의 읽기 한도와 설정 단위.
- [Java SE 25 FutureTask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/FutureTask.html) — 실행 전 취소 성공 시 본문 실행 여부.
