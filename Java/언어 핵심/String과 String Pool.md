---
category: "Java/언어 핵심"
tags: ["java", "string", "stringpool", "메모리", "불변성"]
updated: 2026-12-01
---

# String과 String Pool

## 핵심 정의
Java의 `String`은 한번 만들어지면 내용이 바뀌지 않는 불변(immutable) 문자열이다. 같은 객체를 여러 곳에서 읽어도 한쪽에서 내용을 바꾸는 일이 없으므로 문자열 리터럴(literal)을 공유할 수 있다.

JVM은 문자열 상수 풀(String Constant Pool)을 이용해 같은 내용의 리터럴을 같은 `String` 인스턴스로 연결한다. 예를 들어 코드 여러 곳의 `"hello"`가 하나의 객체를 공유하므로 중복 객체를 만들지 않아도 된다.

## 동작 원리 / 구조
- 리터럴로 생성한 문자열(`String s = "abc"`)은 String Pool을 먼저 조회해 동일한 값이 있으면 그 참조를 재사용하고, 없으면 새로 만들어 풀에 등록한다.
- `new String("abc")`는 리터럴과 구별되는 새 `String` 인스턴스를 만든다. intern()은 같은 내용의 기존 대표가 있으면 그것을 반환하고 없을 때만 현재 인스턴스를 등록하므로 반환값을 사용해야 한다. 생성자 인자인 리터럴 자체는 별도로 인터닝된다.
- HotSpot의 인터닝된 String 객체는 Java 7부터 일반 힙에 저장된다. StringTable이라는 관리 테이블 자체와 문자열 객체의 저장 위치는 구분하며, 도달 불가능한 문자열의 정리 시점은 컬렉터에 달려 있어 Full GC로 한정하지 않는다.
- HotSpot의 **Compact Strings**(Java 9+)는 문자열 전체가 Latin-1로 표현되면 내부 `byte[]`에 코드 단위당 1바이트로 저장한다. 한 글자라도 범위를 벗어나면 같은 배열 형식에 UTF-16 코드 단위당 2바이트로 저장한다.

```java
String a = "hello";
String b = "hello";
String c = new String("hello");
String d = c.intern();

System.out.println(a == b);        // true, 풀에서 같은 참조 공유
System.out.println(a == c);        // false, c는 heap의 새 인스턴스
System.out.println(a == d);        // true, intern()으로 풀 참조를 가져옴
System.out.println(a.equals(c));   // true, 내용 비교
```

네 대입이 끝나면 네 변수는 내용이 `hello`인 두 `String` 인스턴스를 나눠 가리킨다.

| 객체 | 그 객체를 가리키는 변수 |
|---|---|
| 풀에 있는 대표 인스턴스 | `a`, `b`, `d` |
| `new String(...)`으로 만든 인스턴스 | `c` |

`c.intern()`이 반환한 참조는 `d`에 들어간다. 그 뒤에도 `c`는 처음 생성한 객체를 계속 가리킨다.

## 실무 관점
- 같은 사용자 이름인지 확인할 때는 `equals()`로 내용을 비교한다. 위의 `a == b`가 참인 것은 같은 내용의 리터럴에 대한 언어 보장이다. 같은 내용을 새로 만든 `c`와 비교하면 `a.equals(c)`는 참이어도 `a == c`는 거짓이다.
- 길이 1인 조각을 반복해서 붙여 접두부를 매번 복사하면 `n`번의 누적 복사 비용은 Θ(n²)이다. 한 표현식에서 `a + b + c`를 계산하는 경우와 루프를 돌며 결과를 다시 붙이는 경우는 [[String 연산과 StringBuilder 최적화]]에서 비교한다.
- `intern()`을 과도하게 호출하면 String Pool이 비대해져 오히려 GC 부담이 늘 수 있다. 대량의 동적 문자열(예: 사용자 입력, 외부 데이터)을 무분별하게 `intern()`하는 것은 지양한다.
- 로그, 캐시 키 등에서 동일 문자열이 매우 자주 반복 생성되는 경우에만 제한적으로 `intern()`이나 자체 캐시를 고려한다.
- `String.format()`, 정규식 컴파일(`Pattern.compile`)은 비용이 크므로 반복 호출 경로(hot path)에서는 미리 컴파일하거나 대안(문자열 결합, 수동 파싱)을 검토한다.

