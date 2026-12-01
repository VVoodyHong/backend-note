---
category: "Java/언어 핵심"
tags: ["java", "optional", "nullpointerexception", "함수형스타일"]
updated: 2026-12-01
---

# Optional

## 핵심 정의
조회 결과가 없을 수 있는 메서드는 `Optional<T>`를 반환해 그 가능성을 호출자에게 알려 줄 수 있다. 값이 있으면 담아서 돌려주고, 찾지 못하면 `Optional.empty()`를 돌려준다.

호출자는 반환 타입을 보고 값이 없을 때의 동작도 정한다. Java 8에서 도입됐으며, 이런 반환 계약을 명시해 의도치 않은 `null` 역참조를 줄이는 것이 주 용도다.

## 동작 원리 / 구조
`Optional`은 내부에 값 하나를 감싸는 불변 래퍼(wrapper)로, 값이 있으면 `Optional.of(value)`, 없을 수도 있으면 `Optional.ofNullable(value)`, 명시적으로 빈 상태는 `Optional.empty()`로 생성한다.

Java 17 이상 JShell에서 ID 1부터 4까지 조회해 보자. 3번 사용자는 이름이 `null`이고 4번 사용자는 등록되지 않았다.

```java
record User(String name) {}
Optional<User> findById(Map<Long, User> users, long id) {
    return Optional.ofNullable(users.get(id));
}
var users = Map.of(1L, new User("수진"), 2L, new User(" "), 3L, new User(null));
for (long id : List.of(1L, 2L, 3L, 4L)) {
    String name = findById(users, id)
        .map(User::name)
        .filter(n -> !n.isBlank())
        .orElse("이름 없음");
    System.out.println(name);
}
```

| ID와 조회 결과 | 실행한 단계 | 출력 |
|---|---|---|
| 1. 이름 `"수진"` | 이름을 읽고 조건 통과 | `수진` |
| 2. 이름 `" "` | 이름을 읽고 조건에서 제외 | `이름 없음` |
| 3. 이름 `null` | `map` 결과가 비어 조건 생략 | `이름 없음` |
| 4. 사용자 없음 | 이름 읽기와 조건 모두 생략 | `이름 없음` |

매핑 함수가 `null`을 반환하면 `map`은 빈 Optional을 만들고 `flatMap`은 `NullPointerException`을 던진다. 값의 존재 여부는 `isPresent()`나 `isEmpty()`(Java 11+)로 확인한다. `Optional`은 값 기반(value-based) 클래스이므로 `empty()`가 돌려준 객체를 `==`로 비교하거나 락으로 사용하지 않는다.

### 빈 결과를 받은 다음 동작

- **값을 꺼낼 때**는 `orElse`·`orElseGet`으로 대체 값을 정한다. 값이 반드시 있어야 하는 경계에서는 `orElseThrow(Supplier)`로 실패 원인을 지정할 수 있다. `get()`과 인자 없는 `orElseThrow()`(Java 10+)는 비었을 때 `NoSuchElementException`을 던진다.
- **다른 조회를 이어갈 때**는 `or(() -> findById(users, 2L))`처럼 대체 Optional을 제공한다(Java 9+). 첫 조회가 성공하면 두 번째 조회를 생략한다. 두 조회가 모두 비어 있으면 결과도 비어 있다.
- **결과에 따라 작업을 실행할 때**는 `ifPresent` 또는 `ifPresentOrElse`(Java 9+)를 쓴다. 여러 조회에서 찾은 값만 순회하려면 `stream()`(Java 9+)이 각 Optional을 원소 0개나 1개로 바꾼다.

## 실무 관점
- `Optional`은 **메서드 반환 타입**으로 쓰는 것이 원래 설계 의도다. 클래스 필드, 메서드 파라미터, `Optional<List<T>>`처럼 빈 컬렉션과 별도의 부재 상태가 필요하지 않은 타입에 중복해서 감싸는 것은 피한다. 필드에 쓰면 `Serializable`을 구현하지 않아 직렬화 문제도 생긴다.
- `get()`을 `isPresent()` 없이 바로 호출하는 것은 `null` 체크를 안 하고 바로 역참조하는 것과 본질적으로 같은 실수다. `orElse`, `orElseGet`, `orElseThrow`, `map`/`filter` 체이닝으로 대체한다.
- `orElse(expensiveCall())`은 `Optional`이 값을 가지고 있어도 `expensiveCall()`을 항상 평가(eager evaluation)한다. 비용이 큰 기본값 생성은 `orElseGet(() -> expensiveCall())`로 지연 평가(lazy evaluation)해야 한다.
- 여러 건을 조회해서 일치하는 행이 0개라면 빈 목록을 반환할 수 있다. 조회 대상 자체가 없는 경우와 대상은 있지만 목록이 빈 경우를 구분해야 할 때는 `Optional<List<T>>`로 두 상태를 표현할 수 있다. 저장소 접속 실패는 별도 실패 경로로 전달한다.

## 심화 Q&A

### Q. `Optional`을 클래스 필드나 메서드 파라미터로 쓰면 안 되는 이유는?
반환 타입에 `Optional<User>`라고 쓰면 호출자는 사용자를 못 찾은 경우를 처리할 수 있다. 반대로 매개변수에 쓰면 호출자가 `null`과 `Optional.empty()`를 각각 전달할 수 있어 수신자가 처리할 상태가 늘어난다.

