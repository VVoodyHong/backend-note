---
category: "Java/언어 심화"
tags: ["java", "enum", "디자인패턴", "타입안전성"]
updated: 2026-12-20
---

# Enum 활용법

## 핵심 정의
`enum`은 주문 상태나 연산 종류처럼 허용할 값의 집합을 미리 선언하는 타입이다. 각 상수는 값과 동작도 가질 수 있다. 예를 들어 같은 두 수 7과 2를 받아도 `MINUS`는 5를, `TIMES`는 14를 돌려준다.

## 동작 원리 / 구조
아래 코드를 `Operation.java`에 둔다. 세 상수가 같은 `apply()` 메서드를 [[#Q. 상수를 추가할 때 빠진 연산을 컴파일러가 찾을 수 있는가?|각자 다르게 구현한다]].

```java
public enum Operation {
    PLUS("+") { public int apply(int a, int b) { return a + b; } },
    MINUS("-") { public int apply(int a, int b) { return a - b; } },
    TIMES("*") { public int apply(int a, int b) { return a * b; } };

    private final String symbol;
    Operation(String symbol) { this.symbol = symbol; }
    public abstract int apply(int a, int b);
    public String symbol() { return symbol; }
}
```

`Operation.MINUS.symbol()`은 표시 기호 `"-"`, `Operation.MINUS.apply(7, 2)`는 `5`를 반환한다. 연산을 선택한 뒤 호출하는 쪽에서 기호를 다시 판별할 필요가 없다.

`Operation`은 `java.lang.Enum<Operation>`을 상속한다. 클래스가 초기화될 때 `PLUS`, `MINUS`, `TIMES` 인스턴스가 만들어져 `public static final` 상수 필드에 저장된다. 호출자가 생성자로 새 상수를 만들 수 없다.

자바 언어 명세(JLS) §8.9에 따르면 상수별 몸체가 없는 `enum`은 암묵적으로 `final`이다. 위처럼 몸체가 하나라도 있으면 암묵적으로 `sealed`이고, 몸체가 있는 상수의 익명 클래스만 직접 상속할 수 있다.

`javap`에서 `Operation`이 `abstract`로 보이는 이유는 `apply()`를 enum 본문에 구현하지 않고 각 상수에서 구현하기 때문이다. 아래 `MemberGrade`도 `DiscountPolicy`의 구현을 상수에 맡긴다.

상수에 몸체가 있다고 해서 항상 추상 클래스인 것은 아니다. 모든 메서드를 enum 본문에서 구현하고 상수마다 `toString()`만 바꾸면 enum은 구체 클래스다.

인터페이스를 구현할 수도 있어, 여러 enum이 같은 계약을 공유하거나 enum 자체를 전략(strategy)으로 주입할 수 있다. 아래 예시는 두 타입을 `MemberGrade.java`에 함께 둔다.

```java
// MemberGrade.java
interface DiscountPolicy { int discount(int price); }

public enum MemberGrade implements DiscountPolicy {
    BRONZE { public int discount(int price) { return 0; } },
    GOLD   { public int discount(int price) { return price / 10; } };
}
```

두 파일을 저장한 디렉터리에서 `jshell`을 연다. 아래 순서로 연산 결과를 확인한 뒤, 가격을 999로 고정하고 등급만 바꿔 할인액을 비교한다.

```text
/open Operation.java
/open MemberGrade.java
System.out.println(Operation.MINUS.apply(7, 2)); // 5
DiscountPolicy policy = MemberGrade.GOLD;
System.out.println(policy.discount(999)); // 99
policy = MemberGrade.BRONZE;
System.out.println(policy.discount(999)); // 0
```

`GOLD`는 `int` 나눗셈에서 소수 부분을 버려 `99`를 돌려준다. `BRONZE`는 같은 호출에도 항상 `0`을 돌려준다.

`EnumMap`은 enum의 `ordinal()`(선언 순서 인덱스)을 배열 인덱스로, `EnumSet`은 비트 벡터의 위치로 활용한다. 해시 충돌 처리가 필요 없어 해당 용도에서 일반 해시 컬렉션보다 공간과 연산 비용을 줄일 수 있다. 실제 이득은 enum 상수 수와 사용 패턴에 따라 다르다.

다음 도식은 `Operation`이 `Enum`에서 이름과 순서 관련 메서드를 물려받고, 위 예제에서 연산 동작을 추가한 관계다.

```mermaid
classDiagram
    accTitle: Operation의 선언과 Enum에서 물려받은 메서드
    accDescr: Enum은 이름과 선언 순번, 같은 종류의 상수 비교를 제공한다. 그 하위 타입 Operation은 PLUS, MINUS, TIMES 상수와 숫자 두 개를 받는 apply 메서드를 제공한다.
    class Enum~E~ {
        +name() String
        +ordinal() int
        +compareTo(E) int
    }
    class Operation {
        PLUS
        MINUS
        TIMES
        +apply(int, int) int
    }
    Enum <|-- Operation
```

## 실무 관점
- `Operation`을 받는 메서드에 문자열 `"-"`를 그대로 넘기면 컴파일되지 않는다. 외부 문자열을 `Operation.valueOf()`에 넘기는 코드는 컴파일되므로 [[#상수의 런타임 클래스와 외부 식별자|실행 중 어떤 입력을 받아들일지]]도 정한다.
- DB에 `ordinal()`을 저장하면 상수를 끼워 넣을 때 [[#Q. DB에 저장한 순번 2가 배포 뒤 다른 상태가 될 수 있는가?|기존 순번 2의 의미]]가 바뀔 수 있다. 선언 이름을 저장하면 순서 변경은 견디지만 이름을 바꿀 때 기존 행도 처리해야 한다.
- 새 상수를 추가할 때는 [[Switch Expression#Q. `default` 없는 `switch` 식에 새 enum 상수를 넘기면?|기존 switch 식을 다시 컴파일했는지]]도 확인한다. 재컴파일할 때의 누락 검사와 기존 바이너리에 새 상수를 넘긴 결과는 다르다.
- OpenJDK 25의 `javac`가 생성하는 `values()`는 배열을 복제(defensive copy)해 반환한다. 측정된 핫 패스(hot path)라면 내부에 캐시할 수 있지만, 캐시 배열을 외부에 노출하면 원소가 변조될 수 있으므로 비공개로 유지하거나 수정 불가 목록을 사용한다.
- 싱글턴(singleton)을 enum으로 구현하면 표준 Java 직렬화와 `Constructor.newInstance()`를 통한 중복 생성을 막을 수 있다. 유일성은 동일한 enum 클래스의 범위이며, 서로 다른 정의 클래스 로더가 로드한 타입이나 저수준 비표준 조작까지 막는 전역 보안 보장은 아니다.

### 상수의 런타임 클래스와 외부 식별자

상수마다 `apply()`를 구현한 `Operation`에서 `getClass()`는 각 상수의 익명 하위 클래스를 반환한다. 앞의 JShell에서 `Operation.PLUS.getClass() == Operation.MINUS.getClass()`는 `false`다. 두 호출을 모두 `getDeclaringClass()`로 바꾸면 선언 클래스가 `Operation`으로 같아서 `true`다.

같은 `Operation.MINUS`에서 얻은 두 `Class`에 `isEnum()`과 `getEnumConstants()`를 각각 호출했다. 선언 클래스를 조회하면 상수 배열은 선언 순서대로 나온다.

```text
getClass()
  false, null
getDeclaringClass()
  true, [PLUS, MINUS, TIMES]
```

`valueOf()`는 선언 이름을 정확히 맞춘다. `Operation.MINUS.name()`은 `"MINUS"`라 `Operation.valueOf("MINUS")`로 같은 상수를 찾는다. `Operation.valueOf("-")`는 `IllegalArgumentException`을 던진다. `symbol()`이 돌려준 표시 기호나 재정의한 `toString()`은 조회 기준에 쓰이지 않는다.

상수 이름을 바꿔도 외부 코드가 같아야 한다면 [[#Q. enum의 선언 이름과 DB에 저장할 코드를 분리할 수 있는가?|PAID를 P로 저장한 방식]]처럼 둘을 분리한다. 모르는 코드를 받았을 때 거부할지, 별도 상태로 보관할지도 정한다.

### 빈 입력을 enum 컬렉션으로 복사할 때

`EnumSet.copyOf(collection)`은 일반 컬렉션의 첫 원소에서 enum 타입을 알아낸다. 빈 목록을 넘기면 `IllegalArgumentException`이 발생한다. `EnumSet`은 비어 있어도 타입 정보를 갖고 있다.

JShell에서 주문 상태와 빈 집합을 선언한다. 원본과 뷰 모두 `Set<Status>`로 받는다.

```java
enum Status { PENDING, PAID, CANCELLED }
Set<Status> statuses = EnumSet.noneOf(Status.class);
Set<Status> view = Collections.unmodifiableSet(statuses);
```

`EnumSet.copyOf(statuses)`와 `EnumSet.copyOf(view)`를 각각 실행한다. 두 변수의 선언 타입이 `Set<Status>`라서 모두 `copyOf(Collection)`을 호출한다.

<details>
<summary>같은 빈 집합인데 수정 불가 뷰를 넘겨도 복사에 성공할까?</summary>
<p>JBR 25와 Oracle JDK 27 모두 원본 <code>statuses</code>만 <code>[]</code>로 복사됐다. <code>view</code>는 그 자체가 <code>EnumSet</code>이 아니고 타입을 알아낼 첫 원소도 없어 <code>IllegalArgumentException</code>이 발생했다.</p>
</details>

같은 JShell에서 `statuses.add(Status.PAID);` 뒤에 `EnumSet.copyOf(view)`를 실행하면 첫 원소에서 타입을 알 수 있어 `[PAID]`가 복사된다. 빈 값이 정상인 설정·권한 목록은 `EnumSet.noneOf(Status.class)`로 타입을 지정하고 `addAll`한다.

`new EnumMap<>(map)`도 빈 일반 `Map`에서는 같은 이유로 실패한다. `new EnumMap<Status, String>(Status.class)`를 만든 뒤 `putAll`하면 빈 입력도 처리할 수 있다. 제네릭 선언에 타입 인자가 있다는 사실과 런타임 컬렉션이 enum 타입 정보를 보관한다는 사실을 구분한다.

`EnumMap`은 키 선언 순서로 순회하며 `null` 값을 저장할 수 있다. `get()`이 `null`이면 `containsKey()`로 키 부재와 저장된 `null`을 구분한다. 뷰의 반복자는 약한 일관성(weak consistency)을 제공해 순회 중 변경이 보일 수도 있다. 여러 스레드가 맵에 접근하면서 하나라도 값을 바꾸면 외부에서 동기화한다.

## 심화 Q&A

### Q. 상수를 추가할 때 빠진 연산을 컴파일러가 찾을 수 있는가?
위 `Operation`처럼 `apply()`를 추상 메서드로 선언하면 새 상수도 구현해야 컴파일된다. 공통 구현이 이미 있다면 상수별 오버라이드는 선택 사항이다.

한곳에서 동작을 비교하려면 `switch` 식으로 모을 수 있다. `default` 없이 모든 상수를 열거하면 새 상수를 빠뜨린 채 재컴파일할 때 오류가 난다. `default`가 있으면 그 분기가 새 상수를 받아 누락을 알아채기 어렵다.

### Q. DB에 저장한 순번 2가 배포 뒤 다른 상태가 될 수 있는가?
`ORDINAL`로 저장하면 같은 2가 배포 전에는 `CANCELLED`, 배포 후에는 `REFUNDED`가 될 수 있다.

| 순번 | 배포 전 | 배포 후 |
|---:|---|---|
| 2 | `CANCELLED` | `REFUNDED` |
| 3 | 없음 | `CANCELLED` |

`PENDING`과 `PAID` 뒤에 `REFUNDED`를 끼워 넣어 기존 `CANCELLED`가 순번 3으로 밀렸다. 상수 이름을 저장하는 `STRING` 매핑은 이름이 유지되는 한 선언 순서가 바뀌어도 같은 상태를 읽는다.

### Q. enum의 선언 이름과 DB에 저장할 코드를 분리할 수 있는가?
Jakarta Persistence 3.2에서는 enum의 `final` 필드에 `@EnumeratedValue`를 붙여 이름과 별도로 저장 코드를 정한다. `N`과 `P`처럼 상수마다 다른 값을 지정하고 `null`은 쓰지 않는다. 다음 `State.java`는 해당 API를 의존성에 추가한 프로젝트에서 컴파일한다.

```java
enum State {
    NEW("N"), PAID("P");
    @jakarta.persistence.EnumeratedValue
    private final String code;
    State(String code) { this.code = code; }
}
```

엔티티의 상태 필드에 `@Enumerated(EnumType.STRING)`을 붙여 `State.PAID`를 저장하면 DB에는 `P`가 기록된다. 엔티티를 다시 조회하면 상태는 `State.PAID`다.

코드 필드가 없는 `enum Plain { NEW, PAID }`의 `PAID`는 `ORDINAL` 매핑이면 `1`, `STRING` 매핑이면 `PAID`로 저장된다.

Jakarta Persistence 3.2 명세는 변환기와 `@Enumerated`가 모두 없을 때 `@EnumeratedValue`가 붙은 `final String` 필드로 `STRING`을 추론한다.

Hibernate ORM 7.2.0.Final·7.2.26.Final·7.4.17.Final과 H2 2.4.240에서 같은 코드를 실행했다. 엔티티 필드의 `@Enumerated`를 빼면 이 매핑을 `ORDINAL`로 검사해 시작 중 `MappingException`이 발생했다. 위와 같이 `STRING`을 명시하면 세 버전 모두 저장과 조회가 됐다.

### Q. enum 상수를 역직렬화하면 어느 인스턴스를 돌려주는가?
해당 enum 클래스에서 선언 이름이 같은 기존 상수를 돌려준다. Java 기본 직렬화는 DB 코드가 `P`여도 선언 이름인 `PAID`를 기록한다. 리플렉션의 `Constructor.newInstance()`도 enum 인스턴스를 새로 만들 수 없다.

유일성은 같은 enum 클래스 안에서 성립한다. [[JVM 구조와 클래스 로더#Q. 이름이 같은 클래스인데 왜 캐스팅이 실패할까?|두 로더가 각자 동일한 클래스 파일을 정의한 경우]]에는 이름이 같아도 별도 타입과 상수다. 같은 두 클래스에서 [[String과 String Pool#Q. 클래스 로더가 달라도 리터럴은 같을까?|문자열 리터럴을 반환한 경우]]와 비교해 볼 수 있다.

### Q. `EnumMap`과 `EnumSet`은 키를 어떻게 찾는가?
`EnumMap`은 같은 enum 타입의 `ordinal()`을 배열 인덱스로 쓴다. 해시 계산과 충돌 처리를 건너뛰지만, 상수가 많고 실제 쓰는 키가 적으면 빈 슬롯 비용도 커진다. `EnumSet`은 상수의 포함 여부를 비트로 나타낸다.

### Q. 여러 enum에 같은 할인 규칙을 요구할 수 있는가?
여러 enum이 `DiscountPolicy` 같은 인터페이스를 구현하면 호출자는 각 상수를 같은 할인 전략 타입으로 받는다. enum의 상위 클래스는 `java.lang.Enum`으로 정해져 있다.

### Q. 상수 선언 순서가 바뀌어도 활성 상태를 구분하려면?
각 상수에 `boolean active` 필드를 두고 생성자로 값을 지정한다. `ordinal()` 범위로 구분하면 선언 순서를 바꿀 때 상태도 달라질 수 있다. 분류가 셋 이상이면 `Category` 같은 별도 타입을 필드로 둘 수 있다.

## 관련 개념
- [Switch Expression](Switch%20Expression.md)
- [Sealed Interface와 Pattern Matching](Sealed%20Interface와%20Pattern%20Matching.md)
- [직렬화와 Serializable](../JVM%20심화/직렬화와%20Serializable.md) — `enum`의 상수 복원과 일반 싱글턴의 `readResolve()`를 비교한다.

## 참고 자료

### 상수의 생성과 이름

- [JLS 25 §8.9](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9) — enum의 final/sealed 조건, 상수별 몸체와 생성 제한.
- [JLS 25 §15.17.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2) — 정수 나눗셈의 결과를 0 쪽으로 절삭하는 규칙.
- [Enum API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html) — Java SE 25 name·toString·valueOf·getDeclaringClass·순서·복제 제한.
- [Java SE 25 Class.getEnumConstants](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html#getEnumConstants())와 [Java SE 27 계약](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Class.html#getEnumConstants()) — enum 선언 클래스의 상수 배열과 그 외 클래스의 `null` 반환.
- [JLS 25 §12.4](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4) — 열거형 상수를 처음 사용할 때의 클래스 초기화 조건.
- [Constructor API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Constructor.html) — Java SE 25 newInstance의 enum 생성 거부.
- [OpenJDK 25 javac Lower 소스](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.compiler/share/classes/com/sun/tools/javac/comp/Lower.java#L2342-L2396) — 생성된 enum values 메서드의 방어적 배열 복사.
- [JDK 25 JShell](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jshell.html) — `/open`으로 파일의 선언을 같은 세션에 불러오는 방법.

### 상수 집합과 맵

- [Java SE 25 EnumMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html) — 배열 표현, 값의 `null`, 순회 순서·일관성·동기화, 복사 생성자의 enum 타입 추론.
- [Java SE 25 EnumSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumSet.html)과 [Java SE 27 EnumSet.copyOf](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/EnumSet.html#copyOf(java.util.Collection)) — 비트 벡터 표현, `copyOf`의 enum 타입 추론과 빈 일반 컬렉션의 제한.
- [Java SE 25 Collections.unmodifiableSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#unmodifiableSet(java.util.Set)) — 원본 집합의 변경을 읽는 수정 불가 뷰.

### 직렬화와 DB 저장 코드

- [Java Serialization Specification](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/serial-arch.html) — Java 25 enum 이름 직렬화와 기존 상수 복원.
- [Jakarta Persistence 3.2 EnumeratedValue](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EnumeratedValue.html)와 [Enumerated](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/Enumerated.html) — enum 코드 필드의 타입·유일성 조건과 STRING 추론.
- [Hibernate ORM 7.4.17 매핑 검증 소스](https://github.com/hibernate/hibernate-orm/blob/7.4.17/hibernate-core/src/main/java/org/hibernate/boot/model/process/internal/InferredBasicValueResolver.java) — 제공된 enum 매핑 방식에 따른 코드 필드 타입 검증.
