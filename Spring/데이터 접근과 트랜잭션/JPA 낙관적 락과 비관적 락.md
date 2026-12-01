---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "jpa", "hibernate", "동시성", "transaction"]
aliases: ["JPA Lock", "Optimistic Locking", "Pessimistic Locking", "JPA Optimistic Locking", "JPA Pessimistic Locking"]
updated: 2026-12-01
---

# JPA 낙관적 락과 비관적 락

## 핵심 정의
같은 재고를 두 트랜잭션이 수정할 때 낙관적 락(Optimistic Locking)은 쓰기 때 읽었던 버전을 검사한다. 비관적 락(Pessimistic Locking)은 보호할 행의 DB 잠금을 먼저 얻고 경쟁 갱신을 기다리게 한다. JPA의 `@Version`은 버전 검사를 표현하고 `LockModeType`은 잠금 모드를 지정한다. 실제 SQL과 잠금 범위는 구현체와 DB가 결정한다.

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

#### 현재 수량을 UPDATE에서 검사할 때

`@Version` 검사 없이 같은 재고 1번을 갱신하는 두 SQL을 비교했다. PostgreSQL 18.6 `READ COMMITTED`에서 T1과 T2는 둘 다 수량 10을 읽었다. T1이 4개를 차감하는 동안 7개를 요청한 T2는 행 잠금을 기다렸다. T1이 커밋해 수량이 6이 된 뒤 T2의 결과는 다음과 같았다.

| T2의 갱신 방식 | T2 변경 행 수 | 최종 수량 |
|---|---|---|
| 이전 조회로 계산한 수량 3을 저장 | 1 | 3 |
| 현재 수량이 7 이상일 때 7을 차감 | 0 | 6 |

두 번째 SQL은 `SET quantity = quantity - 7`과 `WHERE id = 1 AND quantity >= 7`을 같은 문에 둔다. 대기에서 풀린 DB가 수량 6인 행에 조건을 다시 적용하므로 차감되지 않았다. 재고가 부족하면 T2는 0행을 업무 실패로 처리한다.

#### 재고 두 행에서 교착 상태가 되는 순서

새 트랜잭션에서 T1은 재고 1번을, T2는 재고 2번을 먼저 갱신해 잠금을 보유했다. 이제 T1은 재고 2번을, T2는 재고 1번을 갱신하려고 한다. 화살표는 **잠금을 기다리는 쪽에서 보유한 쪽**을 향한다.

```mermaid
flowchart TB
    accTitle: 두 재고 행의 잠금으로 생긴 교착 상태
    accDescr: T1은 1번을 잠근 채 T2의 2번을 기다린다. 동시에 T2는 2번을 잠근 채 T1의 1번을 기다린다. 두 대기가 서로 이어져 순환한다.
    T1["T1 · 재고 1번 잠금"]
    T2["T2 · 재고 2번 잠금"]
    T1 -->|"재고 2번 대기"| T2
    T2 -->|"재고 1번 대기"| T1
```

두 화살표가 고리를 이루면 어느 쪽도 먼저 진행할 수 없어 PostgreSQL이 한 트랜잭션을 중단한다. 앞의 같은 재고 한 행 예에서는 T2만 T1을 기다렸다. 그 대기는 T1이 커밋하거나 롤백하면 풀린다.

### 잠금 모드 선택

읽은 행에 의존하는 작업에서 나중에 충돌을 검출할지, 지금부터 다른 쓰기를 막을지 먼저 고른다.

- **버전 검사** — `OPTIMISTIC`은 버전을 검사한다. 실제 검사는 지연될 수 있다. 일반 필드를 바꾸지 않아도 버전을 올려야 하면 `OPTIMISTIC_FORCE_INCREMENT`를 사용한다.
- **읽는 동안 갱신 방지** — `PESSIMISTIC_READ`는 경쟁 갱신을 막는다. DB가 이 읽기 잠금을 지원하지 않으면 더 강한 잠금을 사용할 수 있다.
- **경쟁 갱신 직렬화** — `PESSIMISTIC_WRITE`는 다른 갱신이 같은 행을 동시에 바꾸지 못하게 한다. 일반 MVCC 조회가 이 잠금을 기다리는지는 DB에 달려 있다. 버전까지 올릴 때는 `PESSIMISTIC_FORCE_INCREMENT`를 사용한다.

