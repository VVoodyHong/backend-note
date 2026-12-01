---
category: "데이터베이스/고급 쿼리와 모델링"
tags: ["database", "json", "jsonb", "mysql", "postgresql", "schema-design"]
updated: 2026-12-01
---

# JSON 컬럼 활용

## 핵심 정의

JSON 컬럼은 관계형 DB에 반정형(semi-structured) 데이터를 저장하고 내부 필드를 SQL로 조회하거나 인덱싱할 수 있게 하는 타입이다. 상품 ID와 이름은 여러 상품이 공유하므로 일반 컬럼에 두고, 노트북의 `ram_gb`처럼 품목마다 달라지는 속성은 `attributes` 문서에 넣을 수 있다. 자주 거르는 조건이나 제약을 적용할 필드는 어느 쪽에 둘지 따로 판단한다.

## 동작 원리 / 구조

### MySQL의 JSON 타입

MySQL 5.7부터 네이티브 `JSON` 타입을 지원한다. 아래 예제는 `JSON_VALUE()`를 제공하는 MySQL 8.4 기준이다(이 함수는 8.0.21 도입). 텍스트가 아니라 내부적으로 파싱된 바이너리 형식으로 저장돼, 매번 문자열을 파싱하지 않고 빠르게 특정 값에 접근할 수 있다.

```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  name VARCHAR(200),
  attributes JSON
);

INSERT INTO products VALUES
  (1, '노트북', '{"cpu": "i7", "ram_gb": 16, "tags": ["office", "gaming"], "tag_ids": [10, 20]}');

SELECT id, JSON_VALUE(attributes, '$.cpu') AS cpu
FROM products
WHERE JSON_VALUE(attributes, '$.ram_gb' RETURNING UNSIGNED) >= 16;
```

예제는 `(1, i7)` 한 행을 반환한다. MySQL 8.4.13의 `RETURNING UNSIGNED`는 JSON 숫자 `16`과 숫자로 변환할 수 있는 JSON 문자열 `"16"`을 모두 16으로 반환한다. 경로의 키가 없거나 값이 JSON null이면 위 쿼리의 기본 처리에서 SQL NULL이 되어 비교를 통과하지 않는다. 숫자 타입 자체를 강제해야 하면 타입 조건도 검사한다.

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

### PostgreSQL의 JSON vs JSONB

| 비교 기준 | `json` | `jsonb` |
|---|---|---|
| 저장 방식 | 입력 텍스트 그대로 저장 | 파싱된 바이너리 구조로 저장 |
| 입력 속도 | 빠름(파싱만) | 상대적으로 느림(파싱+변환) |
| 조회/연산 속도 | 매번 재파싱 필요 | 빠름 |
| 키 순서/중복 키 | 원본 그대로 보존 | 정규화됨(중복 키 제거, 순서 변경) |
| 인덱싱 | 문서 전체 GIN은 지원하지 않지만 추출한 스칼라의 표현식 인덱스는 가능 | GIN 및 표현식 인덱스 지원 |

본문의 `events.payload`처럼 필드 포함 여부를 반복 검색하고 GIN 인덱스를 만들 때는 `jsonb`가 맞는다. 반대로 입력의 공백·객체 키 순서·중복 키까지 보존해야 하면 PostgreSQL의 `json`을 선택할 이유가 있다. `jsonb`에 저장한 뒤 문자열로 다시 직렬화해도 원래 표현은 복원되지 않는다.

```sql
CREATE TEMP TABLE events (
  id BIGSERIAL PRIMARY KEY,
  payload JSONB
);

INSERT INTO events (payload) VALUES
  ('{"type":"click","qty":2,"items":[
    {"sku":"B","qty":1},{"sku":"A","qty":2}
  ]}'),
  ('{"type":"view","qty":1,"items":[]}');

-- 포함 관계(containment) 검색
SELECT id FROM events WHERE payload @> '{"type": "click"}';

-- GIN 인덱스: 기본(jsonb_ops) - 키 존재(?)/포함(@>)/jsonpath(@?, @@) 모두 지원, 인덱스 크기 큼
CREATE INDEX idx_payload_gin ON events USING GIN (payload);

-- jsonb_path_ops - @>, @?, @@ 지원. 일반적으로 인덱스가 더 작음
CREATE INDEX idx_payload_gin_pathops ON events USING GIN (payload jsonb_path_ops);

-- 특정 키만 자주 조회한다면 표현식 B-tree 인덱스가 더 효율적
CREATE INDEX idx_payload_type ON events ((payload->>'type'));
```

