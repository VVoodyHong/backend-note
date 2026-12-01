---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "jpa", "hibernate", "영속성컨텍스트", "orm"]
aliases: ["Persistence Context", "영속성 컨텍스트"]
updated: 2026-12-01
---

# JPA 영속성 컨텍스트

## 핵심 정의
영속성 컨텍스트(Persistence Context)는 어떤 엔티티가 관리 중인지 추적한다. 같은 컨텍스트에서 같은 타입과 ID의 재고를 다시 조회하면 관리 중인 Java 객체를 돌려준다. 이 동일성은 컨텍스트 내부에서 성립한다.

코드는 `EntityManager`를 통해 컨텍스트에 접근한다. Spring의 주입 프록시는 현재 문맥의 실제 `EntityManager`로 연결하고, `JpaTransactionManager`는 실제 객체를 트랜잭션에 묶는다. OSIV(Open Session In View)나 확장 컨텍스트(extended persistence context)를 쓰면 컨텍스트가 트랜잭션과 다른 기간 동안 열릴 수 있다.

## 동작 원리 / 구조

### 엔티티의 4가지 상태
- 비영속(New/Transient): `new`로 생성만 하고 영속성 컨텍스트에 올리지 않은 상태
- 영속(Managed): `persist()`, `find()` 또는 `merge()`의 반환값 등으로 영속성 컨텍스트가 관리하는 상태
- 준영속(Detached): 영속 상태였다가 `detach()`, `clear()`, `close()` 등으로 컨텍스트에서 분리된 상태
- 삭제(Removed): `remove()` 호출로 삭제 예정 상태

```mermaid
stateDiagram-v2
    accTitle: JPA 객체를 관리하는 네 상태
    accDescr: new 객체는 비영속이고 persist로 영속 상태가 된다. find가 반환한 객체는 관리된다. detach는 관리 객체를 준영속으로 분리하고 remove는 해당 객체를 삭제 예정으로 바꾼다.
    [*] --> 비영속: new
    [*] --> 영속: find()
    비영속 --> 영속: persist()
    영속 --> 준영속: detach()
    영속 --> 삭제: remove()
```

그림은 객체가 관리 대상으로 들어오거나 빠지는 경로를 보여 준다. `merge()`에 준영속 객체를 넘기면 그 상태를 복사한 관리 객체가 반환된다.

### 주요 기능
1. **1차 캐시와 동일성(Identity Map)** — 이미 관리 중인 엔티티를 `find()`로 다시 조회하면 같은 인스턴스가 반환된다. JPQL·네이티브 쿼리·새로고침·잠금 조회는 각각 SQL을 실행할 수 있다. 객체 참조가 같은지와 SQL이 실행됐는지는 따로 확인한다.
2. **쓰기 지연(Write-Behind)** — 변경을 모아 flush 시 동기화할 수 있다. 진행 중인 트랜잭션에서 Hibernate는 `IDENTITY` 식별자를 얻기 위해 `persist()` 시 INSERT를 실행할 수 있다. `SEQUENCE`는 식별자를 먼저 확보하고 INSERT를 flush까지 미룰 수 있다.
3. **변경 감지(Dirty Checking)**: Hibernate는 스냅샷 비교 또는 바이트코드 강화에 의한 변경 추적 등으로 관리 엔티티의 변경을 감지해 flush에서 UPDATE를 실행할 수 있다. 실제 방식과 UPDATE 컬럼 구성은 매핑·설정에 따라 다르다.
4. **지연 로딩(Lazy Loading)** — 미초기화 연관이 필요해지면 구현체가 사용할 수 있는 컨텍스트에서 읽어 온다.

### 같은 재고 ID를 읽고 다시 관리할 때

DB에 `id=1`, `quantity=10`인 `Stock`이 있다. 연관관계 없이 ID를 직접 지정하는 매핑에서, 한 쓰기 트랜잭션과 같은 `EntityManager`를 사용한다. 표에서 ‘1번 조회’는 `em.find(Stock.class, 1L)` 호출을 뜻한다. 객체가 같은지는 Java 참조 비교인 `==`로 확인한다.

