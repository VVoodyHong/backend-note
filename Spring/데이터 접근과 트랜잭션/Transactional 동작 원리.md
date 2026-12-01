---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "transactional", "aop", "proxy"]
aliases: ["@Transactional", "선언적 트랜잭션 관리"]
updated: 2026-12-01
---

# Transactional 동작 원리

## 핵심 정의
`@Transactional`은 메서드 호출 주위의 트랜잭션 관리를 선언하는 애노테이션이다. Spring의 기본 프록시 방식에서는 프록시가 전파 규칙에 따라 트랜잭션을 시작하거나 기존 트랜잭션에 참여한다. 대상 메서드 호출이 끝나면 반환값이나 예외와 롤백 규칙을 보고 완료 절차를 진행한다.

같은 객체 안에서 `this`로 다른 메서드를 부르면 프록시의 트랜잭션 처리에 다시 들어가지 않는다. 메서드에 표시된 경계가 실제로 적용되는지는 호출하는 코드가 받은 참조부터 확인한다.

## 동작 원리 / 구조

### 프록시 생성과 호출 흐름

아래는 동기 JDBC의 새 물리 트랜잭션이다. 매니저는 연결의 `autoCommit`을 꺼서 시작한다. 지연 획득 설정에서는 연결을 얻는 시점이 늦어질 수 있다. 기존 트랜잭션에 참여한 내부 메서드는 종료 시 물리 COMMIT을 수행하지 않는다. rollback-only 표시와 커밋 자체의 실패도 확인한다. 리액티브 매니저의 문맥은 아래에서 다룬다.
Spring은 빈 후처리기(`BeanPostProcessor`)의 일종인 `InfrastructureAdvisorAutoProxyCreator`(트랜잭션 관련 어드바이저를 처리)를 통해, `@Transactional`이 붙은 빈에 대해 프록시를 생성한다.
- 대상 클래스가 인터페이스를 구현하면 기본적으로 JDK 동적 프록시(interface 기반)
- 인터페이스가 없거나 클래스 기반 프록시를 강제하면(`proxyTargetClass=true`, Spring Boot는 기본적으로 CGLIB 계열을 기본으로 사용하도록 설정됨) CGLIB 기반 클래스 상속 프록시

```mermaid
sequenceDiagram
    accTitle: 트랜잭션 프록시가 커밋이나 롤백을 선택하는 시점
    accDescr: 프록시는 서비스를 실행한 뒤 그 결과와 예외 규칙을 보고 매니저에게 롤백 또는 커밋을 요청한다. 커밋 시도 자체도 실패할 수 있으므로 호출자가 최종 결과를 받는 때는 그 뒤다.
    participant C as 호출자
    participant P as 프록시
    participant T as 매니저
    participant S as 서비스

    C->>P: 메서드 호출
    P->>T: 트랜잭션 시작
    P->>S: 실제 호출
    S-->>P: 결과 또는 예외
    alt 롤백 규칙에 해당
        P->>T: 롤백
    else 커밋 경로
        P->>T: 커밋 시도
    end
    P-->>C: 결과 또는 예외
```

핵심 구성 요소:
- `PlatformTransactionManager` (JPA 환경에서는 보통 `JpaTransactionManager`): 실제 트랜잭션 시작/커밋/롤백을 담당하는 추상화. 데이터 접근 기술(JDBC, JPA, 여러 리소스를 다루는 JTA 등)에 따라 구현체가 다르다.
- `TransactionInterceptor` — 프록시가 호출을 가로챈 뒤 명령형 또는 리액티브 트랜잭션 매니저를 이용해 경계를 관리하는 AOP 어드바이스.
- `TransactionAttribute`: `@Transactional`의 속성(propagation, isolation, timeout, readOnly, rollbackFor 등)을 담은 메타데이터.

### 프록시 기반이기 때문에 생기는 제약
- **자기 호출(self-invocation)** — 대상 빈 내부에서 `this.method()`로 부르면 해당 호출에 대한 트랜잭션 인터셉터를 거치지 않는다. 이미 열려 있는 트랜잭션은 계속 사용할 수 있다.
- **클래스 기반 프록시의 제약**: CGLIB는 `private`·`final` 메서드를 가로챌 수 없다. JDK 프록시는 인터페이스 호출을 가로채므로 target 구현 메서드가 final이라는 이유만으로 적용 불가가 되는 것은 아니다.
- **생성자에는 적용 불가**: 프록시가 생성되기 전 시점이므로 생성자 로직에는 트랜잭션이 걸리지 않는다.

