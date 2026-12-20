---
category: "캐시/Redis"
tags: ["cache", "redis", "고가용성", "sentinel", "페일오버"]
aliases: ["레디스 센티널"]
updated: 2026-12-20
---

# Redis Sentinel

## 핵심 정의

Redis Sentinel은 현재 마스터(master)를 감시한다. 장애가 나면 복제본(replica)을 새 마스터로 승격하는 전환(failover)을 조율한다. 클라이언트는 Sentinel에서 새 주소를 얻은 뒤 해당 Redis 노드에 직접 연결한다. [[#서버 승격과 클라이언트 복구를 따로 확인|새 마스터가 정해진 시점과 앱의 쓰기가 다시 성공한 시점]]은 다를 수 있다.

Sentinel 구성에서는 하나의 데이터셋 전체가 마스터 한 대에 들어가야 한다. 감시와 페일오버 자체가 한 프로세스에 의존하지 않도록 독립된 Sentinel을 여러 대 두며, 일반적인 구성은 세 대 이상이다.

## 동작 원리 / 구조

### 클라이언트와 Sentinel의 연결 경로

```mermaid
flowchart TB
    accTitle: Sentinel에 주소를 물은 클라이언트가 Redis에 쓰는 경로
    accDescr: Sentinel들은 마스터와 복제본을 감시한다. 클라이언트는 Sentinel에서 현재 마스터 주소를 얻어 그 마스터에 직접 명령을 보낸다. 마스터의 변경은 두 복제본으로 전달된다.
  C["클라이언트"] -->|마스터 주소 요청| S["Sentinel 5대"]
  S -->|현재 주소 반환| C
  C -->|그 주소로 쓰기| M[(마스터)]
  S -. 상태 확인 .-> M
  S -. 상태 확인 .-> R1[(복제본 A)]
  S -. 상태 확인 .-> R2[(복제본 B)]
  M -->|복제| R1
  M -->|복제| R2
```

예를 들어 클라이언트는 `SENTINEL get-master-addr-by-name bench`로 `bench`라는 서비스의 마스터 주소를 묻는다. 각 Sentinel은 Redis 노드에 주기적으로 `PING`을 보내고 다른 Sentinel과 상태를 공유한다.

### 각 Sentinel의 SDOWN과 정족수의 ODOWN

각 Sentinel은 독립적으로 마스터에 `PING`을 보낸다. `down-after-milliseconds` 동안 유효한 답이 없으면 그 Sentinel은 마스터를 `SDOWN`(subjectively down, 주관적 다운)으로 표시한다. Redis 8.12.2의 Sentinel은 `PONG` 외에 `LOADING`과 `MASTERDOWN`도 마스터가 살아 있다는 신호로 본다. 따라서 `SDOWN`이 아니어도 데이터 요청은 실패할 수 있다.

앞의 다섯 대가 정족수(`quorum`)를 2로 설정했다고 하자. 한 Sentinel이 마스터를 `SDOWN`으로 보고 다른 한 대도 같은 판단을 내렸음을 확인하면 `ODOWN`(objectively down, 객관적 다운)을 선언할 수 있다.

### 페일오버 리더 선거와 과반수

ODOWN 뒤에 전환을 진행할 Sentinel 리더를 뽑는다. 선거 회차(epoch)마다 각 Sentinel은 먼저 요청한 후보에게 투표한다. 한 후보가 **알려진 Sentinel의 과반수와 설정한 정족수**를 모두 채워야 한다. 다섯 대 중 두 대가 장애에 동의해도 정족수가 2라면 선거에는 세 표가 필요하다. 정족수를 4로 올리면 네 표가 필요하다.

#### 정족수와 과반수 중 무엇이 부족한가?

Redis 8.12.2에서 마스터 `bench`를 감시하는 Sentinel 다섯 대가 서로를 발견한 뒤 일부를 중지했다. 각 단계에서 남은 Sentinel 중 한 대가 중지된 동료를 감지한 뒤 그 노드에 `SENTINEL CKQUORUM bench`를 보냈다.

| 사용 가능한 수 | 설정한 정족수 | 응답과 이유 |
|---:|---:|---|
| 3대 | 2 | `OK` · 두 조건 충족 |
| 3대 | 4 | `NOQUORUM` · 장애 판정에 1대 부족 |
| 2대 | 2 | `NOQUORUM` · 선거에 1표 부족 |

마지막 조건에서 마스터도 중지하자 `SENTINEL MASTER bench`에 `s_down`과 `o_down`이 모두 표시됐지만 선거에 필요한 세 표는 모을 수 없었다. `CKQUORUM`은 [[#정족수 확인부터 새 원본에서 실제 쓰기까지|승격할 복제본이 있는지, 승격한 서버가 쓰기를 받을 수 있는지]]까지 확인하지 않는다.

세 대에서 두 대로 줄인 직후에는 잠시 세 대가 사용 가능하다는 `OK`가 나왔다. 명령을 받은 Sentinel이 아직 피어 장애를 표시하지 않은 시점이었다.

### 복제본 승격과 나머지 노드의 재구성

1. 리더 Sentinel이 복제 상태와 우선순위를 보고 [[#Q. 승격 대상 복제본은 어떤 기준으로 선정되는가?|승격할 복제본을 고른다]].
2. 선택한 복제본에 복제를 중단하고 마스터가 되도록 지시한다. `INFO`에서 역할이 바뀌었는지 확인한다.
3. 남은 복제본이 새 마스터를 따라가게 한다. 이전 마스터가 복구되면 새 마스터의 복제본으로 재합류한다.
4. Sentinel들은 더 높은 구성 번호(epoch)가 붙은 새 주소를 전파한다. 연결이 끊겼던 Sentinel은 새 주소를 뒤늦게 알 수 있다.

### 서버 승격과 클라이언트 복구를 따로 확인

승격이 끝나도 앱이 쓰기를 재개하기까지는 시간이 더 걸릴 수 있다. 클라이언트는 재연결할 때 주소를 다시 묻고 대상 Redis의 `ROLE`을 검사한다. 마스터 변경을 감지하면 연결 풀에서 이전 마스터로 향하는 연결을 모두 교체한다.

#### 정족수 확인부터 새 원본에서 실제 쓰기까지

이 실험에서는 Redis 8.12.2의 **Sentinel 한 대**(`quorum=1`)가 마스터 A와 복제본 B를 감시한다. `SENTINEL FAILOVER bench`로 수동 전환을 요청했다. 이 명령은 다른 Sentinel과의 장애 합의를 기다리지 않는다.

A에 `receipt:7 = recorded`를 쓰고 B에서도 같은 값을 확인했다. B에는 `min-replicas-to-write=1`, `min-replicas-max-lag=5`를 설정했다. B가 마스터가 된 뒤에는 최근 5초 안에 복제 확인(ACK)을 보낸 복제본이 한 대 이상 있어야 쓰기를 받는다.

| 관찰 시점 | 어느 곳에서 어떤 응답을 받았는가 |
|---|---|
| B의 `replica-priority=0` | Sentinel의 `CKQUORUM`은 `OK`, 수동 `FAILOVER`는 `NOGOODSLAVE` |
| B의 우선순위를 100으로 바꾸고 A 중단 | `CKQUORUM`과 `FAILOVER`는 모두 `OK`. 직후 Sentinel이 알려 준 주소는 여전히 A |
| Sentinel이 B를 안내하고 B의 `ROLE`이 `master` | `receipt:7` 읽기 성공. `receipt:8` 쓰기는 `NOREPLICAS`, 조회해도 키 없음 |
| A를 B의 복제본으로 다시 연결 | B의 `SET receipt:8 recorded`가 `OK`. 그 뒤 두 노드에서 `recorded`를 읽음 |

**승격 명령은 로그에 어떻게 남을까?** 복제를 끊어 마스터가 되게 하는 명령은 `REPLICAOF NO ONE`이다. 이 실험에서 B의 `SLOWLOG`에는 Sentinel 8.12.2가 전송한 이전 명칭 `SLAVEOF NO ONE`이 기록됐다.

## 실무 관점

- 데이터와 쓰기 부하가 한 대에 들어가고 자동 전환이 필요하면 Sentinel을 검토한다. 여러 프라이머리에 나눠야 한다면 [[Redis Cluster]]를 검토한다.
- Sentinel은 세 대 이상을 독립된 장애 영역에 나눠 둔다. 네 대를 두 곳에 두 대씩 나누면 두 곳 사이의 연결이 끊길 때 어느 쪽도 세 표를 모을 수 없다.
- `down-after-milliseconds`는 실제 응답 지연 분포와 복구 목표를 놓고 정한다. 짧으면 일시 정지에도 전환이 반복될 수 있고 길면 실제 장애 감지가 늦어진다.
- **부분 단절**도 복구 훈련에 넣는다. 마스터·Sentinel·앱 사이의 어느 경로가 끊겼는지에 따라 승격, 클라이언트 재연결, 쓰기 성공과 [[#Q. 비동기 복제 때문에 생기는 데이터 유실을 완전히 막을 수 있는가?|승인된 쓰기의 보존]] 여부가 다를 수 있다.
- `failover-timeout`은 재시도 간격, 복제 대상 교정, 일부 전환 상태의 시간 제한에 쓰인다. 쓰기 복구 시간은 장애가 시작된 뒤 앱이 새 마스터에서 처음 쓰기에 성공할 때까지 잰다. 앞의 B도 승격 직후에는 `NOREPLICAS`를 반환했다. `parallel-syncs`는 승격 후 동시에 따라붙을 복제본 수다. 풀 재동기화가 겹치면 네트워크·디스크 부하도 겹친다.

Redis Open Source 8.12 계열에서도 Sentinel은 노드 구성과 구성 번호를 자신의 설정 파일에 기록한다. 컨테이너에서는 초기 템플릿으로 쓰기 가능한 설정 파일을 만들고, 재시작 후에도 Sentinel 상태가 있는 사본을 사용한다. 설정 경로가 쓰기 불가능하면 Sentinel은 시작을 거부한다.

### 영속화를 끈 마스터의 자동 재시작

마스터가 영속화 없이 빠르게 재시작하면 복제본이 가진 사본도 잃을 수 있다. Redis 8.12.2에서 Sentinel 한 대가 마스터와 복제본 한 대를 감시했다. `down-after-milliseconds`는 10,000으로 두고, 마스터의 [[영속화 RDB와 AOF#같은 재고를 두 파일에서 복구하면?|자동 스냅샷(RDB)과 쓰기 로그(AOF)]]를 껐다. 아래 시각은 종료를 시작한 순간부터 잰 값이다.

| `receipt:7`을 읽은 시점 | 마스터 | 복제본 |
|---|---|---|
| `SET` 후 `WAIT 1 2000`이 1 반환 | `recorded` | `recorded` |
| 종료 후 복제 연결이 끊김 | 중단 | `recorded` |
| 약 1초 뒤 같은 주소로 재시작 | 없음 | 재연결 중 |
| 약 1.9초 뒤 전체 동기화 완료 | 없음 | 없음 |

Sentinel이 장애로 판정하기 전에 빈 마스터가 돌아왔다. 복제본은 그 마스터를 다시 따라가며 이전 값을 잃었다. **복제 ACK는 받았지만 복구할 사본은 남지 않았다.**

데이터를 보존해야 한다면 [[영속화 RDB와 AOF|영속화]]와 재시작 순서를 함께 정한다. 영속화를 끈 마스터는 남은 사본을 확인하고 승격·재합류 순서를 정할 때까지 자동 재시작을 피한다. 전체 소실을 허용하는 캐시라도 재적재가 원본 DB에 미칠 부하는 확인한다.

## 심화 Q&A

### Q. 비동기 복제 때문에 생기는 데이터 유실을 완전히 막을 수 있는가?
승격된 복제본에 아직 도달하지 않은 쓰기는 유실될 수 있다. 격리된 옛 마스터가 새 마스터의 승격 뒤에도 쓰기를 받을 수 있다. `min-replicas-to-write`와 `min-replicas-max-lag`는 최근에 ACK를 보낸 복제본이 부족하면 쓰기를 거부한다. 허용 시간 안에 성공한 개별 쓰기가 복제됐는지까지는 확인하지 않는다.

Redis 8.12.0에서 프라이머리 한 대에 복제본 한 대를 연결했다. 필요한 복제본 수를 두 대로 정하고, 쓰기 전후 어느 시점에 확인하는지 바꿨다.

- **쓰기 후**에는 같은 연결에서 `SET receipt:7 recorded`를 실행한 뒤 `WAIT 2 120`으로 복제본 두 대의 확인을 요청했다. 대기 한도는 120ms다.
- **쓰기 전**에는 `min-replicas-to-write=2`로 두 대를 요구하고 `min-replicas-max-lag=5`로 5초까지의 지연을 허용했다. 이어 새 키 `receipt:8`에 같은 값을 썼다.

| 확인 시점 | 응답 | 저장 결과 |
|---|---|---|
| 쓰기 후 | `SET`은 `OK`, `WAIT`는 `1` | 두 노드 모두 `recorded` |
| 쓰기 전 | `NOREPLICAS` | 프라이머리에도 키 없음 |

`WAIT`가 목표보다 작은 수를 반환해도 이미 반영된 쓰기는 취소되지 않는다. 이 결과만 보고 증가·차감 연산을 그대로 다시 보내면 중복 반영될 수 있다. Sentinel이 누구를 승격하는지는 쓰기 수락이나 ACK 개수와 별도의 결정이다.

### Q. Redis Cluster에도 Sentinel을 붙여야 하는가?
[[Redis Cluster#장애 감지와 페일오버|Redis Cluster]]에서는 슬롯을 맡는 프라이머리들이 장애를 감지하고 복제본 승격에 투표하므로 별도의 Sentinel이 필요 없다. Sentinel은 샤딩하지 않은 마스터와 복제본을 감시한다.

### Q. 승격 뒤에도 옛 마스터에 쓰면 어떻게 될까?
기존 연결이 살아 있어도 옛 마스터가 역할 변경을 반영했는지에 따라 쓰기 결과가 달라진다.

| 옛 프라이머리의 상태 | 쓰기 결과 |
|---|---|
| 읽기 전용 복제본으로 전환됨 | `READONLY` 오류 |
| 분할 상태에서 계속 프라이머리로 동작함 | 쓰기를 받을 수 있다. 이 변경은 새 프라이머리에 합쳐지지 않고 재합류할 때 유실될 수 있다. |

`+switch-master` 알림은 주소 재조회를 앞당길 수 있다. 알림을 놓쳐도 재연결할 때에는 서비스 이름으로 주소를 다시 찾는다. IP를 고정하면 이전 마스터에 계속 연결할 수 있다.

### Q. 정상 마스터를 여러 Sentinel이 함께 장애로 판정할 수 있는가?
여러 Sentinel이 같은 네트워크 경로로 마스터에 접근하면 그 경로만 끊겨도 동시에 `SDOWN`을 표시할 수 있다. 앞의 다섯 대 중 한 대만 마스터를 놓치면 정족수 2를 채우지 못한다. 두 대 이상이 함께 놓치고 서로 통신할 수 있으면 `ODOWN`이 가능하다. 감시 경로와 가용 영역을 분산하고, 실제 지연을 고려해 `down-after-milliseconds`를 정한다.

### Q. 승격 대상 복제본은 어떤 기준으로 선정되는가?
마스터와 오래 단절된 복제본과 `replica-priority 0`인 복제본은 후보에서 제외한다. 남은 후보는 `replica-priority`가 작은 순서, 복제 오프셋이 큰 순서, 실행 ID(run ID)가 사전순으로 작은 순서로 비교한다. 분석용 복제본을 승격시키고 싶지 않으면 우선순위를 0으로 둔다.

Redis 8.12.0의 격리 실험에서 R1은 `replica-priority 0`, R2는 승격 가능한 복제본이다. Sentinel은 한 대이고 `quorum=1`이다.

| 순서 | R1 | R2 |
|---|---|---|
| `before` 저장 후 R2 정지 | 승격 우선순위 0 | `before` 저장 후 정지 |
| 원본에 `after` 쓰기 | `after` 확인 | 정지 중 |
| 원본 정지 후 R2 재시작 | 승격 대상에서 제외 | `before`로 승격 |

두 번째 단계에서 같은 연결의 `WAIT 1 1500`은 `1`을 반환했다. 복제를 확인한 R1은 처음부터 승격 대상에서 빠져 있었으므로 새 마스터에서 읽은 값은 `before`였다.

## 관련 개념
- [Redis Cluster](Redis%20Cluster.md)
- [분산 락](../분산%20캐시%20이슈/분산%20락.md)
- [영속화 RDB와 AOF](영속화%20RDB와%20AOF.md)

## 참고 자료

- [Sentinel Client Specification](https://redis.io/docs/latest/develop/reference/sentinel-clients/) — 직접 연결·주소 재조회·ROLE 확인·알림 유실, Connection pools 절의 마스터 변경 시 기존 연결 폐기.
- [High Availability with Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) · [quorum과 과반수](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/#quorum) · [복제본 선택](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/#replica-selection-and-priority) — 설정 파일에 상태를 기록하는 조건, `CKQUORUM`의 검사 범위와 승격 우선순위.
- [Redis 8.12.2 Sentinel 소스](https://github.com/redis/redis/blob/8.12.2/src/sentinel.c#L4053-L4071) — `CKQUORUM`의 피어 장애 플래그와 알려진 Sentinel 수 기준.
- [Redis 8.12.2의 승격 명령](https://github.com/redis/redis/blob/8.12.2/src/sentinel.c#L5120-L5154) · [SLAVEOF](https://redis.io/docs/latest/commands/slaveof/) · [REPLICAOF](https://redis.io/docs/latest/commands/replicaof/) — 역할 변경 요청에 쓰는 이전 명칭과 권장 명령.
- [Redis 8.12.0의 수동 FAILOVER 처리](https://github.com/redis/redis/blob/8.12.0/src/sentinel.c#L4204-L4221) — 승격 후보 유무 확인과 전환 요청 응답.
- [Redis Replication: Persistence Turned Off](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/#safety-of-replication-when-master-has-persistence-turned-off) — 빈 마스터 재시작과 복제본 재동기화, Sentinel이 감지하지 못할 수 있는 순서.
- [Redis 8.12.2의 복제본 수 조건](https://github.com/redis/redis/blob/8.12.2/redis.conf#L897-L917) — 최근 응답을 보낸 복제본 수와 개별 쓰기의 복제 여부가 다른 이유.
- [WAIT](https://redis.io/docs/latest/commands/wait/) — 연결별 오프셋 확인과 Sentinel 승격 시 유실 가능성.
