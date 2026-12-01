---
category: "캐시/Redis"
tags: ["cache", "redis", "고가용성", "sentinel", "페일오버"]
aliases: ["레디스 센티널"]
updated: 2026-12-01
---

# Redis Sentinel

## 핵심 정의

Redis Sentinel은 현재 마스터(master)를 감시하고, 장애 시 복제본(replica)을 승격한 뒤 클라이언트에 새 마스터의 위치를 알려준다. 클라이언트는 주소를 얻은 뒤 해당 Redis 노드에 직접 연결해 데이터를 읽고 쓴다.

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

Sentinel 다섯 대, `quorum=2`인 구성에서 장애를 보고한 수와 승격을 승인할 수를 따로 세어 보자.

| 서로 통신 가능한 Sentinel | 마스터 다운에 동의한 수 | 이 그룹에서 가능한 일 |
|---|---|---|
| 2대 | 2대 | ODOWN 판정은 가능하나 선거 과반 3표를 확보할 수 없음 |
| 3대 | 2대 이상 | ODOWN 판정 가능. 후보가 3표를 얻고 적합한 복제본이 있으면 승격 진행 가능 |

- 각 Sentinel은 독립적으로 마스터/복제본에 주기적으로 PING을 보내 상태를 확인하고, 다른 Sentinel과도 서로의 뷰를 공유(gossip)한다.
- 클라이언트는 먼저 Sentinel에게 `SENTINEL get-master-addr-by-name <name>`으로 현재 마스터 주소를 물어본 뒤 그 Redis에 직접 연결한다. Sentinel은 데이터 명령 프록시가 아니다. Lettuce, Jedis 등 주요 클라이언트 라이브러리는 이 조회와 페일오버 후 재연결을 자동 처리하는 Sentinel 지원 모드를 제공한다.

### 각 Sentinel의 SDOWN과 정족수의 ODOWN

- 특정 Sentinel이 `down-after-milliseconds` 동안 마스터로부터 응답을 못 받으면 그 Sentinel 혼자만의 판단으로 `SDOWN`(subjectively down, 주관적 다운)으로 표시한다.
- `quorum`(예: 3대 중 2)으로 설정된 수 이상의 Sentinel이 동일 마스터를 SDOWN으로 본다는 사실을 서로 확인하면 `ODOWN`(objectively down, 객관적 다운)으로 승격된다. 즉 quorum은 "장애를 선언하는 데 필요한 최소 동의 수"다.

### 페일오버 리더 선거와 과반수

ODOWN이 선언되었다고 바로 페일오버가 실행되는 것은 아니다. 실제 페일오버를 수행할 리더 Sentinel을 뽑기 위해 알려진 Sentinel의 과반수와 설정 quorum을 모두 충족하는 투표가 필요하다. quorum이 과반수보다 크면 그 수만큼의 승인이 필요하다. Sentinel은 에폭 단위 리더 선거를 수행하며, 각 Sentinel은 현재 에폭(epoch)에서 먼저 요청한 후보에게 투표한다. 즉 quorum(장애 판정 합의 수)과 majority(페일오버 실행 authorization)는 서로 다른 개념이며, quorum을 2로 낮게 잡아도 전체 Sentinel의 과반수가 살아있지 않으면 페일오버 자체가 시작되지 않는다.

### 복제본 승격과 나머지 노드의 재구성

1. 리더 Sentinel이 후보들의 복제 상태를 확인하고 새 마스터가 될 복제본을 한 대 고른다.
2. 선정된 복제본에 `REPLICAOF NO ONE`을 보내 마스터로 승격시킨다.
3. 나머지 복제본들을 새 마스터를 바라보도록 `REPLICAOF`로 재설정한다.
4. 연결된 Sentinel들이 더 높은 구성 epoch를 가진 새 마스터 정보를 전파한다. 클라이언트는 Sentinel에 주소를 다시 묻고 해당 Redis 노드의 역할을 확인한 뒤 연결한다. 단절된 Sentinel이 새 주소를 아는 시점은 다를 수 있다.
5. 죽었던 옛 마스터가 복구되면 자동으로 새 마스터의 복제본으로 강등(demote)되어 재합류한다.

### 서버 승격과 클라이언트 복구를 따로 확인

