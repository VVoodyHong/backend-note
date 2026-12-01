---
category: "Java/JVM과 메모리 관리"
tags: ["java", "jvm", "classloader", "바이트코드"]
aliases: ["JVM 아키텍처", "클래스 로딩"]
updated: 2026-12-01
---

# JVM 구조와 클래스 로더

## 핵심 정의
JVM(Java Virtual Machine)은 클래스 정의를 로드하고 검증한 뒤 자바 바이트코드(bytecode)를 실행하는 런타임이다. 클래스 로더(class loader)는 정의를 찾거나 부모에게 위임하며, 어느 로더가 클래스를 정의했는지는 클래스의 동일성에도 영향을 준다.

## 동작 원리 / 구조

### 클래스 로딩 3단계
`Target`이 `static final int VALUE = 7`, `static final Integer BOXED = 8`과 정적 블록을 가진 경우다. 실행을 시작한 `main`에서 아래 동작 뒤 정적 블록의 실행 횟수를 확인할 수 있다.

| `main`에서 수행한 동작 | 정적 블록 실행 누계 |
|---|---:|
| `Class.forName(name, false, loader)` | 0 |
| `new Target[1]`과 `Target.VALUE` 읽기 | 0 |
| `Target.BOXED` 읽기 | 1 |
| 다시 `Class.forName(name, true, loader)` | 1 |

배열 생성은 원소를 만들지 않는다. `VALUE`는 컴파일 타임 상수이고, `BOXED`는 참조형 `Integer` 필드라 처음 읽을 때 `Target`을 초기화한다.

같은 클래스에서 로드는 끝났는데 정적 블록은 아직 실행되지 않은 이유를 세 단계로 살펴보자.

1. **로딩(loading)** — 클래스의 바이너리 정의를 찾고 JVM이 이를 표현할 클래스를 만든다. HotSpot에서는 클래스 메타데이터를 메타스페이스(Metaspace)에 두고, 리플렉션으로 받는 `Class` 객체는 힙에 둔다.
2. **Linking**
   - Verify: 바이트코드가 JVM 스펙을 위반하지 않는지 검증
   - Prepare: static 변수에 기본값(0, null 등) 할당, 메모리 확보
   - Resolve: 심볼릭 레퍼런스를 실제 레퍼런스로 변환 (선택적, 지연 가능)
3. **초기화(initialization)** — 클래스가 선언한 상수 변수의 값을 준비하고 나머지 정적 필드 초기화와 정적 블록을 순서대로 수행한다. 실행 코드가 필요한 초기화는 클래스 초기화 메서드 `<clinit>`에 들어간다.

