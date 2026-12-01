---
category: "데이터베이스/저장 엔진과 로그"
tags: ["database", "innodb", "버퍼풀", "mysql", "저장엔진"]
updated: 2026-12-01
---

# InnoDB 저장 구조와 버퍼풀

## 핵심 정의
MySQL의 기본 저장 엔진 InnoDB는 데이터와 인덱스를 페이지(page, 기본 16 KiB) 단위로 읽고 쓴다. 버퍼풀(buffer pool)은 이 페이지를 메모리에 보관한다. 행 하나를 조회할 때도 그 행이 담긴 페이지가 이미 버퍼풀에 있으면 같은 페이지를 디스크에서 다시 읽지 않아도 된다.

쓰기도 버퍼풀을 거친다. 메모리에서 수정해 디스크 사본과 달라진 페이지를 더티 페이지(dirty page)라 하며, 나중에 디스크에 기록한다. 페이지 안에서 키를 찾는 구조는 [[인덱스와 B+Tree]]에서 다룬다.

## 동작 원리 / 구조

### 페이지와 테이블스페이스
InnoDB는 테이블스페이스(tablespace) 안의 페이지에 데이터를 저장한다. 기본 페이지 크기는 16 KiB다. 클러스터드 인덱스(clustered index)의 내부 노드는 다음 페이지를 가리키고 리프는 행을 담는다. 큰 가변 길이 값은 별도 페이지에 저장될 수 있다.

**어느 키가 행을 정렬하는가?** MySQL 8.4.13에서 자동 비가시 기본 키 생성(`sql_generate_invisible_primary_key`)을 끄고 빈 테이블 세 개를 만들었다. `INFORMATION_SCHEMA.INNODB_INDEXES`에서 확인한 결과다.

| 선언한 후보 키 | 실제 클러스터드 인덱스 |
|---|---|
| `id PRIMARY KEY`와 다른 고유 키 | `PRIMARY` |
| 기본 키 없이 `code NOT NULL`에 `UNIQUE uq_code(code)` | `uq_code` |
| 기본 키 없이 NULL 허용 `code`에 같은 UNIQUE | 숨겨진 `GEN_CLUST_INDEX` |

기본 키가 없으면 모든 키 컬럼이 `NOT NULL`인 첫 번째 UNIQUE 인덱스를 고른다. 마지막 테이블에는 `code=NULL`인 두 행이 함께 들어갔다. 이 경우 InnoDB는 내부 6바이트 행 ID로 각 행을 찾는다. 보조 인덱스 항목은 해당 테이블의 클러스터드 키를 함께 보관한다.

### 버퍼풀 내부 리스트
버퍼풀은 페이지를 관리하기 위해 세 개의 리스트를 유지한다.

```mermaid
flowchart TD
    accTitle: 버퍼풀의 빈 블록이 더티 페이지였다가 재사용되는 순서
    accDescr: 빈 블록에 페이지를 읽으면 LRU 목록에 들어간다. 수정하면 Flush 목록에도 들어간다. 필요한 redo와 페이지를 기록하면 Flush 목록에서 빠지지만 LRU에는 남아, 이후 퇴출될 때 블록을 돌려준다.
    F["Free List의 빈 블록"] --> P["페이지 적재<br/>LRU List에 추가"]
    P -->|페이지 수정| D["dirty 상태<br/>LRU List와 Flush List 양쪽에 포함"]
    D -->|필요한 redo 동기화 후 페이지 쓰기| C["추가 변경이 없으면 clean 상태<br/>Flush List에서 제거, LRU List에는 남음"]
    C -->|나중에 퇴출| F
```

