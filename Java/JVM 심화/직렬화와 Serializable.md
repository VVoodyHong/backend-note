---
category: "Java/JVM 심화"
tags: ["java", "직렬화", "serializable", "security", "jvm"]
updated: 2026-12-01
---

# 직렬화와 Serializable

## 핵심 정의
객체의 상태를 파일에 저장하거나 다른 프로세스로 보내려면 바이트로 표현해야 한다. 직렬화(serialization)는 객체 상태를 바이트 스트림으로 쓰는 과정이고, 역직렬화(deserialization)는 그 스트림을 읽어 객체를 복원하는 과정이다.

Java 기본 직렬화에서는 클래스가 메서드 없는 `java.io.Serializable` 마커 인터페이스(marker interface)로 직렬화 가능함을 표시한다. `ObjectOutputStream`은 객체 상태를 쓰고, `ObjectInputStream`은 읽어서 복원한다.

## 동작 원리 / 구조

### 기본 직렬화 흐름

아래를 `User.java`에 저장해 `java User.java`로 실행하면 `지수`와 `null`이 차례로 출력된다. 작은 바이트 배열에 방금 기록한 객체를 같은 프로그램에서 다시 읽는다.

```java
import java.io.*;

public class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private transient String password;

    public static void main(String[] args) throws Exception {
        User user = new User();
        user.name = "지수";
        user.password = "예제 값";

        var bytes = new ByteArrayOutputStream();
        try (var out = new ObjectOutputStream(bytes)) {
            out.writeObject(user);
        }
        try (var in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            User restored = (User) in.readObject();
            System.out.println(restored.name);
            System.out.println(restored.password);
        }
    }
}
```

- 커스텀 훅을 두지 않은 위 `User`에서 `writeObject(user)`는 기본 직렬화 필드인 `name`을 기록한다. `password`는 `transient`라서 제외되고, `static` 필드는 인스턴스의 상태에 포함되지 않는다.
- `readObject()`로 일반 `Serializable` 객체를 복원할 때에는 그 클래스의 생성자와 인스턴스 필드 초기화식을 실행하지 않는다. 첫 번째 비직렬화 상위 클래스의 접근 가능한 인자 없는 생성자를 실행한 뒤 저장된 필드를 복원한다. 위 `User`의 `name`은 되살아나고 `password`는 기본값 `null`로 남는다.

```mermaid
sequenceDiagram
    accTitle: 일반 User를 저장하고 복원할 때 남는 필드
    accDescr: 출력 스트림이 User의 name을 기록한다. 입력 스트림이 같은 바이트에서 일반 User를 복원하면 name은 돌아오고 transient로 선언한 password는 null이다.
    participant A as 호출 코드
    participant O as 출력 스트림
    participant I as 입력 스트림
    A->>O: writeObject(user)
    Note over O: name은 기록하고 password는 제외
    A->>I: 그 바이트열에서 readObject()
    I->>I: 일반 User 인스턴스 준비
    I->>I: name 복원, password는 null
    I-->>A: 복원한 User 반환
```

### serialVersionUID
일반 `Serializable` 클래스의 스트림에는 버전 식별자인 `serialVersionUID`가 들어간다. 읽는 클래스의 값과 다르면 `InvalidClassException`이 발생한다. 오래 보관할 객체라면 UID를 명시해 컴파일러가 만든 멤버 등으로 자동 계산값이 바뀌는 일을 피한다. 같은 UID를 유지할 때도 필드 형식과 의미가 호환되는지 따로 확인한다.

### 커스터마이징 훅
`writeObject`는 출력 스트림(`ObjectOutputStream`), `readObject`는 입력 스트림(`ObjectInputStream`)을 받는 private 메서드다.

| 일반 클래스의 훅 | 스트림이 처리하는 일 |
|---|---|
| `writeObject` | 저장할 객체 데이터를 기록한다. |
| `readObject` | 데이터를 복원하며 필드 값을 검증할 수 있다. |
| `writeReplace()` | 기록할 객체를 다른 객체로 바꾼다. |
| `readResolve()` | 복원한 객체 대신 호출자에게 돌려줄 인스턴스를 선택한다. |

`Externalizable`은 훅 메서드와 별개의 인터페이스다. `Serializable`을 확장하며 구현 클래스의 `writeExternal`과 `readExternal`이 데이터 형식과 복원을 맡는다.

### 레코드와 직렬화
Java 16부터 정식화된 레코드(record)도 `Serializable`을 구현할 수 있지만 내부 동작이 일반 클래스와 다르다. 레코드의 직렬화 형태는 컴포넌트(component)에 의해 정해지고, 역직렬화 시 리플렉션으로 필드를 직접 채우지 않고 반드시 표준(canonical) 생성자를 호출한다. 따라서 생성자에 넣은 유효성 검증 로직이 역직렬화 시에도 항상 적용되어, 일반 클래스가 `readObject`로 별도 검증을 추가해야 했던 문제를 구조적으로 해결한다. 자세한 레코드 자체 특성은 [[Record]] 참고.

