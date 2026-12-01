---
category: "캐시/Redis"
tags: ["cache", "redis", "pubsub", "streams", "메시징"]
updated: 2026-12-01
---

# Redis Pub-Sub와 Streams

## 핵심 정의

구독자가 잠깐 끊긴 동안 메시지가 하나 발행됐다고 하자. Redis Pub-Sub는 발행 시점에 구독 중인 클라이언트에 전달하므로, 재연결한 구독자는 그 메시지를 되돌려 받을 수 없다.

Redis 5.0에서 도입된 Streams는 `XADD`로 항목을 로그에 저장한다. 항목이 보존돼 있으면 ID를 기준으로 다시 읽을 수 있고, 컨슈머 그룹(consumer group)은 전달했지만 아직 처리 확인(acknowledgement)을 받지 못한 항목을 추적한다. 재시작 뒤의 보존 범위는 Redis 영속화 설정에도 달려 있다.

## 동작 원리 / 구조

### Pub-Sub

```mermaid
sequenceDiagram
    accTitle: 연결이 끊긴 Redis 구독자가 놓친 주문 메시지
    accDescr: 구독자 A는 연결된 동안 첫째와 둘째 메시지를 모두 받는다. 첫째가 발행된 뒤 다시 구독한 B는 둘째만 받으며 첫째를 재생할 수 없다.
    participant P as Publisher
    participant R as Redis
    participant A as 구독자 A
    participant B as 구독자 B
    A->>R: SUBSCRIBE orders
    P->>R: PUBLISH orders msg1
    R-->>A: msg1
    B->>R: 연결 복구 후 SUBSCRIBE orders
    P->>R: PUBLISH orders msg2
    R-->>A: msg2
    R-->>B: msg2 (오프라인 중 발행된 msg1은 재생되지 않음)
```

- 발행 응답은 처리 완료를 확인하지 않는다. Redis 8.12.0에서 **연결 하나**가 `SUBSCRIBE orders`와 `PSUBSCRIBE ord*`를 모두 등록한 뒤 `PUBLISH orders e42`를 실행하면 응답은 `2`다. 같은 연결로 채널의 `message`와 패턴의 `pmessage`가 한 번씩 도착한다. 이 값을 서로 다른 작업자 수나 업무 반영 건수로 세면 안 된다.
- `PSUBSCRIBE`로 글롭(glob) 패턴 구독이 가능하며, Redis Cluster 환경에서는 `SPUBLISH`/`SSUBSCRIBE`(Redis 7.0+ shard pub/sub)로 특정 샤드 내에서만 메시지를 전파해 클러스터 버스 전체에 브로드캐스트되는 부하를 줄일 수 있다.
- 구독자가 출력 버퍼의 메시지를 읽기 전에 연결이 끊기거나 처리에 실패해도 Pub-Sub은 그 발행을 재전달하지 않는다.

### Streams

발행자가 주문 스트림에 `XADD`로 `1-0`을 기록했다. 그룹 G의 첫 소비자가 처리 도중 멈추면 다음 소비자는 무엇을 넘겨받을까?

```mermaid
sequenceDiagram
    accTitle: Redis Streams에서 미확인 주문을 다른 소비자가 넘겨받는 과정
    accDescr: 그룹 G의 A가 주문 엔트리 1-0을 받은 뒤 확인 전에 멈춘다. 최소 대기 시간이 지나 B가 XAUTOCLAIM으로 소유권을 가져와 처리하고 XACK한다. 그룹의 미확인 목록에서 빠져도 스트림 엔트리는 남는다.
    participant A as 소비자 A
    participant R as 그룹 G
    participant B as 소비자 B
    A->>R: XREADGROUP
    R-->>A: 주문 1-0, A 소유
    Note over A,R: A가 확인 전에 중단
    B->>R: 대기 시간 뒤 XAUTOCLAIM
    R-->>B: 주문 1-0, B 소유
    B->>R: 업무 처리 뒤 XACK
    Note over R: PEL에서 제거<br/>스트림 원문은 유지
```