| 1번 재고에 한 작업 | 결과 |
|---|---|
| 조회 결과를 `first`에 보관하고 다시 조회 | 같은 객체 |
| 관리 중인 `first`를 persist한 뒤 merge | 여전히 관리됨. merge 반환은 `first` |
| detach한 뒤 `first` 수량을 8로 변경 | 준영속 객체만 변경 |
| 다시 조회해 `current`에 보관 | 수량 10인 새 관리 객체 |
| `first`를 다시 merge | `current`에 수량 8이 복사됨 |

마지막 호출에서 `em.merge(first)`의 반환은 `current`와 같은 객체다. `em.contains(first)`는 여전히 `false`다. `persist()`는 반환값이 없다.

새 재고를 생성하는 경우에는 `created = new Stock(2L, 5)`를 `em.persist(created)`에 전달한 뒤 `em.find(Stock.class, 2L) == created`가 성립한다. 이 비교는 컨텍스트에서 어떤 객체를 관리하는지 보여 준다. DB 반영과 커밋은 아래에서 구분한다.

### `saveAll()`의 반환 객체와 JDBC 배치

`saveAll()`은 입력을 순회하며 엔티티마다 `save()`를 호출해 반환값을 모은다. Spring Data JPA의 기본 신규 판정에서는 참조형 `@Version`이 있으면 그 값이 `null`일 때 신규다. 수량 8인 준영속 재고 1번과 버전이 `null`인 신규 재고 2번(수량 5)을 같은 쓰기 트랜잭션에서 넘겼다. 1번은 관리 복사본이 반환됐고 2번은 입력 객체가 그대로 반환됐다. 이후 1번의 준영속 원본을 9로, 반환된 객체를 7로 바꿨을 때 새 트랜잭션에서 두 재고의 수량은 7과 5였다.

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

Flush는 관리 엔티티의 변경을 DB에 동기화한다. 관리 상태는 유지되며, 엔티티를 한꺼번에 분리하려면 `clear()`를 사용한다. 앞의 재고 예에서 `merged`의 수량이 8일 때 `em.flush()`를 호출하면 UPDATE가 실행된다. Hibernate 7.1.36.Final·7.4.5.Final과 H2 2.5.252의 `READ COMMITTED`에서 이 트랜잭션의 JDBC 조회는 8을, 별도 트랜잭션의 조회는 커밋된 수량 10을 읽었다.

```java
@Transactional
public void updateName(Long id, String newName) {
    Member member = em.find(Member.class, id); // 영속 상태로 관리 시작, 스냅샷 저장
    member.setName(newName);                   // 필드만 변경, SQL 없음
    // 새 쓰기 트랜잭션의 완료 경계에서 flush → 변경 감지 → UPDATE → COMMIT
}
```

### 1차 캐시 제거와 DB 재조회

`clear()`는 현재 영속성 컨텍스트에서 엔티티를 분리한다. 2차 캐시(second-level cache)를 켰고 해당 타입이 공유 캐시 대상이면, 이후 `find()`도 2차 캐시에서 읽을 수 있다. Jakarta Persistence 3.2에서 DB 조회를 확인할 때는 관리 객체를 먼저 분리하고 `CacheRetrieveMode.BYPASS` 또는 `jakarta.persistence.cache.retrieveMode` 힌트로 2차 캐시 읽기도 건너뛴다.

캐시를 건너뛰더라도 현재 트랜잭션의 격리 수준은 유지된다. 다른 트랜잭션의 커밋이 보이는지 검증하려면 [[Spring 테스트 트랜잭션과 커밋 검증]]처럼 커밋과 별도의 조회 경계를 만든다.

### 롤백 이후의 객체는 이전 상태로 돌아가지 않는다

Jakarta Persistence 3.2에서 트랜잭션 범위 컨텍스트와 그 트랜잭션에 참여한 확장 컨텍스트의 관리·삭제 엔티티는 롤백 후 분리된다. 참여하지 않은 확장 컨텍스트는 그 롤백의 영향을 받지 않는다. 위 예에서 UPDATE를 롤백하면 새 트랜잭션의 조회는 수량 10을 반환한다. 애플리케이션이 보관한 `merged` 객체는 준영속 상태가 되고 필드 값 8은 그대로 남는다.

