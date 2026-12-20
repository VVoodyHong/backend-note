---
category: "Java/언어 심화"
tags: ["java", "sealed", "patternmatching", "jep", "타입시스템"]
aliases: ["패턴 매칭"]
updated: 2026-12-20
---

# Sealed Interface와 Pattern Matching

## 핵심 정의
`sealed`는 클래스나 인터페이스의 **직접 하위 타입**을 제한하는 제어자(modifier)다. 예를 들어 `Shape`를 직접 구현할 수 있는 타입을 세 가지로 정하면, 컴파일러는 `switch`가 세 가지를 모두 처리하는지 검사할 수 있다. 이를 완전성 검사(exhaustiveness check)라고 한다.

패턴 매칭(pattern matching)은 타입이 맞는지 확인하고, 맞으면 그 값을 새 변수에 연결(바인딩)한다. `sealed` 타입은 Java 17(JEP 409), `instanceof` 패턴은 Java 16(JEP 394), `switch` 패턴은 Java 21(JEP 441)에서 정식화됐다.

## 동작 원리 / 구조
`Shape`를 직접 구현하는 세 클래스가 각각 상속을 막거나, 열어 두거나, 한 번 더 제한한다. 아래 타입들은 같은 패키지의 한 파일에 둘 수 있도록 클래스와 인터페이스 선언에서 접근 제어자를 생략했다. Java 21 이상 JShell에서 실행한다면 타입들을 먼저 선언하고 [[#어떤 도형에 어떤 분기가 실행될까?|넓이를 구하는 area 예제]]로 이어 간다.

```text
Shape (sealed)
├─ Circle (final)
├─ Rectangle (non-sealed)
└─ Triangle (sealed)
   └─ IsoscelesTriangle (final)
```

```java
sealed interface Shape permits Circle, Rectangle, Triangle {}

final class Circle implements Shape {
    public final double radius;
    public Circle(double radius) { this.radius = radius; }
}
non-sealed class Rectangle implements Shape {
    private final double width, height;
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    public double width() { return width; }
    public double height() { return height; }
}
sealed class Triangle implements Shape permits IsoscelesTriangle {
    private final double base, height;
    public Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }
    public double base() { return base; }
    public double height() { return height; }
}

final class IsoscelesTriangle extends Triangle {
    IsoscelesTriangle(double base, double height) { super(base, height); }
}
```

`IsoscelesTriangle`을 허용하는 쪽은 `Triangle`이다. `Shape`의 `permits`에는 그 바로 아래의 `Circle`, `Rectangle`, `Triangle`만 적는다. `Rectangle`은 `non-sealed`라서 [[#Q. `non-sealed`는 어디까지 상속을 열까?|허용 목록 없이 상속할 수 있지만]] 이 예의 클래스는 같은 패키지에서만 접근할 수 있다.

직접 하위 클래스는 `final`, `sealed`, `non-sealed` 중 하나를 택한다. record의 암묵적 `final`과 enum의 암묵적 `final` 또는 `sealed`도 인정된다. 하위 인터페이스에는 `sealed` 또는 `non-sealed`만 쓸 수 있다.

`permits`를 생략하면 같은 컴파일 단위에 선언된 직접 하위 타입만 추론한다. 명시할 때도 이름 있는 모듈(named module)에서는 같은 모듈, 이름 없는 모듈(unnamed module)에서는 같은 패키지 안의 타입만 허용한다.

### 어떤 도형에 어떤 분기가 실행될까?

같은 JShell에서 반지름이 2인 원을 `Shape` 변수에 넣는다. `instanceof` 패턴이 `Circle`과 일치하면 별도 캐스팅 없이 `c`로 반지름을 읽어 `2.0`을 출력한다.

```java
Shape shape = new Circle(2);
if (shape instanceof Circle c) {
    System.out.println(c.radius);
}
```

패턴 변수 `c`는 일치가 보장되는 위치에서만 쓸 수 있다(flow scoping). 메서드 안에서 `if (!(shape instanceof Circle c)) return;`을 쓰면 원이 아닐 때는 바로 돌아간다. 따라서 다음 줄에서는 `c`로 반지름을 읽어도 된다.

이제 `switch`에서 도형 타입과 조건(`when` 가드)을 함께 검사한다. 같은 JShell에서 아래 `area()`를 선언한다. `area(new Circle(2))`를 입력하면 `12.566370614359172`가 표시된다.

```java
double area(Shape shape) {
    return switch (shape) {
        case Circle c when c.radius <= 0 -> 0.0;
        case Circle c -> Math.PI * c.radius * c.radius;
        case Rectangle r -> r.width() * r.height();
        case Triangle t -> 0.5 * t.base() * t.height();
    };
}
```

원은 [[#Q. switch의 pattern case 순서가 왜 중요한가?|두 Circle 분기 중 먼저 맞는 쪽]]에서 처리한다. `new IsoscelesTriangle(4, 3)`도 `Triangle` 계층에 속한다. 직사각형과 이등변삼각형에 같은 값 `4`, `3`을 전달해 분기와 계산을 비교해 보자.

| 입력 도형 | 선택되는 분기 | 결과 |
|---|---|---:|
| `new Circle(0)` | 첫 `Circle`의 가드가 참 | 0.0 |
| `new Circle(2)` | 가드가 거짓이어서 다음 `Circle`이 처리 | 4π |
| `new Rectangle(4, 3)` | `Rectangle`이 너비와 높이를 곱함 | 12.0 |
| 이등변삼각형(밑변 4, 높이 3) | 상위 타입 `Triangle`이 처리 | 6.0 |

`null`은 위 타입 패턴 어느 것과도 매칭되지 않는다. `area(null)`은 `case null`이 없어 `NullPointerException`을 던진다. [[Switch Expression#Q. `case null` 전에는 어떻게 처리했을까?|default를 추가해도 같은 예외가 난다]].

#### 타입을 추가하고 기존 코드를 그대로 실행하면

`Rectangle` 아래에 새 타입을 추가할 때와 `Shape` 바로 아래에 추가할 때는 `area()`를 다시 컴파일한 결과가 다르다. `default`가 없으므로 기존 분기들로 새 타입까지 처리할 수 있어야 한다.

| 계층에 추가한 타입 | `area()`를 다시 컴파일한 결과 |
|---|---|
| `Rectangle`의 하위 `Square` | 기존 `case Rectangle`이 처리한다. |
| `Shape`의 직접 하위 `Oval` | 해당 `case`가 없어 컴파일 오류다. |

JBR 25와 Oracle JDK 27에서 `area()`를 `--release 21`로 컴파일해 두고, `Oval`을 허용한 새 `Shape`와 실행했다. 기존 클래스는 연결됐고 `area(new Rectangle(4, 3))`는 `12.0`을 반환했다. 같은 값의 `area(new Oval(4, 3))`는 실행할 분기가 없어 `MatchException`을 던졌다. 새 모델로 같은 `area()` 소스를 재컴파일하면 표의 마지막 행처럼 실패했다.

### Java 27의 기본형 패턴은 별도 프리뷰
위에서 쓴 `sealed`와 참조형 `switch` 패턴은 정식 언어 기능이다. `long` 값에 `instanceof int i`를 적용하는 기본형 패턴과 확장된 기본형 `switch`는 Java 27에서 다섯 번째 프리뷰(JEP 532)다. 컴파일은 `javac --release 27 --enable-preview`, 실행은 `java --enable-preview`가 필요하다.

기본형 패턴은 **원래 값을 정확히 표현할 수 있는지** 검사한다. 단순히 변환했다 되돌려 비교하는 방식과 다른 결과가 나올 수 있다.

- `long n = Long.MAX_VALUE`에서 `(long) (double) n == n`은 다시 `long`으로 좁힐 때 상한에 도달해 `true`다. `n instanceof double d`는 정밀도를 잃으므로 `false`다.
- `-0.0`은 정수로 바꾸면 부호를 잃어 정수 패턴과 일치하지 않는다.

정적 타입에 따라 검사할 변환이 달라진다. `Object value = 4L`의 `value instanceof int i`는 `false`다. 이 표현식은 `Integer` 여부를 먼저 검사하고 언박싱하며, `Long`의 수치까지 꺼내 `int`로 변환하지 않는다. 이 경계는 Java 25의 세 번째 프리뷰와 Java 27의 다섯 번째 프리뷰에 적용된다.

## 실무 관점
- [[#Q. `enum`과 `sealed`를 고르는 기준은?|결제 수단마다 다른 데이터를 보관한다면]] `sealed`를 검토한다. 새 수단을 추가할 때 빠진 처리를 찾으려면 `switch`에 필요한 타입을 직접 열거한다. [[#Q. 하위 타입을 추가해도 기존 `switch`가 컴파일되는 이유는?|넓은 상위 타입의 분기나 default가 새 타입까지 받으면]] 다시 컴파일해도 누락이 드러나지 않는다.
- 라이브러리 밖에서 새 구현을 추가할 수 있도록 열어 둘 때는 외부에서 접근할 수 있는 `non-sealed` 하위 타입을 둔다. 모듈을 쓴다면 해당 패키지를 내보냈는지도 확인한다.

## 심화 Q&A

### Q. `enum`과 `sealed`를 고르는 기준은?
정해진 상태 중 하나를 고르면 `enum`으로 충분하다. 반지름이 다른 원을 여러 개 만들고, 사각형에는 너비와 높이를 두려면 `sealed` 인터페이스 아래에 도형별 타입을 둔다. 각 타입을 `record`로 만들면 필드 구성이 달라도 `switch`로 모든 도형을 처리했는지 검사할 수 있다.

### Q. `non-sealed`는 어디까지 상속을 열까?
`Shape`의 직접 구현 목록은 고정되지만 `Rectangle`을 상속할 타입은 따로 열거하지 않는다. 위 `Rectangle`은 같은 패키지에서만 접근할 수 있다.

아직 모르는 하위 타입도 `case Rectangle r`이 모두 받아 주므로 `default` 없이 완전하다. 그 아래에서 새 타입을 별도로 처리해야 하는지는 컴파일러가 검사해 주지 않는다.

[[JVM 구조와 클래스 로더#모듈 선언과 클래스패스에서 서비스 찾기|Greeting 서비스 예]]에서 `Greeting`을 `sealed`로 바꾸자. 다른 이름 있는 모듈에 속한 `KoreanGreeting`이 `Greeting`을 직접 구현하면 JBR 25와 Oracle JDK 27에서 컴파일에 실패했다. 다음 두 방법으로는 서비스 조회에 성공했다.

- **하위 인터페이스를 공개한다.** API 모듈에 `Greeting`이 허용한 공개 `non-sealed` 하위 인터페이스 `ExtensibleGreeting`을 두고 그 패키지를 내보낸다. `KoreanGreeting`은 이 인터페이스를 구현한다.
- **허용한 구현을 반환한다.** 직접 하위 타입을 더 열어 두지 않으려면 이름 있는 공급자 모듈의 클래스를 등록한다. 이 클래스의 공개 정적 `provider()`가 API 모듈에서 이미 허용한 구현을 반환한다.

### Q. switch의 pattern case 순서가 왜 중요한가?
패턴과 가드를 모두 만족하는 첫 `case`가 실행된다. 앞의 `case Circle c`에 가드가 없다면 그 뒤의 조건부 `Circle` 분기는 실행될 수 없어 지배(dominance) 오류가 난다. 가드가 없는 상위 타입도 뒤의 하위 타입 패턴을 지배한다.

`when true`는 가드가 없는 경우처럼 다룬다. 일반 조건의 포함 관계까지 검사하지는 않아 `i > 0` 다음에 `i > 5`를 둬도 컴파일될 수 있다. [[Switch Expression#Q. 여러 패턴과 일치할 때 어떤 `case`가 실행되는가?|가드를 바꿨을 때 달라지는 컴파일 결과]]를 비교해 보자.

### Q. Record Pattern과 결합하면 어떤 것이 더 가능해지는가?
레코드 패턴으로 타입을 확인하면서 각 값을 변수에 담고 가드에 쓸 수 있다. `record Rect(double w, double h) {}`라면 `case Rect(var w, var h) when w == h ->`로 정사각형을 고른다. 앞의 `Rectangle`은 일반 클래스여서 이렇게 분해할 수 없다.

중첩 record는 `case Outer(Inner(var value))`로 한 번에 분해할 수 있다. Java 21 이상 JShell에서 아래 코드를 실행하면 `switch`는 분기 하나로 컴파일된다. 두 호출은 `null`이 들어 있는 위치만 다르다.

```java
record Inner(String value) {}
record Outer(Inner inner) {}

String read(Outer outer) {
    return switch (outer) {
        case Outer(Inner(var value)) -> "value=" + value;
    };
}

System.out.println(read(new Outer(new Inner(null)))); // value=null
System.out.println(read(new Outer(null))); // MatchException
```

같은 `null`도 어느 층에 있는지에 따라 검사할 패턴이 달라진다. 위 두 줄은 JShell에서 각각 실행하고, 마지막 입력도 추가로 호출해 본다.

| `null`인 위치 | `read()` 결과 |
|---|---|
| `Inner`의 `value` | 분해 성공, `"value=null"` |
| `Outer`의 `inner` | 분해할 `Inner`가 없어 `MatchException` |
| 인수 `outer` 자체 | `read(null)`에서 `NullPointerException` |

둘째 입력도 받으려면 기존 분기 뒤에 `case Outer(var inner) -> "Inner 없음";`을 둔다. 셋째 입력에는 `case null`이 필요하다. [[Record]]

### Q. `instanceof`의 패턴 변수 `s`를 왜 `||` 뒤에서 못 쓰는가?
`obj instanceof String s`가 거짓일 때만 `||` 오른쪽을 평가한다. 이때는 문자열 패턴이 맞지 않았으므로 오른쪽에서 `s`를 쓸 수 없다.

JShell에서 아래 메서드를 선언하고 `"abc"`를 넘기면 두 번째 분기만 `3`을 출력한다.

```java
void inspect(Object obj) {
    if (obj instanceof String s || obj instanceof Integer) {
        // System.out.println(s.length());
    }
    if (obj instanceof String s && !s.isEmpty()) {
        System.out.println(s.length());
    }
}
inspect("abc");
```

주석을 풀면 첫 블록에서도 `s`를 찾을 수 없다는 컴파일 오류가 난다. `inspect(7)`도 `Integer` 조건으로 첫 블록에 진입할 수 있고 그 경로에는 `String s`가 없다. 두 번째 조건은 문자열 패턴이 맞아야만 `!s.isEmpty()`와 본문까지 진행하므로 두 곳에서 `s`를 쓸 수 있다.

### Q. 하위 타입을 추가해도 기존 `switch`가 컴파일되는 이유는?
새 타입이 기존 분기에 포함되면 완전성 검사를 통과한다. `Square`는 `case Rectangle r`이 이미 처리한다. 새 직접 하위 타입 `Oval`도 통과한다면 `default`나 `case Shape s`가 있는지 살핀다. 새 타입을 실제로 넣어 그 분기의 결과가 의도와 맞는지 확인한다.

## 관련 개념
- [Record](../언어%20핵심/Record.md)
- [Switch Expression](Switch%20Expression.md)
- [Enum 활용법](Enum%20활용법.md)

## 참고 자료

### 상속 범위와 바이너리 호환성

- [JEP 409](https://openjdk.org/jeps/409) — Java 17 sealed 정식화.
- [JLS 25 §8.1.6](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.6) — sealed 클래스 허용 타입과 위치.
- [JLS 25 §9.1.4](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.1.4) — sealed 인터페이스 permits 추론.
- [JLS 25 §6.6.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1) — package-private 타입과 모듈의 공개 타입 접근 범위.
- [JLS 25 §13.5.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html#jls-13.5.2) — sealed 인터페이스에 직접 하위 타입을 추가했을 때 기존 바이너리 연결과 switch 실행의 차이.
- [Java SE 25 ServiceLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html) — 명명 모듈의 공급자 선언과 `provider()`의 반환 타입 조건.

### 타입 패턴과 분기 선택

- [JEP 394](https://openjdk.org/jeps/394) — Java 16 instanceof 패턴과 흐름 스코프.
- [JEP 441](https://openjdk.org/jeps/441) — Java 21 패턴 switch·분리 컴파일 MatchException.
- [JEP 440](https://openjdk.org/jeps/440) — Java 21 record 패턴.
- [JLS 25 §14.11](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11) — switch 완전성·null과 §14.11.1의 무가드·상수 true 가드 지배 관계.
- [JLS 25 §14.30.1–2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.30)와 [§15.28.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.2) — 중첩 패턴의 `null` 매칭과 실제로 적용할 분기가 없는 switch 식.

### 기본형 패턴의 프리뷰 범위

- [Java 27 Language Changes](https://docs.oracle.com/en/java/javase/27/language/primitive-types-patterns-instanceof-switch.html) — Java 27 기본형 패턴·switch의 프리뷰 상태.
- [Java SE 25 기본형 패턴 프리뷰 명세](https://docs.oracle.com/en/java/javase/25/docs/specs/primitive-types-in-patterns-instanceof-switch-jls.html) — 세 번째 프리뷰의 테스트 변환과 정밀도 기준.
- [Java SE 27 기본형 패턴 프리뷰 명세](https://docs.oracle.com/en/java/javase/27/docs/specs/primitive-types-in-patterns-instanceof-switch-jls.html) — §5.7의 테스트 변환, 부동소수점 특수값과 참조형에서 기본형 검사.