- 각 엔트리는 `<milliseconds>-<sequence>` 형태의 증가 ID로 추가되며(자동 ID의 앞부분은 서버 시간을 바탕으로 하지만 업무 이벤트 시각과 같다고 보장하지 않음), `XADD`로 추가하고 `XRANGE`/`XREAD`로 구간 조회, 재생이 가능하다.
- 컨슈머 그룹(`XGROUP CREATE`)을 만들면 그룹 내 컨슈머들이 서로 다른 엔트리를 나눠 받는다(Kafka의 consumer group과 유사). 각 그룹은 자신이 마지막으로 읽은 위치(last-delivered-id)를 독립적으로 관리한다.
- `NOACK`을 쓰지 않는 새 메시지 조회에서 `XREADGROUP`이 전달한 엔트리는 처리 완료(`XACK`) 전까지 PEL(Pending Entries List)에 남는다. 컨슈머가 죽거나 처리에 실패하면 다른 컨슈머가 `XCLAIM`/`XAUTOCLAIM`으로 해당 엔트리의 소유권을 가져와 재처리할 수 있다.
- Redis 8.4부터 `XREADGROUP`에서 `>`와 `CLAIM`을 함께 지정하면 오래 유휴 상태였던 미확인 항목을 먼저 회수하고 새 항목도 받을 수 있다. 두 종류를 따로 읽는 구성에서는 회수용 `XAUTOCLAIM`과 신규 읽기 호출이 각각 필요하다.
- 스트림 길이는 무한정 늘어나므로 `XADD ... MAXLEN ~ N` 또는 `MINID`로 오래된 엔트리를 트리밍(trim)해야 한다. 단순 MAXLEN/MINID는 미처리 엔트리도 삭제할 수 있다. Redis 8.2+는 KEEPREF/DELREF/ACKED로 PEL 참조 처리·모든 그룹의 ACK 조건을 선택할 수 있다.

### 그룹 생성 위치와 복구 루프

엔트리 `1-0`, `2-0`, `3-0`을 순서대로 넣은 Redis 8.12.0 스트림에서 숫자 `2-0`이 가리키는 경계를 비교했다.

| `orders`에서 실행한 읽기 | 반환 ID |
|---|---|
| `XRANGE orders 2-0 +` | 2-0, 3-0 |
| `XREAD STREAMS orders 2-0` | 3-0 |
| `2-0`으로 새 그룹을 만든 뒤 `>`로 첫 읽기 | 3-0 |

