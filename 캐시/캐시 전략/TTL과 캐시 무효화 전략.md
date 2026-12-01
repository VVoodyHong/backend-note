---
category: "캐시/캐시 전략"
tags: ["cache", "ttl", "invalidation", "redis", "consistency"]
updated: 2026-12-01
---

# TTL과 캐시 무효화 전략

## 핵심 정의
TTL(Time To Live)은 캐시 항목을 얼마나 오래 사용할 수 있는지 정하는 수명이다. 캐시한 상품명이 바뀌어도 TTL만 적용하면 기존 항목은 만료 전까지 다시 읽힐 수 있다.

명시적 무효화(invalidation)는 원본 변경을 계기로 해당 항목을 삭제하거나 갱신한다. 두 방식을 함께 쓰면 변경을 감지했을 때 바로 반영할 수 있고, 무효화 신호를 놓친 항목도 TTL이 지나면 다시 읽게 할 수 있다.

## 동작 원리 / 구조

### TTL 기반 만료
캐시 저장 시점에 만료 시각을 함께 기록하고, 조회 시점 또는 백그라운드 스윕(sweep)으로 만료 여부를 검사한다.
- Redis: `EXPIRE`, `SET key value EX seconds`. 만료 처리는 lazy expiration(조회 시 확인) + active expiration(주기적으로 랜덤 샘플링해서 청소)을 병행한다.
- Redis 8.4에서 일반 `SET`은 기존 키의 TTL을 제거한다. 값을 바꾸면서 새 TTL을 정하려면 `EX`나 `PX`도 같은 명령에 넣는다. 이미 사라진 키를 되살리지 않고 기존 만료 시각을 유지하려면 `XX KEEPTTL`을 함께 지정한다.
- `INCR`이나 `HSET`은 **키 전체**의 기존 TTL을 유지한다. Redis 7.4부터는 Hash 안의 필드에도 별도 TTL을 둘 수 있다. 필드가 만료되기 전에 `HSET`으로 같은 필드를 덮어쓰면 **그 필드의 TTL**이 사라진다.

Caffeine의 `expireAfterWrite`는 마지막 쓰기, `expireAfterAccess`는 마지막 읽기나 쓰기부터 수명을 센다. 만료된 항목은 조회 결과에서 제외하고 메모리는 유지 관리 작업 때 회수한다. 정리 시점을 앞당기려면 `Scheduler`를 사용할 수 있다.

```java
Cache<String, User> cache = Caffeine.newBuilder()
    .expireAfterWrite(Duration.ofMinutes(10))
    .maximumSize(10_000)
    .build();
```

Redis Hash에서 상품 7의 이름과 가격을 따로 저장했다고 하자. 다음은 만료 시간이 충분히 남아 있을 때 연속으로 실행한 예다. `FIELDS 1 price`의 1은 뒤따르는 필드 이름의 개수다.

연습용 Redis의 `redis-cli`에서 `product:7` 키가 없는 상태로 시작한다.

```redis
HSET product:7 name book price 5000
EXPIRE product:7 600
HEXPIRE product:7 60 FIELDS 1 price
HSET product:7 price 5500
HTTL product:7 FIELDS 1 price
TTL product:7
```

`HTTL` 응답에서 가격 필드의 값은 `-1`이다. 필드가 존재하며 필드 TTL은 없다는 뜻이다. 마지막 `TTL`은 키에 남은 초를 반환한다(최대 600).

키 자체가 만료되면 가격 필드도 함께 사라진다. 필드 TTL이 없어졌다는 응답은 이 상품이 영구 보관된다는 뜻이 아니다.

### 기존 만료 시각을 늦추는 조건

`EXPIRE seat:7 120 GT`는 **지금보다 만료 시각을 늦출 때만** 적용한다. Redis는 TTL이 없는 기존 키를 비교할 때 수명이 무한한 것으로 취급한다. 방금 `SET seat:7 open`으로 만든 키에 바로 실행하면 응답은 0이고 `TTL seat:7`은 여전히 −1이다.

