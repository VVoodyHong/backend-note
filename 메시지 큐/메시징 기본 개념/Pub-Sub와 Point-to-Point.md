---
category: "메시지 큐/메시징 기본 개념"
tags: ["messaging", "메시지큐", "pubsub", "kafka", "rabbitmq"]
updated: 2026-12-01
---

# Pub-Sub와 Point-to-Point

## 핵심 정의
주문 영수증 발송을 워커 세 대 중 하나가 맡는다면 Point-to-Point(P2P)다. 한 논리적 작업을 소비자들이 나눠 처리한다. 워커가 처리 도중 멈추면 같은 메시지가 다른 워커에게 다시 전달될 수 있다.

주문 생성 사실을 배송과 분석이 **각자** 받아야 한다면 발행·구독(Publish-Subscribe, Pub-Sub)이다. 각 서비스가 독립된 논리적 구독을 갖고, 한 서비스 안에서는 다시 여러 워커가 자기 몫을 분담할 수 있다.

두 모델은 메시징 시스템의 근본적인 라우팅 방식 차이이며, 실제로는 브로커(broker)가 제공하는 토폴로지 요소(exchange, topic, consumer group 등)를 어떻게 구성하느냐에 따라 하나의 시스템에서 두 패턴을 모두 구현할 수 있다.

## 동작 원리 / 구조

### RabbitMQ에서 구독을 나누는 단위는 큐
같은 큐의 워커는 작업을 나눠 받는다. 생산자는 기본 익스체인지에서 큐 이름을 지정하거나, 별도 익스체인지와 바인딩으로 그 큐에 전달할 수 있다. 어느 워커가 다음 작업을 받는지는 소비자 우선순위와 prefetch 여유에도 달려 있다. [[Competing Consumers 패턴]]

