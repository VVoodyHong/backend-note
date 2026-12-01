---
category: "데이터베이스/트랜잭션과 동시성 제어"
tags: ["database", "transaction", "acid", "동시성제어", "데이터베이스이론"]
aliases: ["트랜잭션의 ACID 속성"]
updated: 2026-12-01
---

# ACID

## 핵심 정의
ACID는 여러 변경을 하나의 트랜잭션(transaction)으로 실행할 때 데이터베이스가 제공해야 할 네 가지 속성이다. 계좌 이체를 기준으로 보면 출금과 입금이 함께 반영되는지가 **원자성(Atomicity)**, 이체 전후의 잔액 규칙이 지켜지는지가 **일관성(Consistency)**이다.

이체 도중 다른 거래가 어떤 상태를 볼 수 있는지는 **고립성(Isolation)**의 문제다. 성공 응답 뒤 장애가 나도 약속한 범위에서 이체 기록이 남는지는 **지속성(Durability)**의 문제다. 업무 규칙은 트랜잭션의 변경 로직과 DB 제약에도 표현해야 한다.

예를 들어 두 계좌에 한쪽 −100, 다른 쪽 +90을 기록하는 코드도 DB는 원자적으로 커밋할 수 있다. 두 변경이 함께 반영됐더라도 합계가 10만큼 줄었으므로 이체 규칙을 어긴다. 금액 산정과 제약을 설계해야 하는 이유다.

## 동작 원리 / 구조

**Atomicity(원자성)**는 한 트랜잭션의 커밋 또는 롤백 경계다. 문장 하나가 실패한 뒤에도 현재 트랜잭션을 계속 사용할 수 있는지는 엔진과 오류에 따라 달라진다.

PostgreSQL 19와 MySQL 8.4.13 InnoDB의 빈 테이블에 ID 42를 넣고 저장점 `s`를 세운 뒤 같은 ID를 다시 넣었다. PostgreSQL은 중복 오류 `23505` 뒤 일반 조회도 `25P02`로 거절했다. InnoDB는 중복 오류 1062가 난 문장만 취소해 같은 연결에서 첫 번째 42가 보였다.

| 중복 오류 뒤 실행 | PostgreSQL에 남은 행 | InnoDB에 남은 행 |
|---|---:|---:|
| 그대로 커밋 | 0 | 1 |
| 저장점 s로 되돌린 뒤 커밋 | 1 | 1 |
| 전체 롤백 | 0 | 0 |

저장점은 부분 취소 위치다. 다른 연결이 첫 번째 삽입을 볼 수 있는 시점은 여전히 마지막 커밋 뒤다. InnoDB의 undo 로그와 PostgreSQL의 행 버전·커밋 상태가 읽기 결과를 결정하는 과정은 [[MVCC]]에서 비교한다.

**Consistency (일관성)**: 올바른 트랜잭션은 유효한 상태를 다른 유효한 상태로 바꾼다. DB는 선언된 외래키·유니크·체크 제약을 강제하지만, 모든 비즈니스 규칙을 자동으로 알아내지는 못한다. 애플리케이션의 올바른 변경 로직과 동시성 제어가 필요하며 다른 세 속성만으로 보장되지 않는다. 지연 제약은 커밋 시 검사할 수 있어 실행 중간의 모든 상태가 항상 제약을 만족해야 하는 것은 아니다.

**Isolation (고립성)**: 동시 실행에서 허용할 관찰과 이상 현상을 제한한다. Serializable은 성공한 트랜잭션들이 어떤 순서로 하나씩 실행된 것과 같은 효과를 보장한다. 실제 동시 실행을 금지하지 않으며 성능 비용은 구현·경합·재시도율에 따라 달라진다. 자세한 내용은 [[트랜잭션 격리 수준]] 참고.

**Durability (지속성)**: 커밋 성공을 응답한 변경을 정해진 장애 범위에서 보존한다. MySQL InnoDB의 redo log와 PostgreSQL의 WAL(Write-Ahead Logging)은 데이터 페이지보다 관련 로그를 먼저 지속화한다. 안전한 커밋 설정은 로그를 안정 저장소에 flush한 뒤 성공을 응답하며, 디스크·컨트롤러가 flush 계약을 지켜야 한다. 디스크 전체 손실까지 견디려면 복제·백업도 필요하다.

```mermaid
sequenceDiagram
    accTitle: 변경 로그의 지속화와 커밋 응답 순서
    accDescr: 애플리케이션이 트랜잭션에서 행을 갱신하면 DB가 복구에 필요한 로그를 기록한다. 안전한 동기 커밋에서는 커밋 로그를 안정 저장소에 반영한 뒤 성공을 응답한다. 데이터 페이지는 해당 변경 로그가 먼저 저장됐으면 커밋 전에도 기록할 수 있으며, 커밋 성공 이후에 기록하는 경우도 있다.
    participant App as 앱
    participant TM as DB
    participant Log as 로그
    participant Data as 데이터 파일
    App->>TM: BEGIN, UPDATE
    TM->>Log: 변경 로그 기록
    App->>TM: COMMIT
    TM->>Log: 커밋 로그까지 동기화
    TM-->>App: 커밋 성공
    TM->>Data: 예시의 페이지 기록
    Note over TM,Data: 해당 redo가 먼저 저장되면<br/>커밋 전에도 페이지 기록 가능
```

