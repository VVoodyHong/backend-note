---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "semaphore", "countdownlatch", "cyclicbarrier", "concurrency"]
updated: 2026-12-01
---

# Semaphore와 CountDownLatch와 CyclicBarrier

## 핵심 정의
`java.util.concurrent`의 세 클래스는 스레드가 언제 진행할지 조율(coordination)한다. 동시 연결을 제한하려면 `Semaphore`의 허가증(permit)을 사용하고, 준비 작업이 모두 끝날 때까지 기다리려면 `CountDownLatch`의 카운트를 사용한다.

`CyclicBarrier`는 참여 스레드가 같은 지점에 모두 도착한 뒤 다음 단계로 넘어가게 한다. 같은 참가자들이 이런 단계를 반복할 때 재사용할 수 있다.

## 동작 원리 / 구조

| 도구 | 무엇을 기다리고 누가 해제하는가? |
|---|---|
| `Semaphore` | 허가증이 없으면 대기한다. 다른 스레드도 `release()`로 보충할 수 있다. |
| `CountDownLatch` | `countDown()`으로 카운트가 0이 되면 모든 대기자가 통과한다. |
| `CyclicBarrier` | 정해진 수의 참가자가 `await()`에 도착하면 함께 통과한다. |

래치는 한 번 0이 되면 열린 상태로 남는다. 배리어는 마지막 도착자가 선택적인 배리어 액션을 마치면 다음 라운드에 재사용할 수 있다.

### 동시 DB 사용을 세 건으로 제한하기

세 작업이 허가증을 하나씩 얻으면 네 번째 작업은 `acquire()`에서 기다린다. 먼저 끝난 작업이 허가증 하나를 돌려준 뒤에야 한 작업이 더 들어갈 수 있다.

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

### 초기화 세 건의 완료와 성공 확인하기

캐시·DB·설정 초기화를 각각 한 작업에 맡긴다. 아래는 작업자 1·2·3 순서로 끝난 한 실행이다. 완료 순서와 무관하게 카운트가 0이면 `main`의 대기가 풀린다.

