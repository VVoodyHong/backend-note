---
category: "Java/예외 처리와 IO"
tags: ["java", "예외처리", "자원관리", "autocloseable"]
aliases: ["AutoCloseable"]
updated: 2026-12-20
---

# try-with-resources

## 핵심 정의
try-with-resources는 파일이나 연결 같은 자원을 `try` 블록의 실행 범위에 묶는다. 컴파일러는 `try` 괄호에 등록한 자원의 `close()` 호출을 코드에 넣는다. 블록에서 정상적으로 반환하거나 예외가 전파될 때 이 호출이 실행된다.

이 문법은 Java 7부터 `AutoCloseable` 객체에 적용된다. 입출력(I/O) 자원에 쓰이는 하위 인터페이스 `Closeable`의 `close()`는 checked 예외를 `IOException`으로 좁힌다. Java 9부터는 이미 선언했고 재할당하지 않는 변수(effectively final)도 괄호에서 참조할 수 있다.

## 동작 원리 / 구조

컴파일러는 try-with-resources를 내부적으로 `try-finally`로 변환한다. 여러 자원 선언은 코드에서 `;`로 구분하고, 닫을 때는 초기화가 끝난 자원을 선언의 역순으로 닫는다.

새 작업 디렉터리에서 `printf '%s' ABC > data.txt`로 [[Java NIO#파일의 세 바이트가 버퍼를 지나는 과정|세 바이트짜리 data.txt]]를 만든다. 그곳에서 Java 11 이상 JShell을 열고 아래 메서드를 선언한다. `firstLine(Path.of("data.txt"))`를 실행하면 `"ABC"`를 돌려준다.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.charset.StandardCharsets;

static String firstLine(Path path) throws IOException {
    try (var br = Files.newBufferedReader(
            path, StandardCharsets.UTF_8)) {
        return br.readLine();
    }
}
```

파일이 한 바이트도 없으면 `null`, 첫 글자가 줄바꿈이면 길이 0인 문자열이다. 두 경우 모두 먼저 리더를 닫는다. 줄의 내용 대신 [[#지연 실행 결과를 반환해도 자원 수명은 연장되지 않는다|나중에 읽을 스트림을 반환하면]] 이 순서가 문제가 된다.

**억제 예외**(suppressed exception)는 발생 순서가 다른 두 실패를 함께 기록한다. 본문이 실패한 뒤 `close()`도 실패하면, 컴파일러가 배치한 `addSuppressed()` 호출이 [[#본문과 `close()`가 함께 실패할 때 컴파일러가 만드는 흐름|닫기 실패를 본문 예외에 붙인다]].

`R1` 다음 `R2`를 선언한다. 실패하면 본문은 `본문`, 닫기는 자원 이름, `R2` 초기화는 `R2 초기화`를 예외 메시지로 사용한다. 각 실패에서 억제 기능을 켠 서로 다른 예외 객체를 던진다. 호출자가 받는 **주 예외**(primary exception)와 그 예외에 붙은 억제 목록을 비교한다.

| 실패한 단계 | 닫기 순서 | 주 예외 | 억제 목록 |
|---|---|---|---|
| 없음 | R2 → R1 | 없음 | — |
| 본문과 두 닫기 | R2 → R1 | `본문` | `R2`, `R1` |
| 두 닫기만 | R2 → R1 | `R2` | `R1` |
| R2 초기화만 | R1 | `R2 초기화` | `[]` |
| R2 초기화와 R1 닫기 | R1 | `R2 초기화` | `R1` |

아래 코드는 본문과 두 닫기가 모두 실패하는 경우다. `e.getMessage()`는 주 예외의 메시지 `본문`을, `e.getSuppressed()`는 닫기 예외를 `R2`, `R1` 순서로 돌려준다.

```java
try (AutoCloseable r1 = () -> { throw new Exception("R1"); };
     AutoCloseable r2 = () -> { throw new Exception("R2"); }) {
    throw new Exception("본문");
} catch (Exception e) {
    System.out.println(e.getMessage()); // 본문
    for (Throwable failure : e.getSuppressed()) {
        System.out.println(failure.getMessage()); // R2, 다음 줄 R1
    }
}
```

본문과 커스텀 `close()`가 같은 `Throwable` 인스턴스를 던지면 `addSuppressed()`가 자신을 등록하려다 `IllegalArgumentException`을 던진다. 주 예외의 억제 기능을 껐다면 별개인 닫기 예외의 기록도 생략된다.

### 본문과 `close()`가 함께 실패할 때 컴파일러가 만드는 흐름

[[#동작 원리 / 구조|파일 첫 줄을 반환하는 firstLine 메서드]]의 본문을 풀어 쓴 예다. `readLine()`이 실패하면 그 예외를 `primaryExc`에 보관한다. `close()`에서도 예외가 발생하면 `primaryExc.addSuppressed(...)`로 [[#Q. 본문과 자원 정리가 모두 실패할 때 어느 예외가 먼저 보이는가?|두 실패를 함께 전달]]한다.

```java
java.io.BufferedReader br = java.nio.file.Files.newBufferedReader(
        path, java.nio.charset.StandardCharsets.UTF_8);
Throwable primaryExc = null;
try {
    return br.readLine();
} catch (Throwable t) {
    primaryExc = t;
    throw t;
} finally {
    if (br != null) {
        if (primaryExc != null) {
            try {
                br.close();
            } catch (Throwable suppressedExc) {
                primaryExc.addSuppressed(suppressedExc);
            }
        } else {
            br.close();
        }
    }
}
```

### 어떤 변수가 닫기 대상이 되는가?

[[#중첩 생성자의 실패와 소유권|자원 초기화 도중 실패하면]] 그 전에 초기화된 자원만 역순으로 닫으며, 값이 `null`인 자원은 건너뛴다. `System.exit()`로 JVM 종료가 시작되면 현재 블록의 `close()`가 호출되기 전에 JVM이 끝날 수 있다. [[스레드 생명주기와 상태#JVM 종료와 스레드 정리]] 참고.

Java 9부터는 이미 초기화한 `final` 또는 사실상 `final` 변수를 `try` 괄호에 넣을 수 있다. 같은 `firstLine` 메서드의 본문을 아래 코드로 바꾸면 `br`의 기존 참조를 자원으로 등록한다.

```java
java.io.BufferedReader br = java.nio.file.Files.newBufferedReader(path);
try (br) {
    return br.readLine();
}
```

## 실무 관점
- **누가 닫을까?** 이 코드에서 연 파일과 직접 생성한 JDBC `Statement`를 `try`에 등록한다. 파일이나 소켓의 수명을 책임지는 래퍼라면 `AutoCloseable`을 구현해 내부 자원까지 닫도록 한다.
- **무엇을 공유할까?** HikariCP에서 직접 빌린 `Connection`은 `close()`로 풀에 돌려준다. [[#Q. Spring 트랜잭션의 JDBC 연결은 누가 닫는가?|Spring 트랜잭션에 참여하는 연결]]은 어느 경로로 빌렸는지 확인한다. 애플리케이션 전체가 공유하는 풀과 클라이언트는 요청마다 닫지 않는다.
- **언제 쓰기가 끝날까?** `BufferedWriter.close()`는 버퍼에 남은 문자를 먼저 내보낸다. `write()`가 돌아와도 [[Java NIO#텍스트 작성기를 닫은 뒤 파일을 게시한다|닫는 도중 인코딩에 실패할 수 있다]]. 본문도 실패했다면 전파된 예외의 `getSuppressed()`에서 정리 중의 실패를 확인한다.

### HTTP 스트리밍 응답 본문의 소유권

JDK 기본 `HttpClient`에서 `BodyHandlers.ofInputStream()`을 사용하면 헤더를 읽은 뒤 본문을 받을 스트림이 먼저 반환된다. 오류 상태를 처리하거나 읽기를 중단하는 경로도 `try (InputStream body = response.body())` 안에서 분기해 스트림을 닫는다.

#### 같은 지연 응답을 JDK 25와 27에서 읽으면

HTTP/1.1 서버가 `200`과 본문 `AB`를 먼저 보내고 약 1.35초 뒤에 `CD`를 보내도록 했다. 요청에 `HttpRequest.Builder.timeout`을 800ms로 설정하고 `sendAsync()`에 넘기는 본문 핸들러를 바꿔 실행했다.

`ofInputStream()`은 본문을 읽을 스트림을 반환하고 `ofString()`은 본문 전체를 문자열로 모은다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 요청을 각각 새로 보냈다.

| 수신 방식 | JDK 25 | JDK 27 |
|---|---|---|
| 스트림 | `200`과 `AB`를 받고 이어서 `CD`까지 읽음 | `200`과 `AB`를 받은 뒤 다음 읽기에서 시간 초과 |
| 문자열 | 본문이 다 온 뒤 `200`과 `ABCD`를 받음 | 응답 Future 자체가 시간 초과로 실패 |

JDK 26부터 기본 클라이언트의 요청 제한은 실행 시작부터 본문 구독이 끝날 때까지의 총 시간에 적용된다. JDK 27에서 스트림을 받은 Future는 이미 성공했다. 이어서 읽을 때 `IOException`이 발생했고 원인은 `HttpTimeoutException`이었다. 문자열을 기다린 Future는 `HttpTimeoutException`으로 예외 완료됐다. 상태 코드와 본문 읽기의 성공을 각각 확인한다.

요청이 소유하는 본문은 끝까지 읽거나 닫는다. 소비하지 않은 본문은 여러 요청이 공유하는 클라이언트의 정상 종료를 지연시킬 수 있다. `HttpClient.close()`는 종료를 기다리며, 그 대기 중 인터럽트가 발생하면 `shutdownNow()`로 작업을 중단하려 시도할 수 있다. 종료 대기 뒤 호출 스레드의 인터럽트 상태를 복원한다.

### 중첩 생성자의 실패와 소유권

`Resource` 생성은 성공하고 `Wrapper` 생성자가 `IOException("wrapper")`를 던진다고 하자. 생성자가 자체 정리를 하지 않는다면 선언 위치에 따라 `Resource`를 닫는 경로가 달라진다.

- `try (Wrapper w = new Wrapper(new Resource()))`에는 초기화를 끝낸 자원 선언이 없다. `Resource.close()`는 자동으로 호출되지 않으며 호출자는 `wrapper` 예외를 받는다.
- `try (Resource r = new Resource(); Wrapper w = new Wrapper(r))`는 먼저 초기화를 끝낸 `r`을 닫은 뒤 `wrapper` 예외를 전달한다. `r.close()`도 실패하면 그 예외가 `wrapper`의 suppressed 목록에 들어간다.

호출자가 안쪽 자원도 소유한다면 두 번째 형태를 쓸 수 있다. 정상 종료 때 `Wrapper.close()`가 안쪽 자원까지 닫는 구조라면 `Resource.close()`가 두 번 호출될 수 있다. `Closeable`과 일반 `AutoCloseable`의 [[#Q. 이미 닫은 자원에 `close()`를 다시 호출해도 되는가?|반복 호출 계약]]을 확인하고 누가 안쪽 자원을 닫을지 정한다.

### 지연 실행 결과를 반환해도 자원 수명은 연장되지 않는다
다음 순서라면 호출자가 실제 읽기를 시작할 때는 이미 `BufferedReader`가 닫혀 있다.

1. `try` 안에서 `reader.lines()`로 스트림을 만들고 반환을 준비한다.
2. `try`를 나갈 때 `reader.close()`가 실행된 뒤 호출자에게 스트림이 반환된다.
3. 호출자가 `findFirst()`로 읽으면 `UncheckedIOException`이 발생한다.

`Iterator`나 `Future`를 반환할 때도 그 결과가 사용할 자원의 수명은 별도로 관리한다.

메서드가 리더를 소유하면 블록 안에서 읽기를 끝내고 읽은 값을 반환한다. 호출자가 직접 읽어야 한다면 `Files.lines()`처럼 [[Stream API#Q. 최종 연산을 끝내면 Files.lines의 파일도 자동으로 닫히는가?|호출자가 닫아야 하는 스트림]]을 반환하고 이 책임을 명시한다. 비동기 작업에서 쓸 자원은 작업이 끝날 때까지 열어 둔다.

## 심화 Q&A

### Q. 본문과 자원 정리가 모두 실패할 때 어느 예외가 먼저 보이는가?
두 예외가 서로 다른 객체라면 try-with-resources는 본문 예외를 전달한다. 억제가 활성화돼 있으면 그 예외의 `getSuppressed()`에 정리 예외가 남는다. 일반 `finally`에서 새 예외를 던지면 본문의 실패가 가려질 수 있다.

### Q. 이미 닫은 자원에 `close()`를 다시 호출해도 되는가?
`Closeable`은 이미 닫은 자원을 다시 닫아도 아무 일도 일어나지 않아야 한다. 선언할 수 있는 checked 예외도 `IOException`으로 좁혀져 있다. 상위 인터페이스인 `AutoCloseable`은 `Exception`을 허용하고 반복 호출의 안전성을 강제하지 않는다. 여러 자원을 감싼 코드에서는 실제 구현이 중복 닫기를 허용하는지와 소유자가 누구인지 확인한다.

`AutoCloseable`은 `close()`에서 `InterruptedException`을 직접 던지는 일을 피하라고 권장한다. 예를 들어 `close()` 안에서 `sleep()`이 인터럽트를 받으면 상태를 지우고 예외를 던진다. 이 예외가 본문 실패에 억제된 예외로 붙으면 취소 요청을 놓치기 쉽다.

정리가 중단될 수 있다면 남은 자원과 인터럽트 상태를 어떻게 처리할지 정한다. 취소 상태를 보존할 때는 `Thread.currentThread().interrupt()`로 복원하고 정리 실패를 전달할 때는 원인도 남긴다.

### Q. 세 JDBC 자원을 함께 선언하면 무엇부터 닫히는가?
`Connection`, `Statement`, `ResultSet` 순서로 선언해 모두 초기화했다면 마지막 `ResultSet`부터 닫는다. 선언의 역순으로 닫아 다른 자원에 의존하는 쪽을 먼저 정리한다.

```text
생성  연결 → 명령 → 결과 집합
닫기  결과 집합 → 명령 → 연결
```

### Q. `try`에 등록한 자원 변수를 다시 대입할 수 있는가?
`try` 괄호 안에서 선언한 자원 변수는 암묵적으로 `final`이어서 재대입하면 컴파일되지 않는다. Java 9부터 가능한 `try (br)` 형태의 기존 변수도 진입 전에 초기화돼 있어야 하고, 명시적 또는 사실상 `final`이어야 한다.

### Q. 본문에서 반환을 준비한 뒤 닫기에 실패하면 로그만 남겨도 되는가?
파일에 모든 바이트를 쓰는 것이 성공 조건이라면 `close()` 실패도 호출자에게 알려야 한다. 본문에서 `return 42`까지 실행해도 닫는 중에 예외가 전파되면 호출자는 42를 받지 못한다.

OpenJDK 25·27의 `FilterOutputStream`에서 `flush()`와 하위 스트림의 `close()`가 서로 다른 `IOException`을 던졌다고 하자. 예외를 실패한 작업 이름으로 표시하면 다음과 같다.

| 본문에서 일어난 일 | 호출자가 받는 예외 | 그 예외에 붙은 억제 예외 |
|---|---|---|
| `return 42`에 도달 | `close` | `flush` |
| `write` 예외 발생 | `write` | `close`가 붙고, 그 안에 `flush`가 있다. |

정리 실패를 허용하는 자원만 `close()` 내부에서 그 실패를 기록하고 정상 종료하도록 설계한다. 이때도 본문에서 이미 던진 예외는 호출자에게 전파된다.

### Q. Spring 트랜잭션의 JDBC 연결은 누가 닫는가?
Spring의 로컬 JDBC 트랜잭션에 묶인 연결은 `DataSourceTransactionManager`나 `JdbcTransactionManager`가 트랜잭션을 마칠 때 반납한다. 호출자가 해야 할 정리 작업은 연결을 얻은 경로에 따라 달라진다.

- 일반 대상 `DataSource`에서 직접 `getConnection()`을 호출하면 Spring이 스레드에 바인딩한 연결을 자동으로 찾지 않는다. 별도 연결에서 한 쓰기는 바깥 트랜잭션의 롤백에 포함되지 않을 수 있다. 직접 얻은 연결은 호출자가 닫는다.
- `DataSourceUtils`의 `getConnection(dataSource)`는 같은 DataSource에 바인딩된 연결을 재사용한다. 정리할 때는 받은 연결을 직접 닫는 대신, 같은 유틸리티의 `releaseConnection(connection, dataSource)`를 호출한다. 트랜잭션에 묶인 연결의 실제 종료는 관리자가 맡는다.
- `TransactionAwareDataSourceProxy`의 `getConnection()`은 Spring 트랜잭션에 참여하는 연결 프록시를 반환한다. 프록시의 `close()`는 Spring의 반납 절차를 따르므로 try-with-resources로 사용할 수 있다.

일반 애플리케이션 코드는 획득·예외 변환·반환을 처리하는 `JdbcTemplate`을 우선 사용한다. JTA/애플리케이션 서버가 자체적으로 관리하는 DataSource는 해당 자원 관리 계약을 별도로 확인한다.

## 관련 개념
- [Checked와 Unchecked 예외](Checked와%20Unchecked%20예외.md)
- [Java NIO](Java%20NIO.md)

## 참고 자료

### 종료 순서와 겹친 예외

- [JLS 25 §14.20.3](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3) — 자원 초기화 실패·역순 종료·null·suppressed와 래퍼 생성 실패 시 자원 수명.
- [Java SE 25 AutoCloseable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/AutoCloseable.html) — close 계약과 반복 호출, `InterruptedException`을 직접 던지지 않도록 권장하는 이유.
- [Java SE 25 Throwable.addSuppressed](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html#addSuppressed(java.lang.Throwable)) — 동일 인스턴스의 자기 억제 금지와 억제 비활성화.
- [Java SE 25 BufferedWriter.close](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedWriter.html#close()) — 버퍼를 비운 뒤 스트림을 닫는 순서와 I/O 실패.
- [OpenJDK 25 FilterOutputStream](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/io/FilterOutputStream.java#L171-L203) · [OpenJDK 27 FilterOutputStream](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/io/FilterOutputStream.java#L171-L203) — `flush()`와 하위 `close()`가 서로 다른 예외를 던지면 `close()`의 예외에 `flush()`의 예외를 붙이는 경로.

### HTTP 응답 본문과 요청 제한 시간

- [Java SE 25 HttpClient](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.html) — 소비하지 않은 스트리밍 본문과 클라이언트 종료, `close()`의 인터럽트 처리.
- [Java SE 25 HTTP 본문 스트림](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpResponse.BodySubscribers.html#ofInputStream()) — `ofInputStream`으로 받은 본문을 끝까지 읽거나 닫아야 하는 계약.
- [JDK 26 릴리스 노트](https://www.oracle.com/java/technologies/javase/26all-relnotes.html) · [Java SE 27 HttpRequest.Builder.timeout](https://docs.oracle.com/en/java/javase/27/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html#timeout(java.time.Duration)) — 요청 제한을 본문 구독 완료까지 적용하는 변경.

### 파일에서 읽는 줄과 스트림의 수명

- [Java SE 25 Files.newBufferedReader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html#newBufferedReader(java.nio.file.Path,java.nio.charset.Charset)) — 문자셋을 명시해 파일을 여는 방법과 Java 8부터 제공되는 UTF-8 기본 오버로드.
- [Java SE 25 BufferedReader.readLine](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedReader.html#readLine()) — 줄의 내용과 데이터 없는 EOF의 반환값.
- [Java SE 25 BufferedReader.lines](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedReader.html#lines()) — 지연 읽기와 호출자가 소유하는 BufferedReader의 종료.
- [Java SE 25 Files.lines](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html#lines(java.nio.file.Path)) — 스트림이 소유한 파일 자원과 close 계약.

### Spring 트랜잭션의 JDBC 연결

- [Spring Framework: Controlling Database Connections](https://docs.spring.io/spring-framework/reference/data-access/jdbc/connections.html) — 트랜잭션 인식 자원 획득·반납.
- [Spring Framework 7.0.9 DataSourceUtils](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/jdbc/datasource/DataSourceUtils.html) — 바인딩된 연결 획득과 releaseConnection.
- [Spring Framework 7.0.9 TransactionAwareDataSourceProxy](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/jdbc/datasource/TransactionAwareDataSourceProxy.html) — 연결 프록시의 close와 트랜잭션 참여.
