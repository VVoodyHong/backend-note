---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "synchronized", "lock", "concurrency", "jmm"]
updated: 2026-12-01
---

# synchronized와 Lock

## 핵심 정의
두 스레드가 공유 카운터를 동시에 갱신하면 한 스레드의 변경이 사라질 수 있다. `synchronized`는 같은 모니터(monitor, intrinsic lock)를 얻은 스레드만 임계 구역(critical section)에 들어가게 해 상호 배제(mutual exclusion)를 제공한다.

`java.util.concurrent.locks.Lock`의 대표 구현인 `ReentrantLock`도 같은 자원을 보호할 때 쓴다. 락 획득에 시간 제한을 두거나 인터럽트 가능한 대기, 공정성(fairness) 설정이 필요할 때 선택할 수 있다.

같은 락을 풀고 다음 스레드가 획득하면 앞선 변경을 그 스레드에서 볼 수 있다. 두 방식은 락 획득의 대기를 어떻게 끝낼 수 있는지에서 차이가 난다.

## 동작 원리 / 구조

### 어떤 호출이 같은 모니터를 사용하는가

인스턴스의 `synchronized` 메서드는 호출 대상인 `this`의 모니터를 얻는다. `static synchronized` 메서드는 선언 클래스의 `Class` 객체에 연결된 모니터를 얻는다. 두 스레드가 아래 카운터를 호출한다고 하자.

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

| 두 스레드가 호출한 메서드 | 기다리는 조건 |
|---|---|
| 둘 다 `a.increment()` | 같은 `a`를 잠근다. 한 번에 한 호출만 진입 |
| 하나는 `a.increment()`, 하나는 `b.increment()` | 서로 다른 인스턴스라면 동시에 진입 가능 |
| 둘 다 정적 메서드 `incrementTotal()` | 같은 `Counter.class`를 잠금 |
| `a.increment()`와 정적 `incrementTotal()` | `a`와 `Counter.class`는 별도 모니터 |
| `a.increment()`와 `a.read()` | 예제의 `read()`는 락 없이 진입. 가시성은 별도 보장 필요 |

이미 다른 스레드가 같은 모니터를 보유한 경우에 대기한다. 이 예제에서 `value`의 변경과 조회를 같은 락으로 보호하려면 `read()`에도 `synchronized`를 붙인다.

### synchronized와 ReentrantLock 비교

| 동작 | 모니터 | 명시적 락 |
|---|---|---|
| 획득·해제 | 구역에 진입·이탈하며 JVM이 관리 | 직접 획득하고 `finally`에서 해제 |
| 획득 대기 시간 제한 | 미지원 | 시간 제한 `tryLock` |
| 인터럽트로 획득 대기 취소 | 미지원 | 인터럽트 가능한 획득 방식 지원 |
| 공정성 | 획득 순서 보장 없음 | 생성 시 공정 모드 선택 가능 |
| 조건 대기 | 모니터당 대기 집합 하나 | 락 하나에 여러 `Condition` 생성 가능 |

시간 제한을 두려면 `tryLock(time, unit)`, 인터럽트로 획득 대기를 취소하려면 `lockInterruptibly()`를 호출한다. HotSpot의 모니터 최적화와 AQS 기반 `ReentrantLock`의 비용은 임계 구역 길이와 경합, JVM에 따라 달라진다. 앞의 `Counter`에서 `read()`까지 동기화한 것과 같은 범위를 명시적 락으로 보호해 보자. 한 인스턴스의 두 메서드에서 같은 `lock`을 사용한다.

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

HotSpot JDK 25는 경량 락(lightweight lock)을 사용하며, 경합이나 모니터 대기를 처리하는 경로에서 `ObjectMonitor`로 팽창(lock inflation)할 수 있다. 팽창한 모니터도 JVM이 소유자와 대기자를 관리하며, 경합이 있는 스레드는 필요에 따라 park한다. HotSpot에서는 여기에 바이어스드 락킹(biased locking) 최적화도 있었으나 JDK 15부터 기본 비활성화되었고 JDK 25 HotSpot에는 이 최적화가 없다. `ReentrantLock`은 `AbstractQueuedSynchronizer`(AQS)의 상태값(state)과 CAS(Compare-And-Swap) 연산, 대기 스레드의 FIFO 큐로 구현되어 있어 대기자를 관리한다. 기본 비공정 모드는 FIFO 획득을 보장하지 않는다.

