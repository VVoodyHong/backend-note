---
category: "메시지 큐/Kafka"
tags: ["messaging", "kafka", "retention", "log-compaction", "운영"]
aliases: ["Kafka Retention", "Log Compaction"]
updated: 2026-12-01
---

# Kafka 로그 보존과 컴팩션

## 핵심 정의

Kafka의 로그 보존(retention)은 파티션에 어떤 기록을 얼마나 남길지 정한다. 삭제(delete)는 시간·용량 조건에 따라 오래된 로그 구간을 지운다. 로그 컴팩션(log compaction)은 같은 키의 옛 값을 정리해 최신 상태를 복원하는 데 필요한 기록을 남긴다. 압축 코덱(compression codec)은 레코드의 저장 바이트 수를 줄이는 별도 기능이다.

고객 주소가 두 번 바뀌었을 때 두 변경을 모두 감사해야 한다면 과거 값도 남겨야 한다. 고객별 최신 주소를 복원하는 목적이라면 컴팩션을 고려할 수 있다.

일반 컨슈머 그룹의 오프셋 커밋은 소비 진행 위치를 저장한다. 토픽 보존 정책은 소비 진행과 독립적으로 실행된다. 별도 버전 표기가 없는 설정값과 일반 컨슈머 그룹 설명은 **Kafka 4.3** 기준이다.

## 동작 원리 / 구조

### 삭제 정책과 세그먼트

파티션 로그는 여러 세그먼트(segment) 파일로 나뉜다. 보존 정리는 세그먼트 단위이므로 `retention.ms`를 개별 메시지의 정확한 삭제 타이머로 해석하지 않는다. 세그먼트 전환, 정리 검사, 실제 파일 제거 시점이 함께 영향을 준다.

| 설정 | Kafka 4.3 기본값 | 의미 |
|---|---|---|
| `cleanup.policy` | `delete` | `compact` 또는 `compact,delete`도 선택 가능 |
| `retention.ms` | `604800000`(7일) | delete 정책의 시간 보존; `-1`은 시간 제한 없음 |
| `retention.bytes` | `-1` | delete 정책의 **파티션별** 크기 한도; 기본은 크기 제한 없음 |
| `delete.retention.ms` | `86400000`(1일) | 컴팩션 토픽의 삭제 표식 보존 관련 설정 |

토픽 override와 브로커 기본 설정을 함께 확인한다. `retention.ms=-1`이어도 양수의 `retention.bytes`가 적용되면 과거 데이터가 삭제될 수 있다. 용량은 파티션별 편향·복제 계수·세그먼트 여유·정리 작업 공간까지 계산한다.

### 컴팩션과 오프셋

```text
정리 전: offset 10  key=A  value=주소1
         offset 11  key=B  value=주소2
         offset 12  key=A  value=주소3

정리 후 가능한 상태:
         offset 11  key=B  value=주소2
         offset 12  key=A  value=주소3
```

컴팩션 뒤에도 남은 레코드는 원래 순서와 오프셋을 유지한다. Kafka 4.4에서 위 예시의 오프셋 10을 `seek`하면 다음 남은 오프셋 11부터 가져온다. 오프셋이 파티션의 읽기 범위에 있으면 정리로 생긴 빈 위치도 유효하므로 소비가 이어진다. 오프셋 차이와 실제 메시지 건수가 달라질 수 있는 이유다.

컴팩션은 닫힌 세그먼트를 대상으로 한다. 백그라운드 cleaner가 처리하기 전에는 같은 키의 레코드가 여럿 남는다. `min.compaction.lag.ms`는 최소 비정리 기간이고 `max.compaction.lag.ms`는 정리 대상이 될 때까지의 지연을 조절한다. 완료 시각은 세그먼트 전환과 cleaner의 진행 상태에도 달려 있다.

컴팩션 토픽에는 레코드 키가 필요하다. Kafka 4.3.1 브로커는 키가 null인 레코드를 `INVALID_RECORD`로 거부한다. payload 안에 업무 ID가 있어도 Kafka record key를 생략하면 이 조건을 충족하지 않는다. delete 토픽을 `compact` 또는 `compact,delete`로 변경할 때 모든 생산자의 키 설정과 비동기 send 결과를 먼저 점검한다. 실패를 피하려 모든 이벤트에 같은 고정 키를 넣으면 서로 독립된 업무의 과거 값을 같은 파티션 안에서 정리하게 되므로, 복원할 상태의 식별자를 키로 사용한다.

