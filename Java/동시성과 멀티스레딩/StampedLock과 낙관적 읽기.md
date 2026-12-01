---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "stampedlock", "optimistic-read", "concurrency", "lock"]
updated: 2026-12-01
---

# StampedLock과 낙관적 읽기

## 핵심 정의
`StampedLock`의 낙관적 읽기(optimistic read)는 읽기 락을 잡지 않고 상태를 읽은 뒤, 그 사이에 쓰기 락이 개입하지 않았음을 확인하고 결과를 쓰는 방식이다. 호출자는 스탬프(stamp)를 받은 뒤 필요한 값을 로컬 변수에 담고 `validate()`로 검사한다. 검증에 실패하면 그 값을 버리고 다시 읽는다.

이 락은 Java 8부터 제공된다. 쓰기 락(write lock)과 읽기 락(pessimistic read lock)도 제공하며, 락을 풀거나 모드를 바꿀 때는 획득 시 받은 `long` 스탬프를 사용한다.

`ReentrantReadWriteLock`과 목적은 비슷하지만(읽기 다수/쓰기 소수 상황에서 처리량 향상), `StampedLock`은 재진입(reentrant)을 지원하지 않고 `Condition`도 없는 대신, 락 자체를 잡지 않는 낙관적 읽기 모드로 더 높은 처리량을 낼 수 있다.

## 동작 원리 / 구조

세 가지 모드 비교:

| 호출 | 대기와 반환 |
|---|---|
| `writeLock()` | 배타적으로 잠근 뒤 스탬프를 반환한다. 기존 읽기나 쓰기가 끝날 때까지 기다릴 수 있다. |
| `readLock()` | 다른 읽기와 공유할 수 있다. 쓰기 상태와 대기 정책에 따라 기다린 뒤 스탬프를 받는다. |
| `tryOptimisticRead()` | 기다리지 않는다. 쓰기 락이 있으면 `0`, 그 외에는 검증에 쓸 스탬프를 반환한다. |

### 좌표를 복사한 뒤 스탬프 검증하기

```java
private final StampedLock lock = new StampedLock();
private double x, y;

// 낙관적 읽기 패턴
double distanceFromOrigin() {
    long stamp = lock.tryOptimisticRead();
    if (stamp != 0L) {
        double currentX = x, currentY = y;
        if (lock.validate(stamp)) {
            return Math.hypot(currentX, currentY);
        }
    }

    // 발급 실패 또는 검증 실패면 읽기 락 아래에서 새 스냅샷을 얻는다.
    long readStamp = lock.readLock();
    double currentX, currentY;
    try {
        currentX = x;
        currentY = y;
    } finally {
        lock.unlockRead(readStamp);
    }
    return Math.hypot(currentX, currentY);
}

// 쓰기
void move(double deltaX, double deltaY) {
    long stamp = lock.writeLock();
    try {
        x += deltaX;
        y += deltaY;
    } finally {
        lock.unlockWrite(stamp);
    }
}
```

```mermaid
flowchart TD
    accTitle: 낙관적 읽기 검증 실패와 재조회
    accDescr: 읽는 스레드가 x에서 3을 복사한 뒤 쓰는 스레드가 좌표를 6, 8로 바꾼다. 이어 읽은 y는 8이다. validate가 실패하므로 섞인 3, 8을 버리고 읽기 락으로 6, 8을 다시 읽는다.
    A["처음 좌표 (3, 4)"] --> B["읽는 쪽: 스탬프 받고 x=3 복사"]
    B --> C["쓰는 쪽: 쓰기 락으로 (6, 8) 저장"]
    C --> D["읽는 쪽: y=8 복사"]
    D --> E["validate=false: (3, 8)을 버림"]
    E --> F["읽기 락으로 (6, 8)을 다시 읽음"]
```