## 실무 관점
- 단순한 임계 구역 보호는 `synchronized`로 충분하며, 코드가 간결하고 락 해제를 잊을 위험이 없다. 복잡한 락 제어(타임아웃, 여러 조건 변수, 공정성)가 필요할 때만 `ReentrantLock`으로 전환한다.
- `ReentrantLock`을 쓸 때 `unlock()`을 `finally` 블록 밖이나 `lock()` 이전에 두는 실수가 흔하다. 특히 `lockInterruptibly()`를 try 안에 넣고 획득 실패 후에도 무조건 `unlock()`을 호출하면 `IllegalMonitorStateException`이 발생하는 패턴도 자주 본다.
- `tryLock(timeout)`은 데드락(deadlock) 회피 전략으로 유용하다. 여러 자원을 순서 없이 잠가야 하는 상황에서 타임아웃 후 재시도하는 방식으로 순환 대기를 끊을 수 있다.
- 읽기가 많고 읽는 시간이 긴 공유 구조에서는 `ReentrantReadWriteLock`을 쓰면 여러 읽기 스레드가 동시에 진행할 수 있다. 간단한 `synchronized`보다 이득이 있는지는 락 관리 비용까지 측정한다. 쓰기가 계속 밀린다면 공정 모드를 선택할 수 있다. 짧게 읽은 좌표 두 개를 나중에 검증해도 된다면 [[StampedLock과 낙관적 읽기#좌표를 복사한 뒤 스탬프 검증하기|읽는 사이에 쓰기가 끼어든 예]]와 비교한다.
- 락 경합이 심한 코드는 `synchronized` 블록의 범위를 최소화하거나, `java.util.concurrent.atomic` 패키지의 CAS 기반 클래스(`AtomicInteger`, `LongAdder`)로 대체해 락 자체를 없애는 것이 더 효과적인 경우가 많다. 특히 통계 누적에는 `LongAdder`가 경합을 줄일 수 있지만 `sum()`은 동시 갱신에 대한 원자적 스냅샷이 아니므로 정밀한 동기화 카운터를 대체하지 않는다.
- 모니터링 관점에서 `synchronized`는 스레드 덤프에서 `locked <주소>`로 소유 스레드를 바로 알 수 있지만, `ReentrantLock`은 `Locked ownable synchronizers` 섹션을 따로 봐야 한다.

### 락을 기다리는 스레드에 인터럽트를 보낸다

`main`이 락을 잡은 채 다른 플랫폼 스레드가 획득을 기다리게 하고, 대기에 들어간 것을 확인한 뒤 `interrupt()`를 호출한다. HotSpot 21·25·27에서 같은 순서로 실행하면 다음과 같이 관찰된다.

| 획득 방식 | 대기 스레드가 관찰한 결과 |
|---|---|
| `synchronized` | `main`이 풀 때까지 `BLOCKED`. 진입하면 인터럽트 상태 `true`. |
| `lockInterruptibly()` | `main`이 보유한 동안 예외로 대기 종료. 인터럽트 상태 `false`. |

두 번째 경우는 락을 획득하기 전에 `InterruptedException`으로 끝난다. 락을 얻은 뒤에만 `finally`의 `unlock()` 경계로 들어가게 작성한다.

### 조건 대기의 확인 순서

Java SE 25의 `Condition.await()`는 연결된 락을 놓고 기다린 뒤, 반환 전에 다시 획득한다. 깨어남은 조건 충족의 증명이 아니므로 조건 검사는 `if` 대신 `while`로 반복한다. 허위 깨어남(spurious wakeup)뿐 아니라 다른 소비자가 먼저 조건을 바꿀 수도 있다. `signal()` 호출자는 신호만 보낸다고 즉시 락을 양도하지 않는다. `ReentrantLock`의 `Condition`은 대기에서 깨어날 때 대기 전 재진입 횟수까지 복구한다. `await()` 중 인터럽트되어 예외가 발생하는 경우에도 락을 다시 획득한 뒤 `InterruptedException`을 던지며 인터럽트 상태를 지운다. `awaitUninterruptibly()`는 인터럽트로 대기를 끝내지 않으며, 락을 다시 획득하고 반환할 때 인터럽트 상태를 유지한다.

시간 제한 `await`도 반환 전에 연결된 락을 다시 얻어야 한다. 50ms의 조건 대기가 끝났어도 다른 스레드가 그 락을 오래 보유하면 호출 전체는 50ms보다 늦게 반환할 수 있다. `Object.wait(timeout)`도 대상 모니터를 재획득한 뒤 반환한다. 예를 들어 A와 B를 잠근 스레드가 `B.wait()`에 들어가면 B만 놓는다. A를 잡아야 B에 신호를 줄 수 있는 스레드는 그동안 A에서 막힐 수 있다. 조건 대기 시간과 요청 전체 종료 시각도 구분한다. 조건이 여전히 거짓이라 재대기할 때는 원래 시간을 매번 다시 주지 않고 `awaitNanos`의 남은 시간 등으로 예산을 유지한다.

`await`는 연결된 락만, `Object.wait`는 호출한 객체의 모니터만 놓는다. 바깥에서 잡은 별도의 락까지 해제하지 않는다. 조건을 만족시킬 스레드가 그 바깥 락을 필요로 하면 서로 진행하지 못할 수 있으므로, 여러 락을 보유한 채 조건을 기다리는 경로를 점검한다.

`synchronized`의 모니터 진입 대기는 인터럽트로 취소할 수 없지만, 이미 모니터를 보유한 상태에서 호출하는 `Object.wait()`는 인터럽트에 반응한다. 두 대기를 구분한다. JDK 24의 JEP 491 이후에는 모니터 사용 때문에 가상 스레드가 carrier에 고정되는 제약이 제거되었으므로, 핀닝 회피만을 이유로 `ReentrantLock`으로 전환하지 않는다. 잠금을 보유한 채 느린 I/O를 수행해 다른 작업을 직렬화하는 문제는 남는다.

## 심화 Q&A

### Q. `synchronized`에서 예외가 발생해도 락이 항상 해제되는 이유는 무엇이며, 이것이 `ReentrantLock`과 어떤 차이를 만드는가?
`synchronized` 블록은 `monitorenter`/`monitorexit`과 예외 처리 경로로 구현되고, synchronized 메서드는 `ACC_SYNCHRONIZED` 플래그에 따라 JVM이 진입·종료를 처리한다. JVM은 블록 내부에서 예외가 발생해도 스택을 풀면서(unwind) `monitorexit`을 반드시 실행하도록 보장한다. 반면 `ReentrantLock`은 일반 메서드 호출이므로 `lock()`과 `unlock()` 사이에서 예외가 발생하면 개발자가 `finally`로 명시적으로 해제하지 않는 한 락이 영원히 반환되지 않는다. 즉 안전성은 `synchronized`가 언어 차원에서 보장하고, `ReentrantLock`은 사용자 책임이라는 차이가 있다.

### Q. 공정 모드(fair mode) `ReentrantLock`을 항상 쓰는 것이 안전하지 않은 이유는?
공정 모드는 경합 시 오래 기다린 스레드를 우선하지만 스레드 스케줄러의 공정성을 보장하지 않으며, 무인자 `tryLock()`은 공정 모드에서도 끼어들 수 있다. 대기 순서를 존중하는 인계가 경합 상황의 처리량(throughput)을 낮출 수 있지만, 매 획득마다 컨텍스트 스위칭이 강제되거나 항상 느린 것은 아니다. 짧은 임계 구역을 매우 빈번하게 잠그는 상황에서는 비공정 모드가 이미 CPU를 점유 중인 스레드에게 락을 연속으로 넘겨(barging) 전체 처리량을 높이는 경우가 많다. 따라서 공정성은 실제로 기아 문제가 관측되거나 응답 시간 형평성이 중요한 경우에만 선택적으로 적용해야 한다.

### Q. 여러 개의 `Condition`이 하나의 `ReentrantLock`에 필요한 실무 상황은 어떤 경우인가?
생산자-소비자(producer-consumer) 패턴에서 버퍼가 가득 찼을 때(`notFull`)와 비었을 때(`notEmpty`)를 구분해서 대기시켜야 하는 경우가 대표적이다. `synchronized` + `wait()`/`notifyAll()`은 객체당 조건 변수가 하나뿐이라 관련 없는 대기자까지 모두 깨워야 하지만, `Condition`을 두 개 만들면 `notFull.signal()`과 `notEmpty.signal()`을 분리해 불필요한 깨어남(spurious wakeup 외의 불필요 경쟁)을 줄이고 성능을 개선할 수 있다.

### Q. `synchronized`의 락 팽창(lock inflation) 과정에서 성능 저하가 발생하는 지점은 어디인가?
경합이 없을 때는 HotSpot의 경량 잠금 경로를 사용해 대기·스케줄링 비용을 줄일 수 있다. 경합·대기 등 조건에 따라 모니터가 팽창하고 parking과 스케줄링 비용이 늘 수 있다. 두 번째 스레드의 시도마다 즉시 팽창하는 것은 아니며 HotSpot은 사용하지 않는 모니터를 비동기로 deflate할 수 있다. CAS 횟수나 상태 전환은 JDK 구현 세부이므로 고정 비용으로 가정하지 않는다.

### Q. `ReentrantLock`과 `synchronized`를 같은 객체에 섞어 쓰면 어떤 문제가 생기는가?
`ReentrantLock`은 객체의 모니터(intrinsic lock)와 완전히 별개의 락 메커니즘이다. 한 스레드가 `synchronized`로 모니터를 획득한 상태에서 다른 스레드가 같은 자원을 `ReentrantLock`으로 보호하려 하면 두 락은 서로를 인지하지 못해 상호 배제가 깨진다. 하나의 자원에는 반드시 하나의 락 전략만 일관되게 사용해야 한다.

### Q. `tryLock()`을 이용한 데드락 회피 전략은 왜 완전한 해결책이 아닌가?
`tryLock(timeout)`으로 일정 시간 안에 두 번째 락을 못 얻으면 첫 번째 락을 풀고 재시도하는 방식은 순환 대기(circular wait)를 끊어 데드락을 회피할 수 있지만, 여러 스레드가 동시에 타임아웃 후 재시도를 반복하면 라이브락(livelock, 서로 양보만 하다 진행이 안 되는 상태)에 빠질 수 있다. 재시도 간격에 무작위 지연(jitter)을 주는 등 추가 조치가 없으면 근본적으로 해결됐다고 보기 어렵다.

## 관련 개념
- [스레드 생명주기와 상태](스레드%20생명주기와%20상태.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)
- [volatile과 가시성](volatile과%20가시성.md)
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)

## 참고 자료

- [JLS 25 §17](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html) — 모니터·자동 해제·wait set.
- [JLS 25 §8.4.3.6](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.3.6) — 인스턴스와 정적 `synchronized` 메서드가 얻는 모니터.
- [Java SE 25 ReentrantLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html) — 공정성·tryLock 예외·인터럽트·Condition.
- [JVMS 25 §2.11.10](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.10) — synchronized 메서드와 블록 바이트코드 차이.
- [JEP 491](https://openjdk.org/jeps/491) — JDK 24+ 모니터 구현과 가상 스레드.
- [Java SE 25 Condition](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html) — await의 락 해제·재획득·허위 깨어남과 awaitNanos의 남은 시간.
- [Java SE 25 Object.wait](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#wait(long,int)) — 대상 모니터 해제, 인터럽트·시간 제한 대기와 반환 전 재획득.
- [OpenJDK jdk-25-ga ObjectMonitor](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/runtime/objectMonitor.cpp) — 모니터 소유 상태·경합과 대기 구현.
