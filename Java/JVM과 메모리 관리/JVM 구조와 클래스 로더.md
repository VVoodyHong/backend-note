---
category: "Java/JVM과 메모리 관리"
tags: ["java", "jvm", "classloader", "바이트코드"]
aliases: ["JVM 아키텍처", "클래스 로딩", "Class Loader"]
updated: 2026-12-20
---

# JVM 구조와 클래스 로더

## 핵심 정의
JVM(Java Virtual Machine)은 클래스 정의를 로드하고 검증한 뒤 자바 바이트코드(bytecode)를 실행한다. 클래스 로더(class loader)는 클래스 정의를 직접 찾거나 부모 로더에 탐색을 맡긴다. 이름이 같아도 [[#Q. 이름이 같은 클래스인데 왜 캐스팅이 실패할까?|실제로 정의한 로더가 다르면 타입이 달라진다]].

## 동작 원리 / 구조

### 클래스 로딩 3단계
클래스를 로드하면 정적 블록도 곧바로 실행될까? `Target`에는 `static final int VALUE = 7`, `static final Integer BOXED = 8`과 정적 블록이 있다. `main`에서 한 동작씩 실행하고 정적 블록이 몇 번 실행됐는지 누적으로 센다.

| `main`에서 수행한 동작 | 정적 블록 실행 누계 |
|---|---:|
| `Class.forName(name, false, loader)` | 0 |
| `new Target[1]`과 `Target.VALUE` 읽기 | 0 |
| `Target.BOXED` 읽기 | 1 |
| 다시 `Class.forName(name, true, loader)` | 1 |

배열 생성은 원소를 만들지 않는다. `VALUE`는 컴파일 타임 상수다. `BOXED`는 [[#Q. static final이면 모두 초기화 없이 사용할 수 있는 상수인가?|같은 static final이어도 상수 변수가 아닌]] `Integer` 필드라 처음 읽을 때 `Target`을 초기화한다.

Java 11 이상에서 `InitOrder.java`로 저장하고 `java InitOrder.java`로 실행한다. `Target 초기화`는 `7`과 `8` 중 어느 값을 읽기 직전에 출력될까?

```java
class InitOrder {
    static class Target {
        static final int VALUE = 7;
        static final Integer BOXED = 8;
        static { System.out.println("Target 초기화"); }
    }

    public static void main(String[] args) throws ClassNotFoundException {
        String name = InitOrder.class.getName() + "$Target";
        ClassLoader loader = InitOrder.class.getClassLoader();
        Class.forName(name, false, loader);
        System.out.println("로드 완료");
        Target[] values = new Target[1];
        System.out.println(values.length + ": " + Target.VALUE); // 1: 7
        System.out.println(Target.BOXED); // 초기화 메시지 뒤에 8 출력
        Class.forName(name, true, loader);
        System.out.println("완료");
    }
}
```

```text
로드 완료
1: 7
Target 초기화
8
완료
```

`Target.BOXED`를 읽으려면 먼저 `Target`을 초기화해야 하므로 `Target 초기화`가 `8`보다 먼저 출력된다. 앞선 `Class.forName` 호출에서 로드를 이미 마쳤어도 여기까지 초기화가 미뤄진다. 이 차이를 이용해 [[#Q. `static` 필드로 첫 사용까지 초기화를 미루려면?|객체를 처음 요청할 때까지 생성을 미루는 방법]]도 있다.

1. **로딩(loading)** — 클래스의 바이너리 정의를 찾고 JVM이 이를 표현할 클래스를 만든다. HotSpot에서는 클래스 메타데이터를 메타스페이스(Metaspace)에 두고, 리플렉션으로 받는 `Class` 객체는 힙에 둔다.
2. **링크(linking)** — 클래스가 실행에 필요한 상태를 갖추도록 준비한다.
   - 검증(verification) 단계에서 바이트코드가 JVM 명세의 제약을 지키는지 확인한다.
   - 준비(preparation) 단계에서 정적 필드의 저장 공간을 마련하고 기본값을 넣는다. `VALUE`는 `0`, `BOXED`는 `null`에서 시작한다.
   - 해석(resolution) 단계에서 클래스·필드·메서드를 이름 등으로 나타낸 심볼 참조를 실제 대상으로 연결한다. JVM은 해당 참조를 처음 사용할 때까지 이 작업을 미룰 수 있다.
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

- `String` 같은 핵심 클래스는 부트스트랩 로더가 정의한다. 플랫폼 로더는 그중 부트스트랩 로더가 담당하지 않는 플랫폼 클래스를 정의한다.
- 애플리케이션 로더는 클래스패스와 애플리케이션 모듈에서 클래스를 찾는다. 위 예에서는 플러그인을 담당하는 사용자 정의 로더가 이 로더를 부모로 삼았다.

기본 `ClassLoader.loadClass`는 먼저 이 로더가 이미 로딩한 클래스인지 확인한다. 처음 보는 이름이면 부모에게 위임하고, 부모가 찾지 못하면 자신의 `findClass`로 찾는다. 따라서 자식에게 로딩을 요청해도 실제 클래스를 정의한 쪽은 부모일 수 있다. 핵심 클래스가 공통 정의를 사용하는 데 이 위임 관계가 기여한다.

## 실무 관점
- **같은 이름인데 캐스팅이 실패하면** [[#Q. 이름이 같은 클래스인데 왜 캐스팅이 실패할까?|공통 부모가 정의한 경우와 자식이 각자 정의한 경우]]를 구분한다. Spring Boot DevTools는 재시작할 때 개발 중인 클래스를 읽는 로더를 교체한다. 재시작 뒤에도 남아 있는 객체라면 두 타입의 바이너리 이름과 `getClassLoader()`가 돌려준 정의 로더를 비교한다.
- **IDE에서는 되고 `java -jar`에서만 실패하면** 해당 라이브러리가 Spring Boot 실행 JAR의 `BOOT-INF/lib`에 들어갔는지와 [[#Q. WAR 배포와 Fat JAR 실행 방식은 클래스 로딩 관점에서 어떻게 다른가?|실행 방식별 클래스 로더]]를 확인한다.
- **실행할 때 처음 실패한 원인**을 찾는다. 요청한 클래스 자체를 못 찾으면 `ClassNotFoundException`이 날 수 있다. JVM에 필요한 정의가 없거나 [[#Q. static 초기화에서 외부 호출이 실패하면 다음 접근 때 다시 시도되는가?|이전 초기화가 실패한 클래스]]를 다시 사용하면 `NoClassDefFoundError`가 날 수 있다.
  - `Class.forName(name)`은 호출 클래스의 정의 로더로 찾아 초기화한다. `Class.forName(name, false, loader)`는 초기화를 요청하지 않으므로 이전에 초기화가 실패한 클래스도 조회할 수 있다.
- **API는 보이는데 구현체가 없다면** `Thread.currentThread().getContextClassLoader()`로 스레드의 컨텍스트 클래스 로더(Thread Context Class Loader, TCCL)를 확인한다. [[#Q. 서비스 구현체는 어느 클래스 로더로 찾는가?|서비스 탐색에 쓰는 로더]]는 API를 정의한 로더와 다를 수 있다.

### close와 클래스 언로딩은 다르다

`URLClassLoader.close()`를 호출하면 로더가 연 파일이 닫히고 그 로더가 새로 읽어야 할 클래스·리소스는 더 가져올 수 없다. 이미 로드했거나 부모 로더가 찾은 클래스는 계속 사용할 수 있다. 다른 스레드가 로드하는 도중에 닫으면 결과가 정의되지 않으므로, 사용하는 작업부터 끝낸다.

플러그인 JAR에서 `demo.Plugin`을 정의하고 애플리케이션의 static 캐시에 `Class<?>`만 남겼다. Serial GC를 사용한 JBR 25·Oracle JDK 27에서 로더를 닫은 뒤에도 인스턴스 생성 없이 정적 메서드를 호출할 수 있었다. 그 상태에서 같은 프로세스 번호(PID)에 두 `jcmd` 명령을 실행했다.

`VM.classloader_stats`의 `Classes`는 로더가 정의한 클래스 수를 보여 준다. 기본 `GC.class_histogram`은 Java 힙에 남은 인스턴스를 클래스별로 집계한다.

| 시점 | 로더의 `Classes` | `demo.Plugin` 행 |
|---|---|---|
| close 후 캐시 유지 | 1 | 없음 |
| 캐시 제거 후 GC 요청 | 로더 행 사라짐 | 없음 |

인스턴스가 없어도 캐시에 남은 `Class<?>`가 로더를 살려 둘 수 있다. 캐시를 비운 뒤에는 로더의 약한 참조가 지워지고 `-Xlog:class+unload=info`에 `unloading class demo.Plugin`이 찍혔다. 실제 서비스에서 어느 참조가 로더를 붙잡는지 확인하려면 [[힙덤프와 스레드덤프 분석#힙덤프 분석 개념|힙덤프에서 GC 루트로 이어지는 경로]]를 조사한다. Metaspace 사용량과 프로세스 상주량은 별도 지표로 읽는다.

재배포·플러그인 교체 뒤 [[#Q. 재배포할 때마다 Metaspace가 커지는 이유는?|Metaspace가 계속 커지면]] 이전 클래스의 인스턴스, 캐시, 살아 있는 스레드의 TCCL이 이전 로더를 붙잡는지 확인한다. 스레드 풀 작업에서 TCCL을 잠시 교체했다면 `finally`에서 **이전 로더를 복원**한다. 무조건 `null`로 지우면 같은 스레드를 다시 쓰는 다음 작업의 서비스 탐색을 바꿀 수 있다. 자원 닫기와 참조 수명 정리가 모두 필요하다.

## 심화 Q&A

### Q. 이름이 같은 클래스인데 왜 캐스팅이 실패할까?
타입을 나누는 기준은 클래스의 바이너리 이름과 **실제 정의한 로더**다. 같은 `demo.Plugin` 클래스 파일을 준비하고 두 자식 로더 A·B에 각각 로딩을 요청하면 다음 차이가 난다.

| 클래스를 찾은 곳 | 같은 타입인가? | A 객체를 B 타입으로 캐스팅 |
|---|---|---|
| 공통 부모가 찾아 두 자식에게 반환 | 같음 | 성공 |
| 부모는 찾지 못해 자식이 각자 정의 | 다름 | 실패 |

두 번째 행에서는 `ClassCastException`이 발생한다.

두 경우 모두 `getName()`은 `demo.Plugin`이다. 배포한 두 애플리케이션 사이에서 이름이 같은데 캐스팅이 실패한다면 양쪽 클래스의 `getClassLoader()`도 비교한다.

### Q. 서비스 구현체는 어느 클래스 로더로 찾는가?
`ServiceLoader.load(Service.class)`는 호출 시점의 스레드 컨텍스트 클래스 로더를 선택한다. 구현체는 필요할 때 찾는다. 아래 인사말 예제에서 구현체의 생성자가 처음 실행되는 시점은 `findFirst()`를 호출할 때다.

- **플러그인**은 `ServiceLoader.load(Service.class, pluginLoader)`로 탐색 범위를 지정할 수 있다. `reload()`는 제공자 캐시를 비운다. 다음 조회에서 같은 로더로 다시 찾는다. 로더나 제공자를 JVM 전역에 보관하면 재배포 뒤 이전 로더가 남을 수 있다.
- **JDBC**는 부모 로더가 자식 쪽 드라이버를 찾아야 하는 경우다. OpenJDK 25·27의 플랫폼 로더가 `DriverManager`를 정의하지만, 초기 제공자 탐색에는 당시 스레드의 컨텍스트 로더를 쓴다. 이후 `getConnection()`에서는 호출자 로더에서 드라이버가 보이는지도 확인한다.

#### 모듈 선언과 클래스패스에서 서비스 찾기

`greeting.app`은 인사말 인터페이스만 안다. 구현 패키지를 내보내지 않아도 `ServiceLoader`가 구현체를 찾을 수 있을까? 아래 여섯 파일로 만든 JAR는 모듈 경로에서 `안녕`을, 클래스패스에서 `없음`을 출력한다. 빈 작업 디렉터리에서 각 경로에 파일을 만든다.

`src/greeting.api/module-info.java`

```java
module greeting.api {
    exports greeting;
}
```

`src/greeting.api/greeting/Greeting.java`

```java
package greeting;
public interface Greeting {
    String text();
}
```

`src/greeting.impl/module-info.java`

```java
module greeting.impl {
    requires greeting.api;
    provides greeting.Greeting
        with impl.KoreanGreeting;
}
```

`src/greeting.impl/impl/KoreanGreeting.java`

```java
package impl;
public class KoreanGreeting implements greeting.Greeting {
    public String text() { return "안녕"; }
}
```

`src/greeting.app/module-info.java`

```java
module greeting.app {
    requires greeting.api;
    uses greeting.Greeting;
}
```

`src/greeting.app/app/Main.java`

```java
package app;
import greeting.Greeting;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        var text = ServiceLoader.load(Greeting.class)
                .findFirst().map(Greeting::text);
        System.out.println(text.orElse("없음"));
    }
}
```

Bash에서 JDK의 `javac`, `jar`, `java`를 쓴다. `src`의 상위 디렉터리에서 컴파일하면 세 모듈이 `out` 아래에 생긴다. 먼저 모듈 경로에서, 이어서 **같은 JAR**를 클래스패스에서 실행한다.

```bash
javac --module-source-path src -d out \
  -m greeting.app,greeting.impl
mkdir mods
for m in greeting.api greeting.impl greeting.app
do
  jar --create --file "mods/$m.jar" -C "out/$m" .
done
java -p mods -m greeting.app/app.Main
java -cp 'mods/*' app.Main
```

모듈 경로에서는 `uses`와 `provides`가 연결된다. 클래스패스에서는 이 선언으로 구현체를 찾지 못한다. 두 번째 실행에서도 `안녕`이 나오게 하려면 같은 디렉터리에서 구현 JAR에 **서비스 설정 파일**을 추가한다.

```bash
mkdir -p META-INF/services
echo impl.KoreanGreeting > META-INF/services/greeting.Greeting
jar --update --file mods/greeting.impl.jar \
  META-INF/services/greeting.Greeting
java -cp 'mods/*' app.Main
```

이제 클래스패스에서도 `안녕`이 나온다. 설정 파일에 적은 `impl.KoreanGreeting`의 인수 없는 공개 생성자를 호출한다. JBR 25와 Oracle JDK 27에서 세 실행 결과가 같았다.

#### 같은 제공자를 다시 찾으면 객체도 같을까?

위 예제에서 `KoreanGreeting`에 인수 없는 공개 생성자를 추가하고 그 안에서 `생성`을 출력했다. `ServiceLoader.load(Greeting.class)`가 반환한 로더 하나로 조회할 때 생성자가 총 몇 번 실행될까? 모듈 경로에서 JBR 25와 Oracle JDK 27로 확인한 결과다.

| 호출 순서 | 생성 횟수 | 결과 |
|---|---:|---|
| `load()` | 0 | 로더 준비 |
| 첫 `findFirst()` | 1 | 객체 A |
| 두 번째 `findFirst()` | 1 | 객체 A |
| `reload()` | 1 | 캐시 비움 |
| 세 번째 `findFirst()` | 2 | 새 객체 B |

두 번째 조회까지는 `Optional`에서 꺼낸 값을 `==`로 비교하면 `true`다. 캐시를 비운 뒤에도 앞서 받은 A를 가리키는 참조는 남아 있다. 새로 얻은 B와 비교하면 `false`다.

#### 구현체를 찾는 조건과 직접 호출하는 조건

다음 변경은 각각 위의 **원래 소스**에서 시작한다. 수정할 때마다 빈 출력 디렉터리에 다시 컴파일한다. 예를 들어 `javac`의 `-d out`을 `-d changed`로 바꿨다면 `java -p changed -m greeting.app/app.Main`으로 실행한다. 앞서 만든 `mods`의 JAR는 그대로 남아 있다.

- 앱에서 `uses`만 빼면 컴파일은 되지만 `ServiceLoader.load()`에서 `ServiceConfigurationError`가 난다.
- 앱에 `requires greeting.impl`을 더하고 `main`에 `System.out.println(new impl.KoreanGreeting().text());`를 추가한다. 구현 모듈이 `impl` 패키지를 내보내지 않아서 컴파일이 실패한다.
  - **이 변경을 유지한 채** 구현 모듈에 `exports impl`을 추가하고 `provides`를 뺀다. 직접 호출은 `안녕`, 공급자 탐색은 `없음`을 출력한다.

### Q. 재배포할 때마다 Metaspace가 커지는 이유는?
이전 클래스 로더가 계속 참조되면 일반 클래스의 메타데이터가 남는다. 재배포할 때마다 프록시나 리플렉션 캐시에 이전 클래스·인스턴스가 쌓이는지 확인한다. 일반 클래스는 정의한 로더가 회수 가능해야 언로드될 수 있다. 약하게 연결된 숨은 클래스(hidden class)는 로더보다 먼저 언로드될 수 있다.

Metaspace는 네이티브 메모리를 쓴다. 힙에 여유가 있어도 시스템의 가용 메모리가 부족하거나 `-XX:MaxMetaspaceSize` 제한에 걸리면 `OutOfMemoryError`가 발생할 수 있다.

### Q. WAR 배포와 Fat JAR 실행 방식은 클래스 로딩 관점에서 어떻게 다른가?
외부 서블릿 컨테이너에 WAR를 배포하면 컨테이너가 앱마다 클래스 로더 계층을 구성한다. 이때는 컨테이너의 공통 라이브러리와 앱 내부 라이브러리 중 어느 쪽이 실제 클래스를 정의했는지 확인한다.

Spring Boot 실행 JAR는 런처가 중첩된 JAR를 읽을 로더를 준비한다. Spring Boot 3.2부터 `LaunchedClassLoader`를 쓰며 이전 버전에서는 `LaunchedURLClassLoader`라는 이름을 사용했다.

### Q. `static` 필드로 첫 사용까지 초기화를 미루려면?
지연시킬 필드를 별도 중첩 클래스에 두고 처음 필요할 때 읽는다. 필드가 상수 변수가 아니면 이 읽기가 선언 클래스의 초기화를 유발한다.

인스턴스 생성, 클래스가 선언한 `static` 메서드 호출, 초기화를 요구하는 리플렉션도 계기가 된다. JVM은 클래스 정의마다 초기화를 동기화하며 실행할 코드가 있으면 `<clinit>`을 호출한다. 성공하면 한 번으로 끝나고, 실패하면 해당 정의가 오류 상태가 된다.

필드를 읽을 때는 **그 필드를 선언한 클래스**를 본다. 앞의 `Target`을 상속한 `Child`에 `Child 초기화`를 출력하는 정적 블록만 추가하자. 새 JVM에서 `System.out.println(Child.BOXED);`를 실행하면 `Target 초기화` 다음에 `8`이 나온다. `BOXED`를 상속받은 `Child`의 메시지는 이어서 `new Child()`를 실행할 때 나온다.

지연 초기화 홀더(initialization-on-demand holder)를 두 스레드로 확인해 보자. 처음 [[#클래스 로딩 3단계|정적 블록 실행 순서를 확인한]] `InitOrder.java`의 `Target` 안에 아래 코드를 넣는다. 여기까지만 바꾸면 `main`이 `instance()`를 호출하지 않으므로 출력은 그대로다.

```java
static class Holder {
    static final Object INSTANCE = new Object();
    static { System.out.println("Holder 초기화"); }
}

static Object instance() { return Holder.INSTANCE; }
```

파일 맨 위에 `import java.util.concurrent.*;`를 추가하고 `main`의 `throws ClassNotFoundException`을 `throws Exception`으로 바꾼다. `Target.BOXED` 출력 직후에 아래 코드를 넣고 `java InitOrder.java`를 다시 실행한다.

`start.countDown()`으로 두 스레드에 `instance()` 호출을 허용한다. `8`과 `완료` 사이에서 초기화 메시지의 횟수와 두 객체의 참조가 같은지 확인한다.

```java
var start = new CountDownLatch(1);
Callable<Object> read = () -> {
    start.await();
    return Target.instance();
};
var a = new FutureTask<>(read);
var b = new FutureTask<>(read);
new Thread(a).start();
new Thread(b).start();
start.countDown();
System.out.println(a.get() == b.get());
```

| 같은 실행에서 한 동작 | 실행된 초기화 |
|---|---|
| `Target`을 로드하고 `VALUE` 읽기 | 없음 |
| 이어서 `Target.BOXED` 읽기 | `Target` 1회 |
| 두 스레드에 `Target.instance()` 호출 허용 | `Holder` 1회 · 같은 객체 반환 |

JBR 25.0.3과 Oracle JDK 27.0.1.1에서 `Holder 초기화` 한 줄과 `true`가 출력됐다. 어느 스레드가 먼저 읽든 JVM이 `Holder`의 초기화를 동기화하므로 두 스레드가 같은 객체를 받는다. `Holder`의 로딩과 링크는 그보다 먼저 이뤄질 수 있다.

### Q. static 초기화에서 외부 호출이 실패하면 다음 접근 때 다시 시도되는가?
초기화가 실패한 클래스는 같은 정의에서 재시도하지 않는다. 처음 던진 예외가 `Error` 계열이 아니면 보통 `ExceptionInInitializerError`로 감싼다. 이후 초기화가 필요한 접근에서는 `NoClassDefFoundError`가 난다(JLS 25 §12.4.2).

재시도가 필요한 외부 호출을 정적 초기화에 넣으면 일시 장애가 클래스 전체의 지속적인 실패로 이어질 수 있다.

설정이 준비되면 `Target.BOXED`가 `8`을 읽도록 했다. 로더 A에서 처음 초기화할 때는 설정 조회가 실패했다. 그 뒤 설정을 복구하고 같은 `Target.class`로 다시 초기화를 요청했다. JBR 25와 Oracle JDK 27에서 다음을 관측했다.

| 정의 로더 | `BOXED` 접근 결과 |
|---|---|
| 기존 A | `NoClassDefFoundError` |
| 새 B | `8` |

새 자식 로더가 A에 위임한 경우도 A와 같은 `Class` 객체를 받아 실패했다. B가 정의한 `Class`는 별도의 초기화 상태를 가졌다.

### Q. static final이면 모두 초기화 없이 사용할 수 있는 상수인가?
기본 타입이나 `String`인 `static final` 필드를 `static final int N = 3`처럼 상수 식으로 초기화하면 컴파일 타임 상수가 된다. 선언한 클래스를 초기화하지 않고도 이 값을 읽을 수 있다.

`static final Integer`나 `static final int N = load()`는 상수 변수가 아니다. 선언한 클래스가 아직 초기화되지 않았다면 첫 읽기에서 초기화한다.

라이브러리 `Limits`에 `public static final int VALUE`와 `public static final Integer BOXED`를 선언하고 둘 다 `7`로 초기화했다. `Client`는 `Limits.VALUE`와 `Limits.BOXED`를 차례로 출력한다.

먼저 두 초기값을 `9`로 바꾼 라이브러리만 교체했다. 그다음에는 같은 `Client.java`도 새 라이브러리로 다시 컴파일했다. JBR 25와 Oracle JDK 27의 결과는 같았다.

| 실행 조합 | `VALUE` 출력 | `BOXED` 출력 |
|---|---:|---:|
| 처음 컴파일한 두 클래스 | 7 | 7 |
| 라이브러리만 교체 | 7 | 9 |
| 호출자도 재컴파일 | 9 | 9 |

기존 `Client.class`의 `javap -c`에는 `VALUE`를 읽는 자리에 `bipush 7`이 있고 `BOXED`를 읽는 자리에 `getstatic`이 있다. 상수 값은 호출자에 기록되고, `BOXED`는 실행 중 라이브러리의 필드에서 읽는다.

#### 초기화 도중 다른 정적 필드를 먼저 읽으면

같은 스레드가 초기화 중인 클래스를 다시 사용하면 아직 대입되지 않은 필드의 기본값도 읽을 수 있다. `Trace.java`로 저장해 `java Trace.java`로 실행하면 JBR 25와 Oracle JDK 27에서 `0 7 7`이 출력된다.

```java
class Trace {
    static final int a = readB();
    static final int b = Integer.parseInt("7");
    static int readB() { return b; }

    public static void main(String[] args) {
        System.out.println(a + " " + b + " " + readB());
    }
}
```

`a`를 초기화할 때 부른 `readB()`는 `b`의 기본값 0을 읽는다. 그다음 `parseInt()`가 7을 반환해 `b`에 대입한다. `main`에서 다시 부른 `readB()`는 7을 반환하지만 이미 정해진 `a`의 값은 0으로 남는다.

## 관련 개념
- [런타임 데이터 영역](런타임%20데이터%20영역.md)
- [메모리 누수](메모리%20누수.md)
- [클래스 파일 구조와 바이트코드](../JVM%20심화/클래스%20파일%20구조와%20바이트코드.md) — 배포 JDK가 클래스 자체를 읽지 못할 때와 호출할 메서드만 없을 때의 오류를 비교한다.

## 참고 자료

### 클래스의 로딩과 초기화

- [JVMS 25 §5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html) — 로딩·링크·타입 식별·초기화 실패.
- [JLS 25 §12](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html) — 초기화 트리거·상수 예외·동시 초기화와 실패 처리, §12.7의 defining loader 회수와 클래스 언로딩 조건.
- [JLS 25 §13.4.9](https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html#jls-13.4.9) — 공개 상수 값을 바꿨을 때 기존 바이너리에 남는 값.
- [Java SE 25 Class.forName](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html#forName(java.lang.String,boolean,java.lang.ClassLoader)) · [Class.getClassLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html#getClassLoader()) — 탐색에 사용할 로더와 초기화 여부, 로드된 타입의 정의 로더.
- [Java SE 25 CountDownLatch](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html)와 [FutureTask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/FutureTask.html) — 첫 접근 시점을 제어하는 신호와 각 스레드의 반환값 확인.

### 로더 위임과 클래스의 수명

- [Java SE 25 ClassLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassLoader.html) — 부모 위임·platform/system loader·모듈.
- [Java SE 25 URLClassLoader.close](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URLClassLoader.html#close()) — 새 로딩 중단, 기존·부모 클래스 접근, 동시 로딩 중 close의 미정의 결과.
- [JDK 25 jcmd](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html) — 클래스 로더 통계와 Java 힙 히스토그램.
- [Spring Boot 4.1.1 LaunchedClassLoader 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/loader/spring-boot-loader/src/main/java/org/springframework/boot/loader/launch/LaunchedClassLoader.java) — 실행 JAR 로더, 3.2.0부터 제공.
- [Spring Boot 4.1.1 DevTools](https://github.com/spring-projects/spring-boot/blob/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/using/devtools.adoc#L124-L132) — 기본 로더를 유지하고 재시작할 때 개발 중인 클래스의 로더를 교체하는 동작.

### 서비스 제공자와 실행 경로

- [Java SE 25 Thread.contextClassLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html#setContextClassLoader(java.lang.ClassLoader)) — 현재 스레드의 컨텍스트 로더 설정.
- [Java SE 25 DriverManager](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/DriverManager.html) — 서비스 제공자 초기 탐색과 드라이버 사용 시 호출자 로더 가시성.
- [Java SE 25 ServiceLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html) — 컨텍스트 로더 선택, 모듈·클래스패스의 제공자 등록, 지연 생성과 `reload()`의 캐시 초기화.
- [Java SE 25 JAR 명세](https://docs.oracle.com/en/java/javase/25/docs/specs/jar/jar.html#modular-jar-files) — 동일한 모듈 JAR를 모듈 경로나 클래스패스에 둘 때 적용하는 규칙.
- [JDK 25 javac](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html) · [JDK 27 jar](https://docs.oracle.com/en/java/javase/27/docs/specs/man/jar.html) · [Java 런처](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — 모듈별 컴파일, JAR 생성·갱신과 모듈 경로·클래스패스 실행.
