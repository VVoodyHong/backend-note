---
category: "데이터베이스/NoSQL"
tags: ["database", "mongodb", "document-db", "wiredtiger", "복제셋"]
updated: 2026-12-01
---

# MongoDB 기본 구조

## 핵심 정의

MongoDB의 저장 단위는 BSON(Binary JSON) 문서다. 상품 카탈로그라면 노트북 문서에는 메모리 용량을, 셔츠 문서에는 사이즈를 넣을 수 있다. 두 상품은 같은 컬렉션(collection)에 있으면서 서로 다른 필드(field)를 갖는다.

기본 저장 엔진 WiredTiger는 문서 단위 동시성 제어를 제공해 서로 다른 문서를 동시에 갱신할 수 있다. Enterprise에는 특수 목적의 인메모리 엔진도 있다.

고가용성은 레플리카 셋(replica set), 수평 확장은 샤딩(sharding)으로 처리하며, 검색·벡터 검색(Vector Search)은 별도 `mongot` 프로세스가 담당한다. Atlas와 self-managed 배포는 설치·운영 조건이 다르므로 DB 버전만으로 검색 기능 지원을 판단하지 않는다.

## 동작 원리 / 구조

### 문서 구조와 배열 조회

```
Database
 └─ Collection (RDB의 테이블에 대응)
     └─ Document (RDB의 행에 대응, BSON 형식)
         └─ Field (RDB의 컬럼에 대응, 중첩 객체/배열 가능)
```

```javascript
// mongosh에서 BSON 값을 포함한 회원 문서를 구성한다.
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

이 회원에게 **상품 205를 2개 주문한 건**이 있는지 찾는다고 하자. `orders` 배열에서 상품 205의 수량은 1이고, 수량 2는 다른 상품 101에 속한다. 이 문서 한 건만 저장한 MongoDB 8.0.38에서 조건을 달리해 조회한 결과다.

| 조회 조건 | 일치하는 회원 문서 |
|---|---|
| `"orders.productId": 205`와 `"orders.qty": 2`를 각각 지정 | 1건. 각 조건을 서로 다른 주문이 만족한다. |
| `orders: { $elemMatch: { productId: 205, qty: 2 } }` | 0건. 같은 주문에 두 값이 함께 있어야 한다. |
| 같은 `$elemMatch`에서 상품을 101로 변경 | 1건. 첫 주문이 두 조건을 함께 만족한다. |

### WiredTiger의 저장과 동시성
- 문서 단위 낙관적 동시성 제어(optimistic concurrency)를 사용해 같은 컬렉션의 서로 다른 문서를 동시에 쓸 수 있다.
- 60초 주기로 체크포인트(checkpoint)를 생성해 디스크에 스냅샷을 기록하며, 새 체크포인트 작성 중에도 이전 체크포인트가 유효하게 유지되어 중단 시에도 복구가 가능하다.
- 7.0 이상부터는 읽기/쓰기 티켓(ticket) 수를 부하 상황에 맞춰 동적으로 조정하는 알고리즘이 기본 적용되어, 과부하 시 처리량을 자동으로 조절한다.

### 레플리카 셋의 복제와 선거

```mermaid
flowchart TB
    accTitle: 프라이머리 A 장애 뒤 B가 쓰기를 이어받는 조건
    accDescr: A는 oplog를 B와 C에 복제한다. A가 멈추면 B가 선거를 시작해 투표권 있는 멤버 과반의 표를 얻을 때만 새 프라이머리가 된다. 표가 모이지 않으면 재선거를 기다린다.
    A["프라이머리 A"] -->|oplog 복제| B["세컨더리 B"]
    A -->|oplog 복제| C["세컨더리 C"]
    B -->|A 장애 후 출마| E{"B가 투표권의<br/>과반 획득?"}
    C -. 투표 .-> E
    E -->|예| N["B가 새<br/>프라이머리"]
    E -->|아니오| W["프라이머리 없이<br/>재선거 대기"]
