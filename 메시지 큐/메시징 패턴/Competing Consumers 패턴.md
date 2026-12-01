---
category: "메시지 큐/메시징 패턴"
tags: ["messaging", "메시지큐", "competingconsumers", "rabbitmq", "kafka"]
updated: 2026-12-01
---

# Competing Consumers 패턴

## 핵심 정의
Competing Consumers는 같은 작업 채널의 여러 소비자가 일감을 나누는 패턴이다. 이미지 세 장을 두 워커가 가져가면 서로 다른 이미지를 동시에 변환할 수 있다. 먼저 받은 이미지가 가장 먼저 끝나지는 않을 수 있고, 처리 확인 전에 워커가 멈추면 같은 이미지가 다시 전달될 수 있다.

[[Pub-Sub와 Point-to-Point]]의 두 모델은 한 시스템 안에서도 함께 쓰인다. 예를 들어 결제와 통계 구독이 주문 이벤트를 각자 받고, 결제 구독 안의 워커들은 그 구독의 주문을 나눠 처리한다.

## 동작 원리 / 구조

일반 ACK 기반 큐의 예에서 브로커는 큐에 쌓인 메시지를 연결된 소비자 중 하나에게 배타적으로 전달하고, 소비자가 처리를 마치고 확인 응답(ack)을 보내야 그 메시지를 완전히 제거한다. ack 전에 소비자가 죽으면 메시지는 다른 소비자에게 재전달(redelivery)된다.

```mermaid
sequenceDiagram
    accTitle: 한 작업 큐에서 서로 다른 작업을 맡은 두 소비자의 재전달
    accDescr: A가 M1을, B가 M2를 받아 B가 먼저 확인한다. A가 M1을 확인하기 전에 끊기면 큐가 B에게 M1을 다시 줄 수 있다. B는 업무 결과를 중복 적용하지 않도록 확인하고 응답한다.
    participant Q as 작업 큐
    participant A as Consumer A
    participant B as Consumer B
    Q->>A: 작업 M1 할당
    Q->>B: 다른 작업 M2 할당
    B-->>Q: M2 처리 후 ACK
    Note over A,Q: A가 M1의 ACK 전에 연결 종료 (RabbitMQ 예시)
    Q->>B: 미확인 M1 재전달
    B-->>Q: 중복 영향을 확인하고 M1 ACK
```

RabbitMQ는 같은 우선순위에서 수신 여유가 있는 소비자끼리 보통 라운드로빈(round-robin)으로 나눈다. 높은 우선순위의 소비자가 미확인 전달 한도 등에 막히면 낮은 우선순위 소비자에게도 전달할 수 있다.

**같은 채널에 소비자 A와 B가 있고 대기 작업이 6건일 때** RabbitMQ 4.4.1에서 수동 ACK, 소비자별 `prefetch_count=2`로 관찰한 결과다.

| 시점 | A의 미확인 | B의 미확인 | 큐에서 대기 중 |
|---|---:|---:|---:|
| 둘 다 한도까지 수신 | 2 | 2 | 2 |
| B가 1건 ACK하고 다음 전달 수신 | 2 | 2 | 1 |

두 번째 행에서 B의 미확인 건수는 그대로지만 하나는 새로 받은 작업이다. A가 이미 받은 두 건은 B에게 옮겨가지 않는다. 소비자마다 한도 2가 적용돼 이 채널로 동시에 전달된 미확인 작업은 최대 4건이다.

한 소비자만 활성화하면서 예비 소비자로 자동 인계하려면 큐를 선언할 때 `x-single-active-consumer=true`를 지정한다. RabbitMQ 4.4 quorum 큐에서 더 높은 우선순위의 소비자가 등록되면 기존 소비자에 대한 새 배달을 중단하고, 미확인 배달이 정리된 뒤 인계한다. Classic 큐에서는 활성 소비자가 취소되거나 연결이 끊길 때 다음 소비자를 활성화한다. 활성 소비자의 채널이 미확인 메시지를 남기고 닫히면 예비 소비자에게 재전달될 수 있다.

