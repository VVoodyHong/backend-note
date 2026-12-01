---
category: "데이터베이스/NoSQL"
tags: ["database", "nosql", "데이터모델링", "분산시스템", "cap-theorem"]
updated: 2026-12-01
---

# NoSQL 데이터 모델 비교

## 핵심 정의

NoSQL(Not Only SQL)은 키-값(Key-Value), 문서(Document), 컬럼 패밀리(Column-family/Wide-column), 그래프(Graph)처럼 서로 다른 데이터 모델을 포괄한다. 모델을 고를 때는 가장 자주 실행할 조회부터 적어 본다. 세션 ID로 값 하나를 찾는 조회와 한 사람에서 시작해 여러 단계의 관계를 따라가는 조회는 데이터를 읽는 경로가 다르다. 그 경로에 필요한 쿼리 기능과 확장·일관성 요구를 함께 비교한다.

스키마 유연성과 수평 확장(horizontal scaling)은 제품별로 다르다. Cassandra CQL처럼 명시적 테이블 스키마를 사용하는 NoSQL도 있다. CAP에서의 일관성·가용성 선택은 데이터 모델의 속성이 아니라 복제 프로토콜과 읽기·쓰기 설정, 네트워크 분단 시 동작으로 판단한다.

## 동작 원리 / 구조

### 조회와 저장 단위

| 자주 하는 조회 | 후보 모델 | 저장 단위 |
|---|---|---|
| 세션 ID로 값 하나 | Key-Value | 키와 값 |
| 주문 필드로 검색 | Document | 중첩 문서 |
| 장치 ID와 시간 범위 | Wide-column | 키와 컬럼 |
| 사용자 관계 순회 | Graph | 노드와 엣지 |

같은 모델 안에서도 실제로 사용할 수 있는 검색 경로는 제품에 따라 달라진다.

- Redis에서 Hash로 주문을 저장하고 Sorted Set으로 가격순 검색을 제공하면, 가격이 바뀔 때 두 키를 함께 갱신해야 한다. DynamoDB에서는 별도 접근 경로를 보조 인덱스로 모델링할 수 있다.
- MongoDB와 Couchbase는 문서 필드로 검색하며 보조 인덱스를 지원한다.
- Cassandra는 파티션 키를 먼저 좁히고 clustering 컬럼의 연속 범위를 읽는다. Bigtable은 정렬된 row key의 범위를 스캔한다. HBase도 wide-column에 속하되 쿼리 계약은 별도로 확인한다.
- Neo4j와 JanusGraph는 노드에서 엣지를 따라가며 관계를 조회한다.

### 분할 키와 조회 범위
- Key-Value / Column-family: 키를 기준으로 분산하지만 알고리즘은 제품별로 다르다. Cassandra는 토큰 링(ring)을 쓰고 Redis Cluster는 해시 슬롯을 사용한다. 모델 이름만으로 consistent hashing 사용을 단정하지 않는다.
- Document: 샤드 키(shard key) 선택에 따라 확장성이 크게 갈린다. MongoDB는 샤드 키 기준으로 청크(chunk)를 분산한다.
- Graph: 연결이 파티션을 넘나들면 순회에 네트워크 비용이 추가된다. 확장 난도는 그래프 분할 가능성, 조회 범위와 제품의 분산 실행 방식에 달려 있다.

