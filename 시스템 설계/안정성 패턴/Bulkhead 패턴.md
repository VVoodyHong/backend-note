---
category: "시스템 설계/안정성 패턴"
tags: ["system-design", "resilience", "bulkhead", "fault-isolation", "resilience4j"]
updated: 2026-12-01
---

# Bulkhead 패턴

## 핵심 정의
벌크헤드(bulkhead) 패턴은 한 기능이 지연되더라도 다른 기능이 쓸 실행 자원을 남겨두는 방식이다. 예를 들어 느린 외부 API 호출에 할당할 스레드·커넥션·동시 실행 허가(permit) 수를 제한하면, 나머지 요청에 필요한 자원을 보호할 수 있다. 이름은 배의 방수 격실에서 왔다.

벌크헤드는 의존성별 자원 상한을 정한다. 서킷 브레이커(circuit breaker)는 실패율 같은 신호로 그 의존성에 새 호출을 보낼지 판단한다.

## 동작 원리 / 구조

### 배송이 느려졌을 때 결제 워커가 남는가?

배송 조회를 처리하는 C 요청이 오래 걸린다고 하자. 첫 그림에서는 배송 조회가 공유 풀을 채워 A와 B 요청도 대기한다. 두 번째 그림에서는 세 호출이 각자의 풀을 사용해 배송 조회가 쓸 수 있는 워커 수를 제한한다.

```mermaid
flowchart LR
    accTitle: 느린 배송 조회가 공유 스레드 풀을 차지한 경우
    accDescr: 세 종류의 요청이 같은 풀을 이용한다. 느린 의존성을 기다리는 작업이 풀을 소진하면 다른 두 요청도 실행 자리를 기다린다.
    subgraph "격리 없음"
        R1[요청 A] --> P[공유 스레드 풀]
        R2[요청 B] --> P
        R3[요청 C 느린 의존성] --> P
        P -.스레드 고갈.-> R1
        P -.스레드 고갈.-> R2
    end
```

```mermaid
flowchart LR
    accTitle: 결제·추천·배송 조회의 실행 풀을 분리한 경우
    accDescr: 배송 조회 풀이 찬 뒤에도 결제와 추천은 각각 배정된 풀이 남아 있다면 실행 자리를 얻을 수 있다.
    subgraph "벌크헤드 적용"
        A1[요청 A] --> PA[풀 A: 결제 서비스]
        B1[요청 B] --> PB[풀 B: 추천 서비스]
        C1[요청 C 느린 의존성] --> PC["풀 C: 배송 조회 (고갈)"]
    end
```

### 같은 호출 스레드를 쓸지, 별도 워커에서 실행할지

Resilience4j에서는 세마포어 구현이 `SemaphoreBulkhead`, 스레드 풀 구현이 `ThreadPoolBulkhead`다.

| 방식 | 배송 호출을 실행하는 곳 | 자리 부족 시 |
|---|---|---|
| 세마포어 | 허가를 얻은 호출 스레드 | `maxWaitDuration`까지 허가를 기다린다. 0이면 즉시 거부한다. |
| 스레드 풀 | 배송 전용 워커 | 기본 워커가 모두 바쁘면 유한 큐에 넣는다. 큐도 차면 최대 워커 수까지 늘리고 그 뒤에는 기본 정책에서 거부한다. |

세마포어는 스레드를 옮기지 않아 전환 비용이 작지만, 동기 I/O를 수행하는 동안 호출 스레드도 점유된다. 스레드 풀은 별도 워커와 큐를 관리한다. Resilience4j 2.3.0은 대기 자리가 있으면 `ArrayBlockingQueue`, 용량이 0이면 작업을 직접 넘기는 `SynchronousQueue`를 쓴다. 어느 방식이든 같은 DB 풀이나 힙까지 분리되지는 않는다.

```yaml
resilience4j:
  bulkhead:
    instances:
      recommendationService:
        max-concurrent-calls: 20
        max-wait-duration: 10ms
  thread-pool-bulkhead:
    instances:
      shippingLookup:
        core-thread-pool-size: 4
        max-thread-pool-size: 8
        queue-capacity: 20
```

