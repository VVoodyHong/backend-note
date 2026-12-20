---
category: "캐시/분산 캐시 이슈"
tags: ["cache", "consistency", "redis", "cache-aside", "event-driven", "캐시일관성"]
updated: 2026-12-20
---

# 캐시와 DB 정합성

## 핵심 정의
DB에서 상품 7의 가격을 100원에서 80원으로 내렸는데 화면에 여전히 100원이 보인다. 캐시와 DB의 정합성(consistency)을 따질 때는 **누가 옛값(stale data)을 볼 수 있고 언제 새 값을 읽게 되는지** 확인한다.

비동기로 캐시를 지우면 DB 커밋 뒤에도 이전 가격이 보이는 시간이 생긴다. 강한 일관성(strong consistency)이 필요하면 쓰기뿐 아니라 [[#대표적인 정합성 붕괴 시나리오 (Cache-Aside)|진행 중인 조회]]까지 살핀다. 구매를 승인할 때 원본 DB에서 조건을 검사하거나, 오래된 조회 결과를 캐시에 넣지 못하도록 버전을 확인할 수 있다.

## 동작 원리 / 구조

### 대표 패턴 비교

| 패턴 | 원본 DB와 캐시가 달라질 수 있는 지점 |
|---|---|
| Cache-Aside | DB 커밋 후 캐시를 지우기까지 이전 값이 남는다. 삭제 뒤에도 진행 중인 읽기가 구값을 다시 채울 수 있다. |
| Write-Through | 쓰기 경로가 캐시와 DB의 반영을 기다린다. 한쪽만 반영한 뒤 실패했을 때 복구 방법과 별도 DB 쓰기 경로를 확인한다. |
| Write-Behind | 캐시·큐가 승인한 쓰기가 아직 DB에 없을 수 있다. 복구할 기록이 사라지면 그 쓰기는 유실될 수 있다. |
| Read-Through | 미스 때 캐시 계층이 DB를 조회해 적재한다. 동시 쓰기와의 정합성은 별도 쓰기·무효화 정책에서 결정한다. |

먼저 조회가 겹치지 않는 Cache-Aside 쓰기 경로를 보자. 앱은 DB 커밋을 확인한 뒤 Redis 키를 지운다.

```mermaid
sequenceDiagram
    accTitle: 상품 변경 커밋 뒤 캐시 항목을 지우는 쓰기 경로
    accDescr: 애플리케이션이 DB를 갱신하고 커밋 성공을 확인한 다음 Redis의 캐시 키를 삭제한다. 이때 진행 중인 조회가 없으면 다음 읽기에서 새 값을 채운다.
    participant App
    participant Cache as Redis
    participant DB

    App->>DB: 상품 7을 80원으로 변경·커밋
    DB-->>App: 커밋 완료
    App->>Cache: DEL price:7
    Note over App,Cache: 다음 조회에서 80원 적재
```

### 두 요청이 바꾼 가격이 캐시에 역순으로 도착하면
DB에 A의 80원, B의 60원이 차례로 커밋됐다. 캐시에서는 B가 먼저 60원을 쓰고 늦게 도착한 A가 80원으로 덮어쓸 수 있다. 두 요청이 가격을 직접 쓰지 않고 키를 지우면 이 경로로 80원이 남는 일은 막는다. 진행 중인 조회도 살펴보자.

### 대표적인 정합성 붕괴 시나리오 (Cache-Aside)
`price:7`이 비어 있어 조회자가 DB에서 100원을 읽었다. 그사이 갱신자가 80원을 커밋한 뒤 `DEL price:7`을 보냈다. 늦은 조회자가 옛값을 다시 넣을까 봐 일정 시간 뒤에 한 번 더 지우는 방식을 지연 이중 삭제(delayed double delete)라고 한다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 24
    boxMargin: 5
    noteMargin: 7
---
sequenceDiagram
    accTitle: 이전 가격을 다시 저장하는 시점에 따른 이중 삭제의 결과
    accDescr: 조회자는 price:7이 비어 있어 DB에서 상품 7의 가격 100원을 읽는다. 갱신자가 DB에 80원을 커밋하고 price:7 삭제를 요청해도 아직 키가 없다. 조회자가 100원을 먼저 적재하면 두 번째 삭제 뒤 키가 비고, 두 번째 삭제가 먼저 적용되면 늦게 적재한 100원이 키에 남는다. 두 경우 모두 DB는 80원이다.
    participant R as 조회자
    participant W as 갱신자
    participant DB as DB
    participant C as 캐시
    R->>DB: 미스 뒤 상품 7 조회
    DB-->>R: 100원
    W->>DB: 80원 커밋
    W->>C: 1차 삭제 · 0건
    alt 적재 먼저
        R->>C: 100원 적재
        W->>C: 2차 삭제 · 1건
        Note over C: 키 없음
    else 2차 삭제 먼저
        W->>C: 2차 삭제 · 0건
        R->>C: 100원 적재
        Note over C: 100원 남음
    end
```

### 트랜잭션 커밋 이전 무효화 문제
다른 요청이 빈 캐시를 보고 DB에서 아직 100원을 읽을 때가 문제다. 그 요청이 100원을 다시 채우고 갱신자가 80원을 커밋하면 캐시와 DB가 달라진다. 갱신을 롤백한다면 다시 넣은 100원은 DB와 일치하지만, 이미 실행한 키 삭제 자체가 롤백되는 것은 아니다.

Spring에서는 [[Cache-Aside와 Write-Through-Behind#커밋 뒤에 캐시를 지우는 콜백|커밋 뒤 삭제할 콜백]]을 등록하거나 `@TransactionalEventListener`의 `phase`를 `AFTER_COMMIT`으로 정한다. 커밋 직후 프로세스가 종료돼도 무효화를 이어가려면 [[트랜잭셔널 아웃박스#주문과 함께 커밋할 아웃박스 행|발행할 기록을 DB 변경과 함께 커밋]]한다.

**트랜잭션 연동 캐시도 메서드에 따라 반영 시점이 다르다.** Spring Framework 7.1.1에서 `ConcurrentMapCache`를 `TransactionAwareCacheDecorator`로 감쌌다. H2 2.5.252의 JDBC 트랜잭션 안에서 상품 7의 가격을 100에서 80으로 바꾸고 아래 연산을 각각 실행한 뒤 **트랜잭션 전체를 롤백**했다. DB의 최종 가격은 모두 100이다.

| 캐시 연산 | 호출 직후 | DB 롤백 후 |
|---|---|---|
| 기존 100에 `put(7, 80)` | 100 | 100 |
| 빈 키에 `get(7, loader)` | 80 | 80 |
| 기존 100에 `evict(7)` | 100 | 100 |
| 기존 100에 `evictIfPresent(7)` | 미스 | 미스 |

로더는 **같은 트랜잭션**에서 DB 가격을 읽어 즉시 적재했다. 그래서 롤백된 가격 80이 캐시에 남았다. `put`·`evict`·`clear`는 커밋 성공 뒤 실행하지만 `get(key, loader)`와 `putIfAbsent`는 대상 캐시에 즉시 위임한다.

`@CacheEvict(beforeInvocation = true)`는 이 데코레이터에서도 `evictIfPresent`로 즉시 삭제한다. `allEntries = true`까지 지정하면 `invalidate`를 호출한다.

`beforeInvocation`을 기본값으로 두면 메서드가 정상 반환할 때 무효화를 요청한다. [[Spring Cache 추상화#DB 롤백 뒤 캐시에는 어떤 가격이 남는가?|외부 트랜잭션의 커밋까지 제거를 미루는지]] 확인한다. 삭제를 호출해도 값이 그대로라면 [[Spring Cache 추상화#책 7번을 지웠는데 이전 값이 다시 보인다면|조회와 삭제의 키 타입]]도 대조한다.

#### 저장점까지만 롤백하면 캐시에는 얼마가 남을까?

표의 첫 행처럼 DB와 캐시 모두 100원으로 시작했다. `DataSourceTransactionManager`로 바깥 트랜잭션을 열었다. 안쪽 `NESTED`에서 가격을 80원으로 바꾸고 `put(7, 80)`을 호출했다. 안쪽만 롤백하자 DB와 캐시는 모두 100원이었다. **바깥이 커밋하자 캐시만 80원이 됐다.**

[[트랜잭션 전파와 격리#전파 옵션|JDBC 저장점]]으로 돌아가면 DB 변경은 취소되지만 데코레이터가 바깥에 등록한 `afterCommit()`은 남는다. 바깥까지 롤백하거나 안쪽을 독립된 `REQUIRES_NEW`로 바꿔 롤백하면 캐시도 100원으로 남았다.

## 실무 관점
- TTL은 캐시에 적재한 **사본의 수명**을 제한한다. 만료 뒤 지연 복제본에서 다시 읽어 채우거나 기존 TTL을 반복 연장하면, DB 커밋부터 잰 구값 노출 시간이 TTL을 넘을 수 있다.
- [[Cache-Aside와 Write-Through-Behind#쓰기 실패를 복구할 주체|쓰기 실패를 복구할 주체]]를 정한다. 비동기 반영이라면 승인한 쓰기를 복구할 기록도 남긴다.
- PostgreSQL 19와 Redis 8.12.2에서 위 이중 삭제의 첫 `DEL`은 두 경우 모두 0건이었다. 비어 있던 키를 삭제해도 **진행 중인 적재는 취소되지 않는다**. 두 번째 `DEL`이 너무 늦으면 이미 채운 새 가격까지 지울 수 있다.
- **DB 커밋 뒤 캐시 삭제 결과만 불확실하다면** [[멱등성과 메시지 순서 보장#결제 합계는 커밋했지만 캐시를 지우기 전에 멈추면|결제를 다시 더하지 않고 삭제만 재시도]]할 수 있게 이벤트를 남긴다. 무효화나 만료 전까지는 옛값이 보일 수 있다.
- **적재 횟수와 적재한 값은 따로 본다.** [[캐시 스탬피드#동작 원리 / 구조|동시 미스 100건]]을 한 번의 조회로 합쳐도 그 조회가 100원을 읽었다면 100원이 퍼진다.
- DB 커밋부터 계층별 삭제까지의 지연과 삭제 실패율을 잰다. 재적재는 삭제 후 첫 조회가 오기까지 기다린 시간과 실제 원본 조회·적재 시간을 나눠 본다. [[#Q. 공유 캐시를 지워도 한 앱만 옛값을 반환한다면?|주문 42의 공유 캐시 미스와 로컬 적중]]

## 심화 Q&A

### Q. 캐시에 가격을 직접 갱신하려면 어떤 순서를 비교할까?
DB 커밋 순서가 A → B일 때 캐시에 먼저 도착한 B의 60원을 지키려면 A의 80원이 더 오래된 값임을 알아야 한다. DB 커밋 순서를 나타내는 버전을 두고 캐시가 비교와 저장을 한 번에 수행하도록 한다. 키를 지울 수 있다면 [[#Q. 캐시 값에 버전만 붙이면 오래된 재적재를 모두 막을 수 있는가?|비교할 버전이 사라진 경우]]도 점검한다.

### Q. 쓰기 요청이 실패해도 DB에는 남을 수 있을까?
Write-Through에서 DB를 커밋하고 캐시 갱신에 실패하면 호출자가 오류를 받아도 DB에는 변경이 남는다. 응답이 끊겼을 때도 재시도 전에 원본 결과를 확인하거나 같은 요청을 다시 받아도 안전하도록 설계한다. [[Cache-Aside와 Write-Through-Behind#쓰기 실패를 복구할 주체|캐시 계층과 앱 중 누가 복구할지]] 정한다.

### Q. 재고를 캐시하면 마지막 한 개는 어디서 차감할까?
재고의 원본이 DB라면 캐시는 화면 표시에 쓰고, 구매 시에는 [[Cache-Aside와 Write-Through-Behind#Q. 화면에 재고가 1개라면 두 명 모두 살 수 있을까?|DB에서 수량 검사와 차감을 한 번에]] 처리한다.

Redis에서 먼저 차감하고 DB에 나중에 반영한다면 `DECR` 한 건의 원자성은 Redis 안에서만 성립한다. 장애 전환 때 사라진 차감, 중복 이벤트의 재처리, 두 저장소의 수량 대사까지 고려해야 한다.

### Q. 공유 캐시를 지워도 한 앱만 옛값을 반환한다면?
그 앱이 무효화 알림을 놓쳐 로컬 캐시에서 옛값을 반환할 수 있다. 아웃박스나 변경 데이터 캡처(Change Data Capture, CDC)를 쓰면 보존된 변경 기록에서 무효화를 재개할 수 있지만 각 앱의 사본이 언제 사라지는지는 별도로 확인한다.

[[트랜잭셔널 아웃박스#Q. 아웃박스 패턴은 정확히 한 번(exactly-once) 전달을 보장하는가?|주문 42의 결제 이벤트 e42]]로 별도의 무효화 실험을 했다. PostgreSQL 19.0에서 주문을 갱신하고 Redis 8.12.2의 Streams로 변경을 전달했다. 두 앱의 로컬 캐시에는 `PENDING`이 있었고 앱 A만 무효화 채널에 연결돼 있었다.

| 관측한 단계 | 그 직후 확인한 상태 |
|---|---|
| DB 커밋 | 주문은 `PAID`, 아웃박스에는 `e42`가 있다. |
| Streams 기록 | `e42`는 `1-0`으로 기록됐다. 공유 캐시는 아직 `PENDING`이다. |
| 소비자가 공유 키를 삭제하고 알림 발행 후 `XACK` | 공유 캐시의 `order:42`는 미스다. 알림을 받은 앱 A도 로컬 사본을 지웠다. |
| 앱 B가 화면 요청 처리 | B의 로컬 캐시에서 `PENDING`을 반환한다. |

`XACK`은 이 그룹의 미확인 목록에서 `1-0`을 지웠다. [[로컬 캐시와 멀티레벨 캐시#정합성 문제: 다중 인스턴스 환경에서의 로컬 캐시 무효화|연결이 끊긴 앱의 사본]]까지 지워졌는지는 앱별로 확인한다.

**공유 키를 지우고 알림을 보내기 전에 멈추면?** `1-0`을 [[Redis Pub-Sub와 Streams#Streams|넘겨받은 소비자]]가 `DEL order:42`를 다시 실행하니 이미 지워져 `0`이었다. 이 경우에도 남은 알림을 발행한 뒤 `XACK`한다. 소비자가 [[멱등성과 메시지 순서 보장#결제 합계는 커밋했지만 캐시를 지우기 전에 멈추면|DB 갱신까지 맡은 경우]]에는 키 삭제 자체가 남아 있을 수 있다.

### Q. 캐시 값에 버전만 붙이면 오래된 재적재를 모두 막을 수 있는가?
현재 캐시 버전과 비교하는 방식은 키가 삭제·축출되면 비교할 값이 사라진다. DB 버전 12의 무효화로 키가 지워진 뒤 늦게 도착한 버전 11이 빈 키를 다시 채울 수 있다. 이를 막는 방법 하나가 무효화할 때마다 증가하는 번호인 세대(generation)를 별도 키에 두는 것이다.

SQLite와 단일 Redis 8.12.2에서 상품 7의 가격으로 비교했다. 처음에 `generation:7`은 0이고 `price:7`은 비어 있다.

1. A가 DB에서 100원을 읽고 멈춘다.
2. B가 DB에 80원을 커밋한다. 이어 Redis 트랜잭션 하나에서 `INCR generation:7`과 `DEL price:7`을 실행한다. 지울 키가 없어도 세대는 1이 된다.
3. A가 재개해 `SET price:7 100`을 시도한다. `WATCH`는 감시를 시작한 뒤 키가 바뀌면 트랜잭션 실행을 취소한다. 감시를 쓴 경우에는 `WATCH`를 보낸 연결로 `MULTI` → `SET` → `EXEC`를 보낸다.

| A가 보낸 `WATCH` | 적재 응답 | 캐시 가격 |
|---|---|---|
| 감시하지 않음 | `SET` 성공 | 100원 |
| 조회 전에 `price:7` 감시 | `EXEC` 성공 | 100원 |
| 2단계 뒤에 `generation:7` 감시 | `EXEC` 성공 | 100원 |
| 조회 전에 `generation:7` 감시 | `EXEC`가 null | 미스 |

**무엇을 언제부터 감시했는가?** 가격 키는 처음부터 없어서 B가 `DEL`을 실행해도 삭제 건수는 0이다. 세대 키는 바뀌었지만 2단계 뒤에 감시를 시작하면 이미 1이다. 마지막 경우에만 A가 감시하는 동안 세대가 0에서 1로 바뀌어 오래된 적재를 막았다.

이 예제를 [[Redis Cluster#같은 노드와 같은 슬롯의 차이|Redis Cluster]]에서 사용하려면 `INCR`과 `DEL`을 한 트랜잭션에 넣을 수 있도록 키도 맞춘다. `price:7`과 `generation:7`은 각각 9570번과 1776번 슬롯이다. `price:{7}`과 `generation:{7}`로 바꾸면 둘 다 1716번 슬롯에 들어간다.

이렇게 해도 A가 이미 읽은 가격은 네 경우 모두 100원이다. 다음 요청에 남을 값을 보호하는 방법이며 무효화 전달 실패나 세대 키의 만료·축출·장애 전환 중 유실에는 별도 대책이 필요하다. [[싱글 스레드 모델과 이벤트 루프#Q. MULTI/EXEC와 Lua에서 실행 중 오류가 나면?|삭제만 성공하고 세대가 안 바뀐 경우]]도 확인한다.

Redis의 클라이언트 캐시도 읽기를 시작할 때 표시를 남기고 무효화가 그 표시를 지웠다면 뒤늦게 도착한 값을 버릴 수 있다. DB를 함께 쓴다면 원본이 언제의 값을 돌려줬는지도 살핀다.

#### 상품을 읽기 전에 감시했는데도 옛값이 들어간 경우

PostgreSQL 19와 Redis 8.12.2에서 A의 DB 격리 수준만 바꿨다. 이번에는 **A가 같은 트랜잭션에서 다른 상품을 먼저 조회**했다.

1. 상품 7이 100원일 때 A가 트랜잭션을 열고 상품 1을 조회했다.
2. B가 상품 7을 80원으로 커밋하고 Redis에서 세대를 1로 올리며 가격 키를 지웠다.
3. A가 `WATCH generation:7`을 보낸 뒤 처음으로 상품 7을 조회했다. 이어 DB 트랜잭션을 끝내고 읽은 가격을 앞의 `MULTI` → `SET` → `EXEC`로 저장했다.

| A의 격리 수준 | 7번 조회 | 캐시에 남은 값 |
|---|---:|---:|
| `READ COMMITTED` | 80원 | 80원 |
| `REPEATABLE READ` | 100원 | 100원 |

두 경우 모두 감시가 시작된 뒤에는 세대가 바뀌지 않아 `EXEC`가 성공했다. 첫째는 상품 7을 읽을 때 새 스냅샷을 얻었고, 둘째는 **상품 1을 읽을 때의 스냅샷**을 계속 썼다.

**새 조회라도 복제본이 변경을 적용하기 전**이면 옛값을 읽는다. PostgreSQL 19에서 원본이 80원을 커밋한 뒤 [[읽기와 쓰기 분리#PostgreSQL의 WAL 수신과 재생을 기다린 결과|로그만 받고 재생을 멈춘 복제본]]에서 100원을 읽어 Redis에 채웠다. 이때도 `EXEC`는 성공했다. 이후 복제본이 80원을 보여 줘도 캐시에는 여전히 100원이 남았다.

## 관련 개념
- [분산 락](분산%20락.md)
- [캐시 스탬피드](../캐시%20전략/캐시%20스탬피드.md)
- [로컬 캐시와 멀티레벨 캐시](../캐시%20전략/로컬%20캐시와%20멀티레벨%20캐시.md) — 한 앱만 옛값을 반환할 때 알림 누락과 늦은 재적재를 구별한다.
- [멱등성과 메시지 순서 보장](../../메시지%20큐/메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md) — 결제 합계를 갱신하고 캐시 삭제 직전에 멈췄다면 재전달 때 무엇을 다시 실행할까?

## 참고 자료

### 캐시 갱신과 충돌

- [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) — 패턴 정의·정합성 비보장·DB 갱신 후 무효화.
- [Scaling Memcache at Facebook](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) — NSDI 원 논문, stale set 경쟁과 lease.
- [Redis Cluster Hash Tags](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/#hash-tags) — 다중 키 명령과 트랜잭션에 쓸 공통 슬롯.
- [Redis WATCH](https://redis.io/docs/latest/commands/watch/) · [DEL](https://redis.io/docs/latest/commands/del/) — 한 연결에서 감시하는 키의 변경과 존재하지 않는 키 삭제 시 동작.
- [PostgreSQL 19 Transaction Isolation](https://www.postgresql.org/docs/19/transaction-iso.html) — `READ COMMITTED`와 `REPEATABLE READ`에서 같은 거래의 후속 조회가 사용하는 스냅샷.

### 트랜잭션과 캐시 연산

- [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — Spring Framework: AFTER_COMMIT와 트랜잭션 이벤트.
- [Spring Framework 7.1.1의 TransactionAwareCacheDecorator](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context-support/src/main/java/org/springframework/cache/transaction/TransactionAwareCacheDecorator.java#L79-L152) — `get(key, loader)`의 즉시 적재와 커밋까지 미루는 연산.
- Spring Framework 7.1.1 [중첩 트랜잭션의 저장점](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java#L449-L474) · [저장점 롤백 통지](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/AbstractTransactionStatus.java#L143-L153) · [기본 콜백](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronization.java#L95-L106) — 안쪽 변경을 되돌릴 때 호출되는 동기화 메서드.
- [CacheAspectSupport](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/CacheAspectSupport.java#L661-L680) · [AbstractCacheInvoker](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/AbstractCacheInvoker.java#L155-L183) — Spring Framework 7.1.1에서 호출 전 무효화와 즉시 연산을 선택하는 기준.

### 무효화 전달과 재처리

- [Transactional Outbox Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — DB·이벤트 이중 쓰기, 재시도와 멱등 소비.
- [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) — 비동기 복제와 failover 유실.
- [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) · [XADD](https://redis.io/docs/latest/commands/xadd/) · [XACK](https://redis.io/docs/latest/commands/xack/) · [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) — Redis 8.12.2의 알림 유실, 스트림 기록·인계와 소비 확인의 범위.
- [Redis Client-side Caching: Avoiding Race Conditions](https://redis.io/docs/latest/develop/reference/client-side-caching/#avoiding-race-conditions) — 무효화보다 늦은 GET 응답과 적재 중 표시의 제거.