배송과 분석이 주문을 각각 받아야 한다면 서비스당 큐 하나를 두고 같은 익스체인지에 연결한다. fanout은 바인딩한 큐마다, topic은 키가 맞는 큐마다 전달한다. 일시적인 구독에만 쓰는 익명 exclusive 큐는 연결이 종료되면 사라진다. 실례는 [[Exchange와 Queue 바인딩#익스체인지 타입별 라우팅 규칙|주문·감사 큐 바인딩]]에서 비교한다.

```text
P2P · 공유 큐 하나
발행자 → 익스체인지 → 공유 큐
공유 큐 → 소비자 A 또는 B 한 곳에 전달

Pub-Sub · 두 큐가 바인딩됨
발행자 → fanout 익스체인지
          ├─ 큐 A → 소비자 A
          └─ 큐 B → 소비자 B
```

### Kafka에서 구독을 나누는 단위는 컨슈머 그룹
Kafka는 토픽(topic)에 파티션(partition) 단위로 메시지를 저장하고, consumer group이라는 개념으로 두 모델을 동시에 지원한다.
- 같은 consumer group에 속한 consumer들은 파티션을 나눠 가지므로, 그룹 내에서는 P2P처럼 동작한다(한 파티션의 메시지는 그룹 내 한 consumer만 소비).
- 서로 다른 consumer group은 동일 토픽을 각자의 시작 오프셋과 보존 범위 내에서 독립적으로 읽으므로, 그룹 간에는 Pub-Sub처럼 동작한다.

`order-events`의 파티션 0에 주문 A가 기록됐다.

| 그룹 안의 담당자 | 주문 A를 받아 하는 일 |
|---|---|
| `billing`의 C1 | 청구 처리 |
| `shipping`의 S1 | 배송 처리 |

두 그룹은 같은 주문 A를 각자 소비한다. 일반 그룹의 파티션 0을 C1이 맡은 동안, 같은 billing 그룹의 C2에는 A가 별도로 배달되지 않는다. 파티션 1을 C2에 배정할 수 있고, C1이 커밋 전에 중단되면 새 담당자가 A를 다시 읽을 수 있다.

## 실무 관점
- 작업 분산(이미지 리사이즈, 이메일 발송 등 동일한 처리를 여러 워커가 나눠 하는 경우)에는 P2P가 적합하다. 처리량을 늘리려면 처리 병목과 파티션·큐·다운스트림 한도 내에서 워커를 늘린다.
- 이벤트 브로드캐스트(주문 생성 이벤트를 결제, 배송, 알림 서비스가 각각 알아야 하는 경우)에는 Pub-Sub이 적합하다. 서비스 간 결합도를 낮추는 이벤트 기반 아키텍처(event-driven architecture)의 기본 패턴이다.
- 배송 워커 둘이 일을 나누려면 같은 Kafka `group.id`를 쓴다. 서로 다른 그룹으로 등록하면 두 그룹 모두 같은 배송 이벤트를 읽는다. 일반 그룹은 파티션 수를 넘는 워커가 유휴 상태가 된다. Kafka 4.2+ Share Groups는 한 파티션도 여러 워커가 나눠 읽는다.
- RabbitMQ에서 Pub-Sub을 쓸 때 consumer가 재시작되면 exclusive 큐가 삭제되어 그 사이 발행된 메시지를 놓칠 수 있다. 재시작 중에도 메시지를 보존해야 하면 durable하고 이름이 고정된 큐 + 명시적 바인딩을 쓰거나, Kafka처럼 로그 기반(log-based) 시스템으로 옮겨야 한다.
- 튜닝 포인트: Kafka는 파티션 수와 consumer group 설계, RabbitMQ는 exchange 타입(direct/fanout/topic/headers) 선택과 큐의 durable/exclusive 속성이 핵심 설계 지점이다.

## 심화 Q&A

### Q. Kafka에서 같은 토픽을 여러 consumer group이 구독할 때와 RabbitMQ에서 fanout exchange로 여러 큐에 브로드캐스트할 때, 저장 구조 차이 때문에 생기는 실무 차이는?
Kafka는 로그를 일정 기간(retention) 보관하고 각 consumer group이 자신의 오프셋(offset)만 관리하므로, 늦게 붙은 consumer group도 처음부터(또는 원하는 시점부터) 다시 읽을 수 있다. RabbitMQ 일반 큐에서는 발행 시 매칭된 큐에 저장되고 ACK 후 제거된다. 소비자가 당시 오프라인이어도 큐·바인딩과 메시지가 유지되면 나중에 받을 수 있다. 당시 구독 큐가 없었다면 과거 메시지를 받을 수 없다(Streams는 별도 모델). 즉 Kafka는 "재생(replay) 가능한 Pub-Sub", RabbitMQ 기본 큐는 "일회성 Pub-Sub"에 가깝다.

### Q. 한 consumer group 안에서 특정 consumer가 느리게 처리하면 전체 P2P 파이프라인에 어떤 영향이 있는가?
Kafka는 파티션 단위로 consumer를 배정하므로, 느린 consumer가 담당한 파티션의 컨슈머 랙(consumer lag)만 커지고 독립적인 다른 소비자의 파티션은 직접 영향이 적지만 같은 소비자의 다른 파티션·공유 DB·스레드 자원은 함께 지연될 수 있다. 다만 해당 consumer가 max.poll.interval.ms를 넘기면 그룹에서 제외되고 리밸런싱(rebalancing)이 발생해 순간적으로 전체 그룹의 처리가 멈출 수 있다. RabbitMQ Work Queue는 prefetch(QoS) 설정이 낮으면 느린 consumer가 메시지를 쌓아두지 않고 ack 전까지 새 메시지를 받지 않아, 자연스럽게 다른 consumer로 부하가 분산된다.

### Q. Pub-Sub 구조에서 특정 구독자 하나가 장애로 오래 다운되면 메시지 유실 위험이 있는가?
Kafka에서 소비 위치를 이어가려면 토픽에 원래 레코드가 있고 커밋한 오프셋도 남아 있어야 한다. Kafka 4.4의 일반 구독 그룹은 멤버가 없는 상태가 `offsets.retention.minutes` 이상 계속되면 커밋 오프셋이 만료될 수 있다. 토픽 보존 기간을 늘려도 오프셋은 별도로 만료되므로, 저장 위치가 사라지면 `auto.offset.reset` 정책에 따라 다시 시작하거나 오류로 처리한다. 복구가 필요한 구독은 두 보존 기간과 초기 위치 정책을 함께 정한다.

RabbitMQ에서 구독자 중단 중에도 메시지를 쌓으려면 큐와 바인딩이 발행 전에 존재하고 계속 유지되어야 한다. 브로커 재시작까지 견디려면 durable 큐와 영속 메시지(persistent message)를 사용한다. exclusive 큐는 소유 연결 종료 시 삭제되고, auto-delete 큐는 한 번 소비자가 붙은 뒤 마지막 소비자가 없어지면 삭제된다. 대기 메시지를 보존할 구독 큐에는 이 두 속성을 적용하지 않는다.

### Q. P2P인데도 메시지 순서를 보장해야 하는 요구사항이 있다면 어떻게 설계하는가?
Kafka의 일반 컨슈머 그룹에서는 한 시점에 파티션 하나를 한 멤버가 맡는다. 같은 주문 ID가 같은 파티션으로 가려면 키 직렬화·파티셔너·파티션 수가 일관돼야 한다. 여기서 확보한 순서는 **로그의 오프셋 순서**다. 같은 키의 레코드를 병렬 워커에 넘기면 업무 완료 순서는 뒤집힐 수 있다. RabbitMQ에서 한 큐를 한 소비자가 순차 처리해도 재전달·메시지 우선순위·여러 발행 채널의 합류는 따로 고려한다. [[멱등성과 메시지 순서 보장]]

### Q. Pub-Sub과 P2P 중 어느 쪽이 "적어도 한 번(at-least-once)" 전달을 더 보장하기 쉬운가?
모델 자체보다는 내구성·복제·보존 정책과 처리 후 ACK 방식에 달려 있다. 두 모델 모두 consumer가 처리를 끝낸 뒤 명시적으로 ack하고, ack 전에 장애가 나면 재전달(redelivery)되도록 구성하면 at-least-once가 된다. 다만 Pub-Sub은 여러 구독자가 각자 독립적으로 ack 상태를 관리해야 하므로 구현이 더 복잡하고, 한 구독자의 재처리가 다른 구독자에 영향을 주지 않도록 격리해야 한다.

## 관련 개념
- [멱등성과 메시지 순서 보장](멱등성과%20메시지%20순서%20보장.md)
- [파티션과 컨슈머 그룹](../Kafka/파티션과%20컨슈머%20그룹.md)
- [메시지 큐 선택 기준](../메시지%20큐%20운영/메시지%20큐%20선택%20기준.md)

## 참고 자료

- [KafkaConsumer API](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) — Kafka 4.3, 논리 구독·파티션 소유권·재처리.
- [KafkaShareConsumer API](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaShareConsumer.html) — Kafka 4.3, 공유 소비 모델.
- [Kafka 4.4 Broker Configs](https://kafka.apache.org/44/configuration/broker-configs/#offsets.retention.minutes) · [Consumer Configs](https://kafka.apache.org/44/configuration/consumer-configs/#auto.offset.reset) — 그룹 오프셋 보존과 저장 위치가 없을 때의 복구 정책.
- [RabbitMQ Exchanges](https://www.rabbitmq.com/docs/exchanges) — RabbitMQ 4.3, fanout/topic 라우팅.
- [RabbitMQ Queues](https://www.rabbitmq.com/docs/queues) — RabbitMQ 4.3, exclusive/auto-delete·순서.
- [RabbitMQ ACK and Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.3, prefetch·처리 후 ACK·재전달.