위 `shippingLookup`에서 배송 요청을 하나씩 제출하고 앞선 작업이 끝나지 않게 한 결과다. Resilience4j 2.3.0과 2.4.0의 기본 거부 정책에서 같았다.

| 방금 제출한 요청 | 워커 수 | 큐 대기 | 이번 요청의 결과 |
|---|---:|---:|---|
| 4번째 | 4 | 0 | 기본 워커에서 실행 |
| 5번째 | 4 | 1 | 큐에 대기 |
| 24번째 | 4 | 20 | 큐의 마지막 자리 사용 |
| 25번째 | 5 | 20 | 새 워커에서 실행 |
| 28번째 | 8 | 20 | 마지막 추가 워커에서 실행 |
| 29번째 | 8 | 20 | 즉시 거부 |

29번째 제출은 `BulkheadFullException`으로 거부된다. `max-thread-pool-size: 8`이어도 5번째 요청은 기다린다. 큐가 찬 뒤 들어온 25번째 요청이 새 워커를 얻으므로, 먼저 제출한 5번째보다 먼저 실행될 수도 있다.

```java
@Bulkhead(name = "shippingLookup", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<ShippingStatus> lookup(String orderId) {
    // 메서드 본문은 THREADPOOL aspect가 선택한 worker에서 실행된다.
    return CompletableFuture.completedFuture(shippingClient.status(orderId));
}
```

위 예제는 Spring AOP 프록시를 통한 호출과 프로젝트의 `shippingClient`·`ShippingStatus`를 전제로 한다. 워커에서 시작한 배송 호출이 예외를 던지면 프록시가 반환한 `CompletableFuture`가 예외로 완료된다. 메서드 안에서 실행기를 생략한 `supplyAsync()`를 쓰면 실제 I/O가 commonPool에서 실행되어 별도 bulkhead worker는 그 완료를 기다리는 이중 실행 구조가 된다. HTTP client timeout도 별도로 설정해야 한다.

Resilience4j의 기본 어노테이션 순서에서 바깥쪽부터 `Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead → 메서드`가 호출된다. 각 계층은 자신이 감싼 호출의 결과를 본다. aspect 순서를 변경하거나 데코레이터를 직접 조합하면, 호출자가 시간 초과를 본 시점과 벌크헤드가 허가를 돌려받는 시점도 달라질 수 있다.

인프라 레벨에서는 애플리케이션 내부의 스레드/세마포어 벌크헤드 외에, 커넥션 풀 자체를 의존성별로 분리(예: DB 리드 전용 풀과 배치 전용 풀 분리)하거나, 쿠버네티스에서 리소스 쿼터(resource quota)/네임스페이스로 워크로드를 격리하는 것도 넓은 의미의 벌크헤드 적용이다.

## 실무 관점

- **무엇을 격리할지 정한다.** 배송 워커만 제한했더라도 배송 호출이 결제와 같은 DB 연결을 모두 점유하면 결제는 여전히 기다린다. 두 경로가 끝까지 공유하는 자원을 확인한다.
- **허가와 호출자 대기를 따로 제한한다.** 세마포어 대기 시간을 0으로 두고 허가 수를 호출자 풀보다 작게 잡으면, 포화된 배송 호출이 모든 호출 스레드를 차지하는 일을 줄일 수 있다. HTTP 타임아웃은 이미 허가를 얻은 I/O에도 필요하다.
- **큐는 기다릴 수 있는 시간에 맞춘다.** 짧은 급증은 대기열로 흡수할 수 있다. 도착 속도가 처리 속도를 계속 넘으면 큐를 늘려도 요청이 더 오래 기다린다. 워커를 나눴을 때는 다른 풀에 여유가 있어도 배송 풀이 거부할 수 있으므로, 배송 지연과 거부율을 함께 본다.

### 평균 몇 개의 허가가 사용 중일까?

