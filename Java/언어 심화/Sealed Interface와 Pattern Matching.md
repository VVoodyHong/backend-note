---
category: "Java/언어 심화"
tags: ["java", "sealed", "patternmatching", "jep", "타입시스템"]
updated: 2026-12-01
---

# Sealed Interface와 Pattern Matching

## 핵심 정의
`sealed`는 어떤 타입이 클래스나 인터페이스를 확장할지 제한하는 제어자(modifier)다. 예를 들어 가능한 하위 타입이 정해진 계층을 `switch`에서 처리하면, 컴파일러가 빠뜨린 경우를 확인하는 완전성 검사(exhaustiveness check)를 활용할 수 있다.

패턴 매칭(pattern matching)은 타입을 확인하면서 사용할 변수를 바인딩한다. `sealed` 타입은 Java 17(JEP 409), `instanceof` 패턴은 Java 16(JEP 394), `switch` 패턴은 Java 21(JEP 441)에서 정식화됐다.

## 동작 원리 / 구조
허용된 직접 하위 클래스는 `final`, `sealed`(재귀적으로 제한), `non-sealed`(제한 해제) 중 하나여야 한다. record의 암묵적 final과 enum의 암묵적 final/sealed도 인정된다. 하위 인터페이스는 sealed 또는 non-sealed이며 final일 수 없다. 예제 타입은 같은 패키지의 한 파일에 둘 수 있도록 package-private으로 선언했다.

```java
sealed interface Shape permits Circle, Rectangle, Triangle {}

final class Circle implements Shape {
    public final double radius;
    public Circle(double radius) { this.radius = radius; }
}
non-sealed class Rectangle implements Shape { // 접근 가능한 곳에서 확장
    private final double width, height;
    public Rectangle(double width, double height) { this.width = width; this.height = height; }
    public double width() { return width; }
    public double height() { return height; }
}
sealed class Triangle implements Shape permits IsoscelesTriangle { // 계층을 한 단계 더 제한
    private final double base, height;
    public Triangle(double base, double height) { this.base = base; this.height = height; }
    public double base() { return base; }
    public double height() { return height; }
}

final class IsoscelesTriangle extends Triangle {
    IsoscelesTriangle(double base, double height) { super(base, height); }
}
```

`permits`를 생략하면 같은 컴파일 단위에 선언된 직접 하위 타입만 추론한다. 명시한 허용 하위 타입의 위치는 named module에서는 같은 모듈, unnamed module에서는 같은 패키지로 제한된다. `non-sealed`는 하위 타입 목록 제한을 해제한다. 위 `Rectangle`은 package-private이므로 같은 패키지에서만 그 타입을 직접 상속할 수 있다.

instanceof pattern matching은 타입 검사에 성공하면 캐스팅 없이 바로 지역 변수를 바인딩한다.

```java
if (shape instanceof Circle c) {
    System.out.println(c.radius);
}
```

이 바인딩 변수는 흐름에 따라 스코프가 좁아지는 flow scoping을 따른다. 예를 들어 `if (!(shape instanceof Circle c)) return;` 뒤에서는 앞선 반환을 통과했다는 사실로 매칭 성공이 보장되어 `c`를 사용할 수 있다.

패턴을 쓰는 `switch`는 타입 분기, 레코드 패턴, 조건부 가드(`when`)를 한 문장으로 표현한다. 이 예제를 Java 21 이상 JShell에서 실행하려면 위 타입 선언을 순서대로 넣은 뒤 `area()`를 선언한다.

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

`new IsoscelesTriangle(4, 3)`도 `Triangle` 계층에 속한다. 세 도형의 결과를 비교해 보자.

| 입력 도형 | 선택되는 분기 | 결과 |
|---|---|---:|
| `new Circle(0)` | 첫 `Circle`의 가드가 참 | 0.0 |
| `new Circle(2)` | 가드가 거짓이어서 다음 `Circle`이 처리 | 4π |
| 이등변삼각형(밑변 4, 높이 3) | 상위 타입 `Triangle`이 처리 | 6.0 |

`null`은 위 타입 패턴 어느 것과도 매칭되지 않는다. 이 switch에는 `case null`이 없어 호출하면 `NullPointerException`이 발생한다. [[Switch Expression]]

`Shape`가 `sealed`이고 모든 허용 하위 타입이 분기에 포함되면 `default` 없이도 컴파일이 통과한다. 허용 하위 타입을 추가하고 이 코드를 재컴파일하면 누락을 컴파일 오류로 찾을 수 있다. 기존 클라이언트 바이트코드를 재컴파일하지 않은 채 새 타입을 전달하면 Java 21+에서는 `MatchException`이 발생할 수 있다.

