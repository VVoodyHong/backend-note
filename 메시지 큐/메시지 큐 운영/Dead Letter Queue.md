---
category: "메시지 큐/메시지 큐 운영"
tags: ["messaging", "dead-letter-queue", "error-handling", "kafka", "rabbitmq", "sqs"]
aliases: ["DLQ", "데드 레터 큐"]
updated: 2026-12-20
---

# Dead Letter Queue

## 핵심 정의

주문 이벤트에 필수 필드가 빠졌다면 같은 입력을 반복해도 결제를 끝낼 수 없다. DLQ(Dead Letter Queue)는 이런 메시지를 격리해 다른 주문 처리를 이어가고, 원인을 고친 뒤 다시 처리할 수 있게 한다. DLQ 적재는 결제 성공과 별개의 결과다.

**누가 격리하는가?** RabbitMQ와 Amazon SQS는 브로커가 정책에 따라 메시지를 옮긴다. [[#Kafka 일반 컨슈머 그룹의 DLT|Kafka 일반 그룹]]에서는 앱이 격리 토픽(Dead Letter Topic, DLT)에 발행하고 원본의 소비 위치를 커밋한다. [[#Kafka 4.4 공유 그룹의 브로커 DLQ|Kafka 4.4의 공유 그룹]]은 브로커에 DLQ를 설정할 수 있다.

## 동작 원리 / 구조

같은 메시지가 매번 실패하는 경우를 독성 메시지(poison message)라고 한다. 주문 이벤트 한 건을 받았다면 다음 기준으로 처리한다.

| 관찰한 결과 | 다음 동작 |
|---|---|
| 저장 성공 | 브로커에 처리를 마쳤다고 알린다. |
| 일시적인 오류 · 재시도 여유 있음 | 대기 뒤 다시 처리한다. |
| 필수 필드 누락 등 같은 요청으로 고칠 수 없는 오류 | 격리하고 입력이나 처리 로직을 확인한다. |
| 재시도 한도 초과 | 격리하고 이전 처리의 효과까지 확인한다. |

첫 행에서 RabbitMQ 소비자는 확인 응답(ACK)을 보낸다. Kafka 일반 그룹은 다음 위치를 커밋하고 SQS 소비자는 [[#Q. SQS의 수신 횟수는 언제 늘어날까?|이번 수신의 핸들로 삭제]]한다.

소비자가 받기 전에 보관 기한(Time To Live, TTL)이 지날 수도 있다. Kafka와 SQS에서 보존 기간을 넘긴 메시지는 삭제된다. RabbitMQ에서는 메시지 만료와 큐 만료의 결과가 다르다.

### RabbitMQ에서 DLX로 라우팅하는 조건

원본 큐에 `x-dead-letter-exchange`로 데드 레터 익스체인지(Dead Letter Exchange, DLX)를 지정한다. 브로커는 재큐잉 없이 거부된 메시지, TTL이 만료된 메시지, 큐 길이 초과로 폐기되는 메시지를 DLX로 보낸다. 격리 큐에 도착하려면 맞는 바인딩이 필요하다. `x-death` 헤더에는 [[#`x-death`에서 원본 큐의 거부 횟수를 읽기|큐와 사유별 이력]]이 남는다.

#### 같은 메시지를 세 번 돌려보낸 결과

Quorum 큐의 실패 한도(`delivery-limit`)는 RabbitMQ 4.0부터 기본 20이다. 4.3부터는 획득 횟수(`x-acquired-count`)와 실패 횟수(`x-delivery-count`)를 나눠 센다.

RabbitMQ 4.4.1에서 한도를 2로 낮추고 DLX와 격리 큐를 연결했다. 새 원본 큐마다 같은 메시지를 세 번 받아 매번 `requeue=true`로 돌려보냈다.

| 반환에 쓴 명령 | 세 번째 수신 시 실패 횟수 | 세 번 반환한 뒤의 위치 |
|---|---|---|
| `basic.reject` | 2 | 격리 큐 |
| `basic.nack` | 헤더 없음 | 원본 큐 |

`basic.reject`로 세 번째 거부하자 실패 한도를 넘어 `delivery_limit` 사유로 격리됐다. `basic.nack`으로 돌려보낸 메시지는 원본 큐에서 다시 받았다. 네 번째 수신에서 획득 횟수만 3이었다.

#### 메시지 만료와 큐 만료

메시지의 보관 시간(`x-message-ttl`)과 사용하지 않는 큐의 유지 시간(`x-expires`)은 결과가 다르다. RabbitMQ 4.4.1 classic 큐에서 같은 메시지 A와 같은 DLX를 두고 각각 250ms로 설정했다. 메시지 보관 시간이 지나면 원본 큐는 남고 A는 `x-death.reason=expired`로 격리 큐에 도착했다. 사용하지 않는 큐가 만료되면 원본 큐는 사라졌고 A는 격리 큐에 오지 않았다.

#### 앞 메시지가 남아 있을 때 뒤 메시지의 만료

RabbitMQ 4.4.1에서 원본 큐에 메시지 A를 넣고 메시지별 TTL을 250ms로 지정했다. A만 넣은 경우와, 만료 시간이 없는 H를 앞에 넣은 경우를 비교했다. 450ms를 기다린 뒤 조회했을 때 classic과 quorum 큐의 결과가 같았다.

| 시점과 원본 큐의 입력 | 원본 큐의 대기 건수 | 격리 큐에서 본 결과 |
|---|---:|---|
| 450ms 뒤 · A만 발행 | 0 | A · `expired` |
| 450ms 뒤 · H 다음 A 발행 | 2 | 비어 있음 |
| 둘째 경우에 H를 수신한 뒤 | 0 | A · `expired` |

둘째 경우의 대기 건수에는 이미 만료된 A도 들어 있었다. H가 빠지고 A가 선두에 도달하자 브로커가 A를 DLX로 보냈다.

**H와 A의 우선순위가 다르면 어떨까?** H를 5로 고정하고, A만 5에서 1로 낮췄다. Classic 큐는 `x-max-priority=5`로 선언했다. 앞과 똑같이 450ms 뒤 H를 꺼내기 전에 격리 큐를 확인했다.

| 원본 큐 | A도 5 | A만 1 |
|---|---|---|
| Classic | 비어 있음 | 비어 있음 |
| Quorum | 비어 있음 | A 도착 |

Quorum 큐는 우선순위별로 만료를 검사한다. A가 1인 경우에는 **우선순위 1에서 A가 선두**이므로 5의 H가 남아 있어도 A를 격리했다. [[우선순위 큐와 메시지 정렬#큐 타입별 우선순위와 재큐잉|큐마다 달라지는 우선순위 처리]]

#### 격리 큐가 메시지를 받기 전까지 어디에 보관하는가

기본 DLX 전송은 at-most-once다. 소스 큐를 떠난 메시지는 대상에 장애가 있거나 바인딩이 빠져 있으면 유실될 수 있다.

원본 quorum 큐가 **대상 큐들의 발행 확인을 받을 때까지** 메시지를 보관하려면 DLX와 `dead-letter-strategy=at-least-once`, `overflow=reject-publish`를 설정한다. `stream_queue` 기능 플래그도 켜져 있어야 한다.

바인딩이 없거나 대상이 확인하지 않으면 내부 워커가 다시 보낸다. RabbitMQ 4.4.1의 기본 재시도 간격은 180초다. 경로를 복구한 뒤에도 다음 시도를 기다릴 수 있고, 대상 큐에 중복이 생길 수도 있다.

격리 큐에 도착한 뒤 재시작을 견딜지는 대상 큐와 메시지의 설정에 달려 있다. DLX 전송은 원래 배달 모드를 유지하므로 대상이 classic queue라면 durable 큐와 persistent 발행이 필요하다.

#### 재전달 시각과 실패 횟수

RabbitMQ 4.3부터 quorum 큐에서 반환한 메시지의 재전달을 늦출 수 있다. 정책 `delayed-retry-type`의 기본값은 `disabled`다. `failed`는 실패 횟수가 늘어난 반환만, `returned`는 늘지 않은 반환만 지연한다. `all`은 두 경우 모두 지연한다.

앞의 한도 2는 세 번째 실패에서 메시지를 격리한다. 이번에는 **기본 한도 20인 새 quorum 큐**에서 다섯 번의 반환을 비교한다. RabbitMQ 4.4.1에서 `all`을 선택하고 최소 지연(`delayed-retry-min`)을 200ms, 최대 지연(`delayed-retry-max`)을 500ms로 설정했다. AMQP 0-9-1 큐 선언에서는 세 설정 이름 앞에 `x-`를 붙이고 매번 `requeue=true`로 반환했다.

| 반환 순서 | 누적 실패 | 계산한 지연 |
|---|---:|---:|
| 1. `basic.nack` | 0회 | 200ms |
| 2. `basic.reject` | 1회 | 200ms |
| 3. `basic.reject` | 2회 | 400ms |
| 4. `basic.nack` | 2회 | 400ms |
| 5. `basic.reject` | 3회 | 500ms |

누적 실패를 최소 1회로 잡고 최소 지연을 곱한 뒤 상한을 적용한다. 네 번째 반환은 **앞선 두 번의 실패가 남아** 400ms로 계산된다. 이 실행에서 네 번째 반환부터 다시 받을 때까지 405ms가 걸렸다. 지연이 풀려도 소비자가 받을 여유가 있어야 한다. 최대 지연을 생략하면 이 예의 상한은 200ms다.

#### 첫 전달을 예약한 주문의 발행 확인

RabbitMQ 4.4의 quorum 큐에 처음 보낼 때 `x-opt-delivery-time`에 미래 Unix 시각을 밀리초로 지정한다. AMQP 0-9-1은 헤더, AMQP 1.0은 메시지 어노테이션에 담는다.

브로커는 즉시 라우팅하고 복제가 안전하게 끝나면 발행을 확인한다. **지정 시각 전에도** 큐 길이 한도를 차지하지만 소비자에게는 지정 시각부터 전달할 수 있다.

RabbitMQ 4.4.1 단일 노드의 별도 quorum 큐에 주문 42의 생성 이벤트 `order-42`를 예약 발행했다. 소비자가 PostgreSQL 19의 빈 `order_view`에 주문을 저장하고 ACK하는 실험이다. ^scheduled-order-confirm

| 관찰 시점 | 브로커에서 본 결과 | 별도 DB 연결의 주문 42 조회 |
|---|---|---|
| 지정 시각 약 2.2초 전 | 발행 확인 ACK, `basic.get`은 비어 있음 | 0건 |
| 지정 시각 이후, 소비자 DB 커밋 전 | 같은 이벤트를 받음 | 0건 |
| 소비자가 DB를 커밋한 뒤 | 소비자가 자기 전달의 ACK를 보냄 | 1건 |

**재발행한 소비자는 언제 원본을 ACK할까?** 소비자가 `order-42`를 `mandatory=true`로 다시 예약했다. Direct 익스체인지에 별도 quorum 큐 하나만 연결하거나 바인딩을 뺐다.

- 바인딩이 없으면 `NO_ROUTE` 반환 뒤에도 발행 확인 ACK가 온다. 이 확인만 보고 원본까지 ACK하자 지정 시각 뒤 원본 큐와 예약 큐가 모두 비었다.
- 바인딩이 있을 때는 발행 확인 뒤 원본을 ACK하기 전에 채널을 닫았다. 원본과 예약한 사본이 한 건씩 남았다.

원본을 ACK하기 전에 발행 확인과 [[Exchange와 Queue 바인딩#감사 큐만 받아도 주문 발행이 성공할까?|예약 큐로 가는 경로]]를 함께 확인한다. 두 사본이 생겨도 업무는 한 번만 반영하도록 같은 이벤트 ID를 쓴다.

### Kafka 일반 컨슈머 그룹의 DLT

Spring Kafka의 `@RetryableTopic`은 재시도할 레코드를 별도 토픽으로 보낸다. 재시도 토픽의 소비자는 정해진 시각까지 해당 파티션에서 읽기를 멈춘다. 원본 토픽의 다음 주문이 먼저 처리될 수 있다. 이 **비차단 재시도**는 배치 리스너나 컨테이너 트랜잭션에는 적용할 수 없다.

일시적인 오류가 반복될 때 **첫 호출과 재시도 세 번이 모두 실패하면** 주문을 DLT에 격리한다. Spring Kafka 4.1.1에서 아래 메서드를 같은 빈에 둔다. `BackOff`는 `org.springframework.kafka.annotation`에 있다.

순수 Spring 구성에는 `@EnableKafkaRetryTopic`, `TaskScheduler`, 리스너 팩토리, 발행용 `KafkaTemplate`이 필요하다. 토픽을 자동으로 만들려면 `KafkaAdmin`도 구성한다. 주문 타입과 처리 서비스는 생략했다.

```java
@RetryableTopic(
    attempts = "4",
    backOff = @BackOff(
        delay = 1000, multiplier = 2.0, maxDelay = 10000),
    exclude = {
        DeserializationException.class, ClassCastException.class
    }
)
@KafkaListener(topics = "orders", groupId = "orders-service")
public void consume(OrderEvent event) {
    orderService.process(event);
}

@DltHandler
public void handleDlt(
        ConsumerRecord<?, ?> record,
        @Header(name = KafkaHeaders.EXCEPTION_MESSAGE,
                required = false) String exMsg) {
    // 예외 메시지가 없어도 격리된 레코드는 처리한다.
}
```

`attempts = "4"`는 첫 호출을 포함한다. 첫 재시도는 `delay = 1000`으로 1초를 기다리고, 이후 `multiplier = 2.0`을 적용한다.

```text
1회 실패 → 1초 대기 → 2회째 호출
2회 실패 → 2초 대기 → 3회째 호출
3회 실패 → 4초 대기 → 4회째 호출
4회 실패 → DLT로 발행
```

설정한 대기 시간만 7초다. 리스너 실행과 토픽에서 기다리는 시간이 더해지므로 7초 뒤에 처리가 끝난다는 뜻은 아니다.

#### DLT에서 예외 메시지와 원문을 받을 때

`@DltHandler`의 `exMsg`에 `required = false`를 붙인 이유는 예외 메시지 헤더가 없는 경우도 있기 때문이다. Spring Kafka 4.1.1의 `DeadLetterRecordManager`에 비차단 재시도용 헤더 이름을 적용했다. `IllegalArgumentException("invalid")`에는 메시지 헤더가 붙었지만 `IllegalArgumentException()`에는 없었다.

Spring Framework 7.1.1에서 이 헤더가 필수라면 누락 시 인자를 준비하다 `MessageHandlingException`이 난다. 선택 인자로 두면 `exMsg`가 `null`이어도 레코드를 처리한다.

`ErrorHandlingDeserializer`를 적용하면 역직렬화 오류는 `consume`을 호출하지 않고 재시도 인프라에서 곧바로 DLT로 보낸다. 이때 발행 Serializer는 정상 객체와 원문 `byte[]`를 모두 지원해야 한다.

DLT에서 원문을 받으려면 `ConsumerRecord<?, ?>` 선언에 더해 값에 `ByteArrayDeserializer`를 쓴다. 같은 팩토리에서 `DelegatingByTopicDeserializer`로 `orders-dlt`에는 바이트 디코더, 주문·재시도 토픽에는 주문 디코더를 선택할 수 있다. 그러면 역직렬화에 성공했지만 처리에 실패한 주문도 DLT에서는 바이트로 받는다.

Kafka Connect 싱크를 운영한다면 [[Kafka Connect#읽을 수 없는 레코드 뒤의 주문은 어디까지 처리될까?|변환 실패 뒤 파일·소비 위치·DLQ가 갈리는 결과]]를 본다.

### Kafka 4.4 공유 그룹의 브로커 DLQ

클러스터에서 확정한 `share.version`이 2 이상일 때 쓸 수 있다. 다음 세 설정은 적용 대상이 다르다.

1. **DLQ 토픽**. 자동 생성이 기본적으로 꺼져 있어 허용 접두사 `dlq.`로 시작하는 `dlq.orders`를 만들고 다음 설정을 켠다.

   ```properties
   errors.deadletterqueue.group.enable=true
   ```

2. **새 공유 그룹**. 이미 발행한 주문도 읽도록 시작 위치를 기본값 `latest`에서 `earliest`로 바꾼다. 최초 배달까지 합쳐 두 번 허용한다.

   ```properties
   errors.deadletterqueue.topic.name=dlq.orders
   share.delivery.count.limit=2
   share.auto.offset.reset=earliest
   ```

3. **Java 소비자**. 직접 거부하거나 재배달을 요청하려면 `share.acknowledgement.mode=explicit`으로 시작한다.

키 `42`, 값 `order-42`인 레코드를 받을 때마다 `RELEASE`로 확인하고 `commitSync()`를 호출했다. 두 번째 배달 뒤 세 번째 배달 없이 DLQ에 기록됐다. 첫 배달에서 `REJECT`한 경우에는 한 번 만에 격리됐다.

기본 DLQ 레코드의 키와 값은 모두 `null`이고 원본 토픽·파티션·오프셋은 헤더에 남았다. 그룹에 `errors.deadletterqueue.copy.record.enable=true`를 추가한 경우에는 `42`와 `order-42`도 복사됐다. 복사 시점까지 원본이 보존돼 있어야 한다.

DLQ 쓰기와 공유 그룹 상태 갱신은 별도다. DLQ 레코드가 중복되거나 재시도할 수 없는 오류로 DLQ 쓰기만 실패한 채 원래 전달이 끝날 수 있다. DLQ 적재 건수와 브로커 발행 오류를 함께 본다.

### SQS에서 DLQ로 격리한 메시지를 다시 보낼 때

원본 큐는 `RedrivePolicy`의 `deadLetterTargetArn`으로 DLQ를 지정한다. 두 큐의 유형은 [[메시지 큐 선택 기준#Q. SQS Standard 큐와 FIFO 큐 중 어떤 기준으로 선택하는가?|Standard끼리, FIFO끼리]] 맞춘다. `maxReceiveCount`는 수신 횟수 한도다. `SetQueueAttributes` 문서의 기본값은 10이다. 운영 정책에는 허용할 횟수를 명시한다. 1로 정하면 일시 장애 뒤 다시 처리할 기회가 적다.

| 단계 | 대상과 동작 |
|---|---|
| 격리 | 수신 횟수가 한도를 넘으면 원본 큐에서 DLQ로 옮긴다. |
| 사용 허용 | DLQ의 `RedriveAllowPolicy`에서 `allowAll`, `denyAll`, `byQueue`로 허용할 원본 큐를 정한다. |
| 재처리 | 결함을 고친 뒤 `StartMessageMoveTask`로 DLQ에서 원본 큐나 지정한 큐로 옮긴다. |

재처리 속도는 소비자가 감당할 수 있는 범위에서 정한다. `MaxNumberOfMessagesPerSecond`로 초당 500건까지 지정할 수 있다. 값을 생략하면 SQS가 적체량에 맞춰 조절한다.

같은 DLQ에서 동시에 실행할 수 있는 이동 작업은 한 개다. `ListMessageMoveTasks`로 진행을 확인하고 `CancelMessageMoveTask`로 중단할 수 있다.

정상 유입이 초당 90건이고 소비자의 최대 처리량이 초당 120건이라면 재처리에 쓸 여유는 초당 30건이다. 처리 비용이 같고 지정한 속도로 실제 이동한다고 가정한다.

| 초당 이동 | 초당 총 유입 | 대상 큐의 변화 |
|---:|---:|---|
| 20건 | 110건 | 초당 10건 여유 |
| 50건 | 140건 | 초당 20건 적체 |

재처리에 두 배의 시간이 걸리면 첫 행도 초당 `90 + 20 × 2 = 130`건 분량이라 처리 한도를 넘긴다. 이동 완료 수는 대상 큐에 들어간 건수다. 소량으로 시작해 **소비자가 끝낸 건수**와 재실패율을 확인한다.

### SQS 격리 뒤에 남은 보존 시간

주문 이벤트가 1월 1일 00:00에 원본 큐에 들어가 하루 뒤 같은 유형의 DLQ로 옮겨졌다고 하자. DLQ 보존 기간을 4일로 두고, 다시 보내거나 삭제하지 않았을 때의 계산이다. 시각은 UTC다.

| 큐 유형 | 만료 계산을 시작하는 시각 | 만료 시각 · 격리 뒤 남은 시간 |
|---|---|---|
| Standard | 1월 1일 00:00 (원본 적재) | 1월 5일 00:00 · 3일 |
| FIFO | 1월 2일 00:00 (DLQ 이동) | 1월 6일 00:00 · 4일 |

두 DLQ에서 `ApproximateAgeOfOldestMessage`는 이동 시각을 기준으로 센다. Standard에서는 이 지표가 약 하루로 보이는 시점에 보존 기간 계산에는 이미 이틀이 지났다. 원본 큐에서 대기한 시간도 포함해 조사 일정을 잡는다.

## 실무 관점

- **RabbitMQ의 두 TTL을 구분한다.** 4.4에서 `x-message-ttl`·메시지 `expiration`은 메시지 만료를 정한다. `x-expires`·정책 `expires`는 미사용 큐를 삭제하며, 이때 남은 메시지도 큐와 함께 폐기된다.
- **메시지 TTL과 전달 상태를 함께 본다.** 만료 검사 범위는 큐 종류와 우선순위에 따라 달라진다. [[#앞 메시지가 남아 있을 때 뒤 메시지의 만료|TTL 250ms 뒤에도 격리 큐가 비어 있던 예]]를 참고한다. Classic 큐에서는 관련 정책 변경도 만료 검사를 유발한다. 이미 전달한 메시지는 확인을 기다린다. 재큐잉해도 기존 만료 시각이 유지돼 그 기한을 넘겼다면 DLX 대상이다.
- **주문별로 진행할 범위를 정한다.** 한 건을 격리하면 뒤에 있던 다른 주문을 처리할 수 있다. 같은 주문의 다음 이벤트가 빠진 상태에 의존한다면 그 주문만 보류하고 버전과 처리 이력을 대조한다.
- **복구에 필요한 값을 남긴다.** 원본 키·이벤트 버전·실패 원인을 보존한다. Kafka에서 원래 토픽·파티션·오프셋도 남기면 같은 키의 앞뒤 기록을 찾을 수 있다.
- **격리한 뒤의 담당자와 기한을 정한다.** 미처리 건수와 최초 실패부터의 경과 시간에 알림을 둔다. SQS Standard에서는 원본 큐에서 기다린 시간만큼 복구 기한이 짧아진다. 원인을 고친 뒤에는 [[#SQS에서 DLQ로 격리한 메시지를 다시 보낼 때|재처리 한 건에 드는 시간]]을 반영해 속도를 정한다.

## 심화 Q&A

### Q. SQS redrive 후 MessageId로 중복을 제거해도 되는가?
SQS에서 격리 메시지를 다시 보내면 `MessageId`가 바뀌어 최초 처리 때의 `MessageId`로는 같은 결제를 알아볼 수 없다. 새 적재 시각부터 보존 기간도 다시 센다. 메시지 본문에 업무 이벤트 ID를 남기고 재처리에도 유지한다.

기본 재구동 작업은 이동 중 메시지 필터링·수정을 지원하지 않는다. 특정 스키마나 실패 사유만 골라 고치려면 별도 절차가 필요하다. `CancelMessageMoveTask`도 이미 이동한 메시지는 되돌리지 않으므로 취소 뒤에도 대상 큐의 처리 결과를 확인한다.

### Q. Kafka 공유 그룹의 브로커 DLQ만으로 예외별 재시도 정책이 적용되는가?
브로커는 개별 확인 상태와 전달 횟수로 격리를 판단하므로 소비자가 예외를 구분해야 한다. 영구적 오류를 즉시 격리하려면 소비자가 해당 레코드를 `REJECT`로 확인하고, 일시적 오류는 재시도 정책에 맞춰 반환한다. 외부 시스템의 멱등 처리와 업무 이벤트 ID 보존도 소비 경로에서 설계한다. 일반 컨슈머 그룹의 오프셋 커밋에는 이런 개별 확인 상태가 없어 Spring Kafka DLT 등 처리 계층이 격리를 담당한다.

### Q. 즉시 재큐잉을 반복하면 어떻게 될까?
지연 없이 반환을 반복하면 같은 메시지를 다시 주고받느라 정상 작업이 밀린다. 단순 재큐잉은 `x-death`에 기록되지 않는다. RabbitMQ 4.4.1 quorum 큐에서는 `basic.nack(requeue=true)`만 반복해도 [[#같은 메시지를 세 번 돌려보낸 결과|실패 횟수가 늘지 않는다]]. 지연을 두더라도 언제 격리할지는 별도 시도 횟수나 처리 기한으로 정한다.

#### `x-death`에서 원본 큐의 거부 횟수를 읽기

RabbitMQ 4.4.1의 classic 원본 큐 `main`에서 메시지 A를 재큐잉 없이 거부했다. DLX가 A를 `retry`로 보냈고, 메시지 TTL 250ms가 지나자 A는 `main`으로 돌아왔다. 이 흐름을 두 번 반복했다.

거부 직후에는 DLX에 붙인 관찰용 큐의 사본에서 `x-death`를 읽었다. 만료 직후에는 `main`으로 돌아온 A에서 읽었다.

| 관찰 | 첫 기록 | 다음 기록 |
|---|---|---|
| 2차 거부 뒤 | `main` · 거부 2 | `retry` · 만료 1 |
| 2차 만료 뒤 | `retry` · 만료 2 | `main` · 거부 2 |

배열에는 큐·사유 조합마다 항목 하나가 남고, 맨 앞에는 가장 최근 기록이 온다. 각 항목의 `count`는 그 조합이 반복된 횟수다. 원본의 거부 횟수를 확인할 때는 `queue=main`과 `reason=rejected`가 함께 맞는 항목의 `count`를 읽는다.

### Q. DLQ에서 다시 보낼 때 순서가 바뀌는 이유는?
실패한 순서와 업무가 일어난 순서가 다를 수 있다. 주문 생성(v1)이 재시도를 거치는 동안 취소(v2)가 바로 격리되면, DLQ에서 취소를 먼저 읽을 수 있다.

복구할 때는 주문별로 마지막 적용 버전과 이번 이벤트가 기대하는 상태를 확인한다. 생성이 빠졌다면 취소를 보류하고 v1부터 복구한다. 이미 v2까지 적용했다면 v1을 다시 보내 상태를 되돌려서는 안 된다.

### Q. 외부 결제 API가 시간 초과로 끝나면 바로 재시도할까?
결제가 끝나고 응답만 끊겼을 수 있으므로 다시 요청하기 전에 결과를 조회하거나 같은 멱등키를 쓸 수 있는지 확인한다. 재시도 사이의 대기 시간을 늘리고 횟수와 기한을 제한한다. 반면 같은 코드와 입력으로 고칠 수 없는 형식 오류라면 위 `@RetryableTopic`의 `exclude`처럼 즉시 격리할 예외를 지정한다.

### Q. SQS의 수신 횟수는 언제 늘어날까?
SQS가 전달을 기록할 때 수신 횟수가 늘어난다. 가시성 제한 시간(visibility timeout)이 지나면 삭제되지 않은 메시지를 다시 받을 수 있다. 컨슈머가 응답의 메시지를 받지 못했어도 SQS에 전달 이력이 남을 수 있어, `maxReceiveCount=1`이면 컨슈머가 처리해 볼 기회 없이 DLQ로 옮겨질 수 있다.

정상 처리보다 제한 시간이 짧으면 같은 메시지를 여러 컨슈머가 처리할 수 있다. 처리 시간에 여유를 두거나 만료 전에 `ChangeMessageVisibility`를 호출한다. 새 가시성 제한 시간은 이 호출 시점부터 계산하며 이번 수신에만 적용된다.

반면 **최대 12시간**은 SQS가 `ReceiveMessage` 요청을 받은 때부터 센다. 남은 한도보다 긴 시간을 요청하면 오류가 난다. [[AWS 핵심 컴퓨트와 네트워크 서비스#Lambda 함수의 실행 시간과 호출자가 기다리는 시간|Lambda 실행 한도를 늘릴 때 큐의 가시성 제한 확인]]

같은 메시지를 재수신하면 `ReceiptHandle`이 바뀐다. 컨슈머는 현재 수신 건의 핸들로 연장·삭제한다. 예전 핸들로 `DeleteMessage`를 호출하면 성공 응답을 받아도 메시지가 남을 수 있다. 연장에 실패한 워커와 재수신한 워커가 동시에 업무 처리를 끝낼 수 있으므로, 업무 이벤트 ID로 멱등 처리를 유지하고 결과 커밋 후 삭제한다.

격리 후 조사할 시간은 [[#SQS 격리 뒤에 남은 보존 시간|DLQ 보존 기간 계산]]에서 큐 유형별로 확인한다. DLQ 보존 시간을 원본보다 길게 잡고 만료 전에 조사한다.

### Q. SQS의 가장 오래된 메시지 나이로 DLQ 이동 전 지연을 추적할 수 있는가?
업무 지연은 이벤트 생성 시각과 원본 큐·DLQ의 적체 및 이동 지표를 함께 봐야 한다. Standard 원본 큐는 `maxReceiveCount > 3`일 때 세 번 이상 받은 미삭제 메시지를 뒤로 보낸다. 그러면 `ApproximateAgeOfOldestMessage`가 더 늦게 들어온 메시지의 나이를 가리킬 수 있다. DLQ의 같은 지표는 [[#SQS 격리 뒤에 남은 보존 시간|옮겨진 시점부터]] 센다.

### Q. DLQ 적체가 원본 큐에도 영향을 줄 수 있나?
RabbitMQ의 [[#격리 큐가 메시지를 받기 전까지 어디에 보관하는가|최소 한 번 전송]]에서는 대상이 확인하기 전까지 원본 쪽에 메시지가 남는다. 복구 후에는 격리 메시지가 정상 유입과 처리 용량을 나눠 쓴다. [[#SQS에서 DLQ로 격리한 메시지를 다시 보낼 때|대상 큐가 초당 120건을 처리하는 예]]에서도 이동 속도를 올리면 정상 작업까지 밀릴 수 있다.

## 관련 개념

- [메시지 확인 ACK](../RabbitMQ/메시지%20확인%20ACK.md) — 소비자가 거부했을 때 재큐잉과 DLX 라우팅이 갈리는 조건을 확인한다.
- [멱등성과 메시지 순서 보장](../메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md)
- [오프셋 관리와 정확히 한 번 처리](../Kafka/오프셋%20관리와%20정확히%20한%20번%20처리.md)
- [Exchange와 Queue 바인딩](../RabbitMQ/Exchange와%20Queue%20바인딩.md)

## 참고 자료

### RabbitMQ의 라우팅과 만료

- [RabbitMQ Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — 라우팅되지 않은 `mandatory` 발행에서 반환과 확인이 오는 순서.
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) · [`x-death` 이력](https://www.rabbitmq.com/docs/dlx#effects) — DLX 발생 조건, 큐·사유별 집계와 최신 순서, 전송 유실 범위, 큐 만료 때 남은 메시지의 처리.
- [RabbitMQ 4.4 Time-To-Live and Expiration](https://www.rabbitmq.com/docs/ttl) — 메시지·큐 TTL, classic·quorum 큐의 선두 만료 처리, classic 큐의 정책 변경과 재큐잉 시 만료 시각 유지.
- [RabbitMQ Priority Support in Queues](https://www.rabbitmq.com/docs/priority) — RabbitMQ 4.4의 큐 종류별 우선순위와 TTL 만료 검사 범위.

### Quorum 큐의 재시도

- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.3 이후의 실패 횟수와 지연 재시도, 4.4의 at-least-once DLX·원래 배달 모드 유지·발행 시 지연 전달과 큐 한도.
- [RabbitMQ 4.4.1 Quorum 지연 계산](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_fifo.erl#L2623-L2642) · [설정 처리](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_quorum_queue.erl#L2007-L2027) — 반환 유형·누적 실패 횟수·지연 상한과 최대 지연 생략 시 동작.
- [RabbitMQ 4.4.1 DLX 워커](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_fifo_dlx_worker.erl#L350-L360) · [DLX 재시도 타이머](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_fifo_dlx_worker.erl#L543-L553) — 라우팅 대상이 없는 메시지를 대기 목록에 남기고 재시도 타이머를 거는 조건.
- [RabbitMQ 4.4.1 Rabbit 애플리케이션 설정](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/Makefile#L116-L119) — 내부 DLX 워커의 발행 확인 재시도 간격 기본값.

### Spring Kafka의 재시도와 DLT

- [Non-Blocking Retries](https://docs.spring.io/spring-kafka/reference/4.1/retrytopic.html) — Spring Kafka 4.1의 DLT 패턴·제약.
- [Spring Kafka 4.1.1 RetryableTopic 소스](https://raw.githubusercontent.com/spring-projects/spring-kafka/v4.1.1/spring-kafka/src/main/java/org/springframework/kafka/annotation/RetryableTopic.java) — `backOff`와 총 시도 횟수.
- [Spring Kafka 4.1 Retry Topic Configuration](https://docs.spring.io/spring-kafka/reference/4.1/retrytopic/retry-config.html) — 리스너 설정·토픽과 그룹·정상 객체 및 실패 원본 바이트의 발행 설정.
- Spring Kafka 4.1.1의 [재시도 헤더 이름](https://github.com/spring-projects/spring-kafka/blob/v4.1.1/spring-kafka/src/main/java/org/springframework/kafka/retrytopic/DeadLetterPublishingRecovererFactory.java#L208-L229)과 [DeadLetterRecordManager](https://github.com/spring-projects/spring-kafka/blob/v4.1.1/spring-kafka/src/main/java/org/springframework/kafka/listener/DeadLetterRecordManager.java#L201-L241) — 예외 메시지 헤더를 추가하는 조건.
- Spring Framework 7.1.1 [Header](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-messaging/src/main/java/org/springframework/messaging/handler/annotation/Header.java) · [HeaderMethodArgumentResolver](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-messaging/src/main/java/org/springframework/messaging/handler/annotation/support/HeaderMethodArgumentResolver.java) — 필수 헤더와 선택 헤더 누락 시 인자 처리.
- [Spring Kafka 4.1 Serialization and Deserialization](https://docs.spring.io/spring-kafka/reference/4.1/kafka/serdes.html) — 원본 바이트 처리와 토픽별 디코더.
- [Handling Exceptions](https://docs.spring.io/spring-kafka/reference/4.1/kafka/annotation-error-handling.html) — Spring Kafka 4.1의 역직렬화 실패 원문·DLT Serializer.

### Kafka 공유 그룹의 DLQ

- [Kafka 4.4 Basic Operations](https://kafka.apache.org/44/operations/basic-kafka-operations/#configuring-dead-letter-queues-dlq-on-share-groups) — 공유 그룹 DLQ의 기능 버전, 토픽 정책·접두사, 원문 복사 설정.
- [Kafka 4.4 Group Configs](https://kafka.apache.org/44/configuration/group-configs/#groupconfigs_share.delivery.count.limit) · [Consumer Configs](https://kafka.apache.org/44/configuration/consumer-configs/#consumerconfigs_share.acknowledgement.mode) — 공유 그룹의 배달 시도 한도·시작 위치와 소비자의 확인 모드.
- [Kafka KIP-1191](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/373885564/KIP-1191%2BDead-letter%2Bqueues%2Bfor%2Bshare%2Bgroups) — Kafka 4.4 공유 그룹의 DLQ 대상, 원본 만료, 재시도 불가 오류·상태 갱신·중복 경계.

### SQS의 격리와 재이동

- [SQS SetQueueAttributes](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html) — redrive·maxReceiveCount 기본 10·큐 타입.
- [SQS Dead Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) — Standard/FIFO 보존 시간과 반복 수신·이동에 따른 나이 지표 해석.
- [SQS Configuring Dead-Letter Queue Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html) — 새 messageID/enqueueTime, 보존 기간 재시작, 필터링·수정 불가, 이미 이동한 메시지의 취소 제외.
- [SQS StartMessageMoveTask](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_StartMessageMoveTask.html) — 이동 속도 500·동시 작업 1.

### SQS의 수신과 삭제

- [SQS Avoiding Inconsistent Message Processing](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/avoiding-inconsistent-message-processing.html) — 브로커의 전달 기록과 컨슈머의 수신이 어긋날 때 수신 횟수 한도 1의 동작.
- [SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) — 가시성 만료 후 재전달과 같은 수신에서 연장할 수 있는 총 12시간의 한도.
- [SQS ChangeMessageVisibility](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html) — 수신 핸들, 호출 시점 기준 적용, 남은 한도 초과와 재수신 시 초기화.
- [SQS DeleteMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html) — 새 수신마다 바뀌는 ReceiptHandle과 오래된 핸들의 삭제 결과.