PostgreSQL 19에서 `payload ? 'tags'`는 전체 문서의 기본 GIN 인덱스를 사용할 수 있다. `payload -> 'tags' ? 'rare'`의 `?`는 추출한 값에 적용되므로, `tags` 하위에서 값을 자주 찾으면 그 경로에 표현식 GIN 인덱스를 만든다.

PostgreSQL 17부터는 SQL 표준 SQL/JSON 함수(`JSON_TABLE`, `JSON_VALUE`, `JSON_QUERY`, `JSON_EXISTS`)가 추가돼, JSON 배열을 관계형 행 집합으로 펼치는 작업(`JSON_TABLE`)을 표준 문법으로 처리할 수 있다.

위 포함 검색은 ID 1을 반환한다. 같은 연결에서 그 이벤트의 품목 배열을 펼치면 아래처럼 순서를 보존할 수 있다.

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

두 번째 이벤트의 배열은 비어 있어 `CROSS JOIN` 결과에 행이 없다. `FOR ORDINALITY`는 각 이벤트에서 1부터 시작하는 위치를 열로 만들고, 바깥의 `ORDER BY`가 결과의 출력 순서를 정한다.

### 필드 누락·JSON null·SQL NULL과 CHECK

PostgreSQL에서 `qty`에 대해 키 존재 여부(`?`), `jsonb_typeof`로 읽은 타입, `->>`로 꺼낸 텍스트를 비교한다. 표에서 NULL은 SQL NULL이고 작은따옴표 안은 문자열이다.

| 입력 | 키 존재 | 타입 | 텍스트 |
|---|---|---|---|
| SQL NULL | NULL | NULL | NULL |
| 빈 객체 | false | NULL | NULL |
| JSON null | true | 'null' | NULL |
| 숫자 2 | true | 'number' | '2' |

`->>`로는 키 누락과 JSON null이 똑같이 보인다. `payload ? 'qty'`로 키가 있는지 먼저 확인하거나 `jsonb_typeof(payload->'qty')`로 둘을 구별한다.

