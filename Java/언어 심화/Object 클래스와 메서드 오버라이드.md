---
category: "Java/언어 심화"
tags: ["java", "object", "tostring", "clone", "concurrency"]
updated: 2026-12-01
---

# Object 클래스와 메서드 오버라이드

## 핵심 정의
`java.lang.Object`는 자바 클래스 계층의 맨 위에서 객체가 공통으로 사용하는 메서드 계약을 정한다. `toString()`은 출력할 표현을, `getClass()`는 실행 중인 객체의 클래스를 제공하며 `clone()`은 객체 복사를 위한 메서드다.

`wait()`·`notify()`·`notifyAll()`은 객체의 모니터에서 대기하는 스레드를 조율한다. 제거가 예정된 `finalize()`와 함께 각 메서드의 적용 범위를 살펴본다. 동등성은 [[equals와 hashCode]]에서 다룬다.

## 동작 원리 / 구조
**toString()** — 기본 구현은 `클래스명@해시코드16진수`를 반환한다. 뒤쪽은 `hashCode()`의 16진수 표현이다. 서로 다른 객체라도 같은 해시 코드를 반환하면 같은 클래스명과 같은 접미사가 찍힐 수 있다. `Point`의 좌표를 보고 싶다면 도메인 값을 직접 출력한다.
```java
@Override
public String toString() {
    return "Point[x=%d, y=%d]".formatted(x, y);
}
```

**clone()** — `Object.clone()` 구현은 수신 객체가 `Cloneable`을 구현하지 않으면 `CloneNotSupportedException`을 던진다. 재정의한 메서드가 `super.clone()` 대신 생성자 등으로 직접 복사하는 경우까지 이 조건이 강제되지는 않는다. `Object.clone()`은 필드 값을 대입하듯 복사하는 얕은 복사(shallow copy)라서 참조 타입 필드는 원본과 복사본이 같은 객체를 공유한다. 배열의 `clone()`도 배열 자체를 새로 만들고 요소 값만 복사하므로 이차원 배열의 안쪽 배열은 공유된다.
```java
public class Box implements Cloneable {
    private List<String> items = new ArrayList<>();

    @Override
    public Box clone() {
        try {
            Box copy = (Box) super.clone();
            copy.items = new ArrayList<>(this.items); // 목록 구조 복사; String 요소는 불변이라 공유 가능
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }
}
```

위 `Box.clone()`에서 `super.clone()` 직후에는 원본과 복사본의 `items`가 같은 목록을 가리킨다. 다음 줄이 새 목록을 대입한 뒤의 차이다.

| 원본 목록이 `["A"]`일 때 복사본에 `"B"` 추가 | 원본 `items` | 복사본 `items` |
|---|---|---|
| `super.clone()`만 사용 | `["A", "B"]` | `["A", "B"]` |
| 예제처럼 `new ArrayList<>(this.items)`도 실행 | `["A"]` | `["A", "B"]` |

배열에서도 복사하는 층이 중요하다. `int[][] grid = {{1}};`에서 `var copy = grid.clone();` 뒤 `copy[0][0] = 9`를 실행하면 원본의 `grid[0][0]`도 9다. 반대로 `copy[0] = new int[]{4}`는 복사본 바깥 배열의 첫 참조만 바꾸므로 원본은 여전히 9다.

**getClass()** — 런타임 실제 타입을 반환하며 `final` 메서드라 재정의할 수 없다. 리플렉션(reflection) 기반 로직이나 `equals()` 구현에서 타입 비교에 쓰인다.

**wait() / notify() / notifyAll()** — 조건을 기다리는 쪽과 조건을 바꾸는 쪽이 같은 객체의 모니터를 사용한다. 아래 두 `synchronized` 인스턴스 메서드가 잠그는 객체는 모두 `Gate` 자신이다.

```java
class Gate {
    private boolean open;

    synchronized void awaitOpen() throws InterruptedException {
        while (!open) wait();
    }

    synchronized void open() {
        open = true;
        notifyAll();
    }
}
```

기다리는 스레드는 `wait()`에서 이 모니터를 풀고, 통지를 받은 뒤 모니터를 다시 얻어 `open`을 검사한다. 조건이 충족되지 않아도 깨어날 수 있어 `while`로 확인한다. 먼저 `open()`을 호출했다면 나중의 `awaitOpen()`은 `true`를 읽어 바로 반환한다. 대상 모니터를 소유하지 않은 채 `wait()`나 `notifyAll()`을 호출하면 `IllegalMonitorStateException`이 발생한다.

