---
category: Spring/테스트 전략
tags: [spring, testing, transaction]
aliases: [TestTransaction, 테스트 관리 트랜잭션]
updated: 2026-12-20
---

# Spring 테스트 트랜잭션과 커밋 검증

## 핵심 정의
Spring TestContext는 `@Transactional` 테스트 전에 테스트 관리 트랜잭션(Test-managed Transaction)을 열고 기본적으로 테스트 종료 때 롤백한다. 서비스 프록시의 [[Transactional 동작 원리|애플리케이션 트랜잭션]]은 서비스 호출의 전파 규칙을 따른다.

저장한 주문이 1차 캐시에서 조회돼도 미실행 `INSERT`는 `flush()`에서 실패할 수 있다. DB가 제약 검사를 커밋까지 미루면 `flush()` 성공 뒤에도 커밋에서 실패할 수 있다. [[#flush, clear, commit은 검증 대상이 다르다|주문을 커밋한 뒤 다시 읽는 예]]에서는 새 트랜잭션에서 `clear()`로 1차 캐시를 비우고 같은 주문 ID를 조회한다. 테스트를 롤백해도 주문이 남았다면 [[#MockMvc 비동기 쓰기와 테스트 롤백|어느 스레드가 저장했는지]] 확인한다.

## 동작 원리 / 구조

### 테스트와 서비스가 공유하는 경계

`TransactionalTestExecutionListener`가 `PlatformTransactionManager`로 테스트 트랜잭션을 연다. 같은 스레드의 `REQUIRED` 서비스 호출은 보통 이 트랜잭션에 참여하므로 서비스 메서드가 반환해도 물리적 커밋은 아직 없다.

| 실행 위치 | 기본 테스트 트랜잭션과의 관계 |
|---|---|
| 테스트 메서드, `@BeforeEach`, `@AfterEach` | 테스트 트랜잭션 안에서 실행 |
| `@BeforeTransaction`, `@AfterTransaction` | 각각 첫 트랜잭션 전, 테스트 종료 시 실행 |
| `@BeforeAll`, `@AfterAll` | 테스트 메서드의 트랜잭션 밖 |
| 다른 스레드의 작업 | 테스트의 JDBC 연결·트랜잭션을 이어받지 않음 |
| `REQUIRES_NEW` 서비스 | 외부 테스트 트랜잭션과 독립된 커밋·롤백 |

테스트에 `NOT_SUPPORTED`나 `NEVER`를 지정하면 테스트 트랜잭션을 만들지 않는다. 이때 서비스 프록시의 `@Transactional`까지 해제되는 것은 아니다. `@BeforeTransaction`·`@AfterTransaction`도 트랜잭션 테스트에만 호출된다.

### flush, clear, commit은 검증 대상이 다르다

주문을 저장한 뒤 테스트 트랜잭션을 커밋하고, 새 트랜잭션에서 같은 ID를 읽는다.

| 완료한 작업 | 확인한 사실 |
|---|---|
| `entityManager.flush()` | 저장 SQL 실행. 커밋 전 |
| `flagForCommit()` | 커밋하도록 표시 |
| `TestTransaction.end()` 성공 | 첫 트랜잭션 커밋 |
| `start()`·`clear()` 후 같은 ID 조회 | 새 트랜잭션에서 이전 관리 객체 없이 조회 |

`flush()`는 SQL 실행 오류를 드러낸다. 커밋 시점의 검사와 동기화 콜백까지 확인하려면 실제 커밋이 필요하다. 2차 캐시를 쓰면 재조회 결과에 미치는 영향도 따로 통제한다.

`@Commit` 또는 `@Rollback(false)`로 테스트 종료 시 커밋을 선택할 수 있다. 테스트 중간에 경계를 제어하려면 `TestTransaction`을 사용한다.

```java
@Test
@Transactional
void committedOrderCanBeRead() {
    Long id = orderService.createOrder();
    entityManager.flush();
    TestTransaction.flagForCommit();
    TestTransaction.end(); // 실제 커밋을 여기서 시도

    TestTransaction.start(); // 새 테스트 트랜잭션
    entityManager.clear();
    assertNotNull(entityManager.find(Order.class, id));
    // 여기서 주문을 삭제해도 기본 롤백으로 삭제가 취소된다.
}
```

`start()`로 시작한 새 테스트 트랜잭션의 롤백 여부는 테스트의 기본 정책을 따른다. 첫 트랜잭션에서 커밋한 주문은 다음 실행에도 남는다. 테스트 전용 DB를 새로 만들거나, 생성한 ID를 테스트 필드에 보관해 [[#`@AfterEach`에서 지운 주문이 왜 남을까?|테스트 트랜잭션이 끝난 뒤 삭제]]한다.

Framework 7.1.0·H2 2.5.252에서 `JdbcTemplate`으로 주문 42를 저장하고 `flagForCommit()`과 `end()`를 호출했다. `end()` 직후 새 조회에서 42가 보였고 `@AfterTransaction` 호출은 0회였다. `start()` 뒤에 넣은 주문 43은 테스트 종료 시 롤백됐다. 이어 `@AfterTransaction`이 한 번 실행돼 42만 읽었다.

운영 코드의 자동 flush 시점을 검증할 때는 테스트가 대상 호출 전에 `flush()`를 추가했는지 확인한다. [[JPA 영속성 컨텍스트#벌크 UPDATE가 0행이어도 남는 변경이 달라질 때|벌크 직전의 재고 변경]]에서는 호출 전에 미반영 상태를 유지한 채 SQL 순서와 커밋 후 수량을 함께 비교했다.

#### 커밋을 요청했는데 `end()`에서 롤백되는 이유

`flagForCommit()`은 **커밋을 요청**한다. 서비스가 남긴 [[트랜잭션 전파와 격리#rollback-only 표시 뒤 바깥에서 보이는 값|공유 트랜잭션의 롤백 표시]]를 지우지는 못한다. Framework 7.1.1의 `DataSourceTransactionManager`와 H2 2.5.252에서 `REQUIRED` 서비스가 주문 42를 저장하고 `IllegalStateException`을 던졌다. 테스트가 프록시 밖에서 `assertThrows`로 예외를 확인한 뒤의 결과다.

```text
같은 연결에서 조회 → 42 보임
flagForCommit()
  isFlaggedForRollback() → false
end()
  → UnexpectedRollbackException
새 연결에서 조회 → 42 없음
```

`TestTransaction.isFlaggedForRollback()`의 `false`는 테스트가 종료 때 커밋을 시도한다는 뜻이다.

#### `@AfterEach`에서 지운 주문이 왜 남을까?

`end()`가 성공해 주문 42를 커밋한 뒤 `TestTransaction.start()`로 새 트랜잭션을 열었다. 이번에는 `@AfterEach`에서 `DELETE FROM orders WHERE id = 42`를 실행했다. Framework 7.1.1, JUnit Jupiter 6.1.3, H2 2.5.252의 기본 롤백 정책에서 관찰한 순서다.

```text
첫 경계       42 저장·커밋
@AfterEach    42 삭제 → 0건
테스트 롤백   삭제도 취소
@AfterTransaction  42 보임
```

삭제도 새 트랜잭션에 참여해 함께 롤백됐다. `@AfterTransaction`에서 같은 키를 다시 삭제하자 이번에는 자동 커밋 연결에서 처리돼 다음 조회도 0건이었다. 정리 SQL의 영향 행 수와 정리 트랜잭션의 종료 결과를 함께 본다.

### MockMvc 비동기 쓰기와 테스트 롤백

같은 `@Transactional` 테스트에서 동기 컨트롤러로 행 `3`을, `Callable` 컨트롤러로 행 `4`를 삽입했다. Framework 7.1.0, `JdbcTemplate`, H2의 기본 auto-commit 연결을 썼고 워커에는 별도 트랜잭션을 열지 않았다. 비동기 응답까지 기다린 뒤 테스트를 롤백하고 새 연결에서 조회했다.

| 삽입 위치 | 실제 트랜잭션 | 롤백 후 행 |
|---|---|---|
| 테스트 스레드 | 활성 | `3` 없음 |
| 새 `Callable` 워커 | 비활성 | `4` 남음 |

행 `4`가 남은 이유는 JDBC 연결이 테스트 스레드에 묶여 있었기 때문이다. 워커에는 테스트 상태 표식만 상속됐다. 같은 워커에서 다음 두 값을 확인했다.

```java
TestTransaction.isActive();  // true
TransactionSynchronizationManager
    .isActualTransactionActive();  // false
```

새 워커는 테스트 상태를 보관하는 [[ThreadLocal#Q. `InheritableThreadLocal`은 제출할 때마다 상속되는가?|상속 가능한 스레드 로컬]]을 통해 아직 끝나지 않은 테스트 트랜잭션을 볼 수 있다. 실제 JDBC 작업이 그 트랜잭션에 참여했는지는 실행 스레드에서 확인한다.

#### 시간 초과가 없어도 한 주문만 남은 경우

같은 `@Transactional` 테스트에서 JUnit Jupiter 6.1.3의 시간 제한 방식만 바꿔 주문을 넣었다. Spring Framework 7.1.1, `DataSourceTransactionManager`, H2 2.5.252를 썼다. `insert`는 별도 트랜잭션을 열지 않고 `JdbcTemplate`으로 ID 하나를 저장하는 메서드다. 테스트 시작 시 주문 테이블은 비어 있었다.

```java
var time = Duration.ofSeconds(3);
assertTimeout(time, () -> insert(41));
assertTimeoutPreemptively(time, () -> insert(42));
```

두 검증 모두 3초 안에 통과했다. 두 작업 모두 `TestTransaction.isActive()`가 `true`였다. 각 INSERT를 실행한 연결에서 자동 커밋 여부를 읽고, 테스트 롤백 뒤 `@AfterTransaction`에서 주문을 조회했다.

| 주문 | 실행 스레드 | 자동 커밋 | 롤백 뒤 |
|---|---|---|---|
| 41 | 테스트 스레드 | 꺼짐 | 없음 |
| 42 | 새 워커 | 켜짐 | 남음 |

`assertTimeout`은 테스트 스레드에서 작업을 실행한다. 선점형 시간 제한(Preemptive Timeout)을 쓰는 두 번째 호출은 작업을 시작할 때부터 스레드가 다르다. 주문 42는 테스트가 롤백을 요청하기 전에 이미 커밋됐다.

### 랜덤 포트의 서버가 준비 데이터를 읽는 조건

Boot 4.2.0, Framework 7.1.0과 H2 2.5.252에서 `@SpringBootTest`의 `RANDOM_PORT`로 내장 Tomcat 11.0.27을 실행했다. 두 `@Transactional` 테스트에 같은 `@Sql`로 주문 42를 추가했다. 테스트 스레드에서 그 행을 확인한 뒤, 실제 HTTP로 `GET /orders/42`를 보냈다.

두 테스트의 JDBC 조회에서는 모두 주문 42가 보였다. `@SqlConfig`의 트랜잭션 모드에 따라 달라진 것은 서버가 읽은 값과 테스트 롤백 뒤의 상태다.

| 준비 SQL | 서버 응답 | 롤백 뒤 |
|---|---|---|
| 기본 설정 | 404 | 0행 |
| `ISOLATED` | 200 | 1행 |

기본 설정에서 이 SQL은 테스트 트랜잭션에 참여했다. 서버 스레드는 별도 연결에서 H2 기본 격리 수준인 `READ COMMITTED`로 조회해 미커밋 행을 읽지 못했다. `ISOLATED`는 SQL을 별도 트랜잭션에서 즉시 커밋했다. 이 경우 서버가 읽은 행은 테스트 롤백 뒤에도 남으므로 테스트별 키를 사용하고 정리 단계에서 해당 행을 삭제한다.

### 문서의 지원 계약과 관찰된 구현을 구분

7.0.9 공식 지원표는 테스트의 `@Transactional`에서 `isolation`·`timeout`·`readOnly`를 지원하지 않는 속성으로 명시한다. 이를 **항상 무시된다**고 바꿔 읽으면 안 된다. Framework 7.0.9의 `DataSourceTransactionManager` 구성에서는 격리 수준·readOnly 플래그·타임아웃이 전달됐다. 소스도 속성을 위임해 트랜잭션 매니저에 넘긴다.

이는 해당 조합의 구현 관찰이며 지원 계약을 확장하지 않는다. 격리 수준·타임아웃 자체를 검증할 때는 테스트 바깥 트랜잭션을 제거한 뒤 서비스 경계나 명시적인 `TransactionTemplate`으로 조건을 통제한다. 테스트의 `rollbackFor`를 서비스 예외 규칙 검증 수단으로 쓰지 않는다. 테스트 종료 정책은 `@Rollback`·`@Commit`·`TestTransaction`으로 설정한다.

## 실무 관점

- 실제 서버 요청에서 이미 커밋한 변경도 테스트 스레드의 롤백 뒤 남을 수 있다. 준비 데이터와 서버가 추가한 데이터를 모두 정리 범위에 넣는다.
- 테스트의 성공·실패 표시와 DB 종료 정책도 따로 확인한다. JUnit Jupiter의 두 `@Transactional` 테스트가 각각 행 `11`, `12`를 넣은 뒤 같은 assertion에서 실패했다. 기본 정책을 쓴 첫 테스트의 `11`은 롤백됐고, `@Commit`을 지정한 둘째 테스트의 `12`는 저장됐다. 트랜잭션 자체가 rollback-only로 표시되거나 커밋에 실패하면 결과는 달라진다.
- 롤백만 하는 테스트에서는 해당 트랜잭션의 `AFTER_COMMIT` 이벤트와 커밋된 아웃박스 데이터의 후속 처리를 확인할 수 없다. `REQUIRES_NEW`의 독립 커밋은 남을 수 있으므로 별도 조회·정리로 검증한다. 커밋 이후 작업에는 결과와 실패 복구를 확인하는 테스트를 둔다.
- 커밋 테스트에는 전용 DB·스키마나 고유 키를 쓰고, 테스트가 실패해도 해당 데이터만 정리한다. `@DirtiesContext`는 DB 레코드 삭제 수단이 아니다.
- H2로 확인한 테스트 트랜잭션 경계를 PostgreSQL/MySQL의 잠금·격리·지연 제약 동작까지 일반화하지 않는다. 실제 엔진의 계약은 [[TestContainers#Q. 주문 저장 테스트에 H2 대신 PostgreSQL이 필요할까?|대상 DB를 실행하는 테스트]]에서 확인한다.

## 심화 Q&A

### Q. 저장 직후 조회가 성공했는데 운영에서는 커밋이 실패하는 이유는?
조회가 1차 캐시를 읽었거나 DB가 제약 검사를 커밋까지 미뤘을 수 있다. 두 번째 경우는 SQL을 실행하고 같은 연결에서 행까지 읽어도 놓칠 수 있다.

PostgreSQL 19.0에서 이미 주문 42에 업무 키 `K`를 저장해 커밋했다. 주문 43에도 `K`를 넣었다. 업무 키의 `UNIQUE` 제약만 바꾼 DB 실험이다.

| 제약 검사 시점 | INSERT와 조회 | 트랜잭션 종료 |
|---|---|---|
| 즉시 | INSERT 실패 | 롤백 |
| 커밋으로 지연 | 42·43 보임 | 롤백 성공 |
| 커밋으로 지연 | 42·43 보임 | 커밋 실패 |

마지막 두 경우는 `UNIQUE DEFERRABLE INITIALLY DEFERRED`를 사용했다. 세 경우 모두 종료 뒤에는 42만 남았다. 중복 오류 `23505`는 첫 행의 INSERT와 마지막 행의 커밋에서만 발생했다. 기본 롤백 테스트는 둘째 행처럼 중복을 놓칠 수 있어 [[#flush, clear, commit은 검증 대상이 다르다|실제 커밋을 시도하는 경계]]가 필요하다.

### Q. `REQUIRES_NEW`로 기록한 감사 로그가 테스트 종료 후 남는 이유는?
별도 물리적 트랜잭션이 이미 커밋했기 때문이다. 외부 테스트 롤백은 이를 되돌리지 못한다. 독립 커밋이 요구사항인지 검증하고 해당 데이터도 정리한다. 안쪽 작업이 바깥 트랜잭션에서 잠근 행에 접근하면 잠금이 풀릴 때까지 기다릴 수 있다.

### Q. 서비스의 체크 예외 롤백 규칙은 어떻게 검증하는가?
예외를 확인한 뒤 **어떤 트랜잭션이 행을 확정하거나 되돌렸는지** 본다. Framework 7.1.0과 H2 2.5.252에서 프록시를 거쳐 영수증 42를 저장하고 `IOException`을 던지는 서비스를 호출했다. 각 테스트 실행이 끝난 뒤 새 조회에서 같은 영수증을 확인했다.

| 서비스를 호출한 테스트 경계 | 기본값 | `IOException` 롤백 지정 |
|---|---|---|
| 테스트 트랜잭션이 있고 마지막에 롤백 | 0행 | 0행 |
| 테스트 트랜잭션 없이 서비스가 시작·종료 | 1행 | 0행 |

첫 행만 확인하면 서비스의 두 설정이 모두 같은 결과로 보인다. 서비스가 자기 트랜잭션을 시작하도록 하고, 프록시 밖에서 예외를 확인한 뒤 별도의 조회로 행을 검사한다. self-invocation으로 프록시를 거치지 않는 호출이 있는지도 점검한다.

### Q. 커밋 후 콜백이 실행됐으면 메시지 발행까지 안전한가?
콜백 실행 사실과 외부 브로커의 저장은 별개다. 커밋 후 프로세스 종료·발행 실패를 견뎌야 하면 [[트랜잭셔널 아웃박스]] 등으로 복구 경로를 설계하고 중복 처리도 검증한다.

## 관련 개념

- [단위 테스트와 통합 테스트 경계](단위%20테스트와%20통합%20테스트%20경계.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [트랜잭션 전파와 격리](../데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [JPA 영속성 컨텍스트](../데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [Spring Event와 비동기 처리](../인프라%20연동/Spring%20Event와%20비동기%20처리.md) — 커밋 뒤에 실행할 리스너를 테스트할 때 이벤트 발행과 작업 제출 중 어디까지 진행됐는지 확인한다.
- [TestContainers](TestContainers.md)

## 참고 자료

Spring Framework 7.0.9·7.1.0·7.1.1, Boot 4.1.1·4.2.0과 Jakarta Persistence 3.2를 기준으로 한다. 시간 제한 비교에는 JUnit Jupiter 6.1.3과 H2 2.5.252를 썼다.

### 테스트 트랜잭션과 SQL 실행

- [TestContext transaction management](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html) — 기본 롤백·생명주기·flush·별도 스레드와 공식 속성 지원표.
- [Executing SQL Scripts — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/testing/testcontext-framework/executing-sql.adoc) — `@Sql` 준비·정리 스크립트와 별도 커밋.
- [SqlConfig.TransactionMode 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/test/context/jdbc/SqlConfig.TransactionMode.html) — Framework 7.1.0의 `INFERRED` 트랜잭션 선택과 `ISOLATED` 커밋.
- [TestTransaction 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/test/context/transaction/TestTransaction.html) — 명시적 종료·재시작 API.
- [테스트 트랜잭션 콜백 7.1.0 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-test/src/main/java/org/springframework/test/context/transaction/TransactionalTestExecutionListener.java#L242-L276) — 첫 시작 전과 테스트 종료 시의 콜백 호출.

### 커밋 조건과 스레드 경계

- [Jakarta Persistence 3.2 EntityManager](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html) — flush·clear·1차/2차 캐시 경계.
- [PostgreSQL 19 CREATE TABLE](https://www.postgresql.org/docs/19/sql-createtable.html) · [오류 코드](https://www.postgresql.org/docs/19/errcodes-appendix.html) — `DEFERRABLE INITIALLY DEFERRED`와 `23505` 중복 오류.
- [Testing Spring Boot Applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) — 실제 서버의 별도 스레드·트랜잭션.
- [JUnit Jupiter 6.1.3 Assertions](https://docs.junit.org/6.1.3/api/org.junit.jupiter.api/org/junit/jupiter/api/Assertions.html) — 두 시간 제한 방식의 실행 스레드와 Spring 테스트 트랜잭션.
- Framework 7.1.1 [테스트 상태 보관](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/transaction/TransactionContextHolder.java#L18-L21) · [활성 여부 확인](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/transaction/TestTransaction.java#L43-L50) · [스레드에 연결한 상태](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationManager.java#L62-L82) — 테스트 상태의 상속과 트랜잭션 리소스의 보관 위치.

### 테스트 리스너와 트랜잭션 속성

- [TransactionalTestExecutionListener 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-test/src/main/java/org/springframework/test/context/transaction/TransactionalTestExecutionListener.java) — 서비스 AOP와 다른 테스트 경계 관리.
- [TransactionContext 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-test/src/main/java/org/springframework/test/context/transaction/TransactionContext.java) — 테스트의 종료 표시를 읽어 트랜잭션 관리자에 커밋·롤백을 요청하는 지점.
- [TransactionContext 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-test/src/main/java/org/springframework/test/context/transaction/TransactionContext.java) — 속성 전달과 rollback flag에 따른 종료.
- [TestContextTransactionUtils 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-test/src/main/java/org/springframework/test/context/transaction/TestContextTransactionUtils.java) — 속성 위임 구현. 공식 지원표와 특정 버전의 구현 동작은 구분.