```java
// Spring AMQP 예시: 동시성과 prefetch를 함께 조정
@Bean
public SimpleRabbitListenerContainerFactory containerFactory(ConnectionFactory cf) {
    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    factory.setConnectionFactory(cf);
    factory.setConcurrentConsumers(3);
    factory.setMaxConcurrentConsumers(10);
    factory.setPrefetchCount(1); // 공정 분배 우선
    // @RabbitListener(containerFactory = "containerFactory", queues = "task-queue")로 선택
    return factory;
}
```

**Kafka**: 일반 컨슈머 그룹(consumer group) 자체가 Competing Consumers를 구현하는 방식이다. 다만 RabbitMQ처럼 메시지 단위로 경쟁하는 것이 아니라 파티션(partition) 단위로 소유권이 배정되므로, 그룹 내 최대 병렬도는 파티션 수로 제한된다. 파티션 배정과 리밸런싱(rebalancing)에 대한 세부 내용은 [[파티션과 컨슈머 그룹]]에서 다룬다. Kafka 4.2+ Share Groups는 한 파티션을 여러 소비자가 함께 소비하고 개별 ACK하며 순서 보장을 완화하는 별도 선택지다.

## 실무 관점
- 처리량을 늘려야 할 때 코드를 바꾸지 않고 소비자 인스턴스(워커)만 늘리면 되므로, 배치 처리·이미지 변환·이메일 발송처럼 독립적으로 처리 가능한 작업에 적합하다.
- 순서 보장이 필요한 작업에는 기본적으로 맞지 않는다. 여러 소비자가 동시에 처리하면 완료 순서가 뒤섞이기 때문에, 순서가 중요한 도메인은 [[멱등성과 메시지 순서 보장]]에서 다루는 파티션 키 전략이나 단일 소비자 제약이 필요하다.
- 흔한 실수: RabbitMQ에서 prefetch를 작업에 비해 크게 두고 소비자를 늘리면, 먼저 붙은 소비자가 큐에 있는 메시지를 대량으로 선점해가 버려 나머지 소비자가 놀게 되는 "쏠림" 현상이 생긴다. 기본값은 계층마다 다르다. AMQP의 0은 무제한, Spring AMQP 2.0+ 기본은 250, RabbitMQ 4.3 quorum queue의 상한은 2,000이다. 부하·메시지 크기에 맞춰 설정한다.
- 워커를 늘린 뒤에도 DB 커넥션을 기다리거나 외부 API의 동시 요청 한도에서 막히면, 워커 수를 더 늘려도 그 구간의 처리량은 늘지 않는다.
- 튜닝 포인트: RabbitMQ는 prefetch count와 소비자 수의 조합, ACK 타임아웃(4.3 quorum의 `consumer-timeout` 정책 등, 큐 타입·버전별 지원 확인), Kafka는 파티션 수와 `max.poll.records`, 컨슈머 인스턴스 수의 비율이 핵심이다.
- 장애 패턴: 소비자 하나가 특정 메시지를 처리하다 반복적으로 예외를 던지면(poison message), ack 없이 재시도가 반복되며 다른 소비자에게도 같은 메시지가 옮겨 다니다 전체 큐 처리가 지연될 수 있다. [[Dead Letter Queue]]로 격리하는 재시도 한도 설계가 필요하다.

## 심화 Q&A

### Q. RabbitMQ 소비를 취소하면 처리 중인 메시지도 즉시 다른 워커로 넘어가는가?
RabbitMQ 4.3의 `basic.cancel`은 이후 신규 전달을 중단하지만 이미 전달 중이거나 unacked인 메시지를 폐기·재큐잉하지 않는다. 따라서 취소 응답을 받았다는 사실만으로 워커가 수행하던 DB 갱신까지 끝났다고 판단하면 안 된다.

