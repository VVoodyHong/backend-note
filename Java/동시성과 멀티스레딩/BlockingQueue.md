---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "blockingqueue", "concurrency", "producer-consumer", "backpressure"]
updated: 2026-12-01
---

# BlockingQueue

## 핵심 정의
생산자(producer)가 만든 작업을 소비자(consumer)에게 안전하게 넘길 때 `BlockingQueue`를 쓸 수 있다. 공간이 없는 큐에서 `put()`은 공간이 생길 때까지 대기하고, 빈 큐에서 `take()`는 원소가 들어올 때까지 대기한다.

생산자가 더 넣을 수 없을 때 기다리도록 하는 것이 배압(backpressure)이다. 즉시 반환하거나 시간을 제한해야 하면 `offer()`와 `poll()`의 해당 오버로드를 선택한다.

`java.util.concurrent` 패키지에 속하며, `ExecutorService`의 작업 큐, 로그 비동기 처리, 이벤트 버퍼링 등 실무 전반의 생산자-소비자 구조에서 기반 컴포넌트로 쓰인다.

## 동작 원리 / 구조

### 공간이 차거나 원소가 없을 때의 선택

| 구현체 | 공간과 전달 조건 |
|---|---|
| `ArrayBlockingQueue` | 고정 크기 원형 배열. 가득 차면 `put` 대기. 공정 모드 선택 가능 |
| `LinkedBlockingQueue` | 연결 노드. 용량을 생략하면 상한은 2³¹−1개 |
| `PriorityBlockingQueue` | 힙 기반, 별도 용량 한도 없음. 비어 있으면 `take` 대기 |
| `SynchronousQueue` | 용량 0. 받을 소비자와 만나야 전달 완료 |
| `DelayQueue` | 힙 기반, 별도 용량 한도 없음. `take`와 `poll`은 만료된 머리만 제거 |

각 메서드는 블로킹 여부와 실패 처리 방식에 따라 네 가지 계열로 나뉜다.

| 공간·원소가 없을 때 | 삽입 | 제거 |
|---|---|---|
| 예외 | `add(e)` | `remove()` |
| 즉시 반환 | `offer(e)` → false | `poll()` → null |
| 가능해질 때까지 대기 | `put(e)` | `take()` |
| 제한 시간까지 대기 | 시간 제한 `offer` | 시간 제한 `poll` |

시간 제한 메서드는 `offer(e, time, unit)`과 `poll(time, unit)`이다. 기한이 지나면 각각 `false`와 `null`을 반환한다.

### 한 칸 큐에서 B가 들어갈 때

먼저 한 스레드에서 A를 넣고, 자리가 없을 때의 즉시 반환과 자리가 생긴 뒤의 성공을 확인한다. 이 입력에서는 각 `take()` 전에 원소가 이미 있다.

```java
var queue = new LinkedBlockingQueue<String>(1);
queue.put("A");
System.out.println(queue.offer("B")); // false
System.out.println(queue.take());     // A
queue.put("B");
System.out.println(queue.take());     // B
```

이제 같은 한 칸 큐에 A를 채우고 생산자와 소비자를 서로 다른 스레드로 실행한다. 생산자의 `put(B)`는 소비자가 `take()`로 A를 꺼내 자리를 만든 뒤에야 반환할 수 있다.

```mermaid
sequenceDiagram
    accTitle: 용량 한 칸에서 기다리는 생산자와 소비자
    accDescr: A가 들어 있는 큐에 생산자가 B를 넣으려 하자 대기한다. 소비자가 A를 가져가면 생산자가 B를 넣고 돌아와 큐에 B가 남는다.
    participant P as 생산자
    participant Q as BlockingQueue
    participant C as 소비자
    Note over Q: 단순화 예시, 용량 1, 큐에 A
    P->>Q: put(B)
    Note over P,Q: 공간이 없어 put이 반환되기 전 대기
    C->>Q: take()
    Q-->>C: A 반환, 공간 확보
    Q-->>P: B 삽입 후 put 반환
    Note over Q: 큐에 B
```

`LinkedBlockingQueue`는 삽입 락(putLock)과 제거 락(takeLock)을 분리해 생산자와 소비자가 동시에 각자의 락만 잡으면 되므로, 단일 락을 쓰는 `ArrayBlockingQueue`보다 생산자·소비자가 모두 활발한 상황에서 처리량이 높을 수 있지만 노드 할당 등 비용도 비교해야 한다. `size()`는 AtomicInteger를 읽으며 두 락을 잡지 않는다. `clear()`·`toArray()` 등의 전체 구조 연산은 양쪽 락이 필요할 수 있다.

