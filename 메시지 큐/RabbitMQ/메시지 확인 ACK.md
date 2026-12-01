---
category: "메시지 큐/RabbitMQ"
tags: ["messaging", "rabbitmq", "ack", "consumer-acknowledgement", "publisher-confirm", "reliability"]
aliases: ["RabbitMQ Publisher Confirms", "RabbitMQ Consumer Acknowledgements"]
updated: 2026-12-01
---

# 메시지 확인 ACK

## 핵심 정의
주문 메시지의 발행자가 ACK를 받아도 결제 DB는 비어 있을 수 있다. RabbitMQ에서는 **누가 누구에게 보내는 확인인지**에 따라 뜻이 달라진다.

- **브로커 → 발행자**. 발행자 확인(publisher confirm)은 브로커가 발행을 처리한 결과다. 결제 소비자의 처리 여부는 알 수 없다.
- **소비자 → 브로커**. 소비자 확인(consumer ACK)은 이 전달을 마쳤다는 신호다. 결제 저장이 완료 기준이라면 DB 커밋 뒤 ACK한다. 그사이 연결이 끊기면 같은 결제가 다시 전달될 수 있다.

## 동작 원리 / 구조

### 컨슈머 ACK 흐름
컨슈머가 `basic.consume`으로 등록되면 브로커는 `basic.deliver`로 메시지를 전달하며, 이때 채널(channel) 단위로 유일한 delivery tag가 함께 부여된다. 컨슈머는 이 delivery tag를 이용해 `basic.ack`(성공), `basic.nack`/`basic.reject`(실패)를 응답한다.

```mermaid
sequenceDiagram
    accTitle: RabbitMQ가 업무 DB 커밋과 다른 시점에 소비 확인을 받는 경우
    accDescr: 메시지를 받은 채널이 업무 커밋 뒤 ACK하면 전달이 끝난다. 커밋과 ACK 사이에 끊기면 재전달될 수 있다. 처리 실패를 NACK로 보내면 재큐잉 설정과 DLX 구성에 따라 이후 경로가 달라진다.
    participant Q as RabbitMQ 큐
    participant C as Consumer
    participant D as 업무 DB
    Q->>C: basic.deliver (delivery tag 42)
    alt 업무 커밋 후 같은 채널에서 ACK
        C->>D: 업무 결과 커밋
        C->>Q: basic.ack(42)
        Note over Q: 이 전달의 확인 완료
    else DB 커밋 후 ACK 전에 채널 종료
        C->>D: 업무 결과 커밋
        Note over Q: 미확인 메시지를 다시 큐에 넣음
        Q->>C: 사용 가능한 소비자에게 재전달
        Note over C,D: 업무 이벤트 ID로 이미 반영한 결과 확인
    else 업무 처리 자체가 실패
        C->>Q: basic.nack(42, requeue 설정)
        Note over Q: 재큐잉하거나 설정에 따라 DLX 전달 또는 폐기
    end
```

- `requeue=true`: 가능하면 원래 위치, 동시 소비 등으로 불가능하면 큐 앞쪽에 가까운 위치로 되돌려 재전달을 시도한다. 재시도 로직 없이 무한 requeue를 걸면 poison message(계속 실패하는 메시지)가 무한 루프를 만든다.
- `requeue=false` — 큐에 Dead Letter Exchange(DLX)가 설정되어 있으면 그 교환기에 넘긴다. DLQ에 도착하려면 해당 라우팅 키를 받는 바인딩도 필요하다. RabbitMQ 4.4.1의 classic queue에서 같은 DLX를 써도 바인딩된 키의 메시지만 DLQ에서 확인됐다. 바인딩이 없을 때를 포함한 전달 조건은 [[Dead Letter Queue]]에서 다룬다.

전달 태그(delivery tag)는 메시지의 업무 ID와 별개다. RabbitMQ 4.4.1에서 업무 ID가 `order-42`인 메시지 하나를 수동 ACK로 받아 다음 결과를 확인했다.

| 한 메시지의 전달 순서 | 브로커와 채널의 상태 |
|---|---|
| A가 메시지를 받아 태그 1을 얻는다. | A의 태그 1은 미확인이다. |
| 미확인 전달이 없는 채널 B에서 태그 1을 ACK한다. | B가 `406 PRECONDITION_FAILED`로 닫힌다. A에서 받은 전달은 여전히 미확인이다. |
| A가 ACK 없이 닫힌 뒤 새 채널 C에서 받는다. | 같은 `order-42`가 재전달된다. 이 예에서는 C에서도 태그 1이 부여됐다. |

