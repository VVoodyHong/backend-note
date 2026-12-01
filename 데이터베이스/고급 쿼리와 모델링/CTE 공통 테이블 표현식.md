---
category: "데이터베이스/고급 쿼리와 모델링"
tags: ["database", "cte", "recursive-query", "sql", "mysql", "postgresql"]
aliases: ["CTE", "Common Table Expression"]
updated: 2026-12-01
---

# CTE 공통 테이블 표현식

## 핵심 정의

공통 테이블 표현식(Common Table Expression, CTE)은 `WITH`로 보조 문장에 이름을 붙여 같은 SQL 문장에서 참조하는 기능이다. 보통 `SELECT`의 결과를 쓰고, PostgreSQL에서는 데이터 변경 문장의 `RETURNING` 결과도 쓸 수 있다.

이 이름은 해당 SQL 문장에서만 사용한다. 재귀 CTE는 앞선 단계의 결과를 참조해 조직도 계층이나 그래프의 다음 노드를 찾는다.

## 동작 원리 / 구조

### 비재귀 CTE: 가독성과 구조화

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

고객 7의 주문은 결제 완료 60만 원·50만 원, 고객 8의 주문은 결제 완료 90만 원·취소 30만 원이라고 하자.

1. `WHERE`에서 취소 30만 원을 빼면 고객별 결제액은 110만 원과 90만 원이다.
2. `HAVING`을 통과한 `high_value_orders`에는 `(7, 1100000)` 한 행이 남는다. 정확히 100만 원인 고객도 이 조건에서는 제외된다.
3. 바깥 `JOIN`은 고객 7의 이름을 붙인다. CTE를 하나 더 선언할 때는 이처럼 앞 단계가 넘긴 행과 열을 입력으로 삼을 수 있다.

### 재귀 CTE: 구조

다음 임시 테이블은 바로 아래의 순환 예제에서도 사용한다. PostgreSQL 19에서 같은 연결로 실행한다.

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

```mermaid
flowchart TB
    accTitle: 재귀 CTE가 팀장의 보고 체계를 한 단계씩 읽는 과정
    accDescr: 앵커 행을 결과와 작업 테이블에 넣고, 직전 단계의 행으로 재귀 조회를 실행한다. 새 행을 찾을 때마다 결과에 추가하고 다음 단계의 입력을 바꾼다. 더 찾지 못하면 누적한 행을 반환한다.
    A["앵커 실행<br/>초기 행 생성"] --> B["초기 행을<br/>작업 테이블에 저장"]
    B --> C["작업 테이블을 읽어<br/>재귀 멤버 실행"]
    C --> D{"새 행이 있는가?"}
    D -- 예 --> E["결과에 새 행 추가<br/>작업 테이블 교체"]
    E --> C
    D -- 아니오 --> F["종료<br/>누적 결과 반환"]
```

팀장 1의 직속 직원이 2·3이고, 직원 2에게만 직속 직원 4가 있다고 하자. 각 단계에서 조인에 넘기는 ID와 지금까지 찾은 ID는 다음처럼 달라진다.

| 실행 단계 | 이번에 찾은 ID | 누적 ID |
|---|---|---|
| 앵커, 깊이 1 | 1 | 1 |
| 1의 직속 직원, 깊이 2 | 2, 3 | 1, 2, 3 |
| 2·3의 직속 직원, 깊이 3 | 4 | 1, 2, 3, 4 |
| 4의 직속 직원 | 없음 → 종료 | 1, 2, 3, 4 |

엔진은 앵커 멤버를 한 번 실행해 초기 행 집합을 만들고, 그 결과만을 입력으로 재귀 멤버를 반복 실행한다. 매 반복마다 "직전 반복에서 새로 생긴 행"만 다음 입력이 되며, 더 이상 새 행이 생기지 않으면 종료한다. `UNION ALL`을 쓰면 중복 제거 없이 이어붙이고, `UNION`은 이전 누적 결과와 새 행의 전체 컬럼 중복을 제거한다. `depth`·경로처럼 매번 달라지는 컬럼이 있으면 같은 노드를 재방문해도 행이 달라지므로 순환 방지를 대신하지 못한다.

PostgreSQL 14부터 `SEARCH DEPTH FIRST BY id SET visit_order` 또는 `SEARCH BREADTH FIRST BY id SET visit_order`를 지정하면 결과를 정렬할 열을 얻는다. 바깥 쿼리에 `ORDER BY visit_order`를 적용한다. 이 절은 출력 순서를 표현하며 실제 재귀 평가 순서에 의존하는 처리나 순환 감지를 대신하지 않는다.