**finalize()** — 객체가 GC(가비지 컬렉션)되기 직전 호출되도록 설계됐던 메서드이지만, 호출 시점 보장이 없고 성능 저하와 예외 처리 문제로 Java 9에서 deprecated, Java 18(JEP 421)에서 forRemoval=true가 되었다. JDK 25에서도 제거 예정 API로 남아 있다. 대안으로 `java.lang.ref.Cleaner`나 `try-with-resources` 기반 `AutoCloseable`을 쓴다.

## 실무 관점
- `toString()`을 재정의하지 않으면 로그에 `com.example.User@1a2b3c4d`처럼 의미 없는 문자열이 찍혀 장애 대응 시 디버깅 시간이 늘어난다. IDE 자동 생성이나 `record`(자동 생성됨), Lombok `@ToString`으로 관리하는 것이 일반적이다. 단 비밀번호, 토큰 등 민감 정보는 `toString()`에 포함하면 로그 유출 위험이 있으므로 제외해야 한다.
- `clone()`은 `Cloneable`의 설계 자체가 결함이 많다고 알려져 있다(Effective Java). 얕은 복사 기본 동작, 체크 예외 처리, 생성자를 거치지 않는 객체 생성 방식 때문에 실무에서는 복사 생성자(copy constructor)나 정적 팩터리 메서드(static factory method)로 명시적인 복사를 구현하는 것을 권장한다.
- `wait()`/`notify()`를 직접 다루는 코드는 거의 작성할 일이 없다. `java.util.concurrent`의 `Lock`, `Condition`, `BlockingQueue`, `CountDownLatch` 등이 이를 안전하게 감싼 상위 도구를 제공한다. 직접 구현이 필요하다면 [[synchronized와 Lock]] 참고.
- `finalize()`에 리소스 정리 로직을 넣는 것은 안티패턴이다. 호출 시점이 GC 스케줄에 종속되어 예측 불가능하고, `finalize()` 안에서 발생한 예외는 무시된다. 파일 핸들, 커넥션 등은 try-with-resources/close로 명시적으로 해제한다. Cleaner의 자동 실행은 시각을 보장하지 않는 보조 수단이다.

### 중첩된 모니터에서 wait 호출하기

`wait`는 호출 대상 모니터에 대한 재진입 횟수만큼의 소유권을 모두 해제하고, 반환 전에 다시 획득한다. 다른 객체의 모니터는 계속 소유한다. `synchronized(a) { synchronized(b) { b.wait(); } }`에서 신호를 만들 스레드가 `a`를 필요로 하면 진행이 막힐 수 있다. 대기 전에 보유한 다른 락까지 함께 해제된다고 가정하지 않는다.

## 심화 Q&A

### Q. wait()를 호출할 때 조건을 if가 아니라 while로 감싸야 하는 이유는?
`notify()`로 깨어난 스레드가 다시 락을 획득했을 때 조건이 여전히 참이라는 보장이 없다. 여러 스레드가 동시에 대기 중이었다면 먼저 깨어난 다른 스레드가 조건을 이미 소비했을 수 있고, JVM 명세상 스퓨리어스 웨이크업(spurious wakeup, `notify` 없이 깨어나는 현상)도 허용된다. `if`로 한 번만 검사하면 조건이 거짓인 채로 임계 구역에 진입하는 버그가 생기므로, 깨어난 뒤에도 조건을 `while`로 재검사해야 한다.

### Q. notify()와 notifyAll()을 상황에 따라 선택하는 기준은?
대기 중인 스레드가 모두 동일한 조건을 기다리고 그중 하나만 깨어나도 충분하면 `notify()`로 오버헤드를 줄일 수 있다. 하지만 서로 다른 조건을 기다리는 스레드들이 같은 모니터에 섞여 있다면 `notify()`는 엉뚱한 스레드를 깨워 나머지가 영원히 대기하는 신호 손실(missed signal) 문제를 일으킬 수 있다. 확신이 없다면 `notifyAll()`이 안전하며, 성능이 중요한 경우에만 조건을 명확히 분리한 뒤 `notify()`를 검토한다.

