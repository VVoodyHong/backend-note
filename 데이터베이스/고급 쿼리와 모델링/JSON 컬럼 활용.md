---
category: "데이터베이스/고급 쿼리와 모델링"
tags: ["database", "json", "jsonb", "mysql", "postgresql", "schema-design"]
aliases: ["JSONB"]
updated: 2026-12-20
---

# JSON 컬럼 활용

## 핵심 정의

관계형 DB의 JSON 컬럼에는 반정형(semi-structured) 데이터를 저장한다. 문서 안의 필드도 SQL로 조회하거나 인덱싱할 수 있다. 상품마다 필요한 ID와 이름은 일반 컬럼에 두고, 노트북의 `ram_gb`처럼 품목마다 달라지는 속성은 `attributes` 문서에 넣을 수 있다. 검색 조건에 자주 쓰거나 제약을 걸어야 하는 필드는 [[#Q. 노트북의 CPU와 메모리 용량을 모두 JSON에 넣어도 될까?|일반 컬럼에 둘지도 검토한다]].

## 동작 원리 / 구조

### MySQL의 JSON 타입

MySQL 5.7.8부터 지원하는 `JSON` 타입은 문서를 바이너리 형식으로 저장한다. 값 하나를 읽을 때마다 원래 문자열 전체를 다시 파싱할 필요가 없다.

MySQL 8.4의 빈 연습용 스키마에 노트북 한 대를 등록한다. 메모리가 16GB 이상이면 상품 ID와 CPU를 반환한다. JSON 경로에서 값 하나를 꺼내는 `JSON_VALUE()`는 MySQL 8.0.21부터 지원한다.

```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  name VARCHAR(200),
  attributes JSON
);

INSERT INTO products VALUES
  (1, '노트북', '{
    "cpu": "i7", "ram_gb": 16,
    "tags": ["office", "gaming"], "tag_ids": [10, 20]
  }');

SELECT id, JSON_VALUE(attributes, '$.cpu') AS cpu
FROM products
WHERE JSON_VALUE(attributes, '$.ram_gb' RETURNING UNSIGNED) >= 16;
```

예제는 `(1, i7)` 한 행을 반환한다. MySQL 8.4.13의 `RETURNING UNSIGNED`는 JSON 숫자 `16`과 숫자로 변환할 수 있는 JSON 문자열 `"16"`을 모두 16으로 반환한다. 경로의 키가 없거나 값이 JSON null이면 위 쿼리의 기본 처리에서 SQL NULL이 되어 비교를 통과하지 않는다. 숫자 타입 자체를 강제해야 하면 타입 조건도 검사한다. JSON null을 `->>`로 읽었을 때는 [[#필드 누락·JSON null·SQL NULL과 CHECK|텍스트 추출 결과]]를 확인한다.

JSON 컬럼 자체는 직접 인덱싱할 수 없다. 대신 두 가지 방법으로 인덱싱한다.

1. **생성 컬럼(Generated Column) + 일반 인덱스**: JSON에서 값을 추출해 가상/저장 컬럼으로 만들고 그 컬럼에 인덱스를 건다.
   ```sql
   ALTER TABLE products
     ADD COLUMN ram_gb INT UNSIGNED GENERATED ALWAYS AS
       (JSON_VALUE(attributes, '$.ram_gb' RETURNING UNSIGNED)) VIRTUAL,
     ADD INDEX idx_ram_gb (ram_gb);

   SELECT id FROM products WHERE ram_gb >= 16;
   ```
2. **함수형 인덱스(Functional Index)**: 위 생성 컬럼 대신 다음처럼 추출 식에 직접 인덱스를 걸어도 된다. 첫 조회의 필터 식과 경로·반환 타입을 맞췄다.
   ```sql
   CREATE INDEX idx_ram_gb_expression ON products ((
     JSON_VALUE(attributes, '$.ram_gb' RETURNING UNSIGNED)
   ));
   ```

배열 원소에는 다중값 인덱스(Multi-Valued Index, MVI, MySQL 8.0.17+)를 써서 `MEMBER OF()`, `JSON_CONTAINS()`, `JSON_OVERLAPS()` 조건을 지원할 수 있다. 아래 쿼리는 ID 1을 반환한다. 작은 데이터셋에서는 옵티마이저가 전체 스캔을 고를 수 있다.

```sql
ALTER TABLE products
  ADD INDEX idx_tag_ids ((CAST(attributes->'$.tag_ids' AS UNSIGNED ARRAY)));

SELECT id FROM products WHERE 20 MEMBER OF (attributes->'$.tag_ids');
```

### 숫자 변환과 JSON 포함 검색

상품 1의 `ram_gb`에는 JSON 숫자 `16`이 있다. 상품 2의 같은 필드에는 JSON 문자열 `"16"`을 넣는다. 앞에서 생성 열을 추가했어도 원본 열만 지정한다.

```sql
INSERT INTO products (id, name, attributes)
VALUES (2, '태블릿', '{"ram_gb":"16"}');
```

MySQL 8.4.13에서 두 상품을 조회했다. PostgreSQL 19에서는 `attributes`를 `jsonb`로 두고 같은 값을 비교했다.

| 필터 | 반환한 상품 ID |
|---|---|
| MySQL · `JSON_VALUE(attributes, '$.ram_gb' RETURNING UNSIGNED) = 16` | 1, 2 |
| PostgreSQL · `JSON_VALUE(attributes, '$.ram_gb' RETURNING integer) = 16` | 1, 2 |
| MySQL · `JSON_CONTAINS(attributes, '{"ram_gb":16}')` | 1 |
| PostgreSQL · `attributes @> '{"ram_gb":16}'` | 1 |

포함 검색은 JSON 값의 타입도 비교한다. 숫자 변환을 쓰던 조건을 포함 검색으로 바꾸면 숫자를 문자열로 담은 행은 빠진다.

### PostgreSQL의 JSON vs JSONB

GIN(Generalized Inverted Index)은 문서에서 뽑은 검색 키마다 그 키가 들어 있는 행의 위치를 모아 두는 역색인이다. 한 문서가 여러 키의 목록에 들어갈 수 있다.

| 비교 기준 | `json` | `jsonb` |
|---|---|---|
| 저장 방식 | 입력 텍스트 그대로 저장 | 파싱된 바이너리 구조로 저장 |
| 입력 처리 | JSON 문법 검사 | 문법 검사 후 내부 구조로 변환 |
| 필드 조회 | 텍스트 재파싱 필요 | 저장한 구조에서 읽음 |
| 키 순서/중복 키 | 원본 그대로 보존 | 정규화됨(중복 키 제거, 순서 변경) |
| 인덱싱 | 문서 전체 GIN은 지원하지 않지만 추출한 스칼라의 표현식 인덱스는 가능 | GIN 및 표현식 인덱스 지원 |

본문의 `events.payload`처럼 필드 포함 여부를 반복 검색하고 GIN 인덱스를 만들 때는 `jsonb`가 맞는다. 반대로 입력의 공백·객체 키 순서·중복 키까지 보존해야 하면 PostgreSQL의 `json`을 선택할 이유가 있다. `jsonb`에 저장한 뒤 문자열로 다시 직렬화해도 원래 표현은 복원되지 않는다.

#### 키가 두 번 들어왔는지는 언제 검사해야 하는가?

수량을 `{"qty":2, "qty":5}`처럼 두 번 보냈다. PostgreSQL 19에서 `->>'qty'`로, MySQL 8.4.13에서 `JSON_VALUE`로 수량을 읽었다.

| 저장 타입 | 문서에 남은 수량 | 필드 조회 |
|---|---|---:|
| PostgreSQL `json` | 2와 5 모두 | 5 |
| PostgreSQL `jsonb` | 마지막 값 5 | 5 |
| MySQL `JSON` | 마지막 값 5 | 5 |

필드만 읽으면 셋 모두 5다. 중복 입력을 거절해야 한다면 **정규화하기 전의 원문**을 검사한다. PostgreSQL 19에서 같은 문자열을 두 시점에 검사했다.

```sql
WITH samples(raw) AS (
  VALUES ('{"qty":2, "qty":5}'), ('{"qty":5}')
)
SELECT raw,
       raw IS JSON OBJECT WITH UNIQUE KEYS AS before,
       raw::jsonb::text IS JSON OBJECT WITH UNIQUE KEYS AS after
FROM samples;
```

두 수량을 보낸 행은 `before=false`였지만 `after=true`였다. 이미 `jsonb`로 바꾼 문서에는 비교할 중복 키가 남지 않는다. 하나만 보낸 행은 둘 다 참이다.

#### 이벤트에서 조건에 맞는 품목 읽기

같은 연결에서 `click`과 `view` 이벤트를 만든다. `click`의 품목마다 품목 코드(SKU)와 수량(`qty`)이 있고 `view`의 품목 배열은 비었다. 먼저 `@>`로 `click`을 포함하는 문서의 ID를 찾는다.

```sql
CREATE TEMP TABLE events (
  id BIGSERIAL PRIMARY KEY,
  payload JSONB
);

INSERT INTO events (payload) VALUES
  ('{"type":"click","qty":2,"tags":["rare"],"items":[
    {"sku":"B","qty":1},{"sku":"A","qty":2}
  ]}'),
  ('{"type":"view","qty":1,"tags":[],"items":[]}');

-- 포함 관계(containment) 검색
SELECT id FROM events WHERE payload @> '{"type": "click"}';
```

포함 검색의 결과는 ID 1 한 행이다. 두 문서 모두 `tags` 키가 있지만 `rare`라는 태그가 있는 문서는 하나뿐이다. PostgreSQL 19에서 `?`를 문서 전체와 태그 배열에 각각 적용해 보자.

| 조건 | 결과 ID | 기본 GIN을 둘 곳 |
|---|---|---|
| `payload ? 'tags'` | 1, 2 | 문서 전체 |
| `payload -> 'tags' ? 'rare'` | 1 | 태그 배열 |

첫 조건에는 문서 전체의 기본 GIN 인덱스가 맞는다. 두 번째 조건은 `payload -> 'tags'`에 연산자를 적용하므로 그 표현식에 GIN 인덱스를 만든다. 다음은 검색 방식에 따라 고를 수 있는 인덱스다.

```sql
CREATE INDEX idx_payload_gin ON events USING GIN (payload);
CREATE INDEX idx_tags_gin ON events USING GIN ((payload -> 'tags'));

-- 포함 검색 위주라면
CREATE INDEX idx_payload_gin_pathops
  ON events USING GIN (payload jsonb_path_ops);

-- type의 텍스트 값으로 등호 비교를 한다면
CREATE INDEX idx_payload_type ON events ((payload->>'type'));
```

두 건만 조회하면 순차 스캔이 더 저렴할 수 있다. 연습용 연결에서 `enable_seqscan=off`로 두 조건의 `EXPLAIN`을 확인했을 때는 각각 `idx_payload_gin`과 `idx_tags_gin`을 사용했다. 실행 계획을 비교한 뒤에는 `RESET enable_seqscan`으로 되돌린다.

#### JSON_TABLE로 품목 하나를 한 행으로 펼치기

PostgreSQL 17부터 `JSON_TABLE`과 `JSON_VALUE`·`JSON_QUERY`·`JSON_EXISTS`를 지원한다. [[#이벤트에서 조건에 맞는 품목 읽기|두 이벤트를 넣은 연결]]에서 `JSON_TABLE`로 품목 배열을 펼친다. 배열 안의 순서는 `FOR ORDINALITY` 열로 받는다.

```sql
SELECT e.id, t.pos, t.sku, t.qty
FROM events AS e
CROSS JOIN JSON_TABLE(e.payload, '$.items[*]' COLUMNS (
  pos FOR ORDINALITY,
  sku TEXT PATH '$.sku',
  qty INT PATH '$.qty'
)) AS t
ORDER BY e.id, t.pos;
```

| 이벤트 ID | 품목 순서 | SKU | 수량 |
|---:|---:|---|---:|
| 1 | 1 | B | 1 |
| 1 | 2 | A | 2 |

두 번째 이벤트는 배열이 비어 있어 `CROSS JOIN` 결과에 행이 없다. 빈 이벤트까지 남기려면 `CROSS JOIN`을 `LEFT JOIN`으로 바꾸고 `AS t` 뒤에 `ON TRUE`를 붙인다. 이때 `(2, NULL, NULL, NULL)` 한 행이 추가된다.

`FOR ORDINALITY`는 각 이벤트에서 1부터 시작하는 위치를 열로 만들고, 바깥의 `ORDER BY`가 출력 순서를 정한다. 품목 수를 구할 때는 [[ERD 설계와 다대다 관계 처리#수강이 없는 학생까지 집계하기|외부 조인에서 수강 수를 세듯]] `COUNT(t.pos)`로 빈 이벤트의 추가 행을 제외한다.

#### 품목이 없는 경우와 SKU가 없는 경우

PostgreSQL 19.0에서 위 쿼리의 `sku TEXT PATH '$.sku'` 뒤에 `ERROR ON EMPTY`를 추가했다. 이벤트 1은 그대로 두고 이벤트 2의 `items`만 바꿨다. 배열에 품목을 넣는 두 경우에는 `qty`가 모두 1이다.

| 이벤트 2의 배열 | 조회 결과 |
|---|---|
| 빈 배열 `[]` | 1번에서 2행 |
| 1개 · `sku` 누락 | 오류 `22035` |
| 1개 · `sku`가 `null` | 2번 1행 추가 · SKU는 SQL NULL |

`$.items[*]`로 품목 행을 만든 뒤 각 행에서 `$.sku`를 찾는다. 열의 `ERROR ON EMPTY`는 이 두 번째 경로가 비었을 때 적용된다. JSON null은 경로에서 찾은 값이며 이 예에서는 SQL NULL로 반환된다.

### 필드 누락·JSON null·SQL NULL과 CHECK

PostgreSQL에서 `qty`에 대해 키 존재 여부(`?`), `jsonb_typeof`로 읽은 타입, `->>`로 꺼낸 텍스트를 비교한다. 표에서 NULL은 SQL NULL이고 작은따옴표 안은 문자열이다.

| 입력 | 키 존재 | 타입 | 텍스트 |
|---|---|---|---|
| SQL NULL | NULL | NULL | NULL |
| 빈 객체 | false | NULL | NULL |
| JSON null | true | 'null' | NULL |
| 문자열 `"null"` | true | 'string' | 'null' |
| 숫자 2 | true | 'number' | '2' |

PostgreSQL 19에서 `WHERE (payload->>'qty') = 'null'`은 문자열 행만 선택했다. 키 누락과 JSON null은 모두 SQL NULL로 추출된다. `payload ? 'qty'`로 키가 있는지 확인하거나 `jsonb_typeof(payload->'qty')`로 둘을 구별한다.

MySQL 8.4.13에서도 같은 `qty`를 비교했다.

- `payload->>'$.qty'`는 JSON null과 문자열 `"null"`을 모두 텍스트 `'null'`로 반환했다. 등호 조건에 두 행이 모두 걸렸다.
- `JSON_TYPE(payload->'$.qty')`는 두 행에 각각 `'NULL'`, `'STRING'`을 반환해 타입을 구분했다.
- `JSON_VALUE(payload, '$.qty') IS NULL`은 컬럼 자체가 SQL NULL인 행, 키가 없는 빈 객체, JSON null을 선택했다.

이 차이는 제약에도 남는다. PostgreSQL 19에서 `payload ->> 'email'`에 기본 UNIQUE 인덱스를 만들고 `{}`와 `{"email":null}`을 넣으면 SQL NULL 두 개로 취급해 둘 다 들어갔다. 같은 인덱스에 `NULLS NOT DISTINCT`를 지정하자 두 번째 입력이 거절됐다. [[MongoDB 기본 구조#선택 필드의 unique 인덱스: 누락과 null|MongoDB의 일반 단일 필드 unique 인덱스]]는 같은 입력에서 기본 동작이 후자와 같다.

CHECK 제약은 결과가 TRUE뿐 아니라 SQL NULL이어도 통과한다. 따라서 `CHECK (jsonb_typeof(payload->'qty') = 'number')`만으로 필수 숫자 필드를 강제하면 키가 없는 문서가 통과한다. 객체 안에 숫자 필드가 반드시 있어야 한다면 전체 판정을 `IS TRUE`로 감싼다. [[#이벤트에서 조건에 맞는 품목 읽기|임시 테이블에 넣은 두 이벤트]]는 모두 통과한다.

```sql
-- PostgreSQL 18: SQL NULL, 비객체, 누락, JSON null, 문자열 숫자를 거부
ALTER TABLE events ADD CONSTRAINT events_numeric_qty
CHECK ((jsonb_typeof(payload) = 'object'
        AND jsonb_typeof(payload -> 'qty') = 'number') IS TRUE);
```

수량에 음수나 소수를 허용할지는 별도 조건이다. JSON 컬럼 자체의 NOT NULL은 필드 존재를 보장하지 않는다. 기존 행이 제약을 위반하면 제약을 추가할 수 없으므로 배포 전 누락·JSON null·문자열 값을 각각 집계하고 정리한다.

### jsonb_set의 중간 경로와 SQL NULL 인자

PostgreSQL 19.0에서 42번 프로필의 `settings.theme`을 `"dark"`로 바꾸려고 한다. 빈 문서에는 `settings`가 없다. 자동 커밋을 켜고 두 문장의 반환값을 비교한다.

```sql
CREATE TEMP TABLE profile (id int PRIMARY KEY, payload jsonb);
INSERT INTO profile VALUES (42, '{}');

UPDATE profile
SET payload = jsonb_set(payload, '{settings,theme}', '"dark"', true)
WHERE id = 42 RETURNING payload;

UPDATE profile
SET payload['settings']['theme'] = '"dark"'::jsonb
WHERE id = 42 RETURNING payload;
```

첫 `UPDATE`가 빈 문서를 그대로 두므로 둘째 문장도 `{}`에서 시작한다. 나머지 경우는 **각 UPDATE 직전**에 `UPDATE profile SET payload = '{"settings":{}}' WHERE id = 42;`로 초기화한다. 오른쪽 값만 `'{"settings":null}'` 또는 SQL `NULL`로 바꿔 반복한다.

| 입력 | `jsonb_set` | 첨자 대입 |
|---|---|---|
| 빈 문서 | `{}` 유지 | `theme` 생성 |
| 설정이 빈 객체 | `theme` 생성 | `theme` 생성 |
| 설정이 JSON null | JSON null 유지 | 오류 `22023` |
| SQL NULL | SQL NULL 유지 | `theme` 생성 |

`theme`을 생성한 경우의 문서는 `{"settings":{"theme":"dark"}}`다. 함수의 `true`는 마지막 경로 항목의 생성을 허용한다. 첨자 대입은 누락된 중간 객체도 만들고, 컬럼이 SQL NULL이면 첫 첨자에 맞춰 빈 객체나 배열에서 시작한다. 중간 값이 JSON null이나 문자열이면 더 들어갈 수 없어 오류가 난다.

오류가 난 경우를 제외하면 두 UPDATE의 영향 행 수는 모두 1이었다. 쓰기가 필드 생성을 전제로 한다면 행 수와 함께 `RETURNING payload`로 저장된 경로까지 확인한다.

새 값에도 두 종류의 null이 들어올 수 있다. `jsonb_set`에 새 값으로 SQL NULL을 넘기면 함수 전체가 SQL NULL을 반환한다. JSON 필드에 null을 넣으려면 `'null'::jsonb`로 전달한다. `jsonb_set_lax`에서는 `null_value_treatment`로 SQL NULL을 어떻게 처리할지 정한다. 기본값 `use_json_null`은 JSON null을 저장한다. 오류를 내거나 필드를 지우거나 원문을 유지할 수도 있다.

첨자 대입에서 우변의 SQL NULL은 대상 위치에 JSON null로 저장된다. 배열 길이 밖에 대입하면 필요한 빈자리를 JSON null로 채운다. 예를 들어 SQL NULL인 컬럼에 `SET payload[2] = '2'::jsonb`를 적용하면 `[null, null, 2]`가 저장된다.

## 실무 관점

- **가변 필드**를 JSON에 담을 때도 단위와 허용 타입을 정한다. 노트북의 `ram_gb`처럼 자주 범위를 조회하는 필드는 표현식 인덱스나 생성 열을 검토한다.
- **원문 보존**이 필요하면 중복 키·공백·순서가 변환 과정에서 사라지는지 본다. PostgreSQL의 `json`은 입력 텍스트를 보존하지만 `jsonb`와 MySQL `JSON`은 그렇지 않다.
- **부분 업데이트**. PostgreSQL의 `jsonb_set()`이나 MySQL의 `JSON_SET()`을 DB의 현재 컬럼 값에 적용하면, 앱이 과거에 읽은 문서로 다른 경로까지 덮어쓰는 문제를 줄일 수 있다. 같은 경로를 두 요청이 바꾸거나 앱에서 미리 계산한 값으로 갱신할 때는 조건부 UPDATE·버전 검사로 충돌을 처리한다.

  MySQL 8.4의 제자리 갱신(in-place update)은 `JSON_SET()`, `JSON_REPLACE()`, `JSON_REMOVE()`로 기존 항목을 교체·삭제할 때 적용될 수 있다. 새 값이 기존 공간이나 이전 부분 갱신으로 확보한 여유 공간에 들어가는 등의 조건도 맞아야 한다. 여유 공간은 `JSON_STORAGE_FREE()`로 확인한다.
- PostgreSQL은 JSON 필드 하나를 바꾸는 `UPDATE`에도 새 행 버전을 만든다. 큰 문서에서 자주 바뀌는 값이나 계속 쌓이는 주문 이력은 별도 열이나 테이블로 나눌 수 있다.
- PostgreSQL에서 추출한 값의 등호 비교에는 B-tree 표현식 인덱스를, 문서 포함 검색에는 [[#Q. PostgreSQL에서 JSON 검색용 GIN을 어떻게 고를까?|GIN 연산자 클래스]]를 검토한다. 실제 선택은 `EXPLAIN`에서 확인한다.

**MySQL에서 `cpu` 값 `i7`과 `I7`을 같게 볼까?** 실행 계획에 함수형 인덱스가 없다면 조회 식과 인덱스 식의 문자열 비교 규칙(콜레이션)을 대조한다.

MySQL 8.4.13에서 별도 `products` 테이블에 ID 1·2·3의 `cpu`를 각각 `i7`·`I7`·`i3`로 넣었다. `attributes->>'$.cpu'`는 `JSON_UNQUOTE()`를 거쳐 `utf8mb4_bin`을 쓴다. 이 값을 `CAST(... AS CHAR(16))`로 변환하면 이 연결에서는 `utf8mb4_0900_ai_ci`가 적용됐다.

두 식 중 하나로 `'i7'`과 비교하며 `SELECT id`의 결과와 `EXPLAIN`의 `type`을 봤다. 인덱스는 같은 `CAST` 식으로 하나씩 만들고 `ANALYZE TABLE products`를 실행했다.

| 인덱스 식 | 조회 식 | 계획과 ID |
|---|---|---|
| `CAST` | `->>` | `ALL` · 1 |
| `CAST` | `CAST` | `ref` · 1, 2 |
| `CAST` 뒤에 `COLLATE utf8mb4_bin` | `->>` | `ref` · 1 |

두 번째 조회는 인덱스를 쓰지만 대소문자를 구별하지 않는다. `i7`만 찾아야 한다면 조회 조건을 유지하고 세 번째처럼 인덱스 식을 맞춘다.

### GIN의 `fastupdate` 설정과 기존 대기 목록

`fastupdate=on`이면 GIN은 새 인덱스 항목을 대기 목록(pending list)에 모아 본 구조에 나중에 합친다. 검색할 때는 대기 목록도 확인한다.

PostgreSQL 19.0의 **새 연결**에서 [[#이벤트에서 조건에 맞는 품목 읽기|이벤트 예제]]의 `CREATE TEMP TABLE events`만 먼저 실행한다. 기본 GIN 인덱스 `idx_payload_gin`을 만든 **뒤에** `click`·`view` 두 행을 넣는다. `pgstattuple` 확장의 `pgstatginindex`로 `pending_tuples`를 읽고 같은 `click` 포함 검색을 반복했다. 실습 연결에서는 `enable_seqscan=off`를 적용해 계획에서 GIN 사용을 확인했다.

| 시점 | 대기 튜플 | 검색 ID |
|---|---:|---|
| 기능을 켜고 ID 1·2 삽입 | 2 | 1 |
| `fastupdate=off` 적용 | 2 | 1 |
| 새 `click` ID 3 삽입 | 2 | 1, 3 |
| 대기 목록 수동 정리 | 0 | 1, 3 |

`fastupdate`를 끄면 새 항목은 본 구조에 직접 들어간다. 실습에서는 인덱스에 `gin_clean_pending_list`를 호출해 기존 목록을 정리했다. 테이블의 `VACUUM`으로도 정리할 수 있다. 검색 결과가 그대로여도 목록 크기는 별도로 확인한다.

## 심화 Q&A

### Q. 노트북의 CPU와 메모리 용량을 모두 JSON에 넣어도 될까?
상세 화면에만 표시할 `cpu`는 JSON에 넣기 좋다. 검색 필터로 매번 쓰는 `ram_gb`는 식 인덱스로 필요한 성능이 나는지 본다. 입력 시점에 범위·단위·타입까지 강제해야 한다면 타입을 지정한 컬럼으로 분리한다. 다른 테이블을 참조하는 상품 ID는 외래 키를 걸 수 있는 컬럼에 둔다.

### Q. PostgreSQL에서 JSON 검색용 GIN을 어떻게 고를까?
키 존재 여부(`?`, `?|`, `?&`)를 GIN 인덱스로 검색하려면 기본 `jsonb_ops`를 사용한다. 포함 관계(`@>`)나 jsonpath 매치(`@?`, `@@`) 위주라면 `jsonb_path_ops`를 검토한다. 값과 그 경로의 키를 함께 해시하므로 인덱스가 대체로 작고, 일치하는 후보를 더 좁힐 수 있다. 값이 없는 빈 객체나 배열만 찾는 검색에서는 전체 인덱스 스캔이 필요할 수 있다. 두 인덱스를 함께 유지하면 쓰기·저장 비용이 늘어난다.

### Q. JSON 컬럼에 외래키(foreign key) 제약을 걸 수 있는가?
PostgreSQL 19에서 `jsonb` 열이 다른 테이블의 `jsonb` 기본 키를 참조하면 **문서 전체 값**을 비교한다. 부모의 키가 JSON 숫자 `7`이면 자식 값 `7`은 일치하지만 문서 `{"product_id":7}`은 일치하지 않는다.

상품 7이 실제로 존재하는지 검사하려면 별도의 ID 열을 둔다. PostgreSQL 19에서 문서의 ID를 저장 생성 열(stored generated column)로 추출하고 그 열에 외래키를 걸었다.

```sql
CREATE TEMP TABLE json_catalog (id int PRIMARY KEY);
INSERT INTO json_catalog VALUES (7);
CREATE TEMP TABLE order_json (
  doc jsonb,
  product_id int GENERATED ALWAYS AS
    ((doc->>'product_id')::int) STORED
    NOT NULL REFERENCES json_catalog(id)
);
```

자동 커밋을 켜고 각 입력을 따로 실행한다. `INSERT INTO order_json(doc) VALUES ('{"product_id":7}')`은 성공한다. 8을 쓰면 외래키 위반(`23503`), `{}`나 `{"product_id":null}`을 넣으면 `NOT NULL` 위반(`23502`)이다. 문자열 `"7"`도 정수 7로 변환돼 통과한다. JSON 타입까지 제한하려면 [[#필드 누락·JSON null·SQL NULL과 CHECK|별도 검사]]가 필요하다.

### Q. MySQL의 다중값 인덱스에 같은 태그를 세 번 넣으면?
태그 `[10, 10, 10]`을 넣어도 `10`을 찾는 검색에서 상품은 한 번만 나온다. 빈 배열에는 인덱스 항목이 생기지 않는다. MySQL 8.4.13에서 `idx_tag_ids`가 있는 상품 테이블에 `tag_ids`만 바꿔 행을 하나씩 추가했다.

- `[]`는 저장됐다. `10 MEMBER OF (attributes->'$.tag_ids')`로 검색하면 이 상품은 빠진다.
- `[10, null]`은 배열에 JSON null이 있어 입력부터 `3903` 오류로 거부됐다.

[[#MySQL의 JSON 타입|원소를 찾는 다중값 인덱스]]는 범위 스캔, 인덱스만 읽는 스캔, `ALGORITHM=INPLACE` 생성을 지원하지 않는다.

### Q. JSON 필드의 통계가 왜 필요할까?
특정 필드에 값이 얼마나 자주 나오는지 모르면 옵티마이저가 조건을 통과할 행 수를 잘못 짐작해 조인 순서나 읽기 경로가 달라질 수 있다.

PostgreSQL 19.0에서 `click` 1,000건과 `view` 9,000건을 만든다. 같은 연결에서 첫 실행 계획과 표현식 통계를 수집한 뒤의 계획을 비교한다.

```sql
CREATE TEMP TABLE events_stat AS
SELECT jsonb_build_object(
         'type', CASE WHEN i <= 1000 THEN 'click' ELSE 'view' END
       ) AS payload
FROM generate_series(1, 10000) AS g(i);

ANALYZE events_stat;
EXPLAIN ANALYZE
SELECT * FROM events_stat WHERE payload->>'type' = 'click';

CREATE STATISTICS type_s
  ON ((payload ->> 'type')) FROM events_stat;
ANALYZE events_stat;
EXPLAIN ANALYZE
SELECT * FROM events_stat WHERE payload->>'type' = 'click';
```

`Seq Scan`의 예상 행 수는 `rows=50`에서 `rows=1000`으로 바뀌었다. 두 번 모두 실제로 1,000행을 돌려주고 9,000행을 걸렀다. 표현식 통계는 [[실행 계획 읽는 법#확장 통계로 고칠 수 있는 추정 오류의 범위|행 수 추정]]을 개선해도 새 검색 경로를 만들지는 않는다.

## 관련 개념
- [NoSQL 데이터 모델 비교](../NoSQL/NoSQL%20데이터%20모델%20비교.md)
- [정규화와 반정규화](../관계형%20DB%20기초/정규화와%20반정규화.md)
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md)
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)

## 참고 자료

### MySQL의 저장 형식과 검색·갱신

- [MySQL 5.7.8 릴리스 노트](https://dev.mysql.com/doc/relnotes/mysql/5.7/en/news-5-7-8.html) · [8.0 CREATE INDEX](https://dev.mysql.com/doc/refman/8.0/en/create-index.html) · [8.0 JSON 검색 함수](https://dev.mysql.com/doc/refman/8.0/en/json-search-functions.html) — `JSON` 타입, 다중값 인덱스와 `JSON_VALUE()`를 처음 지원한 버전.
- [MySQL 8.4 JSON Data Type](https://dev.mysql.com/doc/refman/8.4/en/json.html) — JSON 바이너리 저장, 중복 키의 마지막 값 유지와 부분 갱신 조건.
- [MySQL 8.4 JSON Search Functions](https://dev.mysql.com/doc/refman/8.4/en/json-search-functions.html#function_json-value) — `JSON_VALUE()` 변환·NULL 처리·식 인덱스 예제.
- [MySQL 8.4 텍스트 추출 연산자](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/json-search-functions.html#operator_json-inline-path) · [JSON_TYPE](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/json-attribute-functions.html#function_json-type) — `->>`의 문자열 인용 부호 제거와 JSON null의 타입 이름.
- [MySQL 8.4 JSON_CONTAINS](https://dev.mysql.com/doc/refman/8.4/en/json-search-functions.html#function_json-contains) — 스칼라의 타입과 값에 따른 포함 조건.
- [MySQL 8.4 JSON Modification Functions](https://dev.mysql.com/doc/refman/8.4/en/json-modification-functions.html) — 현재 JSON 값의 경로 갱신과 반환값.
- [MySQL 8.4 CREATE INDEX](https://dev.mysql.com/doc/refman/8.4/en/create-index.html) · [CAST의 문자 집합과 콜레이션](https://dev.mysql.com/doc/refman/8.4/en/cast-functions.html) — 생성 열·함수형 인덱스의 비교 규칙, 연결 설정에 따른 문자열 변환과 다중값 인덱스의 제약.

### PostgreSQL의 배열과 필드 제약

- [PostgreSQL 17 Release Notes](https://www.postgresql.org/docs/17/release-17.html) — SQL/JSON 기능 도입.
- [PostgreSQL 19 JSON 함수와 연산자](https://www.postgresql.org/docs/19/functions-json.html) — `JSON_VALUE` 반환 타입, `IS JSON ... WITH UNIQUE KEYS`, `jsonb_set`의 중간 경로와 `jsonb_set_lax`의 SQL NULL 처리.
- [PostgreSQL 19 JSON_TABLE](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-TABLE) — 행·열 경로의 평가 범위, `FOR ORDINALITY`와 열별 `ON EMPTY`.
- [PostgreSQL 18.6 jsonfuncs.c](https://github.com/postgres/postgres/blob/REL_18_6/src/backend/utils/adt/jsonfuncs.c#L900-L919) — `jsonb_object_field_text`에서 JSON `null`을 SQL `NULL`로 반환하는 분기.
- [PostgreSQL 18 Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) — CHECK의 NULL 통과, UNIQUE의 NULL 처리와 NOT NULL의 역할.
- [PostgreSQL 19 생성 열](https://www.postgresql.org/docs/19/ddl-generated-columns.html) · [외래키](https://www.postgresql.org/docs/19/ddl-constraints.html#DDL-CONSTRAINTS-FK) — 저장 생성 열의 계산과 열 단위 참조 제약.

### 경로 갱신과 인덱스

- [PostgreSQL 19 JSON 자료형](https://www.postgresql.org/docs/19/datatype-json.html) · [PostgreSQL 19 JSON 인덱싱](https://www.postgresql.org/docs/19/datatype-json.html#JSON-INDEXING) · [JSONB 첨자 대입](https://www.postgresql.org/docs/19/datatype-json.html#JSONB-SUBSCRIPTING) — GIN 연산자 클래스·표현식 인덱스·빈 구조 검색과 첨자 대입의 중간 경로·타입 오류·배열 패딩.
- [PostgreSQL 19.0 jsonbsubs.c](https://github.com/postgres/postgres/blob/REL_19_0/src/backend/utils/adt/jsonbsubs.c#L262-L312) — 첨자 대입에서 SQL NULL인 원본과 우변의 처리.
- [PostgreSQL 18.6 pg_proc.dat](https://github.com/postgres/postgres/blob/REL_18_6/src/include/catalog/pg_proc.dat#L10478-L10483) — `jsonb_set`과 달리 `jsonb_set_lax`에 `proisstrict`를 거짓으로 지정한 부분.
- [PostgreSQL 18 Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html) — 두 요청이 같은 문서를 갱신할 때 기존 행의 변경을 기다리고 조건을 다시 평가하는 범위.
- [PostgreSQL 19 GIN Fast Update](https://www.postgresql.org/docs/19/gin.html#GIN-FAST-UPDATE) · [CREATE INDEX](https://www.postgresql.org/docs/19/sql-createindex.html) · [pgstattuple](https://www.postgresql.org/docs/19/pgstattuple.html) — GIN 대기 목록의 검색·정리, `fastupdate` 설정 변경의 범위, `pending_tuples` 관측.
- [PostgreSQL 19 CREATE STATISTICS](https://www.postgresql.org/docs/19/sql-createstatistics.html) — 단일 표현식 통계와 `ANALYZE`를 통한 수집.
