---
category: "Java/성능 최적화"
tags: ["java", "string", "stringbuilder", "메모리최적화", "jep280"]
updated: 2026-12-01
---

# String 연산과 StringBuilder 최적화

## 핵심 정의
로그 한 줄을 만드는 `"user=" + id`와 루프에서 `result += part`를 반복하는 코드는 모두 문자열을 연결한다. 앞의 코드는 한 번 결과를 만든다. 뒤의 코드는 다음 조각을 붙일 때마다 이미 누적한 내용도 다시 결과에 담아야 해서 입력이 길수록 복사량이 커질 수 있다.

`String`은 불변이다. 여러 조각을 모아 마지막 값만 필요하면 `StringBuilder`에 `append()`한 뒤 한 번 `toString()`을 호출한다. 상수 연결은 컴파일러가 미리 계산할 수 있고, 실행 중 필요 없는 중간 할당은 JIT가 제거할 수 있다.

## 동작 원리 / 구조

### JEP 280: Indify String Concatenation (Java 9+)
JDK 8 javac의 일반적인 비상수 문자열 연결은 `StringBuilder` 체인으로 번역되었고, JDK 9 javac부터 `invokedynamic`과 `StringConcatFactory`를 사용하는 방식이 도입됐다. 이는 언어 명세가 요구하는 유일한 번역 방식은 아니다. 컴파일 타임 상수 연결은 미리 접힐 수 있다. OpenJDK 25·27의 `javac --release 8`로 컴파일하면 비상수 연결 예제에는 `StringBuilder.append()` 호출이 들어간다. 이 클래스의 바이트코드는 새 JVM에서 실행해도 그대로다.

변수 세 개를 연결하는 같은 `a + b + c`를 OpenJDK `javac`로 컴파일하고 `javap -c`로 보면 대상 릴리스에 따라 표시가 달라진다.

| 컴파일 옵션 | 클래스 파일에서 보이는 연산 |
|---|---|
| `--release 8` | `new StringBuilder`, `append`, `toString` |
| `--release 25` | `invokedynamic` 문자열 연결 호출 지점 |

`invokedynamic`은 런타임 JDK가 기존 바이트코드를 다시 만들지 않고 문자열 연결 전략을 바꿀 수 있게 한다. OpenJDK 25·27의 `StringConcatFactory`는 인자의 수와 타입, 사이에 들어가는 상수에 따라 단순 연결 경로를 쓰거나 연결 코드를 담은 숨은 클래스(hidden class)를 생성한다.

### 반복문에서의 문제
```java
var items = java.util.List.of("A", "BC", "D");
String result = "";
for (String s : items) {
    result += s;
}
```
세 번의 `result` 값은 `"A" → "ABC" → "ABCD"`다. 매번 지금까지의 결과까지 다음 연결의 입력이 된다. 길이가 비슷한 조각을 계속 붙이면 매회 복사할 접두사가 길어져 전체 문자 복사량이 이차로 증가할 수 있다. 개별 할당 수에는 빈 문자열 처리와 JVM 최적화도 영향을 준다.

아래 코드는 같은 `items`를 가변 버퍼에 이어 붙이고 마지막에 한 번만 결과 문자열을 요청한다.

```java
StringBuilder sb = new StringBuilder();
for (String s : items) {
    sb.append(s);
}
String result = sb.toString();
```

### 컴팩트 스트링(Compact Strings, JEP 254, Java 9+)
`String`, `StringBuilder`, `StringBuffer`는 내부 저장소가 `char[]`(2바이트/문자 고정)에서 `byte[]` + 인코딩 플래그(`LATIN1` 또는 `UTF16`)로 바뀌었다. 문자열 내용이 Latin-1 범위(ISO-8859-1)에 속하면 문자당 1바이트만 사용해 내용을 저장하는 배열의 바이트 수를 UTF-16 대비 절반으로 줄인다(객체 헤더 등 전체 메모리가 정확히 절반이 되는 것은 아님). `StringBuilder.append()` 도중 Latin-1에 담을 수 없는 코드 유닛이 들어오면 내부적으로 `UTF16`으로 승격(inflate)된다.

## 실무 관점
- **단순 로그/메시지 조합은 `+`로 충분**: `"user=" + userId + ", status=" + status`처럼 반복문 밖에서 한 번 실행되는 연결은 컴파일러가 `invokedynamic`으로 처리하므로 가독성을 우선해 `+`를 쓰는 것이 낫다.
- **반복문 내부 누적은 `StringBuilder` 명시 사용이 정석**: 대량의 로그 라인 조합, CSV 생성, 긴 SQL 문자열 조립 등에서 `+=` 남용은 O(n²) 수준의 메모리/CPU 낭비로 이어질 수 있다.
- **초기 용량(capacity) 지정**: 결합될 문자열의 대략적인 총 길이를 알고 있다면 `new StringBuilder(expectedLength)`로 초기 용량을 지정해 내부 배열 재할당(growth)을 줄인다. 기본 초기 용량은 16이며, 확장 시 기존 용량의 `2배 + 2`와 필요한 최소 용량 중 큰 쪽을 기준으로 하며, 배열 최대 길이 제약도 적용된다. 용량 단위는 바이트가 아니라 UTF-16 코드 유닛이다.

