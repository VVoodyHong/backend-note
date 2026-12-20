---
category: "Java/언어 핵심"
tags: ["java", "optional", "nullpointerexception", "함수형스타일"]
updated: 2026-12-20
---

# Optional

## 핵심 정의
Java 8의 `Optional<T>`는 값이 하나 있거나 비어 있을 수 있는 반환 타입이다. 회원을 찾으면 `Optional<User>`에 담아 돌려주고 [[#Q. 사용자를 찾지 못하면 빈 결과를 반환할까, 예외를 던질까?|등록되지 않은 ID]]이면 `Optional.empty()`를 돌려준다. 호출자는 반환 타입을 보고 값이 없는 경우까지 처리해 `null` 역참조를 줄일 수 있다.

## 동작 원리 / 구조
반드시 값이 있으면 `Optional.of(value)`, `null`일 수도 있으면 `Optional.ofNullable(value)`를 쓴다. `ofNullable(null)`은 빈 결과를 만든다.

Java 17 이상 JShell에서 ID 1부터 4까지 조회한다. 세 사용자의 이름은 각각 `"수진"`, 공백 한 칸, `null`이고 ID 4는 등록되지 않았다. 세 번 출력되는 `이름 없음`이 어느 단계에서 결정될까?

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
- **다른 조회를 이어갈 때**는 `or(() -> findById(users, 1L))`처럼 대체 Optional을 공급하는 함수를 넘긴다(Java 9+). 현재 Optional이 비었을 때만 그 함수를 호출한다. 두 결과가 모두 비어 있으면 반환값도 비어 있다.
- **결과에 따라 작업을 실행할 때**는 `ifPresent` 또는 `ifPresentOrElse`(Java 9+)를 쓴다. 여러 조회에서 찾은 값만 순회하려면 `stream()`(Java 9+)이 각 Optional을 원소 0개나 1개로 바꾼다.

위 예제에서 이름이 공백인 2번을 먼저 조회하고, 1번 `수진`을 대체 후보로 뒀다. JBR 25와 Oracle JDK 27에서 `or()`를 둔 위치에 따라 1번 조회 여부가 달라졌다. 대체 이름에도 같은 공백 검사를 적용했다.

| `or()`를 둔 위치 | 1번 조회 | 출력 |
|---|---:|---|
| 사용자 조회 직후 | 0회 | `이름 없음` |
| 이름의 `filter()` 뒤 | 1회 | `수진` |

사용자 조회 직후에는 2번 `User`가 있으므로 `or()`를 지나간 뒤에야 이름이 걸러진다. 이름을 먼저 거르면 빈 `Optional<String>`에서 `or()`를 호출하므로 1번의 이름을 조회한다.

## 실무 관점
- 사용자가 없을 수 있는 조회는 `Optional<User>`로 반환한다. [[#Q. `Optional`을 반환할 때와 인자로 받을 때의 차이는?|매개변수나 직렬화할 필드에 넣을 때]]는 `null` 처리와 저장 방식을 따로 정한다.
- ID 4처럼 결과가 비었을 때 `get()`을 호출하면 `NoSuchElementException`이 난다. 반드시 사용자가 있어야 하면 `orElseThrow()`로 실패시키고, 대체 조회가 필요하면 [[#Q. 이미 찾은 사용자가 있어도 대체 조회가 실행되는가?|ID 1을 찾았을 때도 조회가 한 번 더 실행되는지]] 확인한다.
- 등록된 ID 1의 주문이 0건이면 빈 목록이다. 미등록 ID 4와 구분하려면 전자는 `Optional.of(List.of())`, 후자는 `Optional.empty()`로 반환할 수 있다. [[#Q. 조회 시간 초과도 빈 결과로 돌려줄까?|저장소가 응답하지 않은 경우]]에는 실패를 전달한다.

## 심화 Q&A

### Q. `Optional`을 반환할 때와 인자로 받을 때의 차이는?
반환 타입에 `Optional<User>`라고 쓰면 호출자는 사용자를 못 찾은 경우를 처리할 수 있다. 반대로 매개변수에 쓰면 호출자가 `null`과 `Optional.empty()`를 각각 전달할 수 있어 수신자가 처리할 상태가 늘어난다.

Java는 필드나 매개변수에 `Optional`을 허용한다. 다만 `Optional`은 `Serializable`을 구현하지 않는다. 기본 Java 직렬화가 필드의 `Optional` 객체를 저장하려 하면 `NotSerializableException`이 발생한다. JSON 변환 결과는 라이브러리와 설정에 따라 달라진다.

### Q. 이미 찾은 사용자가 있어도 대체 조회가 실행되는가?
Java에서는 이미 사용자를 찾았어도 `orElse`를 호출하기 전에 인자 표현식 `fallback()`을 먼저 실행한다. `orElseGet`은 `Optional`이 비어 있을 때만 전달받은 함수의 `get()`을 호출한다. 위 `User` 예제에 이어서 실행해 보자.

```java
User fallback() {
    System.out.println("대체 조회");
    return new User("손님");
}

System.out.println(findById(users, 1L).orElse(fallback()).name());
System.out.println(findById(users, 1L).orElseGet(() -> fallback()).name());
System.out.println(findById(users, 4L).orElseGet(() -> fallback()).name());
```

첫 호출은 `대체 조회`를 출력하고도 `수진`을 사용한다. 두 번째 호출은 `수진`만 출력한다. 세 번째는 사용자가 없어서 `대체 조회`에 이어 `손님`을 출력한다. 기본값을 얻기 위해 DB 조회처럼 비용이나 부수 효과가 있는 작업이 필요하면 그 작업을 함수 본문에 둔다.

### Q. `map()`과 `flatMap()`을 언제 구분해서 써야 하는가?
변환 함수가 일반 값 `T`를 반환하면 `map()`, `Optional<T>`를 반환하면 `flatMap()`으로 한 층을 펼칠 수 있다. 사용자 예제를 실행한 JShell에서 ID 1을 찾은 뒤 같은 매퍼로 ID 4를 조회해 보자.

```java
var first = findById(users, 1L);
first.map(user -> findById(users, 4L));
first.flatMap(user -> findById(users, 4L));
```

JDK 27의 JShell에서 `map()`은 `Optional[Optional.empty]`로 표시된다. 바깥층은 ID 1을 찾았고, 안쪽은 ID 4를 찾지 못했다는 뜻이다. `flatMap()`은 한 층을 펼쳐 `Optional.empty`가 된다.

첫 줄의 `1L`만 `4L`로 바꾸고 세 줄을 다시 실행하면 둘 다 `Optional.empty`다. 첫 조회에서부터 값이 없으므로 두 함수 모두 두 번째 조회를 건너뛴다.

`Optional` 매퍼에서 값의 부재는 `Optional.empty()`로 반환한다. `null`을 빈 내부 스트림으로 처리하는 규칙은 [[Stream API#Q. `map()`과 `flatMap()`으로 주문 목록 세 개를 읽으면?|Stream의 flatMap]]에 적용된다.

### Q. `null`을 넘기면 `of()`와 `ofNullable()`은 무엇을 하는가?
`Optional.of(null)`은 즉시 `NullPointerException`을 던지고 `Optional.ofNullable(null)`은 빈 `Optional`을 반환한다. 필수 데이터가 빠졌다면 전자로 오류를 드러낼 수 있다. 정상적인 부재를 허용한다면 후자를 쓴다.

### Q. 목록에서 값이 있는 `Optional`의 내용만 모으려면?
Java 9의 `Optional.stream()`은 값이 있으면 원소 하나, 없으면 원소가 없는 스트림을 만든다. 예를 들어 값 A, 빈 Optional, 값 B가 섞인 목록에서 `flatMap(Optional::stream)`을 호출하면 A와 B만 남는다. 별도 필터를 거친 뒤 `get()`을 호출할 필요가 없다.

### Q. 사용자를 찾지 못하면 빈 결과를 반환할까, 예외를 던질까?
일치하는 사용자가 없는 일이 정상이라면 `Optional.empty()`로 표현한다. `null`로도 부재를 나타낼 수 있지만 반환 타입만으로 알아보기 어렵다.

- 호출자가 사용자를 반드시 기대하는 연산이라면 예외로 실패 원인을 전달할 수 있다.
- 기본 사용자가 실제로 같은 연산 계약을 지킬 수 있다면 부재를 대신하는 객체(Null Object)를 쓸 수 있다.

호출자가 무조건 `get()`을 부르거나 메서드가 Optional 대신 `null`을 반환하는 것까지 컴파일러가 막지는 않는다. 대량의 작은 값에서 래퍼 비용이 문제가 되면 실제 호출 경로의 할당을 측정한다.

### Q. 조회 시간 초과도 빈 결과로 돌려줄까?
호출자가 재시도 여부를 정해야 한다면 조회 실패를 `Optional.empty()`로 바꾸지 않는다. ID 4를 조회해 사용자 없음까지 확인한 경우와 시간이 초과돼 확인하지 못한 경우가 같은 값으로 보인다.

### Q. `orElseGet()`은 공급자 생성도 미루는가?
`orElseGet(makeSupplier())`는 값이 있어도 `makeSupplier()`를 먼저 호출한다. 미루는 것은 그 공급자의 `get()` 호출이다. 대체 조회를 하는 `get()`이 `null`을 반환한다고 하자.

| 조회 결과 | 공급자 생성 | `get()` 호출 | 최종 반환 |
|---|---|---|---|
| ID 1, 수진 | 예 | 아니요 | 기존 사용자 |
| ID 4, 비어 있음 | 예 | 예 | `null` |

이번에는 공급자 자체가 없는 `orElseGet(null)`을 비교한다. ID 1은 여전히 기존 사용자를 반환한다. ID 4는 호출할 공급자가 없어 `NullPointerException`이 발생한다.

지연하려는 작업은 람다 본문에 둔다. 공급자가 돌려준 값의 `null` 허용 여부도 별도로 정한다.

## 관련 개념
- [Stream API](../컬렉션과%20스트림/Stream%20API.md) — 변환 함수가 `null`을 돌려줄 때 `Optional.flatMap()`과 `Stream.flatMap()`은 결과가 다르다.
- [함수형 인터페이스와 람다](함수형%20인터페이스와%20람다.md)
- [Checked와 Unchecked 예외](../예외%20처리와%20IO/Checked와%20Unchecked%20예외.md) — 조회에 실패했을 때 호출자가 예외를 처리하거나 선언해야 하는 조건은 무엇일까?

## 참고 자료

- [Java SE 25 Optional](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html) — API 도입 버전·map/flatMap의 null·value-based·반환 용도와 orElse/orElseGet의 평가 경계. [`or()`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html#or(java.util.function.Supplier))는 현재 값의 유무로 대체 호출을 정한다.
- [JLS 25 §15.12.4.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12.4.2) — 메서드 호출 인수와 Supplier 생성 표현식의 평가 시점.