### 순환 방지

그래프를 순회할 때는 경로 안에서 이미 방문한 노드를 검사한다. 위 임시 테이블에서 팀장 1의 상사를 4로 바꿔 `1 → 2 → 4 → 1` 순환을 만들고 ID 1에서 탐색한다. 배열로 재방문을 걸러내면 ID 1·2·3·4가 한 번씩 나온다.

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

MySQL 8.4 재귀 CTE의 결과 타입은 앵커 SELECT만으로 결정한다. 재귀 단계에서 문자열이 길어져도 자동 확장되지 않는다. 경로 누적에 `SELECT '1' AS path`를 쓰면 비엄격 모드에서는 값이 잘리고, 엄격 모드에서는 `Data too long` 오류가 날 수 있다. 방문 경로가 잘리면 순환 검사도 잘못될 수 있으므로 앵커부터 필요한 폭을 확보한다.

```sql
-- MySQL 8.4: 최대 깊이와 ID 길이를 계산해 정한 예제 폭
WITH RECURSIVE paths(n, path) AS (
  SELECT 1, CAST('/1/' AS CHAR(64))
  UNION ALL
  SELECT n + 1, CONCAT(path, n + 1, '/')
  FROM paths
  WHERE n < 3
)
SELECT * FROM paths ORDER BY n;
```

예제 결과는 `/1/`, `/1/2/`, `/1/2/3/`이다. `CHAR(64)`는 이 예제의 상한일 뿐 범용 설정이 아니다. 실제 계층에서는 ID 최대 길이·구분자·허용 깊이로 폭을 산정하고, 깊이 제한으로 잘린 결과를 완전한 계층으로 취급하지 않는다.

### PostgreSQL의 데이터 변경 CTE

CTE가 항상 SELECT 결과만 뜻하는 것은 아니다. PostgreSQL 18은 최상위 문장에 붙는 WITH 안에 INSERT·UPDATE·DELETE·MERGE를 둘 수 있다. 다음 예시는 삭제된 행을 `RETURNING`으로 받아 보관 테이블에 넣는다.

```sql
-- PostgreSQL 18: 두 테이블의 컬럼 타입이 일치한다고 가정
WITH moved AS (
  DELETE FROM jobs
  WHERE status = 'DONE' AND finished_at < DATE '2026-01-01'
  RETURNING id, status, finished_at
)
INSERT INTO jobs_archive (id, status, finished_at)
SELECT id, status, finished_at FROM moved;
```

데이터 변경 CTE는 결과를 읽지 않아도 한 번 끝까지 실행한다. 여러 변경 CTE와 본문은 같은 스냅샷을 사용한다. 그래서 변경한 값을 같은 문장으로 전달하려면 `RETURNING` 결과를 참조한다.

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

첫 SELECT는 테이블 스냅샷의 `PENDING`과 `RETURNING`의 `RUNNING`을 함께 반환한다. 다음 SQL 문장에서 테이블을 읽으면 `RUNNING`이 보인다. 한 문장에서 같은 행을 둘 이상의 변경 CTE 또는 본문이 수정하도록 구성하면 어느 변경이 적용될지 의존할 수 없다. MySQL의 `WITH` 문법과 지원 범위도 별도로 확인한다.

## 실무 관점

