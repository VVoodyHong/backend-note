---
category: "캐시/분산 캐시 이슈"
tags: ["cache", "consistency", "redis", "cache-aside", "event-driven"]
updated: 2026-12-01
---

# 캐시와 DB 정합성

## 핵심 정의
상품 가격을 DB에서 100원에서 80원으로 내린 뒤에도 캐시에 100원이 남으면, 같은 상품 조회에 서로 다른 가격이 보인다. 캐시와 DB 정합성(consistency)을 설계할 때는 어느 요청이 이 오래된 값(stale data)을 읽을 수 있는지, 얼마 동안 허용할지, 무엇을 계기로 다시 80원이 되는지 정한다.

강한 일관성(strong consistency)이 필요하면 캐시를 포함한 읽기·쓰기 프로토콜 전체를 검증해야 한다. 두 저장소의 쓰기를 원자적으로 묶는 것만으로 모든 읽기 경쟁이 해결되지는 않는다. 권위 있는 DB에서 조건을 검사하거나 버전·lease로 오래된 캐시 채우기를 거부하는 방법도 있다. 일반적인 비동기 무효화 캐시는 일정한 stale window를 허용한다.

## 동작 원리 / 구조

### 대표 패턴 비교

| 패턴 | 원본 DB와 캐시가 달라질 수 있는 지점 |
|---|---|
| Cache-Aside | DB 커밋 후 캐시를 지우기까지 이전 값이 남는다. 삭제 뒤에도 진행 중인 읽기가 구값을 다시 채울 수 있다. |
| Write-Through | 쓰기 경로가 캐시와 DB의 반영을 기다린다. 한쪽만 반영한 뒤 실패했을 때 복구 방법과 별도 DB 쓰기 경로를 확인한다. |
| Write-Behind | 캐시·큐가 승인한 쓰기가 아직 DB에 없을 수 있다. 복구할 기록이 사라지면 그 쓰기는 유실될 수 있다. |
| Read-Through | 미스 때 캐시 계층이 DB를 조회해 적재한다. 동시 쓰기와의 정합성은 별도 쓰기·무효화 정책에서 결정한다. |

다음은 애플리케이션이 DB 커밋을 확인하고 Redis 키를 지우는 Cache-Aside 쓰기 경로다.

```mermaid
sequenceDiagram
    accTitle: 상품 변경 커밋 뒤 캐시 항목을 지우는 쓰기 경로
    accDescr: 애플리케이션이 DB를 갱신하고 커밋 성공을 확인한 다음 Redis의 캐시 키를 삭제한다. 새 값은 다음 읽기에서 채워진다.
    participant App
    participant Cache as Redis
    participant DB

    App->>DB: UPDATE 실행
    DB-->>App: 커밋 완료
    App->>Cache: DEL key (무효화)
    Note over App,Cache: 갱신이 아니라 삭제 후<br/>다음 조회 시 재적재
```

### 왜 "갱신"이 아니라 "삭제"인가
DB에는 A의 가격 80, B의 가격 60이 차례로 커밋됐다고 하자. B가 먼저 캐시에 60을 쓴 뒤 A의 지연된 쓰기가 도착하면 캐시는 80으로 되돌아간다. 두 쓰기가 각각 키를 지우면 어느 쪽이 늦어도 80을 직접 덮어쓰지 않는다. 다만 이전 가격을 이미 읽어 둔 요청은 키를 다시 채울 수 있다.

### 대표적인 정합성 붕괴 시나리오 (Cache-Aside)
독자가 100을 읽고 아직 캐시에 채우기 전에 작성자가 80을 커밋한다. 작성자가 키를 두 번 지우더라도, 독자의 재적재가 마지막 삭제보다 늦으면 100이 살아난다.

```mermaid
sequenceDiagram
    accTitle: 과거 가격 100이 변경 후 캐시에 되살아나는 순서
    accDescr: 읽는 쪽은 미스 뒤 가격 100을 가져온다. 쓰는 쪽이 80을 커밋하고 캐시를 지운 뒤 이전 읽기가 100을 저장한다. 두 번째 삭제가 더 늦으면 100을 지우지만 저장이 그 뒤면 구값이 남는다.
    participant R as Reader
    participant W as Writer
    participant DB
    participant C as Cache
    R->>C: GET 상품 (miss)
    R->>DB: 이전 가격 100 읽음
    W->>DB: 가격 80으로 UPDATE 후 COMMIT
    W->>C: 1차 DEL
    R->>C: 앞서 읽은 100을 늦게 SET
    Note over C: DB는 80, 캐시는 100
    W->>C: 지연 뒤 2차 DEL
    Note over R,C: 이 예에서는 100이 제거된다. Reader의 SET이 2차 DEL 뒤로 밀리면 다시 남는다.
```

