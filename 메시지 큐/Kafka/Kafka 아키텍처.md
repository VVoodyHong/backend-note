---
category: "메시지 큐/Kafka"
tags: ["messaging", "kafka", "아키텍처", "broker", "kraft"]
aliases: ["KRaft"]
updated: 2026-12-20
---

# Kafka 아키텍처

## 핵심 정의
Apache Kafka는 여러 소비자(consumer)가 같은 이벤트를 각자의 위치에서 읽는 발행·구독(pub-sub) 시스템이다. 생산자(producer)는 주문처럼 주제별로 구분한 토픽(topic)에 이벤트를 보낸다.

토픽은 끝에 새 기록을 붙이는 로그 하나 이상으로 나뉜다. 이 단위를 **파티션**(partition)이라고 한다. Kafka는 서버 역할을 하는 브로커(broker) 여러 대에 파티션을 나눠 저장과 읽기 부하를 분산한다. 이런 저장 구조를 분산 커밋 로그(distributed commit log)라고 부른다.

## 동작 원리 / 구조

### 메시지 흐름

파티션 0의 사본(replica)이 두 브로커에 하나씩 있다고 하자. 생산자는 쓰기를 맡은 리더(leader)에 주문 A를 보낸다. 팔로워(follower)는 리더에 조회(fetch)를 요청해 자신의 사본에 주문 A를 기록한다. [[#Q. 브로커 간 복제(replication)와 컨슈머의 읽기는 같은 방식인가?|소비자도 별도로 조회한다]]. 그림의 화살표는 주문 A가 이동하는 방향이다.

```mermaid
flowchart TD
    accTitle: Kafka 파티션 0의 주문을 복제하는 팔로워와 읽는 소비자
    accDescr: 생산자가 주문 A를 파티션 0 리더에 보낸다. 팔로워는 리더에서 기록을 가져와 복제하고, 이 예의 소비자는 리더에서 주문을 가져와 처리한다.
    P["생산자"] -->|주문 A| L["파티션 0 리더"]
    L -->|복제 요청에 주문 A 반환| F["팔로워"]
    L -->|읽기 요청에 주문 A 반환| C["컨슈머"]
```

- **주문 A는 왜 0번으로 갈까?** 그림에서는 생산자가 0번을 지정했다. 번호를 생략하면 파티셔너(partitioner)가 고른다. Kafka 4.4 기본 설정에서는 키가 있으면 직렬화한 키를 해시한다. 키가 없으면 한동안 같은 파티션에 묶어 보내다가 다른 파티션을 고를 수 있다. `RoundRobinPartitioner`를 설정하면 키에 관계없이 파티션을 돌아가며 고른다.
- **주문 A는 어디에 남는가?** 각 파티션은 오프셋(offset)이 붙은 순서형 로그다. 브로커는 로그를 디스크의 세그먼트(segment) 파일에 나눠 저장하며 순차 I/O와 페이지 캐시를 활용한다.
- **다시 시작할 때는 어디서 읽을까?** 일반 컨슈머 그룹(consumer group)은 파티션을 나눠 읽고 파티션마다 다음 읽기 위치를 커밋한다. 0·1을 처리하고 2를 커밋했다면 새 소비자는 2부터 이어 읽는다. 컴팩션으로 그 위치가 비어 있으면 다음에 남은 레코드로 진행한다. [[Kafka 로그 보존과 컴팩션#컴팩션과 오프셋]]

#### 같은 키인데 두 파티션에 기록되는 경우

Kafka 4.4.0에서 빈 토픽에 파티션 3개를 만들고 Java 생산자로 같은 문자열 키 `order-8`을 보냈다. A에는 0번을 명시하고 B에는 번호를 지정하지 않았다. 멱등성과 재시도는 끄고 두 번씩 보냈다.

| 보낸 값과 설정 | 생산자가 받은 위치 | 소비자가 읽은 위치 |
|---|---|---|
| A · `acks=all` | 0번 · 0 | 0번 · 0 |
| B · `acks=all` | 2번 · 0 | 2번 · 0 |
| A · `acks=0` | 0번 · −1 | 0번 · 1 |
| B · `acks=0` | 2번 · −1 | 2번 · 1 |

앞 숫자는 파티션, 뒤 숫자는 오프셋이다. A와 B의 키는 같아도 **명시한 번호가 해시 계산보다 우선**했다. 별개 파티션의 오프셋 0 두 개로 A와 B의 선후를 정할 수 없다.

`acks=0`일 때 `send().get()`은 브로커의 확인을 기다리지 않는다. `RecordMetadata.hasOffset()`은 `false`, `offset()`은 −1이었다. 이 실행에서는 두 건 모두 나중에 읽혔지만 생산자가 받은 값만으로 기록 여부를 판정할 수 없다.

### 리더가 멈추면 누가 이어받을까?

리더와 충분히 동기화된 사본을 **ISR**(In-Sync Replicas)이라고 한다. 컨트롤러(controller)는 브로커 장애를 감지하고 ISR에서 다음 리더를 고른다. ELR(Eligible Leader Replicas)을 켜면 ISR이 비었을 때도 안전하게 리더를 맡을 수 있는 후보를 따로 추적한다.

KRaft(Kafka Raft)에서 컨트롤러들은 과반수(정족수, quorum)의 합의로 파티션별 리더 같은 클러스터 메타데이터를 관리한다.

### 시작 주소와 메시지를 쓸 리더 주소

클라이언트는 `bootstrap.servers`의 주소로 처음 연결해 클러스터 메타데이터를 받는다. 브로커가 실제로 듣는 주소는 `listeners`, 클라이언트에 알려 줄 주소는 `advertised.listeners`에 지정한다. 주문 생산자는 메타데이터에서 주문 파티션의 리더를 찾아 그 주소로 쓴다.

```mermaid
sequenceDiagram
    accTitle: 카프카 메타데이터 조회 뒤 주문을 쓰는 주소
    accDescr: 생산자가 시작 주소에 연결해 주문 파티션 0의 리더 주소를 받는다. 그 주소는 시작 주소와 같을 수도 다를 수도 있다. 주문을 기록하려면 리더 주소에 연결할 수 있어야 한다.
    participant P as 생산자
    participant B as 시작 주소
    participant L as 리더 주소
    P->>B: 주문 토픽 메타데이터 요청
    B-->>P: 파티션 0의 리더 주소
    P->>L: 주문 42 기록 요청
```

Kafka 4.4.0의 같은 브로커에 두 리스너를 두고 주문 42를 보냈다. 왼쪽 두 열은 시험에서 사용한 로컬 접속 포트다.

| 초기 접속 | 메타데이터의 리더 | 기록을 요청한 결과 |
|---|---|---|
| 51021 | 51018 · 연결 불가 | 3초 대기 안에 확인 응답 없음 |
| 51019 | 51019 · 연결 가능 | 파티션 0, 오프셋 0 확인 |

두 경우 모두 처음 접속해 리더 정보를 받았다. 컨테이너나 사설망을 거치면 클라이언트가 사용하는 네트워크에서 시작 주소와 광고된 리더의 이름·포트를 각각 확인한다. 초기 접속이 성공했다면 메타데이터에 표시된 주소부터 비교할 수 있다.

### KRaft 이전/이후 비교
ZooKeeper 모드는 Kafka 3.x까지 쓸 수 있었다. KRaft는 2.8에서 먼저 제공됐고 3.3부터 운영 환경을 지원한다. 2025년 3월에 출시한 Kafka 4.0부터는 KRaft만 쓴다.

| 구분 | ZooKeeper | KRaft |
|---|---|---|
| 메타데이터 저장 | 외부 ZooKeeper 앙상블 | Kafka controller 역할의 쿼럼(Raft 로그) |
| 운영 복잡도 | 별도 클러스터 운영 필요 | ZooKeeper 제거, 운영에서는 controller와 broker 프로세스 분리 권장 |
| 컨트롤러 전환 | ZooKeeper 기반 선출·상태 로드 | 메타데이터 로그 복제본을 가진 컨트롤러 선출 |

### 장애 도메인과 순차 재시작

KRaft 컨트롤러는 클러스터 메타데이터에 대해 합의한다. 파티션 데이터는 그 파티션에 배정한 복제본에 쓴다. 컨트롤러가 3대여도 파티션 복제본은 1개일 수 있다. 가용 영역을 `broker.rack`으로 표시했다면 실제 복제본 위치와 컨트롤러 위치를 각각 확인한다.

복제 계수(replication factor, RF) 3, `min.insync.replicas=2`, `acks=all`인 파티션을 보자. 처음에는 세 복제본이 모두 ISR에 있다.

1. 한 대가 내려가면 ISR 2개로도 쓰기가 가능하다.
2. 그 브로커가 다시 떠도 복제를 따라잡을 때까지 ISR은 2개일 수 있다. 이때 다른 한 대를 내리면 1개만 남아 새 쓰기를 승인할 수 없다.
3. 순차 재시작에서는 앞선 브로커가 해당 파티션들의 ISR에 복귀했는지 확인한 뒤 다음 브로커를 내린다. 컨트롤러의 과반수도 유지한다.

`controlled.shutdown.enable=true`로 정상 종료하면 리더 이동과 재시작 시 로그 복구 비용을 줄일 수 있다. 그래도 살아 있는 다른 복제본이 없으면 종료한 브로커가 맡던 파티션에는 리더를 넘겨줄 곳이 없다. 재시작 후에는 ISR이 복구됐는지, 각 파티션의 리더가 선호 리더로 돌아왔는지 확인한다. 브로커별 리더 부하도 함께 본다.

## 실무 관점
- Kafka 3.x의 ZooKeeper 클러스터는 먼저 3.x에서 KRaft로 전환한 뒤 4.0으로 올린다.
- 일반 컨슈머 그룹에서 소비자를 더 늘릴 때는 각 소비자가 맡은 파티션 수를 본다. 같은 토픽의 파티션 수는 늘릴 수만 있고 줄이려면 새 토픽으로 옮겨야 한다. 증설 전에 [[#Q. 파티션을 늘리면 왜 메시지 순서가 깨질 수 있는가?|같은 키의 배정이 바뀌는지]] 확인한다.
- 복제 계수는 장애 도메인과 비용을 고려해 정한다. `min.insync.replicas`와 생산자의 `acks`를 함께 보고 몇 대가 남았을 때 쓰기를 승인할지 확인한다.
- 기존 클러스터에서는 업그레이드 버전과 ELR 기능의 활성화 상태를 함께 확인한다. [[#같은 최소 ISR을 설정해도 결과가 달라지는 경우|생산자 응답과 소비자에게 보이는 위치]]는 다를 수 있다.
- Kafka 4.4의 ELR 활성 구성에서는 `min.insync.replicas`를 개별 브로커에 동적으로 지정하는 방식이 지원되지 않는다. 클러스터 수준 또는 토픽 설정을 확인한다. 클러스터 수준 값을 같은 값으로 다시 적용해도 기존 ELR 상태가 비워지므로 운영 중 설정 재적용도 변경 작업으로 다룬다.
- **복제본이 부족해도 발행할 수 있는가?** Kafka 4.4.0에서 [[#장애 도메인과 순차 재시작|복제본 3개, 최소 ISR 2개]]인 주문 파티션 하나에 `acks=all`로 보냈다. 팔로워를 한 대씩 중지하고 리더와 컨트롤러는 유지했다.
  - ISR이 2개로 줄자 리더의 `UnderReplicatedPartitions`가 1로 늘었다. 최소 개수와 같은 파티션을 세는 `AtMinIsrPartitionCount`도 1이었고 발행은 성공했다.
  - ISR이 1개로 줄어도 `UnderReplicatedPartitions`는 여전히 1이었다. 이번에는 `UnderMinIsrPartitionCount`가 1이 됐고 재시도를 끈 생산자는 `NotEnoughReplicasException`을 받았다.
  - 두 경우 모두 컨트롤러의 `OfflinePartitionsCount`는 0이었다. 이 값은 리더가 없는 파티션을 세며 내부 토픽은 제외한다.
- 컨트롤러가 3대면 과반수는 2대, 4대면 3대다. 두 구성 모두 1대까지 장애를 견딘다. 2대의 장애를 견디려면 5대가 필요하다.

## 심화 Q&A

### Q. 파티션의 리더가 멈추면 생산자와 소비자는 어떻게 대응하나?

리더가 바뀌는 동안 `NOT_LEADER_OR_FOLLOWER` 등의 오류가 오면 클라이언트는 메타데이터를 갱신하고 새 리더로 재시도한다.

Kafka 4.0에서 도입한 ELR은 4.1부터 새 클러스터에서 기본으로 켜진다. 안전한 후보가 없어도 `unclean.leader.election.enable=true`이면 뒤처진 복제본이 리더가 될 수 있다. 데이터 유실을 피하려면 기본값 `false`를 유지한다.

### Q. 컨트롤러 4대 중 2대가 멈추면 어떤 작업이 막히나?

남은 2대로는 과반수를 채울 수 없어 새 리더 선출, 토픽 생성, 파티션 재할당처럼 메타데이터를 바꿔야 하는 작업이 멈춘다. 기존 리더와 복제본이 정상인 파티션은 이미 확정된 메타데이터로 읽기와 쓰기를 이어 갈 수 있다.

### Q. 파티션을 늘리면 왜 메시지 순서가 깨질 수 있는가?
파티션을 늘리면 같은 주문 키도 다른 파티션으로 갈 수 있다. Kafka가 기록 순서를 보장하는 범위는 파티션 하나다. [[파티션과 컨슈머 그룹#Q. 파티션 수를 3에서 6으로 늘리면 기존 키 기반 라우팅은 어떻게 되나?|주문 8의 결제가 생성보다 먼저 처리될 수 있는 이유]]를 보면 두 파티션의 오프셋이 모두 0이었다.

### Q. `acks=all`이면 데이터 유실이 전혀 없다고 볼 수 있나?
`acks=all`로 승인을 받아도 저장 장치가 동시에 손상되면 데이터가 사라질 수 있다. 조건을 만족하는 현재 ISR의 확인을 기다리므로 승인 시점의 복제본 수를 확인한다. 복제 계수가 3인 파티션에서 ISR과 `min.insync.replicas`를 바꿔 보자.

| 현재 ISR | 최소 수 | 발행 결과 |
|---|---:|---|
| 리더 + 팔로워 2대 | 2 | 현재 ISR 3대 모두의 복제를 기다린다. |
| 리더만 | 2 | 수가 부족해 승인을 받을 수 없다. |
| 리더만 | 1 | 리더 한 대로 승인할 수 있다. |

첫 행은 복제 중 ISR 멤버가 바뀌지 않는 경우다. 발행 확인(ACK)을 받았어도 각 디스크의 `fsync`가 끝났다는 보장은 없다.

#### 같은 최소 ISR을 설정해도 결과가 달라지는 경우

처음부터 복제본을 한 개만 배치한 경우와 두 개 중 하나가 멈춘 경우를 비교한다. 두 파티션 모두 **동기화된 복제본**(ISR)은 리더 한 대뿐이다.

Kafka 4.4.0에서 [[#리더가 멈추면 누가 이어받을까?|ISR 밖의 리더 후보를 추적하는 ELR]]을 켜고 빈 파티션 둘에 `min.insync.replicas=2`를 설정했다. 두 번째 파티션에서는 팔로워를 중지했다.

각각 주문 A는 `acks=1`, 다음 주문 B는 `acks=all`로 보냈다. 생산자의 멱등성과 재시도는 껐다.

| 배치된 복제본 수 | A 응답 | B 응답 | 소비자가 읽은 주문 |
|---|---|---|---|
| 1개 | 성공 | 성공 | A·B |
| 2개 중 1개 중지 | 성공 | 복제본 부족 | 없음 |

리더는 **설정한 최소 수와 배치된 복제본 수 중 작은 값**을 적용한다. 첫 파티션은 1대만으로 조건을 채운다. 두 번째 파티션은 여전히 2대가 필요해 B는 `NotEnoughReplicasException`으로 거부됐다.

두 번째 파티션에서 A의 응답에는 오프셋 0이 담겼지만 [[컨슈머 랙과 백프레셔#같은 파티션에서 지표의 끝 위치가 달라지는 경우|복제가 끝난 범위의 경계]]를 나타내는 하이 워터마크(High Watermark, HW)는 0이었다. `read_uncommitted` 소비자가 `endOffsets()`로 확인한 값이다. 팔로워가 복귀해 A를 복제하자 상한이 1이 되었고 오프셋 0의 A만 읽혔다.

### Q. 브로커 간 복제(replication)와 컨슈머의 읽기는 같은 방식인가?
둘 다 `fetch`로 데이터를 가져온다. 팔로워는 파티션 사본을 갱신한다. 소비자는 읽은 데이터를 애플리케이션에 넘기고, 일반 그룹은 오프셋을 커밋해 재시작 위치를 저장한다. 소비자가 읽어도 ISR 수는 늘지 않는다.

기본 읽기는 리더로 향한다. `replica.selector.class`로 서버 위치를 고려한 읽기(rack-aware follower fetching)를 구성하면 가까운 복제본에서 읽을 수 있다. 클라이언트 `client.rack`과 브로커 `broker.rack` 등도 함께 설정한다.

## 관련 개념
- [파티션과 컨슈머 그룹](파티션과%20컨슈머%20그룹.md)
- [오프셋 관리와 정확히 한 번 처리](오프셋%20관리와%20정확히%20한%20번%20처리.md)

## 참고 자료

- [Kafka Design](https://kafka.apache.org/44/design/design/) — Kafka 4.4, 로그·복제·ACK·follower fetching.
- [Kafka 4.4 ProducerRecord](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/producer/ProducerRecord.html) · [RecordMetadata](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/producer/RecordMetadata.html) — 파티션 지정과 키 선택 순서, 확인 응답을 기다리지 않을 때의 오프셋.
- [Kafka 4.4 Producer Configs](https://kafka.apache.org/44/configuration/producer-configs/) · [Broker Configs](https://kafka.apache.org/44/configuration/broker-configs/#advertised.listeners) — 파티셔너, `acks`, 시작 주소와 브로커가 알려 주는 접속 주소.
- [Kafka 4.4 Topic Configs](https://kafka.apache.org/44/configuration/topic-configs/#min.insync.replicas) · [4.4.0의 최소 ISR 계산](https://github.com/apache/kafka/blob/4.4.0/core/src/main/scala/kafka/cluster/Partition.scala#L237-L248) · [쓰기 직전 검사](https://github.com/apache/kafka/blob/4.4.0/core/src/main/scala/kafka/cluster/Partition.scala#L1228-L1243) · [HW 진행 조건](https://github.com/apache/kafka/blob/4.4.0/core/src/main/scala/kafka/cluster/Partition.scala#L1010-L1014) — 설정한 최소 수와 배치된 복제본 수의 관계, ISR 부족 시 `acks=all` 쓰기 거부와 HW 정지.
- [KafkaConsumer 4.4](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html#endOffsets(java.util.Collection)) — `read_uncommitted`의 끝 오프셋과 HW.
- [Eligible Leader Replicas](https://kafka.apache.org/44/operations/eligible-leader-replicas/) — 4.0 도입·4.1 신규 기본 활성화, ISR 밖 리더 후보, 4.4 문서의 HW와 최소 ISR 설정 범위.
- [KRaft Operations](https://kafka.apache.org/44/operations/kraft/) — Kafka 4.4: controller 역할 분리·과반수·쿼럼·마이그레이션, 데이터 복제와의 구분.
- [Kafka 4.4 Basic Operations](https://kafka.apache.org/44/operations/basic-kafka-operations/) — 랙별 복제본 배치, graceful shutdown, 재시작 후 리더 분포.
- [Kafka 4.4 Monitoring](https://kafka.apache.org/44/operations/monitoring/) — 전체 복제본·최소 ISR과 비교하는 세 지표, 컨트롤러의 `OfflinePartitionsCount` 관측 범위.
