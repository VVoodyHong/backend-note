---
category: "메시지 큐/RabbitMQ"
tags: ["messaging", "rabbitmq", "ack", "consumer-acknowledgement", "publisher-confirm", "reliability"]
aliases: ["RabbitMQ Publisher Confirms", "RabbitMQ Consumer Acknowledgements"]
updated: 2026-12-20
---

# 메시지 확인 ACK

## 핵심 정의
주문 메시지의 발행자가 확인 응답(ACK)을 받아도 결제 DB는 비어 있을 수 있다. RabbitMQ에서는 **누가 누구에게 보내는 확인인지**에 따라 뜻이 달라진다.

- **브로커 → 발행자**. 발행자 확인(publisher confirm)은 브로커가 발행을 처리한 결과다. 결제 소비자의 처리 여부는 알 수 없다.
- **소비자 → 브로커**. 소비자 확인(consumer ACK)은 이 전달을 마쳤다는 신호다. 결제 저장이 완료 기준이라면 DB 커밋 뒤 ACK한다. 그사이 [[#Q. 컨슈머가 ACK를 보내기 전에 연결이 끊기면 무슨 일이 일어나는가?|연결이 끊기면]] 같은 결제가 다시 전달될 수 있다.

## 동작 원리 / 구조

### 컨슈머 ACK 흐름
소비자가 수동 확인 모드로 `basic.consume`을 등록하면 브로커가 `basic.deliver`로 주문을 보낸다. 한 연결 안에서 요청과 응답이 오가는 통로를 채널(channel)이라고 한다. 전달 태그(delivery tag)는 **그 채널 안에서** 전달 한 건을 식별한다. 소비자는 받은 채널에서 이 태그로 확인(`basic.ack`)하거나 거부한다(`basic.nack`, `basic.reject`).

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 17
---
sequenceDiagram
    accTitle: RabbitMQ에서 업무 커밋 뒤 ACK하거나 채널이 끊기는 두 경로
    accDescr: 소비자가 업무를 커밋한 뒤 같은 채널로 보낸 ACK를 브로커가 받으면 전달이 끝난다. 커밋은 끝났지만 ACK 전에 채널이 끊기면 브로커가 미확인 메시지를 큐에 돌려놓고 다시 전달할 수 있다.
    participant Q as RabbitMQ 큐
    participant C as 소비자
    participant D as 업무 DB
    Q->>C: basic.deliver · 태그 42
    C->>D: 업무 결과 커밋
    alt 같은 채널에서 ACK
        C->>Q: basic.ack · 태그 42
    else ACK 전에 채널 종료
        Q->>Q: 미확인 전달 재큐잉
    end
```

재큐잉된 메시지는 다시 전달될 수 있다. 커밋이 끝난 상태이므로 다음 소비자는 같은 업무 ID가 처리됐는지 확인한다.

업무 처리에 실패한 경우에는 `basic.nack` 또는 `basic.reject`의 `requeue` 값으로 브로커의 다음 동작을 정한다.

- `requeue=true`이면 가능하면 원래 위치로, 동시 소비 등으로 어렵다면 큐 앞쪽으로 돌려보낸다.
- `requeue=false`이면 설정한 데드 레터 익스체인지(Dead Letter Exchange, DLX)로 보낸다. 설정이 없으면 폐기한다. [[Dead Letter Queue#RabbitMQ에서 DLX로 라우팅하는 조건|격리 큐까지 도착하려면]] 라우팅 키에 맞는 바인딩도 필요하다.

#### 전달 태그가 같아도 채널이 다르면

전달 태그(delivery tag)는 메시지의 업무 ID와 별개다. RabbitMQ 4.4.1에서 업무 ID가 `order-42`인 메시지 하나를 수동 ACK로 받아 다음 결과를 확인했다.

| 한 메시지의 전달 순서 | 브로커와 채널의 상태 |
|---|---|
| A가 메시지를 받아 태그 1을 얻는다. | A의 태그 1은 미확인이다. |
| 미확인 전달이 없는 채널 B에서 태그 1을 ACK한다. | B가 `406 PRECONDITION_FAILED`로 닫힌다. A에서 받은 전달은 여전히 미확인이다. |
| A가 ACK 없이 닫힌 뒤 새 채널 C에서 받는다. | 같은 `order-42`가 재전달된다. 이 예에서는 C에서도 태그 1이 부여됐다. |

이번에는 같은 큐에서 채널 A와 B가 서로 다른 메시지를 하나씩 받았다. 두 채널 모두 태그 1이 미확인 상태다. A에서 받은 태그 번호 1로 **B에서** 단건 ACK를 보낸 뒤 두 채널을 닫았다.

<details>
<summary>새 채널로 다시 읽으면 어느 메시지가 돌아올까?</summary>
<p><strong>A의 메시지만 재전달된다.</strong> 브로커는 ACK를 받은 채널 B에서 태그 1을 찾는다. B의 전달만 확인되고 A의 전달은 미확인 상태로 남는다.</p>
</details>

처리 스레드에 넘길 때는 **받은 채널과 전달 태그**를 함께 보존한다. DB 중복 제거에는 재전달 뒤에도 같은 업무 ID를 쓴다. Redis Streams의 `XACK`는 스트림·그룹·엔트리 ID로 대상을 정하므로 [[Redis Pub-Sub와 Streams#Q. B가 회수한 엔트리를 이전 담당자 A가 뒤늦게 ACK하면?|담당자가 바뀐 뒤에도 이전 담당자가 확인]]할 수 있다.

#### 다른 큐의 미완료 주문까지 승인하는 경우

한 채널에서 두 classic 큐를 수동 확인 모드의 `basic.get`으로 읽었다. 주문 큐의 주문은 태그 1, 감사 큐의 기록은 태그 2였다. 감사만 끝낸 뒤 2번을 ACK하고 채널을 닫았다. RabbitMQ 4.4.1에서 새 채널로 두 큐를 다시 읽었다.

| 태그 2의 `multiple` | 주문 큐 | 감사 큐 |
|---|---|---|
| `false` | 주문 재전달 | 비어 있음 |
| `true` | 비어 있음 | 비어 있음 |

묶음 ACK는 채널에서 해당 태그까지의 미확인 전달을 모두 승인한다. **주문과 감사 큐를 따로 두어도** 한 채널에서 묶으면 아직 처리하지 않은 주문의 재전달까지 막을 수 있다.

### Auto-ack와 Manual ack
자동 확인(auto-ack)에서는 브로커가 메시지를 네트워크로 보내면 전달 책임이 끝난다. [[#Spring의 AUTO와 브로커의 자동 확인|Spring에서 이 동작에 해당하는 설정]]은 `NONE`이다. 소비자가 받자마자 중단되면 미완료 작업이 큐로 돌아오지 않는다. 수동 확인(manual ack)은 업무를 커밋한 뒤 같은 채널에서 확인할 수 있고, 그 사이 연결이 끊기면 재전달될 수 있다.

### Prefetch(QoS)와 미확인 메시지
AMQP 0-9-1에서 소비자가 `basic.consume`으로 구독하고 수동 확인을 쓴다고 하자. `basic.qos`의 prefetch로 **브로커가 전달했지만 아직 확인받지 못한 메시지 수**를 제한한다. RabbitMQ의 기본 범위는 구독별이다. 같은 채널의 구독 A와 B에 `prefetch_count=2`를 적용하면 둘은 각각 두 건까지 받을 수 있다.

RabbitMQ 4.4.1의 classic 큐 두 개에 A용·B용 작업을 세 건씩 넣고 한 채널에서 구독했다.

| 시점 | 구독 A에 전달된 미확인 작업 | 구독 B에 전달된 미확인 작업 |
|---|---|---|
| 첫 전달 | A1, A2 | B1, B2 |
| A1 처리를 마치고 ACK를 보류 | A1, A2 | B1, B2 |
| 브로커가 A1의 개별 ACK를 받음 | A2, **A3** | B1, B2 |

A1의 업무가 끝나도 브로커가 아는 것은 미확인 전달 두 건이다. ACK를 받은 뒤에야 A3을 보냈다. A의 확인은 B의 한도에 영향을 주지 않았다.

직접 가져오는 `basic.get`에는 이 한도가 적용되지 않는다. 같은 실험에서 별도 큐를 수동 확인 모드로 읽자 ACK를 한 번도 보내지 않고 세 건을 연속으로 가져올 수 있었다.

구독에 `prefetch_count=0`을 설정하면 프로토콜상 무제한이다. RabbitMQ의 quorum 큐는 최대 2,000건으로 제한하고 채널 전체에 한도를 거는 global QoS는 지원하지 않는다.

### Publisher Confirm 흐름
채널에서 `confirm.select`로 발행 확인을 켜면 발행자와 브로커가 그 채널의 발행 순번을 1부터 센다. 큐가 메시지를 받아들이는 조건은 큐 종류와 영속성 설정에 따라 다르다. 아래처럼 단건 `basic.ack`가 역순으로 올 수도 있다.

```mermaid
sequenceDiagram
    accTitle: RabbitMQ 발행자가 같은 채널에서 서로 다른 발행 확인을 받는 예
    accDescr: 발행자는 확인 모드를 켜고 첫 메시지에 순번 1, 둘째 메시지에 순번 2를 대응시킨다. 이 예에서는 2의 확인이 먼저 와서 둘째 메시지의 발행 상태를 먼저 갱신한다. 소비자 처리와는 별도다.
    participant P as Producer
    participant B as Broker
    P->>B: confirm.select
    B-->>P: confirm.select-ok
    P->>B: 첫 메시지 발행 (순번 1)
    P->>B: 둘째 메시지 발행 (순번 2)
    B-->>P: 2의 단건 ACK
    B-->>P: 1의 단건 ACK
```

AMQP 트랜잭션(`tx.select`)은 커밋 응답을 동기적으로 기다린다. 일반 발행에서 확인을 기다리는 동안 다음 메시지도 보내고 싶으면 비동기 publisher confirm을 검토한다.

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

RabbitMQ 4.4에서 `mandatory` 발행이 최종적으로 라우팅되지 않으면 브로커는 그 발행의 `basic.return`을 먼저 보내고 확인 ACK를 보낸다. 다른 발행의 확인은 그 사이에도 올 수 있다.

Spring AMQP 4.1.2에서 returns와 confirms를 함께 켜고 발행마다 새 `CorrelationData`를 넘긴다. 반환된 메시지가 있다면 발행 확인이 완료되기 전에 `getReturned()`로 읽을 수 있다.

[[Exchange와 Queue 바인딩#Spring AMQP에서의 선언 예시|주문·감사 큐 두 개만 선언한 구성]]에서 어떤 바인딩에도 맞지 않는 `other`로 발행했다. 위 설정을 쓰는 Spring AMQP 4.1.2 메서드에서 발행 한 건의 결과를 기다린다. 예제는 `throws Exception`으로 대기 예외를 호출자에게 넘긴다.

```java
var correlation = new CorrelationData();
template.convertAndSend("order.exchange", "other", "order-42", correlation);
var confirm = correlation.getFuture().get(5, TimeUnit.SECONDS);
var returned = correlation.getReturned();
System.out.println(confirm.ack());
System.out.println(returned == null ? "없음" : returned.getReplyText());
```

RabbitMQ 4.4.1에서 출력은 `true`와 `NO_ROUTE`였다. `template.setMandatory(false)`로 바꾸고 **첫 줄부터** 다시 실행하자 `true`와 `없음`이었다. 두 번 모두 큐에 들어간 주문은 0건이다.

첫 줄을 건너뛰고 같은 객체를 재사용하자 처음 받은 `NO_ROUTE`가 다시 보였다. 이미 완료된 `Future`를 읽었기 때문이다. 새 객체로 5초 안에 확인을 못 받았다면 그 발행의 결과는 아직 불명확하다.

이 예제에서 `convertAndSend`에 **익스체인지 이름까지 네 인자**를 넘긴 이유가 있다. 첫 인자만 빼고 `("other", "order-42", correlation)`으로 호출하면 자바 컴파일러가 두 오버로드 중 하나를 고르지 못한다. 두 문자열을 라우팅 키와 본문으로 볼 수도 있고, 익스체인지와 라우팅 키로 볼 수도 있기 때문이다.

주문 42의 생성 이벤트처럼 의도한 큐가 여러 개라면 [[Exchange와 Queue 바인딩#^audit-only-confirm|감사 큐만 받아도 발행 확인이 성공하는 경우]]를 확인한다. 주문을 조회할 수 있는 시각은 [[Dead Letter Queue#^scheduled-order-confirm|예약 발행을 확인한 뒤 소비자가 DB를 커밋하는 경우]]에서 비교한다.

#### Spring의 AUTO와 브로커의 자동 확인

`SimpleMessageListenerContainer`나 `@RabbitListener`에서 확인 모드(acknowledge mode)를 정한다. 브로커의 자동 확인에 해당하는 Spring 설정은 `NONE`이다.

| Spring 설정 | 전달을 확인하는 시점 |
|---|---|
| `NONE` | 브로커가 보내면 끝난다. |
| `AUTO` | 컨테이너가 리스너의 정상 반환을 확인해 ACK한다. |
| `MANUAL` | 리스너가 `Channel.basicAck`를 호출한다. |

`AUTO`에서 리스너가 예외를 던지면 오류 처리 정책에 따라 재시도·거부·재큐잉 여부가 갈린다. `RetryTemplate`과 `MessageRecoverer`를 사용한다면 재시도 소진 뒤 처리까지 확인한다.

Spring Boot 4.2에서 이 AMQP 0-9-1 구성(`RabbitTemplate`, `@RabbitListener`)을 유지하려면 `spring-boot-starter-rabbitmq`를 사용한다. `spring-boot-starter-amqp`는 4.2부터 일반 AMQP 1.0용이다. 기존 `spring.rabbitmq.*` 설정 키는 유지되며, Boot 자동 구성 클래스를 직접 참조했다면 `org.springframework.boot.rabbitmq`로 바뀐 패키지를 확인한다.

### 여러 큐 중 일부가 발행을 거부한 경우

RabbitMQ 4.4.1에서 `order-42`를 `mandatory`로 발행해 두 classic 큐에 라우팅했다. 알림 큐는 비어 있었고, `reject-publish`와 길이 한도 1을 설정한 감사 큐에는 `order-41`이 대기 중이었다.

| `order-42` 발행 | 발행 확인 | 42의 사본 · 알림 / 감사 |
|---|---|---:|
| 감사 큐가 가득 찬 상태 | `basic.nack` | 1 / 0 |
| 감사 큐의 41이 미확인일 때 재발행 | `basic.ack` | 2 / 1 |

classic 큐의 길이는 **전달 대기 중인 메시지**만 센다. 소비자가 41을 받고 아직 ACK를 보내지 않았어도 감사 큐에는 42를 받을 자리가 생겼다. 감사 큐에서 42를 꺼낸 뒤 41을 받은 채널을 닫자 41이 재전달됐다.

첫 발행에서 `basic.return`은 없었고 알림 큐가 받은 사본도 남았다. 알림 큐를 두 번째 발행 뒤 읽었을 때 두 사본의 `redelivered`가 모두 `false`였다. 재발행할 때 같은 업무 이벤트 ID를 유지하면 소비자가 중복 효과를 막을 수 있다.

### 연결 복구와 발행 재전송은 별개다

RabbitMQ Java 클라이언트 5.x가 연결을 복구해도 단절 중 `basicPublish`한 메시지를 대신 보내 주지 않는다. 발행 의도는 업무 변경과 함께 [[트랜잭셔널 아웃박스]]에 남기고 확인받지 못한 발행을 추적한다.

브로커에 메시지가 남고 confirm만 유실됐다면 재발행으로 새 사본이 생긴다. [[#여러 큐 중 일부가 발행을 거부한 경우|발행이 거부된 경우]]에도 이미 받은 큐에 사본이 남을 수 있다.

## 실무 관점
- **업무 커밋과 ACK 사이를 확인한다.** ACK를 먼저 보내고 DB 저장에 실패하면 큐에서 같은 작업을 다시 받을 수 없다. ACK가 누락되면 미확인 전달이 쌓여 prefetch 한도에 걸린다.
- **발행 확인을 기다리는 위치**. 건마다 기다리면 다음 발행도 멈춘다. 여러 건을 연이어 보내고 비동기 confirm을 발행 순번과 대조할 수 있다.
- **반복 실패**. 매번 실패하는 메시지(poison message)를 곧바로 돌려보내면 정상 작업까지 밀릴 수 있다. [[Dead Letter Queue#재전달 시각과 실패 횟수|언제 다시 시도하고 몇 번 실패하면 격리할지]] 정한다.
- **병렬 처리의 ACK 범위를 정한다.** [[#다른 큐의 미완료 주문까지 승인하는 경우|미완료 작업을 건너뛰어 확인]]해야 한다면 개별 ACK를 쓴다. Java 클라이언트에서는 여러 스레드가 같은 채널을 동시에 조작하지 않도록 채널 사용을 직렬화하거나 작업 단위로 분리한다.
- **대기와 미확인 전달을 큐별로 구분한다.** 미확인 건수가 줄지 않으면 같은 주문의 업무 완료 시각과 ACK 전송 기록을 대조한다. 발행 확인 실패와 반환 건수는 따로 본다.

### 큐 비우기와 이미 전달한 메시지

RabbitMQ 4.4.1에서 큐에 A·B·C를 넣고 수동 ACK 소비자 하나에 `prefetch=1`을 적용했다. A를 받은 뒤 ACK 전에 `queue.purge`를 호출하자 classic과 quorum 큐 모두 대기 중인 B·C 두 건만 삭제했다.

아래 명령으로 큐 이름, 전달 대기 건수와 ACK 대기 건수를 순서대로 읽었다.

```bash
rabbitmqctl list_queues name \
  messages_ready \
  messages_unacknowledged
```

**전달 대기·미확인**은 A 수신 후 `2·1`, 큐를 비운 뒤 `0·1`, A를 ACK한 뒤 `0·0`이었다. Quorum 큐에서는 통계가 갱신되기 전에 직전 수치가 잠시 보였다.

같은 순서로 큐를 비운 뒤 A를 ACK하지 않고 채널을 닫으면 어떻게 될까? 다른 채널에서 비어 보였던 큐에 A가 돌아와 `redelivered=true`로 전달됐다.

소비자가 직접 `basic.cancel`을 보내는 경우도 A의 미확인 상태는 유지됐다. 브로커는 취소를 처리한 뒤 새 전달을 시작하지 않으며, 이미 전송 중이던 메시지는 도착할 수 있다. 채널을 유지한 상태에서 남은 작업을 ACK하거나, 채널을 닫아 미확인 메시지를 큐로 반환할 수 있다.

### ACK 시간 초과와 재전달 범위

RabbitMQ 4.3부터 전달 확인 시간 제한(delivery acknowledgement timeout)은 quorum queue에서 지원한다. 큐 정책의 `consumer-timeout` 또는 AMQP 0-9-1 큐·소비자의 `x-consumer-timeout`으로 적용 범위를 지정할 수 있다. 시간 제한을 넘기면 브로커가 미확인 전달을 회수한다. 메시지의 보관 기한(TTL), 연결 상태를 확인하는 신호(heartbeat)와는 기준이 다르다.

AMQP 0-9-1에서는 `consumer_cancel_notify`를 지원하면 해당 소비자만 취소되고, 같은 채널의 다른 소비자는 미확인 전달을 계속 처리할 수 있다. 이를 지원하지 않으면 `PRECONDITION_FAILED`로 해당 채널이 닫히고, 같은 채널의 다른 소비자에게 전달된 미확인 항목도 반환된다.

RabbitMQ 4.4.1의 quorum 큐에서 **무엇 때문에 반환됐는지**에 따라 [[Dead Letter Queue#같은 메시지를 세 번 돌려보낸 결과|획득·실패 횟수]]가 다르게 변했다.

- 시간 초과로 회수한 메시지는 다시 받을 때 획득 횟수(`x-acquired-count`)만 늘었다.
- 채널이 닫혀 함께 돌아온 다른 소비자의 메시지는 실패 횟수(`x-delivery-count`)도 늘어 `delivery-limit`에 반영됐다.

반복 시간 초과를 찾으려면 ACK 지연과 미확인 전달도 본다. 브로커가 메시지를 회수해도 소비자의 DB·외부 API 작업은 계속될 수 있어 멱등 처리가 필요하다.

## 심화 Q&A

### Q. 컨슈머가 ACK를 보내기 전에 연결이 끊기면 무슨 일이 일어나는가?
수동 ACK를 쓰는 채널의 종료를 브로커가 감지하면 그 채널의 미확인 전달을 다시 큐에 넣는다. 이후 큐·메시지가 보존되고 받을 소비자가 있으면 같은 소비자나 다른 소비자에게 재전달될 수 있다. TTL, 큐 삭제, quorum 큐의 delivery limit 같은 정책도 영향을 준다.

같은 구독에서 이미 반영한 결제라면 갱신을 건너뛰고 **이번 전달**을 ACK한다. [[멱등성과 메시지 순서 보장#같은 결제 이벤트를 두 번 받으면|결제 SQL이 0행을 갱신한 경우]]에는 대상 행이 없었는지도 확인한다.

### Q. 나중에 보낸 메시지의 확인이 먼저 오면 어떻게 대응할까?
발행자는 같은 채널의 발행 번호로 응답을 맞춘다. `multiple=true`인 ACK는 그 번호까지의 미확인 발행을 함께 확인한다. 메시지마다 도착한 큐의 부하와 영속화 조건이 달라 나중에 보낸 메시지가 먼저 확인될 수 있다.

### Q. 자동 확인을 써도 되는 작업은?
메트릭 수집처럼 일부 표본을 잃어도 되는 작업에는 브로커의 자동 확인(`no_ack=true`)을 쓸 수 있다. [[#Spring의 AUTO와 브로커의 자동 확인|Spring AMQP의 확인 모드]]로는 `NONE`이다. 브로커가 전송과 동시에 확인을 끝내므로 결제처럼 DB 커밋 전에 소비자가 멈추면 메시지를 다시 받아야 하는 작업에는 맞지 않는다.

### Q. 발행과 소비를 모두 확인해도 유실될까?
소비자가 ACK를 보낸 뒤 DB 커밋 전에 멈추면 발행자도 소비자도 확인을 마쳤지만 주문은 남지 않는다. 발행 단계에서 [[#Spring AMQP에서의 설정|NO_ROUTE로 반환된 뒤 confirm ACK를 받은 주문]]은 어느 큐에도 들어가지 않았다. `mandatory`로 발행하고 반환 여부도 확인한다.

재시작 뒤에도 메시지를 보존하려면 classic 큐에는 durable 선언과 persistent 메시지, 발행 확인을 함께 쓴다. Quorum 큐는 전달 모드와 관계없이 디스크에 기록하고 과반이 복제한 뒤 발행을 확인한다. TTL 만료·큐 삭제·복제본 다수의 디스크 손실도 따로 살핀다.

### Q. `basic.reject`와 `basic.nack`의 차이는 언제 의미가 있는가?
한 건만 거부할 때는 `basic.reject`와 `basic.nack`을 모두 쓸 수 있다. 세 번째 작업이 실패했을 때 앞서 받은 미확인 작업까지 묶어 거부하려면 `basic.nack`의 `multiple` 옵션을 쓴다.

RabbitMQ 4.4.1에서 DLX가 없는 classic 큐의 작업 1·2·3을 한 채널로 받아 같은 번호의 전달 태그를 얻었다. 태그 3을 `requeue=false`로 거부한 뒤 채널을 닫았다.

| 거부 방식 | 거부된 작업 | 다시 받은 작업 |
|---|---|---|
| `basic.reject` | 3 | 1·2 |
| `basic.nack` 묶음 | 1·2·3 | 없음 |

두 번째 행은 `multiple=true`다. 아직 끝나지 않은 1·2까지 거부했다. `basic.ack`로 성공을 확인할 때도 같은 범위가 적용된다. 병렬 처리에서는 개별 확인하거나 완료가 앞에서부터 끊김 없이 이어진 구간만 묶는다.

다시 큐로 돌려보내는 경우에는 [[Dead Letter Queue#같은 메시지를 세 번 돌려보낸 결과|quorum 큐에서 실패 횟수를 세는 방식]]도 다르다.

### Q. prefetch를 1과 100 중 어떻게 고를까?
한 번에 한 건씩 처리할 때 `prefetch_count=1`로 두면 느린 워커가 뒤 작업을 미리 가져가 쌓아 두는 일을 줄일 수 있다. 대신 작업을 끝낸 뒤 ACK가 브로커에 도착하고 다음 메시지가 올 때까지 워커가 빌 수 있다.

`prefetch_count=100`이면 처리 중인 1건도 미확인 한도에 들어간다. 다른 미확인 작업이 없다면 최대 99건을 더 받을 수 있다. 같은 부하에서 처리량과 함께 미확인 건수·워커 내부 대기·메모리를 비교한다.

## 관련 개념
- [Exchange와 Queue 바인딩](Exchange와%20Queue%20바인딩.md)
- [Dead Letter Queue](../메시지%20큐%20운영/Dead%20Letter%20Queue.md)
- [Competing Consumers 패턴](../메시징%20패턴/Competing%20Consumers%20패턴.md) — 워커를 추가하면 기존 워커의 미확인 작업도 나눠 받을 수 있을까?

## 참고 자료

### 소비자 확인과 prefetch

- [Consumer ACK and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.4의 ACK 범위, 채널 종료에 따른 재큐잉, prefetch 최대 2,000, 라우팅 실패 시 confirm과 mandatory return 순서.
- [Negative Acknowledgements](https://www.rabbitmq.com/docs/nack) — 채널의 미확인 전달을 묶어서 거부하는 multiple 플래그 범위.
- [RabbitMQ Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch) — 같은 채널의 여러 구독에 각각 적용되는 미확인 전달 한도.
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.3의 영속화·nack/reject 차이와 소비자별 timeout 설정, 4.4의 시간 초과·채널 종료에 따른 재전달 카운터와 delivery-limit.

### Spring AMQP의 발행과 수신

- [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#amqp-09-support-moved) — AMQP 0-9-1 starter·패키지 이동과 spring.rabbitmq 설정 유지.
- [Spring AMQP Correlated Publisher Confirms and Returns](https://docs.spring.io/spring-amqp/reference/amqp/template.html#template-confirms) — 4.1.2의 confirm·returns 설정, `CorrelationData.getReturned()`와 ACK future 완료 순서.
- [RabbitTemplate 4.1.2 발행 메서드](https://github.com/spring-projects/spring-amqp/blob/v4.1.2/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/core/RabbitTemplate.java#L1175-L1200) — 익스체인지·라우팅 키·본문과 발행 확인 정보를 받는 오버로드.
- [CorrelationData 4.1.2 고정 소스](https://github.com/spring-projects/spring-amqp/blob/v4.1.2/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/connection/CorrelationData.java) — 실제 조회 API는 `getReturned()`이며 반환 정보는 future 완료 전에 채워진다.
- [CachingConnectionFactory 4.1.2의 종료 처리](https://github.com/spring-projects/spring-amqp/blob/v4.1.2/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/connection/CachingConnectionFactory.java#L864-L896) — Spring 컨텍스트가 종료될 때 채널 실행기와 연결을 정리하는 경로.
- [Listener Container Configuration](https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html#acknowledgeMode) — Spring AMQP의 `NONE`·`AUTO`·`MANUAL`에서 확인을 담당하는 주체와 시점.

### 발행 실패와 연결 복구

- [RabbitMQ Queue Length Limit](https://www.rabbitmq.com/docs/maxlength#overview) · [Queue Overflow Behaviour](https://www.rabbitmq.com/docs/maxlength#overflow-behaviour) — RabbitMQ 4.4에서 classic 큐의 길이에 포함되는 메시지, 일부 큐가 거부한 발행의 NACK과 나머지 큐의 수락.
- [RabbitMQ Reliability](https://www.rabbitmq.com/docs/reliability) — confirm 유실과 발행 재전송, redelivered의 전달 단위 의미.
- RabbitMQ Java 5.x [채널 공유](https://www.rabbitmq.com/client-libraries/java-api-guide#concurrency) · [자동 복구의 한계](https://www.rabbitmq.com/client-libraries/java-api-guide#automatic-recovery-limitations) — 채널 동시성, 비동기 개별 ACK와 연결이 끊긴 동안 발행한 메시지의 재전송 책임.

### 큐 비우기와 재전달

- [AMQP 0-9-1 `queue.purge`](https://github.com/rabbitmq/amqp-0.9.1-spec/blob/b8e975a762b8677263ebbbba1e70654b5263af81/xml/amqp0-9-1.extended.xml#L2115-L2126) — 큐를 비울 때 이미 전달한 미확인 메시지의 보존.
- [RabbitMQ `list_queues`](https://www.rabbitmq.com/docs/man/rabbitmqctl.8#list_queues) · [4.4.1 quorum 큐의 통계 조회](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_quorum_queue.erl#L2136-L2141) — 큐별 `messages_ready`와 `messages_unacknowledged`의 의미와 저장된 값 조회.
- [RabbitMQ Consumers](https://www.rabbitmq.com/docs/consumers) — 소비자가 취소한 뒤 미확인 전달의 상태, RabbitMQ 4.3+의 ACK 시간 초과와 재전달 설정.
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — RabbitMQ 4.3, x-death는 dead-letter 이력.
