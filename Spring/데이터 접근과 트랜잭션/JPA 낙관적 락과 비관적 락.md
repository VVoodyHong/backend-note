---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "jpa", "hibernate", "concurrency", "transaction", "lock", "deadlock"]
aliases: ["JPA Lock", "Optimistic Locking", "Pessimistic Locking", "JPA Optimistic Locking", "JPA Pessimistic Locking"]
updated: 2026-12-20
---

# JPA 낙관적 락과 비관적 락

## 핵심 정의
같은 재고를 두 트랜잭션이 수정할 때 낙관적 락(Optimistic Locking)은 쓰기 때 읽었던 버전을 검사한다. 비관적 락(Pessimistic Locking)은 보호할 행의 DB 잠금을 먼저 얻고 경쟁 갱신을 기다리게 한다. JPA의 `@Version`은 버전 검사를 표현하고 `LockModeType`은 잠금 모드를 지정한다. 실제 SQL과 잠금 범위는 구현체와 DB가 결정한다.

낙관적 락을 사용한 UPDATE도 실행 중 DB 쓰기 잠금을 얻을 수 있다. [[#같은 재고 행에서 커밋과 롤백|먼저 갱신한 트랜잭션이 커밋할 때와 롤백할 때]] 대기하던 쪽의 결과를 비교한다. 잠금과 격리의 기본 동작은 [[락의 종류]], [[트랜잭션 격리 수준]]에서 다룬다.

## 동작 원리 / 구조

### 버전 기반 충돌 검출

재고 1번을 수량 10, 버전 0으로 저장해 두고 두 트랜잭션에서 수량을 바꾼다. `Stock`의 세 애너테이션은 모두 `jakarta.persistence`에서 가져온다.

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

PostgreSQL의 `READ COMMITTED`에서 다른 트랜잭션이 먼저 버전 변경을 커밋하면 이전 버전을 조건으로 실행한 갱신은 0행을 바꾼다. JPA의 버전 검사 실패는 API 호출·flush·commit 때 드러날 수 있다. 표준 `OptimisticLockException`은 트랜잭션을 rollback-only로 만든다. Spring 경계에서는 예외 변환으로 다른 상위 예외 타입이 보일 수도 있다.

#### 같은 재고 행에서 커밋과 롤백

PostgreSQL 19.0의 `READ COMMITTED`에서 T1과 T2가 재고 1번의 수량 10과 버전 0을 읽었다. 둘 다 `WHERE id = 1 AND version = 0`을 조건으로 위 UPDATE를 실행했다.

1. T1은 1개를 빼서 수량 9와 버전 1을 쓰고 트랜잭션을 열어 뒀다.
2. T2는 **처음 읽은 수량 10**에서 2개를 뺀 수량 8과 버전 1을 쓰려다 행 잠금을 기다렸다.
3. T1의 종료 방식만 바꾸고 T2까지 커밋한 뒤 결과를 비교했다.

| T1의 종료 | T2 변경 행 수 | 최종 수량 · 버전 |
|---|---:|---|
| `COMMIT` | 0 | 9 · 1 |
| `ROLLBACK` | 1 | 8 · 1 |

T1이 커밋하면 DB는 버전 1인 행에 T2의 조건을 다시 적용한다. 0행을 갱신한 이 결과를 JPA는 낙관적 락 충돌로 처리한다. T1이 롤백하면 버전 0인 행이 남아 T2가 갱신에 성공한다.

#### 버전 열이 있는데도 첫 차감이 사라진다면

앞의 `Stock`에서 `@Version`의 import만 바꿨다. Hibernate ORM 7.4.18.Final과 PostgreSQL 19.0에서 격리 수준은 앞과 같은 `READ COMMITTED`다. 서로 다른 두 영속성 컨텍스트가 수량 10, 버전 0을 읽었다. 이번에는 T1이 수량 9를 **커밋한 뒤** T2가 수량 8로 `flush()`했다.

| 가져온 애너테이션 | T2 결과 | 최종 수량 · 버전 |
|---|---|---|
| Jakarta Persistence | 충돌 | 9 · 1 |
| Spring Data Commons | 갱신·커밋 | 8 · 0 |

- `jakarta.persistence.Version`을 쓰면 Hibernate가 `WHERE`에 ID와 버전을 넣는다. T2에서 `OptimisticLockException`이 발생해 롤백했다.
- `org.springframework.data.annotation.Version`을 쓰면 이 매핑에서 Hibernate는 `version`을 일반 필드로 다뤘다. `SET`에는 버전이 있었지만 **조건은 ID뿐**이라 T2가 T1의 변경을 덮어썼다.

#### 두 번째 갱신이 실패하면 버전 검사가 동작한 걸까?

두 트랜잭션의 격리 수준만 `REPEATABLE READ`로 바꿨다. 매번 수량 10과 버전 0에서 시작했다. **두 선언 모두** T2의 `flush()`에서 실패했다. T2가 처음 읽은 뒤 T1이 같은 행을 바꾸고 커밋했다. PostgreSQL은 T2가 이전 스냅샷을 기준으로 그 행을 갱신하려 하자 트랜잭션을 실패시켰다.

| 가져온 애너테이션 | T2의 WHERE | 최종 수량 · 버전 |
|---|---|---|
| Jakarta Persistence | ID와 버전 | 9 · 1 |
| Spring Data Commons | ID만 | 9 · 0 |

두 경우 모두 DB는 직렬화 실패(`40001`)를 보고했다. 위 예제의 `EntityManager`에서는 `PessimisticLockException`을 받았다. 명시적으로 비관적 락을 요청한 적은 없다. 버전 검사가 동작했는지는 **UPDATE의 조건에 버전이 있는지**, **성공한 T1이 버전을 올렸는지**로 구분한다.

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

- **재시도와 대기 비교** — 낙관적 검사에서는 [[#같은 재고 행에서 커밋과 롤백|버전 조건에 맞지 않아 0행이 된 경우]]와 그 뒤의 재시도 횟수를 센다. 충돌이 드물고 새 값으로 다시 판단해도 되는 작업에 맞는다. 비관적 잠금에서는 행을 기다리는 동안 점유한 연결 수와 [[#재고 두 행에서 교착 상태가 되는 순서|잠금을 잡는 순서]]를 본다. 잠금을 쥔 채 실행할 작업은 짧게 유지한다.
- 낙관적 충돌 후에는 실패한 트랜잭션과 엔티티를 계속 사용하지 않는다. 새 트랜잭션에서 다시 읽고 업무 조건을 재평가한다. 외부 결제·메시지 전송은 재시도 중 중복될 수 있으므로 멱등성·아웃박스를 함께 설계한다.
- 조건부 SQL을 JPA의 버전 검사와 함께 쓴다면 버전 증가와 이미 관리 중인 객체의 재조회 계획도 맞춘다.
- JPQL/Criteria 벌크 갱신은 `@Version` 검사·증가를 자동 수행하지 않는다. 벌크 UPDATE가 버전을 유지하면 기존 관리 객체의 다음 UPDATE가 벌크 변경을 덮어쓸 수 있다. Hibernate 7.1.36.Final·7.4.5.Final의 `@DynamicUpdate`는 수정하지 않은 열을 UPDATE에서 뺐다. 벌크 쿼리가 버전도 올리면 오래된 관리 객체를 flush할 때 낙관적 락 충돌이 발생했다.
- 같은 트랜잭션에서 벌크와 일반 변경을 섞을 때는 버전 조건과 flush·clear·재조회 순서를 정한다. [[JPA 영속성 컨텍스트#벌크 UPDATE가 0행이어도 남는 변경이 달라질 때|같은 0행 결과와 다른 재고 수량]]에서 벌크 건수와 먼저 실행한 UPDATE를 구분한다.
- `jakarta.persistence.lock.timeout`은 밀리초 단위 힌트다. 모든 DB·드라이버가 동일하게 지원하지 않으므로 실제 잠금 대기와 예외를 검증한다. DB 잠금 대기, 쿼리 타임아웃, HTTP 요청 기한은 서로 다르다.

## 심화 Q&A

### Q. `@Version`만 붙이면 여러 행에 걸친 불변식도 보장되는가?
서로 다른 행을 바꾸면 두 트랜잭션이 각 행의 버전 검사를 통과하고도 합계 조건을 깨뜨릴 수 있다. 이를 쓰기 편향(write skew)이라고 한다.

두 창고에 재고가 한 개씩 있고 **합계 한 개는 남겨야 한다**고 하자. Hibernate 7.4.18.Final과 H2 2.5.252의 `READ COMMITTED`에서 두 행의 버전은 모두 0으로 시작했다.

1. T1과 T2가 모두 합계 2를 읽고 한 개씩 출고해도 된다고 판단한다.
2. T1은 1번 창고에서, T2는 2번 창고에서 한 개씩 뺀다. 각자 바꾼 행의 버전은 아직 0이다.
3. 두 트랜잭션이 차례로 커밋한다. 두 행의 버전은 각각 1이 되고 **남은 재고는 0개**다.

두 트랜잭션이 공통 합계 행도 같은 버전 조건으로 갱신하면 그 행에서 충돌한다. DB 제약으로 조건을 표현할 수 있는지도 살핀다. 같은 두 창고를 [[트랜잭션 전파와 격리#UPDATE가 한 행을 바꿨는데 커밋에서 실패했다면|SERIALIZABLE에서 출고한 경우]]에는 두 UPDATE가 모두 한 행씩 바꾼 뒤 한쪽의 커밋이 실패했다.

### Q. 주문을 잠그면 연결된 고객도 함께 잠길까?
주문이 고객 외래 키를 갖는 매핑에서 기본 범위(`NORMAL`)로 주문을 잠그면 주문 상태를 저장한 행이 보호된다. 고객 행에 대한 잠금까지 보장되지는 않는다.

`EXTENDED`는 주문이 소유하는 관계의 조인 테이블 행과 요소 컬렉션 행까지 범위를 넓힌다. 참조한 엔티티의 상태나 새 행의 삽입까지 보호해야 한다면 그 데이터에 필요한 잠금·제약을 DB에서 확인한다.

### Q. 관리 중인 재고를 잠그면 수량도 최신 값으로 바뀔까?
`find(..., PESSIMISTIC_WRITE)`는 기존 관리 객체를 반환하면서 잠금을 얻는다. 객체의 필드까지 최신 DB 값으로 채워야 하면 `refresh(entity, lockMode)`를 사용한다.

재고 1번의 수량 10과 버전 0을 읽어 관리 상태로 뒀다. 다른 트랜잭션이 벌크 UPDATE로 수량만 8로 바꾸고 커밋했다. Hibernate 7.4.5.Final·7.4.15.Final과 H2 2.5.252의 `READ COMMITTED`에서 원래 트랜잭션의 잠금 호출만 바꿨다. 두 호출 모두 `PESSIMISTIC_WRITE`를 요청해 `SELECT … FOR UPDATE`를 실행했다.

| 호출 | 잠금 SELECT의 반환 열 | 같은 객체의 수량 |
|---|---|---:|
| `find(...)` | ID | 10 |
| `refresh(...)` | ID, 수량, 버전 | 8 |

별도 조회에서 DB의 수량은 두 경우 모두 8이었다. `refresh()`는 객체에 남아 있던 미반영 변경도 DB 값으로 덮어쓴다.

**다른 트랜잭션이 버전까지 올렸다면?** Hibernate 7.4.18.Final과 같은 H2 환경에서 앞의 두 경우를 재현한 뒤, 벌크 UPDATE가 수량 8에 버전 1도 함께 쓰도록 바꿨다.

- `find()`는 잠금 SELECT에서 `id = 1 AND version = 0`을 검사했다. 일치하는 행이 없어 `OptimisticLockException`이 발생했고 트랜잭션은 롤백만 가능한 상태가 됐다.
- `refresh()`는 ID로 행을 잠그고 기존 객체에 수량 8과 버전 1을 채웠다.

따라서 비관적 잠금을 요청해도 이미 관리 중인 버전이 있는 엔티티를 `find()`하면 버전 검사가 함께 일어난다.

### Q. 사용자가 수량을 편집하는 동안에도 DB 잠금을 유지할까?
편집 중에는 연결을 반환하고, 저장할 때 사용자가 읽은 버전과 DB 버전을 대조한다. 예를 들어 사용자가 수량 10·버전 0을 보고 9로 고치는 동안 다른 요청이 8·버전 1을 커밋했다. Hibernate 7.4.18.Final과 H2 2.5.252에서 두 처리 모두 저장 직전에 재고를 다시 읽었다.

| 저장 요청 처리 | 커밋 후 수량 | 버전 |
|---|---:|---:|
| 새로 읽은 객체의 수량을 9로 변경 | 9 | 2 |
| 요청의 버전 0과 조회 결과 1이 달라 변경 중단 | 8 | 1 |

첫 행도 `@Version` 검사를 통과했다. UPDATE의 조건에 쓰인 값은 **서버가 방금 읽은 버전 1**이다. 두 번째 방식은 화면을 연 이후의 충돌을 먼저 찾고, 그 검사와 UPDATE 사이에 생기는 충돌은 JPA의 버전 검사로 잡는다. 응답과 후속 요청에 버전 또는 ETag를 전달하고 충돌 시 다시 읽거나 병합할 수 있게 한다.

### Q. 잠금 예외를 잡고 같은 트랜잭션에서 재시도할 수 있을까?
낙관적 충돌이나 트랜잭션 전체가 실패한 경우에는 새 경계가 필요하다. JPA는 문장 수준 잠금 타임아웃의 `LockTimeoutException`과 트랜잭션 수준 실패의 `PessimisticLockException`을 구분하지만 DB가 실제로 남긴 상태도 확인해야 한다. 예외를 삼켰다는 이유로 트랜잭션이 복구되지는 않는다.

## 관련 개념

- [JPA 영속성 컨텍스트](JPA%20영속성%20컨텍스트.md)
- [트랜잭션 전파와 격리](트랜잭션%20전파와%20격리.md)
- [락의 종류](../../데이터베이스/트랜잭션과%20동시성%20제어/락의%20종류.md)
- [트랜잭션 격리 수준](../../데이터베이스/트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md)
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md) — 낙관적 락 충돌을 재시도할 때 이미 실행한 결제·주문이 두 번 처리되지 않게 한다.

## 참고 자료

잠금 계약은 Jakarta Persistence 3.2와 Spring Data JPA 4.1의 `@Lock`을 기준으로 한다. PostgreSQL 19.0에서 버전 조건과 격리 수준에 따른 갱신 결과를, 18.6에서 차감 중 행 잠금 대기를 다룬다.

Hibernate ORM의 버전 증가와 벌크 갱신은 7.1.36.Final·7.4.5.Final, 잠금 조회와 새로고침은 7.4.5.Final·7.4.15.Final·7.4.18.Final과 H2 2.5.252를 사용했다. 두 창고의 합계와 편집 화면 예제, 버전 필드 매핑 비교는 7.4.18.Final 기준이다.

### 버전 검사와 잠금 조회

- [Jakarta Persistence 3.2 §3.5·§4.11](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html) — 버전 검사·`NORMAL`과 `EXTENDED`의 잠금 범위·예외·timeout 힌트·벌크 갱신.
- [JPA 3.2 잠금 조회](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html#find(java.lang.Class,java.lang.Object,jakarta.persistence.LockModeType)) · [잠금과 새로고침](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html#refresh(java.lang.Object,jakarta.persistence.LockModeType)) — 관리 인스턴스의 잠금과 상태 다시 읽기.
- [Spring Data JPA Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html) — 조회 메서드와 CRUD 재정의의 잠금 모드.
- [Spring Data JPA Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) — 선언한 쿼리 메서드와 서비스 트랜잭션 경계.

### Hibernate의 갱신과 버전 증가

- [Spring Data Commons 4.2.1 Version](https://github.com/spring-projects/spring-data-commons/blob/4.2.1/src/main/java/org/springframework/data/annotation/Version.java#L25-L36) · [Hibernate 7.4.18의 Version 타입](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/boot/model/internal/PropertyBinder.java#L27-L30)과 [버전 속성 판정](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/boot/model/internal/PropertyBinder.java#L971-L973) — 필드에 선언한 두 애너테이션 중 Hibernate가 인식하는 타입.
- Hibernate ORM 7.4.18 [SQLSTATE 40001 처리](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/exception/internal/SQLStateConversionDelegate.java#L49-L53) · [JPA 잠금 예외 변환](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/internal/ExceptionConverterImpl.java#L243-L261) — 직렬화 실패가 잠금 예외로 전달되는 경로.
- [Hibernate ORM 7.1 Locking](https://docs.hibernate.org/orm/7.1/userguide/html_single/Hibernate_User_Guide.html#locking) — 낙관적·비관적 잠금과 provider 구현.
- [Hibernate 7.4.5 낙관적 버전 증가 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/dialect/lock/OptimisticForceIncrementLockingStrategy.java), [비관적 버전 증가 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/dialect/lock/PessimisticForceIncrementLockingStrategy.java) — 버전 증가를 실행하는 시점.
- [DynamicUpdate 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/annotations/DynamicUpdate.java) — 수정한 열을 반영하는 UPDATE 생성.

### PostgreSQL의 행 잠금 대기

- PostgreSQL 19 [Read Committed](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-READ-COMMITTED) · [Repeatable Read](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-REPEATABLE-READ) — 같은 행을 먼저 바꾼 쪽의 커밋·롤백 뒤 조건 재평가와 직렬화 실패.
- [PostgreSQL 18 — Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED) — 현재 수량을 기준으로 조건부 차감할 때의 갱신 규칙.
- [PostgreSQL 18 — Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-DEADLOCKS) — 행 갱신 순서와 교착 상태 감지.