이 상태에서 `EXPIRE seat:7 120 NX`로 첫 만료를 설정할 수 있다. 곧바로 `EXPIRE seat:7 240 GT`를 실행하면 1을 반환하고 수명이 연장된다. 이어서 180초로 바꾸려는 `GT` 호출은 만료 시각을 앞당기므로 0을 반환한다.

### Redis Set 멤버에 따로 설정하는 TTL

Redis Open Source 8.12의 `SEXPIRE`는 Set 키 전체 대신 지정한 멤버의 수명을 정한다. `STTL`로 멤버별 남은 시간을 확인한다. 기존 멤버를 `SADD`해도 그 멤버의 TTL은 그대로이므로 마지막 접근 기준으로 연장하려면 만료 설정을 갱신한다. 일부 명령은 물리 정리 전에도 만료된 멤버를 없는 것으로 처리하지만, `SCARD`는 아직 제거되지 않은 멤버를 셀 수 있다. `SCARD`를 유효 예약 수처럼 정확한 업무 판단에 사용하기 전에 이 경계를 고려한다.

### 명시적 무효화
데이터 변경 이벤트(쓰기, 삭제)에 맞춰 캐시 키를 직접 삭제하거나 갱신한다.

```mermaid
flowchart TD
    accTitle: 상품 7의 변경이 단건 캐시와 목록·로컬 캐시에 전파되는 경로
    accDescr: 가격 변경을 커밋하면 단건 키와 상품이 들어 있는 목록 키를 찾아 무효화한다. 각 앱에도 사본이 있다면 이벤트를 받고 나서 자기 로컬 사본을 지운다.
    A["상품 7의 가격 변경 커밋"] --> B{"어떤 캐시 키가 영향을 받는가?"}
    B -->|단건| C["product:7"]
    B -->|집합| D["해당 상품이 포함된 목록 키"]
    C --> E["대상 키 무효화"]
    D --> E
    E -->|별도 로컬 캐시가 있으면| F["각 인스턴스로 무효화 이벤트 전달"]
    F --> G["수신한 인스턴스가 자신의 로컬 사본 제거"]
```

- Key 단위: `cache.evict(id)` — 가장 정밀하지만 연관된 다른 캐시 키(예: 목록 캐시)는 놓치기 쉽다.
- 태그/패턴 단위: `user:123:*` 같은 패턴으로 관련 캐시를 묶어 한 번에 삭제. Redis에서는 운영 환경에 맞게 `SCAN`으로 패턴 매칭 후 점진 삭제하거나, 별도 태그 인덱스(예: `tag:user:123` set에 관련 키들을 등록)를 관리.
- 이벤트 브로드캐스트: 다중 인스턴스에서 로컬 캐시를 쓸 때, 무효화 이벤트를 Redis Pub/Sub이나 Kafka로 전파해 각 인스턴스에 무효화를 전달한다. 동시에 반영되는 보장은 없고 Pub/Sub 단절 시 유실도 가능하다. Kafka 일반 consumer group은 한 그룹 내 분산 소비이므로 인스턴스별 전달이 필요한 구독 구조를 별도로 설계한다.

### TTL Jitter (분산 지터)
여러 키가 비슷한 시각에 적재되면 만료도 겹친다. 아래 코드는 600초에 0~59초를 더하므로 실제 TTL은 **600~659초**다. 600초가 항목의 최대 수명이라면 541~600초에서 뽑아야 상한을 지킬 수 있다. 키들이 서로 다른 시각에 적재됐다면 같은 TTL을 주어도 만료 시각은 서로 다르다.

```java
long baseTtlSeconds = 600;
long jitter = ThreadLocalRandom.current().nextLong(60); // 0~59초 랜덤
// TTL을 인자로 받는 애플리케이션 캐시 래퍼의 의사코드다.
// 위 Caffeine Cache.put(K, V)의 API가 아니다.
cache.put(key, value, Duration.ofSeconds(baseTtlSeconds + jitter));
```

### 만료 알림을 업무 타이머로 사용할 때의 경계

