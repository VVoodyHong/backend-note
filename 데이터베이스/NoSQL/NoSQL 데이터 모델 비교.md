---
category: "데이터베이스/NoSQL"
tags: ["database", "nosql", "data-modeling", "distributed-systems", "cap-theorem"]
updated: 2026-12-20
---

# NoSQL 데이터 모델 비교

## 핵심 정의

NoSQL(Not Only SQL)은 키-값(Key-Value), 문서(Document), 컬럼 패밀리(Column-family/Wide-column), 그래프(Graph)처럼 서로 다른 데이터 모델을 포괄한다. 모델을 고를 때는 자주 실행할 조회의 시작점과 탐색 범위를 먼저 정하고, 확장·일관성 요구를 함께 비교한다.

제품에 따라 [[#Q. MongoDB와 Cassandra에서 주문에 새 필드를 추가하려면?|스키마의 유연성]]과 수평 확장(horizontal scaling) 방식이 다르다. 예를 들어 Cassandra는 질의 언어(Cassandra Query Language, CQL)로 테이블 스키마를 명시한다. 네트워크가 끊겼을 때 [[CAP 이론|일관성과 가용성]]을 어디까지 보장하는지는 복제 방식과 읽기·쓰기 설정을 보고 판단한다.

## 동작 원리 / 구조

### 조회와 저장 단위

고객 7의 주문 42에는 배송지와 우편번호가 있다.

| 모델 | 자주 하는 조회와 읽기 경로 |
|---|---|
| Key-Value | 주문 상세 · `order:42`에서 값 읽기 |
| Document | 우편번호 검색 · `shipping.postalCode` |
| Wide-column | 주문 40~45번 · 고객 7의 파티션에서 범위 읽기 |
| Graph | 같은 배송지의 주문 · 주문 42 → 배송지 노드 → 다른 주문 |

같은 모델 안에서도 실제로 사용할 수 있는 검색 경로는 제품에 따라 달라진다.

- Redis에서 주문을 `order:42` 키의 Hash에 저장하고 Sorted Set으로 가격순 검색을 제공하면, 가격이 바뀔 때 두 키를 함께 갱신해야 한다. DynamoDB에서는 별도 접근 경로를 보조 인덱스로 모델링할 수 있다.
- MongoDB와 Couchbase는 문서 필드로 검색하며 보조 인덱스를 지원한다. MongoDB에서는 [[MongoDB 기본 구조#회원을 고르는 조건과 반환할 주문을 고르는 조건|회원 문서를 고르는 조건과 응답에 담을 주문]]을 각각 지정할 수 있다.
- Cassandra에서 고객 ID를 파티션 키, 주문 번호를 클러스터링 키로 두면 고객 7의 파티션에서 주문 40~45번의 연속 범위를 읽는다. Bigtable은 정렬된 row key의 범위를 스캔한다. HBase도 wide-column에 속하되 쿼리 계약은 별도로 확인한다.
- Neo4j와 JanusGraph에서는 같은 주소로 보낸 주문을 하나의 배송지 노드에 연결해 두면 엣지를 따라 다른 주문을 찾을 수 있다.

#### 주문 한 건을 바꿨는데 가격순 목록이 그대로라면

Redis 8.12.2에서 주문 42와 43의 가격을 각각 100원과 90원으로 저장했다. 상세 조회에는 Hash, 가격순 목록에는 주문 번호를 멤버로 둔 Sorted Set을 쓴다. 연습용 단일 노드에서 세 키가 없는 상태로 시작한다.

```redis
HSET order:42 customer 7 price 100
HSET order:43 customer 7 price 90
ZADD by-price 100 42 90 43
```

주문 42의 가격을 80원으로 바꾸면서 `HGET order:42 price`와 `ZRANGE by-price 0 -1 WITHSCORES`를 비교했다.

| 실행 직후 | 상세 가격 | 가격순 목록 |
|---|---:|---|
| 처음 저장 | 100원 | 43 → 42 |
| `HSET order:42 price 80` | 80원 | 43 → 42 |
| `ZADD by-price 80 42` | 80원 | 42 → 43 |

둘째 행에서 주문 42의 정렬 점수는 아직 100이다. `HSET`과 `ZADD`는 모두 `0`을 반환했다. 기본 응답은 새로 넣은 필드나 멤버의 수다. 점수가 100일 때 `ZADD by-price CH 80 42`로 변경도 세면 1, 같은 명령을 반복하면 0이다.

#### 두 명령을 묶은 뒤 하나만 실패하면

같은 `redis-cli` 연결에서 처음 두 줄로 가격과 점수를 100으로 되돌린다. 이번에는 `MULTI`와 `EXEC` 사이에서 점수에 실수로 단위까지 붙였다.

```redis
HSET order:42 price 100
ZADD by-price 100 42
MULTI
HSET order:42 price 80
ZADD by-price 80원 42
EXEC
```

`EXEC`의 첫 결과는 0, 둘째는 숫자 변환 오류다. `HGET order:42 price`는 80, `ZSCORE by-price 42`는 여전히 100이다. `ZADD by-price CH 80 42`로 점수를 고치면 1이 반환된다.

두 명령 사이에 다른 요청이 끼어들 수 없어도 [[싱글 스레드 모델과 이벤트 루프#Q. MULTI/EXEC와 Lua에서 실행 중 오류가 나면?|실행 중 발생한 오류]]는 앞선 변경을 되돌리지 않는다. 앱에서도 점수 입력을 먼저 검사하고 실행 결과를 명령별로 확인한다.

### 분할 키와 조회 범위
- Key-Value / Column-family: 키를 기준으로 분산하지만 알고리즘은 제품별로 다르다. Cassandra는 토큰 링(ring)을 쓰고 Redis Cluster는 해시 슬롯을 사용한다. 모델 이름만으로 consistent hashing 사용을 단정하지 않는다.
- Document: 샤드 키(shard key) 선택에 따라 확장성이 크게 갈린다. MongoDB는 샤드 키 기준으로 청크(chunk)를 분산한다.
- **그래프**에서 배송지에 연결된 주문을 찾을 때는 연결선(엣지)을 따라간다. 연결된 주문이 다른 샤드에 있으면 샤드 간 통신이 추가된다. 함께 찾는 데이터를 어디에 두는지, 순회 범위가 얼마나 넓은지 확인한다.

### 읽기·쓰기 일관성
- **Cassandra** — 읽기·쓰기마다 필요한 복제본 응답 수준을 선택한다. [[CAP 이론#Q. Cassandra의 응답 수로 CP·AP를 구분할 수 있을까?|세 복제본 중 한 대를 중단한 예]]에서 `QUORUM`과 `ALL` 조회의 결과가 갈렸다.
- **DynamoDB** — 원본 테이블과 로컬 보조 인덱스(local secondary index, LSI)는 강한 읽기를 지원한다. 글로벌 보조 인덱스(global secondary index, GSI)와 Streams는 최종 일관성으로 읽는다.
- Document DB의 복제 방식은 제품별로 다르다. MongoDB는 primary-secondary 복제를 사용하지만 기본 `local` 읽기와 `majority` 읽기, read preference, 세션 설정의 보장이 다르다. primary에서 읽는다는 사실만으로 모든 연산에 선형성을 보장하지 않는다.
- Graph 모델도 제품의 트랜잭션·복제 설정을 별도로 확인한다. 그래프라는 이유만으로 단일 인스턴스나 특정 일관성 모델로 제한되지는 않는다.

단일 리전에서 주문 테이블의 파티션 키는 주문 ID다. LSI는 이 키를 그대로 쓰므로 고객별 목록에는 `customerId`를 파티션 키로 둔 GSI를 사용했다. 고객 7의 주문 42를 등록한 직후 두 화면을 열면 어떻게 될까?

- **상세** — 주문의 기본 키로 테이블에 `GetItem(ConsistentRead=true)`을 보내면 방금 쓴 주문을 읽을 수 있다.
- **고객별 목록** — `customerId`가 7인 주문을 GSI에서 조회하면 주문 42가 아직 빠져 있을 수 있다. GSI의 `Query`에 `ConsistentRead=true`를 지정하면 `ValidationException`이 발생한다.

등록한 주문을 곧바로 보여 줘야 한다면 목록에 상세 응답을 임시로 반영한다. 목록에 강한 읽기가 필요하면 테이블 키로 조회할 수 있게 설계한다. 그래도 [[#Q. DynamoDB의 강한 읽기는 다음 페이지도 고정할까?|다음 페이지를 읽는 사이]] 목록이 바뀔 수 있다.

## 실무 관점

- **주문 번호로 찾는가, 속성으로 찾는가?** 키 하나로 읽는 상세 조회에 배송지 검색이 추가되면 스캔 범위와 보조 인덱스 유지 비용을 따져 본다. 목록 한 번에 상세를 N번 더 읽는지도 확인한다.
- **고객별 범위가 얼마나 커지는가?** 고객 7의 주문을 한 파티션에 모으면 기간별 조회가 단순해지지만 한 고객의 쓰기만 급증해도 해당 파티션이 과부하될 수 있다.
- **주소를 몇 단계까지 따라가는가?** 같은 주소의 주문에서 시작해 다른 고객의 배송지까지 찾는다면 단계마다 방문하는 노드 수와 샤드를 넘는 횟수를 비교한다.
- **상세만 바뀌었다면 누가 목록을 갱신하는가?** DynamoDB의 GSI는 주문 42가 뒤늦게 반영될 수 있다. Redis의 [[#두 명령을 묶은 뒤 하나만 실패하면|상세 80원·목록 100원]]은 `ZADD`가 실패한 결과다. 기다려도 점수는 그대로이므로 원본과 대조해 다시 쓴다.

## 심화 Q&A

### Q. MongoDB와 Cassandra에서 주문에 새 필드를 추가하려면?
MongoDB에서는 스키마 검증 규칙이 허용한다면 새 주문 문서에만 필드를 넣을 수 있다. Cassandra CQL에서는 컬럼 타입을 정해 `ALTER TABLE`로 추가한다. 고객별 주문을 읽는 예처럼 조회 패턴에 맞춰 파티션 키와 클러스터링 키를 먼저 정하는 설계(query-first modeling)도 필요하다.

### Q. CAP 이론 관점에서 Cassandra와 MongoDB를 비교하면?
통신이 끊겼을 때 쓰기가 가능한지 보려면 Cassandra에서는 응답할 복제본 수를, MongoDB에서는 primary에 도달해 승인 조건을 채울 수 있는지 확인한다.

Cassandra 5.0은 요청의 일관성 수준(consistency level)에 따라 필요한 복제본 응답 수를 정한다. 복제 계수(replication factor, RF)가 3이고 분단으로 한 대에만 닿는다면, 그 복제본이 응답할 때 `ONE`은 성공할 수 있다. `QUORUM`은 두 응답이 필요해 실패한다.

읽기에 필요한 응답 수 `R`과 쓰기에 필요한 응답 수 `W`를 더해 `R + W > RF`라면 두 집합에 공통 복제본이 적어도 하나 있다. 동시 쓰기까지 선형화해야 하는 비교 후 갱신에는 경량 트랜잭션(Lightweight Transaction, LWT)의 `SERIAL` 계열 설정을 확인한다.

MongoDB replica set의 쓰기는 primary가 처리한다. 기존 primary가 내려가고 새 primary를 선출하는 동안에는 쓰기를 처리할 primary가 없다. 선출 뒤에도 읽기·쓰기 보장은 연산마다 선택한 read/write concern에 따라 달라진다.

### Q. DynamoDB의 빈 첫 페이지는 마지막일까?
`Items`가 비어도 `LastEvaluatedKey`가 남아 있으면 다음 페이지를 확인해야 한다. `Query`의 `Limit`은 **필터를 적용하기 전**에 평가할 최대 건수다.

고객 ID를 파티션 키, 주문 순번을 정렬 키로 쓴다. 고객 7의 순번 1·2는 취소, 3은 결제 완료다. 고객 7을 찾고 결제 완료만 남기는 `FilterExpression`을 붙였다.

DynamoDB Local 3.3.2에서 `Limit=2`로 순번을 오름차순 조회했다.

| 요청 | 평가한 순번 | 필터 통과 | 다음 시작 키 |
|---|---|---|---|
| 첫 조회 | 1, 2 | 0건 | 고객 7, 순번 2 |
| 그 키 다음부터 조회 | 3 | 1건 | 없음 |

순번 3을 처음부터 넣지 않은 테이블에서도 첫 응답은 같았다. 순번 2의 `LastEvaluatedKey`를 `ExclusiveStartKey`로 넘기자 두 번째 응답은 평가 0건, 반환 0건이고 다음 키도 비었다.

조회 종료는 다음 키가 비었을 때다. 매번 많은 주문을 읽고 몇 건만 통과한다면 자주 찾는 조건을 키로 조회할 보조 인덱스와 그 유지 비용을 비교한다.

### Q. DynamoDB의 강한 읽기는 다음 페이지도 고정할까?

`ConsistentRead=true`는 후속 요청이 볼 데이터까지 고정하지 않는다. DynamoDB Local 3.3.2의 기본 테이블에 주문 순번 10·20·30을 넣고 필터 없이 두 건씩 읽었다.

1. 첫 페이지에서 10·20을 받는다.
2. 같은 고객의 주문 15와 25를 추가한다.
3. 첫 페이지의 `LastEvaluatedKey`를 넘기면 **20 다음부터** 읽어 25·30이 나온다.

새 주문 25는 보이고 커서 앞에 들어간 15는 빠졌다. 전체 이력을 한 시점으로 내보내려면 [[페이징 최적화#변경되지 않는 ID도 일관된 스냅샷을 뜻하지 않는다|여러 페이지가 공유하는 가시 범위]]를 정해야 한다.

### Q. DynamoDB의 TTL이 지나면 키가 비어 있을까?
유효 기간(Time to Live, TTL)이 지난 항목도 백그라운드 삭제 전에는 테이블에 남는다. DynamoDB Local 3.3.2에서 `expireAt`을 TTL 속성으로 켜고 고객 7의 주문 두 건을 넣었다. 유닉스 초 단위로 순번 1은 60초 전에, 순번 2는 120초 뒤에 만료되도록 지정했다. 다음은 삽입 직후 삭제 전의 결과다.

| 요청 | 받은 결과 |
|---|---|
| 순번 1을 강한 일관성으로 `GetItem` | 만료된 순번 1 반환 |
| 순번 1이 없을 때만 `PutItem` | 조건 불충족 |
| 고객 7의 주문 `Query` | 순번 1, 2 반환 |
| 같은 쿼리에 `expireAt > :now` 필터 추가 | 순번 2만 반환. 평가한 항목은 여전히 2건 |

`PutItem`에 `attribute_not_exists(customer)`를 지정한 요청은 `ConditionalCheckFailedException`을 받았다. `GetItem`의 결과로 업무상 유효성을 판단할 때는 애플리케이션이 직접 `expireAt`을 확인한다. `Query`에서는 현재 시각을 넣어 만료된 값을 제외할 수 있다. 이 예는 모든 항목에 TTL 값이 있다. 만료 시각이 없는 항목도 유효한 정책이라면 필터에서 속성 누락 조건을 함께 허용한다.

### Q. 두 저장소의 주문 가격이 다르면 무엇을 기준으로 복구할까?
여러 저장소를 함께 쓸 때(polyglot persistence)는 복구 기준이 될 원본을 정한다. MongoDB에 원본을, Redis에 가격순 목록을 둔다고 하자. 주문 42의 원본 가격이 80원인데 목록 점수가 100이라면 원본에서 80을 읽어 목록을 다시 만든다.

이때 변경을 놓친 주문을 찾는 방법, 변경 데이터 캡처(Change Data Capture, CDC) 지연을 감시할 기준, Redis 복구 중 목록을 제공할 방법도 필요하다. 하나의 저장소와 보조 인덱스로도 조회 목표를 만족하는지 먼저 측정한다.

### Q. 주문 항목을 주문 문서에 넣어도 될까?
항목 수에 상한이 있고 주문과 함께 읽고 바꾼다면 주문 문서에 포함하는 방식(embedding)이 적합하다. 주문과 항목의 변경을 한 번에 확정할 수 있다. MongoDB 8.0의 BSON 문서 크기 상한은 16 MiB다. 항목이 계속 늘거나 여러 부모 문서가 공유하는 항목을 독립적으로 갱신한다면 별도 문서를 참조하는 방식(reference)을 검토한다.

회원 문서에 주문 전체를 넣으면 [[MongoDB 기본 구조#한 문서의 배열에서 같은 키가 반복될 때|한 회원 안에서 주문 번호가 반복되는 경우]]도 별도로 다뤄야 한다.

## 관련 개념
- [MongoDB 기본 구조](MongoDB%20기본%20구조.md)
- [CAP 이론](../복제와%20분산/CAP%20이론.md)
- [샤딩 전략](../복제와%20분산/샤딩%20전략.md)
- [리플리케이션](../복제와%20분산/리플리케이션.md)

## 참고 자료

### 조회 단위와 Redis 갱신

- [MongoDB 8.0 문서 필드 경로](https://www.mongodb.com/docs/v8.0/core/document/#dot-notation) · [Neo4j 경로 패턴](https://neo4j.com/docs/cypher-manual/current/patterns/fixed-length-paths/) — 중첩 필드 접근과 관계 순회.
- [Cassandra CQL Data Manipulation](https://cassandra.apache.org/doc/5.0.9/cassandra/developing/cql/dml.html) · [Bigtable Schema Design](https://docs.cloud.google.com/bigtable/docs/schema-design) — CQL 기본 키 조건과 Bigtable의 row key 정렬·범위 조회.
- [Redis HSET](https://redis.io/docs/latest/commands/hset/) · [ZADD](https://redis.io/docs/latest/commands/zadd/) · [ZRANGE](https://redis.io/docs/latest/commands/zrange/) — Redis 8.12.2 예제의 Hash 필드 갱신과 Sorted Set 점수·정렬 순서.
- [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/) — Redis 8.12.2의 명령 대기열 등록 오류와 실행 중 오류, `EXEC` 응답별 처리.

### 문서·파티션 설계와 복제

- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) — 문서 모델과 embedding 선택.
- [MongoDB 8.0 Data Modeling Best Practices](https://www.mongodb.com/docs/v8.0/data-modeling/best-practices/) · [Limits](https://www.mongodb.com/docs/v8.0/reference/limits/) — 함께 갱신하는 데이터의 내장과 독립 갱신을 위한 참조, BSON 문서의 크기 상한.
- [Cassandra Data Modeling](https://cassandra.apache.org/doc/5.0.9/cassandra/developing/data-modeling/intro.html) · [CQL Data Definition](https://cassandra.apache.org/doc/5.0.9/cassandra/developing/cql/ddl.html) — 조회 조건에서 출발하는 설계와 `ALTER TABLE`로 컬럼을 추가하는 방법.
- [Cassandra 5.0.9 Dynamo Architecture](https://cassandra.apache.org/doc/5.0.9/cassandra/architecture/dynamo.html) — 토큰 분산, 일관성 수준별 응답 수와 쿼럼, last-write-wins.
- [Cassandra Guarantees](https://cassandra.apache.org/doc/5.0.9/cassandra/architecture/guarantees.html) — 일관성 수준과 LWT 보장.
- [MongoDB 8.0 Replica Set Elections](https://www.mongodb.com/docs/v8.0/core/replica-set-elections/) — 새 primary 선출 동안의 쓰기 가용성.
- [MongoDB Read Concern majority](https://www.mongodb.com/docs/manual/reference/read-concern-majority/) — 다수 커밋된 데이터의 조회 범위와 최신성의 한계.

### DynamoDB의 조회·페이지·만료

- [DynamoDB Secondary Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html) · [DynamoDB Read Consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) — 테이블·LSI·GSI 및 global tables 일관성.
- [DynamoDB Query API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html) · [페이지 처리](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) — 키 조건과 필터의 적용 순서, 이어 읽기와 종료 조건, GSI의 강한 읽기 요청 거부.
- [DynamoDB Transaction Isolation Levels](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html#transaction-isolation) — 여러 읽기를 포함하는 Query와 중간에 커밋되는 쓰기의 관계.
- [DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) · [삭제 대기 중인 만료 항목](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ttl-expired-items.html) · [기존 항목 덮어쓰기 방지](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html#Expressions.ConditionExpressions.PreventingOverwrites) — 초 단위 만료, 비동기 삭제와 조회·조건부 쓰기의 범위.
