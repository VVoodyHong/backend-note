---
category: "메시지 큐/메시지 큐 운영"
tags: ["messaging", "dead-letter-queue", "error-handling", "kafka", "rabbitmq", "sqs"]
aliases: ["DLQ", "데드 레터 큐"]
updated: 2026-12-01
---

# Dead Letter Queue

## 핵심 정의

주문 이벤트에 필수 필드가 빠졌다면 같은 입력을 반복해도 결제를 끝낼 수 없다. DLQ(Dead Letter Queue)는 이런 메시지를 격리해 다른 주문 처리를 이어가고, 원인을 고친 뒤 다시 처리할 수 있게 한다. DLQ 적재는 결제 성공과 별개의 결과다.

**누가 격리하는가?** RabbitMQ와 SQS는 브로커 정책으로 옮길 수 있다. Kafka의 일반 컨슈머 그룹에서는 처리 애플리케이션이 DLT에 발행하고, 4.4 공유 그룹은 브로커 DLQ를 설정할 수 있다.

## 동작 원리 / 구조

대표적인 격리 계기는 다음과 같다. TTL 만료의 DLX 이동은 RabbitMQ 기능이며 Kafka retention 만료·SQS 보존 기간 만료는 자동 DLQ 이동이 아니다.

1. **재시도 횟수 초과**: 같은 메시지를 N번 재처리했는데도 계속 실패.
2. **처리 불가능한 메시지(poison message)**: 역직렬화 실패, 스키마 불일치 등 원인 수정 전 같은 처리 코드로 재시도해도 성공하기 어려운 메시지.
3. **메시지 TTL(Time-To-Live) 만료**: 큐에서 일정 시간 이상 대기한 메시지. 큐 자체의 만료·삭제와 구분한다.

| 처리 결과 | 다음 동작 |
|---|---|
| 성공 | 원본을 확인(ACK)하거나 소비 위치를 커밋한다. |
| 재시도할 수 있는 실패 | 대기 후 다시 처리한다. |
| 실패가 계속되거나 한도를 넘음 | 메시지를 격리하고 실패 원인과 이전 처리의 효과를 확인한다. |

Kafka 일반 그룹에서는 애플리케이션이 격리 토픽(DLT)에 발행한 뒤 원본 오프셋을 처리한다. RabbitMQ에서는 소비자가 재큐잉 없이 거부하면 브로커가 데드레터 익스체인지(DLX)의 바인딩을 따라 전달한다.

### RabbitMQ에서 DLX로 라우팅하는 조건

원본 큐에 `x-dead-letter-exchange`를 지정하면 재큐잉 없는 거부, 메시지 TTL 만료, 큐 길이 초과로 폐기되는 메시지가 해당 DLX로 간다. `x-death`는 큐와 사유별로 그 이력을 담는다.

Quorum queue는 실패 횟수가 `delivery-limit`을 넘어도 격리한다. 기본 한도는 4.0부터 20이다. 4.3부터는 `basic.reject`나 연결 실패가 실패 횟수(`x-delivery-count`)를 늘린다. `basic.nack`으로 반환하면 할당 횟수(`x-acquired-count`)만 늘어난다. 한도가 2일 때 세 번째 `basic.reject(requeue=true)`로 한도를 넘으면 `x-death`의 `reason`은 `delivery_limit`이다.

메시지의 보관 시간(`x-message-ttl`)과 사용하지 않는 큐의 유지 시간(`x-expires`)은 결과가 다르다. RabbitMQ 4.4.1 classic 큐에서 같은 메시지 A와 같은 DLX를 두고 각각 250ms로 설정했다. 메시지 보관 시간이 지나면 원본 큐는 남고 A는 `x-death.reason=expired`로 격리 큐에 도착했다. 사용하지 않는 큐가 만료되면 원본 큐는 사라졌고 A는 격리 큐에 오지 않았다.

#### 격리 큐가 메시지를 받기 전까지 어디에 보관하는가