Sentinel이 새 마스터를 선정한 시간과 애플리케이션이 정상 쓰기를 재개한 시간은 다르다. 공식 클라이언트 절차는 주소 조회 후 대상 Redis의 `ROLE`을 검사하며, 재연결할 때 주소를 다시 확인한다. 풀이 마스터 변경을 감지했다면 기존 마스터를 향한 연결 전체를 교체해야 한다. 일부 연결만 바꾸면 요청마다 다른 서버를 사용한다.

복구 훈련에서는 프로세스 종료뿐 아니라 마스터·Sentinel·애플리케이션 사이의 부분 네트워크 단절도 구분한다. 승격 성공, 클라이언트 재탐색·재연결, 실제 쓰기 성공, 승인된 쓰기의 보존 여부를 각각 관측한다. 역할 조회의 성공이 이후 영구적인 단일 쓰기 노드나 무손실을 보장하는 것은 아니다.

## 실무 관점

- 데이터셋이 마스터 한 대의 메모리에 충분히 들어가고, 필요한 것이 "확장성"이 아니라 "장애 시 자동 복구"뿐이라면 Redis Cluster보다 운영이 단순한 Sentinel을 선택한다. 샤딩까지 필요하면 [[Redis Cluster]]로 간다.
- Sentinel은 최소 3개를 서로 독립된 장애 영역에 두는 것이 권장된다. 짝수도 지원하며 공식 문서에는 4개 구성 예시가 있다. 네트워크 분할(split-brain) 시 정확히 절반씩 나뉘면 과반수를 얻을 수 없어 페일오버가 멈춘다. 최소 3대, 서로 다른 가용 영역(availability zone)/물리 노드에 분산 배치해야 한 노드/AZ 장애가 곧 Sentinel 과반수 상실로 이어지지 않는다.
- `down-after-milliseconds`를 너무 짧게 잡으면 Redis 프로세스·호스트의 순간 정지나 네트워크 지연에도 페일오버가 발동해 불필요한 마스터 전환(flapping)이 반복된다. 너무 길게 잡으면 실제 장애 시 복구가 느려 그 사이 쓰기가 실패하거나 유실된다. 임계치는 목표 복구 시간과 실제 지연 분포를 측정해 정한다. 5~10초를 공식 기본값이나 보편 권장값으로 보지 않는다.
- **쓰기 승인과 승격**. 옛 원본에서 성공한 쓰기가 승격된 복제본에 없을 수 있다. 아래 Q&A에서 원본의 최소 복제본 조건이 줄이는 유실 구간을 확인한다.
- **클라이언트 재연결**. 원본 IP를 고정한 클라이언트는 장애 뒤에도 이전 원본에 접속한다. Sentinel 지원 클라이언트는 서비스 이름으로 새 원본 주소를 찾아 연결을 다시 수립한다. 데이터 명령은 Redis 원본으로 보낸다.
- `failover-timeout`은 재시도 간격, 복제 대상 교정, 일부 전환 상태의 시간 제한에 쓰인다. 전체 복구 시간은 별도로 잰다. `parallel-syncs`는 승격 후 동시에 따라붙을 복제본 수다. 풀 재동기화가 겹치면 네트워크·디스크 부하도 겹친다.

Redis Open Source 8.12 계열에서도 Sentinel은 토폴로지 및 구성 에폭을 자신의 설정 파일에 기록한다. 컨테이너에서는 초기 템플릿으로 쓰기 가능한 설정 파일을 만들고, 재시작 후에도 Sentinel 상태가 있는 사본을 사용한다. 설정 경로가 쓰기 불가능하면 Sentinel은 시작을 거부한다. `SENTINEL CKQUORUM <name>`은 호출한 Sentinel이 보유한 피어 장애 상태로 quorum과 과반수 충족 가능성을 계산한다. 피어가 막 끊겼다면 장애 플래그가 갱신될 때까지 `OK`가 남을 수 있다. 승격 완료와 애플리케이션 쓰기 복구는 별도로 관측한다.

### 영속화를 끈 마스터의 자동 재시작