Redis의 키 공간 알림(keyspace notification)에서 `expired`는 조회나 주기적인 만료 작업이 만료 키를 실제로 제거할 때 발생한다. 조회가 드문 키나 만료 키가 많은 환경에서는 알림이 늦어질 수 있다. `PEXPIRE key -1`로 기존 키를 즉시 삭제하면 `del`이 발생한다. Pub/Sub 연결이 끊긴 동안의 알림은 유실될 수 있다. Redis Cluster의 알림은 노드별로 발행되므로 전체 키의 이벤트를 받으려면 각 노드에 구독해야 한다.

Redis 8.12.0에서 `HGET`이나 `SISMEMBER`가 만료된 필드·멤버를 제거하고 같은 키에 다른 항목이 남으면 `hexpired` 또는 `sexpired`가 발생한다. 조회로 마지막 항목이 제거되면 빈 키의 `del`만 발생한다. 주기적인 만료 작업이 마지막 항목을 제거할 때는 해당 `hexpired` 또는 `sexpired`와 키의 `del`이 함께 발생한다.

따라서 예약 만료·주문 취소의 유일한 실행 근거를 `expired` 알림에 두지 않는다. 만료 시각과 현재 업무 상태를 DB에 저장하고, 기한이 지난 대상을 주기적으로 찾아 조건부 상태 변경으로 처리하는 복구 경로를 둔다. 알림은 처리를 앞당기는 신호로 사용할 수 있다. 이 설계 권고는 알림의 지연·유실 계약에서 도출한 것이며, 캐시 TTL 자체가 업무 기한의 실행을 보장한다는 뜻이 아니다.

## 실무 관점
- 통계 집계처럼 다음 갱신까지 구값을 보여도 되는 화면은 TTL만으로 운영할 수 있다. 내 정보를 수정한 직후의 화면처럼 방금 쓴 값이 필요하면 명시적 무효화나 원본 조회 경로를 마련한다.
- **흔한 실수**: 목록/집계 캐시(`user:list`, `dashboard:summary`)를 개별 엔티티 변경 시 함께 무효화하는 것을 누락하는 경우가 매우 흔하다. 개별 캐시는 최신인데 목록 캐시만 stale한 상태로 오래 남는다. 캐시 키 설계 단계에서 "이 데이터가 바뀌면 무효화해야 할 캐시 키 목록"을 명시적으로 정리해두는 것이 좋다.
- **같은 시각에 만료되는 키**는 함께 적재한 키에 똑같은 TTL을 줬을 때나 여러 키의 만료 시각을 자정으로 맞췄을 때 생긴다. 만료 시각을 분산하면 원본에 동시에 도달하는 미스를 줄일 수 있다.
- **캐시 워밍(warming)**: 서비스 배포 직후나 대규모 TTL 만료 직전에 미리 캐시를 채워두는 것도 캐시 재적재 전략으로 함께 다룬다. 배치로 인기 키를 미리 조회해 채우는 방식이 일반적이다.
- 튜닝 포인트: TTL 값은 "데이터 변경 빈도"와 "stale 허용 범위"의 균형으로 결정한다. 너무 짧으면 캐시 효율이 떨어지고, 너무 길면 정합성 문제와 메모리 낭비(Caffeine의 `maximumSize`, Redis의 `maxmemory-policy`)로 이어진다.
- Redis의 `maxmemory-policy`(예: `allkeys-lru`, `volatile-ttl`)는 메모리 부족 시 어떤 키를 먼저 축출(eviction)할지 결정하므로 TTL 전략과 함께 설계해야 한다. TTL이 남은 키도 축출될 수 있다([[Redis 메모리와 축출 정책]]).

## 심화 Q&A

### Q. TTL만 걸어두고 명시적 무효화를 하지 않으면 어떤 문제가 생기는가?
원본을 수정해도 기존 캐시 항목에 남은 TTL은 그대로이므로 그 사이의 읽기는 이전 값을 받을 수 있다. 조회 빈도가 낮아도 단 한 번의 읽기가 구매 승인이나 권한 판정이라면 영향이 크다. 다음 조회에서 방금 쓴 값을 반드시 보여야 하는 경로는 원본을 읽거나 필요한 버전을 확인한다. 무효화를 놓치거나 오래된 조회가 다시 채울 수 있는 경계는 [[캐시와 DB 정합성]]에서 다룬다.