Hibernate 7.1.36.Final·7.4.5.Final에서 `OPTIMISTIC_FORCE_INCREMENT`는 트랜잭션 완료 전 처리로 버전을 증가시킨다. 이 경우 일반 `flush()` 직후에도 객체의 버전은 이전 값일 수 있다. 같은 매핑에서 `PESSIMISTIC_FORCE_INCREMENT`는 잠금 호출 중 버전이 증가했다.

Spring Data JPA는 조회 메서드에 `@Lock`으로 잠금 모드를 지정한다. 잠금 조회와 변경을 같은 서비스 트랜잭션 안에 둔다.

```java
public interface StockRepository extends JpaRepository<Stock, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select s from Stock s where s.id = :id")
    Optional<Stock> findForUpdate(@Param("id") Long id);
}
```

예를 들어 위 저장소의 `findForUpdate(1L)`를 트랜잭션 없이 호출하면 원인 예외는 `TransactionRequiredException`이다. 서비스의 쓰기 트랜잭션에서 같은 메서드를 호출하면 잠긴 행을 읽고, 같은 트랜잭션에서 수량을 확인해 변경할 수 있다. 잠금은 커밋이나 롤백으로 트랜잭션을 끝낼 때 해제된다.

## 실무 관점

- 충돌이 적고 재시도·충돌 응답을 수용할 수 있으면 낙관적 검사를 검토한다. 빈번한 충돌은 반복 재시도 비용을 키운다. 비관적 잠금은 대기·데드락·연결 점유 비용이 있으므로 임계 구역을 짧게 유지한다.
- 낙관적 충돌 후에는 실패한 트랜잭션과 엔티티를 계속 사용하지 않는다. 새 트랜잭션에서 다시 읽고 업무 조건을 재평가한다. 외부 결제·메시지 전송은 재시도 중 중복될 수 있으므로 멱등성·아웃박스를 함께 설계한다.
- 조건부 SQL을 JPA의 버전 검사와 함께 쓴다면 버전 증가와 이미 관리 중인 객체의 재조회 계획도 맞춘다.
- JPQL/Criteria 벌크 갱신은 `@Version` 검사·증가를 자동 수행하지 않는다. 벌크 UPDATE가 버전을 유지하면 관리 객체에 남은 이전 값이 뒤따르는 일반 UPDATE에 포함되어 벌크 변경을 덮어쓸 수 있다. Hibernate 7.1.36.Final·7.4.5.Final에서 `@DynamicUpdate`는 미변경 열을 제외했으며, 벌크가 버전도 올렸을 때는 오래된 관리 객체의 flush가 낙관적 락 충돌로 실패했다. 같은 트랜잭션에서 벌크와 일반 변경을 섞을 때는 버전 조건과 flush·clear·재조회 순서를 정한다.
- `jakarta.persistence.lock.timeout`은 밀리초 단위 힌트다. 모든 DB·드라이버가 동일하게 지원하지 않으므로 실제 잠금 대기와 예외를 검증한다. DB 잠금 대기, 쿼리 타임아웃, HTTP 요청 기한은 서로 다르다.

## 심화 Q&A

### Q. `@Version`만 붙이면 여러 행에 걸친 불변식도 보장되는가?
서로 다른 행을 갱신하는 두 트랜잭션은 각 행의 `@Version` 검사를 통과하고도 두 행에 걸친 조건을 깨뜨릴 수 있다. 이를 쓰기 편향(write skew)이라고 한다. 공통 집합 루트의 버전·잠금, DB 제약, 적절한 SERIALIZABLE과 재시도 중 불변식에 맞는 방법을 선택한다. 버전 필드 하나가 임의의 조회 조건 전체를 보호하지 않는다.

### Q. 부모 엔티티를 비관적으로 잠그면 자식 엔티티도 전부 잠기는가?
주문 행이 고객 외래 키를 가진다고 하자. 기본 범위(`NORMAL`)로 주문을 잠그면 주문 상태를 저장한 행을 보호한다. 주문의 고객 ID를 읽을 수 있어도 그 고객 행에 대한 잠금까지 얻은 것은 아니다.