버전 값과 생성된 식별자도 DB 상태와 어긋날 수 있다. 예를 들어 INSERT를 flush한 뒤 롤백하면 객체에는 ID가 남아 있어도 해당 행은 커밋되지 않았다. 실패한 객체를 그대로 `merge()`하면 새 요청과 같은 방식으로 재사용할 수 있다는 보장도 없다. 재시도는 새 트랜잭션·정상 컨텍스트에서 DB 상태를 다시 읽고 원래의 업무 명령을 재평가한다. 실패한 엔티티 객체 자체를 재시도 입력이나 성공 응답으로 사용하지 않는다.

JDBC 세이브포인트(savepoint)까지 롤백해도 관리 객체에는 수정한 값이 남을 수 있다. Framework 7.0.9·Hibernate 7.4.5.Final·pgJDBC 42.7.13·PostgreSQL 18.6에서 `@Version`·`@DynamicUpdate`가 없는 엔티티의 변경을 flush한 뒤 JDBC savepoint로 롤백했을 때 이 차이를 확인했다.

그 뒤 다른 필드를 바꾸자 전체 컬럼 UPDATE가 실행되면서 DB에서 되돌렸던 값도 다시 저장됐다. 이때 UPDATE에 포함되는 열은 매핑에 따라 달라진다. Spring NESTED가 지원하는 범위는 [[트랜잭션 전파와 격리]]에서 다룬다.

## 실무 관점
- **OSIV(Open Session In View)**: 영속성 컨텍스트를 뷰 렌더링까지 열어두는 옵션(`spring.jpa.open-in-view`, Spring Boot 기본값 `true`이며 기동 시 경고 로그가 뜬다). 컨트롤러/뷰 계층에서 지연 로딩을 편하게 쓸 수 있지만, DB 커넥션을 오래 점유해 커넥션 풀 고갈 위험이 있다. API 서버는 보통 `false`로 끄고 서비스 계층에서 필요한 데이터를 전부 로딩하도록 설계하는 것을 권장한다.
- **지연 로딩의 경계**: 사용 가능한 Session이 없는 미초기화 프록시·컬렉션을 초기화하면 `LazyInitializationException`이 발생한다. 트랜잭션이 끝났어도 OSIV로 Session이 열려 있을 수 있으므로 트랜잭션 종료와 컨텍스트 종료를 동일시하지 않는다.
- **준영속 엔티티 수정 실수**: 분리된 엔티티의 필드 변경은 자동 반영되지 않는다. 다만 `@Transactional`이 없는 코드에서 얻었다는 이유만으로 준영속이라고 판단하지 않는다. 외곽 트랜잭션이나 OSIV 유무, 실제 EntityManager의 관리 여부를 확인한다.
- **배치에서 쌓이는 관리 엔티티** — 큰 묶음을 한 트랜잭션에서 처리하면 컨텍스트가 엔티티와 변경 감지 상태를 계속 보관한다. 메모리 사용량이 커지면 일정 건수마다 `flush()`한 후 `clear()`해 컨텍스트를 비운다.
- **벌크 연산과의 정합성 문제**: JPQL/Criteria 벌크 UPDATE·DELETE는 DB를 직접 바꾸며 관리 엔티티나 `@Version`을 자동으로 동기화하지 않는다. Spring Data JPA 4.1.1의 `@Modifying`에서 두 옵션을 켜면 `flush()` → `executeUpdate()` → `clear()` 순서로 실행한다. `clearAutomatically`는 0행을 변경해도 DML이 성공하면 컨텍스트 전체를 비우며, 예외로 끝난 실행은 이 단계에 도달하지 않는다. 두 옵션의 기본값은 `false`다.
- **AUTO flush와 벌크 실행** — `flushAutomatically=false`는 Spring Data의 명시적 `flush()` 호출을 생략한다. Hibernate 7.1.36.Final·7.4.5.Final의 AUTO 모드에서는 쿼리의 대상 테이블과 변경 예정 테이블이 겹쳐 flush가 시작되면 쿼리와 관계없는 테이블의 변경까지 반영될 수 있다. 겹치는 변경 없이 `clear()`만 실행하면 미반영 변경을 버릴 수 있다. 보존할 변경과 재조회가 필요한 객체의 범위를 정한다.
- **벌크 갱신과 감사 필드** — Spring Data JPA 4.1.1의 `AuditingEntityListener`는 엔티티의 `@PrePersist`와 `@PreUpdate` 콜백에서 `@CreatedDate`와 `@LastModifiedDate`를 처리한다. JPQL 벌크 UPDATE 자체는 엔티티 콜백을 실행하지 않는다. `flushAutomatically`와 `clearAutomatically`를 모두 켜도 벌크문 자체는 수정 시간을 갱신하지 않으므로, 감사 필드가 필요하면 벌크문에 포함한다. 변경 없는 관리 엔티티에 `save()`를 호출해도 수정 시간이 자동으로 갱신되는 것은 아니다.