배송 조회에 초당 120건이 들어오는 안정 상태를 가정하자. 그중 20건은 즉시 거부되고, 허가를 얻은 요청이 이를 점유하는 시간은 평균 0.2초다. 리틀의 법칙(Little’s Law)으로 평균 점유량을 계산할 때는 **허가 획득부터 반환까지** 같은 경계에서 처리율과 시간을 잰다.

```text
허가를 얻는 요청     120 − 20 = 100건/초
건당 평균 점유 시간             0.2초
사용 중인 허가 수    100 × 0.2 = 평균 20개
```

20개는 이 부하에서 관측할 평균이다. 상한을 정할 때는 피크 시간의 동시 요청, 하위 서비스가 감당할 부하, 허가 거부율도 함께 본다. Micrometer에서 같은 세마포어 벌크헤드의 **최대 허가 수에서 남은 허가 수를 빼면** 그 시점의 점유량이다. 두 게이지의 이름은 다음과 같다.

```text
resilience4j.bulkhead.max.allowed.concurrent.calls
resilience4j.bulkhead.available.concurrent.calls
```

### 비동기 작업은 반환 시점과 완료 시점이 다르다

Resilience4j 2.3.0의 직접 함수 데코레이터에서 `decorateSupplier`는 supplier가 반환하면 permit을 돌려준다. supplier가 미완료 CompletableFuture를 반환한다면, 내부 I/O가 계속 실행 중이어도 permit은 이미 반환된다. 비동기 작업의 완료까지 동시성을 제한하려면 `decorateCompletionStage`처럼 완료 신호를 관찰하는 경로를 사용한다. 이름이 같은 Bulkhead를 붙였다는 사실보다 어떤 반환 타입을 어떤 데코레이터로 감쌌는지가 중요하다.

Resilience4j 2.4.0의 `CompletionStage` 경로에서 허가가 1개이고 대기 시간은 0이라고 하자. 첫 요청은 하위 I/O가 완료되면 결과를 전달하는 별도 stage를 반환한다. 호출자는 50ms 뒤 시간 초과를 받았고 하위 I/O는 여전히 진행 중이다. 이때 두 번째 요청의 결과로 벌크헤드가 어느 완료 시점을 관찰했는지 확인할 수 있다.

바깥쪽을 `TimeLimiter`로 두면 벌크헤드는 실제 작업을 감싼다. 바깥쪽을 `Bulkhead`로 두면 벌크헤드가 관찰하는 대상은 시간제한을 적용한 stage다.

| 바깥쪽 계층 | 50ms 직후 허가 | 다음 요청 |
|---|---|---|
| `TimeLimiter` | 실제 작업이 진행 중이라 점유 | 즉시 거부 |
| `Bulkhead` | stage가 예외 완료되어 반환 | 첫 I/O가 끝나기 전에 시작 가능 |

호출자가 시간 초과를 관측한 시점과 하위 호출이 자원 사용을 끝낸 시점을 따로 측정한다. 둘 사이가 길면 클라이언트의 실제 I/O 타임아웃과 취소 전파를 확인한다.

### 리액티브 체인에서 허가를 기다리는 스레드

Resilience4j 2.3.0의 `BulkheadOperator`는 `Mono`나 `Flux`를 구독할 때 세마포어 허가를 얻는다. `maxWaitDuration`이 양수이면 이 단계에서 구독을 실행한 스레드가 대기할 수 있다. 이벤트 루프가 구독하는 경로에서는 0으로 설정해 즉시 거부할 수 있다. 큐잉이 필요하면 대기할 위치와 시간 상한을 따로 설계한다.

## 심화 Q&A