기본 DLX 전송은 at-most-once라 대상 장애나 바인딩 누락으로 메시지가 유실될 수 있다. 소스 quorum queue에 `dead-letter-strategy=at-least-once`, `overflow=reject-publish`, DLX를 구성하고 `stream_queue` 기능 플래그를 켜면 대상 큐들의 발행 확인을 받을 때까지 소스가 메시지를 보관한다. 바인딩이 누락됐거나 대상이 확인하지 않으면 내부 워커가 다시 시도한다. RabbitMQ 4.4.1의 기본 재시도 간격은 180초라 경로 복구 뒤에도 배달이 지연될 수 있고, 재시도 중 대상 큐에 중복이 생길 수 있다. DLX 전송은 원래 배달 모드를 유지하므로 대상이 classic queue라면 재시작 후 메시지를 보존하려면 durable 큐와 persistent 발행이 필요하다.

#### 재전달 시각과 실패 횟수

RabbitMQ 4.3부터 quorum queue는 네이티브 지연 재시도(delayed retry)를 지원한다. 기본값은 `delayed-retry-type=disabled`이며, 활성화할 때 최소 지연 `delayed-retry-min`(밀리초)이 필요하다. `all`은 모든 반환을, `failed`는 실패 횟수가 증가한 반환을, `returned`는 실패 횟수가 증가하지 않은 반환을 지연한다. AMQP 0-9-1에서 `basic.reject(requeue=true)`는 `failed`의, `basic.nack(requeue=true)`는 `returned`의 지연 대상이다.

RabbitMQ 4.4.1은 누적 실패 횟수를 최소 1회로 잡고, 그 횟수에 최소 지연을 곱한다. 결과가 최대 지연을 넘으면 최대 지연을 쓴다. `delayed-retry-max`를 생략하면 최솟값이 최대 지연에도 적용돼 고정 지연이 된다. 실패 이력 없이 `basic.nack`만 반복하면 `returned` 또는 `all`에서 매번 최소 지연이 적용된다. 이전 실패가 있으면 `basic.nack`에도 누적 횟수에 해당하는 지연이 적용된다. 지연이 끝나면 재전달 대상이 되며 실제 전달은 소비자 여유에 따라 늦어질 수 있다. 반환 지연과 최대 실패 횟수는 별도 제어다.

RabbitMQ 4.4 quorum queue에서는 발행 시 `x-opt-delivery-time`에 미래 Unix 시각을 밀리초로 지정할 수 있다. AMQP 0-9-1은 헤더를, AMQP 1.0은 메시지 어노테이션을 쓴다. 브로커는 즉시 라우팅·복제하고 안전하게 복제되면 발행을 확인한다. 메시지는 지정한 시각부터 전달 대상이 되고 그 전에도 큐 길이 한도를 차지한다. 재발행으로 지연을 구현한다면 새 메시지의 confirm을 받고 원본을 ACK하며, 두 동작 사이 장애로 생기는 중복을 업무 이벤트 ID로 처리한다.

### Kafka 일반 컨슈머 그룹의 DLT

Spring Kafka의 `@RetryableTopic`은 처리 실패 시 지연을 담은 재시도 토픽으로 메시지를 재발행한다. 재시도 토픽 컨슈머는 지정 시각까지 해당 파티션 소비를 일시 정지(pause)했다가 재개한다. 모든 재시도가 소진되면 Dead Letter Topic으로 보낸다.

Spring Kafka 4.1.1에서 리스너와 DLT 처리기를 같은 빈에 둔다. `BackOff`는 `org.springframework.kafka.annotation`에 있다. 순수 Spring 구성에서는 `@EnableKafkaRetryTopic`과 `TaskScheduler`, 리스너 팩토리, 발행용 `KafkaTemplate`을 구성한다. 토픽을 자동으로 만들려면 `KafkaAdmin`도 필요하다. 주문 이벤트 타입과 처리 서비스는 생략했다.