### 예외와 롤백 규칙
기본 동작:
- `RuntimeException`과 `Error`가 발생하면 롤백
- 체크 예외(`Exception`을 상속하지만 `RuntimeException`이 아닌 것)는 커밋

메서드별로는 `rollbackFor`와 `noRollbackFor`로 예외를 지정한다. 두 규칙이 모두 맞으면 실제 예외와 상속 거리가 가까운 쪽이 이긴다. 예를 들어 `rollbackFor = Exception.class`와 `noRollbackFor = ExpectedFailure.class`를 함께 쓰면 `ExpectedFailure`를 던져도 인터셉터가 롤백을 요청하지 않는다. DB/JPA가 이미 표시한 rollback-only 상태는 유지된다.

애플리케이션 전체에서 체크 예외도 기본 롤백하려면 Spring 6.2부터 `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)`를 사용할 수 있다.

`rollbackForClassName`과 `noRollbackForClassName`은 예외와 상위 타입의 전체 클래스명에서 부분 문자열을 찾는다. 예를 들어 `"ReportFailure"`는 상속 관계가 없는 `ReportFailureFollowup`에도 일치할 수 있다. `*` 등의 와일드카드는 해석하지 않는다. 타입과 하위 타입을 기준으로 판단할 때는 클래스 리터럴을 사용한다.

```java
@Transactional(rollbackFor = IOException.class)
public void process() throws IOException {
    jdbc.update("insert into receipt (id) values (?)", 42);
    throw new IOException("확인 파일을 쓸 수 없음");
}
```

Framework 7.1.0과 H2 2.5.252에서 롤백 규칙만 바꿔 두 번 비교했다. 각 실행은 빈 테이블로 시작했다. 프록시를 거친 메서드가 영수증을 넣은 뒤 호출자에게 같은 체크 예외 `IOException`을 던졌다.

| 롤백 규칙 | 호출 뒤 영수증 42 |
|---|---|
| `@Transactional` 기본값 | 행 1개 남음 |
| `IOException`을 롤백 대상으로 지정 | 행 없음 |

두 번째 선언은 `rollbackFor`에 `IOException.class`를 지정한다.

