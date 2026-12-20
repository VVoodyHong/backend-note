---
category: "Java/언어 심화"
tags: ["java", "object", "tostring", "clone", "concurrency"]
updated: 2026-12-20
---

# Object 클래스와 메서드 오버라이드

## 핵심 정의
`java.lang.Object`는 자바 클래스 계층의 맨 위에서 공통 메서드의 계약을 정한다. 예를 들어 점을 `Object` 타입 변수에 담아도 `Point`가 재정의한 `toString()`으로 좌표를 출력할 수 있다.

## 동작 원리 / 구조
Java 15 이상 JShell에서 좌표 `(2, 3)`인 점을 만든다. `println()`에는 `Object` 타입의 변수를 넘긴다.

```java
final class Point {
    private final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public String toString() {
        return "Point[x=%d, y=%d]".formatted(x, y);
    }
}
Object point = new Point(2, 3);
System.out.println(point);
```

실제로 담긴 `Point`의 `toString()`이 실행된다. 기본 형식 로케일이 `Locale.US`라면 `Point[x=2, y=3]`이 찍힌다. 같은 좌표를 두 번 만들었을 때의 비교는 [[equals와 hashCode#동작 원리 / 구조|Point의 동등성 구현]]에서 확인한다.

기본 `Object.toString()`은 `클래스명@해시코드16진수`를 반환한다. 뒤쪽은 `hashCode()`의 16진수 표현이다. 클래스명과 해시값이 같으면 서로 다른 객체도 같은 문자열로 표시될 수 있다.

`Object.clone()`은 [[#Q. `clone()`으로 만든 객체에서도 생성자 검사가 실행되는가?|필드 값을 하나씩 대입하듯 복사]]한다. 참조형 필드는 복사 직후 원본과 같은 객체를 가리킨다. 이를 얕은 복사(shallow copy)라고 한다.

`Object.clone()`이 동작하려면 수신 객체가 `Cloneable`을 구현해야 한다. 그렇지 않으면 `CloneNotSupportedException`이 발생한다. `super.clone()`을 부르지 않고 생성자로 새 객체를 만드는 방식에는 이 제약이 없다.

아래를 `Box.java`에 저장해 실행한다. 원본 목록에 `"A"`를 넣은 뒤 복사본에만 `"B"`를 추가한다. `clone()`에서 새 목록을 만들어 대입하는 줄이 있으면 원본에는 `"A"`만 남는다.

```java
import java.util.ArrayList;
import java.util.List;

public class Box implements Cloneable {
    private List<String> items = new ArrayList<>();

    @Override
    public Box clone() {
        try {
            Box copy = (Box) super.clone();
            copy.items = new ArrayList<>(this.items);
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }

    public static void main(String[] args) {
        Box original = new Box();
        original.items.add("A");
        Box copy = original.clone();
        copy.items.add("B");
        System.out.println(original.items);
        System.out.println(copy.items);
    }
}
```

`super.clone()` 직후에는 두 `items` 필드가 같은 목록을 가리킨다. `copy.items`에 새 목록을 대입하는 줄을 빼고 다시 실행하면 두 목록이 어떻게 달라질까? 두 목록에 들어 있는 `String` 원소 `"A"`는 불변이다.

| 새 목록 대입 | 원본 출력 | 복사본 출력 |
|---|---|---|
| 그대로 실행 | `[A]` | `[A, B]` |
| 그 줄을 삭제 | `[A, B]` | `[A, B]` |

별도 호출 클래스에서 같은 `Box` 인스턴스를 세 타입의 변수에 담고 `clone()`을 호출했다. JBR 25와 Oracle JDK 27의 컴파일 결과다.

| 선언 | 호출 결과 |
|---|---|
| `Box box` | 공개 메서드 호출 가능 |
| `Object object` | `protected` 접근 오류 |
| `Cloneable marker` | 인터페이스에 메서드 없음 |

컴파일러는 호출 표현식의 타입으로 접근 가능 여부를 검사한다. 실제 타입이 `Box`인 이 예에서 `((Box) object).clone()`은 공개 메서드를 호출한다.

이차원 배열은 어느 층을 바꿨는지에 따라 결과가 달라진다. `int[][] grid = {{1}, {2}};`에서 `var copy = grid.clone();`을 실행하면 바깥 배열만 복사된다.

| 차례로 실행한 대입 | 원본의 두 행 | 복사본의 두 행 |
|---|---|---|
| `copy[0][0] = 7` | `[7]`, `[2]` | `[7]`, `[2]` |
| `copy[1] = new int[]{8}` | `[7]`, `[2]` | `[7]`, `[8]` |

첫 줄은 양쪽이 함께 보는 안쪽 배열의 값을 바꾼다. 다음 줄은 복사본에서만 두 번째 행을 다른 배열로 교체한다.

`getClass()`는 런타임 타입을 돌려준다. 처음 예제의 `point.getClass() == Point.class`는 `true`다. `getClass()`는 `final` 메서드라 재정의할 수 없다.

`wait()`로 조건을 기다리는 쪽과 `notify()`나 `notifyAll()`로 변화를 알리는 쪽은 같은 객체의 모니터를 쓴다. 아래 두 `synchronized` 인스턴스 메서드가 잠그는 객체는 모두 `Gate` 자신이다.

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

기다리는 스레드는 `wait()`에서 `Gate` 모니터를 풀고, 깨어나면 다시 얻어 `open`을 검사한다. 조건이 충족되지 않아도 깨어날 수 있어 `while`로 확인한다. 먼저 `open()`을 호출했다면 나중의 `awaitOpen()`은 `true`를 읽어 바로 반환한다. 대상 모니터를 소유하지 않은 채 `wait()`나 `notifyAll()`을 호출하면 `IllegalMonitorStateException`이 발생한다.

`finalize()`는 더 이상 도달할 수 없는 객체에 대해 JVM이 나중에 호출할 수 있는 정리 메서드다. 호출 시점과 실행 자체가 보장되지 않는다. Java 9에서 사용 중단(deprecated), Java 18에서 제거 예정(for removal)으로 지정됐으며 JDK 25에도 남아 있다.

파일을 연 객체의 참조를 버려도 다음 요청 전에 파일이 닫힐지 알 수 없다. 닫을 시점이 중요하면 `AutoCloseable`과 try-with-resources로 관리한다.

## 실무 관점
- 로그에서 `Point` 두 개를 구분할 때 기본 출력의 해시값만으로는 좌표를 알 수 없다. 앞처럼 `x`와 `y`를 골라 출력한다. `record`나 Lombok의 `@ToString`으로 자동 생성해도 비밀번호나 토큰이 포함되지 않는지 확인한다. [[#Q. 디버그 로그를 꺼도 `toString()`이 호출될 수 있는가?|로그를 꺼도 변환 비용이 든다면]] 인자를 만드는 시점을 본다.
- 생성자에서 불변 조건을 확인하는 클래스는 복사 생성자(copy constructor)나 정적 팩터리 메서드(static factory method)에 복사할 필드를 명시하는 편이 좋다. `Object.clone()`은 생성자를 거치지 않고, 위 `items`처럼 별도로 복사해야 할 필드도 우선 공유한다.
- 원소가 들어오기를 기다리는 큐는 `BlockingQueue`, 여러 작업의 완료 대기는 `CountDownLatch`로 표현할 수 있다. `wait()`나 `Condition.await()`를 직접 쓴다면 [[synchronized와 Lock#조건 대기의 확인 순서|신호를 받고 락을 다시 얻는 순서]]를 확인한다.
- `finalize()`에 리소스 정리 로직을 넣는 것은 안티패턴이다. 호출 시점이 GC 스케줄에 종속되어 예측 불가능하고, `finalize()` 안에서 발생한 예외는 무시된다. 파일 핸들, 커넥션 등은 try-with-resources/close로 명시적으로 해제한다. Cleaner의 자동 실행은 시각을 보장하지 않는 보조 수단이다.

### 중첩된 모니터에서 wait 호출하기

`gate.wait()`를 호출하면 해당 모니터를 재진입한 횟수만큼 모두 풀고 반환 전에 다시 얻는다. **다른 객체의 모니터는 계속 쥔다.** 처음에 `gate`가 닫혀 있을 때 두 스레드가 다음 순서로 실행됐다고 하자.

1. A가 `synchronized (outer)` 안에서 `gate.awaitOpen()`을 호출한다. `wait()`에 들어간 A는 `gate`를 풀지만 `outer`는 그대로 갖고 있다.
2. B도 `synchronized (outer)` 안에서 `gate.open()`을 호출하려 한다. A가 잡은 `outer` 때문에 B는 `open()`에 도달할 수 없다.

두 스레드만으로 진행하려면 A가 `outer` 밖에서 기다리거나 B가 `outer` 없이도 `open()`을 호출할 수 있어야 한다. [[힙덤프와 스레드덤프 분석#Q. `BLOCKED`와 `WAITING` 상태를 구분해서 봐야 하는 이유는?|이때 보이는 두 스레드의 상태]]를 비교한다.

## 심화 Q&A

### Q. `wait()`에서 깨어나면 왜 다시 검사할까?
스레드가 모니터를 다시 얻었을 때는 조건이 이미 달라졌을 수 있다. 큐에 원소 하나가 들어와 깨어나도 다른 소비자가 먼저 가져가면 큐는 다시 비어 있다.

통지 없이 깨어나는 경우(spurious wakeup)도 허용된다. `if`로 한 번만 검사하면 빈 큐에서 꺼내기를 시도할 수 있으므로 `while`로 조건을 다시 확인한다.

### Q. notify()와 notifyAll()을 상황에 따라 선택하는 기준은?
같은 조건을 기다리는 스레드 중 어느 하나만 깨어나면 충분할 때 `notify()`를 쓸 수 있다. 같은 모니터에서 서로 다른 조건을 기다리면 진행할 수 없는 스레드만 깨어나고 나머지가 계속 기다릴 수 있다.

어느 스레드를 깨워도 되는지 확신하기 어렵다면 `notifyAll()`로 모두 깨우고 각자 조건을 다시 검사하게 한다.

### Q. `clone()`으로 만든 객체에서도 생성자 검사가 실행되는가?
`Object.clone()`으로 복사하면 생성자에 둔 검증, 외부 등록, 고유 식별자 발급이 다시 실행되지 않는다. 필드 값이 그대로 복사되므로 원본의 식별자와 위 `Box`의 `items` 같은 가변 목록 참조도 복사본에 남는다.

새 식별자나 독립적인 목록이 필요하다면 복사 생성자나 정적 팩터리에서 해당 값을 새로 만든다.

### Q. `Cleaner`는 `finalize()`와 달리 어떤 상태를 분리하는가?
`Cleaner`는 정리에 필요한 상태를 대상 객체와 분리한다. 정리 액션이 대상을 강하게 참조하면 대상이 phantom reachable로 넘어가지 않아 자동 정리가 실행되지 않는다. 자동 정리는 명시적 `close()`를 보완한다.

`finalize()`는 대상 자체에서 실행돼 객체를 다시 도달 가능하게 만들 수 있다(resurrection). 호출 시점은 GC에 달려 있고 내부 예외는 무시된다.

OpenJDK 25·27의 자동 정리 스레드는 정리 중 발생한 예외를 무시하고 다음 정리를 계속한다. `Cleanable.clean()`을 직접 호출해 정리 작업을 실행한 스레드는 그 예외를 받는다.

이미 정리를 시작했다면 다른 `clean()` 호출은 정리가 끝나기 전에 돌아올 수 있다. 모든 `close()` 호출이 완료까지 기다려야 한다면 별도로 동기화한다.

### Q. `equals()`에서 `getClass()`를 비교하면 어디까지 같은가?
두 객체의 `getClass()`가 같아야 한다면 같은 런타임 클래스 안에서만 동등할 수 있다. 하위 타입까지 받아들일 때는 [[equals와 hashCode#Q. `instanceof`와 `getClass()` 중 어느 쪽으로 비교할까?|두 방향으로 비교해도 결과가 같은지]] 확인한다.

### Q. 디버그 로그를 꺼도 `toString()`이 호출될 수 있는가?
`log.debug("data: " + heavyObject.toString())`은 로그 수준을 확인하기 전에 인자를 계산한다. `toString()` 안에 컬렉션 순회나 지연 로딩(lazy loading) 프록시 초기화가 있다면 그 비용도 이미 들었다.

SLF4J에서는 `log.debug("data: {}", heavyObject)`로 객체를 전달해 문자열 변환을 미룰 수 있다. 인자에 `heavyObject.toString()`을 직접 넣으면 다시 먼저 실행된다.

## 관련 개념
- [equals와 hashCode](../언어%20핵심/equals와%20hashCode.md)
- [synchronized와 Lock](../동시성과%20멀티스레딩/synchronized와%20Lock.md)
- [try-with-resources](../예외%20처리와%20IO/try-with-resources.md)
- [불변 객체](../언어%20핵심/불변%20객체.md)

## 참고 자료

### 객체 출력과 복사

- [Java SE 25 Object](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html) — toString·clone·Cloneable, wait/notify의 모니터 소유권과 finalize.
- [Java SE 25 PrintStream.println(Object)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/PrintStream.html#println(java.lang.Object)) · [Java SE 25 String.valueOf(Object)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#valueOf(java.lang.Object)) — 객체를 출력할 때 `toString()`으로 이어지는 경로.
- [Java SE 25 String.formatted](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#formatted(java.lang.Object...)) — Java 15부터 지원하는 형식 문자열과 인수 적용.
- [SLF4J Manual](https://www.slf4j.org/manual.html) · [SLF4J FAQ](https://www.slf4j.org/faq.html#logging_performance) — 로그가 활성화된 뒤 인자의 `toString()`을 호출하는 조건.
- [Java SE 25 Cloneable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Cloneable.html) — 마커 인터페이스의 역할, `clone()` 선언과 접근 수준의 구분.
- [JLS 25 §10.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html#jls-10.7) — 다차원 배열의 `clone()`에서 안쪽 배열을 공유하는 범위.

### 자원 정리와 예외 처리

- [JEP 421](https://openjdk.org/jeps/421) — Java 18 finalization for removal.
- [Java SE 25 Cleaner](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/Cleaner.html) — 액션의 강한 대상 참조 금지 책임·자동 실행 제약.
- [Java SE 25 Cleaner.Cleanable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/Cleaner.Cleanable.html) — 여러 `clean()` 호출에서도 액션을 최대 한 번 실행하는 계약.
- [OpenJDK 25 PhantomCleanable](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/jdk/internal/ref/PhantomCleanable.java) — `clean()`의 액션 선택과 직접 실행.
- [OpenJDK 27 PhantomCleanable](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/jdk/internal/ref/PhantomCleanable.java) — Java 27에서도 같은 직접 실행과 중복 방지 구현.
- [OpenJDK 25 CleanerImpl](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/jdk/internal/ref/CleanerImpl.java) — 자동 정리 스레드의 액션 예외 처리.