로드 단계에서 `UnsupportedClassVersionError`가 나면 호출하려던 메서드의 본문에는 도달하지 못한다. 반대로 클래스 버전은 맞아도 필요한 메서드가 배포 JDK에 없으면 그 호출 지점에서 실패할 수 있다. [[클래스 파일 구조와 바이트코드#배포 호환성은 클래스 버전과 API를 함께 확인한다|클래스 헤더와 --release로 두 경우 구분하기]]

### 클래스 로더 계층 (Parent Delegation Model)

사용자 정의 로더가 애플리케이션 로더를 부모로 둔 예다. 아래 화살표는 아직 찾지 못한 클래스의 탐색을 부모 쪽으로 위임하는 방향이다.

```mermaid
flowchart TD
    accTitle: 사용자 정의 로더에서 부모 쪽으로 위임하는 경로
    accDescr: 자식의 기본 loadClass는 아직 로드하지 않은 클래스의 탐색을 부모에 위임한다. 이 구성에서는 사용자 정의 로더, 애플리케이션 로더, 플랫폼 로더, 부트스트랩 쪽으로 이어진다.

    U["사용자 정의 로더"] -->|부모에 위임| A["애플리케이션 로더"]
    A --> P["플랫폼 로더"]
    P --> B["부트스트랩 로더"]
```

예를 들어 이 자식으로 `java.lang.String`을 요청해도 기본 위임 경로에서는 이미 부트스트랩이 정의한 같은 `String.class`를 얻는다.

- **Bootstrap ClassLoader**: 네이티브 코드로 구현, `java.lang` 등 JDK 핵심 클래스 로드
- **Platform ClassLoader** (구 Extension ClassLoader): 부트스트랩이 정의하지 않는 플랫폼 클래스들을 정의; Java 9+ 모듈 구조를 반영
- **Application ClassLoader**: 클래스패스(classpath) 및 애플리케이션 모듈의 클래스 로드
- **사용자 정의 ClassLoader**: 플러그인, 동적 리로딩 등을 위해 개발자가 직접 구현

기본 `ClassLoader.loadClass`는 먼저 이 로더가 이미 로딩한 클래스인지 확인한다. 처음 보는 이름이면 부모에게 위임하고, 부모가 찾지 못하면 자신의 `findClass`로 찾는다. 따라서 자식에게 로딩을 요청해도 실제 클래스를 정의한 쪽은 부모일 수 있다. 핵심 클래스가 공통 정의를 사용하는 데 이 위임 관계가 기여한다.

## 실무 관점
- **같은 클래스, 다른 로더 = 다른 타입**: 클래스를 실제 정의한 로더(defining loader)와 바이너리 이름이 함께 클래스의 유일성(identity)을 결정한다. WAS에서 여러 애플리케이션이 각자의 클래스 로더를 갖는 이유이자, `ClassCastException`이 발생하는 대표 원인이다.
- **Fat JAR 실행 방식**: Spring Boot의 실행 가능한 JAR(executable jar)는 표준 클래스패스 방식이 아니라 자체 `LaunchedClassLoader`(Spring Boot 3.2+; 구 버전은 `LaunchedURLClassLoader`)를 사용해 내부 `BOOT-INF/lib`의 라이브러리를 로드한다. 일반 IDE 실행과 `java -jar` 실행 시 클래스 로딩 방식 차이로 인한 이슈가 종종 발생한다.
- **클래스 탐색과 초기화**: Java SE 25의 `Class.forName(name)`은 호출 클래스의 정의 로더로 클래스를 찾고 초기화한다. `Class.forName(name, false, loader)`는 지정한 로더로 초기화 없이 클래스를 찾는다. 앞서 초기화에 실패한 클래스도 이 조회에서는 `Class` 객체를 반환할 수 있다. 따라서 클래스 조회 성공과 초기화 성공을 별도로 확인한다. `ClassNotFoundException`은 명시적으로 요청한 클래스를 찾지 못했을 때, `NoClassDefFoundError`는 JVM이 필요한 클래스 정의를 찾지 못했거나 이전 초기화 실패로 오류 상태가 된 정의를 사용할 때 발생할 수 있다. 후속 `NoClassDefFoundError`가 보이면 최초 실패 로그도 확인한다.
- **상위 로더의 API에서 애플리케이션 구현 찾기** — 부모 쪽에서 로드한 API가 자식 쪽에 설치된 JDBC 드라이버를 찾을 수 있어야 한다. `ServiceLoader.load(service)`는 현재 스레드의 문맥 클래스 로더를 사용한다. 호출자는 `Thread`의 `getContextClassLoader()`로 어떤 로더가 선택되는지 확인할 수 있다.
- **핫 리로드/데브툴즈**: `spring-boot-devtools`는 애플리케이션 클래스만 별도 클래스 로더로 다시 로드해 재시작 속도를 높인다.

### close와 클래스 언로딩은 다르다

`URLClassLoader.close()`는 로더가 연 파일을 닫고 그 로더가 정의할 새 클래스·리소스의 로딩을 막는다. 이미 로드한 클래스는 계속 사용할 수 있고 부모 로더에서 찾는 클래스도 접근 가능하다. 따라서 close를 호출했다고 기존 인스턴스가 무효화되거나 Metaspace가 즉시 회수되는 것은 아니다. 로더를 사용하는 작업을 먼저 종료한 뒤 닫으며, 다른 스레드가 동시에 클래스를 로드하는 중의 close 결과는 정의되지 않는다.

재배포·플러그인 교체 때는 이전 클래스의 인스턴스, 캐시, 살아 있는 스레드의 컨텍스트 클래스 로더(Thread Context ClassLoader, TCCL)가 이전 로더를 붙잡는지 확인한다. 스레드 풀 작업에서 TCCL을 잠시 교체했다면 `finally`에서 **이전 로더를 복원**한다. 무조건 null로 지우면 같은 스레드를 다시 쓰는 다음 작업의 서비스 탐색을 바꿀 수 있다. 자원 닫기와 참조 수명 정리가 모두 필요하다.

## 심화 Q&A

### Q. 동일한 이름의 클래스를 서로 다른 클래스 로더가 각각 로드하면 어떤 문제가 생기는가?
타입을 나누는 기준은 클래스의 바이너리 이름과 **실제 정의한 로더**다. 같은 `demo.Plugin` 클래스 파일을 준비하고 두 자식 로더 A·B에 각각 로딩을 요청하면 다음 차이가 난다.

| 클래스를 찾은 곳 | 같은 타입인가? | A 객체를 B 타입으로 캐스팅 |
|---|---|---|
| 공통 부모가 찾아 두 자식에게 반환 | 같음 | 성공 |
| 부모는 찾지 못해 자식이 각자 정의 | 다름 | 실패 |

두 번째 행에서는 `ClassCastException`이 발생한다.

두 경우 모두 `getName()`은 `demo.Plugin`이다. 배포한 두 애플리케이션 사이에서 이름이 같은데 캐스팅이 실패한다면 양쪽 클래스의 `getClassLoader()`도 비교한다.

### Q. 부모 위임 모델(Parent Delegation Model)을 우회해야 하는 대표적인 경우와 해결 방법은?
서비스 API와 구현체의 정의 로더가 다르면 제공자를 찾을 로더를 정한다. OpenJDK 25·27에서 `DriverManager`는 플랫폼 로더가 정의하지만 초기 JDBC 제공자 탐색에는 당시 스레드 컨텍스트 로더를 쓴다. 이후 `getConnection()`에서는 호출자 로더에서 드라이버가 보이는지도 확인한다.

`ServiceLoader.load(Service.class)`는 호출 시점의 컨텍스트 로더를 쓴다. `ServiceLoader.load(Service.class, pluginLoader)`로 탐색 범위를 지정할 수도 있다. `reload()`는 기존 제공자 캐시를 비우고 같은 로더로 탐색한다. 로더나 제공자를 JVM 전역에 보관하면 재배포 뒤 이전 로더가 더 오래 남을 수 있다.

### Q. Metaspace에서 OutOfMemoryError가 발생하는 근본 원인은 무엇이며, 클래스 언로딩은 어떤 조건에서 일어나는가?
Metaspace는 클래스 메타데이터를 저장하는 네이티브 메모리 영역으로, 기본적으로 힙 크기와 무관하게 시스템 메모리 한도까지 커질 수 있다(단, `-XX:MaxMetaspaceSize`로 제한 가능). 일반 클래스의 언로딩은 defining loader가 회수 가능해야 한다. 약하게 연결된 hidden class는 로더보다 먼저 언로드될 수 있는 예외다. 즉 클래스 로더를 참조하는 것이 하나도 남지 않아야 하는데, 동적 프록시나 리플렉션 캐시, 리소스 재배포(hot deploy)를 반복하는 환경에서 이전 클래스 로더가 해제되지 않고 누적되면 Metaspace OOM으로 이어진다.

### Q. WAR 배포와 Fat JAR 실행 방식은 클래스 로딩 관점에서 어떻게 다른가?
전통적인 WAR는 서블릿 컨테이너(WAS)가 애플리케이션마다 별도의 클래스 로더 계층을 구성해 배포하고, 컨테이너 자체 클래스와 애플리케이션 클래스를 명확히 분리한다. Spring Boot의 실행 가능 JAR는 별도 컨테이너 없이 JVM에서 바로 실행되므로, 내부에 내장 라이브러리 JAR들을 포함한 구조(nested JAR)를 표준 `URLClassLoader`가 다루지 못해 자체 구현한 `LaunchedClassLoader`(Spring Boot 3.2+; 구 버전은 `LaunchedURLClassLoader`)로 내부 JAR를 인식해 로드한다.

### Q. static 초기화는 정확히 어느 시점에 일어나며, 이를 이용한 지연 초기화 패턴은 어떻게 동작하는가?
static 초기화(Initialization 단계, `<clinit>` 실행)는 해당 클래스가 처음으로 능동적으로 사용되는 시점(인스턴스 생성, 선언한 static 메서드 호출, 상수 변수가 아닌 static 필드의 사용, 초기화를 요구하는 리플렉션 등)에 JVM이 동기화해 수행한다. 성공한 초기화는 한 번만 수행되며, 실패하면 해당 클래스 정의는 오류 상태가 된다. Initialization-on-demand holder 패턴은 싱글턴을 감싸는 중첩 static 클래스를 만들어, 외부 클래스가 로드되어도 내부 홀더 클래스는 능동 사용 전까지 초기화를 미룰 수 있는 특성(로딩·링크는 먼저 일어날 수 있음)을 이용해 락 없이 지연 초기화와 스레드 안전성을 동시에 확보한다.

### Q. static 초기화에서 외부 호출이 실패하면 다음 접근 때 다시 시도되는가?
A. 같은 클래스 정의에서는 재시도되지 않는다. JLS 25 §12.4.2에 따라 첫 초기화 실패가 Error가 아니면 보통 `ExceptionInInitializerError`로 감싸지고, 해당 클래스는 erroneous 상태가 되어 후속 능동 사용에서 `NoClassDefFoundError`가 발생한다. 네트워크 재시도 가능한 초기화를 정적 블록에 숨기면 일시 장애가 클래스 전체의 지속 실패로 바뀔 수 있다.

### Q. static final이면 모두 초기화 없이 사용할 수 있는 상수인가?
A. `static final int N = 3`처럼 기본 타입이나 `String`을 컴파일 타임 상수 식으로 초기화한 상수 변수는 선언 클래스를 초기화하지 않고 읽을 수 있다. `static final Integer`나 `static final int N = load()`를 읽으면 아직 초기화되지 않은 선언 클래스의 초기화가 시작된다. 컴파일 타임 상수 값은 사용하는 쪽의 클래스 파일에 기록되므로 라이브러리의 상수 값만 바꾸고 사용 코드를 재컴파일하지 않으면 예전 값을 계속 읽을 수 있다. 초기화가 재귀적으로 현재 스레드에 다시 요청되면 초기화 전 기본값을 관찰할 수 있으므로 순환 static 의존성도 피한다.

## 관련 개념
- [런타임 데이터 영역](런타임%20데이터%20영역.md)
- [메모리 누수](메모리%20누수.md)
- [JIT 컴파일러](JIT%20컴파일러.md)

## 참고 자료

- [JVMS 25 §5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html) — 로딩·링크·타입 식별·초기화 실패.
- [JLS 25 §12](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html) — 초기화 트리거·상수 예외·재귀 초기화와 §12.7의 defining loader 회수 및 클래스 언로딩 조건.
- [JLS 25 §13.4.9](https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html#jls-13.4.9) — 공개 상수 값을 바꿨을 때 기존 바이너리에 남는 값.
- [Java SE 25 ClassLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassLoader.html) — 부모 위임·platform/system loader·모듈.
- [Java SE 25 Class.forName](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html#forName(java.lang.String,boolean,java.lang.ClassLoader)) — 탐색에 사용할 로더와 초기화 여부.
- [Spring Boot 4.1.1 LaunchedClassLoader 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/loader/spring-boot-loader/src/main/java/org/springframework/boot/loader/launch/LaunchedClassLoader.java) — 실행 JAR 로더, 3.2.0부터 제공.
- [Java SE 25 DriverManager](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/DriverManager.html) — 서비스 제공자 초기 탐색과 드라이버 사용 시 호출자 로더 가시성.
- [Java SE 25 ServiceLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html) — 명시적 로더, 컨텍스트 로더 선택과 `reload()`의 제공자 캐시 초기화.
- [Java SE 25 URLClassLoader.close](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URLClassLoader.html#close()) — 새 로딩 중단, 기존·부모 클래스 접근, 동시 로딩 중 close의 미정의 결과.
- [Java SE 25 Thread.contextClassLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html#setContextClassLoader(java.lang.ClassLoader)) — 현재 스레드의 컨텍스트 로더 설정.