### 트랜잭션 커밋 이전 무효화 문제
DB가 커밋되기 전에 캐시를 지우면 다른 읽기가 구값을 다시 채울 수 있다. DB가 롤백돼도 이미 지운 캐시는 돌아오지 않는다.

Spring에서는 `TransactionSynchronizationManager`의 `registerSynchronization`으로 커밋 뒤 삭제할 콜백을 등록할 수 있다. 이벤트로 분리하면 `@TransactionalEventListener`의 `phase`를 `AFTER_COMMIT`으로 정한다. 커밋 직후 프로세스가 종료되면 내부 콜백은 유실될 수 있으므로, 꼭 전달할 무효화 이벤트는 outbox/CDC와 재시도로 복구한다.

**트랜잭션 연동 캐시도 메서드에 따라 반영 시점이 다르다.** Spring Framework 7.1.0에서 `ConcurrentMapCache`를 `TransactionAwareCacheDecorator`로 감쌌다. H2 2.4의 JDBC 트랜잭션 안에서 상품 7의 가격을 100에서 80으로 바꾸고 아래 연산을 각각 실행한 뒤 롤백했다. DB의 최종 가격은 모두 100이다.

| 캐시 연산 | 호출 직후 | DB 롤백 후 |
|---|---|---|
| 기존 100에 `put(7, 80)` | 100 | 100 |
| 빈 키에 `get(7, loader)` | 80 | 80 |
| 기존 100에 `evict(7)` | 100 | 100 |
| 기존 100에 `evictIfPresent(7)` | 미스 | 미스 |

로더는 **같은 트랜잭션**에서 DB 가격을 읽어 즉시 적재했다. 그래서 롤백된 가격 80이 캐시에 남았다. `put`·`evict`·`clear`는 커밋 성공 뒤 실행하지만 `get(key, loader)`와 `putIfAbsent`는 대상 캐시에 즉시 위임한다.

`@CacheEvict(beforeInvocation = true)`는 이 데코레이터를 사용해도 `evictIfPresent`로 즉시 삭제한다. `allEntries = true`인 경우에도 즉시 연산인 `invalidate`를 호출한다. 선언적 캐시에서 메서드 호출 전후와 DB 커밋 전후는 각각 다른 경계다. 기본 `beforeInvocation = false`의 무효화를 커밋 뒤로 미루려면 호출 시점에 트랜잭션 연동 캐시가 활성 트랜잭션에 참여하고 있는지 확인한다.

## 실무 관점
- **TTL의 기준 시점**. TTL은 캐시에 적재한 사본의 수명을 제한한다. 만료 뒤 지연 복제본에서 구값을 다시 읽거나 기존 TTL을 반복 연장하면, DB 커밋부터 잰 구값 노출 시간은 TTL을 넘을 수 있다.
- **Cache-Aside + 커밋 후 삭제**는 DB를 원본으로 삼는 경로에서 검토할 수 있다. Write-Through/Write-Behind는 업무 원장의 내구성·허용 지연·캐시 장애·쓰기 실패 후 복구 요구에 따라 선택한다. 비동기 반영을 쓰면 승인된 쓰기의 내구성 있는 보관과 재시도·중복 처리를 설계한다.
- **두 번째 삭제 시점**. 너무 일찍 지우면 늦은 읽기가 뒤늦게 구값을 넣는다. 너무 늦게 지우면 이미 채운 최신값까지 비워 다음 읽기가 다시 DB로 간다.
- **흔한 실수**: 캐시 삭제 실패(네트워크 타임아웃 등)를 무시하고 넘어가는 코드. DB는 커밋됐는데 캐시 삭제가 실패하면 캐시에는 TTL·후속 무효화가 없으면 구값이 계속 남는다. 재시도 큐(retry queue)나 메시지 브로커(Kafka 등)를 통한 비동기 무효화 이벤트 발행으로 보완해야 한다.
- **캐시 스탬피드(cache stampede)와의 혼동 주의**: 정합성 문제(잘못된 값)와 스탬피드(대량 미스로 인한 부하 폭증)는 다른 문제다. 뮤텍스나 분산 락으로 스탬피드를 막더라도 정합성 문제는 별도로 설계해야 한다.
- **모니터링 포인트**: 캐시 히트율(hit ratio)뿐 아니라 "무효화 실패율", "무효화 후 재적재까지의 지연"을 별도로 관측해야 정합성 붕괴를 조기에 감지할 수 있다.