## 실무 관점
- **Spring의 롤백 조건**. `@Transactional` 기본 규칙에서 체크 예외를 던져도 트랜잭션이 커밋될 수 있다. 메서드에서 정한 예외로 롤백하려면 `rollbackFor`를 지정한다. Spring 6.2 이상에서 모든 예외를 기본 롤백 대상으로 바꾸는 설정은 다음과 같다.

  ```java
  @EnableTransactionManagement(
      rollbackOn = RollbackOn.ALL_EXCEPTIONS
  )
  ```
- **일관성**은 DB 제약만으로 보장되지 않는다. 애플리케이션 레벨 검증(예: 잔액이 음수가 되지 않아야 한다)은 결국 DB 제약(CHECK) 또는 애플리케이션 로직 + 적절한 락으로 함께 지켜야 한다.
- **고립성**을 위해 SERIALIZABLE을 선택하면 충돌 감지·대기·재시도 비용을 측정해야 한다. 대부분의 서비스는 READ COMMITTED나 REPEATABLE READ를 기본값으로 쓰고, 정말 필요한 구간에만 명시적 락이나 낙관적 락(optimistic lock)으로 보완한다.
- **커밋 성공 전에 무엇이 남는가**. MySQL 8.4 InnoDB는 기본값 `innodb_flush_log_at_trx_commit=1`에서 커밋에 필요한 redo를 안정 저장소에 반영한다. `2`는 커밋 때 운영체제에 쓰고 디스크 반영을 미룬다. `0`은 쓰기와 디스크 반영을 모두 미룬다. 뒤의 두 설정은 장애로 최근 커밋을 잃을 수 있고, 주기적 flush의 실제 간격도 일정하지 않다. 바이너리 로그를 복제·복구에 쓰면 `sync_binlog`의 내구성 설정도 함께 확인한다.
- 흔한 장애 패턴: 트랜잭션 경계를 서비스 메서드가 아니라 리포지토리(DAO) 단위로 짧게 잡아, 여러 DB 호출 사이에 원자성이 깨지는 설계 실수. 같이 지켜야 하는 로컬 불변식을 하나의 트랜잭션으로 묶는다. 긴 업무 흐름 전체를 외부 API 호출까지 포함해 한 DB 트랜잭션으로 늘리지는 않는다.

## 심화 Q&A

### Q. Consistency(일관성)는 왜 다른 세 속성과 성격이 다르다고 하는가?
DB는 선언한 제약을 검사할 수 있다. 차변만 기록한 이체까지 정상으로 허용하는 스키마라면, 그 쓰기를 원자적으로 커밋해도 차변과 대변의 합이 맞는다는 업무 규칙은 깨진다.

**무엇을 검사하는지**와 **언제 검사하는지**도 구분한다. PostgreSQL 19에서 이체가 참조하는 계좌 FK를 `DEFERRABLE INITIALLY DEFERRED`로 선언했다. 빈 DB에서 계좌 42가 아직 없을 때 이체 행부터 넣으면 `INSERT` 자체는 성공한다. 이후 경로마다 결과가 달라진다.

| 같은 트랜잭션에서 이어 한 일 | 최종 결과 |
|---|---|
| 그대로 `COMMIT` | FK 오류 `23503`. 이체 행은 남지 않는다. |
| FK 검사를 `IMMEDIATE`로 전환 | 전환 문장에서 같은 오류가 드러난다. |
| 계좌 42도 넣고 `COMMIT` | 참조가 충족돼 계좌와 이체가 함께 보인다. |

다른 세션에는 커밋 전에 해당 이체가 보이지 않았다. 이 동작은 검사를 미루도록 선언한 FK의 예다.

### Q. NoSQL(예: MongoDB, Cassandra)이 "ACID를 지원하지 않는다"는 말은 정확한가?
A. 제품과 작업 범위를 구분해야 한다. MongoDB는 복제 셋·샤드 클러스터에서 다중 문서 트랜잭션을 지원한다. Cassandra의 경량 트랜잭션(lightweight transaction)은 Paxos 기반 조건부 변경을 제공하지만 임의의 다중 파티션 ACID 트랜잭션과 같지 않다. NoSQL 전체를 BASE 또는 비트랜잭션 저장소로 묶으면 이 차이를 놓친다.

