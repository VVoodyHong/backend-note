---
category: "데이터베이스/관계형 DB 기초"
tags: ["database", "index", "b-plus-tree", "성능튜닝", "rdb"]
aliases: ["B+Tree", "B+ 트리"]
updated: 2026-12-01
---

# 인덱스와 B+Tree

## 핵심 정의
인덱스(index)는 어떤 키 값의 행을 찾기 위해 테이블과 함께 유지하는 자료구조다. B+Tree는 정렬된 키를 여러 갈래로 나눠 관리한다. 원하는 범위의 시작점까지 몇 단계만 내려간 뒤, 정렬된 리프 노드(leaf node)를 이어 읽을 수 있다. MySQL InnoDB와 PostgreSQL의 기본 B-tree 계열 인덱스가 이 구조를 사용한다.

## 동작 원리 / 구조

### B+Tree 구조 특징
- 내부 노드(internal node)는 키 값과 자식 포인터만 가지며, 실제 데이터는 리프 노드에만 저장된다.
- 리프 노드끼리 양방향 또는 단방향 연결 리스트로 연결되어 있어, 범위 조건(`BETWEEN`, `>`, `ORDER BY`)을 순차 탐색으로 처리할 수 있다.
- 팬아웃(fan-out)이 커 트리 높이를 낮게 유지한다. 탐색 페이지 수는 트리 높이에 비례하지만 실제 디스크 I/O는 캐시 적중·키 폭·리프/힙 조회·MVCC 가시성 확인에 따라 달라진다.

```mermaid
graph TD
    accTitle: B+Tree에서 70 이상 90 미만을 읽는 경로
    accDescr: 루트의 50과 100 사이로 내려가 80보다 작은 리프에서 70을 찾는다. 다음 리프로 한 번 이동해 80을 읽고, 제외되는 상한 90에서 멈춘다.
    Root["루트 [50, 100]"] -->|"50 이상, 100 미만"| N["내부 노드 [80]"]
    N -->|"70은 80 미만"| L["리프 [60, 70]<br/>70 반환"]
    N --> R["리프 [80, 90]<br/>80 반환, 90에서 종료"]
    L -. 다음 리프 .-> R
```

#### 범위의 첫 값은 트리에서, 다음 값은 리프에서

그림에는 `key >= 70 AND key < 90`이 방문하는 부분만 남겼다. 내부 노드의 키는 어디로 내려갈지 판단하는 데 쓴다. 루트에서 `50`과 `100` 사이를 선택하고, `[80]` 아래의 첫 리프 `[60, 70]`에서 `70`을 찾는다. 점선으로 연결된 다음 리프 `[80, 90]`에서 `80`을 읽고 제외하는 상한 `90`에서 멈춘다. 결과에 넣은 `70`과 `80`은 모두 리프에서 읽은 값이다.