- **Free List**: 아직 아무 데이터도 담기지 않은 빈 블록 목록. 새 페이지를 읽어올 때 여기서 꺼내 쓴다.
- **LRU List**: 단순 LRU가 아니라 미드포인트 삽입(midpoint insertion) 전략을 쓴다. 리스트를 new sublist(약 5/8, 자주 접근되는 hot 페이지)와 old sublist(약 3/8)로 나누고, 새로 읽은 페이지는 항상 old sublist의 head(미드포인트)에 삽입한다. 처음 접근한 뒤 `innodb_old_blocks_time`(MySQL 8.4 기본 1000ms) 이상 지난 시점에 old sublist에서 다시 접근되어야 new sublist로 승격된다. 이 설계 덕분에 전체 테이블 스캔이나 백업 작업이 한 번만 읽는 페이지의 승격을 억제해 hot 데이터 축출을 줄인다. 캐시 오염을 완전히 막는 보장은 아니다.
- **Flush List** — 디스크에 반영할 더티 페이지(dirty page) 목록이다. 페이지마다 아직 저장하지 않은 최초 변경의 위치(`oldest_modification`)를 기록한다. MySQL 8.4는 동시 등록을 위해 목록 순서를 완화하며, 체크포인트 위치를 계산할 때 가장 오래된 미반영 변경을 보수적으로 추정한다([[체크포인트와 장애 복구]] 참고).

Free List가 부족하면 LRU에서 축출 가능한 페이지를 확보하고 필요하면 더티 페이지를 플러시한다. `innodb_lru_scan_depth`는 페이지 할당 요청마다 탐색할 고정 길이가 아니라, 페이지 클리너가 인스턴스별 LRU를 탐색해 플러시할 페이지를 찾는 배경 작업의 깊이를 조절한다.

### 버퍼풀 인스턴스와 청크
대용량 버퍼풀에서 단일 뮤텍스로 인한 경합을 줄이기 위해 `innodb_buffer_pool_instances`로 버퍼풀을 여러 개의 독립적인 인스턴스로 분할할 수 있다(각 인스턴스가 자체 LRU/Free/Flush 리스트를 가짐). 또한 `innodb_buffer_pool_chunk_size` 단위로 청크를 나눠 버퍼풀 크기를 온라인으로 동적 조정(resize)할 수 있다.

MySQL 8.4에서 전체 버퍼풀 용량은 청크 크기와 인스턴스 수의 곱에 맞춰 조정된다. 설정값이 배수에 맞지 않으면 실제 용량이 더 커질 수 있으므로 적용 뒤 `@@innodb_buffer_pool_size`를 확인한다. 실행 중 크기를 조정하는 경우 활성 트랜잭션을 기다리고, 조정 단계에 따라 새 요청도 대기할 수 있다. `Innodb_buffer_pool_resize_status_code`와 애플리케이션 지연을 함께 관측한다.

## 실무 관점
- `innodb_buffer_pool_size`는 InnoDB 성능에 가장 큰 영향을 주는 단일 설정이다. 전용 DB 서버라면 물리 메모리의 50~75% 수준으로 잡는 것이 일반적인 출발점이며, MySQL 8.0부터는 `innodb_dedicated_server=ON`으로 서버 메모리를 감지해 버퍼풀/redo 로그 용량을 자동 산정할 수도 있다.
- 버퍼풀이 작업셋(working set)보다 작으면 캐시 미스가 늘어 디스크 I/O가 급증하고, 특히 풀스캔성 배치 쿼리가 실행될 때 기존 hot 페이지를 밀어내는 캐시 오염(cache pollution)이 발생할 수 있다. 미드포인트 삽입과 `innodb_old_blocks_time` 조정은 오염을 완화하는 수단이다. 스캔 범위·배치 동시성을 줄이거나 실행 시간대를 분리하고, 자원 격리가 필요하면 별도 DB 인스턴스의 읽기 복제본을 검토한다. 같은 MySQL 인스턴스에서 커넥션만 분리해도 버퍼풀과 I/O 자원은 격리되지 않는다. 여러 버퍼풀 인스턴스도 페이지를 해시로 배정하므로 세션별 전용 캐시가 아니다.
- 재시작한 버퍼풀을 다시 채울 때 InnoDB는 종료 전에 기억해 둔 페이지 번호를 활용할 수 있다. 아래 두 설정은 MySQL 8.4에서 기본으로 켜져 있다.

  ```sql
  SELECT @@GLOBAL.innodb_buffer_pool_dump_at_shutdown;
  SELECT @@GLOBAL.innodb_buffer_pool_load_at_startup;
  ```

  첫 설정은 종료 시 최근 사용 페이지의 테이블스페이스 ID와 페이지 번호를 기록한다. 둘째는 다음 시작 시 해당 페이지를 데이터 파일에서 다시 읽는다. `innodb_buffer_pool_dump_now`로 수동 덤프하면 `ib_buffer_pool` 각 줄의 두 번호를 확인할 수 있다. 장애 복구용 데이터 페이지와 redo는 별도로 보존한다.