### Q. Redis의 lazy expiration과 active expiration의 차이는 무엇이고 왜 둘 다 필요한가?
lazy expiration은 클라이언트가 해당 키에 접근할 때 만료 여부를 확인해 만료됐으면 그 순간 삭제하는 방식이고, active expiration은 Redis 메인 루프의 주기 작업이 만료가 있는 키를 샘플링해 만료된 것을 능동적으로 청소하는 방식이다. lazy만 있으면 한동안 접근되지 않는 만료 키가 메모리에 계속 남아 메모리 누수처럼 보일 수 있어, 두 메커니즘을 함께 사용해 메모리를 회수한다.

### Q. 캐시 무효화와 DB 트랜잭션 커밋 시점을 어떻게 맞춰야 하는가?
DB 변경을 기준으로 하는 캐시라면 커밋 성공 뒤에 무효화를 발행한다. 커밋 전에 키를 지우면 그 사이에 읽은 요청이 DB의 이전 값을 다시 채울 수 있다. Spring의 `afterCommit`에서 삭제에 실패하면 호출자가 예외를 받아도 DB 변경은 이미 확정됐다. 중요한 무효화는 재시도할 기록을 저장한다. [[Cache-Aside와 Write-Through-Behind#Cache-Aside (Lazy Loading)|커밋 후 삭제 실패의 예]]

### Q. 패턴 기반 무효화(`KEYS user:123:*` 후 삭제)를 프로덕션 Redis에서 피해야 하는 이유는?
해시 태그가 없는 `KEYS user:123:*`는 한 명령에서 해당 노드의 키 전체를 탐색한다. `SCAN`으로 나누면 한 번에 점유하는 시간을 줄일 수 있지만, 검색과 삭제 사이에는 다른 요청이 같은 이름에 새 값을 쓸 수 있다. Redis 8.12에서 두 클라이언트로 그 순서를 비교했다.

| 처리 순서 | 다음 읽기가 보는 값 |
|---|---|
| 무효화 작업이 키 이름을 찾음 → 다른 요청이 같은 키에 `v2` 저장 → 앞서 찾은 이름으로 삭제 | 미스. 새로 채운 `v2`가 함께 삭제됐다. |
| 무효화가 세대 번호를 7에서 8로 올림 → 8번 키에 `v2` 저장 → 늦게 끝난 조회가 시작 때 잡은 7번 키에 `v1` 저장 | 8번 키의 `v2`. 7번 키는 TTL로 회수한다. |

세대별 키를 쓸 때는 적재를 시작한 세대를 쓰기까지 유지해야 한다. 검색이 필요한 설계라면 별도 Set에 관련 키를 등록해 범위를 줄일 수도 있다. Redis Cluster 8.0 이상은 `{user:123}:*`처럼 고정 해시 태그 앞과 안에 와일드카드나 이스케이프가 없으면 해당 슬롯만 탐색한다. 이 최적화도 조회와 삭제를 하나의 연산으로 묶어 주지는 않는다.

### Q. TTL Jitter를 적용해도 여전히 남는 위험은 무엇인가?
Jitter는 "동시에 설정된 다수 키가 동시에 만료되는" 문제만 완화할 뿐, 특정 핫키(hot key) 하나가 만료되는 순간 그 키에 대한 동시 요청이 몰리는 캐시 스탬피드 자체는 막지 못한다. 핫키 보호에는 별도로 분산 락이나 논리적 만료(logical expiration, 값 자체에 만료 플래그를 두고 백그라운드에서 갱신) 같은 기법이 필요하다.

### Q. `expireAfterWrite`와 `expireAfterAccess`(Caffeine) 중 무엇을 선택해야 하는가?
캐시에 넣은 **사본의 최대 나이**를 제한하려면 `expireAfterWrite`, 마지막으로 쓴 뒤 **사용되지 않은 시간**을 제한하려면 `expireAfterAccess`를 쓴다. Caffeine 3.2.4와 3.3.1에서 TTL을 5초로 두고 0초에 `v1`을 적재했다. 4초에 같은 키를 `getIfPresent`로 일반 조회하거나 정책 API의 `getIfPresentQuietly`로 조용히 확인한 뒤, 6초에 값이 남는지 비교했다.

| 만료 기준과 4초의 확인 방법 | 6초에 보이는 값 |
|---|---|
| 쓰기 기준 · 일반 조회  | 없음. 0초부터 센 5초가 지났다. |
| 접근 기준 · 일반 조회  | `v1`. 4초의 조회가 유휴 시간을 다시 시작했다. |
| 접근 기준 · 조용한 확인  | 없음. 상태 점검용 조회는 접근 시각을 갱신하지 않았다. |

점검 코드가 일반 조회를 반복하면 실제 사용자가 찾지 않는 키도 살아남을 수 있다. 반대로 쓰기 기준 만료는 이미 오래된 원본을 다시 적재하는 경우까지 판별하지 않는다. DB 변경 이후 허용할 지연은 별도의 무효화·버전 계약으로 정한다.

## 관련 개념
- [Cache-Aside와 Write-Through-Behind](Cache-Aside와%20Write-Through-Behind.md)
- [캐시 스탬피드](캐시%20스탬피드.md)
- [캐시와 DB 정합성](../분산%20캐시%20이슈/캐시와%20DB%20정합성.md)
- [Redis 메모리와 축출 정책](../Redis/Redis%20메모리와%20축출%20정책.md)

## 참고 자료

- [Caffeine 3.3.1 Policy](https://github.com/ben-manes/caffeine/blob/v3.3.1/caffeine/src/main/java/com/github/benmanes/caffeine/cache/Policy.java#L49-L60) — 상태 점검 시 적중 통계·접근 만료 시각·비동기 갱신을 바꾸지 않는 조회.
- [Redis Cluster 사양](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/#glob-style-patterns) — 8.0부터 패턴으로 단일 슬롯을 판단하는 조건.
- [Keyspace Notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/) — 키 만료·즉시 삭제 알림, Pub/Sub 연결 중단·노드별 범위와 Redis 8.12 Set 멤버 알림.
- [Redis 8.12.0 Set 만료 구현](https://github.com/redis/redis/blob/8.12.0/src/t_set.c#L838-L855) · [주기적 원소 만료](https://github.com/redis/redis/blob/8.12.0/src/t_set.c#L948-L961) — 조회로 만료할 때 남은 원소 수에 따른 `sexpired`·`del`, 948~961행의 주기 만료 처리.
- [Redis 8.12.0 Hash 만료 구현](https://github.com/redis/redis/blob/8.12.0/src/t_hash.c#L2185-L2202) · [주기적 필드 만료](https://github.com/redis/redis/blob/8.12.0/src/t_hash.c#L4008-L4027) — 조회로 만료할 때 남은 필드 수에 따른 `hexpired`·`del`, 4008~4027행의 주기 만료 처리.
- [Redis 8.10 notify.c](https://github.com/redis/redis/blob/8.10/src/notify.c) — `notifyKeyspaceEvent`의 로컬 Pub/Sub 발행 경로.
- [SET](https://redis.io/docs/latest/commands/set/) — Redis 8.4의 EX/PX·KEEPTTL, XX의 존재 조건과 일반 SET의 TTL 제거.
- [EXPIRE](https://redis.io/docs/latest/commands/expire/) — 키 TTL, 조건부 갱신과 만료가 없는 기존 키의 비교.
- [HTTL](https://redis.io/docs/latest/commands/httl/) — Redis 7.4부터 필드별 남은 시간과 TTL 없는 필드의 반환값.
- [HEXPIRE](https://redis.io/docs/latest/commands/hexpire/) — Redis 7.4+ Hash 필드 TTL과 덮어쓰기 시 해당 필드 만료 제거.
- [SEXPIRE](https://redis.io/docs/latest/commands/sexpire/) — Redis 8.12.0의 Set 멤버 TTL과 `SADD`·`SCARD` 동작.
- [SCAN](https://redis.io/docs/latest/commands/scan/) — 점진 순회·변경 중 보장 범위.
- [Key Eviction](https://redis.io/docs/latest/develop/reference/eviction/) — maxmemory-policy와 TTL의 차이.
- [Caffeine Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction) — Caffeine 공식 wiki: write/access 만료와 maintenance/Scheduler.
