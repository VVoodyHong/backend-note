---
category: "캐시/캐시 전략"
tags: ["cache", "ttl", "invalidation", "redis", "consistency"]
aliases: ["Time To Live", "Cache Invalidation"]
updated: 2026-12-20
---

# TTL과 캐시 무효화 전략

## 핵심 정의
TTL(Time To Live)은 캐시 항목의 수명을 정한다. 명시적 무효화(invalidation)는 원본이 바뀔 때 [[#명시적 무효화|캐시 사본을 지우거나 바꾼다]].

0초에 상품 7의 가격 5,000원을 캐시에 넣고 TTL을 600초로 정했다. 30초에 DB에서 5,500원으로 바꿨다. 이전 조회가 옛값을 다시 채우지 않는다면 1초 뒤 어떤 가격이 보일까?

| DB 커밋 뒤 처리 | 31초에 읽은 가격 |
|---|---|
| 따로 지우지 않음 | 캐시에 남은 5,000원 |
| 상품 7의 캐시를 지움 | 캐시 미스 뒤 원본의 5,500원 |

무효화 신호를 놓쳐도 캐시 사본은 정해진 시각에 만료된다. 이 예제의 Cache-Aside에서는 그 뒤 **다음 조회가 올 때** 원본을 읽어 채운다.

## 동작 원리 / 구조

### TTL 기반 만료
- Redis는 `EXPIRE`로 기존 키의 TTL을 정하거나 `SET key value EX seconds`로 값과 TTL을 함께 설정한다. 조회 시 만료를 확인하는 지연 만료(lazy expiration)와 주기적으로 키를 추출해 청소하는 능동 만료(active expiration)를 병행한다.
- Redis 8.4에서 일반 `SET`은 기존 키의 TTL을 제거한다. 값을 바꾸면서 새 TTL을 정하려면 `EX`(초)나 `PX`(밀리초)를 같은 명령에 넣는다. 이미 사라진 키를 되살리지 않고 기존 만료 시각을 유지하려면 `XX KEEPTTL`을 함께 지정한다.
- `INCR`이나 `HSET`은 **키 전체**의 기존 TTL을 유지한다. Redis 7.4부터는 Hash 안의 필드에도 별도 TTL을 둘 수 있다. 필드가 만료되기 전에 `HSET`으로 같은 필드를 덮어쓰면 **그 필드의 TTL**이 사라진다.

Caffeine의 `expireAfterWrite`는 마지막 쓰기, `expireAfterAccess`는 마지막 읽기나 쓰기부터 수명을 센다. 만료된 항목은 조회 결과에서 제외하고 메모리는 유지 관리 작업 때 회수한다. 정리 시점을 앞당기려면 `Scheduler`를 사용할 수 있다.

```java
Cache<String, Integer> prices = Caffeine.newBuilder()
    .expireAfterWrite(Duration.ofMinutes(10))
    .maximumSize(10_000)
    .build();
```

#### Hash 키와 필드의 TTL을 따로 확인하기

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

Redis 8.0부터 `HSETEX`의 `KEEPTTL`로 필드의 기존 만료 시각을 유지할 수 있다. Redis 8.12.2에서 첫 세 줄로 초기 상태를 다시 만든 뒤 네 번째 줄만 아래 명령으로 바꿨다.

```redis
HSETEX product:7 FXX KEEPTTL FIELDS 1 price 5500
```

세 번째 줄을 실행하고 약 1초 뒤에 위 명령을 보내니 `1`이 돌아왔다. 마지막 두 줄도 다시 실행하니 `HTTL`은 59초, `TTL`은 599초였다. `KEEPTTL`은 필드의 만료 시각을 유지하므로 실행 간격만큼 남은 시간이 줄어든다.

`FXX`는 지정한 필드가 모두 있을 때만 쓴다. `name`이 남은 채 `price`만 만료된 뒤 다시 실행하면 다음과 같다.

| 만료 뒤의 갱신 조건 | 응답 | `price`와 `HTTL` |
|---|---:|---|
| 위 명령 그대로 | 0 | 필드 없음, `-2` |
| `FXX`만 생략 | 1 | 5,500원, `-1` |

둘째 행은 **유지할 기한이 없어 필드 TTL 없이 가격을 다시 만든다**. 키 전체는 여전히 처음 정한 시각에 만료된다.

가격 필드에 키보다 긴 TTL을 주면 어떨까? Redis 8.12.2에서 `product:7`의 남은 시간(`PTTL`)은 600ms, 가격 필드만 조회한 `HPTTL product:7 FIELDS 1 price`는 5,000ms였다. 약 800ms 뒤에는 둘 다 `-2`였고 가격도 읽을 수 없었다. **필드가 남을 수 있는 기한은 키의 만료 시각을 넘지 못한다.**

### 조회 응답과 남은 수명

Redis 8.12.0의 새 문자열 키에 `SET product:7 5000 PX 400`을 실행했다. 직후 `TTL`은 0, `PTTL`은 398ms, `GET`은 `5000`이었다. `TTL`이 남은 시간을 초 단위로 반올림하기 때문이다. 기한 뒤에는 `TTL`·`PTTL`이 `-2`, `GET`은 `nil`이었다.

기한이 지나도 [[#만료 알림을 업무 타이머로 사용할 때의 경계|만료 알림은 늦게 올 수 있다]]. 저장소가 바뀌면 [[NoSQL 데이터 모델 비교#Q. DynamoDB의 TTL이 지나면 키가 비어 있을까?|DynamoDB의 삭제 전 조회]]처럼 읽기 결과도 달라진다.

같은 키에 `5000`을 800ms 동안 저장하고 즉시 `GET` 또는 `GETEX product:7 EX 5`로 읽는 두 경우를 비교했다. 첫 응답은 모두 `5000`이었고 850ms 뒤에는 `GETEX`로 수명을 다시 설정한 경우에만 `5000`이 남았다. 문자열을 읽을 때마다 유휴 시간을 새로 세려면 `GETEX`로 TTL을 다시 설정한다. 상품 사본의 최대 나이를 고정하려면 만료 시각을 유지하는 `GET`을 사용한다.

#### 임시 키에서 교체할 때 따라오는 만료 시각

Redis 8.12.0에서 `product:7`에 5,000원을 600초로 저장하고, 새 가격 5,500원은 임시 키 `product:7:next`에 넣었다. `RENAME product:7:next product:7`을 실행하자 두 경우 모두 5,500원이 조회됐다. 만료 시각은 임시 키를 어떻게 저장했는지에 따라 달랐다.

| 임시 키의 수명 | 교체 뒤 `PEXPIRETIME product:7` |
|---|---|
| TTL 없이 저장 | `-1` · 만료 없음 |
| `EX 30`으로 저장 | 임시 키에 기록됐던 만료 시각과 동일 |

교체 후 만료 시각은 임시 키에서 그대로 옮겨온다. 값을 미리 만들어 두면 `RENAME` 전에 기다린 시간도 수명에 포함된다.

위 키 이름은 단일 서버에서 사용했다. Redis Cluster 8.12.2에서 `product:7:next`는 슬롯 233, `product:7`은 슬롯 8390이어서 교체 요청이 `CROSSSLOT`으로 실패했다. 기존 가격은 5,000원, 임시 키에는 5,500원이 그대로 남았다.

처음부터 `product:{7}:next`와 `product:{7}`로 저장하자 둘 다 슬롯 1716에 들어갔다. 같은 교체를 실행한 직후 새 가격은 5,500원, TTL은 임시 키에 지정한 30초였다. [[Redis Cluster#같은 노드와 같은 슬롯의 차이|여러 키를 한 명령으로 처리할 수 있는 조건]]

### 값을 내보냈다가 가져올 때 만료 시각은 어떻게 될까?

`DUMP`는 키에 든 값을 직렬화한다. 원래 만료 시각은 `PEXPIRETIME`으로 따로 읽는다. Redis 8.12.0에서 `product:7`에 5,000원을 1,200ms 동안 저장한 뒤 값과 만료 시각을 읽었다. 원본이 만료된 뒤 같은 바이트를 세 새 키에 `RESTORE`했다.

| `RESTORE`에 넘긴 TTL | 가져온 값 | 가져온 키의 만료 |
|---|---|---|
| `0` | `5000` | 만료 없음 |
| `1200` | `5000` | 가져온 시점에서 1,200ms 뒤 |
| 원래 만료 시각 + `ABSTTL` | `nil` | 이미 기한이 지나 키 없음 |

세 명령 모두 `OK`를 반환했다. 원본이 만료되기 전에 `ABSTTL`로 가져온 키는 원본과 같은 시각에 만료됐다. 복원 뒤 `GET`과 `PEXPIRETIME`으로 값과 기한을 함께 확인한다.

**값과 기한을 따로 읽는 동안 상품이 바뀌면?** Redis 8.12.2에서 5,000원을 60초로 저장했다. A가 가격과 만료 시각을 읽고 약 1초 뒤 `RESTORE ... ABSTTL`로 복원했다. B는 가격을 5,500원으로 바꾸면서 TTL을 600초로 바꿨다.

- A의 `DUMP`와 `PEXPIRETIME` 사이에 B가 썼다면 **옛 가격 5,000원에 새 만료 시각**이 붙었다. 약 599초가 남았다.
- A가 `DUMP`와 `PEXPIRETIME`을 `MULTI`와 `EXEC`로 묶어 B보다 먼저 읽었다면 같은 5,000원에 약 59초가 남았다.

### 기존 만료 시각을 늦추는 조건

`EXPIRE seat:7 120 GT`는 **새 만료 시각이 기존 만료 시각보다 늦을 때만** 적용한다. Redis는 TTL이 없는 기존 키를 비교할 때 수명이 무한한 것으로 취급한다. 방금 `SET seat:7 open`으로 만든 키에 바로 실행하면 응답은 0이고 `TTL seat:7`은 여전히 −1이다.

이 상태에서 `SET seat:7 closed NX`는 키가 이미 있어 `nil`을 반환한다. 반면 `EXPIRE seat:7 120 NX`는 **키에 만료 시각이 없어** 성공한다. `NX`가 확인하는 대상이 다르다.

곧바로 `EXPIRE seat:7 240 GT`를 실행하면 1을 반환하고 수명이 연장된다. 이어서 180초로 바꾸려는 `GT` 호출은 만료 시각을 앞당기므로 0을 반환한다.

**같은 유효 기간을 다시 지정해도 만료가 늦어질까?** Redis 8.12.2에서 `seat:7`에 6초 TTL을 주고 약 0.6초 뒤 `EXPIRE seat:7 6 GT`를 보냈다. 응답은 1이었고 `PEXPIRETIME`으로 확인한 만료 시각이 608ms 늦어졌다. 남은 시간이 이미 6초보다 짧아서다.

재시도해도 예약 종료 시각이 그대로여야 한다면 처음에 정한 절대 시각을 사용한다. `PEXPIREAT seat:7 <만료 시각> GT`에 같은 유닉스 시각(밀리초)을 두 번 보냈다. 기존 기한을 늦춘 첫 응답은 1, 같은 기한을 다시 보낸 두 번째 응답은 0이었다.

### Redis Set 멤버에 따로 설정하는 TTL

Redis Open Source 8.12부터 `SEXPIRE`로 Set 멤버마다 수명을 정하고 `STTL`로 남은 시간을 확인할 수 있다. 기존 멤버를 `SADD`해도 TTL은 유지된다. 그 멤버의 기한을 연장하려면 만료 시각을 갱신한다.

Redis 8.12.0의 단독 테스트에서 주기적인 만료 정리를 멈추고 `holds:7`에 좌석 A와 B를 넣었다. `SEXPIRE holds:7 1 MEMBERS 1 A`로 A에만 1초 TTL을 줬다. 1초가 지난 뒤 같은 키에서 아래 명령을 순서대로 실행했다.

| 조회 순서 | 반환값 |
|---|---:|
| `SCARD holds:7` | 2 |
| `SISMEMBER holds:7 A` | 0 |
| `SCARD holds:7` | 1 |
| `SISMEMBER holds:7 B` | 1 |

첫 집계에는 아직 저장소에 남은 A가 포함됐다. A를 직접 조회하자 만료된 A가 제거됐고 두 번째 집계는 B만 셌다. 유효 예약 수로 새 예약을 허용할 때는 아직 정리되지 않은 멤버까지 셀 수 있는 `SCARD`의 값을 그대로 쓰지 않는다.

### 명시적 무효화
데이터 변경 이벤트(쓰기, 삭제)에 맞춰 캐시 키를 직접 삭제하거나 갱신한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 25
---
flowchart TB
    accTitle: 상품 7의 변경이 단건 캐시와 목록·로컬 캐시에 전파되는 경로
    accDescr: 가격 변경을 커밋하면 공유 캐시의 product:7 키와 상품 7을 포함하는 목록 키를 찾아 무효화한다. 로컬 사본이 있으면 무효화 이벤트를 발행한다. 이벤트를 받은 앱이 자기 사본을 지운다.
    A["상품 7 가격 변경 커밋"] --> B["product:7과 목록 키 확인"]
    B --> E["공유 캐시에서 무효화"]
    E -->|로컬 사본이 있으면| F["인스턴스에 이벤트 전달"]
    F --> G["수신한 앱이 로컬 사본 삭제"]
```

- 상품 7의 단건 키 `product:7`만 지우면 목록 키 `category:books`에는 여전히 5,000원이 남을 수 있다. 상품이 어느 목록과 집계에 들어가는지 함께 기록한다.
- 키 이름에 공통 패턴이 있으면 `SCAN`으로 찾아 나누어 지울 수 있다. 단건 키와 목록 키처럼 이름이 다르면 관련 키를 별도 Set에 등록해 범위를 좁힐 수 있다.
- 로컬 캐시가 있으면 각 앱이 무효화를 받아야 한다. Redis Pub/Sub은 구독이 끊기면 알림을 놓친다. Kafka의 같은 일반 그룹에서 `subscribe()`를 쓰면 [[Pub-Sub와 Point-to-Point#같은 주문을 한 명 또는 두 명이 받는 조건|파티션마다 한 명만 받으므로]] 독립 구독이나 별도 전파 경로를 검토한다.

### TTL Jitter (분산 지터)
같은 시각에 적재한 키가 한꺼번에 만료되지 않도록 TTL에 작은 무작위 차이인 지터(jitter)를 준다. **상품 사본의 최대 수명이 600초**라면 난수를 어느 쪽으로 더하거나 빼야 할까?

Java에서 저장할 키마다 아래 값을 새로 구한다. `nextLong(60)`은 0부터 59까지의 정수 중 하나를 반환한다.

```java
long jitter = ThreadLocalRandom.current().nextLong(60);
long ttlSeconds = 600L - jitter;
```

| 계산 | 최소 수명 | 최대 수명 |
|---|---:|---:|
| 600초에서 뺌 | 541초 | 600초 |
| 600초에 더함 | 600초 | 659초 |

첫 계산으로 구한 `ttlSeconds`를 Redis `SET`의 `EX` 인자로 쓴다. 두 번째 계산은 600초를 최소 수명으로 잡을 때 쓸 수 있다.

### 만료 알림을 업무 타이머로 사용할 때의 경계

Redis의 키 공간 알림(keyspace notification)에서 `expired`는 조회나 주기적인 만료 작업이 만료 키를 실제로 제거할 때 발생한다. 조회가 드문 키나 만료 키가 많은 환경에서는 알림이 늦어질 수 있다. `PEXPIRE key -1`로 기존 키를 즉시 삭제하면 `del`이 발생한다.

Redis 8.12.0의 단독 실험 인스턴스에서는 주기적인 만료 정리를 끄고 `product:7`에 앞과 같이 400ms TTL을 설정했다. 키를 조회하지 않은 상태에서 서버의 `TIME`이 미리 기록한 `PEXPIRETIME`을 지나도 `DBSIZE`는 1이었고 구독자는 `expired`를 받지 않았다. 그 뒤 첫 `GET`은 `nil`을 반환했다. 구독자에게 같은 키의 `expired`가 도착했고 `DBSIZE`는 0이었다.

Redis 8.12.0에서 `HGET`이나 `SISMEMBER`가 만료된 필드·멤버를 제거하고 같은 키에 다른 항목이 남으면 `hexpired` 또는 `sexpired`가 발생한다. 조회로 마지막 항목이 제거되면 빈 키의 `del`만 발생한다. 주기적인 만료 작업이 마지막 항목을 제거할 때는 해당 `hexpired` 또는 `sexpired`와 키의 `del`이 함께 발생한다.

Pub/Sub 연결이 끊긴 동안에는 알림을 놓칠 수 있다. Redis Cluster의 각 노드는 자기 키의 알림을 발행한다. 전체 키의 이벤트를 받으려면 모든 노드에서 구독해야 한다.

**알림을 놓치지 않아도 같은 키에 새 값이 있을 수 있다.** Redis 8.12.2의 연습용 서버에서 기본적으로 꺼져 있는 알림을 `notify-keyspace-events Ex`로 켜고 DB 0의 `__keyevent@0__:expired` 채널을 구독했다. 5,000원을 담은 키가 만료되자 다른 요청이 `SET product:7 5500 EX 600`을 실행했다.

구독자가 나중에 읽은 알림에는 키 이름 `product:7`만 있었다. 이때 `DEL product:7`을 보내자 새 가격 5,500원이 지워졌다.

예약 만료나 주문 취소에는 DB에 기한과 현재 상태를 남긴다. 알림을 받으면 바로 확인하고 놓친 건은 주기적으로 찾는다. 두 경로 모두 기한이 지났고 아직 처리하지 않은 예약만 갱신한다.

## 실무 관점
- 통계 집계처럼 다음 갱신까지 구값을 보여도 되는 화면은 TTL만으로 운영할 수 있다. 내 정보를 수정한 직후에는 캐시를 지워도 [[캐시와 DB 정합성#대표적인 정합성 붕괴 시나리오 (Cache-Aside)|먼저 시작한 조회가 옛값을 다시 채울 수 있다]]. 방금 쓴 값이 필요하면 커밋한 원본에서 읽는 경로를 마련한다.
- 변경 직후 단건 조회만 최신이면 같은 상품이 들어간 목록·집계와 인스턴스별 로컬 사본을 확인한다.
- 여러 키의 만료가 겹치면 지터로 분산한다. 배포 직후나 만료 전에 미리 채운다면 [[캐시 워밍 전략#워밍 도중 트래픽이 들어오면|워밍과 요청이 겹칠 때]] 원본이 감당할 속도를 확인한다.
- TTL과 별도로 Caffeine의 `maximumSize`와 Redis의 `maxmemory-policy`도 확인한다. [[Redis 메모리와 축출 정책#정책의 대상과 실패 방식|축출 후보]]는 TTL이 남아도 제거될 수 있다.

## 심화 Q&A

### Q. 읽지 않는 키는 TTL 뒤에 누가 지울까?
읽지 않는 키는 Redis가 주기적으로 검사하는 **능동 만료**로 정리한다. 조회할 때마다 기한을 확인하는 지연 만료만으로는 이런 키가 계속 메모리에 남을 수 있다. [[#만료 알림을 업무 타이머로 사용할 때의 경계|능동 만료를 끈 실험]]에서는 TTL이 지나도 키가 한 개 남았다가 첫 `GET`이 `nil`을 반환할 때 사라졌다.

### Q. 캐시 무효화와 DB 트랜잭션 커밋 시점을 어떻게 맞춰야 하는가?
DB 커밋이 성공한 뒤에 무효화를 요청한다. 먼저 키를 지우면 [[캐시와 DB 정합성#트랜잭션 커밋 이전 무효화 문제|다른 요청이 이전 값을 다시 채울 수 있다]]. [[Cache-Aside와 Write-Through-Behind#Cache-Aside (Lazy Loading)|커밋 뒤 삭제가 실패했다면]] 가격 변경은 이미 끝났으므로 삭제를 재시도할 기록이 필요하다.

### Q. 키를 검색해서 지우면 어떤 문제가 생길까?
해시 태그가 없는 `KEYS user:123:*`는 한 명령에서 해당 노드의 키 전체를 탐색한다. `SCAN`으로 나누면 한 번에 점유하는 시간을 줄일 수 있지만, 검색과 삭제 사이에는 다른 요청이 같은 이름에 새 값을 쓸 수 있다. Redis 8.12에서 두 클라이언트로 그 순서를 비교했다.

| 순서 | 키 이름으로 삭제 | 세대별 키 사용 |
|---|---|---|
| 무효화 시작 | 지울 이름을 찾음 | 세대를 7에서 8로 변경 |
| 다른 요청의 저장 | 같은 키에 `v2` | 8번 키에 `v2` |
| 늦게 끝난 작업 | 앞서 찾은 이름으로 삭제 | 조회를 시작할 때 정한 7번 키에 `v1` 저장 |
| 다음 조회 | 미스. `v2`도 삭제됨 | 8번 키의 `v2` |

세대별 키를 쓸 때는 적재를 시작한 세대로 끝까지 쓴다. 이전 세대인 7번 키는 TTL로 회수한다.

검색이 필요한 설계라면 별도 Set에 관련 키를 등록해 범위를 줄일 수도 있다. Redis Cluster 8.0 이상은 `{user:123}:*`처럼 고정 해시 태그 앞과 안에 와일드카드나 이스케이프가 없으면 해당 슬롯만 탐색한다. 이 최적화도 조회와 삭제를 하나의 연산으로 묶어 주지는 않는다.

### Q. 만료 시각을 흩어도 상품 하나에 요청이 몰린다면?
지터는 여러 키의 만료 시각을 분산한다. 한 키에서 이미 100건의 미스가 났다면 [[캐시 스탬피드#동작 원리 / 구조|적재 결과를 공유하는 범위]]에 따라 DB 조회 횟수가 달라진다. 재시도 없이 동시에 들어온 요청을 모두 합치면 한 번, JVM 네 곳에서 각각 합치면 최대 네 번 조회한다. 이전 값을 잠시 보여 줄 수 있다면 갱신을 기다리는 요청도 줄일 수 있다.

### Q. Caffeine에서 조회가 만료 시각을 늦출까?
`expireAfterAccess`는 일반 조회나 쓰기 뒤 **사용하지 않은 시간**을 재므로 조회하면 만료가 늦춰진다. `expireAfterWrite`는 **마지막으로 쓴 시각**을 기준으로 삼아 조회해도 만료 시각이 그대로다.

Caffeine 3.2.4와 3.3.1에서 TTL을 5초로 두고 0초에 `v1`을 넣었다. 4초에 `getIfPresent`로 조회하거나 `policy().getIfPresentQuietly`로 상태만 확인한 뒤, 6초에 값을 읽었다.

| 만료 기준과 4초의 확인 방법 | 6초에 보이는 값 |
|---|---|
| 쓰기 기준 · 일반 조회 | 없음. 쓰고 6초가 지났다. |
| 접근 기준 · 일반 조회 | `v1`. 마지막 조회 후 2초다. |
| 접근 기준 · 조용한 확인 | 없음. 접근 시각은 0초 그대로다. |

점검 코드가 일반 조회를 반복하면 실제 사용자가 찾지 않는 키도 살아남을 수 있다. 반대로 쓰기 기준 만료는 이미 오래된 원본을 다시 적재하는 경우까지 판별하지 않는다. DB 변경 이후 허용할 지연은 별도의 무효화·버전 계약으로 정한다.

## 관련 개념
- [Cache-Aside와 Write-Through-Behind](Cache-Aside와%20Write-Through-Behind.md)
- [캐시 스탬피드](캐시%20스탬피드.md)
- [캐시와 DB 정합성](../분산%20캐시%20이슈/캐시와%20DB%20정합성.md)
- [Redis 메모리와 축출 정책](../Redis/Redis%20메모리와%20축출%20정책.md)

## 참고 자료

### 키 수명과 조회

- [SET](https://redis.io/docs/latest/commands/set/) — Redis 8.4의 EX/PX·KEEPTTL, XX의 존재 조건과 일반 SET의 TTL 제거.
- [EXPIRE](https://redis.io/docs/latest/commands/expire/) — 키 TTL, 조건부 갱신과 만료가 없는 기존 키의 비교.
- [PTTL](https://redis.io/docs/latest/commands/pttl/) · [Redis 8.12.0 만료 조회 구현](https://github.com/redis/redis/blob/8.12.0/src/expire.c#L884-L902) — 밀리초 단위와 초 단위 반올림, 없는 키의 `-2`.
- [GETEX](https://redis.io/docs/latest/commands/getex/) — Redis 6.2+ 문자열 조회와 EX/PX 만료 재설정.
- [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/) — Redis 8.12.2에서 `MULTI`·`EXEC`로 묶은 명령 사이에 다른 클라이언트의 쓰기가 끼어들지 않는 조건.

### 만료 시각의 복원과 연장

- [Redis DUMP](https://redis.io/docs/latest/commands/dump/) · [RESTORE](https://redis.io/docs/latest/commands/restore/) · [8.12.0의 이미 만료된 복원 요청](https://github.com/redis/redis/blob/8.12.0/src/cluster.c#L325-L338) — 직렬화 범위, 상대·절대 만료와 복원 결과.
- [PEXPIREAT](https://redis.io/docs/latest/commands/pexpireat/) — 절대 만료 시각의 밀리초 단위와 `GT` 조건.
- [PEXPIRETIME](https://redis.io/docs/latest/commands/pexpiretime/) · [Redis 8.12.0 키 이름 변경](https://github.com/redis/redis/blob/8.12.0/src/keymeta.c#L207-L216) — 절대 만료 시각 조회와 이름 변경 시 만료 메타데이터 이동.

### Hash 필드와 Set 멤버

- [HTTL](https://redis.io/docs/latest/commands/httl/) — Redis 7.4부터 필드별 남은 시간과 TTL 없는 필드의 반환값.
- [HEXPIRE](https://redis.io/docs/latest/commands/hexpire/) — Redis 7.4+ Hash 필드 TTL과 덮어쓰기 시 해당 필드 만료 제거.
- [HSETEX](https://redis.io/docs/latest/commands/hsetex/) — Redis 8.0+의 필드 갱신, `FXX` 존재 조건과 `KEEPTTL`의 필드 만료 시각 유지.
- [HPTTL](https://redis.io/docs/latest/commands/hpttl/) · [RENAME](https://redis.io/docs/latest/commands/rename/) — 밀리초 단위의 필드 TTL과 키가 사라진 경우의 응답, 임시 키로 기존 키를 교체하는 명령.
- [SEXPIRE](https://redis.io/docs/latest/commands/sexpire/) — Redis 8.12.0의 Set 멤버 TTL과 `SADD`·`SCARD` 동작.

### 만료 알림과 실제 삭제

- [Redis 알림 종류](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/#type-of-events) · [만료 알림 시점](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/#timing-of-expired-events) — 키 이벤트의 본문과 설정, 만료 시각과 키 제거 알림의 차이, 즉시 삭제 알림, Pub/Sub 연결 중단·노드별 범위와 Redis 8.12 Set 멤버 알림.
- [Redis 8.12.0 Set 만료 구현](https://github.com/redis/redis/blob/8.12.0/src/t_set.c#L838-L855) · [주기적 원소 만료](https://github.com/redis/redis/blob/8.12.0/src/t_set.c#L948-L961) — 조회 중 원소가 만료될 때 `sexpired`·`del`이 달라지는 조건과 주기적 정리.
- [Redis 8.12.0 Hash 만료 구현](https://github.com/redis/redis/blob/8.12.0/src/t_hash.c#L2185-L2202) · [주기적 필드 만료](https://github.com/redis/redis/blob/8.12.0/src/t_hash.c#L4008-L4027) — 조회 중 필드가 만료될 때 `hexpired`·`del`이 달라지는 조건과 주기적 정리.
- [Redis 8.10.5의 알림 발행](https://github.com/redis/redis/blob/8.10.5/src/notify.c#L149-L188) · [키 단위 호출](https://github.com/redis/redis/blob/8.10.5/src/notify.c#L275-L278) — `notifyKeyspaceEvent`의 로컬 Pub/Sub 발행 경로.

### 키 검색과 메모리 축출

- [Redis Cluster 사양](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/#glob-style-patterns) — 8.0부터 패턴으로 단일 슬롯을 판단하는 조건.
- [SCAN](https://redis.io/docs/latest/commands/scan/) — 점진 순회·변경 중 보장 범위.
- [Key Eviction](https://redis.io/docs/latest/develop/reference/eviction/) — maxmemory-policy와 TTL의 차이.

### 만료 시각 분산과 로컬 캐시

- [Java 25 ThreadLocalRandom](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadLocalRandom.html#nextLong(long)) — `nextLong(bound)`의 0 이상, 상한 미만 범위.
- [Caffeine Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction) — Caffeine 공식 wiki: write/access 만료와 maintenance/Scheduler.
- [Caffeine 3.3.1 Policy](https://github.com/ben-manes/caffeine/blob/v3.3.1/caffeine/src/main/java/com/github/benmanes/caffeine/cache/Policy.java#L53-L64) — 상태 점검 시 적중 통계·접근 만료 시각·비동기 갱신을 바꾸지 않는 조회.