```java
@RetryableTopic(
    attempts = "4",
    backOff = @BackOff(delay = 1000, multiplier = 2.0, maxDelay = 10000),
    exclude = {DeserializationException.class, ClassCastException.class}
)
@KafkaListener(topics = "orders", groupId = "orders-service")
public void consume(OrderEvent event) {
    orderService.process(event);
}

@DltHandler
public void handleDlt(ConsumerRecord<?, ?> record, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String exMsg) {
    // 알림, 별도 저장, 수동 재처리 대상 등록
}
```

일반 처리 예외는 최초 호출과 재시도 세 번을 거쳐 DLT로 간다. `ErrorHandlingDeserializer`를 적용하면 역직렬화 오류는 `consume`을 호출하지 않고 재시도 인프라에서 곧바로 DLT로 보낸다. 이때 발행 Serializer는 정상 객체와 원문 `byte[]`를 모두 지원해야 한다.

`ConsumerRecord<?, ?>`만 선언해도 원문이 보존되는 것은 아니다. 원문을 처리하려면 DLT 토픽의 값에는 `ByteArrayDeserializer`를 사용한다. 예를 들어 같은 팩토리에서 `DelegatingByTopicDeserializer`로 `orders-dlt`에는 바이트 디코더, 주문과 재시도 토픽에는 주문 디코더를 선택할 수 있다. 이 구성에서는 정상적으로 역직렬화됐으나 처리에 실패한 주문도 DLT에서 바이트로 받는다. 재시도 중 원본 순서가 달라질 수 있으며 배치 리스너·컨테이너 트랜잭션에는 비차단 재시도를 적용할 수 없다.

### Kafka 4.4 공유 그룹의 브로커 DLQ

클러스터에서 확정한 `share.version`이 2 이상이면 공유 그룹에 DLQ 토픽을 지정할 수 있다. 그룹의 총 시도 한도에는 최초 배달도 포함된다. 한도가 2라면 두 번째 배달에서 `RELEASE`할 때 세 번째 배달 없이 DLQ 대상이 된다. 명시적 거부(`REJECT`)도 DLQ 대상이다.

```properties
# 공유 그룹 설정 예시
errors.deadletterqueue.topic.name=dlq.orders
share.delivery.count.limit=2
```

브로커가 허용하는 접두사의 기본값은 `dlq.`다. DLQ 토픽 자동 생성은 기본적으로 꺼져 있다. 토픽을 직접 만들 때는 아래 토픽 설정을 켠다.

```properties
errors.deadletterqueue.group.enable=true
```

기본 DLQ 레코드에는 원본 토픽·파티션·오프셋 등 실패 문맥만 담긴다. 원본 키·값까지 복사하려면 아래 그룹 설정을 켜고, 원본 레코드가 그때까지 보존되는지 확인한다.

```properties
errors.deadletterqueue.copy.record.enable=true
```

DLQ 쓰기와 공유 그룹 상태 갱신은 별도다. DLQ 레코드가 중복되거나 재시도할 수 없는 오류로 DLQ 쓰기만 실패한 채 원래 전달이 끝날 수 있다. DLQ 적재 건수와 브로커 발행 오류를 함께 본다.

### SQS에서 DLQ로 격리한 메시지를 다시 보낼 때

원본 큐는 `RedrivePolicy`의 `deadLetterTargetArn`으로 DLQ를 지정하고 `maxReceiveCount`로 수신 횟수 한도를 정한다. 한도를 1로 두면 일시 장애 후 다시 처리할 기회가 적다.

| 단계 | 대상과 동작 |
|---|---|
| 격리 | 수신 횟수가 한도를 넘으면 원본 큐에서 DLQ로 옮긴다. |
| 사용 허용 | DLQ의 `RedriveAllowPolicy`에서 `allowAll`, `denyAll`, `byQueue`로 원본 큐의 허용 범위를 정한다. 큐 유형은 Standard끼리, FIFO끼리 맞춘다. |
| 재처리 | 결함을 고친 뒤 `StartMessageMoveTask`로 DLQ에서 원본 또는 지정한 대상 큐로 돌려보낸다. 소비자가 감당할 속도로 보낸다. |