큐 삽입 이전의 쓰기는 다른 스레드가 그 요소를 접근·제거한 이후 작업에 happens-before를 제공한다. 삽입 후 가변 객체를 계속 수정하는 것은 별도 동기화가 필요하다. null 요소와 표준 close 연산은 지원하지 않으므로 종료는 인터럽트·종료 표식·별도 프로토콜로 설계한다.

## 실무 관점
- 무제한 큐(`LinkedBlockingQueue` 기본 생성자, `PriorityBlockingQueue`, `DelayQueue`)를 그대로 쓰면 소비 속도가 생산 속도를 못 따라갈 때 큐가 무한정 자라 메모리 부족(OOM)으로 이어진다. 이는 [[ExecutorService와 스레드 풀]]에서 다룬 스레드 풀 큐 문제와 같은 원인이다. `LinkedBlockingQueue`처럼 상한을 지정할 수 있는 구현체는 용량을 제한한다. `PriorityBlockingQueue`의 initialCapacity는 상한이 아니며 `DelayQueue`도 용량 제한 기능이 없으므로, 필요하면 진입 허가나 별도 유한 버퍼로 대기 작업 수를 제한한다.
- `SynchronousQueue`는 버퍼가 전혀 없어 `put()`한 생산자는 소비자가 `take()`·`poll()` 같은 제거 연산으로 직접 받아갈 때까지 기다린다. 대기 중 인터럽트로 중단될 수도 있다. `Executors.newCachedThreadPool()`은 이 큐의 비블로킹 `offer()`로 작업을 인계하려 하고, 받을 스레드가 없으면 새 스레드 생성을 시도한다. 실행기가 작업을 제출할 때 `put()`으로 기다리는 구조는 아니다.
- 생산자와 소비자의 처리 속도 차이가 크게 벌어지는 상황(버스트 트래픽)에서는 유한 용량 큐 + 적절한 백오프/재시도 또는 `offer(timeout)`을 이용한 명시적 실패 처리가 무한 대기보다 안전하다. `put()`만 쓰면 큐가 가득 찼을 때 생산자 스레드가 통제 불가능하게 오래 블로킹될 수 있다.
- `take()`/`put()`은 인터럽트에 반응하는 메서드이므로, 스레드 종료 로직에서 `InterruptedException`을 단순히 무시하지 말고 `Thread.currentThread().interrupt()`로 인터럽트 상태를 복원하거나 루프를 빠져나가는 처리를 해야 한다. 이를 빼먹으면 종료 신호가 무시되고 소비자 스레드가 애플리케이션 셧다운을 막는 원인이 된다.
- `PriorityBlockingQueue`는 우선순위가 같은 요소 간 순서(FIFO)를 보장하지 않는다는 점, 그리고 요소가 `Comparable`이거나 별도 `Comparator`가 필요하다는 점을 놓치기 쉽다.

## 심화 Q&A

### Q. `BlockingQueue`가 내부적으로 `wait()`/`notify()` 대신 `Condition`을 쓰는 구현이 많은 이유는?
`ArrayBlockingQueue`는 `ReentrantLock` 하나에 두 조건(Condition)을 둔다. `LinkedBlockingQueue`는 `putLock`과 `takeLock`에 하나씩 둔다. 두 구현 모두 공간을 기다리는 스레드와 항목을 기다리는 스레드를 `notFull`, `notEmpty`로 구분해 깨운다.

내장 모니터에는 대기 집합이 하나여서 `notifyAll()`로 깨울 때 삽입 대기와 제거 대기를 구분하지 못한다. 각 조건으로 대기를 분리하는 방식은 [[synchronized와 Lock]]에서 다룬다.

### Q. `remainingCapacity()`가 양수이면 다음 삽입이 성공하는가?
A. OpenJDK 25 `LinkedBlockingQueue`의 `size()`와 `remainingCapacity()`는 원자적 카운터를 읽은 시점의 값이다. 빈 슬롯을 확인한 직후 다른 생산자가 먼저 채울 수 있다. 즉시 넣을 수 있을 때만 받아야 한다면 `offer()`의 반환값을 사용하고, 일정 시간까지 기다릴 수 있다면 시간 제한이 있는 `offer()`를 사용한다.

### Q. 유한 용량 큐의 배압은 어떤 범위를 제한하고 무엇을 보장하지 않는가?
용량 1에서 B의 `put()`은 소비자가 A를 **꺼낼 때** 진행할 수 있다. A의 업무 처리가 끝날 때까지 기다리는 방식은 아니다. 이 배압은 큐에 보관하는 항목 수를 제한한다. 큐 밖에서 대기하는 요청, 실행 중인 작업, 새 재시도도 제한하려면 각각의 허용량과 시간 예산을 정한다.

