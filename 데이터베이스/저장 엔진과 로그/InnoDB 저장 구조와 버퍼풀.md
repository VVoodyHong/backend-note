---
category: "데이터베이스/저장 엔진과 로그"
tags: ["database", "innodb", "버퍼풀", "mysql", "저장엔진"]
aliases: ["Buffer Pool"]
updated: 2026-12-20
---

# InnoDB 저장 구조와 버퍼풀

## 핵심 정의
MySQL의 기본 저장 엔진 InnoDB는 데이터와 인덱스를 페이지(page, 기본 16 KiB) 단위로 읽고 쓴다. 버퍼풀(buffer pool)은 이 페이지를 메모리에 보관한다. 행 하나를 조회할 때도 그 행이 담긴 페이지가 이미 버퍼풀에 있으면 같은 페이지를 디스크에서 다시 읽지 않아도 된다.

쓰기도 버퍼풀을 거친다. 메모리에서 수정해 디스크 사본과 달라진 페이지를 더티 페이지(dirty page)라 하며, [[#Q. 커밋하면 더티 페이지도 바로 디스크에 쓰일까?|나중에 디스크에 기록한다]]. 페이지 안에서 키를 찾는 구조는 [[인덱스와 B+Tree]]에서 다룬다.

## 동작 원리 / 구조

### 버퍼풀 내부 리스트
빈 블록에 담은 페이지는 사용 시점에 따라 퇴출 후보를 관리하는 LRU(Least Recently Used) 목록에 들어간다. 이 페이지를 수정한 뒤 변경 내용을 디스크에 쓰는 과정을 **플러시**(flush)라고 한다. 페이지를 쓰기 전에는 복구에 필요한 [[WAL과 트랜잭션 로그#redo 로그: 커밋의 내구성 보장|redo 로그]]를 먼저 디스크에 반영한다.

```mermaid
flowchart TD
    accTitle: 버퍼풀에서 페이지 적재부터 블록 재사용까지
    accDescr: 빈 블록에 읽어 온 페이지는 LRU 목록에, 수정하면 Flush 목록에도 들어간다. 필요한 redo를 동기화한 뒤 페이지를 쓰고 추가 변경이 없으면 Flush 목록에서만 빠진다. LRU에 남은 페이지는 다시 조회할 수 있고, 퇴출 뒤에는 다른 페이지가 빈 블록을 쓸 수 있다.
    F["Free List의 빈 블록"] --> P["페이지 적재<br/>LRU List에 추가"]
    P -->|페이지 수정| D["dirty 상태<br/>LRU List와 Flush List 양쪽에 포함"]
    D -->|필요한 redo 동기화 후 페이지 쓰기| C["추가 변경이 없으면 clean 상태<br/>Flush List에서 제거, LRU List에는 남음"]
    C -->|나중에 퇴출| F
```

**퇴출**은 다른 페이지가 그 블록을 쓸 수 있게 자리를 비운다. 플러시를 마친 페이지가 LRU에 남아 있으면 다음 조회도 버퍼풀에서 해결할 수 있다.

- **Free List**: 아직 아무 데이터도 담기지 않은 빈 블록 목록. 새 페이지를 읽어올 때 여기서 꺼내 쓴다.
- **LRU List**는 미드포인트 삽입(midpoint insertion)으로 새 페이지와 자주 쓰는 페이지를 구분한다. 기본 구성에서 new sublist가 약 5/8, old sublist가 약 3/8이다.
  - 새로 읽은 페이지는 두 목록의 경계인 old sublist의 맨 앞에 넣는다.
  - 퇴출이 시작된 버퍼풀에서 old 페이지가 new로 승격되려면 첫 접근 후 `innodb_old_blocks_time`만큼 지난 뒤 다시 접근해야 한다. MySQL 8.4의 기본 대기 시간은 1,000ms다. [[#Q. 스캔한 페이지를 1초 뒤 다시 읽으면 항상 승격될까?|1초가 지나도 old에 남은 경우]]에는 퇴출이 시작됐는지 확인한다.
  - 전체 테이블 스캔이나 백업에서 한 번만 읽는 페이지를 old sublist에 두어, 자주 읽던 페이지가 밀려나는 일을 줄인다.
- **Flush List** — 디스크에 반영할 더티 페이지(dirty page) 목록이다. 페이지마다 아직 저장하지 않은 최초 변경의 위치(`oldest_modification`)를 기록한다. MySQL 8.4는 동시 등록을 위해 목록 순서를 완화하며, 체크포인트 위치를 계산할 때 가장 오래된 미반영 변경을 보수적으로 추정한다.

Free List에 여유가 없으면 InnoDB는 LRU에서 축출할 페이지를 찾고 필요하면 더티 페이지를 플러시한다. 백그라운드에서 페이지 클리너가 플러시 대상을 찾을 때는 `innodb_lru_scan_depth`로 버퍼풀 인스턴스별 LRU 탐색 깊이를 조절한다. 페이지 할당 요청마다 이만큼 탐색하지는 않는다.

### 페이지와 테이블스페이스
InnoDB는 클러스터드 인덱스(clustered index)의 리프 페이지에 행을 저장한다.

#### 클러스터드 키의 선택 조건

MySQL 8.4.13에서 자동 비가시 기본 키 생성(`sql_generate_invisible_primary_key`)을 끄고 `INFORMATION_SCHEMA.INNODB_INDEXES`를 비교했다. 표의 아래 두 테이블은 기본 키를 생략하고 `code`의 `NOT NULL`만 다르게 선언했다.

| 선언한 후보 키 | 실제 클러스터드 인덱스 |
|---|---|
| `id PRIMARY KEY`와 다른 고유 키 | `PRIMARY` |
| 기본 키 없이 `code NOT NULL`에 `UNIQUE uq_code(code)` | `uq_code` |
| 기본 키 없이 NULL 허용 `code`에 같은 UNIQUE | 숨겨진 `GEN_CLUST_INDEX` |

기본 키가 없으면 모든 키 컬럼이 `NOT NULL`인 첫 번째 UNIQUE 인덱스를 고른다. 마지막 테이블에는 `code=NULL`인 두 행이 함께 들어갔다. 이 경우 InnoDB는 내부 6바이트 행 ID로 각 행을 찾는다. 보조 인덱스 항목은 해당 테이블의 클러스터드 키를 함께 보관한다.

자동 비가시 기본 키 생성을 켜면 명시적 기본 키가 없는 새 InnoDB 테이블에 `my_row_id` 기본 키가 추가된다. 이 테이블의 클러스터드 인덱스는 `PRIMARY`로 표시된다.

테이블스페이스(tablespace)는 페이지를 보관하는 공간이다. 인덱스의 내부 노드는 다음 페이지를 가리킨다. 리프의 행에서 큰 가변 길이 값은 별도 페이지에 저장될 수 있다.

### 버퍼풀 인스턴스와 청크
버퍼풀을 여러 인스턴스로 나누면 인스턴스마다 LRU·Free·Flush 목록을 관리해 잠금 경합을 줄일 수 있다. 각 인스턴스는 크기를 조절할 때 쓰는 청크(chunk)로 나뉜다.

MySQL 8.4.13에서 버퍼풀 인스턴스 수(`innodb_buffer_pool_instances`)를 1개, 청크 크기(`innodb_buffer_pool_chunk_size`)를 32 MiB로 두었다. 버퍼풀 크기를 100 MiB로 지정해 시작한 뒤 같은 서버에서 133 MiB, 128 MiB 순으로 변경했다.

| 요청한 크기 | 실제 청크 수 | 실제 크기 |
|---|---:|---:|
| 100 MiB | 4 | 128 MiB |
| 133 MiB | 5 | 160 MiB |
| 128 MiB | 4 | 128 MiB |

전체 용량은 **청크 크기 × 인스턴스 수**의 배수로 조정된다. 실행 중 133 MiB를 요청하자 경고 `1292`가 났고 `SELECT @@innodb_buffer_pool_size DIV 1048576`의 결과는 160이었다. 조정 과정에서 진행 중인 트랜잭션이 끝나기를 기다리거나 새 요청이 대기할 수 있어 `Innodb_buffer_pool_resize_status_code`와 요청 지연을 함께 본다.

## 실무 관점
- MySQL 8.4 전용 서버에서 `innodb_dedicated_server=ON`을 켜고 버퍼풀 크기를 따로 정하지 않으면 감지한 메모리를 기준으로 계산한다. 1 GiB 미만이면 128 MiB, 1~4 GiB면 50%, 4 GiB 초과면 75%다. 다른 서비스와 메모리를 나눠 쓰는 환경에서는 남은 용량부터 확인한다.
- 반복해서 읽는 페이지 집합(working set)이 버퍼풀보다 크면 대형 배치가 자주 쓰는 페이지를 밀어낼 수 있다. 배치 전후의 [[#Q. 적중률 99%인데도 왜 느릴까?|초당 미스 횟수]]와 평소 조회의 지연을 비교한다. 둘 다 늘면 스캔 범위나 동시성을 줄여 다시 잰다.
- 세션마다 전용 버퍼풀이 생기지는 않는다. 같은 서버의 연결 풀을 나눠도 버퍼풀과 I/O를 공유하고, 여러 버퍼풀 인스턴스도 페이지별로 배정한다. 자원 격리가 필요하다면 별도 서버의 읽기 복제본을 검토한다.
- 재시작한 버퍼풀을 다시 채울 때 InnoDB는 종료 전에 기억해 둔 페이지 번호를 활용할 수 있다. 아래 두 설정은 MySQL 8.4에서 기본으로 켜져 있다.

  ```sql
  SELECT @@GLOBAL.innodb_buffer_pool_dump_at_shutdown;
  SELECT @@GLOBAL.innodb_buffer_pool_load_at_startup;
  ```

  첫 설정은 종료 시 최근 사용 페이지의 테이블스페이스 ID와 페이지 번호를 기록한다. 둘째는 다음 시작 시 해당 페이지를 데이터 파일에서 다시 읽는다. `innodb_buffer_pool_dump_now`로 수동 덤프하면 `ib_buffer_pool` 각 줄의 두 번호를 확인할 수 있다. 장애 복구용 데이터 페이지와 redo는 별도로 보존한다.
- 더티 페이지 플러시가 늦어지면 체크포인트가 몰려 쓰기 지연이 튈 수 있다. 더티 페이지 비율 목표인 `innodb_max_dirty_pages_pct`와 [[체크포인트와 장애 복구#Fuzzy 체크포인트|페이지 클리너의 I/O 용량 설정]]을 구분한다.
- `SHOW ENGINE INNODB STATUS`에서 버퍼풀 적중률과 변경 페이지 수를 본다. 한 페이지의 변화를 보려면 아래처럼 연습용 `shop.stock` 테이블의 기본 키 인덱스를 찾고, 매번 `SPACE`와 `PAGE_NUMBER`가 같은 행을 비교한다. 이 뷰는 `PROCESS` 권한이 필요하고 조회 중 버퍼풀 내부 자료구조를 잠그므로 큰 풀에서 반복 실행하지 않는다.

  ```sql
  SELECT SPACE, PAGE_NUMBER, INDEX_NAME,
         IS_OLD, OLDEST_MODIFICATION, NEWEST_MODIFICATION
  FROM information_schema.INNODB_BUFFER_PAGE_LRU
  WHERE TABLE_NAME = '`shop`.`stock`'
    AND INDEX_NAME = 'PRIMARY';
  ```

## 심화 Q&A

### Q. 스캔한 페이지를 1초 뒤 다시 읽으면 항상 승격될까?
버퍼풀에서 아직 퇴출이 시작되지 않았다면 다시 읽어도 old에 남을 수 있다. MySQL 8.4.13은 이때 LRU 이동을 건너뛴다.

64 MiB 버퍼풀에서 사전 로드를 끄고 재시작했다. 1,900바이트의 값을 담은 6,000행을 스캔한 뒤 같은 기본 키로 두 번 조회했다. 위 뷰에서 추적한 페이지의 `IS_OLD`가 `YES`면 old, `NO`면 new다. 두 번째 실험만 재시작 직후 다른 테이블을 먼저 읽어 퇴출을 유도했다.

| 스캔 후 관찰 시점 | 퇴출 시작 전 | 퇴출 시작 후 |
|---|---|---|
| 약 80ms 뒤 조회 | old | old |
| 1초가 지난 뒤, 재조회 전 | old | old |
| 약 1.2초 뒤 재조회 | old | new |

[[#버퍼풀 내부 리스트|1,000ms]]는 승격을 허용하는 최소 간격이다. 시간이 지나도 조회가 없으면 그 자체로 목록을 옮기지 않는다.

### Q. 커밋하면 더티 페이지도 바로 디스크에 쓰일까?
기본 설정인 `innodb_flush_log_at_trx_commit=1`에서도 더티 페이지는 커밋 뒤에 쓸 수 있다. 커밋 시점에는 복구에 필요한 redo 로그가 저장되기를 기다린다.

MySQL 8.4.13에서 `shop.stock`에 재고 42 한 행을 넣고 수량을 두 번 바꿨다. 위 쿼리로 찾은 기본 키 인덱스 페이지 한 장(`SPACE=30`, `PAGE_NUMBER=4`)을 따라갔다. 페이지 번호는 환경마다 다르다. 두 열은 각각 첫 미반영 변경과 최신 변경의 [[WAL과 트랜잭션 로그#로그와 LSN|로그 위치(LSN)]]다.

| 조회 시점 | 첫 미반영 | 최신 변경 |
|---|---:|---:|
| 100 삽입 후 커밋 | 23914958 | 23921874 |
| 80으로 변경 후 커밋 | 23914958 | 23922433 |
| 75로 변경 후 커밋 | 23914958 | 23924172 |
| 이후 플러시 완료 | 0 | 23924172 |

여기서는 세 번 커밋하는 동안 최신 위치만 앞으로 갔다. `OLDEST_MODIFICATION`이 0으로 돌아온 뒤에도 페이지는 LRU에 있었다. 플러시가 더 일찍 끝나면 중간 조회에서도 0이 보일 수 있다. [[체크포인트와 장애 복구#체크포인트가 필요한 이유|두 페이지의 미반영 변경이 복구 시작 위치를 제한하는 예]]

### Q. 버퍼풀 인스턴스를 여러 개로 나누면 항상 유리한가?
내부 잠금 경합이 작다면 나누는 이득도 작다. 너무 잘게 나누면 인스턴스별 유효 캐시가 작아지고 관리 비용이 늘 수 있다. MySQL 8.4는 인스턴스당 최소 1 GiB를 권장하며 전체 버퍼풀이 1 GiB 이하이면 기본값은 1개다.

### Q. `innodb_page_size`를 정할 때 무엇을 비교할까?
기본 16 KiB보다 작게(4 KiB, 8 KiB) 잡으면 작은 임의 쓰기에서 불필요한 I/O나 페이지 내 경합을 줄일 수 있다. 32 KiB·64 KiB는 스캔·대량 갱신에 유리할 수 있지만 읽고 쓰는 단위가 커지므로 실제 워크로드로 비교한다. MySQL 8.4는 **32 KiB·64 KiB 페이지**에서 `ROW_FORMAT=COMPRESSED`를 지원하지 않는다. `innodb_page_size`는 인스턴스 초기화 전에 결정하며 이후 변경할 수 없다.

### Q. 적중률 99%인데도 왜 느릴까?
전체 읽기가 많으면 나머지 1%도 큰 부하다. 먼저 **초당 미스 횟수**를 구한다.

MySQL 8.4에서 같은 구간의 `Innodb_buffer_pool_read_requests` 증가량이 논리 읽기, `Innodb_buffer_pool_reads` 증가량이 버퍼풀 미스다. 미스를 구간 길이(초)로 나누면 초당 미스가 된다. 1초 동안 논리 읽기 1만 회 중 미스 100회, 100만 회 중 미스 1만 회는 적중률이 모두 99%지만 초당 미스는 100배 차이다.

운영체제나 장치 캐시도 있어 미스 수만으로 실제 디스크의 초당 입출력 횟수(IOPS)를 알 수 없다. `Innodb_buffer_pool_wait_free`가 늘면 새 페이지를 위한 공간을 확보하느라 더티 페이지 정리를 기다렸는지 확인한다.

MySQL 8.4.13 단독 인스턴스에서 `shop.orders`에 6,000행을 넣고, 시작 시 버퍼풀 사전 로드를 끈 채 정상 재시작했다. `SHOW CREATE TABLE`로 테이블을 먼저 연 뒤 기본 키 조회 `SELECT quantity FROM shop.orders WHERE id=4096`을 연속으로 실행하자 두 번 모두 `3`을 반환했다. 각 조회 앞뒤의 `SHOW GLOBAL STATUS` 값으로 증가량을 비교했다.

| 조회 | 논리 읽기 증가 | 버퍼풀 미스 증가 |
|---|---:|---:|
| 재시작 뒤 첫 조회 | 3 | 3 |
| 즉시 같은 조회 | 2 | 0 |

두 번을 합친 적중률은 **논리 읽기 5회 중 적중 2회**로 `1 − 3 ÷ 5 = 40%`다. 조회별 0%와 100%를 단순 평균하면 서로 다른 분모를 놓친다. 전역 카운터에는 같은 인스턴스의 다른 요청과 배경 작업도 섞인다.

**쓰기 지연은 적중률로 설명하기 어렵다.** 더티 페이지를 내보내는 속도와 `innodb_io_capacity` 설정을 비교하고, 같은 페이지에 쓰기가 몰릴 때 내부 자료구조를 보호하는 래치(latch)의 경합도 확인한다.

### Q. 보조 인덱스의 변경은 언제 change buffer에 쌓일까?
변경 버퍼를 켰고 인덱스와 연산이 지원 대상이라면 버퍼풀에 없는 페이지의 변경을 따로 보관했다가 나중에 병합한다. 이미 버퍼풀에 있는 페이지는 직접 수정한다. MySQL 8.4에서 `innodb_change_buffering`의 기본값은 `none`이다. 보조 인덱스나 기본 키에 내림차순 열이 있으면 그 보조 인덱스는 제외된다.

## 관련 개념
- [인덱스와 B+Tree](../관계형%20DB%20기초/인덱스와%20B+Tree.md)
- [WAL과 트랜잭션 로그](WAL과%20트랜잭션%20로그.md)
- [체크포인트와 장애 복구](체크포인트와%20장애%20복구.md)
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)

## 참고 자료

### 버퍼풀의 페이지와 목록

- [MySQL 8.4 Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html) — 페이지 캐싱·LRU·미드포인트, 스캔에 의한 기존 페이지 축출.
- [MySQL 8.4 INNODB_BUFFER_PAGE_LRU](https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-buffer-page-lru-table.html) — 테이블스페이스, 페이지 번호, `IS_OLD`와 페이지별 변경 위치.
- [MySQL 8.4.13 버퍼풀 승격 판단](https://github.com/mysql/mysql-server/blob/mysql-8.4.13/storage/innobase/include/buf0buf.ic#L180-L203) — 퇴출 시작 전의 조기 반환과 첫 접근 뒤 지난 시간의 비교.
- [MySQL 8.4.13 buf0flu.cc](https://github.com/mysql/mysql-server/blob/mysql-8.4.13/storage/innobase/buf/buf0flu.cc#L563-L575) — 페이지에 미반영 변경의 첫 LSN을 기록하고 Flush List에 추가하는 순서.
- [MySQL 8.4 Buffer Pool Flushing](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-flushing.html) — LRU scan·dirty 비율·adaptive flush.

### 클러스터드 키와 인스턴스

- [MySQL 8.4 Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) · [INNODB_INDEXES](https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-indexes-table.html) — 클러스터드 키의 선택 순서와 메타데이터의 이름·유형.
- [MySQL 8.4 Generated Invisible Primary Keys](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/create-table-gipks.html) — 자동 생성 설정과 명시적 기본 키가 없는 새 InnoDB 테이블의 `my_row_id`.
- [MySQL 8.4 Multiple Buffer Pool Instances](https://dev.mysql.com/doc/refman/8.4/en/innodb-multiple-buffer-pools.html) — 인스턴스별 내부 목록과 페이지의 해시값에 따른 배정.
- [MySQL 8.4 InnoDB Variables](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/innodb-parameters.html) — `innodb_page_size` 기본 16 KiB와 32/64 KiB 압축 제한, 버퍼풀 인스턴스·dump/load 기본값.
- [MySQL 8.4 Buffer Pool Resize](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-resize.html) — 청크 크기와 인스턴스 수에 따른 조정 단위·조정 중 대기·진행 상태.
- [MySQL 8.4 Dedicated Server](https://dev.mysql.com/doc/refman/8.4/en/innodb-dedicated-server.html) — 자동 버퍼풀·redo 산정.

### 재시작과 측정·보조 인덱스

- [MySQL 8.4 Saving and Restoring the Buffer Pool State](https://dev.mysql.com/doc/refman/8.4/en/innodb-preload-buffer-pool.html) — 페이지 번호 목록 저장, 재시작·실행 중 비동기 로드.
- [MySQL 8.4 Server Status Variables](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html) — 버퍼풀의 논리 읽기, 논리 읽기 미스, 여유 페이지 대기 누적 지표.
- [MySQL 8.4 Change Buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-change-buffer.html) — 보조 인덱스에서 변경을 버퍼링하는 조건과 `innodb_change_buffering` 기본값 `none`.
