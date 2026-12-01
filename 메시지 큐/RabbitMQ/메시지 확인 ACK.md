---
category: "메시지 큐/RabbitMQ"
tags: ["messaging", "rabbitmq", "ack", "consumer-acknowledgement", "publisher-confirm", "reliability"]
updated: 2026-12-01
---

# 메시지 확인 ACK

## 핵심 정의
RabbitMQ에서 발행한 주문 메시지가 결제 DB에 저장됐는지 알려면 두 구간을 살펴야 한다.

1. **발행자 확인(publisher confirm)** — 브로커가 발행자에게 메시지 인수 결과를 알린다. 이 시점에 소비자의 결제 처리는 아직 시작되지 않았을 수 있다.
2. **컨슈머 확인(consumer acknowledgement, ACK)** — 소비자가 전달받은 메시지의 처리가 끝났다고 브로커에 알린다. DB 저장 완료가 처리 기준이라면 저장을 마친 뒤 ACK해야 한다.

두 확인은 서로 독립적이다. 외부 DB 커밋과 ACK 사이에 연결이 끊겨 재전달되는 경우에는 소비자 측 중복 처리도 고려한다.

ACK는 단순한 수신 확인이 아니라 소유권 이전(transfer of ownership)의 의미를 갖는다. 브로커가 유효한 ACK를 처리하면 해당 메시지에 대한 책임을 완전히 내려놓고 큐에서 제거하므로, 애플리케이션이 실제로 필요한 처리를 끝내기 전에 ACK를 보내면 안 된다.

## 동작 원리 / 구조

### 컨슈머 ACK 흐름
컨슈머가 `basic.consume`으로 등록되면 브로커는 `basic.deliver`로 메시지를 전달하며, 이때 채널(channel) 단위로 유일한 delivery tag가 함께 부여된다. 컨슈머는 이 delivery tag를 이용해 `basic.ack`(성공), `basic.nack`/`basic.reject`(실패)를 응답한다.

```mermaid
sequenceDiagram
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
- `requeue=false`: 큐에 Dead Letter Exchange(DLX)가 설정되어 있으면 그쪽으로 라우팅되고, 없으면 메시지가 그대로 폐기된다.

### Auto-ack와 Manual ack
`basic.consume`에 `no_ack=true`(auto-ack)를 주면 브로커는 네트워크로 전송하는 단계에서 처리 완료로 간주하고 큐에서 제거한다. 처리 속도는 빠르지만 컨슈머가 받은 직후 크래시하면 메시지가 유실된다. 신뢰성이 필요한 실무 코드는 거의 항상 manual ack를 쓴다.

### Prefetch(QoS)와 미확인 메시지
`basic.qos(prefetch_count=N)`는 `basic.consume` 구독에서 컨슈머가 ACK를 보내지 않은 상태로 동시에 받을 수 있는 미확인(unacknowledged) 메시지 수를 제한한다. 직접 가져오는 `basic.get`에는 수동 ACK 모드라도 prefetch가 적용되지 않으므로 애플리케이션이 미완료 작업 수를 제한해야 한다. AMQP 0-9-1에서 0은 무제한을 뜻하지만 RabbitMQ 4.3 quorum queue는 최대 2,000으로 제한한다. RabbitMQ의 기본 QoS 범위는 소비자별이며 global QoS는 quorum queue에서 지원하지 않는다. prefetch가 크면 미확인 작업과 클라이언트 메모리가 증가한다. prefetch를 너무 크게 잡으면 한 컨슈머가 메시지를 몰아 받은 채 느리게 처리해 다른 컨슈머는 굶는 불균형이 생기고, 너무 작게 잡으면(특히 1) 왕복 지연 때문에 처리량이 떨어진다.

### Publisher Confirm 흐름
채널에서 `confirm.select`를 호출하면 confirm 모드로 전환되고, 이후 발행되는 메시지마다 브로커와 클라이언트가 1부터 순차 증가하는 시퀀스 번호를 카운트한다. 브로커는 라우팅 결과·큐 유형·메시지 영속성에 따른 수락 조건이 충족되면 `basic.ack`(단건 또는 `multiple=true`로 구간 일괄)를 비동기로 돌려준다. 아무 큐에도 라우팅하지 못한 발행에도 confirm ACK가 가능하다.

```mermaid
sequenceDiagram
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
- **Publisher confirm 없이 발행만 하면 "발행 성공 = 브로커 도착"이 아니다.** 네트워크 단절 중 발행된 메시지는 클라이언트도 브로커도 인지하지 못한 채 유실될 수 있다. 금전/주문처럼 유실이 치명적인 도메인은 confirm을 반드시 켠다.
- **성능 트레이드오프**: publisher confirm을 켜면 처리량이 다소 감소하지만(배치 발행 시 감소 폭은 크지 않은 편으로 보고됨) 신뢰성이 크게 올라간다. 동기 confirm(발행마다 대기)은 매우 느리므로, 배치 단위로 비동기 confirm 콜백을 모아 처리하는 방식을 쓴다.
- **requeue 무한 루프 주의**: 처리 중 예외가 나서 매번 `nack(requeue=true)`만 반복하면 같은 메시지가 무한히 재전달되며 CPU와 로그를 잠식한다. 재시도 횟수를 헤더에 기록하고 임계치를 넘으면 DLX로 보내는 패턴(DLX를 실제 거친 경우 `x-death` 활용)을 설계한다. 단순 requeue는 `x-death`를 늘리지 않는다. Quorum queue는 별도 delivery-limit을 제공하지만 4.3의 `basic.nack` 반환은 실패 delivery-count를 늘리지 않으므로 횟수 제한·지연 정책을 별도로 확인한다.
- **manual ack 컨슈머에서 채널을 스레드 간 공유하지 않는다.** delivery tag는 받은 채널에서만 유효하다. 원래 채널을 캡처하는 것만으로 동시성이 안전해지지는 않는다. Java 클라이언트에서 다른 스레드가 완료 ACK를 보낼 때 `multiple=false`로 개별 확인하고 중복 ACK·채널 수명·동시 발행을 통제하거나 컨테이너의 비동기 지원을 사용한다.
- **모니터링 포인트**: unacked 메시지 수(`rabbitmqctl list_queues messages_unacknowledged`)가 지속적으로 증가하면 컨슈머 처리 지연이나 ACK 누락 버그를 의심해야 한다. confirm 실패율과 반환(returned) 메시지 수도 함께 관찰한다.

