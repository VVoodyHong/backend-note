---
category: "Java/성능 최적화"
tags: ["java", "string", "stringbuilder", "메모리최적화", "jep280"]
updated: 2026-12-20
---

# String 연산과 StringBuilder 최적화

## 핵심 정의
로그 한 줄의 `"user=" + id`는 결과를 한 번 만든다. 루프에서 `result += part`를 반복하면 [[#JEP 280: Indify String Concatenation (Java 9+)|다음 조각을 붙일 때마다]] 누적한 내용도 결과에 다시 담는다. 입력이 길수록 복사량이 커질 수 있다.

`String`은 불변이다. 여러 조각을 모아 마지막 값만 필요하면 `StringBuilder`에 `append()`한 뒤 한 번 `toString()`을 호출한다. 상수 연결은 `javac`가 미리 계산할 수 있고, 실행 중 필요 없는 중간 할당은 JIT 컴파일러가 제거할 수 있다.

## 동작 원리 / 구조

### 반복문에서의 문제

기본 JShell에서 `"A"`, `"BC"`, `"D"`를 이어 붙인다. 최종 문자열은 `"ABCD"`다. 그전까지 각 반복에서 만들어진 문자열은 얼마나 길까?

```java
var items = java.util.List.of("A", "BC", "D");
String result = "";
for (String s : items) {
    result += s;
}
```
```text
이전 결과   조각    새 결과   길이
""        + "A"  → "A"      1
"A"       + "BC" → "ABC"    3
"ABC"     + "D"  → "ABCD"   4
```

길이는 `String.length()`가 세는 [[String과 String Pool#저장 형식과 문자열 인덱스는 다르다|UTF-16 코드 단위 수]]다. 최종 길이는 4지만 세 결과의 길이 합은 `1 + 3 + 4 = 8`이다. 첫 글자 `A`는 세 결과에 모두 들어간다.

길이 1인 조각을 `n`번 붙이면 기존 접두사의 길이는 `0, 1, …, n - 1`이다. 매번 접두사를 복사한다면 이 부분만 `n(n - 1) / 2`칸이므로 복사량은 Θ(n²)이다. 실제 힙 할당량에는 빈 문자열 처리와 JVM 최적화도 영향을 준다.

같은 JShell 세션에서 이번에는 `items`를 가변 버퍼에 붙이고 마지막에 한 번만 결과 문자열을 만든다.

```java
StringBuilder sb = new StringBuilder();
for (String s : items) {
    sb.append(s);
}
String built = sb.toString();
```

`result.equals(built)`를 실행하면 `true`다. 버퍼는 용량이 충분한 동안 기존 접두사를 그대로 두고 다음 조각만 끝에 쓴다. OpenJDK 25·27에서 `new StringBuilder(0)`에 `'A'`를 한 글자씩 추가하면 용량이 `0 → 2 → 6 → 14 → 30`으로 커진다. 이렇게 확장하면 이전 내용의 복사까지 합쳐도 `n`글자를 모으는 비용은 O(n)이다.

`+`를 `append()`로 바꿀 때는 인자의 타입도 본다. `char[] letters = {'B', 'C'};`로 비교해 보자.

- `"A" + letters`는 배열 객체를 문자열로 바꿔 `A[C@…`처럼 보인다.
- `new StringBuilder("A").append(letters)`는 `append(char[])`가 문자 두 개를 읽어 `ABC`가 된다.
- 같은 배열을 `Object` 변수로 넘기면 `append(Object)`가 선택돼 다시 `A[C@…` 형태가 나온다.

### JEP 280: Indify String Concatenation (Java 9+)
앞 예제의 세 조각 `"A"`, `"BC"`, `"D"`를 매개변수 `a`, `b`, `c`로 받아 `a + b + c`를 반환한다. 결과는 같은 `"ABCD"`다. OpenJDK 25·27의 `javac`로 이 식을 컴파일하고 `javap -c`로 확인했다.

| 컴파일 옵션 | 클래스 파일에서 보이는 연산 |
|---|---|
| `--release 8` | `new StringBuilder`, `append`, `toString` |
| `--release 25` | `invokedynamic` 문자열 연결 호출 지점 |

`--release 25`의 `a + b + c`는 한 호출에 세 조각을 넘긴다. 같은 옵션으로 컴파일한 앞 루프의 `result += s`도 `invokedynamic` 호출 지점은 한 곳이다. 루프는 조각마다 그 지점을 실행해 이전 문자열에 한 조각씩 세 번 붙인다.

JDK 8 javac는 비상수 연결을 일반적으로 `StringBuilder` 체인으로 번역했고, JDK 9 javac에서 `invokedynamic`과 `StringConcatFactory`를 쓰기 시작했다. 실행 JVM을 바꿔도 기존 클래스 파일의 바이트코드는 그대로다. 언어 명세는 번역 방식을 고정하지 않으며 상수 연결은 미리 계산될 수 있다.

`invokedynamic`을 쓰면 같은 바이트코드를 실행해도 JDK에 따라 문자열 연결 전략이 달라질 수 있다. OpenJDK 25·27의 `StringConcatFactory`는 인자 수와 타입, 인자 사이의 상수를 본다. 이 조합에 따라 단순 연결 경로를 쓰거나 연결 코드를 담은 숨은 클래스(hidden class)를 만든다.

### 컴팩트 스트링(Compact Strings, JEP 254, Java 9+)
Java 9부터 `String`, `StringBuilder`, `StringBuffer`는 내부 저장소로 `byte[]`와 인코딩 표시를 사용한다. 컴팩트 스트링이 켜져 있고 내용 전체가 Latin-1 범위면 코드 유닛당 1바이트를 쓴다. UTF-16으로 표현할 때보다 내용에 필요한 바이트 수가 절반이지만 객체 헤더나 여유 공간도 따로 있다.

`StringBuilder.append()`가 Latin-1에 들어가지 않는 값을 만나면 내부 표현을 `UTF16`으로 바꾼다. 표현이 바뀌어도 `length()`와 인덱스를 세는 기준은 같다.

## 실무 관점
- **한 번 만드는 메시지** — `"user=" + userId + ", status=" + status`처럼 한 줄에서 조각을 모두 알 수 있으면 `+`로 순서를 드러낸다. `userId`와 `status`를 리터럴 `42`와 `200`으로 바꾸면 위 두 컴파일 옵션 모두 `ldc`로 완성된 문자열 `"user=42, status=200"`을 읽었다.
- **마지막에 한 번만 쓰는 누적 결과** — CSV 여러 행을 한 문자열로 만들 때는 반복문 밖에 빌더 하나를 둔다. 반복마다 `toString()`을 부르면 매번 그때까지의 내용으로 문자열을 만든다.
- **초기 용량** — 기본 생성자의 용량은 16이다. 총길이를 예측할 수 있으면 `new StringBuilder(expectedLength)`에 UTF-16 코드 단위 수를 넘겨 재할당을 줄인다. `ensureCapacity()`는 확장이 필요할 때 기존 용량의 두 배에 2를 더한 값과 필요한 최소 용량 중 큰 쪽을 기준으로 한다. 배열의 최대 길이 제약도 적용된다.

### 삭제할 글자의 경계

문자열 `"A😀B"`에서 이모지만 지우려고 한다. [[String과 String Pool#저장 형식과 문자열 인덱스는 다르다|인덱스별 UTF-16 코드 유닛]]에서 보듯 이모지는 두 자리를 차지한다. `deleteCharAt(1)`은 앞자리만 지워 짝이 없는 `DE00`을 남긴다. 원래 문자열에서 다시 시작해 코드 포인트 하나의 끝을 찾으면 `[1, 3)`을 지울 수 있다. Java 10 이상 JShell에서 확인한다.

```java
var emoji = new StringBuilder("A😀B");
int end = emoji.offsetByCodePoints(1, 1); // 3
emoji.delete(1, end);                    // AB
```

### 로그 메시지와 문자열 재사용

- SLF4J에서 `log.debug("value={}", value)`는 문자열 조립을 미룬다. `value` 자리에 `expensiveCall()`을 직접 넣으면 그 메서드는 로그 수준과 무관하게 먼저 실행된다. 계산까지 미루려면 `isDebugEnabled()`로 감싸거나 SLF4J 2.x의 `addArgument(Supplier)`를 쓴다.
- `intern()`은 이미 만든 문자열과 같은 내용의 대표 객체를 찾는다. [[String과 String Pool#동작 원리 / 구조|반환된 참조를 보관할 때]] 여러 변수가 같은 객체를 가리킬 수 있다. 앞의 반복에서 접두사를 만드는 비용은 이미 발생했다.
- 정규식이 고정돼 있고 프로파일에서 컴파일 비용이 크다면 `Pattern.compile()`로 만든 패턴을 반복문 밖에서 재사용한다.

## 심화 Q&A

### Q. Java 9 이후에도 반복문 안의 `+=`가 느려질 수 있는 이유는?
결합 호출이 한 번 링크되어도 루프의 `+=`는 매번 앞서 만든 문자열을 포함한 전체 결과를 만든다. `StringBuilder` 하나에 이어 붙이면 접두 결과를 매번 별도의 `String`으로 만드는 비용을 줄인다. 내부 버퍼를 확장하거나 마지막에 `toString()`으로 결과를 만들 때는 여전히 할당이 일어날 수 있다.

### Q. 영문에 한글 한 글자만 넣어도 내부 표현이 바뀌는가?
Compact Strings가 켜진 HotSpot에서는 한글처럼 Latin-1 범위를 벗어나는 문자가 하나만 있어도 그 문자열 전체를 `UTF16` 형식으로 저장한다. 코드 단위당 2바이트이며 보충 문자는 코드 단위 두 개를 쓴다. `StringBuilder`에 이런 문자를 처음 추가할 때는 기존 Latin-1 내용까지 확장하는 비용이 들 수 있다.

### Q. `StringBuffer`의 동기화 비용은 호출마다 같은가?
동기화 비용은 실제 경합과 JIT의 락 제거(lock elision) 여부에 따라 달라진다. OpenJDK 25의 `StringBuffer.insert(int, int)`처럼 다른 동기화 메서드에 위임하는 경로도 있다. 선언의 `synchronized`만 세면 이런 경로를 놓친다.

한 스레드에서만 조립할 문자열에는 동기화가 없는 `StringBuilder`를 우선 검토한다.

### Q. 숫자에 `String.format()`을 쓰는 비용은?
`String.format("%d", n)`처럼 `int n`을 넣으면 형식 문자열 해석과 박싱, 가변 인수 배열 구성 비용이 들 수 있다. OpenJDK 25의 `Formatter`는 `format()`에서 형식 문자열을 파싱한다. 기존 배열이나 캐시된 래퍼를 쓰면 새 배열·래퍼를 매번 만들 필요는 없다.

`StringBuilder.append(int)`는 기본형을 그대로 받아 문자로 바꾼다. 자릿수나 지역별 형식이 필요 없는 대량 결합이라면 같은 입력과 출력 조건에서 두 방법의 비용을 측정한다.

### Q. `StringBuilder`의 초기 용량을 지나치게 크게 잡는 것도 문제가 되는가?
초기 용량이 크면 짧은 결과에도 큰 배열을 먼저 확보한다. Java SE 25에서 `new StringBuilder(16)`의 16은 UTF-16 코드 단위 수다.

HotSpot의 컴팩트 문자열에서 라틴-1 문자만 넣다가 `한`을 추가하면 내부 표현이 UTF-16으로 넓어질 수 있다. 길이와 용량을 세는 단위는 그대로라서 예상 문자 수와 실제 할당 바이트를 함께 본다.

### Q. 여러 스레드가 만든 문자열을 입력 순서대로 모으려면?
작업마다 별도 `StringBuilder`로 조립하고 각 결과를 입력 순서로 모은 뒤 `String.join()`으로 합친다. 예를 들어 `A`와 `BC`를 만드는 작업에서 `BC`가 먼저 끝났어도 첫 결과에 `A`, 둘째에 `BC`를 두면 구분자 없이 합친 값은 `ABC`다.

순서가 정해진 스트림에서는 `Collectors.joining()`으로 합칠 수 있다. 하나의 `StringBuffer`에 작업자가 직접 추가하면 동기화하더라도 입력 순서까지 정해지지는 않는다.

### Q. StringBuilder.setLength(0)으로 재사용하면 큰 버퍼도 반환되는가?
OpenJDK 25·27의 `setLength(0)`은 기존 배열을 유지한다. JBR 25와 Oracle JDK 27에서 `new StringBuilder(16)` 두 개에 첫 예제의 `ABCD`를 넣었다. 한쪽은 `ABCD`를 넣기 전에 `한`을 담았다가 `setLength(0)`으로 비웠다.

`trimToSize()` 뒤에도 두 빌더의 내용과 길이 4는 같았고 `capacity()`는 16에서 4로 줄었다. 다음은 Compact Strings가 켜진 기본 설정에서 읽은 내부 바이트 배열의 길이다.

| `ABCD` 이전 입력 | 빌더 배열 (축소 전 → 후) | 결과 문자열 배열 |
|---|---:|---:|
| 없음 | 16 B → 4 B | 4 B |
| `한`을 넣었다가 비움 | 32 B → 8 B | 4 B |

`한`에 맞춰 UTF-16으로 확장된 빌더는 배열을 줄인 뒤에도 그 인코딩을 사용했다. `toString()`은 현재 내용인 `ABCD`를 Latin-1로 담은 별도 문자열을 만들었다. `-XX:-CompactStrings`에서는 두 빌더의 배열이 모두 32 B에서 8 B로 줄었고, 결과 배열은 8 B였다. 이 크기와 용량 변화는 위 JVM에서 관찰한 값이다.

ThreadLocal로 빌더를 재사용하면 워커마다 큰 배열이 오래 남을 수 있다. 이 구현에서 배열 바이트 예산으로 교체 상한을 잡을 때는 `capacity()`에 코드 단위당 최대 2 B를 곱한다. 재사용 정책의 효과는 할당량과 보존 메모리를 함께 측정한다. 길이 초기화가 민감한 내용의 안전한 메모리 삭제를 보장하는 API도 아니다. [[힙덤프와 스레드덤프 분석#힙덤프 분석 개념|힙덤프에서 객체와 배열의 보유 크기를 읽는 법]]

### Q. `StringBuffer`에서 `append()` 두 번도 한꺼번에 처리되는가?
`append(prefix).append(body)` 사이에 다른 스레드의 `append()`가 끼어들 수 있다. 메시지 단위로 처리하려면 전체를 같은 잠금으로 묶거나 완성한 문자열을 안전한 출력 경로에 전달한다.

`append()`와 `insert()`의 동기화 범위는 대상 `StringBuffer`다. 인자로 받은 가변 `CharSequence`를 다른 스레드가 바꿀 수 있으므로 입력을 수정하는 쪽과 잠금 규칙을 맞추거나 불변 문자열로 복사해 전달한다.

## 관련 개념
- [String과 String Pool](../언어%20핵심/String과%20String%20Pool.md)
- [Escape Analysis와 스칼라 치환](Escape%20Analysis와%20스칼라%20치환.md)
- [가변인자와 오토박싱](../언어%20심화/가변인자와%20오토박싱.md)

## 참고 자료

### 문자열 변환과 연결

- [JLS 25 §5.1.11](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.11) — 문자열 연결에서 배열 참조의 문자열 변환.
- [JLS 25 §15.18.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1) — 상수 표현식과 실행 중 연결의 구분.
- [JEP 280](https://openjdk.org/jeps/280) — Java 9 javac의 `invokedynamic` 기반 연결.
- [OpenJDK 25 StringConcatFactory](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/lang/invoke/StringConcatFactory.java) — 인자 구조에 따른 연결 전략과 숨은 클래스 생성.
- [OpenJDK 27 StringConcatFactory](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/lang/invoke/StringConcatFactory.java) — 단순 연결 경로와 숨은 클래스 생성.

### 빌더의 용량과 인코딩

- [JEP 254](https://openjdk.org/jeps/254) — Java 9 Compact Strings와 관련 클래스 표현.
- [Java SE 25 StringBuilder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html) — 용량·성장·스레드 안전성과 append·deleteCharAt·offsetByCodePoints 계약, `trimToSize()`의 저장 공간 축소 시도.
- [OpenJDK 25 AbstractStringBuilder](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/lang/AbstractStringBuilder.java)와 [OpenJDK 27 trimToSize](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/lang/AbstractStringBuilder.java#L358-L363) — setLength의 버퍼 유지, 내부 표현 확장, 현재 인코딩에 맞춘 배열 축소.
- [OpenJDK 25 String 소스](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/lang/String.java#L4858-L4874) · [OpenJDK 27 String 소스](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/lang/String.java#L5233-L5249) — `String(AbstractStringBuilder, Void)`의 복사와 Latin-1 압축 경로.

### 로깅, 동기화와 결과 조립

- [SLF4J Manual](https://www.slf4j.org/manual.html) — 2.x fluent API Supplier 지연 인자.
- [Java SE 25 StringBuffer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuffer.html) — 필요한 연산의 동기화와 호출자가 보호해야 하는 입력 객체.
- [OpenJDK jdk-25+36 StringBuffer](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/lang/StringBuffer.java) — insert의 동기화 메서드 위임과 append 경로.
- [OpenJDK 25 Formatter](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/Formatter.java#L2736-L2745) — `format()`의 형식 문자열 파싱.
- [Java SE 25 Collectors.joining](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html#joining()) — 스트림의 원소 순서대로 문자열 결합.