일반 Serializable의 `readObject`/`writeObject` 훅은 레코드에서 무시된다. 기록할 객체를 바꾸는 `writeReplace`와 복원된 객체를 바꾸는 `readResolve`는 레코드에서도 적용된다. 레코드의 기본 UID는 `0L`이고 UID 일치 검사도 면제된다.

**저장한 뒤 필드를 하나 추가하면 어떻게 될까?** 같은 이름의 `Member` 두 버전을 준비한다. 두 버전 모두 `Serializable`을 구현한다. 첫 버전은 UID 1로 이름 `"지수"`를 저장하고, 다음 버전은 UID를 2로 바꾸면서 `int level`을 추가한다. JDK 25·27에서 읽은 결과다.

| 양쪽 버전의 선언 | 두 번째 버전에서 읽은 결과 |
|---|---|
| 일반 클래스 | UID가 달라 `InvalidClassException` |
| 레코드 | 추가한 `level`에 기본값 0. 이름은 `지수`로 복원 |
| 같은 레코드의 정규 생성자가 `level < 1`을 거부 | 기본값 0이 검증을 통과하지 못해 `InvalidObjectException` |

레코드의 컴포넌트는 정규 생성자가 호출되기 전에 복원된다. 컴포넌트가 직접 또는 간접적으로 원래 레코드를 가리키는 순환 참조는 이 과정에서 `null`로 복원된다. 따라서 기존 일반 클래스를 record로 바꿀 때는 필드 값과 UID 외에 객체 그래프의 순환 참조도 확인한다.

## 실무 관점
- **역직렬화는 신뢰할 수 없는 입력을 실행하는 것과 같다**: 역직렬화 대상 클래스에 임의 코드를 실행시키는 부작용(사이드 이펙트)이 있는 `readObject`/`readResolve`가 클래스패스 어딘가에 존재하면, 공격자가 조작한 바이트 스트림만으로 원격 코드 실행(RCE)이 가능하다. 이를 가젯 체인(gadget chain) 공격이라 하며, 공용 라이브러리(Apache Commons Collections 등)의 클래스를 체이닝해 공격하는 사례가 지속적으로 보고된다.
- **신뢰할 수 없는 소스의 역직렬화는 하지 않는다**: 외부 입력을 `ObjectInputStream`으로 직접 역직렬화하지 않는 것이 가장 확실한 방어다. 대신 JSON을 명시적 DTO로 바인딩하거나 Protobuf처럼 스키마로 타입을 제한하는 방식을 쓴다.
- **역직렬화 필터링**: JEP 290(Java 9)으로 `ObjectInputFilter`를 통해 역직렬화 허용 클래스, 배열 크기, 그래프 깊이/참조 개수를 제한할 수 있게 되었고, JEP 415(Java 17)의 필터 팩토리(filter factory)로 스트림별/컨텍스트별로 다른 필터를 조합해 적용할 수 있다. 클래스 이름 허용 목록만으로는 깊은 객체 그래프를 이용한 서비스 거부(DoS) 공격을 막지 못하므로 `maxdepth`, `maxrefs` 같은 수치 제한을 함께 건다.
- **분산 캐시와 세션**: 배포 후에도 이전 서버가 쓴 값을 읽는다면 이전 버전으로 실제 레코드나 클래스를 저장해 두고 새 버전의 복원값을 확인한다. 위 예제에서 읽기가 성공해도 등급 0을 유효하게 취급할지는 서비스가 결정해야 한다.
- **성능과 크기**: 기본 자바 직렬화는 클래스 메타데이터를 스트림에 포함하지만 같은 스트림의 반복 클래스·객체는 핸들로 재사용한다. 크기와 처리 시간은 객체 그래프·스트림 재사용·대안 포맷 설정에 따라 달라 실측이 필요하다. 대규모 트래픽 환경에서는 대안 포맷을 우선 고려한다.
- **상속 관계에서의 직렬화 가능성**: 일반 `Serializable` 클래스의 역직렬화는 상속 계층에서 처음 만나는 비직렬화 상위 클래스의 인수 없는 생성자를 호출한다. 그 생성자에 접근할 수 없거나 해당 생성자가 없으면 `InvalidClassException`이 발생한다.

### 필터의 거부 정책과 스트림 시작 순서

