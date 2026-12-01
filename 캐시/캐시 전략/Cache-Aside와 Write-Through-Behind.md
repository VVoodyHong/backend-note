---
category: "캐시/캐시 전략"
tags: ["cache", "cache-aside", "write-through", "write-behind", "redis"]
updated: 2026-12-01
---

# Cache-Aside와 Write-Through-Behind

## 핵심 정의
세 전략은 상품 정보를 한 번 수정한 뒤 성공 응답을 돌려주는 시점으로 비교할 수 있다.

- **Cache-Aside(Lazy Loading)** — 애플리케이션이 DB 변경과 캐시 무효화·재적재를 조율한다. 캐시 미스가 나면 DB를 읽어 채운다.
- **Write-Through** — 캐시 계층이 원본 저장소(source of truth)에 쓰는 작업까지 동기적으로 처리한다.
- **Write-Behind(Write-Back)** — 캐시에서 쓰기를 수락한 뒤 원본 반영을 비동기로 진행한다. 성공 응답 뒤에도 두 저장소의 값이 다를 수 있다.

## 동작 원리 / 구조

### Cache-Aside (Lazy Loading)
읽기와 쓰기를 애플리케이션 코드가 직접 오케스트레이션한다.

```mermaid
sequenceDiagram
    accTitle: Cache-Aside가 상품 7의 가격을 읽는 두 경로
    accDescr: 애플리케이션은 먼저 캐시를 읽고 적중하면 가격 80을 바로 반환한다. 미스이면 DB에서 상품 7의 가격을 읽고 TTL과 함께 캐시에 저장한 뒤 반환한다.
    participant A as 애플리케이션
    participant C as Cache
    participant D as DB
    A->>C: GET 상품 7
    alt Cache Hit
        C-->>A: 캐시 가격 80 반환
    else Cache Miss
        C-->>A: 값 없음
        A->>D: 상품 7 SELECT
        D-->>A: 가격 80
        A->>C: 가격 80과 TTL 저장
        Note over A: 요청에 가격 80 반환
    end
```

쓰기 시에는 보통 "DB를 먼저 갱신하고 캐시를 무효화(invalidate)"하는 순서를 따른다.

```java
public User getUser(Long id) {
    User cached = cache.get(id);
    if (cached != null) return cached;
    User user = userRepository.findById(id).orElseThrow();
    cache.put(id, user, Duration.ofMinutes(10));
    return user;
}

@Transactional
public void updateUser(User user) {
    userRepository.save(user);
    Long id = user.getId();
    TransactionSynchronizationManager.registerSynchronization(
        new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                cache.evict(id); // 실제 DB 커밋 이후 무효화
            }
        });
}
```

`cache`는 TTL을 받는 애플리케이션 래퍼 예시이며 Spring Cache의 표준 put 시그니처가 아니다. `@Transactional`은 프록시를 통해 호출되어야 한다. afterCommit만으로 프로세스 종료 시 전달을 보장하지 않으므로 중요 무효화는 outbox/CDC 재시도를 결합한다.

Spring Framework 7.1.0의 JDBC 트랜잭션에서 `afterCommit()`의 캐시 삭제가 예외를 던지면 호출자는 그 예외를 받지만 DB 변경은 이미 커밋됐다. 같은 요청을 재시도할 때도 DB 반영 여부와 캐시 삭제 상태를 따로 판단한다.

