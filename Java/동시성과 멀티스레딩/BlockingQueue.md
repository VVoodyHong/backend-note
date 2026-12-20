---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "blockingqueue", "concurrency", "producer-consumer", "backpressure"]
aliases: ["블로킹 큐"]
updated: 2026-12-20
---

# BlockingQueue

## 핵심 정의
생산자(producer)가 만든 작업을 소비자(consumer)에게 안전하게 넘길 때 `BlockingQueue`를 쓸 수 있다. 공간이 없는 큐에서 `put()`은 [[#Q. 한 칸 큐에 B가 들어갔다면 A의 처리가 끝났는가?|공간이 생길 때까지 대기]]하고, 빈 큐에서 `take()`는 원소가 들어올 때까지 대기한다.

비동기 로깅에서 로그를 쌓는 쪽이 기록하는 쪽보다 빠르면 **몇 건까지 보관할지**부터 정한다. 큐가 찼을 때 생산자를 기다리게 해 유입을 늦추면 배압(backpressure)이 걸린다. **기다릴 시간**은 별도로 정한다. 즉시 반환하거나 시간 제한을 두려면 `offer()`와 `poll()`의 해당 오버로드를 쓴다.

## 동작 원리 / 구조

### 공간이 차거나 원소가 없을 때의 선택

| 구현체 | 저장과 전달 |
|---|---|
| `ArrayBlockingQueue` | 고정 원형 배열. 공정성 선택 가능 |
| `LinkedBlockingQueue` | 연결 노드. 기본 상한 2³¹−1개 |
| `PriorityBlockingQueue` | 용량 제한 없는 우선순위 힙 |
| `SynchronousQueue` | 용량 0. 소비자에게 직접 전달 |
| `DelayQueue` | 용량 제한 없는 힙. 만료 후 인출 |

고정 용량 큐가 가득 차면 `put()`은 자리가 날 때까지 기다린다. `take()`는 꺼낼 항목이 필요하다. `DelayQueue`는 머리가 아직 만료되지 않았다면 원소가 있어도 `take()`가 기다리고 `poll()`은 `null`을 반환한다.

| 공간·원소가 없을 때 | 삽입 | 제거 |
|---|---|---|
| 예외 | `add(e)` | `remove()` |
| 즉시 반환 | `offer(e)` → false | `poll()` → null |
| 가능해질 때까지 대기 | `put(e)` | `take()` |
| 제한 시간까지 대기 | 시간 제한 `offer` | 시간 제한 `poll` |

시간 제한 메서드는 `offer(e, time, unit)`과 `poll(time, unit)`이다. 기한이 지나면 각각 `false`와 `null`을 반환한다.

### 한 칸 큐에서 B가 들어갈 때

기본 JShell에서 한 스레드로 실행한다. 한 칸에 이미 `A`가 있으므로 `offer("B")`는 `false`를 반환한다. `take()`로 `A`를 꺼낸 뒤에야 `B`를 넣을 수 있다.

```java
var queue = new LinkedBlockingQueue<String>(1);
queue.put("A");
System.out.println(queue.offer("B")); // false
System.out.println(queue.take());     // A
queue.put("B");
System.out.println(queue.take());     // B
```

같은 JShell에서 `queue.put("B");` 한 줄만 다시 실행하면 바로 들어간다. 마지막 `take()`가 큐를 비웠기 때문이다.

큐가 가득 찬 경우를 비교하려면 `var queue`부터 다시 시작한다. `offer("B")`를 출력하는 **한 줄 전체**를 `queue.put("B");`로 바꾸면 `A`가 남아 있어 그 자리에서 기다린다. 다음 줄의 `take()`도 같은 스레드가 실행해야 한다. `put()`은 반환값이 없어 `println()` 안에 넣으면 컴파일되지 않는다.

이번에는 두 스레드로 같은 `[A]`에서 시작해 생산자의 `put("B")`가 대기하는 것을 확인했다. 소비자는 `take()`로 `A`를 꺼낸 뒤 래치에서 처리를 멈췄다. 래치를 풀기 전에 `put()`이 반환했고 큐에는 `B`가 있었다(JBR 25·Oracle JDK 27).

```mermaid
sequenceDiagram
    accTitle: 용량 한 칸에서 기다리는 생산자와 소비자
    accDescr: 용량 한 칸에 A가 있어 생산자의 put이 기다린다. 소비자가 A를 꺼내고 처리를 보류한다. A를 처리하기 전에도 생산자는 B를 넣고 put에서 돌아온다. 큐에는 B가 남는다.
    participant P as 생산자
    participant Q as BlockingQueue
    participant C as 소비자
    Note over Q: 단순화 예시, 용량 1, 큐에 A
    P->>Q: put(B)
    Note over P,Q: 공간이 없어 put이 반환되기 전 대기
    C->>Q: take()
    Q-->>C: A 반환, 공간 확보
    Q-->>P: B 삽입 후 put 반환
    Note over Q: 큐에 B · A 처리 전
```

OpenJDK 25의 `LinkedBlockingQueue`는 삽입과 제거에 서로 다른 락을 쓴다. 두 연산이 겹쳐 진행할 수 있지만, 빈 큐에 첫 원소를 넣고 소비자를 깨울 때는 제거 쪽 락도 얻는다. 단일 락을 쓰는 `ArrayBlockingQueue`와 비교할 때는 이런 경합과 노드 할당 비용을 함께 본다.

`LinkedBlockingQueue.size()`는 `AtomicInteger`를 읽으며 두 락을 잡지 않는다. `clear()`와 `toArray()`는 양쪽 락을 모두 얻는다.

큐 삽입 이전의 쓰기는 다른 스레드가 그 요소를 접근·제거한 이후 작업에 happens-before를 제공한다. 삽입 후 가변 객체를 계속 수정하는 것은 별도 동기화가 필요하다. null 요소와 표준 close 연산은 지원하지 않으므로 종료는 인터럽트·종료 표식·별도 프로토콜로 설계한다.

## 실무 관점
- 생산이 소비보다 빠르면 대기 작업이 메모리를 차지한다. `LinkedBlockingQueue`는 생성할 때 용량을 정할 수 있지만, 기본 생성자의 상한은 `Integer.MAX_VALUE`여서 먼저 힙이 고갈될 수 있다. `PriorityBlockingQueue`의 `initialCapacity`는 처음 확보할 크기다. 이 큐나 `DelayQueue`에서 대기량을 제한해야 한다면 진입 허가나 별도의 유한 버퍼를 둔다.
- `SynchronousQueue`에는 버퍼가 없다. `put()`한 생산자는 소비자가 `take()`나 `poll()`로 직접 받거나 대기가 인터럽트될 때까지 기다린다. `newCachedThreadPool()`은 기다리지 않는 `offer()`를 쓴다. 받을 워커가 없으면 [[ExecutorService와 스레드 풀#Q. 캐시형 풀에서 워커가 급증하는 이유는?|대기열이 0건인데도 워커가 늘어날 수 있다]].
- 고정 용량 큐가 가득 차면 `put(e)`은 자리가 날 때까지 기다린다. 대기 시간을 제한하려면 `offer(e, time, unit)`을 쓰고 `false`일 때 거부할지, 간격을 두고 재시도할지 정한다.
- 종료 요청으로 `take()`나 `put()`에서 `InterruptedException`을 받으면 호출자에게 예외를 전달한다. `Runnable.run()`처럼 전달할 수 없는 경계에서는 인터럽트 상태를 복원하고 소비 루프를 빠져나온다. [[인터럽트와 작업 취소#인터럽트를 처리하는 위치|복원한 직후 또 대기하면]] 정리 작업도 곧바로 인터럽트될 수 있다.
- `PriorityBlockingQueue`는 우선순위가 같아도 먼저 넣은 원소를 먼저 꺼내는 순서(FIFO)를 보장하지 않는다. 원소가 `Comparable`을 구현하거나 별도 `Comparator`가 필요하다.

## 심화 Q&A

### Q. 빈 큐와 가득 찬 큐에 `Condition`을 따로 두는 이유는?
생산자는 빈자리를, 소비자는 꺼낼 원소를 기다린다. 각각 `notFull`과 `notEmpty`에서 기다리면 상태가 바뀔 때 필요한 쪽만 깨울 수 있다. OpenJDK 25에서 두 조건에 연결된 락은 다음과 같다.

- `ArrayBlockingQueue`는 두 조건이 `ReentrantLock` 하나를 공유한다.
- `LinkedBlockingQueue`는 `notFull`에 `putLock`, `notEmpty`에 `takeLock`을 쓴다.

깨어나도 바로 삽입하거나 제거할 수 있다는 보장은 없다. [[synchronized와 Lock#조건 대기의 확인 순서|락을 다시 얻은 뒤 조건을 재검사하는 순서]]를 따른다.

### Q. `remainingCapacity()`가 양수이면 다음 삽입이 성공하는가?
빈 칸을 확인한 직후 다른 생산자가 먼저 채울 수 있다. OpenJDK 25 `LinkedBlockingQueue`의 `size()`와 `remainingCapacity()`는 원자적 카운터를 읽은 시점의 값이다. 즉시 삽입하려면 `offer()`의 반환값을 보고, 기다릴 수 있다면 시간 제한이 있는 `offer()`를 쓴다.

호출마다 빈 한 칸 큐를 만들고 `B`를 넣기 직전에 스레드의 인터럽트 상태를 설정했다. JBR 25와 Oracle JDK 27에서 `LinkedBlockingQueue`와 `ArrayBlockingQueue`는 모두 다음과 같이 동작했다.

- `offer("B")`는 `true`를 반환했고 큐에 `B`가 들어갔다. 인터럽트 상태는 유지됐다.
- `offer("B", 0, TimeUnit.NANOSECONDS)`는 `InterruptedException`을 던졌다. 큐는 비어 있었고 인터럽트 상태는 지워졌다.

시간 제한 호출은 대기 시간이 `0`이어도 큐의 공간을 확인하기 전에 인터럽트 가능한 방식으로 내부 락의 획득을 시도한다.

### Q. 한 칸 큐에 B가 들어갔다면 A의 처리가 끝났는가?
용량 1에서 B의 `put()`은 소비자가 A를 **꺼낼 때** 진행할 수 있다. A의 업무 처리가 끝날 때까지 기다리는 방식은 아니다. 이 배압은 큐에 보관하는 항목 수를 제한한다. 큐 밖에서 대기하는 요청, 실행 중인 작업, 새 재시도도 제한하려면 각각의 허용량과 시간 예산을 정한다.

### Q. `SynchronousQueue`의 크기가 0인데 `poll()`이 성공하는 이유는?
저장할 칸이 없어서 `size()`가 0이어도 생산자가 기다리고 있을 수 있다. `put()`은 `take()`나 `poll()` 같은 제거 연산과 짝이 맞아 값을 넘기면 돌아온다. 수신자가 넘겨받은 작업을 끝낸 시점은 따로 확인해야 한다. `newCachedThreadPool()`처럼 작업을 쌓아 두지 않고 받을 수 있는 스레드에 바로 건넬 때 쓰는 구조다.

같은 큐에서 생산자가 없을 때와 다른 스레드가 `put("B")`에서 기다릴 때를 비교했다. JBR 25와 Oracle JDK 27에서 `size()`와 `peek()`를 먼저 읽고 `poll()`을 호출했다.

| 생산자 상태 | `size()` | `poll()` |
|---|---:|---|
| 없음 | 0 | `null` |
| `B` 인계 대기 | 0 | `B` |

두 경우 모두 `peek()`는 `null`, `isEmpty()`는 `true`였다. 둘째 행에서는 `poll()`이 대기 중인 생산자에게서 `B`를 받아 생산자의 `put()`도 반환했다.

### Q. `DelayQueue`의 `peek()`는 A인데 `poll()`은 왜 `null`인가?
`peek()`는 다음 예약을 보여 주고 `poll()`은 만료된 예약만 꺼낸다. 아직 기한이 되지 않은 예약 A 한 건으로 비교한다.

| 호출 | 결과 |
|---|---|
| `size()` | 1 |
| `peek()` | A |
| `poll()` | `null` |

`take()`는 꺼낼 수 있는 첫 예약이 만료될 때까지 기다린다. 기다리는 중에 만료가 더 빠른 B가 들어오면 대기 시간을 다시 계산한다. 소비자가 반환을 받는 실제 시각에는 스레드 스케줄링 시간도 영향을 준다.

A를 지금 취소하려면 `remove(A)`로 항목을 지정한다. 인자 없는 `remove()`는 만료된 머리를 꺼내므로, 위 상태에서는 `NoSuchElementException`을 던진다. 재시도 예약의 존재 여부는 `poll()`의 결과만으로 판단할 수 없다.

### Q. 큐가 비었거나 종료 표식을 넣었다면 모든 작업이 끝났다고 볼 수 있는가?
큐가 비어도 소비자가 이미 꺼낸 일은 처리 중일 수 있다. 생산자가 새로 넣는 일도 `isEmpty()` 한 번으로는 알 수 없다.

새 작업을 받지 않고 진행 중인 생산이 끝난 뒤 소비자에게 종료를 알리고, 처리 완료까지 기다린다. 종료 표식(poison pill)을 쓰면 소비자 수와 큐의 순서 정책도 고려한다. 우선순위 큐에서는 표식이 미처리 작업보다 먼저 나올 수 있다.

### Q. `drainTo()` 도중 실패하면 원본 큐도 복구되는가?
대상 컬렉션의 `add()`가 실패하면 일부 원소는 한쪽에만 남거나 양쪽에 모두 남을 수 있다. 양쪽에서 사라질 수도 있다.

OpenJDK 25·27의 `ArrayBlockingQueue`와 `LinkedBlockingQueue`에서 원본 큐는 `[A, B, C]`, 대상은 빈 목록으로 시작했다. 대상의 `add(B)`가 예외를 던지는 시점만 바꿨다.

| `add(B)`가 예외를 던지는 때 | 원본 큐 | 대상 목록 |
|---|---|---|
| `B`를 넣기 직전 | `[B, C]` | `[A]` |
| `B`를 넣은 직후 | `[B, C]` | `[A, B]` |

두 경우 모두 `A`는 이미 옮겨졌다. 두 번째 경우 원본 큐에서 다시 꺼내면 `B`가 대상에 이미 있다. 배치를 재시도할 때는 이동 여부와 실제 처리 완료 여부를 따로 확인한다.

## 관련 개념
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [Semaphore와 CountDownLatch와 CyclicBarrier](Semaphore와%20CountDownLatch와%20CyclicBarrier.md)
- [synchronized와 Lock](synchronized와%20Lock.md)
- [ConcurrentHashMap](../컬렉션과%20스트림/ConcurrentHashMap.md) — 큐의 `remainingCapacity()`처럼 맵의 `size()`를 먼저 읽어도 마지막 자리는 예약되지 않는다.

## 참고 자료

- [Java SE 25 BlockingQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html) — `put()`의 대기와 `void` 반환 타입, 메서드 종류·null·메모리 일관성·종료와 `drainTo`의 실패 경계.
- [JLS 25 §15.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.1) — `void` 메서드 호출식을 다른 호출의 인자로 쓸 수 없는 이유.
- [Java SE 25 LinkedBlockingQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html#remainingCapacity()) — 용량 조회와 실제 삽입 사이의 경쟁.
- [OpenJDK jdk-25-ga LinkedBlockingQueue](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java) — size AtomicInteger·2-lock·Condition과 `offer` 오버로드의 락 획득.
- [OpenJDK 25 ArrayBlockingQueue.offer](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java#L342-L400) — 즉시 호출과 시간 제한 호출의 락 획득 차이.
- [Java SE 25 DelayQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/DelayQueue.html) — peek과 만료된 제거 구분.
- [Java SE 25 PriorityBlockingQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/PriorityBlockingQueue.html) — initialCapacity는 저장 상한이 아니며 동일 우선순위 순서는 별도 보장하지 않음.
- [Java SE 25 SynchronousQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/SynchronousQueue.html) — 용량 0, `size()`·`peek()`의 반환값과 `poll()`의 인계 계약.
- [OpenJDK jdk-25+36 ThreadPoolExecutor](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java#L1292-L1329) — execute의 offer·워커 생성·거부 분기.
- [OpenJDK jdk-25+36 Executors](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/concurrent/Executors.java#L211-L215) — newCachedThreadPool의 큐와 풀 구성.
