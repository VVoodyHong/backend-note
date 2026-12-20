---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "stampedlock", "optimistic-read", "concurrency", "lock"]
updated: 2026-12-20
---

# StampedLock과 낙관적 읽기

## 핵심 정의
`StampedLock`의 낙관적 읽기는 읽기 락 없이 먼저 값을 복사하고, 그사이 [[#Q. 같은 값을 다시 써도 검증이 실패할까?|쓰기 락이 개입했는지]] 확인하는 방식이다. 좌표가 `(3, 4)`에서 `(6, 8)`로 바뀔 때 이전 `x`와 새 `y`가 섞인 `(3, 8)`을 사용하지 않으려면 **복사한 뒤 검증**해야 한다.

Java 8부터 제공되는 이 락은 읽기 락과 쓰기 락도 지원한다. 획득할 때 받은 `long` 값인 스탬프로 해제하거나 모드를 바꾼다. `ReentrantReadWriteLock`과 달리 재진입과 `Condition`을 지원하지 않는다.

## 동작 원리 / 구조

`writeLock()`과 `readLock()`은 락을 얻을 때까지 기다릴 수 있다. 획득하면 해제에 쓸 스탬프를 돌려준다.

| 호출 | 획득 조건 |
|---|---|
| `writeLock()` | 읽기·쓰기 락이 모두 풀려야 단독 획득 |
| `readLock()` | 다른 읽기와 공유 가능. 쓰기 상태와 대기 정책에 따라 대기 |
| `tryOptimisticRead()` | 대기 없이 쓰기 락이 있으면 `0`, 없으면 검증용 스탬프 |

### 좌표를 복사한 뒤 스탬프 검증하기

JShell에서 `import java.util.concurrent.locks.StampedLock;`을 먼저 실행하고 아래 필드와 메서드를 선언한다. 처음 좌표는 `(0, 0)`이다.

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

같은 JShell 세션에서 첫 이동과 거리 계산을 실행한다. 다음 그림에서는 **두 번째 이동**이 좌표를 읽는 도중에 끼어든다.

```java
move(3, 4);
System.out.println(distanceFromOrigin()); // 5.0
```

```mermaid
---
config:
  flowchart:
    rankSpacing: 32
---
flowchart TD
    accTitle: 낙관적 읽기 검증 실패와 재조회
    accDescr: 처음 좌표는 3, 4다. 읽는 스레드가 스탬프를 받고 x에서 3을 복사한 뒤 쓰는 스레드가 좌표를 6, 8로 바꾼다. 이어 읽은 y는 8이다. validate가 실패하므로 섞인 3, 8을 버리고 읽기 락으로 6, 8을 다시 읽는다.
    A["읽는 쪽: (3, 4)에서 시작<br/>스탬프 받고 x=3 복사"] --> C["쓰는 쪽: 쓰기 락으로 (6, 8) 저장"]
    C --> D["읽는 쪽: y=8 복사"]
    D --> E["validate=false: (3, 8)을 버림"]
    E --> F["읽기 락으로 (6, 8)을 다시 읽음"]
```

같은 JShell에서 그림의 순서를 한 스레드로 재현할 수 있다. `x`를 복사한 직후 두 번째 이동을 끼워 넣는다.

```java
var stamp = lock.tryOptimisticRead();
var oldX = x;
move(3, 4);
var newY = y;
System.out.println(lock.validate(stamp)); // false
System.out.println(distanceFromOrigin()); // 10.0
```

`oldX = 3`과 `newY = 8`을 섞어 거리를 구하면 약 8.54가 나온다. 이동 전 거리 5와 이동 후 거리 10 어느 쪽과도 맞지 않는다. 쓰기 락을 이미 풀었어도 이전 스탬프는 무효다. 그림의 메서드는 이 쌍을 버리고 읽기 락을 잡아 다시 읽는다. 위 코드의 마지막 줄은 이동이 끝난 뒤 거리를 새로 구한 결과다.

`tryOptimisticRead()`가 `0`이면 쓰기 락이 이미 잡혀 있다. 이때는 필드를 읽기 전에 읽기 락부터 얻는다. 스탬프를 받았어도 값을 복사하는 사이에 쓰기 락이 개입하면 검증이 실패한다. 복사한 값은 로컬 변수에만 담고 검증을 통과한 뒤에 배열 인덱스나 외부 호출에 쓴다.

거리 계산에는 `Math.hypot()`을 쓴다. 좌표가 매우 크거나 작을 때 중간에 제곱하면서 생길 수 있는 오버플로우나 언더플로우를 피하기 위해서다.

**쓰기 락을 새로 요청할 때와 기존 읽기 락을 변환할 때**는 결과가 다르다. JBR 25와 Oracle JDK 27에서 읽기 락을 두 번 얻어 스탬프를 `a`, `b`에 담고 차례로 호출했다.

1. `tryConvertToWriteLock(a)`는 `0`이다. 읽기 락 두 개가 그대로 남는다.
2. `unlockRead(b)`로 하나를 풀어도 `tryWriteLock()`은 `0`이다. 남은 읽기 락이 새 쓰기 락의 획득을 막는다.
3. 같은 상태에서 `tryConvertToWriteLock(a)`는 변환에 성공한다. 이제 **새 쓰기 스탬프**로 한 번만 해제한다.

읽기에서 쓰기로의 전환은 [[교착상태#Q. 재진입 가능한 읽기/쓰기 락이면 읽기에서 쓰기로도 바로 승격되는가?|재진입을 지원하는지]]와 별개다. 반대로 쓰기에서 읽기로 전환할 때는 `tryConvertToReadLock()`을 쓴다.

쓰기 락을 가진 스레드가 같은 쓰기 락을 다시 요청하면 자신을 기다릴 수 있다. [[#Q. 읽기 락에서 쓰기 락으로 전환할 때 0을 반환하면 어떻게 해제하는가?|변환에 실패했을 때도 원래 스탬프가 필요하다]]. 스탬프는 재사용될 수 있어 영구 식별자로 쓸 수 없다.

## 실무 관점
- 좌표를 읽을 때 `tryOptimisticRead()`가 0인 횟수와 0이 아닌 스탬프에서 `validate()`가 실패한 횟수를 따로 센다. 두 경우 모두 위 코드가 읽기 락으로 돌아간다. 재시도가 잦다면 같은 읽기·쓰기 부하에서 `ReentrantReadWriteLock`과 처리량을 비교한다. 재진입이나 `Condition`이 필요하면 `StampedLock`은 맞지 않는다.
- 읽기 락을 잡은 채 `writeLock()`을 부르면 자신의 읽기 락이 풀리기를 기다릴 수 있다. 반면 같은 스레드에서 `tryReadLock()`은 한 번 더 성공해 읽기 락 수가 2가 됐다. 이 두 락을 변환 없이 풀려면 각각 받은 스탬프로 한 번씩 해제한다.
- [[#Q. `validate()`에 실패한 값도 이전 좌표로 쓸 수 있는가?|검증에 실패한 좌표]]를 이미 외부로 보냈다면 다시 읽어도 그 전송을 취소할 수 없다. 외부 호출은 검증을 통과하거나 읽기 락에서 값을 다시 얻은 뒤에 한다.
- 락 대기 중 인터럽트에 응답해야 하면 읽기는 `readLockInterruptibly()`, 쓰기는 `writeLockInterruptibly()`를 쓴다. 기본 `readLock()`과 `writeLock()`은 대기 중 인터럽트만으로 반환하지 않는다. 시간 제한을 두어 획득을 시도할 수 있고, 공정한 대기 순서가 필요하면 공정 모드가 있는 `ReentrantReadWriteLock`을 검토한다.
- 같은 `StampedLock`에서 획득·변환한 스탬프로 한 번만 해제한다. 낙관적 읽기는 락을 잡지 않으므로 해제할 필요가 없다.
- 스탬프의 상태·모드가 해제하려는 락과 맞지 않으면 `IllegalMonitorStateException`이 발생한다. 스탬프는 락마다 고유하지 않아서 다른 락의 스탬프를 잘못 넘겨도 항상 검출되지는 않는다.

## 심화 Q&A

### Q. 같은 값을 다시 써도 검증이 실패할까?
`(3, 4)`를 바꾸지 않고 쓰기 락만 얻었다 풀어도 이전 낙관적 스탬프의 `validate()`는 `false`다. 검증하는 것은 스탬프를 받은 뒤 쓰기 락을 획득한 이력이다. 좌표가 같아 보여도 실패하면 복사한 값을 버리고 다시 읽는다.

### Q. 좌표를 `volatile` 참조 하나로 읽어도 일관성이 유지되는가?
좌표를 불변 객체로 묶어 `volatile` 참조나 `AtomicReference`에서 한 번만 읽으면 두 값이 섞이지 않는다. `volatile double x, y`에서 각각 읽으면 두 읽기 사이에 좌표가 바뀔 수 있다. 기존 가변 필드를 유지하면서 도중에 쓰기가 있었는지 검증할 때 `StampedLock`을 쓸 수 있다.

### Q. `validate()`에 실패한 값도 이전 좌표로 쓸 수 있는가?
이전 좌표 `(3, 4)`는 실제 위치였지만 섞여 읽힌 `(3, 8)`은 이 이동에서 존재한 적이 없다. 거리를 계산하면 이전 거리 `5`도 새 거리 `10`도 아닌 값이 나온다. 검증에 실패한 좌표는 버리고 제한된 횟수만큼 다시 시도하거나 읽기 락을 잡고 새로 읽는다.

### Q. `validate()`가 성공하면 아직 락을 보유한 상태인가?
스탬프 검증에 성공해도 읽기 락이 이미 풀렸을 수 있다. JBR 25와 Oracle JDK 27에서 읽기 락 두 개를 모두 풀고 쓰기가 없는 상태로 첫 스탬프를 검사했다. `validate()`는 `true`, `getReadLockCount()`는 `0`이었다.

`StampedLock`은 스레드별 소유권과 재진입 횟수를 추적하지 않는다. 다른 스레드에 스탬프를 넘겨 해제를 맡길 수 있으므로 누가 해제할지 호출자가 정한다.

### Q. 기다리던 쓰기 요청이 먼저 락을 얻을까?
`StampedLock`은 먼저 기다린 쓰기 요청을 뒤늦은 읽기 요청보다 우선한다고 보장하지 않는다. 업무의 엄격한 순서가 필요하면 별도 대기열에서 관리한다.

Java SE 25의 공정 모드 `ReentrantReadWriteLock`은 대략적인 도착 순서에 따라 오래 기다린 쓰기 스레드나 먼저 도착한 읽기 스레드 그룹에 락을 줄 수 있다. 인자 없는 `tryLock()`은 이때도 대기자를 앞지를 수 있다.

### Q. 같은 락 객체에 `synchronized`를 쓰면?
한 경로가 `StampedLock`의 쓰기 락을 얻어도 다른 경로는 같은 객체의 내장 모니터(intrinsic monitor)를 얻을 수 있다. 같은 필드를 두 방식으로 따로 잠그면 동시에 변경할 수 있다. [[synchronized와 Lock#Q. 같은 객체의 모니터를 잡으면 `tryLock()`도 막히는가?|워커의 락 획득 결과]]와 같은 문제다.

### Q. validate가 성공한 뒤 객체 필드를 추가로 읽어도 안전한가?
`validate()`가 성공해도 **검증 뒤에 읽은 필드**까지 같은 스냅샷이라고 보장하지 않는다. 검증은 앞서 로컬 변수에 복사한 값에만 적용된다. 검증 직후 쓰기 스레드(writer)가 쓰기 락을 얻을 수 있기 때문이다.

참조를 복사해 뒀어도 검증 뒤에 그 참조가 가리키는 가변 객체를 순회하면 보호되지 않는다. 검증이 의미 있으려면 모든 변경 경로가 같은 쓰기 락을 써야 한다.

### Q. 읽기 락에서 쓰기 락으로 전환할 때 0을 반환하면 어떻게 해제하는가?
`tryConvertToWriteLock(readStamp)`가 0이면 기존 읽기 락이 남는다. 원래 스탬프를 보존하고 성공했을 때만 새 스탬프로 바꾼다.

실패한 뒤 읽기 락을 놓고 쓰기 락을 새로 얻었다면 그사이 상태가 바뀔 수 있으므로 조건을 다시 확인한다. 여러 번 읽기 락을 얻을 수 있어도 스레드 소유권에 기반한 재진입이 보장되지는 않는다.

## 관련 개념
- [synchronized와 Lock](synchronized와%20Lock.md) — 읽는 동안 처음부터 락을 유지하려면 읽기·쓰기 락의 획득 방식을 본다.
- [volatile과 가시성](volatile과%20가시성.md) — 같은 변수의 쓰기를 후속 읽기에서 보는 것과 좌표 두 개의 일관된 쌍을 읽는 일을 구분한다.
- [Java Memory Model과 happens-before](Java%20Memory%20Model과%20happens-before.md) — 락 해제와 다음 획득이 두 스레드 사이에 어떤 순서를 만드는지 확인한다.
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md) — 재진입할 수 없는 락을 다시 기다릴 때 누구의 진행이 멈추는지 살핀다.

## 참고 자료

- [Java SE 25 StampedLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/StampedLock.html) — 낙관적 검증·인터럽트 가능한 획득·변환·비재진입·소유권과 stamp 유효성.
- [Java SE 25 Math.hypot](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#hypot(double,double)) — 거리 계산에서 중간 제곱의 오버플로우·언더플로우 방지.
- [Java SE 25 ReentrantReadWriteLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html) — 공정 모드에서 읽기 그룹의 획득 순서와 무인자 `tryLock` 예외.
- [OpenJDK jdk-25+36 StampedLock](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/util/concurrent/locks/StampedLock.java) — 초기 상태와 `unlockRead()`의 검사 조건. 스탬프가 소유자별로 고유하지 않은 이유.