겹치는 쓰기가 서로 다른 값을 캐시에 덮어쓸 수 있어, 커밋 후에는 항목을 지우고 다음 읽기가 원본에서 다시 채우게 한다. 삭제와 진행 중인 적재도 경쟁할 수 있다. [[캐시와 DB 정합성#대표적인 정합성 붕괴 시나리오 (Cache-Aside)|구값이 삭제 뒤에 저장되는 순서]]

### Write-Through
쓰기 요청이 캐시로 들어가고, 캐시가 동기적으로 DB에도 반영한 뒤 응답한다. 애플리케이션은 캐시만 바라본다.

```mermaid
sequenceDiagram
    accTitle: Write-Through에서 가격 변경의 성공을 알리는 시점
    accDescr: 앱이 상품 7의 새 가격 80을 캐시 계층에 보낸다. 이 계층은 DB에 동기로 쓰고 성공을 확인한 뒤 앱에 응답한다.
    participant App as 앱
    participant Cache as 캐시 계층
    participant DB as 원본 DB
    App->>Cache: 상품 7의 가격을 80으로 변경
    Cache->>DB: 가격 80 기록
    DB-->>Cache: 기록 성공
    Cache-->>App: 변경 성공
```

정상 성공 경로에서 두 쓰기 완료를 기다리지만 외부 DB 쓰기·경쟁·부분 실패까지 자동으로 일치하는 것은 아니며, 쓰기 지연시간(latency)이 DB 쓰기 시간만큼 늘어난다.

### Write-Behind (Write-Back)
쓰기 요청은 캐시와 비동기 쓰기 큐에 반영하며, DB 반영 완료를 기다리지 않고 응답한다. 큐가 차면 캐시 쓰기도 대기할 수 있으므로 응답 시간이 항상 짧다는 보장은 아니다.

```mermaid
sequenceDiagram
    accTitle: Write-Behind에서 가격 변경의 응답과 DB 기록 시점
    accDescr: 앱이 상품 7의 가격을 80으로 쓰면 캐시 계층이 변경분을 큐에 넣은 뒤 성공을 응답한다. 큐 용량을 기다릴 수 있으며 DB에는 뒤이은 비동기 작업이 반영한다.
    participant App as 앱
    participant Cache as 캐시 계층
    participant Queue as 쓰기 큐
    participant DB as 원본 DB
    App->>Cache: 상품 7의 가격을 80으로 변경
    Cache->>Queue: 변경분 적재
    Cache-->>App: 변경 접수
    Queue->>DB: 이후 가격 80 반영
```

배치·병합으로 DB 쓰기 처리량(throughput)을 높이고 호출자의 대기를 줄일 수 있지만, 큐 적체 시 역압력이 생기며 캐시 노드 장애 시 아직 DB에 반영되지 않은 데이터 유실 위험이 있다.

| 전략 | 호출자가 성공 응답을 받는 시점 |
|---|---|
| Cache-Aside | 예제의 쓰기는 DB에 커밋하고 이후 무효화한다. 읽기 미스는 앱이 DB에서 다시 채운다. |
| Write-Through | 캐시 쓰기 경로가 DB 반영을 마칠 때까지 기다린다. 두 저장소의 동시 가시성은 별도 문제다. |
| Write-Behind | 변경을 큐가 받아들이면 응답할 수 있다. DB 반영은 이후이고, 큐가 가득 차면 쓰기도 기다릴 수 있다. |

Write-Through와 Write-Behind는 쓰기 시점을 정한다. 두 방식 모두 읽기 미스를 앱이 처리할지 캐시 계층이 처리할지는 따로 선택할 수 있다.

## 실무 관점
### 캐시 조회 실패와 재적재 실패

위 `getUser`에서 `cache.get(id)`가 빈 값을 반환하면 DB 조회로 이어진다. 같은 줄에서 연결 타임아웃 예외가 발생하면 명시적인 예외 처리가 있어야 DB에 도달한다. 반대로 DB에서 이미 값을 얻었는데 `cache.put`만 실패했다면, 선택적 조회 캐시는 그 값을 반환하고 적재 오류를 별도로 기록할 수 있다.

같은 차이를 Spring Framework 7.1.0의 `@Cacheable`에서도 확인했다. 빈 캐시에서 사용자 이름 `Lee`를 읽고, 한 번에 캐시 연산 하나만 실패시킨 결과다.

| 실패한 캐시 연산 | 기본 오류 처리기 | 이 조회 캐시의 읽기·적재 오류를 허용한 경우 |
|---|---|---|
| 읽기 `get` | 예외 전달 · 원본 조회 0회 | `Lee` 반환 · 원본 조회 1회 |
| 재적재 `put` | 원본 조회 1회 후 예외 전달 | `Lee` 반환 · 원본 조회 1회 |

오류 허용은 다시 만들 수 있는 읽기 캐시에 선택한 정책이다. DB 자체의 예외와 쓰기 후 무효화 실패는 각각 별도로 처리한다.

- **DB 폴백의 처리량** — 요청마다 키 하나를 찾고 모든 캐시 계층을 합친 적중률이 95%라면, 초당 2,000건 중 평소 DB를 읽는 요청은 100건이다. 모든 캐시 읽기를 우회하고 요청마다 DB를 한 번 읽으면 초당 2,000건, 평소의 20배가 된다. 폴백을 열 때는 DB가 감당할 동시 조회 수와 초과 요청의 대기·거절 정책을 함께 정한다.
- Write-Through는 캐시 계층(예: Redis 모듈, DB 자체 캐시 기능)이 DB 쓰기까지 책임지는 인프라가 갖춰져야 자연스럽다. 일반적인 Redis + RDB 조합에서는 애플리케이션이 직접 캐시와 DB에 순차적으로 써서 Write-Through를 흉내내는 경우가 많다.
- Write-Behind는 쓰기 폭주 구간(예: 카운터, 좋아요 수, 조회수 집계)에서 DB 부하를 줄이기 위해 쓴다. 다만 유실 허용 범위를 반드시 사전에 정의해야 한다 — 정합성이 중요한 결제/재고 데이터에는 부적합하다.
- Cache-Aside 쓰기 경로에서 DB 롤백이 캐시 삭제까지 되돌려 주지는 않는다. 예제처럼 커밋 뒤에 삭제하면 롤백된 요청은 기존 캐시를 건드리지 않는다. 삭제 뒤에 뒤늦게 끝난 읽기가 구값을 채우는 경우는 아래 두 Q&A에서 구분한다.
- 튜닝 포인트: Write-Behind의 배치 flush 주기, 큐 적재량 임계치, 캐시 노드 장애 시 재처리(replay) 로직(WAL, Kafka 등)을 함께 설계해야 한다.

## 심화 Q&A

### Q. Write-Behind의 병합과 재시도가 업무 결과를 바꾸는 경우는?
Ehcache 3.11의 쓰기 병합(coalescing)은 한 배치에서 같은 키의 마지막 변경만 `CacheLoaderWriter`에 전달한다. `조회수=101 → 102 → 103`처럼 누적된 **최종 상태**를 저장하려는 경우에는 중간 값을 생략할 수 있다. 반대로 각각 독립된 `+1` 이벤트나 감사 기록을 세 번 전달하려는 경우 이를 마지막 한 건으로 줄이면 의미가 달라진다. 같은 키·값 형식만 보고 병합 가능성을 판단하지 않는다.

또한 Ehcache 3.11의 write-behind wrapper는 실패한 쓰기를 자동 재시도하지 않는다. 필요한 재시도는 writer와 운영 복구 경로에 구현해야 한다. 비동기 실패를 관측하지 않으면 캐시 쓰기 성공 응답 뒤 DB 누락이 남을 수 있다. DB 처리량보다 적재가 계속 빠르면 제한된 큐가 차면서 캐시 연산에 역압력(backpressure)이 전달되므로 “항상 즉시 반환”도 아니다. 대기 시간·미반영 건수·가장 오래된 변경의 나이를 함께 본다. 이 계약은 Ehcache 3.11에 한정되며 Redis 자체가 동일한 write-behind 큐를 제공한다는 뜻은 아니다.

### Q. Cache-Aside에서 "DB 갱신 후 캐시 갱신(update)"이 아니라 "캐시 삭제(evict)"를 권장하는 이유는?
동시성 상황에서 두 쓰기 요청이 겹치면 update 방식은 늦게 도착한 쓰기의 값이 먼저 캐시에 반영된 뒤, 나중에 완료된 이전 요청의 값이 캐시를 덮어써 최신 값이 유실될 수 있다. evict 방식은 다음 읽기가 DB에서 최신 값을 다시 채우므로 캐시 쓰기끼리의 역전을 줄인다. 무효화 뒤 진행 중 읽기가 구값을 채우는 stale refill 문제는 별도다.

### Q. Cache-Aside에서 "캐시 삭제 -> DB 갱신" 순서로 하면 왜 위험한가?
먼저 삭제하면 다음 독자가 아직 커밋 전인 DB에서 구값을 읽어 빈 캐시에 넣을 수 있다. 그 뒤 DB가 커밋돼도 캐시에는 구값이 남는다. 예제는 이 구간을 줄이려고 커밋 후 삭제한다. 이미 진행 중인 읽기가 삭제보다 늦게 캐시를 채우는 경우는 여전히 남는다. [[캐시와 DB 정합성]]에서 100원과 80원이 교차하는 순서를 볼 수 있다.

### Q. Write-Behind를 쓸 때 캐시 노드가 죽으면 어떤 문제가 생기고, 어떻게 완화하나?
DB에 아직 flush되지 않은 변경분이 캐시 메모리에만 있었다면 그대로 유실된다. 완화책으로는 캐시 변경분을 Kafka 같은 영속 큐에 먼저 append(WAL 유사 패턴)하고 캐시는 그 큐를 소비해 반영하도록 하거나, 캐시 자체를 복제(replica)해서 장애 시에도 미반영분을 복구할 수 있게 하는 방법이 있다. 근본적으로 Write-Behind는 "유실 가능"을 전제로 도입 여부를 판단해야 한다.

### Q. Write-Through와 Cache-Aside의 쓰기 성능 차이는 어디서 오는가?
Write-Through는 매 쓰기마다 캐시와 DB 쓰기가 동기적으로 이어지므로 쓰기 지연시간이 항상 DB 쓰기 시간을 포함한다. Cache-Aside는 쓰기 시 보통 캐시를 evict만 하므로(값을 다시 채우지 않음) 쓰기 경로에는 DB 커밋과 캐시 삭제의 네트워크 비용이 포함되고, 그 다음 읽기에서만 캐시 미스 비용을 지불한다. 즉 비용을 쓰기 시점에 지불하느냐, 다음 읽기 시점에 분산해서 지불하느냐의 차이다.

### Q. 캐시와 DB 간 최종 일관성(eventual consistency)이 실무에서 허용되는 기준을 어떻게 잡는가?
허용 범위는 같은 데이터라도 용도에 따라 달라진다. 상세 화면에는 잠시 이전 재고를 보여줄 수 있어도 구매 승인에서 그 값을 믿고 1개를 더 팔 수는 없다. 차감은 DB에서 `stock > 0` 조건을 검사하면서 갱신하고 영향 행 수로 성공을 판정한다. 화면 캐시는 이후 무효화하거나 버전 조건으로 갱신한다. Write-Through의 성공 응답이나 캐시 락만으로 다른 쓰기 경로의 재고까지 보호되지는 않는다.

### Q. 다중 인스턴스 환경에서 Cache-Aside의 evict가 로컬 캐시(Caffeine 등)일 때와 원격 캐시(Redis)일 때 무엇이 달라지는가?
인스턴스 A에서 L1 키를 지워도 B의 L1에는 같은 키가 남는다. B가 잠시 구값을 반환해도 되면 짧은 TTL로 수명을 제한할 수 있다. 더 빠른 반영이 필요하면 무효화 이벤트를 전파하고, B가 단절 중 이벤트를 놓쳤을 때 L1을 비우거나 다시 검증할 경로를 둔다. 공유 Redis의 프라이머리에서 지운 키는 이후 같은 노드의 조회에 반영되지만, 읽기 복제본·진행 중인 응답·각 L1은 별도로 본다. [[로컬 캐시와 멀티레벨 캐시]]

## 관련 개념
- [TTL과 캐시 무효화 전략](TTL과%20캐시%20무효화%20전략.md)
- [캐시 스탬피드](캐시%20스탬피드.md)
- [캐시와 DB 정합성](../분산%20캐시%20이슈/캐시와%20DB%20정합성.md)

## 참고 자료

- [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) — 패턴·일관성·폴백 설계.
- [Ehcache 3.11 Cache Loaders and Writers](https://www.ehcache.org/documentation/3.11/writers.html) — write-through/behind의 쓰기 책임, Write-behind 절의 비동기 큐·키별 배치 병합·큐 용량과 백프레셔·CacheLoaderWriter 재시도 책임.
- [SimpleCacheErrorHandler](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/cache/interceptor/SimpleCacheErrorHandler.html) — 기본 캐시 오류 처리기의 예외 전파.
- [Spring Caching Annotations](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html) — Spring Framework 7.0.9: @Cacheable/@CacheEvict.
- [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — Spring Framework: commit 경계.
- [TransactionSynchronization 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronization.java) — `afterCommit()`의 실행 및 호출자 예외 전파.
- [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — after-commit 이벤트 유실과 이중 쓰기 문제.