마스터의 영속화(persistence)를 끄고 복제본에만 사본을 남긴 구성에서는 프로세스 자동 재시작이 데이터 보호와 충돌할 수 있다. 마스터가 빈 데이터셋으로 빠르게 다시 뜨면 Sentinel이 장애를 판정하기 전에 정상 응답을 재개하고, 복제본들이 그 빈 마스터와 재동기화해 기존 데이터를 잃을 수 있다. 복제본을 여러 개 두었다는 사실만으로 이 경계를 막지는 못한다.

데이터 보존이 필요한 구성에서는 마스터·복제본의 영속화와 재시작 정책을 함께 설계한다. 영속화를 끈 마스터를 사용해야 한다면 무조건적인 자동 재시작을 피하고 남아 있는 복제본의 상태·승격·재합류 순서를 확인하는 복구 절차가 필요하다. 순수 조회 캐시라서 전체 소실을 허용하더라도 동시에 원본 DB로 쏠리는 재적재 부하는 별도로 고려한다. [[영속화 RDB와 AOF]]의 백업·복원 판단과 연결되는 문제다.

## 심화 Q&A

### Q. quorum을 2로 설정했는데 Sentinel이 5대이고 그중 3대만 살아있다면 페일오버가 되는가?
장애 판정(ODOWN) 자체는 quorum(2) 이상의 Sentinel이 동의하면 성립하므로 3대 중 2대만으로도 가능하다. 하지만 실제 페일오버를 실행하려면 전체 Sentinel(5대) 기준 과반수(3대) 이상의 투표가 필요하다. 살아있는 3대가 모두 한 후보에게 투표하면 정확히 과반수(3/5)를 만족하므로 페일오버는 진행된다. 만약 살아있는 Sentinel이 2대뿐이었다면 quorum 조건은 만족해도 과반수(3대 이상)를 채울 수 없어 페일오버가 멈춘다.

### Q. 비동기 복제 때문에 생기는 데이터 유실을 완전히 막을 수 있는가?
Sentinel이 새 원본을 승격한 뒤에도 격리된 옛 원본에 쓰기가 도착할 수 있다. `min-replicas-to-write`는 필요한 복제본 수, `min-replicas-max-lag`은 마지막 ACK의 허용 경과 시간(초)이다. 조건을 충족하는 복제본이 부족하면 원본이 쓰기를 거부한다. 허용 시간 안에 성공한 개별 쓰기의 복제까지 확인해 주지는 않는다.

Redis 8.12.0에서 프라이머리 한 대와 연결된 복제본 한 대로 두 조건을 나누어 확인했다.

| 확인 시점 | 받은 응답과 실제 값 |
|---|---|
| 쓰기 **후**, 같은 연결에서 `SET receipt:7 recorded` → `WAIT 2 120` | `SET`은 `OK`, `WAIT`는 제한 시간 후 `1`. 두 노드 모두 `recorded`를 반환했다. |
| 쓰기 **전**, `min-replicas-to-write=2`와 `min-replicas-max-lag=5` 적용 | 새 키 `receipt:8`의 `SET`은 `NOREPLICAS`. 프라이머리에도 키가 생기지 않았다. |

`WAIT`가 목표보다 작은 수를 반환해도 이미 반영된 쓰기는 취소되지 않는다. 이 결과만 보고 증가·차감 연산을 그대로 다시 보내면 중복 반영될 수 있다. Sentinel이 누구를 승격하는지는 쓰기 수락이나 ACK 개수와 별도의 결정이다.

### Q. Sentinel과 Redis Cluster를 동시에 쓸 수 있는가, 혹은 왜 안 쓰는가?
Redis Cluster는 자체적으로 gossip 기반 장애 감지와 복제본 승격 메커니즘을 내장하고 있어 Sentinel이 필요 없다. 반대로 Sentinel은 샤딩되지 않은 단일 마스터-복제본 세트를 전제로 설계되어 Cluster의 슬롯 분산 구조와 맞지 않는다. 즉 둘은 같은 문제(고가용성)를 다른 스케일에서 푸는 대안 관계이지, 함께 조합해 쓰는 구성 요소가 아니다.

