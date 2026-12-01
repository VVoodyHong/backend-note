---
category: "메시지 큐/RabbitMQ"
tags: ["messaging", "rabbitmq", "exchange", "binding", "routing-key", "amqp"]
updated: 2026-12-01
---

# Exchange와 Queue 바인딩

## 핵심 정의
RabbitMQ 4.3의 AMQP 0-9-1에서 프로듀서(producer)는 익스체인지(exchange)에 메시지를 발행(publish)한다. 익스체인지는 목적지를 정하고 큐(queue)는 자신에게 라우팅된 메시지를 저장한다. 바인딩(binding)은 이 익스체인지의 메시지를 어떤 조건으로 큐나 다른 익스체인지에 전달할지 정하는 규칙이다. 익스체인지 타입에 따라 라우팅 키(routing key)의 정확한 값, 패턴, 메시지 헤더(header) 등으로 대상을 선택한다.

바인딩이 일치하지 않으면 구성된 대체 익스체인지로 라우팅을 다시 시도한다. 최종적으로 어느 큐에도 전달하지 못했을 때 `mandatory=true`이면 발행자에게 반환하고, 기본 설정에서는 폐기한다.

## 동작 원리 / 구조

### 익스체인지 타입별 라우팅 규칙

예를 들어 `order.created` 하나를 발행했을 때 주문 처리 큐와 감사 큐 양쪽에 사본을 보낼 수 있다. 프로듀서는 이벤트의 라우팅 키를 정하고, 각 큐가 그 키를 받을지는 익스체인지의 타입과 바인딩 조건이 결정한다.

| 타입 | 어느 큐로 가는가? |
|---|---|
| Direct | 발행 키와 바인딩 키가 같은 큐. 같은 키를 여러 큐에 바인딩할 수 있다. |
| Fanout | 키와 관계없이 바인딩된 모든 큐. |
| Topic | `.`으로 나눈 키가 패턴과 맞는 큐. `*`는 한 세그먼트, `#`는 0개 이상이다. |
| Headers | `x-match: any/all`의 메시지 헤더 조건을 만족한 큐. |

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

주문 큐(`order-queue`)에는 `order.*`, 감사 큐(`audit-queue`)에는 `order.created.#`를 바인딩한 경우다.

| 발행한 키 | 받은 큐 |
|---|---|
| `order.created` | 주문 큐와 감사 큐. `#`가 빈 뒤쪽과도 일치한다. |
| `order.cancelled` | 주문 큐만. |
| `order.created.eu` | 감사 큐만. `*`는 한 세그먼트의 길이에 맞는다. |

같은 주문 큐에 `order.#` 바인딩을 하나 더 추가하면 `order.created`는 주문 큐의 두 바인딩에 모두 일치한다. RabbitMQ 4.4.1에서 한 번 발행한 뒤 각 큐를 읽으면 주문 큐·감사 큐에 각각 한 건씩 있었다. 사본 수는 서로 다른 목적지 큐를 기준으로 보며 한 큐에 맞은 바인딩 수로 계산하지 않는다.

### 바인딩의 내구성(durability)
바인딩은 소스와 대상의 내구성을 따른다. durable 익스체인지와 durable 큐 사이의 바인딩은 fully durable이다. RabbitMQ 문서에서 semi-durable의 대표적인 예는 durable 익스체인지와 transient 큐 사이의 바인딩이다. 양쪽이 transient이면 fully transient다. 재시작 후에도 유지할 익스체인지와 큐를 durable로 선언하고, 큐에 저장된 메시지의 재시작 보존은 발행의 영속성·큐 타입까지 함께 확인한다. RabbitMQ 문서는 semi-durable·transient 바인딩의 향후 지원 제거를 예고한다.

### 기본 익스체인지(default exchange)
빈 문자열(`""`) 이름의 default 익스체인지는 direct 타입의 특수 케이스로, 모든 큐가 큐 이름과 동일한 라우팅 키로 암묵적으로 바인딩되어 있다. `basic.publish`에서 라우팅 키를 큐 이름과 동일하게 지정하면 별도 바인딩 선언 없이 해당 큐로 바로 전달된다.

### alternate exchange가 mandatory 반환을 대신하는 경우

RabbitMQ 4.3에서 대체 익스체인지(Alternate Exchange, AE)를 통해 어느 큐로든 라우팅되면 `mandatory` 관점에서도 라우팅 성공이다. 원래 주문 큐 바인딩이 빠져 모든 메시지가 AE의 미분류 큐로 들어가도 `basic.return`은 오지 않는다. 따라서 반환 오류가 0이라는 지표만으로 의도한 소비 경로가 정상이라고 판단하지 말고, AE 유입량·미분류 큐 적체와 업무 처리 완료를 함께 본다. `mandatory`는 의도한 모든 구독 큐의 존재나 업무 처리를 확인하는 기능도 아니다.