### Q. Durability를 보장하면서도 커밋 지연(latency)을 줄이려면 어떤 선택지가 있는가?
A. 그룹 커밋(group commit)은 여러 트랜잭션의 로그를 한 번의 flush로 지속화해 비용을 나눌 수 있다. 저지연 안정 저장소와 적절한 배치 크기도 영향을 준다. 준동기 복제는 원격 확인 대기를 추가하는 별도 보호이며 로컬 fsync를 대체하지 않는다. 비동기 복제여도 로컬 지속성은 보장할 수 있지만, 복제 전 원본을 잃고 failover하면 승인된 변경이 사라질 수 있다.

### Q. 분산 환경에서 여러 DB에 걸친 트랜잭션도 ACID를 그대로 적용할 수 있는가?
A. 2단계 커밋(Two-Phase Commit, 2PC)은 분산 쓰기의 원자성을 맞춘다. 조정자가 멈추면 참여자가 기다릴 수 있고, 노드 간 통신 비용이 든다.

사가(Saga)는 각 단계를 로컬 ACID 트랜잭션으로 커밋하고 실패하면 보상 트랜잭션으로 결과적 일관성을 맞춘다. 전체 흐름에 단일 트랜잭션 수준의 원자성과 격리를 기대하면 안 된다. 커밋 도중 조회가 보는 값의 예는 [[샤딩 전략]]에 있다.

### Q. 원자성을 보장하는 Undo log와 지속성을 보장하는 Redo log(WAL)는 왜 둘 다 필요한가?
A. InnoDB에서 redo는 장애 시 페이지 변경을 재현하고 undo는 미완료 변경의 롤백과 이전 버전 읽기를 지원한다. redo에는 미커밋 트랜잭션 변경도 포함될 수 있어 복구 후 롤백과 함께 해석해야 한다. 모든 DB가 별도 undo log를 요구하는 것은 아니다. PostgreSQL은 WAL 복구와 트랜잭션 상태·튜플 가시성으로 미커밋 결과를 숨기고 이후 공간을 회수한다.

### Q. 애플리케이션에서 원자성이 깨지는 대표적인 설계 실수는 무엇인가?
A. 하나의 비즈니스 트랜잭션 안에서 DB 커밋과 외부 시스템 호출(메시지 발행, 외부 API 호출)을 같은 트랜잭션 경계처럼 취급하는 경우다. DB 트랜잭션은 커밋됐는데 메시지 발행이 실패하거나 그 반대의 상황이 생기면 정합성이 깨진다. 이런 경우 Outbox 패턴처럼 DB 트랜잭션 안에서는 로컬 상태만 원자적으로 변경하고, 외부 발행은 별도 프로세스가 보장하도록 분리해야 한다.

### Q. 롤백했는데 시퀀스 번호가 건너뛰면 원자성이 깨진 것인가?
A. 아니다. PostgreSQL 18의 `nextval()`로 얻은 시퀀스 값은 트랜잭션이 중단되어도 회수하지 않는다. `INSERT ... ON CONFLICT`도 충돌 판정 전에 번호를 소비할 수 있다. 따라서 시퀀스·자동 생성 ID를 빈틈없는 업무 번호나 커밋 순서로 해석하지 않는다. 번호의 연속성이 업무 규칙이라면 별도의 직렬화된 발급 절차와 취소 이력을 설계해야 하며, 처리량 비용도 생긴다.

## 관련 개념
- [트랜잭션 격리 수준](트랜잭션%20격리%20수준.md)
- [MVCC](MVCC.md)
- [락의 종류](락의%20종류.md)

## 참고 자료

- [InnoDB and the ACID Model](https://dev.mysql.com/doc/refman/8.4/en/mysql-acid.html) · [MySQL 8.4 redo flush 설정](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit) — redo와 바이너리 로그의 지속화, 0·1·2가 달리 보장하는 범위.
- [PostgreSQL 19 Transactions](https://www.postgresql.org/docs/19/tutorial-transactions.html) — 문장 오류 뒤 트랜잭션 상태와 저장점까지의 취소·외부 가시성.
- [PostgreSQL 19 SET CONSTRAINTS](https://www.postgresql.org/docs/19/sql-set-constraints.html) — 커밋 시 검사와 `IMMEDIATE` 전환 때 기존 변경 검사.
- [InnoDB Error Handling](https://dev.mysql.com/doc/refman/8.4/en/innodb-error-handling.html) — MySQL 8.4: 문장 롤백과 전체 롤백의 구분.
- [Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html) — PostgreSQL 18: 직렬성 및 성능·재시도.
- [Write-Ahead Logging](https://www.postgresql.org/docs/18/wal-intro.html) — PostgreSQL 18: WAL과 그룹 커밋.
- [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) — Spring Framework 6.2+ 전역 롤백 규칙.
- [MongoDB Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — 복제 셋·샤드 트랜잭션.
- [Cassandra Guarantees](https://cassandra.apache.org/doc/stable/cassandra/architecture/guarantees.html) — 원자성·격리 및 경량 트랜잭션.
- [PostgreSQL 18 Sequence Manipulation Functions](https://www.postgresql.org/docs/18/functions-sequence.html) — nextval·ON CONFLICT·번호 공백과 트랜잭션 경계.
