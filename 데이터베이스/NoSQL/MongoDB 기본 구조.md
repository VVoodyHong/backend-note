---
category: "데이터베이스/NoSQL"
tags: ["database", "mongodb", "document-db", "wiredtiger", "복제셋"]
aliases: ["BSON"]
updated: 2026-12-20
---

# MongoDB 기본 구조

## 핵심 정의

MongoDB의 저장 단위는 BSON(Binary JSON) 문서다. 상품 카탈로그라면 노트북 문서에는 메모리 용량을, 셔츠 문서에는 사이즈를 넣을 수 있다. 두 상품은 같은 컬렉션(collection)에 있으면서 서로 다른 필드(field)를 갖는다.

기본 저장 엔진은 [[#WiredTiger의 저장과 동시성|문서 단위로 동시성을 제어하는 WiredTiger]]다. Enterprise에는 특수 목적의 인메모리 엔진도 있다.

고가용성은 레플리카 셋(replica set), 수평 확장은 샤딩(sharding)으로 처리하며, 검색·벡터 검색(Vector Search)은 별도 `mongot` 프로세스가 담당한다. Atlas와 self-managed 배포는 설치·운영 조건이 다르므로 DB 버전만으로 검색 기능 지원을 판단하지 않는다.

## 동작 원리 / 구조

### 문서 구조와 배열 조회

연습용 DB에서 [[#Q. 회원 문서에 주문 이력도 담을까?|회원 문서에 두 주문을 함께 저장]]한다. 주문마다 상품 번호와 수량이 있다. **상품 205를 2개 주문한 건이 있을까?**

```text
연습용 데이터베이스
└─ members 컬렉션
   └─ 회원 문서 한 건
      ├─ name       이름
      ├─ orders     주문 배열
      └─ address    주소 객체
```

관계형 DB의 테이블·행·컬럼은 각각 컬렉션·문서·필드에 대응한다. 여기서는 한 필드에 배열이나 중첩 객체도 넣는다. `mongosh`에서 먼저 회원 문서를 변수에 담는다.

```javascript
const member = {
  "_id": ObjectId("64f1a2b3c4d5e6f7a8b9c0d1"),
  "name": "홍길동",
  "orders": [
    { "productId": 101, "qty": 2 },
    { "productId": 205, "qty": 1 }
  ],
  "address": { "city": "서울", "zip": "04524" }
};
member.orders[0].qty; // 첫 주문의 수량 2
```

상품 205의 수량은 1이고 수량 2는 상품 101에 속한다. MongoDB 8.0.38의 빈 `members`에 회원을 한 번만 넣는다. `mongosh` 2.14.4에서 한 블록 안의 두 결과가 모두 보이도록 작은 조회 결과를 `toArray()`로 모아 `printjson()`으로 각각 출력한다.

```javascript
db.members.insertOne(member);
const nameOnly = { _id: 0, name: 1 };
printjson(db.members.find(
  { "orders.productId": 205, "orders.qty": 2 }, nameOnly
).toArray());
printjson(db.members.find(
  { orders: { $elemMatch: { productId: 205, qty: 2 } } }, nameOnly
).toArray());
```

첫 결과는 `[{ name: "홍길동" }]`, 둘째는 `[]`다. 첫 조회의 두 조건은 서로 다른 주문이 만족한다. `$elemMatch`는 **같은 주문 하나**에 두 값이 모두 있어야 한다. 둘째 조회에서 상품 번호를 101로만 바꾸면 첫 주문이 일치한다.

#### 회원을 고르는 조건과 반환할 주문을 고르는 조건

[[#문서 구조와 배열 조회|주문 두 건을 넣은 회원 문서]]에서 **상품 101을 2개 주문한 회원**을 찾는다. `find`의 첫 인자 `filter`로 회원을 고른다. 반환할 필드를 정하는 두 번째 인자(projection)만 바꿔 주문 전체와 조건에 맞는 첫 주문을 비교한다.

```javascript
const item = { productId: 101, qty: 2 };
const filter = { orders: { $elemMatch: item } };

printjson(db.members.find(filter, { _id: 0, orders: 1 }).toArray());
printjson(db.members.find(filter, {
  _id: 0, orders: { $elemMatch: item }
}).toArray());
```

두 조회 모두 회원 한 명을 반환했다. `orders: 1`은 상품 101·205가 든 배열 전체를, 두 번째 인자의 `$elemMatch`는 첫 일치 항목인 상품 101만 담은 배열을 돌려줬다.

회원은 나왔는데 `orders`가 없다면? 첫 예처럼 점 표기로 상품 205와 수량 2를 따로 검사하면 회원을 찾는다. 이때 `_id`를 빼고 `name`과 두 조건에 함께 맞는 첫 주문을 요청하면 `{ name: "홍길동" }`만 남는다. 상품 205를 2개 주문한 건이 없어 `orders` 필드가 빠진다.

그렇다면 같은 회원에서 **수량이 1 이상인 주문을 전부** 받으려면 어떻게 해야 할까? 같은 세션에서 첫 인자 `filter`는 유지하고 반환할 배열만 바꾼다.

```javascript
printjson(db.members.find(filter, {
  _id: 0, orders: { $elemMatch: { qty: { $gte: 1 } } }
}).toArray());
printjson(db.members.find(filter, {
  _id: 0,
  orders: { $filter: {
    input: "$orders",
    as: "o",
    cond: { $gte: ["$$o.qty", 1] }
  } }
}).toArray());
```

MongoDB 8.0.38에서 첫 조회는 상품 101만, 둘째는 101과 205를 원래 순서대로 돌려줬다. `$filter`에서 `$orders`는 이 회원의 배열 전체이고 `$$o.qty`는 검사 중인 주문 한 건의 수량이다.

#### 같은 배열에서 인덱스 범위를 좁히는 조건

MongoDB 8.0.38에서 앞의 회원(주문 수량 2·1)에 수량 4인 주문만 가진 회원 한 명을 더 넣었다. `{ "orders.qty": 1 }`로 배열의 여러 수량을 키에 담는 멀티키(multikey) 인덱스를 만들었다. 수량 조건 `{ $gte: 2, $lte: 3 }`의 위치만 바꾸고, `hint`로 같은 인덱스를 지정한 두 조회의 `explain("executionStats")`를 비교했다.

| 수량 조건을 둔 곳 | `IXSCAN`의 `indexBounds` | 검사한 키 |
|---|---|---:|
| `orders.qty` 필드 | `[-inf.0, 3]` | 2 |
| `orders`의 `$elemMatch` 안에서 `qty` | `[2, 3]` | 1 |

두 조회 모두 앞의 회원 한 명을 반환했다. `$elemMatch`는 같은 주문의 수량이 2 이상이면서 3 이하여야 하므로 교집합 `[2, 3]`을 탐색할 수 있었다.

둘째 회원에게 **수량 1인 주문을 하나 더** 넣어 배열을 `[4, 1]`로 바꿨다. 점 표기는 4가 하한을, 1이 상한을 만족해 두 회원을 모두 반환했다. 이 실행에서 탐색 범위는 `[2, inf.0]`이었다. 어느 한쪽 경계를 쓰는지는 계획마다 달라질 수 있다. `$elemMatch`는 여전히 첫 회원만 반환했다. 두 쿼리는 선택하는 문서부터 다를 수 있다.

### WiredTiger의 저장과 동시성
- 문서 단위 낙관적 동시성 제어(optimistic concurrency)를 사용해 같은 컬렉션의 서로 다른 문서를 동시에 쓸 수 있다.
- 60초 주기로 체크포인트(checkpoint)를 생성해 디스크에 스냅샷을 기록하며, 새 체크포인트 작성 중에도 이전 체크포인트가 유효하게 유지되어 중단 시에도 복구가 가능하다.
- 7.0 이상부터는 읽기/쓰기 티켓(ticket) 수를 부하 상황에 맞춰 동적으로 조정하는 알고리즘이 기본 적용되어, 과부하 시 처리량을 자동으로 조절한다.

### 레플리카 셋의 복제와 선거

A·B·C가 각각 투표권 1표를 가진 레플리카 셋이다. 프라이머리 A가 중단되면 후보가 될 수 있는 B가 선거를 시작한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 14
---
flowchart TB
    accTitle: 프라이머리 A 장애 뒤 B가 쓰기를 이어받는 조건
    accDescr: A는 oplog를 세컨더리 B와 C에 복제한다. A가 멈춰 B가 출마하면 투표권 3표 중 2표가 필요하다. 두 표를 얻으면 B가 프라이머리가 되고, 과반을 못 얻으면 재선거를 기다린다.
    A["프라이머리 A"] -->|oplog 복제| S["세컨더리 B · C"]
    S -->|A 장애 뒤 B가 출마| E{"B가 3표 중 2표 확보?"}
    E -->|예| N["B가 쓰기 재개"]
    E -->|아니요| W["재선거 대기"]
```

- 쓰기는 Primary 노드 하나만 받아들이고, oplog(operation log)를 통해 Secondary로 비동기 복제된다.
- 위 예에서 B가 자기 표와 C의 표를 얻으면 과반이다. 새 프라이머리가 선출된 뒤 쓰기를 재개한다.
- 읽기 선호도(read preference)로 `primary`나 `secondary` 등 읽을 노드를 선택한다. 읽기를 분산할 때는 [[#Q. 다수 쓰기 승인 직후 세컨더리에서 새 주문이 보일까?|방금 쓴 주문이 보이는 조건]]을 확인한다.

### 샤드 키와 요청 라우팅
- 샤드 키(shard key) 기준으로 데이터를 청크(chunk) 단위로 나누어 여러 샤드에 분산한다.
- mongos 라우터가 클라이언트 요청을 받아 적절한 샤드로 라우팅하고, config server가 청크 분포 메타데이터를 관리한다.
- 샤드 키의 카디널리티(cardinality)는 서로 다른 샤드 키 값의 수다. 복합 키에서는 필드 값의 조합을 하나의 키로 센다. 고유 키 값이 적으면 나눌 수 있는 범위 수가 제한되고, 한 값에 쓰기가 집중되면 그 값이 있는 샤드가 핫스팟(hot shard)이 될 수 있다.

### 선택 필드의 unique 인덱스: 누락과 null

이메일이 선택 입력일 때, ‘이메일이 없는 회원은 여러 명이어도 되고 같은 이메일은 한 명만 쓴다’는 요구를 생각해 보자. MongoDB 8.0.38에서 표의 셀마다 빈 컬렉션에 해당 인덱스를 하나 만들고, 서로 다른 회원 두 명을 한 명씩 넣었다. 셀의 숫자는 두 입력 중 저장된 회원 수다.

| `email`에 넣은 두 값 | 일반 unique | sparse unique | 문자열만 partial unique |
|---|---:|---:|---:|
| 필드를 두 번 생략 | 1 | 2 | 2 |
| 명시적 `null` 두 번 | 1 | 1 | 2 |
| 같은 이메일 문자열 두 번 | 1 | 1 | 1 |

일반 단일 필드 unique 인덱스에서는 누락과 명시적 `null`이 같은 인덱스 키를 쓴다. 필드를 생략한 회원이 이미 있으면 이어서 넣는 명시적 `null`도 중복으로 거부된다. `sparse: true`는 필드가 없는 문서를 제외하지만, 명시적 `null`은 인덱싱한다. [[JSON 컬럼 활용#필드 누락·JSON null·SQL NULL과 CHECK|PostgreSQL의 JSON 표현식 인덱스]]로 옮길 때는 SQL NULL끼리 충돌할지도 정한다.

다음은 샤딩하지 않은 컬렉션에서 이메일이 입력된 문자열일 때만 중복을 막는 예다. 스키마 검증으로 `email`을 단일 문자열·`null`·누락 중 하나로 제한한 것을 전제로 한다.

```javascript
db.users.createIndex(
  { email: 1 },
  {
    name: "uq_email_string",
    unique: true,
    partialFilterExpression: { email: { $type: "string" } }
  }
);
```

부분 인덱스(partial index)의 `unique` 제약은 필터에 맞는 문서에만 적용된다. 빈 문자열도 필터에 들어가므로 두 번 넣을 수 없다. 반면 숫자 입력은 별도의 스키마 검증에서 거부한다.

기존 문서에 중복된 문자열이 있으면 인덱스 생성부터 실패한다. 샤딩한 컬렉션에서는 샤드 키와 `unique` 인덱스의 제약을 따로 확인해야 한다. 이 예만으로는 모든 샤드에 걸쳐 유일성을 보장할 수 없다.

같은 인덱스를 스키마 검증이 없는 MongoDB 8.0.38 컬렉션에 만들고 `email: ["lee@example.com"]`, `email: "lee@example.com"` 순서로 입력했다.

- **인덱스만 적용** — 배열 안에 문자열이 있어 `$type: "string"`에 일치한다. 뒤의 단일 문자열은 같은 인덱스 키에서 중복 오류 `11000`이 났다.
- **스키마 검증 추가** — 새 컬렉션에서 `$jsonSchema`의 `email` 속성을 `bsonType: ["string", "null"]`로 제한했다. 배열이 오류 `121`로 먼저 거절되고 단일 문자열은 저장됐다.

#### 한 문서의 배열에서 같은 키가 반복될 때

MongoDB 8.0.38의 빈 비샤딩 컬렉션에 `orders.orderId`의 unique 인덱스를 만들었다. 배열 안의 필드에 인덱스를 걸면 여러 배열 원소에서 키를 만드는 멀티키 인덱스(multikey index)가 된다.

| 쓰기 | 결과 |
|---|---|
| 회원 A의 주문 ID `[42, 42]` | 저장 성공. 배열에 두 원소가 그대로 남음 |
| 그 뒤 회원 B의 주문 ID `[42]` | 같은 인덱스 키와 충돌해 `E11000` |

유일성은 서로 다른 문서 사이에서 적용된다. A가 가진 42는 인덱스에 한 번 들어가지만 배열에서는 두 번 읽힌다. 주문 자체의 ID를 유일하게 하려면 주문을 문서로 분리하고 스칼라 `orderId`에 unique 인덱스를 둘 수 있다. 이 구조에서는 같은 회원 A의 두 번째 주문 42도 거절됐다.

### 단일 문서 원자성과 읽기 후 덮어쓰기는 다르다

두 요청이 모두 재고 1을 읽고 계산한 값 0을 각각 `$set`하면 두 쓰기 모두 상품을 찾는다. 각 쓰기가 원자적이어도 어느 요청이 마지막 재고를 가져갔는지 `matchedCount`로 구별할 수 없다.

MongoDB 8.0.38의 새 연습용 컬렉션에서 재고가 남았는지 확인하는 조건을 `updateOne`에 넣어 보자. `stock`은 0 이상의 정수만 허용한다. 첫 줄은 한 번만 실행하고 같은 상품에 갱신을 두 번 요청한다.

```javascript
db.inventory.insertOne({ _id: "sku-1", stock: 1 });

db.inventory.updateOne(
  { _id: "sku-1", stock: { $gte: 1 } },
  { $inc: { stock: -1 } }
);
```

두 요청 모두 재고 1을 읽은 뒤 동시에 갱신을 시작했다. 표는 승인된 각 응답의 `(matchedCount, modifiedCount)`, 즉 **일치 건수와 실제 변경 건수**다. 각 행은 재고 1에서 새로 시작한다.

| 갱신 방식 | 먼저 반영 | 나중에 처리 |
|---|---|---|
| 상품만 찾고 0으로 `$set` | `(1, 1)` | `(1, 0)` |
| 재고 조건과 `$inc` | `(1, 1)` | `(0, 0)` |

최종 재고는 모두 0이다. 첫 행에서 나중 요청은 이미 0인 값을 다시 0으로 썼다. 둘째 행은 갱신 시점에 조건을 다시 검사해 나중 요청을 건너뛰었다. 이때만 `matchedCount === 1`로 재고 차감 성공을 판단한다. 0이라면 상품이 없거나 재고가 부족한 경우다.

위 `updateOne`과 다른 주문 문서의 저장을 함께 확정하려면 다중 문서 트랜잭션이 필요하다. `updateMany()` 한 번도 개별 문서의 원자성만 보장한다.

#### 차감 결과를 받지 못해 다시 요청하면

MongoDB 8.0.38에서 재고 10개와 데이터 보유 멤버 두 대를 사용했다. Secondary를 잠시 멈추고 재고 1개를 차감했다. 두 대의 확인을 180ms 기다리는 조건(`w: 2`)은 시간 초과됐지만, Primary에서 바로 읽은 재고는 9개였다.

Secondary를 재개하고 앱이 새 요청으로 한 번 더 차감하자 재고는 8개가 됐다. 재고 10개에서 다시 시작해 처리 목록에 `e42`가 없을 때만 **재고 차감과 ID 등록을 한 문서 갱신으로** 처리했다. 이번에는 새 요청의 일치 문서가 0개였고 재고는 9개였다. 두 경우 모두 드라이버의 자동 재시도는 껐다.

**ID를 한 번만 기록하면 차감도 한 번만 될까?** 이번에는 새 연습용 문서에 재고 2개를 넣고 차감 요청 `R42`를 두 번 보낸다. 아래에서 `updateOne`만 한 번 더 실행한다.

```javascript
db.inventory.insertOne({ _id: "sku-2", stock: 2, ids: [] });

db.inventory.updateOne(
  { _id: "sku-2", stock: { $gte: 1 }, ids: { $ne: "R42" } },
  { $inc: { stock: -1 }, $addToSet: { ids: "R42" } }
);
```

MongoDB 8.0.38에서 두 요청을 순차로 보내도 동시에 보내도 하나만 일치했다. 재고는 1, `ids`는 `["R42"]`였다. 같은 초기값에서 `ids` 조건을 빼면 목록에는 여전히 ID 하나만 남지만 재고는 0이 된다.

`$addToSet`은 배열의 중복을 막는다. **재고를 두 번 차감하지 않게 하는 조건은 갱신 필터**다. [[분산 락#B가 같은 토큰으로 다시 차감하면|락을 새로 받아도 같은 요청]]이라면 `R42`를 유지한다. 요청이 계속 쌓이는 서비스라면 ID를 보존할 기간과 문서 크기도 고려한다.

## 실무 관점

- 상품 카테고리마다 속성이 다르고 함께 읽고 바꾸는 필드라면 한 문서에 담을 수 있다. 정산 원장처럼 여러 문서를 항상 함께 확정해야 한다면 트랜잭션 범위와 참조 무결성을 먼저 설계한다.
- 게시글 하나에 댓글을 계속 추가하면 배열이 자랄수록 전송·갱신·인덱스 유지 비용이 커진다. BSON 문서 크기 상한은 16 MiB다. WiredTiger가 수정할 때마다 전체 문서를 반드시 다시 쓰는 것은 아니다.
- 범위 샤딩에서 `{createdAt: 1, eventId: 1}`의 뒤에 고유 ID를 붙여도 앞의 시각이 단조 증가하면 최신 청크에 쓰기가 몰린다. 분산할 값을 해시할 때는 범위 조회가 방문할 샤드 수도 확인한다.
- **WiredTiger 내부 캐시**. MongoDB 8.0.38은 인식한 메모리에서 1 GiB를 빼고 남은 양의 절반을 기본 크기로 잡는다. 하한은 256 MiB다. 예를 들어 4 GiB라면 `(4,096 − 1,024) ÷ 2 = 1,536 MiB`다. 실제 설정은 `db.serverStatus().wiredTiger.cache["maximum bytes configured"]`에서 바이트로 확인한다.
- **새 주문이 보이지 않는다면** 쓰기 응답부터 확인한다. 응답이 늦다면 쓰기 승인 조건(write concern)이 요구하는 복제본 수를 본다. 승인 뒤라면 읽기 선호도가 고른 노드의 적용 상태와 읽기 조건(read concern)을 확인한다.

### 같은 20건을 반환한 세 가지 실행 계획

MongoDB 8.0.38에서 고객 50명에게 주문 1,000건을 20건씩 배분하고 `customerId: 7`인 주문을 조회했다. `hint`로 컬렉션 스캔과 `{ customerId: 1 }` 인덱스를 각각 고정했다. `explain("executionStats")`의 세 카운터를 비교하면 결과 건수에 숨은 작업을 볼 수 있다.

| 사용한 경로와 반환 필드 | 반환 문서 | 검사 문서 | 검사 키 |
|---|---:|---:|---:|
| 컬렉션 전체, 고객·가격 | 20 | 1,000 | 0 |
| 고객 인덱스, 고객·가격 | 20 | 20 | 20 |
| 고객 인덱스, 고객만 | 20 | 0 | 20 |

세 조회 모두 반환 필드에서 `_id`를 제외했다. 마지막 조회의 projection을 `{ customerId: 1, _id: 0 }`에서 `{ customerId: 1 }`로 바꾸면 기본값으로 `_id`도 반환한다. 같은 인덱스에 `_id`가 없어 실행 계획에 `FETCH`가 생겼고, `totalDocsExamined`는 0에서 20으로 늘었다. 반환 문서와 검사 키는 둘 다 20으로 같았다.

Spring Data MongoDB에서도 Repository·`MongoTemplate`가 만든 필터, 정렬, 반환 필드를 그대로 넣어 확인한다.

## 심화 Q&A

### Q. 같은 문서의 쓰기 충돌은 누가 처리할까?
일반 쓰기에서 충돌하면 MongoDB가 그 연산을 내부적으로 재시도할 수 있다. WiredTiger는 대부분의 읽기·쓰기에 낙관적 동시성 제어를 쓴다. 앱이 [[#단일 문서 원자성과 읽기 후 덮어쓰기는 다르다|읽은 재고로 미리 계산해 둔 0]]을 보내면 그 값을 다시 계산하는 일은 앱의 몫이다.

다중 문서 트랜잭션은 오류 레이블에 따라 전체를 다시 실행할지, 커밋만 재시도할지 판단한다. 관계형 DB에서의 충돌 처리는 [[락의 종류|행 잠금 대기]]와 [[MVCC|이전 버전 읽기]]를 함께 본다.

### Q. Primary 선출(election) 도중 애플리케이션은 어떤 영향을 받는가?
드라이버가 새 Primary를 찾을 때까지 쓰기가 대기하거나 실패할 수 있다. 선출에 걸리는 시간과 클라이언트의 제한 시간을 함께 본다.

MongoDB 8.3에서 호환 드라이버의 **재시도 가능한 쓰기**(retryable writes)는 승인 응답을 요청한 `updateOne` 같은 연산에 적용된다. `updateMany`나 이를 포함한 일괄 쓰기, 다중 문서 트랜잭션 안의 개별 쓰기는 제외된다. 다중 문서 쓰기나 트랜잭션 전체를 다시 실행할 조건은 따로 정한다.

### Q. 회원 문서에 주문 이력도 담을까?
최근 주문 몇 건을 회원 정보와 함께 보여 준다면 문서 안에 포함하는 방식(embedding)으로 한 번에 읽을 수 있다. 전체 주문 이력을 계속 추가하면 문서가 커지고 같은 회원의 주문 갱신이 한 문서에 모인다. 주문마다 독립적으로 처리하거나 개별 주문 번호의 유일성을 보장해야 한다면 별도 문서에 회원 ID를 두고 참조하는 방법을 검토한다.

다른 컬렉션의 주문을 조회 시점에 결합하는 집계 연산이 `$lookup`이다. 결합 조건에 쓸 인덱스와 한 회원에 연결되는 주문 수를 보고 실행 계획을 비교한다.

### Q. 국가 코드만으로 세 국가의 주문을 고르게 나눌 수 있을까?
특정 국가에 주문이 몰리면 국가 코드만으로는 고르게 나눌 수 없다. 국가가 3개면 **서로 다른 키 값도 세 개**뿐이라 같은 국가의 문서를 더 잘게 나눌 수 없다. 이런 분포 불균형과 큰 범위를 이동하기 어려운 문제는 구분한다.

시각처럼 증가하는 값을 덧붙일 때는 최신 범위에 쓰기가 쏠릴 수 있다. MongoDB 4.4의 `refineCollectionShardKey`는 기존 키에 접미 필드를 추가하고, 5.0부터 `reshardCollection`은 새 샤드 키로 데이터를 재분배한다.

### Q. 다수 쓰기 승인 직후 세컨더리에서 새 주문이 보일까?
세컨더리가 복제 로그를 기록했어도 주문 문서에 반영하기 전일 수 있다. 쓰기 승인 조건(write concern)은 서버가 성공 응답을 보낼 시점을, 읽기 조건(read concern)은 조회 가능한 데이터의 상태를 정한다.

MongoDB 8.3에서 A·B·C가 모두 데이터를 저장하고 투표권도 있다. 프라이머리 A에 기본 저널 설정과 `{w: "majority"}`로 주문을 쓴다.

| 시점 | 기록 또는 조회 결과 |
|---|---|
| A와 B가 복제 로그(oplog)에 쓰기를 내구성 있게 기록 | 3개 중 2개가 기록했으므로 쓰기를 승인할 수 있다. |
| 쓰기 응답 직후 B에서 조회 | B가 로그를 실제 데이터에 적용하는 단계가 남아 있을 수 있다. |
| 같은 세션에서 자신의 쓰기를 읽어야 함 | 인과 일관성 세션에서 majority 쓰기·읽기 조건을 함께 사용한다. |

중재자(arbiter)가 있는 구성에서 승인에 필요한 수는 전체 투표 멤버의 과반수와 데이터 보유 투표 멤버 수 중 작은 값이다. 실제 값은 `rs.status().writeMajorityCount`에서 확인한다. 저널에 기록되기를 기다리는 동작에는 `writeConcernMajorityJournalDefault` 설정이 영향을 준다.

`majority` 읽기는 다수 커밋된 상태를 읽으며 최신성은 별도의 조건이다. `w: 1`과 `local` 읽기는 Primary만 확인한 쓰기도 볼 수 있으므로 복제되기 전에 Primary가 바뀌면 그 변경이 롤백될 수 있다.

### Q. 기존 문서를 벡터 검색에 쓰려면 무엇을 준비해야 하는가?
기존 문서에 임베딩 벡터를 넣고 검색 인덱스를 만든다. 정형 쿼리와 의미 검색을 한 DB에서 수행할 수 있다. 자체 운영형 MongoDB Search 1.x는 Community와 Enterprise에서 별도 `mongot` 배포를 지원한다. `$scoreFusion`은 MongoDB 8.3 이상에서 지원한다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)에서는 검색한 문서를 모델의 답변 생성에 활용한다. 배포 전에 `mongod`와 `mongot`의 호환성, 에디션별 지원, 라이선스 조건을 확인한다. 검색 인덱스는 변경 스트림(change stream)으로 비동기 갱신되므로 문서 조회와 검색 결과의 반영 시점이 다를 수 있다.

## 관련 개념

- [JSON 컬럼 활용](../고급%20쿼리와%20모델링/JSON%20컬럼%20활용.md) — 상품 옵션만 가변이고 주문·상품 관계에는 외래키가 필요할 때 관계형 DB에 같은 정보를 담는 방법을 비교한다.
- [NoSQL 데이터 모델 비교](NoSQL%20데이터%20모델%20비교.md)
- [리플리케이션](../복제와%20분산/리플리케이션.md)
- [샤딩 전략](../복제와%20분산/샤딩%20전략.md)
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md)

## 참고 자료

### 주문 배열 조회와 인덱스 범위

- [MongoDB Limits](https://www.mongodb.com/docs/manual/reference/limits/) — BSON 16 MiB 제약.
- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) — embedding·reference 선택과 문서 설계.
- [mongosh 스크립트 출력](https://www.mongodb.com/docs/mongodb-shell/write-scripts/) · [MongoDB 8.0 cursor.toArray](https://www.mongodb.com/docs/v8.0/reference/method/cursor.toarray/) — 조회 결과를 배열로 모아 `printjson()`으로 표시하는 방법.
- [MongoDB 8.0 `$elemMatch`](https://www.mongodb.com/docs/v8.0/reference/operator/query/elemMatch/) — 배열 안에서 여러 조건을 한 원소가 함께 만족하는지 검사.
- [MongoDB 8.0 `$elemMatch` projection](https://www.mongodb.com/docs/v8.0/reference/operator/projection/elemmatch/) — 선택한 문서에서 배열의 첫 일치 원소를 반환하는 조건.
- [MongoDB 8.0 `find()`](https://www.mongodb.com/docs/v8.0/reference/method/db.collection.find/) · [`$filter`](https://www.mongodb.com/docs/v8.0/reference/operator/aggregation/filter/) — 반환 필드에서 집계 표현식을 사용해 원래 순서로 일치 원소 전체를 반환하는 조건.
- [MongoDB 8.0 Multikey Index Bounds](https://www.mongodb.com/docs/v8.0/core/indexes/index-types/index-multikey/multikey-index-bounds/#bounds-intersection-for-a-multikey-index) — `$elemMatch`가 같은 배열 필드의 탐색 범위를 교차시키는 조건.

### 저장 엔진과 복제·샤딩

- [MongoDB WiredTiger Storage Engine](https://www.mongodb.com/docs/manual/core/wiredtiger/) — MongoDB: 동시성, 7.0+ 티켓, 60초 체크포인트·캐시 기본값.
- [MongoDB 8.0.38의 내부 캐시 계산](https://github.com/mongodb/mongo/blob/r8.0.38/src/mongo/db/storage/wiredtiger/wiredtiger_util.cpp#L669-L697) · [serverStatus](https://www.mongodb.com/docs/v8.0/reference/command/serverstatus/) — 캐시 기본값 계산과 실제 한도 확인.
- [MongoDB Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/) — 투표권 있는 멤버의 과반과 새 프라이머리 선출.
- [Write Concern](https://www.mongodb.com/docs/manual/reference/write-concern/) — MongoDB 8.0부터 다수 승인에 필요한 oplog 기록과 이후 비동기 적용, `wtimeout` 뒤의 변경.
- [MongoDB Read Concern majority](https://www.mongodb.com/docs/manual/reference/read-concern-majority/) — 다수 커밋된 데이터의 가시성과 같은 세션에서 자신의 쓰기를 읽는 조건.
- [MongoDB Shard Keys](https://www.mongodb.com/docs/manual/core/sharding-shard-key/) — 샤딩·카디널리티·키 변경.
- [MongoDB 8.0 Choose a Shard Key](https://www.mongodb.com/docs/v8.0/core/sharding-choose-a-shard-key/) — 높은 카디널리티만으로 균등 분산을 보장하지 않으며 단조성을 별도 평가.
- [MongoDB 8.0 Hashed Sharding](https://www.mongodb.com/docs/v8.0/core/hashed-sharding/) — hashed prefix의 단조성 대응, 충분한 키 다양성과 범위 조회 비용.

### 누락 필드와 고유 인덱스

- [Unique Indexes](https://www.mongodb.com/docs/manual/core/index-unique/) — MongoDB 8.3, null·누락 키, 생성 실패, 샤딩 시 제약.
- [Sparse Indexes](https://www.mongodb.com/docs/manual/core/index-sparse/) — MongoDB 8.3, 누락 필드 제외와 명시적 null 포함.
- [Partial Indexes](https://www.mongodb.com/docs/manual/core/index-partial/) — MongoDB 8.3, `$type` 필터 지원과 필터 대상에만 적용되는 unique.
- [MongoDB 8.0 조회의 $type](https://www.mongodb.com/docs/v8.0/reference/operator/query/type/) · [JSON Schema Validation](https://www.mongodb.com/docs/v8.0/core/schema-validation/specify-json-schema/) — 배열 원소의 타입을 조회하는 조건과 필드 자체의 타입을 검증하는 조건.
- [MongoDB 8.0 Unique Multikey Indexes](https://www.mongodb.com/docs/v8.0/core/indexes/index-types/index-multikey/#unique-multikey-indexes) · [문서 간 unique 제약](https://www.mongodb.com/docs/v8.0/core/index-unique/#unique-constraint-across-separate-documents) — 같은 문서에서 반복한 키는 인덱스에 한 번 들어가고, 다른 문서와의 키 중복은 거절.

### 재고 변경과 재시도

- [MongoDB 8.0 Atomicity and Transactions](https://www.mongodb.com/docs/v8.0/core/write-operations-atomicity/) — 갱신 시 필터 재검사, 읽기 후 덮어쓰기 경쟁, 단일 문서와 여러 문서의 원자성 경계.
- [MongoDB 8.0 `$addToSet`](https://www.mongodb.com/docs/v8.0/reference/operator/update/addToSet/) — 배열에 같은 값을 다시 추가하지 않는 범위.
- [MongoDB 8.0 updateOne](https://www.mongodb.com/docs/v8.0/reference/method/db.collection.updateOne/) — 승인 여부, 조건 일치 수와 실제 변경 수.
- [Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — MongoDB 8.3, 단일 문서 쓰기와 분산 트랜잭션의 비용 비교.
- [Retryable Writes](https://www.mongodb.com/docs/v8.3/core/retryable-writes/) — MongoDB 8.3의 지원 연산, 승인 응답, 트랜잭션 안의 쓰기와 재시도 범위.

### 조회 비용과 벡터 검색

- [MongoDB 8.0 Explain Results](https://www.mongodb.com/docs/v8.0/reference/explain-results/) — `executionStats`의 반환 문서 수, 검사한 문서 수와 인덱스 키 수.
- [MongoDB 8.0 Covered Queries](https://www.mongodb.com/docs/v8.0/core/query-optimization/#run-covered-queries) — 인덱스에 없는 기본 `_id`를 projection에서 제외하는 조건.
- [Self-managed MongoDB Search 1.x](https://www.mongodb.com/docs/search/self-managed/current/) — mongot 구조와 Community/Enterprise 배포.
- [MongoDB 8.3 $scoreFusion](https://www.mongodb.com/docs/v8.3/reference/operator/aggregation/scorefusion/) — 여러 검색 점수를 결합할 수 있는 배포 버전.
- [MongoDB Vector Search와 RAG](https://www.mongodb.com/docs/vector-search/tutorials/rag/) — 검색한 문서를 바탕으로 답변을 생성하는 과정.
