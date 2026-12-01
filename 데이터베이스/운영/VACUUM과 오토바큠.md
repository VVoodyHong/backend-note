---
category: "데이터베이스/운영"
tags: ["database", "postgresql", "mvcc", "vacuum", "운영"]
aliases: ["PostgreSQL VACUUM", "Autovacuum", "오토바큠"]
updated: 2026-12-01
---

# VACUUM과 오토바큠

## 핵심 정의

VACUUM은 PostgreSQL에서 더 이상 보존할 필요가 없는 행 버전을 정리하고 공간을 재사용 가능하게 만드는 유지보수 작업이다. 다중 버전 동시성 제어(Multi-Version Concurrency Control, MVCC)는 갱신·삭제 직후에도 이전 버전을 남기므로, 삭제 쿼리의 성공과 물리 공간 회수는 별개다. 오토바큠(autovacuum)은 변경량·트랜잭션 ID 나이 등을 보고 VACUUM과 통계 수집(ANALYZE)을 자동 실행한다.

VACUUM은 공간뿐 아니라 가시성 맵(visibility map)과 트랜잭션 ID 동결(freezing)도 관리한다. 가시성 맵은 인덱스 전용 스캔(index-only scan)의 힙 접근을 줄이고, 동결은 오래된 행이 트랜잭션 ID 순환(wraparound) 때문에 미래 행으로 오인되는 것을 막는다. 기본 설정·뷰·SQL은 PostgreSQL 18 기준이며, 19에서 추가된 동작은 버전을 표시한다.

## 동작 원리 / 구조

### 갱신에서 재사용까지

창고의 수량을 10에서 8로 갱신해도 이전 스냅샷으로 조회하는 거래에는 10이 보여야 한다. PostgreSQL은 갱신할 때 새 행 버전을 만들고, VACUUM은 이전 버전을 읽을 거래가 더는 없을 때 그 공간을 정리한다. 삭제도 이전 스냅샷이 볼 수 있는 버전을 남긴다.

연습용 PostgreSQL DB에 두 연결이 함께 읽을 테이블을 만든다. 두 번의 VACUUM 결과를 비교할 수 있도록 이 테이블의 오토바큠을 잠시 끈다.

```sql
CREATE TABLE vacuum_demo (id int PRIMARY KEY, quantity int NOT NULL)
WITH (autovacuum_enabled = false);
INSERT INTO vacuum_demo VALUES (1, 10);
```

PostgreSQL 18.6에서 두 연결로 확인했다. B는 자동 커밋을 쓰며 `VACUUM`은 명시적 트랜잭션 블록 밖에서 실행한다.

1. A에서 `BEGIN ISOLATION LEVEL REPEATABLE READ`로 시작해 `SELECT quantity FROM vacuum_demo`를 실행한다. 수량은 10이다.
2. B에서 `UPDATE vacuum_demo SET quantity = 8 WHERE id = 1`을 커밋하고 `VACUUM (VERBOSE) vacuum_demo`를 실행한다. 새 조회는 8을 보지만 VACUUM은 이전 버전 1개를 아직 제거할 수 없다고 출력한다.
3. A에서 같은 조회를 반복하면 여전히 10이다. A를 커밋해 스냅샷을 해제한다.
4. B에서 같은 VACUUM을 다시 실행한다. 이번에는 이전 버전 1개가 제거됐다.

4단계에서 확보한 공간은 다음 삽입·갱신에 재사용한다. 파일 끝에 빈 페이지가 모여 잘라낼 수 있으면 운영체제에도 공간을 돌려주지만, 파일 중간의 빈자리는 테이블 안에 남는다.

### 작업별 차이

| 작업 | 목적 | 운영상 경계 |
|---|---|---|
| `VACUUM` | 오래된 버전 정리·재사용·가시성·동결 | 일반 조회·DML과 병행할 수 있으나 I/O와 일부 잠금 영향을 남김 |
| `ANALYZE` | 옵티마이저용 데이터 분포 통계 수집 | dead tuple 정리나 파일 축소를 대신하지 않음 |
| `VACUUM (ANALYZE)` | 정리와 통계 수집을 함께 요청 | 명시적 트랜잭션 블록 안에서 실행할 수 없음 |
| `VACUUM FULL` | 테이블을 새 파일로 재작성해 축소 | `ACCESS EXCLUSIVE` 락과 추가 디스크 필요; 정기 작업의 기본 선택이 아님 |

