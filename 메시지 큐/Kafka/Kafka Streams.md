---
category: "메시지 큐/Kafka"
tags: ["messaging", "kafka", "kafka-streams", "stream-processing", "state-store"]
aliases: ["KTable"]
updated: 2026-12-20
---

# Kafka Streams

## 핵심 정의
Kafka Streams는 애플리케이션 안에서 Kafka 토픽을 읽어 변환·집계하고 결과를 다른 토픽에 쓰는 라이브러리다. 예를 들어 상품별 가격을 갱신하다가 [[#주문 시각의 가격으로 조인하기|주문이 들어올 때마다 해당 가격을 붙여]] 내보낼 수 있다.

## 동작 원리 / 구조

### KStream vs KTable

같은 상품 키에 가격 10,000원, 12,000원이 차례로 들어왔다고 하자. 가격 **입력이 몇 건인지** 세려면 KStream의 두 레코드가 모두 의미 있다. 새 주문에 붙일 **현재 가격**이 필요하면 KTable에서 그 키의 최신 값 12,000원을 본다.

| 구분 | KStream | KTable |
|---|---|---|
| 의미 | 독립적인 이벤트의 흐름(append-only) | 키별 최신 값을 유지하는 변경 로그(changelog) |
| 같은 키 재입력 | 별개의 레코드로 누적 | 기본 저장소에서 이전 값을 교체 |
| 대표 연산 | `map`, `filter`, `flatMap` | `groupBy` + `aggregate`, `join` |

KStream을 `groupByKey().aggregate()`로 집계하면 KTable이 된다. KTable은 필요할 때 로컬 저장소에 상태를 유지한다. 입력 토픽에 컴팩션이 필수인 것은 아니다. `toStream()`은 이후의 변경을 스트림으로 내보낸다. 이때 값 `null`은 삭제 표식(tombstone)이다.

상품 42의 가격은 `KTable`, 주문은 `KStream`으로 읽는다. 주문을 왼쪽에 둔 `leftJoin()`은 가격을 찾지 못해도 주문을 내보낸다. 이때 조인 함수가 받는 가격은 `null`이다.

같은 상품의 주문과 가격을 한 처리 단위인 태스크(task)가 함께 읽도록 두 토픽의 파티션 수와 키 직렬화·분배 방식을 맞췄다. 같은 상품 ID를 같은 번호의 파티션으로 보내는 구성이다(co-partitioning).

Kafka Streams 4.4.0에서 아래 순서로 입력하자 주문이 들어올 때만 새 출력이 생겼다.

| 입력 | 조인 출력 |
|---|---|
| 가격 10,000원 등록 뒤 주문 A | A에 10,000원 |
| 가격만 12,000원으로 갱신 | 출력 없음 |
| 주문 B | B에 12,000원 |
| 가격을 null 표식으로 삭제 | 출력 없음 |
| 주문 C | C에 가격 없음 |

가격 테이블의 갱신·삭제는 다음 주문이 조인할 상태를 바꾼다. 기존 주문 A가 이미 낸 결과는 그대로 남는다. [[#Q. 가격 합계를 갱신할 때 왜 이전 가격을 빼야 할까?|상품별 현재 가격의 합계]]를 관리한다면 가격이 바뀔 때마다 결과도 바뀐다.

### 주문 시각의 가격으로 조인하기

시간을 바꿔 새로 실행한다. 상품 42의 가격으로 10,000원(1,000ms)과 12,000원(3,000ms)을 처리한 뒤 주문 B(2,500ms)와 D(4,000ms)가 들어왔다. 가격은 원 단위다. B는 12,000원으로 오르기 **전에 발생했지만 인상 뒤에 도착**했다.

```text
수신  10,000 → 12,000 → B → D
시각  10,000 → B → 12,000 → D
```

Kafka Streams 4.4.0의 `TopologyTestDriver`에서 조인 대기 시간(grace period)을 따로 두지 않고 `leftJoin()`을 실행했다. 가격 테이블의 저장소만 바꿨다.

| 가격 저장소 | 주문 B | 주문 D |
|---|---:|---:|
| 기본 | 12,000원 | 12,000원 |
| 버전 이력 60초 | 10,000원 | 12,000원 |

기본 저장소는 마지막으로 처리한 가격을 조회한다. `Stores.persistentVersionedKeyValueStore`로 만든 버전 저장소는 **주문의 시각 이하에서 가장 최근인 가격**을 조회한다. [[Kafka 로그 보존과 컴팩션#원본에서 재구축할 때 남는 가격 이력|옛 가격 없이 상태를 다시 만든 경우]]

#### 2,000ms의 가격 변경이 뒤늦게 도착한다면

같은 실험에서 12,000원을 반영한 직후, 두 주문을 받기 전에 11,000원(2,000ms)을 추가로 처리했다.

| 가격 저장소 | 주문 B | 주문 D |
|---|---:|---:|
| 기본 | 11,000원 | 11,000원 |
| 버전 이력 60초 | 11,000원 | 12,000원 |

B에는 두 저장소 모두 11,000원이 붙었다. D에는 마지막으로 처리한 11,000원과 D의 시각에 유효했던 12,000원이 각각 붙었다. 두 주문이 모두 처리된 뒤 11,000원을 입력한 실행에서는 조인 결과가 다시 나오지 않았다.

**주문 B를 처리하기 전에 늦은 가격을 기다릴 수도 있을까?** 버전 저장소를 유지하고 `leftJoin()`의 `Joined` 설정에 `withGracePeriod(Duration.ofMillis(1000))`을 적용했다. 가격 10,000원과 12,000원을 반영한 뒤 입력 순서를 바꿨다.

1. 주문 B(2,500ms)를 넣고 테스트 드라이버의 벽시계를 하루 앞당겼다. 출력은 없었다.
2. 늦은 가격 11,000원(2,000ms)을 넣었다. 아직 출력이 없었다.
3. 주문 D(4,000ms)를 넣자 **B에 11,000원이 붙어** 나왔다. D는 아직 대기 중이었다.

버전 이력 60초는 과거 가격을 조회할 수 있는 기간이다. 조인의 1초는 가격을 조회하기 전에 주문을 보류하는 시간이다.

**어떤 입력이 주문 B의 대기를 끝낼까?** 새 `TopologyTestDriver`에 처음 두 가격을 넣고 1·2단계까지만 실행했다. 앞의 드라이버를 그대로 쓰면 주문 D로 주문 쪽 시간이 이미 4,000ms에 도달해 B를 다시 넣자마자 11,000원이 붙어 나온다.

새 드라이버에서 상품 43의 레코드를 같은 태스크에 차례로 넣었다. 주문 B의 대기 경계는 `2,500 + 1,000 = 3,500ms`다.

| 상품 43의 입력 | B의 출력 |
|---|---|
| 가격 · 6,000ms | 없음 |
| 주문 · 3,499ms | 없음 |
| 주문 · 3,500ms | 11,000원 |

가격 시각이 경계를 넘어도 주문 쪽 시간은 그대로였다. 같은 상품의 다음 주문이 없어도 같은 조인 처리기에 들어온 **다른 상품의 주문**이 경계에 닿자 B가 나왔다.

#### 같은 파티션의 다른 상품이 이력 조회 범위를 바꿀 때

조인 대기를 다시 끄고 버전 저장소의 이력 보존 기간만 60초로 둔다. 상품 42의 가격 10,000원과 12,000원을 차례로 반영했다. 주문 B(2,500ms) 직전에 같은 파티션에 상품 43의 가격을 넣고 그 시각만 바꿨다.

| 상품 43의 시각 | B와의 차이 | B의 가격 |
|---|---:|---:|
| 62,500ms | 60,000ms | 10,000원 |
| 62,501ms | 60,001ms | `null` |

저장소는 같은 파티션에서 관측한 가장 큰 시각을 기준으로 이력을 조회한다. 62,501ms에서 60초를 빼면 2,501ms다. B는 그보다 1ms 이르므로 이미 교체된 10,000원을 찾지 못했다. 12,000원 갱신만 뺀 실행에서는 10,000원이 여전히 상품 42의 최신 가격이어서 범위 밖에서도 B에 붙었다.

### 토폴로지와 태스크
애플리케이션의 연산을 연결한 방향 그래프를 프로세서 토폴로지(processor topology)라고 한다. Kafka Streams는 하위 토폴로지(sub-topology)별로 입력 파티션을 묶어 태스크에 배정한다. 각 인스턴스의 처리 스레드(`num.stream.threads`)가 태스크를 나눠 맡는다.

```mermaid
flowchart TD
    accTitle: Kafka Streams 태스크가 파티션 0의 상태를 새 인스턴스에서 복구하는 경로
    accDescr: 태스크 0-0이 입력 파티션 0을 처리해 출력을 쓰고 로컬 상태를 갱신한다. 상태 변경을 기록한 changelog 파티션 0은 태스크가 이동한 뒤 새 인스턴스의 상태를 복원하는 데 쓰인다.
    P["입력 파티션 0"] --> Task["태스크 0-0"]
    Task --> Store["로컬 상태 갱신"]
    Task --> Out["출력 토픽"]
    Store --> Ch["변경 로그의 파티션 0"]
    Ch -.이동 후 복원.-> New["새 인스턴스의 태스크 0-0"]
```

입력 토픽이 하나인 그림에서 파티션 1은 별도 태스크 `0-1`과 자체 로컬 상태·변경 로그 파티션을 쓴다. 앞의 조인 태스크는 주문과 가격 두 토픽의 같은 번호 파티션을 함께 읽었다.

- 각 단계의 병렬도는 해당 단계의 입력 파티션 수로 제한된다. 키를 다시 분배하는 토픽(repartition topic)을 거치면 다음 단계의 병렬도가 달라질 수 있다. [[파티션과 컨슈머 그룹#파티션 할당 규칙|일반 소비자가 파티션을 나눠 읽는 경우]]
- 집계·조인 등은 로컬 상태 저장소(state store, 기본 RocksDB)를 쓴다. 상태 변경을 내부 변경 로그(changelog) 토픽에도 기록해 두면 다른 인스턴스가 이를 재생해 복구할 수 있다. 원본 토픽을 재사용하거나 로깅을 끈 경우에는 복구에 필요한 이력이 어디 남는지 따로 확인한다.
- 윈도우 연산(windowing)은 시간 기반으로 레코드를 그룹화한다. Tumbling, Hopping, Sliding, Session 윈도우를 지원하며 `grace period`로 지연 도착 데이터를 얼마나 기다릴지 설정한다.

### grace period는 벽시계 타이머가 아니다

태스크가 집계에 사용할 레코드를 받으면 그 타임스탬프를 기준으로 **스트림 시간**(stream time)을 갱신한다. 이 시간이 종료 경계에 도달하면 창이 닫힌다. 고정 창 `[10:00, 10:10)`에 grace 5분을 주면 종료 경계는 10:15다. `Suppressed.untilWindowCloses(...)`를 사용한 Kafka Streams 4.4.0의 `TopologyTestDriver`에서 주문 42의 10:00 창을 관측했다.

| 태스크의 관측 순서 | 저장 건수 | 새 출력 |
|---|---:|---|
| 주문 42 · 10:01 | 1건 | 없음 |
| 다른 주문 · 10:11 | 1건 | 없음 |
| 입력 없이 벽시계 30분 | 1건 | 없음 |
| 늦은 주문 42 · 10:09 | 2건 | 없음 |
| 다른 주문 · 10:15 | 2건 | 최종값 `2` 한 건 |
| 다시 늦은 주문 42 · 10:09 (제외) | 2건 유지 | 없음 |

같은 10:09 레코드도 **태스크가 10:15 레코드를 받기 전**에는 집계에 들어가고 그 뒤에는 빠진다. 잘못된 미래 타임스탬프 하나가 이후 정상 레코드를 늦은 데이터로 만들 수 있다.

### 정확히 한 번 처리
`processing.guarantee=exactly_once_v2`는 출력 토픽에 쓴 레코드와 상태 변경 로그, 입력 오프셋을 [[오프셋 관리와 정확히 한 번 처리#트랜잭션과 정확히 한 번 처리|같은 Kafka 트랜잭션]]으로 묶는다. 출력 소비자는 `read_committed`로 읽는다. 외부 HTTP 요청이나 DB 변경은 이 트랜잭션에서 롤백할 수 없다.

### 태스크를 누가 배정할까?

기본 `classic` 프로토콜은 클라이언트가 배정을 계산한다. Kafka 4.2 이상 브로커와 클라이언트에서 `group.protocol=streams`를 선택하면 브로커가 계산한다(변경 제안 KIP-1071). 새 4.2 이상 클러스터에서는 서버 기능이 켜져 있다.

Kafka 4.4에서 `streams`를 쓸 때는 다음을 확인한다.

- **정적 멤버십(static membership)**. `group.instance.id`는 양쪽 모두 4.4 이상이어야 한다. 이전 브로커가 설정을 거부하면 클라이언트가 종료된다. 영속 상태 저장소가 없으면 재시작할 때 프로세스 ID가 바뀌어 배정도 다시 계산된다.
- **배정 전략**. 브로커의 `group.streams.assignors`에 할당기(task assignor)를 등록하고 그룹의 `streams.assignor.name`으로 고른다. 기본 sticky 할당기는 랙(rack)이나 가용 영역 같은 배치 위치를 고려하지 않는다. 대기 태스크를 위치별로 분산하려면 브로커나 그룹에 태그 키를 지정하고 인스턴스마다 `client.tag.<key>` 값을 제공한다.
- 실행 중 그룹 전환과 상태를 미리 준비하는 태스크(warmup task)는 지원하지 않는다.

Kafka 4.4에서 종료 시 그룹에 남을지는 `org.apache.kafka.streams.CloseOptions`로 정한다. 이름이 비슷한 `KafkaStreams.CloseOptions`는 4.2부터 사용 중단이 권고된 이전 API다.

기본값 `GroupMembershipOperation.DEFAULT`에서 classic 멤버는 그룹에 남는다. streams 프로토콜에서는 동적 멤버가 떠나고 정적 멤버는 세션 만료까지 남는다. 명시적으로 떠나려면 `LEAVE_GROUP`, 남으려면 `REMAIN_IN_GROUP`을 쓴다.

## 실무 관점
- Kafka 입출력과 변환·집계·조인을 앱 안에서 처리하려는지, 대규모 배치나 다른 저장소와의 조인을 별도 엔진에서 처리할지 판단한다.
- RocksDB 기반 상태 저장소는 디스크 I/O와 메모리(block cache)를 소비한다. 상태가 큰 애플리케이션은 인스턴스당 디스크 용량과 RocksDB block cache와 별개인 레코드 캐시 `statestore.cache.max.bytes` 설정을 사전에 산정해야 한다.
- 복구 시간을 줄이려면 다른 인스턴스에 대기 복제본(standby replica)을 둔다. 기존 프로토콜은 클라이언트의 `num.standby.replicas`로 수를 정한다. 대응하는 Java 상수는 `StreamsConfig`의 `NUM_STANDBY_REPLICAS_CONFIG`다. 새 `streams` 프로토콜에서는 그룹의 `streams.num.standby.replicas`를 설정한다. 대기 복제본을 n개 두려면 활성 태스크가 있는 인스턴스를 포함해 최소 n+1개가 필요하다.
- **내부 토픽은 `cleanup.policy`부터 본다.** Kafka Streams 4.4.0에서 파티션이 2개인 주문 토픽의 키를 상품 ID로 바꾸고 시간 창 없이 상품별 건수를 집계했다. 재분배 토픽과 변경 로그 토픽은 모두 파티션이 2개였다. 각 토픽의 실제 설정을 조회하니 보존 정책은 달랐다.
  - 재분배 토픽은 `delete`와 `retention.ms=-1`이어서 시간에 따른 삭제 기한이 없다.
  - 키·값 저장소의 변경 로그는 `compact`였다. `retention.ms=604800000`이 보여도 7일이 지나면 삭제한다는 뜻이 아니다. 이 설정에서 [[Kafka 로그 보존과 컴팩션#컴팩션과 오프셋|같은 키의 이전 기록]]은 더 일찍 없어질 수도 있다.
- 가격과 주문의 파티션 수가 다르면 Kafka Streams가 이를 감지하지만, 서로 다른 해시 전략을 썼는지까지 자동으로 검사하지 않는다. 같은 상품 키가 실제로 어디에 기록되는지도 확인한다. `GlobalKTable` 조인과 `KTable` 외래 키 조인에는 위의 파티션 일치 조건이 적용되지 않는다.

## 심화 Q&A

### Q. Streams reset 도구를 실행하면 출력과 로컬 상태도 처음으로 돌아가는가?
**출력 토픽과 로컬 상태는 남는다.** Kafka Streams 4.4.0에서 같은 키로 두 건을 세고 모든 인스턴스를 종료했다. `classic` 그룹의 `kafka-streams-application-reset.sh`로 입력을 처음부터 읽도록 초기화했다.

| 대상 | 실행 전 | 실행 후 |
|---|---|---|
| 입력 파티션의 다음 위치 | 2 | 0 |
| 내부 변경 로그 토픽 | 있음 | 삭제됨 |
| 출력 토픽에서 읽은 값 | 1, 2 | 1, 2 |
| 로컬 RocksDB 데이터 파일 | 2개 | 같은 2개 |

실행 전 `--dry-run`으로 대상 `application.id`와 토픽을 확인한다. 완전히 재처리하려면 각 인스턴스의 로컬 상태도 따로 정리한다. `exactly_once_v2`라도 처음부터 다시 세면 기존 출력 뒤에 결과가 또 쌓일 수 있다. 새 출력 토픽에서 검증 후 전환하거나 소비자가 키와 버전으로 중복을 걸러야 한다. 삭제된 입력은 복원할 수 없다.

`group.protocol=streams`이면 `kafka-streams-groups.sh`의 `--reset-offsets`로 입력 위치를 초기화한다.

### Q. 가격 합계를 갱신할 때 왜 이전 가격을 빼야 할까?
기존 가격을 그대로 두면 한 상품을 두 번 센다. Kafka Streams 4.4.0에서 상품별 현재 가격을 담은 KTable의 `groupBy().aggregate()`에 이전 가격을 빼는 함수와 새 가격을 더하는 함수를 넘겼다.

| 수신한 변경 | 합계 계산 | 현재 합계 |
|---|---|---:|
| 상품 42 등록, 10,000원 | 0 + 10,000 | 10,000원 |
| 상품 43 등록, 5,000원 | 10,000 + 5,000 | 15,000원 |
| 상품 42를 12,000원으로 변경 | 15,000 − 10,000 + 12,000 | 17,000원 |
| 상품 42 삭제, 값 `null` | 17,000 − 12,000 | 5,000원 |

세 번째 단계에서 새 가격만 더하면 27,000원이다. 표에는 매 입력 뒤 상태 저장소에서 읽은 합계를 적었다. 레코드 캐시가 중간 변경을 합치면 네 값이 출력 토픽에 모두 실리지는 않을 수 있다.

### Q. 상태가 있는 태스크가 다른 인스턴스로 옮겨가면 처리는 어떻게 이어지는가?
새 인스턴스는 유효한 로컬 상태와 체크포인트에서 출발해 changelog의 남은 구간을 재생한 뒤 처리를 재개한다. 쓸 만한 상태가 없으면 저장소를 처음부터 재구축해야 한다. 대기 복제본은 미리 반영한 만큼 이 구간을 줄인다. 지연에 민감한 파이프라인에서는 복구 시간과 대기 복제본·영속 디스크 비용을 함께 비교한다.

### Q. 처리 보장에 따른 처리량은 어떻게 비교할까?
`exactly_once_v2`와 `at_least_once`는 같은 입력과 배치 크기에서 `commit.interval.ms`까지 맞춰 비교한다. 모드별 기본 간격이 달라 그대로 두면 커밋 횟수도 처리량에 영향을 준다. 간격을 늘리면 커밋에 필요한 브로커 왕복을 줄일 수 있다. 그동안 쌓인 출력을 `read_committed` 소비자가 언제 받는지, 장애 후 몇 건을 다시 처리하는지도 측정한다.

### Q. grace를 짧게 잡으면 어떤 주문이 빠질까?
grace가 짧으면 이벤트 시각이 창 안에 들어도 도착이 늦은 정상 레코드가 집계에서 빠질 수 있다. 예를 들어 [[#grace period는 벽시계 타이머가 아니다|주문 42의 같은 10:09 레코드]]도 스트림 시간이 10:15에 도달하기 전에 오면 반영되고, 창이 닫힌 뒤 오면 제외됐다.

grace를 늘리면 더 늦은 입력까지 받아 주는 동안 상태를 오래 보관한다. 최종 결과만 발행하는 `untilWindowCloses`에서는 그만큼 확정 출력도 늦어진다. 기본 집계는 창이 열려 있는 동안 중간값을 내보낼 수 있다. 입력이 없으면 벽시계가 지나도 스트림 시간은 그대로일 수 있으므로 실제 발행 시각과 늦게 제외된 레코드를 함께 확인한다.

### Q. Streams와 Connect의 역할은 어떻게 나눌까?
Connect의 소스 커넥터로 주문과 가격을 각각 Kafka에 옮기고 Streams 앱에서 상품 ID로 조인한다. 앱이 결과를 출력 토픽에 쓰면 싱크 커넥터가 읽어 검색 인덱스에 저장한다. 주문 B의 가격이 빠졌다면 먼저 출력 토픽에 가격이 있었는지 확인한다. 거기서도 빠졌다면 조인 당시 조회할 수 있던 상품 42의 가격을 확인한다.

## 관련 개념
- [Kafka 로그 보존과 컴팩션](Kafka%20로그%20보존과%20컴팩션.md)
- [Kafka Connect](Kafka%20Connect.md)
- [Kafka 아키텍처](Kafka%20아키텍처.md)
- [파티션과 컨슈머 그룹](파티션과%20컨슈머%20그룹.md)
- [오프셋 관리와 정확히 한 번 처리](오프셋%20관리와%20정확히%20한%20번%20처리.md)

## 참고 자료

### 테이블 조인과 버전 이력

- [Streams DSL 4.4](https://kafka.apache.org/44/streams/developer-guide/dsl-api/) — KTable·조인 예외·고정 시간 창과 grace.
- [Streams DSL 4.4의 타임스탬프 기반 처리](https://kafka.apache.org/44/streams/developer-guide/dsl-api/#using-timestamp-based-semantics-for-table-processors) · [버전 저장소](https://kafka.apache.org/44/streams/developer-guide/processor-api/#versioned-key-value-state-stores) · [4.4 VersionedKeyValueStore 조회](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/state/VersionedKeyValueStore.html#get(K,long)) — 조인 조회 기준, 파티션별 이력 경계, 최신 버전의 조회 조건.
- [Kafka Streams 4.4 KStream](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/kstream/KStream.html) · [Joined](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/kstream/Joined.html) — 버전 저장소를 사용하는 테이블 조인의 대기 설정과 스트림 레코드 보류.
- [Kafka 4.4.0 조인 처리기](https://github.com/apache/kafka/blob/4.4.0/streams/src/main/java/org/apache/kafka/streams/kstream/internals/KStreamKTableJoinProcessor.java#L94-L125) · [시간 버퍼](https://github.com/apache/kafka/blob/4.4.0/streams/src/main/java/org/apache/kafka/streams/state/internals/RocksDBTimeOrderedKeyValueBuffer.java#L219-L244) — 스트림 쪽 관측 시각과 보류 중인 레코드의 출력 경계.

### 태스크와 시간 창의 출력

- [Kafka Streams 4.4 내부 토픽](https://kafka.apache.org/44/streams/developer-guide/manage-topics/) · [토픽 보존 기한](https://kafka.apache.org/44/configuration/topic-configs/#retention.ms) — 재분배와 상태 저장소별 정리 정책, `delete`에서 `retention.ms`가 적용되는 조건.
- [Kafka Streams Architecture](https://kafka.apache.org/44/streams/architecture/) — Kafka 4.4, 파티션 그룹·태스크·상태 복구.
- [Kafka 4.4 Core Concepts](https://kafka.apache.org/44/streams/core-concepts/) · [4.4.0 고정 창 집계](https://github.com/apache/kafka/blob/4.4.0/streams/src/main/java/org/apache/kafka/streams/kstream/internals/KStreamWindowAggregate.java#L128-L139) — 관측한 시각이 창의 끝과 grace를 더한 값에 도달했을 때의 제외 조건.
- [Kafka 4.4 Suppressed](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/kstream/Suppressed.html) · [TopologyTestDriver](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/TopologyTestDriver.html) — `untilWindowCloses`의 종료·grace 대기와 상태·출력 관측.
- [Streams Memory Management](https://kafka.apache.org/44/streams/developer-guide/memory-mgmt/) — Kafka 4.4의 레코드 캐시와 RocksDB 메모리.

### 처리 보장과 그룹 운영

- [Configuring Streams](https://kafka.apache.org/44/streams/developer-guide/config-streams/) — Kafka 4.4의 EOS·standby·커밋 간격.
- [Streams Rebalance Protocol](https://kafka.apache.org/44/streams/developer-guide/streams-rebalance-protocol/) — 4.2+ 활성화·그룹 설정과 4.4 정적 멤버십·이전 브로커 호환성·지원 제약.
- [Kafka Streams 4.4 Upgrade Guide](https://kafka.apache.org/44/streams/upgrade-guide/) — 브로커 태스크 할당자와 rack-aware 대기 태스크 태그, CloseOptions의 기본 그룹 이탈 동작.
- [이전 종료 옵션](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/KafkaStreams.CloseOptions.html) · [그룹 잔류·이탈 선택](https://kafka.apache.org/44/javadoc/org/apache/kafka/streams/CloseOptions.GroupMembershipOperation.html) — 두 타입과 프로토콜별 기본 동작.
- [Kafka 4.4 Application Reset Tool](https://kafka.apache.org/44/streams/developer-guide/app-reset-tool/) — 실행 전 중지, `--dry-run`, 초기화 범위와 그룹별 도구.
