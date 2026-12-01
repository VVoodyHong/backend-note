---
category: "Java/언어 심화"
tags: ["java", "enum", "디자인패턴", "타입안전성"]
updated: 2026-12-01
---

# Enum 활용법

## 핵심 정의
주문 상태나 연산 종류처럼 허용할 값이 정해진 경우 `enum`으로 값 집합을 선언한다. 컴파일러는 `java.lang.Enum`을 암묵적으로 상속하는 클래스로 만든다.

JLS §8.9에서 상수별 몸체(constant-specific class body)가 없는 enum은 암묵적으로 `final`이다. 상수별 몸체가 하나라도 있으면 암묵적으로 `sealed`이고, 몸체를 선언한 상수의 익명 클래스만 직접 상속할 수 있다. 상수별 구현을 이용하면 각 상수가 같은 메서드를 다른 방식으로 실행할 수 있다.

## 동작 원리 / 구조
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

`Operation.MINUS.symbol()`은 표시 기호 `"-"`, `Operation.MINUS.apply(7, 2)`는 정수 `5`를 반환한다. 같은 두 수로 `Operation.TIMES.apply(7, 2)`를 호출하면 `14`가 된다. 실행할 동작을 선택한 뒤에는 호출 코드가 연산 기호를 다시 판별할 필요가 없다.

`PLUS`, `MINUS`, `TIMES`는 `Operation`을 상속한 익명 클래스의 인스턴스다. 컴파일러는 클래스 초기화 때 인스턴스를 만들어 `public static final` 상수 필드에 저장하는 코드를 생성한다. enum 생성자를 공개해 호출자가 직접 상수를 만들 수는 없다.

`javap`에서 `Operation`은 `abstract`로 보인다. enum 본문에서 `apply()`를 구현하지 않고 각 상수의 몸체에서 구현하기 때문이다. 아래 `MemberGrade`도 `DiscountPolicy`의 구현을 상수에 맡긴다. 반면 enum 본문에 모든 구현을 두고 상수에서 `toString()`만 바꾸는 경우에는 몸체가 있어도 enum 자체는 구체 클래스다.

인터페이스를 구현할 수도 있어, 여러 enum이 같은 계약을 공유하거나 enum 자체를 전략(strategy)으로 주입할 수 있다. 아래 예시는 두 타입을 `MemberGrade.java`에 함께 둔다.

```java
// MemberGrade.java
interface DiscountPolicy { int discount(int price); }

public enum MemberGrade implements DiscountPolicy {
    BRONZE { public int discount(int price) { return 0; } },
    GOLD   { public int discount(int price) { return price / 10; } };
}
```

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
- 상태 코드, 결제 수단, 주문 상태처럼 값의 집합이 고정된 도메인 개념은 `int`/`String` 상수 대신 `enum`으로 표현해 타입 안전성을 확보한다. 잘못된 문자열/숫자 값이 컴파일 타임에 걸러진다.
- DB에 `ordinal()`을 저장하면 선언 중간에 상수를 추가할 때 나머지 숫자의 의미가 달라진다. 선언 이름을 저장하면 순서 변경은 견디지만 이름을 바꿀 때 기존 행을 함께 이전해야 한다. 이름과 저장 코드를 별도로 관리하는 경우도 아래에서 비교한다.
- `switch`로 enum을 분기할 때 새 상수를 추가하면 처리 누락 위험이 있다. Java 21+ 패턴 매칭 switch와 `sealed` 타입을 함께 쓰면 완전성 검사를 얻을 수 있지만, `enum` 자체도 `default` 없는 switch expression에서 컴파일러가 누락을 감지해준다. 자세한 비교는 [[Switch Expression]] 참고.
- OpenJDK 25의 `javac`가 생성하는 `values()`는 배열을 복제(defensive copy)해 반환한다. 측정된 핫 패스(hot path)라면 내부에 캐시할 수 있지만, 캐시 배열을 외부에 노출하면 원소가 변조될 수 있으므로 비공개로 유지하거나 수정 불가 목록을 사용한다.
- 싱글턴(singleton)을 enum으로 구현하면 표준 Java 직렬화와 `Constructor.newInstance()`를 통한 중복 생성을 막을 수 있다. 유일성은 동일한 enum 클래스의 범위이며, 서로 다른 정의 클래스 로더가 로드한 타입이나 저수준 비표준 조작까지 막는 전역 보안 보장은 아니다.

### 상수의 런타임 클래스와 외부 식별자

상수별 몸체가 있는 enum에서 `value.getClass()`는 enum 선언 클래스가 아니라 해당 상수의 익명 하위 클래스를 반환할 수 있다. 동일 enum 타입인지 확인하거나 enum 타입별 메타데이터를 캐시할 때는 `getDeclaringClass()`를 사용한다. `PLUS.getClass() == MINUS.getClass()`가 false여도 서로 다른 enum 타입이라는 뜻이 아니다.