오토바큠은 `VACUUM FULL`을 실행하지 않는다. 일반 VACUUM에도 파일 끝 축소 과정의 잠금이 있을 수 있어 "온라인이므로 잠금이 없다"고 해석하지 않는다.

PostgreSQL 19의 `REPACK (CONCURRENTLY)`는 테이블·인덱스를 새 파일로 만들 때 `SHARE UPDATE EXCLUSIVE` 잠금으로 일반 읽기·쓰기를 허용하고, 마지막 파일 교체에서 `ACCESS EXCLUSIVE`를 획득한다. 복사 중 변경은 논리 디코딩(logical decoding)으로 수집해 새 파일에 적용한다. 테이블·인덱스 사본과 변경분을 저장할 디스크가 필요하며, 대량 쓰기가 이어지면 마지막 적용과 잠금 시간도 늘 수 있다.

대상 테이블에는 기본 키 또는 인덱스 기반 복제 식별자(replica identity)가 필요하고, 파티션 부모·`UNLOGGED` 테이블 등에는 `CONCURRENTLY`를 적용할 수 없다. 트랜잭션 블록 밖에서 실행하며 `max_repack_replication_slots`에 여유가 있어야 한다. 재작성 시작 전에 확보한 스냅샷으로 작업 커밋 후 조회하면 테이블이 비어 보일 수 있으므로, 장기 스냅샷을 사용하는 배치·리포트와 실행 시간을 조율한다.

### 자동 실행 조건과 조절 지점

PostgreSQL 18의 UPDATE·DELETE 기반 실행 임계치는 다음과 같다. 행 수는 `pg_class.reltuples`의 추정치다.

```text
min(autovacuum_vacuum_max_threshold,
    autovacuum_vacuum_threshold
      + autovacuum_vacuum_scale_factor × 추정 행 수)
```

`autovacuum_vacuum_max_threshold=-1`이면 상한을 적용하지 않는다. INSERT 기반 임계치와 XID/MXID 나이에 따른 실행은 별도다. 따라서 갱신·삭제량이 적다는 이유만으로 VACUUM이 필요 없다고 판단하지 않는다.

큰 테이블은 전역 scale factor만 낮추기보다 해당 테이블의 변경량·정리 시간을 보고 저장 매개변수를 조정한다. 임계치를 넘었다고 즉시 시작되는 것은 아니다. worker 여유와 다른 테이블 작업을 함께 확인한다. PostgreSQL 18에서 `autovacuum_max_workers`를 `autovacuum_worker_slots`보다 높여도 실제 worker 수는 슬롯 수를 넘지 못한다.

PostgreSQL 19는 동결 필요성 및 변경량 등을 점수화해 같은 DB 안의 작업 우선순위를 정한다. `pg_stat_autovacuum_scores`로 현재 DB의 테이블별 점수를 확인한다. `autovacuum_max_parallel_workers`는 개별 autovacuum 작업의 인덱스 정리 단계에 사용할 병렬 워커 상한이며 기본값은 0이다. 여러 테이블을 동시에 처리하는 `autovacuum_max_workers`와 목적이 다르다. 실제 병렬도는 지원 인덱스와 병렬 워커 여유에 달려 있으므로 정체 단계와 I/O부터 확인한다.

## 실무 관점

### 먼저 볼 지표

```sql
-- 현재 DB에서 정리 지연 후보 찾기. n_dead_tup은 정확한 실측 건수가 아니다.
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       autovacuum_count, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;

-- 현재 DB에서 실행 중인 VACUUM 단계. heap 스캔 비율은 전체 완료율이 아니다.
SELECT pid, relid::regclass AS relation, phase,
       heap_blks_total, heap_blks_scanned, heap_blks_vacuumed,
       index_vacuum_count
FROM pg_stat_progress_vacuum
WHERE datname = current_database();

-- 데이터베이스별 가장 오래된 미동결 XID의 나이
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;
```

`pg_stat_progress_vacuum`은 다른 DB의 작업도 보여줄 수 있다. `relid::regclass`는 현재 DB의 카탈로그에서 이름을 해석하므로 예제는 현재 DB로 제한했다. 클러스터 전체를 볼 때는 `datname`·`relid`를 함께 표시하고 각 DB에서 테이블 이름을 확인한다.

