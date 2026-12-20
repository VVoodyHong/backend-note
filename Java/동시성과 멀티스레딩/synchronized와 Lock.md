---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "synchronized", "lock", "concurrency", "jmm"]
aliases: ["ReentrantLock"]
updated: 2026-12-20
---

# synchronized와 Lock

## 핵심 정의
두 스레드가 공유 카운터를 동시에 갱신하면 한쪽 변경이 사라질 수 있다. `synchronized`와 `ReentrantLock`은 같은 락을 얻은 스레드만 임계 구역(critical section)에 들어가게 해 상호 배제(mutual exclusion)를 제공한다.

## 동작 원리 / 구조

### 어떤 호출이 같은 모니터를 사용하는가

두 스레드가 `a.increment()`를 호출하면 둘 다 `a`의 모니터(monitor, intrinsic lock)를 얻으려 한다. 먼저 얻은 스레드가 `value`를 늘리고, 메서드가 끝날 때 JVM이 [[#Q. 중첩한 `synchronized` 안에서 예외가 나면 락이 모두 풀리는가?|그 호출에서 획득한 모니터를 해제]]한다.

아래 코드는 JShell에서 실행한다. `.java` 파일에서 확인하려면 `Counter`를 별도 클래스로 선언하고 `a`와 `b`를 만드는 두 줄은 `main` 안에 둔다.

```java
class Counter {
    private int value;
    private static int total;

    synchronized void increment() { value++; }
    static synchronized void incrementTotal() { total++; }
    int read() { return value; }
}

Counter a = new Counter();
Counter b = new Counter();
```

인스턴스의 `synchronized` 메서드는 호출 대상인 `this`의 모니터를 얻는다. `static synchronized` 메서드는 선언 클래스의 `Class` 객체에 연결된 모니터를 얻는다.

| 두 스레드가 호출한 메서드 | 기다리는 조건 |
|---|---|
| 둘 다 `a.increment()` | 같은 `a`를 잠근다. 한 번에 한 호출만 진입 |
| 하나는 `a.increment()`, 하나는 `b.increment()` | 서로 다른 인스턴스라면 동시에 진입 가능 |
| 둘 다 정적 메서드 `incrementTotal()` | 같은 `Counter.class`를 잠금 |
| `a.increment()`와 정적 `incrementTotal()` | `a`와 `Counter.class`는 별도 모니터 |
| `a.increment()`와 `a.read()` | 예제의 `read()`는 락 없이 진입. 가시성은 별도 보장 필요 |

이미 다른 스레드가 같은 모니터를 보유한 경우에 대기한다. 이 예제에서 `value`의 변경과 조회를 같은 락으로 보호하려면 `read()`에도 `synchronized`를 붙인다.

### synchronized와 ReentrantLock 비교

`ReentrantLock`은 `java.util.concurrent.locks.Lock`의 구현이다. 두 방식 모두 같은 락을 뒤이어 얻은 스레드에서 이전 스레드가 해제 전에 한 변경을 볼 수 있게 한다.

| 동작 | 모니터 | 명시적 락 |
|---|---|---|
| 획득·해제 | 구역에 진입·이탈하며 JVM이 관리 | 직접 획득하고 `finally`에서 해제 |
| 획득 대기 시간 제한 | 미지원 | 시간 제한 `tryLock` |
| 인터럽트로 획득 대기 취소 | 미지원 | 인터럽트 가능한 획득 방식 지원 |
| 공정성 | 획득 순서 보장 없음 | 생성 시 공정 모드 선택 가능 |
| 조건 대기 | 모니터당 대기 집합 하나 | 락 하나에 여러 `Condition` 생성 가능 |

시간 제한을 두려면 `tryLock(time, unit)`, 인터럽트로 획득 대기를 취소하려면 `lockInterruptibly()`를 호출한다. HotSpot의 모니터와 `ReentrantLock`의 비용은 임계 구역 길이와 경합, JVM에 따라 달라진다. 앞의 `Counter`에서 `read()`까지 동기화한 것과 같은 범위를 명시적 락으로 보호해 보자. 한 인스턴스의 두 메서드에서 같은 `lock`을 사용한다.

```java
class LockedCounter {
    private final java.util.concurrent.locks.ReentrantLock lock =
            new java.util.concurrent.locks.ReentrantLock();
    private int value;

    void increment() {
        lock.lock();
        try { value++; }
        finally { lock.unlock(); }
    }

    int read() {
        lock.lock();
        try { return value; }
        finally { lock.unlock(); }
    }
}
```

- HotSpot JDK 25의 `synchronized`는 경량 락을 사용한다. 경합이나 모니터 대기를 처리하면서 `ObjectMonitor`로 전환해 소유자와 대기자를 관리할 수 있다. 과거의 바이어스드 락킹(biased locking)은 JDK 15에서 기본 비활성화됐고 JDK 25 HotSpot에는 없다.
- OpenJDK 25의 `ReentrantLock`은 `AbstractQueuedSynchronizer`(AQS)로 상태와 대기열을 관리한다. 기본 비공정 모드에서는 먼저 상태가 0일 때만 1로 바꾸는 원자적 연산(CAS, compare-and-set)을 시도한다. 대기열이 선입선출(FIFO)이어도 새로 온 스레드가 대기자보다 먼저 락을 얻을 수 있다.

## 실무 관점
- 임계 구역을 벗어날 때 자동으로 락을 놓으려면 `synchronized`를 쓴다. [[#락을 기다리는 스레드에 인터럽트를 보낸다|기다리는 도중 취소할 수 있어야 하거나]] 시간 제한, 여러 조건 변수, 공정성이 필요하면 `ReentrantLock`의 해당 기능을 쓴다.
- 두 번째 락을 `tryLock(timeout, unit)`으로 기다리다 시간이 다 되면 첫 번째 락도 풀어야 순환 대기에서 빠져나올 수 있다.
- 읽기가 많고 읽는 시간이 긴 공유 구조에서는 `ReentrantReadWriteLock`을 쓰면 여러 읽기 스레드가 동시에 진행할 수 있다. 간단한 `synchronized`보다 이득이 있는지는 락 관리 비용까지 측정한다. 쓰기가 계속 밀린다면 공정 모드를 선택할 수 있다. 짧게 읽은 좌표 두 개를 나중에 검증해도 된다면 [[StampedLock과 낙관적 읽기#좌표를 복사한 뒤 스탬프 검증하기|읽는 사이에 쓰기가 끼어든 예]]와 비교한다.
- 경합이 심하면 함께 보호해야 하는 상태부터 찾는다. 카운터 하나라면 `AtomicInteger`로 증가 결과를 바로 얻을 수 있다. 여러 스레드가 통계만 누적한다면 `LongAdder`로 갱신을 분산할 수 있지만, 동시에 갱신하는 동안 `sum()`은 한 시점의 합을 보장하지 않는다.
- 같은 `main` 스레드가 `synchronized` 블록 안에서 기본 `ReentrantLock`까지 잡고 기다리게 했다. JBR 25와 Oracle JDK 27의 `jcmd <pid> Thread.print`에는 모니터의 `locked <…>`가 보였다. 같은 명령에 `-l`을 붙이자 같은 스레드의 `Locked ownable synchronizers`에 `ReentrantLock$NonfairSync`도 보였다.

### 락을 기다리는 스레드에 인터럽트를 보낸다

`main`이 락을 잡은 채 다른 플랫폼 스레드가 획득을 기다리게 하고, 대기에 들어간 것을 확인한 뒤 `interrupt()`를 호출한다. HotSpot 21·25·27에서 같은 순서로 실행하면 다음과 같이 관찰된다.

| 획득 방식 | 대기 스레드가 관찰한 결과 |
|---|---|
| `synchronized` | `main`이 풀 때까지 `BLOCKED`. 진입하면 인터럽트 상태 `true`. |
| `lockInterruptibly()` | `main`이 보유한 동안 예외로 대기 종료. 인터럽트 상태 `false`. |

두 번째 경우는 `lockInterruptibly()`가 `InterruptedException`을 던져 락을 얻지 못했다. 이 호출이 성공한 뒤 `try`에 들어가야 `finally`에서 이번에 얻은 락만 해제한다.

획득까지 `try` 안에 넣고 무조건 `unlock()`하면 어떻게 될까? 이미 인터럽트된 스레드에서 같은 코드를 실행해 보니 **호출 전 보유 횟수**에 따라 실패가 달라졌다.

- 0회였다면 `unlock()`이 `IllegalMonitorStateException`을 던져 원래의 `InterruptedException`을 가린다.
- 바깥 호출에서 한 번 얻어 둔 락이면 `unlock()`이 성공한다. `InterruptedException`은 전달되지만 보유 횟수가 1에서 0으로 줄어 바깥 임계 구역의 보호가 풀린다.

### 조건 대기의 확인 순서

Java SE 25의 `Condition.await()`에서 깨어나도 원하는 조건이 여전히 참인지 `while`로 확인한다. 신호 없이 깨어날 수도 있고, 먼저 락을 얻은 다른 소비자가 마지막 원소를 가져갈 수도 있다.

1. 대기자는 연결된 락을 놓고 조건을 기다린다.
2. 생산자가 `signal()`을 호출해도 생산자가 가진 락은 그대로다.
3. 대기자는 다시 락을 획득한 뒤에야 대기에서 돌아온다. `ReentrantLock`의 조건 대기라면 대기 전의 재진입 횟수도 복구한다.

`await()`가 대기 중 인터럽트로 `InterruptedException`을 던지면 인터럽트 상태가 지워진다. `awaitUninterruptibly()`는 신호를 기다리는 중에 인터럽트만으로 돌아오지 않고 반환할 때 인터럽트 상태를 유지한다.

JBR 25와 Oracle JDK 27의 `ReentrantLock`에서 대기자 한 명이 `await()`에 들어간 뒤 `main`이 같은 락을 잡았다. `signal()`과 대기자에 대한 `interrupt()` 중 한 동작을 먼저 실행했다. 대기자가 락 획득 대기열로 옮겨간 것을 확인한 뒤 두 번째 동작을 실행했다.

| 먼저 처리된 동작 | `await()` 결과 | 인터럽트 상태 |
|---|---|---|
| `signal()` | 정상 반환 | `true` |
| `interrupt()` | 예외 발생 | `false` |

두 경우 모두 `main`이 락을 풀고 대기자가 락을 다시 획득한 뒤에야 `await()`가 끝났다. 둘째 행에서 받은 예외는 `InterruptedException`이다. 다른 `Condition` 구현은 신호 이후에도 인터럽트 예외를 우선할 수 있다.

**50ms를 기다렸는데 왜 100ms 넘게 걸릴까?** 가상 스레드가 `await(50, TimeUnit.MILLISECONDS)`에 들어간 뒤 `main`이 같은 락을 잡고 신호 없이 100ms를 기다렸다. 락을 놓기 직전 대기자는 락 획득 대기열에 있었다. JBR 25와 Oracle JDK 27에서 세 번씩 측정한 호출 전체 시간은 약 104~112ms였고, 락을 다시 얻은 뒤 반환값은 `false`였다.

조건이 여전히 거짓이라 다시 기다린다면 `awaitNanos()`가 돌려준 남은 시간으로 대기 예산을 이어 간다.

`Condition.await()`는 연결된 락만, `Object.wait(timeout)`은 호출 대상의 모니터만 놓았다가 다시 얻는다. A와 B를 모두 잠근 채 `B.wait()`에 들어가면 신호를 주려는 스레드가 A에서 막힐 수 있다. 같은 이름의 `CountDownLatch.await()`는 [[교착상태#Java 코드로 본 전형적인 교착상태|이미 잡은 모니터를 유지한 채 래치를 기다린다]].

`synchronized`의 모니터 진입 대기는 인터럽트로 취소할 수 없지만, 이미 모니터를 보유한 상태에서 호출하는 `Object.wait()`는 인터럽트에 반응한다. 두 대기를 구분한다. JDK 24의 JEP 491 이후에는 모니터 사용 때문에 가상 스레드가 carrier에 고정되는 제약이 제거되었으므로, 핀닝 회피만을 이유로 `ReentrantLock`으로 전환하지 않는다. 잠금을 보유한 채 느린 I/O를 수행해 다른 작업을 직렬화하는 문제는 남는다.

## 심화 Q&A

### Q. 중첩한 `synchronized` 안에서 예외가 나면 락이 모두 풀리는가?
`synchronized` 블록은 예외로 빠져나갈 때도 그 블록에서 획득한 모니터를 한 단계 해제한다. `javac`는 정상 종료와 예외 종료 경로에 `monitorexit`을 둔다. 동기화 메서드는 `ACC_SYNCHRONIZED` 플래그에 따라 JVM이 진입과 종료를 처리한다.

같은 객체를 두 겹의 `synchronized` 블록으로 잠근 뒤 안쪽 블록에서 예외를 던졌다고 하자. 바깥 블록 안에서 예외를 잡으면 `Thread.holdsLock(monitor)`는 `true`, 바깥 블록을 나가면 `false`다. 이때 안쪽 블록의 해제 뒤에도 바깥 블록의 획득이 남아 있다.

`ReentrantLock`도 같은 스레드의 획득을 센다. 두 번 획득한 상태에서 각각 `finally`의 `unlock()`을 거치면 보유 횟수가 `2 → 1 → 0`으로 줄어든다. `lock()` 호출을 마친 뒤 `try`로 들어가고, 대응하는 `unlock()`을 `finally`에 둔다.

### Q. 공정한 `ReentrantLock`에서도 대기 순서를 앞지를 수 있는가?
인자 없는 `tryLock()`은 공정 모드에서도 대기자를 앞지를 수 있다. 공정 모드(fair mode)는 경합 시 오래 기다린 스레드를 우선하지만 스레드 스케줄링의 공정성까지 보장하지 않는다.

짧은 임계 구역을 자주 잠그면 비공정 모드에서 이미 실행 중인 스레드가 연속으로 락을 얻어 처리량이 더 높을 수 있다. 대기가 긴 요청의 비율과 전체 처리량을 함께 측정해 선택한다.

### Q. 락 하나에 여러 `Condition`을 두는 이유는?
버퍼에서 무엇이 바뀌었는지에 따라 깨울 대기자를 고를 수 있다. 소비자가 한 건을 꺼내면 `notFull.signal()`로 생산자를, 생산자가 한 건을 넣으면 `notEmpty.signal()`로 소비자를 깨운다.

모니터 하나에 두 집단이 함께 기다리면 `notifyAll()`은 양쪽을 모두 깨운다. `Condition`을 분리하면 불필요한 락 경쟁을 줄일 수 있다. 깨어난 쪽은 어느 방식이든 조건을 다시 확인한다.

### Q. 모니터가 팽창할 때 어떤 비용이 커지는가?
경합으로 기다리는 스레드는 실행을 멈추고(parking) 다시 실행되기까지 스케줄링 비용을 치를 수 있다. HotSpot은 경합이 없으면 경량 잠금을 쓰고 경합·대기 등 조건에 따라 모니터를 팽창시킨다.

두 번째 스레드가 시도할 때마다 즉시 팽창하지는 않는다. 쓰지 않는 모니터는 비동기로 축소할 수 있다. 상태 전환과 CAS 횟수는 JDK 구현에 따라 달라진다.

### Q. 같은 객체의 모니터를 잡으면 `tryLock()`도 막히는가?
`synchronized (lock)`은 `ReentrantLock` 객체의 내장 모니터만 얻는다. JBR 25와 Oracle JDK 27에서 `main`이 잠금을 유지하는 동안 워커가 같은 객체에 `lock.tryLock()`을 한 번 호출했다.

| `main`이 획득한 잠금 | 워커의 결과 |
|---|---|
| `synchronized (lock)` | `true` |
| `lock.lock()` | `false` |

첫 행에서는 두 스레드가 임계 구역에 동시에 들어갈 수 있었다. 워커는 성공한 경우에만 `unlock()`을 호출했다. 상호 배제가 필요한 모든 경로에서 같은 잠금을 획득해야 한다.

### Q. `tryLock()`을 이용한 데드락 회피 전략은 왜 완전한 해결책이 아닌가?
두 작업이 동시에 계속 재시도하면 서로 양보만 하고 진행하지 못하는 라이브락(livelock)이 생길 수 있다. A는 락 1을, B는 락 2를 먼저 잡는다. 둘 다 두 번째 락의 `tryLock(timeout, unit)`이 실패할 때마다 첫 락을 놓고 같은 순서로 다시 시도하는 경우다.

가능하면 둘 다 락 1부터 얻도록 순서를 통일한다. 재시도가 필요하면 전체 대기 시간을 제한하고 무작위 지연(jitter)을 둬 시점이 겹칠 가능성을 줄인다.

## 관련 개념
- [스레드 생명주기와 상태](스레드%20생명주기와%20상태.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)
- [volatile과 가시성](volatile과%20가시성.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md) — `lockInterruptibly()`가 던진 예외를 잡으면 인터럽트 상태를 언제 복원해야 할까?

## 참고 자료

### 모니터의 획득과 해제

- [JLS 25 §8.4.3.6](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.6) — 인스턴스와 정적 `synchronized` 메서드가 얻는 모니터.
- [JLS 25 §17](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html) — 모니터·자동 해제·wait set.
- [JVMS 25 §2.11.10](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.10) — synchronized 메서드와 블록 바이트코드 차이.
- [JVMS 25 `monitorexit`](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.5.monitorexit) — 모니터 진입 횟수와 소유 해제 조건.
- [OpenJDK jdk-25-ga ObjectMonitor](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/runtime/objectMonitor.cpp) — 모니터 소유 상태·경합과 대기 구현.
- [JEP 491](https://openjdk.org/jeps/491) — JDK 24+ 모니터 구현과 가상 스레드.

### 명시적 락과 조건 대기

- [Java SE 25 Lock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html) — 같은 객체의 내장 모니터 획득과 `lock()` 호출의 독립성.
- [Java SE 25 ReentrantLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html) — 공정성·tryLock 예외·인터럽트·Condition.
- [JDK 25 jcmd](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html) — `Thread.print`에 `java.util.concurrent` 락을 포함하는 `-l` 옵션과 기본값.
- [Java SE 25 AbstractQueuedSynchronizer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html) — 동기화 상태의 조건부 갱신과 대기열 순서, 락 획득 순서.
- [OpenJDK 25 ReentrantLock](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/locks/ReentrantLock.java#L218-L237) — `NonfairSync.initialTryLock()`의 첫 상태 변경 시도.
- [Java SE 25 Condition](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html) — 락 해제·재획득, 허위 깨어남, 시간 예산과 인터럽트 우선 처리.
- [OpenJDK 25 ConditionObject.await](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java#L1734-L1771)와 [OpenJDK 27 구현](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java#L1735-L1772) — 조건 대기가 취소됐을 때의 예외와 신호 처리 뒤의 인터럽트 상태 복원.
- [Java SE 25 Object.wait](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#wait(long,int)) — 대상 모니터 해제, 인터럽트·시간 제한 대기와 반환 전 재획득.