필드에 사용할 때는 실제 저장 방식을 본다. `Optional`은 `Serializable`을 구현하지 않으므로, 기본 Java 직렬화가 해당 필드의 Optional 객체를 따라가면 `NotSerializableException`이 발생한다. JSON 변환은 사용한 라이브러리와 설정에 달려 있다. Java 언어가 필드나 매개변수 선언 자체를 금지하지는 않는다.

### Q. `orElse()`와 `orElseGet()`의 차이를 성능 관점에서 설명하면?
`orElse(T value)`는 `Optional`에 값이 있든 없든 인자로 넘긴 표현식을 항상 즉시 평가한다. `orElseGet(Supplier<T>)`는 `Optional`이 비어 있을 때만 `Supplier`를 실행한다. 따라서 기본값 생성 비용이 크거나(DB 조회, 새 객체 생성 등) 부수 효과가 있는 경우 `orElseGet`을 써야 불필요한 연산을 피할 수 있다.

### Q. `map()`과 `flatMap()`을 언제 구분해서 써야 하는가?
변환 함수가 일반 값 `T`를 반환하면 `map()`, `Optional<T>`를 반환하면 `flatMap()`을 쓴다. `map()`에 후자를 넘기면 결과는 `Optional<Optional<T>>`다. `flatMap()`은 한 층을 펼친다.

함수가 `null`을 반환하면 `Optional.flatMap()`은 `NullPointerException`을 던진다. [[Stream API]]의 `flatMap()`은 이때 빈 내부 스트림으로 처리한다.

### Q. `Optional.of(null)`을 호출하면 어떻게 되며, `ofNullable()`과 어떻게 다른가?
`Optional.of(null)`은 즉시 `NullPointerException`을 던진다. 값이 절대 `null`이 아님을 호출부가 확신할 때만 `of()`를 쓰라는 의도적 설계다. 값이 `null`일 수도 있는 경우에는 `ofNullable()`을 써서, `null`이면 `Optional.empty()`를, 아니면 값을 감싼 `Optional`을 반환받는다.

### Q. `Optional`을 스트림(Stream) 파이프라인과 함께 쓸 때 흔한 패턴은?
Java 9의 `Optional.stream()`은 값이 있으면 원소 하나, 없으면 원소가 없는 스트림을 만든다. 예를 들어 값 A, 빈 Optional, 값 B가 섞인 목록에서 `flatMap(Optional::stream)`을 호출하면 A와 B만 남는다. 별도 필터를 거친 뒤 `get()`을 호출할 필요가 없다.

### Q. `Optional` 도입 이전 방식(null 반환, 예외 던지기, Null Object 패턴)과 비교했을 때 트레이드오프는?
조회에서 사용자를 찾지 못하는 것이 정상이라면 `Optional.empty()`는 호출자가 그 경우를 예상하게 한다. `null`도 부재를 나타내지만 반환 타입만으로 구별하기 어렵다. 호출자가 값을 반드시 기대하는 연산이라면 예외로 실패 원인을 전달할 수 있다. 부재를 대신할 객체가 실제로 같은 연산 계약을 지킬 수 있는 경우에는 Null Object를 사용할 수 있다.

호출자가 무조건 `get()`을 부르거나 메서드가 Optional 대신 `null`을 반환하는 것까지 컴파일러가 막지는 않는다. 대량의 작은 값에서 래퍼 비용이 문제가 되면 실제 호출 경로의 할당을 측정한다.

### Q. Optional이 비어 있다는 결과와 조회 실패를 같은 의미로 처리해도 되는가?
A. Optional은 정상적인 값 부재를 표현하며 실패 원인이나 재시도 가능성을 담는 타입은 아니다. 타임아웃·권한 오류까지 잡아 `Optional.empty()`로 바꾸면 "존재하지 않음"과 "확인하지 못함"이 합쳐진다. 부재·빈 결과·실패가 업무상 다른 상태라면 반환 계약이나 별도 결과 타입으로 구분한다. `Optional<List<T>>`도 조회 자체의 부재와 조회된 빈 목록을 구분할 필요가 있다면 의미가 있다.

### Q. orElseGet을 쓰면 인자 생성 비용과 null 결과까지 모두 안전한가?
A. `orElseGet(makeSupplier())`의 makeSupplier 호출은 일반 인자 평가이므로 먼저 실행된다. 지연되는 것은 반환된 Supplier의 get이다. 또한 Supplier가 null을 반환하면 최종 결과도 null일 수 있다. 지연하려는 작업을 람다 본문에 두고 기본값의 null 허용 여부도 명시한다.

## 관련 개념
- [불변 객체](불변%20객체.md)
- [함수형 인터페이스와 람다](함수형%20인터페이스와%20람다.md)
- [equals와 hashCode](equals와%20hashCode.md)

## 참고 자료

- [Java SE 25 Optional](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html) — API 도입 버전·map/flatMap의 null·value-based·반환 용도와 orElse/orElseGet의 평가 경계.
- [JLS 25 §15.12.4.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.4.2) — 메서드 호출 인수와 Supplier 생성 표현식의 평가 시점.
