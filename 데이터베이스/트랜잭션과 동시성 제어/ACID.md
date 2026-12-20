---
category: "데이터베이스/트랜잭션과 동시성 제어"
tags: ["database", "transaction", "acid", "동시성제어", "데이터베이스이론"]
aliases: ["트랜잭션의 ACID 속성"]
updated: 2026-12-20
---

# ACID

## 핵심 정의
ACID는 데이터베이스 트랜잭션(transaction)의 네 가지 속성이다. 수수료 없이 100원을 이체할 때 두 계좌의 잔액 합계는 그대로여야 한다. 출금 잔액은 충분하며, 두 변경을 한 트랜잭션으로 커밋한다고 하자.

| 출금 계좌 | 입금 계좌 | 잔액 합계 변화 |
|---:|---:|---:|
| −100원 | +100원 | 0원 |
| −100원 | +90원 | −10원 |

두 경우 모두 출금과 입금이 함께 반영되어 **원자성**(Atomicity)을 만족한다. 두 번째 경우에는 합계가 줄어 **일관성**(Consistency)에서 지켜야 할 이체 규칙을 위반한다. 금액 산정이나 DB 제약에 그 규칙을 표현해야 한다.

[[#입금이 0건이어도 출금이 커밋될 수 있다|받는 계좌가 없어 입금한 행이 0건인 경우]]와 [[#SQL 오류가 발생하면 어디까지 취소될까?|중복 계좌를 넣다가 SQL 오류가 난 경우]]에 각각 커밋을 시도하면 무엇이 남을까?

이체 도중 다른 거래가 보는 상태는 **고립성**(Isolation)이 정한다. 성공 응답 뒤에도 약속한 장애 범위에서 이체 기록을 보존하는 것은 **지속성**(Durability)이다.

## 동작 원리 / 구조

### 입금이 0건이어도 출금이 커밋될 수 있다

**원자성**은 한 트랜잭션에서 실제로 일어난 변경에 적용된다. PostgreSQL 19.0과 MySQL 8.4.13 InnoDB에서 41번 계좌에 300원이 있고, 입금할 계좌 42번은 없다고 하자. 자동 커밋을 켠 새 연결에서 먼저 임시 테이블과 출금 계좌를 준비한다.

```sql
CREATE TEMPORARY TABLE account (
  id int PRIMARY KEY,
  balance int NOT NULL CHECK (balance >= 0)
);
INSERT INTO account VALUES (41, 300);
```

같은 연결에서 다음 블록을 **별도 요청**으로 실행한다. PostgreSQL에서 두 블록을 한 요청으로 보내면 임시 테이블 생성까지 롤백되어 마지막 조회가 `42P01`로 실패한다.

```sql
START TRANSACTION;
UPDATE account SET balance = balance - 100
WHERE id = 41 AND balance >= 100;
UPDATE account SET balance = balance + 100
WHERE id = 42;
ROLLBACK;
SELECT * FROM account;
```

출금은 한 행을 바꾼다. 입금은 조건에 맞는 계좌가 없어 **오류 없이 0행**으로 끝난다. 위처럼 롤백하면 41번 잔액은 300원이다.

같은 연결에서 `START TRANSACTION`부터 다시 실행하되 `ROLLBACK`만 `COMMIT`으로 바꿔 보자. 두 DB 모두 출금만 확정돼 200원이 남는다. 이체할 때는 두 갱신이 각각 정확히 한 행을 바꿨는지 확인하고 한쪽이라도 실패하면 전체를 취소한다.

### SQL 오류가 발생하면 어디까지 취소될까?

두 DB에서 매번 새 연결로 [[#입금이 0건이어도 출금이 커밋될 수 있다|계좌 준비 SQL]]의 `CREATE TEMPORARY TABLE`만 실행한다. `account`는 비워 둔다. 트랜잭션을 열어 `INSERT INTO account VALUES (42, 100);`을 실행하고 `SAVEPOINT s;`로 되돌아올 위치를 잡았다. 같은 `INSERT`를 다시 실행해 기본 키 충돌을 일으켰다.

- PostgreSQL 19는 중복 오류(`23505`) 뒤 일반 조회도 거절했다(`25P02`). 이 상태에서 그대로 `COMMIT`을 보냈을 때 DB가 돌려준 완료 태그는 `ROLLBACK`이었다.
- MySQL 8.4.13 InnoDB는 중복 오류(오류 번호 `1062`, SQLSTATE `23000`)가 난 문장만 취소했다. 같은 연결에서는 첫 번째 42가 보였다.

| 중복 오류 뒤 실행 | PostgreSQL에 남은 행 | InnoDB에 남은 행 |
|---|---:|---:|
| 그대로 커밋 | 0 | 1 |
| 저장점 s로 되돌린 뒤 커밋 | 1 | 1 |
| 전체 롤백 | 0 | 0 |

두 번째 행에서는 `ROLLBACK TO SAVEPOINT s;`로 돌아간 뒤 `COMMIT`했다. 저장점까지 되돌려도 첫 번째 삽입은 남는다. 일반 테이블을 쓰는 경우에도 `READ COMMITTED`인 다른 연결이 그 행을 볼 수 있는 시점은 마지막 커밋 뒤다. 위 임시 테이블은 만든 연결에서만 읽을 수 있다. [[MVCC]]

### 이체 규칙, 다른 거래의 조회와 장애 뒤의 결과

**일관성**은 유효한 상태에서 출발한 거래가 끝날 때도 규칙이 지켜지는 성질이다. DB는 외래 키·유일성·검사 제약을 강제한다. 입출금 합계처럼 이 예의 테이블에 선언하지 않은 규칙은 애플리케이션의 변경 로직과 동시성 제어로 지켜야 한다. [[#Q. 없는 계좌로 이체하는 행을 어떻게 먼저 넣을 수 있을까?|지연 제약]]은 커밋 때까지 검사를 미룰 수 있다.

**고립성**은 다른 거래의 어떤 변경을 볼 수 있는지 제한한다. 직렬화 가능(Serializable) 수준에서는 성공한 거래들이 어떤 순서로 하나씩 실행된 것과 같은 효과를 낸다. 동시에 실행할 수 있지만 충돌하면 기다리거나 재시도해야 할 수 있다. [[트랜잭션 격리 수준]]

**지속성**은 성공 응답을 받은 커밋을 정해진 장애 범위에서 보존하는 성질이다. InnoDB의 redo와 PostgreSQL의 WAL(Write-Ahead Logging)은 데이터 페이지보다 관련 로그를 먼저 저장한다. 아래처럼 동기화를 기다릴 때는 저장 장치도 기록 완료를 정확히 보고해야 한다. 디스크 전체 손실에 대비하려면 복제와 백업도 설계한다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    width: 58
    actorMargin: 14
    messageMargin: 17
---
sequenceDiagram
    accTitle: 변경 로그의 지속화와 커밋 응답 순서
    accDescr: 앱의 UPDATE 뒤 DB가 변경 로그를 기록한다. COMMIT 요청을 받으면 로그를 안정 저장소에 동기화한 뒤 성공을 돌려준다. 그림에서는 데이터 페이지를 이후에 기록한다.
    participant App as 앱
    participant TM as DB
    participant Log as 로그
    participant Data as 페이지
    App->>TM: BEGIN, UPDATE
    TM->>Log: 변경 로그 기록
    App->>TM: COMMIT
    TM->>Log: 커밋 로그 동기화
    TM-->>App: 성공
    TM->>Data: 페이지 기록
```

그림은 커밋 응답 뒤에 데이터 페이지를 기록하는 예다. 그 페이지의 변경 로그가 먼저 지속화됐다면 커밋 전에도 페이지를 기록할 수 있다. 커밋 응답은 복구에 필요한 로그를 기준으로 판단한다.

## 실무 관점
- **Spring의 롤백 조건**을 확인한다. `@Transactional` 기본 규칙에서 체크 예외를 던져도 트랜잭션이 커밋될 수 있다. 특정 예외에 `rollbackFor`를 지정할 수 있다. Spring 6.2 이상에서는 설정 클래스에 다음 애너테이션을 붙여 모든 예외를 기본 롤백 대상으로 지정할 수 있다.

  ```java
  @EnableTransactionManagement(
      rollbackOn = RollbackOn.ALL_EXCEPTIONS
  )
  ```
- 위 이체의 `CHECK (balance >= 0)`은 음수 잔액을 막는다. 41번만 100원 줄어든 경우에도 잔액은 양수이므로 이 제약만으로 출금과 입금의 합을 지킬 수 없다.
- **동시 출금과 같은 이체의 재시도**를 구분한다. 동시 출금은 잠금·버전 검사와 `SERIALIZABLE`의 대기·재시도 비용을 비교한다. 같은 이체가 다시 들어왔는지는 [[멱등성과 메시지 순서 보장#Q. 멱등 키를 어느 범위(scope)로 잡아야 하는지 판단 기준은?|요청을 식별하는 키]]로 확인한다.

  PostgreSQL 19.0과 MySQL 8.4.13에서 41번 잔액을 300원, 42번을 0원으로 두고 앞의 100원 이체를 `SERIALIZABLE`에서 차례로 두 번 커밋했다. 첫 잔액은 200원·100원, 두 번째는 100원·200원이다. 잔액 합계도 직렬 실행도 지켰지만, 첫 응답을 받지 못해 재전송한 요청이라면 100원이 더 나갔다.
- **커밋 완료 조건**을 정한다. MySQL 8.4 InnoDB의 `innodb_flush_log_at_trx_commit=1`(기본)은 redo 동기화를 기다린다. `2`와 `0`은 최근 성공한 커밋을 잃을 수 있다. [[WAL과 트랜잭션 로그#redo 로그: 커밋의 내구성 보장|두 설정이 미루는 작업과 binlog 동기화]]를 함께 확인한다.
- **이체 경계**를 확인한다. 출금 메서드가 먼저 커밋하면 입금 실패 때 그 출금을 롤백할 수 없다. 두 변경을 같은 로컬 트랜잭션에 넣고 외부 API에 전달할 일은 별도로 관리한다.

## 심화 Q&A

### Q. 없는 계좌로 이체하는 행을 어떻게 먼저 넣을 수 있을까?
PostgreSQL 19에서 이체가 참조할 계좌의 외래 키(FK)를 `DEFERRABLE INITIALLY DEFERRED`로 선언하면 검사를 커밋 때까지 미룰 수 있다. 매번 계좌 42가 없는 상태에서 이체 행의 `INSERT`는 성공했다.

| 같은 트랜잭션에서 이어 한 일 | 최종 결과 |
|---|---|
| 그대로 `COMMIT` | FK 오류 `23503`. 이체 행은 남지 않는다. |
| FK 검사를 `IMMEDIATE`로 전환 | 전환 문장에서 같은 오류가 드러난다. |
| 계좌 42도 넣고 `COMMIT` | 참조가 충족돼 계좌와 이체가 함께 보인다. |

다른 세션에서는 커밋 전에 이체 행이 보이지 않았다. [[ERD 설계와 다대다 관계 처리#^offering-composite-fk|수강의 복합 FK]]도 같은 방식으로 검사를 미루면 커밋할 때까지 강좌·학기 조합을 갖춰야 한다.

**이체 요청의 처리 완료는 언제 알릴까?** Redis 8.12.2의 Streams에서 요청을 받아 첫 행처럼 커밋에 실패했다. 계좌 42를 만든 뒤 같은 그룹의 다른 소비자가 `XAUTOCLAIM`으로 [[Redis Pub-Sub와 Streams#Streams|미확인 요청]]을 찾았다.

- `INSERT` 직후 `XACK`으로 완료를 알렸다면 원문이 남아도 회수한 요청은 0건이다. 이체는 빠졌다.
- 커밋 오류를 보고 `XACK`을 보류했다면 한 건을 회수했다. 두 번째 소비자가 이체를 커밋한 뒤 완료를 알렸다.

### Q. MongoDB와 Cassandra에서 트랜잭션이 보장하는 범위는?
MongoDB의 복제 셋·샤드 클러스터에서는 [[MongoDB 기본 구조#단일 문서 원자성과 읽기 후 덮어쓰기는 다르다|여러 문서의 변경을 한 트랜잭션으로 묶을 수 있다]]. Cassandra의 [[NoSQL 데이터 모델 비교#Q. CAP 이론 관점에서 Cassandra와 MongoDB를 비교하면?|경량 트랜잭션]]은 Paxos로 조건부 변경을 처리한다. 임의의 여러 파티션을 한꺼번에 커밋하는 보장과 구별한다.

### Q. 로그를 동기화하면서 커밋 지연을 줄일 수 있을까?
여러 트랜잭션이 한 번의 로그 동기화를 함께 기다리면 동기화 비용을 나눌 수 있다. 이를 그룹 커밋(group commit)이라고 한다. MySQL 8.4 InnoDB의 [[WAL과 트랜잭션 로그#redo 로그: 커밋의 내구성 보장|커밋마다 redo 동기화를 기다리는 설정]]에서도 가능하다.

로컬 로그가 동기화돼도 복제본이 받았는지는 별개다. [[리플리케이션#동기화 수준: 동기 vs 비동기 vs 반동기|반동기 복제]]는 복제본의 확인을 기다린다. 비동기 복제에서는 원본이 커밋을 저장했어도 변경을 전송하기 전에 원본을 잃으면 승격한 복제본에 그 변경이 빠질 수 있다.

### Q. 여러 DB가 함께 커밋하면 조회에도 한꺼번에 보일까?
2단계 커밋(2PC)으로 분산 쓰기의 결과를 함께 결정해도 조회는 [[샤딩 전략#주문 한 건을 옮기는 중에 전체 건수를 세면|변경 전후의 값을 섞어 읽을 수 있다]]. 같은 시점의 값이 필요하면 격리 보장도 확인한다. [[SAGA 패턴|사가]]에서는 각 단계가 커밋되면 중간 결과가 보인다. 일시적 실패는 재시도하고, 더 진행할 수 없을 때는 이미 끝난 단계를 보상한다.

### Q. 커밋하지 않은 변경도 redo에 남으면 어떻게 취소할까?
InnoDB는 redo로 미커밋 변경까지 재현할 수 있어, 일반 미완료 거래를 되돌릴 undo도 필요하다. PostgreSQL은 WAL로 복구하고 트랜잭션 상태와 행 버전으로 미커밋 결과를 숨긴다. [[WAL과 트랜잭션 로그#Q. PostgreSQL의 WAL과 InnoDB의 redo 로그는 같은 개념인가?|두 엔진의 이전 버전 보관 방식]]

### Q. 이체는 끝났는데 완료 알림만 빠질 수 있을까?
커밋 직후 알림 발행 전에 앱이 멈추면 돈만 옮겨진다. [[트랜잭셔널 아웃박스]]에서는 이체와 발행할 이벤트를 같은 DB 트랜잭션에 저장하고 별도 작업이 이벤트를 전달한다.

### Q. 롤백했는데 시퀀스 번호가 건너뛰면 원자성이 깨진 것인가?
PostgreSQL 19에서는 삽입을 롤백해도 이미 발급한 시퀀스 번호는 돌아오지 않는다. 번호가 건너뛰었다는 사실만으로 트랜잭션의 원자성이 깨졌다고 볼 수 없다. ID를 자동 생성하고 업무 키에는 유일 제약을 둔 빈 테이블로 확인했다.

```text
A 삽입      1 발급 · 저장
임시 삽입   2 발급
롤백        2번 행 취소
A 재삽입    3 발급 · 0행 삽입
B 삽입      4 발급 · 저장
```

A를 다시 삽입할 때 `ON CONFLICT DO NOTHING`을 사용했다. 삽입은 생략됐지만 같은 연결의 `currval()`은 이미 3이었다. 마지막에는 ID 1과 4만 저장돼 있다. 번호가 연속이어야 하는 업무에서는 별도 발급 절차와 취소 이력을 두고 그 직렬화 비용을 함께 고려한다. 결번이 없어도 [[분산 ID 생성#마지막 ID보다 큰 행만 읽으면 놓치는 주문|발급 순서와 커밋 순서]]는 다를 수 있다.

## 관련 개념
- [트랜잭션 격리 수준](트랜잭션%20격리%20수준.md)
- [MVCC](MVCC.md)
- [락의 종류](락의%20종류.md)

## 참고 자료

### UPDATE 결과와 오류 처리

- [PostgreSQL 19 UPDATE](https://www.postgresql.org/docs/19/sql-update.html) · [MySQL 8.4 UPDATE](https://dev.mysql.com/doc/refman/8.4/en/update.html) — 조건을 만족하는 행이 없는 UPDATE의 결과 건수.
- [PostgreSQL 19 Transactions](https://www.postgresql.org/docs/19/tutorial-transactions.html) · [Simple Query](https://www.postgresql.org/docs/19/protocol-flow.html#PROTOCOL-FLOW-MULTI-STATEMENT) — 한 요청의 트랜잭션 범위와 문장 오류 뒤 저장점 복구·외부 가시성.
- [PostgreSQL 19 프로토콜](https://www.postgresql.org/docs/19/protocol-message-formats.html) — `CommandComplete`의 명령 완료 태그.
- [InnoDB Error Handling](https://dev.mysql.com/doc/refman/8.4/en/innodb-error-handling.html) — MySQL 8.4: 문장 롤백과 전체 롤백의 구분.
- [PostgreSQL 18](https://www.postgresql.org/docs/18/transaction-iso.html) · [PostgreSQL 19](https://www.postgresql.org/docs/19/transaction-iso.html) · [MySQL 8.4 InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html) — 직렬 실행과 같은 결과를 보장하는 격리 수준, 충돌 시 대기와 재시도.
- [AWS Well-Architected 멱등성](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_prevent_interaction_failure_idempotent.html) — 응답을 못 받은 요청을 같은 토큰으로 재시도할 때의 중복 처리 방지.

### 커밋 시점의 검사와 외부 작업

- [PostgreSQL 19 SET CONSTRAINTS](https://www.postgresql.org/docs/19/sql-set-constraints.html) — 커밋 시 검사와 `IMMEDIATE` 전환 때 기존 변경 검사.
- Redis Streams [XACK](https://redis.io/docs/latest/commands/xack/) · [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) — 그룹의 미확인 항목 제거와 회수 조건.
- [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) — Spring Framework 6.2+ 전역 롤백 규칙.

### 트랜잭션 범위와 로그 동기화

- [MongoDB Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — 복제 셋·샤드 트랜잭션.
- [Cassandra Guarantees](https://cassandra.apache.org/doc/stable/cassandra/architecture/guarantees.html) — 원자성·격리 및 경량 트랜잭션.
- [InnoDB and the ACID Model](https://dev.mysql.com/doc/refman/8.4/en/mysql-acid.html) · [MySQL 8.4 redo flush 설정](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit) — redo와 바이너리 로그의 지속화, 0·1·2가 달리 보장하는 범위.
- [Write-Ahead Logging](https://www.postgresql.org/docs/18/wal-intro.html) — PostgreSQL 18: WAL과 그룹 커밋.
- [PostgreSQL 19 Sequence Manipulation Functions](https://www.postgresql.org/docs/19/functions-sequence.html) — nextval·currval·ON CONFLICT에서 번호가 남는 트랜잭션 경계.