- **정리가 안 되는 원인부터 확인한다.** 오래 열린 트랜잭션, 오래된 `backend_xmin`, prepared transaction, 복제 슬롯의 `xmin`/`catalog_xmin`을 조사한다. worker를 늘려도 보존 경계를 넘어서 삭제하지 못한다.
- **실행 횟수와 정리 결과를 함께 본다.** 오래된 스냅샷이 열려 있으면 `autovacuum_count`가 늘어도 지울 수 없는 행 버전과 all-visible이 해제된 페이지가 남을 수 있다. PostgreSQL 19에서 `pg_visibility` 확장의 `pg_visibility_map_summary()`로 가시성 지도를 확인하고, 같은 조회의 `EXPLAIN (ANALYZE, BUFFERS)`에서 `Heap Fetches` 변화를 본다. [[커버링 인덱스|Index Only Scan]]의 힙 조회 생략 기준은 all-visible 비트다. all-frozen은 동결 상태를 나타낸다.
- **테이블 팽창과 WAL 보존을 구분한다.** 슬롯의 `xmin`/`catalog_xmin`은 행·카탈로그 정리에, `restart_lsn`은 필요한 WAL 보존에 관련된다. CDC 소비 중단으로 WAL이 쌓였다고 VACUUM FULL을 실행해도 WAL 보존 원인은 해결되지 않는다.
- **XID 나이와 증가 속도를 함께 감시한다.** 트랜잭션 ID 나이는 날짜가 아니라 트랜잭션 수다. 정리 실패가 누적되면 쓰기용 XID 할당이 차단될 수 있다. 오래된 트랜잭션·슬롯을 해소하고 일반 VACUUM으로 복구하는 공식 절차를 따른다.
- **파티션 부모 통계를 챙긴다.** 오토바큠은 각 파티션을 처리하지만 파티션 부모에 자동 ANALYZE를 수행하지 않는다. 파티션 추가·대량 적재로 분포가 바뀌면 부모의 통계 수집도 계획한다.
- **정리 속도와 서비스 지연을 함께 측정한다.** 실행 빈도, cost delay/limit, worker 수를 바꿀 때 I/O·지연·dead tuple 추세를 비교한다. 임계치만 낮춰 이미 가득 찬 worker 대기를 해결하려 하지 않는다.

## 심화 Q&A

### Q. 원본 DB에 장기 조회가 없는데도 오래된 행 버전이 남는다면?
A. 복제본의 조회가 `hot_standby_feedback`으로 보존 경계를 원본에 전달하는지 확인한다. PostgreSQL 18의 `pg_stat_replication.backend_xmin`은 복제본이 보고한 xmin 경계다. 원본에서 다음 값을 보면 해당 경계를 오래 유지하는 복제 연결을 찾는 데 도움이 된다.

```sql
SELECT pid, application_name, state, backend_xmin,
       age(backend_xmin) AS xmin_age
FROM pg_stat_replication
WHERE backend_xmin IS NOT NULL
ORDER BY age(backend_xmin) DESC;
```

이 값은 경과 시간이 아닌 트랜잭션 ID 나이다. 값이 크면 로컬 세션, 준비된 트랜잭션(prepared transaction), 복제 슬롯도 함께 확인한다. 다른 세션의 전체 통계에는 superuser 또는 `pg_read_all_stats` 권한이 필요할 수 있다.