## 심화 Q&A

### Q. Cache-Aside 패턴에서 캐시를 삭제하지 않고 갱신(update)하는 방식을 쓰면 안 되는 이유는?
각 쓰기가 DB 커밋 순서를 나타내는 버전을 가지고, 캐시가 오래된 버전을 원자적으로 거부한다면 갱신도 가능하다. 단순 `SET`은 마지막에 도착한 값을 보존한다. 캐시에 도착한 순서가 DB 커밋 순서와 다르면 최종 가격도 달라진다. 단순 삭제는 쓰는 쪽에서 이전 값을 넣지 않지만, 읽는 쪽의 지연된 재적재는 따로 막아야 한다.

### Q. 지연 이중 삭제(delayed double delete)로도 완벽히 막지 못하는 경우는?
1차 삭제와 재적재 사이에 지연 시간보다 더 긴 지연을 가진 리더(reader)가 존재하거나, DB 자체가 읽기 전용 복제본(read replica)에서 읽고 있어 복제 지연(replication lag)이 지연 삭제 시간보다 길 경우다. 고정 지연은 이러한 경쟁의 확률을 줄일 뿐 상한 없는 지연을 해결하지 못한다. 더 강한 보장이 필요하면 버전·lease 기반 stale set 방지나 권위 있는 DB 읽기를 설계한다.

### Q. DB와 캐시에 모두 쓰는 경로에서는 어느 쪽의 실패가 호출자에게 보이는가?
Write-Through의 정상 응답은 캐시 계층이 DB 쓰기를 완료한 뒤에 온다. DB가 먼저 성공하고 캐시 갱신이 실패한 경우에는 요청 실패나 타임아웃만 보고 DB까지 롤백됐다고 판단하면 안 된다. 재시도 전 원본 결과를 확인하거나 같은 요청을 다시 받아도 안전한 쓰기로 설계한다. 반대로 Cache-Aside의 조회는 DB 폴백을 둘 수 있지만, 그 동작과 처리량은 애플리케이션이 명시해야 한다.

### Q. 트랜잭션 커밋 전에 캐시를 삭제하면 어떤 문제가 생기는가?
롤백이 발생하면 DB는 변경되지 않았는데 캐시만 지워진 상태가 되어, 이후 조회가 DB의 원래(정상) 값을 재적재하므로 결과적으로는 큰 문제가 안 될 수도 있다. 하지만 더 위험한 경우는 커밋 전 삭제 직후 다른 트랜잭션이 구값을 재조회해 캐시에 채우는 레이스로, 이후 원래 트랜잭션이 커밋되어도 캐시에는 구값이 TTL·후속 무효화까지 남는다. 그래서 반드시 커밋 이후 삭제(after commit)를 기본 원칙으로 삼는다.

### Q. 강한 일관성이 꼭 필요한 데이터(잔액, 재고 등)는 캐시를 아예 쓰면 안 되는가?
표시용 캐시는 사용할 수 있지만 잔액·재고의 최종 판단은 권위 있는 저장소에서 조건부 UPDATE·제약·적절한 격리로 수행하는 것이 한 방법이다. Redis 선차감 후 DB 비동기 반영은 별도의 쓰기 원장 설계이며, Redis failover 유실·중복 이벤트·재처리·대사까지 해결해야 한다. DECR의 단일 명령 원자성과 주기적 대사만으로 DB와의 강한 일관성이 생기지 않는다.

### Q. 메시지 브로커(Kafka 등)를 이용한 이벤트 기반 무효화가 폴링/직접 삭제 방식보다 나은 점은?
DB 변경 이벤트(CDC, Change Data Capture)를 기반으로 캐시 무효화를 트리거하면 애플리케이션 코드에서 무효화 로직을 누락할 위험이 줄고, 여러 서비스/인스턴스가 동일한 이벤트를 구독해 각자 캐시를 정리할 수 있어 멀티 캐시 계층 환경에서 일관성 전파가 쉬워진다. 다만 이벤트 발행 지연만큼 stale window가 늘어나는 트레이드오프가 있다.