## 심화 Q&A

### Q. `save()`를 호출하지 않았는데 데이터가 UPDATE되는 이유는?
JPA의 변경 감지(dirty checking) 때문이다. 트랜잭션에서 관리되고 변경 감지 대상인 엔티티의 수정은 다음 flush에서 UPDATE에 반영된다. flush는 명시적으로 호출하거나 쿼리 실행 전 또는 커밋 중에도 발생할 수 있다. Spring Data JPA의 `save()`는 새 엔티티 여부에 따라 `persist()` 또는 `merge()`를 호출한다.

### Q. 여러 트랜잭션의 1차 캐시와 스레드 안전성은 어떻게 구분하는가?
실제 EntityManager·영속성 컨텍스트를 여러 스레드가 동시에 공유하면 안 된다. Spring의 주입 프록시는 호출 문맥에 맞는 EntityManager로 위임하는 것이지 하나의 컨텍스트를 스레드 안전하게 바꾸는 것이 아니다. 별도 컨텍스트의 트랜잭션이 같은 행을 수정할 때의 갱신 손실은 별개의 DB 동시성 문제다. 발생 여부는 격리 수준·SQL·버전 검사에 따라 달라지며, [[JPA 낙관적 락과 비관적 락]]이나 원자적 조건부 갱신으로 필요한 불변식을 보호한다.

### Q. `merge()`와 영속 상태 직접 수정의 차이는?
`merge()`는 원본의 상태를 같은 영속 식별자의 관리 인스턴스에 복사하고 그 관리 인스턴스를 반환한다. 이미 관리 중인 인스턴스를 반환할 수도 있으며 준영속 원본 자체는 다시 관리되지 않는다. 미로딩 LAZY 필드는 표준상 병합에서 제외되지만, 로딩된 필드나 직접 만든 객체의 null은 기존 값을 덮어쓸 수 있다. 부분 수정에는 관리 엔티티를 조회해 허용된 필드만 변경하는 방법이 명확하다.

### Q. `flush()`와 `commit()`은 어떻게 다른가?
`flush()`는 영속성 컨텍스트의 대기 변경을 DB에 동기화한다. `commit()`은 그 트랜잭션을 확정한다. 이미 실행한 INSERT도 롤백할 수 있으며, 이 경우 Java 객체에는 생성된 ID가 남을 수 있다.

### Q. Spring Data JPA의 `save()`에서 DB 중복 제약 오류는 언제 드러나는가?
A. 즉시 검사하는 `UNIQUE` 제약은 INSERT가 실행되는 순간에 오류를 낸다. 외곽 쓰기 트랜잭션이 있을 때 Hibernate 7.1.36.Final·7.4.5.Final과 H2 2.5.252에서 중복 값을 넣은 결과는 다음과 같다.

| ID 생성 방식 | `save()`를 호출하면 | 중복이 드러난 시점 |
|---|---|---|
| `IDENTITY` | ID를 얻기 위해 INSERT | `save()` 실행 중 |
| `SEQUENCE` | ID를 얻은 뒤 객체 반환 | 이후 flush |

`saveAndFlush()`는 같은 영속성 컨텍스트에 대기 중인 다른 INSERT도 보낸다. 따라서 먼저 저장한 객체의 중복이 여기서 드러날 수도 있다. 외곽 트랜잭션이 없으면 저장소가 시작한 트랜잭션이 호출 경계에서 커밋되므로, `save()` 호출자가 반환값을 받기 전에 flush 오류를 받는다.