- 더티 페이지 플러시가 늦어지면 체크포인트가 몰려 쓰기 지연이 튈 수 있다. 더티 페이지 비율 목표를 정하는 `innodb_max_dirty_pages_pct`와 I/O 용량 설정은 [[체크포인트와 장애 복구]]에서 구분한다.
- `SHOW ENGINE INNODB STATUS`의 버퍼풀 항목에서 적중률과 변경 페이지 수를 본다. 아래 뷰로 LRU의 페이지 상태까지 조회할 수 있지만 내부 자료구조를 잠그므로 큰 풀에서 반복 조회하면 부하가 생긴다.

  ```sql
  SELECT SPACE, PAGE_NUMBER, PAGE_TYPE
  FROM information_schema.INNODB_BUFFER_PAGE_LRU
  LIMIT 10;
  ```

## 심화 Q&A

### Q. 왜 InnoDB는 단순 LRU 대신 미드포인트 삽입 전략을 쓰는가?
A. 순수 LRU라면 대량의 페이지를 한 번씩만 읽는 전체 테이블 스캔이나 백업 작업이 리스트 head를 모두 차지해, 실제로 반복 접근되는 hot 데이터를 몰아내는 캐시 오염이 발생한다. 리스트를 new/old sublist로 나누고 새로 읽은 페이지를 old sublist에만 넣어 "검증 기간"을 거치게 하면, 한 번만 읽히고 마는 페이지는 승격되지 못한 채 자연스럽게 축출되고, 실제로 반복 접근되는 데이터만 new sublist로 올라가 보호된다.

### Q. 더티 페이지는 언제 디스크에 반영되는가? COMMIT 시점에 바로 쓰이는가?
A. `innodb_flush_log_at_trx_commit=1`이고 저장장치의 flush가 정상이라면 COMMIT은 변경을 복구할 redo 로그의 지속화를 기다린다. 버퍼 풀의 더티 페이지는 백그라운드에서 디스크에 반영한다.

같은 페이지가 여러 번 바뀌면 변경을 모아 쓰고, 체크포인트가 진행될 때도 필요한 페이지를 내보낸다. [[WAL과 트랜잭션 로그]], [[체크포인트와 장애 복구]]

### Q. 버퍼풀 인스턴스를 여러 개로 나누면 항상 유리한가?
A. 아니다. 버퍼풀 인스턴스 분할은 동시 접근이 많은 버퍼풀에서 내부 락 경합을 줄이는 목적이다. 너무 잘게 나누면 인스턴스별 유효 캐시가 작아지고 관리 비용이 늘 수 있다. MySQL 8.4는 효율을 위해 인스턴스당 최소 1 GiB를 권장하며 전체 버퍼풀이 1 GiB 이하이면 기본 인스턴스 수는 1이다. 큰 버퍼풀도 경합과 메모리 분포를 측정한 뒤 나눈다.

### Q. 페이지 크기(innodb_page_size)를 바꾸면 어떤 트레이드오프가 생기는가?
A. 기본 16 KiB보다 작게(4 KiB, 8 KiB) 잡으면 작은 임의 쓰기에서 불필요한 I/O나 페이지 내 경합을 줄일 수 있다. 32 KiB·64 KiB는 스캔·대량 갱신에 유리할 수 있지만 읽고 쓰는 단위가 커지므로 실제 워크로드로 비교한다. **MySQL 8.4는 32 KiB·64 KiB 페이지에서 `ROW_FORMAT=COMPRESSED`를 지원하지 않는다.** 큰 페이지가 항상 압축에 유리하다는 뜻은 아니다. `innodb_page_size`는 인스턴스 초기화 전에 결정하며 이후 변경할 수 없다.

