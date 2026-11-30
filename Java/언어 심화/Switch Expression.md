---
category: "Java/언어 심화"
tags: ["java", "switch", "jep", "제어문"]
updated: 2026-12-01
---

# Switch Expression

## 핵심 정의
Switch Expression은 `switch`를 값을 반환하는 표현식(expression)으로 쓸 수 있게 한 문법으로, JEP 361로 Java 14에서 정식화됐다. 기존 `switch` 문(statement)은 값을 만들지 못하고 분기 실행만 담당했지만, expression 형태는 `case` 라벨마다 값을 산출해 변수 대입이나 `return`에 바로 쓸 수 있다. `->` 화살표 문법과 여러 라벨을 콤마로 묶는 다중 라벨을 함께 도입해 화살표 분기에서 의도치 않은 폴스루(fall-through)를 방지한다. switch expression 자체는 `:` 라벨도 지원하므로, 폴스루 금지는 표현식 여부가 아니라 화살표 문법의 성질이다.

## 동작 원리 / 구조
아래 두 예제는 null이 아닌 `java.time.DayOfWeek day`를 같은 규칙으로 분류한다. 화살표를 사용한 switch 표현식은 Java 14부터 사용할 수 있다.

```java
// switch statement에서 여러 case가 본문을 공유
String result;
switch (day) {
    case MONDAY:
    case TUESDAY:
        result = "평일 초반";
        break;
    case SATURDAY:
    case SUNDAY:
        result = "주말";
        break;
    default:
        result = "기타";
}

// switch expression: 화살표는 break 없이 자동 종료, 값 산출
String result2 = switch (day) {
    case MONDAY, TUESDAY -> "평일 초반";
    case SATURDAY, SUNDAY -> "주말";
    default -> "기타";
};
```

블록 본문이 필요하면 `yield`로 값을 넘긴다.

```java
int score = switch (grade) {
    case "A" -> 4;
    case "B" -> {
        System.out.println("B 학점 처리");
        yield 3;
    }
    default -> 0;
};
```

Java 21에서 Pattern Matching for switch(JEP 441)가 정식화되며 `case null`을 명시적으로 처리하는 문법이 추가됐다.

```java
String describe(Object obj) {
    return switch (obj) {
        case null -> "null 입력";
        case Integer i -> "정수: " + i;
        case String s -> "문자열: " + s;
        default -> "알 수 없음";
    };
}
```

Java 21의 참조형 switch는 `case null`로 null 전용 분기를 선언할 수 있다. 마지막 라벨에 `case null, default`를 쓰면 null과 다른 라벨이 처리하지 않은 값을 같은 본문에서 처리한다. `case null`이 없으면 null 선택자는 `default`가 있어도 `NullPointerException`을 일으킨다.

```mermaid
flowchart LR
    A["switch(expr)"] --> B{"expr == null?"}
    B -->|"Yes, case null 있음"| C["case null 분기 실행"]
    B -->|"Yes, case null 없음"| D["NullPointerException"]
    B -->|No| E["패턴/값 매칭 후 해당 분기 실행"]
```

## 실무 관점
- `if-else if` 연쇄나 다중 `return`을 값 매핑 로직으로 바꿀 때 switch expression을 쓰면 각 분기의 반환값이 명확히 드러나고, 컴파일러가 (enum이나 sealed 타입 대상일 때) 분기 누락을 검증해준다.
- 한 `switch` 블록 안에서 `:`(콜론) 문법과 `->`(화살표) 문법을 섞어 쓸 수 없다. 혼용 금지는 하나의 switch 블록에만 적용되며, 같은 파일이나 메서드의 다른 switch는 별도 문법을 사용할 수 있다.
- `enum`을 대상으로 한 switch expression에서 모든 상수를 다루면 `default` 없이 컴파일된다. 이후 enum에 상수가 추가된 상태로 해당 switch를 재컴파일하면 컴파일 오류가 나므로, "값 추가 시 처리 누락"을 컴파일 타임에 잡아주는 안전장치로 활용할 수 있다.
- 화살표 문법에서도 `yield` 없이 블록 안에 여러 문장을 넣고 마지막에 값을 내지 않으면 컴파일 에러가 난다. 블록은 값을 내지 않고 정상 종료할 수 없다. 값이 필요한 경로는 yield로 결과를 내고, 다른 경로는 throw 등으로 비정상 종료할 수 있다.

## 심화 Q&A

### Q. 화살표 switch 라벨이 fall-through를 없앤 설계 의도는?
기존 `switch` 문의 fall-through는 `break` 누락이라는 흔한 버그의 원인이었다. 화살표 문법은 각 라벨을 독립된 분기로 취급해 다음 라벨로 넘어가지 않도록 설계했다. 여러 라벨을 콤마로 묶는 것은 동일한 하나의 본문을 공유하는 것이며 폴스루가 아니다. 결과적으로 "실수로 다음 케이스까지 실행되는" 버그 클래스 자체를 언어 차원에서 제거했다.

