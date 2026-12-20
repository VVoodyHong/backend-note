---
category: "캐시/캐시 전략"
tags: ["cache", "cache-aside", "write-through", "write-behind", "redis"]
aliases: ["캐시 어사이드", "Write-Back"]
updated: 2026-12-20
---

# Cache-Aside와 Write-Through-Behind

## 핵심 정의
상품 7의 가격을 100원에서 80원으로 바꿨다. 성공 응답 직후 다음 조회가 80원을 읽으려면, 앱과 캐시가 각각 무엇을 저장하고 어디까지 기다려야 할까?

- **Cache-Aside(Lazy Loading)**. 앱이 DB를 바꾸고 [[#Q. DB 커밋 뒤 새 값을 캐시에 쓰지 않고 키를 지우는 이유는?|캐시에서 이전 값을 지운다]]. 캐시에 값이 없는 미스(miss)가 나면 DB를 읽어 채운다.
- **Write-Through**. 캐시 계층이 원본 DB에도 쓴 뒤 응답한다.
- **Write-Behind(Write-Back)**. 캐시가 쓰기를 수락하고 DB 반영은 비동기로 처리한다.

다른 쓰기나 만료, 이전 조회의 재적재는 없다. Write-Behind에서 DB 반영을 맡은 워커는 아직 쓰기를 시작하지 않았다.

| 성공 응답 직후 | 캐시 | DB |
|---|---|---|
| Cache-Aside | 키 없음 | 80원 |
| Write-Through | 80원 | 80원 |
| Write-Behind | 80원 | 100원 |

세 경우 모두 앱이 캐시부터 확인하고 미스일 때 DB를 읽으면 80원이다. **DB로 바로 간 조회**는 Write-Behind에서 아직 100원을 읽는다.

## 동작 원리 / 구조

### Cache-Aside (Lazy Loading)
앱이 DB에 80원을 커밋한 뒤 `price:7`의 100원을 지운다. 다음 조회는 미스이므로 DB에서 80원을 읽어 캐시에 보관 기한(Time To Live, TTL)과 함께 저장한다. 그 뒤 적중(hit)하면 캐시의 80원을 바로 반환한다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 17
    boxMargin: 5
    noteMargin: 7
---
sequenceDiagram
    accTitle: Cache-Aside가 상품 7의 가격을 읽는 두 경로
    accDescr: 앱이 상품 7의 가격 80원을 DB에 커밋하고 캐시 키 price:7을 지운다. 삭제 직후 조회는 미스여서 DB에서 80원을 읽고 TTL과 함께 저장한다. 이후 캐시에 적중하면 DB를 거치지 않고 80원을 읽는다. 앱은 두 경우 모두 80원을 반환한다.
    participant A as 앱
    participant C as 캐시
    participant D as 원본 DB
    A->>C: GET price:7
    alt 캐시 미스
        C-->>A: 키 없음
        A->>D: 상품 7 조회
        D-->>A: 80원
        A->>C: price:7에 80원·TTL 저장
    else 캐시 적중
        C-->>A: 80원
    end
    Note over A: 요청에 80원 반환
```

#### 커밋 뒤에 캐시를 지우는 콜백

Spring 서비스에서 다음 두 메서드를 사용한다. `products`는 DB 저장소, `cache`는 **동기식으로 저장하고 삭제하는 예제용 객체**다. `get`은 미스일 때 `null`을 반환하고 `put`은 세 번째 인자로 TTL을 받는다.

DB와 캐시를 모두 100원으로 초기화한다. 트랜잭션이 없는 호출자가 프록시를 통해 `updatePrice(7L, 80)`을 실행한 뒤 `getPrice(7L)`로 조회한다.

```java
@Transactional
public void updatePrice(long id, int price) {
    products.updatePrice(id, price);
    TransactionSynchronizationManager.registerSynchronization(
        new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                cache.evict("price:" + id);
            }
        });
}

