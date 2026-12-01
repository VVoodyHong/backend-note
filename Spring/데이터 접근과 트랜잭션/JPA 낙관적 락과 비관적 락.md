---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "jpa", "hibernate", "동시성", "transaction"]
aliases: ["JPA Lock", "Optimistic Locking", "Pessimistic Locking"]
updated: 2026-12-01
---

# JPA 낙관적 락과 비관적 락

## 핵심 정의
두 트랜잭션이 같은 재고를 읽고 수정할 때, 낙관적 락(Optimistic Locking)은 저장 시점에 읽었던 버전을 검사해 오래된 갱신을 발견한다. 비관적 락(Pessimistic Locking)은 보호할 행의 DB 잠금을 획득해 경쟁 갱신을 기다리게 한다. JPA에서는 `@Version`으로 버전 검사를 표현하고 `LockModeType`으로 잠금 모드를 지정한다. 실제 SQL과 잠금 범위는 구현체와 DB가 결정한다.

낙관적 락을 사용한 UPDATE도 실행 중 DB 쓰기 잠금을 얻을 수 있다. 아래 재고 예시에서는 잠금으로 기다리는 시간과 업데이트 결과가 달라지는 시점을 함께 본다. 잠금과 격리의 기본 동작은 [[락의 종류]], [[트랜잭션 격리 수준]]에서 다룬다.

## 동작 원리 / 구조

### 버전 기반 충돌 검출

```java
@Entity
class Stock {
    protected Stock() {} // JPA 표준의 public/protected 무인자 생성자

    @Id
    private Long id;

    @Version
    private long version;

    private int quantity;
}
```

관리 엔티티 변경을 반영할 때 provider는 읽은 버전을 검사하고 버전을 갱신한다. 숫자 버전의 대표적인 SQL 형태는 다음과 같다. 정확한 SQL·검사 시점은 provider에 따라 다르다.

```sql
UPDATE stock
SET quantity = ?, version = ?
WHERE id = ? AND version = ?;
```

다른 트랜잭션이 먼저 버전 변경을 커밋하면 이전 버전을 조건으로 실행한 갱신은 0행을 바꾼다. JPA의 버전 검사 실패는 API 호출·flush·commit 때 드러날 수 있다. 표준 `OptimisticLockException`은 트랜잭션을 rollback-only로 만든다. Spring 경계에서는 예외 변환으로 다른 상위 예외 타입이 보일 수도 있다.

#### 같은 재고 행에서 커밋과 롤백

PostgreSQL 18의 `READ COMMITTED`에서 두 트랜잭션 T1과 T2가 재고 1번의 수량 10과 버전 0을 읽었다고 하자. T1이 위 UPDATE로 수량을 9, 버전을 1로 바꾸고 트랜잭션을 열어 두면 행 잠금이 유지된다. T2가 같은 행에 `WHERE id = 1 AND version = 0`으로 UPDATE를 보내면 T1이 끝날 때까지 대기한다.

| T1의 종료 | 대기에서 풀린 T2의 UPDATE |
|---|---|
| `COMMIT` | PostgreSQL이 버전 1인 행에서 조건을 다시 검사한다. 조건이 맞지 않아 0행을 바꾸며, JPA 경로에서 낙관적 락 충돌이 발생한다. |
| `ROLLBACK` | 행은 수량 10과 버전 0으로 돌아온다. T2의 조건이 맞아 1행을 바꾼다. |

#### 재고 두 행에서 교착 상태가 되는 순서

새 트랜잭션을 시작하고 재고 1번과 2번 모두 버전 0에서 출발한다.

| 시점 | T1 | T2 |
|---|---|---|
| 각자 첫 UPDATE를 실행 | 재고 1번 잠금을 보유 | 재고 2번 잠금을 보유 |
| T1이 재고 2번 UPDATE 요청 | 1번을 쥔 채 T2를 기다림 | 2번 계속 보유 |
| T2가 재고 1번 UPDATE 요청 | T2를 기다림 | 2번을 쥔 채 T1을 기다림 |

두 트랜잭션의 상대 대기가 순환하면 PostgreSQL이 하나를 중단해 교착 상태를 해소한다. 같은 행만 갱신한 앞 사례에는 T2에서 T1으로 향하는 대기 하나만 있었다.

### 잠금 모드 선택