B에도 미확인 태그 1이 있다면 결과가 달라진다. RabbitMQ 4.4.1에서 A가 작업 A, B가 작업 B를 받아 각각 태그 1을 얻었다. A의 태그 숫자를 B에서 ACK하자 B가 자기 작업을 확인했다. 두 채널을 닫고 다시 읽자 작업 A만 재전달됐다. 처리 스레드에 메시지를 넘길 때는 **받은 채널과 전달 태그**를 함께 보존하고, DB 중복 제거에는 재전달 뒤에도 같은 업무 ID를 쓴다. [[Redis Pub-Sub와 Streams]]의 `XACK`는 스트림·그룹·엔트리 ID로 대상을 정한다.

### Auto-ack와 Manual ack
자동 확인(auto-ack)에서는 브로커가 메시지를 네트워크로 보내면 전달 책임이 끝난다. 소비자가 받자마자 중단되면 미완료 작업이 큐로 돌아오지 않는다. 수동 확인(manual ack)은 업무를 커밋한 뒤 같은 채널에서 확인할 수 있고, 그 사이 연결이 끊기면 재전달될 수 있다.

### Prefetch(QoS)와 미확인 메시지
수동 ACK를 쓰는 `basic.consume`에서 prefetch는 **브로커가 전달했지만 아직 확인받지 못한 메시지 수**를 제한한다. RabbitMQ의 기본 범위는 구독별이다. 같은 채널의 구독 A와 B에 `prefetch_count=2`를 적용하면 둘은 각각 두 건까지 받을 수 있다.

RabbitMQ 4.4.1의 classic 큐 두 개에 A용·B용 작업을 세 건씩 넣고 한 채널에서 구독했다.

| 시점 | 구독 A에 전달된 미확인 작업 | 구독 B에 전달된 미확인 작업 |
|---|---|---|
| 첫 전달 | A1, A2 | B1, B2 |
| A1 처리를 마치고 ACK를 보류 | A1, A2 | B1, B2 |
| 브로커가 A1의 개별 ACK를 받음 | A2, **A3** | B1, B2 |

A1의 업무가 끝나도 브로커가 아는 것은 미확인 전달 두 건이다. ACK를 받은 뒤에야 A3을 보냈다. A의 확인은 B의 한도에 영향을 주지 않았다.

직접 가져오는 `basic.get`에는 이 한도가 적용되지 않는다. 같은 실험에서 별도 큐를 수동 확인 모드로 읽자 ACK를 한 번도 보내지 않고 세 건을 연속으로 가져올 수 있었다. AMQP 0-9-1에서 0은 프로토콜상 무제한이지만 RabbitMQ quorum 큐는 최대 2,000으로 제한하며 채널 전체에 적용하는 global QoS를 지원하지 않는다.

### Publisher Confirm 흐름
채널에서 `confirm.select`를 호출하면 confirm 모드로 전환되고, 이후 발행되는 메시지마다 브로커와 클라이언트가 1부터 순차 증가하는 시퀀스 번호를 카운트한다. 브로커는 라우팅 결과·큐 유형·메시지 영속성에 따른 수락 조건이 충족되면 `basic.ack`(단건 또는 `multiple=true`로 구간 일괄)를 비동기로 돌려준다. 아무 큐에도 라우팅하지 못한 발행에도 confirm ACK가 가능하다.

```mermaid
sequenceDiagram
    accTitle: RabbitMQ 발행자가 같은 채널에서 서로 다른 발행 확인을 받는 예
    accDescr: 생산자가 확인 모드를 켜고 순번 1과 2를 발행한다. 브로커가 확인을 보내면 해당 순번의 발행 상태를 갱신한다. 확인 순서는 달라질 수 있고 소비자의 업무 종료는 이 경로에 없다.
    participant P as Producer
    participant B as Broker
    P->>B: confirm.select
    P->>B: publish(seq=1)
    P->>B: publish(seq=2)
    B-->>P: basic.ack(seq=1)
    B-->>P: basic.ack(seq=2, multiple=false)
    Note over P,B: 확인은 발행 순서와 다르게 도착할 수 있음
```