### 클러스터드 인덱스 vs 넌클러스터드 인덱스
- 클러스터드 인덱스(clustered index): 리프 노드에 행 데이터가 저장됨(큰 가변 길이 값은 별도 overflow 페이지에 저장될 수 있음). InnoDB는 기본키(PK)가 자동으로 클러스터드 인덱스가 되며, 테이블당 하나만 존재 가능.
- InnoDB 보조 인덱스(secondary index)의 리프에는 인덱스 키와 행을 찾을 클러스터드 키가 있다. 보조 인덱스에 없는 값을 읽거나 MVCC 가시성을 따로 확인할 때 이 키로 클러스터드 인덱스를 다시 조회한다(lookup). 명시적 PK가 없는 경우는 [[InnoDB 저장 구조와 버퍼풀#페이지와 테이블스페이스|클러스터드 키 선정 예]]를 참고한다.

### 복합 인덱스와 컬럼 순서
복합 인덱스 `(a, b, c)`는 `a`, `(a, b)`, `(a, b, c)` 조건의 검색에는 최적화되어 있지만 선두 컬럼이 없는 조건은 보통 탐색 범위를 좁히기 어렵다(리딩 컬럼 원칙, leftmost prefix rule). 다만 인덱스 전체 스캔·커버링·MySQL 8.4와 PostgreSQL 18의 조건부 skip scan으로 활용할 수도 있다. 컬럼 순서를 정할 때는 서로 다른 값의 수와 함께 등호 조건·범위·정렬·다른 조회의 선두 재사용을 본다.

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

표는 키의 논리적 순서와 일치 결과를 보여준다. 옵티마이저가 선택한 스캔 방식과 실제로 읽은 블록 수는 [[실행 계획 읽는 법]]에서 확인한다.

## 실무 관점
- 인덱스는 조회를 빠르게 하지만 삽입/수정/삭제 시마다 인덱스 트리도 함께 갱신해야 하므로 쓰기 비용이 늘어난다. 인덱스를 무분별하게 추가하면 오히려 쓰기 성능이 저하된다.
- `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`에 자주 쓰이는 컬럼 위주로 인덱스를 설계하고, 조회 빈도가 낮은 인덱스는 통계의 관찰 기간과 유일성·참조 제약을 함께 점검해 삭제 여부를 결정한다. MySQL의 `sys.schema_unused_indexes`, PostgreSQL의 `pg_stat_user_indexes` 같은 통계의 0만으로 삭제하지 않는다([[인덱스 설계 전략#조회 횟수가 0인 인덱스의 삭제 판단]]).
- 흔한 실수: 인덱스 컬럼에 함수나 형변환을 적용(`WHERE DATE(created_at) = ...`, `WHERE CAST(col AS CHAR) = ...`)하면 일반 인덱스로 그 조건의 탐색 범위를 좁히기 어려워질 수 있다. 전체 인덱스 스캔이나 다른 조건의 인덱스까지 불가능해지는 것은 아니다. 일치하는 표현식 인덱스를 만들거나 원래 컬럼의 범위 조건으로 바꾸고 실행 계획을 비교한다.

- 상태가 몇 종류뿐이어도 드문 상태만 조회하면 처리할 행이 적을 수 있다. 자주 조회하는 상태가 테이블 대부분을 차지하면 풀스캔이 유리할 수 있고, 상태와 날짜 범위를 함께 조회한다면 `(status, created_at)`으로 실제 탐색 구간을 좁힐 수 있다. [[인덱스 설계 전략#카디널리티와 선택도(Selectivity)|같은 데이터의 통과 비율 예시]]
- 커버링 인덱스(covering index): 조회·필터·정렬 등에 필요한 컬럼이 인덱스에 포함되어 있으면 테이블 본문(클러스터드 인덱스)까지 갈 필요 없이 인덱스만으로 값을 구할 수 있다. PostgreSQL은 visibility map 상태에 따라 heap fetch가 필요하고 InnoDB도 가시성 확인 예외가 있어 물리적 테이블 접근이 항상 0인 것은 아니다. 조회 패턴이 고정된 API라면 커버링 인덱스 설계를 우선 검토한다.
- JPA/Hibernate 환경에서는 `@Table(indexes = ...)`로 스키마 생성 시 인덱스를 명시할 수 있지만, 실제 서비스에서는 마이그레이션 도구(Flyway, Liquibase)로 인덱스를 명시적으로 관리하는 것이 안전하다.

### 문자열을 찾을 때 먼저 정할 것

상품명 1만 건 중 `book`, `notebook`, `bookcase` 세 이름에만 `book`이 들어 있다. 같은 검색창이라도 어떤 결과를 원하느냐에 따라 조건과 인덱스가 달라진다.

| 검색 계약 | PostgreSQL의 조건 예 | 실제 일치한 상품명 |
|---|---|---|
| 이 접두사로 시작 | `title LIKE 'book%'` | book, bookcase |
| 중간 어디에나 포함 | `title LIKE '%book%'` | book, bookcase, notebook |
| 독립된 검색어 일치 | `simple` 설정으로 토큰을 나눠 `book` 검색 | book |

PostgreSQL 19에서 `title`을 `COLLATE "C"`로 두고 일반 B-tree 인덱스를 만들었다. 첫 조건은 인덱스 범위 `['book', 'bool')`로 두 행을 찾았다. 두 번째 조건은 이 데이터에서 전체 스캔을 선택해 9,997행을 걸렀다. 중간 문자열 일치가 필요하면 `pg_trgm`의 GIN·GiST 인덱스를 검토한다. 전문 검색은 텍스트를 검색어 단위로 나누므로 같은 입력에 다른 결과를 낼 수 있다.

## 심화 Q&A

### Q. B+Tree가 B-Tree보다 범위 검색에 유리한 이유는 정확히 무엇인가?
A. B-Tree는 내부 노드에도 데이터가 저장되어 있어 범위 검색 시 트리를 오르내리며 여러 노드를 방문해야 한다. B+Tree는 데이터를 리프 노드에만 두고 리프끼리 연결 리스트로 이어놓았기 때문에, 시작점만 트리 탐색으로 찾으면 이후는 리프 레벨에서 순차적으로 스캔만 하면 된다. 논리적으로 순차 접근하므로 재탐색을 줄인다. 다만 리프의 논리적 이웃이 디스크에서도 연속 배치된다는 보장은 없다.

### Q. 보조 인덱스로 조회할 때 발생하는 북마크 조회(lookup)의 비용을 줄이는 방법은?
A. 커버링 인덱스로 필요한 값을 모두 제공하면 값을 얻기 위한 클러스터드 인덱스 조회를 줄일 수 있다. 다만 MySQL 8.4 InnoDB는 보조 인덱스의 삭제 표시·새로운 페이지 변경 때문에 MVCC 가시성 확인용 lookup을 수행할 수 있다([[커버링 인덱스]]). 조회 대상이 테이블의 상당 비율이면 풀스캔이 더 쌀 수도 있으므로, 물리 접근이 0이라고 가정하거나 인덱스를 무조건 강제하지 말고 실제 계획·작업량을 비교한다.

### Q. 복합 인덱스 `(status, created_at)`이 있을 때 `WHERE created_at > ? ORDER BY status`는 왜 인덱스를 제대로 활용하지 못하는가?
A. `(status, created_at)` 인덱스에서 날짜는 같은 `status` 안에서 정렬된다. 상태 조건 없이 날짜 범위를 조회하면 여러 상태 그룹에서 범위를 찾아야 한다. `ORDER BY status`는 인덱스의 선두 정렬과 맞는다.

비트맵 스캔은 인덱스를 사용해도 그 순서로 행을 반환하지 않는다. 이 경우 계획에 별도 정렬 노드가 생길 수 있다.

다음은 `created_at`을 증가 순번으로 단순화한 PostgreSQL 예제다. 같은 세션에서 문장을 순서대로 실행한 뒤, `VACUUM orders_btree;`를 트랜잭션 블록 밖에서 실행하고 마지막 `EXPLAIN`을 다시 비교한다.

```sql
CREATE TEMP TABLE orders_btree(status integer, created_at integer);
INSERT INTO orders_btree
SELECT i % 3, i FROM generate_series(1, 30000) AS i;
CREATE INDEX orders_btree_status_created_idx ON orders_btree (status, created_at);
ANALYZE orders_btree;

EXPLAIN (ANALYZE, COSTS OFF)
SELECT status, created_at
FROM orders_btree
WHERE created_at > 29990
ORDER BY status;
```

PostgreSQL 18.7·19.0의 이 데이터에서는 `VACUUM` 전에는 Bitmap Index Scan 위에 Bitmap Heap Scan과 Sort가 있었고, 이후에는 Index Only Scan이 선택돼 별도 Sort가 없었다. 두 인덱스 노드 모두 후행 조건을 사용해 `Index Searches: 4`로 10행을 찾았다. 실제 계획에서 조건을 찾는 경로와 결과를 정렬하는 경로를 따로 확인한다.

### Q. 인덱스를 추가했는데도 옵티마이저가 인덱스를 안 타는 경우, 어떤 원인들을 의심해야 하는가?
A. 대표적으로 (1) 테이블 통계 정보(statistics)가 오래되어 조건을 통과할 행 수를 잘못 추정한 경우, (2) 조회 대상 비율이 너무 높아 풀스캔이 더 효율적이라고 판단한 경우, (3) 컬럼에 함수/형변환이 걸려 인덱스를 못 타는 경우, (4) 리딩 컬럼 조건이 빠진 경우를 확인한다. `ANALYZE TABLE`(MySQL) 또는 `ANALYZE`(PostgreSQL)로 통계를 갱신해보는 것이 첫 번째 점검 포인트다.

### Q. 유니크 인덱스(unique index)와 일반 인덱스는 내부 구조상 무엇이 다른가?
A. 구조 자체는 동일한 B+Tree이지만, 유니크 인덱스는 삽입 시마다 중복 값 검사를 위해 잠금 범위가 넓어질 수 있고(예: InnoDB의 넥스트 키 락과 상호작용), 값의 중복이 없다는 것이 보장되므로 옵티마이저가 유니크 키 전체에 대한 비-NULL 등호 조회는 최대 1건이라고 판단하고 실행 계획을 더 저렴하게 추정한다.

PostgreSQL 19 B-tree에서는 같은 키 값의 여러 인덱스 항목을 키 하나와 행 위치(TID) 목록으로 합치는 중복 제거(deduplication)가 기본 활성화된다. 유니크 인덱스에도 이전 행 버전의 항목이 일시적으로 남아 이 최적화가 적용될 수 있다. `INCLUDE`가 있는 인덱스는 중복 제거를 지원하지 않으므로, 중복이 많은 키에 포함 컬럼을 추가할 때는 커버링 효과와 인덱스 크기를 함께 측정한다.

### Q. 인덱스가 너무 많은 테이블에서 발생하는 성능 문제를 어떻게 진단하는가?
A. 쓰기 지연(INSERT/UPDATE/DELETE 응답 시간 증가), 저장 엔진의 redo·WAL 증가(행 기반 binlog가 보조 인덱스 수만큼 직접 늘어나는 것은 아님), 버퍼 풀 캐시 히트율 저하 등의 증상이 나타난다. 쿼리 로그와 통계(`performance_schema`, `pg_stat_user_indexes`)의 사용 빈도 외에도 관찰 기간·제약 유지 여부를 확인해 인덱스 삭제 후보를 정하고, 비슷한 컬럼 조합의 인덱스는 하나의 복합 인덱스로 통합할 수 있는지 검토한다.

## 관련 개념
- [정규화와 반정규화](정규화와%20반정규화.md)
- [실행 계획 읽는 법](실행%20계획%20읽는%20법.md)

## 참고 자료

- [MySQL 8.4 Range Optimization](https://dev.mysql.com/doc/refman/8.4/en/range-optimization.html) — 범위 술어·잔여 필터·skip scan·복합 키 탐색.
- [PostgreSQL 19 Index Types](https://www.postgresql.org/docs/19/indexes-types.html) · [pg_trgm](https://www.postgresql.org/docs/19/pgtrgm.html) · [Full Text Search](https://www.postgresql.org/docs/19/textsearch-intro.html) — 고정 접두사 탐색, 부분 문자열 인덱싱, 텍스트를 검색어 단위로 바꾸는 방식.
- [PostgreSQL 18 Indexes on Expressions](https://www.postgresql.org/docs/18/indexes-expressional.html) — 표현식 자체를 인덱싱하는 조건.
- [MySQL 8.4 Clustered/Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) — 클러스터드 구조·PK·lookup.
- [PostgreSQL 18 Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) — 선두 컬럼 및 skip scan.
- [PostgreSQL 19 Using EXPLAIN](https://www.postgresql.org/docs/19/using-explain.html) — 비트맵 스캔의 정렬, 여러 인덱스 탐색과 Index Searches 해석.
- [PostgreSQL 18 Index-only Scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) — visibility map과 heap fetch.
- [PostgreSQL 18 Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) — UNIQUE와 NULL.
- [PostgreSQL 18 Index Statistics](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) — 조회 통계의 의미와 관찰 범위.
- [PostgreSQL 18 Unique Indexes](https://www.postgresql.org/docs/18/indexes-unique.html) — 인덱스의 유일성 보장 역할.
- [PostgreSQL 19 B-tree Deduplication](https://www.postgresql.org/docs/19/btree.html#BTREE-DEDUPLICATION) — 중복 키의 TID 목록, 유니크 인덱스의 행 버전 처리와 INCLUDE 제약.
- [MySQL 8.4 InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html) — 삭제 표시·페이지 변경 시 보조 인덱스에서 clustered index·undo로 가시성 확인.