AE는 원래 익스체인지에서 어떤 큐에도 라우팅하지 못했을 때 사용하는 대체 경로다. 메시지가 이미 큐에 들어간 뒤 소비 실패·TTL 만료로 이동하는 DLX와 목적이 다르다. 빈 이름의 default exchange는 AE를 지원하지 않으므로, 큐 이름 직접 라우팅처럼 보이는 발행에도 AE 정책을 일괄 적용할 수 있다고 가정하지 않는다.

### Spring AMQP에서의 선언 예시
앞의 표와 같은 주문 큐와 감사 큐를 Spring AMQP의 선언 묶음(`Declarables`)으로 구성한다. `RabbitAdmin`이 이 빈을 선언하면 `order.created`는 양쪽에, `order.cancelled`는 주문 큐에만 도착한다.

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

RabbitMQ 4.3.0부터 비내구성(non-durable)·비독점(non-exclusive) classic queue 생성은 기본적으로 허용되지 않는다. 재시작 후 유지할 큐는 durable로, 연결 수명에 묶인 임시 큐는 exclusive로 설계하고, 공유 임시 큐가 필요하면 durable 큐에 TTL 등 명시적인 정리 정책을 검토한다. Exclusive·auto-delete 큐에 고정 이름을 재사용하면 재연결의 재선언과 이전 큐 삭제가 경합할 수 있어 서버 생성 이름이 적합하다.

같은 이름을 다시 선언해도 기존 큐의 durable 같은 속성이 변경되는 것은 아니다. 속성이 불일치하면 `406 PRECONDITION_FAILED`로 채널이 닫힐 수 있다. 큐 타입·내구성 변경을 애플리케이션 선언 코드만 바꾸는 배포로 처리하지 말고, 새 큐 준비 → 바인딩·소비 전환 → 잔여 메시지 처리 순서로 이전한다. 정책으로 변경 가능한 옵션과 선언 시 고정되는 속성도 구분한다.

Durable은 재시작 보존 속성이며 복제본 수를 뜻하지 않는다. RabbitMQ 4.x의 classic queue는 복제되지 않으므로 클러스터에 브로커가 여러 대라는 이유만으로 해당 큐의 노드 장애를 견딘다고 판단하면 안 된다. 복제 내구성이 필요하면 quorum queue 등 큐 타입을 선택하고 별도로 확인한다.

## 실무 관점
- `order.created` 한 키에만 반응할 여러 큐는 direct로도 구성할 수 있다. `order.*`처럼 앞으로 생길 키까지 한 규칙으로 받으려면 topic 바인딩을 쓴다.
- **라우팅 오류를 관측하는 위치.** 익스체인지가 없으면 채널 오류가 난다. 익스체인지는 있지만 최종 목적 큐가 없다면 Spring AMQP에서 `setMandatory(true)`와 `setReturnsCallback`으로 반환을 받는다. 대체 큐로 간 메시지는 반환되지 않으므로 그 큐의 유입량을 본다.
- **Dead Letter Exchange(DLX) 조합**: 큐에 `x-dead-letter-exchange`를 지정해두면 TTL 만료, 큐 길이 초과, `basic.reject`/`basic.nack`의 `requeue=false`, quorum queue의 delivery-limit 초과 시 메시지가 DLX로 라우팅된다. 실무에서는 이 DLX에 별도 바인딩을 걸어 재처리 큐나 알림 큐로 보낸다.
- **fanout의 복제 단위는 바인딩된 큐다.** 배송 큐 하나에 소비자를 세 대 붙여도 그 큐로의 라우팅은 한 번이다. 별도 감사 큐를 바인딩하면 같은 발행이 두 큐에 각각 들어간다. 일부 큐만 받을 사건이라면 routing key나 헤더의 일치 조건으로 대상을 좁힌다.
- 주문 종류와 지역처럼 메시지 헤더 여러 개를 검사해야 한다면 headers 익스체인지의 `x-match`와 값 타입을 확인한다. 라우팅 성능은 실제 바인딩 수와 조건에서 측정한다.
- **exchange-to-exchange 바인딩**: 큐뿐 아니라 익스체인지끼리도 바인딩할 수 있어, 공통 라우팅 로직을 상위 익스체인지에 두고 하위 익스체인지로 위임하는 계층 구조를 만들 수 있다(예: 감사 로그를 여러 도메인 익스체인지에서 공통 audit 익스체인지로 재라우팅).

## 심화 Q&A

### Q. 큐 이름만 넘기면 프로듀서가 그 큐에 직접 발행하는가?

```java
rabbitTemplate.convertAndSend(queueName, message);
```

`RabbitTemplate`의 기본 exchange 속성이 빈 문자열인 경우 default 익스체인지로 발행되는 것이며(템플릿에 다른 exchange를 설정했다면 그 값을 사용한다), 이때 첫 번째 인자는 사실 라우팅 키다. default 익스체인지는 모든 큐와 큐 이름=라우팅 키로 암묵적 바인딩되어 있어 마치 큐에 직접 쓰는 것처럼 보일 뿐, 내부적으로는 여전히 익스체인지를 거친다.

