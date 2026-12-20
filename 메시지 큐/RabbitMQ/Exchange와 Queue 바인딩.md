---
category: "메시지 큐/RabbitMQ"
tags: ["messaging", "rabbitmq", "exchange", "binding", "routing-key", "amqp"]
aliases: ["Routing Key", "라우팅 키"]
updated: 2026-12-20
---

# Exchange와 Queue 바인딩

## 핵심 정의
RabbitMQ 4.4의 AMQP 0-9-1 프로토콜에서 발행자(producer)가 익스체인지(exchange)에 메시지를 보내면 익스체인지가 목적지를 골라 전달한다. 큐(queue)는 전달받은 메시지를 보관한다. 익스체인지에서 큐나 다른 익스체인지로 가는 조건을 바인딩(binding)이라고 한다.

## 동작 원리 / 구조

### 익스체인지 타입별 라우팅 규칙

주문 큐(`order-queue`)에는 `order.*`, 감사 큐(`audit-queue`)에는 `order.created.#`를 바인딩 키로 썼다. RabbitMQ 4.4.1에서 같은 라우팅 키(routing key) `order.created.eu`로 한 번씩 발행하고 익스체인지 타입별 도착 건수를 비교했다.

| 타입 | 주문 큐 | 감사 큐 |
|---|---:|---:|
| Direct | 0건 | 0건 |
| Fanout | 1건 | 1건 |
| Topic | 0건 | 1건 |

