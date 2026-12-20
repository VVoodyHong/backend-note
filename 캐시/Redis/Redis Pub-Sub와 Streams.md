---
category: "캐시/Redis"
tags: ["cache", "redis", "pubsub", "streams", "messaging"]
aliases: ["Redis Pub/Sub"]
updated: 2026-12-20
---

# Redis Pub-Sub와 Streams

## 핵심 정의

발행자가 주문 42를 보낼 때 구독자의 연결이 잠시 끊겼다. Redis의 발행·구독(Pub-Sub)은 발행 시점에 연결된 구독자에게 메시지를 보낸다. 재연결한 구독자는 그 주문을 다시 받을 수 없다.

Redis 5.0에서 도입된 Streams는 `XADD`로 항목을 로그에 남긴다. 항목이 보존돼 있으면 ID를 기준으로 다시 읽을 수 있다. 소비자 그룹(consumer group)은 전달했지만 아직 처리 확인(acknowledgement, ACK)을 받지 못한 항목을 추적한다.

## 동작 원리 / 구조

### Pub-Sub

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 18
---
sequenceDiagram
    accTitle: 연결이 끊긴 Redis 구독자가 놓친 주문 메시지
    accDescr: 구독자 A는 연결된 동안 첫째와 둘째 메시지를 모두 받는다. 첫째가 발행된 뒤 다시 구독한 B는 둘째만 받으며 첫째를 재생할 수 없다.
    participant P as 발행자
    participant R as Redis
    participant A as 구독자 A
    participant B as 구독자 B
    A->>R: SUBSCRIBE orders
    P->>R: PUBLISH orders msg1
    R-->>A: msg1
    B->>R: 재연결 뒤 SUBSCRIBE orders
    P->>R: PUBLISH orders msg2
    R-->>A: msg2
    R-->>B: msg2만 · msg1 재생 없음
```

**구독자 한 명인데 발행 응답이 `2`인 이유는?** Redis 8.12.2에서 연결 하나가 `SUBSCRIBE orders`로 채널을, `PSUBSCRIBE ord*`로 이름이 `ord`로 시작하는 채널들을 구독했다. 다른 연결에서 `PUBLISH orders e42`를 실행하니 `2`가 돌아왔다. 같은 구독자가 `message`와 패턴 구독의 `pmessage`로 한 번씩 받았다. 응답은 작업자 수와 다를 수 있고, [[#Q. `PUBLISH`가 1을 반환해도 유일한 구독자가 메시지를 놓칠 수 있는가?|구독자가 실제로 읽었는지]]도 알려 주지 않는다.

### Streams

발행자가 `XADD`로 주문 42를 기록하면서 항목 ID로 `1-0`을 직접 지정했다. 이 ID는 스트림 안의 위치다. Redis에 자동 생성을 맡기면 서버 시각에 기반한 밀리초 값과 순번을 쓰므로 주문 발생 시각과 다를 수 있다.

소비자 그룹마다 **마지막으로 전달한 위치**(`last-delivered-id`)와 **미확인 목록**(Pending Entries List, PEL)을 따로 관리한다. 그룹 G가 처음으로 `1-0`을 A에게 전달하면 위치가 전진하고 PEL에 A가 담당자로 기록된다. 이때 A가 멈추면 B는 무엇을 넘겨받을까?

```mermaid
sequenceDiagram
    accTitle: Redis Streams에서 미확인 주문을 다른 소비자가 넘겨받는 과정
    accDescr: 그룹 G의 A가 주문 엔트리 1-0을 받고 확인 전에 멈춘다. 최소 유휴 시간 조건이 바로 충족되는 설정이라 B가 XAUTOCLAIM으로 즉시 넘겨받는다. B가 처리 뒤 XACK하면 그룹의 미확인 목록에서 빠지고 스트림 원문은 남는다.
    participant A as 소비자 A
    participant R as 그룹 G
    participant B as 소비자 B
    A->>R: XREADGROUP
    R-->>A: 주문 1-0, A 소유
    Note over A,R: A가 확인 전에 중단
    B->>R: 즉시 XAUTOCLAIM
    R-->>B: 주문 1-0, B 소유
    B->>R: 업무 처리 뒤 XACK
    Note over R: PEL에서 제거<br/>스트림 원문은 유지