`SetQueueAttributes`의 `maxReceiveCount` 문서 기본값은 10이다. 운영 정책에는 허용할 횟수를 명시한다. 재처리 작업에서 `MaxNumberOfMessagesPerSecond`로 지정할 수 있는 최대 속도는 초당 500건이며, 생략하면 SQS가 적체량에 맞춰 조절한다. 같은 DLQ에서 동시에 활성화할 수 있는 이동 작업은 한 개다. `ListMessageMoveTasks`로 진행을 확인하고 `CancelMessageMoveTask`로 중단할 수 있다.

## 실무 관점

- **RabbitMQ의 두 TTL을 구분한다.** 4.4에서 `x-message-ttl`·메시지 `expiration`은 메시지 만료를 정한다. `x-expires`·정책 `expires`는 미사용 큐를 삭제하며, 이때 남은 메시지도 큐와 함께 폐기된다.
- **메시지 TTL과 전달 상태를 함께 본다.** DLX를 설정한 classic·quorum 큐는 만료 메시지가 큐 선두에 도달하면 DLX로 보낸다. Classic 큐에서는 영향을 받는 정책의 변경 통지도 만료 처리를 시작할 수 있다. 서로 다른 TTL을 섞으면 만료된 메시지가 아직 유효한 선두 메시지 뒤에서 기다릴 수 있다. 이미 전달된 메시지는 처리 확인을 기다리며, 미확인 메시지를 재큐잉하면 기존 만료 시각이 유지된다. 이때 만료 조건을 충족하는 메시지는 DLX 대상이 된다.
- **언제/왜 쓰는가**: 컨슈머 장애 하나가 큐 전체의 헤드-오브-라인 블로킹(head-of-line blocking)을 유발하지 않도록 격리하기 위해서다. 특히 순서 보장이 있는 파티션/큐에서는 실패한 메시지 하나가 뒤에 있는 모든 메시지 처리를 막을 수 있으므로 격리를 검토한다. 다만 선행 이벤트를 건너뛰면 후속 이벤트의 업무적 순서가 깨지므로 같은 키 전체를 보류하거나 상태 버전 검사로 막을 수도 있다.
- **흔한 실수/장애 사례**:
  - DLQ로 보내기만 하고 모니터링/알림을 붙이지 않아, 메시지가 조용히 쌓이다가 몇 주 뒤에 발견되는 경우. DLQ 적재 건수는 반드시 알림(alert) 대상 메트릭으로 등록해야 한다.
  - 재시도 정책 없이 즉시 DLQ로 보내, 일시적 장애(순간적인 DB 커넥션 풀 고갈 등)로 충분히 복구 가능했던 메시지까지 DLQ로 밀어넣는 경우.
  - DLQ에서 원본 큐로 재구동할 때 실패 원인을 고치지 않고 그대로 되돌려 무한히 DLQ와 원본 큐를 오가는 경우.
  - Kafka에서 DLT 재발행 시 원본 키·토픽·파티션·오프셋·이벤트 버전을 잃는 경우. 키를 유지해도 이미 진행한 원본 스트림과 재처리의 시간 순서는 자동 복구되지 않는다.
- **격리 전**에는 어떤 오류를 즉시 보낼지, 나머지는 몇 번·어떤 간격으로 재시도할지 정한다. **격리 후**에는 DLQ 보존 기간과 적체 알림을 설정한다. 원본 큐로 돌려보내는 배치의 크기와 속도는 소비자가 다시 감당할 수 있는 양에 맞춘다.

## 심화 Q&A

### Q. SQS redrive 후 MessageId로 중복을 제거해도 되는가?
A. SQS의 DLQ 재구동 메시지는 새 메시지로 취급되어 `messageID`와 `enqueueTime`이 새로 부여되고 보존 기간도 다시 시작한다. 따라서 최초 처리 때 저장한 SQS MessageId만으로는 재구동된 동일 업무를 식별하지 못한다. 본문 등에 안정적인 업무 이벤트 ID를 남기고 재구동에도 유지한다. 이는 원본 큐에서 DLQ로 처음 이동할 때의 Standard/FIFO 보존 시간 규칙과 다른 단계다.

