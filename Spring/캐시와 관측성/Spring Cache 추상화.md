---
category: "Spring/캐시와 관측성"
tags: ["spring", "cache", "aop", "spel", "redis", "transaction"]
aliases: ["Spring Cache", "스프링 캐시", "Cacheable", "CacheEvict"]
updated: 2026-12-20
---

# Spring Cache 추상화

## 핵심 정의
Spring Cache 추상화(Cache Abstraction)는 메서드 결과의 조회·갱신·제거를 선언한다. 기본 프록시는 가로챈 호출의 키를 계산해 `CacheManager`가 제공하는 캐시에 연결한다. Caffeine·Redis·Ehcache 같은 구현이 실제 값을 읽고 저장한다.

책 7번을 처음 조회했을 때 결과가 비었다. 그 뒤 책을 등록하고 다시 읽었는데도 결과가 비어 있다면 [[#키가 없을 때와 null이 저장됐을 때|첫 조회의 빈 결과까지 저장했는지]] 확인한다.

같은 책을 고쳤는데도 이전 값이 보인다면 [[#책 7번을 지웠는데 이전 값이 다시 보인다면|저장할 때와 지울 때의 키]]를 비교한다. 반대로 저장에 실패한 값이 보이면 [[#DB 롤백 뒤 캐시에는 어떤 가격이 남는가?|DB 롤백 전에 캐시가 바뀐 순서]]를 추적한다.

## 동작 원리 / 구조

### 프록시 기반 인터셉션 흐름

동기 `findBook(7L)` 호출은 프록시의 `CacheInterceptor`를 거친다. 캐시 사용 조건이 충족되고 `books` 캐시의 조회와 저장 자체는 성공한다고 가정한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 25
    nodeSpacing: 16
---
flowchart TD
    accTitle: 책 7번의 캐시 적중, 미적중과 메서드 실행 오류
    accDescr: findBook(7L)의 호출을 가로챈 CacheInterceptor가 키를 구해 books 캐시를 조회한다. 적중하면 저장값을 반환한다. 미적중이면 메서드를 실행해 정상 결과를 저장하고 반환한다. 실행 중 예외는 저장 없이 전달된다.
    I["findBook(7L) 호출<br/>→ books의 키 7L 조회"]
    I -->|적중| H["캐시값 반환"]
    I -->|미적중| M["메서드 실행"]
    M -->|성공| W["결과 저장·반환"]
    M -->|예외| X["저장 없이 예외 전달"]
```

`@EnableCaching`을 선언하면 Spring이 `@Cacheable` 등이 붙은 빈에 대해 프록시를 생성한다. 다른 Spring AOP 기반 기능(`@Transactional` 등)과 마찬가지로 **같은 클래스 내부 self-invocation은 프록시를 거치지 않아 캐싱이 적용되지 않는다.**

### 키가 없을 때와 null이 저장됐을 때

책 7번이 없는 상태에서 `Optional<Book>`을 반환하는 `findBook(7L)`을 호출했다. 첫 조회는 두 경우 모두 `Optional.empty()`다. 이어서 저장소에 책 7번을 등록하고 같은 조회를 반복했다. Framework 7.1.0에서 null 저장을 허용하는 `ConcurrentMapCacheManager`로 확인한 결과다.

| 빈 결과 정책 | 책 등록 뒤 두 번째 조회 |
|---|---|
| null 저장 | 빈 결과 유지 · 저장소 호출 총 1회 |
| `unless`로 저장 제외 | 책 7번 반환 · 저장소 호출 총 2회 |

첫 조회 직후에 `cache.get(7L)`로 확인하면 키가 없을 때는 `null`을 받는다. null을 저장했을 때는 `ValueWrapper`가 있고 그 안의 값이 `null`이다. 타입을 함께 넘기는 `cache.get(7L, Book.class)`는 두 경우 모두 `null`이므로 적중 여부를 구분할 수 없다. 테스트에서는 [[단위 테스트와 통합 테스트 경계#책 제목을 지정했는데 테스트에서 null이 나온다면|spy에 반환값을 지정하는 단계에서 이미 캐시를 채운 경우]]도 있다.

### 주요 애너테이션

| 애너테이션 | 메서드 호출과 캐시 |
|---|---|
| `@Cacheable` | 히트하면 저장값 반환. 미스일 때 실행해 결과 저장 |
| `@CachePut` | 항상 실행하고 반환값으로 갱신 |
| `@CacheEvict` | 항목 제거. void 메서드에도 적용 가능 |
| `@Caching` | 한 메서드에 여러 규칙을 조합 |

`@CacheEvict`는 기본적으로 메서드가 정상 반환한 뒤 제거한다. `beforeInvocation`으로 호출 전 제거를, `allEntries`로 해당 캐시 전체 제거를 선택할 수 있다.

### key와 condition/unless의 평가 시점

- **호출 전**에 `@Cacheable`의 `condition`이 참이면 `key`로 캐시를 조회한다.
- **호출 후**에 `unless`가 참이면 결과를 저장하지 않는다. `@CachePut`과 `beforeInvocation=false`인 `@CacheEvict`는 키를 정할 때도 반환값(`#result`)을 쓸 수 있다.

앞의 책 조회처럼 반환형이 `Optional<Book>`이면 `#result`에는 책 객체 또는 `null`이 들어간다. `unless = "#result == null"`을 두면 빈 결과를 건너뛴다. 빈 결과도 저장한다면 새 책을 등록한 뒤 언제부터 조회할 수 있을지 [[#캐시의 공유 범위와 장애 처리|유효 시간(Time to Live, TTL)과 무효화 방식]]을 정한다.

주문 서비스에서는 고객별 목록을 캐시한다. 빈 목록은 저장하지 않고, 주문을 수정하면 그 고객의 목록을 제거한다. `#customerId`와 `#order`를 쓰려면 Java 컴파일 옵션 `-parameters`로 인자 이름을 보존한다. 위치 별칭 `#p0` 또는 `#a0`로 첫 인자를 참조할 수도 있다.

```java
@Cacheable(
    cacheNames = "orders",
    key = "#customerId",
    condition = "#customerId != null",
    unless = "#result == null || #result.isEmpty()"
)
public List<Order> findByCustomerId(Long customerId) {
    return orderRepository.findAllByCustomerId(customerId);
}

@CacheEvict(cacheNames = "orders", key = "#order.customerId")
public void updateOrder(Order order) {
    orderRepository.save(order);
}
```

#### 인자 이름을 보존하지 않고 컴파일하면
Framework 7.1.1에서 위 두 메서드를 `-parameters` 없이 컴파일했다. 고객 11의 주문 목록은 `[7]`이고, 저장소는 호출 횟수를 기록하는 테스트 대역이다.

1. `findByCustomerId(11L)`을 두 번 호출했다. `#customerId != null`이 거짓이어서 저장소를 두 번 읽었고 캐시는 비어 있었다.
2. `updateOrder(order)`는 저장소의 `save()`를 한 번 실행했다. 그 **뒤에** 제거할 키 `#order.customerId`를 계산하다 `SpelEvaluationException`이 발생했다.

`-parameters`를 켜거나 두 메서드에서 `#customerId`를 `#p0`, `#order.customerId`를 `#p0.customerId`로 바꾸면 조회는 한 번, 갱신 뒤 키 제거도 성공했다. 실제 DB 커밋 여부는 이 메서드를 감싸는 트랜잭션에서 확인한다.

#### 주문의 고객이 바뀌면 지워야 할 키
이 코드는 고객 ID가 유지되는 변경에 맞는다. 고객 11의 주문 7을 고객 22로 옮기면 어느 목록을 지워야 할까? Framework 7.1.1의 `ConcurrentMapCacheManager`에서 두 고객을 먼저 조회했다. 11의 목록은 `[7]`로 캐싱했고 22의 빈 목록은 `unless`로 저장을 건너뛰었다.

| 주문 이동 뒤 지운 키 | 고객 11 재조회 | 고객 22 재조회 |
|---|---|---|
| 새 키 22만 | `[7]` | `[7]` |
| 11과 22 모두 | `[]` | `[7]` |

첫 행에서 11의 캐시가 남아 같은 주문이 두 고객에게 보였다. 이전 고객 ID를 변경 전에 확보하고 `@Caching`으로 두 제거 작업을 묶으면 두 번째 결과를 얻는다.

```java
@Caching(evict = {
    @CacheEvict(cacheNames = "orders", key = "#oldCustomerId"),
    @CacheEvict(cacheNames = "orders", key = "#order.customerId")
})
public void moveOrder(Long oldCustomerId, Order order) {
    orderRepository.save(order);
}
```

### 키 생성 전략

`SimpleKeyGenerator`는 인자가 없으면 `SimpleKey.EMPTY`, 단일 비배열·비null 인자는 그 객체, 그 외에는 인자를 담은 `SimpleKey`를 사용한다. 다중 인자 자체가 불안정한 것은 아니다. 키의 equals/hashCode, 가변 객체 여부와 같은 캐시를 쓰는 다른 메서드의 충돌을 확인하고, 의미 있는 일부 인자나 버전·테넌트 경계를 표현해야 할 때 명시적 key를 사용한다.

기본 키에는 메서드 이름이 들어가지 않는다. Framework 7.0.9·7.1.0의 `ConcurrentMapCacheManager`에서 문자열을 반환하는 두 메서드를 같은 `books` 캐시에 연결했다. 매번 빈 캐시에서 `findBook(7L)`로 `Book 7`을 저장한 뒤 `findTitle(7L)`을 호출했다.

| 제목 조회에 쓴 키 | 반환값 · 제목 조회 본문 |
|---|---|
| 기본 `7L` | `Book 7` · 실행 0회 |
| 명시적 `title:7` | `Title 7` · 실행 1회 |

제목 조회에 `key = "'title:' + #p0"`를 지정하니 같은 `books`에 `7L`의 `Book 7`과 `title:7`의 `Title 7`이 각각 남았다.

#### 책 7번을 지웠는데 이전 값이 다시 보인다면

각 행에서 `@Cacheable("books")`가 붙은 `findBook(long id)`로 `Book 7`을 캐시하고 원본만 `New`로 바꿨다. 캐시에서 키를 지운 뒤 `findBook(7L)`로 다시 읽었다.

Framework 7.1.1의 `ConcurrentMapCacheManager`와 Spring Data Redis 4.2.1의 `RedisCacheManager`를 비교했다. Redis 8.12.2에서는 기본 키 변환을 쓰고, 삭제가 끝난 뒤 읽도록 캐시 쓰기 설정에 `immediateWrites()`를 적용했다.

| 삭제 호출 | JVM 맵 | Redis |
|---|---|---|
| `evict(7)` | `Book 7` | `New` |
| `evict("7")` | `Book 7` | `New` |
| `evict(7L)` | `New` | `New` |

맵에 저장한 키는 `Long`이다. `Integer`인 `7`과 문자열 `"7"`은 다른 키다. Redis에서는 셋 다 `books::7`로 변환됐다. 저장과 삭제에 쓰는 ID 타입을 맞추고, 키가 같은데도 이전 값이 보이면 [[#삭제 호출이 돌아온 직후 Redis에 키가 남을 수 있을까?|삭제가 끝나는 시점]]을 확인한다.

### CacheManager와 실제 백엔드

| 캐시 관리자 | 값이 저장되는 위치 |
|---|---|
| `ConcurrentMapCacheManager` | 현재 JVM의 맵 |
| `CaffeineCacheManager` | 현재 JVM의 Caffeine 캐시 |
| `RedisCacheManager` | 여러 인스턴스가 접근하는 Redis |

위 호출 흐름에서 캐시 인터셉터는 캐시 이름을 사용해 작업할 `Cache`를 얻는다. 기본 해석기는 `CacheManager`에 해당 이름으로 캐시를 요청한다.

`@EnableCaching` 등으로 캐시 기능을 켜고 사용자 정의 `CacheManager`/`CacheResolver`가 없는 경우 Boot가 클래스패스와 제공자 우선순위에 따라 관리자를 구성한다. 여러 라이브러리가 있으면 특정 하나가 있다는 이유만으로 선택을 단정하지 말고 실제 빈 또는 `spring.cache.type`으로 확인한다.

#### 반환받은 목록을 바꿨는데 다음 조회에도 보인다면

`@Cacheable("books")` 메서드가 문자열 하나를 담은 `ArrayList`를 반환한다. 첫 조회에서 받은 목록에 호출자가 `"B"`를 추가하고 같은 키로 다시 조회했다. Framework 7.1.1의 `ConcurrentMapCacheManager`에서 두 설정 모두 본문은 한 번만 실행됐다.

| 저장 방식 | 호출자가 수정한 목록 | 같은 키 재조회 |
|---|---|---|
| 기본값 | `[A, B]` | `[A, B]` |
| 값 복사 | `[A, B]` | `[A]` |

기본 설정에서는 캐시와 호출자가 같은 목록을 참조한다. `setStoreByValue(true)`는 직렬화할 수 있는 값을 복사해 보관한다. 공유해도 안전한 불변 데이터를 캐시하거나, 호출자가 수정할 때 별도 사본을 만든다.

### 두 캐시 중 하나에만 값이 있을 때

동기 조회 메서드의 `@Cacheable`에 `books-first`, `books-second` 순서로 캐시를 지정했다. Framework 7.0.9·7.1.0의 `ConcurrentMapCacheManager`에서 각 상태로 `find(7L)`을 호출했다. 두 경우 모두 반환값은 `Book 7`이었다.

| 조회 전 | 실제 메서드 실행 | 조회 뒤 |
|---|---:|---|
| 둘째에만 `Book 7` | 0회 | 첫째는 비어 있음 · 둘째는 `Book 7` |
| 둘 다 비어 있음 | 1회 | 둘 다 `Book 7` |

7.1.0 공식 가이드는 한 캐시에서 적중하면 다른 캐시도 갱신된다고 설명한다. 위 동기 구성에서 `CacheAspectSupport`는 전체 미적중일 때만 `@Cacheable` 저장 요청을 만들었다.

## 실무 관점

### 캐시의 공유 범위와 장애 처리

- **공유 범위** — 여러 서버가 각자의 Caffeine 캐시를 쓰면 같은 키의 값이 서버마다 다를 수 있다. [[캐시와 DB 정합성|이전 값을 허용할 시간과 재조회 비용]]에 따라 TTL, 무효화 이벤트, 외부 공유 캐시를 선택한다.
- **null 캐싱** — [[#키가 없을 때와 null이 저장됐을 때|책 7번 예제]]처럼 빈 결과를 저장하면 반복 DB 조회를 줄일 수 있다. 새 레코드를 만들면 해당 키를 제거하거나 짧은 TTL을 둔다. null 저장을 끈 제공자는 저장 시 예외를 낼 수 있다. `unless = "#result == null"`은 저장 작업 자체를 건너뛴다.
- **자기 호출** — 캐시를 적용할 조회를 별도 빈에 두고 그 프록시를 통해 호출한다. `AopContext.currentProxy()`로 접근하려면 `exposeProxy=true`와 같은 스레드의 활성 프록시 호출 문맥이 필요하다.
- **캐시 장애** — 기본 `SimpleCacheErrorHandler`는 캐시 접근 예외를 호출자에게 던진다. `CacheErrorHandler`를 바꿔 [[#첫 캐시 조회가 실패해도 결과를 저장할까?|조회 오류를 허용하면]] DB 부하를 확인한다. 저장에 실패하면 같은 값의 조회가 반복되고 무효화에 실패하면 이전 값이 남을 수 있다.
- **동시성(cache stampede)** — `sync=true`는 일반 반환형의 `Cache.get(key, Callable)`, `CompletableFuture`의 `Cache.retrieve(key, Supplier)`처럼 제공자의 로딩 경로에 같은 키의 동시 요청 조정을 위임한다. 단일 캐시를 사용하며 `unless`나 다른 캐시 연산을 함께 지정할 수 없다. Caffeine의 동시 로딩 범위는 캐시 인스턴스다.

### Redis의 만료와 직렬화

같은 책 7번을 읽어도 **남은 유효 시간**이 달라질 수 있다. Spring Data Redis 4.2.1의 `RedisCacheConfiguration`으로 `books`의 TTL을 60초로 설정했다. Redis 8.12.2에서 `books::7`의 남은 시간을 매번 5초로 줄인 뒤 읽었다. 두 조회 경로의 값 직렬화는 문자열로 맞췄다.

| 읽기 시 연장 | 조회 경로 | 읽은 값 | 남은 시간 |
|---|---|---|---:|
| 끔 | 캐시 | `Book 7` | 약 5초 |
| 켬 | 캐시 | `Book 7` | 약 60초 |
| 켬 | 일반 `GET` | `Book 7` | 약 5초 |

`enableTimeToIdle()`을 켜면 `RedisCache.get(7L)`은 읽으면서 만료 시간도 갱신하는 `GETEX`를 사용한다. Redis 6.2 이상이 필요하다. 같은 키를 `StringRedisTemplate`으로 직접 읽으면 이 설정을 거치지 않는다.

`RedisCache`의 기본 값 직렬화는 JDK 직렬화다. JSON으로 바꿀 때는 타입 정보·호환성·역직렬화 허용 범위를 정한다. Spring Data Redis 4.0부터 Jackson 2용 `GenericJackson2JsonRedisSerializer`는 사용 중단 예정이며 Jackson 3용 대체 타입은 `GenericJacksonJsonRedisSerializer`다.

### DB 커밋과 캐시 변경 순서

활성 Spring 트랜잭션에서 `transactionAware()`로 구성한 `RedisCacheManager`는 일반 `put`·`evict`·`clear`를 성공 커밋 뒤에 호출한다. 즉시 결과가 필요한 `putIfAbsent`·`evictIfPresent`는 미루지 않는다. [[#DB 롤백 뒤 캐시에는 어떤 가격이 남는가?|상품 42의 가격 예제]]에서는 이 차이를 로컬 캐시로 볼 수 있다.

#### 빈 캐시에서 `sync=true`로 읽은 가격도 롤백될까?

상품 42의 가격을 JDBC 트랜잭션에서 100에서 120으로 바꿨다. 커밋 전에 같은 코드에서 `int`를 반환하는 `@Cacheable` 메서드로 가격을 읽었다. **캐시는 매번 비워 두고** 커밋과 롤백을 따로 실행했다.

Framework 7.1.1에서 Caffeine 3.3.1을 `TransactionAwareCacheManagerProxy`로 감쌌다. DB는 H2 2.5.252다. 롤백하면 DB는 100, 커밋하면 120이다.

| 설정 | 읽은 가격 | 롤백 뒤 캐시 | 커밋 뒤 캐시 |
|---|---:|---:|---:|
| 기본 조회 | 120 | 비어 있음 | 120 |
| `sync=true` · 동기 캐시 | 120 | 120 | 120 |
| `sync=true` · 비동기 캐시 | 100 | 100 | 100 |

- **기본 조회**는 호출자 스레드에서 120을 읽는다. 조회 뒤의 `put`을 데코레이터가 커밋까지 미루므로 롤백하면 값이 남지 않는다.
- **동기 캐시**에서 `sync=true`를 쓰면 `get(key, Callable)`이 실제 캐시로 바로 전달된다. 같은 트랜잭션에서 읽은 120을 즉시 저장해 **롤백 뒤에도 120**이 남았다.
- **비동기 캐시**에는 별도 워커를 실행기로 지정했다. 호출자는 결과를 기다리지만 워커에는 호출자의 JDBC 트랜잭션이 없어 100을 읽었다. 이번에는 **커밋 뒤에도 100**이 남았다.

#### 커밋 뒤 캐시 제거에서 예외가 난다면

이번에는 가격 100을 미리 넣고 `TransactionAwareCacheDecorator`로 감싼 로컬 캐시가 실제 제거 시 예외를 내도록 했다. DB 가격을 120으로 바꾸고 `evict`를 호출할 때는 정상 반환했다. 커밋 후 `afterCommit()`에서 제거를 시도하면서 호출자에게 예외가 전달됐다.

```text
DB 가격    100 → 커밋 → 120
캐시 가격  100 → 제거 실패 → 100
```

예외만 보고 가격 변경이나 결제를 다시 실행하면 이미 반영한 작업을 중복 처리할 수 있다. 원래 요청의 처리 상태와 멱등성을 확인하고 캐시 무효화를 별도로 재시도한다. 같은 커밋 후 작업도 [[Spring Event와 비동기 처리#Q. 첫 리스너가 실패하면 다음 리스너도 멈출까?|AFTER_COMMIT 리스너]]는 `afterCompletion`에서 실행돼 예외 전달 경로가 다르다.

#### 삭제 호출이 돌아온 직후 Redis에 키가 남을 수 있을까?

그럴 수 있다. 커밋 뒤에 삭제를 **요청하는 시점**과 Redis가 **요청을 처리하는 시점**은 다르다. Spring Data Redis 4.2.1의 기본 `RedisCacheManager.create(factory)`에 Lettuce 7.8.0을 사용했다. 비동기 삭제 명령이 Redis에 도착하기 직전에 전송을 보류하고 같은 키를 읽었다.

```text
books::7에 Book 7 저장
  → evict(7L) 반환
  → 조회 결과 Book 7
  → 보류한 삭제 명령 전송·완료
  → 조회 결과 미적중
```

다시 저장한 뒤 `evictIfPresent(7L)`를 호출하면 `true`를 반환했고 바로 미적중이었다. 이 구현은 즉시 제거 경로에서 Redis의 응답을 기다린다. 일반 쓰기까지 `immediateWrites()`로 바꾸면 호출 스레드가 그만큼 기다린다.

### 비동기 결과와 캐시 적재

#### 책 7번을 읽는 도중에 같은 요청이 들어오면

`CompletableFuture<String>`을 반환하는 메서드를 같은 키로 두 번 부르고 두 요청이 모두 끝난 뒤 한 번 더 불렀다. 첫 조회는 두 번째 호출이 돌아올 때까지 완료하지 않았다. Framework 7.1.1과 비동기 Caffeine 3.3.1에서 **메서드 본문의 누적 실행 횟수**를 셌다.

| 설정 | 완료값 | 두 호출 직후 | 세 번째 호출 뒤 |
|---|---|---:|---:|
| 기본 조회 | `Book 7` | 2회 | 2회 |
| `sync=true` | `Book 7` | 1회 | 1회 |
| `sync=true` | `null` | 1회 | 1회 |
| `sync=true` · null 저장 끔 | `null` | 1회 | 2회 |

기본 `@Cacheable`은 정상 완료한 값을 받아 `unless`를 평가하고 저장한다. 그 전에 온 두 번째 호출은 캐시를 채울 작업을 따로 시작했다.

`sync=true`에서는 처음 두 호출이 진행 중인 로드를 공유했다. 정상 완료한 `null`도 기본 설정에서는 저장한다. null 저장을 끈 마지막 행에서만 세 번째 호출이 다시 로드했다.

#### 지역별 가격을 캐시하려면 어디서 지역을 읽어야 할까?

책 7번의 예시 가격은 한국(`KR`) 100, 미국(`US`) 120, 지역을 모르면 150이다. `Mono<Integer>`를 반환하는 조회에 [[Spring WebFlux와 리액티브 스트림#WebClient의 두 호출에 요청 ID 전달하기|Reactor Context]]로 지역을 전달했다. 각 행은 빈 캐시에서 한국, 미국 순으로 조회한 결과다.

Framework 7.1.1, Reactor 3.9.1, 비동기 Caffeine 3.3.1에서 기본 키 생성을 사용했다. 가격을 계산할 때 지역을 어디서 읽는지와 캐시 키에 지역이 있는지를 따로 바꿨다.

| 캐시 키 | 지역 출처 | `sync` | 받은 가격 |
|---|---|---|---|
| 책 번호 | 문맥 | 끔 | 100 → 100 |
| 책 번호 | 문맥 | 켬 | 150 → 150 |
| 지역과 번호 | 문맥 | 켬 | 150 → 150 |
| 지역과 번호 | 인자 | 켬 | 100 → 120 |

첫 행은 캐시 키가 같아서 미국 요청에도 한국 가격을 반환했다. 순서를 바꿔 미국부터 조회하면 두 번 모두 120이었다.

둘째와 셋째 행에서는 캐시가 `Mono.toFuture()`로 별도로 구독했다. 그 구독에서 가격 계산 코드가 읽은 문맥에는 지역이 없었다. 셋째 행은 키를 나눠 **두 번 계산했지만 둘 다 기본 가격**이었다.

마지막 행은 캐시 프록시를 호출하기 전에 지역을 꺼냈다. 아래에서 `books`는 캐시가 적용된 서비스 빈이다. `price(String region, long id)`는 전달받은 지역으로 가격을 계산한다. 이 방식에서는 `sync`를 꺼도 100과 120을 받았다.

```java
Mono<Integer> price = Mono.deferContextual(ctx ->
    books.price(ctx.get("region"), 7L)
).contextWrite(ctx -> ctx.put("region", market));
```

#### 비동기 캐시를 구성할 때 확인할 점

- **리액티브 반환값** — Framework 6.1(Boot 3.2)부터 `Mono`의 값과 `Flux`가 완료된 후의 원소 목록을 캐시한다. 무한·대용량 `Flux`에는 적합하지 않다. `CompletableFuture`와 리액티브 결과의 캐싱에는 `Cache.retrieve` 지원이 필요하다.
- **Caffeine 비동기 모드** — Boot 4.2.0에서는 아래 프로퍼티가 자동 구성한 매니저에 적용된다. 미리 지정한 이름으로 만드는 캐시와 요청 때 만드는 캐시가 모두 대상이다. Boot 4.1.1에서는 `CaffeineCacheManager`용 `CacheManagerCustomizer`에서 `setAsyncCacheMode(true)`를 호출한다. 네이티브 캐시를 직접 등록할 때는 `AsyncCache`를 전달한다.

  ```properties
  spring.cache.caffeine.cache-mode=async
  ```
- **리액티브 반환 객체를 저장하는 호환 모드** — Framework 6.1.3에서 예전처럼 `Mono`나 `Flux` 객체 자체를 캐시하도록 선택할 수 있다. 애플리케이션을 시작할 때 테스트할 JVM에 다음 속성을 전달한다.

  ```text
  -Dspring.cache.reactivestreams.ignore=true
  ```

### 첫 캐시 조회가 실패해도 결과를 저장할까?

로컬 캐시가 비어 있는 상태에서 책 7번을 두 번 조회했다. 캐시는 첫 조회에서만 예외를 냈고 저장소는 정상 동작했다. Framework 7.0.9·7.1.0에서 `CacheErrorHandler`가 이 예외를 허용하도록 구성했다. 두 설정 모두 두 호출에 `Book 7`을 반환했다.

| 설정 | 첫 호출 뒤 캐시 | 두 호출의 저장소 조회 |
|---|---|---:|
| 기본 `sync=false` | `Book 7` | 1회 |
| `sync=true` | 비어 있음 | 2회 |

기본 설정은 조회 실패를 미적중으로 처리하고 저장소에서 받은 값을 별도 `put`으로 저장했다. `sync=true`는 조회와 로딩을 합친 캐시 호출이 실패해 저장소를 직접 읽었다. 이때 별도 `put`이 없어 첫 호출 뒤 캐시가 비어 있었고, 두 번째 호출에서 책을 다시 읽어 적재했다.

### 캐시 크기는 보이는데 적중·미적중이 빠지는 경우

Boot 4.2.0에서 `spring.cache.cache-names=books`로 Caffeine 캐시를 기동 시 만들었다. 책 7번을 먼저 읽고(`null`), 값을 넣은 뒤 다시 읽었다(`Book 7`). Caffeine 3.3.1과 Micrometer 1.18.0에서 두 구성의 조회 결과는 같았고, Actuator의 `metrics` 조회 결과는 달랐다.

두 경우 모두 `maximumSize=100`으로 두고 `recordStats`만 바꿨다.

| 통계 기록 | `cache.size` | `cache.gets` |
|---|---:|---|
| 꺼짐 | 1 | 지표 미등록 |
| 켜짐 | 1 | 적중 1회, 미적중 1회 |

Boot가 자동 구성한 Caffeine 매니저에서는 아래처럼 통계 기록을 켤 수 있다. `cache.gets`는 `result` 태그의 `hit`과 `miss`로 나뉜다. 크기는 보이고 조회 지표만 빠지면 제공자의 통계 설정을 확인한다.

```properties
spring.cache.caffeine.spec=maximumSize=100,recordStats
```

### DB 롤백 뒤 캐시에는 어떤 가격이 남는가?

상품 42의 가격 100을 캐시에 미리 넣었다. 하나의 JDBC 트랜잭션에서 가격을 120으로 바꾸는 `@CacheEvict` 메서드를 호출하고, 같은 트랜잭션에서 `@Cacheable`로 다시 읽은 뒤 롤백했다. Spring Framework 7.1.0과 H2에서 같은 로컬 캐시로 비교한 결과다.

| 캐시 구성 | 롤백 전 다시 읽은 가격 | 롤백 뒤 DB / 캐시 |
|---|---:|---|
| 일반 로컬 캐시 | 120 | 100 / 120 |
| 커밋 후 제거 | 100 | 100 / 100 |

일반 캐시는 메서드가 정상 반환하면 기존 값을 바로 제거했다. 두 번째 조회가 미커밋 가격 120을 캐시에 넣었고, DB 롤백 뒤에도 그 값이 남았다. `TransactionAwareCacheManagerProxy`로 감싼 구성에서는 제거를 커밋까지 미뤄 같은 트랜잭션의 두 번째 조회도 기존 캐시 100을 읽었다.

두 번째 구성에서 **커밋**으로 끝내자 DB 가격이 120이 되고 캐시 항목은 제거됐다. 그다음 조회가 DB에서 120을 읽어 다시 캐싱했다. 갱신 직후 같은 트랜잭션 안에서 최신 가격이 필요하다면, 그 읽기 경로가 기존 캐시를 거치는지 확인한다.

## 심화 Q&A

### Q. `@CachePut`도 붙어 있으면 캐시 적중 시 본문을 건너뛸까?
적용할 `@CachePut`이 있으면 본문을 실행한다. 예를 들어 책 7번이 이미 캐시에 있어도 갱신할 값을 얻으려면 메서드가 필요하다. 호출 전에 두 연산 중 하나만 적용된다고 판단할 수 있는 경우를 제외하면 조회와 갱신을 별도 메서드로 둔다.

### Q. 캐시를 메서드 호출 전에 비우는 경우는?
메서드가 실패하더라도 기존 값을 지워야 할 때 `@CacheEvict(beforeInvocation = true)`를 쓴다. 앞의 상품 42에 `TransactionAwareCacheManagerProxy`를 적용하고 `@CacheEvict`로 가격을 100에서 120으로 바꿨다. 이번에는 캐시를 다시 채울 수 있는 서비스 조회 없이 롤백했다. Framework 7.1.1과 H2 2.5.252에서 DB 가격은 두 경우 모두 100으로 돌아갔다.

바꾼 설정은 `@CacheEvict`의 `beforeInvocation`이다. 기본값 `false`는 `evict`를, `true`는 `evictIfPresent`를 호출한다.

| 설정값 | 제거 시점 | 롤백 뒤 캐시 |
|---|---|---|
| `false` | 커밋 뒤로 연기 | 100 |
| `true` | 호출 직전 | 비어 있음 |

호출 전 제거는 트랜잭션 인지 프록시에서도 **롤백으로 되돌아오지 않는다.** 다른 요청이 DB 커밋 전에 이전 가격을 읽어 캐시를 다시 채우는 경우도 따로 점검한다.

### Q. `sync=true`로 여러 서버의 중복 조회를 막을 수 있을까?
기본 Redis 설정에서는 같은 JVM에서도 중복 조회가 가능하다. `sync=true`는 동시 요청 조정을 캐시 제공자에게 맡긴다. Spring Data Redis 4.2.1의 기본 쓰기 구현은 잠금을 쓰지 않는다. 잠금을 켜면 `books` 전체가 하나의 잠금을 쓰므로 책 7번을 읽는 동안 8번 조회도 기다릴 수 있다. 로컬 Caffeine에서 로드를 공유하는 범위는 같은 캐시 인스턴스다.

### Q. 검색 결과가 둘 다 비었는데 캐시를 건너뛴 이유가 다를까?
`condition`은 조회에 앞서 캐시를 쓸지 결정하고, `unless`는 메서드 실행 뒤 결과를 저장할지 결정한다. 검색 메서드에 `condition = "#keyword.length() >= 2"`, `unless = "#result.isEmpty()"`를 적용했다. 빈 캐시에서 같은 검색어로 두 번 호출했을 때 Framework 7.1.0과 `ConcurrentMapCacheManager`에서 본 결과다.

| 검색어 | 첫 결과 | 두 호출 중 본문 실행 |
|---|---|---|
| `g` | 빈 목록 | 2회. 길이 조건에서 캐싱 제외 |
| `zz` | 빈 목록 | 2회. 반환 뒤 저장 제외 |
| `go` | `[Go]` | 1회. 두 번째는 캐시 적중 |

`g`는 캐시를 조회할 기회가 없었다. `zz`는 캐시를 조회했지만 빈 결과가 돌아와 저장하지 않았다.

### Q. `CompositeCacheManager`는 L1에 없는 키를 L2에서 찾을까?
첫 관리자가 해당 **캐시 이름**을 제공하면 거기서 선택이 끝난다. Framework 7.1.1의 `CompositeCacheManager`에 두 관리자를 순서대로 등록했다. 첫째는 `new ConcurrentMapCacheManager("books")`로 이름을 고정했다. 둘째에는 `books`와 `authors`를 만들고 각각 키 7에 `B`와 `A`를 넣었다.

| 이름 | 첫째 | 둘째 | 키 7 조회 |
|---|---|---|---|
| `books` | 빈 캐시 | `B` | 미적중 |
| `authors` | 캐시 없음 | `A` | `A` |

첫째만 기본 생성자 `new ConcurrentMapCacheManager()`로 바꾸면 두 조회 모두 미적중이다. 첫째가 `authors`까지 즉석에서 만들어 둘째 관리자에는 조회가 가지 않는다.

L1의 키가 비었을 때 L2에서 값을 꺼내 L1을 채우려면 그 조회·승격 경로를 별도 `Cache` 구현 등으로 구성한다. 이때 각 계층의 TTL, 변경 시 무효화 순서, L2 장애 시 동작도 함께 정한다.

### Q. 조회 도중 예외가 나면 다음 요청도 같은 예외를 받을까?
동기 조회에서 메서드가 던진 체크 예외는 호출자에게 전파되고 캐시에 남지 않는다. 같은 키의 다음 요청은 다시 조회한다. 일반 캐싱은 정상 결과를 저장하고, `CompletableFuture`가 예외로 완료되면 저장을 건너뛴다. Caffeine의 비동기 `sync=true` 경로에서는 같은 진행 중인 로드를 기다리는 호출들이 실패도 공유한다. 실패한 로드가 제거된 뒤 새 요청이 오면 다시 실행한다.

### Q. `Flux.take(1)`로 한 권만 읽으면 캐시에도 한 권만 남을까?
캐시를 채우는 구독이 계속되면 **세 권 모두** 남을 수 있다. Framework 7.1.1, Reactor 3.9.1, 비동기 Caffeine 3.3.1에서 빈 캐시로 시작했다. 책 제목 `A`, `B`, `C`를 하나씩 발행한 뒤 완료 신호를 보냈다. 호출자는 `take(1)`로 한 권만 받았다.

| 설정 | 호출자가 A를 받은 때 | 원본 구독 |
|---|---|---|
| 캐시 없음 | A 발행 직후 | A 뒤 취소 |
| 기본 캐싱 | A 발행 직후 | C까지 읽고 완료 |
| `sync=true` | 원본 완료 뒤 | C까지 읽고 완료 |

기본 캐싱에서는 호출자가 구독을 취소해도 목록을 모으는 구독이 남았다. `sync=true`는 목록이 완성된 뒤 그 목록에서 첫 값을 전달했다. 두 캐시 모두 같은 키로 전체 목록을 다시 요청하자 원본을 읽지 않고 `[A, B, C]`를 돌려줬다. 호출자가 받는 양과 캐시가 모으는 양을 구분해야 한다.

## 관련 개념
- [Cache-Aside와 Write-Through-Behind](../../캐시/캐시%20전략/Cache-Aside와%20Write-Through-Behind.md)
- [캐시와 DB 정합성](../../캐시/분산%20캐시%20이슈/캐시와%20DB%20정합성.md)
- [캐시 스탬피드](../../캐시/캐시%20전략/캐시%20스탬피드.md) — 하나의 인기 키가 만료된 순간 여러 서버에서 조회 메서드가 동시에 실행되는 상황을 다룬다.
- [로컬 캐시와 멀티레벨 캐시](../../캐시/캐시%20전략/로컬%20캐시와%20멀티레벨%20캐시.md)

## 참고 자료

Spring Framework 6.1–7.1의 캐시 추상화를 다룬다. Caffeine 자동 구성은 Boot 4.1.1·4.2.0, 로딩 경로는 Framework 7.0.9·7.1.0·7.1.1과 Caffeine 3.2.4·3.3.1 기준이다.

Redis 연동은 Spring Data Redis 4.x를 다룬다. 만료 시간과 키 변환 예제는 Spring Data Redis 4.2.1과 Redis 8.12.2를 썼다.

### 호출 가로채기와 캐시 키

- [Cache annotations — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/integration/cache/annotations.adoc) — 여러 캐시를 지정한 조회, 키 생성, sync와 리액티브 구독.
- [AopContext 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/aop/framework/AopContext.html) — 프록시 노출 설정과 호출 문맥.
- [Cacheable 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/cache/annotation/Cacheable.html) · [7.1.0 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/cache/annotation/Cacheable.html#sync()) — SpEL 인자·Optional·unless 계약과 `sync` 설정에 따른 읽기 오류 뒤 저장.
- [Cache 7.1.0 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/cache/Cache.html#get(java.lang.Object)) — 값 래퍼와 타입 지정 조회의 반환 계약.
- [MethodBasedEvaluationContext 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/expression/MethodBasedEvaluationContext.java) — 위치 별칭과 탐색된 인자 이름을 표현식 변수로 등록하는 순서.
- [Spring 7.0.9 리플렉션 인자 이름 조회 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/core/StandardReflectionParameterNameDiscoverer.html) — Java 컴파일 옵션 `-parameters` 기반 인자 이름 탐색.
- [SimpleKeyGenerator 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/SimpleKeyGenerator.java) · [ConcurrentMapCache 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/cache/concurrent/ConcurrentMapCache.java) — 단일 인자 키와 맵에서 제거할 키.
- [Caching 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/cache/annotation/Caching.java) — 여러 `@CacheEvict`를 묶어 지정하는 `evict` 속성.

### 캐시 선택과 장애 처리

- [ConcurrentMapCacheManager 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/cache/concurrent/ConcurrentMapCacheManager.java) — 참조 저장 기본값과 값 복사 시 직렬화 조건. [이름 고정 여부](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/concurrent/ConcurrentMapCacheManager.java#L55-L92)에 따른 [캐시 생성 경로](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/concurrent/ConcurrentMapCacheManager.java#L157-L163).
- [CompositeCacheManager 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/cache/support/CompositeCacheManager.java#L92-L100) — 캐시 이름으로 관리자 선택.
- [CacheAspectSupport 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/cache/interceptor/CacheAspectSupport.java) — 전체 미적중의 저장 요청, Future 성공 완료 시 저장, 동시 로드 위임과 리액티브 호환 옵션.
- [SimpleCacheErrorHandler 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/cache/interceptor/SimpleCacheErrorHandler.html) — 기본 캐시 오류 전파.

### 캐시 제공자 설정과 통계

- [Boot 4.2.0 Caching](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/io/caching.adoc) — 캐시 제공자 자동 구성과 Caffeine의 비동기 모드·커스텀 `AsyncCache`.
- [CaffeineCacheConfiguration 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-cache/src/main/java/org/springframework/boot/cache/autoconfigure/CaffeineCacheConfiguration.java) — 자동 구성된 관리자에 `CacheManagerCustomizer` 적용.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#miscellaneous) — Caffeine `cache-mode` 속성 도입.
- [Caffeine 캐시 메트릭 1.18.0](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.0/micrometer-core/src/main/java/io/micrometer/core/instrument/binder/cache/CaffeineCacheMetrics.java) — 통계를 끈 캐시에는 크기 지표만 등록.

### Redis 키와 만료·직렬화

- [RedisCache 4.2.1](https://github.com/spring-projects/spring-data-redis/blob/4.2.1/src/main/java/org/springframework/data/redis/cache/RedisCache.java#L384-L415) · [기본 키 설정](https://github.com/spring-projects/spring-data-redis/blob/4.2.1/src/main/java/org/springframework/data/redis/cache/RedisCacheConfiguration.java#L108-L116) — 키를 문자열로 바꾸고 캐시 이름을 붙이는 과정.
- [RedisCacheWriter 4.2.1](https://github.com/spring-projects/spring-data-redis/blob/4.2.1/src/main/java/org/springframework/data/redis/cache/RedisCacheWriter.java#L430-L460) · [기본 구현](https://github.com/spring-projects/spring-data-redis/blob/4.2.1/src/main/java/org/springframework/data/redis/cache/DefaultRedisCacheWriter.java#L418-L437) — 비동기 삭제와 즉시 삭제, `immediateWrites()`의 대기 비용.
- [Redis Cache](https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html) — Spring Data Redis의 writer 락·직렬화·TTL·`enableTimeToIdle()`과 Redis 6.2 `GETEX` 요구.
- [GenericJackson2JsonRedisSerializer](https://docs.spring.io/spring-data/redis/reference/api/java/org/springframework/data/redis/serializer/GenericJackson2JsonRedisSerializer.html) — Spring Data Redis 4.0에서 제거 예정으로 지정한 타입과 Jackson 3용 대체 타입.

### 트랜잭션과 캐시 변경

- [TransactionAwareCacheDecorator 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/cache/transaction/TransactionAwareCacheDecorator.html) — 커밋 후 반영과 즉시 연산 예외.
- [CacheAspectSupport 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/CacheAspectSupport.java) · [AbstractCacheInvoker](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/cache/interceptor/AbstractCacheInvoker.java) · [TransactionAwareCacheDecorator](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context-support/src/main/java/org/springframework/cache/transaction/TransactionAwareCacheDecorator.java) — `beforeInvocation`에 따른 제거 시점, `Flux`를 별도로 구독해 목록을 모으는 경로, `sync=true`에서 `Mono`를 Future로 변환하는 경로와 완료 대기.
- [TransactionAwareCacheDecorator 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-context-support/src/main/java/org/springframework/cache/transaction/TransactionAwareCacheDecorator.java) — 일반 put의 커밋 후 처리와 로더 호출의 직접 위임.
- [TransactionSynchronization.afterCommit 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronization.java#L135-L155) — 커밋 완료 후 콜백의 예외 전파.

### 비동기 값의 적재와 구독

- [Reactor Context 3.9.1](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/docs/modules/ROOT/pages/advancedFeatures/context.adoc) · [Mono 3.9.1](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java) — 구독별 문맥과 `toFuture()`가 시작하는 구독.
- [CaffeineCache 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context-support/src/main/java/org/springframework/cache/caffeine/CaffeineCache.java) · [7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context-support/src/main/java/org/springframework/cache/caffeine/CaffeineCache.java#L122-L158) — 비동기 조회·null 변환 및 일반 조회에서 사용하는 동기 뷰.
- [LocalAsyncCache 3.3.1](https://raw.githubusercontent.com/ben-manes/caffeine/v3.3.1/caffeine/src/main/java/com/github/benmanes/caffeine/cache/LocalAsyncCache.java) — 동기 뷰 로더의 실행기 사용과 실패한 로드 제거.