### 삭제할 글자의 경계

같은 단위가 인덱스에도 적용된다. `"A😀B"`의 길이는 4이고 `new StringBuilder("A😀B").deleteCharAt(1)`은 이모지의 앞쪽 코드 유닛만 지운다. 그 위치에 짝이 없는 `U+DE00`이 남는다. 코드 포인트 하나를 지우려면 `int end = sb.offsetByCodePoints(1, 1);`로 끝 위치를 구한 뒤 `sb.delete(1, end)`를 호출한다. 원래 문자열로 시작하면 결과는 `"AB"`다.

### 로그 메시지와 문자열 재사용

- **로깅 프레임워크의 지연 평가**: `log.debug("value=" + expensiveCall())`처럼 문자열 연결 자체가 로그 레벨과 무관하게 항상 실행되는 패턴을 피하고, `log.debug("value={}", value)` 같은 파라미터화로 연결 비용을 피한다. `log.debug("value={}", expensiveCall())`도 인자 메서드는 먼저 실행하므로 계산 비용까지 피하려면 `isDebugEnabled()`로 감싸거나 SLF4J 2.x fluent API의 `addArgument(Supplier)`를 쓴다.
- **`String.intern()`과 문자열 풀(String Pool)**: 문자열 풀 관련 최적화(중복 리터럴 재사용)는 [[String과 String Pool]]에서 다룬다. `StringBuilder` 최적화와는 목적이 다르므로(메모리 중복 제거 vs 중간 객체 생성 방지) 혼동하지 않는다.
- **정규식/`split` 남용 주의**: 문자열 처리 성능 문제는 연결 연산뿐 아니라 반복문 안에서 `Pattern.compile()`을 매번 호출하거나 불필요한 `split()`을 반복하는 경우에도 흔히 발생한다. `Pattern`은 미리 컴파일해 재사용한다.

## 심화 Q&A

### Q. Java 9 이후에도 반복문 안의 `+=`가 느려질 수 있는 이유는?
결합 호출이 한 번 링크되어도 루프의 `+=`는 매번 앞서 만든 문자열을 포함한 전체 결과를 만든다. `StringBuilder` 하나에 이어 붙이면 접두 결과를 매번 별도의 `String`으로 만드는 비용을 줄인다. 내부 버퍼를 확장하거나 마지막에 `toString()`으로 결과를 만들 때는 여전히 할당이 일어날 수 있다.

### Q. 컴팩트 스트링이 적용된 이후에도 여전히 한글/이모지가 섞인 문자열은 최적화 혜택이 없는가?
그렇다. 문자열에 Latin-1 범위를 벗어나는 문자(한글, 이모지, 일부 특수문자 등)가 하나라도 포함되면 해당 문자열 전체가 `UTF16` 인코딩(코드 유닛당 2바이트, 보충 문자는 2개 코드 유닛)으로 저장된다. 한글 위주의 로그/데이터를 다루는 백엔드에서는 컴팩트 스트링의 메모리 절감 효과를 거의 기대하기 어렵고, 오히려 `StringBuilder`가 append 도중 인코딩을 승격(inflate)하는 비용이 추가로 든다는 점도 고려 대상이다.

### Q. `StringBuilder`와 `StringBuffer`의 성능 차이는 실제로 얼마나 크며, 언제 `StringBuffer`가 필요한가?
`StringBuffer`는 필요한 연산을 동기화하며, 모든 변경 메서드 선언에 synchronized가 붙어 있어야 하는 것은 아니다. OpenJDK 25의 `insert(int, int)`처럼 다른 동기화 메서드에 위임하는 경로도 있다. 단일 스레드에서 쓰는 가변 문자열에는 동기화 없는 StringBuilder를 우선 사용한다. 동기화 비용은 JIT의 락 제거(lock elision) 등 최적화와 경합에 따라 달라지므로 호출마다 고정 비용이 발생한다고 단정하지 않는다.

### Q. `String.format()`이나 `Formatter`를 대량 반복 호출하면 왜 `StringBuilder`보다 느린가?
`String.format()`은 내부적으로 포맷 문자열을 매 호출마다 파싱하고, 가변 인자(varargs) 변환이나 기본형 인자의 박싱 비용이 생길 수 있다. 배열을 직접 전달하거나 캐시된 래퍼를 쓰면 매 호출의 새 배열·래퍼 생성이 필수는 아니다. 반면 `StringBuilder.append()`는 타입별 오버로드(`append(int)`, `append(long)` 등)로 오토박싱 없이 직접 값을 문자로 변환한다. 형식 지정이 복잡하지 않은 대량 결합은 `StringBuilder`가 비용을 줄일 수 있지만, 성능 우열은 대상 JDK와 입력으로 측정해야 한다.