피드백을 끄면 복제본의 조회가 취소될 수 있다. 우선 장기 조회의 용도와 제한 시간을 확인하고 정리 추세를 본다. [[읽기와 쓰기 분리#Q. PostgreSQL 복제본의 조회가 제한 시간보다 훨씬 빨리 취소되는 이유는?]]

### Q. VACUUM을 실행했는데 디스크 사용량이 그대로인 이유는?
A. 일반 VACUUM이 정리한 공간은 주로 파일 내부에서 다음 쓰기에 재사용된다. 실제 축소가 필요하면 `VACUUM FULL`과 PostgreSQL 19의 `REPACK`에서 잠금·추가 공간·재증가 가능성을 비교한다. 곧 다시 채워질 테이블을 매번 축소하면 재확장 비용을 반복한다.

### Q. dead tuple이 적어도 VACUUM이 필요한 이유는?
A. 오래 유지되는 행의 XID/MXID 동결과 가시성 맵 관리가 필요하다. INSERT 위주 테이블도 이 대상이다. `n_dead_tup` 하나를 근거로 오토바큠을 끄면 정리 대상이 없어 보이는 테이블에서 wraparound 방지 작업이 뒤늦게 커질 수 있다.

### Q. 장기 트랜잭션을 종료하면 즉시 모든 공간을 회수하는가?
A. 종료가 보존 경계를 앞으로 움직일 수는 있지만, 다른 세션·prepared transaction·복제 슬롯의 요구가 남을 수 있다. 이후 VACUUM이 처리해야 하며, 반환한 공간도 우선 내부 재사용 대상이다. 세션 종료와 슬롯 삭제는 업무·복제 영향까지 확인한 뒤 결정한다.

### Q. autovacuum을 꺼도 실행되는 작업은 무엇인가?
A. PostgreSQL 18은 ID 순환 방지를 위해 필요한 autovacuum을 일반 autovacuum 비활성화 상태에서도 실행한다. 이 보호 장치가 모든 차단 원인이나 I/O 부족을 해결해 주지는 않는다. 강제 작업에 기대기보다 나이와 정리 추세를 관리한다.

### Q. `heap_blks_scanned / heap_blks_total`이 100%면 끝났는가?
A. 힙 스캔 뒤에도 인덱스 정리·힙 정리·파일 끝 축소·마무리 단계가 남을 수 있다. 가시성 맵으로 건너뛴 페이지도 스캔 카운터에 포함된다. `phase`와 인덱스 작업을 함께 보고 완료 시간을 단순 비례 계산하지 않는다. PostgreSQL 18의 `VACUUM FULL`은 `pg_stat_progress_cluster`에서 확인한다. 19에서는 `pg_stat_progress_repack`이 REPACK·CLUSTER·VACUUM FULL을 보고하며 기존 뷰도 호환성 목적으로 남아 있다.

## 관련 개념
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)
- [커버링 인덱스](../쿼리%20성능%20최적화/커버링%20인덱스.md)
- [실행 계획 읽는 법](../관계형%20DB%20기초/실행%20계획%20읽는%20법.md)
- [WAL과 트랜잭션 로그](../저장%20엔진과%20로그/WAL과%20트랜잭션%20로그.md)
- [Kafka Connect](../../메시지%20큐/Kafka/Kafka%20Connect.md)
- [백업과 복구 전략](백업과%20복구%20전략.md)

## 참고 자료

- [Routine Vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) — PostgreSQL 18: 공간 재사용, VM·동결, 장기 보존 경계, 파티션 부모 ANALYZE.
- [VACUUM](https://www.postgresql.org/docs/18/sql-vacuum.html) — PostgreSQL 18: FULL·ANALYZE 옵션, 잠금, 트랜잭션 블록 제한.
- [Vacuuming Configuration](https://www.postgresql.org/docs/18/runtime-config-vacuum.html) — PostgreSQL 18: 실행 임계치·worker slots·비용 조절.
- [PostgreSQL 18 Statistics Views](https://www.postgresql.org/docs/18/monitoring-stats.html) — 테이블의 추정 행 수와 자동 VACUUM 횟수, 복제본 피드백과 통계 접근 권한.
- [Progress Reporting](https://www.postgresql.org/docs/18/progress-reporting.html#VACUUM-PROGRESS-REPORTING) — PostgreSQL 18: VACUUM 단계와 카운터의 해석.
- [PostgreSQL 19 REPACK Progress Reporting](https://www.postgresql.org/docs/19/progress-reporting.html#REPACK-PROGRESS-REPORTING) — REPACK·CLUSTER·VACUUM FULL의 진행 뷰와 기존 뷰 호환 범위.
- [Replication Slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) — PostgreSQL 18: `xmin`, `catalog_xmin`, `restart_lsn`의 보존 대상 차이.
- [Object Identifier Types](https://www.postgresql.org/docs/18/datatype-oid.html) — PostgreSQL 18: `regclass`의 `pg_class` 이름 해석과 DB별 관측 범위.
- [PostgreSQL 19 REPACK](https://www.postgresql.org/docs/19/sql-repack.html) — CONCURRENTLY의 잠금·복제 식별자·슬롯·디스크 요구, 이전 스냅샷의 가시성 예외.
- [PostgreSQL 19 Routine Vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html) — 24.1.4절의 가시성 지도, 점수 기반 순서와 `pg_stat_autovacuum_scores`, 인덱스 단계 병렬 처리 조건.
- [PostgreSQL 19 pg_visibility](https://www.postgresql.org/docs/19/pgvisibility.html) — `pg_visibility_map_summary`의 all-visible 및 all-frozen 페이지 수.
- [PostgreSQL 19 Vacuuming Configuration](https://www.postgresql.org/docs/19/runtime-config-vacuum.html) — 작업별 병렬 워커 상한과 기본 비활성화.
- [PostgreSQL 18 hot_standby_feedback](https://www.postgresql.org/docs/18/runtime-config-replication.html#GUC-HOT-STANDBY-FEEDBACK) — 원본 정리 지연과 복제본 cleanup 충돌의 관계.