### Q. 같은 트랜잭션 안에서 `find()`로 조회한 엔티티를 수정한 뒤, JPQL로 같은 데이터를 다시 조회하면 어떤 값이 보이는가?
AUTO 모드의 쿼리가 변경된 데이터의 영향을 받으면 provider가 그 변경을 쿼리에 반영하도록 동기화한다. Hibernate의 JPQL은 일반적으로 SQL을 실행하지만 결과의 엔티티 식별자가 이미 관리 중이면 같은 관리 인스턴스로 해석한다. 따라서 JPQL로 재조회했다고 기존 인스턴스의 상태가 DB 값으로 덮어써지는 것은 아니다. 명시적 새로고침이 필요하면 `refresh()`의 의미와 트랜잭션 격리도 확인한다.

### Q. 대량 데이터 배치 처리 시 영속성 컨텍스트 크기를 어떻게 관리해야 하는가?
일정 건수(예: 100건) 단위로 `em.flush()` → `em.clear()`를 호출해 컨텍스트를 비워야 한다. 그렇지 않으면 커밋 전까지 모든 엔티티가 컨텍스트에 쌓여 dirty checking 대상 스냅샷까지 이중으로 메모리를 점유해 OOM으로 이어질 수 있다. Spring Batch의 chunk 트랜잭션과 JpaItemWriter의 flush/clear 동작은 연결되지만, 모든 Reader/Writer가 이 패턴을 동일하게 실행한다고 가정하지 않는다.

## 관련 개념
- [지연 로딩과 즉시 로딩](지연%20로딩과%20즉시%20로딩.md)
- [N+1 문제](N+1%20문제.md)
- [Transactional 동작 원리](Transactional%20동작%20원리.md)

## 참고 자료

적용 범위: Jakarta Persistence 3.2 및 Hibernate ORM 7.1.36.Final·7.4.5.Final의 flush. 재고 사례는 H2 2.5.252의 `READ COMMITTED` 범위다. INSERT 및 제약 검사 시점은 Spring Data JPA 4.1.1·4.2.0과 H2 2.5.252, 벌크 연산은 Data JPA 4.1.1 기준. JDBC savepoint 예시는 Spring Framework 7.0.9·Hibernate ORM 7.4.5.Final.

- [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html) — 영속 상태와 EntityManager 범위, §3.3.2의 persist, §3.3.7.1의 merge, flush와 롤백 후 상태, §3.10의 2차 캐시 읽기 우회.
- [Hibernate ORM User Guide](https://docs.hibernate.org/orm/7.1/userguide/html_single/) — 영속 상태·flushing·식별자 생성과 배치.
- [Flushing — Hibernate ORM 7.4.5](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/documentation/src/main/asciidoc/userguide/chapters/flushing/Flushing.adoc) — IDENTITY와 SEQUENCE의 INSERT 시점.
- [JpaTransactionManager API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html) — EntityManager 바인딩과 트랜잭션 통합.
- [Boot properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — open-in-view 기본값.
- [JpaQueryExecution 4.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.1.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryExecution.java) — ModifyingExecution의 flush·DML·clear 순서.
- [AuditingEntityListener 4.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.1.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/domain/support/AuditingEntityListener.java) — 엔티티 생성·수정 콜백의 감사 처리.
- [SimpleJpaRepository 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java) — `save()`의 persist·merge 선택, `saveAll()`의 입력별 호출, `saveAndFlush()`의 전체 컨텍스트 flush.
- [Spring Data JPA Entity Persistence](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html) — 기본 신규 판정의 버전·식별자 검사.
- [Batching — Hibernate ORM 7.4.15](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.15/documentation/src/main/asciidoc/userguide/chapters/batch/Batching.adoc) — JDBC 배치 크기와 IDENTITY INSERT의 배치 제한.
- [DefaultAutoFlushEventListener 7.4.5 소스](https://raw.githubusercontent.com/hibernate/hibernate-orm/7.4.5/hibernate-core/src/main/java/org/hibernate/event/internal/DefaultAutoFlushEventListener.java) — 대상 테이블로 AUTO flush 필요 여부 판정 및 작업 실행.
- [Jakarta Persistence 버전 목록](https://jakarta.ee/specifications/persistence/) — 버전별 명세와 개발 중 명세의 구분.
- [JpaTransactionManager 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html) — JDBC savepoint와 JPA 컨텍스트의 서로 다른 범위.