### 저장 형식과 문자열 인덱스는 다르다

Compact Strings가 내부 저장 공간을 줄여도 `length()`·`charAt`·`substring`의 인덱스는 UTF-16 코드 단위(code unit) 기준이다. 예를 들어 보조 문자 하나인 `"😀"`는 길이가 2이고 코드 포인트(code point)는 1개다. `substring(0, 1)`로 자르면 서로게이트 쌍(surrogate pair)의 절반만 남길 수 있다. 코드 포인트 경계가 필요한 처리는 `codePoints`·`offsetByCodePoints` 등을 사용하고, 사용자에게 보이는 글자 수와도 무조건 같다고 보지 않는다.

`equals`와 `intern`은 유니코드 정규화(Unicode normalization)를 자동 수행하지 않는다. 합성된 `é`와 `e` 뒤에 결합 악센트를 붙인 문자열은 화면상 같아 보여도 서로 다른 코드 단위 열이어서 동등하지 않고 서로 다른 intern 대표를 갖는다. 검색 키 등의 도메인에서 정규화가 필요하면 `Normalizer`의 NFC 등 정책을 입력·조회 양쪽에 명시적으로 적용한다.

### 키 정규화와 바이트 입력 검증

인자 없는 `toLowerCase()`·`toUpperCase()`는 기본 로케일(locale)에 의존한다. 예를 들어 터키어 환경에서 `"TITLE"`을 소문자로 바꾸면 점 없는 `ı`가 들어가, 서버 로케일이 다른 경우 캐시·프로토콜 키가 달라질 수 있다. 언어와 무관한 키에 대소문자 변환이 필요하면 `Locale.ROOT`를 명시하고 입력·조회에 같은 정책을 쓴다. 사람 이름·자연어의 비교에는 해당 언어의 규칙을 적용한다.

Java 26의 `equalsFoldCase()`와 `compareToFoldCase()`는 로케일과 독립적인 Unicode 전체 대소문자 접기(case folding)를 적용한다. 예를 들어 `"Fuß".equalsFoldCase("FUSS")`는 `true`, `equalsIgnoreCase()`로 같은 값을 비교하면 `false`다. NFC로 합성 문자를 맞추는 정규화는 별도로 적용한다.

`new String(bytes, StandardCharsets.UTF_8)`은 잘못된 UTF-8 바이트를 대체 문자로 바꾼다. 그런 입력을 거부하려면 `CharsetDecoder`의 `onMalformedInput`을 `REPORT`로 설정한다. 문법상 유효해도 해당 문자셋에서 대응하지 못하는 입력에는 `onUnmappableCharacter` 정책을 쓴다.

반대로 `getBytes(Charset)`은 잘못된 문자 시퀀스나 출력 문자셋에 없는 문자를 대체 바이트로 바꾼다. 변환 손실을 호출자가 알아야 한다면 `CharsetEncoder`의 해당 정책을 `REPORT`로 설정한다.

## 심화 Q&A

### Q. `new String("a") == "a"`가 왜 `false`인가?
리터럴 `"a"`는 인터닝된 문자열을 가리킨다. `new String("a")`의 결과는 내용이 같은 새 객체다. 참조의 `==`는 같은 객체인지 검사하므로 결과는 `false`다.

### Q. 두 문자열을 `+`로 합친 결과(`"a" + "b"`)와 컴파일 타임 상수 결합은 String Pool 관점에서 어떻게 다른가?
`"a" + "b"`처럼 모두 컴파일 타임 상수(compile-time constant)로 구성된 표현식은 컴파일러가 상수 폴딩(constant folding)을 적용해 `"ab"`라는 리터럴로 취급하고 풀에 등록한다. 반면 상수 변수가 아닌 값을 포함한 s1 + s2는 런타임 연결로 처리되어 heap에 새 인스턴스가 생기며 풀에 자동 등록되지 않는다.

### Q. String Pool이 PermGen에서 Heap으로 이동한 것이 실무에 어떤 영향을 주는가?
Java 7 이전에는 PermGen 크기 제한(`-XX:MaxPermSize`) 때문에 대량의 `intern()` 호출이 `OutOfMemoryError: PermGen space`를 유발하는 경우가 있었다. Heap으로 이동한 뒤로는 일반 힙의 회수 대상이 되어 참조가 끊긴 풀 문자열이 회수될 수 있고, 메모리 관리가 유연해졌다. 다만 여전히 대량의 고유 문자열을 `intern()`하면 heap 사용량 증가와 GC 부담으로 이어질 수 있다.