`EXTENDED`는 주문이 소유하는 관계의 조인 테이블 행과 요소 컬렉션 행까지 범위를 넓힌다. 참조한 엔티티의 상태나 새 행의 삽입까지 보호해야 한다면 그 데이터에 필요한 잠금·제약을 DB에서 확인한다.

### Q. 이미 관리 중인 엔티티를 비관적 잠금으로 다시 find하면 최신 필드로 바뀌는가?
`find(..., PESSIMISTIC_WRITE)`는 기존 관리 객체를 반환하면서 잠금을 얻는다. 버전 엔티티의 버전이 바뀌었다면 이때도 `OptimisticLockException`이 발생할 수 있다. 벌크 갱신이 버전을 유지했다면 잠금에 성공해도 객체의 오래된 값이 남을 수 있다. DB 값으로 갱신하려면 `refresh(entity, lockMode)`를 쓰고, 미반영 변경이 덮어써지는 점을 확인한다.

### Q. 조회 뒤 오랫동안 사용자가 편집하는 화면에 DB 잠금을 유지해야 하는가?
사용자 편집 시간 동안 트랜잭션과 연결을 유지하지 않는다. 응답의 버전 또는 ETag를 후속 변경 요청에서 대조하는 충돌 계약을 설계한다. 충돌 시 최신 상태를 보여주고 재입력·병합 여부를 결정한다. 서버가 새 버전을 재조회한 뒤 오래된 화면 값을 무조건 덮어쓰면 클라이언트 편집 충돌을 놓칠 수 있다.

### Q. 잠금 타임아웃과 낙관적 충돌을 catch한 뒤 같은 트랜잭션에서 재시도해도 되는가?
낙관적 충돌이나 트랜잭션 전체가 실패한 경우에는 새 경계가 필요하다. JPA는 문장 수준 잠금 타임아웃의 `LockTimeoutException`과 트랜잭션 수준 실패의 `PessimisticLockException`을 구분하지만 DB가 실제로 남긴 상태도 확인해야 한다. 예외를 삼켰다는 이유로 트랜잭션이 복구되지는 않는다.

## 관련 개념

- [JPA 영속성 컨텍스트](JPA%20영속성%20컨텍스트.md)
- [트랜잭션 전파와 격리](트랜잭션%20전파와%20격리.md)
- [락의 종류](../../데이터베이스/트랜잭션과%20동시성%20제어/락의%20종류.md)
- [트랜잭션 격리 수준](../../데이터베이스/트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md)
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md) — 낙관적 락 충돌을 재시도할 때 이미 실행한 결제·주문이 두 번 처리되지 않게 한다.

## 참고 자료

적용 범위: Jakarta Persistence 3.2, Spring Data JPA 4.1의 @Lock, Hibernate ORM 7.1.36.Final·7.4.5.Final의 버전 증가·벌크 갱신, PostgreSQL 18의 `READ COMMITTED`와 행 잠금.

- [Jakarta Persistence 3.2 §3.5·§4.11](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html) — 버전 검사·`NORMAL`과 `EXTENDED`의 잠금 범위·예외·timeout 힌트·벌크 갱신.
- [Spring Data JPA Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html) — 조회 메서드와 CRUD 재정의의 잠금 모드.
- [Spring Data JPA Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) — 선언한 쿼리 메서드와 서비스 트랜잭션 경계.
- [Hibernate ORM 7.1 Locking](https://docs.hibernate.org/orm/7.1/userguide/html_single/Hibernate_User_Guide.html#locking) — 낙관적·비관적 잠금과 provider 구현.
- [Hibernate 7.4.5 낙관적 버전 증가 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/dialect/lock/OptimisticForceIncrementLockingStrategy.java), [비관적 버전 증가 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/dialect/lock/PessimisticForceIncrementLockingStrategy.java) — 버전 증가를 실행하는 시점.
- [DynamicUpdate 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/annotations/DynamicUpdate.java) — 수정한 열을 반영하는 UPDATE 생성.
- [PostgreSQL 18 — Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED) — 행 잠금 대기에서 풀린 UPDATE가 최신 행에 조건을 다시 적용하는 규칙.
- [PostgreSQL 18 — Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-DEADLOCKS) — 행 갱신 순서와 교착 상태 감지.
