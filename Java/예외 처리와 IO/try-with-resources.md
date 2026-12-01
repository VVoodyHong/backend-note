---
category: "Java/예외 처리와 IO"
tags: ["java", "예외처리", "자원관리", "autocloseable"]
updated: 2026-12-01
---

# try-with-resources

## 핵심 정의
try-with-resources는 파일이나 연결 같은 자원을 `try` 블록의 실행 범위에 묶는다. 자원을 `try` 괄호에 등록하면 블록에서 정상적으로 반환하거나 예외가 전파될 때 컴파일러가 해당 자원의 `close()` 호출을 배치한다.

이 문법은 Java 7부터 `AutoCloseable` 객체에 적용된다. I/O 자원에 쓰이는 하위 인터페이스 `Closeable`의 `close()`는 checked 예외를 `IOException`으로 좁힌다. Java 9부터는 이미 선언했고 재할당하지 않는 변수(effectively final)도 괄호에서 참조할 수 있다.

## 동작 원리 / 구조

컴파일러는 try-with-resources를 내부적으로 `try-finally`로 변환하며, 자원은 선언된 순서의 역순으로 close된다.

```java
// 작성한 코드
try (BufferedReader br = new BufferedReader(new FileReader(path))) {
    return br.readLine();
}

// 컴파일러가 생성하는 형태(개념적으로)
BufferedReader br = new BufferedReader(new FileReader(path));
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

핵심은 **suppressed exception** 메커니즘이다. try 블록에서 예외가 발생한 상태에서 close() 중 또 예외가 발생하면, close()의 예외를 던지지 않고 원본 예외에 `addSuppressed()`로 첨부한 뒤 원본 예외를 전파한다. 이 방식은 본문과 정리 단계에서 각각 발생한 예외를 함께 남긴다. 커스텀 `close()`에서 본문과 동일한 `Throwable` 인스턴스를 재사용하면 `addSuppressed`가 자기 자신을 등록하려다 `IllegalArgumentException`을 던진다. 주 예외 인스턴스의 억제가 비활성화돼 있으면 일반적인 `close()` 실패도 suppressed 목록에 추가되지 않는다. 여러 자원을 선언하면 세미콜론으로 구분하며, close 순서는 선언의 역순(LIFO)이다.

`R1` 다음 `R2`를 선언해 모두 초기화됐거나 `R2`에서 초기화가 실패한 경우다. 각 단계에서 별개의 예외를 던지고 억제 기능을 사용하는 기본 예외 객체를 가정한다.

| 실패한 단계 | 컴파일러가 배치한 호출 순서 | 호출자에게 전달되는 예외 |
|---|---|---|
| 본문·두 `close()` 모두 성공 | `R2.close()` → `R1.close()` | 없음 |
| 본문 실패, 두 `close()`도 실패 | `R2.close()` → `R1.close()` | 본문 예외, 억제 예외(suppressed exceptions)는 `R2`·`R1` 순서 |
| 본문 성공, 두 `close()` 실패 | `R2.close()` → `R1.close()` | `R2`의 예외, `R1`의 예외는 억제됨 |
| `R2` 초기화 실패 | `R1.close()` | `R2` 초기화 예외. `R1.close()`도 실패하면 그 예외는 억제됨 |

자원 초기화 도중 실패하면 그 전에 초기화된 자원만 역순으로 닫으며, 값이 `null`인 자원은 건너뛴다. `System.exit()`로 JVM 종료가 시작되면 현재 블록의 `close()`가 호출되기 전에 JVM이 끝날 수 있다. [[스레드 생명주기와 상태#JVM 종료와 스레드 정리]] 참고.

Java 9부터는 아래처럼 기존 변수를 그대로 재사용할 수 있다(변수가 final 또는 effectively final이어야 함).

```java
BufferedReader br = new BufferedReader(new FileReader(path));
try (br) {
    return br.readLine();
}
```

## 실무 관점
- **언제 쓰는가**: `Connection`, `Statement`, `ResultSet`, `InputStream`/`OutputStream`, `Reader`/`Writer` 등 현재 코드가 수명 관리를 소유한 `AutoCloseable` 자원에 사용한다. 애플리케이션 전체가 공유하고 컨테이너가 관리하는 클라이언트·풀은 요청마다 닫지 않는다. Spring에서 `JdbcTemplate`이나 `Repository` 같은 추상화를 쓰면 프레임워크가 자원 반납을 대신 처리해주지만, 직접 JDBC나 파일 IO를 다루는 코드에서는 필수다.
- **트레이드오프**: try-with-resources는 반드시 `AutoCloseable`을 구현한 자원에만 쓸 수 있다. 커스텀 클래스가 외부 자원(파일 핸들, 네트워크 소켓, 스레드 풀)을 감싸고 있다면 `AutoCloseable`을 직접 구현해 이 패턴에 편입시키는 것이 안전하다.
- **흔한 실수**: close() 자체에서 예외가 나는 것을 무시하고 로그도 안 남기는 경우, suppressed exception이 스택 트레이스 안에 숨어 있어 놓치기 쉽다. 로깅 프레임워크나 예외 출력 시 `getSuppressed()`까지 확인하는 습관이 필요하다.
- **커넥션 풀과의 관계**: `Connection.close()`는 실제로 커넥션을 끊는 게 아니라 HikariCP 같은 풀에 반납하는 동작으로 오버라이드되어 있다. try-with-resources로 `Connection`을 선언하면 풀 반납 누락으로 인한 커넥션 고갈(connection leak) 장애를 크게 줄일 수 있다. 실무에서 흔한 장애 패턴 중 하나가 예외 발생 시 커넥션 반납 코드를 건너뛰어 풀이 고갈되는 것인데, try-with-resources는 정상적인 제어 흐름에서 이 정리 누락을 줄인다. close 자체의 실패나 초기화가 완료되지 않은 중첩 자원까지 해결하는 것은 아니다.
- **성능 관점**: try-with-resources 자체는 런타임 오버헤드가 거의 없다(컴파일 타임에 try-finally로 변환됨). 다만 close() 호출 자체가 비용이 큰 자원(예: 대용량 버퍼 flush)이라면 자원 개수와 선언 순서를 신경 써서 불필요한 반복 close를 줄여야 한다.

### HTTP 스트리밍 응답 본문의 소유권

JDK 기본 `HttpClient`에서 `BodyHandlers.ofInputStream()`을 사용하면 본문을 전부 읽기 전에 응답을 받을 수 있다. 본문을 중간에 읽다 그만둘 수 있는 코드나 오류 상태를 반환하는 코드도 `try (InputStream body = response.body())` 안에서 분기해 스트림을 닫는다. 읽지도 닫지도 않은 본문은 클라이언트의 정상 종료를 지연시킬 수 있다. 요청이 소유하는 본문과 여러 요청이 공유하는 클라이언트의 수명을 구분한다. `HttpClient.close()`는 종료를 기다리며, 그 대기 중 인터럽트가 발생하면 `shutdownNow()`로 작업을 중단하려 시도할 수 있다. 종료를 기다린 뒤 호출 스레드의 인터럽트 상태를 복원한다.

### 중첩 생성자의 실패와 소유권

`try (Wrapper w = new Wrapper(new Resource()))`에서 안쪽 Resource 생성은 성공했지만 Wrapper 생성자가 실패하면 `w`의 초기화가 완료되지 않는다. try-with-resources가 생성자 인수로 만든 모든 객체까지 찾아 닫아 주는 것은 아니므로, Wrapper 생성자에 실패 시 정리 계약이 없다면 안쪽 자원이 누수될 수 있다.

안쪽 자원도 호출자가 소유한다면 `try (Resource r = new Resource(); Wrapper w = new Wrapper(r))`처럼 별도로 선언해 뒤쪽 생성자 실패 시 먼저 초기화된 자원을 닫을 수 있다. 다만 정상 종료 때 Wrapper.close가 안쪽 자원까지 닫는다면 추가 close가 발생한다. Closeable의 반복 close 계약과 일반 AutoCloseable의 차이를 확인하고, 소유권 이전·중복 정리가 안전한 구조를 선택한다.

### 지연 실행 결과를 반환해도 자원 수명은 연장되지 않는다
try-with-resources 안에서 `BufferedReader.lines()`를 반환하면 스트림 객체는 만들어지지만 메서드를 나가기 전에 reader가 닫힌다. 이후 호출자가 최종 연산으로 읽기 시작하면 `UncheckedIOException`이 발생한다. 반환값이 iterator·Stream·Future라고 해서 그 안에서 사용할 자원의 close 시점이 자동으로 늦춰지지 않는다.

해당 메서드가 자원을 소유한다면 블록 안에서 소비를 마치고 분리된 결과를 반환한다. 호출자에게 스트리밍 수명을 넘기려면 `Files.lines()`처럼 자원 정리 계약이 있는 스트림을 반환하고 호출자가 닫도록 API 계약을 명확히 한다. 비동기 작업에서도 자원을 사용하는 작업이 끝나기 전에 외부 블록이 닫히지 않도록 소유권과 완료 대기를 설계한다([[Stream API]]).

## 심화 Q&A

### Q. try-with-resources와 일반 try-finally의 차이가 예외 처리 관점에서 실질적으로 어떤 장애를 예방하는가?
A. 일반 try-finally에서는 try 블록의 예외가 발생한 뒤 finally의 close()에서도 예외가 발생하면, finally의 예외가 원본 예외를 완전히 덮어써 원인 파악이 불가능해진다. try-with-resources는 이 경우 close()의 예외를 suppressed exception으로 원본에 첨부해 두 예외 정보를 모두 보존한다. 실무에서 "로그에 찍힌 예외와 실제 근본 원인이 다르다"는 혼란을 줄여준다.

### Q. `AutoCloseable`과 `Closeable`의 차이는 무엇이고 왜 나뉘어 있는가?
A. `Closeable`은 IO 패키지에서 유래한 인터페이스로 `close()`가 `IOException`만 던지도록 시그니처가 좁혀져 있고 여러 번 호출해도 안전(idempotent)해야 한다는 계약이 있다. `AutoCloseable`은 Java 7에서 try-with-resources를 위해 더 넓게 도입된 인터페이스로 `close()`가 임의의 `Exception`을 던질 수 있고 반복 호출에 대한 안전성을 강제하지 않는다. 기존 IO 클래스들과의 하위 호환을 유지하면서 더 일반적인 자원(DB 커넥션, 락 등)까지 포괄하기 위해 이렇게 분리되었다.

`AutoCloseable` API는 구현체의 `close()`에서 `InterruptedException`을 직접 던지는 것을 피하도록 권장한다. `sleep()` 같은 대기 연산이 인터럽트 상태를 지운 뒤 예외를 던지면 본문 예외에 suppressed로 붙을 수 있다. 인터럽트로 정리가 중단되는 구현은 필요한 정리와 인터럽트 상태 복원 방식을 명시한다. 스레드의 취소 상태를 보존해야 한다면 `Thread.currentThread().interrupt()`로 복원하고, 정리 실패를 전달할 때는 그 원인도 보존한다.

### Q. 여러 자원을 하나의 try-with-resources에 선언했을 때 close 순서가 왜 선언 역순(LIFO)인가?
A. 자원 간 의존 관계를 고려한 설계다. 보통 나중에 선언한 자원이 먼저 선언한 자원에 의존하는 경우가 많다(예: `Connection`으로 `Statement`를 만들고, `Statement`로 `ResultSet`을 만드는 구조). 의존하는 자원을 먼저 닫아야 안전하므로 선언의 역순으로 닫는다.

### Q. try-with-resources 블록 안에서 자원 변수를 재할당(reassign)하면 어떻게 되는가?
A. try 괄호 안에서 선언한 자원 변수는 암묵적으로 `final`이므로 재할당 자체가 컴파일 에러다. Java 9 이후 기존 변수를 참조하는 형태(`try (br) {...}`)를 쓸 때도 그 변수는 effectively final이어야 하며, try 블록 진입 이전에 이미 초기화가 끝나 있어야 한다. 이는 close 대상이 실행 중간에 바뀌는 모호함을 원천 차단하기 위한 설계다.

### Q. close() 도중 발생한 예외를 무시하고 싶을 때(로그만 남기고 싶을 때) 어떻게 처리하는 것이 관례적인가?
A. try 본문이나 앞선 close에서 주 예외가 있을 때만 후속 close 예외가 suppressed에 붙는다. 본문의 `return`이 계산된 뒤라도 첫 close가 실패하면 반환 대신 close 예외가 전파된다. OpenJDK 25·27의 `FilterOutputStream.close()`처럼 내부에서 여러 작업이 실패하면, 주 예외에 이미 다른 suppressed 예외가 들어 있을 수도 있다. `flush()`와 하위 스트림의 `close()`가 모두 실패하면 이 구현은 하위 스트림의 close 실패에 flush 실패를 붙인다. 애초에 close() 실패가 비즈니스 로직에 영향을 주지 않아야 한다면 커스텀 `AutoCloseable` 구현에서 close() 내부에서 예외를 잡아 로깅만 하고 삼키는 방식을 택하기도 한다. 다만 이는 자원 반납 실패를 은폐할 위험이 있으므로, 반납 실패가 심각한 자원(파일 락, DB 커넥션)에는 권장되지 않고 모니터링/메트릭으로 별도 노출하는 것이 낫다.

### Q. Spring의 `@Transactional`과 try-with-resources로 감싼 `Connection`을 함께 쓸 때 주의할 점은?
A. 어떤 `DataSource`와 획득 API를 썼는지에 따라 다르다. `DataSourceTransactionManager`/`JdbcTransactionManager`의 로컬 JDBC 트랜잭션에서는 다음을 구분한다.

| 연결 획득 경로 | 트랜잭션 참여와 정리 |
|---|---|
| 일반 target `DataSource.getConnection()` | Spring이 현재 스레드에 바인딩한 연결을 자동으로 찾아주지 않는다. 별도 연결로 실행하면 그 쓰기는 외부 트랜잭션 롤백에 포함되지 않을 수 있다. 자체 획득한 연결은 닫아야 한다. |
| `DataSourceUtils.getConnection(dataSource)` | 같은 DataSource의 바인딩된 연결을 재사용한다. 정리는 `DataSourceUtils.releaseConnection(connection, dataSource)`로 하며 트랜잭션에 묶인 연결의 물리적 close는 관리자가 맡는다. 얻은 raw 연결을 무조건 try-with-resources로 닫으면 이 수명 관리를 우회한다. |
| `TransactionAwareDataSourceProxy.getConnection()` | Spring 동기화에 참여하는 연결 프록시를 반환한다. 프록시의 `close()`가 적절한 반환 처리를 하므로 try-with-resources를 사용할 수 있다. |

일반 애플리케이션 코드는 획득·예외 변환·반환을 처리하는 `JdbcTemplate`을 우선 사용한다. JTA/애플리케이션 서버가 자체적으로 관리하는 DataSource는 해당 자원 관리 계약을 별도로 확인한다.

## 관련 개념
- [[Checked와 Unchecked 예외]]
- [[Java NIO]]

## 참고 자료

- [Java SE 25 Throwable.addSuppressed](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html#addSuppressed(java.lang.Throwable)) — 동일 인스턴스의 자기 억제 금지와 억제 비활성화.
- [JLS 25 §14.20.3](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3) — 자원 초기화 실패·역순 종료·null·suppressed와 래퍼 생성 실패 시 자원 수명.
- [Java SE 25 HttpClient](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.html) — 소비하지 않은 스트리밍 본문과 클라이언트 종료, `close()`의 인터럽트 처리.
- [Java SE 25 HttpResponse.BodySubscribers.ofInputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpResponse.BodySubscribers.html#ofInputStream()) — `InputStream` 본문을 끝까지 읽거나 닫아야 하는 계약.
- [Java SE 25 AutoCloseable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/AutoCloseable.html) — close 계약과 반복 호출, `InterruptedException`을 직접 던지지 않도록 권장하는 이유.
- [OpenJDK 25 FilterOutputStream 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/io/FilterOutputStream.java) — flush와 하위 close가 모두 실패할 때의 예외 보존.
- [Spring Framework: Controlling Database Connections](https://docs.spring.io/spring-framework/reference/data-access/jdbc/connections.html) — 트랜잭션 인식 자원 획득·반납.
- [Spring Framework 7.0.9 DataSourceUtils](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/jdbc/datasource/DataSourceUtils.html) — 바인딩된 연결 획득과 releaseConnection.
- [Spring Framework 7.0.9 TransactionAwareDataSourceProxy](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/jdbc/datasource/TransactionAwareDataSourceProxy.html) — 연결 프록시의 close와 트랜잭션 참여.
- [Java SE 25 BufferedReader.lines](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedReader.html#lines()) — 지연 읽기와 호출자가 소유하는 BufferedReader의 종료.
- [Java SE 25 Files.lines](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html#lines(java.nio.file.Path)) — 스트림이 소유한 파일 자원과 close 계약.
