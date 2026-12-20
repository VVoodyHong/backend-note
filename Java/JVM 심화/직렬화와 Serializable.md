---
category: "Java/JVM 심화"
tags: ["java", "직렬화", "serializable", "security", "jvm"]
aliases: ["자바 직렬화", "Java Serialization", "역직렬화"]
updated: 2026-12-20
---

# 직렬화와 Serializable

## 핵심 정의
객체의 상태를 바이트 스트림으로 쓰는 과정을 직렬화(serialization), 이 스트림을 읽어 객체를 복원하는 과정을 역직렬화(deserialization)라고 한다. 객체를 파일에 저장하거나 다른 프로세스로 보낼 때 쓴다.

Java의 기본 직렬화를 사용할 클래스는 메서드가 없는 `java.io.Serializable`을 구현한다. 회원 이름과 비밀번호 중 이름만 `ObjectOutputStream`에 기록했다. `ObjectInputStream`으로 복원하면 **비밀번호 필드**에는 어떤 값이 들어갈까? [[#Q. `Externalizable`에서는 왜 비밀번호의 초깃값이 남는가?|객체를 복원할 때 생성자가 실행되는지]]에 따라 결과가 달라진다.

## 동작 원리 / 구조

### 기본 직렬화 흐름

아래를 `User.java`에 저장하고 JDK 11 이상에서 `java User.java`로 실행하면 `지수`와 `null`이 차례로 출력된다. 작은 바이트 배열에 방금 기록한 객체를 같은 프로그램에서 다시 읽는다.

```java
import java.io.*;

public class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private transient String password = "초깃값";

    public static void main(String[] args) throws Exception {
        User user = new User();
        user.name = "지수";
        user.password = "예제 값";

        var bytes = new ByteArrayOutputStream();
        try (var out = new ObjectOutputStream(bytes)) {
            out.writeObject(user);
        }
        var saved = new ByteArrayInputStream(bytes.toByteArray());
        try (var in = new ObjectInputStream(saved)) {
            User restored = (User) in.readObject();
            System.out.println(restored.name);
            System.out.println(restored.password);
        }
    }
}
```

- 커스텀 훅을 두지 않은 위 `User`에서 `writeObject(user)`는 기본 직렬화 필드인 `name`을 기록한다. `password`는 `transient`라서 제외되고, `static` 필드는 인스턴스의 상태에 포함되지 않는다.
- `new User()`는 `password`를 `"초깃값"`으로 초기화하고 `main`은 `"예제 값"`을 넣었다. 복원한 `User`의 `password`는 두 값 모두 사라져 `null`이다.

일반 `Serializable` 객체를 복원하면 직렬화되지 않는 첫 상위 클래스의 접근 가능한 인자 없는 생성자를 실행한다. 그 생성자가 없거나 접근할 수 없으면 `InvalidClassException`이 발생한다. 이때 `User`의 생성자와 인스턴스 필드 초기화식은 실행하지 않는다. 저장한 필드만 복원하므로 기록이 없는 `password`는 참조형 기본값으로 남는다.

```mermaid
---
config:
  sequence:
    messageMargin: 16
    noteMargin: 5
    mirrorActors: false
---
sequenceDiagram
    accTitle: 일반 User를 저장하고 복원할 때 남는 필드
    accDescr: 출력 스트림은 User의 name을 기록하고 transient인 password를 제외한다. 입력 스트림은 같은 바이트에서 일반 User 인스턴스를 준비해 name을 지수로 복원한다. password는 null이다.
    participant A as 호출 코드
    participant O as 출력 스트림
    participant I as 입력 스트림
    A->>O: writeObject(user)
    Note over O: name 기록<br/>password 제외
    A->>I: 같은 바이트로 readObject()
    Note over I: User 인스턴스 준비<br/>name=지수<br/>password=null
    I-->>A: 복원한 User 반환
```

### serialVersionUID
일반 `Serializable` 클래스의 스트림에는 직렬화 버전 식별자(`serialVersionUID`, 이하 UID)가 들어간다. 읽는 클래스의 값과 다르면 `InvalidClassException`이 발생한다. 오래 보관할 객체라면 UID를 명시해 [[#Q. `serialVersionUID`를 명시하지 않으면 어떤 문제가 생기는가?|컴파일러가 만든 멤버 등으로 자동 계산값이 바뀌는 일]]을 피한다. 같은 UID를 유지할 때도 필드 형식과 의미가 호환되는지 따로 확인한다.

위 `User`가 이름 `"지수"`를 저장한 바이트를 새 `User` 두 버전으로 읽었다. 두 버전 모두 UID를 `1L`로 유지하고 문자열 필드의 초기화 값에 `"미정"`을 넣었다. 읽는 쪽에서 필드 이름만 바꿨을 때 JBR 25와 Oracle JDK 27의 결과는 같았다.

| 읽는 쪽 필드 | `new User()` | 같은 바이트에서 복원 |
|---|---|---|
| `name` | `"미정"` | `"지수"` |
| `displayName` | `"미정"` | `null` |

기본 복원은 스트림과 현재 클래스에서 이름이 일치하는 필드를 맞춘다. 스트림에 `displayName`이 없고 복원 때 필드 초기화식도 실행되지 않아 참조형 기본값 `null`이 남는다. 두 경우 모두 `password`는 `null`이다.

### 커스터마이징 훅
`writeObject`는 출력 스트림(`ObjectOutputStream`), `readObject`는 입력 스트림(`ObjectInputStream`)을 받는 private 메서드다.

| 일반 클래스의 훅 | 스트림이 처리하는 일 |
|---|---|
| `writeObject` | 저장할 객체 데이터를 기록한다. |
| `readObject` | 데이터를 복원하며 필드 값을 검증할 수 있다. |
| `writeReplace()` | 기록할 객체를 다른 객체로 바꾼다. |
| `readResolve()` | 복원한 객체 대신 호출자에게 돌려줄 인스턴스를 선택한다. |

`Externalizable`을 구현하면 저장 형식과 복원 순서까지 직접 정한다. 이 경우 생성자 호출도 달라진다. [[#Q. `Externalizable`에서는 왜 비밀번호의 초깃값이 남는가?|같은 이름만 기록한 두 객체의 복원값]]을 비교해 보자.

### 레코드와 직렬화
Java 16에서 정식 기능이 된 [[Record|레코드(record)]]도 `Serializable`을 구현할 수 있다. 복원할 때는 컴포넌트(component) 값을 읽어 **정규 생성자**(canonical constructor)에 넘긴다. 생성자에 둔 검증이 이때도 실행된다.

일반 Serializable의 `readObject`/`writeObject` 훅은 레코드에서 무시된다. 기록할 객체를 바꾸는 `writeReplace`와 복원된 객체를 바꾸는 `readResolve`는 레코드에서도 적용된다. 레코드의 기본 UID는 `0L`이고 UID 일치 검사도 면제된다.

**저장한 뒤 필드를 하나 추가하면 어떻게 될까?** 같은 이름의 `Member` 두 버전을 준비한다. 두 버전 모두 `Serializable`을 구현한다. 첫 버전은 UID 1로 이름 `"지수"`를 저장하고, 다음 버전은 UID를 2로 바꾸면서 `int level`을 추가한다. JDK 25·27에서 읽은 결과다.

| `Member` 선언 | 두 번째 버전의 복원 결과 |
|---|---|
| 일반 클래스 | UID 불일치로 `InvalidClassException` |
| 레코드 | 이름 `지수`, 추가한 `level`은 기본값 0 |
| 검증을 추가한 레코드 | 정규 생성자가 `level < 1`을 거부해 `InvalidObjectException` |

역직렬화할 때는 컴포넌트를 먼저 복원한 뒤 정규 생성자를 호출한다. 이때 컴포넌트에서 원래 레코드로 돌아오는 참조는 직접 연결이든 간접 연결이든 `null`이 된다. 일반 클래스를 `record`로 바꿀 때는 필드 값과 UID 외에 이런 순환 참조도 확인한다.

#### 복원한 레코드로 기존 맵 조회하기

기본형 컴포넌트가 있는 `ByteValue(byte payload)`와 [[Record#Q. 자동 equals는 컴포넌트 접근자의 반환값을 비교하는가?|배열을 복사하는 Bytes]]에 각각 `Serializable`을 붙인다. JDK 25·27에서 값 `1` 또는 배열 `[1]`을 담은 키를 `"저장값"`과 함께 `HashMap`에 넣었다. 키만 기록했다가 복원한 뒤 원래 키와 `equals()`로 비교하고 원래 맵에서 복원한 키로 조회했다.

| 키 | 복원값 | 동등 여부 | 조회 |
|---|---|---|---|
| `ByteValue` | `1` | `true` | `"저장값"` |
| `Bytes` | `[1]` | `false` | `null` |

배열의 내용은 복원됐고 참조는 달라졌다. 레코드의 기본 `equals()`가 배열 참조를 비교하므로, 배열 내용을 키로 삼으려면 `equals()`와 `hashCode()`에 그 기준을 함께 적용한다.

## 실무 관점
- **외부 입력**은 `ObjectInputStream`으로 역직렬화하지 않는다. JSON을 명시적인 DTO에 바인딩하거나 [[#Q. 여러 언어와 버전에서 읽을 저장 형식은 어떻게 고르는가?|Protobuf처럼 스키마로 타입을 제한하는 방식]]을 검토한다.
- **기존 스트림을 계속 읽을 때**는 Java 9의 `ObjectInputFilter`로 허용할 클래스와 배열 크기, 그래프 깊이(`maxdepth`), 참조 개수(`maxrefs`)를 제한한다(JEP 290). 클래스 이름만 검사하면 지나치게 깊은 그래프를 걸러낼 수 없다. Java 17의 필터 팩토리로 스트림이나 문맥에 맞게 필터를 조합할 수 있다(JEP 415).
- **캐시와 세션**은 이전 서버가 저장한 데이터를 새 버전에서 복원해 본다. [[#Q. 생성자가 거부한 등급도 복원될 수 있는가?|등급 0으로 복원된 회원]]을 유효하게 받아들일지는 서비스가 정한다.
- **크기와 처리 시간**은 실제 객체 그래프와 스트림 재사용 조건을 맞춰 비교한다. 기본 직렬화는 클래스 메타데이터도 기록한다. 같은 스트림에서 [[#Q. 같은 스트림에 수정한 객체를 다시 쓰면 새 값이 보이는가?|이미 쓴 객체를 다시 쓰면]] 앞의 기록을 가리키는 식별자(핸들)를 재사용한다.

### 필터의 거부 정책과 스트림 시작 순서

일반 객체를 읽는 스트림에는 첫 객체를 읽기 전에 `setObjectInputFilter()`를 한 번 호출할 수 있다. 정책을 바꾸려면 새 스트림을 만든다. `Config.createFilter`로 만든 패턴 필터는 어느 클래스 패턴에도 맞지 않으면 `UNDECIDED`를 돌려준다. 필요한 클래스와 하위 그래프를 허용한 뒤 나머지를 거부할 끝 규칙(`!*`)까지 설정하고, 필터 팩토리가 조합한 최종 정책을 확인한다.

직접 기록한 `String`과 기본 타입 값은 클래스 필터 호출 대상이 아니다. `maxbytes`도 필터가 호출되는 시점의 읽은 바이트 수를 검사하므로, 모든 입력 읽기를 가로채는 강제 상한으로 볼 수 없다. 문자열만 읽는 입력 등에는 별도의 메시지 크기 제한과 값·길이 검증이 필요하다. 객체 필터와 전송 계층의 입력 제한을 함께 적용한다.

`ObjectInputStream` 생성자는 상대 `ObjectOutputStream`의 헤더를 읽을 때까지 대기한다. 양쪽이 입력 스트림부터 만들면 서로 헤더를 기다릴 수 있다. 양방향 연결에서는 프로토콜에 맞춰 출력 스트림을 먼저 만들고 헤더를 `flush()`한 뒤 입력 스트림을 생성한다. 출력에 `BufferedOutputStream`이 있으면 객체를 아직 쓰지 않았더라도 이 초기 flush가 필요하다.

## 심화 Q&A

### Q. 생성자가 거부한 등급도 복원될 수 있는가?
일반 `Serializable` 클래스는 복원할 때 그 클래스의 생성자 검사를 건너뛴다. 위 `Member` 예에서 **UID를 그대로 유지**하고 `int level`만 추가해 보자. 생성자가 `level >= 1`만 허용해도 예전 스트림에는 이 필드가 없어 기본값 0으로 복원될 수 있다.

일반 클래스는 `readObject()`에서 값과 필드 간 조건을 검사하고 필요하면 방어적으로 복사한다. 레코드는 정규 생성자에서 0을 거부할 수 있다.

### Q. 복원 후 최상위 객체의 타입만 검사해도 안전한가?
`readObject()`가 반환되기 전에 하위 객체의 복원 코드가 이미 실행될 수 있다. 이 과정에서 여러 클래스의 메서드가 연이어 호출돼 뜻밖의 부작용을 일으키기도 한다. 이런 호출의 연쇄를 가젯 체인(gadget chain)이라고 한다.

외부에서 받은 데이터를 자바 역직렬화로 읽지 않는다. 기존 내부 형식의 데이터를 계속 읽어야 한다면 [[#필터의 거부 정책과 스트림 시작 순서|첫 읽기 전 필터 설정]]으로 클래스와 그래프 규모를 제한한다. 복원한 값이 서비스의 조건에 맞는지도 검사한다.

### Q. `serialVersionUID`를 명시하지 않으면 어떤 문제가 생기는가?
일반 `Serializable` 클래스에서는 컴파일러가 생성한 합성 멤버가 달라져도 UID가 바뀌어 이전 데이터를 읽지 못할 수 있다. 생략한 UID를 필드·메서드·인터페이스 등에서 계산하기 때문이다.

장기간 읽을 스트림에는 UID를 명시해 우발적인 변경을 피한다. 의도적으로 옛 데이터를 거부할 때는 다른 값을 쓴다. 레코드의 결과는 위의 `Member` 예제와 같다.

### Q. 싱글턴을 복원할 때 `readResolve()`가 필요한 이유는?
일반 클래스의 싱글턴이 복원될 때 `readResolve()`에서 기존 인스턴스를 돌려주면 호출자는 그 객체를 받는다. `enum`은 이름으로 기존 상수를 찾아 복원하므로 별도 훅이 필요 없다.

`writeReplace()`는 저장할 때 원래 객체를 대신할 표현을 고른다. 예를 들어 직렬화 전용 객체에 필요한 값만 담을 수 있다.

### Q. 여러 언어와 버전에서 읽을 저장 형식은 어떻게 고르는가?
클래스 구조와 독립적으로 관리할 수 있는 형식을 고른다. JSON은 사람이 읽기 쉽고 허용할 DTO와 바인딩 규칙을 따로 정한다. Protobuf와 Avro는 스키마를 기준으로 버전 호환성을 관리할 수 있다.

신뢰하는 레거시 RMI처럼 Java 직렬화가 필요한 경우에는 지원할 클래스와 버전을 제한한다. 처리 비용은 같은 입력으로 비교한다.

### Q. `Externalizable`에서는 왜 비밀번호의 초깃값이 남는가?
`Externalizable` 객체를 복원할 때는 공개된 인수 없는 생성자를 먼저 실행한다. 그 뒤 `readExternal()`에서 이름만 읽으면 생성 시 초기화한 비밀번호가 그대로 남는다.

위 `User`와 `Externalizable`로 바꾼 버전 모두 `password`의 `"초깃값"`을 `"예제 값"`으로 바꾼 뒤 이름만 저장한다.

| 복원 방식 | 이름 | 비밀번호 |
|---|---|---|
| 기본 직렬화 | 지수 | `null` |
| `Externalizable` | 지수 | 초깃값 |

`Serializable`을 확장한 `Externalizable`은 저장 순서와 형식을 직접 정해야 할 때 검토한다. 필드를 추가할 때마다 `writeExternal()`과 `readExternal()`의 순서와 호환성, 읽은 값의 검증까지 직접 관리해야 한다.

### Q. 같은 스트림에 수정한 객체를 다시 쓰면 새 값이 보이는가?
일반 `writeObject()`는 이미 기록한 객체의 핸들(handle)을 재사용한다. 필드를 바꿔 다시 써도 수신자는 앞서 복원한 객체를 그대로 받을 수 있다.

[[#Q. writeUnshared를 사용하면 전체 객체 그래프가 깊게 복사되는가?|하위 객체까지 바뀐 상태]]를 보내려면 변경한 하위 객체도 새로 복사한 스냅샷을 만들거나 프로토콜에 맞는 경계에서 `reset()`을 호출한다. 스트림이 오래 살아 있으면 추적 중인 객체도 메모리에 남는다.

### Q. writeUnshared를 사용하면 전체 객체 그래프가 깊게 복사되는가?
`writeUnshared()`는 스트림에 넘긴 루트 객체만 매번 독립적으로 기록한다. 하위 객체로 원소가 하나인 `int[]`를 넣고 처음에는 `1`을 기록했다. 같은 배열의 원소를 `2`로 바꾸고 같은 스트림에 세 번 더 썼다. 첫 번째로 복원한 객체와 참조를 비교했다.

| 쓰기 순서 | 읽은 하위 값 | 첫 번째와 공유한 참조 |
|---|---:|---|
| 처음 `writeObject()` | 1 | 비교 기준 |
| 변경 뒤 `writeObject()` | 1 | 루트와 하위 객체 |
| `writeUnshared()` | 1 | 하위 객체 |
| `reset()` 뒤 `writeObject()` | 2 | 없음 |

세 번째 쓰기는 새 루트를 기록했지만 배열에는 이전 핸들을 썼다. `reset()`이 양쪽의 핸들 추적을 초기화한 뒤에야 새 값 `2`를 읽었다.

JDK 25·27에서 세 번째 쓰기까지 같은 조건으로 다시 실행했다. 이번에는 `reset()` 전에 `writeObject()`로 새 루트 두 개를 더 보냈다. 같은 배열을 담은 쪽은 여전히 `1`이었고 `clone()`으로 복사한 배열을 담은 쪽은 `2`였다.

## 관련 개념
- [Record](../언어%20핵심/Record.md) — 복원 시 호출되는 정규 생성자에서 인자 검증과 필드 대입 순서를 살핀다.
- [JVM 구조와 클래스 로더](../JVM과%20메모리%20관리/JVM%20구조와%20클래스%20로더.md) — 같은 이름의 클래스를 읽어도 로더가 달라 캐스팅이 실패하는 경우를 본다.
- [애노테이션과 리플렉션](../언어%20핵심/애노테이션과%20리플렉션.md) — `final` 필드를 리플렉션으로 바꾸는 기존 도구가 JDK에 따라 받는 제약을 확인한다.
- [불변 객체](../언어%20핵심/불변%20객체.md) — 검증한 뒤에도 중첩된 목록을 통해 상태를 바꿀 수 있는지 따져 본다.

## 참고 자료

- [Java 25 Serialization §1](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/serial-arch.html) — 필드·핸들·enum 직렬화와 레코드의 대체 훅·순환 참조(§1.13–1.14).
- [Java 25 Serialization §2](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/output.html) — 반복 객체 기록, reset·writeUnshared와 하위 객체의 공유.
- [Java 25 Serialization §3](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/input.html) — 생성자·readObject·Externalizable·record 복원.
- [Java 25 Serialization §4.6](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/class.html#stream-unique-identifiers) — `serialVersionUID`를 생략했을 때 계산에 포함되는 필드와 메서드.
- [Java 25 Serialization §5.6](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/version.html#type-changes-affecting-serialization) — 필드 추가와 타입 변경 등 클래스 변경별 호환성.
- [Java SE 25 ObjectInputFilter](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.html) — 클래스·그래프 제한과 필터 팩토리, 문자열·기본형 및 maxbytes 검사 범위.
- [Java SE 25 ObjectInputFilter.Config](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.Config.html) — 필터 설정, createFilter의 패턴 순서·UNDECIDED·자원 한도.
- [Java SE 25 ObjectInputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html) — 신뢰할 수 없는 데이터에 대한 경고, 생성자의 헤더 대기, 첫 객체 읽기 전 한 번만 허용되는 스트림 필터 설정과 거부 조건.