| 모드 | 의미 | 확인할 점 |
|---|---|---|
| `OPTIMISTIC` | 버전 검사를 요청 | 읽기 의존성 검출에도 사용하며 실제 검사 시점은 지연될 수 있음 |
| `OPTIMISTIC_FORCE_INCREMENT` | 낙관적 검사와 버전 증가 요청 | 일반 필드 변경 없이도 집합 루트의 버전을 바꿀 필요가 있는 경우 |
| `PESSIMISTIC_READ` | 동시 갱신을 막는 비관적 읽기 잠금 | DB가 지원하지 않으면 더 강한 잠금을 쓸 수 있음 |
| `PESSIMISTIC_WRITE` | 경쟁 갱신을 직렬화하는 비관적 잠금 | 일반 MVCC 읽기까지 전부 차단한다는 뜻은 아님 |
| `PESSIMISTIC_FORCE_INCREMENT` | 비관적 잠금과 버전 증가 | 버전 엔티티에 사용 |

Hibernate 7.1.36.Final·7.4.5.Final에서 `OPTIMISTIC_FORCE_INCREMENT`는 트랜잭션 완료 전 처리로 버전을 증가시킨다. 이 경우 일반 `flush()` 직후에도 객체의 버전은 이전 값일 수 있다. 같은 매핑에서 `PESSIMISTIC_FORCE_INCREMENT`는 잠금 호출 중 버전이 증가했다.

Spring Data JPA는 조회 메서드에 `@Lock`으로 잠금 모드를 지정한다. 잠금 조회와 변경을 같은 서비스 트랜잭션 안에 둔다.

```java
public interface StockRepository extends JpaRepository<Stock, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select s from Stock s where s.id = :id")
    Optional<Stock> findForUpdate(@Param("id") Long id);
}
```

`@Lock` 자체가 서비스 전체의 트랜잭션 경계를 만들지는 않는다. 잠금은 트랜잭션이 끝날 때 해제되며, 그 밖에서 상태를 판단·갱신하면 보호하려던 작업이 잠금 범위를 벗어난다.

## 실무 관점

- 충돌이 적고 재시도·충돌 응답을 수용할 수 있으면 낙관적 검사를 검토한다. 빈번한 충돌은 반복 재시도 비용을 키운다. 비관적 잠금은 대기·데드락·연결 점유 비용이 있으므로 임계 구역을 짧게 유지한다.
- 낙관적 충돌 후에는 실패한 트랜잭션과 엔티티를 계속 사용하지 않는다. 새 트랜잭션에서 다시 읽고 업무 조건을 재평가한다. 외부 결제·메시지 전송은 재시도 중 중복될 수 있으므로 멱등성·아웃박스를 함께 설계한다.
- “재고가 충분하면 차감”처럼 한 SQL로 표현할 수 있으면 `UPDATE ... SET quantity = quantity - :n WHERE quantity >= :n`과 변경 행 수 확인도 선택지다. 같은 테이블의 다른 JPA 경로가 버전을 사용한다면 버전 증가·관리 객체 정합성도 맞춘다.
- JPQL/Criteria 벌크 갱신은 `@Version` 검사·증가를 자동 수행하지 않는다. 벌크 UPDATE가 버전을 유지하면 관리 객체에 남은 이전 값이 뒤따르는 일반 UPDATE에 포함되어 벌크 변경을 덮어쓸 수 있다. Hibernate 7.1.36.Final·7.4.5.Final에서 `@DynamicUpdate`는 미변경 열을 제외했으며, 벌크가 버전도 올렸을 때는 오래된 관리 객체의 flush가 낙관적 락 충돌로 실패했다. 같은 트랜잭션에서 벌크와 일반 변경을 섞을 때는 버전 조건과 flush·clear·재조회 순서를 정한다.
- `jakarta.persistence.lock.timeout`은 밀리초 단위 힌트다. 모든 DB·드라이버가 동일하게 지원하지 않으므로 실제 잠금 대기와 예외를 검증한다. DB 잠금 대기, 쿼리 타임아웃, HTTP 요청 기한은 서로 다르다.

## 심화 Q&A

### Q. `@Version`만 붙이면 여러 행에 걸친 불변식도 보장되는가?
아니다. 서로 다른 행을 갱신하면 각 행의 버전 검사를 통과하면서 집합 조건을 깨뜨리는 쓰기 편향(Write Skew)이 가능하다. 공통 집합 루트의 버전·잠금, DB 제약, 적절한 SERIALIZABLE과 재시도 중 불변식에 맞는 방법을 선택한다. 버전 필드 하나가 임의의 조회 조건 전체를 보호하지 않는다.

