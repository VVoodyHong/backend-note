---
category: "Java/언어 심화"
tags: ["java", "textblock", "jep", "string"]
aliases: ["텍스트 블록"]
updated: 2026-12-20
---

# Text Block

## 핵심 정의
텍스트 블록(text block)은 여러 줄 SQL이나 JSON 문자열을 소스에 줄바꿈을 살려 작성하는 문법이다. `"""`(삼중 큰따옴표)로 감싸며 JEP 378로 Java 15에서 정식화됐다.

컴파일러는 코드에 맞춘 공통 들여쓰기와 줄 끝의 부수적 공백(incidental whitespace)을 제거한다. 본문에 큰따옴표 세 개가 이어지면 `\"`처럼 하나 이상을 이스케이프(escape)해 닫는 구분자와 구별한다.

## 동작 원리 / 구조

Java 15 이상 JShell에서 `json`을 선언한 뒤 줄 수와 마지막 문자를 확인한다.

```java
String json = """
    {
        "name": "Alice",
        "age": 30
    }
    """;
```

첫 줄의 값은 `{` 하나이고 `"name"` 앞에는 공백 네 칸이 남는다. [[#닫는 구분자와 마지막 줄바꿈|닫는 구분자를 별도 줄에 뒀으므로]] 마지막 두 문자는 `}`와 줄바꿈 문자(LF, `\n`)다. `json.lines().count()`는 4, `json.endsWith("}\n")`는 `true`다.

여는 `"""` 뒤에는 공백을 둘 수 있지만, 내용을 쓰기 전에는 반드시 줄을 바꾼다. 그 뒤 컴파일러가 텍스트 블록의 내용을 처리하는 순서는 다음과 같다.

1. 줄바꿈을 LF로 통일한다.
2. 비어 있지 않은 줄과 마지막 빈 줄의 최소 들여쓰기를 구해 각 줄에서 걷어내고 줄 끝 공백도 제거한다. 위 `json`은 닫는 `"""` 앞의 네 칸도 계산에 포함한다.
3. 남은 이스케이프(escape sequence)를 해석한다. `\s`는 공백 한 칸이 되고, 줄 끝의 `\`는 이어지는 줄바꿈을 없앤다.

```java
String noNewline = """
    첫 줄 \
    두 번째처럼 보이지만 한 줄로 이어짐""";
```

`noNewline`의 값은 `첫 줄 두 번째처럼 보이지만 한 줄로 이어짐`이다. `첫 줄` 뒤의 공백은 남고 백슬래시 뒤 줄바꿈은 사라진다.

Unicode 이스케이프(`\uNNNN`)는 이 세 단계보다 먼저 문자로 바뀐다. 같은 공백을 뜻하는 `\u0020`과 `\s`도 줄 끝에서는 결과가 달라진다.

```mermaid
flowchart TD
    accTitle: 텍스트 블록 내부의 공백과 이스케이프 처리 순서
    accDescr: 먼저 소스의 유니코드 이스케이프가 처리된다. 텍스트 블록의 줄바꿈을 LF로 통일하고 공통 들여쓰기와 줄 끝 공백을 제거한 뒤 남은 이스케이프를 해석한다.
    U["소스의 Unicode 이스케이프 처리"] --> N["텍스트 블록의 줄바꿈을 LF로 통일"]
    N --> W["공통 들여쓰기와 줄 끝 공백 제거"]
    W --> E["남은 이스케이프 해석<br/>최종 문자열 생성"]
```

## 실무 관점
- 여러 줄 SQL, JSON/XML 샘플, 테스트 응답의 기대값은 따옴표와 줄바꿈 위치를 원문과 비교하기 쉽다.
- 텍스트 블록에도 `.formatted(value)`를 쓸 수 있다. 예를 들어 마지막 줄이 `%s %d%%`인 블록에 `.formatted("완료", 80)`을 호출하면 `완료 80%`가 된다. 끝의 `%%`는 퍼센트 문자 하나를 출력한다. 줄바꿈 없이 `%d%`로 끝내면 마지막 `%`가 완성되지 않은 서식으로 해석돼 `UnknownFormatConversionException`이 발생한다.
- SQL 값은 `PreparedStatement`로 바인딩한다. Java 21·22의 별개 프리뷰 기능인 String Templates의 세 번째 프리뷰 제안(JEP 465)은 철회됐다.
- 들여쓰기는 화면의 열 너비가 아니라 선행 공백 문자 수로 계산한다. 탭도 공백 하나와 같은 너비로 취급하므로 탭·스페이스를 섞으면 편집기에서 정렬되어 보여도 결과가 다를 수 있다. 코드 포매터(formatter)가 내용과 닫는 구분자의 상대 들여쓰기를 바꾸면 최종 문자열도 달라질 수 있다.
- 닫는 `"""`를 본문보다 왼쪽에 두면(들여쓰기 0) 원본 코드의 들여쓰기가 그대로 문자열에 포함돼 의도치 않게 공백이 섞여 들어가는 실수가 흔하다.

### 닫는 구분자와 마지막 줄바꿈

닫는 `"""`를 내용 다음 줄에 놓으면 기본적으로 직전의 줄바꿈(LF)이 문자열에 포함된다. 내용과 같은 줄에 붙이면 그 사이에 줄바꿈이 없다. 마지막 내용 줄을 `\`로 끝내 다음 줄과 이으면 닫는 구분자가 다음 줄에 있어도 LF가 빠진다.

```java
String withLf = """
    OK
    """;           // "OK\n"
String withoutLf = """
    OK""";         // "OK"
String leftPinned = """
    OK
""";
String trailingSpace = """
    OK\s
    """;
String wireLine = """
    OK\r\n\
    """;
```

결과에서 공백을 `·`, 줄바꿈을 `\n`으로 표시하면 각 문자열의 경계가 보인다.

| 값 | 보이는 결과 | 길이 |
|---|---|---:|
| `withLf` | `OK\n` | 3 |
| `withoutLf` | `OK` | 2 |
| `leftPinned` | `····OK\n` | 7 |
| `trailingSpace` | `OK·\n` | 4 |
| `wireLine` | `OK\r\n` | 4 |

`wireLine`을 UTF-8로 인코딩하면 `4F 4B 0D 0A`다. 마지막 백슬래시를 뺀 `OK\r\n` 뒤에 닫는 구분자를 다음 줄에 두면, 소스 줄바꿈에서 온 LF까지 남아 `4F 4B 0D 0A 0A`가 된다. `strip()`으로 끝을 다듬으면 줄바꿈과 함께 의도한 앞뒤 공백도 제거될 수 있다.

## 심화 Q&A

### Q. 닫는 구분자가 최종 문자열의 들여쓰기에 영향을 주는 이유는?
`leftPinned`에서는 닫는 구분자 앞에 공백이 0개라서 공통으로 걷어낼 들여쓰기도 0개다. `withLf`에서는 본문과 닫는 구분자 줄의 공백 4개가 공통 들여쓰기로 제거된다.

### Q. 줄 끝의 `\s`는 왜 공백으로 남을까?
`\s`는 줄 끝 공백을 걷어낸 다음 일반 공백 한 칸으로 바뀐다. 고정폭 텍스트처럼 값에 공백이 필요한 곳에서도 소스의 줄 끝에 공백 문자를 직접 남겨 둘 필요가 없다.

### Q. Unicode 이스케이프와 \n·\s의 결과가 다른 이유는?
`\u0020`이 만든 공백은 줄 끝 공백을 제거할 때 이미 존재한다. `\s`는 제거가 끝나야 공백이 된다. 다음 텍스트 블록은 `"OK\nOK \n"`이 된다.

```java
String spaces = """
    OK\u0020
    OK\s
    """;
```

### Q. 텍스트 블록과 일반 문자열 리터럴을 `+`로 결합할 때 주의할 점은?
공통 들여쓰기를 걷어내는 과정은 텍스트 블록 자체에만 적용된다. `withLf + "!"`는 `"OK\n!"`이고 `withoutLf + "!"`는 `"OK!"`다. 다음 조각을 같은 줄에 붙이려면 앞 문자열이 LF로 끝나는지 먼저 확인한다.

### Q. 텍스트 블록과 문자열 리터럴은 같은 객체를 가리킬 수 있는가?
최종 값이 같으면 두 표현 모두 인터닝(interning)된 같은 문자열을 가리킨다. Java 25·27에서 줄 끝을 바꿔 비교했다.

```java
final String text = """
    ABCD
    """;
System.out.println(text == "ABCD\n"); // true
System.out.println(text == "ABCD");   // false
```

닫는 구분자가 다음 줄에 있어 길이는 5다. 첫 비교가 `true`인 이유는 텍스트 블록 자체가 인터닝되기 때문이다. JShell 최상위에서는 `final`을 무시해도 이 결과가 같다.

마지막 줄에 `System.out.println(text + "!" == "ABCD\n!");`를 더해 JShell에서 실행해 보자. 전체를 중괄호로 감싸면 `text`가 상수 변수라 `true`, 최상위에 차례로 입력하면 `false`다. [[String과 String Pool#Q. 문자열을 `+`로 합치면 항상 리터럴과 같은 객체인가?|실행 중 연결한 문자열의 내용]]은 `equals()`로 비교한다.

### Q. SQL을 옮기면 캐시 키가 달라질까?
최종 `String` 값이 같으면 호출받는 코드는 리터럴 표기법을 구별할 수 없다. 텍스트 블록 자체의 런타임 추가 비용도 없다.

들여쓰기나 마지막 개행으로 SQL 텍스트가 달라지면 드라이버·DB의 캐시 키와 실행 계획 재사용에 영향을 줄 수 있다. 변환 전후 문자열과 사용 중인 캐시의 키 구성 방식을 확인한다.

## 관련 개념
- [String과 String Pool](../언어%20핵심/String과%20String%20Pool.md)
- [String 연산과 StringBuilder 최적화](../성능%20최적화/String%20연산과%20StringBuilder%20최적화.md) — 실행 중 정해지는 문자열을 `+`로 이어 붙이면 컴파일러는 어떤 코드를 만들까?

## 참고 자료

- Java SE 25 [String.formatted](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#formatted(java.lang.Object...))와 [Formatter](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html) — 퍼센트 문자 변환과 형식 지정자.
- [JLS 25 §3.10.6](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.6) — 구분자·연속 큰따옴표 이스케이프·LF 정규화·공백 제거 순서와 문자열 인터닝.
- [JDK 25 JShell.eval](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jshell/jdk/jshell/JShell.html#eval(java.lang.String)) · [JLS 25 §4.12.4](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.12.4) · [§15.29](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.29) — 최상위 선언에서 무시하는 `final`과 문자열 상수 표현식.
- [JEP 378](https://openjdk.org/jeps/378) — Java 15 정식화와 incidental whitespace.
- [JEP 465](https://openjdk.org/jeps/465) — String Templates 세 번째 preview 제안의 Withdrawn 상태.
- [Java SE 25 String.stripIndent](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#stripIndent()) — 공통 들여쓰기와 공백 문자 수를 기준으로 하는 제거.