기본 redrive 작업은 이동 중 메시지 필터링·수정을 지원하지 않는다. 특정 스키마나 실패 원인만 골라 보정해야 한다면 별도 재처리 절차를 설계해야 한다. `CancelMessageMoveTask`도 이미 목적지로 이동한 메시지를 되돌리지 않으므로 취소 이후 목적지의 처리와 재실패를 계속 관측한다. 재구동 성공은 메시지 이동의 성공이며 업무 처리 성공은 소비자 결과로 따로 확인한다.

### Q. Kafka 공유 그룹의 브로커 DLQ만으로 예외별 재시도 정책이 적용되는가?
브로커가 판단하는 기준은 소비자가 보낸 개별 확인 상태와 전달 횟수다. 영구적 오류를 즉시 격리하려면 소비자가 해당 레코드를 `REJECT`로 확인하고, 일시적 오류는 재시도 정책에 맞춰 반환한다. 예외 분류, 외부 시스템의 멱등 처리, 업무 이벤트 ID 보존은 소비 경로에서 설계한다. 일반 컨슈머 그룹의 오프셋 커밋에는 이런 개별 확인 상태가 없어 Spring Kafka DLT 등 처리 계층이 격리를 담당한다.

### Q. RabbitMQ에서 재시도 횟수를 세지 않고 무한히 requeue하면 어떤 문제가 생기는가?
`basic.nack(requeue=true)`만 반복하면 컨슈머가 실패할 때마다 같은 메시지가 큐 앞쪽(또는 구현에 따라 즉시)으로 돌아와 다시 전달된다. 재시도 횟수 제한이 없으면 CPU와 네트워크, 로그를 계속 소모하는 무한 루프가 되고 다른 정상 메시지 처리까지 지연시킨다. 단순 requeue는 `x-death`를 증가시키지 않으므로 해당 헤더만 확인하면 무한 루프를 끊지 못한다. 애플리케이션 재시도 카운터, DLX 기반 retry queue 또는 quorum queue 버전에 맞는 delivery-count·지연 재시도 정책을 사용한다.

### Q. DLQ에 쌓인 메시지를 재구동(redrive)할 때 왜 순서 보장이 깨질 수 있는가?
DLQ는 보통 실패한 메시지들이 도착한 순서대로 쌓이지만, 원본이 여러 파티션/큐에서 왔거나 서로 다른 시점에 실패했다면 DLQ 안에서의 순서가 원본의 인과적 순서와 다를 수 있다. 재구동 시 이 순서 그대로 재발행하면 예를 들어 "주문 취소" 이벤트가 "주문 생성" 이벤트보다 먼저 재처리되는 상황이 생길 수 있다. aggregate/키 단위로 순서가 중요한 도메인이라면 이벤트 버전/시퀀스와 기대 상태를 검사하고 누락된 선행 이벤트를 복구하거나 해당 키 처리를 보류해야 한다. 키 정렬·키별 DLQ만으로 이미 처리된 후속 이벤트와 인과 순서를 복구할 수는 없다.

### Q. 재시도(retry)와 DLQ 전송 중 어느 것을 먼저 시도해야 하는가? 즉시 DLQ로 보내야 하는 경우는 언제인가?
일시적 오류(네트워크 타임아웃, 커넥션 풀 고갈, 외부 API 순간 장애)는 지수 백오프(exponential backoff)로 몇 차례 재시도한 뒤에도 실패하면 DLQ로 보내는 것이 맞다. 반면 역직렬화 실패, 스키마 불일치, `ClassCastException` 같은 결정적(deterministic) 오류는 재시도해도 결과가 달라지지 않으므로 즉시 DLQ로 보내는 것이 리소스 낭비를 줄인다. Spring Kafka의 `@RetryableTopic(exclude = {...})`처럼 예외 타입별로 재시도 여부를 분기하는 것이 실무 표준이다.