한 스레드가 `x`를 읽은 직후 쓰기 작업을 끼워 넣으면 `(3, 8)`처럼 저장된 적 없는 좌표 조합을 얻을 수 있다. 쓰기 락이 이미 풀렸는데도 `validate()`는 `false`를 반환한다. 예제는 읽기 락 아래 `(6, 8)`을 다시 복사해 거리 `10`을 반환한다.

`tryOptimisticRead()`가 `0`을 반환하면 이미 쓰기 락이 잡혀 있어 필드를 읽기 전에 폴백한다. 스탬프가 있어도 읽고 있는 사이에 쓰기 락이 개입하면 검증이 실패한다. 검증 전 값은 로컬 변수에만 담고, 배열 인덱스나 외부 호출에는 검증이 끝난 뒤 사용한다. 좌표 값이 매우 크거나 작은 경우에도 중간 제곱에서 오버플로우나 언더플로우가 나지 않도록 거리 계산에는 `Math.hypot()`을 쓴다.

**읽기에서 쓰기로 바꾸려는 경우.** 두 독자 A·B가 각각 읽기 스탬프를 가진 상태에서 A가 `tryConvertToWriteLock(aStamp)`를 호출하면 결과는 0이다. A는 여전히 읽기 락을 보유한다. B가 자기 읽기 락을 풀고 다른 독자가 들어오지 않으면 A가 같은 스탬프로 재시도해 쓰기 스탬프를 받을 수 있다. 성공한 뒤에는 **새 쓰기 스탬프**로 해제한다.

모드 전환은 원래 락을 보유한 채 시도한다. 쓰기에서 읽기로 전환할 때는 `tryConvertToReadLock()`을 사용한다.

쓰기 락을 획득한 채 같은 락을 다시 획득하면 자기 자신을 기다릴 수 있다. 변환 메서드가 0을 반환하면 변환 실패이며, 기존 읽기 락을 해제하고 쓰기 락을 다시 얻는 경로에서는 보호 조건을 재검사해야 한다. 스탬프는 장기간 영구 식별자가 아니고 재활용될 수 있다.

## 실무 관점
- 읽기가 압도적으로 많고 쓰기가 드문 데이터 구조(좌표, 캐시된 통계, 설정값 스냅샷)에서 `ReentrantReadWriteLock`보다 더 높은 처리량이 필요할 때 도입을 고려한다. 다만 재진입/`Condition`이 필요하면 `StampedLock`은 선택지에서 제외된다.
- `StampedLock`은 재진입을 지원하지 않는다. 같은 스레드가 읽기 락을 잡은 상태에서 다시 읽기 락이나 쓰기 락을 시도하면 데드락(deadlock)에 빠질 수 있다. `synchronized`나 `ReentrantLock`에 익숙한 개발자가 재진입을 당연하게 가정하고 재귀 호출 안에서 락을 다시 잡다가 겪는 실무 장애 패턴이다.
- 낙관적 읽기 구간에서는 읽은 필드를 로컬 변수로 복사만 하고, `validate()` 이전에 그 값으로 외부 시스템 호출이나 예외를 던지는 등 되돌릴 수 없는 부수 효과를 일으키면 안 된다. 검증에 실패해도 이미 발생한 부수 효과는 취소할 수 없기 때문이다.
- 락 대기 중 인터럽트에 응답해야 하면 읽기는 `readLockInterruptibly()`, 쓰기는 `writeLockInterruptibly()`를 쓴다. 기본 `readLock()`과 `writeLock()`은 대기 중 인터럽트만으로 반환하지 않는다. 시간 제한을 두어 획득을 시도할 수 있고, 공정한 대기 순서가 필요하면 공정 모드가 있는 `ReentrantReadWriteLock`을 검토한다.
- 해제에는 같은 StampedLock 인스턴스에서 해당 획득·변환으로 받은 스탬프를 전달한다. 낙관적 읽기는 잠금을 획득하지 않으므로 해제하지 않는다. API가 검사하는 것은 스탬프와 현재 락 상태의 일치이며, 상태·모드가 맞지 않으면 `IllegalMonitorStateException`이 발생한다. 스탬프는 락 인스턴스의 고유 식별자가 아니므로 다른 인스턴스의 스탬프 혼용을 항상 검출한다고 가정하면 안 된다. 락과 스탬프의 대응 및 한 번의 해제 책임을 호출 코드가 유지해야 한다.