AMQP 트랜잭션(`tx.select`)은 계속 지원되지만 동기 트랜잭션 커밋 비용이 크다. 공식 문서의 약 250배 저하 언급은 특정 비교 결과이지 보편적 수치가 아니므로, 일반 발행 신뢰성에는 비동기 publisher confirm을 우선 검토한다.

### Spring AMQP에서의 설정

발행용 `CachingConnectionFactory`와 `RabbitTemplate`의 설정을 발췌했다. 실제 구성에서는 브로커 주소와 인증 정보를 연결 팩토리에 주입하고 두 객체를 Spring 빈으로 등록한다. 이렇게 하면 컨텍스트가 종료될 때 연결과 채널 자원도 정리된다.

```java
CachingConnectionFactory cf = new CachingConnectionFactory();
cf.setPublisherConfirmType(CachingConnectionFactory.ConfirmType.CORRELATED);
cf.setPublisherReturns(true);

RabbitTemplate template = new RabbitTemplate(cf);
template.setMandatory(true);
template.setConfirmCallback((correlation, ack, cause) -> {
    if (!ack) { /* 재발행 또는 알림 */ }
});
template.setReturnsCallback(returned -> { /* 라우팅 실패 처리 */ });
```

RabbitMQ 4.4의 confirm 채널에서 `mandatory` 발행이 최종적으로 라우팅되지 않으면 브로커는 같은 발행의 `basic.return`을 먼저 보내고 확인 ACK를 보낸다. 순서 보장은 그 발행의 두 프레임에 적용되며 다른 발행의 confirm은 섞일 수 있다. Spring AMQP 4.1.2에서 returns와 confirms를 모두 켜고 발행별 `CorrelationData`를 넘기면 ACK future가 완료되기 전에 `getReturned()`에 반환 정보가 채워진다. 업무 이벤트 ID에 연결해 반환·nack·응답 불확실성을 한 발행 상태로 관리한다. 의도한 큐 경로와 소비자의 처리 완료는 별도로 확인한다([[Exchange와 Queue 바인딩]]).

컨슈머 측 acknowledge mode는 `SimpleMessageListenerContainer`(또는 `@RabbitListener` 설정)에서 `NONE`(auto-ack), `AUTO`(리스너가 예외 없이 반환하면 자동 ACK, 예외·오류 처리 정책에 따라 reject/nack·requeue·복구 결정), `MANUAL`(리스너 안에서 `Channel.basicAck`를 직접 호출) 중 선택한다. 실무에서는 `AUTO`로 두고 예외 처리 전략(재시도, DLX)을 `RetryTemplate`/`MessageRecoverer`에 위임하는 경우가 많다.

Spring Boot 4.2에서 이 AMQP 0-9-1 구성(`RabbitTemplate`, `@RabbitListener`)을 유지하려면 `spring-boot-starter-rabbitmq`를 사용한다. `spring-boot-starter-amqp`는 4.2부터 일반 AMQP 1.0용이다. 기존 `spring.rabbitmq.*` 설정 키는 유지되며, Boot 자동 구성 클래스를 직접 참조했다면 `org.springframework.boot.rabbitmq`로 바뀐 패키지를 확인한다.

### 여러 큐 중 일부가 발행을 거부한 경우

RabbitMQ 4.4에서 같은 발행이 여러 큐에 라우팅되면, 큐 하나가 `overflow=reject-publish` 정책으로 거부해도 다른 큐에 들어간 사본은 유지된다. 예를 들어 알림 큐가 메시지를 받아들이고 감사 큐만 꽉 찼다면 발행자는 `basic.nack`을 받고, 알림 컨슈머는 이미 처리 중일 수 있다. 재발행에도 같은 업무 이벤트 ID를 사용해 이미 메시지를 받아들인 구독자가 중복 효과를 막을 수 있게 한다.

### 연결 복구와 발행 재전송은 별개다

RabbitMQ Java 클라이언트 5.x의 자동 연결 복구는 단절 중 `basicPublish`한 메시지를 내부에 쌓았다가 나중에 대신 전송하는 기능이 아니다. 발행자는 연결 실패와 미확인 발행을 추적하고, 재연결 후 업무 이벤트 ID를 유지해 재발행해야 한다. 업무 변경과 발행 의도를 함께 보존하려면 [[트랜잭셔널 아웃박스]] 같은 구조가 필요하다.