### Q. `SynchronousQueue`를 "큐"라고 부르지만 실제로 요소를 저장하지 않는다는 것이 어떤 실무적 함의를 가지는가?
내부 저장 공간이 0이므로 `size()`는 항상 0을 반환하고 삽입은 다른 스레드의 제거 연산과 짝을 맞춰야 한다. `put()`의 상대는 `take()`뿐 아니라 `poll()`·시간 제한 poll도 될 수 있다. `put()`의 정상 반환은 객체를 인계했다는 뜻이며, 수신자의 업무 처리 완료까지 기다리는 것은 아니다. 이 핸드오프(hand-off)는 작업을 쌓지 않고 수신 가능한 스레드에게 넘길 때(예: `newCachedThreadPool`) 적합하지만 일반적인 생산자-소비자 버퍼링을 제공하지 않는다.

### Q. `DelayQueue`에서 지연 시간이 아직 끝나지 않은 요소가 존재할 때 `take()`를 호출한 소비자는 어떻게 동작하는가?
아직 만료되지 않은 예약 A 한 건이 있다. 같은 순간에 호출하면 값이 이렇게 달라진다.

| 호출 | 결과 |
|---|---|
| `size()` | 1 |
| `peek()` | A |
| `poll()` | `null` |

`take()`는 꺼낼 수 있는 첫 예약이 만료될 때까지 기다린다. 기다리는 중에 만료가 더 빠른 B가 들어오면 대기 시간을 다시 계산한다. 소비자가 반환을 받는 실제 시각에는 스레드 스케줄링 시간도 영향을 준다.

A를 지금 취소하려면 `remove(A)`로 항목을 지정한다. 인자 없는 `remove()`는 만료된 머리를 꺼내므로, 위 상태에서는 `NoSuchElementException`을 던진다. 재시도 예약의 존재 여부는 `poll()`의 결과만으로 판단할 수 없다.

### Q. 큐가 비었거나 종료 표식을 넣었다면 모든 작업이 끝났다고 볼 수 있는가?
A. `isEmpty()`는 이후 생산자가 다시 넣는 작업과 이미 소비자가 꺼내 처리 중인 작업을 포함하지 않는다. 종료는 신규 생산 중단 → 진행 중 생산 정리 → 소비자 종료 → 처리 완료 대기처럼 별도의 생명주기 프로토콜로 정한다. 종료 표식(poison pill)을 쓰면 소비자 수와 큐의 순서 정책도 고려해야 한다. 우선순위 큐에서는 표식이 미처리 작업보다 먼저 제거될 수 있다.

### Q. drainTo로 다른 컬렉션에 옮기면 두 자료구조에 걸친 트랜잭션인가?
A. 대상 컬렉션의 `add()`가 실패하면 일부 요소가 한쪽에만 남거나 양쪽에 남거나 양쪽에서 빠질 수 있다. OpenJDK 25·27의 `ArrayBlockingQueue`와 `LinkedBlockingQueue`에서 대상 `add()`가 요소를 삽입한 뒤 예외를 던지면, 그 요소가 원본 큐와 대상에 모두 남는다. 배치 소비를 재시도할 때는 이미 옮긴 요소와 중복 처리 가능성을 고려한다. 큐에서 제거했다는 사실과 업무 처리가 성공했다는 사실도 분리한다.

## 관련 개념
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [Semaphore와 CountDownLatch와 CyclicBarrier](Semaphore와%20CountDownLatch와%20CyclicBarrier.md)
- [synchronized와 Lock](synchronized와%20Lock.md)
- [ConcurrentHashMap](../컬렉션과%20스트림/ConcurrentHashMap.md)

## 참고 자료

- [Java SE 25 BlockingQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html) — 메서드 종류·null·메모리 일관성·종료와 drainTo의 실패 경계.
- [Java SE 25 LinkedBlockingQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html#remainingCapacity()) — 용량 조회와 실제 삽입 사이의 경쟁.
- [OpenJDK jdk-25-ga LinkedBlockingQueue](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java) — size AtomicInteger·2-lock·Condition.
- [Java SE 25 DelayQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/DelayQueue.html) — peek과 만료된 제거 구분.
- [Java SE 25 PriorityBlockingQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/PriorityBlockingQueue.html) — initialCapacity는 저장 상한이 아니며 동일 우선순위 순서는 별도 보장하지 않음.
- [Java SE 25 SynchronousQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/SynchronousQueue.html) — 용량 0과 put/take·poll 인계 계약.
- [OpenJDK jdk-25+36 ThreadPoolExecutor](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java) — execute의 offer·워커 생성·거부 분기.
- [OpenJDK jdk-25+36 Executors](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/util/concurrent/Executors.java) — newCachedThreadPool의 큐와 풀 구성.
