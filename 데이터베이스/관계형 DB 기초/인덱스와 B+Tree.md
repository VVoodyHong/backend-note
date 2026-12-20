---
category: "데이터베이스/관계형 DB 기초"
tags: ["database", "index", "b-plus-tree", "performance-tuning", "rdb"]
aliases: ["B+Tree", "B+ 트리"]
updated: 2026-12-20
---

# 인덱스와 B+Tree

## 핵심 정의
인덱스(index)는 원하는 키 값의 행을 찾으려고 테이블과 함께 유지하는 자료구조다. B+Tree는 정렬된 키를 여러 갈래로 나눠 관리한다. 원하는 범위의 시작점까지 몇 단계만 내려간 뒤, 실제 항목이 있는 맨 아래의 리프 노드(leaf node)를 이어 읽을 수 있다. MySQL InnoDB와 PostgreSQL의 기본 B-tree 계열 인덱스가 이 구조를 사용한다.

## 동작 원리 / 구조

### B+Tree 구조 특징
가격이 70 이상 90 미만인 상품을 찾는다. 내부 노드(internal node)는 경계 키와 자식 페이지 위치로 탐색 방향을 알려 준다. **검색 조건에 맞는 항목은 리프에서 읽는다.** [[#클러스터드 인덱스 vs 넌클러스터드 인덱스|가격 80에서 상품 ID 42를 찾는 경로]]는 리프에 어떤 정보가 있느냐에 따라 달라진다.

```mermaid
graph TD
    accTitle: B+Tree에서 70 이상 90 미만을 읽는 경로
    accDescr: 루트의 50과 100 사이로 내려가 내부 노드의 80을 기준으로 왼쪽 리프에서 70을 찾는다. 다음 리프에서 80을 읽고, 상한 90은 제외하고 멈춘다.
    Root["루트 [50, 100]"] -->|"50 이상, 100 미만"| N["내부 노드 [80]"]
    N -->|"70은 80 미만"| L["리프 [60, 70]<br/>70 반환"]
    N --> R["리프 [80, 90]<br/>80 반환, 90에서 종료"]
    L -. 다음 리프 .-> R
```

#### 범위의 첫 값은 트리에서, 다음 값은 리프에서

그림은 `price >= 70 AND price < 90`에 필요한 부분만 남겼다. 내부 노드의 80을 보고 70이 있는 왼쪽 리프로 내려간다. 이후 점선을 따라 다음 리프로 이동해 80을 읽는다. 내부 노드에 같은 80이 있어도 결과가 두 번 나오지 않는다. 상한 90은 제외한다.

페이지 하나에서 갈라지는 자식 수를 팬아웃(fan-out)이라고 한다. 많은 자식을 가리킬 수 있으면 적은 높이로도 많은 키를 다룬다. 실제 디스크 I/O는 트리 높이 외에 키 크기, 캐시 적중, 리프에서 행을 찾는 비용과 가시성 검사에 따라 달라진다.

### 클러스터드 인덱스 vs 넌클러스터드 인덱스
- **클러스터드 인덱스**(clustered index)는 리프에 행 데이터를 저장한다. 큰 가변 길이 값은 별도 페이지에 둘 수 있다. InnoDB에서는 테이블마다 하나이며 기본 키(PK)를 선언하면 그 키를 쓴다.
- InnoDB 보조 인덱스(secondary index)의 리프에는 인덱스 키와 행을 찾을 클러스터드 키가 있다. 보조 인덱스에 없는 값을 읽거나 [[MVCC#핵심 정의|현재 트랜잭션에 보이는 행 버전]]을 따로 확인할 때 이 키로 클러스터드 인덱스를 다시 조회한다(lookup). 명시적 PK가 없는 경우는 [[InnoDB 저장 구조와 버퍼풀#클러스터드 키의 선택 조건|클러스터드 키 선정 예]]를 참고한다.

MySQL과 PostgreSQL의 새 연결에서 같은 가격 범위로 상품 ID를 조회한다. 각 DB에서 마지막 `SELECT` 앞에 `EXPLAIN`을 붙이면 선택한 실행 계획도 볼 수 있다.

```sql
CREATE TEMPORARY TABLE tree_item(id int PRIMARY KEY, price int);
INSERT INTO tree_item VALUES (42, 80), (30, 60), (39, 70), (52, 90);
CREATE INDEX tree_price ON tree_item(price);

SELECT id FROM tree_item
WHERE price >= 70 AND price < 90
ORDER BY price;
```

두 결과는 모두 39, 42 순서다. 가격 80을 찾은 뒤 ID 42를 얻는 경로를 비교한다.

| DB | 가격 인덱스에서 확인할 수 있는 정보 |
|---|---|
| MySQL 8.4.13 InnoDB | 가격 80과 기본 키 42. 이 조회의 `Extra`에 `Using index`가 표시됐다. |
| PostgreSQL 19 | 가격 80과 테이블의 행 위치. ID 42는 테이블에서 읽어야 한다. |

PostgreSQL 19.0에서 `pageinspect` 확장의 `bt_page_items`로 가격 80의 리프를 읽었다. 테이블의 `ctid`는 실제 행을 담은 힙(heap)에서 행 버전의 위치를 나타내는 튜플 식별자(tuple identifier, TID)다. 리프가 가리킨 `(0,1)`은 힙 0번 블록의 첫 번째 위치다.

**상품 42의 메모만 바꿔도 가격 인덱스를 다시 쓸까?** 위 임시 테이블에 `ALTER TABLE tree_item ADD COLUMN note text`로 인덱스가 없는 열을 추가했다. 메모에 `label`을 넣은 뒤 가격을 81로 바꿨다. 각 단계에서 새로 조회한 `ctid`와 현재 가격의 리프 항목을 대조했다.

| 상품 42의 상태 | 행 위치 | 리프가 가리킨 위치 |
|---|---|---|
| 가격 80 | `(0,1)` | `(0,1)` |
| 메모만 변경 | `(0,5)` | `(0,1)` |
| 가격 81로 변경 | `(0,6)` | `(0,6)` |

메모를 바꿀 때는 같은 페이지에 여유가 있어 이전 위치에서 새 버전을 따라가는 [[MVCC#Q. PostgreSQL의 MVCC 방식은 인덱스에도 영향을 주는가?|힙 전용 튜플(HOT) 갱신]]이 일어났다. 가격까지 바꾸자 81을 찾을 새 리프 항목이 생겼다. 이 위치들은 실험에서 관찰한 값이다. 상품을 계속 식별하는 키는 ID 42다.

### 복합 인덱스와 컬럼 순서
복합 인덱스 `(a, b, c)`는 `a`가 같은 구간에서 `b` 순서로, 다시 `b`가 같은 구간에서 `c` 순서로 정렬된다. 이 때문에 앞쪽 열부터 조건을 지정하면 검색 범위를 좁히기 쉽다(선두 열 원칙, leftmost prefix rule).

차량별 요청을 `(vehicle_id, requested_at)` 순으로 정렬하면 같은 차량의 요청 시간이 한곳에 모인다. 아래는 한 날에 들어온 요청 여섯 건의 인덱스 키를 시간만으로 줄여 쓴 예다.

```text
(A, 09:00)  (A, 10:00)  (A, 11:00)
(B, 09:00)  (B, 10:00)  (B, 11:00)
```

| 검색 조건 | 이 인덱스에서 좁힐 수 있는 연속 범위 | 일치하는 키 |
|---|---|---|
| 차량 A | A 그룹 전체 | A의 09:00, 10:00, 11:00 |
| 차량 A, 10시 이상 11시 미만 | A 그룹에서 10시부터 11시 직전까지 | A의 10:00 |
| 차량 조건 없이 10시 이상 11시 미만 | 차량별로 시간이 정렬되어 있으므로 A와 B의 10:00을 하나의 좁은 연속 범위로 묶기 어렵다 | A와 B의 10:00 |

세 번째 조회도 인덱스 전체를 읽거나 차량별로 탐색을 반복하는 건너뛰기 스캔(skip scan)을 쓸 수 있다. MySQL 8.4와 PostgreSQL 18 이상에서 선택은 데이터 분포와 쿼리에 따라 다르다. [[#Q. 상태 조건이 없어도 복합 인덱스로 날짜를 찾을 수 있을까?|PostgreSQL에서 첫 열 조건 없이 10행을 찾은 사례]]에서는 탐색이 네 번이었다.

## 실무 관점
- 인덱스를 추가하면 저장 공간과 새 행을 넣는 비용이 늘어난다. 갱신할 때는 어떤 열을 바꿨는지, [[커버링 인덱스#INCLUDE가 쓰기에 주는 비용|자주 바뀌는 값도 인덱스에 넣었는지]] 확인한다.
- `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`에 자주 쓰는 열을 기준으로 설계한다. [[#Q. 잘 쓰이지 않는 인덱스를 지우기 전에 무엇을 볼까?|조회 횟수가 적은 인덱스]]는 관찰 기간도 함께 본다.
- 흔한 실수: 인덱스 컬럼에 함수나 형변환을 적용(`WHERE DATE(created_at) = ...`, `WHERE CAST(col AS CHAR) = ...`)하면 일반 인덱스로 그 조건의 탐색 범위를 좁히기 어려워질 수 있다. 전체 인덱스 스캔이나 다른 조건의 인덱스까지 불가능해지는 것은 아니다. 일치하는 표현식 인덱스를 만들거나 원래 컬럼의 범위 조건으로 바꾸고 실행 계획을 비교한다.

- 상태가 몇 종류뿐이어도 드문 상태만 조회하면 처리할 행이 적을 수 있다. 자주 조회하는 상태가 테이블 대부분을 차지하면 풀스캔이 유리할 수 있고, 상태와 날짜 범위를 함께 조회한다면 `(status, created_at)`으로 실제 탐색 구간을 좁힐 수 있다. [[인덱스 설계 전략#카디널리티와 선택도(Selectivity)|같은 데이터의 통과 비율 예시]]
- [[커버링 인덱스]]는 조회에 필요한 값을 인덱스에서 제공한다. PostgreSQL과 InnoDB 모두 값이 보이는 버전인지 확인하러 테이블 본문에 접근할 수 있다.
- JPA/Hibernate 환경에서는 `@Table(indexes = ...)`로 스키마 생성 시 인덱스를 명시할 수 있지만, 실제 서비스에서는 마이그레이션 도구(Flyway, Liquibase)로 인덱스를 명시적으로 관리하는 것이 안전하다.

### 문자열을 찾을 때 먼저 정할 것

PostgreSQL 19에서 상품명 `title`에 `COLLATE "C"`와 일반 B-tree 인덱스를 적용했다. 1만 건 중 `book`, `notebook`, `bookcase` 세 이름에만 `book`이 들어 있다. 세 검색 조건은 같은 데이터에서 다음 상품을 반환했다.

| 검색 계약 | PostgreSQL의 조건 예 | 실제 일치한 상품명 |
|---|---|---|
| 이 접두사로 시작 | `title LIKE 'book%'` | book, bookcase |
| 중간 어디에나 포함 | `title LIKE '%book%'` | book, bookcase, notebook |
| 독립된 검색어 일치 | `simple` 설정으로 토큰을 나눠 `book` 검색 | book |

첫 조건은 인덱스 범위 `['book', 'bool')`로 두 행을 찾았다. 두 번째 조건은 이 데이터에서 전체 스캔을 선택해 9,997행을 걸렀다. 중간 문자열 일치에는 `pg_trgm`의 GIN·GiST 인덱스를 검토할 수 있다. 전문 검색은 텍스트를 검색어 단위로 나누므로 같은 입력에 다른 결과를 낼 수 있다.

같은 분포에서 `title LIKE 'book%'`에 `ORDER BY title`을 붙였다. PostgreSQL 19.0에서 `title`의 정렬 규칙과 인덱스의 연산자 클래스만 바꾸고, 각 경우 `VACUUM ANALYZE` 후 조회했다. 세 경우 모두 `book`, `bookcase` 순서로 반환했다.

| `title`의 정렬 규칙과 B-tree | 실행 계획 |
|---|---|
| `C`, 기본 연산자 클래스 | 인덱스 범위 탐색 |
| `en-x-icu`, 기본 연산자 클래스 | 9,998행을 거르는 `Seq Scan` 뒤 정렬 |
| `en-x-icu`, `text_pattern_ops` | 인덱스 범위 탐색 뒤 정렬 |

`text_pattern_ops`는 문자 순서로 접두사 범위를 찾는다. 조회 결과에 요구한 `en-x-icu` 순서를 제공하려면 이 계획에서는 두 행을 따로 정렬한다. [[실행 계획 읽는 법#실행 계획 확인 흐름|실제 스캔 확인]]

## 심화 Q&A

### Q. B+Tree는 범위를 어떻게 이어 읽을까?
B+Tree는 범위의 시작을 찾은 뒤 연결된 리프를 이어 읽는다. 내부 노드에도 검색 결과로 반환할 값을 두는 구조에서는 내부 노드의 항목도 순서에 맞게 방문해야 한다. 제품이 인덱스를 B-tree라고 부르더라도 리프를 연결해 두는 경우가 있다. 리프의 논리적인 이웃이 디스크에서도 연속 배치된다는 보장은 없다.

### Q. 보조 인덱스에서 본문을 다시 읽는 비용을 줄이려면?
[[커버링 인덱스#InnoDB(MySQL)의 경우|보조 인덱스에 조회할 값이 모두 있으면]] 클러스터드 인덱스에서 행을 다시 찾는 비용(lookup)을 줄일 수 있다. MySQL 8.4 InnoDB는 보조 인덱스에 삭제 표시가 있거나 페이지가 최근에 바뀌면 현재 트랜잭션에 보이는 행 버전을 확인하러 본문을 읽을 수 있다.

테이블의 상당 부분을 읽는다면 전체 스캔이 더 저렴할 수도 있다. 실제 계획과 읽은 양을 비교한다.

### Q. 상태 조건이 없어도 복합 인덱스로 날짜를 찾을 수 있을까?
`(status, created_at)`에서는 상태 조건이 없어도 **상태별로** 날짜 범위를 찾을 수 있다. 각 상태 안에서 날짜가 정렬돼 있기 때문이다. `WHERE created_at > ? ORDER BY status`는 결과의 정렬 기준도 인덱스의 첫 열과 맞는다.

비트맵 스캔은 인덱스를 사용해도 그 순서로 행을 반환하지 않는다. 이 경우 계획에 별도 정렬 노드가 생길 수 있다.

다음은 `created_at`을 증가 순번으로 단순화한 PostgreSQL 예제다. 같은 세션에서 문장을 순서대로 실행한 뒤, `VACUUM orders_btree;`를 트랜잭션 블록 밖에서 실행하고 마지막 `EXPLAIN`을 다시 비교한다.

```sql
CREATE TEMP TABLE orders_btree(status integer, created_at integer);
INSERT INTO orders_btree
SELECT i % 3, i FROM generate_series(1, 30000) AS i;
CREATE INDEX orders_btree_status_created_idx
  ON orders_btree (status, created_at);
ANALYZE orders_btree;

EXPLAIN (ANALYZE, COSTS OFF)
SELECT status, created_at
FROM orders_btree
WHERE created_at > 29990
ORDER BY status;
```

PostgreSQL 18.7·19.0에서 `VACUUM` 전에는 `Bitmap Index Scan` 위에 `Bitmap Heap Scan`과 `Sort`가 있었다. 이후에는 `Index Only Scan`으로 읽어 별도 `Sort`가 없었다.

두 계획 모두 후행 조건을 사용해 10행을 찾았고, 인덱스 노드에 `Index Searches: 4`가 표시됐다. 조건에 맞는 행을 찾는 경로와 결과를 정렬하는 경로를 따로 확인한다.

### Q. 인덱스를 추가해도 전체를 읽는다면?
[[실행 계획 읽는 법#Q. `rows` 추정치와 실제 처리 행 수가 크게 차이 나면 항상 통계 문제인가?|예상 행 수와 실제 행 수]]를 먼저 대조한다. 예상치가 크게 빗나가면 통계가 오래됐는지 확인하고 MySQL의 `ANALYZE TABLE`이나 PostgreSQL의 `ANALYZE`로 갱신한다.

예상치가 맞아도 테이블 대부분을 읽는다면 순차 스캔이 더 저렴할 수 있다. 반대로 몇 행만 찾는데도 넓게 읽는다면 인덱스와 비교한 식의 함수·형변환, 복합 인덱스의 선행 열 조건을 본다. 선행 조건이 없는 경우에는 앞 예처럼 실제 탐색 횟수도 함께 확인한다.

### Q. 유니크 인덱스는 다른 트리 구조를 쓸까?
두 인덱스 모두 B-tree를 쓸 수 있다. 유니크 인덱스는 쓰기 때 중복을 검사한다. 예를 들어 `(학생, 강좌)`가 유일하면 두 값을 모두 지정한 비NULL 등호 조회는 최대 한 건이다. 학생만 지정하면 여러 강좌가 나올 수 있다. [[ERD 설계와 다대다 관계 처리#카디널리티 표기와 분해|같은 학생의 수강 두 건]]

PostgreSQL 19 B-tree에서는 같은 키 값의 여러 인덱스 항목을 키 하나와 행 위치 목록으로 합치는 중복 제거(deduplication)가 기본 활성화된다. 유니크 인덱스에도 이전 행 버전의 항목이 일시적으로 남아 이 최적화가 적용될 수 있다. `INCLUDE`가 있는 인덱스는 중복 제거를 지원하지 않으므로, 중복이 많은 키에 포함 컬럼을 추가할 때는 커버링 효과와 인덱스 크기를 함께 측정한다.

### Q. 잘 쓰이지 않는 인덱스를 지우기 전에 무엇을 볼까?
월말 배치나 제약 유지에 쓰이는지 먼저 본다. 쿼리 로그와 MySQL의 `sys.schema_unused_indexes`·`performance_schema`, PostgreSQL의 `pg_stat_user_indexes`에서 [[인덱스 설계 전략#조회 횟수가 0인 인덱스의 삭제 판단|관찰 기간이 이런 작업을 포함하는지]] 확인한다.

비슷한 인덱스를 통합할 때는 기존 조회의 계획과 함께 쓰기 지연, [[WAL과 트랜잭션 로그|복구 로그]] 발생량, 버퍼 풀 적중률을 비교한다. 행 기반 binlog가 보조 인덱스 수만큼 늘어나는 것은 아니다.

## 관련 개념
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md) — 복합 인덱스의 앞 두 열을 바꿨을 때 어느 조회가 인덱스 전체를 읽게 되는지 비교한다.
- [실행 계획 읽는 법](실행%20계획%20읽는%20법.md)

## 참고 자료

### 페이지와 행 위치

- [PostgreSQL 19 B-tree 구조](https://www.postgresql.org/docs/19/btree.html#BTREE-STRUCTURE) · [pageinspect](https://www.postgresql.org/docs/19/pageinspect.html) · [시스템 열](https://www.postgresql.org/docs/19/ddl-system-columns.html) — 내부 페이지와 리프, 행 위치와 `ctid`의 변경 가능성.
- [MySQL 8.4 Clustered/Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) — 클러스터드 구조·PK·lookup.
- [MySQL 8.4 InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html) — 삭제 표시·페이지 변경 시 보조 인덱스에서 clustered index·undo로 가시성 확인.
- [PostgreSQL 18 Index-only Scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) — visibility map과 heap fetch.
- [PostgreSQL 19 Heap-Only Tuples](https://www.postgresql.org/docs/19/storage-hot.html) — HOT 갱신의 인덱스 열·페이지 공간 조건과 이전 위치에서 새 행 버전을 찾는 방식.

### 복합 키와 문자열 검색

- [MySQL 8.4 Range Optimization](https://dev.mysql.com/doc/refman/8.4/en/range-optimization.html) — 범위 술어·잔여 필터·skip scan·복합 키 탐색.
- [PostgreSQL 18 Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) — 선두 컬럼 및 skip scan.
- [PostgreSQL 19 Index Types](https://www.postgresql.org/docs/19/indexes-types.html) · [연산자 클래스](https://www.postgresql.org/docs/19/indexes-opclass.html) · [pg_trgm](https://www.postgresql.org/docs/19/pgtrgm.html) · [Full Text Search](https://www.postgresql.org/docs/19/textsearch-intro.html) — 고정 접두사 탐색과 정렬 규칙, 부분 문자열 인덱싱, 텍스트의 검색어 단위 처리.
- [PostgreSQL 18 Indexes on Expressions](https://www.postgresql.org/docs/18/indexes-expressional.html) — 표현식 자체를 인덱싱하는 조건.
- [PostgreSQL 19 Using EXPLAIN](https://www.postgresql.org/docs/19/using-explain.html) — 비트맵 스캔의 정렬, 여러 인덱스 탐색과 Index Searches 해석.

### 유일성과 사용 통계

- [PostgreSQL 18 Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) — 유일 제약에서 NULL을 구별하는 기본 동작과 `NULLS NOT DISTINCT`.
- [PostgreSQL 18 Unique Indexes](https://www.postgresql.org/docs/18/indexes-unique.html) — 인덱스의 유일성 보장 역할.
- [PostgreSQL 19 B-tree Deduplication](https://www.postgresql.org/docs/19/btree.html#BTREE-DEDUPLICATION) — 중복 키의 TID 목록, 유니크 인덱스의 행 버전 처리와 INCLUDE 제약.
- [PostgreSQL 18 Index Statistics](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) — 조회 통계의 의미와 관찰 범위.
