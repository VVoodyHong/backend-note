---
category: "Spring/테스트 전략"
tags: ["spring", "testcontainers", "통합테스트", "docker", "serviceconnection"]
aliases: ["테스트컨테이너"]
updated: 2026-12-20
---

# TestContainers

## 핵심 정의
Testcontainers는 테스트에 필요한 PostgreSQL, Kafka, Redis 등을 Docker 컨테이너로 실행하고 끝나면 정리하는 Java 라이브러리다. 예를 들어 PostgreSQL용 쿼리는 테스트에서도 PostgreSQL에 연결해 실행할 수 있다. 실제 엔진이 쓰는 SQL 방언과 제약 검사까지 확인하려는 테스트에 사용한다.

JUnit Jupiter의 `@Testcontainers` 확장은 컨테이너 시작과 종료를 테스트 생명주기에 연결한다. Spring Boot의 `@ServiceConnection`은 컨테이너의 접속 정보를 애플리케이션 설정에 연결한다. 이름이 같은 DB를 두 컨테이너에 준비했다면 [[#Q. DB 접속 정보와 동적 속성이 다르면 어느 쪽을 쓸까?|설정에 표시된 주소와 실제로 주문을 읽은 주소]]를 비교한다. 컨테이너를 바꾼 뒤에는 [[#Q. 새 포트가 보이는데 클라이언트가 옛 포트로 연결한다면?|이전 클라이언트를 재사용하는지]]도 확인한다.

## 동작 원리 / 구조

### 기본 흐름
아래는 JUnit 확장이 클래스의 `static @Container`를 관리하고 Boot의 `@ServiceConnection`이 DB 접속 정보를 공급하는 예다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 20
---
sequenceDiagram
    accTitle: 클래스 테스트에서 DB 컨테이너를 쓰는 순서
    accDescr: JUnit 확장이 컨테이너 시작을 요청하고 Docker가 실행 정보를 돌려준다. Boot 테스트 컨텍스트는 ServiceConnection에서 얻은 ConnectionDetails를 JDBC 설정에 쓴다. 클래스 테스트가 끝나면 JUnit 확장이 컨테이너를 정리한다.
    participant J as JUnit
    participant T as 컨테이너 도구
    participant D as Docker
    participant B as Boot 테스트
    J->>T: 클래스 컨테이너 시작
    T->>D: 이미지 확인 · 실행
    D-->>T: 노출 포트 반환
    B->>T: 접속 정보 조회
    B->>B: JDBC 연결 설정
    J->>T: 클래스 종료 · 정지 요청
    T->>D: 컨테이너 정리
```

Boot는 `ConnectionDetails`를 등록하고 JDBC 자동 구성에서 사용한다. 테스트 클래스가 끝나면 확장이 컨테이너의 종료를 요청한다.

### PostgreSQL에 연결한 뒤 검사할 값

같은 PostgreSQL 19.0 서버의 `orders_test`와 `orders_other`에서 `version()`은 같았지만 `current_database()`는 각각의 DB 이름을 반환했다. 다음 테스트는 서버 종류와 DB 이름을 모두 확인한다.

Spring Boot 4.2.1의 JDBC 앱에서 테스트 클래스를 앱 패키지나 그 하위에 둔다. PostgreSQL 드라이버와 Boot 테스트 스타터 외에 `spring-boot-testcontainers`, Testcontainers 2.0.5의 `testcontainers-postgresql`과 `testcontainers-junit-jupiter`를 테스트 의존성에 넣는다.

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.testcontainers.service.connection.*;
import org.springframework.jdbc.core.JdbcTemplate;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.postgresql.PostgreSQLContainer;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
@SpringBootTest
class PostgreSqlConnectionTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres =
            new PostgreSQLContainer("postgres:16-alpine")
                    .withDatabaseName("orders_test");

    @Autowired
    JdbcTemplate jdbcTemplate;

    @Test
    void 실제_PostgreSQL에_연결된다() {
        String version = jdbcTemplate.queryForObject(
                "select version()", String.class);
        assertThat(version).startsWith("PostgreSQL");

        String database = jdbcTemplate.queryForObject(
                "select current_database()", String.class);
        assertThat(database).isEqualTo(postgres.getDatabaseName());
    }
}
```

`@ServiceConnection`으로 Boot가 등록하는 것은 접속 정보인 `ConnectionDetails` 빈이다. JDBC 자동 구성이 이 정보를 받아 `DataSource`를 만든다. 접속 정보에 포함되지 않은 속성은 `@DynamicPropertySource`로 제공할 수 있다. 다른 서비스에 `@ServiceConnection(name = "redis")`처럼 이름을 지정하면 Boot에 컨테이너가 제공하는 서비스 종류를 알려 준다.

컨테이너를 `@Bean`으로 옮기면 Boot는 이미지 이름을 알아내려고 빈을 미리 생성하지 않고 **메서드 반환 타입**으로 서비스를 판별한다. PostgreSQL처럼 전용 컨테이너 타입을 반환하거나, Redis를 `GenericContainer<?>`로 반환한다면 `@ServiceConnection(name = "redis")`처럼 이름을 지정한다. 정적 필드에서 동작한 설정을 일반 반환 타입의 빈으로 옮기기만 하면 연결 정보 팩토리를 찾지 못할 수 있다.

#### 같은 접속 정보를 직접 등록하려면

같은 테스트에서 JDBC 접속 정보를 수동으로 공급하려면 `postgres` 필드의 `@Container`를 유지하고 `@ServiceConnection`을 뺀다. `org.springframework.test.context`에서 `DynamicPropertySource`와 `DynamicPropertyRegistry`를 임포트하고 아래 메서드를 `PostgreSqlConnectionTest` 안에 넣는다.

```java
@DynamicPropertySource
static void registerProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
}
```

Linux의 Docker Engine 29.10.2, OpenJDK 25.0.5.1, JUnit Jupiter 6.1.3에서 두 구성을 각각 실행했다. 두 테스트 모두 `postgres:16-alpine` 이미지에서 PostgreSQL 16.16과 `orders_test`를 읽었다. 이 태그가 가리키는 패치 버전은 바뀔 수 있다.

### 컨테이너 재사용(reuse)과 싱글턴 패턴
테스트 메서드가 두 개인 클래스에서 `@Container` 필드 두 개를 등록했다. Testcontainers 2.0.5의 JUnit Jupiter 확장이 호출하는 `start()`와 `stop()`을 기록했다. 이 비교에서는 `Startable` 구현체로 호출 순서만 관찰했고 Docker 기동 시간은 측정하지 않았다.

```text
정적 필드 시작
  인스턴스 시작 → 테스트 1 → 종료
  인스턴스 시작 → 테스트 2 → 종료
정적 필드 종료
```

정적 필드도 테스트 클래스가 끝나면 확장이 정지한다. 다른 클래스가 같은 필드를 상속하고 Spring 컨텍스트까지 재사용하면, 이미 정지한 컨테이너의 주소가 클라이언트에 남을 수 있다. 여러 클래스가 하나의 컨텍스트를 쓴다면 컨테이너도 Spring 빈으로 관리해 수명을 맞추거나, JUnit의 `@Container` 관리와 섞지 않는 수동 싱글턴 패턴을 사용한다.

실행 간 재사용은 별개의 실험적 기능이다. `~/.testcontainers.properties`의 `testcontainers.reuse.enable=true` 또는 환경 변수로 허용하고, `.withReuse(true)` 컨테이너를 수동 start하며 stop하지 않아야 한다. 클래스패스 properties나 JUnit 자동 종료와 조합하면 의도대로 재사용되지 않는다. CI에는 권장하지 않으며 잔존 데이터 정리가 필요하다.

## 실무 관점
- **검증할 계약** — DB 방언에 민감한 네이티브 쿼리나 실제 브로커를 통한 발행·소비를 확인할 때 사용한다. 순수 도메인 계산만 확인한다면 컨테이너를 띄울 필요가 없다.
- **실행 환경** — 로컬 Docker Desktop, 원격 Docker 환경, Testcontainers Cloud 등에서 테스트 JVM이 런타임에 연결할 수 있어야 한다. CI에서는 러너의 네트워크와 권한 정책에 맞춰 선택한다.
- **시작 단계** — 컨테이너가 생기기 전에 이미지 다운로드가 실패하면 레지스트리 인증·네트워크·플랫폼 지원을 확인한다. 매 빌드에서 같은 이미지를 다시 받으면 러너의 레이어 캐시나 사내 미러를 본다. 프로세스가 시작 직후 끝나면 종료 코드와 로그, 메모리 제한부터 확인한다.
- **병렬 실행의 지원 범위** — Testcontainers 2.0.5의 JUnit Jupiter 확장은 순차 실행만 지원한다. `static @Container` 공유와 데이터 정리만으로 확장의 병렬 안전성까지 보장하지 않는다. 해당 확장을 쓰는 테스트는 순차 실행하고, CI 작업을 나눠 병렬화할 때도 각 작업의 컨테이너·DB·포트·외부 리소스를 격리한다.
- **2.x로 옮길 때** — 위 예제의 `PostgreSQLContainer`처럼 모듈별 패키지로 옮긴 클래스를 확인한다. 이전 `org.testcontainers.containers` 패키지의 해당 클래스는 사용 중단 예정이다. 2.x 코어에서도 JUnit 4의 `@Rule` 연동을 쓸 수 있다.

### 포트는 열렸는데 첫 요청이 503이라면

HTTP 서버가 8080번 포트를 연 뒤 `GET /ready`의 첫 요청에는 503, 두 번째부터는 200을 돌려주도록 했다. 시간에 따라 달라지는 초기화 과정을 **요청 횟수**로 단순화한 테스트용 서버다.

Linux의 Docker Engine 29.10.2와 Testcontainers 2.0.5에서 매번 새 서버를 시작했다. `GenericContainer`에 `.withExposedPorts(8080)`을 설정하고, 두 번째 실험에서만 `start()` 전에 다음 대기 조건을 추가했다.

```java
api.waitingFor(Wait.forHttp("/ready").forStatusCode(200));
```

두 경우 모두 `start()`가 반환되자마자 테스트 본문이 같은 주소로 `GET /ready`를 한 번 보냈다.

| 대기 조건 | 시작 중 HTTP 응답 | 테스트 본문이 받은 응답 |
|---|---|---|
| 기본 포트 검사 | 요청 없음 | 1번째 요청 · 503 |
| 준비 경로의 200 | 503 → 200 | 3번째 요청 · 200 |

포트 검사는 서버가 연결을 받을 수 있으면 끝난다. 두 번째 실험에서는 **준비 확인 자체가 HTTP 요청 두 건**을 보냈다. 테스트에서 호출 횟수까지 검사한다면 준비 요청과 업무 요청을 구분한다.

## 심화 Q&A

### Q. 주문 저장 테스트에 H2 대신 PostgreSQL이 필요할까?
대상 DB의 유일 제약이나 `JSONB` 연산, 락, 격리 수준에 의존하는 쿼리라면 해당 엔진에서 검사한다. 예를 들어 [[Spring 테스트 트랜잭션과 커밋 검증#Q. 저장 직후 조회가 성공했는데 운영에서는 커밋이 실패하는 이유는?|커밋 시점에 중복이 드러나는 주문 43]]은 PostgreSQL의 지연 제약을 사용한다. 이 계약을 검사하려면 PostgreSQL과 실제 제약이 있는 스키마, 커밋 시도가 모두 필요하다.

`@DataJpaTest`에서는 실제 `DataSource`가 그 컨테이너를 향하는지도 확인한다. [[단위 테스트와 통합 테스트 경계#설정한 주소와 실제 연결 주소가 다를 때|같은 URL에서 주문 42의 조회 결과가 갈린 경우]]는 연결을 바꿀 수 있는 테스트 교체 정책을 비교한다.

### Q. 같은 DB에서 두 테스트의 주문을 어떻게 구분할까?
같은 테이블을 쓰면 테스트별로 주문 키를 발급해 해당 키의 행만 삭제한다. 테스트 A와 B가 각각 커밋한 주문이 있는데 A의 정리 SQL이 `DELETE FROM orders`라면 B가 곧 조회할 행까지 지운다. 스키마나 컨테이너를 분리해 정리 범위를 나눌 수도 있다.

실제 HTTP 요청이나 `REQUIRES_NEW`에서 커밋된 행은 테스트가 끝나도 남을 수 있다. [[Spring 테스트 트랜잭션과 커밋 검증#`@AfterEach`에서 지운 주문이 왜 남을까?|정리 SQL까지 롤백된 주문 42]]처럼 언제 삭제를 확정하는지도 확인한다.

### Q. CI 러너에서 Docker를 사용할 수 없다면?
호환 런타임을 제공하는 다른 러너나 원격 Docker 환경에 컨테이너 테스트를 배치한다. 둘 다 쓸 수 없다면 실제 DB에 의존하는 테스트를 실행할 별도 환경을 정한다. 요청·응답 계약만 확인한 테스트로는 대상 DB의 지연 제약을 검증할 수 없다.

### Q. DB 접속 정보와 동적 속성이 다르면 어느 쪽을 쓸까?
Boot JDBC 자동 구성은 `spring.datasource.url`과 `JdbcConnectionDetails`가 다른 DB를 가리키면 `JdbcConnectionDetails`의 주소를 쓴다.

Boot 4.2.1에서 **이름이 같은 DB 두 개**를 띄웠다. 두 컨테이너 모두 PostgreSQL 16.16에 DB 이름은 `orders_test`였다. 각 컨테이너에 직접 접속해 `orders`에 주문 한 건씩만 넣고, 한 테스트 클래스에서 두 가지 방식으로 서로 다른 주소를 등록했다.

| 컨테이너 | 호스트 포트 | 주문 ID |
|---|---:|---:|
| 서비스 연결로 등록한 A | 32770 | 42 |
| 동적 속성으로 등록한 B | 32769 | 43 |

포트는 이 실행에서 배정된 값이다. `Environment`의 `spring.datasource.url`에는 B의 32769가 있었다. 그런데 자동 구성한 `JdbcTemplate`으로 `SELECT id FROM orders`를 실행하자 **42**가 나왔다. 실제 JDBC 연결의 URL도 A의 32770이었다.

이 예에서는 서버 종류와 DB 이름을 검사해도 어느 쪽에 연결했는지 구분할 수 없다. 연결의 메타데이터와 직접 준비한 행을 함께 확인한다. Boot 4.2.0과 H2 2.5.252에서도 같은 동적 URL을 유지한 채 `JdbcConnectionDetails` 빈을 추가하자 실제 연결이 `property_db`에서 `details_db`로 바뀌었다.

### Q. 새 포트가 보이는데 클라이언트가 옛 포트로 연결한다면?
생성할 때 주소를 복사한 싱글톤이 재사용됐는지 확인한다. Framework 7.1.1에서 세 하위 테스트가 부모의 `@DynamicPropertySource` 메서드를 상속했다. 포트가 바뀌는 상황을 재현하려고 컨테이너 대신 숫자를 반환하는 공급 함수를 등록했다.

| 테스트 | 설정에서 읽은 포트 | 클라이언트의 포트 |
|---|---|---|
| A | 49153 | 49153 |
| B | 49154 | 49153 |
| C | 49155 | 49153 |
| B 다시 실행 | 49156 | 49156 |

`Environment`가 값을 읽을 때마다 함수는 최신 포트를 반환한다. 반면 세 테스트가 공유한 컨텍스트에서 클라이언트는 첫 포트로 한 번만 만들어졌다. 캐시 키에는 등록 메서드 집합이 들어간다.

C에 기본 `@DirtiesContext`를 붙였더니 C 자체는 기존 클라이언트를 쓰고 **C가 끝날 때** 컨텍스트가 닫혔다. 다음 B부터 새 주소를 썼다. 주소가 계속 바뀐다면 컨테이너를 컨텍스트와 함께 유지하거나 주소가 바뀌기 전에 이전 컨텍스트를 정리한다.

### Q. 테스트가 느릴 때 컨테이너 공유부터 늘려야 할까?
이미지 다운로드·컨테이너 시작·앱 기동·테스트 본문 중 어디서 시간을 쓰는지 먼저 잰다. 다운로드가 느리면 이미지 캐시를, 같은 클래스의 메서드마다 다시 시작하면 정적 필드를 검토한다. 여러 클래스의 공통 부모에 정적 필드를 두더라도 JUnit 확장이 클래스마다 몇 번 시작·정지하는지 확인한다.

### Q. 테스트 JVM과 앱 컨테이너는 같은 포트로 접속할까?
호스트에서 실행한 테스트 JVM은 공개된 호스트 포트에, DB와 같은 Docker 네트워크의 앱은 DB의 컨테이너 포트에 연결한다. PostgreSQL이 컨테이너 안의 5432번에서 대기하고 Docker가 이를 호스트의 49153번에 공개한 예다.

| 요청을 보내는 쪽 | 목적지 |
|---|---|
| 테스트 JVM | Docker 호스트의 49153번 |
| 같은 Docker 네트워크의 앱 | DB 별칭 `db`의 5432번 |
| 컨테이너에서 호스트 서비스 호출 | 호스트 별칭의 HTTP 서버 포트 |

첫 번째 주소는 컨테이너가 시작한 뒤 `postgres.getHost()`와 `postgres.getMappedPort(5432)`로 얻는다. 원격 Docker나 CI에서 호스트가 `localhost`와 다를 수 있다.

세 번째 행의 호스트 별칭은 `host.testcontainers.internal`이다. HTTP 서버를 호스트에서 먼저 띄운다. 그 포트로 `org.testcontainers.Testcontainers.exposeHostPorts(port)`를 호출한 뒤 컨테이너를 시작한다.

앞에서 가져온 `org.testcontainers.junit.jupiter.Testcontainers`는 JUnit 확장을 켜는 애너테이션이다. 한 파일에서 둘을 함께 쓰면 포트를 여는 쪽에 패키지 이름까지 적는다.

## 관련 개념
- [단위 테스트와 통합 테스트 경계](단위%20테스트와%20통합%20테스트%20경계.md)
- [Spring 테스트 트랜잭션과 커밋 검증](Spring%20테스트%20트랜잭션과%20커밋%20검증.md) — 실제 컨테이너에 넣은 준비 데이터를 별도 서버 스레드가 읽으려면 언제 커밋해야 하는지 확인한다.

## 참고 자료

Testcontainers Java 2.0.5, Spring Boot 4.1·4.2.0·4.2.1 서비스 연결과 Framework 7.1.1의 동적 속성·컨텍스트 캐시를 다룬다.

### 실행 환경과 컨테이너 연결

- [Runtime requirements](https://java.testcontainers.org/supported_docker_environment/) — 호환 런타임과 원격 환경.
- [Testcontainers Java 2.0.5 호스트 포트 공개](https://github.com/testcontainers/testcontainers-java/blob/2.0.5/core/src/main/java/org/testcontainers/Testcontainers.java#L1-L16) — `exposeHostPorts`를 제공하는 클래스의 패키지와 포트 전달.
- [Testcontainers Networking](https://java.testcontainers.org/features/networking/) — Java 2.x의 매핑 호스트·포트, 공유 네트워크 별칭, 실행 중인 호스트 서비스 접근 순서.
- [Wait strategies](https://java.testcontainers.org/features/startup_and_waits/) — 프로세스 시작, 기본 포트 검사, HTTP 상태 코드로 준비를 확인하는 방법.
- [PostgreSQL module](https://java.testcontainers.org/modules/databases/postgres/) — 2.x PostgreSQL 컨테이너 API.
- [PostgreSQLContainer 2.0.5](https://raw.githubusercontent.com/testcontainers/testcontainers-java/2.0.5/modules/postgresql/src/main/java/org/testcontainers/postgresql/PostgreSQLContainer.java) — 설정한 DB 이름을 환경 변수와 JDBC URL에 반영하는 방법.
- [PostgreSQL 19 System Information Functions](https://www.postgresql.org/docs/19/functions-info.html) — 현재 접속한 DB 이름과 서버 버전.

### 테스트 수명과 Spring 연결 설정

- [Testcontainers JUnit Jupiter](https://java.testcontainers.org/test_framework_integration/junit_5/) — 클래스·메서드 단위의 컨테이너 생명주기, 순차 실행 검증과 병렬 실행 미지원.
- [Spring Boot 4.1 Testcontainers](https://docs.spring.io/spring-boot/4.1/reference/testing/testcontainers.html) — 컨텍스트와 컨테이너 생명주기, `ConnectionDetails`, 정적 필드와 `@Bean` 반환 타입의 서비스 판별.
- [Spring Boot 4.2.1 Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html) — JDBC 접속 정보의 우선순위와 동적 속성 등록.
- [DynamicPropertySource 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/DynamicPropertySource.java) · [DynamicPropertiesContextCustomizer](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/support/DynamicPropertiesContextCustomizer.java) — 등록 메서드 상속, 지연 조회, 캐시 키 비교.
- [Reusable containers](https://java.testcontainers.org/features/reuse/) — 실험적 재사용·사용자 설정 파일·수동 시작.
- [JUnit 4 support](https://java.testcontainers.org/test_framework_integration/junit_4/) — 2.x의 JUnit 4 통합.