```

- 쓰기는 Primary 노드 하나만 받아들이고, oplog(operation log)를 통해 Secondary로 비동기 복제된다.
- Primary 장애 시 나머지 노드가 투표(election)로 새 Primary를 선출하며, 이 기간 동안 쓰기 가용성이 일시 중단된다.
- 읽기 선호도(read preference: primary, primaryPreferred, secondary 등) 설정으로 읽기 부하를 분산하거나 최종 일관성을 감수하고 지연을 줄일 수 있다.

### 샤드 키와 요청 라우팅
- 샤드 키(shard key) 기준으로 데이터를 청크(chunk) 단위로 나누어 여러 샤드에 분산한다.
- mongos 라우터가 클라이언트 요청을 받아 적절한 샤드로 라우팅하고, config server가 청크 분포 메타데이터를 관리한다.
- 샤드 키의 카디널리티(cardinality)는 서로 다른 샤드 키 값의 수다. 복합 키에서는 필드 값의 조합을 하나의 키로 센다. 고유 키 값이 적으면 나눌 수 있는 범위 수가 제한되고, 한 값에 쓰기가 집중되면 그 값이 있는 샤드가 핫스팟(hot shard)이 될 수 있다.

### 선택 필드의 unique 인덱스: 누락과 null

이메일이 선택 입력일 때, ‘이메일이 없는 회원은 여러 명이어도 되고 같은 이메일은 한 명만 쓴다’는 요구를 생각해 보자. MongoDB 8.0.38에서 빈 컬렉션에 인덱스를 하나씩 만들고, 아래 쌍을 서로 다른 회원 두 명에게 넣었다. 셀의 숫자는 두 입력 중 저장된 회원 수다.

| `email`에 넣은 두 값 | 일반 unique | sparse unique | 문자열만 partial unique |
|---|---:|---:|---:|
| 필드를 두 번 생략 | 1 | 2 | 2 |
| 명시적 `null` 두 번 | 1 | 1 | 2 |
| 같은 이메일 문자열 두 번 | 1 | 1 | 1 |

일반 단일 필드 unique 인덱스에서는 누락과 명시적 `null`이 같은 인덱스 키를 쓴다. 하나씩 넣어도 두 번째 입력이 중복으로 거부된다. `sparse: true`는 필드가 없는 문서를 제외하지만, 명시적 `null`은 인덱싱한다. [[JSON 컬럼 활용#필드 누락·JSON null·SQL NULL과 CHECK|PostgreSQL의 JSON 표현식 인덱스]]로 옮길 때는 SQL NULL끼리 충돌할지도 정한다.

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

부분 인덱스(partial index)의 unique 제약은 필터에 들어오는 문서에만 적용된다. 빈 문자열도 문자열이므로 중복이 제한되고, 숫자 같은 잘못된 타입을 거부하는 책임은 별도 스키마 검증에 있다. 기존 데이터가 해당 제약을 위반하면 인덱스 생성도 실패한다. 샤딩된 컬렉션에는 샤드 키와 unique 인덱스 제약을 별도로 검토해야 하므로 이 예를 그대로 전역 유일성 보장으로 사용하지 않는다.

### 단일 문서 원자성과 읽기 후 덮어쓰기는 다르다

MongoDB의 단일 문서 쓰기가 원자적이어도 `findOne()`으로 읽고 애플리케이션에서 계산한 값을 `$set`하는 두 요청 전체가 원자적인 것은 아니다. 두 요청이 같은 잔여 재고를 읽으면 나중 쓰기가 먼저 반영된 차감을 덮어쓸 수 있다. MongoDB 8.0에서 확인한 다음 조건부 갱신은 재고 조건과 차감을 한 문서 쓰기에 묶는다.

```javascript
// stock은 0 이상의 정수로 검증된 필드, _id는 단일 상품 식별자
const result = db.inventory.updateOne(
  { _id: "sku-1", stock: { $gte: 1 } },
  { $inc: { stock: -1 } }
);
// 승인된 응답의 matchedCount === 1일 때만 예약 성공
```

갱신 시점에 필터를 충족해야 차감한다. 승인된 응답의 `matchedCount`가 0이면 상품이 없거나 재고 조건에 맞지 않았다. `modifiedCount`만으로 둘을 판단할 수는 없다. MongoDB 8.0.38에서 기존 가격 80을 다시 80으로 `$set`하면 일치 1건·변경 0건, 없는 상품에 시도하면 일치 0건·변경 0건이다.

응답이 끊기면 차감 여부가 불확실하다. 새 요청으로 무조건 반복할 경우를 막으려면 업무 요청 ID를 함께 확인한다. 위 `updateOne`과 다른 주문 문서의 저장을 모두 성공시켜야 한다면 다중 문서 트랜잭션 범위가 필요하다. `updateMany()` 한 번도 개별 문서의 원자성만 보장한다.

## 실무 관점

- 상품 카테고리마다 속성이 다르고 함께 읽고 바꾸는 필드라면 한 문서에 담을 수 있다. 정산 원장처럼 여러 문서를 항상 함께 확정해야 한다면 트랜잭션 범위와 참조 무결성을 먼저 설계한다.
- 게시글 하나에 댓글을 계속 추가하면 배열이 자랄수록 전송·갱신·인덱스 유지 비용이 커진다. BSON 문서 크기 상한은 16 MiB다. WiredTiger가 수정할 때마다 전체 문서를 반드시 다시 쓰는 것은 아니다.
- 범위 샤딩에서 `{createdAt: 1, eventId: 1}`의 뒤에 고유 ID를 붙여도 앞의 시각이 단조 증가하면 최신 청크에 쓰기가 몰린다. 분산할 값을 해시할 때는 범위 조회가 방문할 샤드 수도 확인한다.
- WiredTiger 캐시의 기본 크기는 RAM에서 1GB를 뺀 값의 절반과 0.256GB 중 큰 값이다. 복제본 읽기·쓰기 지연을 조사할 때는 캐시와 별도로 read preference, read concern, write concern을 확인한다.

### 같은 20건을 반환한 세 가지 실행 계획

MongoDB 8.0.38에서 고객 50명에게 주문 1,000건을 20건씩 배분하고 고객 7의 주문을 조회했다. `hint`로 컬렉션 스캔과 고객 인덱스를 각각 고정했다. `explain("executionStats")`의 세 카운터를 비교하면 결과 건수에 숨은 작업을 볼 수 있다.

| 사용한 경로와 반환 필드 | 반환 문서 | 검사 문서 | 검사 키 |
|---|---:|---:|---:|
| 컬렉션 전체, 고객·가격 | 20 | 1,000 | 0 |
| 고객 인덱스, 고객·가격 | 20 | 20 | 20 |
| 고객 인덱스, 고객만 | 20 | 0 | 20 |

세 조회 모두 기본 반환되는 `_id`를 제외했다. 마지막 조회는 인덱스에서 바로 결과를 만들어 `totalDocsExamined`가 0이다. Spring Data MongoDB에서도 Repository·`MongoTemplate`가 만든 필터, 정렬, 반환 필드를 그대로 넣어 확인한다.

## 심화 Q&A

### Q. MongoDB의 문서 단위 동시성 제어는 RDB의 행 단위 락(row-level lock)과 어떻게 다른가?
개념적으로는 유사하게 "충돌 범위를 최소화한다"는 목표를 공유하지만, MongoDB의 WiredTiger는 대부분의 읽기/쓰기에 낙관적 동시성 제어(MVCC 기반)를 사용해 락을 잡기보다 스냅샷 격리로 충돌을 감지한다. 반면 전통적 RDB의 행 단위 락은 비관적 잠금(pessimistic locking) 방식이 흔하다. 일반 연산의 쓰기 충돌은 MongoDB가 내부적으로 재시도할 수 있다. 다중 문서 트랜잭션의 충돌·일시적 오류는 오류 레이블에 따라 트랜잭션 전체 또는 커밋 재시도가 필요하다. InnoDB와 PostgreSQL도 MVCC를 쓰므로 MongoDB만 읽기와 쓰기를 분리한다고 이해하면 안 된다.

### Q. Primary 선출(election) 도중 애플리케이션은 어떤 영향을 받는가?
선출 중에는 새 Primary를 찾을 때까지 쓰기 요청이 대기하거나 실패할 수 있다. MongoDB 8.3에서 호환 드라이버의 재시도 가능한 쓰기(retryable writes)는 승인 응답을 요청한 `updateOne` 같은 지원 연산에 적용된다. `updateMany`나 이를 포함한 bulk 쓰기, 다중 문서 트랜잭션 안의 개별 쓰기는 적용 범위에서 제외된다. 트랜잭션 재시도와 다중 문서 쓰기의 재처리 조건은 별도로 설계하고, 선출 소요 시간과 클라이언트 제한 시간을 함께 고려한다.

### Q. 왜 MongoDB에서는 조인을 지양하고 embedding을 권장하는가? `$lookup`은 언제 쓰는가?
문서 모델은 한 번의 조회로 필요한 데이터를 전부 가져오는 것을 지향하도록 설계되어 있다. `$lookup`(aggregation의 join 유사 연산)은 실행 가능하지만 인덱스·조인 형태·실행 엔진에 따라 비용이 달라진다. 제품 분류만으로 RDB 조인보다 느리다고 판단할 수는 없다. 자주 함께 조회되는 1:1, 1:소수 관계는 embedding으로, 다대다 관계나 대량 데이터를 참조하는 경우에만 `$lookup`을 제한적으로 사용하는 것이 일반적 가이드다.

### Q. 샤딩된 클러스터에서 샤드 키를 잘못 고르면 어떤 문제가 실제로 발생하는가?
샤드 키가 국가 코드 하나이고 3개 국가만 있으면 **서로 다른 키 값 세 개**가 데이터 분할의 한계다. 특정 국가에 문서가 집중되면 그 키만으로는 같은 값을 더 잘게 나눌 수 없다. 큰 범위를 이동하기 어려워지는 문제와 단순한 분포 불균형은 구분한다.

범위 샤딩에서 타임스탬프처럼 계속 증가하는 키를 쓰면 새 쓰기가 마지막 범위로 몰릴 수 있다. 기존 범위를 읽는 다른 샤드까지 유휴라고 단정할 수는 없다. MongoDB 4.4의 `refineCollectionShardKey`는 기존 키에 접미 필드를 추가하고, 5.0부터 `reshardCollection`은 새 샤드 키로 데이터를 재분배한다.

### Q. read concern과 write concern의 조합이 실무에서 왜 중요한가?
쓰기 승인 조건(write concern)은 **서버가 언제 성공 응답을 보낼지**, 읽기 조건(read concern)은 **어떤 상태의 데이터를 읽을지** 정한다. MongoDB 8.3에서 투표권이 있는 데이터 보유 멤버 A·B·C 중 A가 Primary라고 하자. 기본 저널 설정에서 `{w: "majority"}`로 주문을 쓰는 예다.

| 시점 | 기록 또는 조회 결과 |
|---|---|
| A와 B가 복제 로그(oplog)에 쓰기를 내구성 있게 기록 | 3개 중 2개가 기록했으므로 쓰기를 승인할 수 있다. |
| 쓰기 응답 직후 B에서 조회 | B가 로그를 실제 데이터에 적용하는 단계가 남아 있을 수 있다. |
| 같은 세션에서 자신의 쓰기를 읽어야 함 | 인과 일관성 세션에서 majority 쓰기·읽기 조건을 함께 사용한다. |

중재자(arbiter)가 있는 구성에서 승인에 필요한 수는 전체 투표 멤버의 과반수와 데이터 보유 투표 멤버 수 중 작은 값이다. 실제 값은 `rs.status().writeMajorityCount`에서 확인한다. 저널에 기록되기를 기다리는 동작에는 `writeConcernMajorityJournalDefault` 설정이 영향을 준다.

`majority` 읽기는 다수 커밋된 상태를 읽으며 최신성은 별도의 조건이다. `w: 1`과 `local` 읽기는 Primary만 확인한 쓰기도 볼 수 있으므로 복제되기 전에 Primary가 바뀌면 그 변경이 롤백될 수 있다.

**쓰기 확인이 시간 초과되면 재고는 몇 개인가?** MongoDB 8.0.38에서 재고 10개와 데이터 보유 멤버 두 대를 사용했다. Secondary를 잠시 멈추고 재고 1개를 차감했다. 두 대의 확인을 180ms 기다리는 조건(`w: 2`)은 시간 초과됐지만, Primary에서 바로 읽은 재고는 9개였다.

Secondary를 재개한 뒤 앱에서 새 차감 요청을 보내자 재고는 8개가 됐다. 같은 실험에서 이벤트 `e42`가 처리 목록에 없을 때만 재고를 줄이고 해당 ID를 **한 문서 갱신으로 함께** 저장하자 새 요청의 일치 문서는 0개, 재고는 9개였다. 이 실험은 앱이 새로 보낸 요청이며 드라이버의 자동 재시도는 껐다.

### Q. MongoDB 8.x에서 도입된 벡터 검색(Vector Search)이 기존 문서 모델과 결합되는 방식은 무엇이며 어떤 경우에 검토할 만한가?
자체 운영형 MongoDB Search 1.x는 Community와 Enterprise에서 별도 `mongot` 배포를 지원한다. 기존 문서에 임베딩 벡터와 검색 인덱스를 추가하면 정형 쿼리와 의미 검색을 한 데이터베이스에서 수행할 수 있다. `$scoreFusion`의 지원 범위는 MongoDB 8.3 이상이다.

MongoDB 데이터를 사용하는 RAG(retrieval-augmented generation) 검색에도 이 구성을 쓸 수 있다. 배포 전에 `mongod`와 `mongot`의 호환성, 에디션별 지원, 라이선스 조건을 확인한다. 검색 인덱스는 변경 스트림(change stream)으로 비동기 갱신되므로 문서 조회와 검색 결과의 반영 시점이 다를 수 있다.

## 관련 개념

- [JSON 컬럼 활용](../고급%20쿼리와%20모델링/JSON%20컬럼%20활용.md) — 상품 옵션만 가변이고 주문·상품 관계에는 외래키가 필요할 때 관계형 DB에 같은 정보를 담는 방법을 비교한다.
- [NoSQL 데이터 모델 비교](NoSQL%20데이터%20모델%20비교.md)
- [리플리케이션](../복제와%20분산/리플리케이션.md)
- [샤딩 전략](../복제와%20분산/샤딩%20전략.md)
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md)

## 참고 자료

- [MongoDB 8.0 Explain Results](https://www.mongodb.com/docs/v8.0/reference/explain-results/) — `executionStats`의 반환 문서 수, 검사한 문서 수와 인덱스 키 수.
- [Unique Indexes](https://www.mongodb.com/docs/manual/core/index-unique/) — MongoDB 8.3, null·누락 키, 생성 실패, 샤딩 시 제약.
- [Sparse Indexes](https://www.mongodb.com/docs/manual/core/index-sparse/) — MongoDB 8.3, 누락 필드 제외와 명시적 null 포함.
- [Partial Indexes](https://www.mongodb.com/docs/manual/core/index-partial/) — MongoDB 8.3, `$type` 필터 지원과 필터 대상에만 적용되는 unique.
- [Write Concern](https://www.mongodb.com/docs/manual/reference/write-concern/) — 다수 승인 조건과 `wtimeout`을 넘겨도 이미 실행한 변경이 남는 이유.
- [Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — MongoDB 8.3, 단일 문서 쓰기와 분산 트랜잭션의 비용 비교.
- [Retryable Writes](https://www.mongodb.com/docs/v8.3/core/retryable-writes/) — MongoDB 8.3의 지원 연산, 승인 응답, 트랜잭션 안의 쓰기와 재시도 범위.
- [MongoDB WiredTiger Storage Engine](https://www.mongodb.com/docs/manual/core/wiredtiger/) — MongoDB: 동시성, 7.0+ 티켓, 60초 체크포인트·캐시 기본값.
- [MongoDB Limits](https://www.mongodb.com/docs/manual/reference/limits/) — BSON 16 MiB 제약.
- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) — embedding·reference 선택과 문서 설계.
- [MongoDB Shard Keys](https://www.mongodb.com/docs/manual/core/sharding-shard-key/) — 샤딩·카디널리티·키 변경.
- [MongoDB Read Concern majority](https://www.mongodb.com/docs/manual/reference/read-concern-majority/) — 복제 읽기 보장과 최신성 경계.
- [Self-managed MongoDB Search 1.x](https://www.mongodb.com/docs/search/self-managed/current/) — mongot 구조와 Community/Enterprise 배포.
- [$scoreFusion](https://www.mongodb.com/docs/manual/reference/operator/aggregation/scoreFusion/) — MongoDB 8.3+ 적용 범위.
- [MongoDB 8.0 `$elemMatch`](https://www.mongodb.com/docs/v8.0/reference/operator/query/elemMatch/) — 배열 안에서 여러 조건을 한 원소가 함께 만족하는지 검사.
- [MongoDB 8.0 Atomicity and Transactions](https://www.mongodb.com/docs/v8.0/core/write-operations-atomicity/) — 갱신 시 필터 재검사, 읽기 후 덮어쓰기 경쟁, 단일 문서와 여러 문서의 원자성 경계.
- [MongoDB 8.0 updateOne](https://www.mongodb.com/docs/v8.0/reference/method/db.collection.updateOne/) — 승인 여부, 조건 일치 수와 실제 변경 수.
- [MongoDB 8.0 Choose a Shard Key](https://www.mongodb.com/docs/v8.0/core/sharding-choose-a-shard-key/) — 높은 카디널리티만으로 균등 분산을 보장하지 않으며 단조성을 별도 평가.
- [MongoDB 8.0 Hashed Sharding](https://www.mongodb.com/docs/v8.0/core/hashed-sharding/) — hashed prefix의 단조성 대응, 충분한 키 다양성과 범위 조회 비용.
