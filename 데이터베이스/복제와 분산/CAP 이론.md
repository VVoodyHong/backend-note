---
category: "데이터베이스/복제와 분산"
tags: ["database", "cap-theorem", "distributed-systems", "consistency", "availability"]
aliases: ["CAP Theorem", "PACELC"]
updated: 2026-12-20
---

# CAP 이론

## 핵심 정의

세 노드의 재고가 모두 100개일 때 B와 나머지 노드 사이의 통신이 끊겼다. 다른 쪽에서 이미 80개로 바꿨을 수 있다. B가 가진 100을 곧바로 돌려주면 최신 읽기가 깨질 수 있고, 확인을 기다리면 단절이 계속되는 동안 응답을 끝낼 수 없다.

CAP의 P는 노드 사이의 메시지가 계속 유실돼도 동작할 수 있는 **분할 내성**(Partition tolerance)이다. 이런 단절 중에는 **일관성**(Consistency)과 **가용성**(Availability)을 함께 보장할 수 없다.

여기서 일관성은 읽기와 쓰기가 [[#쓰기 응답이 먼저 왔어도 100을 읽을 수 있는가?|호출의 실시간 선후 관계]]를 지키는 선형성이다. 가용성은 장애가 없는 노드에 도착한 모든 요청이 유효한 응답으로 끝나는 성질이다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 분리된 복제본 B에서 어떤 값을 읽을 수 있는가
    accDescr: 세 노드의 초기값은 100이다. B가 격리된 뒤 일관성을 우선한 경우 A와 C가 80을 커밋하고 B는 최신 읽기를 거부한다. 가용성을 우선한 경우 A에서 변경이 끝나도 B는 100을 반환할 수 있다. 복구 후 일관성 우선 경로에서는 B가 로그를 따라잡는다. 가용성 우선 경로에서는 변경을 전파하고 양쪽에서 쓴 값이 충돌하면 이를 해소한다.
    P["초기값 100<br/>B와 A·C 사이 단절"] --> Q{"단절 중 요청 처리"}
    Q -->|일관성 우선| CP["A·C가 80 커밋<br/>B는 최신 읽기 거부"]
    Q -->|가용성 우선| AP["A가 80 기록<br/>B는 100 반환 가능"]
    CP --> R1["복구 뒤 B가<br/>로그를 따라잡음"]
    AP --> R2["복구 뒤 변경 전파<br/>동시 쓰기는 충돌 해소"]
```

**B가 아는 정보만으로 답을 정할 수 있을까?** 세 노드의 초기값이 모두 100이고, B가 단절된 뒤 B에 조회가 들어왔다. B가 본 메시지는 다음 두 경우에 똑같다.

| 조회가 시작되기 전에 A·C에서 일어난 일 | 선형성을 지키려면 B가 반환할 값 |
|---|---:|
| 쓰기 없음 | 100 |
| 80으로 바꾸는 쓰기가 이미 성공 응답까지 마침 | 80 |

B가 가진 값 100을 반환하면 두 번째 이력을 설명할 수 없다. A·C의 답을 기다리면 올바른 값을 돌려줄 수 있지만, 단절이 끝나지 않는 실행에서는 조회도 끝나지 않는다. 이 두 실행을 구별할 수 없다는 점이 CAP의 제약이다.

### 쓰기 응답이 먼저 왔어도 100을 읽을 수 있는가?

선형화 가능성(linearizability)은 각 연산이 호출과 응답 사이의 한 시점에 일어난 것처럼 전체 결과를 설명할 수 있다는 뜻이다. 초기 재고는 100개이고, 80개로 바꾸는 쓰기와 읽기가 한 번씩만 있다. 숫자 1~4는 사건 순서다.

| 사건 | 두 연산이 겹침 | 쓰기 완료 뒤 읽기 |
|---|---|---|
| 1 | 쓰기 시작 | 쓰기 시작 |
| 2 | 읽기 시작 | 쓰기 성공 |
| 3 | 쓰기 성공 | 읽기 시작 |
| 4 | 읽기 응답 | 읽기 응답 |
| 가능한 재고 | 100 또는 80 | 80 |

두 경우 모두 쓰기 응답이 **읽기 응답보다** 빠르다. 왼쪽에서는 쓰기가 끝나기 전에 읽기를 시작했으므로 읽기를 먼저 처리한 것으로 설명할 수 있다. 오른쪽에서는 쓰기 응답 뒤에 읽기가 **시작**돼 이 순서를 바꿀 수 없다. 위 단절 예제가 오른쪽 순서를 가정한 이유다.

**두 읽기가 모두 쓰기와 겹치면 각자 100과 80 중 아무 값이나 돌려줄 수 있을까?** 이번에는 쓰기 한 번이 진행되는 동안 첫 조회가 끝나고, 그 뒤 두 번째 조회를 시작해 마쳤다.

```text
쓰기   시작 ─────────── 완료
조회 1   시작─완료
조회 2            시작─완료
```

두 조회 순서대로 `100 → 100`, `100 → 80`, `80 → 80`이 가능하다. `80 → 100`은 설명할 수 없다. 첫 조회가 80을 읽었다면 그보다 뒤에 시작한 두 번째 조회도 이미 처리된 쓰기를 따라야 한다. 재고를 다시 100으로 바꾼 쓰기는 없었다.

CAP의 가용성은 응답 시간의 상한이나 월간 가동률을 뜻하지 않는다. 오류로 거절한 요청은 그 연산의 유효한 결과를 받지 못했다.

### CP 시스템의 동작

정족수(quorum) 기반 시스템에서 합의가 필요한 연산은 필요한 노드에 도달하지 못하면 실패하거나 대기한다. 예를 들어 5개 투표 노드가 2개와 3개로 나뉘면 과반수 쪽이 합의를 계속할 수 있고, 소수 쪽은 같은 보장이 필요한 쓰기·읽기를 계속 처리할 수 없다. 쓰기만 차단한 "읽기 전용" 상태라고 CAP의 선형성이 자동으로 유지되는 것은 아니다.

etcd 3.7에서 과거 리비전을 지정하지 않은 `Range`를 격리된 B에 보냈다고 하자. A·C에서 재고 80 쓰기가 끝난 뒤 조회가 시작됐고 B에는 아직 100이 남아 있다.

- 기본 읽기는 최신 상태를 확인해야 하므로 100을 성공 결과로 반환할 수 없다.
- `serializable=true`를 지정하면 B가 마지막으로 적용한 100을 반환할 수 있다.

여기서 `serializable`은 한 읽기에 사용할 상태를 고른다. SQL의 `SERIALIZABLE`은 [[트랜잭션 격리 수준#서로 다른 행을 바꿔도 깨지는 불변식|여러 거래의 결과가 직렬 실행과 같아야 한다는 조건]]이다.

[[데이터 일관성 모델#정족수(quorum) 기반 조정|정족수가 없을 때 etcd에서 확인한 읽기 결과]]에서는 기본 읽기와 로컬 읽기의 완료 여부를 비교한다.

### AP 시스템의 동작

Dynamo 계열 설계나 CouchDB의 독립 복제본은 통신이 끊긴 양쪽에서 로컬 쓰기를 허용할 수 있다. Cassandra는 요청마다 지정한 일관성 수준에 따라 필요한 복제본 응답 수가 다르다. DynamoDB 글로벌 테이블도 리전 간 최종 일관성(Multi-Region eventual consistency, MREC)과 강한 일관성(Multi-Region strong consistency, MRSC) 중 어느 방식인지 확인한다.

양쪽에서 같은 키를 바꿨다면 복구 후 어떤 값을 남길까? Dynamo의 벡터 시계(vector clock)는 한 버전이 다른 버전을 포함하는지, 동시 변경으로 두 갈래가 생겼는지 구분한다. 장바구니에 어떤 상품을 남길지는 앱의 병합 규칙에 달려 있다.

마지막 쓰기 우선(Last-Write-Wins, LWW)은 한 값을 택한다. 충돌 없는 복제 자료형(Conflict-free Replicated Data Type, CRDT)은 자료형이 정한 방식으로 여러 변경을 합친다.

### PACELC로 확장해서 이해하기

PACELC는 두 상황을 나누어 묻는다. 통신이 단절되면(P) 가용성(A)과 일관성(C) 사이에 어떤 선택을 하는가? 평상시에는(E) 지연(L)을 줄이기 위해 어느 정도의 일관성(C)을 요구하는가?

앞의 값 100을 80으로 바꿀 때 이번에는 A와 B 사이의 통신이 정상이라고 하자. A가 **B에서 새 값을 읽을 수 있게 된 뒤** 쓰기 성공을 응답하면, 쓰기 경로에 B의 확인 시간이 들어간다. A가 먼저 성공을 응답하고 B에 변경을 전파하면, 직후에 B를 읽은 클라이언트가 잠시 100을 볼 수 있다. 이때 최신 값이 필요한 조회를 A로 보내면 지연을 부담하는 위치가 쓰기에서 읽기로 옮겨갈 수 있다.

## 실무 관점

- 관계형 DB도 여러 노드의 응답에 의존하면 단절을 고려한다. PostgreSQL의 기본 스트리밍 복제에서는 승격할 노드를 고르고 이전 쓰기 노드를 차단하는 절차를 별도 설계한다. 동기 복제 설정만으로 서비스 전체의 선형성을 판정할 수 없다.
- **한 노드가 응답하지 않을 때** Cassandra는 [[#Q. Cassandra의 응답 수로 CP·AP를 구분할 수 있을까?|복제본 세 개 중 둘의 응답으로 가능한 요청]]과 세 개 모두 필요한 요청이 갈린다. MongoDB의 세컨더리 읽기를 허용하면 조회 대상은 늘지만 프라이머리가 쓰기를 받는다는 조건은 그대로다.
- 결제 승인에서는 잔액을 확인하고 차감하는 연산이 분리되면 중복 승인이 생길 수 있다. 승인 경로가 정족수를 잃었을 때 기다릴지 거부할지 정하고, 잔액 검사와 차감은 같은 원자적 연산으로 묶는다. 조회수처럼 잠시 이전 값을 보여 줘도 되는 읽기는 가까운 복제본에서 처리할 수 있다.
- 하트비트 만료만으로 통신 단절, 노드 장애, 긴 GC 정지를 구별하기 어렵다. [[#Q. 단절이 200ms 만에 끝났는데 왜 조회는 실패했을까?|호출자가 먼저 기다리기를 멈춘 경우]]에는 원래 요청이 뒤늦게 처리돼 재시도와 겹칠 수 있다. 재시도 전에 원래 요청의 처리 상태를 어떻게 판별할지 정한다.
- Redis Cluster의 장애 조치, Kafka의 `acks`와 `min.insync.replicas`, Elasticsearch의 복제본 설정을 검토할 때는 **쓰기가 언제 성공하고, 그 직후 어느 노드에서 무엇을 읽을 수 있는지**를 따로 확인한다. 예를 들어 브로커의 쓰기 승인은 컨슈머가 그 레코드를 이미 처리했다는 신호가 아니다.

## 심화 Q&A

### Q. CAP의 가용성이 깨지면 모든 요청이 멈출까?
초기값 100인 도식에서 A·C가 과반을 유지하면 쓰기를 계속 승인할 수 있다. B에서 최신 값을 요구한 조회는 기다리거나 거부된다. CAP의 가용성은 장애가 없는 모든 노드에 도착한 요청을 대상으로 하므로, B의 조회 하나라도 유효한 응답을 끝내 받지 못하면 이 보장이 깨진다.

### Q. Cassandra의 응답 수로 CP·AP를 구분할 수 있을까?
**복제본 응답 수만으로 CP·AP를 판정할 수는 없다.** Cassandra의 `QUORUM`과 `ALL`은 필요한 응답 수를 바꾼다. 충돌한 일반 쓰기 중 어느 값이 남는지도 따로 봐야 한다.

Cassandra 5.0.9의 세 노드를 모두 실행하고 복제 계수는 3, 읽기·쓰기 일관성은 `ALL`로 지정했다. 같은 셀에 `USING TIMESTAMP`로 시각을 지정해 두 번 썼다.

1. 수량 100을 시각 T로 쓰고 성공 응답을 기다렸다.
2. 수량 80을 T보다 1µs 작은 시각으로 써서 다시 성공 응답을 받았다.

모든 복제본이 두 번째 쓰기를 확인했지만 조회한 값은 **100**, `writetime(q)`는 **T**였다. 나중에 도착한 80보다 첫 쓰기의 타임스탬프가 컸기 때문이다.

같은 구성에서 한 노드를 중단하자 `QUORUM`으로 보낸 수량 75의 쓰기와 조회는 성공했고 `ALL` 조회는 실패했다. 확인 수는 요청이 **언제 성공할지**를 바꾼다. 현재 값이 예상과 같을 때만 바꾸려면 `IF` 조건을 쓰는 경량 트랜잭션(LWT)의 보장을 따로 본다.

이번에는 Cassandra 5.0.9의 **별도 단일 노드**에서 값이 100일 때만 80으로 바꾼다. 새 연습용 키스페이스를 만들고 `cqlsh`에서 일반 일관성 수준 `QUORUM`과 직렬 일관성 수준 `SERIAL`을 설정한다.

```sql
CREATE KEYSPACE lwt_probe
WITH replication = {
  'class': 'SimpleStrategy', 'replication_factor': 1
};
CREATE TABLE lwt_probe.stock (id int PRIMARY KEY, q int);
INSERT INTO lwt_probe.stock (id, q) VALUES (7, 100);
CONSISTENCY QUORUM;
SERIAL CONSISTENCY SERIAL;
```

같은 `cqlsh` 세션에서 아래 `UPDATE`만 두 번 실행한다.

```sql
UPDATE lwt_probe.stock
SET q = 80
WHERE id = 7 IF q = 100;
```

| 호출 | `[applied]` | 응답의 `q` |
|---|---|---|
| 첫 실행 | `True` | 컬럼 없음 |
| 두 번째 실행 | `False` | `80` |

두 호출 모두 결과 행을 반환했다. 클라이언트는 `[applied]`로 갱신 여부를 판정한다. 두 번째 응답의 `q`는 조건과 비교한 기존 행의 수량이며, 뒤이은 `QUORUM` 조회에서도 `80`을 읽었다.

### Q. 최종 일관성은 복제 지연의 상한도 보장할까?
최종 일관성만으로 수렴 시간의 상한을 정할 수는 없다. 복제 지연의 p99는 [[슬로우 쿼리 분석과 튜닝#Q. 같은 유형의 쿼리에서 P50은 낮고 P99만 높다면?|표본의 99번째 백분위수]]다. 그보다 늦은 변경이 언제 반영될지는 알 수 없다.

상품 설명을 수정한 본인에게만 새 값을 보장하면 되는 요구는 [[데이터 일관성 모델#세션 일관성의 세부 보장|자기 쓰기 읽기(read-your-writes)]]로 다룰 수 있다. 다른 사용자가 어느 복제본에서 읽어도 이전 값을 볼 수 없어야 한다면 이 세션 보장만으로는 부족하다.

Azure Cosmos DB는 strong, bounded staleness, session, consistent prefix, eventual을 제공한다. DynamoDB는 일반 읽기의 eventual·strong 옵션 외에 트랜잭션 읽기 API도 제공한다.

### Q. CAP의 일관성과 트랜잭션 격리는 어떻게 다를까?
CAP의 일관성은 독립된 읽기와 쓰기의 순서를, 격리는 겹쳐 실행한 트랜잭션에서 어떤 값이 보이는지를 다룬다. 재고를 100에서 80으로 한 번만 바꿨다고 하자.

- 선형성을 보장하면 [[#쓰기 응답이 먼저 왔어도 100을 읽을 수 있는가?|쓰기 성공 뒤 시작한 독립된 읽기]]는 **80**을 반환해야 한다.
- 거래 A가 먼저 100을 읽고 B가 80을 커밋했다면 어떨까? MySQL 8.4.13 InnoDB와 PostgreSQL 19의 [[트랜잭션 격리 수준#Q. `REPEATABLE READ`에서 일반 조회와 잠금 조회는 같은 값을 읽을까?|반복 읽기 실험]]에서는 A가 다시 일반 조회를 해도 기존 스냅샷의 **100**을 읽었다.

[[ACID]]의 일관성은 거래 뒤에도 재고가 음수가 되지 않는 등 업무 규칙을 지켰는지 묻는다.

여러 노드의 변경을 함께 커밋하는 2단계 커밋(2PC)은 통신 단절 중 결정을 기다려야 할 수 있다. 2PC가 정하는 범위는 원자적 커밋이다. 격리 수준과 선형성은 따로 확인한다.

### Q. 결제 승인과 알림 목록은 단절 때 같은 응답 정책을 써야 할까?
한 서비스에서도 업무에 따라 응답 정책을 달리할 수 있다. 승인 조건을 확인할 수 없으면 결제는 보류하거나 거부한다. 알림 목록은 로컬 복제본에 마지막으로 반영된 항목까지 보여 줄 수 있다.

동기·비동기 복제는 변경을 전파하는 방식이다. CAP에서 일관성과 가용성을 판단하려면 **단절 중 어느 노드에 쓰고 어떤 값을 읽도록 허용하는지** 살핀다.

### Q. 단절이 200ms 만에 끝났는데 왜 조회는 실패했을까?
단절과 동시에 조회를 시작해 호출자가 100ms만 기다리면 연결이 복구되기 전에 시간 초과로 끝난다. 서버는 200ms 뒤 최신 값을 확인해 응답할 수도 있다. CAP의 가용성에는 호출자가 정한 100ms 같은 마감이 없다.

문제는 요청을 받은 시점에는 단절이 200ms 뒤 끝날지 계속될지 알 수 없다는 점이다. 서비스는 업무별 마감과 재시도 조건을 따로 정하고, 성공 응답 없이 끝난 쓰기는 결과 조회나 멱등성 키로 처리 여부를 확인한다.

## 관련 개념
- [데이터 일관성 모델](../../시스템%20설계/대규모%20트래픽%20설계/데이터%20일관성%20모델.md)
- [리플리케이션](리플리케이션.md)
- [읽기와 쓰기 분리](../운영/읽기와%20쓰기%20분리.md)
- [트랜잭션 격리 수준](../트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md)

## 참고 자료

### 통신 단절과 응답 조건

- [Gilbert & Lynch CAP proof](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer6.pdf) — Brewer의 2000년 추측을 Gilbert와 Lynch가 형식화한 C·A의 정의와 비동기 네트워크에서의 불가능성.
- [etcd 3.7 API Guarantees](https://etcd.io/docs/v3.7/learning/api_guarantees/) · [Range 요청](https://etcd.io/docs/v3.7/learning/api/#range) — 기본 선형화 읽기, 리비전 선택과 `serializable` 로컬 읽기의 범위.
- [PostgreSQL 18 Standby](https://www.postgresql.org/docs/18/warm-standby.html) — 동기 복제·자동 failover 범위.
- [Amazon Dynamo 원 논문](https://www.amazon.science/publications/dynamo-amazons-highly-available-key-value-store) — §4.4 벡터 시계의 인과관계 판별과 애플리케이션의 버전 병합.
- [CRDT 소개](https://crdt.tech/) — 자료형이 정의하는 동시 변경 병합 규칙.

### 평상시 지연과 읽기 일관성

- [Daniel Abadi, Consistency Tradeoffs in Modern Distributed Database System Design](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) — 정상 통신 중 비동기 전파, 읽기 경로 선택, 지연과 일관성의 관계.
- [Daniel Abadi — PACELC](https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html) — 원 제안자의 평상시 지연/일관성 논의.
- [DynamoDB 글로벌 테이블](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html) · [DynamoDB Read Consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) — 글로벌 테이블의 리전 간 일관성 모드(MREC·MRSC)와 읽기 대상별 보장.
- [Cosmos DB Consistency](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) — 5개 읽기 일관성 수준.

### Cassandra의 정족수와 조건부 쓰기

- [Cassandra 5.0.9 Dynamo Architecture](https://cassandra.apache.org/doc/5.0.9/cassandra/architecture/dynamo.html) — 셀 타임스탬프의 충돌 해결과 복제 계수에 따라 달라지는 읽기·쓰기 정족수.
- [Cassandra 5.0.9 CQL DDL](https://cassandra.apache.org/doc/5.0.9/cassandra/developing/cql/ddl.html) · [cqlsh](https://cassandra.apache.org/doc/5.0.9/cassandra/managing/tools/cqlsh.html#serial-consistency) — 단일 노드 실습의 복제 계수와 조건부 갱신의 직렬 일관성 설정.
- [Cassandra 5.0.9 Guarantees](https://cassandra.apache.org/doc/5.0.9/cassandra/architecture/guarantees.html) · [CQL 데이터 조작](https://cassandra.apache.org/doc/5.0.9/cassandra/developing/cql/dml.html) — 확인 수와 셀 타임스탬프, `USING TIMESTAMP`와 LWT 조건부 갱신.
- [Cassandra 5.0.9 조건부 쓰기 응답](https://github.com/apache/cassandra/blob/b5f2a54210d541339c2e7c17a794195cac0e67c2/src/java/org/apache/cassandra/cql3/statements/ModificationStatement.java#L605-L667) — `[applied]`와 조건 불충족 시 반환하는 컬럼.