### 읽기·쓰기 일관성
- Cassandra는 읽기·쓰기마다 필요한 복제본 응답 수를 선택한다. [[CAP 이론#Q. 같은 분산 데이터베이스 제품이라도 CP로도, AP로도 동작할 수 있다는 말의 실제 예시는?|세 복제본 중 한 대를 중단한 예]]에서 `QUORUM`과 `ALL` 조회의 결과가 갈렸다. DynamoDB는 읽기 API의 `ConsistentRead` 등 제공되는 옵션을 선택하며 사용자가 읽기·쓰기 쿼럼 수를 지정하지 않는다. 테이블·LSI는 강한 읽기를 지원하고 GSI·Streams는 최종 일관성 읽기다.
- Document DB의 복제 방식은 제품별로 다르다. MongoDB는 primary-secondary 복제를 사용하지만 기본 `local` 읽기와 `majority` 읽기, read preference, 세션 설정의 보장이 다르다. primary에서 읽는다는 사실만으로 모든 연산에 선형성을 보장하지 않는다.
- Graph 모델도 제품의 트랜잭션·복제 설정을 별도로 확인한다. 그래프라는 이유만으로 단일 인스턴스나 특정 일관성 모델로 제한되지는 않는다.

## 실무 관점

- 캐시, 세션 저장소, 카운터처럼 키 중심 접근이면 Key-Value 모델을 검토한다. 조회가 단순하다는 이유만으로 다른 모델보다 빠르다고 단정할 수는 없다. 필요한 검색·원자적 갱신·만료·내구성 조건과 실제 부하로 판단한다.
- 스키마가 자주 바뀌거나 엔티티마다 필드 구성이 다른 경우(상품 카탈로그, 로그, 설정값) Document 모델이 적합하다. 다만 강한 일관성의 다중 문서 트랜잭션이 필요하면 RDB 대비 설계 복잡도가 올라간다.
- 시계열 데이터, IoT 센서 데이터, 쓰기 처리량이 극도로 높은 경우 Column-family(Cassandra)가 유리하다. 대신 임의 조건 조회(ad-hoc query)가 취약해 조회 패턴을 미리 모델링(query-first design)해야 한다.
- 추천 시스템, 소셜 네트워크, 사기 탐지처럼 관계 자체가 핵심 자산이면 Graph DB를 검토한다. RDB의 다중 조인으로 처리하면 조인 폭발(join explosion)이 발생하는 지점에서 Graph가 강점을 보인다.
- 흔한 실수: "NoSQL이니까 조인이 필요 없다"고 가정하고 설계했다가 애플리케이션 레벨에서 N+1 조회를 반복하는 패턴. 실제로는 조인을 데이터 모델링(비정규화, embedding) 단계로 옮긴 것뿐이며, 잘못 설계하면 애플리케이션 코드가 더 복잡해진다.
- 튜닝 포인트: Cassandra의 replication factor와 read/write consistency level 조합, MongoDB의 샤드 키 카디널리티(cardinality)와 쓰기 분산도, DynamoDB의 파티션 키 핫스팟(hot partition) 여부는 운영 중 반드시 모니터링해야 한다.

## 심화 Q&A

### Q. Document 모델과 Column-family 모델은 둘 다 "스키마리스"라고 불리는데, 실무에서 스키마 유연성을 다루는 방식은 어떻게 다른가?
Document 모델(MongoDB)은 문서 단위로 완전히 다른 필드 구조를 가질 수 있고 중첩 객체/배열을 자유롭게 담는다. 반면 Cassandra CQL은 컬럼 타입을 명시한 테이블 스키마를 사용하고, 컬럼 추가는 `ALTER TABLE` 같은 스키마 변경으로 수행한다. 파티션 키와 클러스터링 키를 기준으로, 쿼리 패턴에 맞춰 테이블을 미리 설계(query-first modeling)해야 한다. 따라서 HBase의 동적 column qualifier와 Cassandra CQL의 컬럼을 같은 스키마리스 개념으로 묶으면 안 된다.

### Q. CAP 이론 관점에서 Cassandra와 MongoDB를 비교하면?
Cassandra 5.0은 요청의 일관성 수준(consistency level)에 따라 필요한 복제본 응답 수를 정한다. 복제 계수(replication factor, RF)가 3이고 분단으로 한 대에만 닿는다면, 그 복제본이 응답할 때 `ONE`은 성공할 수 있다. `QUORUM`은 두 응답이 필요해 실패한다.

`R + W > RF`이면 읽기와 쓰기 쿼럼이 적어도 한 복제본을 공유한다. 동시 쓰기와 장애까지 포함해 선형성이 필요한 경우에는 별도의 조건을 확인한다. 비교 후 갱신에는 LWT의 SERIAL 계열 설정을 함께 본다.

MongoDB replica set의 쓰기는 primary가 처리한다. 기존 primary가 내려가고 새 primary를 선출하는 동안에는 쓰기를 처리할 primary가 없다. 선출 뒤에도 읽기·쓰기 보장은 해당 연산에서 선택한 read/write concern에 따라 달라진다. 분단에서 같은 요청을 보냈을 때 응답 가능한 노드와 필요한 응답 수를 함께 비교한다.

### Q. Graph DB가 수평 확장에 취약한 근본적인 이유는 무엇인가?
그래프 순회 쿼리는 노드에서 시작해 엣지를 따라가며 연결된 데이터를 계속 참조한다. 데이터를 여러 샤드로 분산하면 순회 과정에서 샤드 간 네트워크 홉(hop)이 빈번히 발생하는데, 이 비용은 배치·로컬리티·분할 방식에 따라 달라진다. 연결성(connectivity)이 높은 그래프는 분할하기 어렵지만 전체 그래프를 반드시 단일 인스턴스 메모리에 올려야 하는 것은 아니다.

### Q. DynamoDB Query의 첫 페이지가 비었는데 왜 다음 페이지를 읽어야 하는가?
DynamoDB에서 주문을 고객 ID(파티션 키)와 주문 순번(정렬 키)으로 저장했다고 하자. 고객 7의 순번 1·2는 취소, 3은 결제 완료다. 고객 7을 키 조건으로 찾고 결제 완료만 남기는 `FilterExpression`을 붙인다.

`Limit=2`로 순번을 오름차순 조회하면 다음과 같다. DynamoDB Local 3.3.2에서 같은 데이터를 넣고 받은 결과다.

| 요청 | 평가한 순번 | 필터 통과 | 다음 시작 키 |
|---|---|---|---|
| 첫 조회 | 1, 2 | 0건 | 고객 7, 순번 2 |
| 그 키 다음부터 조회 | 3 | 1건 | 없음 |

첫 응답의 `Items`가 비어도 `LastEvaluatedKey`가 있으면 다음 조회에 넘긴다. `Limit`은 필터 적용 전에 평가할 항목 수를 제한한다. 매번 많은 주문을 읽고 몇 건만 통과시킨다면, 자주 찾는 조건을 키로 조회할 보조 인덱스와 그 유지 비용을 비교한다.

### Q. DynamoDB에서 강한 일관성으로 두 페이지를 읽으면 한 시점의 주문 목록이 되는가?

`ConsistentRead=true`는 후속 요청이 볼 데이터까지 고정하지 않는다. DynamoDB Local 3.3.2의 기본 테이블에 주문 순번 10·20·30을 넣고 필터 없이 두 건씩 읽었다.

1. 첫 페이지에서 10·20을 받는다.
2. 같은 고객의 주문 15와 25를 추가한다.
3. 첫 페이지의 `LastEvaluatedKey`를 넘기면 **20 다음부터** 읽어 25·30이 나온다.

새 주문 25는 보이고 커서 앞에 들어간 15는 빠졌다. 전체 이력을 한 시점으로 내보내려면 [[페이징 최적화|여러 페이지가 공유하는 가시 범위]]를 정해야 한다.

### Q. 하나의 서비스에서 여러 NoSQL 모델을 함께 쓰는 폴리글랏 퍼시스턴스(polyglot persistence) 전략의 트레이드오프는?
장점은 각 데이터 특성에 최적화된 저장소를 쓸 수 있다는 것이다(세션은 Redis, 상품 카탈로그는 MongoDB, 추천 그래프는 Neo4j). 단점은 운영 복잡도가 저장소 수만큼 곱해진다는 점이다. 각 시스템마다 백업/복구, 모니터링, 장애 대응, 팀의 학습 곡선이 별도로 필요하고, 시스템 간 데이터 정합성을 맞추는 이벤트 기반 동기화(CDC 등) 설계 비용도 추가된다. 초기 단계에서는 검증된 하나의 저장소로 시작하고, 명확한 병목이 확인된 부분만 특화 저장소로 분리하는 점진적 접근이 일반적으로 안전하다.

### Q. MongoDB 같은 Document DB에서 "정규화 대신 embedding"을 선택할 때 판단 기준은?
자주 함께 조회·변경되고 하위 데이터가 부모와 수명을 공유한다면 embedding을 검토한다(예: 주문과 제한된 수의 주문 항목). MongoDB 8.0 공식 가이드는 자주 **함께** 갱신되는 데이터도 embedding 대상으로 본다. 낮은 갱신 빈도나 1:1 관계만이 조건은 아니며 한 문서의 원자적 변경 범위가 필요할 때도 유리하다.

반대로 쓰기가 많은 상황에서 하위 데이터가 서로 다른 시점에 독립적으로 갱신되거나, 여러 부모에서 공유되거나, 배열이 무한히 자라면 참조(reference) 분리를 검토한다. 변경 빈도만 세지 말고 같은 문서의 쓰기 경합·중복 데이터 동기화·전송 크기를 비교한다. MongoDB의 16 MiB BSON 문서 상한은 embedding 설계의 추가 제약이다.

## 관련 개념
- [MongoDB 기본 구조](MongoDB%20기본%20구조.md)
- [CAP 이론](../복제와%20분산/CAP%20이론.md)
- [샤딩 전략](../복제와%20분산/샤딩%20전략.md)
- [리플리케이션](../복제와%20분산/리플리케이션.md)

## 참고 자료

- [DynamoDB Transaction Isolation Levels](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html#transaction-isolation) — 여러 읽기를 포함하는 Query와 중간에 커밋되는 쓰기의 관계.
- [DynamoDB Query API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html) — 키 조건과 필터의 적용 순서, `Limit`, 빈 결과의 `LastEvaluatedKey`.
- [DynamoDB Read Consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) — 테이블·LSI·GSI 및 global tables 일관성.
- [Cassandra Dynamo Architecture](https://cassandra.apache.org/doc/stable/cassandra/architecture/dynamo.html) — Cassandra 5.0의 토큰 분산, 일관성 수준별 응답 수와 쿼럼, last-write-wins.
- [Cassandra Guarantees](https://cassandra.apache.org/doc/stable/cassandra/architecture/guarantees.html) — 일관성 수준 및 LWT 보장.
- [Cassandra Data Modeling](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html) — query-first 모델링과 CQL 스키마.
- [Cassandra CQL Data Manipulation](https://cassandra.apache.org/doc/stable/cassandra/developing/cql/dml.html) · [Bigtable Schema Design](https://docs.cloud.google.com/bigtable/docs/schema-design) — CQL 기본 키 조건과 Bigtable의 row key 정렬·범위 조회.
- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) — 문서 모델과 embedding 선택.
- [MongoDB 8.0 Replica Set Elections](https://www.mongodb.com/docs/v8.0/core/replica-set-elections/) — 새 primary 선출 동안의 쓰기 가용성.
- [MongoDB Read Concern majority](https://www.mongodb.com/docs/manual/reference/read-concern-majority/) — 문서 모델과 일관성 구분.
- [MongoDB 8.0 Data Modeling Best Practices](https://www.mongodb.com/docs/v8.0/data-modeling/best-practices/) — 자주 함께 갱신하는 데이터의 embedding, 쓰기 집약 환경의 독립 갱신과 참조 선택.