```mermaid
sequenceDiagram
    accTitle: 작업 세 건이 끝나야 풀리는 래치
    accDescr: main이 초기 카운트 3인 래치에 await한다. 서로 다른 세 작업자의 countDown으로 카운트가 2, 1, 0이 되고 그때 main이 진행할 수 있다.
    participant M as main
    participant L as 래치
    participant W as 작업자 1–3
    M->>L: await()
    W->>L: 1번 완료 · 2 남음
    W->>L: 2번 완료 · 1 남음
    W->>L: 3번 완료 · 0 도달
    L-->>M: 대기 해제
```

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
if (!latch.await(30, TimeUnit.SECONDS)) throw new IllegalStateException("초기화 시간 초과");
if (failure.get() != null) throw new IllegalStateException("초기화 실패", failure.get());
startService();
```

세 작업 모두 제출에 성공했다고 가정한다. 제출이 거부되면 시작 실패로 처리한다. `finally`는 초기화가 실패해도 완료를 알린다. 그래서 `await()`가 성공한 다음에 `failure`까지 확인하고 서비스를 연다. 작업이 `countDown()` 전에 남긴 값은 대기가 성공한 뒤에 읽을 수 있다. 30초 안에 0에 도달하지 못하면 `await()`는 `false`를 반환하고 초기화 작업은 계속될 수 있다.

### 네 작업자가 다음 라운드로 함께 넘어가기

```java
CyclicBarrier barrier = new CyclicBarrier(4, () -> System.out.println("라운드 종료, 결과 취합"));
void worker() throws Exception {
    for (int round = 0; round < 10; round++) {
        doPartialWork(round);
        barrier.await(30, TimeUnit.SECONDS);
    }
}
```

한 라운드의 마지막 참가자가 배리어 액션(barrier action)을 실행한 뒤 대기자들이 다음 라운드로 갈 수 있다. 먼저 온 세 작업자는 마지막 한 작업자를 기다린다. 네 작업자가 CPU에서 동시에 재개될 필요는 없다.

한 작업자가 `doPartialWork()`에서 실패해 도착하지 못하면 배리어는 그 실패를 알 수 없다. 다른 이유로 깨지지 않는 한, 가장 먼저 30초 대기가 만료된 참가자는 `TimeoutException`, 같은 세대의 다른 대기자는 `BrokenBarrierException`을 받는다.

## 실무 관점
- `Semaphore`는 외부 자원(DB 커넥션, 외부 API 호출, 파일 핸들) 동시 사용량을 제한하는 동시성 스로틀링(throttling) 용도로 흔히 쓰인다. 초당 요청 수를 제한하는 rate limiter와 달리 동시 사용 수를 제한한다. 스레드 풀 크기 제한과 별개로, "동시에 이 자원을 쓸 수 있는 개수"를 명시적으로 통제하고 싶을 때 적합하다.
- `Semaphore.acquire()`와 `release()`의 짝을 맞추지 않는 실수(예외 발생 시 `release()` 누락)가 흔하다. `try-finally`로 반드시 반환을 보장해야 하며, 그렇지 않으면 허가증이 서서히 고갈되어 결국 모든 스레드가 영원히 `acquire()`에서 대기하는 자원 고갈 장애로 이어진다.
- `CountDownLatch`는 재사용이 불가능하므로, 반복적인 라운드 동기화가 필요하면 `CyclicBarrier`를 쓰거나 매 라운드 새 `CountDownLatch`를 생성해야 한다. `CountDownLatch`를 재사용하려는 시도(카운트가 0이 된 뒤 다시 세팅) 자체가 API로 지원되지 않는다는 점을 헷갈리는 경우가 많다.
- `CyclicBarrier`는 await 중 인터럽트·타임아웃, barrierAction 실패 또는 reset 등으로 현재 세대가 broken 상태가 되면, 이미 대기 중이던 다른 스레드는 BrokenBarrierException을 받는다. 원인이 된 스레드는 InterruptedException·TimeoutException·액션 예외를 받을 수 있다. await에 도달하기 전 일반 작업에서 발생한 예외는 배리어가 자동 감지하지 못한다. 인터럽트·타임아웃·액션 실패로 깨진 세대는 `reset()` 없이 정상 대기에 재사용할 수 없다. 반면 `reset()` 자체는 기존 대기자를 실패시키고 새 정상 세대를 시작하므로, reset 후에도 계속 broken이라는 뜻은 아니다. 재시작할 참가자들을 별도로 동기화하지 않으면 서로 다른 작업 라운드가 섞일 수 있어 새 배리어를 만드는 방법도 검토한다.
- `Semaphore(1)`은 상호 배제 락처럼 보이지만 `ReentrantLock`과 달리 소유권(ownership) 개념이 없다. 즉 스레드 A가 `acquire()`한 허가를 스레드 B가 `release()`할 수 있다. 이 특성은 "생산자가 만들고 소비자가 반환하는" 비대칭적 신호 전달에는 유용하지만, 단순 상호 배제 목적이라면 오히려 실수를 유발할 수 있어 용도를 명확히 구분해야 한다.

### 비동기 작업에서는 실제 자원 사용 수명에 맞춰 반환한다
허가증은 획득에 성공한 경우에만 반환한다. `tryAcquire`가 false를 반환하거나 `acquire`가 인터럽트로 실패했는데 공통 finally에서 `release()`하면 허가증이 부풀어 동시성 제한이 깨진다. Semaphore는 초기 허가증 수를 자동 상한으로 강제하지 않는다. 위 예제가 `acquire()`를 try 바깥에 둔 이유다.

또한 `CompletableFuture.whenComplete((v, e) -> semaphore.release())`를 붙인 Future가 취소·타임아웃으로 먼저 완료되면, 실제 외부 호출이 계속되는데 허가증만 돌아갈 수 있다. 자원을 쓰는 작업 본문의 finally에서 사용 종료·반납에 맞춰 반환하거나, 클라이언트가 보장하는 실제 종료 신호에 연결한다. 제출 전에 허가증을 잡는 설계에서는 제출 거부·미시작 취소의 반환 책임까지 따로 정하고 이중 반환을 막는다.

## 심화 Q&A

### Q. `Semaphore(1)`과 `ReentrantLock`이 둘 다 동시 접근을 1개로 제한하는데 실무에서 어떤 기준으로 선택하는가?
`ReentrantLock`은 소유 스레드만 해제할 수 있고 재진입(reentrant)이 가능하며 `Condition`을 지원해 "임계 구역 보호"라는 목적에 최적화되어 있다. `Semaphore(1)`은 소유권이 없어 다른 스레드가 대신 `release()`할 수 있고 재진입 개념도 없다. 따라서 자원 접근을 상호 배제하려면 `ReentrantLock`/`synchronized`가 적합하고, "다른 스레드에게 자원 사용 권한을 넘겨주는" 신호(signal) 패턴(예: A가 자원을 준비하고 B가 다 쓴 뒤 반환)이 필요하면 `Semaphore`가 더 자연스럽다.

### Q. `CountDownLatch`의 카운트가 0이 되기 전에 `await()`를 호출한 스레드가 타임아웃 없이 무한정 기다리면 어떤 문제가 생기는가?
카운트를 감소시켜야 할 작업 스레드 중 하나가 예외로 죽거나 데드락에 빠져 `countDown()`을 호출하지 못하면, `await()` 중인 모든 스레드가 영원히 깨어나지 못하는 응답 없음(hang) 상태가 된다. `countDown()`은 `finally` 블록에서 호출해 작업 성공/실패와 무관하게 카운트가 반드시 줄어들도록 설계하거나, `await(timeout, unit)`으로 타임아웃을 두어 무한 대기를 방지하는 것이 안전하다.

### Q. `CyclicBarrier`에서 barrierAction이 어느 스레드에서 실행되는지가 왜 중요한가?
barrierAction은 배리어를 채운 "마지막으로 도착한 스레드"가 실행한다. 즉 어떤 워커가 마지막이 될지는 실행마다 달라질 수 있으므로, barrierAction 안에서 스레드 로컬 상태(`ThreadLocal`)에 의존하거나 특정 워커의 문맥을 가정하는 코드를 넣으면 실행마다 다른 스레드 문맥에서 동작해 예측 불가능한 버그가 생길 수 있다. barrierAction은 공유 상태에만 의존하는 순수한 집계/로깅 용도로 제한하는 것이 안전하다.

### Q. `Semaphore`의 공정 모드(fair)와 비공정 모드는 어떤 상황에서 차이가 드러나는가?
비공정 모드에서는 허가가 반환될 때 새 요청이 대기 중인 스레드보다 먼저 가져갈 수 있다(barging). 대기가 길어진 스레드가 계속 밀리는 기아(starvation)가 생길 수 있다. 공정 모드는 내부 순서 결정 지점의 대기자를 우선한다.

시간 제한을 받지 않는 `tryAcquire()`·`tryAcquire(n)`은 공정 모드에서도 앞지를 수 있다. 즉시 시도에서 공정성을 적용하려면 `tryAcquire(0, TimeUnit.SECONDS)`처럼 시간 제한형을 사용한다. 이 호출은 인터럽트도 확인한다.

먼저 기다린 작업이 허가증 3개를 요청하면, 2개가 남아 있어도 뒤에서 2개를 요청한 작업의 획득이 지연될 수 있다. 이런 경우 공정성에 따른 대기 시간과 처리량을 함께 측정한다.

### Q. `CountDownLatch`와 `CyclicBarrier`를 조합해서 쓰는 실무 상황이 있는가?
있다. 예를 들어 여러 워커가 각자 데이터를 준비(phase 1)한 뒤, 전원이 준비를 마쳐야 다음 계산 단계(phase 2)로 넘어가고, 이 사이클을 여러 라운드 반복해야 하는 배치 작업이라면 `CyclicBarrier`가 라운드마다의 동기화를 담당한다. 여기에 더해 "전체 배치가 완전히 끝났음"을 메인 스레드에 한 번만 알려야 한다면, 마지막 라운드 종료 시점에 별도의 `CountDownLatch`를 `countDown()`해서 메인 스레드가 `await()`로 최종 종료를 감지하게 만드는 조합이 흔하다. 반복 동기화는 `CyclicBarrier`, 일회성 완료 신호는 `CountDownLatch`로 역할을 나누는 것이 핵심이다.

## 관련 개념
- [synchronized와 Lock](synchronized와%20Lock.md)
- [BlockingQueue](BlockingQueue.md)
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)

## 참고 자료

- [Java SE 25 Semaphore](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html) — 다중 허가증과 공정성, 소유권, 획득 실패, 무시간 제한 `tryAcquire` 예외.
- [Java SE 25 CountDownLatch](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html) — 일회성·완료 신호·happens-before.
- [Java SE 25 CyclicBarrier](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html) — broken 원인·예외 종류·barrierAction.
- [Java SE 27 CyclicBarrier](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CyclicBarrier.html#reset()) — reset 시 대기자의 BrokenBarrierException과 장벽 재사용.
- [Java SE 25 CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — cancel·orTimeout의 결과 완료와 실제 작업 종료의 구분.