일반 객체를 읽는 스트림에는 첫 객체를 읽기 전에 `setObjectInputFilter()`를 한 번 호출할 수 있다. 정책을 바꾸려면 새 스트림을 만든다. `Config.createFilter`로 만든 패턴 필터는 어느 클래스 패턴에도 맞지 않으면 `UNDECIDED`를 돌려준다. 필요한 클래스와 하위 그래프를 허용한 뒤 나머지를 거부할 끝 규칙(`!*`)까지 설정하고, 필터 팩토리가 조합한 최종 정책을 확인한다.

직접 기록한 `String`과 기본 타입 값은 클래스 필터 호출 대상이 아니다. `maxbytes`도 필터가 호출되는 시점의 읽은 바이트 수를 검사하므로, 모든 입력 읽기를 가로채는 강제 상한으로 볼 수 없다. 문자열만 읽는 입력 등에는 별도의 메시지 크기 제한과 값·길이 검증이 필요하다. 객체 필터와 전송 계층의 입력 제한을 함께 적용한다.

`ObjectInputStream` 생성자는 상대 `ObjectOutputStream`의 헤더를 읽을 때까지 대기한다. 양쪽이 입력 스트림부터 만들면 서로 헤더를 기다릴 수 있다. 양방향 연결에서는 프로토콜에 맞춰 출력 스트림을 먼저 만들고 헤더를 `flush()`한 뒤 입력 스트림을 생성한다. 출력에 `BufferedOutputStream`이 있으면 객체를 아직 쓰지 않았더라도 이 초기 flush가 필요하다.

## 심화 Q&A

### Q. 역직렬화가 생성자를 호출하지 않는다는 사실이 왜 보안 문제로 이어지는가?
일반적인 객체 생성 경로에서는 생성자가 유효성 검증, 불변식 강제, 방어적 복사 같은 안전장치 역할을 한다. 일반 `Serializable` 클래스의 역직렬화는 해당 클래스의 생성자나 필드 초기화 코드를 실행하지 않고 저장된 필드 값을 복원한다. 예를 들어 특정 필드 조합이 항상 유효해야 한다는 불변식을 생성자에서만 검증했다면, 역직렬화로 그 불변식을 깨는 객체를 손쉽게 만들어낼 수 있다. 이를 막으려면 `readObject`에서 명시적으로 검증 로직을 다시 구현해야 하며, 레코드는 표준 생성자를 거쳐 그 생성자의 검증을 수행한다. 다만 참조 컴포넌트의 전체 그래프와 외부 부수 효과까지 자동으로 안전하게 만드는 것은 아니다.

### Q. 가젯 체인(gadget chain) 공격은 구체적으로 어떤 원리로 동작하는가?
공격자가 직접 악성 코드를 담은 클래스를 주입하는 것이 아니라, 이미 클래스패스에 존재하는 정상적인 라이브러리 클래스들의 `readObject`, `equals`, `hashCode`, `toString` 등을 연쇄적으로 호출되도록 조작된 객체 그래프를 만들어 전달하는 방식이다. 각 클래스의 정상적인 메서드 호출이 도미노처럼 이어지다가 최종적으로 `Runtime.exec()`류의 위험한 호출에 도달하면 임의 명령 실행이 성립한다. 방어의 핵심은 역직렬화 시점에 허용된 클래스만 통과시키는 화이트리스트 필터(`ObjectInputFilter`)를 적용해 체인의 시작점 자체를 차단하는 것이다.

### Q. `serialVersionUID`를 명시하지 않으면 어떤 문제가 생기는가?
일반 `Serializable` 클래스에서 생략하면 필드·메서드·인터페이스 등으로 명세에 따라 값을 계산한다. 컴파일러가 생성한 합성 멤버가 달라져도 값이 바뀔 수 있다. 장기간 읽어야 하는 스트림에 UID를 명시하면 이 우발적인 변경을 피할 수 있다. 의도적으로 옛 데이터를 거부할 때는 다른 값을 쓴다. 레코드의 결과는 위의 `Member` 예제와 같다.

### Q. `readResolve()`와 `writeReplace()`는 왜 필요하며, 싱글턴 패턴과 어떤 관계가 있는가?
싱글턴 클래스를 `Serializable`로 만들면, 역직렬화가 리플렉션으로 새 인스턴스를 만들기 때문에 싱글턴 보장이 깨져 직렬화-역직렬화를 거칠 때마다 별도의 인스턴스가 생긴다. `readResolve()`를 정의해 역직렬화 직후 반환할 객체를 싱글턴 인스턴스로 치환하면 이 문제를 해결할 수 있다. `writeReplace()`는 반대로 직렬화 시점에 실제로 기록할 대체 객체(예: 프록시 객체)를 지정할 때 쓰인다. enum 기반 싱글턴은 JVM이 enum 상수의 유일성을 직렬화 메커니즘 차원에서 보장하므로 이런 훅 없이도 안전하다.