- **가독성 vs 서브쿼리**: 다단계 집계를 순차적으로 표현할 때 중첩 서브쿼리보다 CTE가 훨씬 읽기 쉽다. 코드 리뷰나 유지보수 관점에서 큰 이점이 있다.
- **계층 구조 조회**: 조직도, 카테고리 트리, 댓글의 대댓글 구조처럼 깊이가 가변적인 계층은 재귀 CTE 없이는 애플리케이션 코드에서 반복 조회하거나 깊이를 고정해 여러 번 `JOIN`해야 한다. 재귀 CTE는 이를 DB 레벨에서 한 번에 해결한다.
- **PostgreSQL의 최적화 장벽(옛 동작) 주의**: PostgreSQL 11에서는 SELECT CTE를 부모 쿼리와 병합하지 않아 외부 조건의 푸시다운이 제한됐다. 이를 최적화 장벽(optimization fence)이라고 하지만 결과 전체를 반드시 먼저 계산한다는 뜻은 아니다. SELECT CTE는 부모가 요구하는 행만 평가하고 중단할 수 있다. PostgreSQL 12부터는 비재귀·부작용 없는 SELECT CTE가 한 번 참조되면 기본적으로 인라인(inline)되어 일반 서브쿼리처럼 최적화된다. 강제로 물질화(materialization)하려면 `AS MATERIALIZED`, 병합을 요청하려면 `AS NOT MATERIALIZED`를 명시할 수 있다. 재귀 CTE나 volatile 함수가 있는 CTE에는 `NOT MATERIALIZED` 요청이 적용되지 않는다.
- **MySQL의 처리 방식**: MySQL 8.0은 비재귀 CTE를 대체로 서브쿼리처럼 취급해 조건에 따라 파생 테이블처럼 병합(merge)하거나 물질화한다. 다만 재귀 CTE는 항상 임시 테이블에 물질화된다.
- **무한 루프 위험**: 재귀 조건이나 순환 방지 로직을 빠뜨리면 재귀 CTE가 끝나지 않거나 매우 오래 걸릴 수 있다. MySQL은 `cte_max_recursion_depth` 시스템 변수(기본값 1000)로 재귀 깊이를 제한해 폭주를 방지한다. PostgreSQL은 별도의 깊이 제한이 없어 애플리케이션/쿼리 레벨에서 종료 조건과 순환 방지를 직접 책임져야 한다.
- **흔한 실수**: 재귀 CTE에서 재귀 멤버 안에 `GROUP BY`, `ORDER BY`, 집계 함수, `LIMIT`(엔진별로 제약 다름)를 섞으려다 문법 오류가 나는 경우가 많다. MySQL 8.4 재귀 멤버는 집계·윈도우 함수·GROUP BY·ORDER BY 등이 제한되지만 `LIMIT`은 지원한다. 엔진별 지원 문법을 확인한다.

## 심화 Q&A

### Q. CTE와 서브쿼리(파생 테이블)의 근본적인 차이는 무엇인가?
문법적 가독성 차이 외에, PostgreSQL 12+ 기준으로는 "자기 참조 가능 여부"가 핵심 차이다. 비재귀 CTE는 옵티마이저가 조건에 따라 서브쿼리처럼 인라인할 수 있어 실행 계획상 동등해질 수 있지만, 재귀 CTE는 서브쿼리로는 원천적으로 표현할 수 없는 반복 참조 구조를 제공한다. 즉 CTE의 진짜 강점은 가독성이 아니라 재귀 표현 능력에 있다.

### Q. CTE와 뷰(View)는 어떻게 다른가?
뷰는 데이터베이스 카탈로그에 정의가 영구 저장되고 여러 쿼리에서 재사용되며 권한 부여 대상도 될 수 있다. CTE는 해당 쿼리 실행 동안에만 존재하고 다른 쿼리에서 재사용할 수 없다. "여러 곳에서 반복 사용"할 로직은 뷰로, "이 쿼리 안에서만 단계를 나누고 싶다"면 CTE로 가는 것이 일반적인 기준이다.

### Q. 같은 CTE를 쿼리 안에서 여러 번 참조하면 매번 재계산되는가?
PostgreSQL은 버전에 따라 다르다. `MATERIALIZED`로 강제하거나 옵티마이저가 물질화를 선택하면 한 번 계산된 결과를 재사용하지만, 인라인되면 참조할 때마다 다시 평가될 수 있다. MySQL 8.4에서 물질화된 CTE는 여러 번 참조해도 쿼리당 한 번 물질화한다. 병합 여부는 `MERGE`/`NO_MERGE` 힌트와 병합 가능 조건으로 제어하며 PostgreSQL의 `AS MATERIALIZED` 문법을 사용할 수 없다.

### Q. 재귀 CTE로 무한 루프에 빠지는 전형적인 상황과 예방법은?
순환 참조가 있는 그래프(A→B→C→A)에서 종료 조건 없이 재귀 멤버를 실행하면 새로운 행이 계속 생성돼 종료되지 않는다. 예방법은 두 가지다. 첫째, 방문 경로를 배열에 누적하고 이미 방문한 노드면 재귀를 중단하는 조건을 추가한다. 둘째, MySQL이라면 `cte_max_recursion_depth`로 안전장치를 걸어 최소한 서버가 무한정 자원을 소모하지 않도록 막는다. 프로덕션에서는 두 가지를 함께 적용하는 것이 안전하다.

### Q. 재귀 CTE 대신 애플리케이션에서 반복 쿼리로 계층을 조회하는 것과 비교하면 어떤 트레이드오프가 있는가?
재귀 CTE는 여러 단계의 탐색을 한 SQL 요청으로 보내고, PostgreSQL의 일반 `SELECT`에서는 한 문장의 스냅샷으로 트리를 읽는다. 애플리케이션이 단계마다 따로 조회하면 왕복 횟수와 관찰 시점이 달라진다.