Confirm을 받기 전에 연결이 끊기면 브로커가 메시지를 저장하지 못했을 수도 있고, 저장했지만 confirm만 유실됐을 수도 있다. 재전송은 후자의 경우 새 발행 사본을 만들 수 있다. `redelivered` 플래그는 브로커의 해당 메시지 전달 이력에 대한 힌트이므로, 프로듀서가 같은 이벤트를 새 메시지로 재발행한 업무 중복까지 판별하지 못한다. `redelivered=false`라는 이유로 업무 ID의 멱등성 검사를 생략하면 안 된다.

## 실무 관점
- **ACK 위치가 핵심 실수 포인트**: 비즈니스 로직(DB 저장 등) 이전에 ACK를 먼저 보내면, 로직 실패 시 메시지가 이미 큐에서 사라져 유실된다. 반대로 ACK를 계속 누락하면 unacked 메시지가 쌓여 prefetch 한도에 걸리고 컨슈머가 새 메시지를 못 받는다.
- **발행 확인을 기다리는 위치.** 주문 발행 도중 연결이 끊기면 confirm을 받지 못한 건은 브로커 수락 여부가 미확정이다. 건마다 동기로 대기하면 다음 발행도 그동안 멈춘다. 여러 건을 보내고 비동기 confirm을 시퀀스 번호와 대조하면 미확정 건을 추적하면서 대기를 겹칠 수 있다.
- **requeue 무한 루프 주의**: 처리 중 예외가 나서 매번 `nack(requeue=true)`만 반복하면 같은 메시지가 무한히 재전달되며 CPU와 로그를 잠식한다. 재시도 횟수를 헤더에 기록하고 임계치를 넘으면 DLX로 보내는 패턴(DLX를 실제 거친 경우 `x-death` 활용)을 설계한다. 단순 requeue는 `x-death`를 늘리지 않는다. Quorum queue는 별도 delivery-limit을 제공하지만 4.3의 `basic.nack` 반환은 실패 delivery-count를 늘리지 않으므로 횟수 제한·지연 정책을 별도로 확인한다.
- **병렬 처리에서 묶음 ACK의 범위를 확인한다.** 한 채널에서 delivery tag 41과 42를 받았고 42만 처리됐다고 하자. `basicAck(42, true)`는 미완료인 41까지 승인하므로 장애 뒤 41을 다시 받을 수 없다. `basicAck(42, false)`는 42만 승인한다. delivery tag는 전달받은 채널에서만 유효하다. Java 클라이언트에서는 여러 스레드가 같은 채널을 동시에 조작하지 않도록 채널 사용을 직렬화하거나 작업 단위로 분리한다.
- **모니터링 포인트**: unacked 메시지 수(`rabbitmqctl list_queues messages_unacknowledged`)가 지속적으로 증가하면 컨슈머 처리 지연이나 ACK 누락 버그를 의심해야 한다. confirm 실패율과 반환(returned) 메시지 수도 함께 관찰한다.

### 큐 비우기와 이미 전달한 메시지

RabbitMQ 4.4.1에서 큐에 A·B·C를 넣고 수동 ACK 소비자가 A를 받은 뒤, ACK를 보내기 전에 `queue.purge`를 호출했다. Classic과 quorum 큐 모두 대기 중인 B·C 두 건만 삭제했다. 다른 채널에서 큐를 읽을 때는 빈 것으로 보였지만, A의 채널이 ACK 없이 닫히자 같은 큐에 돌아온 A가 `redelivered=true`로 전달됐다.

소비자가 직접 `basic.cancel`을 보내는 경우도 A의 미확인 상태는 유지됐다. 브로커는 취소를 처리한 뒤 새 전달을 시작하지 않으며, 이미 전송 중이던 메시지는 도착할 수 있다. 채널을 유지한 상태에서 남은 작업을 ACK하거나, 채널을 닫아 미확인 메시지를 큐로 반환할 수 있다.

### ACK 시간 초과와 재전달 범위

RabbitMQ 4.3부터 전달 확인 시간 제한(delivery acknowledgement timeout)은 quorum queue에서 지원한다. 큐 정책의 `consumer-timeout` 또는 AMQP 0-9-1 큐·소비자의 `x-consumer-timeout`으로 적용 범위를 지정할 수 있다. 브로커의 미확인 전달을 회수하는 시간이며 메시지 만료와 연결 상태는 TTL·heartbeat로 별도 관리한다.

AMQP 0-9-1에서는 `consumer_cancel_notify`를 지원하면 해당 소비자만 취소되고, 같은 채널의 다른 소비자는 미확인 전달을 계속 처리할 수 있다. 이를 지원하지 않으면 `PRECONDITION_FAILED`로 해당 채널이 닫히고, 같은 채널의 다른 소비자에게 전달된 미확인 항목도 반환된다.