public int getPrice(long id) {
    String key = "price:" + id;
    Integer cached = cache.get(key);
    if (cached != null) return cached;
    int price = products.priceOf(id);
    cache.put(key, price, Duration.ofMinutes(10));
    return price;
}
```

Spring Framework 7.1.1과 H2 2.5.252에서 매번 같은 초기 가격으로 실행했다. 표의 캐시는 다음 조회가 시작되기 직전 상태다. 마지막 행은 음수 가격을 넣어 DB 제약을 위반했다.

| 갱신 호출의 결과 | DB | 캐시 | 다음 조회 |
|---|---:|---|---:|
| 정상 완료 | 80 | 미스 | 80 |
| 커밋 후 삭제 예외 | 80 | 100 | 100 |
| 제약 위반 예외 | 100 | 100 | 100 |

두 예외 모두 호출자에게 전달된다. 둘째 행의 `afterCommit()`은 **이미 커밋한 뒤** 실행됐으므로 가격 변경을 반복하기 전에 무효화 실패를 복구해야 한다. 프로세스가 커밋 직후 종료돼도 삭제를 이어가려면 [[트랜잭셔널 아웃박스#CDC가 재개 위치를 저장하는 시점|아웃박스나 변경 데이터 캡처(CDC)]]로 무효화할 기록을 남긴다.

프록시를 거치지 않으면 어디서 실패할까? 같은 예제에서 트랜잭션 없이 서비스 객체를 직접 호출하자 H2의 자동 커밋으로 가격은 80원이 됐다. 이어 `registerSynchronization()`이 활성화된 트랜잭션 동기화를 찾지 못해 `IllegalStateException`을 던졌다. 둘째 행과 같은 100원이 남았지만 이때는 삭제 시도까지 가지 못했다.

정상 완료인데도 다음 조회가 100원이라면 두 시점을 구분한다. Spring Data Redis 4.2.1의 기본 Lettuce 구성에서는 [[Spring Cache 추상화#삭제 호출이 돌아온 직후 Redis에 키가 남을 수 있을까?|삭제 요청이 반환된 뒤에도 이전 값이 남을 수 있다]]. 삭제가 끝났어도 [[캐시와 DB 정합성#대표적인 정합성 붕괴 시나리오 (Cache-Aside)|진행 중이던 읽기가 100원을 다시 저장]]할 수 있다.

#### 가격을 바꾼 트랜잭션 안에서 다시 읽으면?

이번에는 외부 트랜잭션을 열고 같은 프록시로 `updatePrice(7L, 80)`과 `getPrice(7L)`을 차례로 호출했다. 앞의 코드에서 `updatePrice`는 기본 `REQUIRED`로 외부 트랜잭션에 참여한다. 메서드가 돌아와도 `afterCommit()`은 아직 실행되지 않는다.

두 경우 모두 같은 연결로 DB를 직접 읽으면 80원이었다. `getPrice`가 읽은 값은 **처음에 캐시에 무엇이 있었는지**에 따라 달랐다. 그 뒤 외부 트랜잭션을 롤백했다.

| 처음 캐시 | `getPrice` | 롤백 뒤 DB / 캐시 |
|---|---:|---|
| 100원 | 100원 | 100원 / 100원 |
| 키 없음 | 80원 | 100원 / 80원 |

적중하면 아직 지우지 않은 가격을 읽는다. 미스이면 `cache.put`이 커밋 전 가격을 저장한다. 롤백하면 삭제 콜백은 실행되지 않아 그 가격이 남는다. 변경 직후의 값으로 판단할 때는 같은 트랜잭션의 DB에서 읽고, [[캐시와 DB 정합성#트랜잭션 커밋 이전 무효화 문제|커밋 전에 공유 캐시에 적재하는 경로]]도 점검한다.

### Write-Through
쓰기 요청이 캐시로 들어가고, 캐시가 동기적으로 DB에도 반영한 뒤 응답한다. 애플리케이션은 캐시만 바라본다.

```mermaid
sequenceDiagram
    accTitle: Write-Through에서 가격 변경의 성공을 알리는 시점
    accDescr: 앱이 새 가격 80을 캐시 계층에 보낸다. 이 예에서는 DB에 쓴 뒤 캐시에도 저장하고 앱에 응답한다.
    participant App as 앱
    participant Cache as 캐시 계층
    participant DB as 원본 DB
    App->>Cache: 상품 7의 가격을 80으로 변경
    Cache->>DB: 가격 80 기록
    DB-->>Cache: 기록 성공
    Cache->>Cache: 캐시에 80 저장
    Cache-->>App: 변경 성공