안전한 축소는 신규 전달 중단 → 이미 받은 작업의 완료·ACK를 기한 내 기다림 → 채널 종료 순서를 기본으로 설계한다. 기한을 넘겨 채널을 닫으면 미확인 메시지는 재전달될 수 있지만, 옛 워커의 Java 작업이나 외부 요청이 자동 취소되는 것은 아니다. 이전 작업이 늦게 커밋하고 새 워커도 같은 일을 수행할 수 있으므로 메시지 ID 기반 멱등성과 실제 작업 취소·종료 경계를 함께 다룬다. 같은 채널의 다른 소비자에도 종료 영향이 있으므로 채널 공유 범위까지 확인한다. 큐의 ready 수만 0인 상태와 모든 unacked 작업이 완료된 상태도 구분한다.

### Q. RabbitMQ의 prefetch count를 1로 설정하면 항상 최선의 선택인가?
처리 시간이 길거나 소비자별 속도 차이가 크면 prefetch=1로 느린 소비자가 작업을 여러 건 먼저 받는 일을 줄일 수 있다. 작업이 짧고 균일하면 ACK를 받은 뒤 다음 메시지를 보내는 왕복 비용이 커질 수 있어 prefetch를 늘리는 편이 유리하다. 작업 분포와 브로커 왕복 시간을 기준으로 효과를 측정한다.

### Q. Kafka에서 Competing Consumers를 구현할 때 RabbitMQ와 근본적으로 다른 점은 무엇인가?
RabbitMQ는 새 메시지를 전달할 때 받을 수 있는 소비자를 고른다. 수동 ACK에서 prefetch 한도까지 미확인 메시지를 받은 소비자는 더 받지 않지만, 그 소비자가 이미 받은 작업을 속도가 느리다는 이유만으로 다른 워커에게 옮기지는 않는다. 일반 Kafka 컨슈머 그룹은 한 시점에 파티션 하나를 한 멤버에 할당한다. 리밸런스로 소유자를 교체할 수 있어도, 같은 파티션의 잔여 레코드를 두 멤버가 동시에 나눠 읽지는 않는다.

### Q. 소비자 수를 파티션 수보다 늘리면 왜 처리량이 늘지 않는가?
Kafka는 한 파티션을 그룹 내 한 소비자에게만 배정하므로, 파티션 수를 초과하는 소비자는 어떤 파티션도 배정받지 못해 유휴 상태로 남는다. 이는 Competing Consumers의 "경쟁"이 RabbitMQ처럼 메시지 단위가 아니라 파티션 단위로 일어나기 때문이다. 일반 그룹의 파티션 소비 병렬도를 늘리려면 파티션 수와 키 분포를 조정한다. 파티션 증설만으로 다운스트림 병목이 해결되지는 않는다.

### Q. 소비자 인스턴스가 오토스케일링(auto scaling)으로 자주 늘었다 줄었다 하면 어떤 부작용이 있는가?
RabbitMQ는 소비자의 연결/해제가 큐의 소비자 목록만 바꾸므로 비교적 영향이 적지만, prefetch로 이미 가져간 메시지가 있는 상태에서 갑자기 죽으면 해당 메시지들이 한꺼번에 재전달되어 순간적으로 부하가 몰릴 수 있다. Kafka는 소비자 추가/제거마다 리밸런싱이 발생해 짧게라도 그룹 전체의 처리가 멈추는 stop-the-world 구간이 생길 수 있으므로(리밸런스 프로토콜에 따라 정도는 다름), 오토스케일링 주기를 너무 짧게 잡으면 리밸런싱 오버헤드가 실제 처리 이득을 상쇄할 수 있다.