기존 `area(Shape)`는 `Circle`, `Rectangle`, `Triangle`을 처리한다.

| 계층에 추가한 타입 | `area()`를 다시 컴파일한 결과 |
|---|---|
| `Rectangle`의 하위 `Square` | 기존 `case Rectangle`이 처리한다. |
| `Shape`의 직접 하위 `Oval` | 해당 `case`가 없어 컴파일 오류다. |

### Java 27의 기본형 패턴은 별도 프리뷰
이 노트의 sealed 타입과 참조형 패턴 switch는 정식 언어 기능이다. `long` 값에 `instanceof int i`를 적용하는 기본형 패턴과 확장된 기본형 switch는 Java 27에서 JEP 532의 다섯 번째 프리뷰이며 `javac --release 27 --enable-preview`와 실행 시 `java --enable-preview`가 필요하다. 기본형 패턴은 변환할 타입이 원래 값을 정확히 표현할 수 있는지 검사한다. 예를 들어 `long n = Long.MAX_VALUE`에서 `(long) (double) n == n`은 다시 `long`으로 좁힐 때 상한에 도달해 `true`를 반환하지만, `n instanceof double d`는 정밀도 손실 때문에 `false`다. 부동소수점의 `-0.0`도 정수로 변환하면 부호를 잃어 정수 패턴과 일치하지 않는다.

정적 타입에 따라 검사할 변환이 달라진다. `Object value = 4L`의 `value instanceof int i`는 `false`다. 이 표현식은 `Integer` 여부를 먼저 검사하고 언박싱하며, `Long`의 수치까지 꺼내 `int`로 변환하지 않는다. 이 경계는 Java 25의 세 번째 프리뷰와 Java 27의 다섯 번째 프리뷰에 적용된다.

## 실무 관점
- 상태 머신(state machine), 도메인 이벤트 계층, 결제 수단·주문 상태처럼 "가능한 경우의 수가 유한하고 고정된" 도메인 모델링에 적합하다. `instanceof` 연쇄나 방문자 패턴(visitor pattern)보다 코드가 짧고 안전하다.
- 새 하위 타입 추가 후 재컴파일 시 그 타입을 다루는 상위 타입 case나 default가 없는 switch에서 누락이 드러나므로, 리팩터링 시 "빠뜨린 곳"을 컴파일러가 찾아준다. 이는 트레이드오프이기도 하다. 자주 확장되는 타입 계층에 `sealed`를 쓰면 하위 타입 추가마다 여러 파일을 함께 고쳐야 해서 변경 비용이 커진다.
- 라이브러리에서 하위 타입 목록을 통제하려면 `sealed`를 사용한다. 라이브러리 외부의 확장 지점에는 접근 가능한 `non-sealed` 하위 타입을 지정한다. 모듈을 쓰는 경우 해당 패키지의 내보내기(export) 여부도 확인한다.
- 하위 타입 누락 없이 `default -> throw new IllegalStateException()`을 습관적으로 넣으면 sealed가 주는 컴파일 타임 안전성이 무력화된다. 완전성 검사를 활용하려면 `default`를 넣지 않는 것이 원칙이다.

## 심화 Q&A

### Q. sealed 대신 enum을 써도 되는 경우와 sealed가 필요한 경우의 차이는?
각 분기가 상태만 다르고 데이터 구조가 동일하면 `enum`으로 충분하다. 하지만 분기마다 보유하는 필드나 로직이 다르면(예: `Circle`은 반지름, `Rectangle`은 너비/높이) `enum` 상수는 이를 표현하기 어렵다. `sealed` 인터페이스 + `record` 조합은 분기별로 서로 다른 데이터 구조를 가지면서도 완전성 검사를 유지할 수 있다.

### Q. non-sealed 하위 타입을 하나라도 허용하면 sealed의 이점이 어떻게 줄어드는가?
`non-sealed` 타입은 제3자가 자유롭게 상속할 수 있으므로, 그 타입을 다시 상속한 미지의 하위 클래스가 `switch`에 나타날 수 있다. `case Rectangle r` 하나로 그 모든 하위 인스턴스를 처리하므로 위 예제는 여전히 default 없이 완전하다. 다만 Rectangle의 하위 클래스들을 유한하게 열거하고 누락을 검사하는 닫힌 계층의 이점은 그 아래에서 사라진다.