```

이 예에서는 DB의 응답과 캐시 저장이 모두 끝나야 앱에 성공을 알린다. DB 반영 뒤 캐시 저장이 실패하거나 다른 쓰기 경로에서 DB만 바꾸면 두 곳의 값이 달라질 수 있다.

### Write-Behind (Write-Back)
쓰기 요청은 캐시와 비동기 쓰기 큐에 반영하며, DB 반영 완료를 기다리지 않고 응답한다. 큐가 차면 캐시 쓰기도 대기할 수 있으므로 응답 시간이 항상 짧다는 보장은 아니다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 17
---
sequenceDiagram
    accTitle: Write-Behind에서 가격 변경의 응답과 DB 기록 시점
    accDescr: 캐시 계층은 상품 가격 80을 저장하고 변경분을 큐에 넣은 뒤 접수를 알린다. 이 예에서는 응답 뒤에 워커가 큐에서 변경분을 받아 DB에 기록한다.
    participant App as 앱
    participant Cache as 캐시·워커
    participant Queue as 쓰기 큐
    participant DB as 원본 DB
    App->>Cache: 상품 7 가격을 80으로 변경
    Cache->>Cache: 가격 80 저장
    Cache->>Queue: 변경분 적재
    Cache-->>App: 변경 접수
    Queue-->>Cache: 워커에 변경분 전달
    Cache->>DB: 워커가 80 반영
```

