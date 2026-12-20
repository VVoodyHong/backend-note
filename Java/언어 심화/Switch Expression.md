---
category: "Java/언어 심화"
tags: ["java", "switch", "jep", "제어문"]
aliases: ["switch 표현식"]
updated: 2026-12-20
---

# Switch Expression

## 핵심 정의
`switch` 표현식(switch expression)은 선택한 분기의 값을 식의 결과로 돌려준다. 월요일을 분류할 때 각 분기에서 변수를 따로 갱신하지 않고, 식 전체가 내놓은 `"평일 초반"`을 변수에 한 번 대입할 수 있다. Java 14에서 정식화됐다(JEP 361).

`case`에 쉼표로 여러 값을 적으면 같은 본문을 공유한다. 화살표(`->`) 형식은 [[#Q. `switch`에서 화살표 분기를 끝내려면 `break`가 필요할까?|선택한 본문에서 분기가 끝나므로]] `break`가 필요 없다. 콜론(`:`) 형식도 사용할 수 있으며, 이 형식에서는 다음 라벨로 이어지는 폴스루(fall-through)가 가능하다.

## 동작 원리 / 구조
Java 14 이상 JShell에서 같은 `day` 값을 두 문법으로 분기한다. `MONDAY`면 두 값 모두 `"평일 초반"`, 첫 줄을 `SUNDAY`로 바꿔 실행하면 둘 다 `"주말"`이다.

```java
var day = java.time.DayOfWeek.MONDAY;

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

// switch 표현식이 만든 값을 한 번 대입한다.
String result2 = switch (day) {
    case MONDAY, TUESDAY -> "평일 초반";
    case SATURDAY, SUNDAY -> "주말";
    default -> "기타";
};
System.out.println(result + " / " + result2);
```

첫 번째 `break;`만 지우고 `MONDAY`로 다시 실행하면 `주말 / 평일 초반`이 찍힌다. 콜론 형식에서는 `result`에 `"평일 초반"`을 쓴 뒤 바로 다음 본문까지 실행해 `"주말"`로 덮어쓴다. 화살표 형식은 선택한 본문에서 끝난다.

학점에 따라 로그를 남긴 뒤 점수를 다음 계산에 사용하려면 `yield`로 `switch` 식의 값을 돌려준다.

```java
String grade = "B";
int score = switch (grade) {
    case "A" -> 4;
    case "B" -> {
        System.out.println("B 학점 처리");
        yield 3;
    }
    default -> 0;
};
```

이 코드에서는 `B 학점 처리`를 한 번 출력한 뒤 `score`에 3을 대입한다. `yield` 다음 실행은 switch 식을 포함한 대입문으로 돌아온다. 등급이 `"C"`라면 로그 없이 `default`에서 0을 얻는다.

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

| 위 메서드에 전달한 값 | 반환 문자열 |
|---|---|
| `null` | `null 입력` |
| `7` | `정수: 7` |
| `"A"` | `문자열: A` |
| `1L` | `알 수 없음` |

`null`과 `1L`을 같은 본문에서 처리하려면 두 곳을 바꾼다.

1. 첫 줄의 `case null -> "null 입력";`을 지운다. 이 상태에서 `describe(null)`은 `NullPointerException`을 던지고, `describe(1L)`은 여전히 `"알 수 없음"`을 반환한다.
2. 마지막 `default`를 `case null, default`로 바꾼다. 이제 두 호출 모두 `"알 수 없음"`을 반환한다. 첫 분기를 남긴 채 이 변경만 하면 `null` 라벨이 중복돼 컴파일되지 않는다.

## 실무 관점
- 여러 조건에서 한 값을 만드는 코드라면 각 분기가 값을 내거나 예외로 끝나는지 확인한다. 화살표 뒤 블록이 `yield`나 `throw` 없이 끝까지 실행될 수 있으면 값이 빠져 컴파일되지 않는다.
- 같은 메서드에 `:`와 `->`를 쓰는 `switch`가 각각 있어도 된다. [[#Q. 한 switch 블록에서 콜론 라벨과 화살표 라벨을 혼용할 수 없는 이유는?|한 블록의 일부만 바꾸면]] 컴파일되지 않는다.
- `enum` 상수나 `sealed` 하위 타입이 늘 때 누락을 찾으려면 각 경우를 열거하고 분기 코드도 다시 컴파일한다. [[Sealed Interface와 Pattern Matching#Q. 하위 타입을 추가해도 기존 `switch`가 컴파일되는 이유는?|상위 타입이나 default로 새 경우까지 받는지]], [[#Q. `default` 없는 `switch` 식에 새 enum 상수를 넘기면?|예전 바이너리에 새 상수를 넘기고 있는지]]도 확인한다.

## 심화 Q&A

### Q. `switch`에서 화살표 분기를 끝내려면 `break`가 필요할까?
필요 없다. 화살표 라벨을 쓰면 선택한 본문만 실행한다. 월요일과 화요일에 같은 값을 돌려주려면 위 예제처럼 `case MONDAY, TUESDAY -> "평일 초반";`으로 두 요일을 한 라벨에 쓴다.

### Q. yield와 return의 차이는 무엇인가?
`yield`는 바깥 `switch` 식에 값을 돌려준다. 그 본문에서 `return`으로 바깥 메서드를 종료하려 하면 컴파일 오류다. `switch` 문(statement)에서는 메서드를 `return`으로 종료할 수 있다.

`yield`의 값을 계산한 뒤 둘러싼 `try`의 `finally`가 실행된다. `finally`가 예외를 던지면 식도 그 예외로 끝난다. 이름이 `yield`인 메서드는 `this.yield()`나 `Type.yield()`처럼 수신자나 타입을 붙여 부른다.

### Q. 한 switch 블록에서 콜론 라벨과 화살표 라벨을 혼용할 수 없는 이유는?
언어 명세는 한 `switch` 블록 전체를 화살표 규칙 또는 콜론 형식의 문장 그룹으로 정의한다. 예제에서 `case MONDAY:`만 `case MONDAY ->`로 고치면 두 형식을 섞게 되므로 컴파일되지 않는다.

### Q. `default` 없는 `switch` 식에 새 enum 상수를 넘기면?
새 `enum`과 함께 다시 컴파일하면 빠진 상수 때문에 컴파일 오류가 난다. 이전에 컴파일한 분기 코드가 그대로 남는다면 새 상수를 **실제로 전달할 때** 실패할 수 있다.

예를 들어 `Status`의 `READY`와 `SENT`를 각각 `"준비"`, `"전송"`으로 바꾸는 `switch` 식을 만들었다. 분기 코드는 그대로 두고 `Status`에 `CANCELLED`만 추가했다. JBR 25와 Oracle JDK 27 모두 `SENT`에는 계속 `"전송"`을 반환했다. `CANCELLED`에서의 결과는 분기 코드를 컴파일할 때 지정한 `javac --release` 값에 따라 달랐다.

- `--release 17`로 컴파일한 분기에서 `IncompatibleClassChangeError`가 발생했다.
- `--release 21`과 `--release 25`에서는 `MatchException`이 발생했다.

`default`가 있으면 새 상수도 그 분기로 들어간다. 새 상태마다 개별 처리가 필요하다면 재컴파일로 누락을 알아낼 수 있는 구성을 선택한다.

### Q. `case null` 전에는 어떻게 처리했을까?
`switch (obj)` 앞에서 `if (obj == null)`로 먼저 처리했다. 지금도 `case null`이 없으면 참조형 선택자의 `null`은 `default`에 도달하기 전에 `NullPointerException`을 일으킨다.

### Q. 여러 패턴과 일치할 때 어떤 `case`가 실행되는가?
패턴과 가드가 모두 맞는 첫 분기가 실행된다. 가드 없는 `case Number n` 뒤에 `case Integer i`를 쓰면 모든 정수가 앞에서 걸려 지배(dominance) 오류가 난다.

앞쪽을 `case Number n when n.intValue() > 10`으로 바꾸면 정수 11은 첫 분기에서, 정수 1은 뒤의 `Integer` 분기에서 처리된다. `when true`처럼 상수 `true`인 가드는 가드가 없는 경우와 같다.

상수 `false`인 가드는 컴파일 오류다. 일반 가드 식은 실행 시 평가하고, 평가 중 예외가 발생하면 그 예외가 그대로 전파된다. 컴파일러는 일반 가드 식 사이의 논리적 포함 관계까지 증명하지 않으므로, 겹치는 조건이 있어도 컴파일될 수 있다.

`Integer` 선택자에서 `case Integer i when i > 10`은 `"high"`, `case 0`은 `"zero"`, `default`는 `"other"`를 반환한다고 하자. JDK 25·27에서는 앞의 두 라벨을 어느 순서로 써도 컴파일된다. `0`, `11`, `3`의 결과는 각각 `"zero"`, `"high"`, `"other"`였다.

이번에는 `when i > 10`을 `when true`로 바꿔 `case 0` 앞에 둔다. 컴파일러는 이제 이 패턴이 모든 `Integer`와 일치한다고 본다. 상수 `0`의 타입도 래퍼인 `Integer`로 판단하므로 `default`를 빼도 `case 0`에서 지배 오류가 난다.

기본형·문자열 상수를 비교하는 `switch`에서는 `default`를 앞에 쓸 수 있는 경우도 있다. 그래도 첫 줄이라고 먼저 선택하지는 않는다. `default`는 일치하는 `case`가 없을 때 선택한다.

Java 27의 기본형 확장 switch와 기본형 패턴은 정식 switch 표현식과 별도인 프리뷰 기능이다. 버전 구분은 [[Sealed Interface와 Pattern Matching#Java 27의 기본형 패턴은 별도 프리뷰]]를 참고한다.

## 관련 개념
- [Sealed Interface와 Pattern Matching](Sealed%20Interface와%20Pattern%20Matching.md)
- [Enum 활용법](Enum%20활용법.md)
- [Checked와 Unchecked 예외](../예외%20처리와%20IO/Checked와%20Unchecked%20예외.md) — 반대로 `try`에서 예외가 나고 `finally`가 값을 반환하면 호출자는 무엇을 받을까?

## 참고 자료

- [JLS 25 §14.11](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11) · [§14.21](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.21) — `case null`, 가드와 `default` 라벨, `yield`를 둘러싼 `finally`의 실행.
- [JLS 25 §14.11.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.11.1) · [JLS 27 §14.11.1](https://docs.oracle.com/javase/specs/jls/se27/html/jls-14.html#jls-14.11.1) — 앞선 무가드 패턴과 상수 라벨의 지배 판정.
- [JLS 25 §3.8](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.8) · [§15.12](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.12) · [§15.28.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28.2) — 이름이 `yield`인 메서드를 한정해서 호출하는 규칙과 일치하는 분기가 없는 `switch` 식의 `MatchException`.
- [JLS 17 §15.28](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.28) — 일치하는 라벨이 없는 switch 식의 `IncompatibleClassChangeError`.
- [JEP 361](https://openjdk.org/jeps/361) — Java 14 화살표·콜론 expression과 yield.
- [JEP 441](https://openjdk.org/jeps/441) — Java 21의 `case null`과 패턴 분기, 일치하는 분기가 없을 때의 `MatchException`.
- [Java 27 기본형 패턴·switch](https://docs.oracle.com/en/java/javase/27/language/primitive-types-patterns-instanceof-switch.html) — Java 27 기본형 패턴·switch의 프리뷰 상태.