```

`orders:claim`이 없는 연습용 Redis 8.12.2에서 `redis-cli`로 실행한다. 셸에서 명령을 한 줄씩 보낼 때는 `>`를 따옴표로 감싼다. `XAUTOCLAIM`은 Redis 6.2부터 쓸 수 있다. 여기서는 최소 유휴 시간을 0 ms로 지정해 B가 바로 인계받는다.

```redis
XADD orders:claim 1-0 order 42
XGROUP CREATE orders:claim G 0
XREADGROUP GROUP G A STREAMS orders:claim >
XREADGROUP GROUP G B STREAMS orders:claim >
XAUTOCLAIM orders:claim G B 0 0-0 COUNT 1
XACK orders:claim G 1-0
XRANGE orders:claim - +
```

A에게 이미 전달한 `1-0`은 B가 `>`로 읽을 수 없다. B가 `XAUTOCLAIM`으로 회수해 처리한 뒤 `XACK`을 보내면 PEL에서 한 건이 빠진다. 그사이 [[#Q. B가 회수한 엔트리를 이전 담당자 A가 뒤늦게 ACK하면?|A가 먼저 확인했다면]] B의 `XACK`은 0을 반환한다. 마지막 `XRANGE`에는 주문 42의 원문이 남는다.

그대로 다시 실행하면 `XADD`는 이미 쓴 ID `1-0`을 거절하고 `XGROUP CREATE`도 기존 그룹 때문에 `BUSYGROUP`을 반환한다. 다시 실습할 때는 일곱 줄 모두에서 `orders:claim`을 사용한 적 없는 키로 바꾼다.

신규 읽기에 `NOACK`을 쓰면 PEL에 등록되지 않아 미확인 항목을 회수하는 경로를 쓸 수 없다. 등록된 항목은 ID를 지정하는 `XCLAIM`이나 PEL을 순회하는 `XAUTOCLAIM`으로 가져온다. Redis 8.4부터는 `XREADGROUP`에 `>`와 `CLAIM`을 함께 지정해 오래된 미확인 항목부터 회수하고 새 항목도 받을 수 있다.

### 그룹 생성 위치와 복구 루프

엔트리 `1-0`, `2-0`, `3-0`을 순서대로 넣은 Redis 8.12.0 스트림에서 숫자 `2-0`이 가리키는 경계를 비교했다.

| `orders`에서 실행한 읽기 | 반환 ID |
|---|---|
| `XRANGE orders 2-0 +` | 2-0, 3-0 |
| `XREAD STREAMS orders 2-0` | 3-0 |
| `2-0`으로 새 그룹을 만든 뒤 `>`로 첫 읽기 | 3-0 |

`XRANGE`는 기본적으로 시작 ID를 포함한다. `XREAD`와 그룹 생성에 넘긴 `2-0`은 **이미 지나간 마지막 위치**다. [[오프셋 관리와 정확히 한 번 처리#빈 poll에서도 다음 위치가 바뀌는가?|Kafka 일반 그룹이 저장하는 오프셋]]은 다음에 읽기 시작할 위치다.

#### 재연결한 소비자가 어디서 다시 읽을까?

그룹 없이 `XREAD BLOCK`을 쓸 때 `$`는 호출 시점의 끝을 뜻한다. `1-0`까지 있던 스트림에서 `$`로 기다려 `2-0`을 받았다. 연결이 끊긴 동안 `3-0`이 추가됐다. 재연결 후 `$`로 읽으면 그 뒤의 새 항목을 기다린다. 마지막으로 처리한 `2-0`을 넘기면 `3-0`을 바로 받는다.

그룹을 만들 때 `$`를 쓰면 이미 쌓인 엔트리를 건너뛴다. `0`을 쓰면 스트림에 남아 있는 첫 엔트리부터 읽는다.

그룹을 만든 뒤에는 `XREADGROUP`에 넘기는 ID가 읽을 대상을 정한다.

- `>`는 기본적으로 그룹이 아직 받지 않은 새 항목을 읽는다.
- 숫자 ID를 넘기면 **요청한 소비자에게 배정된 미확인 항목** 중 그 ID 다음부터 읽는다.

**같은 `0`을 반복하면 다음 항목으로 넘어갈까?** Redis 8.12.2에서 그룹 `G`의 A가 `1-0`과 `2-0`을 받고 둘 다 확인하지 않았다. `XREADGROUP GROUP G A COUNT 1 STREAMS orders:again 0`에서 소비자와 마지막 ID만 바꾸며 읽었다.

```text
B가 0부터 읽기    → 빈 목록
A가 0부터 읽기    → 1-0
A가 0부터 재조회  → 1-0
A가 1-0 뒤를 읽기 → 2-0
```

A는 마지막으로 받은 ID를 넘겨야 다음 항목으로 나아간다. **같은 항목을 다시 읽으면 유휴 시간도 다시 시작한다.**

별도 실행에서 A가 두 항목을 처음 받은 뒤 약 170 ms 기다렸다. 위 순서의 세 번째 줄까지 실행하고 `XPENDING orders:again G - + 2`로 확인하니 `1-0`은 전달 3회·유휴 0 ms, `2-0`은 전달 1회·유휴 181 ms였다. 시간은 실행마다 달라진다.

곧바로 B가 최소 유휴 시간 100 ms로 `XAUTOCLAIM orders:again G B 100 0-0`을 보냈다.

<details>
<summary>B는 어느 항목을 넘겨받을까?</summary>
<p><code>2-0</code>만 넘겨받는다. A가 재조회한 <code>1-0</code>은 유휴 시간이 다시 시작됐지만, 처음 한 번만 전달된 <code>2-0</code>은 이미 100 ms를 넘겼다.</p>
</details>

#### 미확인 항목의 원문이 사라졌다면

`XAUTOCLAIM` 응답의 첫 값은 다음에 읽을 시작 ID다. 회수한 항목이 없어도 이 값이 `0-0`이 될 때까지 순회한다. 순회 뒤에야 유휴 조건을 채운 항목은 다음 순회에서 찾는다.

두 항목이 A의 미확인 목록에 있는 상태로 다시 시작한다. `XTRIM`의 `MAXLEN = 1`로 앞 항목의 원문만 지우고 B가 최소 유휴 시간 0 ms로 `XAUTOCLAIM`을 호출했다.

| 응답 순서 | 관찰한 값 |
|---|---|
| 다음 시작 ID | `0-0` · 순회 끝 |
| B가 인계받은 항목 | `2-0`과 원문 |
| 원문이 없어 PEL에서 지운 ID | `1-0` |

세 번째 목록은 Redis 7.0부터 반환한다. `1-0`이 이 그룹의 PEL에서 빠졌어도 B는 처리할 원문을 받지 못했다. 다른 그룹에는 같은 ID의 참조가 남을 수 있다.

### 미전달 수와 ACK 대기 수

`XINFO GROUPS orders`의 `lag`는 **그룹에 아직 전달하지 않은 수**, `pending`은 **이미 전달하고 ACK를 기다리는 수**다. Redis 8.12.0에서 빈 스트림에 `delivery` 그룹을 `0`으로 만들고 엔트리 세 개를 추가했다.

| `delivery` 그룹의 진행 상황 | `lag` | `pending` |
|---|---:|---:|
| 아직 읽지 않음 | 3 | 0 |
| A가 새 엔트리 두 개를 받음 | 1 | 2 |
| A가 그중 한 개를 `XACK` | 1 | 1 |
| B가 마지막 새 엔트리를 받음 | 0 | 2 |

마지막 행에서도 두 건은 확인을 기다린다. `XPENDING`으로 담당 소비자와 유휴 시간을 읽는다. 남은 이력과 그룹의 위치로 미전달 수를 계산할 수 없다면 `lag`가 `NULL`일 수 있으니 0과 구분한다.

Redis 8.12.0에서 [[#Streams|주문 42의 회수 예]]를 두 번 새로 시작했다. A가 받은 `1-0`의 전달 횟수는 1이었다. B가 `XAUTOCLAIM`을 실행할 때 `JUSTID`만 바꾸고, ACK 전에 `XPENDING orders:claim G 1-0 1-0 1`로 소유자와 전달 횟수를 확인했다.

| 회수 옵션 | 회수 목록 | 소유자 / 전달 횟수 |
|---|---|---|
| 기본 | `1-0`과 주문 42 | B / 2 |
| `JUSTID` | `1-0` | B / 1 |

두 경우 모두 그룹의 미확인 항목은 1건이다. `JUSTID`를 사용한 회수는 전달 횟수를 올리지 않으므로, 업무 실패에 따른 재시도 제한을 계산할 때는 실제 처리 시도를 별도로 센다.

### 여러 Stream 조회의 반환량 제한

`XREAD`·`XREADGROUP`의 `COUNT`는 스트림별 개수다. Redis Open Source 8.10부터는 `MAXCOUNT`로 한 번에 받을 **전체 건수**도 제한한다. 둘을 함께 지정할 때 `MAXCOUNT`는 `COUNT` 이상이어야 한다.

Redis 8.12.2에서 `alpha`에는 주문 42·43을, `beta`에는 주문 44·45를 넣었다. 각 스트림의 ID는 차례로 `1-0`, `2-0`이고 필드는 주문 번호를 담은 `order` 하나다. `XREAD COUNT 2 STREAMS alpha beta 0 0`에서 전체 제한과 스트림 순서만 바꿨다.

| 요청 순서 | 전체 제한 | 반환된 주문 |
|---|---|---|
| alpha → beta | 없음 | 42, 43, 44, 45 |
| alpha → beta | 3건 | 42, 43, 44 |
| beta → alpha | 3건 | 44, 45, 42 |

`COUNT 2` 다음에 `MAXCOUNT 3`을 넣으면 앞 스트림에 두 자리를 쓰고 뒤에는 한 자리만 남는다. 앞쪽에서 한도를 계속 채우면 뒤쪽 스트림의 소비가 늦어질 수 있다.

**65바이트로 제한했는데 왜 95바이트가 올까?** Redis 8.10부터 `MAXSIZE`로 모든 스트림을 합친 응답의 바이트 예산을 준다. 같은 Redis 8.12.2에서 두 스트림을 RESP2로 읽고 응답 전체를 쟀다.

| `XREAD`의 옵션 | 반환된 주문 | 응답 크기 |
|---|---|---:|
| `MAXSIZE 1` | 42 | 59바이트 |
| `MAXSIZE 65` | 42, 43 | 95바이트 |

`XREAD MAXSIZE 65 STREAMS alpha beta 0 0`은 42까지 내보낸 시점에 아직 예산이 남아 43도 넣었다. Redis는 **다음 항목을 넣기 전까지 쌓인 크기**를 검사한다. 첫 항목은 예산보다 커도 반환하므로 생산자도 한 건의 크기를 제한한다.

## 실무 관점

- **재연결 때 현재 상태를 다시 읽을 수 있는가?** 락 해제 신호처럼 알림을 놓쳐도 상태를 다시 확인할 수 있으면 Pub-Sub을 쓸 수 있다. 배포 중 놓친 주문도 처리해야 하면 Streams나 작업 큐에 보관한다.
- **워커가 멈추면 누가 이어받는가?** 새 항목을 읽는 동안 `XPENDING`으로 미확인 항목의 담당자와 유휴 시간을 본다. [[#재연결한 소비자가 어디서 다시 읽을까?|다시 읽은 항목의 유휴 시간은 0부터]] 센다. 회수 기준이 정상 처리 시간보다 짧으면 다른 워커가 진행 중인 작업도 가져갈 수 있다.
- **원문은 언제까지 남기는가?** `XACK` 후에도 원문은 메모리를 쓴다. 길이(`MAXLEN`)나 ID(`MINID`)를 기준으로 오래된 엔트리를 삭제하는 트리밍(trim) 정책을 정한다. 아직 처리하지 못한 그룹이 있을 때 삭제를 허용할지도 함께 정해야 한다.

### 목표 길이가 2여도 엔트리 세 개가 남을 때

Redis 8.12.0에서 소비자 그룹이 없는 스트림 두 개에 각각 주문 엔트리 `1-0`, `2-0`, `3-0`을 넣었다. `XTRIM`의 `MAXLEN`을 2로 두고 연산자만 바꾼 뒤 `XRANGE`를 실행했다.

| 트리밍 옵션 | 삭제 건수 | 남은 ID |
|---|---:|---|
| `MAXLEN ~ 2` | 0 | 1-0, 2-0, 3-0 |
| `MAXLEN = 2` | 1 | 2-0, 3-0 |

근사 트리밍의 `~`는 여러 엔트리를 담은 내부 저장 묶음을 통째로 제거한다. 이 예에서는 세 엔트리가 같은 묶음에 있어 목표 길이 2를 넘긴 채 남았다. `XADD`로 `3-0`을 추가할 때 같은 옵션을 줘도 남은 ID는 표와 같고, 두 응답은 모두 새 ID `3-0`이었다.

#### 모든 그룹의 확인을 기다리면

Redis 8.12.0에서 스트림 두 개에 각각 `1-0`, `2-0`을 넣었다. 두 스트림 모두 `billing`·`shipping` 그룹이 `1-0`만 읽고 `billing`만 확인한 상태에서 `XTRIM`의 `MAXLEN = 1`을 실행했다. `XLEN`은 트리밍 뒤 남은 엔트리 수다.

| 참조 옵션과 실행 시점 | 삭제 건수 | `XLEN` |
|---|---:|---:|
| 기본 `KEEPREF` | 1 | 1 |
| `ACKED` · `shipping` 확인 전 | 0 | 2 |
| `ACKED` · `shipping` 확인 후 다시 트리밍 | 1 | 1 |

`ACKED`에서는 정확 트리밍인 `=`를 써도 삭제 조건을 충족하는 엔트리가 없으면 목표 길이를 넘길 수 있다. `shipping`의 `XACK` 직후에는 길이가 2였고, 다시 트리밍하자 `1-0`이 삭제되어 `2-0`만 남았다.

### 여러 그룹이 같은 엔트리를 소비할 때의 삭제

Redis 8.2부터 `XACKDEL`은 한 그룹의 처리 확인과 엔트리 삭제 시도를 한 명령에 담는다. 기본값 `KEEPREF`는 다른 그룹의 PEL에 참조만 남기고 원문을 삭제할 수 있다. 다른 그룹도 원문을 읽어야 한다면 `ACKED`로 모든 그룹의 확인을 기다린다.

**모든 그룹이 확인한 뒤 같은 명령을 재시도하면 삭제될까?** Redis 8.12.2에서 `orders:ship`에 주문 42를 ID `1-0`으로 넣고 `billing`과 `shipping` 그룹을 모두 ID `0`에서 시작했다. `billing`만 읽은 상태에서 출발한다.

| 실행 순서 | 응답 | 원문 |
|---|---|---|
| `billing`이 `XACKDEL`에 `ACKED` 지정 | `[2]` | 남음 |
| `shipping`이 읽고 `XACK` | `1` | 남음 |
| `billing`이 첫 명령 재시도 | `[-1]` | 남음 |
| `XDELEX`에 `ACKED` 지정 | `[1]` | 삭제 |

`XACKDEL`은 요청 그룹의 PEL에서 ID를 먼저 찾는다. 첫 시도에 이미 `billing`의 확인이 끝나 세 번째 행에는 확인할 대상이 없다. 이때 원문을 지우려면 `XDELEX orders:ship ACKED IDS 1 1-0`으로 모든 그룹의 확인 여부를 검사하며 삭제할 수 있다.

요청 그룹에 참조가 있다면 `XACKDEL`의 `DELREF`로 모든 그룹의 해당 참조를 제거할 수 있다. 이미 원문이 사라졌어도 참조 정리에 성공하면 `1`이 돌아온다.

### 중단된 소비자를 삭제하기 전에 미확인 작업 넘기기

`XGROUP DELCONSUMER`로 소비자를 지우면 그 소비자의 미확인 항목도 회수할 수 없게 된다. 원문이 남아 있어도 그룹은 이미 전달한 위치를 기억하므로 `XREADGROUP ... >`가 그 작업을 다시 주지 않는다.

[[#Streams|주문 42의 회수 예]]처럼 그룹 G에서 A가 `1-0`을 받았고 ACK하지 않은 상태를 Redis 8.12.2에서 만들었다. A의 삭제와 B의 인계 순서만 바꿨다.

| 실행 순서 | `DELCONSUMER` 반환 | B가 확인한 결과 |
|---|---:|---|
| A 삭제 → B가 회수 시도 | 1 | `XAUTOCLAIM`과 `>` 읽기 모두 빈 결과 |
| B가 회수 → A 삭제 | 0 | `1-0`은 B 소유로 남고 후속 `XACK`은 1 반환 |

두 경우 모두 `XRANGE`로 확인한 원문은 남았다. 첫 번째의 1은 삭제 당시 A에게 남아 있던 미확인 건수다.

소비자를 정리할 때는 신규 전달을 멈추고 `XPENDING`부터 본다. 완료한 항목만 확인하고 남은 작업은 다른 소비자에게 넘긴 뒤 기존 소비자를 삭제한다. 이미 삭제했다면 보존된 원문과 업무 처리 이력을 대조해 미완료 작업만 다시 처리한다.

## 심화 Q&A

### Q. 재시작 뒤 Pub-Sub과 Streams에 무엇이 남을까?
Pub-Sub 구독자는 재시작 전에 놓친 메시지를 재생할 수 없다. Streams는 스냅샷(RDB)이나 쓰기 로그(AOF)에서 복구한 시점의 원문과 그룹 진행 상태를 되찾는다. [[영속화 RDB와 AOF#처리 확인한 주문이 다시 나타나면|ACK 직전의 RDB를 복구한 예]]에서는 처리한 주문이 다시 미확인 목록에 나타났다.

### Q. Streams의 컨슈머 그룹과 Kafka의 컨슈머 그룹은 어떤 점에서 다른가?
Kafka의 일반 컨슈머 그룹에서는 소비자들이 [[파티션과 컨슈머 그룹|파티션을 나눠 맡고]] 리밸런싱 때 다시 배정받는다. Redis Streams의 그룹은 같은 스트림의 새 엔트리를 건별로 나눠 받는다. Redis Cluster에서도 스트림 키 하나는 슬롯 한 곳에 속하므로 해당 노드의 메모리에 들어가야 한다.

마지막 한 건을 받자마자 그룹의 랙이 0이 될까? [[#미전달 수와 ACK 대기 수|Redis의 미전달 수]]는 0이 됐지만 ACK를 기다리는 `pending`은 2였다. [[컨슈머 랙과 백프레셔#랙 계산과 관측 지점|Kafka의 그룹 커밋 랙]]은 마지막 레코드를 받아도 `101 − 100 = 1`이었다. 다음 위치 101을 커밋하자 0이 됐다.

### Q. `PUBLISH`가 1을 반환해도 유일한 구독자가 메시지를 놓칠 수 있는가?
발행 응답 `1`만으로 구독자가 메시지를 읽었다고 판단할 수 없다. 구독자가 읽기 전에 출력 버퍼가 한도에 닿으면 Redis가 연결을 끊는다. `client-output-buffer-limit pubsub`의 하드 한도는 즉시, 소프트 한도는 설정한 시간 동안 한도 이상인 상태가 이어질 때 적용한다.

Redis 8.12.2 단일 서버에서 채널 `price:7`의 구독자는 한 명이었다. 실험용으로 하드 한도를 32 KiB로 줄이고 소프트 한도는 껐다. 64 KiB 메시지를 발행한 `PUBLISH`는 `1`을 반환했지만, 직후 `PUBSUB NUMSUB price:7`이 센 구독자는 **0명**이었다. 기존 구독자는 메시지 한 바이트도 받지 못한 채 연결이 끊겼다. 새로 구독하자 이후에 발행한 `80`만 도착했다.

### Q. B가 회수한 엔트리를 이전 담당자 A가 뒤늦게 ACK하면?
B가 `XAUTOCLAIM`으로 넘겨받은 `1-0`도 A가 확인할 수 있다. `XACK orders:claim G 1-0`은 스트림·그룹·ID를 받으며 호출한 소비자의 이름을 검사하지 않는다. 처리 중 멈췄던 A가 재개하면 아래처럼 된다.

| 같은 그룹 G에서 일어난 일 | PEL과 반환값 |
|---|---|
| B가 claim하고 아직 처리 중 | `1-0`의 소유자는 B |
| 재개한 A가 원래 ID를 ACK | `1`, 해당 ID가 G의 PEL에서 제거됨 |
| B도 업무를 마치고 같은 ID를 ACK | `0`, 제거할 항목이 이미 없음 |

ACK 반환값은 업무가 몇 번 반영됐는지 알려 주지 않는다. 업무 DB에 결과와 이벤트 ID를 함께 커밋한 뒤 ACK한다. [[ACID#Q. 없는 계좌로 이체하는 행을 어떻게 먼저 넣을 수 있을까?|이체 행을 넣고도 커밋에 실패한 경우]]에는 미리 ACK한 요청이 `XAUTOCLAIM`의 대상에서 빠졌다.

[[캐시와 DB 정합성#Q. 공유 캐시를 지워도 한 앱만 옛값을 반환한다면?|주문 42의 캐시를 지우는 소비자]]는 공유 키 삭제와 알림 발행을 마친 뒤 ACK한다.

재전달하려면 원문과 미확인 기록이 남아 있어야 한다. 스트림을 잘라 내거나 키가 축출되면 원문이 사라질 수 있고 `NOACK`으로 읽으면 미확인 기록이 생기지 않는다.

### Q. 서비스 규모가 작으면 Redis Streams만으로 충분한가?
보관할 이벤트를 메모리에 담을 수 있고 필요한 복구 범위를 충족한다면 기존 Redis를 활용할 수 있다. 여러 서비스가 서로 다른 시점부터 다시 읽어야 한다면 가장 오래된 재생 시점까지의 보관량으로 계산한다. 용량이나 처리량을 한 노드가 감당하기 어려워지면 스트림을 나누거나 디스크에 로그를 보관하는 Kafka 등을 검토한다.

### Q. Sentinel이나 Cluster로 Pub-Sub 누락을 막을 수 있을까?
일반 Pub-Sub은 구독이 끊긴 동안의 메시지를 복구하지 않는다. Sentinel이 새 프라이머리를 찾아 줘도 재구독 전까지 공백이 생긴다.

Redis Cluster 8.12.2에서 프라이머리 A·B·C 중 C에만 `orders` 구독자 한 명을 연결했다. 일반 `PUBLISH`는 다른 노드로도 전파되지만 **응답 수에는 발행을 받은 노드의 구독만** 들어간다.

| 발행 명령을 보낸 노드 | 발행 응답 | C의 구독자가 받은 값 |
|---|---:|---|
| A에서 `e42` 발행 | 0 | `e42` |
| C에서 `e43` 발행 | 1 | `e43` |

응답 `0`을 전파 실패로 보고 다시 발행하면 C가 `e42`를 두 번 받을 수 있다. Redis 7.0+의 샤드 단위 발행·구독(sharded Pub/Sub)은 `SPUBLISH`·`SSUBSCRIBE`로 전파 범위를 해당 샤드에 한정한다. 누락을 복구해야 한다면 원문과 소비 위치를 보관한다.

## 관련 개념
- [분산 락](../분산%20캐시%20이슈/분산%20락.md)
- [Pub-Sub와 Point-to-Point](../../메시지%20큐/메시징%20기본%20개념/Pub-Sub와%20Point-to-Point.md)
- [파티션과 컨슈머 그룹](../../메시지%20큐/Kafka/파티션과%20컨슈머%20그룹.md)
- [오프셋 관리와 정확히 한 번 처리](../../메시지%20큐/Kafka/오프셋%20관리와%20정확히%20한%20번%20처리.md)

## 참고 자료

### 발행과 스트림 읽기

- [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) · [PUBLISH](https://redis.io/docs/latest/commands/publish/) — at-most-once, 채널·패턴의 중복 전달과 발행 응답의 범위, 패턴·출력 버퍼, Redis 7.0+ sharded Pub/Sub.
- [Redis 8.12.2 출력 버퍼 설정](https://github.com/redis/redis/blob/8.12.2/redis.conf#L2541-L2568) · [PUBSUB NUMSUB](https://redis.io/docs/latest/commands/pubsub-numsub/) — 하드·소프트 한도와 연결 종료 조건, 채널을 직접 구독 중인 연결 수.
- [XRANGE](https://redis.io/docs/latest/commands/xrange/) — 기본 시작·끝 ID를 모두 포함하는 범위 읽기.
- [XREAD](https://redis.io/docs/latest/commands/xread/) — 시작 ID와 `$` 재호출, Redis 8.10 누적 응답 예산·COUNT와의 관계·단일 엔트리 예외·Stream 순서.
- Redis 8.12.2의 [누적 바이트 검사](https://github.com/redis/redis/blob/8.12.2/src/t_stream.c#L2226-L2234) · [다음 항목 처리](https://github.com/redis/redis/blob/8.12.2/src/t_stream.c#L2457-L2461) — 첫 항목 예외와 크기 검사 시점.

### 그룹 시작과 미확인 항목

- [XGROUP CREATE](https://redis.io/docs/latest/commands/xgroup-create/) — Redis 5.0부터 지원하는 그룹 생성 명령. 시작 ID `0`과 `$`가 정하는 기존 항목의 전달 범위.
- [XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/) — Redis 5.0+ 그룹·PEL·NOACK, 8.4 CLAIM, 8.10 MAXCOUNT/MAXSIZE 누적 제한과 새 항목·PEL 읽기 적용.
- [XINFO GROUPS](https://redis.io/docs/latest/commands/xinfo-groups/) — 그룹의 미전달 수와 PEL 개수, lag를 계산할 수 없는 경우.
- [XPENDING](https://redis.io/docs/latest/commands/xpending/#extended-form-of-xpending) — 세부 응답의 담당자·유휴 시간·전달 횟수.
- [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) · [XACK](https://redis.io/docs/latest/commands/xack/) — Redis 6.2+ pending 회수와 `JUSTID`의 전달 횟수, 7.0+ 삭제된 ID 정리, 그룹·ID 기준 ACK와 제거 건수.

### 길이 제한과 다중 그룹 삭제

- [XTRIM](https://redis.io/docs/latest/commands/xtrim/) · [XADD](https://redis.io/docs/latest/commands/xadd/) — 정확·근사 트리밍, 삭제 건수와 추가 ID, Redis 8.2+ KEEPREF/DELREF/ACKED.
- [Redis 8.12.0 XTRIM 구현](https://github.com/redis/redis/blob/8.12.0/src/t_stream.c#L1167-L1189) — `ACKED`의 삭제 조건과 스트림 길이를 줄이는 시점.
- [XACKDEL](https://redis.io/docs/latest/commands/xackdel/) — Redis 8.2+ 처리 확인과 조건부 삭제, 다중 컨슈머 그룹의 참조와 ID별 반환 코드.
- [XDELEX](https://redis.io/docs/latest/commands/xdelex/) — 모든 그룹의 확인을 조건으로 개별 ID 삭제.
- [Redis 8.12.2 XACKDEL 구현](https://github.com/redis/redis/blob/8.12.2/src/t_stream.c#L4526-L4569) — 요청 그룹의 PEL 조회, DELREF의 전체 참조 정리와 원문 삭제 여부에 따른 응답 처리.

### 소비자 삭제와 재시작

- [XGROUP DELCONSUMER](https://redis.io/docs/latest/commands/xgroup-delconsumer/) — Redis 5.0+ 명령의 삭제 전 claim/ACK 요구와 반환값.
- [Redis 8.12.2의 소비자 삭제](https://github.com/redis/redis/blob/8.12.2/src/t_stream.c#L3835-L3852) — `streamDelConsumer`가 소비자의 미확인 항목을 그룹의 PEL에서도 제거하는 과정.
- [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — Redis Open Source: Streams도 RDB/AOF 설정의 손실 경계 적용.