### Q. SQS의 `maxReceiveCount`와 가시성 제한 시간(visibility timeout)은 어떤 관계가 있는가?
메시지를 받은 컨슈머가 가시성 제한 시간 안에 삭제하지 않으면 다시 노출되고, 실제로 재수신될 때 수신 횟수가 증가한다. 정상 처리보다 제한 시간이 짧으면 같은 메시지를 여러 컨슈머가 처리하거나 `maxReceiveCount`에 도달해 DLQ로 보낼 수 있다. 처리 시간에 여유를 두거나 만료 전에 `ChangeMessageVisibility`를 호출한다. 새 가시성 제한 시간은 호출 시점부터 계산되며 그 수신에만 적용된다. 가시성 제한의 최대 12시간은 해당 `ReceiveMessage` 요청으로부터 계산하며, 남은 한도보다 큰 연장 요청은 오류가 난다.

같은 메시지를 재수신하면 `ReceiptHandle`이 바뀐다. 컨슈머는 현재 수신 건의 핸들로 연장·삭제한다. 예전 핸들로 `DeleteMessage`를 호출하면 성공 응답을 받아도 메시지가 남을 수 있다. 연장에 실패한 워커와 재수신한 워커가 동시에 업무 처리를 끝낼 수 있으므로, 업무 이벤트 ID로 멱등 처리를 유지하고 결과 커밋 후 삭제한다.

SQS Standard 메시지의 보존 만료 기준은 DLQ 이동 후에도 원본 enqueue 시각이며 FIFO는 이동 시각으로 재설정된다. DLQ 보존 시간을 원본보다 길게 잡고 만료 전에 조사한다.

### Q. SQS의 가장 오래된 메시지 나이로 DLQ 이동 전 지연을 추적할 수 있는가?
A. Standard 소스 큐는 `maxReceiveCount > 3`일 때 삭제되지 않은 채 세 번 이상 받은 메시지를 뒤로 보낸다. 이때 `ApproximateAgeOfOldestMessage`가 더 젊은 메시지의 나이를 가리킬 수 있다. DLQ에서도 같은 이름의 지표는 원본 큐 최초 적재 이후가 아닌 DLQ로 옮겨진 이후의 시간을 나타낸다. 업무 지연을 보려면 바뀌지 않는 이벤트 생성 시각과 소스·DLQ의 적체 및 이동 지표를 함께 확인한다.

### Q. DLQ 자체가 장애를 일으킬 수 있는가?
DLQ도 결국 큐/토픽이므로 용량, 보존 기간, 파티션/샤드 한계를 가진다. 근본 원인을 방치한 채 실패가 계속 발생하면 DLQ 자체가 무한정 커져 디스크/스토리지 압박, 모니터링 조회 성능 저하로 이어질 수 있다. 또한 DLQ를 알림 없이 방치하다가 뒤늦게 대량 재구동을 시도하면 원본 시스템에 순간적으로 트래픽이 몰려 2차 장애(thundering herd)를 유발할 수 있으므로, 재구동은 속도 제한을 두고 점진적으로 수행해야 한다.

## 관련 개념

- [메시지 확인 ACK](../RabbitMQ/메시지%20확인%20ACK.md) — 소비자가 거부했을 때 재큐잉과 DLX 라우팅이 갈리는 조건을 확인한다.
- [멱등성과 메시지 순서 보장](../메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md)
- [오프셋 관리와 정확히 한 번 처리](../Kafka/오프셋%20관리와%20정확히%20한%20번%20처리.md)
- [Exchange와 Queue 바인딩](../RabbitMQ/Exchange와%20Queue%20바인딩.md)

## 참고 자료

- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — DLX 발생 조건, `x-death`, 전송 유실 범위, 큐 만료 때 남은 메시지의 처리.
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — RabbitMQ 4.3 이후의 실패 횟수와 지연 재시도, 4.4의 at-least-once DLX·원래 배달 모드 유지·발행 시 지연 전달과 큐 한도.
- [RabbitMQ 4.4.1 DLX 워커](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_fifo_dlx_worker.erl#L350-L360) · [DLX 재시도 타이머](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_fifo_dlx_worker.erl#L543-L553) — 라우팅 대상이 없을 때 전송 대기 상태에 보관, 543~553행의 재시도 타이머.
- [RabbitMQ 4.4.1 Rabbit 애플리케이션 설정](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/Makefile#L116-L119) — 내부 DLX 워커의 발행 확인 재시도 간격 기본값.
- [RabbitMQ 4.4.1 Quorum 지연 계산](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_fifo.erl#L2623-L2642) · [설정 처리](https://github.com/rabbitmq/rabbitmq-server/blob/v4.4.1/deps/rabbit/src/rabbit_quorum_queue.erl#L2007-L2027) — 반환 유형·누적 실패 횟수·지연 상한과 최대 지연 생략 시 동작.
- [Kafka 4.4 Basic Operations](https://kafka.apache.org/44/operations/basic-kafka-operations/#configuring-dead-letter-queues-dlq-on-share-groups) — 공유 그룹 DLQ의 기능 버전, 토픽 정책·접두사, 원문 복사 설정.
- [Kafka 4.4 Group Configs](https://kafka.apache.org/44/configuration/group-configs/#groupconfigs_share.delivery.count.limit) — 공유 그룹의 배달 시도 한도.
- [Kafka KIP-1191](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/373885564/KIP-1191%2BDead-letter%2Bqueues%2Bfor%2Bshare%2Bgroups) — Kafka 4.4 공유 그룹의 DLQ 대상, 원본 만료, 재시도 불가 오류·상태 갱신·중복 경계.
- [Non-Blocking Retries](https://docs.spring.io/spring-kafka/reference/4.1/retrytopic.html) — Spring Kafka 4.1의 DLT 패턴·제약.
- [Spring Kafka 4.1.1 RetryableTopic 소스](https://raw.githubusercontent.com/spring-projects/spring-kafka/v4.1.1/spring-kafka/src/main/java/org/springframework/kafka/annotation/RetryableTopic.java) — `backOff`와 총 시도 횟수.
- [Spring Kafka 4.1 Retry Topic Configuration](https://docs.spring.io/spring-kafka/reference/4.1/retrytopic/retry-config.html) — 리스너 설정·토픽과 그룹·정상 객체 및 실패 원본 바이트의 발행 설정.
- [Spring Kafka 4.1 Serialization and Deserialization](https://docs.spring.io/spring-kafka/reference/4.1/kafka/serdes.html) — 원본 바이트 처리와 토픽별 디코더.
- [Handling Exceptions](https://docs.spring.io/spring-kafka/reference/4.1/kafka/annotation-error-handling.html) — Spring Kafka 4.1의 역직렬화 실패 원문·DLT Serializer.
- [SQS SetQueueAttributes](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html) — redrive·maxReceiveCount 기본 10·큐 타입.
- [SQS StartMessageMoveTask](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_StartMessageMoveTask.html) — 이동 속도 500·동시 작업 1.
- [SQS Dead Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) — Standard/FIFO 보존 시간과 반복 수신·이동에 따른 나이 지표 해석.
- [SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) — 재노출·12시간 제한.
- [SQS ChangeMessageVisibility](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html) — 수신 핸들, 호출 시점 기준 적용, 남은 한도 초과와 재수신 시 초기화.
- [SQS DeleteMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html) — 새 수신마다 바뀌는 ReceiptHandle과 오래된 핸들의 삭제 결과.
- [SQS Configuring Dead-Letter Queue Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html) — 새 messageID/enqueueTime, 보존 기간 재시작, 필터링·수정 불가, 이미 이동한 메시지의 취소 제외.
- [RabbitMQ 4.4 Time-To-Live and Expiration](https://www.rabbitmq.com/docs/ttl) — 메시지·큐 TTL, classic·quorum 큐의 선두 만료 처리, classic 큐의 정책 변경과 재큐잉 시 만료 시각 유지.
