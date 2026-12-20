---
category: "시스템 설계/안정성 패턴"
tags: ["system-design", "resilience", "bulkhead", "fault-isolation", "resilience4j"]
aliases: ["벌크헤드 패턴"]
updated: 2026-12-20
---

# Bulkhead 패턴

## 핵심 정의
벌크헤드(bulkhead) 패턴은 한 기능이 느려져도 다른 기능에 쓸 자원을 남겨 둔다. 배의 방수 격실처럼 의존성마다 스레드·커넥션·[[#평균 20개라면 상한도 20개로 잡아도 될까?|동시 실행 허가(permit)의 상한]]을 둔다.

[[서킷 브레이커와 장애 격리#어떤 호출이 실제 의존성에 도달하는가?|서킷 브레이커(circuit breaker)]]는 실패율 같은 신호로 새 호출을 보낼지 판단한다. 회로가 닫혀 있으면(CLOSED) 통과시키고 열려 있으면(OPEN) 차단한다.

## 동작 원리 / 구조

### 배송이 느려졌을 때 결제 워커가 남는가?

워커(worker)는 요청을 처리하는 스레드다. Resilience4j 2.4.0에서 워커 3개에 배송 조회 3건을 먼저 맡기고 결제와 추천 조회를 한 건씩 보냈다. 배송 응답은 아직 오지 않았고 풀마다 큐에 두 건을 넣을 수 있다.

| 워커 배정 | 배송 3건 | 결제·추천 |
|---|---|---|
| 3개 공유 | 3건 실행 | 둘 다 대기 |
| 기능별 1개씩 | 1건 실행, 2건 대기 | 둘 다 실행 |

풀을 나누면 **같은 워커 3개**로도 결제와 추천을 시작한다. 대신 배송 두 건은 먼저 시작한 배송 조회가 끝나야 차례가 온다.

### 같은 호출 스레드를 쓸지, 별도 워커에서 실행할지

Resilience4j에서는 세마포어 구현이 `SemaphoreBulkhead`, 스레드 풀 구현이 `ThreadPoolBulkhead`다.

| 방식 | 실행 주체 | 자리가 없으면 |
|---|---|---|
| 세마포어 | 호출 스레드 | 허가를 기다리거나 즉시 거부 |
| 스레드 풀 | 전용 워커 | 큐 대기, 워커 추가 또는 거부 |

세마포어는 허가를 `maxWaitDuration`까지 기다린다. 0이면 허가가 없을 때 즉시 거부한다. 허가를 얻으면 동기 I/O가 끝날 때까지 호출 스레드를 점유한다.

스레드 풀은 기본 워커가 바쁘면 작업을 큐에 넣는다. 큐에 들어갈 수 없으면 최대 워커 수까지 늘리고, 그 한도에 도달하면 기본 정책에서 거부한다. Resilience4j 2.3.0은 큐 용량이 양수면 `ArrayBlockingQueue`, 0이면 작업을 직접 넘기는 `SynchronousQueue`를 쓴다. 어느 방식이든 같은 DB 풀이나 힙까지 분리되지는 않는다.

아래 Spring Boot 설정에서 [[#Q. 추천 호출에 50ms가 남았는데 허가를 기다려도 될까?|추천 호출이 허가를 기다리는 시간]]은 최대 10ms다. 배송은 처음 네 작업으로 기본 워커가 모두 바쁘면 다섯 번째 요청을 큐에 넣는다.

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

`max-thread-pool-size: 8`이어도 5번째 요청은 기다린다. 큐가 찬 뒤 들어온 25번째가 새 워커를 얻어 5번째보다 먼저 실행될 수 있다. 29번째는 `BulkheadFullException`으로 거부된다.

배송 조회 빈에서 같은 이름을 지정한다. 다른 빈이 Spring AOP 프록시를 통해 아래 메서드를 부르면 배송 전용 워커가 프로젝트의 `shippingClient.status`를 실행한다.

```java
@Bulkhead(name = "shippingLookup", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<ShippingStatus> lookup(String orderId) {
    return CompletableFuture.completedFuture(shippingClient.status(orderId));
}
```

배송 호출이 예외를 던지면 프록시가 반환한 `CompletableFuture`는 예외로 완료된다. 메서드 안에서 실행기를 지정하지 않고 `supplyAsync()`를 쓰면 보통 공용 풀이 실제 I/O를 맡는다. 배송 워커는 그 완료를 기다린다. HTTP 클라이언트의 시간 제한도 따로 정한다.

이 메서드에 적용한 보호 장치는 벌크헤드 하나다. [[서킷 브레이커와 장애 격리#Q. 재시도와 서킷 브레이커를 함께 쓸 때 주의할 점은?|여러 애너테이션을 함께 쓰면]] 각 계층은 자신이 감싼 호출의 결과를 본다. 적용 순서에 따라 호출자가 시간 초과를 본 시점과 벌크헤드가 허가를 돌려받는 시점도 달라질 수 있다.

## 실무 관점

- **공유 자원을 확인한다.** 배송과 결제의 워커를 나눠도 [[#Q. 배송 워커를 분리해도 결제 쿼리가 기다리는 이유는?|하나의 DB 풀이 다시 병목이 될 수 있다]].
- **허가와 호출자 대기를 따로 제한한다.** 세마포어 대기 시간을 0으로 두고 허가 수를 호출자 풀보다 작게 잡으면, 포화된 배송 호출이 모든 호출 스레드를 차지하는 일을 줄일 수 있다. HTTP 타임아웃은 이미 허가를 얻은 I/O에도 필요하다.
- **큐는 기다릴 수 있는 시간에 맞춘다.** 짧은 급증은 흡수할 수 있어도 도착 속도가 처리 속도를 계속 넘으면 [[#큐에 자리가 있어도 새 요청이 마감 안에 끝날까?|실행을 시작하기 전에 마감이 지날 수 있다]]. 다른 풀에 자리가 있어도 배송 풀은 거부할 수 있다.

### 평균 몇 개의 허가가 사용 중일까?

이번에는 배송 전용 워커 풀 대신 세마포어로 배송 조회를 제한한다. 초당 120건이 들어오는 안정 상태를 가정하자. 그중 20건은 즉시 거부되고, 허가를 얻은 요청이 이를 점유하는 시간은 평균 0.2초다. 리틀의 법칙(Little’s Law)으로 평균 점유량을 계산할 때는 **허가 획득부터 반환까지** 같은 경계에서 처리율과 시간을 잰다.

```text
허가 획득  120 − 20 = 100건/초
평균 점유  100 × 0.2 = 20개
```

#### 평균 20개라면 상한도 20개로 잡아도 될까?

도착 시각에 따라 달라진다. 별도 실험에서 Resilience4j 2.4.0의 세마포어에 대기 시간을 0으로 설정했다. 2초 동안 총 200건을 다음 두 방식으로 보냈다.

- **20건씩** 200ms마다 보낸다. 총 10묶음이다.
- **40건씩** 400ms마다 보낸다. 총 5묶음이다.

실제 네트워크 대신 가상 시간표를 사용했다. `executeCompletionStage`에 넘긴 작업은 허가를 얻고 200ms 뒤에 완료시켰다. 완료와 다음 도착이 같은 시각이면 먼저 허가를 반환했다.

| 상한 | 한 묶음 | 평균 점유 | 최대 점유 | 거부 |
|---:|---:|---:|---:|---:|
| 40개 | 20건 | 20개 | 20개 | 0건 |
| 40개 | 40건 | 20개 | 40개 | 0건 |
| 20개 | 20건 | 20개 | 20개 | 0건 |
| 20개 | 40건 | 10개 | 20개 | 100건 |

둘째 행은 200ms 동안 40개를 쓰고 다음 200ms 동안 하나도 쓰지 않아 평균이 20개다. 상한을 20개로 내린 마지막 행에서는 매번 20건이 거부됐다. 허가를 얻은 요청은 초당 50건으로 줄어 평균 점유량도 `50 × 0.2 = 10개`로 낮아졌다. 평균 점유가 낮아졌을 때는 요청이 몰린 시점의 거부율과 하위 서비스가 감당하는 부하도 함께 본다.

#### 지금 사용 중인 허가는 어떻게 셀까?

처음 설정한 추천 서비스의 세마포어에서 허가를 13개 얻고 반환하기 전에 확인했다. Resilience4j 2.4.0과 Micrometer 1.18.1에서 `name=recommendationService`인 두 게이지를 읽었다.

- 최대 허가는 20개다. `resilience4j.bulkhead.max.allowed.concurrent.calls`
- 남은 허가는 7개다. `resilience4j.bulkhead.available.concurrent.calls`

이 시점의 점유량은 `20 − 7 = 13`개다. 나머지 7개까지 얻고 나니 새 요청은 10ms 안에 허가를 얻지 못해 거부됐다.

#### 같은 이름을 쓰면 여러 서버가 허가 20개를 나눠 쓸까?

한 JVM에서 두 호출자 A와 B가 Resilience4j 2.4.0의 `BulkheadRegistry`를 통해 각각 `recommendationService`를 찾게 했다. 앞의 설정대로 A가 허가 20개를 모두 잡고 있는 동안 B도 20개를 요청했다.

| 조회한 레지스트리 | A 획득 | B 획득 | 총점유 |
|---|---:|---:|---:|
| 같은 객체 | 20개 | 0개 | 20개 |
| 별도 객체 | 20개 | 20개 | 40개 |

같은 레지스트리 안에서는 이름이 같으면 같은 벌크헤드를 돌려준다. 서버마다 메모리에 별도 레지스트리를 두면 허가 수도 따로 센다. 추천 서버가 감당할 동시 호출 수와 비교할 때는 [[수평 확장과 무상태성#확장·배포 중 DB 연결 예산|배포 중 함께 살아 있는 인스턴스]]까지 고려한다.

### 큐에 자리가 있어도 새 요청이 마감 안에 끝날까?

배송 워커가 2개이고 각 작업에 100ms가 걸린다고 하자. 지금 두 워커가 막 일을 시작했고 큐에는 기존 작업 4건이 있다. 큐는 먼저 온 작업부터 처리하고, 새 요청은 250ms 안에 응답해야 한다.

```text
  0~100ms  워커가 처리 중인 두 건
100~200ms  큐의 첫 두 건
200~300ms  큐의 다음 두 건
300~400ms  방금 추가한 요청
```

새 요청을 큐에 넣을 수 있어도 가장 빨리 시작하는 시점은 300ms다. 이 단순 계산에는 요청 취소 전파나 처리 시간 변동이 없다. 이미 마감이 지난 작업이 큐에 남아 실행되지 않도록, 대기 자체에 쓸 수 있는 시간을 정하고 실행 직전에도 마감을 확인한다.

#### 대기 중인 요청을 취소하면 큐에 자리가 날까?

Resilience4j 2.4.0의 `ThreadPoolBulkhead.submit(Callable)`에 워커 한 개와 대기 자리 한 개를 배정했다. A가 워커에서 실행되는 동안 B를 큐에 넣었다. B의 기한이 지났다고 표시하고 반환된 `CompletionStage`에 `toCompletableFuture().cancel(true)`를 호출했다.

| 순서 | 호출자가 본 결과 | 벌크헤드 안의 상태 |
|---|---|---|
| B 취소 | `true` | B가 큐 한 칸을 계속 점유 |
| C 제출 | 즉시 거부 | A 실행 중, B 대기 중 |
| A 종료 | B의 결과는 여전히 취소 상태 | 워커가 B를 꺼내 실행 |

이 구현은 결과를 돌려줄 객체와 실행기에 제출한 작업을 따로 만든다. B의 결과를 취소해도 배송 호출은 한 번 일어났다. 같은 순서에서 B가 실행을 시작할 때 만료 여부를 검사해 바로 반환하자 배송 호출은 0회였다. **큐에 자리가 나는 시점**과 **기한이 지난 외부 호출을 생략하는 시점**을 구분한다.

### 비동기 작업은 반환 시점과 완료 시점이 다르다

세마포어 허가가 한 개이고 대기 시간이 0이라고 하자. 첫 호출은 아직 끝나지 않은 배송 조회의 `CompletableFuture`를 돌려준다. Resilience4j 2.4.0에서 첫 조회가 끝나기 전에 두 번째 요청을 보냈다.

- `decorateSupplier`는 함수가 결과 객체를 **반환**할 때 허가를 돌려준다. 남은 허가는 1개라서 두 번째 요청도 시작했다.
- `decorateCompletionStage`는 결과 객체가 **완료**될 때 허가를 돌려준다. 남은 허가는 0개라서 두 번째 요청은 거부됐다.

그런데 두 번째 방식에서도 **어떤 작업의 완료를 기다리는지**에 따라 결과가 달라진다. 첫 요청이 하위 I/O의 결과를 전달하는 별도 `CompletionStage`를 반환하고, 50ms 뒤 호출자가 시간 초과를 받은 뒤에도 I/O가 계속되는 경우를 보자.

바깥쪽을 `TimeLimiter`로 두면 벌크헤드는 실제 작업을 감싼다. 바깥쪽을 `Bulkhead`로 두면 벌크헤드가 관찰하는 대상은 시간제한을 적용한 stage다.

| 바깥쪽 계층 | 50ms 직후 허가 | 다음 요청 |
|---|---|---|
| `TimeLimiter` | 실제 작업이 진행 중이라 점유 | 즉시 거부 |
| `Bulkhead` | stage가 예외 완료되어 반환 | 첫 I/O가 끝나기 전에 시작 가능 |

호출자가 시간 초과를 관측한 시점과 하위 호출이 자원 사용을 끝낸 시점을 따로 측정한다. [[우아한 성능 저하#200 응답 뒤에도 추천 작업이 남는 경우|같은 취소 신호를 받고도 작업이 남는 예]]에서 HTTP/2 요청 취소와 작업의 반응을 비교한다.

### 리액티브 체인에서 허가를 기다리는 스레드

Resilience4j 2.3.0의 `BulkheadOperator`는 `Mono`나 `Flux`를 구독할 때 세마포어 허가를 얻는다. `maxWaitDuration`이 양수이면 이 단계에서 구독을 실행한 스레드가 대기할 수 있다. 이벤트 루프가 구독하는 경로에서는 0으로 설정해 즉시 거부할 수 있다. 큐잉이 필요하면 대기할 위치와 시간 상한을 따로 설계한다.

## 심화 Q&A

### Q. WebClient와 JDBC 모두 별도 워커가 필요할까?
비동기 WebClient 호출은 세마포어로 동시 실행 수를 제한할 수 있다. 구독 스레드가 허가를 기다려도 되는지, 실제 작업이 끝날 때까지 허가가 유지되는지 확인한다.

JDBC처럼 응답을 기다리며 스레드를 점유하는 호출은 전용 풀로 옮길 수 있다. 서블릿 스레드도 일찍 돌려주려면 제출 후 `join()`으로 기다리지 않고 결과를 비동기로 전달한다.

### Q. 벌크헤드가 거부한 요청도 회로가 실패로 셀까?
회로가 바깥에 있으면 배송 서비스에 닿지 않은 요청도 벌크헤드의 거부 예외 때문에 실패로 집계될 수 있다. Resilience4j 2.3.0과 2.4.0에서 유일한 허가를 점유하고 대기 없이 거부하도록 했다. 회로의 집계 창과 최소 표본은 1건, 실패율 임계값은 50%다.

| 바깥에서 먼저 실행한 계층 | 거부 직후 회로 | 허가 반환 뒤 다음 요청 |
|---|---|---|
| 회로 | 실패 1건 · OPEN | 회로에서 차단 |
| 벌크헤드 | 실패 0건 · CLOSED | 배송 서비스 도달 |
| 회로, 벌크헤드 거부 예외는 집계 제외 | 실패 0건 · CLOSED | 배송 서비스 도달 |

**첫 요청**은 세 경우 모두 배송 서비스에 닿지 않았다. 허가를 돌려준 뒤 **두 번째 요청**까지 막힌 건 회로가 열린 첫 행뿐이다. 마지막 행은 `ignoreExceptions`에 `BulkheadFullException`을 지정해 거부된 요청을 실패율의 분자와 분모에서 모두 뺐다. 로컬 포화는 벌크헤드 거부 지표에서 확인한다.

### Q. 거부가 늘면 허가부터 늘려야 할까?
하위 서비스가 빠른데도 로컬 거부가 잦으면 허가나 워커가 부족할 수 있다. 하위 서비스가 느려 허가를 오래 점유해도 같은 예외가 난다. **허가를 얻은 요청의 소요 시간**, **큐 대기 시간**, **하위 서비스까지 가지 못한 건수**를 나눠 본다.

### Q. 인프라에서 어떤 자원을 제한할 수 있을까?
Kubernetes의 `ResourceQuota`로 네임스페이스에 속한 파드들의 CPU·메모리 요청량과 제한량 합계에 상한을 둔다. 이 설정만으로 네트워크나 디스크 경합까지 막을 수는 없다.

Istio에서는 `DestinationRule`의 연결 풀 설정으로 목적지별 연결 수와 동시 요청 수를 제한할 수 있다. 배송으로 나가는 호출에 이 제한을 걸더라도 애플리케이션에서 대기 중인 배송 작업이 결제 워커를 차지한다면 앱 안의 격리도 필요하다.

### Q. 배송 워커를 분리해도 결제 쿼리가 기다리는 이유는?
배송과 결제가 DB 풀을 공유하면 결제 워커가 남아도 연결이 없을 수 있다. 연결이 6개인데 배송 워커 8개 중 6개가 하나씩 잡고 있는 경우다. 배송 큐와 DB 연결 획득 대기를 함께 본다.

### Q. 추천 호출에 50ms가 남았는데 허가를 기다려도 될까?
허가를 10ms 기다리면 실제 호출과 응답에 40ms가 남는다. 거부를 피할 수도 있지만 대기 중에는 호출 스레드를 점유한다. 기한을 맞추기 어렵다면 즉시 거부하고 [[우아한 성능 저하#추천 서비스 장애만 대체하는 폴백|인기 상품으로 대체한 응답]]을 줄 수 있다. `maxWaitDuration`은 세마포어 허가 대기에만 적용된다. 스레드 풀의 큐 대기는 따로 제한한다.

## 관련 개념

- [서킷 브레이커와 장애 격리](../확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md)
- [우아한 성능 저하](우아한%20성능%20저하.md)
- [Rate Limiting 알고리즘](../대규모%20트래픽%20설계/Rate%20Limiting%20알고리즘.md)
- [컨슈머 랙과 백프레셔](../../메시지%20큐/Kafka/컨슈머%20랙과%20백프레셔.md) — 워커와 큐에 상한을 둔 뒤, 처리되지 않은 일이 어느 위치에 쌓이는지 확인한다.

## 참고 자료

### 격리 방식과 워커 배정

- [Azure Bulkhead Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) — 격리 경계를 나눌 때 장애 전파 범위와 자원 활용률의 변화.
- [Resilience4j Bulkhead](https://resilience4j.readme.io/docs/bulkhead) — 세마포어와 스레드 풀 방식의 차이, 동시 실행 수와 허가 대기 설정.
- [InMemoryBulkheadRegistry 2.4.0](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.4.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/InMemoryBulkheadRegistry.java) — 레지스트리 안에서 이름으로 기존 벌크헤드를 찾거나 새로 만드는 범위.
- [Resilience4j Spring Boot Integration](https://resilience4j.readme.io/docs/getting-started-3) — 애너테이션과 폴백 설정, 여러 애스펙트의 기본 순서와 변경 방법.
- [BulkheadAspect 2.3.0 소스](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.3.0/resilience4j-spring6/src/main/java/io/github/resilience4j/spring6/bulkhead/configure/BulkheadAspect.java) — `THREADPOOL` 워커가 메서드를 호출하고 `get()`으로 반환값의 완료를 기다리는 경로.
- [JDK 25 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 기본 워커, 작업 큐, 추가 워커, 거부로 이어지는 제출 순서.
- [FixedThreadPoolBulkhead 2.3.0 소스](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.3.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/FixedThreadPoolBulkhead.java) — 기본·최대 워커 수와 큐 용량에 따른 `SynchronousQueue`·`ArrayBlockingQueue` 선택.

### 허가 수와 대기 시간

- [John D. C. Little, A Proof for the Queuing Formula](https://bpb-us-e1.wpmucdn.com/sites.mit.edu/dist/9/2055/files/2020/05/ContentServer.pdf#page=5) — pp. 383·387의 평균 관계 `L = λW`, 정상성, 시스템 경계와 진입을 거부한 요청.
- [Resilience4j Micrometer](https://resilience4j.readme.io/docs/micrometer) · [2.4.0의 게이지 등록](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.4.0/resilience4j-micrometer/src/main/java/io/github/resilience4j/micrometer/tagged/AbstractBulkheadMetrics.java) — 같은 벌크헤드의 최대 허가 수와 남은 허가 수를 읽는 지표.
- [Resilience4j 2.4.0 FixedThreadPoolBulkhead](https://github.com/resilience4j/resilience4j/blob/v2.4.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/FixedThreadPoolBulkhead.java) · [Java 25 CompletableFuture.cancel](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html#cancel(boolean)) — 실행기에 제출한 작업과 호출자에게 반환하는 결과 객체의 분리, 결과 취소의 범위.
- [Resilience4j v2.4.0 `TimeLimiterImpl`](https://github.com/resilience4j/resilience4j/blob/v2.4.0/resilience4j-timelimiter/src/main/java/io/github/resilience4j/timelimiter/internal/TimeLimiterImpl.java) — `CompletionStage` 시간 초과의 예외 완료 방식.

### 비동기 완료와 리액티브 구독

- [Resilience4j 2.4.0의 비동기 호출](https://github.com/resilience4j/resilience4j/blob/v2.4.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/Bulkhead.java) · [세마포어의 허가 획득과 반환](https://github.com/resilience4j/resilience4j/blob/v2.4.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/SemaphoreBulkhead.java#L146-L246) — 대기 시간이 0인 경우의 거부 판정과 `Supplier`·`CompletionStage`의 허가 반환 시점.
- Resilience4j 2.3.0 [MonoBulkhead](https://github.com/resilience4j/resilience4j/blob/v2.3.0/resilience4j-reactor/src/main/java/io/github/resilience4j/reactor/bulkhead/operator/MonoBulkhead.java) · [FluxBulkhead](https://raw.githubusercontent.com/resilience4j/resilience4j/v2.3.0/resilience4j-reactor/src/main/java/io/github/resilience4j/reactor/bulkhead/operator/FluxBulkhead.java) — 두 `subscribe` 구현에서 구독 시점에 허가를 얻는 방식.
- [Resilience4j v2.3.0 SemaphoreBulkhead](https://github.com/resilience4j/resilience4j/blob/v2.3.0/resilience4j-bulkhead/src/main/java/io/github/resilience4j/bulkhead/internal/SemaphoreBulkhead.java) — `maxWaitDuration`을 적용하는 동기 세마포어 대기.

### 회로 집계와 인프라 한도

- [Resilience4j CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker) — 최소 표본 수, 실패율 임계값과 집계 제외 예외.
- [Kubernetes Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) — 네임스페이스별 자원 할당량과 적용 범위.
- [Istio Destination Rule](https://istio.io/latest/docs/reference/config/networking/destination-rule/#ConnectionPoolSettings) — 목적지별 연결 풀과 활성 요청 수 제한.