### Q. Competing Consumers 패턴과 Pub-Sub 기반 팬아웃(fan-out) 후 각 구독자 내부에서 다시 워커 풀을 두는 구조는 어떻게 다른가?
Pub-Sub은 서로 다른 책임을 가진 서비스들이 같은 이벤트를 각자 독립적으로 받아야 할 때 쓰고, 그 안에서 각 서비스가 자기 몫의 메시지를 빠르게 처리하기 위해 내부적으로 Competing Consumers를 또 적용할 수 있다. 즉 두 패턴은 배타적이지 않고 계층적으로 결합된다. 예를 들어 주문 이벤트를 결제/배송 서비스가 각각 Pub-Sub으로 받고, 각 서비스 내부에서는 여러 워커가 Competing Consumers로 자신의 큐를 나눠 처리하는 구조가 일반적이다.

### Q. 소비자 하나가 메시지를 가져갔지만 처리 중 크래시하면 정확히 어떻게 복구되는가?
DB 커밋까지 끝낸 워커가 브로커의 처리 확인 전에 멈추면 다른 워커가 같은 주문을 받을 수 있다. 새 워커가 무엇을 넘겨받는지는 브로커마다 다르다.

| 메시지를 받은 곳 | 다음 워커가 이어받는 것 |
|---|---|
| RabbitMQ 수동 ACK 큐 | 채널 종료로 돌아온 전달. 새 채널에서 받은 태그로 ACK한다. |
| Kafka 일반 그룹 | 재할당된 파티션. 그룹이 커밋한 오프셋부터 다시 읽는다. |
| Redis Streams 그룹 | 유휴 조건을 충족한 미확인 엔트리를 회수한다. `XACK`는 그룹과 ID를 확인한다. |
| SQS | 가시성 기한 뒤 다시 받은 메시지. 새 수신 핸들로 삭제한다. |

각 확인의 범위는 [[메시지 확인 ACK|RabbitMQ 채널]], [[Redis Pub-Sub와 Streams|Redis 그룹]], [[Dead Letter Queue|SQS 수신 핸들]]에서 확인한다. 재전달 뒤에도 업무가 두 번 반영되지 않도록 [[멱등성과 메시지 순서 보장|이벤트 ID와 업무 결과]]를 함께 기록한다.

## 관련 개념
- [Pub-Sub와 Point-to-Point](../메시징%20기본%20개념/Pub-Sub와%20Point-to-Point.md)
- [파티션과 컨슈머 그룹](../Kafka/파티션과%20컨슈머%20그룹.md)
- [멱등성과 메시지 순서 보장](../메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md)
- [메시지 확인 ACK](../RabbitMQ/메시지%20확인%20ACK.md)

## 참고 자료

- [RabbitMQ Consumers](https://www.rabbitmq.com/docs/consumers) — RabbitMQ 4.4의 Single Active Consumer 인계 및 큐 유형별 우선순위, Cancelling a Consumer 절의 `basic.cancel`과 채널 종료 시 재큐잉.
- [RabbitMQ Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch) — 한 채널에서 소비자가 둘 이상일 때 적용되는 소비자별 미확인 전달 한도.
- [RabbitMQ Consumer Priorities](https://www.rabbitmq.com/docs/consumer-priority) — RabbitMQ 4.4의 소비자 우선순위, 동일 우선순위의 라운드로빈과 여유가 있는 낮은 우선순위 소비자의 배달 조건.
- [RabbitMQ ACK and Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.3, ACK·prefetch 상한.
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.3, consumer-timeout·delivery-limit.
- [KafkaShareConsumer](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaShareConsumer.html) — Kafka 4.3, 일반 그룹과 Share Group 차이.
- [Spring AMQP Listener Concurrency](https://docs.spring.io/spring-amqp/reference/amqp/listener-concurrency.html) — Spring AMQP 4.1, min/max 소비자 설정.
- [Spring AMQP Asynchronous Consumer](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/async-consumer.html) — Spring AMQP 2.0+ prefetch 기본 250.
- [Competing Consumers Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers) — 패턴 범위·처리량·순서·멱등성.