### Q. Java 기본 직렬화 대신 JSON이나 Protobuf 같은 포맷을 선택해야 하는 기준은 무엇인가?
자바 기본 직렬화는 JVM/언어에 강하게 결합되어 있어 다른 언어와의 상호운용에 부적합하고 클래스 메타데이터와 객체 그래프 복원에 결합되어 있으며, 앞서 설명한 보안 위험까지 안고 간다. 반면 JSON은 가독성과 상호운용성이 좋지만 형식 자체는 스키마를 강제하지 않는다. 허용 DTO와 바인딩 설정을 제한해야 한다. Protobuf/Avro는 스키마 기반 표현과 호환성 규칙을 사용할 수 있으며 성능은 측정한다. 같은 JVM 프로세스 내부에서 짧게 쓰고 버리는 캐시나 레거시 RMI 연동처럼 상호운용성이 필요 없고 신뢰된 데이터만 다루는 극히 제한된 경우가 아니라면, 신규 시스템에서는 자바 기본 직렬화보다 이런 대안을 우선한다.

### Q. `Serializable`과 `Externalizable`의 차이는 무엇이고 언제 `Externalizable`을 선택하는가?
`Serializable`의 기본 형식은 직렬화 대상 필드를 기록한다. `Externalizable`은 `writeExternal()`과 `readExternal()`에서 인스턴스 상태의 기록 순서와 형식을 직접 정한다. 역직렬화할 때는 먼저 public 인수 없는 생성자를 호출하고 그 다음 `readExternal()`을 호출한다. readExternal()에서 길이·값·객체 그래프를 검증해야 하며 커스텀 표현의 크기와 유지보수 비용을 비교한다. 대신 필드가 추가/변경될 때마다 읽기/쓰기 로직을 수동으로 동기화해야 하는 유지보수 부담이 따른다.

### Q. 같은 객체를 수정해서 같은 ObjectOutputStream에 다시 쓰면 변경된 상태가 전송되는가?
A. 일반 `writeObject`는 이미 기록한 객체의 핸들(handle)을 재사용한다. 객체 필드를 변경해도 두 번째 쓰기가 새 상태의 스냅샷을 뜻하지 않으며, 수신자는 앞서 복원한 같은 객체 참조를 받을 수 있다. 별도 스냅샷 객체를 만들거나 프로토콜에 맞는 경계에서 `reset()`을 적용한다. 장기간 유지한 스트림의 객체 추적 상태도 메모리를 유지하므로 수명과 reset 정책을 정한다.

### Q. writeUnshared를 사용하면 전체 객체 그래프가 깊게 복사되는가?
A. `writeUnshared()`는 전달받은 루트 객체만 매번 독립적으로 기록한다. 루트가 참조하는 하위 객체는 앞서 기록한 스트림 핸들을 재사용할 수 있다. 전송 포맷의 객체 동일성·공유 참조 보존과 애플리케이션의 스냅샷 의미를 구분해야 한다.

## 관련 개념
- [Record](../언어%20핵심/Record.md) — 복원 시 호출되는 정규 생성자에서 인자 검증과 필드 대입 순서를 살핀다.
- [JVM 구조와 클래스 로더](../JVM과%20메모리%20관리/JVM%20구조와%20클래스%20로더.md) — 같은 이름의 클래스를 읽어도 로더가 달라 캐스팅이 실패하는 경우를 본다.
- [애노테이션과 리플렉션](../언어%20핵심/애노테이션과%20리플렉션.md) — 불변 필드를 리플렉션으로 바꾸는 기존 도구의 JDK별 제약을 확인한다.
- [불변 객체](../언어%20핵심/불변%20객체.md) — 검증한 뒤에도 중첩된 목록을 통해 상태를 바꿀 수 있는지 따져 본다.

## 참고 자료

- [Java 25 Serialization §1](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/serial-arch.html) — 필드·핸들·enum 직렬화와 레코드의 대체 훅·순환 참조(§1.13–1.14).
- [Java 25 Serialization §3](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/input.html) — 생성자·readObject·Externalizable·record 복원.
- [Java 25 Serialization §4](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/class.html) — UID 산출 규칙.
- [Java 25 Serialization §5](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/version.html) — 호환·비호환 변경.
- [Java SE 25 ObjectInputFilter](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.html) — 클래스·그래프 제한과 필터 팩토리, 문자열·기본형 및 maxbytes 검사 범위.
- [Java 25 Serialization §2](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/output.html) — 반복 객체 기록, reset·writeUnshared와 하위 객체의 공유.
- [Java SE 25 ObjectInputFilter.Config](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.Config.html) — 필터 설정, createFilter의 패턴 순서·UNDECIDED·자원 한도.
- [Java SE 25 ObjectInputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html) — 생성자의 헤더 대기, 첫 객체 읽기 전 한 번만 허용되는 스트림 필터 설정과 거부 조건.
