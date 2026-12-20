---
category: "캐시/Redis"
tags: ["cache", "redis", "distributed-systems", "sharding", "고가용성", "redis-cluster"]
aliases: ["레디스 클러스터", "Hash Slot"]
updated: 2026-12-20
---

# Redis Cluster

## 핵심 정의

Redis Cluster는 키를 16,384개의 해시 슬롯(hash slot)에 배정하고, 각 슬롯의 쓰기를 담당하는 프라이머리(primary)를 정한다. 서로 다른 프라이머리에 슬롯을 나누면 여러 서버의 메모리와 처리 용량을 함께 쓸 수 있다. 장애 시에는 조건을 만족하는 복제본(replica)이 해당 슬롯의 새 프라이머리로 승격될 수 있다.

쓰기 요청은 **키 → 슬롯 → 현재 소유 노드** 순으로 따라간다. 키가 같으면 슬롯 번호는 고정된다. 슬롯을 다른 노드로 옮기거나([[#슬롯 이관 중의 요청 처리|리샤딩]], resharding) 장애로 새 프라이머리를 세우면(페일오버, failover) 소유 노드가 바뀐다.

## 동작 원리 / 구조

### 키가 슬롯과 노드로 가는 경로

`key1`의 슬롯 9189는 B가 맡고 있다. A에 `SET`을 보내면 A는 슬롯 번호와 B의 주소를 `MOVED`로 돌려준다. 클라이언트가 B에 다시 보내야 값이 저장된다.

```mermaid
sequenceDiagram
    accTitle: MOVED로 슬롯 9189의 소유자 B를 찾는 경로
    accDescr: 클라이언트가 A에 key1 쓰기를 보내면 A가 MOVED로 슬롯 소유자 B의 주소를 돌려준다. 클라이언트가 B에 같은 SET을 다시 보내야 값이 저장되고 OK를 받는다.
    participant C as 클라이언트
    participant A as 노드 A
    participant B as 노드 B
    C->>A: SET key1 v
    A-->>C: MOVED 9189 · B의 주소
    C->>B: 같은 SET 재요청
    B-->>C: OK
```

이 예의 프라이머리 A·B·C는 각각 슬롯 `0–5460`, `5461–10922`, `10923–16383`을 맡는다. 클라이언트는 슬롯 지도를 보고 해당 노드에 직접 요청한다.

- 키는 `CRC16(key) mod 16384` 연산으로 0~16383 사이의 슬롯에 매핑된다. 안정 상태에서는 각 슬롯을 프라이머리 한 대가 담당하고, 프라이머리마다 복제본을 0대 이상 둘 수 있다.
- 해시 태그(hash tag)는 첫 `{`와 그 뒤 첫 `}` 사이가 비어 있지 않을 때 그 부분으로만 슬롯을 계산하는 규칙이다. `user:{1000}:profile`과 `user:{1000}:orders`는 둘 다 `1000`으로 슬롯을 정하므로 같은 슬롯의 다중 키 명령이나 트랜잭션에서 함께 사용할 수 있다. [[#같은 노드와 같은 슬롯의 차이|MGET으로 두 경우 비교]]
- 클러스터 클라이언트는 `MOVED`가 알려 준 슬롯과 주소로 요청을 다시 보내고 슬롯 지도를 갱신한다. 키 단위 이관에서 `ASK`를 받으면 안내된 노드에 요청 한 건만 다시 보낸다. [[#Q. 리샤딩 중 원래 노드에 요청한 키가 없으면 어떻게 처리되는가?|ASKING을 사용하는 연결]]

### 같은 노드와 같은 슬롯의 차이

서버에 `MGET` 한 번으로 여러 키를 요청하려면 **같은 슬롯**에 있어야 한다. Redis 8.12.2에서 [[#키가 슬롯과 노드로 가는 경로|세 노드에 나눈 슬롯 배치]]를 쓴다. `redis-cli`로 각 노드에 직접 접속하고 자동 재요청 옵션 `-c`는 뺀다.

```redis
CLUSTER KEYSLOT key1
CLUSTER KEYSLOT key5
CLUSTER KEYSLOT user:{1000}:profile
CLUSTER KEYSLOT user:{1000}:orders
```

`key1`은 9189, `key5`는 9057이다. 두 사용자 키는 모두 11326이다. 여기까지는 슬롯만 조회했다.

다음 `MSET`은 실제로 두 키에 값을 쓴다. **두 사용자 키가 모두 없는 실습용 클러스터**에서 슬롯 11326을 맡은 C에 접속해 실행한다.

```redis
MSET user:{1000}:profile Kim user:{1000}:orders 2
```

B에서 다음 두 명령을 실행하고, 둘째 명령만 C에서 반복한다.

```redis
MGET key1 key5
MGET user:{1000}:profile user:{1000}:orders
```

| 함께 조회할 키 | 요청한 노드 | 서버의 응답 |
|---|---|---|
| `key1`, `key5` | 두 슬롯의 소유자 B | `CROSSSLOT` |
| 프로필과 주문 수 | B | `MOVED`로 C 안내 |
| 프로필과 주문 수 | 슬롯 소유자 C | `Kim`, `2` |

첫 행은 두 키의 슬롯이 달라 B에 다시 보내도 실패한다. 클라이언트가 여러 `GET`으로 나눠 읽으면 두 조회 사이에 값이 바뀔 수 있다. 둘째 행은 슬롯은 같고 노드만 틀렸으므로 원래 `MGET`을 그대로 C에 보내면 된다.

#### 같은 태그 앞에 빈 중괄호가 있다면

`user:{1000}:profile`과 `user:{1000}:orders`에 빈 중괄호를 하나씩 앞에 넣고 `CLUSTER KEYSLOT`을 다시 호출했다.

```text
user:{}:{1000}:profile  → 13992
user:{}:{1000}:orders   →  9084
```

첫 중괄호 쌍이 비어 있으면 키 전체로 슬롯을 계산한다. 뒤의 `{1000}`으로 다시 시도하지 않는다. 키를 조립할 때 선택 항목이 빈 문자열이 될 수 있다면 최종 키로 슬롯을 확인한다.

#### 노드 주소와 클러스터 버스

앱은 최초 접속 주소(seed)뿐 아니라 `MOVED`와 `CLUSTER SHARDS`가 알려 준 각 노드의 주소·포트로도 직접 접속할 수 있어야 한다. 주소 변환(NAT)이나 컨테이너 네트워크를 쓰면 앱에서 접속할 수 없는 내부 주소를 받을 수 있다. 이 문제는 다른 슬롯을 읽을 때나 장애로 담당 노드가 바뀐 뒤에야 드러나기도 한다.

Redis 8.12.0에서 `cluster-bus-port-protected-mode`는 기본값이 `yes`다. 이 설정에서 Cluster를 시작하려면 클러스터 버스에 `tls-cluster yes`가 필요하다.

### 복제본 읽기의 연결 범위

Redis 8.12에서 복제본에 연결한 클라이언트가 `READONLY`를 보내면 그 연결에서 프라이머리가 소유한 슬롯의 읽기를 복제본이 처리할 수 있다. 쓰기 명령이나 다른 프라이머리의 슬롯은 `MOVED`로 안내한다. 새 연결에서는 `READONLY`를 다시 보내고, 같은 연결에서 `READWRITE`를 보내면 복제본 읽기 모드를 해제한다. 비동기 복제 지연에 따라 복제본의 값은 늦게 반영될 수 있다.

### 슬롯 이관 중의 요청 처리

슬롯 9189의 `key1`과 `{key1}:meta`에 각각 `v`와 `meta`를 저장했다. 두 번째 키의 해시 태그가 첫 키와 같아 둘 다 9189에 속한다. 슬롯을 B에서 C로 옮기는 동안 B에 `MGET key1 {key1}:meta`를 보내면 어떻게 될까?

| C에게 슬롯을 넘기기 전 | B에 보낸 `MGET` 결과 |
|---|---|
| 키 단위 이관에서 `key1`만 C로 이동 | `TRYAGAIN` |
| 원자적 이관에서 C가 복사 중 | B에서 `v`, `meta` 조회 |

키 단위 이관은 `MIGRATE`로 키를 옮긴다. B에 남아 있는 키는 B가 처리하고, 이미 옮긴 키를 개별 조회하면 B는 클라이언트에 `ASK`로 C의 주소를 돌려준다. 이때 `CLUSTER NODES`에서 9189번 슬롯의 이관 표시는 요청을 받은 노드의 `myself` 행에만 나타난다. B에서는 `[9189->-C_ID]`, C에서는 `[9189-<-B_ID]` 형태로 보인다. `B_ID`와 `C_ID`는 각 노드 ID를 줄여 쓴 것이다.

Redis 8.4부터 원자적 이관은 대상 프라이머리 C에서 `CLUSTER MIGRATION IMPORT`로 시작한다. 복사 중 C에 직접 요청하면 `MOVED`가 B를 안내하고, B에 들어온 쓰기는 증분으로 전송된다. 소유권을 넘길 때 B의 쓰기가 잠시 대기할 수 있으며, 전환 뒤에는 B가 반환한 `MOVED`를 따라 C에서 조회한다.

Redis Open Source 8.12의 `CLUSTER MIGRATION STATUS`는 원자적 이관의 스냅샷·증분 전송 진행 상황을 보여 준다. 이관 중에는 같은 노드에서도 명령에 따라 키 수가 다를 수 있다. 키를 가져오거나 정리하는 노드에서 `SCAN`·`DBSIZE`는 소유하지 않은 슬롯의 키를 제외할 수 있다. `INFO KEYSPACE`는 가져오는 중인 키도 센다.

이관이 끝났는지 판단하려면 작업 상태와 최종 슬롯 소유자를 확인하고 이관 전후의 데이터를 대조한다.

### 장애 감지와 페일오버

프라이머리 세 대가 각자 슬롯을 맡은 상태에서 B가 멈췄다. 노드들은 클러스터 버스(기본 포트는 클라이언트 포트 + 10000)로 `PING`·`PONG`을 주고받고, 가십(gossip)으로 서로 관찰한 상태를 공유한다.

1. **의심(`PFAIL`)**. A가 B의 응답을 `cluster-node-timeout`보다 오래 기다리면 A가 보는 B의 상태가 바뀐다.
2. **장애 판정(`FAIL`)**. A가 B를 의심하는 상태에서 유효 기간 내 슬롯 담당 프라이머리 과반의 장애 보고(`PFAIL` 또는 `FAIL`)를 확보하면 B의 장애를 전파한다. 도달한 노드들은 이 판정을 반영한다.
3. **복제본 승격**. B의 복제본이 후보가 될 수 있고 선거에서 슬롯 담당 프라이머리 과반의 승인을 받아야 슬롯을 인계한다.

**승격할 복제본이 없으면?** Redis 8.12.2에서 복제본 없이 B를 멈췄다. A의 `CLUSTER NODES`에서 B의 표시가 `master` → `master,fail?` → `master,fail`로 바뀌었다. `CLUSTER INFO`는 `cluster_slots_fail:5462`였다. B가 맡던 `5461–10922`가 모두 장애 슬롯으로 남은 수다.

## 실무 관점

### 함께 쓸 키와 나눠 둘 키

Cluster는 DB 0만 지원한다. `MGET`·`MSET`·트랜잭션·Lua로 한 번에 처리할 키는 같은 슬롯에 둔다. 같은 노드에 있더라도 슬롯이 다르면 `CROSSSLOT`이 난다.

`user:{1000}:{7}:profile`과 `user:{1000}:{8}:orders`는 첫 태그 `1000`으로 계산해 둘 다 슬롯 11326이다. 주문별로 트래픽을 분산하려면 주문 번호를 첫 태그로 둔다. 번호가 다른 두 키가 우연히 같은 슬롯에 배정될 수도 있다.

### 노드 장애 때 확인할 세 가지

- **전환이 필요한가?** `cluster-node-timeout`이 짧으면 이벤트 루프 정지·CPU 스케줄링 지연·일시적 네트워크 지연에도 전환이 반복될 수 있다. 길게 잡으면 실제 장애 감지가 늦다. 가용 영역이나 리전 간 가십 지연도 살핀다.
- **어떤 요청을 계속 받을 수 있는가?** [[#장애 감지와 페일오버|B를 대신할 복제본이 없는 예]]에서 C에서 `GET user:{1000}:profile`의 응답을 비교했다. Redis 8.12.2에서 `cluster-allow-reads-when-down no`는 그대로 두고 `cluster-require-full-coverage`만 다르게 설정한 뒤 각각 B를 멈췄다. C의 `cluster_slots_fail`은 두 경우 모두 5462였다.
  - 기본값 `yes`에서는 `cluster_state:fail`이 돼 C의 키도 `CLUSTERDOWN`으로 거부했다.
  - `no`에서는 A와 C가 과반을 유지해 `cluster_state:ok`였고 C에서 `Kim`을 읽었다. B의 슬롯이 복구된 것은 아니다.
- **승인된 쓰기가 남았는가?** 비동기 복제라서 마지막 쓰기가 사라질 수 있다. `WAIT`는 쓰기를 보낸 연결에서 실행하고, 여러 프라이머리에 썼다면 각 연결에서 반환된 복제본 수를 검사한다. 확인한 복제본이 승격된다는 보장은 없다. 디스크에 동기화됐는지도 확인하려면 [[영속화 RDB와 AOF#Q. WAIT와 WAITAOF는 영속화 보장을 어떻게 다르게 확인하는가?|WAITAOF의 반환값]]을 본다.

## 심화 Q&A

### Q. 자동 페일오버가 필요하면 언제 Cluster를 선택하는가?
데이터 전체와 쓰기 부하를 한 마스터가 감당한다면 [[Redis Sentinel]]로도 자동 전환이 가능하다. 데이터나 처리량을 한 대가 감당하기 어렵고 키를 여러 슬롯으로 나눌 수 있다면 Cluster로 여러 프라이머리의 용량을 함께 쓴다.

### Q. 여러 슬롯의 키를 트랜잭션 하나로 묶을 수 있는가?
여러 슬롯을 한 트랜잭션으로 묶을 수 없다. 위 두 키를 함께 갱신해야 한다면 사용자 태그 `{1000}`을 유지한다. 주문 번호로 나눠 서로 다른 슬롯에 둔다면 각 트랜잭션은 한 슬롯 안에서 끝내고, 슬롯 간 변경은 애플리케이션에서 이벤트로 동기화하거나 실패한 변경을 보상한다.

### Q. 슬롯을 맡은 프라이머리 네 대의 연결이 두 대씩 갈라지면?
승격에는 세 표가 필요해 어느 쪽도 자동으로 복제본을 승격할 수 없다. 짝수 구성도 지원한다. 프라이머리가 세 대일 때도 네 대일 때도 한 대만 잃으면 과반수가 남지만, 두 대를 잃으면 과반수를 확보하지 못한다. 과반수가 남아도 승격할 복제본은 있어야 한다.

### Q. 리샤딩 중 원래 노드에 요청한 키가 없으면 어떻게 처리되는가?
키 단위 이관 중 원래 노드에서 찾지 못한 키를 단독 조회하면 `ASK`로 이관 대상을 알려 준다. **처음부터 없던 키도 같은 응답**을 받는다.

[[#키가 슬롯과 노드로 가는 경로|앞의 슬롯 9189]]는 여전히 B가 맡고 있고, `key1`만 B에서 C로 옮겼다고 하자.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 17
    noteMargin: 7
---
sequenceDiagram
    accTitle: 슬롯 이동 중 ASK 응답을 받은 읽기 한 건의 경로
    accDescr: 현재 소유자 B가 GET key1을 C로 안내한다. 클라이언트는 C의 같은 연결에서 ASKING 뒤 GET을 보내 값을 읽는다. 다음 일반 요청을 위한 슬롯 캐시는 계속 B를 가리킨다.
    participant App as 클라이언트
    participant B as B · 슬롯 소유자
    participant C as C · 이관 대상
    App->>B: GET key1
    B-->>App: ASK 9189 C
    App->>C: ASKING
    C-->>App: OK
    App->>C: GET key1 (같은 연결)
    C-->>App: v
    Note over App,B: 다음 일반 요청의 슬롯 캐시: B
```

Redis 8.12.2에서 위처럼 `key1`만 옮겼다. B에서 `GET {key1}:meta`는 `meta`를 반환했다. `GET key1`과 처음부터 없었던 `GET {key1}:new`에는 모두 `ASK`로 C를 안내했다. C로 다시 보낸 결과를 비교하자.

| C의 한 연결에서 실행한 순서 | 마지막 조회 결과 |
|---|---|
| `ASKING` → `GET key1` | `v` |
| `ASKING` → `GET {key1}:new` | 키 없음 |
| `ASKING` → `PING` → `GET key1` | `MOVED`로 B 안내 |

일반 명령에서 `ASKING`의 효력은 같은 연결의 다음 한 건에만 적용된다. 셋째 경우에는 `PING`이 그 한 건이었다. 이관이 끝나 B가 `MOVED`를 반환하면 그때 슬롯 소유자를 C로 갱신한다.

Redis 8.12.0의 키 단위 이관 도중 같은 슬롯의 키가 두 노드에 나뉘면 `MGET`·`MSET`은 `TRYAGAIN`을 반환할 수 있다. 대상 연결에서 `ASKING` 후 나뉜 두 키를 한 번에 조회하면 같은 오류가 발생한다. `MULTI`에서 쓰기들이 `QUEUED`된 뒤 키가 나뉘면 `EXEC` 단계의 라우팅에서 `TRYAGAIN`이 발생할 수 있다. 이 경우 Redis는 쓰기를 실행하기 전에 묶음을 폐기하므로 재시도는 `MULTI`부터 다시 시작한다.

### Q. Cluster로 옮길 때 어떤 호출부터 점검할까?
`SUNION`처럼 여러 키를 받는 호출부터 점검하고, 클러스터 클라이언트가 슬롯 지도를 갱신하며 `MOVED`와 `ASK`를 처리하는지 확인한다. 여러 노드에 명령을 나눠 보내는 파이프라인은 일부만 성공할 수 있다. 어떤 명령을 재시도할지 정해야 하며, 파이프라인 전체에 원자성이 생기지는 않는다.

### Q. 클러스터의 노드 수를 늘리면 무조건 처리량이 선형으로 늘어나는가?
트래픽이 한 키나 한 슬롯에 몰리면 담당 노드부터 한계에 닿는다. 모든 주문을 `{orders}`로 묶으면 빈 노드가 늘어도 같은 곳으로 간다. 주문별로 함께 읽는 키만 묶을 수 있다면 주문 ID를 태그로 쓴다. 사본을 만드는 경우에는 [[Hot Key 대응 전략#여러 슬롯에 사본 키 쓰기|실제 슬롯 배치와 읽기 분포]]를 확인한다.

## 관련 개념

- [Redis Sentinel](Redis%20Sentinel.md) — 데이터가 한 원본에 들어가고 자동 승격만 필요한 경우, 감시 정족수와 실제 승격 과반수를 확인한다.
- [Redis 자료구조](Redis%20자료구조.md)
- [Hot Key 대응 전략](../캐시%20실전%20패턴/Hot%20Key%20대응%20전략.md)
- [영속화 RDB와 AOF](영속화%20RDB와%20AOF.md)
- [리플리케이션](../../데이터베이스/복제와%20분산/리플리케이션.md)
- [샤딩 전략](../../데이터베이스/복제와%20분산/샤딩%20전략.md)

## 참고 자료

### 해시 슬롯과 연결

- [CLUSTER KEYSLOT](https://redis.io/docs/latest/commands/cluster-keyslot/) · [SELECT](https://redis.io/docs/latest/commands/select/) · [Redis CLI](https://redis.io/docs/latest/develop/tools/cli/) — Redis Cluster의 슬롯 조회, DB 0 제약과 `-c`의 자동 재요청.
- [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · [리다이렉션과 이관](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/#redirection-and-resharding) · [승격 투표](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/#replica-election-and-promotion) — 해시 태그와 슬롯, `MOVED`·`CLUSTER SHARDS`·`ASKING`의 처리와 쓰기 유실 조건.
- [READONLY](https://redis.io/docs/latest/commands/readonly/) — 복제본 읽기의 연결·슬롯 범위, 재라우팅과 READWRITE.

### 이관 중 리다이렉션

- [CLUSTER SETSLOT](https://redis.io/docs/latest/commands/cluster-setslot/) · [CLUSTER NODES의 슬롯 표기](https://redis.io/docs/latest/commands/cluster-nodes/#special-slot-entries) — 키 단위 이관의 ASK·TRYAGAIN 조건과 각 노드 `myself` 행의 이관 방향.
- [ASKING](https://redis.io/docs/latest/commands/asking/) — 키 이관 중 대상 연결의 요청 순서와 트랜잭션의 재전송 단위.
- [Redis 8.12.0 Cluster 라우팅](https://github.com/redis/redis/blob/8.12.0/src/cluster.c#L1476-L1502) · [명령 처리](https://github.com/redis/redis/blob/8.12.0/src/server.c#L4902-L4911) — 나뉜 같은 슬롯 키의 `TRYAGAIN`과 `EXEC` 실행 전 대기 명령 폐기.
- [Redis 8.4의 원자적 슬롯 이관](https://redis.io/blog/atomic-slot-migration/) — 키 단위 이관과의 차이, 복사 중 원본에서의 조회와 소유권 인계.
- [Redis 8.12 Release Features](https://redis.io/docs/latest/develop/whats-new/8-12/#cluster-migration-progress) · [CLUSTER MIGRATION](https://redis.io/docs/latest/commands/cluster-migration/) — 대상에서 IMPORT 시작, 스냅샷·증분 진행과 소유권 인계 시 쓰기 대기, 명령별 키 가시성.

### 장애 감지와 노드 간 통신

- [CLUSTER NODES](https://redis.io/docs/latest/commands/cluster-nodes/) · [CLUSTER INFO](https://redis.io/docs/latest/commands/cluster-info/) · [클러스터 설정](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) — `fail?`와 `fail`, 장애 슬롯 수와 전체 슬롯 포함 여부에 따른 조회 가능 범위.
- [WAIT](https://redis.io/docs/latest/commands/wait/) — Redis 3.0+ 연결별 쓰기 오프셋, 확인 수 반환과 failover 보장 범위.
- [Redis 8.12.0 Cluster 설정 검사](https://github.com/redis/redis/blob/8.12.0/src/config.c#L743-L755) · [버스 보호 기본값](https://github.com/redis/redis/blob/8.12.0/src/config.c#L4233) — 클러스터 버스의 보호 모드 기본값과 시작 시 TLS가 필요한 조건.
- [Redis 8.12.2 클러스터 버스](https://github.com/redis/redis/blob/8.12.2/redis.conf#L1829-L1844) — 기본 버스 포트와 노드 간 TLS 인증.