### Q. switch의 pattern case 순서가 왜 중요한가?
패턴과 가드를 모두 만족하는 첫 case를 선택한다. 예제의 무가드 `case Circle c`가 앞에 오면 같은 타입의 후속 가드 분기를 지배(dominance)하므로 컴파일 오류다. 무가드 상위 타입도 후속 하위 타입 패턴을 지배한다. 반면 상위 타입에 비상수 가드가 있으면 가드를 통과하지 않은 하위 타입을 뒤에서 처리할 수 있으므로, 항상 하위 타입이 먼저여야 하는 것은 아니다.

`when true`는 무가드처럼 취급하지만 일반 가드 식의 논리적 포함 관계는 컴파일러가 증명하지 않는다. 예를 들어 `i > 0` 다음의 `i > 5` 분기는 컴파일되더라도 앞선 분기에 가려 실행되지 않을 수 있다. 컴파일 성공과 업무 분기의 도달 가능성을 별도로 검토한다.

### Q. Record Pattern과 결합하면 어떤 것이 더 가능해지는가?
위 예제의 `Rectangle`은 일반 클래스이므로 분해할 수 없다. 별도 모델 `record Rect(double w, double h) {}`라면 `case Rect(var w, var h) when w == h ->`처럼 타입 매칭과 컴포넌트 분해, 조건부 가드를 한 줄로 표현할 수 있다. 중첩된 record까지 한 번에 분해하는 것도 가능해 `outer.inner().value()` 같은 체이닝 호출 없이 `case Outer(Inner(var value)) ->`로 바로 값을 꺼낼 수 있다. 자세한 문법은 [[Record]] 참고.

### Q. instanceof pattern matching의 flow scoping이 실패하는 대표적인 예는?
```java
if (obj instanceof String s || obj instanceof Integer) {
    // s를 여기서 사용할 수 없다: || 우변에서 s가 바인딩되지 않을 수 있음
}
```
`||`의 양쪽 피연산자가 서로 다른 바인딩 변수를 갖거나 한쪽만 바인딩하면, 컴파일러는 해당 변수가 항상 확정적으로 할당됐다고 보장할 수 없어 컴파일 에러를 낸다. `&&`는 좌변이 참이어야 우변이 평가되므로 이런 문제가 없다.

### Q. sealed 계층에 하위 타입을 추가했는데 기존 switch가 컴파일 에러 없이 통과한다면 무엇을 의심해야 하는가?
우선 추가한 타입이 어느 분기에 들어가는지 확인한다. 위 `Square`처럼 기존 `Rectangle`의 하위 타입이면 `case Rectangle r`이 이미 처리한다. 새 직접 하위 타입 `Oval`에도 재컴파일 오류가 없다면 `default`나 `case Shape s`가 그 값을 받아 주는지 살핀다. 기존 분기가 의도한 처리인지 판단하려면 새 타입을 입력해 결과를 검사한다.

## 관련 개념
- [Record](../언어%20핵심/Record.md)
- [Switch Expression](Switch%20Expression.md)
- [Enum 활용법](Enum%20활용법.md)

## 참고 자료

- [JLS 25 §6.6.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html#jls-6.6.1) — package-private 타입과 모듈의 공개 타입 접근 범위.
- [JLS 25 §8.1.6](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.6) — sealed 클래스 허용 타입과 위치.
- [JLS 25 §9.1.4](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.1.4) — sealed 인터페이스 permits 추론.
- [JLS 25 §14.11](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11) — switch 완전성·null과 §14.11.1의 무가드·상수 true 가드 지배 관계.
- [JEP 409](https://openjdk.org/jeps/409) — Java 17 sealed 정식화.
- [JEP 394](https://openjdk.org/jeps/394) — Java 16 instanceof 패턴과 흐름 스코프.
- [JEP 441](https://openjdk.org/jeps/441) — Java 21 패턴 switch·분리 컴파일 MatchException.
- [JEP 440](https://openjdk.org/jeps/440) — Java 21 record 패턴.
- [Java 27 Language Changes](https://docs.oracle.com/en/java/javase/27/language/primitive-types-patterns-instanceof-switch.html) — Java 27 기본형 패턴·switch의 프리뷰 상태.
- [Java SE 25 기본형 패턴 프리뷰 명세](https://docs.oracle.com/en/java/javase/25/docs/specs/primitive-types-in-patterns-instanceof-switch-jls.html) — 세 번째 프리뷰의 테스트 변환과 정밀도 기준.
- [Java SE 27 기본형 패턴 프리뷰 명세](https://docs.oracle.com/en/java/javase/27/docs/specs/primitive-types-in-patterns-instanceof-switch-jls.html) — §5.7의 테스트 변환, 부동소수점 특수값과 참조형에서 기본형 검사.
