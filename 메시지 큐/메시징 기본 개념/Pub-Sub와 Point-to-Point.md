---
category: "메시지 큐/메시징 기본 개념"
tags: ["messaging", "메시지큐", "pubsub", "kafka", "rabbitmq"]
aliases: ["Publish-Subscribe"]
updated: 2026-12-20
---

# Pub-Sub와 Point-to-Point

## 핵심 정의
영수증을 발송하는 프로그램(워커, worker) 세 개 중 하나가 주문 A를 맡는다. 이렇게 한 작업을 한 소비자에게 전달하는 방식이 **Point-to-Point**(P2P)다. 처리 중 워커가 멈추면 다른 워커가 같은 메시지를 다시 받을 수 있다.

배송과 분석이 주문 A의 생성 사실을 **각자** 받아야 한다면 발행·구독(Publish-Subscribe, Pub-Sub)을 쓴다. 두 서비스는 독립적으로 구독하고 각 서비스 안에서는 워커들이 일을 나눌 수 있다.

먼저 **독립적으로 받을 서비스 수**, 그다음에 **서비스 안에서 일을 나눌 워커 수**를 정한다.

## 동작 원리 / 구조

### RabbitMQ에서 구독을 나누는 단위는 큐

RabbitMQ에서는 익스체인지(exchange)가 메시지를 보낼 큐를 고른다. 이때 쓰는 연결 규칙이 바인딩(binding)이다. 주문 A를 한 번 발행하면 어디로 갈까?

```text
P2P · 공유 큐 하나
익스체인지
└─ 공유 큐 → 소비자 A 또는 B

Pub-Sub · 두 큐가 바인딩됨
fanout 익스체인지
├─ 큐 A → 소비자 A
└─ 큐 B → 소비자 B
```