## 심화 Q&A

### Q. 낙관적 읽기가 다른 스레드를 전혀 블로킹하지 않는데도 데이터 일관성이 깨지지 않는 이유는?
위 예의 `(3, 8)`처럼 갱신 전후의 값이 섞여도 `validate()`가 실패하면 버리고 읽기 락에서 다시 읽는다. 검증 대상은 좌표의 값이 아니라, 낙관적 스탬프를 받은 뒤 쓰기 락을 획득한 이력이 있는지다. 예를 들어 `(3, 4)`를 그대로 둔 채 쓰기 락을 얻었다 풀어도 기존 스탬프의 `validate()`는 `false`다.

### Q. `StampedLock`의 낙관적 읽기가 `AtomicReference`나 `volatile` 필드로는 대체할 수 없는 경우는 언제인가?
독립된 volatile 필드를 각각 읽는 것만으로 여러 필드의 일관된 조합이 보장되지는 않는다. 다만 불변 스냅샷 객체 하나를 volatile/AtomicReference로 교체하는 방식은 여러 값을 함께 공개하는 대안이다. `StampedLock`의 낙관적 읽기는 여러 필드(위 예시의 x, y)를 하나의 논리적 스냅샷으로 함께 읽고 그 사이에 어떤 쓰기도 끼어들지 않았음을 한 번에 검증할 수 있다는 점에서 다르다. 즉 여러 상태를 원자적으로 함께 읽어야 하는데 락으로 인한 블로킹은 피하고 싶은 경우가 낙관적 읽기가 진가를 발휘하는 지점이다.

### Q. 낙관적 읽기 재시도(폴백) 로직을 생략하고 `validate()` 실패 시 그냥 오래된 값을 반환하면 어떤 문제가 생기는가?
`validate()`가 실패했다는 것은 읽은 값이 쓰기와 겹쳐 일관성이 깨졌을 수 있다는 뜻이다(예: x는 새 값, y는 옛 값이 섞여 읽힌 상태). 이를 무시하고 그대로 반환하면 애플리케이션 로직이 절대 존재할 수 없는 상태 조합을 정상값으로 처리해 계산 오류나 잘못된 분기로 이어질 수 있다. 검증에 실패한 결과는 폐기하고, 비관적 읽기로 전환하거나 제한된 낙관적 재시도 등으로 유효한 결과를 확보해야 한다. 반드시 한 가지 폴백 방식만 허용되는 것은 아니다.

### Q. `StampedLock`이 재진입을 지원하지 않는 설계 트레이드오프는 무엇을 얻기 위한 것인가?
재진입을 지원하려면 락 내부에 현재 소유 스레드와 보유 횟수(hold count)를 추적하는 상태가 필요한데, 이 상태 추적을 생략하면 구현과 빠른 경로를 단순화할 수 있다. 낙관적 읽기와 재진입이 논리적으로 양립 불가능한 것은 아니다. `StampedLock`은 소유권 개념을 없애고 순수하게 스탬프(카운터) 기반으로 상태를 표현함으로써 오버헤드를 최소화하고 낙관적 읽기라는 락-프리(lock-free)에 가까운 경로를 가능하게 했다. 재진입 안전성을 포기하는 대신 더 가볍고 빠른 락을 얻은 것이다.