RabbitMQ 4.4.1 quorum queue에서 시간 초과로 직접 반환된 전달은 재전달 시 획득 횟수(`x-acquired-count`)만 증가한다. 채널이 닫히면서 함께 반환된 다른 소비자의 미확인 전달은 실패 횟수(`x-delivery-count`)도 증가해 delivery-limit에 반영된다. 반복 시간 초과를 발견하려면 실패 횟수 한도 외에도 ACK 지연과 미확인 전달을 관측한다. 브로커가 전달을 회수한 뒤에도 기존 DB·외부 API 작업은 계속 실행될 수 있어 멱등 처리가 필요하다.

## 심화 Q&A

### Q. 컨슈머가 ACK를 보내기 전에 연결이 끊기면 무슨 일이 일어나는가?
수동 ACK를 쓰는 채널의 종료를 브로커가 감지하면 그 채널의 미확인 전달을 다시 큐에 넣는다. 이후 큐·메시지가 보존되고 받을 소비자가 있으면 같은 소비자나 다른 소비자에게 재전달될 수 있다. TTL, 큐 삭제, quorum 큐의 delivery limit 같은 정책도 영향을 준다. 업무 DB에 이미 커밋됐다면 해당 이벤트 ID를 확인해 같은 효과를 다시 적용하지 않는다.

### Q. Publisher confirm의 ACK가 발행 순서와 다르게 도착할 수 있다는데, 왜 이런 설계를 택했는가?
브로커 내부에서 메시지마다 라우팅 대상 큐 수, 영속화 여부, 큐의 부하가 달라 처리 완료 시점이 제각각이기 때문이다. 순서를 강제로 맞추려면 브로커가 내부적으로 직렬화(serialize)해야 해 처리량이 떨어진다. 대신 `multiple=true`가 붙은 ACK는 "이 시퀀스 번호까지 전부 확인됨"을 의미하므로, 애플리케이션은 개별 순서에 의존하지 않고 시퀀스 번호 범위로 처리하면 된다.

### Q. Auto-ack(no_ack=true)를 쓰면서도 안전하게 쓸 수 있는 상황이 있는가?
메시지 유실이 허용되는 로그 수집, 메트릭 전송처럼 최선 노력(best-effort) 전달로 충분한 경우에 한해 쓸 수 있다. 처리량이 중요하고 개별 메시지 유실의 비용이 낮을 때 prefetch/ACK 왕복 오버헤드를 없애는 트레이드오프다. 주문, 결제처럼 정확히 한 번(exactly-once에 가까운) 처리가 필요한 경로에서는 쓰지 않는다.

### Q. Consumer ACK와 Publisher Confirm을 둘 다 켰는데도 메시지가 유실될 수 있는 경우는?
Classic queue는 durable 선언과 persistent 메시지, publisher confirm이 재시작 보존의 기본 조합이다. Quorum queue는 delivery mode와 무관하게 메시지를 디스크에 기록하고 과반 복제 확인 후 confirm한다. 그래도 unroutable 메시지에도 confirm ACK가 가능하므로 mandatory/returns를 확인해야 하고, TTL·삭제 정책·복제 다수의 디스크 손실·처리 전 ACK는 별도 유실 원인이다. 두 ACK만으로 종단 exactly-once가 되지는 않는다.

### Q. `basic.reject`와 `basic.nack`의 차이는 언제 의미가 있는가?
같은 채널에 전달 태그 1·2·3이 있고 작업 3만 끝났다고 하자. RabbitMQ 4.4.1에서 태그 3을 확인한 뒤 채널을 닫아, 끝나지 않은 작업이 다시 배달되는지 비교했다.

| 태그 3에 보낸 확인 | 확인되는 전달 | 채널을 닫은 뒤 다시 받은 작업 |
|---|---|---|
| `basic.ack(3, multiple=false)` | 3 | 1, 2 |
| `basic.ack(3, multiple=true)` | 1, 2, 3 | 없음 |

거부도 범위가 중요하다. `basic.reject`는 한 건, `basic.nack(multiple=true)`는 해당 태그까지 같은 채널에 남은 미확인 전달을 묶어 거부한다. 병렬 처리로 완료 순서가 섞이면 개별 확인을 쓰거나, 끝난 작업이 **앞에서부터 끊김 없이 이어지는 구간**까지만 묶는다. RabbitMQ 4.3 quorum 큐에서 재큐잉하면 `basic.reject`는 실패 `delivery-count`를 늘리고 `basic.nack`은 늘리지 않는다.