### ACK 시간 초과와 재전달 범위

RabbitMQ 4.3부터 전달 확인 시간 제한(delivery acknowledgement timeout)은 quorum queue에서 지원한다. 큐 정책의 `consumer-timeout` 또는 AMQP 0-9-1 큐·소비자의 `x-consumer-timeout`으로 적용 범위를 지정할 수 있다. 브로커의 미확인 전달을 회수하는 시간이며 메시지 만료와 연결 상태는 TTL·heartbeat로 별도 관리한다.

AMQP 0-9-1에서는 `consumer_cancel_notify`를 지원하면 해당 소비자만 취소되고, 같은 채널의 다른 소비자는 미확인 전달을 계속 처리할 수 있다. 이를 지원하지 않으면 `PRECONDITION_FAILED`로 해당 채널이 닫히고, 같은 채널의 다른 소비자에게 전달된 미확인 항목도 반환된다.

RabbitMQ 4.4.1 quorum queue에서 시간 초과로 직접 반환된 전달은 재전달 시 획득 횟수(`x-acquired-count`)만 증가한다. 채널이 닫히면서 함께 반환된 다른 소비자의 미확인 전달은 실패 횟수(`x-delivery-count`)도 증가해 delivery-limit에 반영된다. 반복 시간 초과를 발견하려면 실패 횟수 한도 외에도 ACK 지연과 미확인 전달을 관측한다. 브로커가 전달을 회수한 뒤에도 기존 DB·외부 API 작업은 계속 실행될 수 있어 멱등 처리가 필요하다.

## 심화 Q&A

### Q. 컨슈머가 ACK를 보내기 전에 연결이 끊기면 무슨 일이 일어나는가?
해당 컨슈머의 채널/커넥션이 끊기면 브로커는 그 채널에서 미확인 상태였던 모든 메시지를 자동으로 다른(또는 재연결된) 컨슈머에게 재전달한다. 큐와 메시지가 보존되어 있다면 재전달 대상이지만, TTL·큐 삭제·복제 손실·delivery-limit 정책으로 폐기될 수도 있다. 또한 처리 로직이 멱등(idempotent)하지 않다면 같은 메시지가 두 번 처리될 위험이 있다.

### Q. Publisher confirm의 ACK가 발행 순서와 다르게 도착할 수 있다는데, 왜 이런 설계를 택했는가?
브로커 내부에서 메시지마다 라우팅 대상 큐 수, 영속화 여부, 큐의 부하가 달라 처리 완료 시점이 제각각이기 때문이다. 순서를 강제로 맞추려면 브로커가 내부적으로 직렬화(serialize)해야 해 처리량이 떨어진다. 대신 `multiple=true`가 붙은 ACK는 "이 시퀀스 번호까지 전부 확인됨"을 의미하므로, 애플리케이션은 개별 순서에 의존하지 않고 시퀀스 번호 범위로 처리하면 된다.

### Q. Auto-ack(no_ack=true)를 쓰면서도 안전하게 쓸 수 있는 상황이 있는가?
메시지 유실이 허용되는 로그 수집, 메트릭 전송처럼 최선 노력(best-effort) 전달로 충분한 경우에 한해 쓸 수 있다. 처리량이 중요하고 개별 메시지 유실의 비용이 낮을 때 prefetch/ACK 왕복 오버헤드를 없애는 트레이드오프다. 주문, 결제처럼 정확히 한 번(exactly-once에 가까운) 처리가 필요한 경로에서는 쓰지 않는다.