### Q. 버퍼풀 히트율이 99%인데도 성능이 나쁘다면 무엇을 의심해야 하는가?
A. 히트율만으로는 부족하다. 더티 페이지 비율이 높아 체크포인트가 자주 강하게 발생하고 있는지, `innodb_io_capacity`가 디스크 실제 IOPS 대비 너무 낮게/높게 잡혀 백그라운드 플러시가 병목인지, 또는 특정 핫 페이지(예: auto-increment PK의 마지막 페이지)에 쓰기가 몰려 내부 래치(latch) 경합이 발생하는지를 함께 봐야 한다. 히트율은 "읽기 캐시 효율"만 보여줄 뿐 쓰기 경로의 병목은 드러내지 못한다.

### Q. 세컨더리 인덱스에 대한 쓰기도 버퍼풀을 거치는가, change buffer는 무엇인가?
A. MySQL 8.4의 `innodb_change_buffering` 기본값은 `none`이므로 디스크에만 있는 보조 인덱스 페이지의 변경이 기본적으로 적립된다고 볼 수 없다. 이 기능을 켰고 인덱스와 연산이 지원 대상일 때, 버퍼풀에 없는 페이지의 변경을 임시 저장한 뒤 나중에 페이지로 병합한다. 이미 메모리에 있는 페이지는 직접 수정한다. 적용할 연산(insert/delete/purge)과 unique·descending 인덱스의 제약도 확인한다.

## 관련 개념
- [인덱스와 B+Tree](../관계형%20DB%20기초/인덱스와%20B+Tree.md)
- [WAL과 트랜잭션 로그](WAL과%20트랜잭션%20로그.md)
- [체크포인트와 장애 복구](체크포인트와%20장애%20복구.md)
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)

## 참고 자료

- [MySQL 8.4 Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) · [INNODB_INDEXES](https://dev.mysql.com/doc/refman/8.4/en/information-schema-innodb-indexes-table.html) — 클러스터드 키의 선택 순서와 메타데이터의 이름·유형.
- [MySQL 8.4 Multiple Buffer Pool Instances](https://dev.mysql.com/doc/refman/8.4/en/innodb-multiple-buffer-pools.html) — 인스턴스별 내부 목록·페이지 해시 배정; 세션별 할당이 아니다.
- [MySQL 8.4 Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html) — 페이지 캐싱·LRU·미드포인트, 스캔에 의한 기존 페이지 축출.
- [MySQL 8.4 InnoDB Variables](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html) — `innodb_page_size` 기본 16 KiB와 32/64 KiB 압축 제한, 버퍼풀 인스턴스·dump/load 기본값.
- [MySQL 8.4 Saving and Restoring the Buffer Pool State](https://dev.mysql.com/doc/refman/8.4/en/innodb-preload-buffer-pool.html) — 페이지 번호 목록 저장, 재시작·실행 중 비동기 로드.
- [MySQL 8.4 Buffer Pool Flushing](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-flushing.html) — LRU scan·dirty 비율·adaptive flush.
- [MySQL 8.4 buf0flu.cc](https://github.com/mysql/mysql-server/blob/8.4/storage/innobase/buf/buf0flu.cc) — 페이지의 미반영 위치와 Flush List 등록 순서.
- [MySQL 8.4 Buffer Pool Resize](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-resize.html) — 청크 크기와 인스턴스 수에 따른 조정 단위·조정 중 대기·진행 상태.
- [MySQL 8.4 Change Buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-change-buffer.html) — 기본 none·적용 조건.
- [MySQL 8.4 Dedicated Server](https://dev.mysql.com/doc/refman/8.4/en/innodb-dedicated-server.html) — 자동 버퍼풀·redo 산정.
