---
category: "데이터베이스/운영"
tags: ["database", "postgresql", "mvcc", "vacuum", "operations"]
aliases: ["PostgreSQL VACUUM", "Autovacuum", "오토바큠"]
updated: 2026-12-20
---

# VACUUM과 오토바큠

## 핵심 정의

PostgreSQL의 VACUUM은 더 이상 필요 없는 행 버전을 정리해 그 공간을 다시 쓸 수 있게 한다. 다중 버전 동시성 제어(Multi-Version Concurrency Control, MVCC)는 갱신·삭제 직후에도 이전 버전을 남기므로, [[#Q. VACUUM을 실행했는데 디스크 사용량이 그대로인 이유는?|같은 수의 행을 지워도 파일 크기는 다를 수 있다]]. 오토바큠(autovacuum)은 변경량·트랜잭션 ID 나이 등을 보고 VACUUM과 통계 수집(ANALYZE)을 자동 실행한다.

## 동작 원리 / 구조

### 갱신에서 재사용까지

재고가 한 행뿐인데 `VACUUM (VERBOSE)`이 두 개를 남겼다고 보고할 수 있을까? PostgreSQL 19.0에서 연결 A가 수량 10을 읽은 뒤 B가 8로 바꿔 커밋했다. B가 실행한 두 번의 VACUUM에서 `tuples` 줄과 각 연결의 조회 결과를 비교한다.

| 실행 시점 | A / B가 읽은 수량 | 제거한 버전 | 남은 버전 |
|---|---|---:|---:|
| A가 이전 스냅샷을 유지 | 10 / 8 | 0 | 2 |
| A가 커밋하고 새로 조회 | 8 / 8 | 1 | 1 |

첫 결과의 `2 remain`은 재고 한 행의 두 버전을 센 값이다. 새 조회는 8을 보지만 A에는 10이 필요하다. 이때 10에 해당하는 버전은 `dead but not yet removable`에 잡힌다.

연습용 PostgreSQL DB에 두 연결이 함께 읽을 테이블을 만든다. 두 번의 VACUUM 결과를 비교할 수 있도록 이 테이블의 오토바큠을 잠시 끈다. 아래 두 문장을 실행하고 커밋한 뒤, 같은 DB에 연결한 A와 B에서 실습을 시작한다.

```sql
CREATE TABLE vacuum_demo (id int PRIMARY KEY, quantity int NOT NULL)
WITH (autovacuum_enabled = false);
INSERT INTO vacuum_demo VALUES (1, 10);
```

B는 자동 커밋을 쓰며 `VACUUM`은 명시적 트랜잭션 블록 밖에서 실행한다.

1. A에서 `BEGIN ISOLATION LEVEL REPEATABLE READ`로 시작해 `SELECT quantity FROM vacuum_demo`를 실행한다. 수량은 10이다.
2. B에서 `UPDATE vacuum_demo SET quantity = 8 WHERE id = 1`을 커밋하고 `VACUUM (VERBOSE) vacuum_demo`를 실행한다. 새 조회는 8을 본다.
3. A에서 같은 조회를 반복하면 여전히 10이다. A를 커밋해 스냅샷을 해제한다.
4. B에서 같은 VACUUM을 다시 실행한다. A와 B에서 수량을 다시 읽고 표와 비교한다. 2단계와 4단계의 `VACUUM (VERBOSE)` 출력에서 `visibility map` 줄도 비교한다.

`pg_visibility` 확장이 설치돼 있고 조회 권한이 있다면 B에서 각 VACUUM 직후 아래 쿼리로도 표시된 페이지 수를 확인할 수 있다.

```sql
SELECT * FROM pg_visibility_map_summary('vacuum_demo');
```

실습을 마치면 연습용 테이블을 삭제하거나 `ALTER TABLE vacuum_demo RESET (autovacuum_enabled)`로 설정을 되돌린다. 4단계에서 확보한 공간은 다음 삽입·갱신에 재사용한다. 파일 끝에 빈 페이지가 모여 잘라낼 수 있으면 운영체제에도 공간을 돌려주지만, 파일 중간의 빈자리는 테이블 안에 남는다.

### 작업별 차이

[[#갱신에서 재사용까지|재고 행을 갱신한 예]]에서 첫 VACUUM 뒤에 A는 10, B는 8을 읽었다. 가시성 맵(visibility map)에서 모든 거래에 보이는 행만 담았다고 표시된 페이지(`all-visible`)는 0개였다.

A가 커밋하고 나면 두 연결 모두 새 조회에서 8을 읽는다. 이때도 표시는 0개였다. **두 번째 VACUUM 뒤** 1개로 바뀌었다. 인덱스 전용 스캔(index-only scan)은 이 표시가 있으면 가시성을 확인하려고 테이블 본체(힙)를 다시 읽지 않아도 된다. PostgreSQL 19부터는 조건을 만족한 페이지에 [[페이징 최적화#커버링 인덱스 + 지연 조인(Deferred Join) 패턴|조회 도중 표시가 생기기도 한다]].

VACUUM은 오래된 행의 트랜잭션 ID(XID)를 동결(freezing)하기도 한다. ID가 한 바퀴 돌아 오래된 행이 미래의 행으로 보이는 현상(wraparound)을 막기 위해서다. 아래 설정·뷰·SQL은 PostgreSQL 18 기준이며, 19에서 추가된 동작에는 버전을 표시한다.

| 작업 | 목적 | 운영상 경계 |
|---|---|---|
| `VACUUM` | 오래된 버전 정리·재사용·가시성·동결 | 일반 조회와 행 변경 중에도 실행 가능. 입출력과 잠금에 영향 |
| `ANALYZE` | 옵티마이저용 데이터 분포 통계 수집 | dead tuple 정리나 파일 축소를 대신하지 않음 |
| `VACUUM (ANALYZE)` | 정리와 통계 수집을 함께 요청 | 명시적 트랜잭션 블록 안에서 실행할 수 없음 |
| `VACUUM FULL` | 테이블을 새 파일로 재작성해 축소 | `ACCESS EXCLUSIVE` 락과 추가 디스크 필요 |

오토바큠은 `VACUUM FULL`을 실행하지 않는다. 일반 VACUUM에도 파일 끝 축소 과정의 잠금이 있을 수 있어 "온라인이므로 잠금이 없다"고 해석하지 않는다.

PostgreSQL 19에서 `REPACK (CONCURRENTLY)`를 실행하려면 대상 테이블에 기본 키 또는 인덱스 기반 복제 식별자(replica identity)가 있어야 한다. 파티션 부모나 `UNLOGGED` 테이블 등에는 `CONCURRENTLY`를 적용할 수 없다. 트랜잭션 블록 밖에서 실행하며 `max_repack_replication_slots`에 여유가 필요하다.

1. **복사 중**에는 `SHARE UPDATE EXCLUSIVE` 잠금으로 일반 읽기·쓰기를 허용한다. 테이블과 인덱스를 새 파일에 복사하면서 논리 디코딩(logical decoding)으로 변경분을 모아 반영한다. 사본과 변경분을 모두 저장할 디스크가 필요하다.
2. **파일 교체 시**에는 `ACCESS EXCLUSIVE` 잠금을 얻는다. 대량 쓰기가 이어지면 마지막 변경분을 반영하는 시간과 잠금 시간이 늘 수 있다.

배치가 재작성 전에 스냅샷을 확보하고 작업 커밋 후 그 스냅샷으로 조회하면 테이블이 비어 보일 수 있다. 스냅샷을 오래 유지하는 배치·리포트와 실행 시간을 조율한다.

### 자동 실행 조건과 조절 지점

PostgreSQL 18에서 `UPDATE`·`DELETE`에 따른 정리 기준은 **기준 건수 + 비율 × 추정 행 수**다. 기준 건수는 `autovacuum_vacuum_threshold`, 비율은 `autovacuum_vacuum_scale_factor`, 추정 행 수는 `pg_class.reltuples`에서 가져온다.

계산값이 상한(`autovacuum_vacuum_max_threshold`)보다 크면 상한을 쓴다. 상한 설정이 `-1`이면 제한하지 않는다. 아래는 기준 건수가 50이고 상한에 닿지 않는 예다.

```text
1만 행
50 + 0.2 × 10,000 = 2,050

1천만 행
50 + 0.2  × 10,000,000 = 2,000,050
50 + 0.01 × 10,000,000 =   100,050
```

큰 테이블의 비율만 0.01로 낮추면 임계치가 2,000,050건에서 100,050건으로 줄어든다. 갱신·삭제로 더 이상 쓰지 않는 행 버전 수가 이 임계치를 **넘으면** 자동 정리 대상이 된다. `INSERT`에 따른 임계치와 XID·다중 트랜잭션 ID(multixact ID, MXID)의 나이에 따른 실행은 별도다.

큰 테이블은 전역 scale factor만 낮추기보다 해당 테이블의 변경량·정리 시간을 보고 저장 매개변수를 조정한다. 임계치를 넘었다고 즉시 시작되는 것은 아니다. worker 여유와 다른 테이블 작업을 함께 확인한다. PostgreSQL 18에서 `autovacuum_max_workers`를 `autovacuum_worker_slots`보다 높여도 실제 worker 수는 슬롯 수를 넘지 못한다.

PostgreSQL 19는 동결 필요성, 변경량 등을 점수로 매겨 같은 DB 안에서 우선순위를 정한다. 이때 두 설정의 적용 단위가 다르다.

- `autovacuum_max_workers`는 여러 테이블에 투입할 오토바큠 워커 수를 제한한다.
- `autovacuum_max_parallel_workers`는 한 작업의 인덱스 정리에 쓸 병렬 워커 수를 제한한다. 기본값은 0이다. 병렬 처리를 지원하는 인덱스가 있고 여유 워커가 있어야 한다.

#### 임계치에 정확히 도달한 테이블은 정리 대상일까?

PostgreSQL 19.0의 별도 연습용 DB에서 10행짜리 표의 정리 기준 건수를 2, 비율을 0으로 정했다. 다른 실행 조건은 충족하지 않았고, 자동 정리가 시작되기 전에 `pg_stat_autovacuum_scores`의 현재 판정을 읽었다. 갱신·삭제 점수의 가중치는 1이다.

| 삭제된 행 | `vacuum_score` | `do_vacuum` |
|---|---:|---|
| 2건 | 1.0 | `false` |
| 3건 | 1.5 | `true` |
| 같은 3건, 테이블 자동 정리 끔 | 1.5 | `false` |

2건은 임계치와 같고 3건은 넘는다. 마지막 행처럼 점수만 같아도 실제 대상 여부는 설정에 따라 달라진다. `do_vacuum=true`는 현재 통계로 판정한 결과다. 이미 시작한 작업은 아래 `pg_stat_progress_vacuum`에서 확인한다.

## 실무 관점

### 먼저 볼 지표

PostgreSQL 19에서 테이블별 정리 기록, 지금 진행 중인 작업, 데이터베이스별 트랜잭션 ID 나이를 차례로 조회한다. 첫 결과에서 `vacuum_count`는 직접 실행한 일반 VACUUM 횟수다. `VACUUM FULL`은 제외하고, 오토바큠의 횟수는 `autovacuum_count`에서 본다.

```sql
-- 현재 DB에서 정리 지연 후보 찾기. n_dead_tup은 정확한 실측 건수가 아니다.
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       vacuum_count, autovacuum_count,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;

-- 현재 DB에서 실행 중인 VACUUM 단계. heap 스캔 비율은 전체 완료율이 아니다.
SELECT pid, relid::regclass AS relation, phase,
       heap_blks_total, heap_blks_scanned, heap_blks_vacuumed,
       round(100.0 * heap_blks_scanned
             / NULLIF(heap_blks_total, 0), 1) AS scan_pct,
       index_vacuum_count
FROM pg_stat_progress_vacuum
WHERE datname = current_database();

-- 데이터베이스별 가장 오래된 미동결 XID의 나이
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;
```

`scan_pct`는 시작할 때의 전체 힙 블록 수를 기준으로 계산한다. 두 블록 수는 정수여서 100개 중 25개를 읽었을 때 `25 / 100`은 0이다. `100.0`을 먼저 곱하면 `25.0`이 되고, `NULLIF`는 전체가 0개일 때 0으로 나누지 않도록 한다.

`pg_stat_progress_vacuum`은 다른 DB의 작업도 보여줄 수 있다. `relid::regclass`는 현재 DB의 카탈로그에서 이름을 해석하므로 예제는 현재 DB로 제한했다. 클러스터 전체를 볼 때는 `datname`·`relid`를 함께 표시하고 각 DB에서 테이블 이름을 확인한다.

#### 새 수량이 보여도 VACUUM 횟수는 그대로인 이유

PostgreSQL 19.0에서 [[#갱신에서 재사용까지|같은 재고 예제]]의 초기 데이터로 다시 시작했다. 관측 연결 A는 `READ COMMITTED` 트랜잭션을 열고 행의 수량과 `pg_stat_user_tables.vacuum_count`를 반복해 읽었다. B가 수량을 8로 바꿔 커밋하고 `VACUUM`을 마친 뒤, 자동 커밋 연결 C에서 실행 횟수 1이 반영된 것을 확인했다.

| A의 관측 시점 | 수량 | `vacuum_count` |
|---|---:|---:|
| B의 변경 전 | 10 | 0 |
| C가 실행 횟수 1을 본 뒤 | 8 | 0 |
| A가 통계 캐시를 비운 뒤 | 8 | 1 |

기본값인 `stats_fetch_consistency=cache`에서는 관측 트랜잭션이 처음 읽은 테이블 통계를 보관한다. 실행 횟수가 멈춘 것처럼 보이면 관측 트랜잭션을 끝내고 다시 조회하거나, 같은 트랜잭션에서 `pg_stat_clear_snapshot()`을 호출한 뒤 확인한다.

- **정리가 안 되는 원인부터 확인한다.** 오래 열린 트랜잭션, 오래된 `backend_xmin`, prepared transaction, 복제 슬롯의 `xmin`/`catalog_xmin`을 조사한다. worker를 늘려도 보존 경계를 넘어서 삭제하지 못한다.
- **실행 횟수와 정리 결과를 함께 본다.** 오래된 스냅샷이 열려 있으면 `autovacuum_count`가 늘어도 지울 수 없는 행 버전이 남는다. PostgreSQL 19에서 `pg_visibility` 확장의 `pg_visibility_map_summary()`로 가시성 맵을 확인한다. `all-frozen`은 동결 상태다. [[커버링 인덱스#PostgreSQL의 경우|힙 조회를 생략하는 기준]]은 `all-visible`이다. 같은 조회의 `EXPLAIN (ANALYZE, BUFFERS)`에서 `Heap Fetches`가 줄었는지 본다.
- **행 정리와 로그 보존을 구분한다.** 복제 슬롯의 `xmin`과 `catalog_xmin`은 오래된 행과 시스템 카탈로그를 정리할 수 있는 범위에 영향을 준다. `restart_lsn`은 [[Kafka Connect#Q. 변경이 드문 DB에서 왜 WAL이 쌓일까?|변경 로그(WAL)를 남겨야 하는 시작 위치]]다. 로그를 읽는 소비자가 멈췄을 때 `VACUUM FULL`을 실행해도 그 원인은 남는다.
- **XID 나이와 증가 속도를 함께 감시한다.** 트랜잭션 ID 나이는 ID 발급이 얼마나 진행됐는지 나타낸다. 정리 실패가 누적되면 쓰기용 XID 할당이 차단될 수 있다. 오래된 트랜잭션·슬롯을 확인하고 일반 VACUUM으로 복구하는 공식 절차를 따른다.
- **파티션 부모 통계를 챙긴다.** 오토바큠은 각 파티션을 처리하지만 파티션 부모에 자동 ANALYZE를 수행하지 않는다. 파티션 추가·대량 적재로 분포가 바뀌면 부모의 통계 수집도 계획한다.
- **정리 속도와 서비스 지연을 함께 측정한다.** 실행 빈도, cost delay/limit, worker 수를 바꿀 때 I/O·지연·dead tuple 추세를 비교한다. 임계치만 낮춰 이미 가득 찬 worker 대기를 해결하려 하지 않는다.

## 심화 Q&A

### Q. 원본 DB에 장기 조회가 없는데도 오래된 행 버전이 남는다면?
복제본의 조회가 `hot_standby_feedback`으로 보존 경계를 원본에 전달하는지 확인한다. PostgreSQL 18의 `pg_stat_replication.backend_xmin`은 복제본이 보고한 xmin 경계다. 원본에서 다음 값을 보면 해당 경계를 오래 유지하는 복제 연결을 찾는 데 도움이 된다.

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
일반 VACUUM이 정리한 공간은 주로 파일 내부에서 다음 쓰기에 재사용된다. PostgreSQL 19.0에서 블록 크기는 8 KiB였다. 두 임시 테이블을 `(id int, val text)`로 미리 만들고 `INSERT … SELECT`로 ID 1~512와 1,000바이트 문자열을 같은 순서로 넣었다. 각 테이블에서 256행을 지운 직후 `pg_relation_size`로 확인한 힙의 본 데이터 파일은 둘 다 592 KiB였다.

| 삭제한 256행 | 일반 VACUUM 뒤 남은 행 | 힙 파일 크기 |
|---|---:|---:|
| 홀수 ID | 256 | 592 KiB |
| 끝에 넣은 ID 257~512 | 256 | 296 KiB |

홀수 ID를 지운 테이블에 같은 크기의 행 256개를 다시 넣어도 592 KiB 그대로였다. 반면 파일 끝에 연속된 빈 페이지가 생기면 일반 VACUUM도 파일을 줄일 수 있다. 이 축소 단계에는 `ACCESS EXCLUSIVE` 락이 필요하다.

파일 중간에 흩어진 빈 공간까지 압축해야 한다면 `VACUUM FULL`과 PostgreSQL 19의 `REPACK`에서 잠금·추가 공간·재증가 가능성을 비교한다. 곧 다시 채워질 테이블을 매번 축소하면 재확장 비용을 반복한다.

### Q. dead tuple이 적어도 VACUUM이 필요한 이유는?
오래된 ID의 순환을 막고 가시성 맵을 관리해야 하므로 삽입 위주 테이블도 VACUUM 대상이다. PostgreSQL 18은 오토바큠을 꺼도 ID 순환 방지에 필요한 작업은 실행한다. 이 작업도 오래된 스냅샷이나 I/O 부족으로 지연될 수 있다.

행을 바꾸지 않아도 MXID가 생길 수 있다. PostgreSQL 19.0에서 두 트랜잭션이 같은 행에 `SELECT … FOR SHARE`를 실행하고 잠금을 유지했다. 다른 작업이 없는 연습용 클러스터의 `pg_get_multixact_stats()`에서 `num_mxids`는 0에서 1로, 잠금 참여 기록 수인 `num_members`는 0에서 2로 늘었다.

### Q. 장기 트랜잭션을 종료하면 즉시 모든 공간을 회수하는가?
종료가 보존 경계를 앞으로 움직일 수는 있지만, 다른 세션·prepared transaction·복제 슬롯의 요구가 남을 수 있다. 이후 VACUUM이 처리해야 하며, 반환한 공간도 우선 내부 재사용 대상이다. 세션 종료와 슬롯 삭제는 업무·복제 영향까지 확인한 뒤 결정한다.

### Q. 힙 스캔이 100%면 VACUUM도 끝났을까?
힙 스캔이 끝나도 인덱스 정리·힙 정리·파일 끝 축소·마무리가 남을 수 있다. PostgreSQL 19에서 [[#먼저 볼 지표|위 진행 조회]]의 `scan_pct`가 100.0이고 1,072개 블록이 모두 스캔 수에 잡혔을 때도 `phase`는 `vacuuming heap`이었다.

가시성 맵 덕에 건너뛴 블록도 스캔 수에 들어간다. 또 소수 첫째 자리로 반올림하면 10,000개 중 9,999개를 읽어도 100.0으로 보이므로 두 블록 수와 `phase`를 함께 본다.

`VACUUM FULL`의 진행 상황은 PostgreSQL 18에서 `pg_stat_progress_cluster`로 확인한다. 19에서는 `pg_stat_progress_repack`이 `REPACK`·`CLUSTER`·`VACUUM FULL`을 보고하고 기존 뷰도 호환성을 위해 남아 있다.

## 관련 개념
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)
- [커버링 인덱스](../쿼리%20성능%20최적화/커버링%20인덱스.md)
- [실행 계획 읽는 법](../관계형%20DB%20기초/실행%20계획%20읽는%20법.md)
- [WAL과 트랜잭션 로그](../저장%20엔진과%20로그/WAL과%20트랜잭션%20로그.md)
- [Kafka Connect](../../메시지%20큐/Kafka/Kafka%20Connect.md)
- [읽기와 쓰기 분리](읽기와%20쓰기%20분리.md)

## 참고 자료

### 공간 재사용과 가시성

- [Routine Vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) — PostgreSQL 18: 공간 재사용, VM·동결, 장기 보존 경계, 파티션 부모 ANALYZE.
- [PostgreSQL 19 Routine Vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html) · [시스템 정보 함수](https://www.postgresql.org/docs/19/functions-info.html) — 가시성 맵과 다중 잠금의 MXID, `pg_get_multixact_stats()` 통계, 자동 정리 순서와 인덱스 단계 병렬 처리 조건.
- [PostgreSQL 19 변경 사항](https://www.postgresql.org/docs/19/release-19.html) — 테이블 조회 중에도 가시성 맵을 갱신할 수 있게 된 변경.
- [PostgreSQL 19 pg_visibility](https://www.postgresql.org/docs/19/pgvisibility.html) — `pg_visibility_map_summary`의 all-visible 및 all-frozen 페이지 수.

### 파일 축소와 테이블 재작성

- [VACUUM](https://www.postgresql.org/docs/18/sql-vacuum.html) — PostgreSQL 18: FULL·ANALYZE 옵션, 잠금, 트랜잭션 블록 제한.
- [PostgreSQL 19 VACUUM](https://www.postgresql.org/docs/19/sql-vacuum.html) · [데이터베이스 크기 함수](https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE) — 파일 끝 축소와 잠금, `pg_relation_size`가 읽는 본 데이터 파일 크기.
- [PostgreSQL 19 REPACK](https://www.postgresql.org/docs/19/sql-repack.html) — CONCURRENTLY의 잠금·복제 식별자·슬롯·디스크 요구, 이전 스냅샷의 가시성 예외.

### 자동 실행과 통계

- [Vacuuming Configuration](https://www.postgresql.org/docs/18/runtime-config-vacuum.html) — PostgreSQL 18: 실행 임계치·worker slots·비용 조절.
- [PostgreSQL 19 Vacuuming Configuration](https://www.postgresql.org/docs/19/runtime-config-vacuum.html) · [pg_stat_autovacuum_scores](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-AUTOVACUUM-SCORES-VIEW) — 작업별 병렬 워커 기본값과 상한, 점수와 실행 대상 여부의 구분.
- [PostgreSQL 18 Statistics Views](https://www.postgresql.org/docs/18/monitoring-stats.html) · [PostgreSQL 19 테이블별 통계](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ALL-TABLES-VIEW) — 추정 행 수와 수동·자동 VACUUM 횟수, 복제본 피드백과 통계 접근 권한.
- [PostgreSQL 19 stats_fetch_consistency](https://www.postgresql.org/docs/19/runtime-config-statistics.html#GUC-STATS-FETCH-CONSISTENCY) — 조회한 누적 통계의 캐시 범위와 `pg_stat_clear_snapshot()`.

### 복제본과 슬롯의 보존 범위

- [PostgreSQL 18 hot_standby_feedback](https://www.postgresql.org/docs/18/runtime-config-replication.html#GUC-HOT-STANDBY-FEEDBACK) — 원본 정리 지연과 복제본 cleanup 충돌의 관계.
- [Replication Slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) — PostgreSQL 18: `xmin`, `catalog_xmin`, `restart_lsn`의 보존 대상 차이.
- [Object Identifier Types](https://www.postgresql.org/docs/18/datatype-oid.html) — PostgreSQL 18: `regclass`의 `pg_class` 이름 해석과 DB별 관측 범위.

### 작업 진행률

- [Progress Reporting](https://www.postgresql.org/docs/18/progress-reporting.html#VACUUM-PROGRESS-REPORTING) — PostgreSQL 18: VACUUM 단계와 카운터의 해석.
- [PostgreSQL 19 VACUUM 진행 지표](https://www.postgresql.org/docs/19/progress-reporting.html#VACUUM-PROGRESS-REPORTING) · [나눗셈과 반올림](https://www.postgresql.org/docs/19/functions-math.html) · [NULLIF](https://www.postgresql.org/docs/19/functions-conditional.html) — 힙 블록 수와 스캔 비율을 읽을 때의 분모와 정수 연산.
- [PostgreSQL 19 REPACK Progress Reporting](https://www.postgresql.org/docs/19/progress-reporting.html#REPACK-PROGRESS-REPORTING) — REPACK·CLUSTER·VACUUM FULL의 진행 뷰와 기존 뷰 호환 범위.
