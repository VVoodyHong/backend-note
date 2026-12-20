---
category: "데이터베이스/저장 엔진과 로그"
tags: ["database", "wal", "redo로그", "undo로그", "트랜잭션로그", "innodb"]
aliases: ["Write-Ahead Logging", "WAL", "선기록 로깅"]
updated: 2026-12-20
---

# WAL과 트랜잭션 로그

## 핵심 정의
WAL(Write-Ahead Logging, 선기록 로깅)은 **변경된 데이터 페이지보다 그 변경의 복구 로그를 먼저 영구 저장한다**는 규칙이다. [[#Q. PostgreSQL의 WAL과 InnoDB의 redo 로그는 같은 개념인가?|InnoDB의 redo 로그]]가 여기에 해당한다. 데이터 파일을 커밋마다 동기화하지 않아도 남은 로그로 변경을 재생할 수 있다.

커밋 응답은 또 다른 시점이다. 동기 커밋은 필요한 로그의 영구 저장을 기다린다. PostgreSQL에서 비동기 커밋을 쓰면 성공 응답이 로그 동기화보다 앞설 수 있어, 장애 때 최근 승인된 쓰기를 잃을 수 있다.

## 동작 원리 / 구조

### redo 로그: 커밋의 내구성 보장

MySQL 8.4 InnoDB에서 계좌 잔액을 100원에서 80원으로 바꿨다고 하자. `innodb_flush_log_at_trx_commit=1`이면 `COMMIT`의 성공 응답 전에 redo를 동기화한다. 이때 디스크의 데이터 페이지에 이전 잔액이 남아 있어도, 보존된 redo를 재생해 새 잔액을 되살릴 수 있다.

```mermaid
sequenceDiagram
    accTitle: 동기 커밋에서 redo와 데이터 페이지가 기록되는 순서
    accDescr: InnoDB가 버퍼풀의 잔액을 100원에서 80원으로 바꾸고 redo를 생성한다. 동기 설정에서는 redo를 지속화한 뒤 성공을 응답한다. 이 예에서 페이지는 나중에 쓰며, 그 페이지의 redo가 먼저 지속화되어야 한다.
    participant C as 앱
    participant E as InnoDB
    participant D as 저장소
    C->>E: 잔액 100원 → 80원
    E->>E: 페이지 변경·redo 생성
    C->>E: COMMIT
    E->>D: redo 기록·동기화
    D-->>E: 동기화 완료
    E-->>C: 커밋 성공
    E->>D: 80원이 담긴 페이지 기록
```

Redo에는 어느 페이지를 어떻게 바꿨는지 기록한다. [[InnoDB 저장 구조와 버퍼풀#Q. 커밋하면 더티 페이지도 바로 디스크에 쓰일까?|버퍼풀에서 수정한 페이지]]는 커밋 뒤에 디스크로 내보낼 수 있다. 재시작 후 복구에는 저장장치가 동기화 보장을 지키고 필요한 redo가 남아 있어야 한다.

같은 `COMMIT`이라도 **응답하기 전에 어느 단계까지 기다리는지**가 다르다. MySQL 8.4의 `innodb_flush_log_at_trx_commit`을 기준으로 redo 경로를 비교한다.

| 값 | 로그 쓰기(write) | 영구 저장 동기화(flush) |
|---|---|---|
| `1` (기본) | 커밋 때 대기 | 커밋 때 대기 |
| `2` | 커밋 때 대기 | 주기적으로 수행 |
| `0` | 주기적으로 수행 | 주기적으로 수행 |

`1`에서도 여러 트랜잭션이 한 번의 동기화를 공유할 수 있다. 이를 그룹 커밋(group commit)이라고 한다. 바이너리 로그(binlog)를 쓴다면 `sync_binlog=1`도 확인한다.

`2`에서는 쓰기를 마친 로그가 아직 운영체제 캐시에만 있을 수 있다. `0`에서는 로그가 MySQL 프로세스의 메모리에만 남을 수도 있다. 두 경우 모두 동기화 전 장애로 승인한 변경을 잃을 수 있다. 주기 설정 `innodb_flush_log_at_timeout`의 기본값은 1초다. 다른 내부 작업이 먼저 동기화하거나 스케줄링으로 지연될 수 있어 1초를 유실 시간의 상한으로 쓸 수 없다.

MySQL 8.0.30부터는 `innodb_redo_log_capacity`로 redo 파일의 **총 용량**을 정한다. InnoDB는 `#innodb_redo` 아래 파일들을 순환하며 쓴다. MySQL 8.4에서 이 용량을 생략하고 폐기 예정인 `innodb_log_file_size`나 `innodb_log_files_in_group`을 지정하면 두 값의 곱을 쓴다.

### undo 로그: 롤백과 MVCC 스냅샷
InnoDB는 행을 갱신할 때 이전 버전을 복원할 정보를 롤백 세그먼트(rollback segment)의 undo 로그에 남긴다.

- **롤백**할 때는 이 기록을 거슬러 올라가며 변경을 취소한다.
- **일관된 읽기**에는 최신 행에서 undo 기록을 따라가 [[MVCC|스냅샷에 보이는 버전]]을 재구성한다.

일반 테이블의 undo를 저장한 페이지도 redo로 보호한다. MySQL 8.4에서 사용자가 만든 임시 테이블의 undo는 실행 중 롤백에만 필요하므로 redo에 남기지 않는다.

### 로그와 LSN
InnoDB의 LSN(Log Sequence Number)은 redo 로그의 위치를 나타낸다. 현재 위치가 180이고 체크포인트가 100이라면, 복구할 때는 100부터 로그를 확인한다. 두 값의 차이 80은 로그 구간의 길이(바이트)다. 이 숫자로 커밋한 주문 수를 셀 수는 없다.

[[체크포인트와 장애 복구#체크포인트와 로그 flush가 얼마나 뒤처졌는가|로그 동기화 위치가 170일 때 나머지 두 값과 비교하는 방법]]

### PostgreSQL의 전체 페이지 이미지와 WAL 크기

PostgreSQL의 `full_page_writes=on`(기본값)은 체크포인트 이후 페이지가 처음 변경될 때 전체 페이지 이미지(Full-Page Image, FPI)를 WAL에 기록한다. 장애 중 페이지가 일부만 저장되면 변경 조각만으로 복구할 수 없기 때문이다. [[#Q. redo가 있는데 doublewrite 버퍼가 왜 필요할까?|InnoDB의 doublewrite]]도 부분 쓰기에 대비하지만 저장 위치와 복구 방식은 다르다.

주문 42의 `revision`을 1씩 올리는 같은 `UPDATE`를 세 번 실행했다. **첫 번째와 세 번째 직전에만** `CHECKPOINT`를 호출했다. `ctid`의 첫 숫자는 행이 있는 힙 페이지 번호다.

격리한 PostgreSQL 19.0의 설정은 `full_page_writes=on`, `wal_compression=off`, `effective_wal_level=replica`였다. 인덱스 없는 테이블 `(id int, revision int, payload char(128))`에 `revision`이 1이고 `payload`가 `x` 128자인 주문 한 행을 넣었다. 시작 `ctid`는 `(0,1)`이었다.

| 갱신 시점 | `ctid` | FPI (개/B) | WAL (B) |
|---|---|---:|---:|
| 첫 체크포인트 후 | `(0,2)` | 1 / 368 | 433 |
| 연속 갱신 | `(0,3)` | 0 / 0 | 71 |
| 두 번째 체크포인트 후 | `(0,4)` | 1 / 712 | 777 |

세 갱신 모두 0번 페이지에 있었다. `EXPLAIN (ANALYZE, WAL, FORMAT JSON)`으로 확인한 세 `Update` 노드의 WAL은 `433 + 71 + 777 = 1,281`바이트다. **이 중** `368 + 712 = 1,080`바이트가 FPI다. 8 KiB 페이지에서도 빈 영역은 이미지에서 생략할 수 있어 FPI 크기가 달라진다.

작은 UPDATE라도 많은 페이지를 한 번씩 건드리면 FPI 때문에 업무 데이터 증가량보다 WAL이 훨씬 커질 수 있다. 체크포인트를 자주 만들면 같은 페이지에서 첫 변경이 반복되어 이 비용이 늘 수 있다. `wal_compression`은 FPI를 압축해 WAL 양을 줄이는 대신 기록·복구 시 CPU를 사용한다. 일반 행 변경 레코드 전체를 압축하는 옵션으로 이해하지 않는다.

성능을 위해 `fsync`나 `full_page_writes`를 끄는 것은 `synchronous_commit=off`로 최근 승인된 커밋의 유실을 허용하는 것과 다르다. 전자는 장애 후 복구 불가능한 페이지 손상까지 만들 수 있다. 내구성 정책을 낮추기 전에 WAL 생성량의 원인·압축 비용·체크포인트 간격·복구 시간을 함께 측정한다.

PostgreSQL 19에서 `pg_stat_wal.wal_fpi`는 FPI 개수, `wal_fpi_bytes`는 그 크기(바이트)다. 두 번 읽는 사이에 통계를 초기화하지 않았다면 `wal_fpi_bytes` 증가량을 `wal_bytes` 증가량으로 나눠 새로 쓴 WAL 중 FPI 비중을 구할 수 있다. WAL이 늘지 않은 구간은 제외한다.

이 통계는 클러스터 전체를 합산한다. 특정 문장이 생성한 양은 앞의 `Update`처럼 실행 계획의 노드별 실측값에서 읽는다.

### PostgreSQL의 UNLOGGED 테이블과 장애 복구

`UNLOGGED` 테이블의 데이터 변경은 WAL에 기록하지 않는다. PostgreSQL 19.0의 격리한 임시 DB에서 `fsync=on`, `synchronous_commit=on`으로 일반 테이블과 `UNLOGGED` 테이블에 주문 42를 한 행씩 커밋했다.

| 종료 후 다시 시작한 방식 | 일반 테이블 | `UNLOGGED` 테이블 |
|---|---|---|
| 정상 종료 (`pg_ctl stop -m fast`) | 테이블 존재 · 1행 | 테이블 존재 · 1행 |
| 즉시 종료 (`pg_ctl stop -m immediate`) | 테이블 존재 · 1행 | 테이블 존재 · 0행 |

즉시 종료 뒤에는 서버가 자동 복구를 시작하면서 `UNLOGGED` 테이블의 정의만 남기고 데이터를 비운다. 원본에서 다시 적재하거나 계산할 수 있는 데이터에 쓴다.

**실행 중인 물리 복제본에서는 어떤가?** 원본에 같은 주문을 저장하고 복제본이 커밋 위치까지 재생한 뒤 두 테이블을 조회했다. 일반 테이블에는 주문 42가 보였다. `UNLOGGED` 테이블은 `to_regclass()`로 이름을 확인할 수 있었지만 `SELECT`는 SQLSTATE `0A000`으로 거부됐다. 대기 서버가 복구 중에는 이 테이블을 읽을 수 없어 재생을 더 기다려도 해결되지 않는다.

### PostgreSQL에서 CDC가 읽을 WAL 수준

변경 데이터 캡처(Change Data Capture, CDC) 도구가 WAL에서 행 변경을 읽으려면 논리 디코딩용 정보가 필요하다. PostgreSQL 19에서 `SHOW wal_level`은 시작 설정을, `SHOW effective_wal_level`은 실제 기록 수준을 보여 준다. 시작 설정이 `replica`인 서버에서 두 값을 비교했다.

| 시점 | 설정값 | 실제 수준 |
|---|---|---|
| 논리 슬롯 생성 전 | replica | replica |
| 첫 유효한 논리 슬롯을 생성한 뒤 | replica | logical |
| 마지막 논리 슬롯을 없애고 전환이 끝난 뒤 | replica | replica |

마지막 슬롯이 사라질 때 수준을 내리는 작업은 비동기다. 논리 디코딩에 필요한 기록이 생긴 이후의 변경은 슬롯에서 읽을 수 있다.

**논리 슬롯을 만들면 같은 갱신의 WAL 크기도 달라질까?** 같은 서버에서 첫 논리 슬롯을 만든 뒤 [[#PostgreSQL의 전체 페이지 이미지와 WAL 크기|주문 42의 세 번 갱신]]을 초기 상태부터 반복했다. `effective_wal_level=logical`일 때도 FPI 크기는 368·0·712바이트였다. 하지만 논리 변경을 추출할 정보가 추가돼 WAL은 433·71·777바이트에서 579·206·923바이트로 늘었다.

한 주문의 상태 변경·삭제가 어떻게 나타나는지는 [[Kafka Connect#Q. 폴링이 놓친 변경을 CDC로 볼 수 있을까?|CDC와 현재 행 조회]]에서 비교한다.

## 실무 관점
- 금융·주문 DB에는 [[#redo 로그: 커밋의 내구성 보장|커밋 시 redo를 동기화하는 기본 설정]]을 쓴다. 대량 배치 적재에서 처리량을 위해 `2`를 검토할 때는 장애로 유실된 커밋을 재처리할 수 있는지 확인한다.
- redo 용량은 피크 생성률과 페이지 기록 처리량을 보고 정한다. 복구 훈련에서는 [[#Q. redo 용량을 두 배로 늘리면 복구할 로그도 두 배가 될까?|체크포인트 이후 실제로 쌓인 로그의 길이]]와 복구 시간을 함께 남겨 목표 시간(RTO)과 비교한다.
- InnoDB는 redo로 페이지 변경을 복구한다. MySQL 서버는 복제와 시점 복구에 쓸 SQL 문장이나 행 변경을 binlog에 남긴다. 서버와 엔진은 커밋할 때 내부 2단계 커밋(two-phase commit)으로 두 기록을 조율한다.
- 두 로그 모두 디스크 동기화를 기다리려면 `innodb_flush_log_at_trx_commit=1`과 `sync_binlog=1`을 함께 설정한다. 저장 장치도 동기화 완료를 정확히 보고해야 한다.

### 같은 수량 변경이 binlog에 남는 형태

행 기반 binlog의 이벤트에는 같은 UPDATE라도 설정에 따라 다른 열이 들어간다. 예를 들어 MySQL 8.4에서 `inventory(id PRIMARY KEY, label, qty)`의 1번 행 수량을 10에서 8로 바꿔 커밋한다. ^mysql-binlog-row-images

| `binlog_row_image` | UPDATE 전후 이미지 |
|---|---|
| `MINIMAL` | 이전 이미지에 행 식별 키 `id = 1`, 이후 이미지에 변경한 `qty = 8` |
| `FULL` | 이전과 이후에 각각 `id`·`label`·`qty` |

MySQL 8.4.13에서 `ROW`·`MINIMAL`을 유지하고, 수량이 10인 같은 행에 `UPDATE inventory SET qty = qty - 2 WHERE id = 1`을 각각 실행해 커밋했다. `mysqlbinlog -vv`로 두 커밋을 읽으니 `binlog_rows_query_log_events` 설정에 따라 원문 SQL의 기록 여부가 달랐다.

| 원문 기록 설정 | 확인한 이벤트 |
|---|---|
| `OFF` (기본값) | `Update_rows` |
| `ON` | `Rows_query` → `Update_rows` |

두 경우의 `### UPDATE` 주석은 `Update_rows`의 열 번호와 값(`@1=1`, `@3=8`)을 보여 준다. `qty - 2`라는 원래 계산식은 `ON`일 때 별도의 `Rows_query`에 표시됐다.

InnoDB UPDATE를 롤백했다면 그 변경은 복제에 적용할 행 이벤트로 남지 않는다. 반면 redo는 복구에 필요한 페이지 변경을 담을 수 있다. `MINIMAL`을 쓰면 변경하지 않은 열이나 변경 열의 이전 값이 행 이벤트에 빠질 수 있다. Debezium 3.3 MySQL 커넥터를 연결할 때는 `binlog_row_image=FULL`을 설정한다. [[Kafka Connect#CDC(Change Data Capture) 패턴|MySQL 커넥터의 binlog 조건]]

### 쓰기 지연을 조사할 때

- 이전 버전이 필요한 스냅샷을 오래 유지한 채 갱신이 쌓이면 InnoDB가 undo를 정리하기 어렵다. `information_schema.INNODB_TRX`에서 오래 열린 트랜잭션을 찾고 [[MVCC#같은 유휴 상태인데 정리 결과가 다른 이유|스냅샷을 획득한 시점]]도 확인한다.
- 커밋이 로그 동기화를 기다리는 설정이라면 redo와 binlog를 둔 각 저장 장치의 동기화 지연을 살핀다. 그룹 커밋에서는 한 번의 느린 동기화로 여러 요청이 함께 늦어질 수 있다.

## 심화 Q&A

### Q. 로그를 먼저 쓰면 어떤 비용을 줄일 수 있을까?
서로 다른 페이지를 매번 디스크에 기록하는 대신, 변경 로그를 순서대로 이어 쓰고 여러 커밋의 동기화를 묶을 수 있다. 장애가 나면 유효한 페이지나 복구 가능한 사본에 필요한 로그를 적용한다. 데이터 파일의 임의 손상까지 로그만으로 복구할 수는 없다.

### Q. redo로 복구한 뒤에도 왜 undo가 필요할까?
InnoDB의 redo에는 커밋 전의 페이지 변경도 들어간다. 복구할 때 필요한 변경을 재현한 뒤 미완료 거래를 undo로 되돌린다. 다만 [[체크포인트와 장애 복구#재시작 뒤 조회는 되지만 갱신이 대기하는 경우|준비를 마친 XA 거래]]는 결정을 기다릴 수 있다.

### Q. InnoDB에서 커밋마다 redo를 동기화하면 무엇을 기다리는가?
커밋마다 redo를 동기화한다면 운영체제 페이지 캐시에 로그를 쓴 뒤에도 저장 장치 동기화가 끝날 때까지 기다려야 한다. [[#redo 로그: 커밋의 내구성 보장|redo 설정별 커밋 응답 시점]]에서 두 단계를 언제 기다리는지 비교할 수 있다.

redo에 `innodb_flush_log_at_trx_commit=2`를 써도 binlog의 `sync_binlog=1`에 따른 동기화 대기는 커밋 경로에 남는다.

### Q. redo가 있는데 doublewrite 버퍼가 왜 필요할까?
InnoDB의 redo는 페이지 변화 내용을 기록하므로 재생하려면 온전한 이전 페이지가 필요하다. 16 KiB 페이지는 물리 쓰기 단위인 4 KiB 섹터보다 클 수 있다. 데이터 페이지를 쓰는 중 장애가 나면 일부만 기록된 페이지(torn page)가 남을 수 있다.

MySQL 8.4의 `innodb_doublewrite=ON`은 전체 페이지를 doublewrite 버퍼에 먼저 쓴다. 원래 위치에 쓰다 실패하면 온전한 사본을 가져와 redo를 적용할 수 있다. `DETECT_ONLY`는 메타데이터만 기록해 부분 쓰기를 감지해도 이 사본으로 복구할 수 없다.

### Q. redo 용량을 두 배로 늘리면 복구할 로그도 두 배가 될까?
용량을 늘리면 더티 페이지를 내보낼 여유가 생긴다. 이미 기록한 redo의 양은 그대로다.

[[체크포인트와 장애 복구#체크포인트와 로그 flush가 얼마나 뒤처졌는가|체크포인트가 100이고 현재 LSN이 180인 예]]에서 두 위치의 차이는 용량을 두 배로 늘려도 80바이트다. 디스크 동기화가 170까지만 확인됐다면 마지막 10바이트가 전원 장애 뒤에도 남는지는 보장할 수 없다.

### Q. PostgreSQL의 WAL과 InnoDB의 redo 로그는 같은 개념인가?
둘 다 데이터 페이지보다 복구 로그를 먼저 저장한다. 이전 행을 읽는 방법에는 차이가 있다. InnoDB는 undo로 이전 버전을 복원한다. PostgreSQL의 일반 힙 테이블은 이전 튜플을 남겨 두고 나중에 VACUUM으로 정리한다. [[MVCC]]

## 관련 개념
- [InnoDB 저장 구조와 버퍼풀](InnoDB%20저장%20구조와%20버퍼풀.md)
- [체크포인트와 장애 복구](체크포인트와%20장애%20복구.md)
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)
- [ACID](../트랜잭션과%20동시성%20제어/ACID.md)

## 참고 자료

### 커밋과 장애 복구

- [MySQL 8.4 innodb_flush_log_at_trx_commit](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit) — 0·1·2의 redo 쓰기와 디스크 flush, 주기 보장 범위와 내구성 조건.
- [MySQL 8.4 Binary Log](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/binary-log.html) · [sync_binlog](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html#sysvar_sync_binlog) — InnoDB와의 2단계 커밋, 동기화 시점과 저장 장치의 내구성 조건.
- [MySQL 8.4 Redo Log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html) — 8.0.30+ 용량·구 파라미터·순환 파일.
- [MySQL 8.4 Undo Logs](https://dev.mysql.com/doc/refman/8.4/en/innodb-undo-logs.html) · [Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html) · [Recovery](https://dev.mysql.com/doc/refman/8.4/en/innodb-recovery.html) — 이전 버전 재구성, 임시 테이블의 undo와 재시작 뒤 미완료 거래 처리.
- [MySQL 8.4 Doublewrite](https://dev.mysql.com/doc/refman/8.4/en/innodb-doublewrite-buffer.html) — torn page와 완전한 페이지 복구.
- [PostgreSQL 18 WAL](https://www.postgresql.org/docs/18/wal-intro.html) — WAL 원칙과 커밋 flush.
- [PostgreSQL 18 Asynchronous Commit](https://www.postgresql.org/docs/18/wal-async-commit.html) — 비동기 커밋의 유실 창과 crash recovery 일관성.

### 전체 페이지 이미지와 WAL 계측

- [PostgreSQL 19 WAL Configuration](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-FULL-PAGE-WRITES) — 체크포인트 이후 FPI·압축 대상·fsync 해제의 손상 위험.
- [PostgreSQL 19 EXPLAIN](https://www.postgresql.org/docs/19/sql-explain.html) · [PostgreSQL 19.0 이미지 기록 코드](https://github.com/postgres/postgres/blob/REL_19_0/src/backend/access/transam/xloginsert.c#L839-L867) — 실행 중 생성된 WAL·FPI 계측과 페이지의 빈 영역 생략.
- [PostgreSQL 19.0 WAL 바이트 집계](https://github.com/postgres/postgres/blob/REL_19_0/src/backend/access/transam/xlog.c#L1118-L1124) — 전체 레코드 길이와 그 안의 FPI 크기.
- [PostgreSQL 19 WAL Statistics](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-WAL-VIEW) — 클러스터별 WAL·FPI의 누적 바이트와 `stats_reset`.

### 로그에 남기는 데이터

- [PostgreSQL 19 CREATE TABLE의 UNLOGGED](https://www.postgresql.org/docs/19/sql-createtable.html) · [PostgreSQL 19 pg_ctl 종료 방식](https://www.postgresql.org/docs/19/app-pg-ctl.html) — 데이터 WAL 제외와 장애 뒤 초기화, `fast`·`immediate` 종료의 차이.
- [PostgreSQL 19.0 복구 중 조회 제한](https://github.com/postgres/postgres/blob/REL_19_0/src/backend/optimizer/util/plancat.c#L155-L159) — 대기 서버의 `UNLOGGED` 테이블 접근 거부.
- [PostgreSQL 19 논리 디코딩](https://www.postgresql.org/docs/19/logicaldecoding-explanation.html#LOGICALDECODING-EXPLANATION-LOG-DEC) — `wal_level=replica`에서 논리 슬롯과 `effective_wal_level`의 전환.
- [MySQL 8.4 binlog_row_image](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html#sysvar_binlog_row_image) — 행 기반 UPDATE의 이전·이후 이미지와 FULL/MINIMAL의 열 범위.
- [MySQL 8.4 원문 이벤트 설정](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/replication-options-binary-log.html#sysvar_binlog_rows_query_log_events) · [mysqlbinlog 행 이벤트 표시](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/mysqlbinlog-row-events.html) — 원문 이벤트와 행 이미지를 표시하는 주석.