`XRANGE`의 기본 시작값은 범위에 들어간다. `XREAD`와 그룹 생성의 ID는 **이미 지나간 마지막 위치**라서 다음 ID부터 읽는다. Kafka의 일반 그룹이 저장하는 값은 **다음에 읽기 시작할 위치**다. [[오프셋 관리와 정확히 한 번 처리#빈 poll에서도 다음 위치가 바뀌는가?|Kafka 상태와 반환 레코드의 차이]]

그룹 생성 때 `$`를 쓰면 그때까지 쌓인 엔트리를 건너뛰고, `0`을 쓰면 남아 있는 처음부터 읽는다. 이미 전달된 작업은 같은 소비자 이름으로 `0` 등 ID를 지정해 다시 읽거나 다른 소비자가 claim해야 한다. 새 엔트리만 요청하는 `>`는 미확인 목록을 비우지 않는다. 확인 전 시점의 백업을 복구해도 이 경로가 필요하다. [[영속화 RDB와 AOF#RDB가 보존하는 시점|스냅샷 복구 뒤 다시 나타난 미확인 주문]]

`XAUTOCLAIM`이 반환한 다음 시작 ID로 순회를 이어가고 `0-0`이면 마친다. 회수 목록이 비어 있어도 다음 시작 ID를 확인한다. 순회 이후 시간이 지나면 idle 조건을 새로 만족한 항목이 있을 수 있다. Redis 7.0+의 세 번째 응답은 원문이 이미 사라져 요청한 그룹의 PEL에서 제거한 ID 목록이다. 그룹별로 PEL을 관리하므로 다른 그룹에는 같은 ID의 참조가 남을 수 있다.

### 미전달 수와 ACK 대기 수

`XINFO GROUPS orders`의 `lag`는 **그룹에 아직 전달하지 않은 수**, `pending`은 **이미 전달하고 ACK를 기다리는 수**다. Redis 8.12.0에서 빈 스트림에 `delivery` 그룹을 `0`으로 만들고 엔트리 세 개를 추가했다.

| `delivery` 그룹의 진행 상황 | `lag` | `pending` |
|---|---:|---:|
| 아직 읽지 않음 | 3 | 0 |
| A가 새 엔트리 두 개를 받음 | 1 | 2 |
| A가 그중 한 개를 `XACK` | 1 | 1 |
| B가 마지막 새 엔트리를 받음 | 0 | 2 |

마지막 행에서는 새 메시지를 더 요청해도 기존 두 건은 ACK되지 않는다. `XPENDING`으로 담당 consumer와 유휴 시간을 확인한다. 그룹의 읽기 위치와 남은 이력으로 미전달 수를 계산할 수 없으면 `lag`가 `NULL`일 수도 있으므로 0과 구분한다.

### 여러 Stream 조회의 반환량 제한

`XREAD`·`XREADGROUP`의 COUNT는 Stream별 개수이므로 N개 Stream에 COUNT C를 주면 최대 N×C개가 반환될 수 있다. Redis Open Source 8.10에서 추가한 MAXCOUNT는 명령 전체의 합계 개수를 제한하고, MAXSIZE는 전체 응답 바이트 예산을 둔다. COUNT와 MAXCOUNT를 함께 쓰면 MAXCOUNT는 COUNT 이상이어야 한다.

MAXSIZE는 무조건 지켜지는 메시지 크기 상한이 아니다. 읽을 항목이 있다면 적어도 하나는 내보내므로 단일 엔트리가 예산보다 크면 그 엔트리를 반환한다. 따라서 생산 단계의 메시지 크기 제한과 소비자 메모리 예산을 대체하지 않는다. 입력 Stream 순서대로 예산을 채울 수 있으므로 많은 Stream을 읽을 때 뒤쪽 Stream의 지연도 확인한다. 이 옵션들은 앞의 8.4 복구 예제에 그대로 추가할 수 있는 기능이 아니며 서버가 8.10 이상이어야 한다.

## 실무 관점

- **알림/실시간 브로드캐스트**(캐시 무효화 신호, 서버 간 로컬 캐시 갱신 알림, 채팅의 순간 전달, 분산 락 해제 알림 등 "지금 안 받으면 굳이 나중에 안 받아도 되는" 용도)에는 Pub-Sub이 적합하다. [[분산 락]]에서 Redisson이 락 해제를 기다리는 클라이언트에게 알릴 때 이 방식을 쓴다.
- **신뢰성 있는 작업 큐, 이벤트 로그, 재처리가 필요한 파이프라인**에는 Streams를 쓴다. 다만 Redis Streams는 Kafka만큼의 파티셔닝/장기 보관/디스크 기반 대용량 처리에 최적화되어 있지 않으므로, 이미 Kafka나 RabbitMQ를 운영 중인 조직이 대규모 이벤트 스트리밍을 위해 굳이 Streams를 새로 도입하는 경우는 드물다. Redis Streams는 "이미 Redis를 쓰고 있고, 가벼운 신뢰성 있는 큐가 필요한데 별도 메시지 브로커를 새로 구축하긴 부담스러운" 상황에 적합하다.
- 배포로 구독이 끊긴 동안의 작업도 처리해야 한다면 Pub-Sub 재접속만으로 복구할 수 없다. Streams나 작업 큐를 선택한다.
- 흔한 실수: Streams를 쓰면서 `MAXLEN`/`MINID` 트리밍을 설정하지 않아 스트림이 무한히 커지고 메모리를 잠식하는 경우. `XACK`만으로는 처리 완료 엔트리가 삭제되지 않으므로 운영 정책으로 트리밍을 명시해야 한다.
- 워커가 `XACK` 전에 멈추면 `XPENDING`으로 오래된 미확인 건을 찾고 `XAUTOCLAIM` 등으로 회수한다. 워커를 새로 띄워 새 메시지만 읽으면 그 작업은 남아 있다.
- 튜닝/운영 포인트: Streams의 컨슈머 그룹 idle 임계치(회수 판단 기준), `MAXLEN` 트리밍 주기, Pub-Sub의 경우 클러스터 환경에서 전체 브로드캐스트 대신 `SPUBLISH`(shard pub/sub) 사용 여부, AOF/RDB에 Streams 데이터가 포함되므로(Pub-Sub 메시지는 영속화 대상이 아님) 영속화 전략도 함께 고려해야 한다.

### 여러 그룹이 같은 엔트리를 소비할 때의 삭제

Redis 8.2부터 `XACKDEL`은 한 그룹의 처리 확인과 엔트리 삭제 시도를 한 명령에 담는다. 기본값 `KEEPREF`는 원문을 삭제하면서 다른 그룹의 PEL 참조를 남길 수 있다. 다른 그룹이 아직 처리할 수 있어야 한다면 `XACKDEL ... ACKED`로 모든 그룹이 읽고 확인한 엔트리만 삭제한다. 반환값 2는 대상 그룹에서 확인했지만 원문은 삭제하지 않았음을 뜻하므로, 처리 확인 건수와 삭제 건수를 분리해 집계한다.

Redis 8.12.0의 `XACKDEL`은 먼저 요청 그룹의 PEL에서 ID를 찾는다. 그 그룹에 pending 참조가 없으면 스트림이나 다른 그룹에 같은 ID가 남아 있어도 `-1`을 반환한다. 요청 그룹에 참조가 있으면 `DELREF`로 모든 그룹의 해당 참조를 제거할 수 있다. 원문이 이미 사라진 상태에서 참조 정리만 성공해도 이 경우 `1`을 반환한다.

### 죽은 consumer를 삭제하기 전에 pending을 넘긴다

`XGROUP DELCONSUMER`는 오래된 consumer 이름만 정리하는 무해한 관리 명령이 아니다. 해당 consumer의 미완료 항목은 삭제 후 일반 claim 경로로 가져올 수 없게 된다. 원문이 Stream에 남아 있어도 그룹은 이미 전달한 ID를 기억하므로 `XREADGROUP ... >`가 그 작업을 다시 발행해 주지 않는다. PEL이 줄었다는 관측을 업무 처리 완료와 혼동하지 않는다.

신규 전달을 중단한 consumer의 `XPENDING`을 확인하고, 미완료 작업은 새 consumer로 claim해 처리하거나 완료가 확인된 항목만 ACK한 뒤 consumer를 삭제한다. 단순 정리를 위해 아직 처리하지 않은 항목을 ACK하면 같은 유실 문제가 생긴다. 이미 삭제했다면 원문 보존 여부·업무 처리 기록을 대조한 별도 재생이 필요하며 중복 효과도 막아야 한다.

## 심화 Q&A

### Q. Redis를 재시작하면 Pub-Sub 메시지와 Streams 데이터는 각각 어떻게 되는가?
Pub-Sub 메시지는 애초에 저장되지 않으므로 재시작과 무관하게 이미 사라진 상태다(전달된 순간이 유일한 존재 시점). Streams는 일반 자료구조와 마찬가지로 RDB 스냅샷이나 AOF에 포함되어 영속화되므로, 적절한 영속화 설정이 되어 있다면 재시작 후에도 데이터와 컨슈머 그룹의 오프셋(last-delivered-id)까지 복구된다. 이는 큐로서의 신뢰성을 논할 때 핵심적인 차이다.

### Q. Streams의 컨슈머 그룹과 Kafka의 컨슈머 그룹은 어떤 점에서 다른가?
개념적으로는 유사하지만(그룹 내 분산 소비, 그룹 간 독립적 재생), Kafka의 일반 consumer group은 파티션을 소비자에게 할당하고 파티션 재할당(리밸런싱)이 그룹 단위로 일어나는 반면, Redis Streams는 파티션 개념이 없어 그룹 내 컨슈머들이 스트림 전체에서 개별 엔트리 단위로 나눠 받는다. 또한 Kafka는 디스크 기반 로그로 대용량/장기 보관에 최적화되어 있고 브로커 클러스터로 수평 확장하는 반면, Streams는 단일 Redis 인스턴스(또는 Cluster의 한 슬롯)의 메모리 용량 안에서 운용되는 것이 기본 전제라 규모의 한계가 더 뚜렷하다. 참고: [[파티션과 컨슈머 그룹]].

### Q. Pub-Sub 구독자가 네트워크 지연으로 메시지 처리가 느려지면 Redis 서버에 어떤 영향이 있는가?
Redis는 각 Pub-Sub 구독자에게 전달할 메시지를 클라이언트 출력 버퍼(output buffer)에 쌓는데, 구독자가 이를 충분히 빠르게 소비하지 못하면 이 버퍼가 계속 커진다. `client-output-buffer-limit pubsub`로 설정된 한도를 초과하면 Redis는 해당 클라이언트 연결을 강제로 끊어버린다. 즉 느린 구독자 하나가 서버 메모리를 과도하게 점유하는 것을 막기 위해 메시지를 유실시키는 방향으로 설계되어 있으며, 이는 Pub-Sub이 신뢰성보다 실시간성을 우선한다는 설계 철학을 보여준다.

### Q. XAUTOCLAIM으로 회수한 메시지를 다른 컨슈머가 처리하는 동안 원래 컨슈머가 뒤늦게 살아나 같은 메시지를 처리하면 어떻게 되는가?
A가 처리 중 멈춰 B가 `XAUTOCLAIM`으로 엔트리 `1-0`을 넘겨받아도 A의 실행은 취소되지 않는다. `XACK orders G 1-0`은 스트림·그룹·ID를 받으며 호출한 consumer의 이름을 검사하지 않는다.

| 같은 그룹 G에서 일어난 일 | PEL과 반환값 |
|---|---|
| B가 claim하고 아직 처리 중 | `1-0`의 소유자는 B |
| 재개한 A가 원래 ID를 ACK | `1`, 해당 ID가 G의 PEL에서 제거됨 |
| B도 업무를 마치고 같은 ID를 ACK | `0`, 제거할 항목이 이미 없음 |

ACK 반환값은 업무 효과가 몇 번 적용됐는지 알려 주지 않는다. 결과와 고유 이벤트 ID를 함께 저장해 중복 반영을 막고, 처리 완료가 기록된 뒤 ACK한다. 항목 trim·축출·영속화 손실·`NOACK`도 재전달 가능 범위를 제한한다. [[오프셋 관리와 정확히 한 번 처리]]

### Q. 소규모 서비스에서 굳이 Kafka/RabbitMQ 없이 Redis Streams만으로 이벤트 파이프라인을 구성해도 괜찮은가?
처리량과 보관 기간 요구사항이 크지 않고, 이미 Redis 인프라를 운영 중이며, 별도 메시지 브로커를 추가로 운영할 인력/비용 여유가 없다면 합리적인 선택이다. 다만 향후 처리량이 커지거나 여러 팀/서비스가 장기 보관된 이벤트를 각자 다른 시점에 재생해야 하는 요구가 커지면, Redis 인스턴스의 메모리 용량이 그대로 확장 한계가 되므로 이 지점에서 전용 메시지 브로커로의 이전을 검토해야 한다.

### Q. Pub-Sub 메시지를 여러 Sentinel/Cluster 노드에 걸쳐 안정적으로 브로드캐스트할 수 있는가?
Sentinel 구성에서는 일반 Pub-Sub이 마스터를 통해 전파되므로 페일오버 시 연결·재구독 사이 메시지가 유실될 수 있다. 이를 허용할 수 있는지는 업무 요구에 달려 있다. Cluster 환경에서는 기본 `PUBLISH`가 클러스터 버스를 통해 모든 노드에 전파되어 노드 수가 많을수록 오버헤드가 커지는데, 이를 줄이기 위해 도입된 것이 `SPUBLISH`/`SSUBSCRIBE`(Redis 7.0+ shard pub/sub)로, 메시지를 특정 슬롯이 속한 샤드 내로만 국한시킨다. 클러스터 전역 브로드캐스트가 실제로 필요한지, 특정 샤드 범위로 좁혀도 되는지를 설계 단계에서 판단해야 한다.

## 관련 개념
- [분산 락](../분산%20캐시%20이슈/분산%20락.md)
- [Pub-Sub와 Point-to-Point](../../메시지%20큐/메시징%20기본%20개념/Pub-Sub와%20Point-to-Point.md)
- [파티션과 컨슈머 그룹](../../메시지%20큐/Kafka/파티션과%20컨슈머%20그룹.md)
- [오프셋 관리와 정확히 한 번 처리](../../메시지%20큐/Kafka/오프셋%20관리와%20정확히%20한%20번%20처리.md)

## 참고 자료

- [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) · [PUBLISH](https://redis.io/docs/latest/commands/publish/) — at-most-once, 채널·패턴의 중복 전달과 발행 응답의 범위, 패턴·출력 버퍼, Redis 7.0+ sharded Pub/Sub.
- [XRANGE](https://redis.io/docs/latest/commands/xrange/) — 기본 시작·끝 ID를 모두 포함하는 범위 읽기.
- [XINFO GROUPS](https://redis.io/docs/latest/commands/xinfo-groups/) — 그룹의 미전달 수와 PEL 개수, lag를 계산할 수 없는 경우.
- [XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/) — Redis 5.0+ 그룹·PEL·NOACK, 8.4 CLAIM, 8.10 MAXCOUNT/MAXSIZE 누적 제한과 새 항목·PEL 읽기 적용.
- [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) · [XACK](https://redis.io/docs/latest/commands/xack/) — Redis 6.2+ pending 회수, 7.0+ 삭제된 ID 정리, 그룹·ID 기준 ACK와 제거 건수.
- [XTRIM](https://redis.io/docs/latest/commands/xtrim/) — Redis 8.2+ KEEPREF/DELREF/ACKED와 approximate trim.
- [XACKDEL](https://redis.io/docs/latest/commands/xackdel/) — Redis 8.2+ 처리 확인과 조건부 삭제, 다중 컨슈머 그룹의 참조와 ID별 반환 코드.
- [Redis 8.12.0 XACKDEL 구현](https://github.com/redis/redis/blob/8.12.0/src/t_stream.c#L4526-L4569) — 요청 그룹의 PEL 조회, DELREF의 전체 참조 정리와 원문 삭제 여부에 따른 응답 처리.
- [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — Redis Open Source: Streams도 RDB/AOF 설정의 손실 경계 적용.
- [XGROUP CREATE](https://redis.io/docs/latest/commands/xgroup-create/) — Redis 8.4: 그룹 시작 ID 0/$와 기존·새 항목의 구분.
- [XREAD](https://redis.io/docs/latest/commands/xread/) — Redis 8.10 누적 응답 예산·COUNT와의 관계·단일 엔트리 예외·Stream 순서.
- [XGROUP DELCONSUMER](https://redis.io/docs/latest/commands/xgroup-delconsumer/) — Redis 5.0+ 명령의 삭제 전 claim/ACK 요구와 반환값.
- [Redis 8.10.2 t_stream.c](https://github.com/redis/redis/blob/8.10.2/src/t_stream.c) — streamDelConsumer의 그룹 PEL 참조 제거.