### Q. 쓰기 락 대기 중인 스레드가 있을 때 비관적 읽기 락 요청은 어떻게 처리되는가?
A. `StampedLock`은 대기 중인 쓰기 요청을 뒤늦은 읽기 요청보다 먼저 처리한다고 보장하지 않는다. Java SE 25의 공정 모드 `ReentrantReadWriteLock`은 대략적인 도착 순서에 따라 가장 오래 기다린 쓰기 스레드나 먼저 도착한 읽기 스레드 그룹에 락을 줄 수 있다. 무인자 `tryLock()`은 이 공정 모드에서도 대기자보다 먼저 획득할 수 있다. 업무의 엄격한 순서가 필요하면 별도의 대기열로 순서를 관리한다.

### Q. `StampedLock`을 `synchronized` 블록과 함께 같은 자원에 사용하면 왜 위험한가?
`StampedLock`은 자바 객체의 내장 모니터(intrinsic monitor)와 완전히 별개의 동기화 메커니즘이다. 한 경로는 `StampedLock`으로, 다른 경로는 `synchronized`로 같은 필드를 보호하면 두 메커니즘이 서로의 락 상태를 전혀 인지하지 못해 상호 배제가 깨진다. 이는 [[synchronized와 Lock]]에서 다룬 "하나의 자원에는 하나의 락 전략만" 원칙이 `StampedLock`에도 동일하게 적용되는 사례다.

### Q. validate가 성공한 뒤 객체 필드를 추가로 읽어도 안전한가?
A. 검증은 앞서 로컬로 복사한 읽기에 대한 것이다. 성공 직후에도 writer가 진입할 수 있으므로, 검증 뒤 원본 필드를 다시 읽으면 같은 스냅샷이라는 보장이 사라진다. 참조를 로컬로 복사했어도 그 참조가 가리키는 가변 객체를 검증 후 순회하면 보호되지 않는다. 모든 변경 경로가 같은 쓰기 락을 사용해야 검증이 의미가 있다.

### Q. 읽기 락에서 쓰기 락으로 전환할 때 0을 반환하면 어떻게 해제하는가?
A. `tryConvertToWriteLock(readStamp)`가 0이면 기존 읽기 락은 그대로 남는다. 원래 stamp를 보존하고, 변환 성공 때만 새 stamp로 교체한다. 실패 후 읽기 락을 놓고 쓰기 락을 새로 얻었다면 그 사이 상태가 바뀔 수 있으므로 조건도 다시 검사한다. 여러 읽기 획득이 성공할 수 있다는 사실을 스레드 소유권에 기반한 재진입 보장으로 해석하지 않는다.

## 관련 개념
- [synchronized와 Lock](synchronized와%20Lock.md) — 읽는 동안 처음부터 락을 유지하려면 읽기·쓰기 락의 획득 방식을 본다.
- [volatile과 가시성](volatile과%20가시성.md) — 같은 변수의 쓰기를 후속 읽기에서 보는 것과 좌표 두 개의 일관된 쌍을 읽는 일을 구분한다.
- [Java Memory Model과 happens-before](Java%20Memory%20Model과%20happens-before.md) — 락 해제와 다음 획득이 두 스레드 사이에 어떤 순서를 만드는지 확인한다.
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md) — 재진입할 수 없는 락을 다시 기다릴 때 누구의 진행이 멈추는지 살핀다.

## 참고 자료

- [Java SE 25 StampedLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/StampedLock.html) — 낙관적 검증·인터럽트 가능한 획득·변환·비재진입·소유권과 stamp 유효성.
- [Java SE 25 Math.hypot](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#hypot(double,double)) — 거리 계산에서 중간 제곱의 오버플로우·언더플로우 방지.
- [Java SE 25 ReentrantReadWriteLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html) — 공정 모드에서 읽기 그룹의 획득 순서와 무인자 `tryLock` 예외.
- [OpenJDK jdk-25+36 StampedLock](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/util/concurrent/locks/StampedLock.java) — 초기 상태와 unlockRead 검사; stamp를 고유 소유자 식별자로 볼 수 없는 경계.