파일까지 저장하는 요청에서는 DB 행의 결과와 파일의 수명을 따로 관찰한다. [[파일 업로드 처리#전송된 파일과 DB 메타데이터가 서로 다른 결과로 남는 경우|파일 복사 뒤 메타데이터 등록]]

### Future 반환과 롤백 시점

Spring Framework 6.1부터 명령형 트랜잭션의 일반 프록시 경로는 대상 메서드가 반환한 `Future`가 그 시점에 이미 예외로 완료되었는지 확인한다. Framework 7.1.0에서는 `CompletableFuture.failedFuture(...)`처럼 이미 완료된 결과의 실패 원인에 같은 롤백 규칙을 적용한다. 예를 들어 기본 정책에서는 `RuntimeException` 원인의 실패가 롤백 대상이다.

아직 완료되지 않은 `Future`를 반환하면 트랜잭션 종료가 그 작업을 기다리지 않는다. 반환 뒤 예외로 완료되어도 이미 확정된 트랜잭션이 되돌아가지는 않는다. 비동기 업무가 DB 작업을 수행할 때는 그 작업이 실행되는 경계에서 트랜잭션을 열고, 테스트에서 즉시 실패와 반환 후 실패를 구분한다.

### 리액티브 반환과 취소

`ReactiveTransactionManager`를 쓰면 반환한 Publisher를 구독할 때 트랜잭션을 시작한다. 리소스는 Reactor Context에 연결한다. 첫 요소를 받았다는 사실로 커밋을 판단할 수 없다.

- **트랜잭션 바깥에서 한 건만 받기** — 첫 요소 뒤 취소가 활성 트랜잭션에 닿으면 이미 실행한 SQL도 롤백한다. 바깥에서 `next()`를 붙여도 취소가 전달될 수 있다.

  ```java
  operator.transactional(source)
          .take(1);
  ```
- **트랜잭션 안쪽에서 소스 줄이기** — `take(1)`이 만든 소스는 첫 건을 전달한 뒤 트랜잭션 연산자에 정상 완료를 알린다. 이 경우 커밋할 수 있다.

  ```java
  operator.transactional(source.take(1));
  ```

실제 HTTP 연결에서도 첫 이벤트와 DB 커밋 사이에 시간이 있다. WebFlux가 진행 상태를 SSE로 보내는 예에서 서버는 R2DBC로 행을 INSERT하고 `started`를 보낸 뒤 다음 신호를 기다렸다. 트랜잭션은 `TransactionalOperator`로 **응답 Flux 전체**를 감쌌다.

| HTTP 200과 `started` 수신 뒤 | 클라이언트가 더 받은 이벤트 | 서버 트랜잭션 종료 뒤 DB |
|---|---|---|
| 서버가 다음 값을 보내고 정상 완료 | `done` | 커밋, 1행 |
| 클라이언트가 구독을 취소하고 서버에 취소가 전달됨 | 없음 | 롤백, 0행 |

Framework 7.1.0, Reactor Netty 1.4.0의 HTTP/1.1, H2 2.5.252에서 첫 이벤트 직후에는 양쪽 모두 별도 연결에서 0행이었다. 종료 뒤에는 서버의 트랜잭션 동기화 콜백과 별도 DB 조회로 커밋·롤백을 확인했다. 반면 서버가 전송 **전에 이미 커밋한** 다운로드 시작 기록은 이후 클라이언트가 취소해도 남는다. [[HTTP 호출 타임아웃과 재시도 예산#200을 받은 뒤 다운로드가 시간 초과로 끝나는 경우|200 응답과 다운로드 결과]]

## 실무 관점
- **`readOnly = true` 튜닝**: Hibernate의 flush 모드·읽기 전용 엔티티 처리와 JDBC read-only 힌트에 활용된다. 효과와 쓰기 차단 여부는 매니저·드라이버·DB에 따라 다르다. 이 속성만으로 읽기 replica가 자동 선택되지는 않으며, 별도의 DataSource 라우팅과 커넥션 획득 시점 설계가 필요하다.
- **트랜잭션은 필요한 비즈니스 작업의 경계에 둔다**: 보통 서비스에서 설정하면 웹 처리와 분리하기 쉽다. 명령형 트랜잭션은 컨트롤러에 붙여도 해당 메서드의 호출 경계에서 종료되며 이후 뷰 렌더링·응답 직렬화까지 자동으로 감싸지 않는다. 메서드 안의 외부 API 호출 등은 트랜잭션과 커넥션 점유 시간을 늘릴 수 있다.
- **메서드 가시성은 프록시 방식과 버전에 따라 다르다**: Spring 6.0부터 기본 클래스 기반 트랜잭션 프록시는 protected·package-visible 메서드도 처리한다. JDK 프록시는 public 인터페이스 메서드여야 한다. `publicMethodsOnly=true`로 제한한 설정인지도 확인한다. 모든 경우 실제 호출이 프록시를 거쳐야 한다.
- **캐시와 DB의 롤백 범위** — 가격을 바꾸고 같은 트랜잭션에서 다시 읽은 뒤 롤백하면, 일반 로컬 캐시에는 미커밋 가격이 남을 수 있다. [[Spring Cache 추상화#DB 롤백 뒤 캐시에는 어떤 가격이 남는가?|캐시 제거를 커밋 뒤로 미룬 실험]]에서 DB 값과 다음 조회 값을 비교한다.
- **테스트 코드의 자동 롤백 범위**: 테스트 관리 트랜잭션에 참여한 변경은 기본적으로 종료 시 롤백된다. 다른 스레드·실제 HTTP 서버·REQUIRES_NEW가 독립적으로 커밋한 데이터까지 정리되지는 않는다. 실제 커밋 이후 이벤트와 새 트랜잭션에서의 조회는 [[Spring 테스트 트랜잭션과 커밋 검증]]처럼 별도로 검증한다.
- **`@Async`, `@Transactional`을 같은 메서드에 함께 사용할 때의 함정**: 둘 다 프록시 기반 AOP라 동작 순서가 프록시 체인에 좌우되며, 비동기로 실행된 스레드는 원래 스레드의 트랜잭션(스레드 로컬 기반 `TransactionSynchronizationManager`)을 이어받지 못한다. 새로운 트랜잭션이 필요하면 명시적으로 설계해야 한다.

## 심화 Q&A

### Q. `@Transactional`이 걸린 메서드를 같은 클래스의 다른 `@Transactional` 메서드에서 호출하면 왜 새 트랜잭션이 안 생기는가?
외곽 메서드 본문의 `this`는 실제 대상 빈이다. `this.innerMethod()`의 수신자가 그 빈이므로 내부 메서드에 선언한 `REQUIRES_NEW`를 처리할 프록시 호출이 생기지 않는다. 외곽 호출이 트랜잭션을 열었다면 내부 DB 작업도 그 트랜잭션 안에서 실행된다. 별도 빈에 내부 메서드를 두고 주입받은 프록시로 호출하면 새 경계를 적용할 수 있다.

### Q. 트랜잭션 매니저가 여러 개(JPA + JDBC 등) 등록된 상태에서 `@Transactional`은 어떤 매니저를 쓰는가?
한 개의 후보 또는 명시된 기본 매니저를 사용한다. 여러 후보가 있으면 `@Transactional("txManagerBeanName")`, qualifier, `@Primary`, `TransactionManagementConfigurer` 등으로 선택 규칙을 명확히 한다. 모호한 구성의 실패가 항상 기동 시점에 드러나는 것은 아니며 첫 메서드 호출에서 발생할 수도 있다. 여러 DataSource의 로컬 매니저를 등록했다고 하나의 원자적 트랜잭션이 되지는 않는다. 여러 리소스를 원자적으로 묶을 때는 지원되는 JTA/XA 구성, 원자성이 필요하지 않을 때는 outbox나 보상 흐름을 검토한다.

### Q. 프록시 방식(런타임 AOP)과 AspectJ 컴파일 타임 위빙 방식의 `@Transactional`은 자기 호출 문제에서 차이가 있는가?
있다. AspectJ의 컴파일 타임/로드 타임 위빙은 바이트코드 자체에 어드바이스를 삽입하므로 프록시를 거치지 않는 자기 호출에도 트랜잭션이 적용된다. 다만 빌드 파이프라인에 위빙 과정을 추가해야 하는 복잡성이 있어, 대부분의 Spring Boot 프로젝트는 기본 프록시 방식을 그대로 쓰고 자기 호출 문제는 설계로 회피하는 쪽을 선택한다.

### Q. `@Transactional(readOnly = true)`로 표시했는데 내부에서 실제로 INSERT를 실행하면 어떻게 되는가?
PostgreSQL 18에서는 트랜잭션이 `BEGIN READ ONLY`로 시작했으면 일반 테이블 `INSERT`를 SQLSTATE `25006`으로 거부한다. Spring Framework 7.0.9의 `DataSourceTransactionManager`와 pgJDBC 42.7.13의 기본 `readOnlyMode=transaction` 조합은 autoCommit=false인 읽기 전용 트랜잭션을 이 방식으로 시작한다.

같은 드라이버라도 `readOnlyMode=ignore`이면 JDBC 힌트만으로 쓰기가 차단되지 않는다. `DataSourceTransactionManager`에서 `setEnforceReadOnly(true)`를 켜면 `SET TRANSACTION READ ONLY`를 따로 실행한다. 이 방식은 해당 SQL을 지원하는 DB에서 쓸 수 있다. 이미 시작된 쓰기 트랜잭션에 `REQUIRED`로 참여하면 바깥의 읽기 전용 속성을 따른다.

Spring Framework 7.1.0의 `JpaTransactionManager`와 Hibernate를 사용하는 별도의 읽기 전용 트랜잭션은 트랜잭션 전용 EntityManager에 `FlushMode.MANUAL`과 기본 읽기 전용 상태를 설정한다. Hibernate 7.1.36.Final·7.4.5.Final과 H2 2.5.252 조합에서 새로 로딩한 관리 엔티티의 스칼라 변경은 명시적으로 flush해도 반영되지 않았고, 명시적으로 실행한 JPQL 벌크 UPDATE는 반영됐다. 쓰기 제한은 실제 매니저·드라이버·DB와 권한 설정에서 확인한다.

### Q. 명령형 트랜잭션에서 여러 DAO는 어떻게 같은 커넥션을 쓰는가?
`TransactionSynchronizationManager`는 현재 스레드에 데이터소스나 `EntityManagerFactory` 같은 리소스 키별로 연결된 핸들과 트랜잭션 동기화 콜백을 둔다. `@TransactionalEventListener`도 이 콜백을 사용해 트랜잭션 완료를 관찰한다. `JdbcTemplate`은 `DataSourceUtils`를 통해 해당 데이터소스에 바인딩된 연결을 사용한다. 원본 풀의 `DataSource.getConnection()`을 호출하면 트랜잭션이 열린 같은 스레드에서도 별도 연결을 빌릴 수 있다.

Spring Boot 4.1.1·4.2.0의 `JpaTransactionManager`, HikariCP, H2 2.4.240·2.5.252 구성에서 수량 10을 8로 바꾼 뒤 커밋 전에 두 경로로 읽었다. 같은 데이터소스의 `JdbcTemplate`은 8을, 원본 풀에서 직접 빌린 연결은 10을 반환했다. 커밋 뒤 새 조회는 8이었다. 스레드를 옮긴 비동기 작업에는 이 명령형 리소스 바인딩이 전파되지 않는다.

### Q. 체크 예외에서는 기본적으로 롤백되지 않는다는 규칙이 실무에서 왜 자주 문제가 되는가?
외부 API 클라이언트나 파일 I/O 코드가 체크 예외(`IOException` 등)를 던지도록 설계된 경우, 이를 서비스 메서드에서 그대로 전파시키면 트랜잭션이 커밋되어 DB에는 이미 일부 변경이 반영된 채로 예외만 호출자에게 전달되는 상황이 생긴다. 이는 "예외가 발생했으니 당연히 롤백됐겠지"라는 직관과 어긋나는 대표적인 함정이라, 체크 예외를 다루는 트랜잭션 메서드에는 `rollbackFor`를 명시하거나 체크 예외를 런타임 예외로 감싸 던지는 컨벤션을 팀 차원에서 정해두는 것이 안전하다.

## 관련 개념
- [트랜잭션 전파와 격리](트랜잭션%20전파와%20격리.md)
- [JPA 영속성 컨텍스트](JPA%20영속성%20컨텍스트.md)
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)

## 참고 자료

적용 범위: Spring Framework 6.2·7.0·7.1의 proxy 모드 및 JDBC/JPA 트랜잭션. Future 예외 완료는 Framework 6.1부터 지원하며 구현 조건은 7.1.0 기준. 리액티브 취소 예시는 Framework 7.0.9·7.1.0, r2dbc-h2 1.1.0.RELEASE 및 H2 2.4.240·2.5.252 기준. JDBC readOnly 예시는 Framework 7.0.9·pgJDBC 42.7.13·PostgreSQL 18, JPA 예시는 Framework 7.1.0·Hibernate ORM 7.1.36.Final·7.4.5.Final·H2 2.5.252 기준.

- [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) — 가시성·기본 속성·rollbackOn·매니저 지정.
- [Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) — 참여 트랜잭션과 rollback-only.
- [Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — Framework 6.1 이후 반환 시 이미 실패한 Future의 롤백.
- [TransactionAspectSupport 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionAspectSupport.java) — Future 반환 시 실패 원인의 롤백 판정과 리액티브 취소 시 롤백 경로.
- [Programmatic Transaction Management — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/data-access/transaction/programmatic.adoc) — `TransactionalOperator`의 완료와 취소 계약.
- [RollbackRuleAttribute 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/RollbackRuleAttribute.java) — 클래스 타입과 예외명 패턴의 매칭.
- [RuleBasedTransactionAttribute 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/RuleBasedTransactionAttribute.java) — 상속 거리가 가장 가까운 규칙 선택.
- [JpaTransactionManager API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html) — 리소스 바인딩과 JDBC/JPA 경계.
- [Spring Transaction Resource Synchronization](https://docs.spring.io/spring-framework/reference/data-access/transaction/tx-resource-synchronization.html) — `JdbcTemplate`·`DataSourceUtils`의 트랜잭션 연결 사용과 `TransactionAwareDataSourceProxy`.
- [HibernateJpaDialect 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-orm/src/main/java/org/springframework/orm/jpa/vendor/HibernateJpaDialect.java) — 읽기 전용 트랜잭션의 flush 모드와 트랜잭션 전용 세션의 기본 읽기 전용 상태.
- [TestContext transaction management](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html) — 테스트 관리 트랜잭션·별도 스레드·독립 애플리케이션 트랜잭션.
- [pgJDBC 연결 설정](https://jdbc.postgresql.org/documentation/use/#connection-parameters) — readOnlyMode 설정과 BEGIN READ ONLY 조건.
- [42.7.13 PGProperty](https://github.com/pgjdbc/pgjdbc/blob/REL42.7.13/pgjdbc/src/main/java/org/postgresql/PGProperty.java) — readOnlyMode의 기본값.
- [DataSourceTransactionManager 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/jdbc/datasource/DataSourceTransactionManager.html#setEnforceReadOnly(boolean)) — JDBC 힌트와 명시 SQL 강제의 차이.
- [PostgreSQL 18 SET TRANSACTION](https://www.postgresql.org/docs/18/sql-set-transaction.html) — 읽기 전용 트랜잭션의 명령 제한과 임시 테이블 예외.
- [AbstractPlatformTransactionManager 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java) — 참여/새 물리 트랜잭션의 commit 경계와 rollback-only 분기.
