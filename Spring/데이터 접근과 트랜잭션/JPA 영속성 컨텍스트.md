---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "jpa", "hibernate", "영속성컨텍스트", "orm", "transaction"]
aliases: ["Persistence Context", "영속성 컨텍스트"]
updated: 2026-12-20
---

# JPA 영속성 컨텍스트

## 핵심 정의
Java 객체를 관계형 DB에 매핑하는 JPA(Jakarta Persistence)에서 재고 한 건처럼 식별자로 구분하는 객체를 엔티티(entity)라고 한다. 영속성 컨텍스트(persistence context)는 지금 관리하는 엔티티를 추적한다. 같은 컨텍스트에서 `find()`로 같은 타입과 ID의 재고를 다시 찾으면 관리 중인 Java 객체를 돌려준다. 다른 트랜잭션이 수량을 10에서 8로 바꿔 커밋해도 [[#1차 캐시 제거와 DB 재조회|기존 객체에서 계속 10을 읽을 수 있다]].

코드는 `EntityManager`를 통해 컨텍스트에 접근한다. Spring의 주입 프록시는 현재 문맥의 실제 `EntityManager`로 연결하고, `JpaTransactionManager`는 실제 객체를 트랜잭션에 묶는다. OSIV(Open Session In View)나 확장 컨텍스트(extended persistence context)를 쓰면 컨텍스트가 트랜잭션과 다른 기간 동안 열릴 수 있다.

## 동작 원리 / 구조

### 같은 재고 ID를 읽고 다시 관리할 때

한 쓰기 트랜잭션에서 같은 `EntityManager`로 수량 10인 재고 1번을 읽었다. 연관관계 없이 ID를 직접 지정한 `Stock` 매핑이다. 표의 조회는 `em.find(Stock.class, 1L)`이고, 객체 참조는 `==`로 비교했다.

| 1번 재고에 한 작업 | 결과 |
|---|---|
| 조회 결과를 `first`에 보관하고 다시 조회 | 같은 객체 |
| 관리 중인 `first`를 persist한 뒤 merge | 여전히 관리됨. merge 반환은 `first` |
| detach한 뒤 `first` 수량을 8로 변경 | 관리 대상에서 분리된 `first`만 변경 |
| 다시 조회해 `current`에 보관 | 수량 10인 새 관리 객체 |
| `first`를 다시 merge | `current`에 수량 8이 복사됨 |

마지막 호출에서 `em.merge(first)`의 반환은 `current`와 같은 객체다. `em.contains(first)`는 여전히 `false`다. `persist()`는 반환값이 없다.

새 재고를 생성하는 경우에는 `created = new Stock(2L, 5)`를 `em.persist(created)`에 전달한 뒤 `em.find(Stock.class, 2L) == created`가 성립한다. 이 비교는 컨텍스트에서 어떤 객체를 관리하는지 보여 준다. 수량 8을 [[#Flush 시점|DB에 반영]]한 뒤 트랜잭션을 되돌리면 [[#롤백 이후의 객체는 이전 상태로 돌아가지 않는다|객체와 DB에는 각각 어떤 값이 남을까?]]

### 엔티티의 4가지 상태
- 비영속(New/Transient) — `new`로 생성만 하고 영속성 컨텍스트에 올리지 않은 상태
- 영속(Managed) — `persist()`에 넘긴 새 객체, `find()`로 찾은 객체, `merge()`가 반환한 관리 객체 등
- 준영속(Detached) — 영속 상태였다가 `detach()`, `clear()`, `close()` 등으로 컨텍스트에서 분리된 상태
- 삭제(Removed) — `remove()` 호출로 삭제 예정 상태

```mermaid
stateDiagram-v2
    accTitle: JPA 엔티티의 네 가지 상태와 상태를 바꾸는 호출
    accDescr: new 객체는 비영속이고 persist로 영속 상태가 된다. find가 반환한 객체는 관리된다. detach는 관리 객체를 준영속으로 분리하고 remove로 삭제를 예약해도 flush 전에 같은 객체를 persist하면 다시 관리한다.
    [*] --> 비영속: new
    [*] --> 영속: find()
    비영속 --> 영속: persist()
    영속 --> 준영속: detach()
    영속 --> 삭제: remove()
    삭제 --> 영속: persist()
```

삭제를 예약한 객체도 **flush 전에 같은 객체를 다시 영속화**하면 삭제를 취소할 수 있다. Hibernate 7.4.18.Final과 H2 2.5.252에서 재고 1번과 2번을 각각 `find()`한 뒤 `remove(stock)`을 호출했다.

두 객체 모두 삭제를 예약하자 `em.contains(stock)`은 `false`가 됐다. flush 전에 재고 1번에만 다시 `persist(stock)`을 호출했다.

| 삭제 예약 뒤의 작업 | `contains` | 커밋 결과 |
|---|---|---|
| 1번 재고를 다시 영속화 | `true` | 행 유지 |
| 2번 재고는 그대로 둠 | `false` | 행 삭제 |

DELETE는 2번에만 실행됐다.

### 주요 기능
1. **1차 캐시와 동일성(Identity Map)** — 이미 관리 중인 엔티티를 `find()`로 다시 조회하면 같은 인스턴스가 반환된다. [[#JPQL과 SQL에서 수량을 읽는 이름|엔티티 이름으로 조회하는 JPQL]]이나 네이티브 SQL, 새로고침, 잠금 조회는 DB에 SQL을 보낼 수 있다. 객체 참조가 같은지와 SQL을 보냈는지는 따로 확인한다. Spring Data의 [[QueryDSL과 동적 쿼리#리포지토리 메서드에서 ById가 가리키는 필드|기본 키와 회원 번호 조회]]도 이름과 실제 조건을 비교한다.
2. **쓰기 지연(Write-Behind)** — 변경을 모아 flush 시 동기화할 수 있다. 진행 중인 트랜잭션에서 Hibernate는 `IDENTITY` 식별자를 얻기 위해 `persist()` 시 INSERT를 실행할 수 있다. `SEQUENCE`는 식별자를 먼저 확보하고 INSERT를 flush까지 미룰 수 있다.
3. **변경 감지(Dirty Checking)** — Hibernate는 스냅샷 비교 또는 바이트코드 강화에 의한 변경 추적 등으로 관리 엔티티의 변경을 감지해 flush에서 UPDATE를 실행할 수 있다. 실제 방식과 UPDATE 컬럼 구성은 매핑·설정에 따라 다르다.
4. **지연 로딩(Lazy Loading)** — 미초기화 연관이 필요해지면 구현체가 사용할 수 있는 컨텍스트에서 읽어 온다.

#### JPQL과 SQL에서 수량을 읽는 이름

재고 엔티티 `Stock`에 `@Table(name = "stock_item")`, 필드 `quantity`에 `@Column(name = "qty")`를 붙였다. 재고 1번의 수량을 읽을 때 어떤 이름을 써야 할까?

```text
Stock      → stock_item
quantity   → qty
```

- JPQL(Jakarta Persistence Query Language)은 엔티티와 속성 이름을 쓴다. `em.createQuery()`에 `select s.quantity from Stock s where s.id = 1`을 넘긴다.
- 네이티브 쿼리(native query)에는 DB가 실행할 SQL을 쓴다. `em.createNativeQuery()`에 `select qty from stock_item where id = 1`을 넘긴다.

Hibernate 7.4.18.Final에서 JPQL의 `Stock`만 `stock_item`으로 바꾸면 엔티티를, `s.quantity`만 `s.qty`로 바꾸면 속성을 찾지 못했다. 두 경우 모두 DB에 SELECT를 보내기 전에 실패했다.

### `saveAll()`의 반환 객체와 JDBC 배치

`saveAll()`은 입력을 순회하며 엔티티마다 `save()`를 호출해 반환값을 모은다. Spring Data JPA의 기본 신규 판정에서는 참조형 `@Version`이 있으면 그 값이 `null`일 때 신규다.

수량 8인 준영속 재고 1번과 버전이 `null`인 신규 재고 2번(수량 5)을 같은 쓰기 트랜잭션에서 넘겼다. 1번은 관리 복사본이 반환됐고 2번은 입력 객체가 그대로 반환됐다. 이후 1번의 준영속 원본을 9로, 반환된 객체를 7로 바꿨을 때 새 트랜잭션에서 두 재고의 수량은 7과 5였다.

**신규 재고 2번의 버전 타입만 바꾸면 어떻게 될까?** ID를 직접 2로 지정하고 빈 테이블에 `save()`한 뒤 flush했다. Spring Data JPA 4.2.1·Hibernate 7.4.18.Final·H2 2.5.252에서 두 경우 모두 저장된 버전은 0이었다.

| `@Version` 초기값 | 입력과 반환 | 실행 SQL |
|---|---|---|
| `Long`의 `null` | 같은 객체 | INSERT |
| `long`의 `0` | 다른 객체 | SELECT → INSERT |

기본형의 0은 이미 저장된 행의 첫 버전일 수도 있다. 이때 Spring Data JPA는 ID로 신규 여부를 판단한다. 위 재고는 이미 ID가 있어 `merge()`를 호출했고, Hibernate가 행이 없음을 확인한 뒤 새 관리 객체를 저장했다.

별도로 신규 행 5개를 넣고 Hibernate의 `hibernate.jdbc.batch_size=3`을 적용했다. 아래 횟수는 Hibernate가 관측한 JDBC 실행 기준이다.

| 식별자 전략 | 저장 호출 중 | 명시적 flush 때 |
|---|---|---|
| `SEQUENCE` | 식별자 조회 2회 | INSERT 5개를 배치 2회에 실행 |
| `IDENTITY` | INSERT 5회 | 추가 실행 없음 |

두 경우 모두 커밋 뒤 5행이 남았다. Spring Boot 4.1.1(Hibernate 7.4.5.Final·H2 2.4.240)과 4.2.0(Hibernate 7.4.15.Final·H2 2.5.252)에서 확인한 결과다. SEQUENCE의 할당 크기는 5였으며 ID 조회 횟수는 할당 방식에 따라 달라진다. JDBC 배치 호출 횟수와 DB 네트워크 왕복 횟수도 따로 측정한다.

### Flush 시점
- 일반적인 쓰기 트랜잭션의 커밋 과정
- AUTO 모드에서 쿼리 결과에 영향을 줄 변경을 동기화해야 할 때. Hibernate는 대기 중 변경과 쿼리 대상이 겹치는지 등을 고려하므로 모든 JPQL 앞에서 무조건 flush하지는 않는다.
- `em.flush()` 명시적 호출

flush는 관리 엔티티의 변경을 DB에 동기화한다. 객체는 계속 관리된다. 모든 엔티티를 분리하는 작업은 `clear()`다.

[[#같은 재고 ID를 읽고 다시 관리할 때|재고 1번 예제]]에서 수량 8을 복사받은 객체는 `current`다. 이번에는 같은 변경을 관리 객체에 직접 적용한다. `em.flush()` 직후 다른 트랜잭션에서도 8이 보일까?

```java
@Transactional
public void changeQuantity() {
    Stock current = em.find(Stock.class, 1L); // 수량 10
    current.setQuantity(8); // 여기서는 객체만 변경
    em.flush();             // UPDATE 실행, 아직 커밋 전
}
```

Hibernate 7.1.36.Final·7.4.5.Final·7.4.18.Final과 H2 2.5.252의 `READ COMMITTED`에서 UPDATE 직후, 메서드가 돌아가기 전에 JDBC로 읽었다.

- **같은 트랜잭션**은 방금 쓴 수량 8을 읽었다.
- **별도 트랜잭션**은 아직 커밋된 수량 10을 읽었다.

#### 같은 쿼리의 결과 한 행에 8과 10이 함께 나온다면

이번에는 재고 객체의 수량을 10에서 8로 바꾸고 명시적인 flush를 생략한다. [[#JPQL과 SQL에서 수량을 읽는 이름|같은 재고의 수량을 읽는 두 쿼리]]와 JDBC를 비교한다. Hibernate 7.4.18.Final·pgJDBC 42.7.15·PostgreSQL 19.0에서 각 칸마다 새 쓰기 트랜잭션을 시작하고 조회 뒤 롤백했다.

| 변경 직후의 조회 | `AUTO` | `COMMIT` |
|---|---:|---:|
| 같은 연결에서 JDBC로 직접 조회 | 10 | 10 |
| JPQL로 수량만 조회 | 8 | 10 |
| JPA 네이티브 쿼리로 수량 조회 | 8 | 10 |
| `em.flush()` 후 JDBC 조회 | 8 | 8 |

첫 행에서는 JDBC가 곧바로 SELECT를 보냈다. JPA를 거친 두 행에서는 기본 모드인 `AUTO`일 때만 Hibernate가 먼저 UPDATE를 보냈다. 네이티브 쿼리에 동기화할 테이블은 따로 지정하지 않았다.

쿼리에만 다른 모드를 지정하면 그 설정이 우선한다. 셋째 행에서 `EntityManager`는 `COMMIT`으로 두고 네이티브 쿼리에만 `AUTO`를 지정하자 8이었다. 반대로 설정하자 10이었다.

같은 변경 직후 `COMMIT` 모드에서 **객체와 수량을 한 행에** 함께 요청했다. `stock`은 수량을 8로 바꾼 관리 객체다.

```java
Object[] row = em.createQuery(
    "select s, s.quantity from Stock s where s.id = 1",
    Object[].class
).getSingleResult();
```

`row[0] == stock`은 `true`다. 이 객체의 수량은 **8**이고, DB에서 읽은 숫자 `row[1]`은 **10**이었다. `AUTO`로 바꾸자 둘 다 8이었다.

Jakarta Persistence 3.2는 `COMMIT` 모드에서 아직 동기화하지 않은 변경이 쿼리 결과에 어떻게 나타날지 정하지 않는다. DB에 내 변경이 반영된 상태로 조회해야 한다면 그 전에 명시적으로 flush한다.

### 1차 캐시 제거와 DB 재조회

`clear()`는 현재 영속성 컨텍스트에서 엔티티를 모두 분리한다. 그 뒤 `find()`를 호출해도 공유하는 2차 캐시(second-level cache)에 값이 있으면 DB 조회를 건너뛸 수 있다. Jakarta Persistence 3.2의 `CacheRetrieveMode.BYPASS`와 `jakarta.persistence.cache.retrieveMode` 힌트는 이 **2차 캐시**의 읽기를 제어한다.

재고 1번의 수량 10을 읽은 뒤 다른 트랜잭션이 수량 8을 커밋했다. Hibernate 7.4.18.Final과 H2 2.5.252의 `READ COMMITTED`에서 `em.find(Stock.class, 1L, CacheRetrieveMode.BYPASS)`를 두 번 호출했다.

| 호출 전 상태 | 추가 SELECT | 결과 |
|---|---:|---|
| 처음 읽은 객체를 관리 중 | 0회 | 같은 객체, 수량 10 |
| `em.clear()` 직후 | 1회 | 새 객체, 수량 8 |

`clear()`는 트랜잭션을 종료하지 않는다. [[#Q. 같은 재고를 JPQL로 다시 읽으면 수량은 10일까, 8일까?|DB가 이전 수량을 보여 주는 격리 수준]]에서는 새 객체도 수량 10을 담을 수 있다. [[Spring 테스트 트랜잭션과 커밋 검증#flush, clear, commit은 검증 대상이 다르다|커밋한 주문을 새 트랜잭션에서 읽는 테스트]]에서 SQL 실행, 실제 커밋, 재조회를 각각 확인하는 위치를 볼 수 있다.

### 롤백 이후의 객체는 이전 상태로 돌아가지 않는다

Jakarta Persistence 3.2에서 트랜잭션 범위 컨텍스트와 그 트랜잭션에 참여한 확장 컨텍스트의 관리·삭제 엔티티는 롤백 후 분리된다. 참여하지 않은 확장 컨텍스트는 그 롤백의 영향을 받지 않는다. [[#Flush 시점|재고 1번의 UPDATE]]를 롤백하면 새 트랜잭션의 조회는 수량 10을 반환한다. 애플리케이션이 보관한 `current`는 준영속 상태가 되고 필드 값 8은 그대로 남는다.

버전 값과 생성된 식별자도 DB 상태와 어긋날 수 있다. 예를 들어 INSERT를 flush한 뒤 롤백하면 객체에는 ID가 남아 있어도 해당 행은 커밋되지 않았다. 실패한 객체를 그대로 `merge()`하면 새 요청과 같은 방식으로 재사용할 수 있다는 보장도 없다. 재시도는 새 트랜잭션·정상 컨텍스트에서 DB 상태를 다시 읽고 원래의 업무 명령을 재평가한다. 실패한 엔티티 객체 자체를 재시도 입력이나 성공 응답으로 사용하지 않는다.

#### JDBC 저장점까지 되돌린 수량이 다시 저장될 때

**저장점**(savepoint)까지만 되돌리면 트랜잭션은 계속된다. JDBC 연결에서 실행한 SQL은 되돌릴 수 있지만, Hibernate가 관리하는 객체의 필드에는 변경값이 남는다.

Spring Framework 7.1.1·Hibernate 7.4.18.Final·pgJDBC 42.7.15·PostgreSQL 19.0에서 재고 1번을 읽고 같은 연결에 JDBC 저장점을 만들었다. `@Version`은 쓰지 않았다. 수량을 10에서 8로 바꾸고 `flush()`한 뒤 저장점까지 롤백했다.

```text
저장점 생성         객체 10 · DB 10
수량 변경 후 flush  객체  8 · DB  8
저장점으로 복귀     객체  8 · DB 10
```

이때 `em.contains(stock)`은 `true`였고 `find()`도 같은 객체를 반환했다. 같은 초기 상태에서 재고 이름(`label`)을 바꾸는 작업을 비교했다. 마지막 행에만 `@DynamicUpdate`를 붙였다. PostgreSQL 로그에서 **저장점 롤백 뒤**에 보낸 UPDATE의 열을 확인했다.

| 이후 작업 | UPDATE 열 | 커밋 후 수량 |
|---|---|---:|
| 그대로 커밋 | 없음 | 10 |
| 이름만 변경 | `label`, `qty` | 8 |
| `refresh()` 후 이름 변경 | `label`, `qty` | 10 |
| 동적 갱신으로 이름 변경 | `label` | 10 |

둘째 행에서 이름을 고쳤을 때 Hibernate가 객체의 수량 8도 함께 보냈다. 셋째 행에서는 DB에서 다시 읽은 10을 보냈다. 마지막 행의 `@DynamicUpdate`는 변경된 이름 열만 SQL에 넣었다. 이 경우에도 객체의 수량은 8로 남아 있으므로 DB와 객체가 일치하는지 따로 확인한다.

저장점까지 되돌리기 **전에** `flush()`를 생략하면 어떨까? DB에는 아직 되돌릴 UPDATE가 없었다. 이후 다른 필드를 건드리지 않아도 커밋 과정에서 수량 8이 저장됐다. [[트랜잭션 전파와 격리#전파 옵션|Spring의 NESTED 지원 조건]]과 JDBC로 직접 만든 저장점의 범위를 구분한다.

## 실무 관점
- **OSIV(Open Session In View)** — Spring Boot의 Servlet 웹 애플리케이션에서 `spring.jpa.open-in-view`의 기본값은 `true`다. 뷰 렌더링이나 JSON 직렬화 중에도 지연 로딩으로 SQL이 실행될 수 있다. 응답에 필요한 값을 서비스에서 DTO로 만들고 이 설정을 끄면, 미처 읽지 않은 연관을 뒤늦게 요구하는 코드를 찾기 쉽다.
- **지연 로딩의 경계** — 사용 가능한 Session이 없는 미초기화 프록시·컬렉션을 초기화하면 `LazyInitializationException`이 발생한다. 트랜잭션이 끝났어도 OSIV로 Session이 열려 있을 수 있으므로 트랜잭션 종료와 컨텍스트 종료를 동일시하지 않는다.
- **준영속 엔티티 수정 실수**: 분리된 엔티티의 필드 변경은 자동 반영되지 않는다. 다만 `@Transactional`이 없는 코드에서 얻었다는 이유만으로 준영속이라고 판단하지 않는다. 외곽 트랜잭션이나 OSIV 유무, 실제 EntityManager의 관리 여부를 확인한다.

### 벌크 UPDATE 전후에 무엇을 동기화할까?

JPQL·Criteria의 벌크 UPDATE와 DELETE는 DB를 직접 변경한다. 관리 객체에는 그 결과가 자동 반영되지 않는다. 벌크 UPDATE가 `@Version` 값을 검사하거나 올려 주지도 않는다.

Spring Data JPA 4.1.1·4.2.0·4.2.1에서 `@Modifying`의 두 옵션은 기본값이 모두 `false`다. 둘 다 켜면 다음 순서로 동작한다.

1. `flushAutomatically`가 켜져 있어 `flush()`로 관리 객체의 변경을 먼저 반영한다.
2. `executeUpdate()`로 벌크문을 실행한다.
3. `clearAutomatically`가 켜져 있어 `clear()`로 컨텍스트 전체를 비운다. 0행을 바꿔도 정상 반환하면 실행하고 예외가 나면 이 단계에 도달하지 않는다.

`flushAutomatically=false`로 두면 Spring Data가 첫 단계를 생략한다. Hibernate의 `AUTO` 모드는 이때도 실행할 쿼리와 변경 예정 테이블이 겹치면 flush할 수 있다. 이 과정에서 다른 테이블의 대기 중인 변경도 함께 반영될 수 있다.

### 벌크 UPDATE가 0행이어도 남는 변경이 달라질 때

재고 1번의 수량을 `10`에서 `8`로 바꾼 직후, 존재하지 않는 ID `99`를 대상으로 벌크 UPDATE를 실행했다. Spring Data JPA 4.2.0과 Hibernate 7.4.15.Final의 `AUTO` 모드에서 `@Modifying`은 `clearAutomatically = true`, `flushAutomatically = false`로 두었다. 실행마다 H2 2.5.252에 같은 데이터를 넣고 벌크 UPDATE의 대상 테이블만 바꿨다.

| 벌크 UPDATE의 대상 | 벌크문 실행 전 재고 1번 | 커밋 후 재고 1번 |
|---|---|---:|
| 별도 재고 점검 테이블 | UPDATE 없음 | 10 |
| 재고 테이블 | AUTO flush로 UPDATE 실행 | 8 |

벌크 메서드는 두 경우 모두 `0`을 반환했다. 실행 뒤 `EntityManager.contains(stock)`은 둘 다 `false`였고 분리된 객체의 수량은 `8`이었다. 커밋 후 새 연결에서 읽은 수량이 달랐던 이유는 `clear()`에 앞서 재고 1번의 UPDATE가 이미 실행됐는지에 있다. 벌크문의 변경 건수와 관리 엔티티의 쓰기 결과를 각각 확인한다.

같은 예를 Spring Data JPA 4.2.1·Hibernate 7.4.18.Final에서 실행해도 결과는 같았다. 첫 행에서 `flushAutomatically`만 켜자 재고 1번의 수량도 8로 저장됐다. 반면 수량을 음수로 바꿔 DB 제약을 위반한 벌크문은 `clear()`까지 가지 못했다. 예외 직후에도 `contains(stock)`은 `true`였고 해당 트랜잭션을 롤백했다.

### 수량은 같은데 수정 시각과 버전이 다를 때

이번에는 재고 1번에 `@Version`, `@LastModifiedDate`를 두고 Spring Data JPA의 감사를 활성화했다. 시작값은 수량 10, 버전 0, 수정 시각 10시다. 감사에 쓸 시각을 11시로 고정하고 매번 같은 행에서 시작했다. 표는 Spring Data JPA 4.2.1·Hibernate 7.4.18.Final·H2 2.5.252의 커밋 후 결과다.

| 실행한 작업 | 수량 | 버전 | 수정 시각 |
|---|---:|---:|---|
| 관리 객체의 수량 변경 | 8 | 1 | 11시 |
| 벌크문에서 수량만 변경 | 8 | 0 | 10시 |
| 수정 없이 `save()` 호출 | 10 | 0 | 10시 |

첫 행에서는 변경을 감지해 UPDATE를 실행했다. `AuditingEntityListener`는 생성·수정 시 `@PrePersist`와 `@PreUpdate`를 통해 `@CreatedDate`와 `@LastModifiedDate`를 처리한다.

둘째 행은 두 자동 옵션을 모두 켜도 벌크문 자체가 엔티티 콜백을 실행하지 않았다. 수정 시각을 남기려면 벌크문에서 함께 바꾼다. 버전 검사가 필요하면 기대 버전을 조건에 넣고 버전 증가와 영향받은 행 수도 확인한다.

## 심화 Q&A

### Q. `save()`를 호출하지 않았는데 데이터가 UPDATE되는 이유는?
트랜잭션에서 관리하는 엔티티가 변경 감지(dirty checking) 대상이면 JPA가 다음 플러시(flush) 때 수정 내용을 UPDATE에 반영한다. `flush()`를 직접 호출하지 않아도 쿼리 실행 전이나 커밋 중에 플러시가 일어날 수 있다. Spring Data JPA의 `save()`는 새 엔티티 여부에 따라 `persist()` 또는 `merge()`를 호출한다.

### Q. 주입받은 `EntityManager`는 여러 스레드가 같은 객체를 관리할까?
Spring의 주입 프록시는 호출할 때마다 현재 문맥의 `EntityManager`에 위임한다. 실제 `EntityManager`와 영속성 컨텍스트는 여러 스레드가 동시에 공유할 수 없다. 별도 컨텍스트의 트랜잭션이 같은 행을 수정할 때의 갱신 손실은 별개의 DB 동시성 문제다. 발생 여부는 격리 수준·SQL·버전 검사에 따라 달라지며, [[JPA 낙관적 락과 비관적 락]]이나 원자적 조건부 갱신으로 필요한 불변식을 보호한다.

### Q. 수량만 바꿔 `merge()`했는데 창고까지 바뀔 수 있을까?
준영속 재고에 이전 창고의 참조가 남았다면 그 참조까지 관리 객체에 복사될 수 있다. `merge()`는 관리 객체를 반환하고 준영속 원본은 그대로 둔다.

앞의 재고 1번에 창고 연관 `@ManyToOne(fetch = LAZY)`를 추가했다. Hibernate 7.4.18.Final과 H2 2.5.252에서 바이트코드 강화, 연관 병합 전파, `@Version` 없이 실행했다.

1. 수량 10인 재고 1번을 조회하고 컨텍스트를 닫았다. 창고 7번은 프록시만 있고 이름은 읽지 않았다.
2. 다른 트랜잭션에서 이 재고의 창고를 8번으로 바꿔 커밋했다.
3. 새 트랜잭션에서 수량을 8로 저장하는 방식만 바꾸고 커밋 뒤 재조회했다.

| 전달한 값과 처리 | 수량 | 창고 |
|---|---:|---|
| 1단계 객체의 수량을 바꿔 병합 | 8 | 7번 |
| 창고가 `null`인 같은 ID의 객체를 만들어 병합 | 8 | `null` |
| 현재 재고를 다시 찾아 수량만 변경 | 8 | 8번 |

Jakarta Persistence 3.2는 아직 가져오지 않은 지연 필드를 병합에서 제외한다. **창고 프록시를 초기화하지 않았다고 해서 재고가 창고 ID도 모르는 것은 아니다.** 첫 행에서 `Hibernate.isInitialized(stock.warehouse)`는 `false`였지만 재고가 가진 참조에는 7번이 있었다. Hibernate가 병합할 때 이 식별자로 연관을 다시 구성했다.

수량만 수정하는 요청이라면 관리 중인 재고에서 수량만 바꾼다. 같은 예에 `@Version`을 추가하자 2단계에서 버전이 올라가 1단계의 객체를 병합할 때 `OptimisticLockException`이 발생했다. 새로 읽은 DB 값은 수량 10, 창고 8번이었다. [[JPA 낙관적 락과 비관적 락#Q. 사용자가 수량을 편집하는 동안에도 DB 잠금을 유지할까?|화면을 열 때 읽은 버전도 비교해야 하는 경우]]를 함께 본다.

### Q. `flush()`와 `commit()`은 어떻게 다른가?
`flush()`는 영속성 컨텍스트의 대기 변경을 DB에 동기화한다. `commit()`은 그 트랜잭션을 확정한다. 이미 실행한 INSERT도 롤백할 수 있으며, 이 경우 Java 객체에는 생성된 ID가 남을 수 있다.

### Q. `save()`에서 중복 오류가 바로 나는 경우와 늦게 나는 경우는?
즉시 검사하는 `UNIQUE` 제약은 INSERT가 실행되는 순간에 오류를 낸다. 외곽 쓰기 트랜잭션이 있을 때 Hibernate 7.1.36.Final·7.4.5.Final과 H2 2.5.252에서 중복 값을 넣은 결과는 다음과 같다.

| ID 생성 방식 | `save()`를 호출하면 | 중복이 드러난 시점 |
|---|---|---|
| `IDENTITY` | ID를 얻기 위해 INSERT | `save()` 실행 중 |
| `SEQUENCE` | ID를 얻은 뒤 객체 반환 | 이후 flush |

`saveAndFlush()`는 같은 영속성 컨텍스트에 대기 중인 다른 INSERT도 보낸다. 따라서 먼저 저장한 객체의 중복이 여기서 드러날 수도 있다. 외곽 트랜잭션이 없으면 저장소가 시작한 트랜잭션이 호출 경계에서 커밋되므로, `save()` 호출자가 반환값을 받기 전에 flush 오류를 받는다.

### Q. 같은 재고를 JPQL로 다시 읽으면 수량은 10일까, 8일까?
내가 8로 바꾸고 `AUTO` 모드에서 바로 수량을 조회하면 8이다. [[#같은 쿼리의 결과 한 행에 8과 10이 함께 나온다면|동기화 시점과 조회 대상]]이 달라지면 한 행 안에서도 두 값이 나올 수 있다.

이번엔 내가 객체를 바꾸지 않았다. A가 재고 1번의 수량 10을 읽고, 별도 연결의 B가 수량을 8로 바꿔 커밋했다. 그 뒤 **A가 같은 트랜잭션에서** 아래 순서로 다시 읽었다. Hibernate 7.4.18.Final·pgJDBC 42.7.15·PostgreSQL 19.0에서 A의 격리 수준만 바꿨다.

- 두 `find()` 호출에서 2차 캐시 읽기를 건너뛰었다. `refresh()`의 인자는 처음 읽은 재고 객체다.
- SQL 열은 작업마다 추가로 실행한 SELECT 횟수다. RC(`READ COMMITTED`)와 RR(`REPEATABLE READ`) 열은 A가 읽은 수량이다.

| A의 작업 | SQL | RC | RR |
|---|---:|---:|---:|
| 같은 ID로 `find()` | 0회 | 10 | 10 |
| JPQL로 엔티티 `s` 조회 | 1회 | 10 | 10 |
| JPQL로 `s.quantity` 조회 | 1회 | 8 | 10 |
| `refresh()` | 1회 | 8 | 10 |
| `clear()` 후 `find()` | 1회 | 8 | 10 |

- **SQL을 보냈는데도 10이다.** 둘째 행은 기존 관리 객체를 돌려준다. 셋째 행에서 수량만 읽으면 [[트랜잭션 전파와 격리#Q. 같은 행을 두 트랜잭션이 읽으면 어느 격리 수준을 따를까?|DB가 그 시점에 보여 주는 값]]이 나온다.
- **객체를 새로 만들어도 10이다.** `refresh()`는 기존 객체를 덮어쓰고, `clear()` 뒤의 `find()`는 새 객체를 만든다. 둘 다 RR에서는 A가 처음 읽을 때의 스냅샷을 본다. A를 끝내고 새 컨텍스트에서 읽으면 두 경우 모두 8이다.

H2 2.5.252의 RC에서도 두 JPQL 조회와 `refresh()`의 결과는 차례로 10, 8, 8이었다. `refresh()`는 DB에 반영하지 않은 내 변경도 덮어쓸 수 있다.

### Q. 배치 중에 `clear()`를 호출하면 어디까지 저장될까?
`clear()`로 관리 객체를 모두 분리하면 DB에 아직 보내지 않은 변경은 사라질 수 있다. 이미 보낸 SQL의 결과는 [[#Q. `flush()`와 `commit()`은 어떻게 다른가?|트랜잭션이 커밋돼야 확정된다]].

한 트랜잭션에서 엔티티를 계속 읽고 바꾸면 컨텍스트가 객체와 변경 감지에 필요한 상태를 보관한다. 100건씩 처리한 뒤 그 객체들을 더 쓰지 않는다면 `em.flush()` → `em.clear()` 순서로 분리할 수 있다. Spring Batch에서는 사용하는 Reader와 Writer가 어느 컨텍스트를 언제 비우는지 확인한다.

같은 트랜잭션에서 `flush()`와 `clear()`를 반복해도 커밋 경계는 그대로다. [[Spring Scheduling#예약 메서드가 반환할 때 배치 상태|영수증 청크의 두 연결 조회]]는 JDBC Writer가 INSERT를 실행한 뒤 자기 트랜잭션과 다른 연결에서 읽은 행이 어떻게 달랐는지 보여 준다.

## 관련 개념
- [지연 로딩과 즉시 로딩](지연%20로딩과%20즉시%20로딩.md) — 같은 컨텍스트에서 회원을 다시 찾을 때와 그 회원의 팀 이름을 처음 읽을 때 발생하는 SQL을 구분한다.
- [N+1 문제](N+1%20문제.md)
- [Transactional 동작 원리](Transactional%20동작%20원리.md)

## 참고 자료

영속 상태와 병합 계약은 Jakarta Persistence 3.2, 저장 경로와 배치 조건은 Spring Data JPA 4.1.1·4.2.0·4.2.1 기준이다.

H2 2.5.252에서 Hibernate ORM 7.1.36.Final·7.4.5.Final의 flush, 7.4.15.Final의 0행 벌크 갱신, 7.4.18.Final의 창고 병합을 다룬다. 재조회는 H2와 PostgreSQL 19.0에서 비교했다.

JDBC 저장점 롤백과 후속 UPDATE의 비교 환경은 PostgreSQL 19.0이다. 기본 매핑의 전체 열 UPDATE는 Framework 7.0.9·Hibernate 7.4.5.Final·pgJDBC 42.7.13·PostgreSQL 18.6에서도 확인했다.

### 영속 상태와 병합·재조회

- [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html) — 영속 상태와 EntityManager 범위, §3.3.2의 persist와 삭제 예약 취소, §3.3.7.1의 merge, flush와 롤백 후 상태, §3.10의 2차 캐시 읽기 우회, §4.11·§6.3.15의 벌크 연산과 버전 검사.
- [Jakarta Persistence 버전 목록](https://jakarta.ee/specifications/persistence/) — 버전별 명세와 개발 중 명세의 구분.
- Hibernate 7.4.18 [준영속 객체 병합](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/event/internal/DefaultMergeEventListener.java#L501-L520) · [미로딩 필드 처리](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/type/TypeHelper.java#L68-L89) · [연관 참조 복원](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/type/EntityType.java#L292-L337) — 필드별 복사와 연관 엔티티의 식별자를 사용하는 분기.
- [EntityManager 3.2](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html) · [CacheRetrieveMode 3.2](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/CacheRetrieveMode.html) · [PostgreSQL 19 격리 수준](https://www.postgresql.org/docs/19/transaction-iso.html) — 관리 객체 조회와 새로 고침, 2차 캐시 우회, 문장과 트랜잭션별 스냅샷.

### 새 엔티티 판정과 저장 방식

- [Spring Data JPA Entity Persistence](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html) — 기본 신규 판정의 버전·식별자 검사.
- [JpaMetamodelEntityInformation 4.2.1](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/JpaMetamodelEntityInformation.java) — 기본형 버전에서 ID로 신규 여부를 판단하는 분기.
- [SimpleJpaRepository 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java) — `save()`의 persist·merge 선택, `saveAll()`의 입력별 호출, `saveAndFlush()`의 전체 컨텍스트 flush.

### 쓰기 시점과 JDBC 배치

- [Jakarta Persistence 3.2 §4.3](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html#abstract-schema-types-and-query-domains) · [§4.9.1](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html#a5439) · [§3.11.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html#a4374) — JPQL의 엔티티·속성 이름, 여러 선택 항목의 결과와 flush 모드별 보장 범위.
- [Hibernate 7.4.18 네이티브 쿼리](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/query/sql/internal/NativeQueryImpl.java#L718-L752) — 동기화 대상을 생략했을 때 트랜잭션 상태와 쿼리·세션의 flush 모드를 보는 순서.
- [Hibernate ORM User Guide](https://docs.hibernate.org/orm/7.1/userguide/html_single/) — 영속 상태·flushing·식별자 생성과 배치.
- [Flushing — Hibernate ORM 7.4.5](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/documentation/src/main/asciidoc/userguide/chapters/flushing/Flushing.adoc) — IDENTITY와 SEQUENCE의 INSERT 시점.
- [DefaultAutoFlushEventListener 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/event/internal/DefaultAutoFlushEventListener.java) — 대상 테이블로 AUTO flush 필요 여부 판정 및 작업 실행.
- [Batching — Hibernate ORM 7.4.15](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.15/documentation/src/main/asciidoc/userguide/chapters/batch/Batching.adoc) — JDBC 배치 크기와 IDENTITY INSERT의 배치 제한.

### 트랜잭션 범위와 벌크 갱신

- [JpaTransactionManager 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html) — EntityManager 바인딩과 트랜잭션 통합, JDBC 저장점과 JPA 컨텍스트의 범위.
- [PostgreSQL 19 ROLLBACK TO SAVEPOINT](https://www.postgresql.org/docs/19/sql-rollback-to.html) · [Hibernate 7.4.18 DynamicUpdate](https://github.com/hibernate/hibernate-orm/blob/7.4.18/hibernate-core/src/main/java/org/hibernate/annotations/DynamicUpdate.java#L13-L27) — 저장점 뒤의 DB 변경을 취소하는 범위와 동적 UPDATE가 포함하는 열.
- [JpaTransactionManager 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html) — JDBC savepoint와 JPA 컨텍스트의 서로 다른 범위.
- [Boot properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — open-in-view 기본값.
- [JpaQueryExecution 4.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.1.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryExecution.java), [4.2.0 소스](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryExecution.java), [4.2.1 실행 순서](https://github.com/spring-projects/spring-data-jpa/blob/4.2.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryExecution.java#L364-L386) · [옵션 기본값](https://github.com/spring-projects/spring-data-jpa/blob/4.2.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/Modifying.java) — ModifyingExecution의 flush·DML·clear 순서.
- [AuditingEntityListener 4.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.1.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/domain/support/AuditingEntityListener.java) · [4.2.1 소스](https://github.com/spring-projects/spring-data-jpa/blob/4.2.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/domain/support/AuditingEntityListener.java#L84-L115) · [감사 필드](https://docs.spring.io/spring-data/jpa/reference/auditing.html) — 엔티티 생성·수정 콜백에서 시각을 기록하는 조건.