### Q. prefetch_count를 1로 설정하는 것과 크게(예: 100) 설정하는 것의 실무적 판단 기준은?
한 구독이 한 번에 작업 하나만 실행한다면 **1**은 느린 소비자가 다른 작업까지 미리 가져가 쌓아 두는 일을 줄인다. 대신 작업을 끝낸 뒤 ACK가 브로커에 도착하고 다음 메시지가 올 때까지 워커가 빌 수 있다.

**100**은 이전 작업의 ACK를 기다리는 동안에도 다음 전달을 미리 받을 수 있는 한도다. 브로커가 100개씩 묶어 보내는 설정은 아니다. 값만 올려도 처리량이 늘어나는지, 미확인 건수·워커 내부 대기·메모리만 늘어나는지 같은 부하에서 비교한다.

## 관련 개념
- [Exchange와 Queue 바인딩](Exchange와%20Queue%20바인딩.md)
- [Dead Letter Queue](../메시지%20큐%20운영/Dead%20Letter%20Queue.md)
- [캐시와 DB 정합성](../../캐시/분산%20캐시%20이슈/캐시와%20DB%20정합성.md)

## 참고 자료

- [RabbitMQ Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch) — 같은 채널의 여러 구독에 각각 적용되는 미확인 전달 한도.
- [Consumer ACK and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.3의 ACK 범위·confirm 조건·prefetch 2000, 4.4 문서 When Publishes Are Confirmed 절의 라우팅 실패 confirm과 mandatory return 순서.
- [Negative Acknowledgements](https://www.rabbitmq.com/docs/nack) — 채널의 미확인 전달을 묶어서 거부하는 multiple 플래그 범위.
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.3의 영속화·nack/reject 차이와 소비자별 timeout 설정, 4.4의 시간 초과·채널 종료에 따른 재전달 카운터와 delivery-limit.
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — RabbitMQ 4.3, x-death는 dead-letter 이력.
- [Java Client API Guide](https://www.rabbitmq.com/client-libraries/java-api-guide) — Java 클라이언트 5.x의 채널 동시성·비동기 개별 ACK, Automatic Recovery 절의 연결 단절 중 발행과 재전송 경계.
- [Spring AMQP Correlated Publisher Confirms and Returns](https://docs.spring.io/spring-amqp/reference/amqp/template.html#template-confirms) — 4.1.2의 confirm·returns 설정, `CorrelationData.getReturned()`와 ACK future 완료 순서.
- [Listener Container Configuration](https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html) — NONE/AUTO/MANUAL.
- [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#amqp-09-support-moved) — AMQP 0-9-1 starter·패키지 이동과 spring.rabbitmq 설정 유지.
- [RabbitMQ Reliability](https://www.rabbitmq.com/docs/reliability) — confirm 유실과 발행 재전송, redelivered의 전달 단위 의미.
- [RabbitMQ Consumers](https://www.rabbitmq.com/docs/consumers) — 소비자가 취소한 뒤 미확인 전달의 상태, RabbitMQ 4.3+의 ACK 시간 초과와 재전달 설정.
- [AMQP 0-9-1 `queue.purge`](https://github.com/rabbitmq/amqp-0.9.1-spec/blob/main/xml/amqp0-9-1.extended.xml#L1951-L1966) — 큐를 비울 때 이미 전달한 미확인 메시지의 보존.
- [RabbitMQ Queue Overflow Behaviour](https://www.rabbitmq.com/docs/maxlength#overflow-behaviour) — RabbitMQ 4.4에서 일부 큐가 거부한 발행의 NACK과 나머지 큐의 수락.
- [CorrelationData 4.1.2 고정 소스](https://github.com/spring-projects/spring-amqp/blob/v4.1.2/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/connection/CorrelationData.java) — 실제 조회 API는 `getReturned()`이며 반환 정보는 future 완료 전에 채워진다.
- [CachingConnectionFactory 4.1.2 소스](https://raw.githubusercontent.com/spring-projects/spring-amqp/v4.1.2/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/connection/CachingConnectionFactory.java) — Spring 컨텍스트가 종료될 때 채널 실행기와 연결을 정리하는 경로.