### Q. 새로 승격된 마스터로 클라이언트들이 즉시 전환되지 않으면 어떤 문제가 생기는가?
페일오버 후 옛 마스터가 이미 읽기 전용 복제본으로 강등되었다면 기존 연결의 쓰기는 `READONLY`로 실패한다. 하지만 네트워크 분할로 옛 마스터가 아직 강등 명령을 받지 않았다면 쓰기를 받아들일 수도 있다. 이 변경은 새 마스터에 합쳐지지 않으며 옛 마스터가 재합류할 때 유실될 수 있다. Sentinel 지원 클라이언트는 재연결 시 주소를 재조회하고 역할을 확인해야 한다. Pub/Sub `+switch-master` 구독은 전환을 빠르게 하는 보조 수단이며 유실될 수 있어 이것만으로 즉시 갱신을 보장하지 않는다.  이를 지원하지 않는 커넥션 풀 설정이나 커스텀 커넥션 캐싱 로직이 있다면 수동으로 재연결 로직을 넣어야 한다.

### Q. Sentinel이 마스터를 잘못 판단해 정상 마스터인데도 페일오버를 일으키는(false positive) 상황은 어떻게 발생하고 어떻게 줄이는가?
Sentinel과 마스터 사이의 네트워크 구간에만 일시적 장애가 있고 마스터 자체는 정상인 경우, 그 Sentinel은 SDOWN으로 판단하지만 quorum을 채우지 못하면 ODOWN으로 승격되지 않아 실제 페일오버로 이어지지는 않는다. 문제는 Sentinel들이 마스터와 유사한 네트워크 경로를 공유해 동시에 장애를 겪는 경우인데, 이때는 quorum을 채워 정상 마스터에 대해 불필요한 페일오버가 발생할 수 있다. Sentinel을 마스터와 다른 네트워크 경로/가용 영역에 분산 배치하고, `down-after-milliseconds`를 너무 공격적으로 짧게 잡지 않는 것이 완화책이다.

### Q. 승격 대상 복제본은 어떤 기준으로 선정되는가?
마스터와 오래 단절된 복제본과 `replica-priority 0`인 복제본은 후보에서 제외한다. 남은 후보는 `replica-priority`가 작은 순서, 복제 오프셋이 큰 순서, 실행 ID(run ID)가 사전순으로 작은 순서로 비교한다. 분석용 복제본을 승격시키고 싶지 않으면 우선순위를 0으로 둔다.

Redis 8.12.0 격리 실험에서는 R1의 승격 우선순위를 `0`으로 두고, 승격 가능한 R2는 `before`를 저장한 뒤 정지했다. 프라이머리가 `after`로 바꾸자 같은 연결의 `WAIT 1 1500`은 `1`을 반환했고 R1에서 실제로 `after`를 읽었다. 그 뒤 프라이머리를 중단하고 R2를 이전 체크포인트에서 재시작했다. 단일 Sentinel(`quorum=1`)이 R2를 승격한 뒤 새 프라이머리에서 읽은 값은 **`before`**였다. 이 구성에서 쓰기를 확인한 복제본 R1은 처음부터 승격 후보가 아니었다.

## 관련 개념
- [Redis Cluster](Redis%20Cluster.md)
- [분산 락](../분산%20캐시%20이슈/분산%20락.md)
- [캐시와 DB 정합성](../분산%20캐시%20이슈/캐시와%20DB%20정합성.md)

## 참고 자료

- [High Availability with Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) — Redis Open Source Sentinel: quorum·과반수와 CKQUORUM, 복제본 선정, 설정 파일의 상태 저장과 쓰기 가능 조건.
- [Redis 8.12.0 Sentinel 소스](https://github.com/redis/redis/blob/8.12.0/src/sentinel.c#L4023-L4043) — `CKQUORUM`의 피어 장애 플래그와 알려진 Sentinel 수 기준.
- [Sentinel Client Specification](https://redis.io/docs/latest/develop/reference/sentinel-clients/) — 직접 연결·주소 재조회·ROLE 확인·알림 유실, Connection pools 절의 마스터 변경 시 기존 연결 폐기.
- [Redis 8.4 Configuration](https://raw.githubusercontent.com/redis/redis/8.4/redis.conf) — Redis 8.4: min-replicas 설정 의미.
- [WAIT](https://redis.io/docs/latest/commands/wait/) — 연결별 오프셋 확인과 Sentinel 승격 시 유실 가능성.
- [Redis Replication: Persistence Turned Off](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/#safety-of-replication-when-master-has-persistence-turned-off) — 빈 마스터 재시작과 복제본 재동기화, Sentinel이 감지하지 못할 수 있는 순서.