### Q. 부모 엔티티를 비관적으로 잠그면 자식 엔티티도 전부 잠기는가?
Jakarta Persistence 3.2의 기본 범위(`PessimisticLockScope.NORMAL`)에서는 잠근 엔티티 자체의 상태를 저장한 행을 잠근다. 잠근 행에 외래 키가 있어도 그 키가 가리키는 엔티티의 행까지 잠그지는 않는다. `EXTENDED`는 잠근 엔티티가 소유한 관계의 조인 테이블과 요소 컬렉션의 행에도 잠금을 확장한다. 참조 엔티티의 상태나 이후 삽입될 행의 범위는 별도로 보호해야 한다. 자식 엔티티 변경을 막아야 한다면 필요한 잠금과 인덱스 범위를 실제 DB에서 확인한다.

### Q. 이미 관리 중인 엔티티를 비관적 잠금으로 다시 find하면 최신 필드로 바뀌는가?
`find(..., PESSIMISTIC_WRITE)`는 영속성 컨텍스트에 있는 객체를 반환하고 잠금을 획득하는 동작이지 자동 `refresh`가 아니다. 버전 엔티티라면 잠금 획득 시에도 버전을 검사하므로 다른 트랜잭션이 버전을 바꿨다면 `OptimisticLockException`이 발생할 수 있다. 버전을 올리지 않은 벌크 갱신은 잠금에 성공해도 관리 객체의 오래된 필드를 남길 수 있다. 다시 읽어야 한다면 미반영 변경을 덮어쓴다는 점을 고려해 `refresh(entity, lockMode)` 등 갱신 경계를 명시한다.

### Q. 조회 뒤 오랫동안 사용자가 편집하는 화면에 DB 잠금을 유지해야 하는가?
사용자 편집 시간 동안 트랜잭션과 연결을 유지하지 않는다. 응답의 버전 또는 ETag를 후속 변경 요청에서 대조하는 충돌 계약을 설계한다. 충돌 시 최신 상태를 보여주고 재입력·병합 여부를 결정한다. 서버가 새 버전을 재조회한 뒤 오래된 화면 값을 무조건 덮어쓰면 클라이언트 편집 충돌을 놓칠 수 있다.

### Q. 잠금 타임아웃과 낙관적 충돌을 catch한 뒤 같은 트랜잭션에서 재시도해도 되는가?
낙관적 충돌이나 트랜잭션 전체가 실패한 경우에는 새 경계가 필요하다. JPA는 문장 수준 잠금 타임아웃의 `LockTimeoutException`과 트랜잭션 수준 실패의 `PessimisticLockException`을 구분하지만 DB가 실제로 남긴 상태도 확인해야 한다. 예외를 삼켰다는 이유로 트랜잭션이 복구되지는 않는다.

## 관련 개념

- [[JPA 영속성 컨텍스트]]
- [[트랜잭션 전파와 격리]]
- [[락의 종류]]
- [[트랜잭션 격리 수준]]
- [[멱등성 키 설계]]

## 참고 자료

적용 범위: Jakarta Persistence 3.2, Spring Data JPA 4.1의 @Lock, Hibernate ORM 7.1.36.Final·7.4.5.Final의 버전 증가·벌크 갱신, PostgreSQL 18의 `READ COMMITTED`와 행 잠금.

- [Jakarta Persistence 3.2 §3.5·§4.11](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html) — 버전 검사·`NORMAL`과 `EXTENDED`의 잠금 범위·예외·timeout 힌트·벌크 갱신.
- [Spring Data JPA Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html) — 조회 메서드와 CRUD 재정의의 잠금 모드.
- [Spring Data JPA Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) — 선언한 쿼리 메서드와 서비스 트랜잭션 경계.
- [Hibernate ORM 7.1 Locking](https://docs.hibernate.org/orm/7.1/userguide/html_single/Hibernate_User_Guide.html#locking) — 낙관적·비관적 잠금과 provider 구현.
- [OptimisticForceIncrementLockingStrategy 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/dialect/lock/OptimisticForceIncrementLockingStrategy.java), [PessimisticForceIncrementLockingStrategy 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/dialect/lock/PessimisticForceIncrementLockingStrategy.java) — 버전 증가를 실행하는 시점.
- [DynamicUpdate 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/annotations/DynamicUpdate.java) — 수정한 열을 반영하는 UPDATE 생성.
- [PostgreSQL 18 — Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED) — 대기 중인 UPDATE의 조건 재검사와 선행 트랜잭션 종료에 따른 결과.
- [PostgreSQL 18 — Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-DEADLOCKS) — 행 갱신 순서와 교착 상태 감지.
