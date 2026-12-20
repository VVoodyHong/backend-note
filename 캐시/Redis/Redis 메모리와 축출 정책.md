---
category: "캐시/Redis"
tags: ["cache", "redis", "memory", "eviction", "operations"]
aliases: ["Redis Eviction", "maxmemory"]
updated: 2026-12-20
---

# Redis 메모리와 축출 정책

## 핵심 정의

Redis는 메모리가 한도를 넘으면 정책에 따라 키를 내보낸다. 이를 **축출**(eviction)이라 한다. 예를 들어 10분 동안 보관할 상품 가격이 1분 만에 축출될 수 있다. 유효 기간(Time To Live, TTL)이 끝나 사라지는 것은 **만료**(expiration)다.

`maxmemory`는 축출을 판단하는 한도다. 프로세스가 실제로 차지하는 상주 메모리(Resident Set Size, RSS)와 컨테이너 한도는 따로 측정한다. 아래 기본값은 Redis Open Source 8.4 기준이다.

## 동작 원리 / 구조

### 정책의 대상과 실패 방식

메모리를 늘리는 새 쓰기 하나가 한도에 걸렸다. 기존 키 `profile:7`은 기한 없이 보관하고 `feed:7`에만 수명(TTL)을 정해 두었다.

| 정책 | 두 키 중 축출 후보 | `feed:7`도 TTL이 없었다면 |
|---|---|---|
| `volatile-lru` | `feed:7`만 | 후보가 없어 새 쓰기가 실패할 수 있음 |
| `allkeys-lru` | 두 키 모두 | 여전히 두 키 모두 후보 |
| `noeviction` | 없음 | 한도 초과 상태에서 `SET` 거부 |

정책 이름은 **후보 범위**와 **후보 안에서의 선택 기준**을 함께 나타낸다. `allkeys-`는 TTL 유무와 무관하고, `volatile-`은 TTL이 있는 키만 본다.

| 정책 이름의 뒷부분 | 후보 중에서 고르는 기준 |
|---|---|
| `lru` | 가장 오래 사용하지 않은 키 |
| `lfu` | 적게 사용한 키 |
| `lrm` (8.6+) | 가장 오래 변경하지 않은 키. 읽기만 반복해도 우선순위는 유지된다. |
| `random` | 무작위 |
| `ttl` | 남은 TTL이 짧은 키. `volatile-ttl`만 있다. |