이 차이는 제약에도 남는다. PostgreSQL 19에서 `payload ->> 'email'`에 기본 UNIQUE 인덱스를 만들고 `{}`와 `{"email":null}`을 넣으면 SQL NULL 두 개로 취급해 둘 다 들어갔다. 같은 인덱스에 `NULLS NOT DISTINCT`를 지정하자 두 번째 입력이 거절됐다. [[MongoDB 기본 구조#선택 필드의 unique 인덱스: 누락과 null|MongoDB의 일반 단일 필드 unique 인덱스]]는 같은 입력에서 기본 동작이 후자와 같다.

CHECK 제약은 결과가 TRUE뿐 아니라 SQL NULL이어도 통과한다. 따라서 `CHECK (jsonb_typeof(payload->'qty') = 'number')`만으로 필수 숫자 필드를 강제하면 키가 없는 문서가 통과한다. 객체 안에 숫자 필드가 반드시 있어야 한다면 전체 판정을 `IS TRUE`로 감싼다.

```sql
-- PostgreSQL 18: SQL NULL, 비객체, 누락, JSON null, 문자열 숫자를 거부
ALTER TABLE events ADD CONSTRAINT events_numeric_qty
CHECK ((jsonb_typeof(payload) = 'object'
        AND jsonb_typeof(payload -> 'qty') = 'number') IS TRUE);
```

위 제약은 숫자 존재·타입만 검사하므로 음수·소수의 업무 허용 여부는 별도 조건이다. JSON 컬럼 자체의 NOT NULL은 필드 존재를 보장하지 않는다. 기존 행이 제약을 위반하면 추가 DDL이 실패하므로 배포 전 누락·JSON null·문자열 값을 각각 집계하고 정리한다.

### jsonb_set의 중간 경로와 SQL NULL 인자

PostgreSQL 18의 `jsonb_set(..., create_if_missing=true)`는 마지막 경로 항목을 만들 수 있지만 빠진 중간 객체까지 만들지는 않는다. 예를 들어 `{}`에 경로 `{settings,theme}`로 `"dark"`를 넣으면 원문 `{}`가 그대로 반환된다. 이 식을 UPDATE에 사용하면 영향 행 수가 1이어도 기대한 필드가 생성되지 않을 수 있다. 중간 경로 존재·타입을 검증하고 필요한 부모 객체를 명시적으로 구성한다.

또한 `jsonb_set`에 SQL NULL을 새 값으로 전달하면 전체 함수 결과가 SQL NULL이다. JSON 필드에 null을 넣으려면 `'null'::jsonb`처럼 JSON null을 전달해야 한다. 바인딩 값이 없을 때의 의미를 오류·필드 삭제·JSON null·원문 유지 중 무엇으로 할지 정하고, 필요하면 `jsonb_set_lax`의 `null_value_treatment`를 명시한다. lax의 기본값은 `use_json_null`이므로 이름만 보고 요청 필드 누락을 자동으로 무시한다고 생각하면 안 된다.

PostgreSQL 19에서 `SET payload['settings']['theme'] = '"dark"'::jsonb`처럼 첨자(subscript)로 대입하면 빠진 중간 객체를 만들 수 있다. 컬럼이 SQL NULL인 경우에도 첫 첨자에 맞춰 빈 객체 또는 배열에서 시작한다. 이미 존재하는 중간 값이 JSON null이나 문자열처럼 탐색할 수 없는 타입이면 오류가 발생한다. 누락 경로를 자동으로 만들려는 쓰기에만 이 동작을 적용하고, 잘못된 타입을 고치는 데이터 이관과 구분한다.

첨자 대입에서 우변의 SQL NULL은 대상 위치에 JSON null로 저장된다. 배열 길이 밖에 대입하면 필요한 빈자리를 JSON null로 채운다. 예를 들어 SQL NULL인 컬럼에 `SET payload[2] = '2'::jsonb`를 적용하면 `[null, null, 2]`가 저장된다.

## 실무 관점

- **언제 쓰는가**: 속성이 상품 카테고리마다 달라지는 EAV(Entity-Attribute-Value)성 데이터, 외부 API 응답 원문 보관, 이벤트/로그의 가변 메타데이터, 사용자 커스텀 설정(preference) 저장에 적합하다. 반대로 자주 조인·집계·정합성 제약이 필요한 핵심 비즈니스 데이터는 정규화된 컬럼으로 두는 것이 원칙이다.
- **트레이드오프**: JSON은 스키마 유연성을 얻는 대신 DB 레벨의 타입 검증, 외래키 제약, 컬럼 단위 통계 기반 옵티마이저 추정이 약해진다. "일단 JSON에 다 넣고 나중에 정리하자"는 접근은 시간이 지나며 사실상 스키마가 없는 상태로 변질돼 쿼리 복잡도와 데이터 정합성 문제를 키운다.
- **부분 업데이트**. PostgreSQL의 `jsonb_set()`이나 MySQL의 `JSON_SET()`을 DB의 현재 컬럼 값에 적용하면, 앱이 과거에 읽은 문서로 다른 경로까지 덮어쓰는 문제를 줄일 수 있다. 같은 경로를 두 요청이 바꾸거나 앱에서 미리 계산한 값으로 갱신할 때는 조건부 UPDATE·버전 검사로 충돌을 처리한다.

  MySQL 8.4의 제자리 갱신(in-place update)은 `JSON_SET()`, `JSON_REPLACE()`, `JSON_REMOVE()`로 기존 항목을 교체·삭제할 때 적용될 수 있다. 새 값이 기존 공간이나 이전 부분 갱신으로 확보한 여유 공간에 들어가는 등의 조건도 맞아야 한다. 여유 공간은 `JSON_STORAGE_FREE()`로 확인한다.
- **비대화 주의**: 큰 배열이나 중첩 구조를 계속 append하는 패턴(예: 하나의 주문 문서에 이벤트 이력을 무한정 추가)은 문서가 비대해지고, 매번 갱신 시 재작성 비용이 커진다. 이력성 데이터는 별도 테이블로 분리하는 편이 낫다.
- **인덱스 전략 선택**: 특정 키를 자주 등호(`=`) 조건으로 조회한다면 표현식 B-tree 인덱스를, 포함 관계(`@>`) 중심이면 GIN(`jsonb_path_ops`)을 검토한다. 키 존재 연산자까지 GIN으로 검색하려면 기본 `jsonb_ops`를 고른다. 연산자와 인덱스 식이 맞아도 작은 테이블이나 많은 행을 읽는 조회에서는 순차 스캔이 더 저렴할 수 있다. `EXPLAIN`으로 어떤 경로를 택했는지 확인한다.
- **흔한 실수**: MySQL에서 `JSON_UNQUOTE()`/`->>`로 문자열을 추출한 결과의 콜레이션(`utf8mb4_bin`)이 테이블 기본 콜레이션과 달라 함수형 인덱스가 조용히 사용되지 않는 경우가 있다. `CAST(... AS CHAR) COLLATE ...`로 콜레이션을 명시적으로 맞춰야 한다.

## 심화 Q&A

### Q. JSON 컬럼을 쓸지, 완전히 정규화된 테이블로 쪼갤지 판단하는 기준은?
위 노트북에서 `cpu`는 상세 화면에 표시하고, `ram_gb`는 검색 필터로 매번 쓴다고 하자. `cpu`는 다른 종류 상품의 속성과 함께 JSON에 둘 수 있다. `ram_gb`는 식 인덱스로 필요한 성능이 나는지 본 뒤, 범위·단위·타입도 쓰는 시점에 강제해야 한다면 타입 있는 컬럼으로 분리한다. 다른 테이블의 행을 참조해야 하는 상품 ID에는 FK를 걸 수 있는 관계형 컬럼이 맞는다.

### Q. PostgreSQL에서 `jsonb_ops`와 `jsonb_path_ops` GIN 인덱스 중 무엇을 선택해야 하는가?
쿼리 패턴에 달렸다. 키 존재 여부(`?`, `?|`, `?&`)를 GIN 인덱스로 검색하려면 기본 `jsonb_ops`를 사용한다. 포함 관계(`@>`)나 jsonpath 매치(`@?`, `@@`) 위주라면 `jsonb_path_ops`를 검토한다. 값과 그 경로의 키를 함께 해시하므로 인덱스가 대체로 작고, 일치하는 후보를 더 좁힐 수 있다. 값이 없는 빈 객체나 배열만 찾는 검색에서는 전체 인덱스 스캔이 필요할 수 있다. 두 인덱스를 함께 유지하면 쓰기·저장 비용이 늘어난다.

### Q. JSON 컬럼에 외래키(foreign key) 제약을 걸 수 있는가?
표준적으로는 불가능하다. JSON 내부의 필드는 DB 카탈로그가 별도 컬럼으로 인식하지 않으므로 참조 무결성을 DB가 보장해주지 않는다. JSON 안에 다른 테이블의 ID를 저장하는 패턴을 쓴다면, JSON에서 추출한 값을 별도 저장 컬럼으로 만들고 DB가 지원하는 조건에서 FK를 적용하거나, 애플리케이션·트리거로 검증해야 한다. 트리거가 곧 약한 보장이라는 뜻은 아니지만 동시 삭제·갱신까지 올바르게 잠그는 구현 책임이 생긴다. 참조 무결성이 중요한 관계라면 애초에 JSON이 아니라 정규화된 컬럼/조인 테이블로 모델링하는 것이 맞다.

### Q. 같은 JSON 문서 안의 한 필드만 자주 갱신하는데 전체 문서를 매번 다시 쓰면 어떤 문제가 생기는가?
큰 문서를 자주 갱신하면 I/O와 CPU 비용이 커진다. PostgreSQL의 UPDATE는 새 행 버전을 만들므로 테이블과 인덱스가 커질 수 있다. 자주 바뀌는 속성을 별도 컬럼이나 테이블로 분리하면 갱신 범위를 줄일 수 있다.

현재 컬럼을 기준으로 특정 경로만 바꾸는 방식과 같은 경로를 경쟁 갱신할 때 남는 문제는 [[#실무 관점]]의 부분 업데이트를 참고한다.

### Q. MySQL의 다중값 인덱스(Multi-Valued Index)는 일반 보조 인덱스와 무엇이 다른가?
일반 보조 인덱스는 한 행에 대해 하나의 인덱스 엔트리를 갖지만, MVI는 JSON 배열의 원소마다 별도 인덱스 엔트리를 만들어 한 행이 여러 엔트리에 대응한다. 그 결과 `MEMBER OF()`, `JSON_CONTAINS()`, `JSON_OVERLAPS()`처럼 "배열에 이 값이 포함되는가"를 빠르게 찾을 수 있지만, 엔트리가 흩어져 있어 범위 스캔(range scan)이나 인덱스 온리 스캔은 지원하지 않고, 온라인 생성(`ALGORITHM=INPLACE`)도 불가능하다는 제약이 있다.

### Q. JSON 컬럼에 대한 통계 정보 부족이 실행 계획에 어떤 영향을 주는가?
옵티마이저는 일반 컬럼의 고유 값 수와 값의 빈도 같은 통계를 이용해 조건을 통과할 행 수를 추정한다. JSON 내부 필드의 값 분포를 수집하지 않았다면 해당 조건을 통과할 행의 비율을 부정확하게 추정할 수 있다. PostgreSQL 18은 `CREATE STATISTICS`로 표현식 통계도 수집할 수 있어 인덱스 생성만이 유일한 방법은 아니다. 조건 통과 비율을 잘못 추정하면 조인 순서나 스캔 방식도 달라질 수 있다. 자주 조회되는 JSON 필드는 생성 컬럼으로 승격시켜 통계 수집 대상에 포함시키는 것이 실행 계획 안정성 측면에서도 유리하다.

## 관련 개념
- [NoSQL 데이터 모델 비교](../NoSQL/NoSQL%20데이터%20모델%20비교.md)
- [정규화와 반정규화](../관계형%20DB%20기초/정규화와%20반정규화.md)
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md)
- [MVCC](../트랜잭션과%20동시성%20제어/MVCC.md)

## 참고 자료

- [MySQL 8.4 JSON Modification Functions](https://dev.mysql.com/doc/refman/8.4/en/json-modification-functions.html) — 현재 JSON 값의 경로 갱신과 반환값.
- [MySQL 8.4 JSON Search Functions](https://dev.mysql.com/doc/refman/8.4/en/json-search-functions.html#function_json-value) — `JSON_VALUE()` 변환·NULL 처리·식 인덱스 예제.
- [PostgreSQL 18 JSON Functions](https://www.postgresql.org/docs/18/functions-json.html) — jsonb_set의 경로·중간 경로 요구, 누락 경로의 SQL NULL·jsonb_typeof, jsonb_set_lax의 NULL 처리.
- [PostgreSQL 19 JSON_TABLE](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-TABLE) — JSON 배열의 행 변환과 `FOR ORDINALITY`.
- [PostgreSQL 18 Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html) — 동시 UPDATE의 대기·재평가·격리 수준별 재시도.
- [MySQL 8.4 JSON Data Type](https://dev.mysql.com/doc/refman/8.4/en/json.html) — JSON 바이너리 저장·부분 갱신 조건.
- [MySQL 8.4 CREATE INDEX](https://dev.mysql.com/doc/refman/8.4/en/create-index.html) — 생성/함수형/MVI 인덱스와 제약.
- [PostgreSQL 19 JSON Types](https://www.postgresql.org/docs/19/datatype-json.html#JSON-INDEXING) — json/jsonb, 8.14.4절의 GIN 연산자 클래스·표현식 인덱스·빈 구조 검색, 8.14.5절의 첨자 대입과 중간 경로·탐색 불가 타입·배열 패딩.
- [PostgreSQL 19.0 jsonbsubs.c](https://github.com/postgres/postgres/blob/REL_19_0/src/backend/utils/adt/jsonbsubs.c#L262-L312) — 첨자 대입에서 SQL NULL인 원본과 우변의 처리.
- [PostgreSQL 17 Release Notes](https://www.postgresql.org/docs/17/release-17.html) — SQL/JSON 기능 도입.
- [PostgreSQL 18 CREATE STATISTICS](https://www.postgresql.org/docs/18/sql-createstatistics.html) — 표현식 통계.
- [PostgreSQL 18 Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) — CHECK의 NULL 통과, UNIQUE의 NULL 처리와 NOT NULL의 역할.
- [PostgreSQL 18 jsonfuncs.c](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/utils/adt/jsonfuncs.c) — jsonb_object_field_text의 JSON null → SQL NULL 반환.
- [PostgreSQL 18.6 pg_proc.dat](https://github.com/postgres/postgres/blob/REL_18_6/src/include/catalog/pg_proc.dat) — jsonb_set과 비엄격 함수 jsonb_set_lax 정의.