### Q. 세마포어 벌크헤드와 스레드 풀 벌크헤드 중 언제 어느 쪽을 선택해야 하는가?
호출이 이미 비동기/논블로킹(WebClient, 리액티브 스택)이라면 세마포어 벌크헤드로 동시성만 제한해도 충분하다. 반면 블로킹 클라이언트(JDBC, 블로킹 HTTP 클라이언트)를 호출해야 하고 그 호출이 서블릿 스레드를 오래 점유할 위험이 있다면, 스레드 풀 벌크헤드로 실행 자체를 별도 스레드로 옮기는 방식이 유용하다. 호출자도 비동기로 결과를 받아야 호출자 풀 점유가 줄어든다. 스레드 풀 벌크헤드는 컨텍스트 전환 비용과 스레드 풀 관리 오버헤드가 추가된다는 점을 감안해야 한다.

### Q. 벌크헤드와 서킷 브레이커는 어떤 순서로, 왜 함께 적용해야 하는가?
배송 서비스에 연결하기도 전에 벌크헤드가 거부한 요청을 회로 실패로 셀지 먼저 정한다. 허가 1개는 이미 점유됐고, 새 요청은 대기 없이 거부된다고 하자. Resilience4j 2.3.0과 2.4.0에서 한 건으로 결과가 드러나도록 회로의 집계 창과 최소 표본을 1건, 실패율 임계값을 50%로 설정했다.

| 바깥에서 먼저 실행한 계층 | 거부 직후 회로 | 허가 반환 뒤 다음 요청 |
|---|---|---|
| 회로 | 실패 1건 · OPEN | 회로에서 차단 |
| 벌크헤드 | 실패 0건 · CLOSED | 배송 서비스 도달 |
| 회로, 벌크헤드 거부 예외는 집계 제외 | 실패 0건 · CLOSED | 배송 서비스 도달 |

세 경우 모두 거부된 요청의 배송 호출은 0회다. 첫 줄에서는 회로가 안쪽 벌크헤드의 예외까지 관측한다. 마지막 줄은 `ignoreExceptions`에 거부 예외인 `BulkheadFullException`을 지정했다. 이 요청은 실패율의 분자와 분모에서 모두 빠진다. 로컬 포화는 벌크헤드 거부 지표에서 따로 볼 수 있다.

### Q. 벌크헤드 크기를 너무 작게 잡으면 어떤 장애 패턴이 나타나는가?
하위 서비스가 빨리 응답하는데도 로컬 거부율만 높다면 허가나 워커 상한이 현재 동시 요청 수보다 작을 수 있다. 반대로 하위 서비스가 느려져 허가를 오래 붙잡아도 같은 예외가 발생한다. 상한을 올리기 전에 **허가를 얻은 요청의 소요 시간**, **큐 대기 시간**, **하위 서비스까지 가지 못한 건수**를 나눠 본다.

### Q. MSA에서 벌크헤드를 애플리케이션 레벨이 아니라 인프라 레벨에서 적용하는 방법은?
쿠버네티스에서는 파드별 CPU/메모리 리소스 요청·제한(requests/limits)과 네임스페이스 리소스 쿼터로 자원 소비/할당량을 제한할 수 있지만 네임스페이스와 quota만으로 CPU·네트워크·디스크 경합이 완전히 격리되지는 않으며, 서비스 메시(예: Istio)에서는 커넥션 풀 크기와 최대 동시 요청 수를 사이드카 레벨에서 제한해 애플리케이션 코드 변경 없이 벌크헤드 효과를 낼 수 있다. 애플리케이션 레벨 벌크헤드와 인프라 레벨 벌크헤드는 배타적이지 않고 계층을 이뤄 함께 적용되는 경우가 많다.

### Q. 벌크헤드로 격리했는데도 연쇄 장애가 발생할 수 있는 경우는?
벌크헤드가 스레드/커넥션은 격리해도, 여러 격실이 결국 같은 하위 자원(예: 단일 DB 커넥션 풀의 물리 커넥션 수, 단일 이벤트 루프, 공유 캐시 클러스터)을 공유하면 그 하위 자원에서 병목이 생겨 격리 효과가 무력화된다. 즉 벌크헤드는 자신이 관리하는 자원 계층까지만 격리하므로, 격리 경계를 설계할 때 실제 공유 자원이 어디까지인지 전체 스택을 확인해야 한다.