### Q. Compact Strings는 어떤 문제를 해결하는가?
같은 길이 2인 문자열을 비교해 보자. Compact Strings가 켜진 HotSpot에서 `"AB"`는 내부 내용 배열에 2바이트를 쓰고 `"A한"`은 4바이트를 쓴다. 뒤의 문자열은 한 글자가 Latin-1 범위를 벗어나 두 코드 단위를 모두 UTF-16으로 저장한다. 두 문자열의 `length()`는 모두 2이다. 여기서 센 것은 내용 배열의 데이터만이며 객체 헤더와 배열 헤더는 별도다.

### Q. `String`이 불변으로 설계된 이유와 String Pool의 관계는?
문자열이 가변이었다면 여러 참조가 같은 풀 인스턴스를 공유하는 구조에서 한 참조의 변경이 다른 모든 참조에 영향을 미쳐 심각한 부작용이 발생한다. 불변성은 String Pool을 통한 참조 공유를 안전하게 만드는 전제 조건이며, 동시에 해시코드 캐싱(`String`은 `hashCode()`를 최초 계산 후 캐싱), 스레드 안전성, `HashMap` 키로서의 신뢰성도 함께 확보해준다.

### Q. 대량의 문자열 결합 시 `+` 연산자 대신 `StringBuilder`를 써야 하는 이유를 성능 관점에서 설명하면?
길이가 1인 조각을 `n`번 연결하면 매 반복에서 유지하는 접두부 길이가 0, 1, 2, …로 늘어난다. 매번 접두부를 복사하는 구현에서 누적 복사 비용은 Θ(n²)이다. `StringBuilder`는 같은 가변 버퍼의 끝에 조각을 추가하고 필요할 때만 확장하므로 이 예에서 전체 비용은 상각 O(n)이다. 한 표현식의 연결과 반복 연결 비용은 [[String 연산과 StringBuilder 최적화]]에서 이어서 비교한다.

### Q. 같은 JVM에서 클래스를 서로 다른 로더가 정의하면 문자열 리터럴도 별개인가?
두 로더가 같은 `State.class`를 각자 정의하고, 그 안에 `PAID` 상수와 `return "PAID";`인 메서드가 있다고 하자. 두 로더에서 꺼낸 enum 상수를 `==`로 비교하면 `false`다. 각기 다른 `State` 클래스의 상수이기 때문이다. 두 메서드가 반환한 문자열을 `==`로 비교하면 `true`다. 같은 JVM에서 두 리터럴은 인터닝된 같은 문자열을 가리킨다. [[JVM 구조와 클래스 로더#Q. 동일한 이름의 클래스를 서로 다른 클래스 로더가 각각 로드하면 어떤 문제가 생기는가?|정의 로더가 다른 두 클래스의 타입 비교]]와 연결해 보면 무엇을 비교하는지가 분명해진다.

## 관련 개념
- [불변 객체](불변%20객체.md)
- [equals와 hashCode](equals와%20hashCode.md)
- [Optional](Optional.md)

## 참고 자료

- [Java SE 25 String](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html) — UTF-16·code point·equals·intern·불변성·hashCode와 로케일·문자셋 변환.
- [Java SE 27 String.equalsFoldCase](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html#equalsFoldCase(java.lang.String)) — Java 26부터 지원하는 Unicode 전체 case folding과 단순 대소문자 비교의 차이.
- [JLS 25 문자열 리터럴](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5) — 인터닝과 상수 표현식.
- [JLS 25 §15.21.3](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.21.3) — 객체 참조의 `==` 비교 기준.
- [JEP 254](https://openjdk.org/jeps/254) — Java 9 Compact Strings.
- [JEP 280](https://openjdk.org/jeps/280) — Java 9+ 문자열 연결.
- [Java SE 25 Normalizer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/Normalizer.html) — Unicode NFC 등 문자열 정규화.
- [Java SE 25 CharsetDecoder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/CharsetDecoder.html) — malformed/unmappable 입력과 REPORT 정책(기본 오류 정책도 REPORT).
- [Java SE 25 CharsetEncoder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/CharsetEncoder.html) — 표현 불가능한 문자의 대체·오류 보고.