LRU(Least Recently Used)는 표본에서 마지막 사용 시점을, LFU(Least Frequently Used)는 사용 빈도를 본다. 표본이 같아도 [[#Q. 자주 읽은 A와 방금 읽은 B 중 어느 키가 남을까?|남는 키]]가 다를 수 있다. `volatile-*`에서 지울 키가 부족하면 쓰기가 실패할 수 있다. 기본 `noeviction`에서는 한도를 넘었을 때 메모리를 늘릴 수 있는 명령을 실행 전에 거부한다. 기존 값은 읽을 수 있다.

#### 더 작은 값으로 덮어쓰는데도 OOM이 나는 이유

메모리 부족(Out Of Memory, OOM)으로 쓰기를 거부하는 시점을 확인해 보자. 메모리 한도는 **Redis 인스턴스 전체**에 적용된다. 연습용 Redis 8.12.2를 따로 띄우고 `large:7`이 없는 상태에서 시작한다.

1. `CONFIG GET maxmemory maxmemory-policy`로 원래 두 값을 기록한다.
2. `INFO memory`의 `used_memory`에 524,288바이트(512 KiB)를 더한다. `CONFIG SET maxmemory N maxmemory-policy noeviction`의 `N`을 계산한 정수로 바꿔 실행한다.
3. 다음 명령으로 1 MiB 값의 끝에 `x`를 쓴 뒤 한 글자로 덮어쓴다. `SETRANGE`는 빈 구간을 0으로 채운다.

```redis
SETRANGE large:7 1048575 x
STRLEN large:7
SET large:7 a
STRLEN large:7
```

1. `SETRANGE` 직전에는 여유가 있어 쓰기가 성공했다. 오프셋 1,048,575에 `x`를 쓰면서 값은 1 MiB가 됐다.
2. 이제 한도를 넘었다. `SET`은 메모리를 늘릴 수 있는 명령이므로 **1바이트로 줄이는 요청도** 실행 전에 `OOM`으로 거부됐다. Redis는 덮어쓴 뒤의 크기를 미리 계산하지 않는다.
3. 두 번의 `STRLEN`은 모두 `1048576`이었다.

`DEL large:7`로 공간을 돌려준 뒤에는 같은 `SET`이 성공했다. 두 명령 사이에 키가 사라지므로 기존 값을 보존해야 한다면 먼저 다른 곳에서 여유를 확보한다. 실습을 마치면 `CONFIG SET`으로 두 설정을 원래 값으로 돌린다.

### 개별 키를 축출 후보에서 제외하기

Redis Open Source 8.12부터 `BLESS SET key NO-EVICT`로 기존 키를 축출 후보에서 뺄 수 있다. **보호해도 TTL은 작동한다.** Redis 8.12.2에서 보호한 `promotion:7`이 만료되자 `GET`은 `nil`을 반환했다. `INFO stats`의 `expired_keys`는 1 늘고 `evicted_keys`는 그대로였다. `blessed_keys`는 1에서 0으로 줄었다.

#### 값을 덮어쓰거나 복원하면 보호가 남을까?

Redis 8.12.2에서 `SET promotion:7 first EX 600`과 `BLESS SET promotion:7 NO-EVICT`를 실행했다. 이어 아래 순서로 값을 바꾸고 매번 `TTL promotion:7`과 `BLESS GET promotion:7`을 조회했다.

| 값 변경 | 남은 TTL | 보호 플래그 |
|---|---|---|
| `SET`에 `KEEPTTL`을 지정 | 약 600초 | `NO-EVICT` |
| 옵션 없이 `SET` | `-1` | `NO-EVICT` |
| `DEL` 후 같은 이름으로 `SET` | `-1` | 없음 |

둘째 행에서는 기존 만료 시각이 사라져 키가 기한 없이 보호된다. 셋째 행에서는 키 자체가 바뀌어 보호도 사라진다. TTL이 `-1`이라는 관측만으로 축출 가능 여부를 알 수 없다.

보호 플래그는 복제·영속화에 반영된다. `DUMP`와 `RESTORE`로 값을 옮길 때는 **대상 키**를 본다. 보호된 `promotion:7`에서 같은 값을 가져와도 새 키에는 보호가 없고 이미 보호된 키에 `RESTORE ... REPLACE`하면 그 키의 보호가 유지됐다.

#### 보호된 키만 남으면 쓰기가 곧바로 실패할까?

Redis 8.12.0에서 축출 후보로 보호된 키만 계속 뽑히면 공간을 확보할 수 없다. 이때 축출 판단에 쓰는 메모리가 `maxmemory`를 넘더라도 초과분이 한도의 25% 이내면 명령을 허용할 수 있다. `noeviction`에는 이 예외가 없다.

Redis는 명령을 실행하기 **전**에 이 조건을 검사한다. 실제 메모리 사용량이 125%에서 멈춘다는 보장은 없다.

`allkeys-lru`에서 보호 키 `promotion:7`만 남기고 축출 판단 메모리가 한도의 약 112%일 때 `SET extra:7 within-bound`는 `OK`를 반환했다. 이어 `GET promotion:7`을 실행하자 `extra:7`이 축출됐다. 새 키는 쓰기에 성공한 직후에도 축출될 수 있다.

`BLESS SCAN 0 NO-EVICT`로 시작해 반환 커서가 `0`일 때까지 보호 키를 찾는다. `OOM`으로 `BLESS SET`이 거부될 때도 `BLESS CLEAR key NO-EVICT`로 보호를 해제할 수 있다.

### maxmemory와 실제 메모리 사용량

`INFO memory`에서 `used_memory - mem_not_counted_for_evict`를 `maxmemory`와 비교한다. 느린 복제본 때문에 할당량이 커져도 축출 계산에서 빠지는 버퍼만 늘었다면 쓰기가 계속될 수 있다.

- Redis 8.12.0은 공유 복제 버퍼에서 `repl-backlog-size`와 블록 관리 비용 추정분을 넘긴 부분, [[영속화 RDB와 AOF#AOF의 기록과 재실행|쓰기 명령을 기록하는 AOF]]의 활성 버퍼와 슬롯 이관 출력 버퍼를 뺀다.
- 이 버퍼도 실제 메모리를 쓴다. 메모리 할당기(allocator)가 보유한 페이지, 프로세스 오버헤드와 영속화 중 쓰기 시 복사(Copy-on-Write, CoW)에도 여유가 필요하다. 물리·컨테이너 한도까지 `maxmemory`를 잡으면 키를 축출하기 전에 운영체제에서 OOM이 날 수 있다.

Redis 8.4의 기본 복제본은 `replica-ignore-maxmemory yes`로 자신의 한도에 맞춰 독자적으로 키를 축출하지 않고 원본이 보낸 제거를 따른다. 원본과 복제본의 버퍼·메모리 사용량이 같다고 가정하지 말고 양쪽 여유를 관측한다.

### 관측 명령

`redis-cli`에서 실행한다. 마지막 줄의 `cache:product:123`은 측정할 키로 바꾼다. 키가 없으면 바이트 수 대신 nil이 돌아온다.

```redis
INFO memory
INFO stats
INFO persistence
MEMORY USAGE cache:product:123 SAMPLES 5
```

| 지표 | 무엇을 비교하나 |
|---|---|
| `used_memory`, `used_memory_rss` | 할당량과 프로세스의 상주 메모리(RSS) |
| `mem_fragmentation_bytes`, `allocator_frag_bytes` | RSS − 할당량, 할당기 단편화 |
| `evicted_keys`, `expired_keys` | 같은 구간의 축출·만료 증가량 |
| `keyspace_hits`, `keyspace_misses` | Redis 키 조회 적중·미스 |
| `current_cow_size`, `current_cow_peak` | 자식의 현재·최대 [[#maxmemory와 실제 메모리 사용량\|CoW]] 메모리 |

Redis는 요청 한 건에서도 **키를 조회한 횟수**로 적중·미스를 센다. Redis 8.12.2에서 [[Redis 자료구조#MGET의 nil 응답과 기존 키의 타입|Hash, 없는 키, 빈 문자열을 한 번에 읽은 예]]를 다시 실행했다. `MGET`은 `[nil, nil, ""]`을 반환했는데 `keyspace_hits`는 2, `keyspace_misses`는 1 늘었다.

Redis는 Hash 키를 찾은 순간 적중으로 센다. 이후 타입을 검사해 문자열이 아니면 `nil`을 보낸다. 이 구간의 키 적중률은 `2 ÷ (2 + 1) ≈ 67%`지만 앱이 받은 문자열은 세 칸 중 하나다. 로컬 캐시가 먼저 응답하면 Redis에는 요청이 오지 않으므로 [[로컬 캐시와 멀티레벨 캐시#Q. L1 적중률이 80%, L2가 50%면 몇 건이 DB까지 가는가?|계층별 적중률의 분모]]도 다르다.

같은 조회 미스라도 제거한 이유는 다를 수 있다. 다른 작업이 없는 Redis 8.12.0에서 두 경우를 나눠 관찰했다.

| 키가 사라진 조건 | `INFO stats`의 변화량 |
|---|---|
| 짧은 TTL이 실제로 지나 값을 읽음 | `expired_keys +1`, `evicted_keys +0` |
| `volatile-random`에서 TTL이 600초인 유일한 축출 후보를 메모리 압력으로 제거 | `expired_keys +0`, `evicted_keys +1` |

두 번째 경우 TTL이 없는 키는 그대로였고 메모리 압력이 계속되자 다음 신규 쓰기는 `OOM`이었다. 운영 지표는 인스턴스 전체 누적값이다. 특정 키가 사라진 이유를 한 번의 `GET`이나 전체 카운터 하나만 보고 확정할 수는 없다. 쓰기 오류를 좁힐 때는 [[#명령 실행 전 거부와 실행 중 실패|명령별 실행과 거부 횟수]]도 함께 본다.

`MEMORY USAGE`는 값의 문자열 길이만이 아니라 키·자료구조의 관리 비용도 포함한다. 중첩 자료구조는 기본적으로 일부 항목을 샘플링해 추정한다. `SAMPLES 0`은 전수 조사하므로 큰 컬렉션에 반복 실행하는 비용을 고려한다.

#### 명령 실행 전 거부와 실행 중 실패

Redis 8.12.0에서 문자열 `tea`를 넣은 키에 `INCR count:7`을 실행하자 정수로 읽을 수 없어 `ERR`가 왔다. 같은 키에서 `noeviction` 상태로 메모리 한도를 현재 사용량보다 낮추고 명령을 다시 보내자 `OOM`이 왔다. 두 경우 모두 `INFO stats`의 `total_error_replies`는 1씩 늘었다.

| `INFO commandstats`의 `cmdstat_incr` 증가량 | 정수 변환 오류 | 메모리 한도 거부 |
|---|---:|---:|
| `calls` | 1 | 0 |
| `failed_calls` | 1 | 0 |
| `rejected_calls` | 0 | 1 |

`calls`는 실행에 도달한 요청을 센다. 이 예의 정수 변환 오류는 실행 중에 발생했고 메모리 한도 초과는 실행 전에 쓰기를 거부했다. 메모리 원인을 확인할 때는 같은 구간의 `INFO errorstats`에서 `errorstat_OOM`의 증가와 클라이언트 응답도 대조한다.

## 실무 관점

- **캐시와 필수 상태를 구분한다.** 재생성 가능한 조회 캐시에는 축출을 허용할 수 있다. 분산 락, 중복 처리 표식, 세션, 큐를 같은 인스턴스에 넣고 `allkeys-*`를 쓰면 아직 유효한 필수 상태가 제거될 수 있다. 장애 영향이 다르면 인스턴스·한도를 나누고 각 유실 허용 범위를 설계한다. 논리 DB 번호를 나누는 것만으로 인스턴스의 메모리 정책이 분리되지는 않는다.
- **noeviction도 오류 경로가 필요하다.** 락·큐 키를 축출하지 않아도 메모리 부족 때 신규 등록이 실패한다. 애플리케이션이 쓰기 오류를 무시하면 락 획득·메시지 보관이 성공했다고 오판한다.
- **조회 미스가 늘면 같은 구간의 원본 DB 조회 수와 지연을 대조한다.** `evicted_keys`가 급증했다면 메모리 한도와 큰 키를, `expired_keys`만 급증했다면 TTL이 같은 시점에 몰렸는지 살핀다. 동시 재적재와 재시도가 DB 부하를 더 키울 수 있다.
- **큰 키부터 원인을 나눈다.** 직렬화 크기, 자료구조 원소 수, 키 수 증가 중 무엇이 메모리를 쓰는지 본다. `MEMORY USAGE` 표본을 업무 키 종류별로 모으면 평균·상위 크기를 비교하기 쉽다.
- **운영 한도는 실측으로 정한다.** 평상시뿐 아니라 full resync, BGSAVE, AOF rewrite, 트래픽 급증 시의 RSS·CoW·버퍼 최대치를 보고 여유를 남긴다. 고정 비율 하나를 모든 인스턴스에 적용하지 않는다.

### WATCH 재시도도 만료·축출의 영향을 받는다

감시한 키가 축출되면 `EXEC`가 중단될 수 있다. Redis 6.0.9부터는 감시 중 만료도 중단 조건이다.

Redis 8.12.0에서 카운터를 `42`로 만들고, `WATCH` → `GET` → `MULTI` → `INCR` → `EXEC`를 각각 같은 연결에서 실행했다. 만료 시각만 바꿨고 감시 중 다른 클라이언트가 같은 키에 쓰지 않았다.

| 키의 상태 | 감시 뒤 `GET` | `EXEC` | 이후 값 |
|---|---:|---|---:|
| TTL 없이 유지 | 42 | `[43]` | 43 |
| `WATCH`와 `EXEC` 사이 만료 | 42 | null | 없음 |
| `WATCH` 전에 이미 만료 | 없음 | `[1]` | 1 |

둘째 행은 감시 도중 키가 만료돼 `INCR`이 실행되지 않았다. 셋째 행은 처음부터 키가 없는 상태를 감시했고 `INCR`이 새 값 1을 만들었다. 중단 뒤에는 새로 `WATCH`하고 현재 값을 읽어, 키가 없는 경우까지 포함해 다시 판단한다.

재시도가 잦으면 키의 수명과 업무 처리 시간, 재시도 예산을 비교한다. `EXEC`가 돌려준 `null`과 [[싱글 스레드 모델과 이벤트 루프#Q. MULTI/EXEC와 Lua에서 실행 중 오류가 나면?|명령 실행 뒤 결과 배열에 담기는 오류]]를 구분한다.

## 심화 Q&A

### Q. TTL을 충분히 짧게 설정했는데 왜 쓰기가 실패하는가?
유입량이 만료·축출 속도보다 크거나, `volatile-*`에서 TTL 없는 키가 대부분이면 적합한 제거 후보가 부족할 수 있다. TTL은 메모리 용량 예약이 아니다. 실제 정책, TTL 누락, 큰 키와 버퍼 사용량을 확인한다.

### Q. Redis 메모리는 줄었는데 RSS가 줄지 않는 것은 누수인가?
해제한 메모리를 allocator가 재사용하려고 보유할 수 있다. `used_memory`와 RSS 차이만으로 누수를 단정하지 말고 `allocator_frag_bytes`, 프로세스 오버헤드와 시간 추세를 본다. 작은 인스턴스는 적은 절대 바이트 차이에도 단편화 비율이 크게 보인다.

### Q. 자주 읽은 A와 방금 읽은 B 중 어느 키가 남을까?
이 실험에서 LRU는 방금 읽은 B를, LFU는 자주 읽은 A를 남겼다. 다음 요청이 A라면 LFU에서, 인기가 B로 옮겨 갔다면 LRU에서 적중한다.

Redis 8.12.2의 빈 실습 서버를 정책마다 따로 띄웠다. 256 KiB 문자열 A와 B를 저장한 뒤 `GETRANGE A 0 0`을 1,000번 실행하고, 2초 뒤 `GETRANGE B 0 0`을 한 번 실행했다. `maxmemory`를 현재 `used_memory`보다 128 KiB 낮추자 키 하나가 축출됐다.

| 정책 | 축출 직전의 차이 | 남은 키 |
|---|---|---|
| `allkeys-lru` | 마지막 조회 후 A는 2초, B는 0초 | B |
| `allkeys-lfu` | `OBJECT FREQ` 값은 A가 20, B가 6 | A |

같은 순서로 두 번 더 실행하자 A의 빈도 값은 17, 20이었다. LFU는 확률적으로 카운터를 올리고 시간이 지나면 줄인다. 과거의 인기와 다음 요청이 얼마나 일치하는지 같은 메모리 예산에서 적중률로 비교한다.

### Q. 락 키에 TTL이 있으면 volatile 정책에서도 안전한가?
TTL이 있는 락 키도 `volatile-*`의 축출 대상이다. 만료 전에 락이 사라지면 다른 작업자가 새 락을 얻어도 이전 작업자는 계속 실행할 수 있다. 인스턴스 분리·쓰기 오류 처리와 함께 [[분산 락#B가 같은 토큰으로 다시 차감하면|펜싱 토큰과 업무 멱등성]]을 검토한다.

### Q. 복제본도 원본과 같은 maxmemory를 설정하면 충분한가?
기본 복제본은 독립 축출을 하지 않으며 복제 버퍼와 자료구조 할당량도 다를 수 있다. 원본의 정상 상태만 보고 복제본 용량을 맞추면 재동기화 때 OOM이 날 수 있다. 승격 이후 적용될 정책까지 포함해 메모리 여유와 오류 처리를 확인한다.

Redis 8.12.0에서 TTL 없는 `profile:7`과 TTL 600초인 `feed:7`을 복제했다. 복제본은 기본 `replica-ignore-maxmemory yes`를 유지했다. 이 노드에 `volatile-random`을 설정하고 메모리 한도를 축출 판단에 쓰는 사용량보다 낮췄다.

| 같은 노드에서 읽은 시점 | `GET feed:7` | `evicted_keys` 증가 |
|---|---|---:|
| 복제본으로 동작 중 | 값 반환 | 0 |
| `REPLICAOF NO ONE`으로 승격 직후 | `nil` | 1 |

승격한 노드에서 `expired_keys`는 늘지 않았고, TTL이 없는 `profile:7`은 남았다. 기존 원본에서도 `feed:7`은 조회됐다. 이 예에서는 승격한 노드가 자기 한도와 정책을 적용하면서 TTL이 남은 `feed:7`을 축출했다.

## 관련 개념
- [TTL과 캐시 무효화 전략](../캐시%20전략/TTL과%20캐시%20무효화%20전략.md)
- [Redis 자료구조](Redis%20자료구조.md)
- [영속화 RDB와 AOF](영속화%20RDB와%20AOF.md)
- [Redis Cluster](Redis%20Cluster.md)
- [캐시 스탬피드](../캐시%20전략/캐시%20스탬피드.md)
- [분산 락](../분산%20캐시%20이슈/분산%20락.md)

## 참고 자료

### 정책과 축출 후보

- [Redis 8.4.10 축출 정책](https://github.com/redis/redis/blob/8.4.10/redis.conf#L1162-L1229) — 기본 `noeviction`, 후보를 뽑는 근사 알고리즘과 `replica-ignore-maxmemory`.
- [Key Eviction](https://redis.io/docs/latest/develop/reference/eviction/) — 축출 판단·제외 버퍼·정책 선택, Redis 8.6 LRM, 8.12 보호 키와 메모리 여유.
- [OBJECT FREQ](https://redis.io/docs/latest/commands/object-freq/) · [OBJECT IDLETIME](https://redis.io/docs/latest/commands/object-idletime/) — LFU의 빈도 카운터와 LRU의 마지막 접근 후 경과 시간.

### 개별 키의 축출 보호

- [BLESS SET](https://redis.io/docs/latest/commands/bless-set/) — Redis 8.12.0의 축출 보호·쓰기 OOM·복제와 영속화·DUMP/RESTORE 경계.
- [SET](https://redis.io/docs/latest/commands/set/) · [BLESS GET](https://redis.io/docs/latest/commands/bless-get/) · [Redis 8.12.2 db.c](https://github.com/redis/redis/blob/8.12.2/src/db.c#L698-L720) — 덮어쓸 때의 TTL과 키 축출 보호 플래그, 플래그 조회.
- [BLESS SCAN](https://redis.io/docs/latest/commands/bless-scan/) · [BLESS CLEAR](https://redis.io/docs/latest/commands/bless-clear/) — Redis 8.12.0에서 현재 DB의 보호 키 순회와 OOM 상태의 보호 해제.

### 메모리와 조회 지표

- [Redis 8.12.0 evict.c](https://github.com/redis/redis/blob/8.12.0/src/evict.c#L329-L374) · [보호 키의 초과 허용 비율](https://github.com/redis/redis/blob/8.12.0/src/evict.c#L39-L42) · [축출 실패 처리](https://github.com/redis/redis/blob/8.12.0/src/evict.c#L813-L818) · [명령 거부 판단](https://github.com/redis/redis/blob/8.12.0/src/server.c#L4948-L4964) — 공유 복제·AOF·슬롯 마이그레이션 버퍼의 제외 범위, 축출 실패 시 보호 키 예외와 명령 실행 전 OOM 판단.
- [INFO](https://redis.io/docs/latest/commands/info/) — 키 조회 적중·미스, allocator·RSS·축출/만료·CoW 지표와 명령별 실행·오류·거부 집계.
- [Redis 8.12.2 MGET](https://github.com/redis/redis/blob/8.12.2/src/t_string.c#L746-L752) — 키 조회 뒤 문자열 타입을 검사하는 순서.
- [MEMORY USAGE](https://redis.io/docs/latest/commands/memory-usage/) — 관리 비용 포함과 `SAMPLES`의 추정·전수 조사.
- [CONFIG GET](https://redis.io/docs/latest/commands/config-get/) · [CONFIG SET](https://redis.io/docs/latest/commands/config-set/) — Redis 7.0부터 여러 설정을 한 번에 조회하거나 변경하는 구문.

### 조건부 실행과 쓰기 거부

- [Redis Transactions: WATCH Explained](https://redis.io/docs/latest/develop/using-commands/transactions/#watch-explained) — 만료·축출 조건과 6.0.9 이전 차이, 실행 오류와 CAS 실패 구분.
- [Redis 8.12.0 트랜잭션 구현](https://github.com/redis/redis/blob/8.12.0/src/multi.c#L127-L159) — `EXEC` 직전 감시 키의 만료 확인과 조건 실패의 null 응답.
- [SETRANGE](https://redis.io/docs/latest/commands/setrange/) · [Redis 8.12.2 SET 플래그](https://github.com/redis/redis/blob/8.12.2/src/commands/set.json#L32-L35) · [명령 실행 전 거부](https://github.com/redis/redis/blob/8.12.2/src/server.c#L4948-L4964) — 오프셋까지 비어 있는 구간의 채움과 `DENYOOM` 명령의 거부 시점.
- [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/#maxmemory-on-replicas) · [REPLICAOF](https://redis.io/docs/latest/commands/replicaof/) — 기본 복제본의 축출 예외, 수동 승격과 기존 데이터 유지.