### Q. 벌크헤드 permit 대기(`maxWaitDuration`)를 0이 아닌 값으로 두는 것이 항상 안전한가?
아니다. 대기 시간을 늘리면 순간적인 트래픽 버스트를 흡수해 거부율은 낮아지지만, 그만큼 호출 스레드가 permit을 기다리게 되어 전체 응답 시간 분포의 꼬리(tail latency)가 길어진다. ThreadPoolBulkhead의 작업 큐 대기는 별도 개념이며 maxWaitDuration은 SemaphoreBulkhead 설정이다. 사용자 응답 시간 SLA가 엄격한 API라면 대기 시간을 짧게 잡고 빠르게 거부한 뒤 우아한 성능 저하로 대응하는 편이 낫다.

## 관련 개념

- [서킷 브레이커와 장애 격리](../확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md)
- [우아한 성능 저하](우아한%20성능%20저하.md)
- [Rate Limiting 알고리즘](../대규모%20트래픽%20설계/Rate%20Limiting%20알고리즘.md)
- [컨슈머 랙과 백프레셔](../../메시지%20큐/Kafka/컨슈머%20랙과%20백프레셔.md) — 워커와 큐에 상한을 둔 뒤, 처리되지 않은 일이 어느 위치에 쌓이는지 확인한다.

## 참고 자료

- [Resilience4j Bulkhead](https://resilience4j.readme.io/docs/bulkhead) — Semaphore/ThreadPool 기본 개념·대기 설정.
- [Resilience4j Spring Boot Integration](https://resilience4j.readme.io/docs/getting-started-3) — 어노테이션·fallback·설정·변경 가능한 aspect 순서.
- [BulkheadAspect 2.3.0 소스](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.3.0/resilience4j-spring6/src/main/java/io/github/resilience4j/spring6/bulkhead/configure/BulkheadAspect.java) — THREADPOOL worker에서 본문 호출 및 future 완료 대기.
- [JDK 25 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 기본 워커, 작업 큐, 추가 워커, 거부로 이어지는 제출 순서.
- [FixedThreadPoolBulkhead 2.3.0 소스](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.3.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/FixedThreadPoolBulkhead.java) — core/max executor와 유한/직접 전달 큐.
- [Resilience4j CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker) — 최소 표본 수, 실패율 임계값과 집계 제외 예외.
- [Resilience4j Micrometer](https://resilience4j.readme.io/docs/micrometer) — bulkhead metric 이름과 계측.
- [Azure Bulkhead Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) — 격리 경계와 자원 효율 trade-off.
- [Kubernetes Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) — namespace 할당량과 적용 한계.
- [John D. C. Little — A Proof for the Queuing Formula](https://fisherp.scripts.mit.edu/wordpress/wp-content/uploads/2015/11/ContentServer.pdf) — pp. 383·387의 평균 관계 `L = λW`, 정상성, 시스템 경계.
- [Resilience4j v2.3.0 Reactor MonoBulkhead](https://github.com/resilience4j/resilience4j/blob/v2.3.0/resilience4j-reactor/src/main/java/io/github/resilience4j/reactor/bulkhead/operator/MonoBulkhead.java) — 구독 시 허가 획득.
- [Resilience4j v2.3.0 SemaphoreBulkhead](https://github.com/resilience4j/resilience4j/blob/v2.3.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/SemaphoreBulkhead.java) — `maxWaitDuration`을 적용하는 동기 세마포어 대기.
- [Resilience4j v2.4.0 `TimeLimiterImpl`](https://github.com/resilience4j/resilience4j/blob/v2.4.0/resilience4j-timelimiter/src/main/java/io/github/resilience4j/timelimiter/internal/TimeLimiterImpl.java) — `CompletionStage` 시간 초과의 예외 완료 방식.
- [Resilience4j v2.3.0 Bulkhead 고정 소스](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.3.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/Bulkhead.java) — Resilience4j 2.3.0의 Supplier finally와 CompletionStage whenComplete에서 permit 반환; 실제 I/O 종료와 구분.
