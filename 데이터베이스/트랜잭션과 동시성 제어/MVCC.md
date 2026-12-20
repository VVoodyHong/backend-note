---
category: "데이터베이스/트랜잭션과 동시성 제어"
tags: ["database", "mvcc", "동시성제어", "transaction", "스냅샷격리"]
aliases: ["Multi-Version Concurrency Control", "다중 버전 동시성 제어"]
updated: 2026-12-20
---

# MVCC

## 핵심 정의
MVCC(Multi-Version Concurrency Control, 다중 버전 동시성 제어)는 같은 행의 여러 버전 중 현재 조회에 보일 버전을 고르는 기법이다. 조회에 어느 트랜잭션의 변경까지 반영할지 정하는 기준을 **스냅샷**(snapshot)이라고 한다.

PostgreSQL 19와 MySQL 8.4 InnoDB에서 T1은 `REPEATABLE READ`로 계좌 잔액 100을 먼저 읽었다. 다른 거래가 80을 커밋하면 T1은 언제부터 80을 볼까?

```mermaid
sequenceDiagram
    accTitle: 같은 계좌에서 이전 잔액 100과 새 잔액 80이 보이는 시점
    accDescr: T1이 첫 일반 조회에서 잔액 100의 스냅샷을 확정한 뒤 T2가 80을 커밋한다. T1은 같은 REPEATABLE READ 트랜잭션에서 100을 다시 읽고, 새 트랜잭션에서 80을 읽는다.
    participant T1 as 조회 T1
    participant R as 잔액 행
    participant T2 as 갱신 T2
    T1->>R: 첫 SELECT
    R-->>T1: 100 · 스냅샷 확정
    T2->>R: 80으로 갱신하고 커밋
    T1->>R: 같은 트랜잭션에서 SELECT
    R-->>T1: 100
    T1->>R: 새 트랜잭션에서 SELECT
    R-->>T1: 80
```