### Q. yield와 return의 차이는 무엇인가?
`yield`는 switch expression 블록의 값을 해당 switch 식 자체에 돌려주는 키워드이고, `return`은 메서드 전체를 종료하며 값을 돌려준다. switch expression 바깥 메서드를 종료하려는 `return`을 그 본문에 쓰면 컴파일 오류다. switch statement 본문의 return과 혼동하지 않는다. `yield`로 값을 계산한 뒤 둘러싼 `try`의 `finally`가 실행된다. `finally`가 예외를 던지면 그 예외가 식의 결과를 대신한다. 기존 메서드 이름이 `yield`라면 `this.yield()`나 `Type.yield()`처럼 수신자나 타입 이름을 붙여 호출한다.

### Q. 한 switch 블록에서 콜론 라벨과 화살표 라벨을 혼용할 수 없는 이유는?
두 문법은 서로 다른 제어 흐름 의미(폴스루 여부)을 가지므로 혼용을 허용하면 한 블록 안에서 라벨마다 다른 규칙이 적용돼 가독성과 예측 가능성이 심각하게 떨어진다. 언어 설계 차원에서 아예 문법적으로 금지해 혼란을 차단했다.

### Q. enum을 대상으로 한 switch expression에서 default를 생략했는데 나중에 enum 상수가 추가되면 어떤 일이 벌어지는가?
새 enum 정의를 사용해 해당 switch를 재컴파일하면 완전성 부족으로 컴파일 오류가 난다. 기존 switch 클래스에 새 enum 상수를 전달하면, 이전에 해당 클래스를 컴파일한 대상 릴리스에 따라 실패가 달라진다. `javac --release 17`로 컴파일한 switch는 `IncompatibleClassChangeError`, `--release 21`이나 `--release 25`로 컴파일한 switch는 `MatchException`을 던진다. 이 차이는 같은 최신 JVM에서 실행해도 유지된다. 반대로 `default`를 넣으면 새 상수가 조용히 `default` 분기로 흡수돼 누락을 알아채기 어려워진다.

### Q. case null 문법이 도입되기 전에는 null을 switch에서 어떻게 처리했는가?
`switch` 진입 전에 별도로 `if (obj == null) { ... }`를 두어 사전에 걸러내야 했다. `case null`은 이 방어 로직을 switch 문법 안으로 통합해, null 처리와 타입/값 매칭을 한 곳에서 선언적으로 관리할 수 있게 한다. 다만 `case null`을 넣지 않은 기존 코드는 여전히 null 입력 시 NPE를 던지므로 하위 호환은 유지된다.

### Q. 패턴 매칭 switch에서 여러 case가 동시에 만족 가능한 타입일 때 어떤 것이 선택되는가?
일치 가능한 패턴 라벨 중 먼저 선언된 분기를 선택한다. 무가드 `case Number n` 앞에 하위 타입 `case Integer i`가 오도록 배치해야 하며, 순서를 뒤집으면 후자가 지배(dominance)되어 컴파일 오류다. 반면 `case Number n when n.intValue() > 10`은 가드를 만족하지 않는 값도 있어 뒤의 Integer 패턴을 일괄 지배하지 않는다. `when true`처럼 상수 true인 가드는 무가드처럼 취급한다.

상수 `false`인 가드는 컴파일 오류다. 일반 가드 식은 실행 시 평가하고, 평가 중 예외가 발생하면 그 예외가 그대로 전파된다. 컴파일러는 일반 가드 식 사이의 논리적 포함 관계까지 증명하지 않으므로, 겹치는 조건이 있어도 컴파일될 수 있다. 기본형·문자열 상수 switch에서 default를 앞에 선언할 수 있는 경우에도 default는 다른 case가 맞지 않을 때의 대체 분기이며 단순한 첫 줄 우선 규칙으로 해석하지 않는다.

Java 27의 기본형 확장 switch와 기본형 패턴은 정식 switch 표현식과 별도인 프리뷰 기능이다. 버전 구분은 [[Sealed Interface와 Pattern Matching#Java 27의 기본형 패턴은 별도 프리뷰]]를 참고한다.

## 관련 개념
- [[Sealed Interface와 Pattern Matching]]
- [[Enum 활용법]]
- [[Text Block]]

## 참고 자료

- [JLS 25 §14.11·14.21](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html) — null·가드·`default` 라벨 및 `yield`와 `finally`의 제어 이전.
- [JLS 25 §15.12·15.28](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html) — `yield`라는 메서드의 호출 제약, switch 식의 `MatchException`.
- [JLS 17 §15.28](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.28) — 일치하는 라벨이 없는 switch 식의 `IncompatibleClassChangeError`.
- [JEP 361](https://openjdk.org/jeps/361) — Java 14 화살표·콜론 expression과 yield.
- [JEP 441](https://openjdk.org/jeps/441) — Java 21 null 패턴과 MatchException.
- [Java 27 기본형 패턴·switch](https://docs.oracle.com/en/java/javase/27/language/primitive-types-patterns-instanceof-switch.html) — Java 27 기본형 패턴·switch의 프리뷰 상태.