`Operation.valueOf("MINUS")`는 `Operation.MINUS`를 반환하지만, 위 코드에서 `Operation.valueOf("-")`는 `IllegalArgumentException`을 던진다. `"-"`는 `symbol()`의 결과이고 `name()`은 `"MINUS"`다. `toString()`은 별도로 재정의할 수 있다. `valueOf`는 `toString()`의 출력이나 대소문자를 보정한 값을 찾아주지 않으며 정확한 선언 이름을 요구한다. 이름도 장기 API·저장 계약으로 쓰면 상수 이름 변경 때 마이그레이션이 필요하므로, 안정된 외부 코드가 필요하면 별도 필드와 명시적인 조회·미지원 값 정책을 둔다.

### 빈 입력을 enum 컬렉션으로 복사할 때

`EnumSet.copyOf(collection)`은 입력이 일반 컬렉션이면 최소 한 원소로 enum 타입을 알아내므로, 빈 `List<Status>`를 넘기면 `IllegalArgumentException`이 발생한다. 입력이 이미 `EnumSet`이면 비어 있어도 복사할 수 있다. 빈 값이 정상인 설정·권한 목록은 `EnumSet.noneOf(Status.class)`로 타입을 지정하고 `addAll`한다.

`new EnumMap<>(map)`도 빈 일반 `Map`에서는 같은 이유로 실패한다. `new EnumMap<Status, String>(Status.class)`를 만든 뒤 `putAll`하면 빈 입력도 처리할 수 있다. 제네릭 선언에 타입 인자가 있다는 사실과 런타임 컬렉션이 enum 타입 정보를 보관한다는 사실을 구분한다.

`EnumMap`은 키 선언 순서로 순회하며 `null` 값을 저장할 수 있다. `get()`이 `null`이면 `containsKey()`로 키 부재와 저장된 `null`을 구분한다. 뷰의 반복자는 약한 일관성(weak consistency)을 제공해 순회 중 변경이 보일 수도 있다. 여러 스레드가 맵에 접근하면서 하나라도 값을 바꾸면 외부에서 동기화한다.

## 심화 Q&A

### Q. enum 상수별로 메서드를 오버라이드하는 방식과 하나의 메서드 안에서 switch로 분기하는 방식의 트레이드오프는?
상수별 오버라이드는 새 상수를 추가할 때 해당 상수의 구현을 빠뜨리면 컴파일 에러가 나서 안전하지만, 로직이 여러 상수에 흩어져 전체 흐름을 한눈에 보기 어렵다. switch 분기는 로직이 한곳에 모여 가독성이 좋지만 새 상수 추가 시 분기 처리를 빠뜨려도(하위 호환을 위해 `default`를 넣어둔 경우) 컴파일러가 잡아주지 못할 수 있다. 상수마다 동작이 확연히 다르면 전자를, 로직이 비슷하고 데이터 값만 다르면 후자를 선호한다.

### Q. ordinal()을 DB 저장값으로 쓰면 안 되는 이유를 구체적인 장애 시나리오로 설명하면?
`enum Status { PENDING, PAID, CANCELLED }`를 `ORDINAL`로 저장했다고 하자. 이후 요구사항 변경으로 `REFUNDED`를 `PAID`와 `CANCELLED` 사이에 추가하면, 기존에 `ordinal() == 2`(원래 `CANCELLED`)로 저장된 레코드가 배포 후에는 `REFUNDED`로 잘못 해석된다. `STRING`으로 저장했다면 상수 이름이 바뀌지 않는 한 이런 문제가 생기지 않는다.

### Q. enum의 선언 이름과 DB에 저장할 코드를 분리할 수 있는가?
Jakarta Persistence 3.2에서는 enum의 `final` 필드에 `@EnumeratedValue`를 붙여 저장값을 지정할 수 있다. 예를 들어 결제 상태의 문자열 코드 `N`과 `P`는 이름이나 선언 순서를 바꿔도 유지할 수 있다. 코드 자체는 상수마다 달라야 하며 `null`을 쓸 수 없다.

```java
enum State {
    NEW("N"), PAID("P");
    @jakarta.persistence.EnumeratedValue
    private final String code;
    State(String code) { this.code = code; }
}
```

엔티티의 상태 필드에 `@Enumerated(EnumType.STRING)`을 붙이고 `PAID`를 저장하면 DB에는 `P`가 기록된다. 새로 조회한 엔티티에서는 `State.PAID`로 돌아온다. 반면 코드 필드가 없는 `enum Plain { NEW, PAID }`의 `PAID`는 `ORDINAL` 매핑이면 `1`, `STRING` 매핑이면 `PAID`로 저장된다.

3.2 명세에서는 변환기와 `@Enumerated`가 모두 없을 때 `@EnumeratedValue`가 붙은 `final String` 필드로 `STRING`을 추론한다. Hibernate ORM 7.2.0.Final·7.2.26.Final·7.4.17.Final과 H2 2.4.240에서 엔티티 필드의 `@Enumerated`를 빼면 이 예의 매핑을 `ORDINAL`로 검사해 시작 중 `MappingException`이 발생했다. 위의 명시적 `STRING` 매핑으로는 세 버전 모두 저장과 조회가 됐다.