Kafka 4.4의 `max.decompressed.message.bytes`는 압축을 푼 개별 레코드의 크기를 제한한다. `max.message.bytes`는 코덱을 쓰는 경우 압축된 배치의 크기를 제한한다. 토픽의 제한을 이미 보관 중인 레코드 크기보다 작게 낮추면, 한도를 다시 올릴 때까지 해당 파티션의 컴팩션과 타임스탬프 기준 오프셋 조회가 실패할 수 있다.

### 삭제 표식과 상태 복원

키가 있고 값이 `null`인 레코드가 삭제 표식(tombstone)이다. 값이 빈 문자열이거나 문자열 `"null"`인 경우와 구분한다. 삭제 표식은 같은 키의 이전 값을 정리하게 한다. 표식 자체도 보존 기간이 지난 뒤 후속 cleaner 작업에서 제거될 수 있다.

오래 멈춘 소비자가 기존 로컬 상태를 유지한 채 재개하면 삭제 표식을 놓쳐 이미 삭제된 값을 계속 보관할 수 있다. 전체 상태 재구축도 읽기 도중 표식이 정리될 수 있으므로, 데이터 크기·처리량에 비해 `delete.retention.ms`가 충분한지 확인한다. `compact,delete`에서는 시간·용량 삭제가 함께 적용돼 키의 마지막 값도 보존 범위 밖에서 사라질 수 있다.

## 실무 관점

- **이력과 최종 상태의 요구를 나눈다.** 매 주문 상태 전이가 감사·재계산에 필요하면 같은 주문 키의 과거 이벤트를 컴팩션으로 지워도 되는지 먼저 판단한다. 최종 상태 토픽과 전체 이벤트 이력 토픽을 분리하는 설계도 가능하다([[이벤트 소싱]]).
- **키·파티셔닝을 안정적으로 유지한다.** 컴팩션의 비교 범위는 파티션 내부다. 키 직렬화나 파티셔너를 변경해 같은 업무 키가 다른 파티션으로 이동하면 이전 파티션의 값을 새 파티션의 값으로 정리하지 못한다.
- **소비 중단 허용 시간과 재구축 시간을 보존 창 안에 둔다.** 운영자가 복구를 시작하는 시간뿐 아니라 밀린 데이터를 실제 처리하는 시간도 필요하다. 보존 축소 전에는 각 소비자의 복구 요구를 확인한다.
- **오프셋 초기화 범위를 확인한다.** Kafka 4.3의 `auto.offset.reset` 기본값은 `latest`다. 커밋 위치가 없거나 로그의 읽기 범위를 벗어나면 최신 위치로 이동해 남아 있는 과거 레코드도 건너뛸 수 있다. `earliest`는 로그 시작 오프셋으로 이동하며 그 위치에 레코드가 없으면 다음 남은 레코드부터 읽는다. 누락을 자동 수용하면 안 되는 업무는 `none`의 오류 처리와 별도 복구 절차를 검토한다.
- **보존 설정만으로 디스크가 즉시 줄어들지 않는다.** 세그먼트와 cleaner 진행 상태, 파티션 크기를 관측한다. 정리 지연과 소비 지연은 서로 다른 지표다. 원격 계층 저장소를 쓰는 경우 전체 보존과 로컬 보존도 구분한다.

## 심화 Q&A

### Q. 오래된 이벤트를 compact 토픽에 재발행하면 최신 업무 버전이 자동으로 남는가?
A. Kafka 4.3 컴팩션은 같은 파티션·키의 더 뒤쪽 로그 기록을 기준으로 정리한다. payload의 업무 버전이나 이벤트 발생 시각을 비교해 큰 값을 고르는 기능이 아니다. 예를 들어 다음 순서라면 재발행된 구값이 마지막 값으로 남을 수 있다.

```text
offset 100  key=order-1  value=상태 v8
offset 101  key=order-1  value=null       # 삭제 표식
offset 102  key=order-1  value=상태 v7    # 과거 실패 기록의 재발행
```

