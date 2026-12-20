---
category: "Java/언어 핵심"
tags: ["java", "string", "stringpool", "메모리", "불변성"]
aliases: ["문자열 풀"]
updated: 2026-12-20
---

# String과 String Pool

## 핵심 정의
Java의 `String`은 [[#Q. 문자열을 만든 뒤 원본 문자 배열을 바꾸면 풀의 값도 달라질까?|한 번 만들면 내용이 바뀌지 않는]] 불변(immutable) 문자열이다. JVM은 문자열 상수 풀(String Constant Pool)을 통해 같은 내용의 리터럴(literal)을 같은 `String` 인스턴스로 연결한다.

그렇다면 `"hello"`를 쓴 곳과 `new String("hello")`로 만든 곳도 같은 객체를 가리킬까?

## 동작 원리 / 구조

JShell에서 아래 블록을 실행하면 리터럴, 생성자, `intern()`으로 얻은 참조를 비교할 수 있다.

```java
String a = "hello";
String b = "hello";
String c = new String("hello");
String d = c.intern();

System.out.println(a == b);        // true, 풀에서 같은 참조 공유
System.out.println(a == c);        // false, c는 별도 인스턴스
System.out.println(a == d);        // true, intern()으로 풀 참조를 가져옴
System.out.println(a.equals(c));   // true, 내용 비교
```

네 대입이 끝나면 네 변수는 내용이 `hello`인 두 `String` 인스턴스를 나눠 가리킨다.

| 객체 | 그 객체를 가리키는 변수 |
|---|---|
| 풀에 있는 대표 인스턴스 | `a`, `b`, `d` |
| `new String(...)`으로 만든 인스턴스 | `c` |

`c.intern()`이 반환한 참조는 `d`에 들어간다. 그 뒤에도 `c`는 처음 생성한 객체를 계속 가리킨다.

`intern()`은 같은 내용의 대표가 있으면 그 참조를 반환한다. 대표가 아직 없으면 호출한 객체를 등록하고 반환한다. HotSpot의 인터닝된 `String` 객체는 Java 7부터 일반 힙에 저장된다. StringTable 자체와 문자열 객체의 저장 위치는 각각 다루며, 도달할 수 없게 된 문자열을 언제 정리할지는 컬렉터에 달려 있다.

## 실무 관점
- 같은 사용자 이름인지 확인할 때는 `equals()`로 내용을 비교한다. 위의 `a == b`가 참인 것은 같은 내용의 리터럴에 대한 언어 보장이다. 같은 내용을 새로 만든 `c`와 비교하면 `a.equals(c)`는 참이어도 `a == c`는 거짓이다.
- `(prefix + part).intern()`은 문자열을 먼저 연결한 뒤 대표 객체를 찾는다. [[String 연산과 StringBuilder 최적화#반복문에서의 문제|루프에서 매번 새 접두사를 만드는 비용]]은 연결하는 쪽에서 줄인다.
- `new String("same")`을 100회 호출해 그 결과를 목록에 모두 보관하면 문자열 객체가 100개이고 내용은 한 종류다. 각 호출에서 `intern()`의 반환값만 보관하면 100칸이 같은 객체를 가리킨다. 서로 다른 문자열이 100종류라면 같은 방식으로도 참조 대상이 100개다. 보관 중인 객체 수와 서로 다른 내용의 수를 비교한다.

### 저장 형식과 문자열 인덱스는 다르다

내부 저장소에 컴팩트 스트링(Compact Strings)을 사용해도 `length()`·`charAt()`·`substring()`은 UTF-16 코드 단위(code unit)를 센다. `String s = "A😀B";`에는 코드 포인트(code point)가 세 개 있지만 `s.length()`는 4다. 가운데 이모지를 표현하는 서로게이트 쌍(surrogate pair)이 두 칸을 차지한다.

```text
위치   UTF-16   코드 포인트
 0      0041     A
 1      D83D  ┐
 2      DE00  ┘  U+1F600
 3      0042     B
```

`s.substring(1, 2)`에는 쌍의 앞부분만 남는다. `int end = s.offsetByCodePoints(1, 1);`로 인덱스 1에서 코드 포인트 하나를 지나면 `end`는 3이다. `s.substring(1, end)`는 `"😀"`다. [[String 연산과 StringBuilder 최적화#삭제할 글자의 경계|같은 범위를 삭제하면]] `"AB"`가 남는다. 한 글자로 보이는 기호가 코드 포인트 여러 개로 구성될 수도 있다.

`equals()`와 `intern()`은 유니코드 정규화(Unicode normalization)를 자동으로 수행하지 않는다. `"é"`와 `"e\u0301"`은 화면에서 같아 보여도 `length()`가 각각 1과 2다. `equals()`는 `false`이고 `intern()`이 돌려준 참조도 다르다.

검색 키에서 두 표현을 같게 취급한다면 저장과 조회 양쪽에 같은 정규화 방식을 쓴다. 예를 들어 `Normalizer.normalize("e\u0301", Normalizer.Form.NFC)`는 분리된 `e`와 악센트를 `"é"`로 합쳐 `length()`가 1이 된다.

### 키 정규화와 바이트 입력 검증

인자 없는 `toLowerCase()`·`toUpperCase()`는 기본 로케일(locale)에 의존한다. 예를 들어 터키어 환경에서 `"TITLE"`을 소문자로 바꾸면 점 없는 `ı`가 들어가, 서버 로케일이 다른 경우 캐시·프로토콜 키가 달라질 수 있다. 언어와 무관한 키에 대소문자 변환이 필요하면 `Locale.ROOT`를 명시하고 입력·조회에 같은 정책을 쓴다. 사람 이름·자연어의 비교에는 해당 언어의 규칙을 적용한다.

Java 26의 `equalsFoldCase()`와 `compareToFoldCase()`는 로케일과 독립적인 Unicode 전체 대소문자 접기(case folding)를 적용한다. 예를 들어 `"Fuß".equalsFoldCase("FUSS")`는 `true`, `equalsIgnoreCase()`로 같은 값을 비교하면 `false`다. NFC로 합성 문자를 맞추는 정규화는 별도로 적용한다.

`new String(bytes, StandardCharsets.UTF_8)`은 잘못된 UTF-8 바이트를 대체 문자로 바꾼다. 그런 입력을 거부하려면 `CharsetDecoder`의 `onMalformedInput`을 `REPORT`로 설정한다. 문법상 유효해도 해당 문자셋에서 대응하지 못하는 입력에는 `onUnmappableCharacter` 정책을 쓴다.

반대로 `getBytes(Charset)`은 잘못된 문자 시퀀스나 출력 문자셋에 없는 문자를 대체 바이트로 바꾼다. 위 `s.substring(1, 2)`에는 짝이 없는 서로게이트가 남아 있다. JBR 25와 Oracle JDK 27에서 이 조각을 `getBytes(StandardCharsets.UTF_8)`로 변환하면 실제 `"?"`를 보냈을 때와 같은 `3F` 한 바이트가 됐다.

전송 전에 손실을 잡으려면 `StandardCharsets.UTF_8.newEncoder()`로 만든 인코더에 `CharBuffer.wrap(s.substring(1, 2))`를 넘겨 `encode()`한다. 기본 오류 정책이 `REPORT`이므로 `MalformedInputException`이 발생한다.

## 심화 Q&A

### Q. `new String("a") == "a"`가 왜 `false`인가?
`new String("a")`는 인터닝된 `"a"`와 내용만 같은 새 객체다. 참조의 `==`는 같은 객체인지 검사하므로 `false`다.

### Q. 문자열을 `+`로 합치면 항상 리터럴과 같은 객체인가?
두 피연산자가 상수 표현식이면 `"a" + "b"`의 결과와 리터럴 `"ab"`는 같은 객체다. 왼쪽이 변수여도 이 조건을 만족할까? JShell에서 바깥 중괄호까지 함께 입력해 두 변수를 블록 안에 선언한다.

```java
{
    final String fixed = "a";
    String part = "a";
    System.out.println((fixed + "b") == "ab"); // true
    System.out.println((part + "b") == "ab");  // false
}
```

`fixed`는 상수 변수이므로 컴파일러가 두 값을 미리 합친다(상수 폴딩, constant folding). `part`는 재대입하지 않아도 상수 변수가 아니다. 실행 중 연결한 결과는 새 문자열이고 두 경우 모두 `"ab"`와 `equals()`로 비교하면 `true`다.

JShell 21·25·27에서 중괄호를 빼고 한 줄씩 입력하면 두 번 모두 `false`가 나온다. JShell이 최상위 변수 선언의 `final`을 무시해 `fixed`도 상수 변수가 되지 않기 때문이다.

### Q. 인터닝한 문자열은 어느 메모리에 쌓일까?
HotSpot은 Java 7부터 인터닝된 `String` 객체를 일반 힙에 둔다. 과거에는 고유 문자열을 대량으로 인터닝할 때 PermGen의 크기 제한(`-XX:MaxPermSize`)을 확인했다. 지금은 참조가 남아 있는 문자열이 일반 힙을 얼마나 차지하는지, GC 부담이 커지는지 확인한다.

### Q. Compact Strings는 어떤 문제를 해결하는가?
HotSpot의 Compact Strings(Java 9+)는 문자열 전체가 Latin-1 범위에 들면 내부 `byte[]`에 코드 단위당 1바이트만 쓴다. HotSpot 25·27에서 `length()`가 2인 두 문자열을 비교했다. 크기는 헤더를 제외한 배열의 내용만 센다.

- `"AB"`는 2바이트다.
- `"A한"`은 한 글자가 범위를 벗어나 UTF-16 코드 단위 두 개에 4바이트를 쓴다.

`-XX:-CompactStrings`로 최적화를 끄면 두 문자열 모두 4바이트다.

### Q. `String`이 불변으로 설계된 이유와 String Pool의 관계는?
문자열이 가변이었다면 풀에서 같은 인스턴스를 얻은 모든 호출자가 한쪽의 변경을 보게 된다. 불변 문자열은 안전하게 공유할 수 있고 `HashMap`에 넣은 이후에도 내용 기반 동등성과 해시값이 유지된다.

`String.hashCode()`의 API 계약은 해시값의 계산식이다. OpenJDK 25·27은 계산한 해시를 내부에 기록해 재사용하며, 결과가 0일 때는 계산을 마쳤음을 별도로 표시한다. 아직 기록되지 않은 값을 여러 스레드가 동시에 읽으면 각자 계산할 수 있다. 계산에 사용하는 문자열 내용이 불변이므로 해시값은 같다.

### Q. 문자열을 만든 뒤 원본 문자 배열을 바꾸면 풀의 값도 달라질까?
`new String(char[])`은 생성 시점에 문자를 복사한다. 처음 예제의 `a`가 가리키는 `"hello"`로 배열을 만들고, 배열의 첫 글자만 대문자로 바꿔 보자.

```java
char[] letters = a.toCharArray();
String copy = new String(letters);
letters[0] = 'H';
```

| 확인할 식 | 결과 |
|---|---|
| `new String(letters)` | `"Hello"` |
| `copy.equals(a)` | `true` |
| `copy == a` | `false` |
| `copy.intern() == a` | `true` |

배열을 바꾼 뒤 새로 만든 문자열만 `"Hello"`다. `copy`에 남은 값은 여전히 `"hello"`여서 `intern()`은 `a`와 같은 참조를 돌려준다.

### Q. 클래스 로더가 달라도 리터럴은 같을까?
같은 JVM에서 **내용이 같은 문자열 리터럴**은 로더가 달라도 인터닝된 같은 객체를 가리킨다. 두 로더가 `State.class`를 각자 정의하고 그 안에 `PAID` 상수와 `return "PAID";`인 메서드가 있다고 하자.

- 두 메서드의 **문자열 반환값**을 `==`로 비교하면 `true`다.
- 두 클래스의 **enum 상수**를 `==`로 비교하면 `false`다. [[JVM 구조와 클래스 로더#Q. 이름이 같은 클래스인데 왜 캐스팅이 실패할까?|정의 로더가 다른 두 클래스]]의 상수이기 때문이다.

## 관련 개념
- [불변 객체](불변%20객체.md)
- [equals와 hashCode](equals와%20hashCode.md)
- [Java NIO](../예외%20처리와%20IO/Java%20NIO.md) — UTF-8로 인코딩한 `가`의 앞 두 바이트만 있다. 다음 입력을 기다릴 때와 파일이 끝났을 때의 결과를 비교한다.

## 참고 자료

### 문자열 공유와 참조 비교

- [Java SE 25 String](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html) — 문자 배열 생성자의 복사, UTF-16·code point·equals·intern·불변성·hashCode와 로케일·문자셋 변환.
- [JLS 25 문자열 리터럴](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5) — 인터닝과 상수 표현식.
- [JLS 25 §15.21.3](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.3) — 객체 참조의 `==` 비교 기준.
- [JLS 25 §15.18.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.1) — 상수 표현식 여부에 따른 문자열 연결의 새 객체 생성.
- [JDK 25 JShell.eval](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jshell/jdk/jshell/JShell.html#eval(java.lang.String)) — 최상위 선언에서 무시되는 `final` 등 수식어.
- [JDK 7 기능 변경](https://www.oracle.com/java/technologies/javase/jdk7-relnotes.html) — 인터닝한 문자열 객체의 할당 위치가 PermGen에서 일반 힙으로 바뀐 시점.
- [JEP 280](https://openjdk.org/jeps/280) — Java 9+ 문자열 연결.

### 저장 형식과 해시 계산

- [JEP 254](https://openjdk.org/jeps/254) — Java 9 Compact Strings.
- [OpenJDK 25 String 구현](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/lang/String.java#L2421-L2441) — `hashCode()`의 0 결과 표시와 동시 호출의 내부 계산.
- [Java SE 27 String.equalsFoldCase](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html#equalsFoldCase(java.lang.String)) — Java 26부터 지원하는 Unicode 전체 case folding과 단순 대소문자 비교의 차이.

### 정규화와 잘못된 입력 처리

- [Java SE 25 Normalizer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/Normalizer.html) · [정규화 형식](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/Normalizer.Form.html) — Unicode NFC 등 문자열 정규화.
- [Java SE 25 CharsetDecoder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/CharsetDecoder.html) — malformed/unmappable 입력과 REPORT 정책(기본 오류 정책도 REPORT).
- [Java SE 25 CharsetEncoder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/CharsetEncoder.html) — 표현 불가능한 문자의 대체·오류 보고.
