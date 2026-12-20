---
category: "메시지 큐/메시징 패턴"
tags: ["messaging", "메시지큐", "competingconsumers", "rabbitmq", "kafka"]
updated: 2026-12-20
---

# Competing Consumers 패턴

## 핵심 정의
경쟁 소비자(Competing Consumers) 패턴은 여러 워커가 같은 큐의 일감을 나눠 처리한다. 워커 A와 B가 이미지 M1과 M2를 동시에 변환할 때 나중에 받은 M2가 먼저 끝날 수 있다. [[#Q. 처리 중 멈춘 워커의 작업은 누가 이어받을까?|A가 완료를 알리기 전에 멈추면]] B가 M1도 맡을 수 있다.

[[Pub-Sub와 Point-to-Point]]의 두 모델은 한 시스템 안에서도 함께 쓰인다. 예를 들어 결제와 통계 구독이 주문 이벤트를 각자 받고, 결제 구독 안의 워커들은 그 구독의 주문을 나눠 처리한다.

## 동작 원리 / 구조

### 작업을 맡은 워커가 응답 전에 끊기면

RabbitMQ에서 A와 B가 각각 다른 채널로 같은 큐를 구독한다. 작업이 끝나면 워커가 직접 확인 응답(ACK)을 보낸다. A가 M1을 받은 뒤 ACK를 보내기 전에 채널이 닫히면 브로커는 미확인 상태인 M1을 큐로 돌려보낸다.

```mermaid
sequenceDiagram
    accTitle: 한 작업 큐에서 서로 다른 작업을 맡은 두 소비자의 재전달
    accDescr: A가 M1을, B가 M2를 받아 B가 먼저 확인한다. A가 M1을 확인하기 전에 끊기면 큐가 B에게 M1을 다시 줄 수 있다. B는 업무 결과를 중복 적용하지 않도록 확인하고 응답한다.
    participant Q as 작업 큐
    participant A as 워커 A
    participant B as 워커 B
    Q->>A: 작업 M1 할당
    Q->>B: 다른 작업 M2 할당
    B-->>Q: M2 처리 후 ACK
    Note over A,Q: A의 채널 종료
    Q->>B: 미확인 M1 재전달
    B-->>Q: 중복 처리 확인 후 M1 ACK
```

RabbitMQ는 같은 우선순위에서 수신 여유가 있는 소비자끼리 보통 라운드로빈(round-robin)으로 나눈다. 높은 우선순위의 소비자가 미확인 전달 한도 등에 막히면 낮은 우선순위 소비자에게도 전달할 수 있다.

### 워커가 더 받을 수 있는 작업 수

이번에는 A와 B가 **같은 채널**을 공유한다. RabbitMQ 4.4.1에서 작업 6건을 준비하고 수동 ACK를 썼다. 미리 받아 둘 수 있는 미확인 작업 수(prefetch)를 소비자마다 2건으로 제한했다(`prefetch_count=2`).

| 시점 | A의 미확인 | B의 미확인 | 큐에서 대기 중 |
|---|---:|---:|---:|
| 둘 다 한도까지 수신 | 2 | 2 | 2 |
| B가 1건 ACK하고 다음 전달 수신 | 2 | 2 | 1 |

둘째 행에서 B의 미확인 건수는 그대로지만 한 건은 방금 받은 작업이다. A가 받은 두 건은 B에게 옮겨가지 않는다. 미확인 한도는 이 채널의 두 구독을 합쳐 4건이다.

### 한 워커만 일하고 나머지는 대기하는 경우

큐를 선언할 때 `x-single-active-consumer=true`를 지정하면 한 명만 일하고 나머지는 인계를 기다린다.

- RabbitMQ 4.4 quorum 큐에서는 더 높은 우선순위의 소비자가 합류하면 기존 소비자에게 새 전달을 멈춘다. 미확인 전달이 정리되면 인계한다.
- Classic 큐에서는 활성 소비자가 구독을 취소하거나 연결이 끊길 때 다음 소비자가 일한다. 채널이 닫히면서 큐에 돌아온 작업도 다시 받을 수 있다.

### 여러 워커가 나눠 처리하는 설정

Spring AMQP 4.1.2에서 비어 있는 `task-queue`를 구독한다. 큐는 미리 선언하고 단일 활성 소비자 옵션은 끈다.

`@EnableRabbit`을 붙인 Spring 설정 클래스에 아래 빈을 넣는다. `cf`는 `org.springframework.amqp.rabbit.connection.ConnectionFactory` 타입의 빈이다. 리스너 메서드에 `@RabbitListener(containerFactory = "containerFactory", queues = "task-queue")`를 붙인다.

소비자 3명으로 시작해 최대 10명까지 늘릴 수 있다. 처음 세 명만 연결됐을 때 작업 여섯 건을 보내면, 세 명 모두 첫 작업을 처리하는 동안 큐에서 대기하는 작업은 몇 건일까?

```java
@Bean
public SimpleRabbitListenerContainerFactory containerFactory(
        ConnectionFactory cf) {
    var factory = new SimpleRabbitListenerContainerFactory();
    factory.setConnectionFactory(cf);
    factory.setConcurrentConsumers(3);
    factory.setMaxConcurrentConsumers(10);
    factory.setPrefetchCount(1); // 소비자마다 미확인 전달 한 건
    return factory;
}
```

RabbitMQ 4.4.1에서 첫 세 작업의 리스너가 반환하기 전 **큐에 대기 중인 작업은 3건**이었다. 나머지 세 건은 `prefetch=1`에 따라 소비자마다 한 건씩 전달돼 확인을 기다렸다. 설정의 10은 소비자 수의 상한이다.

Kafka 일반 그룹은 [[파티션과 컨슈머 그룹#파티션 할당 규칙|파티션 단위로 담당자]]를 정한다. Kafka 4.2부터 운영 환경에서 지원하는 공유 그룹(Share Groups)은 한 파티션의 작업도 여러 소비자가 나눠 받고 개별 확인할 수 있다.

## 실무 관점
- **작업을 독립적으로 끝낼 수 있는가?** 이미지 변환처럼 작업 간 의존성이 낮고 DB·외부 API의 여유가 있으면 워커를 늘려 처리량을 높일 수 있다.
- **같은 주문의 작업이 앞 결과에 의존하는가?** 주문별로 담당자를 정해 순서대로 반영한다. [[멱등성과 메시지 순서 보장#파티션의 순서와 업무 버전|업무 버전]]이 주문마다 1씩 증가한다면 앞선 변경이 누락됐는지도 확인한다.
- **채널에 일이 남았는가?** RabbitMQ는 대기 건수와 미확인 건수를 함께 본다. AMQP의 prefetch 0은 무제한 요청이고, RabbitMQ 4.4 quorum 큐는 최대 2,000건으로 제한한다. Spring AMQP 2.0부터 기본값은 250이다. [[#Q. 워커를 추가했는데 받을 작업이 없는 이유는?|뒤늦게 합류한 B가 받을 수 있는 작업]]을 비교한다.
- **처리 중 수신이 끊기는가?** RabbitMQ 4.3부터는 quorum 큐에만 [[메시지 확인 ACK#ACK 시간 초과와 재전달 범위|전달 확인 시간 제한]]이 적용된다. 처리 시간과 `consumer-timeout`을 비교한다. Kafka 일반 그룹에서는 한 번에 받은 작업을 처리하고 다음 `poll()`까지 걸린 시간을 `max.poll.interval.ms`와 비교한다.
- **같은 메시지만 반복해서 실패하는가?** 다른 워커에서도 같은 원인으로 실패한다면 재시도를 제한하고 [[Dead Letter Queue]]에 격리한다.

## 심화 Q&A

### Q. RabbitMQ 구독을 취소하면 받은 작업도 돌아갈까?
`basic.cancel`로 새 전달을 중단해도 이미 받은 작업이나 취소 전에 발송한 작업이 큐로 돌아가지는 않는다.

RabbitMQ 4.4.1의 classic 큐에서 A와 B가 한 채널을 공유했다. `prefetch=1`로 A가 M1을, B가 M2를 받아 둘 다 ACK를 미뤘다.

| 동작 | 큐의 대기 건수 | 미확인 작업의 위치 |
|---|---:|---|
| A만 구독 취소 | 0 | A에 M1, B에 M2 |
| 공유 채널 종료 | 2 | M1과 M2 모두 큐로 복귀 |

다른 채널로 두 건을 꺼내자 모두 `redelivered=true`였다. 워커를 줄일 때는 먼저 구독을 취소하고 받은 작업의 완료와 ACK를 기다린다. 기한이 지나 채널을 닫더라도 진행 중인 DB 변경이나 외부 요청은 끝까지 실행될 수 있다. 새 워커도 같은 작업을 받을 수 있어 이벤트 ID로 중복을 확인한다.

### Q. 워커를 추가했는데 받을 작업이 없는 이유는?
기존 워커가 이미 받은 미확인 작업(Unacked)은 그대로 남는다. RabbitMQ에서 새 워커가 바로 받을 수 있는 작업은 큐에서 대기 중인 것(Ready)이다.

작업 10건이 준비된 RabbitMQ 4.4 큐에 A가 먼저 연결하고, A가 받을 수 있는 양을 모두 받은 뒤 B가 연결한다고 하자. 두 소비자는 각각 동시에 한 건만 처리하고 아직 ACK를 보내지 않았다.

| 소비자별 prefetch | B가 연결되기 직전 | B가 받을 첫 작업 |
|---|---|---|
| 10 | A 미확인 10건, Ready 0건 | 새 작업이나 재큐잉을 기다림 |
| 1 | A 미확인 1건, Ready 9건 | Ready 작업 중 한 건 |

A가 미리 받는 양을 줄이면 B도 바로 일할 수 있다. 다만 짧은 작업이 많으면 [[메시지 확인 ACK#Q. prefetch를 1과 100 중 어떻게 고를까?|ACK 뒤 다음 작업을 받기까지의 대기 비용]]도 비교한다.

Kafka 일반 그룹은 파티션 수도 본다. 파티션이 4개인 토픽만 구독하면 5명이 합류해도 동시에 읽을 수 있는 멤버는 최대 4명이다. 주문이 한 파티션에만 몰리면 그 담당자부터 밀린다.

### Q. 워커 수를 자주 바꾸면 어느 작업이 멈추는가?

RabbitMQ에서 A와 B 중 A만 중단하려면 A의 구독만 취소한다. 위 실험처럼 공유 채널을 닫으면 B의 처리 중인 작업도 큐로 돌아간다.

Kafka 일반 그룹에서 파티션을 옮기면 이전 담당자가 반납하고 새 담당자가 이어받는 동안 그 파티션의 읽기가 늦어진다. `classic`의 일괄 반납 방식은 전체 파티션을 돌려주지만, 증분 방식은 계속 맡는 파티션을 유지할 수 있다. [[파티션과 컨슈머 그룹#리밸런스(rebalance)|A가 두 파티션 중 하나만 넘길 때의 중지 상태]]를 비교한다.

### Q. 처리 중 멈춘 워커의 작업은 누가 이어받을까?
DB 커밋까지 끝낸 워커가 브로커의 처리 확인 전에 멈추면 다른 워커가 같은 주문을 받을 수 있다. 새 워커가 무엇을 넘겨받는지는 브로커마다 다르다.

| 메시지를 받은 곳 | 다음 워커가 이어받는 것 |
|---|---|
| [[메시지 확인 ACK#Q. 컨슈머가 ACK를 보내기 전에 연결이 끊기면 무슨 일이 일어나는가?\|RabbitMQ 수동 ACK 큐]] | 채널 종료로 돌아온 전달. 새 채널에서 받은 태그로 ACK한다. |
| [[오프셋 관리와 정확히 한 번 처리#처리 방식과 오프셋 커밋 시점의 관계\|Kafka 일반 그룹]] | 재할당된 파티션. 커밋 위치가 보존 범위 안이면 거기서 다시 읽는다. |
| [[Redis Pub-Sub와 Streams#Streams\|Redis Streams 그룹]] | 유휴 조건을 채운 엔트리를 회수한다. 워커가 그룹과 엔트리 ID로 `XACK`한다. |
| [[Dead Letter Queue#Q. SQS의 수신 횟수는 언제 늘어날까?\|Amazon SQS]] | 가시성 기한 뒤 다시 받은 메시지. 새 수신 핸들로 삭제한다. |

재전달 뒤에도 업무가 두 번 반영되지 않도록 이벤트 ID와 업무 결과를 함께 기록한다. [[멱등성과 메시지 순서 보장#어느 단계의 중복을 막는가|PostgreSQL 중복 확인 SQL]]

## 관련 개념
- [Pub-Sub와 Point-to-Point](../메시징%20기본%20개념/Pub-Sub와%20Point-to-Point.md)
- [파티션과 컨슈머 그룹](../Kafka/파티션과%20컨슈머%20그룹.md)
- [멱등성과 메시지 순서 보장](../메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md)
- [메시지 확인 ACK](../RabbitMQ/메시지%20확인%20ACK.md)

## 참고 자료

- [Competing Consumers Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers) — 패턴 범위·처리량·순서·멱등성.
- [RabbitMQ ACK and Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.4, ACK·prefetch 상한.
- [RabbitMQ Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch) — 한 채널에서 소비자가 둘 이상일 때 적용되는 소비자별 미확인 전달 한도.
- [RabbitMQ Consumers](https://www.rabbitmq.com/docs/consumers) — RabbitMQ 4.4의 Single Active Consumer 인계 및 큐 유형별 우선순위, Cancelling a Consumer 절의 `basic.cancel`과 채널 종료 시 재큐잉.
- [RabbitMQ Consumer Priorities](https://www.rabbitmq.com/docs/consumer-priority) — RabbitMQ 4.4의 소비자 우선순위, 동일 우선순위의 라운드로빈과 여유가 있는 낮은 우선순위 소비자의 배달 조건.
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.4, consumer-timeout·delivery-limit.
- [Kafka Consumer Rebalance Protocol](https://kafka.apache.org/44/operations/consumer-rebalance-protocol/) · [KafkaConsumer](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) — Kafka 4.4, 일반 그룹의 할당과 증분 재할당.
- [KafkaShareConsumer](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaShareConsumer.html) — Kafka 4.4의 일반 그룹과 공유 그룹 차이.
- [Spring AMQP Enable Listener Endpoint Annotations](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/async-annotation-driven/enable.html) · [Listener Concurrency](https://docs.spring.io/spring-amqp/reference/amqp/listener-concurrency.html) — Spring AMQP 4.1, 리스너 활성화와 최소·최대 소비자 설정.
- [Spring AMQP Asynchronous Consumer](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/async-consumer.html) — Spring AMQP 2.0+ prefetch 기본 250.