### Q. enum 상수를 역직렬화하면 어느 인스턴스를 돌려주는가?
Java 기본 직렬화는 enum 상수의 선언 이름을 기록하고, 읽을 때 해당 enum 클래스에서 그 이름의 기존 상수를 돌려준다. DB용 코드 `P`를 따로 두어도 직렬화에 쓰이는 이름은 `PAID`다. 리플렉션의 `Constructor.newInstance()` 역시 enum 인스턴스 생성을 허용하지 않는다. 유일성의 범위는 같은 enum 클래스 안이다. [[JVM 구조와 클래스 로더#Q. 동일한 이름의 클래스를 서로 다른 클래스 로더가 각각 로드하면 어떤 문제가 생기는가?|두 로더가 각자 동일한 클래스 파일을 정의한 경우]]에는 이름이 같아도 별도 타입과 상수다. 같은 두 클래스에서 [[String과 String Pool#Q. 같은 JVM에서 클래스를 서로 다른 로더가 정의하면 문자열 리터럴도 별개인가?|문자열 리터럴을 반환한 경우]]는 결과가 다르다.

### Q. EnumMap/EnumSet이 일반 HashMap/HashSet보다 빠른 이유는?
`EnumMap`은 내부적으로 배열을 사용하고, key로 들어오는 enum 상수의 `ordinal()`을 배열 인덱스로 직접 활용한다. 해시 계산이나 충돌 처리, 버킷 탐색이 필요 없어 조회/삽입이 사실상 배열 접근 수준으로 빠르고, 키 공간에 대응하는 배열을 사용한다. 큰 enum에서 극히 적은 키만 저장하면 빈 슬롯 비용도 고려해야 한다. key는 같은 enum 타입이어야 한다. `EnumSet`은 배열형 map과 달리 상수의 포함 여부를 비트로 표현한다.

### Q. enum이 다른 클래스를 상속할 수 없는데도 인터페이스는 구현할 수 있는 이유는 무엇이고, 이게 실무에서 어떻게 쓰이는가?
enum의 클래스 상위 타입은 `java.lang.Enum`이다. `DiscountPolicy`나 `PricingRule` 같은 인터페이스는 구현할 수 있다. 여러 enum이 같은 전략 인터페이스를 구현하면 호출 코드에서 각 enum 값을 전략 객체로 받을 수 있다.

### Q. enum 상수를 여러 상수 그룹으로 나눠 관리하고 싶을 때(예: 활성/비활성 상태 그룹) 흔히 저지르는 실수는?
`ordinal()` 범위나 상수 이름 문자열 비교로 그룹을 나누려는 시도가 흔한데, 이는 상수 순서/이름 변경에 취약하다. 각 상수에 그룹을 나타내는 필드(예: `boolean active` 또는 `Category category`)를 두고 생성자에서 명시적으로 값을 지정하는 것이 안전하다. 그룹 분류 로직 자체를 enum의 데이터로 만들어야 순서 변경에 영향을 받지 않는다.

## 관련 개념
- [Switch Expression](Switch%20Expression.md)
- [Sealed Interface와 Pattern Matching](Sealed%20Interface와%20Pattern%20Matching.md)
- [불변 객체](../언어%20핵심/불변%20객체.md)

## 참고 자료

- [JLS 25 §8.9](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.9) — enum의 final/sealed 조건, 상수별 몸체와 생성 제한.
- [Enum API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html) — Java SE 25 name·toString·valueOf·getDeclaringClass·순서·복제 제한.
- [Java SE 25 EnumMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html) — 배열 표현, 값의 `null`, 순회 순서·일관성·동기화, 복사 생성자의 enum 타입 추론.
- [Java SE 25 EnumSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumSet.html) — 비트 벡터 표현, `copyOf`의 enum 타입 추론과 빈 일반 컬렉션의 제한.
- [JLS 25 §12.4](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.4) — 클래스 초기화 시점.
- [Java Serialization Specification](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/serial-arch.html) — Java 25 enum 이름 직렬화와 기존 상수 복원.
- [Jakarta Persistence 3.2 EnumeratedValue](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EnumeratedValue.html)와 [Enumerated](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/Enumerated.html) — enum 코드 필드의 타입·유일성 조건과 STRING 추론.
- [Hibernate ORM 7.4.17 매핑 검증 소스](https://github.com/hibernate/hibernate-orm/blob/7.4.17/hibernate-core/src/main/java/org/hibernate/boot/model/process/internal/InferredBasicValueResolver.java) — 제공된 enum 매핑 방식에 따른 코드 필드 타입 검증.
- [Constructor API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Constructor.html) — Java SE 25 newInstance의 enum 생성 거부.
- [OpenJDK 25 javac Lower 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/jdk.compiler/share/classes/com/sun/tools/javac/comp/Lower.java) — 생성된 enum values 메서드의 방어적 배열 복사.