소비자가 예전에 삭제를 보았더라도 빈 상태에서 로그를 재구축하는 새 소비자는 그 기억이 없다. 재처리 경로에서 권위 있는 현재 상태·버전을 확인하거나, 버전 검사를 거친 결과만 최종 상태 토픽에 발행해야 한다. consumer가 가진 값의 버전만 비교하는 방식은 tombstone 처리로 비교 기준까지 지운 경우를 별도로 다뤄야 한다. `min.compaction.lag.ms`를 늘리는 것은 조사 시간을 늘릴 뿐 잘못된 재발행의 의미를 고치지 않는다.

### Q. compact 토픽은 모든 과거 이벤트를 다시 읽을 수 있는가?
A. 아니다. 컴팩션은 같은 키의 중간 값을 제거할 수 있다. 최종 상태 재구축에는 적합하지만 중간 이벤트마다 실행해야 하는 업무나 임의 시점 복원에는 필요한 정보가 부족할 수 있다. 저장 시점부터 필요한 이력 정책을 정해야 한다.

### Q. 같은 키로 새 이벤트를 보내면 이전 이벤트의 외부 효과도 취소되는가?
A. 아니다. 컴팩션은 Kafka에 보관된 로그를 정리할 뿐 이미 처리한 결제·메일·DB 갱신을 되돌리지 않는다. 소비자의 업무 멱등성과 보상 절차는 별도다.

### Q. tombstone을 놓친 소비자는 latest로 이동해 복구할 수 있는가?
A. 오프셋만 이동해도 로컬에 남은 구값은 삭제되지 않는다. 원본 스냅샷과 이후 변경을 연결하거나, 보존 조건을 충족하는 로그로 빈 상태부터 재구축하는 절차가 필요하다. 기존 상태를 유지한 재개와 전체 재구축을 구분한다.

### Q. retention을 늘리면 이미 삭제된 로그를 다시 읽을 수 있는가?
A. 아니다. 변경된 설정은 남아 있는 로그와 이후 기록의 보존에 적용된다. 필요한 구간이 없으면 외부 백업·원본 재조회 등 다른 근거가 필요하며, 재발행할 때 중복 업무 효과를 막아야 한다.

### Q. max.compaction.lag.ms를 짧게 하면 개인정보가 그 시간 안에 반드시 삭제되는가?
A. 아니다. 정리 대상 선정과 실제 cleaner 실행·파일 교체는 구분해야 한다. 복제본, 원격 저장소, 백업, 다운스트림 복사본의 보존도 별도로 다룬다. 규정상 삭제 시한은 이 설정 하나로 보장한다고 설명하지 않는다.

## 관련 개념
- [[Kafka 아키텍처]]
- [[컨슈머 랙과 백프레셔]]
- [[오프셋 관리와 정확히 한 번 처리]]
- [[Kafka Streams]]
- [[이벤트 소싱]]
- [[멱등성과 메시지 순서 보장]]

## 참고 자료

- [Topic Configs](https://kafka.apache.org/43/configuration/topic-configs/) — Kafka 4.3: cleanup·retention·tombstone·정리 지연 설정과 기본값.
- [Kafka 4.4 Design: Log Compaction](https://kafka.apache.org/44/design/design/#what-guarantees-does-log-compaction-provide) — Log Compaction Basics의 빈 오프셋 조회와 순서 유지, 표식 제거 및 cleaner 완료 시한의 한계.
- [Consumer Configs](https://kafka.apache.org/43/configuration/consumer-configs/) — Kafka 4.3: 유효한 시작 위치가 없을 때의 `latest`·`earliest`·`none`.
- [Monitoring](https://kafka.apache.org/43/operations/monitoring/) — Kafka 4.3: 파티션 크기와 전체·로컬 보존 크기 비율.
- [Kafka 4.4 Topic Configs](https://kafka.apache.org/44/configuration/topic-configs/) — `delete.retention.ms`와 컴팩션 대상이 되는 세그먼트, `max.decompressed.message.bytes`가 컴팩션·타임스탬프 오프셋 조회에 미치는 영향.
- [Kafka 4.3.1 LogValidator.validateKey](https://github.com/apache/kafka/blob/4.3.1/storage/src/main/java/org/apache/kafka/storage/internals/log/LogValidator.java) — 컴팩션 토픽의 키 없는 레코드 거부. payload 내부 ID는 검사 대상이 아니다.