- **Direct**는 키 전체가 같아야 한다. 주문 큐의 `*`도 문자 그대로 비교한다. 실제 발행 키를 `order.*`로 바꾸자 주문 큐에만 한 건이 들어왔다.
- **Fanout**은 키를 무시하고 연결한 큐마다 한 건씩 보낸다.
- **Topic**은 점으로 나눈 부분을 비교한다. `*`는 한 부분, `#`는 0개 이상에 맞는다. `order` 뒤에 `created`와 `eu` 두 부분이 있어 주문 큐는 받지 못했다.
- **Headers**는 메시지 헤더(header)의 값을 검사한다. [[#Q. 헤더 조건 중 하나만 맞아도 메시지를 받을까?|헤더 조건을 하나만 맞춘 경우]]

같은 Topic 바인딩에서 마지막 `.eu`를 빼면 두 큐가 모두 받는다.

```mermaid
flowchart TD
    accTitle: 주문 생성 한 건이 두 개의 RabbitMQ 큐로 라우팅되는 조건
    accDescr: 토픽 익스체인지는 order.created가 order.*와 order.created.#에 모두 맞아 주문 큐와 감사 큐에 각각 전달한다. 두 큐의 소비자가 각자 한 사본을 받는다.
    P["Producer<br/>routing key: order.created"] --> E["Topic exchange"]
    E -->|order.*| Q1["order-queue"]
    E -->|order.created.#| Q2["audit-queue"]
    Q1 --> C1["Consumer A"]
    Q2 --> C2["Consumer B"]
```

| 발행한 키 | 받은 큐 |
|---|---|
| `order.created` | 주문 큐와 감사 큐. `#`가 빈 뒤쪽과도 일치한다. |
| `order.cancelled` | 주문 큐만. |
| `order.created.eu` | 감사 큐만. `created.eu`는 두 부분이다. |

주문 큐에 `order.#`도 연결하면 `order.created`가 주문 큐의 두 조건에 모두 맞는다. 같은 바인딩을 중복 선언해도, 서로 다른 조건 두 개가 일치해도 한 발행에서 주문 큐와 감사 큐는 각각 **한 건**을 받았다.

#### 감사 큐만 받아도 주문 발행이 성공할까?

원래 바인딩으로 돌아가 발행 확인(publisher confirm)을 켰다. 표의 ACK는 브로커가 발행자에게 보낸 확인 응답이다. 주문 42의 생성 이벤트 `order-42`를 키 `order.created`로 발행하고, 목적지가 없으면 돌려받도록 `mandatory=true`로 설정했다. 매번 두 큐를 모두 읽고 다음 발행 전에 바인딩을 하나씩 제거했다. ^audit-only-confirm

| 남은 바인딩 | 발행자가 받은 결과 | 주문 큐 / 감사 큐 |
|---|---|---|
| 주문·감사 | confirm ACK, 반환 없음 | 1건 / 1건 |
| 감사만 | confirm ACK, 반환 없음 | 0건 / 1건 |
| 없음 | `312 NO_ROUTE` 반환 뒤 confirm ACK | 0건 / 0건 |

주문 큐 바인딩이 빠져도 감사 큐가 받으면 발행자의 첫 신호는 같다. 주문 처리가 시작되지 않았을 때는 의도한 큐의 바인딩과 유입을 확인한다.

### 바인딩의 내구성(durability)
바인딩의 내구성은 출발지와 목적지의 설정을 따른다. 둘 다 내구성(durable)이 있으면 바인딩도 재시작 뒤 남는다. 이를 완전 내구성(fully durable)이라고 한다. 큐 안의 메시지가 남는지는 큐 타입과 발행할 때의 영속성 설정도 확인한다.

내구성 있는 익스체인지와 임시(transient) 큐 사이의 바인딩은 반내구성(semi-durable)의 예다. 둘 다 임시이면 완전 임시(fully transient)다. RabbitMQ 문서는 두 종류의 지원을 향후 제거할 예정이라고 안내한다.

### 기본 익스체인지(default exchange)
이름이 빈 문자열(`""`)인 기본 익스체인지는 Direct 타입이다. 큐를 선언하면 자동으로 큐 이름을 키로 연결한다. `basic.publish`에 익스체인지 `""`와 라우팅 키 `order-queue`를 넘기면 주문 큐가 받는다.

### alternate exchange가 mandatory 반환을 대신하는 경우

RabbitMQ 4.4.1에서 토픽 익스체인지에 [[#익스체인지 타입별 라우팅 규칙|주문·감사 큐의 처음 두 바인딩]]을 다시 연결했다. 원래 경로가 없으면 대신 보낼 대체 익스체인지(Alternate Exchange, AE)를 지정하고 여기에 미분류 큐를 연결했다. 목적지가 없으면 돌려받도록 `mandatory=true`로 발행하고 매번 세 큐를 읽었다.

| 발행 키 | 원래 받은 큐 | 미분류 큐 |
|---|---|---:|
| `order.created` | 주문·감사 | 0건 |
| `order.created.eu` | 감사 | 0건 |
| `shipment.created` | 없음 | 1건 |

세 번 모두 발행 확인 ACK를 받았고 `basic.return`은 없었다. 감사 큐 한 곳만 받아도 대체 경로는 쓰이지 않는다. 마지막 발행은 미분류 큐까지 전달돼 라우팅에 성공했다. 의도한 서비스의 누락을 찾으려면 각 큐의 유입량과 처리 완료도 본다.

대체 경로는 발행 시 목적지를 못 찾을 때 쓴다. 큐에 이미 들어간 뒤 거부·만료된 메시지의 이동은 [[Dead Letter Queue#RabbitMQ에서 DLX로 라우팅하는 조건|데드 레터 익스체인지(DLX)]]가 맡는다. 빈 이름의 기본 익스체인지는 AE를 지원하지 않는다.

### Spring AMQP에서의 선언 예시
앞 실습과 분리해 `order.exchange`가 없는 가상 호스트(vhost)에서 시작한다. `alternate-exchange` 인자로 대체 경로를 선언한 뒤 같은 이름을 아래처럼 그 인자 없이 다시 선언하면 RabbitMQ 4.4.1이 `406 PRECONDITION_FAILED`로 채널을 닫는다.

Spring 설정 클래스에 다음 빈을 넣는다. `RabbitAdmin`이 [[#익스체인지 타입별 라우팅 규칙|주문·감사 큐와 두 바인딩]]을 선언하면 `order.created`는 양쪽에, `order.cancelled`는 주문 큐에만 도착한다.

```java
@Bean
public Declarables orderRouting() {
    TopicExchange exchange = new TopicExchange("order.exchange", true, false);
    Queue orders = QueueBuilder.durable("order-queue").build();
    Queue audit = QueueBuilder.durable("audit-queue").build();

    return new Declarables(exchange, orders, audit,
            BindingBuilder.bind(orders).to(exchange).with("order.*"),
            BindingBuilder.bind(audit).to(exchange).with("order.created.#"));
}
```

### 큐 선언 변경과 재시작 경계

RabbitMQ 4.3.0부터는 **비내구성**(non-durable)이면서 **비독점**(non-exclusive)인 classic 큐를 기본 설정으로 만들 수 없다. 재시작 후 유지할 큐는 `durable`, 연결 수명에 묶인 임시 큐는 `exclusive`로 선언한다. 공유 임시 큐라면 `durable` 큐에 큐 자체의 만료 시간(TTL) 등 정리 정책을 둔다.

`exclusive`·`auto-delete` 큐에 고정 이름을 재사용하면 재연결 시 새 선언과 이전 큐 삭제가 겹칠 수 있어 서버가 생성한 이름이 적합하다.

앱이 같은 이름으로 큐를 다시 선언해도 기존 큐의 `durable` 같은 속성은 바뀌지 않는다. 선언이 기존 속성과 다르면 브로커가 `406 PRECONDITION_FAILED`로 채널을 닫을 수 있다. 먼저 정책으로 바꿀 수 있는 옵션과 선언할 때 고정되는 속성을 구분한다. 큐 타입이나 내구성을 바꿀 때는 새 큐를 준비하고 바인딩과 소비자를 옮긴 뒤 이전 큐에 남은 메시지를 처리한다.

`durable`은 재시작 뒤 큐를 보존할지 정한다. RabbitMQ 4.x에서는 클러스터에 브로커가 여러 대여도 classic queue를 복제하지 않는다. 큐를 맡은 노드가 멈춰도 다른 노드에서 처리를 이어가야 한다면 quorum queue처럼 복제하는 큐를 선택하고 복제본 수를 확인한다.

## 실무 관점
- `order.created` 한 키에만 반응할 여러 큐는 direct로도 구성할 수 있다. `order.*`처럼 앞으로 생길 키까지 한 규칙으로 받으려면 topic 바인딩을 쓴다.
- **발행자의 반환과 채널 오류를 구분한다.** RabbitMQ 4.4.1에서 `mandatory=true`로 존재하는 `order.exchange`에 맞지 않는 키를 보내자 메시지가 반환됐고 채널은 열려 있었다. 익스체인지 이름을 없는 `missing`으로 바꾸자 `404 NOT_FOUND`로 채널이 닫혔다.
- Spring AMQP의 연결 팩토리에 `setPublisherReturns(true)`를 설정하고 템플릿에서 `setMandatory(true)`와 `setReturnsCallback`을 사용한다. [[메시지 확인 ACK#Spring AMQP에서의 설정|반환된 주문 42의 확인 결과]]처럼 반환 정보와 발행 확인을 함께 본다. 대체 큐로 전달한 메시지는 반환되지 않으므로 그 큐의 유입량도 확인한다.
- 거부되거나 만료된 메시지는 [[Dead Letter Queue#RabbitMQ에서 DLX로 라우팅하는 조건|DLX의 발동 조건과 바인딩]]에 따라 재처리 큐나 알림 큐로 보낼 수 있다.
- **fanout의 복제 단위는 바인딩된 큐다.** 배송 큐 하나에 소비자를 세 대 붙여도 그 큐로의 라우팅은 한 번이다. 별도 감사 큐를 바인딩하면 같은 발행이 두 큐에 각각 들어간다. 일부 큐만 받을 사건이라면 routing key나 헤더의 일치 조건으로 대상을 좁힌다.
- **헤더의 타입도 맞춘다.** RabbitMQ 4.4.1의 headers 익스체인지에 정수 `id=42`를 조건으로 바인딩했다. 같은 키로 보낸 두 메시지 중 헤더가 정수 `42`인 메시지만 들어왔다. 문자열 `"42"`는 일치하지 않았다.
- **익스체인지 간 바인딩**(exchange-to-exchange)으로 공통 규칙을 모을 수 있다. 여러 도메인의 익스체인지가 감사 대상 메시지를 공통 `audit` 익스체인지로 전달하는 방식이다.

## 심화 Q&A

### Q. 큐 이름만 넘기면 프로듀서가 그 큐에 직접 발행하는가?

프로듀서는 템플릿에 지정한 익스체인지로 발행한다. 아래 호출에서 `queueName`은 **라우팅 키**이고, 어느 큐가 받을지는 익스체인지의 바인딩이 정한다.

```java
rabbitTemplate.convertAndSend(queueName, message);
```

앞의 [[#Spring AMQP에서의 선언 예시|주문·감사 큐 선언]]을 적용한 RabbitMQ 4.4.1에서 `queueName`은 `"order-queue"`, `message`는 `"order-42"`로 고정했다. Spring AMQP 4.1.2의 템플릿 설정만 바꿨다.

- 처음에는 [[#기본 익스체인지(default exchange)|기본 익스체인지]]가 큐 이름과 같은 키를 주문 큐로 보냈다. 주문 큐에 한 건이 들어왔다.
- 첫 메시지를 꺼내고 `rabbitTemplate.setExchange("order.exchange")`를 호출했다. 같은 두 인자로 다시 발행하자 두 큐 모두 비었다. `order-queue`는 `order.*`에도 `order.created.#`에도 맞지 않는다.

### Q. Topic으로 Direct나 Fanout을 대신할 수 있나?

`order.created`처럼 와일드카드가 없는 Topic 바인딩은 Direct처럼 정확히 일치할 때만 받는다. `#` 하나로 연결한 큐는 Fanout처럼 모든 키를 받는다. 다른 큐마다 조건을 달리해야 한다면 Topic을 쓰고, 모두 받을 목적이면 Fanout으로 간단히 표현한다. 라우팅 비용은 같은 바인딩 수와 발행 조건에서 측정한다.

### Q. 주문 큐가 두 건을 받았다면 바인딩이 겹친 탓일까?

RabbitMQ는 같은 익스체인지·큐·키·인자로 선언한 바인딩을 하나로 취급한다. 한 큐에서 같은 업무 ID가 반복되면 [[메시지 확인 ACK#연결 복구와 발행 재전송은 별개다|발행자가 같은 이벤트를 다시 보낸 경우]]와 [[메시지 확인 ACK#컨슈머 ACK 흐름|ACK 전에 연결이 끊겨 재전달된 경우]]를 구분한다.

### Q. 헤더 조건 중 하나만 맞아도 메시지를 받을까?
`any`는 비교 대상 헤더 조건 중 하나만 맞아도 큐로 보내고, `all`은 비교 대상 조건이 모두 맞아야 보낸다. 두 조건이 함께 필요할 때 `any`를 쓰면 부분 일치한 메시지까지 들어간다.

RabbitMQ 4.4.1에서 `audit-any`와 `audit-all` 두 큐를 하나의 headers 익스체인지에 바인딩한다. 두 바인딩 모두 `region=kr`와 `kind=refund`를 조건으로 쓰고, `x-match`만 큐 이름에 맞춰 다르게 둔다.

| 발행 헤더 | 일치한 조건 | 받은 큐 |
|---|---|---|
| `region=kr`, `kind=refund` | 두 조건 | 두 큐 |
| `region=kr`, `kind=payment` | `region`만 | `audit-any` |
| `kind=refund` | `kind`만 | `audit-any` |
| `region=us`, `kind=payment` | 없음 | 없음 |

이 경우 발행의 라우팅 키를 바꿔도 위 결과는 같다. 권한이나 과금처럼 두 조건을 모두 확인해야 하는 분류라면 부분 일치와 누락 헤더를 각각 테스트한다.

#### 이름이 `x-`로 시작하는 헤더 조건

RabbitMQ 4.4.1에서 `audit-all`과 새 큐 `audit-all-with-x`에 같은 세 조건을 걸었다. `region=kr`, `kind=refund`, `x-source=shop`이다. 두 큐는 `x-match`만 각각 `all`, `all-with-x`로 다르다. 발행할 때는 `region`과 `kind`를 그대로 두고 `x-source`만 바꿨다. 표는 각 큐에서 읽은 건수다.

| 발행한 `x-source` | `all` | `all-with-x` |
|---|---:|---:|
| 누락 | 1 | 0 |
| `app` | 1 | 0 |
| `shop` | 1 | 1 |

`all`은 이름이 `x-`로 시작하는 바인딩 조건을 건너뛴다. `all-with-x`에서는 `x-source=shop`도 충족해야 해당 큐에 도착한다.

### Q. 바인딩을 마이크로서비스 배포 파이프라인에서 관리할 때 유의할 점은?
발행 전에 소비 대상 큐와 바인딩을 준비한다. 위 감사 큐만 먼저 연결된 상태에서 주문을 발행하면 발행자는 성공을 확인해도 주문 큐에는 사본이 없다. 나중에 바인딩을 추가해도 과거 발행이 자동으로 복원되지는 않는다. 소비 서비스가 자기 큐를 선언한다면 준비 완료를 확인할 기준과 누락 구간을 복구할 방법까지 발행 서비스와 맞춘다.

## 관련 개념
- [메시지 확인 ACK](메시지%20확인%20ACK.md)
- [Dead Letter Queue](../메시지%20큐%20운영/Dead%20Letter%20Queue.md)
- [Pub-Sub와 Point-to-Point](../메시징%20기본%20개념/Pub-Sub와%20Point-to-Point.md) — 주문을 두 큐에 한 번씩 보낼 때와 한 큐에 소비자 둘을 붙일 때를 비교한다.

## 참고 자료

- [Exchanges](https://www.rabbitmq.com/docs/exchanges) — RabbitMQ 4.4, AMQP 0-9-1 타입·바인딩·내구성·기본 exchange.
- [RabbitMQ AMQP 0-9-1 Headers Exchange](https://www.rabbitmq.com/tutorials/amqp-concepts#exchange-headers) · [RabbitMQ 4.4.1 headers 익스체인지 구현](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_exchange_type_headers.erl#L28-L80) — any/all의 비교 범위와 `x-` 헤더 처리.
- [Exchange-to-Exchange Bindings](https://www.rabbitmq.com/docs/e2e) — RabbitMQ 4.3, 복수 경로에서도 큐당 한 사본.
- [RabbitMQ 4.4 Alternate Exchanges](https://www.rabbitmq.com/docs/ae) · [4.4.1 재선언 검사](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_exchange.erl#L227-L233) — AE 적용 조건, 라우팅 성공 판정과 `alternate-exchange` 인자 비교.
- [RabbitMQ Publishers](https://www.rabbitmq.com/docs/publishers) · [Consumer ACK and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — AMQP 0-9-1의 라우팅 실패와 `mandatory`, 존재하지 않는 익스체인지 발행 시 채널 오류.
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — RabbitMQ 4.4, DLX 트리거.
- [Spring AMQP Broker Configuration](https://docs.spring.io/spring-amqp/reference/amqp/broker-configuration.html) — `Declarables` 빈에 묶인 익스체인지·큐·바인딩을 RabbitAdmin이 선언하는 방식.
- [Spring AMQP Sending Messages](https://docs.spring.io/spring-amqp/reference/amqp/sending-messages.html) · [AmqpTemplate](https://docs.spring.io/spring-amqp/reference/amqp/template.html) — 기본 exchange·returns.
- [RabbitMQ 4.4 Queues](https://www.rabbitmq.com/docs/queues) — 큐 속성 동등성·durability·exclusive 수명·복제 지원.
