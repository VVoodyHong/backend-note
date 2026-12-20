---
category: "메시지 큐/Kafka"
tags: ["messaging", "kafka", "retention", "log-compaction", "operations"]
aliases: ["Kafka Retention", "Log Compaction"]
updated: 2026-12-20
---

# Kafka 로그 보존과 컴팩션

## 핵심 정의

Kafka의 로그 보존(retention)은 파티션에 어떤 기록을 얼마나 남길지 정한다. 삭제(delete)는 시간·용량 조건에 따라 오래된 로그 구간을 지운다. 로그 컴팩션(log compaction)은 같은 키의 옛 값을 정리해 최신 상태를 복원하는 데 필요한 기록을 남긴다. 압축 코덱(compression codec)은 레코드의 저장 바이트 수를 줄이는 별도 기능이다.

고객 주소가 두 번 바뀌었을 때 두 변경을 모두 감사해야 한다면 과거 값도 남겨야 한다. 고객별 주소를 바뀐 순서대로 기록하고 마지막 값만 복원한다면 컴팩션을 검토한다. [[#Q. 컴팩션은 주문의 최신 버전을 남길까?|과거 변경이 나중에 도착하면]] 마지막 값과 최신 상태는 달라진다.

## 동작 원리 / 구조

### 컴팩션과 오프셋

파티션 로그를 나눠 저장하는 파일 단위를 세그먼트(segment)라고 한다. 한 파티션에서 A의 `주소1`은 오프셋 10, B의 `주소2`는 11, A의 새 `주소3`은 12에 있다. Kafka 4.4의 일반 Java 소비자가 `auto.offset.reset=none`에서 `seek(partition, 10)`으로 시작점을 정한다.

| 로그의 상태 | 로그 시작 | 10번부터 읽은 첫 결과 |
|---|---:|---|
| 정리 전 | 10 | 10번의 A `주소1` |
| 컴팩션으로 10번 레코드 제거 | 10 | 11번의 B `주소2` |
| 보존 정책으로 10번만 있던 첫 세그먼트 삭제 | 11 | 오프셋 범위 오류 |

마지막 두 경우에 남은 레코드는 11번과 12번으로 같다. 차이는 **10번이 여전히 로그 범위 안에 있는가**다. 컴팩션은 남은 레코드의 순서와 오프셋을 유지하므로 빈 10번에서 시작해 11번을 만난다. 로그 시작이 11이면 10번은 범위 밖이라 `none` 설정에서 `OffsetOutOfRangeException`이 발생한다. [[#삭제 정책과 세그먼트|세그먼트 삭제 기준]]

컴팩션은 닫힌 세그먼트를 대상으로 한다. 백그라운드 cleaner가 처리하기 전에는 같은 키의 레코드가 여럿 남는다. `min.compaction.lag.ms`는 최소 비정리 기간이고 `max.compaction.lag.ms`는 정리 대상이 될 때까지의 지연을 조절한다. 완료 시각은 세그먼트 전환과 cleaner의 진행 상태에도 달려 있다.

**키가 없을 때와 키가 빈 문자열일 때**도 결과가 다르다. Kafka 4.4.0의 `compact` 토픽 한 파티션에서 Java `StringSerializer`로 키를 보냈다.

- 키가 `null`이면 값에 `id=42`를 적어도 브로커가 `INVALID_RECORD`로 거절했다. `send()`가 돌려준 Future에서 실패를 확인했다.
- 빈 문자열 `""`은 길이 0바이트인 유효한 키다. 이 키로 `id=42`, `id=43`을 차례로 보냈다. 세그먼트를 닫고 컴팩션이 끝난 뒤 그 키에는 **`id=43`만** 남았다.

`delete`에서 `compact` 또는 `compact,delete`로 바꾸기 전에 복원할 대상의 식별자가 실제 레코드 키로 들어가는지 확인한다. 누락된 키를 빈 문자열로 일괄 대체하면 여러 대상이 같은 키로 정리될 수 있다.

Kafka 4.4에서 `max.message.bytes`는 압축을 쓸 때 **압축된 배치**의 크기를 제한한다. `max.decompressed.message.bytes`는 압축을 푼 **개별 레코드**의 크기를 제한한다.

토픽에서 이 개별 한도를 이미 저장한 레코드의 크기보다 낮추면 해당 파티션의 컴팩션과 타임스탬프 기준 오프셋 조회가 실패할 수 있다. 이 문제는 한도를 다시 올릴 때까지 이어진다.

### 원본에서 재구축할 때 남는 가격 이력

Kafka 4.4.0의 `compact` 토픽에 상품 42의 가격 10,000원(1,000ms)과 12,000원(3,000ms)을 같은 키로 보냈다. 별도의 Kafka Streams 4.4.0 테스트에서는 원본의 정리 전후에 읽힌 값을 각각 빈 버전 저장소에 공급했다. 두 저장소 모두 이력을 60초 보관하도록 설정했다.

| 원본에서 읽힌 가격 | [[Kafka Streams#주문 시각의 가격으로 조인하기\|주문 B]]에 붙은 가격 |
|---|---:|
| 세그먼트가 닫히기 전 · 10,000원과 12,000원 | 10,000원 |
| 컴팩션 뒤 새로 조회 · 12,000원만 | `null` |

주문 B는 12,000원이 적용되기 전인 2,500ms의 가격을 찾는다. 저장소에 이력을 60초 보관하도록 설정해도 재구축에 필요한 옛 레코드는 원본이나 별도 변경 로그에 남아 있어야 한다.

### 삭제 정책과 세그먼트

소비자가 마지막으로 커밋한 위치와 무관하게 보존 정책은 세그먼트 단위로 로그를 정리한다. 세그먼트 전환, 정리 검사, 파일 제거가 각각 일어나므로 개별 메시지가 `retention.ms` 직후 사라지지는 않는다. Kafka 4.4의 토픽 설정에서 시간 단위는 밀리초다.

- `cleanup.policy`의 기본값은 `delete`다. 키별 최신값을 남기려면 `compact`를 쓰며 두 정책을 조합할 수 있다.
- `retention.ms`의 기본값은 604800000(7일)이다. `delete`의 시간 기준이며, −1은 시간 제한을 해제한다.
- `retention.bytes`의 기본값은 −1(크기 제한 없음)이다. `delete`에서 값을 지정하면 파티션별로 적용한다.
- `delete.retention.ms`의 기본값은 86400000(1일)이다. 컴팩션 대상 로그의 삭제 표식(tombstone) 보존에 쓴다.

토픽과 브로커의 설정을 함께 확인한다. `retention.ms=-1`이어도 `retention.bytes=1073741824`라면 파티션마다 1 GiB를 기준으로 오래된 세그먼트를 지운다. 한 파티션에 쓰기가 몰리면 다른 파티션에 여유가 있어도 해당 파티션의 기록부터 지워질 수 있다.

파티션 3개, 복제 계수 2라면 한도 기준으로 리더만 `1 GiB × 3 = 3 GiB`, 팔로워까지 합치면 `3 GiB × 2 = 6 GiB`다. 디스크에는 세그먼트가 정리되기까지의 여유와 인덱스·정리 작업 공간도 필요하다.

### 삭제 표식과 상태 복원

키가 있고 값이 `null`인 레코드가 삭제 표식(tombstone)이다. 값이 빈 문자열이거나 문자열 `"null"`인 경우와 구분한다. 삭제 표식은 같은 키의 이전 값을 정리하게 한다. 표식 자체도 보존 기간이 지난 뒤 후속 cleaner 작업에서 제거될 수 있다.

[[#컴팩션과 오프셋|주소 예제]]에서 12번의 A `주소3` 뒤에 `A = null`을 13번에 기록한다고 하자. 이 기록을 처음부터 읽어 만든 주소 상태에는 13번을 처리한 뒤 B의 `주소2`만 남는다. A의 상태를 이미 보유한 소비자가 13번을 읽기 전에 표식이 정리되면 A의 이전 주소를 계속 보관할 수 있다.

#### 콘솔에서 빈 문자열과 삭제 표식 구별하기

새 토픽 `compact-demo`에 키 A로 네 값을 보낸다. 다시 실행할 때는 `topic`을 사용하지 않은 새 이름으로 바꾼다. 콘솔 생산자는 `<NULL>`만 실제 null로 바꾸고, 소비자는 그 null을 다시 `<NULL>`로 표시한다. 세그먼트가 열린 동안에는 네 건이 모두 읽힌다.

연습용 브로커를 `127.0.0.1:9092`에서 실행한 상태로, Kafka 4.4 배포판의 `bin/`이 있는 디렉터리에서 다음을 실행한다. 새 토픽 생성에 성공하면 네 레코드를 보내고 읽는다.

```shell
broker=127.0.0.1:9092
topic=compact-demo
bin/kafka-topics.sh --bootstrap-server "$broker" --create \
  --topic "$topic" --partitions 1 --replication-factor 1 \
  --config cleanup.policy=compact &&
printf '%s\n' 'A:주소1' 'A:' 'A:null' 'A:<NULL>' |
  bin/kafka-console-producer.sh --bootstrap-server "$broker" \
    --topic "$topic" --reader-property parse.key=true \
    --reader-property key.separator=: \
    --reader-property 'null.marker=<NULL>' &&
bin/kafka-console-consumer.sh --bootstrap-server "$broker" \
  --topic "$topic" --from-beginning --max-messages 4 --timeout-ms 7000 \
  --formatter-property print.key=true \
  --formatter-property key.separator=: \
  --formatter-property 'null.literal=<NULL>'
```

아래는 소비자 출력이다. 각 줄을 차례로 반영하는 주소록에서 두 번째 줄은 빈 문자열로, 세 번째 줄은 네 글자 `null`로 주소가 바뀐다. 마지막 줄에서 A를 지운다.

```text
A:주소1
A:
A:null
A:<NULL>
```

전체 상태를 재구축하는 중에도 표식이 정리될 수 있으므로, 데이터 크기·처리량에 비해 `delete.retention.ms`가 충분한지 확인한다. `compact,delete`에서는 시간·용량 삭제가 함께 적용돼 키의 마지막 값도 보존 범위 밖에서 사라질 수 있다.

## 실무 관점

- **이력과 최종 상태의 요구를 나눈다.** 중간 상태마다 업무를 실행하거나 임의 시점까지 복원해야 한다면 최종 상태 토픽과 전체 이력을 남길 토픽을 분리할 수 있다. [[이벤트 소싱#Kafka에 계좌 이력을 보관한다면|계좌 ID를 키로 쓸 때 남는 기록]]
- **업무 ID를 바이트로 쓰는 방식도 고정한다.** Kafka 4.4.0의 한 파티션에 상품 42의 값을 두 번씩 보냈다. 키 바이트를 16진수로 보면 UTF-8 문자열 `"42"`는 `34 32`, `LongSerializer`로 쓴 정수 42는 `00 00 00 00 00 00 00 2a`다. 실제 컴팩션 후에도 문자열 키의 마지막 값과 정수 키의 마지막 값이 **둘 다** 남았다. 키 바이트가 같아도 파티셔너 변경으로 다른 파티션에 쓰면 이전 파티션의 값은 별도로 남는다.
- **복구 중 새 작업도 들어오는가?** 적체 12,000건을 초당 100건씩 처리해도 매초 80건이 더 오면 [[컨슈머 랙과 백프레셔#쌓인 작업을 따라잡는 데 얼마나 걸릴까?|따라잡는 데 10분]]이 걸린다. 시간 기준 보존을 줄이기 전에는 소비 중단 시간과 재구축 시간을 더해 보존 기간과 비교한다.
- **오프셋 초기화 범위를 확인한다.** Kafka 4.4의 `auto.offset.reset` 기본값은 `latest`다. 커밋 위치가 없거나 로그의 읽기 범위를 벗어나면 최신 위치로 이동해 남아 있는 과거 레코드도 건너뛸 수 있다. `earliest`는 로그 시작 오프셋으로 이동하며 그 위치에 레코드가 없으면 다음 남은 레코드부터 읽는다. 누락을 자동 수용하면 안 되는 업무는 `none`의 오류 처리와 별도 복구 절차를 검토한다.
- **보존 설정만으로 디스크가 즉시 줄어들지 않는다.** 세그먼트와 cleaner 진행 상태, 파티션 크기를 관측한다. 정리 지연과 소비 지연은 서로 다른 지표다. 원격 계층 저장소를 쓰는 경우 전체 보존과 로컬 보존도 구분한다.

## 심화 Q&A

### Q. 컴팩션은 주문의 최신 버전을 남길까?
같은 파티션의 같은 키에서는 더 뒤의 오프셋이 기준이다. 과거 이벤트를 재발행해 새 오프셋을 받으면 그 값이 남을 수 있다.

로컬 Kafka 4.4.0의 두 `compact` 토픽에 키 `order-1`의 `v8`을 오프셋 100, 값이 `null`인 삭제 표식을 101에 보냈다. 한 토픽에만 과거 상태 `v7`을 102로 추가했다. 세그먼트를 넘긴 뒤 정리가 끝난 로그를 처음부터 읽었다.

| 오프셋 101 뒤의 입력 | 정리 뒤 `order-1` 레코드 | 빈 상태에서 재구축한 결과 |
|---|---|---|
| 후속 입력 없음 | 101 · 삭제 표식 | 주문 없음 |
| `v7` 재발행 | 102 · `v7` | `v7`인 주문이 다시 생김 |

기존 소비자는 삭제를 기억할 수 있다. 빈 상태에서 다시 만든 소비자는 `v7`만 보므로 과거 주문을 되살린다. 삭제 표식과 함께 마지막 버전도 지웠다면 새 입력을 거를 기준이 없다. 재발행 전에 원본에서 현재 상태와 버전을 확인하거나 삭제 버전을 따로 보존한다. `min.compaction.lag.ms`를 늘려도 어떤 버전이 최신인지 판정해 주지는 않는다.

### Q. 같은 키로 새 이벤트를 보내면 이전 이벤트의 외부 효과도 취소되는가?
컴팩션은 Kafka에 보관된 로그를 정리할 뿐 이미 처리한 결제·메일·DB 갱신을 되돌리지 않는다. 소비자의 업무 멱등성과 보상 절차는 별도다.

### Q. tombstone을 놓친 소비자는 latest로 이동해 복구할 수 있는가?
`latest`로 건너뛰어도 로컬 주소록의 A는 그대로 남는다. 원본 스냅샷과 이후 변경을 연결하거나, 보존 조건을 충족하는 로그로 빈 상태부터 재구축하는 절차가 필요하다. 기존 상태를 유지한 재개와 전체 재구축을 구분한다.

### Q. retention을 늘리면 이미 삭제된 로그를 다시 읽을 수 있는가?
보존 기간을 늘려도 이미 삭제된 로그는 복구되지 않는다. 새 설정은 남아 있는 로그와 이후 기록에 적용된다. 필요한 구간이 없으면 외부 백업·원본 재조회 등 다른 근거가 필요하며, 재발행할 때 중복 업무 효과를 막아야 한다.

### Q. 컴팩션 지연 한도가 개인정보 삭제 시한일까?
`max.compaction.lag.ms`로는 삭제 완료 시한을 보장할 수 없다. 레코드가 컴팩션 대상이 되기까지의 지연을 제한해도 실제 cleaner 실행과 파일 교체 시점은 달라질 수 있다. 개인정보 삭제 시한을 맞추려면 복제본, 원격 저장소, 백업, 다운스트림 복사본의 보존도 따로 확인해야 한다.

## 관련 개념
- [Kafka 아키텍처](Kafka%20아키텍처.md)
- [컨슈머 랙과 백프레셔](컨슈머%20랙과%20백프레셔.md)
- [오프셋 관리와 정확히 한 번 처리](오프셋%20관리와%20정확히%20한%20번%20처리.md)
- [Kafka Streams](Kafka%20Streams.md)
- [이벤트 소싱](../이벤트%20기반%20아키텍처/이벤트%20소싱.md)
- [멱등성과 메시지 순서 보장](../메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md)

## 참고 자료

- Kafka 4.4 [Replication](https://kafka.apache.org/44/design/design/#replication) · [Log Compaction](https://kafka.apache.org/44/design/design/#what-guarantees-does-log-compaction-provide) — 파티션별 복제, 빈 오프셋 조회와 순서 유지, 같은 키의 후속 기록, 표식 제거 및 cleaner 완료 시한의 한계.
- [Kafka 4.4 KafkaConsumer `seek`](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html#seek(org.apache.kafka.common.TopicPartition,long)) — 로그 범위 밖의 위치를 읽을 때 `auto.offset.reset`에 따른 결과.
- Kafka 4.4.0의 [LineMessageReader](https://raw.githubusercontent.com/apache/kafka/4.4.0/tools/src/main/java/org/apache/kafka/tools/LineMessageReader.java)와 [DefaultMessageFormatter](https://raw.githubusercontent.com/apache/kafka/4.4.0/tools/src/main/java/org/apache/kafka/tools/consumer/DefaultMessageFormatter.java) — 콘솔 입력에서 null 표시를 읽는 법과 콘솔 출력에서 실제 null을 표시하는 법.
- [Consumer Configs](https://kafka.apache.org/44/configuration/consumer-configs/) — Kafka 4.4: 유효한 시작 위치가 없을 때의 `latest`·`earliest`·`none`.
- [Kafka 4.4 Monitoring](https://kafka.apache.org/44/operations/monitoring/) — `RetentionSizeInPercent`와 `LocalRetentionSizeInPercent`가 비교하는 파티션 크기와 보존 한도.
- [Kafka 4.4 Topic Configs](https://kafka.apache.org/44/configuration/topic-configs/) — `cleanup.policy`·`retention.ms`·`retention.bytes`·`delete.retention.ms` 기본값과 컴팩션 대상 세그먼트, `max.decompressed.message.bytes`가 컴팩션·타임스탬프 오프셋 조회에 미치는 영향.
- [Kafka 4.4.0 LogValidator.validateKey](https://github.com/apache/kafka/blob/4.4.0/storage/src/main/java/org/apache/kafka/storage/internals/log/LogValidator.java#L556-L568) — 컴팩션 토픽에서 키의 존재 여부를 검사하고 누락 시 `INVALID_RECORD`를 반환하는 조건.