### Q. clone()이 생성자를 호출하지 않는다는 것이 왜 문제가 되는가?
`super.clone()`은 객체의 필드를 메모리 수준에서 그대로 복제하는 방식으로 동작해, 생성자에서 수행하던 유효성 검증이나 불변식(invariant) 설정 로직을 건너뛴다. 이미 원본 필드에 저장된 값은 복사되므로 모든 필드 초기화가 사라진다는 뜻은 아니다. 그러나 새 인스턴스마다 필요한 외부 등록·고유 식별자 생성 같은 생성자의 부수 효과는 다시 실행되지 않고, 가변 참조를 공유하면 독립성에 관한 불변식도 깨질 수 있다. 이 때문에 Effective Java는 `clone()` 대신 복사 생성자나 정적 팩터리 메서드를 권장한다.

### Q. finalize()가 제거 예정(forRemoval)인 근본적인 이유와 Cleaner가 이를 어떻게 개선했는가?
`finalize()`는 GC 시점에 따라 호출이 지연된다. 실행 중 자신을 다시 도달 가능하게 만들어 객체의 회수를 늦출 수 있고(resurrection), 내부 예외는 무시된다.

`Cleaner`에서는 정리 액션을 대상 객체와 분리한다. 액션이 대상을 강하게 참조하면 대상이 phantom reachable로 넘어가지 않아 자동 정리가 실행되지 않는다. 자동 정리는 명시적 `close()`를 보완한다.

OpenJDK 25·27에서 자동 정리 스레드는 액션의 예외를 무시하고 다음 정리를 진행한다. `Cleanable.clean()`을 직접 호출해 액션을 실행한 스레드는 그 예외를 받는다. 액션이 시작된 뒤 다른 `clean()` 호출은 먼저 반환할 수 있으므로, 여러 `close()` 호출이 완료까지 기다려야 하면 별도로 동기화한다.

### Q. getClass()가 final인데도 equals() 구현에서 instanceof 대신 이를 쓰는 경우가 있는 이유는?
`getClass()` 비교는 동등성 범위를 같은 런타임 클래스로 제한한다. 상위 클래스가 `instanceof`로 하위 클래스까지 받아들이는 설계라면, 하위 클래스가 새 필드까지 요구할 때 양쪽 `equals()`의 결과가 달라질 수 있다. 값 객체를 `final` 클래스로 선언하면 이 상속 경계가 사라진다. 프록시를 포함시키는 경우에는 [[equals와 hashCode]]의 동등성 기준을 적용한다.

### Q. toString()을 재정의할 때 성능 관점에서 주의할 점은?
로그 레벨이 비활성화된 상황에서도 `log.debug("data: " + heavyObject.toString())`처럼 문자열 연결이 인자로 먼저 평가되면, `toString()` 내부에서 컬렉션 순회나 지연 로딩(lazy loading) 프록시 초기화 같은 무거운 연산이 로그 레벨과 무관하게 항상 실행된다. SLF4J 스타일의 플레이스홀더(`log.debug("data: {}", heavyObject)`)를 쓰면 실제로 로그가 출력될 때만 `toString()`이 호출되도록 지연시킬 수 있다.

## 관련 개념
- [equals와 hashCode](../언어%20핵심/equals와%20hashCode.md)
- [synchronized와 Lock](../동시성과%20멀티스레딩/synchronized와%20Lock.md)
- [try-with-resources](../예외%20처리와%20IO/try-with-resources.md)
- [불변 객체](../언어%20핵심/불변%20객체.md)

## 참고 자료

- [Java SE 25 Object](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html) — toString·clone·Cloneable, wait/notify의 모니터 소유권과 finalize.
- [Java SE 25 Cleaner](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/Cleaner.html) — 액션의 강한 대상 참조 금지 책임·자동 실행 제약.
- [Java SE 25 Cleaner.Cleanable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/Cleaner.Cleanable.html) — 여러 `clean()` 호출에서도 액션을 최대 한 번 실행하는 계약.
- [OpenJDK 25 PhantomCleanable](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/jdk/internal/ref/PhantomCleanable.java) — `clean()`의 액션 선택과 직접 실행.
- [OpenJDK 25 CleanerImpl](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/jdk/internal/ref/CleanerImpl.java) — 자동 정리 스레드의 액션 예외 처리.
- [OpenJDK 27 PhantomCleanable](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/jdk/internal/ref/PhantomCleanable.java) — Java 27에서도 같은 직접 실행과 중복 방지 구현.
- [JEP 421](https://openjdk.org/jeps/421) — Java 18 finalization for removal.
- [SLF4J Manual](https://www.slf4j.org/manual.html) — 파라미터화 로그.