### Q. `StringBuilder`의 초기 용량을 지나치게 크게 잡는 것도 문제가 되는가?
초기 용량을 크게 잡으면 아직 문자열이 짧아도 저장 공간을 먼저 확보한다. `new StringBuilder(16)`의 16은 Java SE 25에서 UTF-16 코드 단위 수다. HotSpot의 컴팩트 문자열에서 라틴-1 문자만 넣다가 `한`을 추가하면 길이와 용량을 세는 단위는 그대로이고 내부 표현은 UTF-16으로 넓어질 수 있다. 따라서 요청마다 큰 초기 숫자를 지정할 때는 예상 문자 수와 실제 할당 바이트를 함께 본다.

### Q. 대용량 문자열을 여러 스레드에서 조립해야 할 때 `StringBuilder` 대신 무엇을 고려해야 하는가?
`StringBuilder` 자체는 스레드 안전하지 않으므로 공유하면 안 되고, `StringBuffer`는 동기화 오버헤드가 병목이 될 수 있다. 각 스레드가 독립적인 `StringBuilder`로 부분 결과를 만든 뒤 마지막에 병합(`Collectors.joining()` 또는 `String.join()`)하는 fork-join 스타일 접근이 일반적으로 더 확장성이 좋다. `Stream.collect(Collectors.joining())`은 내부적으로 이런 병합을 효율적으로 처리하도록 설계되어 있다.

### Q. StringBuilder.setLength(0)으로 재사용하면 큰 버퍼도 반환되는가?
A. OpenJDK 25는 길이를 줄여도 배열 용량을 유지한다. 요청별 ThreadLocal 빌더를 무제한 재사용하면 드물게 만든 큰 문자열의 버퍼가 스레드 수만큼 오래 남을 수 있다. 용량 상한을 두어 큰 인스턴스는 교체하고 재사용 효과와 보존 메모리를 함께 측정한다. 길이 초기화가 민감한 내용의 안전한 메모리 삭제를 보장하는 API도 아니다.

### Q. StringBuffer이면 여러 append를 묶은 메시지도 원자적인가?
A. 각 호출의 동기화와 호출 묶음은 다르다. `append(prefix).append(body)` 사이에 다른 스레드의 append가 끼어들 수 있다. 하나의 메시지 단위가 필요하면 그 전체를 같은 잠금으로 묶거나 스레드별로 완성한 문자열을 별도의 안전한 출력 경로로 전달한다. 또한 append/insert의 동기화는 대상 StringBuffer를 보호하며 인자로 받은 가변 CharSequence의 변경까지 막지 않는다. 공유 입력을 쓰는 쪽과 잠금 규칙을 맞추거나 불변 문자열 스냅샷을 전달해야 한다.

## 관련 개념
- [String과 String Pool](../언어%20핵심/String과%20String%20Pool.md)
- [Escape Analysis와 스칼라 치환](Escape%20Analysis와%20스칼라%20치환.md)
- [가변인자와 오토박싱](../언어%20심화/가변인자와%20오토박싱.md)

## 참고 자료

- [JEP 280](https://openjdk.org/jeps/280) — Java 9 javac의 `invokedynamic` 기반 연결.
- [OpenJDK 25 StringConcatFactory](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/lang/invoke/StringConcatFactory.java) — 인자 구조에 따른 연결 전략과 숨은 클래스 생성.
- [OpenJDK 27 StringConcatFactory](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/lang/invoke/StringConcatFactory.java) — 단순 연결 경로와 숨은 클래스 생성.
- [JEP 254](https://openjdk.org/jeps/254) — Java 9 Compact Strings와 관련 클래스 표현.
- [Java SE 25 StringBuilder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html) — 용량·성장·스레드 안전성과 append·deleteCharAt·offsetByCodePoints 계약.
- [SLF4J Manual](https://www.slf4j.org/manual.html) — 2.x fluent API Supplier 지연 인자.
- [OpenJDK jdk-25-ga AbstractStringBuilder](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/lang/AbstractStringBuilder.java) — setLength의 버퍼 유지와 Latin-1에서 UTF-16으로 내부 표현 확장.
- [Java SE 25 StringBuffer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuffer.html) — 필요한 연산의 동기화와 호출자가 보호해야 하는 입력 객체.
- [OpenJDK jdk-25+36 StringBuffer](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/lang/StringBuffer.java) — insert의 동기화 메서드 위임과 append 경로.