여러 변경을 모아 쓰면 DB 호출을 줄일 수 있다. [[#Q. Write-Behind의 병합과 재시도가 업무 결과를 바꾸는 경우는?|같은 키의 변경을 마지막 값으로 합쳐도 되는지]] 확인한다. 대기 중인 변경이 노드 메모리에만 있으면 장애 때 잃을 수 있다.

Write-Through와 Write-Behind는 쓰기 시점을 정한다. 두 방식 모두 읽기 미스를 앱이 처리할지 캐시 계층이 처리할지는 따로 선택할 수 있다.

## 실무 관점

### 캐시 조회 실패와 재적재 실패

위 `getPrice`에서 `cache.get(key)`가 빈 값을 반환하면 DB 조회로 이어진다. 같은 줄에서 연결 타임아웃 예외가 발생하면 명시적인 예외 처리가 있어야 DB에 도달한다. 반대로 DB에서 이미 값을 얻었는데 `cache.put`만 실패했다면, 선택적 조회 캐시는 그 값을 반환하고 적재 오류를 별도로 기록할 수 있다.

Redis에서 `MGET`을 쓰면 문자열이 아닌 키 자리도 `nil`로 나온다. 같은 키 이름을 서로 다른 저장 형식이 쓰는 동안에는 재적재 전 현재 타입을 확인한다. [[Redis 자료구조#MGET의 nil 응답과 기존 키의 타입|Hash 키와 없는 키의 응답 비교]]

Spring Framework 7.1.1의 `@Cacheable` 기본 설정(`sync=false`)으로 빈 캐시에서 이름 `Lee`를 조회했다. 한 번에 한 연산만 실패시켰다. 오류를 허용한 쪽에서는 `CacheErrorHandler`가 이 캐시의 읽기·적재 예외를 다시 던지지 않는다.

| 실패한 연산 | 기본 처리 | 오류 허용 |
|---|---|---|
| 읽기 `get` | 예외, 원본 0회 | `Lee`, 원본 1회 |
| 재적재 `put` | 원본 1회 후 예외 | `Lee`, 원본 1회 |

오류를 허용한 두 요청 모두 `Lee`를 받았다. 읽기만 실패한 경우에는 `put`이 성공해 캐시에 `Lee`가 남았다. `put`이 실패한 경우에는 캐시가 비어 다음 요청도 원본을 읽는다. DB 예외와 쓰기 후 무효화 실패는 별도로 처리한다.

### 캐시를 우회할 때 필요한 DB 처리량

초당 2,000건이 각각 키 하나를 조회한다. 미스나 우회 때 DB를 한 번씩 읽고 요청 병합은 없다고 가정한다.

```text
적중률 95% → 2,000 × 0.05 = 100회/초
전체 우회 → 2,000 × 1 = 2,000회/초
```

읽기 오류를 허용하고 모든 요청을 DB로 보내면 초당 조회 수는 평소의 20배다. 두 경우 모두 요청이 밀리지 않고 조회 한 번에 연결을 평균 20ms씩 쓴다고 하자. 사용 중인 연결은 평균 `100 × 0.02 = 2개`에서 `2,000 × 0.02 = 40개`가 된다. [[Bulkhead 패턴#평균 20개라면 상한도 20개로 잡아도 될까?|순간적으로 필요한 연결 수]]는 더 많을 수 있다. 폴백(fallback)을 열 때는 초과 요청의 대기·거절 정책도 정한다.

### 쓰기 실패를 복구할 주체

- Write-Through에서는 DB에 쓴 뒤 캐시 반영이 실패했을 때 **어느 쪽이 이미 성공했는지** 캐시 계층이 구분해야 한다. 앱이 DB와 Redis에 순서대로 쓴다면 복구도 앱이 담당한다.
- Write-Behind에서는 응답 뒤에 실패한 쓰기를 다시 처리할 수 있어야 한다. 배치 주기와 큐 용량, 장애 후 다시 읽을 기록을 함께 정한다. 유실을 허용할 수 없는 변경은 메모리 큐에만 두고 성공을 알리면 안 된다.

## 심화 Q&A

### Q. Write-Behind의 병합과 재시도가 업무 결과를 바꾸는 경우는?
중간 상태도 한 건씩 기록해야 할 때 병합하면 일부 변경이 빠진다. Ehcache 3.11.1과 3.12.0에서 배치 크기 3, 최대 대기 1초, 동시성 1로 설정했다. 상품 7의 조회 수에 `101`, `102`, `103`을 연달아 `put`했다. 두 버전 모두 캐시에서 바로 읽은 값은 103이었다.

| 같은 키의 쓰기 병합 | 250ms 뒤까지 전달한 값 | 최종 배치의 값 |
|---|---|---|
| 끔 | 101, 102, 103 | 101, 102, 103 |
| 켬 | 아직 없음 | 103 |

`CacheLoaderWriter.writeAll`에서 받은 값이다. 병합을 켜면 키마다 마지막 변경 하나만 남아 세 번 써도 배치가 차지 않았다. 250ms는 이 실행의 관찰 시점이다. 최종 조회 수를 저장하려면 103 하나로 충분하지만 세 번의 `+1`을 남겨야 한다면 각 변경을 따로 보존해야 한다.

Ehcache 3.11의 비동기 쓰기 계층은 실패한 쓰기를 자동으로 재시도하지 않는다. 재시도가 필요하면 `CacheLoaderWriter`와 복구 절차에서 처리한다. 큐가 가득 차면 앱의 쓰기도 기다릴 수 있으므로 대기 시간과 미반영 건수, 가장 오래된 변경의 나이를 함께 본다.

### Q. DB 커밋 뒤 새 값을 캐시에 쓰지 않고 키를 지우는 이유는?
DB에 가격 80원, 60원이 차례로 커밋돼도 캐시 쓰기가 60원, 80원 순으로 도착하면 옛 가격 80원이 남는다. 두 요청 모두 키를 지우면 이런 역전을 피할 수 있지만 다음 미스 때 가격을 다시 읽어야 한다.

### Q. 키를 먼저 지우고 DB를 갱신하면?
빈 캐시를 본 다른 요청이 아직 DB에 남은 100원을 다시 넣을 수 있다. 그 뒤 DB가 80원으로 바뀌어도 캐시에는 100원이 남는다. [[캐시와 DB 정합성#트랜잭션 커밋 이전 무효화 문제|커밋 전의 빈 캐시를 채우는 순서]]

### Q. Write-Behind 노드가 멈추면 무엇을 복구할까?
DB에 반영하기 전의 변경이 멈춘 노드의 메모리에만 있었다면 그 노드를 잃을 때 변경도 잃는다. 앞의 조회 수 예에서 복제본에 `103`만 남아 있어도 최신 누적값 103은 DB에 다시 쓸 수 있다.

그러나 세 번의 `+1`을 각각 감사 기록으로 남겨야 한다면 누적값만으로는 각 변경의 ID와 내용을 복원할 수 없다. 처리 대기 중인 변경을 보관하고 DB에 어디까지 반영했는지도 기록한다.

Kafka 같은 영속 로그에 변경을 먼저 기록하는 구성에서는 필요한 이벤트가 보존 기간 안에 남아 있고 소비 위치가 유효해야 이어 읽을 수 있다. 이벤트를 다시 받을 수 있으므로 DB에 같은 이벤트의 적용 여부도 함께 기록한다. [[Kafka 로그 보존과 컴팩션#삭제 정책과 세그먼트|Kafka에서 소비와 별개로 로그가 삭제되는 조건]] · [[트랜잭셔널 아웃박스#Q. 아웃박스 패턴은 정확히 한 번(exactly-once) 전달을 보장하는가?|세 번 받아도 합계가 한 번만 늘어난 사례]]

### Q. Write-Through와 Cache-Aside의 쓰기 성능 차이는 어디서 오는가?
이 예에서 Write-Through는 가격 80원을 DB와 캐시에 저장해야 응답하지만 Cache-Aside는 DB 커밋과 키 삭제까지만 기다린다. Cache-Aside에서 80원을 다시 적재하는 비용은 다음 미스 때 든다. 쓰기 응답 시간과 변경 뒤 첫 조회 시간을 함께 비교한다.

### Q. 화면에 재고가 1개라면 두 명 모두 살 수 있을까?
화면 갱신이 늦어 두 사람에게 모두 1개로 보여도 원본에서 수량 검사와 차감을 함께 하면 한 사람만 살 수 있다.

Redis 8.12.2에서 A와 B가 모두 재고 1개를 읽었다. 두 요청은 PostgreSQL 19의 `READ COMMITTED`에서 같은 상품 행에 `SET stock = stock - 1`로 차감을 시도했다. A가 먼저 갱신했고 B는 A의 커밋을 기다렸다.

| 갱신 조건 | B의 결과 | 최종 재고 |
|---|---|---:|
| 상품 번호만 검사 | `UPDATE 1` | −1개 |
| `stock > 0`도 검사 | `UPDATE 0` | 0개 |

둘째 경우 B는 A가 커밋한 재고 0개로 조건을 다시 검사한다. `UPDATE 0`이므로 B의 구매를 승인하지 않는다. A가 롤백하면 B가 차감한다. [[트랜잭션 격리 수준#먼저 차감한 트랜잭션이 끝났을 때|B가 REPEATABLE READ라면]] 대기 뒤 오류로 끝날 수도 있다. 화면 캐시는 커밋 뒤 무효화하거나 버전 조건으로 갱신한다.

### Q. 로컬 캐시와 공유 캐시는 삭제 효과가 어디까지 미칠까?
앱 A가 로컬 캐시(L1)에서 지운 값은 앱 B에 남는다. 공유 Redis의 기본 노드에서 삭제해도 읽기 복제본이나 이미 진행 중인 응답에는 이전 값이 남을 수 있다. 짧은 TTL로 충분한지, [[로컬 캐시와 멀티레벨 캐시#정합성 문제: 다중 인스턴스 환경에서의 로컬 캐시 무효화|다른 앱에도 삭제를 알려야 하는지]] 판단한다. 단절 중 통지를 놓치면 L1을 비우거나 다시 검증한다.

## 관련 개념
- [TTL과 캐시 무효화 전략](TTL과%20캐시%20무효화%20전략.md)
- [캐시 스탬피드](캐시%20스탬피드.md)
- [캐시와 DB 정합성](../분산%20캐시%20이슈/캐시와%20DB%20정합성.md)

## 참고 자료

### 읽기와 쓰기의 책임

- [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) — 캐시 미스 때 원본을 읽는 순서와 캐시 장애 시 원본으로 우회하는 조건.
- [Ehcache 3.11 Cache Loaders and Writers](https://www.ehcache.org/documentation/3.11/writers.html) — write-through/behind의 쓰기 책임, Write-behind 절의 비동기 큐·키별 배치 병합·큐 용량과 백프레셔·CacheLoaderWriter 재시도 책임.
- [Ehcache 3.12.0 CoalescingBatch](https://github.com/ehcache/ehcache3/blob/v3.12.0/ehcache-impl/src/main/java/org/ehcache/impl/internal/loaderwriter/writebehind/BatchingLocalHeapWriteBehindQueue.java#L255-L278) — 같은 키의 변경을 덮어쓰고 배치 크기를 키 수로 세는 구현.

### 조회 실패와 무효화

- [Spring Framework 7.1.1 SimpleCacheErrorHandler](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/SimpleCacheErrorHandler.java#L21-L29) · [읽기 실패](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/AbstractCacheInvoker.java#L65-L73) · [적재 실패](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/AbstractCacheInvoker.java#L142-L149) — 기본 예외 전파와 오류 처리 후의 분기.
- [Spring Caching Annotations](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html) — `@Cacheable`·`@CacheEvict`의 적용 조건.
- [Spring Data Redis의 비동기 쓰기](https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html) — 4.2.1에서 Lettuce 사용 시 `RedisCache.evict`의 기본 반환 시점.

### 커밋과 후속 작업

- [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — Spring Framework: commit 경계.
- [Spring Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) — 기본 `REQUIRED`와 외부 트랜잭션의 커밋·롤백 범위.
- [TransactionSynchronizationManager 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationManager.java#L316-L331) — 동기화가 비활성일 때 `registerSynchronization`이 던지는 `IllegalStateException`.
- [Spring 트랜잭션 프록시](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) · [TransactionSynchronization 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronization.java) — `afterCommit()`의 실행 및 호출자 예외 전파.
- [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — after-commit 이벤트 유실과 이중 쓰기 문제.
- [PostgreSQL 19 Read Committed](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-READ-COMMITTED) · [UPDATE의 Outputs](https://www.postgresql.org/docs/19/sql-update.html) — 앞선 쓰기 종료 후 조건 재검사와 갱신한 행 수.