예를 들어 처음 경로가 `1 → 2`, `9 → 3`일 때 앱이 1의 자식으로 2를 읽었다. 그 직후 다른 트랜잭션이 2와 3의 부모를 함께 바꿔 `9 → 2 → 3`을 커밋했다. **루트 1의 자손**을 읽은 결과를 PostgreSQL 19에서 비교하면 다음과 같다.

| 조회 방식 | 얻은 자손 |
|---|---|
| 변경 전 또는 후의 재귀 CTE 한 번 | 변경 전은 `[2]`, 변경 후는 `[]` |
| 같은 READ COMMITTED 트랜잭션에서 단계별 조회 | `[2, 3]`. 옛 1의 자식과 새 2의 자식을 합친다. |
| 같은 REPEATABLE READ 트랜잭션에서 단계별 조회 | `[2]`. 두 조회가 같은 스냅샷을 쓴다. |

`[2, 3]`은 루트 1에 실제로 함께 속했던 적이 없다. 트리가 넓으면 재귀 CTE도 DB 안에서 큰 작업 테이블을 만들 수 있으므로, 조회 횟수와 함께 탐색 범위·메모리 비용을 본다.

### Q. 카테고리 트리처럼 자주 조회되는 계층 구조에 재귀 CTE만 쓰는 것이 항상 최선인가?
아니다. 조회가 매우 빈번하고 계층 변경은 드물다면, 재귀 CTE로 매번 계산하기보다 각 노드의 상위-하위 관계를 미리 펼쳐 저장하는 클로저 테이블이나, `path`(예: `1/4/12/`) 문자열 컬럼으로 조상/자손 관계를 인덱스 하나로 조회하는 경로 열거(path enumeration) 방식이 읽기 성능에서 유리하다. 재귀 CTE는 유연성이 필요하거나 트리 변경이 잦은 경우에 더 적합하다.

## 관련 개념
- [윈도우 함수](윈도우%20함수.md)
- [ERD 설계와 다대다 관계 처리](ERD%20설계와%20다대다%20관계%20처리.md)
- [정규화와 반정규화](../관계형%20DB%20기초/정규화와%20반정규화.md)
- [실행 계획 읽는 법](../관계형%20DB%20기초/실행%20계획%20읽는%20법.md)

## 참고 자료

- [PostgreSQL 18 WITH Queries](https://www.postgresql.org/docs/18/queries-with.html) — §7.8.2 재귀 평가·중복 제거·배열과 CYCLE, §7.8.3 물질화·부모 요구량에 따른 조기 종료와 정렬·조인의 전체 소비, §7.8.4 미참조 변경 CTE 실행과 같은 행의 중복 변경 제약.
- [PostgreSQL 19 Transaction Isolation](https://www.postgresql.org/docs/19/transaction-iso.html) — READ COMMITTED의 문장별 스냅샷과 REPEATABLE READ의 트랜잭션 스냅샷.
- [PostgreSQL 19 Cycle Detection](https://www.postgresql.org/docs/19/queries-with.html#QUERIES-WITH-CYCLE) — CTE 괄호 뒤의 `CYCLE` 절과 순환 행 표시·추가 재귀 중단.
- [PostgreSQL 14 Recursive Query Search Order](https://www.postgresql.org/docs/14/queries-with.html#QUERIES-WITH-SEARCH) — SEARCH가 만드는 정렬용 열과 평가 순서의 구분.
- [MySQL 8.4 WITH: Recursive Common Table Expressions](https://dev.mysql.com/doc/refman/8.4/en/with.html#common-table-expressions-recursive) — 재귀 문법·깊이 기본값·LIMIT, 앵커 기준 결과 타입과 재귀 문자열 확장 조건.
- [MySQL 8.4 CTE Optimization](https://dev.mysql.com/doc/refman/8.4/en/derived-table-optimization.html) — 1회 물질화 및 MERGE/NO_MERGE.
- [PostgreSQL 11 WITH §7.8.1](https://www.postgresql.org/docs/11/queries-with.html) — PostgreSQL 11: 부모 쿼리와의 최적화 장벽·SELECT CTE 조기 종료.
- [PostgreSQL 12 WITH](https://www.postgresql.org/docs/12/queries-with.html) — PostgreSQL 12: 비재귀·부작용 없는 SELECT CTE의 병합과 MATERIALIZED/NOT MATERIALIZED.