`fanout`은 바인딩된 모든 큐로, `topic`은 키가 일치하는 큐로 보낸다. [[Exchange와 Queue 바인딩#익스체인지 타입별 라우팅 규칙|주문·감사 큐 바인딩]]에서 두 방식을 비교한다. 큐 하나에 [[Competing Consumers 패턴|워커가 여러 명]]이라면 소비자 우선순위와 미확인 메시지를 더 받을 수 있는 여유(prefetch)도 전달에 영향을 준다.

### Kafka에서 구독을 나누는 단위는 컨슈머 그룹

Kafka는 주문 같은 주제별 토픽(topic)을 파티션(partition)이라는 기록 단위로 나눈다. 일반 컨슈머 그룹(consumer group)은 `subscribe()`로 구독한 토픽의 파티션을 구성원끼리 나눠 맡는다.

그룹은 각 파티션에서 **다음에 읽을 위치**인 오프셋(offset)을 따로 저장한다. 이 위치를 저장하는 일을 커밋(commit)이라고 한다.

#### 같은 주문을 한 명 또는 두 명이 받는 조건

Kafka 4.4.0에서 `order-events` 파티션 0에 주문 A를 한 번 기록했다. 0번 오프셋에서 읽는 청구(`billing`)와 배송(`shipping`) 소비자를 비교했다. 자동 커밋을 끄고 할당이 안정된 뒤 읽은 결과다.

| 읽는 구성 | 주문 A를 받은 소비자 |
|---|---|
| `billing`의 C1·C2가 `subscribe()` | 파티션을 맡은 한 명 |
| `billing`과 `shipping`이 각각 `subscribe()` | 두 그룹에서 한 명씩 |
| `billing`의 C1·C2가 모두 파티션 0을 `assign()` | C1·C2 둘 다 |

`assign()`으로는 각자 읽을 파티션을 직접 지정한다. 같은 `group.id`를 쓴다면 **커밋한 재개 위치는 공유**한다. C1이 A를 읽고 1을 커밋했다고 하자. C2가 첫 위치를 정한 시점만 바꿔 비교했다. 매번 커밋 이력이 없는 그룹에서 `auto.offset.reset=earliest`로 시작했다.

| C2의 첫 위치 결정 | C1 커밋 뒤 C2의 `position()` | A 수신 |
|---|---:|---|
| C1 커밋 전 | 0 | 받음 |
| C1 커밋 후 | 1 | 못 받음 |

두 경우 모두 C2가 그룹의 커밋 위치를 조회하면 1이었다. 이미 첫 위치를 정한 C2가 읽을 자리까지 C1의 커밋으로 바뀌지는 않는다.

## 실무 관점
- **배송 워커만 늘릴 때**는 같은 큐에 소비자를 붙이거나 같은 Kafka 일반 그룹에서 `subscribe()`로 구독한다. 각 워커가 새 큐나 그룹을 만들면 배송 건이 중복될 수 있다.
- **분석 서비스를 추가할 때**는 별도 큐나 그룹을 만든다. 이미 보낸 주문 A까지 필요하다면 RabbitMQ 일반 큐는 A 발행 전에 연결됐는지, Kafka는 새 그룹의 시작 위치에 A가 포함되는지 본다.
- **배포로 워커가 모두 멈추면** RabbitMQ에서는 큐와 바인딩이, Kafka 일반 그룹에서는 [[#Q. 구독자가 오래 멈췄다면 어느 기록이 남아 있어야 할까?|기록과 커밋 위치가 모두 남는지]] 확인한다.

## 심화 Q&A

### Q. 주문 A를 보낸 뒤 분석 서비스를 추가하면 A도 받을 수 있는가?

Kafka에서는 A가 로그에 남아 있고 새 그룹의 시작 위치가 A를 포함하면 받는다. Kafka 4.4.0에서 파티션 하나에 A를 기록했다. 커밋 이력이 없는 두 일반 그룹의 시작 위치가 정해진 뒤 같은 파티션에 B를 기록했다.

| `auto.offset.reset` | 시작 위치 | 읽은 주문 |
|---|---:|---|
| `earliest` | 0 | A와 B |
| `latest` | 1 | B만 |

두 그룹이 읽은 로그는 같다. `latest`는 A 다음에서 시작했다. 유효한 커밋이 남아 있는 기존 그룹은 그 위치에서 재개하므로 설정만 바꿔도 처음부터 읽는다고 기대하면 안 된다.

RabbitMQ 4.4.1에서는 같은 `fanout`에 **A 발행 전** 연결한 큐에서 A·B를, **A와 B 발행 사이** 연결한 큐에서 B만 읽었다. 워커는 두 큐 모두 B 발행 뒤에 읽기 시작했다. 일반 큐는 소비자가 확인 응답(ACK)을 보낸 메시지를 제거한다. 로그를 보존하는 RabbitMQ Streams는 별도 모델이다.

### Q. 한 워커가 느리면 다른 워커도 기다리는가?
Kafka에서는 느린 소비자와 DB·스레드를 공유하는 워커도 기다릴 수 있다. 발행이 이어지면 그 소비자가 맡은 여러 파티션에서 소비 지연(consumer lag)이 커질 수 있다. `max.poll.interval.ms`를 넘겨 그룹에서 제외되면 파티션 재할당(rebalancing) 중 처리 공백이 생길 수 있다.

RabbitMQ 작업 큐에서는 느린 소비자가 [[메시지 확인 ACK#Prefetch(QoS)와 미확인 메시지|미확인 전달 한도(prefetch)]]를 채우면 그 구독으로는 새 메시지가 오지 않는다. 브로커는 받을 여유가 있는 다른 소비자에게 작업을 전달할 수 있다.

### Q. 구독자가 오래 멈췄다면 어느 기록이 남아 있어야 할까?
Kafka의 일반 구독 그룹이 커밋 위치부터 다시 읽으려면 레코드와 커밋 오프셋이 모두 필요하다. Kafka 4.4에서는 멤버가 없는 상태가 `offsets.retention.minutes` 이상 계속되면 커밋한 오프셋이 만료될 수 있다. 토픽의 보존 기간을 늘려도 이 위치는 사라질 수 있다. 이때 `auto.offset.reset` 정책에 따라 다시 시작하거나 오류로 처리한다.

RabbitMQ에서 구독자가 멈춘 동안에도 메시지를 쌓으려면 발행 전에 큐와 바인딩을 만들어 계속 유지해야 한다. 브로커 재시작에도 대비하려면 durable 큐와 영속 메시지(persistent message)를 쓴다.

대기 메시지를 보존할 큐에는 `exclusive`와 `auto-delete`를 쓰지 않는다. `exclusive` 큐는 소유한 연결이 끊기면 사라진다. `auto-delete` 큐는 소비자가 한 번이라도 구독한 뒤 마지막 소비자가 떠나면 사라진다.

### Q. 한 주문의 처리 순서도 지키려면?
Kafka에서는 같은 주문 ID를 같은 파티션에 넣어 **로그의 오프셋 순서**를 정한다. 같은 키의 레코드를 병렬 워커에 넘기면 업무 완료 순서는 뒤집힐 수 있다. RabbitMQ에서 한 큐를 한 소비자가 순차 처리해도 재전달·우선순위·여러 발행 채널의 합류는 따로 고려한다. [[멱등성과 메시지 순서 보장#파티션의 순서와 업무 버전|이전 버전이 늦게 도착했을 때의 처리]]

### Q. 구독을 나누면 적어도 한 번(at-least-once) 전달이 보장될까?
구독을 나누는 것만으로는 보장되지 않는다. 두 모델 모두 구독별로 처리 결과를 저장한 뒤 진행 위치를 확정해야 한다. 예를 들어 RabbitMQ는 수동 ACK를 보내고, Kafka 일반 그룹은 완료한 구간의 다음 위치를 커밋한다. 그 전에 워커가 멈추면 이미 저장한 주문도 다시 처리할 수 있다. 독립 구독이 여러 개라면 각 구독에 필요한 보존 기간과 중복 처리 방지 방법을 정한다.

## 관련 개념
- [멱등성과 메시지 순서 보장](멱등성과%20메시지%20순서%20보장.md)
- [파티션과 컨슈머 그룹](../Kafka/파티션과%20컨슈머%20그룹.md)
- [메시지 큐 선택 기준](../메시지%20큐%20운영/메시지%20큐%20선택%20기준.md)

## 참고 자료

- [RabbitMQ Exchanges](https://www.rabbitmq.com/docs/exchanges) — RabbitMQ 4.4, fanout/topic 라우팅.
- [RabbitMQ Queues](https://www.rabbitmq.com/docs/queues) — RabbitMQ 4.4, exclusive/auto-delete·순서.
- [RabbitMQ ACK and Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.4, prefetch·처리 후 ACK·재전달.
- [KafkaConsumer](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) — Kafka 4.4, 구독·수동 할당·저장된 오프셋과 재처리.
- [Kafka 4.4 Broker Configs](https://kafka.apache.org/44/configuration/broker-configs/#offsets.retention.minutes) · [Consumer Configs](https://kafka.apache.org/44/configuration/consumer-configs/#auto.offset.reset) — 그룹 오프셋 보존과 저장 위치가 없을 때의 복구 정책.