### Q. Consumer ACK와 Publisher Confirm을 둘 다 켰는데도 메시지가 유실될 수 있는 경우는?
Classic queue는 durable 선언과 persistent 메시지, publisher confirm이 재시작 보존의 기본 조합이다. Quorum queue는 delivery mode와 무관하게 메시지를 디스크에 기록하고 과반 복제 확인 후 confirm한다. 그래도 unroutable 메시지에도 confirm ACK가 가능하므로 mandatory/returns를 확인해야 하고, TTL·삭제 정책·복제 다수의 디스크 손실·처리 전 ACK는 별도 유실 원인이다. 두 ACK만으로 종단 exactly-once가 되지는 않는다.

### Q. `basic.reject`와 `basic.nack`의 차이는 언제 의미가 있는가?
`basic.reject`는 한 번에 한 전달을 거부한다. `basic.nack(multiple=true)`는 같은 채널에서 지정한 delivery tag 이하의 미확인 전달을 모두 거부한다. `basic.ack(multiple=true)`도 그 범위를 한꺼번에 확인하므로, 5·7번만 완료되고 6번이 진행 중이면 7번까지 묶어서 ACK할 경우 6번까지 제거될 수 있다. 완료 순서가 섞인 경우 각 전달을 `multiple=false`로 확인하거나, 같은 방식으로 처리해도 되는 미확인 연속 구간만 묶는다. RabbitMQ 4.3 quorum queue에서 requeue하는 `basic.reject`는 실패 delivery-count를 증가시키고 `basic.nack`은 증가시키지 않는 차이도 있다.

### Q. prefetch_count를 1로 설정하는 것과 크게(예: 100) 설정하는 것의 실무적 판단 기준은?
prefetch=1은 컨슈머 간 작업 분배(work distribution)가 균등해져 느린 작업과 빠른 작업이 섞여 있을 때 유리하지만, 매 메시지마다 브로커와의 왕복(ACK 후 다음 메시지 수신)이 필요해 네트워크 지연이 큰 환경에서는 처리량 손해가 크다. 처리 시간이 균일하고 처리량이 중요하다면 prefetch를 높여 배치로 받아 처리하는 편이 유리하며, 실무에서는 워커별 처리 시간 편차를 보고 값을 튜닝한다.

## 관련 개념
- [[Exchange와 Queue 바인딩]]
- [[Dead Letter Queue]]
- [[캐시와 DB 정합성]]

## 참고 자료

- [Consumer ACK and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.3의 ACK 범위·confirm 조건·prefetch 2000, 4.4 문서 When Publishes Are Confirmed 절의 라우팅 실패 confirm과 mandatory return 순서.
- [Negative Acknowledgements](https://www.rabbitmq.com/docs/nack) — 채널의 미확인 전달을 묶어서 거부하는 multiple 플래그 범위.
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.3의 영속화·nack/reject 차이와 소비자별 timeout 설정, 4.4의 시간 초과·채널 종료에 따른 재전달 카운터와 delivery-limit.
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — RabbitMQ 4.3, x-death는 dead-letter 이력.
- [Java Client API Guide](https://www.rabbitmq.com/client-libraries/java-api-guide) — Java 클라이언트 5.x의 채널 동시성·비동기 개별 ACK, Automatic Recovery 절의 연결 단절 중 발행과 재전송 경계.
- [Spring AMQP Correlated Publisher Confirms and Returns](https://docs.spring.io/spring-amqp/reference/amqp/template.html#template-confirms) — 4.1.2의 confirm·returns 설정, `CorrelationData.getReturned()`와 ACK future 완료 순서.
- [Listener Container Configuration](https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html) — NONE/AUTO/MANUAL.
- [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#amqp-09-support-moved) — AMQP 0-9-1 starter·패키지 이동과 spring.rabbitmq 설정 유지.
- [RabbitMQ Reliability](https://www.rabbitmq.com/docs/reliability) — confirm 유실과 발행 재전송, redelivered의 전달 단위 의미.
- [RabbitMQ Delivery Acknowledgement Timeout](https://www.rabbitmq.com/docs/consumers#acknowledgement-timeout) — RabbitMQ 4.3+ 적용 큐, AMQP 0-9-1 소비자 취소·채널 종료, 재전달과 정책 설정.
- [RabbitMQ Queue Overflow Behaviour](https://www.rabbitmq.com/docs/maxlength#overflow-behaviour) — RabbitMQ 4.4에서 일부 큐가 거부한 발행의 NACK과 나머지 큐의 수락.
- [CorrelationData 4.1.2 고정 소스](https://github.com/spring-projects/spring-amqp/blob/v4.1.2/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/connection/CorrelationData.java) — 실제 조회 API는 `getReturned()`이며 반환 정보는 future 완료 전에 채워진다.
