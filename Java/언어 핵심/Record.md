---
category: "Java/언어 핵심"
tags: ["java", "record", "불변객체", "값타입", "jep"]
updated: 2026-12-20
---

# Record

## 핵심 정의
데이터를 묶어서 전달할 때는 `record`에 컴포넌트(component) 이름과 타입을 선언할 수 있다. 컴파일러는 이 목록으로 정규 생성자, 컴포넌트 접근자(accessor), `equals()`, `hashCode()`, `toString()`의 기본 구현을 제공한다.

컴포넌트를 담는 필드는 재할당할 수 없다. 다만 [[#Q. 자동 equals는 컴포넌트 접근자의 반환값을 비교하는가?|배열을 담은 레코드]]처럼 참조하는 객체의 상태까지 고정되지는 않는다. 이런 성질을 얕은 불변성이라고 한다. `record`는 Java 16에서 정식화됐고(JEP 395) 데이터 전달 객체(Data Transfer Object, DTO)나 값 객체(value object)에 자주 쓴다.

## 동작 원리 / 구조

Java 16 이상 JShell에서 `Point`를 선언해 접근자와 값 동등성을 확인한다.

```java
public record Point(int x, int y) { }
var point = new Point(2, 3);
System.out.println(point.x()); // 2
System.out.println(point.equals(new Point(2, 3))); // true
```

아래는 같은 필드·생성자·접근자를 일반 클래스로 표현한 비교 예다. `Point`를 다시 정의하므로 앞의 record를 계속 쓰려면 이 블록은 별도 세션에서 실행한다. 값 동등성·해시·문자열 표현이 필요하면 일반 클래스에는 `equals()`, `hashCode()`, `toString()`도 직접 구현해야 한다. 위 record 선언은 이 세 메서드를 컴포넌트 기준으로 제공한다.

```java
public final class Point {
    private final int x;
    private final int y;
    public Point(int x, int y) { this.x = x; this.y = y; }
    public int x() { return x; }
    public int y() { return y; }
}
```

`double` 컴포넌트의 기본 동등성은 `Double.compare()` 결과가 `0`인지와 같은 기준을 쓴다. `record Reading(double value) {}`의 두 인스턴스에서 `value()`를 `==`로 비교한 결과와 record의 기본 `equals()`를 나란히 보면 다음과 같다.

| 두 `value` | `double`의 `==` | record의 `equals()` |
|---|---|---|
| `+0.0`, `-0.0` | `true` | `false` |
| `NaN`, `NaN` | `false` | `true` |

`record`는 `java.lang.Record`를 상속하는 `final` 클래스이며 인터페이스를 구현할 수 있다. 각 컴포넌트에는 `private final` 필드와 컴포넌트 이름과 같은 접근자 `x()` 등이 생긴다.

입력 검증이나 정규화는 컴팩트 생성자(compact constructor)에 둘 수 있다. 다음 `Range`는 하한이 상한보다 큰 입력을 거부한다.

```java
public record Range(int min, int max) {
    public Range {
        if (min > max) throw new IllegalArgumentException("min > max");
    }
}
```

`new Range(2, 3)`은 검증을 통과해 `min()`이 2, `max()`가 3인 값을 만든다. 두 인자의 자리를 바꾼 `new Range(3, 2)`는 필드 대입 전에 `IllegalArgumentException`을 던진다.

Java 21에서 레코드 패턴(Record Patterns, JEP 440)과 `switch` 패턴 매칭(Pattern Matching for switch, JEP 441)이 정식 기능이 됐다. 레코드 패턴은 컴포넌트를 꺼내고, 패턴을 쓰는 `switch`는 타입별로 분기한다.

Java 21 이상 JShell에서 아래 블록을 실행한 뒤 `area(new Rectangle(2, 3))`를 평가하면 `6.0`이 나온다. 일반 소스 파일에서는 아래 타입 선언과 `area()`를 클래스 안에 둘 수 있다.

```java
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double w, double h) implements Shape {}

double area(Shape shape) {
    return switch (shape) {
        case Circle(double r) -> Math.PI * r * r;
        case Rectangle(double w, double h) -> w * h;
    };
}
```

예제처럼 `sealed` 인터페이스(Java 17, JEP 409)와 레코드를 함께 쓰면 컴파일러가 `switch`에 빠진 분기가 있는지 검사한다. 이를 완전성 검사(exhaustiveness check)라고 한다.

레코드 패턴은 컴포넌트 접근자를 호출한다. 직접 작성한 접근자가 예외를 던지면 `instanceof`에서도 단순히 패턴 불일치로 끝나지 않는다. 원래 예외를 원인으로 담은 `MatchException`이 발생한다.

## 실무 관점
- DTO나 설정의 [[#Q. 키는 같고 기록 시각만 다른 두 레코드는 동등한가?|모든 컴포넌트를 동등성 비교에 쓸 수 있는지]] 확인한다. 가변 값은 레코드로 묶어도 계속 바뀔 수 있다.
- Jakarta Persistence 3.2에서 [[#Q. 레코드를 JPA 엔티티로 매핑할 수 있는가?|엔티티, 내장 타입, 조회 결과]] 중 어느 역할을 맡길지 구분한다. 엔티티는 `public` 또는 `protected` 무인자 생성자와 상속할 수 있는 클래스가 필요하다.
- `List.copyOf()`는 목록을 수정할 수 없게 해도 가변 요소까지 복제하지 않는다. `Date`처럼 [[불변 객체#Q. `record`로 만든 타입은 항상 완전한 불변 객체인가?|생성자에서 복사해도 접근자를 통해 바꿀 수 있는 값]]은 접근자에서도 보호한다.
- record 컴포넌트의 애노테이션은 `@Target`에 따라 필드·암묵적 접근자·자동 생성 또는 컴팩트 생성자의 파라미터로 전파된다. 직접 선언한 접근자나 파라미터 목록을 직접 쓴 정규 생성자(normal canonical constructor)에는 같은 전파를 가정하지 않는다. 검증·직렬화 도구가 그 위치를 읽는다면 필요한 애노테이션을 직접 붙인다. Bean Validation의 실제 검증 실행 여부는 프레임워크 호출 경로와 별도다.
- JSON 형식이 예상과 다르면 속성 이름과 값의 타입을 따로 확인한다. `@JsonProperty`로 이름을 정해도 배열의 타입에 따른 출력 차이는 남는다.

먼저 `record Bytes(byte[] payload) {}`를 선언했다. 이어 `payload`의 타입만 `int[]`로 바꿔 두 버전 모두 숫자 1을 원소로 갖는 배열을 전달했다. Jackson Databind 2.21.7의 기본 `ObjectMapper`로 `writeValueAsString()`을 호출한 결과다.

| 선언과 입력 | JSON에서의 `payload` |
|---|---|
| `byte[]`에 `1` | Base64 문자열 `"AQ=="` |
| `int[]`에 `1` | 숫자 배열 `[1]` |

첫 선언의 컴포넌트만 `@JsonProperty("data") byte[] payload`로 바꾸자 출력은 `{"data":"AQ=="}`였다. 같은 레코드로 다시 읽으면 `payload()[0]`은 1이다. 이 JSON을 애노테이션이 없는 첫 선언으로 읽으면 기본 설정에서 `data`를 알 수 없어 `UnrecognizedPropertyException`이 발생했다.

## 심화 Q&A

### Q. 접근자로 읽은 값으로 레코드를 다시 만들면 원본과 동등한가?
`Record`의 계약에 따르면 동등해야 한다. 위 `point.equals(new Point(point.x(), point.y()))`는 `true`다. 생성자나 접근자를 직접 작성할 때 [[#Q. 자동 equals는 컴포넌트 접근자의 반환값을 비교하는가?|배열을 복사한 레코드]]처럼 이 계약이 깨지지 않는지 확인한다.

### Q. record는 왜 다른 클래스를 상속할 수 없는가?
레코드의 직접 상위 클래스는 `java.lang.Record`로 정해져 있다. 레코드 자신도 `final`이므로 하위 클래스를 만들어 상태를 추가할 수 없다. 다른 타입과 동작을 공유하려면 앞의 `Shape`처럼 인터페이스를 구현한다.

### Q. 컴팩트 생성자에서 필드 할당을 생략해도 되는 이유는?
컴팩트 생성자 본문이 정상적으로 끝나면 각 매개변수의 최종값이 같은 이름의 필드에 대입된다. 예제의 `min > max`가 검사하는 두 값도 생성자 매개변수다. 본문에 `this.min = min;`을 직접 쓰면 컴파일 오류다.

### Q. Record Patterns와 sealed 타입을 함께 쓸 때 얻는 이점은 무엇인가?
`sealed` 계층의 허용 타입을 모두 다루면 컴파일러가 `default` 없이도 `switch`의 완전성(exhaustiveness)을 확인한다. Record Pattern인 `case Circle(double r) ->`는 타입을 확인하면서 컴포넌트 `r`을 꺼낸다.

### Q. 레코드를 JPA 엔티티로 매핑할 수 있는가?
Jakarta Persistence 3.2는 엔티티 타입으로 레코드를 허용하지 않는다. 레코드에 생성자를 추가해도 정규 생성자로 위임해야 하며 클래스와 컴포넌트 필드는 `final`이다.

같은 명세에서 지원하는 내장 타입(embeddable)으로는 사용할 수 있다. JPQL 생성자 표현식으로 조회 결과를 담는 DTO에도 쓸 수 있다.

### Q. 키는 같고 기록 시각만 다른 두 레코드는 동등한가?
기본 `equals()`는 기록 시각도 비교한다. `record Stamp(String key, long epoch) {}`에서 `new Stamp("A", 1)`과 `new Stamp("A", 2)`는 동등하지 않다.

키로만 찾는 캐시라면 맵의 키에 `key`만 쓰고 시각은 값으로 분리할 수 있다. 일부 컴포넌트를 제외해 `equals()`를 직접 정의할 때는 `hashCode()`에도 같은 기준을 적용한다.

### Q. 컴팩트 생성자에서 접근자로 읽으면 정규화한 인자가 보이는가?
기본 접근자 `name()`은 매개변수 `name`을 정규화해도 필드에 대입하기 전에는 초기값 `null`을 읽는다. 아래 코드를 JShell에서 실행하면 `지수`, `null`, `지수`가 차례로 출력된다. `public` 레코드의 정규 생성자도 `public`이어야 한다.

```java
public record UserName(String name) {
    public UserName {
        name = name.strip();
        System.out.println(name);   // 지수
        System.out.println(name()); // null
    }
}
System.out.println(new UserName("  지수  ").name()); // 지수
```

| 읽는 시점 | 매개변수 `name` | 접근자 `name()` |
|---|---|---|
| 생성자 본문의 대입 직후 | `"지수"` | `null` |
| 생성이 끝난 객체에서 | 범위 밖 | `"지수"` |

컴팩트 생성자 본문이 정상 종료하면 컴파일러가 정규화한 매개변수 값을 필드에 대입한다. 생성자 안에서는 매개변수를 검증하고, 아직 초기화 중인 `this`를 외부 콜백에 넘기지 않는다. `items = List.copyOf(items)`로 목록 인자를 교체할 때도 같은 순서를 따른다.

`Serializable`을 구현한 record는 복원할 때도 정규 생성자를 호출한다. 예전 데이터에 없던 `int level`을 추가하면 기본값 0이 생성자에 전달된다. [[직렬화와 Serializable#레코드와 직렬화|새 검증이 이 값을 거부할 때의 결과]]

### Q. 자동 equals는 컴포넌트 접근자의 반환값을 비교하는가?
기본 `equals()`는 접근자를 호출하지 않고 컴포넌트 필드를 비교한다. 내용이 같은 배열이라도 서로 다른 배열 객체이면 동등하지 않다. 생성자와 접근자에서 모두 배열을 복사하는 `Bytes`를 Java 16 이상 JShell에 선언해 보자.

```java
public record Bytes(byte[] payload) {
    public Bytes { payload = payload.clone(); }
    @Override public byte[] payload() { return payload.clone(); }
}

byte[] original = {1};
var a = new Bytes(original);
var b = new Bytes(new byte[]{1});
original[0] = 9;
System.out.println(a.payload()[0]);   // 1, 배열 복사로 보호됨
System.out.println(a.equals(b));                      // false
System.out.println(a.equals(new Bytes(a.payload()))); // false
```

입력 배열을 바꿔도 `a`는 1을 유지한다. 하지만 복사본을 만들 때마다 새 배열이 저장돼 원본과 동등하지 않다. 내용이 기준이라면 `equals()`와 `hashCode()`를 재정의해 `Arrays.equals()`와 `Arrays.hashCode()`를 호출하거나, 내용을 비교하는 불변 타입을 컴포넌트로 쓴다.

`Bytes`가 `Serializable`을 구현해 키를 저장했다가 복원해도 기본 비교는 배열 참조를 본다. [[직렬화와 Serializable#복원한 레코드로 기존 맵 조회하기|같은 내용으로 복원한 레코드 키를 원래 맵에서 조회한 결과]]에서 기본형 컴포넌트와 비교한다.

## 관련 개념
- [불변 객체](불변%20객체.md)
- [equals와 hashCode](equals와%20hashCode.md)
- [Sealed Interface와 Pattern Matching](../언어%20심화/Sealed%20Interface와%20Pattern%20Matching.md) — 중첩 레코드에서 `null`인 위치만 바꿔도 같은 패턴이 일치할까?

## 참고 자료

- [JLS 25 §8.10](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10) — §8.10.3–4의 암묵적 필드·접근자·`equals`·`hashCode`·`toString`, 정규 생성자와 애노테이션 전파.
- [Java SE 25 Record](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html)와 [Java SE 27 Record.equals](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Record.html#equals(java.lang.Object)) — 컴포넌트 타입별 동등성 기준과 복사 불변식.
- [JEP 395](https://openjdk.org/jeps/395) — Java 16 정식화.
- [JEP 440](https://openjdk.org/jeps/440) — Java 21 record pattern.
- [JLS 25 §14.30.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.30.2) — 컴포넌트 접근자 호출과 `MatchException`.
- [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html) — 엔티티 제외 및 embeddable record 지원.
- [Jackson Databind 2.21.7 ByteArraySerializer](https://raw.githubusercontent.com/FasterXML/jackson-databind/jackson-databind-2.21.7/src/main/java/com/fasterxml/jackson/databind/ser/std/ByteArraySerializer.java) — `byte[]`를 JSON의 Base64 문자열로 쓰는 기본 경로.
- [Jackson Annotations 2.21 JsonProperty](https://github.com/FasterXML/jackson-annotations/blob/jackson-annotations-2.21/src/main/java/com/fasterxml/jackson/annotation/JsonProperty.java#L15-L22) — 자바 내부 이름과 구분해 지정하는 JSON 속성 이름.