### Q. topic 익스체인지에서 `#` 단독 바인딩과 fanout 익스체인지의 차이는 실질적으로 있는가?
런타임 동작은 동일하게 모든 메시지를 받지만, 내부 라우팅 알고리즘 비용이 다르다. Fanout은 패턴 표현이 필요 없는 브로드캐스트 목적을 직접 드러낸다. 라우팅 성능 순위는 토폴로지·메시지·버전에 따라 측정해야 하며 가장 빠르다고 일반화할 수 없다.

### Q. 같은 큐에 동일한 라우팅 키로 바인딩을 두 번 걸면 메시지가 두 번 전달되는가?
아니다. 바인딩은 (익스체인지, 큐, 라우팅 키, 인자) 조합으로 식별되는 집합이므로 완전히 동일한 바인딩을 중복 선언해도 하나로 취급된다. 라우팅 키나 인자가 다른 여러 바인딩이 모두 매칭되어도 한 발행의 라우팅 결과에서 같은 큐는 메시지 사본 하나만 받는다. 발행 재시도·소비 재전달에 따른 중복은 별개다.

### Q. Direct 익스체인지와 라우팅 키가 같은 topic 익스체인지 바인딩(`order.created`처럼 와일드카드 없는 패턴)은 성능 차이가 있는가?
와일드카드 없는 topic 바인딩은 결과적으로 direct와 동일한 매칭 결과를 내지만, 라우팅 자료구조와 비용은 구현·토폴로지에 의존한다. 정확 매칭만 필요하면 direct가 의도를 잘 표현하고, 향후 패턴 구독이 필요하면 topic을 선택한다. 성능 차이는 동일한 바인딩 수·발행 조건에서 측정한다.

### Q. Headers 익스체인지에서 `x-match: any`와 `all`을 잘못 이해했을 때 생기는 흔한 실수는?
`all`을 의도했는데 `any`로 설정하면 바인딩에 걸어둔 여러 헤더 조건 중 하나만 맞아도 매칭되어, 의도하지 않은 큐로 메시지가 다중 전달되는 문제가 생긴다. 반대로 `any`를 의도했는데 `all`로 설정하면 모든 조건이 맞아야 하므로 메시지가 라우팅되지 않고 누락된다. 두 경우 모두 에러 없이 조용히 발생하므로 바인딩 인자를 코드 리뷰나 통합 테스트로 검증해야 한다.

### Q. 바인딩을 마이크로서비스 배포 파이프라인에서 관리할 때 유의할 점은?
바인딩은 스키마와 유사하게 서비스 간 계약(contract) 역할을 한다. 컨슈머 서비스가 바인딩 선언을 담당하는 구조(각 서비스가 자신이 구독할 큐와 바인딩을 직접 선언)로 가면 프로듀서는 익스체인지 존재 여부만 신경 쓰면 되어 결합도가 낮아진다. 반대로 프로듀서가 모든 바인딩을 미리 알고 선언하는 구조는 새 컨슈머 추가 시 프로듀서 코드/설정 변경이 필요해 배포 의존성이 생긴다.

## 관련 개념
- [메시지 확인 ACK](메시지%20확인%20ACK.md)
- [Dead Letter Queue](../메시지%20큐%20운영/Dead%20Letter%20Queue.md)
- [캐시와 DB 정합성](../../캐시/분산%20캐시%20이슈/캐시와%20DB%20정합성.md)

## 참고 자료

- [Exchanges](https://www.rabbitmq.com/docs/exchanges) — RabbitMQ 4.3, AMQP 0-9-1 타입·바인딩·내구성·기본 exchange.
- [Exchange-to-Exchange Bindings](https://www.rabbitmq.com/docs/e2e) — RabbitMQ 4.3, 복수 경로에서도 큐당 한 사본.
- [Consumer ACK and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — RabbitMQ 4.3, unroutable·mandatory·미존재 exchange.
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — RabbitMQ 4.3, DLX 트리거.
- [Spring AMQP Broker Configuration](https://docs.spring.io/spring-amqp/reference/amqp/broker-configuration.html) — `Declarables` 빈에 묶인 익스체인지·큐·바인딩을 RabbitAdmin이 선언하는 방식.
- [AmqpTemplate](https://docs.spring.io/spring-amqp/reference/amqp/template.html) — 기본 exchange·returns.
- [RabbitMQ 4.3 Queues](https://www.rabbitmq.com/docs/queues) — 큐 속성 동등성·durability·exclusive 수명·복제 지원.
- [RabbitMQ 4.3 Alternate Exchanges](https://www.rabbitmq.com/docs/ae) — AE 적용 조건·체인 종료·mandatory 라우팅 성공 판정·default exchange 제약.