첫 일반 조회에서 정한 스냅샷이 유지돼 같은 거래의 두 번째 조회는 여전히 100이다. 거래를 끝내고 새로 읽으면 80이 보인다. [[#첫 조회가 계좌와 무관한 SELECT 1이라면|계좌를 읽기 전 다른 SELECT를 실행한 경우]]에는 스냅샷이 정해지는 시점을 확인한다. Oracle 등에서도 MVCC를 쓴다. 일반 조회의 대기를 줄이지만, 같은 행에 대한 동시 쓰기나 잠금 조회는 여전히 대기할 수 있다.

## 동작 원리 / 구조

DBMS마다 버전을 저장하는 위치가 다르다.

- **PostgreSQL**의 힙에는 여러 행 버전(튜플)이 남는다. 갱신할 때 새 튜플을 만들고, 삭제할 때는 기존 튜플에 삭제 정보를 남긴다. `xmin`은 생성한 트랜잭션 ID다. `xmax`에는 갱신이나 삭제 외에 행 잠금 정보도 담길 수 있다. 더 이상 필요한 스냅샷이 없는 버전은 `VACUUM` 등으로 정리한다.
- **MySQL InnoDB**는 최신 행에서 시작해 undo 로그를 거슬러 올라가 필요한 이전 버전을 재구성한다. 최신 잔액이 80이어도 첫 조회 시점의 100을 돌려줄 수 있다.

스냅샷 가시성(visibility)은 단순히 `생성 ID ≤ 내 ID`로 정해지지 않는다. 생성·삭제 트랜잭션의 커밋 여부, 스냅샷 당시 활성 트랜잭션 집합, 자신의 변경 등을 함께 판단한다. 나보다 먼저 시작했어도 스냅샷 당시 미커밋인 변경은 보이지 않을 수 있다.

### 첫 조회가 계좌와 무관한 SELECT 1이라면

앞의 그림에서 T1이 먼저 실행한 문장만 바꿔 보자. 매번 잔액 100에서 T1이 `REPEATABLE READ`로 시작한다. T2가 잔액 80을 커밋한 뒤 T1이 일반 `SELECT`로 잔액을 조회했다.

| T2의 커밋 전에 T1이 한 일 | PostgreSQL 19.0 | MySQL 8.4.13 InnoDB |
|---|---:|---:|
| 트랜잭션 시작만 | 80 | 80 |
| `SELECT 1` 실행 | **100** | **80** |
| 계좌의 잔액 조회 | 100 | 100 |
| 다른 테이블의 이벤트 7 일반 조회 | 100 | 100 |
| 이벤트 7만 `FOR UPDATE`로 조회 | 100 | 80 |

PostgreSQL 19.0에서는 테이블에 접근하지 않는 `SELECT 1`도 스냅샷을 고정했다. [[트랜잭션 격리 수준#제품별 기본값과 적용 범위|SHOW transaction_isolation]]으로 `repeatable read`만 확인한 경우에는 아직 시점이 고정되지 않아 80이 보였다.

InnoDB는 첫 일관된 읽기(consistent read)에서 시점을 고정한다. 테이블을 읽지 않는 `SELECT 1`은 그 시점을 정하지 않았다.

마지막 두 행은 같은 이벤트 한 건을 읽었다. InnoDB에서 다른 테이블을 **일반 조회**한 스냅샷은 계좌를 읽을 때도 이어진다. 반면 이벤트에 **잠금 조회**만 했다면 T2가 80을 커밋한 뒤의 계좌 조회가 첫 일관된 읽기가 된다.

InnoDB에서 T1의 시작 문장만 `START TRANSACTION WITH CONSISTENT SNAPSHOT`으로 바꿨다. T1은 T2가 커밋한 뒤에야 계좌를 처음 조회해도 100을 읽었다. `READ COMMITTED`의 일반 조회는 두 DB 모두 문장마다 새 스냅샷을 얻는다.

## 실무 관점
- **어디서 기다리는지 본다.** 일반 조회는 이전 버전을 읽을 수 있어도 테이블 잠금이나 입출력을 기다릴 수 있다. `FOR UPDATE`와 갱신은 행 잠금 때문에 대기할 수 있다.
- **보존해야 할 버전을 확인한다.** PostgreSQL `pg_stat_activity`의 `idle in transaction`은 열린 트랜잭션이 다음 명령을 기다리는 상태다. 경과 시간과 함께 `backend_xmin`(스냅샷 보존 경계)과 `backend_xid`(할당된 트랜잭션 ID)를 본다. InnoDB에서는 이전 버전을 읽는 거래가 오래 남으면 undo 정리가 늦어질 수 있다.
- **조회와 갱신을 구분한다.** 처음 읽은 100에서 10을 빼 90으로 덮어쓰면 다른 거래가 커밋한 80을 잃을 수 있다. [[트랜잭션 격리 수준#Q. `REPEATABLE READ`인데도 재고 차감이 사라질 수 있을까?|갱신 손실과 충돌 처리]]에서 조건부 갱신과 재시도 범위를 비교한다.
- **집계 기준을 맞춘다.** 대시보드의 `COUNT(*)`가 다르면 같은 필터와 스냅샷인지, 어느 복제본에서 읽었는지 확인한다.

### 같은 유휴 상태인데 정리 결과가 다른 이유

PostgreSQL 19에서 A가 수량 10을 일반 SELECT로 읽고 트랜잭션을 열어 뒀다. B는 8로 갱신해 커밋한 뒤 `VACUUM (VERBOSE)`를 실행했다. A는 읽기만 했고 다른 장기 트랜잭션이나 복제 슬롯은 없었다. 다음은 문장 사이의 `backend_xmin`과 VACUUM 뒤 A가 다시 읽은 수량이다.

| A의 격리 수준 | 보존 경계 | 다시 읽은 수량 |
|---|---|---|
| READ COMMITTED | `NULL` | 8. 이전 버전을 보존할 필요가 없었다. |
| REPEATABLE READ | 스냅샷의 경계가 남음 | 10. 제거할 수 없는 이전 버전이 1개였다. |

두 경우 모두 A는 `idle in transaction`이었고 `backend_xid`는 `NULL`이었다. 같은 상태 이름이라도 첫 조회에서 만든 스냅샷을 **다음 문장까지 보존하는지**가 다르다. [[VACUUM과 오토바큠#갱신에서 재사용까지|A가 종료된 뒤 같은 VACUUM을 다시 실행한 결과]]

### 스냅샷이 있어도 DDL 이전 내용을 읽지 못하는 경우

PostgreSQL 19.0에서 행을 지우는 `DELETE`와 테이블을 통째로 비우는 `TRUNCATE`를 비교했다. 시작할 때 계좌 42의 잔액은 100이다. A는 `REPEATABLE READ`로 시작하고 첫 문장을 실행한다. B는 한 트랜잭션에서 계좌를 모두 비우고 `(42, 80)`을 넣어 커밋하려 한다.

| A의 첫 문장 | B의 삭제 방식 | A가 다시 조회한 결과 |
|---|---|---|
| `SELECT 1` | `DELETE` | 잔액 100 |
| `SELECT 1` | `TRUNCATE` | **0행** |
| 계좌 조회 | `TRUNCATE` | B가 잠금 대기, A는 100 |

앞의 두 경우에는 B가 커밋한 뒤 A가 처음 계좌를 읽었다. `DELETE`는 A가 볼 수 있는 이전 버전을 남긴다. `TRUNCATE`는 이전 데이터를 비우고, B가 다시 넣은 행은 A의 스냅샷보다 늦다. 둘 다 A를 끝내고 새로 조회하면 80이 보였다.

마지막 경우에는 A의 계좌 조회가 `ACCESS SHARE` 잠금을 잡았다. B의 `TRUNCATE`가 필요한 `ACCESS EXCLUSIVE`와 충돌한다. B의 `lock_timeout`을 100ms로 두자 `55P03`이 발생했다. B는 새 행을 넣지 못하고 롤백했다.

PostgreSQL 18·19에서 테이블을 재작성하는 일부 `ALTER TABLE`도 이전 스냅샷에 빈 테이블을 보일 수 있다. 19의 `REPACK (CONCURRENTLY)`도 재작성 중 읽기·쓰기를 허용하지만 같은 가시성 예외가 있다. 장기 리포트와 [[VACUUM과 오토바큠#작업별 차이|재작성 작업]]의 시점이 겹치는지 확인한다.

## 심화 Q&A

### Q. 이전 버전은 PostgreSQL에서 언제 치울 수 있을까?
어느 스냅샷에도 더는 필요하지 않은 버전의 공간을 재사용할 수 있다. 페이지 안에서 일부 버전을 정리해도 `VACUUM`은 [[VACUUM과 오토바큠#갱신에서 재사용까지|사용하지 않는 공간을 회수]]하고 오래된 트랜잭션 ID의 순환에 대비해 행을 동결한다.

### Q. MySQL InnoDB는 undo log 체인이 길어지면 왜 성능이 나빠지는가?
같은 계좌가 100 → 80 → 60으로 바뀌었다면 첫 시점의 100을 읽는 거래는 60에서 80을 거쳐 100까지 복원해야 한다. 오래된 스냅샷이 남고 그 계좌의 갱신이 반복될수록 조회 비용과 필요한 undo 공간이 늘 수 있다.

`information_schema.INNODB_TRX`에서 오래 열린 거래를 찾는다. `History list length`는 서버에서 정리(purge)를 기다리는 이력을 보여 준다. 이 값만으로 한 계좌의 버전이 몇 개 남았는지는 알 수 없다.

### Q. MVCC를 쓰는 DB에서도 데드락(deadlock)이 발생할 수 있는가?
`SELECT … FOR UPDATE`로 서로 다른 행을 잠근 뒤 상대의 행을 기다리면 교착이 생긴다. MVCC로 이전 버전을 읽을 수 있어도 잠금 조회끼리의 충돌은 남는다. InnoDB에서는 [[락의 종류#Q. 잠금 대기 시간이 끝난 뒤 커밋하면 주문은 남을까?|교착과 대기 시간 초과의 롤백 범위]]도 다르다.

### Q. MVCC에서 쓰기 잠금을 쓰면 2PL일까?
배타 잠금을 하나 썼다는 사실만으로 [[락의 종류#언제 충돌을 확인하는가|2단계 잠금(two-phase locking, 2PL)]]을 따른다고 볼 수 없다. 트랜잭션이 잠금을 **풀기 시작한 뒤 새 잠금을 얻지 않는지** 확인한다. InnoDB에서는 같은 행도 일반 조회와 `FOR UPDATE`가 읽는 버전과 잠금 범위가 달라질 수 있다.

### Q. PostgreSQL의 MVCC 방식은 인덱스에도 영향을 주는가?
UPDATE가 새 튜플 버전을 만들면 그 버전을 가리키는 인덱스 항목도 늘어날 수 있다. PostgreSQL의 힙 전용 튜플(Heap-Only Tuple, HOT) 갱신은 같은 페이지의 이전·새 버전을 연결해 인덱스 쓰기를 줄인다.

같은 페이지에 여유가 있고 갱신 열을 일반 인덱스가 참조하지 않아야 한다. PostgreSQL 19의 BRIN 같은 요약 인덱스는 예외다. B-tree의 [[커버링 인덱스#INCLUDE가 쓰기에 주는 비용|반환용 열을 갱신할 때]]와 비교한다.

### Q. 낙관적 락(optimistic lock)은 MVCC와 같은 개념인가?
MVCC는 **어떤 버전을 읽는지**, 낙관적 락은 **그 버전을 바탕으로 아직 수정해도 되는지**를 다룬다. 계좌 잔액 100, 버전 3을 T1이 읽고 T2가 80, 버전 4를 커밋해도 앞의 `REPEATABLE READ`에서 T1은 100을 읽는다.

같은 화면에서 온 수정 요청을 새 트랜잭션에서 처리해 보자. 계좌 ID와 함께 `WHERE`에 `version = 3`을 넣자 PostgreSQL 19와 MySQL 8.4.13에서 모두 0행을 갱신했다. [[락의 종류#Q. 같은 가격을 저장해도 버전을 올려야 할까?|가격이 같아도 버전을 올리는 이유]]도 같은 원리다.

## 관련 개념
- [VACUUM과 오토바큠](../운영/VACUUM과%20오토바큠.md)
- [트랜잭션 격리 수준](트랜잭션%20격리%20수준.md)
- [ACID](ACID.md)
- [락의 종류](락의%20종류.md)

## 참고 자료

### 스냅샷을 정하는 시점

- [PostgreSQL 19 pg_stat_activity](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) · [Transaction Isolation](https://www.postgresql.org/docs/19/transaction-iso.html) — 세션 상태, backend_xid·backend_xmin, RC 문장 스냅샷과 RR 트랜잭션 스냅샷.
- [PostgreSQL 19 SET TRANSACTION](https://www.postgresql.org/docs/19/sql-set-transaction.html) — `REPEATABLE READ`에서 첫 조회와 데이터 변경 문장이 정하는 스냅샷.
- [MySQL 8.4 START TRANSACTION](https://dev.mysql.com/doc/refman/8.4/en/commit.html) — `WITH CONSISTENT SNAPSHOT`의 적용 엔진과 격리 수준.
- [Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html) — MySQL 8.4: read view와 locking read 구분.

### 재작성과 테이블 잠금

- [PostgreSQL 18 MVCC Caveats](https://www.postgresql.org/docs/18/mvcc-caveats.html) — TRUNCATE·테이블 재작성 DDL의 가시성 예외와 ACCESS SHARE 조건.
- [PostgreSQL 19 MVCC Caveats](https://www.postgresql.org/docs/19/mvcc-caveats.html) — `REPACK (CONCURRENTLY)`의 재작성 전 스냅샷 가시성 예외.
- [PostgreSQL 19 TRUNCATE](https://www.postgresql.org/docs/19/sql-truncate.html) · [오류 코드](https://www.postgresql.org/docs/19/errcodes-appendix.html) — 테이블 잠금과 `55P03`의 의미.
- [PostgreSQL 18 TRUNCATE](https://www.postgresql.org/docs/18/sql-truncate.html) — ACCESS EXCLUSIVE 잠금·MVCC 비안전성·트랜잭션 롤백 가능성의 구분.

### 버전 회수와 쓰기 충돌

- [System Columns](https://www.postgresql.org/docs/18/ddl-system-columns.html) — PostgreSQL 18: xmin/xmax와 튜플 버전.
- [Routine Vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) — PostgreSQL 18: dead tuple 회수·freeze.
- [PostgreSQL 19 Heap-Only Tuples](https://www.postgresql.org/docs/19/storage-hot.html) — HOT 조건과 BRIN 예외.
- [InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html) — MySQL 8.4: undo 이전 버전 및 purge.
- [MySQL 8.4 Deadlock Detection](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-detection.html) — 감지 시 희생 트랜잭션 롤백과 비활성화 시 잠금 대기 시간초과.
- [Hibernate Optimistic Locking](https://docs.hibernate.org/orm/7.1/userguide/html_single/#locking-optimistic) — Hibernate ORM 7.1에서 `@Version`으로 엔티티의 수정 충돌을 검사하는 방식.
