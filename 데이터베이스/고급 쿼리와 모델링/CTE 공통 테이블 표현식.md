---
category: "데이터베이스/고급 쿼리와 모델링"
tags: ["database", "cte", "recursive-query", "sql", "mysql", "postgresql"]
aliases: ["CTE", "Common Table Expression"]
updated: 2026-12-20
---

# CTE 공통 테이블 표현식

## 핵심 정의

공통 테이블 표현식(Common Table Expression, CTE)은 `WITH`로 보조 문장에 이름을 붙여 같은 SQL 문장에서 참조하는 기능이다. 보통 `SELECT`의 결과를 쓰고, PostgreSQL에서는 [[#PostgreSQL의 데이터 변경 CTE|삭제한 두 행을 보관 테이블에 넣듯]] 데이터 변경 문장의 `RETURNING` 결과도 쓸 수 있다.

이 이름은 해당 SQL 문장에서만 사용한다. 재귀 CTE는 앞선 단계의 결과를 참조해 [[#재귀 CTE: 구조|조직도의 다음 단계에 있는 직원]]을 찾는다.

## 동작 원리 / 구조

### 비재귀 CTE: 가독성과 구조화

고객 7은 60만 원과 50만 원을 결제했다. 고객 8은 90만 원을 결제하고 다른 주문 30만 원을 취소했다. 결제액이 100만 원을 넘는 고객의 이름과 합계를 구한다.

PostgreSQL 19 또는 MySQL 8.4.13에서 임시 테이블을 만들고 같은 연결로 다음 조회를 실행한다.

```sql
CREATE TEMPORARY TABLE customers (
  id int PRIMARY KEY, name varchar(20)
);
CREATE TEMPORARY TABLE orders (
  customer_id int, status varchar(12), amount int
);
INSERT INTO customers VALUES (7, '지민'), (8, '수진');
INSERT INTO orders VALUES
  (7, 'PAID', 600000), (7, 'PAID', 500000),
  (8, 'PAID', 900000), (8, 'CANCELLED', 300000);
```

```sql
WITH high_value_orders AS (
  SELECT customer_id, SUM(amount) AS total
  FROM orders
  WHERE status = 'PAID'
  GROUP BY customer_id
  HAVING SUM(amount) > 1000000
)
SELECT c.name, h.total
FROM high_value_orders h
JOIN customers c ON c.id = h.customer_id;
```

1. `WHERE`가 취소 주문 한 건을 제외한다. 남은 결제 세 건을 고객별로 더하면 7번은 110만 원, 8번은 90만 원이다.
2. `HAVING`을 통과한 `high_value_orders`에는 `(7, 1100000)` 한 행이 남는다. 정확히 100만 원인 고객도 이 조건에서는 제외된다.
3. 바깥 `JOIN`은 고객 7의 이름을 붙여 `(지민, 1100000)`을 반환한다. CTE를 하나 더 선언할 때는 이처럼 앞 단계가 넘긴 행과 열을 입력으로 삼을 수 있다.

**고객은 1명인데 결제 주문은 왜 2건일까?** PostgreSQL 19와 MySQL 8.4.13에서 [[윈도우 함수#집계 뒤 부서 수와 직원 수 세기|그룹 행과 그룹에 속한 원본 행을 각각 세는 예]]처럼 계산했다.

- 바깥 `SELECT`에서 `COUNT(*) OVER ()`로 세면 고객당 한 행만 남아 1명이다.
- CTE 안에서 `COUNT(*) AS order_count`로 고객별 결제 주문 수를 구한다. 바깥에서 `SUM(h.order_count) OVER ()`로 더하면 7번 고객의 주문 2건이 나온다.

#### 전체 주문과 결제 주문을 한 번에 센다면

[[#비재귀 CTE: 가독성과 구조화|주문 네 건을 넣은 연결]]에서 고객별 전체 주문 수와 결제 주문 수를 한 행에 남긴다. PostgreSQL 19에서는 결제 조건을 해당 집계의 `FILTER`에 둔다.

```sql
SELECT customer_id,
       COUNT(*) AS total,
       COUNT(*) FILTER (WHERE status = 'PAID') AS paid
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

| 고객 | 전체 `total` | 결제 `paid` |
|---|---:|---:|
| 7 | 2 | 2 |
| 8 | 2 | 1 |

`WHERE status = 'PAID'`를 `FROM` 아래에 두면 고객 8의 취소 주문이 집계 전에 빠져 `total`도 1이 된다. `COUNT(CASE WHEN status = 'PAID' THEN 1 ELSE 0 END)`는 취소 주문의 0도 세어 2를 반환한다. `CASE`를 쓴다면 `ELSE`를 생략해 취소 행에서 `NULL`이 나오도록 하면 결제 1건만 센다.

### 재귀 CTE: 구조

팀장 1의 직속 직원은 2·3이고, 직원 2의 직속 직원이 4다. 매 단계에서 **직전에 찾은 직원의 부하 직원**을 찾는다. 이때 직전 단계의 행을 담는 곳이 작업 테이블이다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 12
    diagramPadding: 5
---
flowchart TB
    accTitle: 재귀 CTE가 팀장의 보고 체계를 한 단계씩 읽는 과정
    accDescr: 앵커 ID 1을 누적 결과와 작업 테이블에 넣는다. 작업 테이블의 ID로 직속 직원을 찾는다. 먼저 2·3을, 다음 반복에는 4를 결과에 더하고 그때마다 작업 테이블을 새 행으로 교체한다. 4의 직속 직원이 없으면 누적 ID 1·2·3·4를 반환한다.
    A["앵커 ID 1<br/>결과·작업 테이블에 추가"] --> B["작업 테이블 ID로<br/>직속 직원 찾기"]
    B --> C{"새 행?"}
    C -->|있음| D["결과에 추가<br/>작업 테이블 교체<br/>2·3, 이어서 4"]
    D --> B
    C -->|없음| E["종료 · 누적 ID 반환<br/>1·2·3·4"]
```

PostgreSQL 19에서 아래 임시 테이블을 만든 연결로 재귀 조회와 뒤의 순환 예제를 실행한다. `org_chart`의 첫 `SELECT`가 팀장 1을 찾는다. 두 번째 `SELECT`는 작업 테이블의 ID와 직원의 `manager_id`가 일치하면 그 직원을 다음 깊이에 넣는다.

```sql
CREATE TEMP TABLE employees (
  id int PRIMARY KEY,
  name text,
  manager_id int
);
INSERT INTO employees VALUES
  (1, '팀장', NULL), (2, '직원 2', 1),
  (3, '직원 3', 1), (4, '직원 4', 2);

WITH RECURSIVE org_chart AS (
  -- 1) 앵커(anchor) 멤버: 재귀의 시작점
  SELECT id, name, manager_id, 1 AS depth
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  -- 2) 재귀(recursive) 멤버: 이전 결과를 참조해 다음 단계 생성
  SELECT e.id, e.name, e.manager_id, oc.depth + 1
  FROM employees e
  JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart ORDER BY depth, id;
```

결과에서 이름을 빼고 직원 ID, 상사 ID, 깊이(`depth`)만 보면 다음과 같다.

| 직원 ID | 상사 ID | 깊이 |
|---:|---:|---:|
| 1 | `NULL` | 1 |
| 2 | 1 | 2 |
| 3 | 1 | 2 |
| 4 | 2 | 3 |

직원 4를 찾을 때 작업 테이블에는 직전 단계에서 새로 찾은 2·3만 들어 있다. 누적 결과의 1을 다시 읽지 않는다. `UNION ALL`을 쓰면 중복 제거 없이 이어붙이고, `UNION`은 이전 누적 결과와 새 행의 전체 컬럼 중복을 제거한다. [[#Q. `UNION`을 쓴 재귀 CTE도 왜 순환할까?|같은 직원도 깊이가 다르면 다른 행]]이므로 순환이 계속될 수 있다.

PostgreSQL 14부터 `SEARCH` 절로 결과를 정렬할 열을 만들 수 있다. 같은 연결에서 `WITH RECURSIVE org_chart`부터 다시 실행한다. 닫는 괄호 뒤에 아래 두 절을 **하나씩** 붙이고 마지막 조회를 `SELECT id FROM org_chart ORDER BY visit_order`로 바꾼다. PostgreSQL 19.0에서 나온 순서다.

| 정렬 열을 만드는 절 | 출력된 ID 순서 |
|---|---|
| `SEARCH DEPTH FIRST BY id SET visit_order` | 1 → 2 → 4 → 3 |
| `SEARCH BREADTH FIRST BY id SET visit_order` | 1 → 2 → 3 → 4 |

깊이 우선은 직원 2의 아래에 있는 4를 먼저 보여준다. 너비 우선은 같은 깊이의 2와 3을 먼저 보여준다. 이 절은 바깥 조회가 사용할 정렬 기준을 만든다. 실제 재귀 평가 순서와 순환 감지는 별도로 판단한다.

### 순환 방지

팀장 1의 상사를 4로 바꿔 `1 → 2 → 4 → 1` 순환을 만든다. 이때 앞의 `WHERE manager_id IS NULL`을 그대로 쓰면 상사가 없는 직원이 한 명도 없어 **시작 행부터 0건**이다.

이번에는 ID 1을 직접 지정하고, 현재 경로에서 이미 방문한 직원을 다음 단계에서 제외한다. PostgreSQL 19.0에서는 ID 1·2·3·4가 한 번씩 나온다.

```sql
UPDATE employees SET manager_id = 4 WHERE id = 1;

WITH RECURSIVE path AS (
  SELECT id, manager_id, ARRAY[id] AS visited
  FROM employees WHERE id = 1
  UNION ALL
  SELECT e.id, e.manager_id, p.visited || e.id
  FROM employees e
  JOIN path p ON e.manager_id = p.id
  WHERE NOT (e.id = ANY(p.visited))  -- 이미 방문한 노드면 중단
)
SELECT * FROM path ORDER BY cardinality(visited), id;
```

PostgreSQL 14부터는 `CYCLE` 절로 경로와 재방문 여부를 만들 수 있다. 같은 임시 테이블에서 다시 ID 1부터 탐색한다.

```sql
WITH RECURSIVE traversal AS (
  SELECT id, manager_id FROM employees WHERE id = 1
  UNION ALL
  SELECT e.id, e.manager_id
  FROM employees AS e JOIN traversal AS t ON e.manager_id = t.id
) CYCLE id SET is_cycle USING visited
SELECT id, is_cycle FROM traversal
ORDER BY cardinality(visited), id;
```

`cardinality(visited)`는 방문 배열의 원소 수다. `1 → 2 → 4 → 1`은 고유 ID가 3개이고 배열 길이는 4다. PostgreSQL 19.0에서 `(1,false)`, `(2,false)`, `(3,false)`, `(4,false)` 다음에 `(1,true)`가 반환된다. 재방문한 행을 표시하고 그 경로의 탐색을 멈춘다. 위에서 배열을 직접 검사한 방식처럼 재방문 행을 결과에서 제외하려면 바깥 SELECT에 `WHERE NOT is_cycle`을 둔다.

MySQL 8.4에서는 JSON 배열과 `JSON_CONTAINS()`, 또는 충분한 길이로 `CAST`한 구분자 포함 문자열 경로로 방문 검사를 구현한다.

### MySQL 재귀 경로의 타입과 길이

MySQL 8.4는 앵커 `SELECT`에서 재귀 CTE의 열 타입을 정한다. `/1/`이 `/1/2/3/`으로 길어져도 열 너비는 그대로다. 방문 경로가 잘리면 재방문 검사도 틀릴 수 있어 앵커부터 필요한 폭을 확보한다.

```sql
-- MySQL 8.4.13에서 세 단계의 경로를 누적한다.
WITH RECURSIVE paths(n, path) AS (
  SELECT 1, CAST('/1/' AS CHAR(64))
  UNION ALL
  SELECT n + 1, CONCAT(path, n + 1, '/')
  FROM paths
  WHERE n < 3
)
SELECT * FROM paths ORDER BY n;
```

MySQL 8.4.13에서 앵커의 `CAST`와 SQL 모드만 바꿨다.

| 앵커와 모드 | 결과 |
|---|---|
| `CHAR(64)`로 변환 | `/1/` → `/1/2/` → `/1/2/3/` |
| `'/1/'`만 사용, 엄격 모드 | `1406` 오류 |
| `'/1/'`만 사용, 비엄격 모드 | 세 행 모두 `/1/` |

각 비교는 별도 연습용 연결에서 `SET SESSION sql_mode = 'STRICT_TRANS_TABLES'` 또는 `SET SESSION sql_mode = ''`를 실행하고 같은 연결로 조회한다. 마지막 경우는 행 수만 보면 잘린 경로를 놓친다. 이 예제는 ID 3자와 구분자 4자로 총 7자가 필요하다. 실제로는 최대 ID 길이와 허용 깊이에 맞춰 폭을 정한다.

### PostgreSQL의 데이터 변경 CTE

PostgreSQL 19에서 최상위 문장에 붙인 `WITH` 안에 `INSERT`·`UPDATE`·`DELETE`·`MERGE`를 둘 수 있다. 다음 예시는 완료한 작업 두 건을 삭제하고, `RETURNING`이 넘긴 두 행을 보관 테이블에 넣는다.

```sql
CREATE TEMP TABLE jobs (
  id int PRIMARY KEY, status text, finished_at date
);
CREATE TEMP TABLE jobs_archive (LIKE jobs);
INSERT INTO jobs VALUES
  (1, 'DONE', DATE '2025-12-12'),
  (2, 'DONE', DATE '2025-12-15');

WITH moved AS (
  DELETE FROM jobs
  WHERE status = 'DONE' AND finished_at < DATE '2026-01-01'
  RETURNING id, status, finished_at
)
INSERT INTO jobs_archive (id, status, finished_at)
SELECT id, status, finished_at FROM moved;
```

바깥쪽에 `LIMIT 1`을 넣으면 한 건만 옮겨질까? PostgreSQL 19에서 표의 각 행은 **새 연결에서 임시 테이블 생성부터** 실행하고 마지막 `SELECT`의 끝만 바꾼 결과다.

| `FROM moved` 뒤에 붙인 절 | 원본에 남은 ID | 보관된 ID |
|---|---|---|
| 없음 | 없음 | 1, 2 |
| `ORDER BY id LIMIT 1` | 없음 | 1 |

둘째 행에서 작업 2는 양쪽 모두에 없다. 데이터 변경 CTE는 그 결과를 일부만 읽어도 끝까지 실행한다. 한 건씩 옮기려면 삭제할 ID를 먼저 한 건으로 좁히고, 삭제된 결과는 모두 보관해야 한다.

이번에도 새 연결에서 `jobs`와 `jobs_archive`를 만들고 두 행만 넣는다. `DELETE FROM jobs`와 `RETURNING` 사이의 조건을 다음으로 바꾸고 바깥 `SELECT`에서는 `LIMIT`을 뺀다.

```sql
WHERE id = (
    SELECT id FROM jobs
    WHERE status = 'DONE' AND finished_at < DATE '2026-01-01'
    ORDER BY id
    LIMIT 1
    FOR UPDATE
  )
```

첫 실행에서는 1이 보관되고 2는 원본에 남는다. 같은 연결에서 `WITH moved`부터 다시 실행하면 2가 보관된다. 세 번째는 대상이 없어 0행을 옮긴다. `FOR UPDATE`로 선택한 행은 `DELETE`가 끝난 뒤에도 트랜잭션이 끝날 때까지 잠겨 있다.

#### 변경을 한 문장 안에서 읽는 위치

변경 CTE와 본문은 같은 스냅샷을 사용한다. 변경된 값을 같은 문장 안에서 전달하려면 `RETURNING` 결과를 참조한다.

예를 들어 작업 1을 `PENDING`에서 `RUNNING`으로 변경하면 같은 문장 안에서도 읽는 곳에 따라 값이 다르다.

```sql
CREATE TEMP TABLE jobs_snapshot_demo (id integer PRIMARY KEY, status text);
INSERT INTO jobs_snapshot_demo VALUES (1, 'PENDING');

WITH changed AS (
  UPDATE jobs_snapshot_demo SET status = 'RUNNING' WHERE id = 1
  RETURNING id, status
)
SELECT j.status AS table_status, c.status AS returned_status
FROM jobs_snapshot_demo j JOIN changed c USING (id);

SELECT status FROM jobs_snapshot_demo WHERE id = 1;
```

첫 SELECT는 테이블 스냅샷의 `PENDING`과 `RETURNING`의 `RUNNING`을 함께 반환한다. 다음 SQL 문장에서 테이블을 읽으면 `RUNNING`이 보인다. 한 문장에서 같은 행을 둘 이상의 변경 CTE 또는 본문이 수정하도록 구성하면 어느 변경이 적용될지 의존할 수 없다.

MySQL 8.4.13에 같은 `WITH changed AS (UPDATE ... RETURNING ...)` 문장을 보내면 구문 오류 `1064`가 발생한다. MySQL에서 CTE로 갱신 대상을 고를 때는 괄호 안에 조회를 두고, 바깥 `UPDATE`가 그 결과를 참조하게 한다. MySQL의 같은 연결에서 임시 테이블에 작업 1을 `PENDING`으로 넣고 다음을 실행하면 마지막 `SELECT`는 `RUNNING`을 반환한다.

```sql
CREATE TEMPORARY TABLE jobs_snapshot_demo (
  id INT PRIMARY KEY, status VARCHAR(20)
);
INSERT INTO jobs_snapshot_demo VALUES (1, 'PENDING');

WITH chosen AS (SELECT 1 AS id)
UPDATE jobs_snapshot_demo AS j
JOIN chosen AS c USING (id)
SET j.status = 'RUNNING';

SELECT status FROM jobs_snapshot_demo WHERE id = 1;
```

이 두 문장은 PostgreSQL 예제처럼 이전 값과 갱신 결과를 한 문장으로 함께 읽지 않는다. 갱신과 후속 읽기를 한 업무로 묶으려면 같은 트랜잭션에서 실행한다.

## 실무 관점

- CTE의 이름과 출력 열에 집계 단위를 드러낸다. 앞 예제의 `high_value_orders`는 고객당 한 행이므로, 주문 수가 필요하다면 집계할 때 결과 열로 남긴다.
- **PostgreSQL에서 CTE를 부모 쿼리와 합치는 조건**
  - PostgreSQL 11에서는 SELECT CTE와 부모 쿼리를 따로 최적화했다. 이 최적화 장벽(optimization fence) 때문에 바깥 조건을 CTE 안으로 밀어 넣기 어려웠다. 실행 중에는 부모가 요구하는 행만 계산하고 멈출 수도 있다.
  - PostgreSQL 12부터는 비재귀·부작용 없는 SELECT CTE를 한 번 참조할 때 기본으로 부모 쿼리에 합친다(인라인, inline). `AS MATERIALIZED`는 결과를 따로 만들어 두는 물질화(materialization)를, `AS NOT MATERIALIZED`는 병합을 요청한다. 재귀 CTE나 volatile 함수가 있는 CTE는 병합 대상에서 제외된다. 두 번 참조할 때는 [[#Q. 같은 CTE를 쿼리 안에서 여러 번 참조하면 매번 재계산되는가?|각 스캔이 읽고 버린 행 수]]를 비교한다.
- **MySQL 8.4**는 비재귀 CTE를 조건에 따라 부모 쿼리와 병합(merge)하거나 물질화한다. 재귀 CTE는 항상 임시 테이블에 물질화한다.
- 재귀를 멈출 조건과 방문 경로 검사를 쿼리에 둔다. PostgreSQL에서는 재귀 깊이 제한을 직접 구현한다. MySQL의 `cte_max_recursion_depth`는 반복을 제한하며 기본값은 1000이다.
- MySQL 8.4에서 재귀 멤버는 `LIMIT`을 지원하지만 집계·윈도우 함수·`GROUP BY`·`ORDER BY`는 쓸 수 없다. 조직도에서 깊이별 인원이 필요하면 재귀를 마친 결과를 바깥에서 집계한다.

## 심화 Q&A

### Q. 이름 붙인 조회를 다음 문장에서도 쓰려면?
다음 SQL 문장에서도 같은 정의를 쓰려면 뷰(view)를 만든다. 일반 뷰에는 조회 정의를 저장하고 접근 권한도 줄 수 있다. PostgreSQL 19의 `CREATE TEMP VIEW`로 만든 뷰는 같은 세션의 다음 문장에서는 보이고 세션이 끝나면 사라진다.

한 문장 안에서 여러 번 참조하거나 `org_chart`처럼 이전 단계의 결과를 다시 읽을 때는 CTE 이름을 쓴다. 한 번만 참조하는 비재귀 CTE와 `FROM` 안의 서브쿼리(파생 테이블)는 부모 쿼리에 병합되면 같은 실행 계획이 나올 수 있다.

### Q. 같은 CTE를 쿼리 안에서 여러 번 참조하면 매번 재계산되는가?
PostgreSQL 19에서 부작용 없는 비재귀 SELECT CTE를 두 번 참조하면 기본적으로 한 번 물질화한 결과를 공유한다. `AS NOT MATERIALIZED`로 병합하면 각 참조의 조회 조건을 원본에 적용할 수 있다.

같은 연결에서 ID 1~20,000을 준비하고, `picked`의 두 참조가 서로 다른 ID 구간을 읽게 한다.

```sql
CREATE TEMP TABLE cte_orders (id int PRIMARY KEY);
INSERT INTO cte_orders
SELECT generate_series(1, 20000);
ANALYZE cte_orders;

WITH picked AS (SELECT id FROM cte_orders)
SELECT id FROM picked WHERE id BETWEEN 7 AND 8
UNION ALL
SELECT id FROM picked
WHERE id BETWEEN 19999 AND 20000;
```

`picked AS`를 `picked AS MATERIALIZED`, `picked AS NOT MATERIALIZED`로 각각 바꿔도 반환된 ID는 7·8·19,999·20,000으로 같았다. PostgreSQL 19.0에서 `WITH` 앞에 `EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF)`를 붙여 확인한 경로다.

| 선언 | 실행 경로 |
|---|---|
| 기본 · `MATERIALIZED` | `Seq Scan` 20,000행, `CTE Scan` 두 곳 |
| `NOT MATERIALIZED` | `Index Only Scan` 두 곳, 각 2행 |

기본 선언과 `MATERIALIZED`에서는 두 `CTE Scan`이 공유 결과에서 각각 19,998행을 제외했다. `NOT MATERIALIZED`에서는 두 `BETWEEN` 범위가 각 스캔의 `Index Cond`에 들어갔다.

MySQL 8.4에서 물질화된 CTE는 여러 번 참조해도 쿼리당 한 번 물질화한다. 병합 여부는 `MERGE`/`NO_MERGE` 힌트와 병합 가능 조건으로 제어하며 PostgreSQL의 `AS MATERIALIZED` 문법을 사용할 수 없다.

### Q. `UNION`을 쓴 재귀 CTE도 왜 순환할까?
`1 → 2 → 4 → 1`에서 매번 깊이를 늘리면 `UNION`도 `(1, 1)`과 `(1, 4)`를 서로 다른 행으로 남긴다. [[#순환 방지|경로별 방문 검사]]로 같은 ID에서 탐색을 멈춘다.

**반복 상한을 넘기면 어디까지 읽을 수 있을까?** MySQL 8.4.13의 [[#MySQL 재귀 경로의 타입과 길이|경로를 만드는 재귀 CTE]]에서 `paths`의 마지막 조회만 다음으로 바꿨다.

```sql
SELECT /*+ SET_VAR(cte_max_recursion_depth=2) */ *
FROM paths ORDER BY n;
```

첫 두 번의 반복에서 2와 3을 만든 뒤, 세 번째에 `n < 3`을 만족하는 행이 없는지 확인해야 한다. 상한 2에서는 그 전에 `3636` 오류로 조회가 실패했다. 상한을 3으로 올리자 세 경로가 모두 나왔다. 반복 상한은 결과를 일부만 가져오는 `LIMIT`과 역할이 다르다.

### Q. 계층을 한 단계씩 조회하면 실제로 없던 경로가 보일까?
PostgreSQL의 `READ COMMITTED`에서는 단계마다 새 문장을 보내면 서로 다른 시점의 부모·자식 관계가 섞일 수 있다. 재귀 CTE의 일반 `SELECT`는 한 번의 왕복으로 한 문장의 스냅샷에서 트리를 읽는다.

예를 들어 처음 경로가 `1 → 2`, `9 → 3`일 때 앱이 1의 자식으로 2를 읽었다. 그 직후 다른 트랜잭션이 2와 3의 부모를 함께 바꿔 `9 → 2 → 3`을 커밋했다. **루트 1의 자손**을 읽은 결과를 PostgreSQL 19에서 비교하면 다음과 같다.

| 조회 방식 | 얻은 자손 |
|---|---|
| 변경 전 또는 후의 재귀 CTE 한 번 | 변경 전은 `[2]`, 변경 후는 `[]` |
| 같은 READ COMMITTED 트랜잭션에서 단계별 조회 | `[2, 3]`. 옛 1의 자식과 새 2의 자식을 합친다. |
| 같은 REPEATABLE READ 트랜잭션에서 단계별 조회 | `[2]`. 두 조회가 같은 스냅샷을 쓴다. |

`[2, 3]`은 루트 1에 실제로 함께 속했던 적이 없다. 트리가 넓으면 재귀 CTE도 DB 안에서 큰 작업 테이블을 만들 수 있으므로, 조회 횟수와 함께 탐색 범위·메모리 비용을 본다.

### Q. 트리를 읽을 때마다 경로를 계산해야 할까?
조회가 잦고 트리가 거의 바뀌지 않으면 조상과 자손의 관계를 미리 저장하는 클로저 테이블(closure table)이나 경로 열거(path enumeration)를 검토한다.

직원 4의 전체 경로를 `/1/2/4/`로 저장하면 `/1/2/`로 시작하는 경로를 찾아 2의 하위 트리를 읽을 수 있다. 대신 직원 2의 상사를 바꾸면 4의 경로도 다시 써야 한다. 상사 ID만 저장하면 이 변경은 한 행으로 끝나고, 조회할 때 재귀 CTE로 경로를 계산한다.

## 관련 개념
- [윈도우 함수](윈도우%20함수.md)
- [트랜잭션 격리 수준](../트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md) — 한 트랜잭션에서 조직도를 단계별로 읽어도 조회 시점이 달라질 수 있는 이유를 살펴본다.
- [정규화와 반정규화](../관계형%20DB%20기초/정규화와%20반정규화.md)
- [실행 계획 읽는 법](../관계형%20DB%20기초/실행%20계획%20읽는%20법.md)

## 참고 자료

### 집계와 재귀 탐색

- [PostgreSQL 19 집계 표현식](https://www.postgresql.org/docs/19/sql-expressions.html#SYNTAX-AGGREGATES) · [집계 함수](https://www.postgresql.org/docs/19/functions-aggregate.html#FUNCTIONS-AGGREGATE-TABLE) — `FILTER`가 해당 집계의 입력만 거르는 범위와 `COUNT`의 NULL 처리.
- [PostgreSQL 18 WITH Queries](https://www.postgresql.org/docs/18/queries-with.html) — §7.8.2 재귀 평가와 중복 제거, §7.8.3 정렬·조인이 조기 종료를 막는 조건, §7.8.4 한 행의 중복 변경 제약.
- [PostgreSQL 19 재귀 쿼리의 탐색 순서](https://www.postgresql.org/docs/19/queries-with.html#QUERIES-WITH-SEARCH) — `SEARCH`가 만드는 정렬용 열과 재귀 평가 순서의 구분.
- [PostgreSQL 19 Cycle Detection](https://www.postgresql.org/docs/19/queries-with.html#QUERIES-WITH-CYCLE) — CTE 괄호 뒤의 `CYCLE` 절과 순환 행 표시·추가 재귀 중단.
- [MySQL 8.4 WITH: Recursive Common Table Expressions](https://dev.mysql.com/doc/refman/8.4/en/with.html#common-table-expressions-recursive) — 재귀 문법·깊이 기본값·LIMIT, 앵커 기준 결과 타입과 재귀 문자열 확장 조건.
- [MySQL 8.4 Server SQL Modes](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html) — 현재 연결에서의 `sql_mode` 설정과 엄격 모드.

### 변경 결과와 잠금

- [PostgreSQL 19 데이터 변경 CTE](https://www.postgresql.org/docs/19/queries-with.html#QUERIES-WITH-MODIFYING) — 바깥 조회가 읽는 건수와 무관하게 실행하는 변경의 범위.
- [PostgreSQL 19 SELECT](https://www.postgresql.org/docs/19/sql-select.html#SQL-FOR-UPDATE-SHARE) · [행 잠금](https://www.postgresql.org/docs/19/explicit-locking.html#LOCKING-ROWS) — `LIMIT`으로 고른 행과 트랜잭션 종료 시 잠금 해제.
- [MySQL 8.4 WITH 문법](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/with.html) — CTE 본문의 서브쿼리와 바깥 UPDATE·DELETE에서의 참조.
- [PostgreSQL 19 Transaction Isolation](https://www.postgresql.org/docs/19/transaction-iso.html) — READ COMMITTED의 문장별 스냅샷과 REPEATABLE READ의 트랜잭션 스냅샷.

### 재사용과 물질화

- [PostgreSQL 19 CREATE VIEW](https://www.postgresql.org/docs/19/sql-createview.html) — 뷰의 정의와 임시 뷰의 수명.
- [PostgreSQL 11 WITH §7.8.1](https://www.postgresql.org/docs/11/queries-with.html) — 부모 쿼리와의 최적화 장벽과 SELECT CTE의 조기 종료.
- [PostgreSQL 12 WITH](https://www.postgresql.org/docs/12/queries-with.html) — 비재귀·부작용 없는 SELECT CTE의 병합과 `MATERIALIZED`·`NOT MATERIALIZED`.
- [PostgreSQL 19 CTE 물질화](https://www.postgresql.org/docs/19/queries-with.html#QUERIES-WITH-CTE-MATERIALIZATION) — 여러 참조의 기본 물질화와 `NOT MATERIALIZED`로 병합했을 때 참조별 조건 적용.
- [MySQL 8.4 CTE Optimization](https://dev.mysql.com/doc/refman/8.4/en/derived-table-optimization.html) — 1회 물질화 및 MERGE/NO_MERGE.