### Q. 캐시 값에 버전만 붙이면 오래된 재적재를 모두 막을 수 있는가?
A. 아니다. 현재 캐시 버전과 비교해 더 큰 버전만 쓰는 방식도 키가 삭제·축출된 뒤에는 비교 기준이 사라진다. 예를 들어 DB 버전 12의 무효화로 키가 지워진 뒤 지연된 버전 11 조회가 빈 키를 채우면 다시 구값이다. 무효화 세대(generation)나 최소 허용 버전을 별도로 유지하고, 읽기 시작 시 받은 세대와 적재 직전 세대가 같은지 원자적으로 검사하는 설계가 가능하다. 세대 정보의 만료·축출·failover 유실도 다뤄야 한다.

상품 가격 예제를 SQLite와 Redis 8.12.0으로 비교했다. 두 경우 모두 독자 A가 DB에서 100을 읽은 뒤 작성자 B가 80을 커밋했다. B는 Redis의 한 트랜잭션에서 `generation:7`을 증가시키고 `price:7`을 삭제했다.

| 뒤늦은 A의 적재 방식 | A의 적재 직후 상태 |
|---|---|
| `SET price:7 100` | `OK` → DB 80, 캐시 100 |
| DB를 읽기 **전** 같은 연결에서 `WATCH generation:7`, 읽은 뒤 `MULTI`·`SET`·`EXEC` | `EXEC`가 null → DB 80, 캐시 미스 |

두 번째 경로가 막은 것은 **다음 요청을 위한 구값 적재**다. 이미 100을 읽은 A의 응답까지 80으로 바뀌지는 않는다. 이 실험은 DB 커밋 이후 Redis 무효화가 전달된 경우이며, 전달 실패·세대 키 유실은 별도 복구 경로가 필요하다.

Redis의 client-side caching 문서는 조회 중임을 나타내는 표시를 먼저 두고 무효화가 그 표시를 지우면 뒤늦은 응답을 적재하지 않는 방법을 설명한다. 이를 DB 캐시에 적용하려면 DB 변경과 무효화 전달 경계까지 추가로 검증해야 하며, 이 표시만으로 강한 일관성이 완성되지는 않는다.

## 관련 개념
- [분산 락](분산%20락.md)
- [캐시 스탬피드](../캐시%20전략/캐시%20스탬피드.md)
- [CQRS 패턴](../../시스템%20설계/아키텍처%20패턴/CQRS%20패턴.md) / [이벤트 소싱](../../메시지%20큐/이벤트%20기반%20아키텍처/이벤트%20소싱.md)

## 참고 자료

- [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) — 패턴 정의·정합성 비보장·DB 갱신 후 무효화.
- [Scaling Memcache at Facebook](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) — NSDI 원 논문, stale set 경쟁과 lease.
- [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — Spring Framework: AFTER_COMMIT와 트랜잭션 이벤트.
- [TransactionAwareCacheDecorator 구현](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context-support/src/main/java/org/springframework/cache/transaction/TransactionAwareCacheDecorator.java) — Spring Framework 7.1.0의 커밋 후 지연 연산과 `get(key, loader)` 즉시 위임 경로.
- [CacheAspectSupport](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context/src/main/java/org/springframework/cache/interceptor/CacheAspectSupport.java#L673-L691) · [AbstractCacheInvoker](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context/src/main/java/org/springframework/cache/interceptor/AbstractCacheInvoker.java#L163-L196) — Spring Framework 7.1.0의 호출 전 무효화와 즉시 연산 선택.
- [Transactional Outbox Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — DB·이벤트 이중 쓰기, 재시도와 멱등 소비.
- [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) — 비동기 복제와 failover 유실.
- [Redis WATCH](https://redis.io/docs/latest/commands/watch/) — 한 연결에서 감시하는 키가 바뀌면 이후 EXEC가 중단되는 조건.
- [Redis Client-side Caching: Avoiding Race Conditions](https://redis.io/docs/latest/develop/reference/client-side-caching/#avoiding-race-conditions) — 무효화보다 늦은 GET 응답과 적재 중 표시의 제거.
