---
category: "Spring/캐시와 관측성"
tags: ["spring", "spring-boot", "micrometer", "observability", "distributed-tracing", "opentelemetry"]
updated: 2026-12-20
---

# Micrometer와 분산 트레이싱 연동

## 핵심 정의
Micrometer는 주문 조회 한 번을 관측(`Observation`)으로 표현한다. 타이머에 건수와 소요 시간을 더하면 “주문 조회가 얼마나 자주, 얼마나 오래 걸렸나?”를 메트릭(metric)으로 확인할 수 있다.

“42번 주문은 어디서 기다렸나?”를 보려면 Micrometer Tracing으로 작업 구간을 스팬(span)으로 기록한다. 같은 요청에서 이어진 스팬을 묶은 트레이스(trace)를 보면 주문 서비스가 재고 서비스의 응답을 기다린 구간을 찾을 수 있다.

조회가 실패했는데 타이머에 오류가 없다면 [[#주문 조회 한 건이 HTTP 타이머에 기록되는 시점|404 상태와 예외가 기록되는 조건]]을 본다. 로그에 추적 ID만 남았다면 [[#로그에 추적 ID가 있고 전송된 스팬이 없는 경우|스팬을 내보내기로 했는지]] 확인한다.

## 동작 원리 / 구조

### 계측 계층 구조

```mermaid
flowchart TD
    accTitle: 한 번의 Observation을 메트릭과 트레이스에 기록하는 경로
    accDescr: 등록한 메트릭 핸들러는 요청 타이머를 기록한다. 트레이싱 핸들러가 스팬을 시작하면 샘플링 등의 정책을 통과한 스팬이 브리지에 연결된 exporter로 전송된다.
    A["요청 한 건"] --> O["Micrometer Observation"]
    O --> M["메트릭 핸들러<br/>타이머 기록"]
    O --> T["트레이싱 핸들러<br/>스팬 시작"]
    T -->|전송 대상| B["Brave 또는 OpenTelemetry<br/>선택한 exporter로 전송"]
```

Spring Boot 3부터 사용하는 Observation API에서 `ObservationHandler`는 관측의 시작과 종료에 반응한다. 같은 요청이라도 어떤 핸들러를 등록했는지에 따라 남는 기록이 다르다.

- **요청 시간은 보이는데 스팬이 없다.** 메트릭 핸들러만으로도 타이머를 기록하고 Prometheus나 Datadog에서 집계할 수 있다. 스팬을 만들려면 트레이싱 핸들러와 브리지가 필요하다.
- **앱에서 만든 스팬을 외부에서 찾을 수 없다.** 샘플링 정책과 내보내는 구성 요소(exporter)를 확인한다. Boot 자동 구성에 Brave와 OpenTelemetry 브리지가 함께 있다면 실제로 생성된 트레이서 빈과 연결된 exporter부터 확인한다.

### 요청 하나가 트레이스로 기록되는 흐름

클라이언트가 A에 주문 조회를 요청하고 A가 B에 재고를 묻는다. **T**는 세 스팬이 공유하는 트레이스 ID다. A는 요청을 받는 서버 스팬 **A1**과 B를 호출하는 클라이언트 스팬 **A2**를 만든다. B의 서버 스팬은 **B1**이다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    accTitle: 두 서비스를 잇는 세 스팬의 부모 관계
    accDescr: 첫 HTTP 요청에 추적 헤더가 없어 서비스 A가 새 트레이스를 시작한다. A의 외부 호출 스팬 A2는 A1의 자식이다. 서비스 B는 전달받은 A2를 부모로 B1을 시작해 같은 트레이스에 참여한다.
    participant C as 클라이언트
    participant A as 서비스 A
    participant B as 서비스 B
    C->>A: 요청 · 추적 헤더 없음
    Note over A: 새 T · A1 시작<br/>A2의 부모는 A1
    A->>B: traceparent · T, A2
    Note over B: B1의 부모는 A2
    B-->>A: 응답
    A-->>C: 응답
```

B는 W3C `traceparent`의 `parent-id`에서 호출자 스팬 A2의 ID를 읽는다. A는 B의 응답을 처리한 뒤 A2를 끝내고 원래 요청을 마무리한다.

Boot 4.2.1에서 한 관측을 열고 같은 `GET /orders/42`를 두 번 보냈다. 수신 서버가 기록한 두 응답은 모두 200이었다. 클라이언트를 만드는 방법에 따라 **수신한 요청 헤더**가 달랐다.

| 클라이언트 생성 | 수신한 `traceparent` |
|---|---|
| 주입받은 빌더로 `build()` | 같은 T와 새 A2 |
| `RestClient.create()` | 헤더 없음 |

추적을 구성한 뒤 [[WebClient와 RestTemplate#클래스는 있는데 빌더를 주입받지 못할 때|Boot가 제공하는 빌더 빈]]으로 `WebClient`나 `RestClient`를 만들면 자동 계측이 적용된다. 기존 `RestTemplateBuilder`는 Boot 4.2에서 사용 중단 대상으로 지정됐다. Feign은 관측 기능과 레지스트리를 연결하고 Kafka는 클라이언트와 리스너의 관측 옵션을 확인한다.

서비스 사이에서 쓰는 전파 형식(W3C·B3)과 로컬 로그에 남길 필드는 따로 정한다. 로그에 추적 ID를 남기려면 로깅 문맥(Mapped Diagnostic Context, MDC)에 [[#스레드와 서비스 사이에서 이어지는 값|traceId와 spanId가 들어가는 시점]]을 확인한다.

### 설정 예시 (Spring Boot 3.5, OTLP HTTP 기준)

아래 `application.yml`은 OpenTelemetry 전송 규약(OpenTelemetry Protocol, OTLP)에 따라 수집기의 `/v1/traces`로 스팬을 보낸다. Actuator, `micrometer-tracing-bridge-otel`, `opentelemetry-exporter-otlp` 의존성이 필요하다.

```yaml
management:
  tracing:
    sampling:
      probability: 0.1   # 기본 확률 10%; 전송량·관측 요구에 맞게 조정
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

### Boot 4의 OTLP 전송 주소

Boot 4.1에서는 트레이스 전용 주소를 설정한다. Boot 4.2부터는 트레이스·메트릭·로그에 쓸 공통 주소를 지정할 수 있다. **공통 주소**에는 HTTP 신호별 경로가 덧붙고, **전용 주소**는 적은 그대로 사용한다.

Boot 4.2.1에서 `spring-boot-starter-opentelemetry`를 사용했다. 아래 `application.properties`의 첫 설정만 적용한 뒤 두 번째 설정도 추가했다. `collector:4318`은 로컬에서 요청 경로를 기록한 수신 서버의 예시 주소다.

```properties
management.opentelemetry.otlp.endpoint=http://collector:4318/collect
management.opentelemetry.tracing.export.otlp.endpoint=\
    http://collector:4318/traces-only
```

| 설정 | 트레이스 요청 경로 |
|---|---|
| 공통 주소만 | `/collect/v1/traces` |
| 트레이스 전용 추가 | `/traces-only` |

두 실행 모두 메트릭은 `/collect/v1/metrics`로 도착했다. 전용 주소를 빼고 공통 주소에 `/v1/traces`까지 적으면 어떻게 될까?

```text
공통 경로  /v1/traces
트레이스   /v1/traces/v1/traces
메트릭     /v1/traces/v1/metrics
```

경로가 예상과 다르면 수집기에서 받은 요청을 보고, 애플리케이션에서 최종 주소를 공통 설정에 넣었는지 확인한다.

### 주문 조회의 업무 태그와 타이머

메트릭 핸들러를 `ObservationRegistry`에 등록한 Micrometer 1.17.1·1.18.0에서 주문 42와 43의 정상 조회를 한 건씩 관측한다. 아래 코드는 두 관측에 같은 업무 태그 `order.type=standard`를 붙인다. 집계는 애플리케이션의 타이머에서 확인한다.

아래 메서드는 `ObservationRegistry`와 `OrderService`를 주입받은 `@RestController`에 넣는다.

```java
@GetMapping("/orders/{id}")
Order get(@PathVariable("id") Long id) {
    return Observation.createNotStarted("order.lookup", observationRegistry)
        .lowCardinalityKeyValue("order.type", "standard")
        .observe(() -> orderService.findById(id));
}
```

주문 번호를 개별 요청의 속성으로만 남길지, 타이머를 나누는 태그로 쓸지에 따라 집계가 달라진다. Micrometer 1.18.1의 `DefaultMeterObservationHandler`에서 42번과 43번 조회 뒤에 **42번을 한 번 더** 조회했다. 세 번 모두 성공했고 `order.type=standard`는 같았다.

두 경우 모두 서로 다른 주문 번호는 42와 43, 두 개다. 달라진 조건은 `order.id`를 **타이머 태그로 사용하는지**다. 위 `observe()` 앞에 `highCardinalityKeyValue`로 주문 번호를 넣으면 기본 핸들러가 태그에서 제외하고, `lowCardinalityKeyValue`로 넣으면 포함한다.

| 번호 태그 | 타이머 | 타이머별 `count` |
|---|---:|---|
| 제외 | 1개 | 3건 |
| 포함 | 2개 | 42번 2건, 43번 1건 |

두 번째 방식은 새 주문 번호가 들어올 때마다 타이머가 늘어난다. [[시계열 데이터베이스#Q. 요청 수가 같은데 시계열 수는 왜 급증할까?|태그 조합이 늘면서 생기는 시계열]]도 함께 본다. 주문 번호처럼 값의 종류가 많은 정보는 수집·보호 정책에 맞춰 트레이스 속성이나 로그에 둔다.

직접 만든 `Observation`은 레지스트리에 등록한 핸들러를 사용한다. `@Observed` 메서드를 관측하려면 `ObservedAspect`와 AOP 설정이 필요하다. Boot 자동 구성에서는 AspectJ 의존성과 아래 설정을 확인한다. 이미 관측하는 컨트롤러에 같은 계측을 다시 붙이는지도 살핀다.

```properties
management.observations.annotations.enabled=true
```

#### 실패를 제외한 5건이 모두 성공일까?

`order.lookup` 타이머에 조회 결과를 나타내는 `result` 태그를 추가하는 배포를 가정한다. 두 인스턴스 A·B에서 각각 세 건을 기록했다. 실제 결과는 두 곳 모두 성공 두 건과 실패 한 건이다.

Micrometer 1.18.1의 `PrometheusMeterRegistry`에서 기존 버전 A는 `order.type=standard`만 기록해 세 건을 합쳤다. 새 버전 B는 `result`도 기록해 성공과 실패가 갈렸다. 두 출력을 Prometheus 3.17.0의 `promtool`에 넣고 `order_lookup_seconds_count`의 누적 건수를 합산했다.

| 라벨 조건 | A + B |
|---|---:|
| `result!="failure"` | 3 + 2 = 5 |
| `result="success"` | 0 + 2 = 2 |
| `result=""` | 3 + 0 = 3 |

표의 0은 조건에 맞는 시계열이 없어 합계에 기여하지 않았다는 뜻이다. PromQL에서 빈 문자열과 일치하는 조건은 **그 라벨이 없는 시계열**도 고른다. 첫 행에 A의 실패 한 건까지 들어간 이유다.

실제 성공은 네 건이지만 A의 세 건을 결과별로 나눌 정보가 없다. 배포 중에는 결과를 구분할 수 있는 B의 성공률 `2 / 3`과 결과를 알 수 없는 A의 세 건을 따로 표시한다.

### 비동기 반환형에 따른 관측 종료 시점

Spring Framework 7.1.0과 Micrometer 1.18.0에서 주문 42 조회를 프록시로 호출했다. 두 메서드의 `@Observed` 이름은 `order.lookup`이다. 메서드 본문은 정상 반환하고, 실제 조회 실패는 그 뒤 `IllegalStateException`으로 전달되도록 했다.

| 선언한 반환형 | 메서드 반환 직후 | 나중에 조회가 실패했을 때 |
|---|---|---|
| `CompletionStage` | 관측 진행 중 | 오류를 기록하고 관측 종료 |
| 지연 실행하는 `Mono` | 오류 없이 관측 종료 | 구독자는 오류를 받음. 종료한 관측은 그대로 |

이 버전의 `ObservedAspect`는 선언한 반환형이 `CompletionStage` 계열이면 반환된 단계의 완료 콜백에서 관측을 끝낸다. `Mono`를 반환하는 메서드는 반환 시점까지를 기록한다. 구독부터 조회 성공이나 실패까지 보려면 리액티브 체인에서 그 구독을 계측한다.

#### `Timer.record()`로 같은 시간을 잴 수 있을까?

주문 조회가 2ms에 `CompletableFuture`를 반환하고 100ms에 정상 완료되도록 Micrometer 1.18.1의 `MockClock`을 움직였다. 같은 `SimpleMeterRegistry`에 두 타이머를 등록했다. `startLookup()`은 한 번만 실행한다.

```java
var sample = Timer.start(registry);
CompletableFuture<Order> future;
try {
    future = creation.record(() -> startLookup());
} catch (RuntimeException | Error failure) {
    sample.stop(completion);
    throw failure;
}
future.whenComplete((value, error) -> sample.stop(completion));
```

```text
  0ms  두 타이머 시작
  2ms  반환 → creation 2ms
100ms  완료 → completion 100ms
```

`record()`는 `Supplier`가 끝날 때까지 측정하므로 나머지 98ms가 빠진다. 100ms에 예외로 완료하거나 취소해도 `whenComplete`는 호출돼 `completion`에 100ms를 남겼다.

**2ms에 Future를 반환하기도 전에 예외가 나면** `whenComplete`를 등록할 수 없다. 위 `catch`가 없으면 `creation`만 1건이고 `completion`은 0건이었다. `catch`에서 측정을 끝내고 예외를 다시 던지자 두 타이머에 각각 2ms가 한 번씩 기록됐다. `Timer.Sample`은 `stop()`마다 기록하므로 두 종료 경로를 분리한다.

## 실무 관점

### 스팬을 기록하고 보내는 조건

- **부모와 샘플링** — Boot의 기본 확률은 10%다. Boot 4.1.1·4.2.0의 기본 OpenTelemetry sampler는 `parent-based-trace-id-ratio`다. 부모가 없는 트레이스에 확률을 적용하고, 부모가 있으면 그 sampled 결정을 따른다. `probability=0`에서도 부모가 sampled인 스팬은 남을 수 있다. 헤더 신뢰 범위는 [[분산 트레이스 ID 전파]]에서 다룬다.
- **수집기에서 보관할 요청 선택** — 오류·고지연 기준을 적용할 tail sampler까지 필요한 스팬이 도착해야 한다. 애플리케이션이 먼저 버린 스팬은 수집기에서 복원할 수 없다. 보존 범위를 정할 때 전송량·버퍼·판정 대기 시간을 함께 본다.
- **의존성 조합**: Boot 4.1은 OTel+OTLP용 `spring-boot-starter-opentelemetry`, Brave+Zipkin용 `spring-boot-starter-zipkin`을 제공한다. 원하는 조합과 실제 자동 구성 빈을 확인하고, Boot 3.5의 개별 bridge/exporter 의존성 예제를 그대로 섞지 않는다.

### 스레드와 서비스 사이에서 이어지는 값

- **비동기 경계에서 부모 스팬이 끊길 때** — `@Async`와 커스텀 실행기에서는 작업 스레드에 스레드 로컬 값이 복원되는지 확인한다. 리액티브 체인에서는 먼저 필요한 값이 해당 구독의 Context에 있는지 확인하고, MDC처럼 스레드 로컬을 읽는 곳에서는 복원 설정도 확인한다. 구독별 값 차이는 [[Spring WebFlux와 리액티브 스트림#WebClient의 두 호출에 요청 ID 전달하기|두 WebClient 호출의 요청 ID]]에서 볼 수 있다.
- **네트워크 전파와 로그 필드** — Boot 4.2에서 W3C 전파는 부가 정보인 Baggage를 전달할 수 있다. B3에서 전파할 필드는 직접 지정한다. MDC에 넣어 로그와 연결할 필드는 별도로 설정한다. 아래 예에서는 하위 서비스와 로컬 로그에 같은 필드 하나를 사용한다.

  ```properties
  management.tracing.baggage.remote-fields=region
  management.tracing.baggage.correlation.fields=region
  ```
- **로그와 트레이스 연결** — `logging.pattern.level`에 `%X{traceId}`, `%X{spanId}`를 넣거나 Boot의 기본 상관관계 패턴을 사용한다. [[관측 가능성 3요소#주문 지연 경보에서 한 건의 원인까지|주문 지연 경보 예제]]에서 개별 요청의 로그를 찾는 순서를 확인한다.

#### 제출자가 값을 바꾸면 워커에서도 바뀔까?

Micrometer Context Propagation 1.2.1에서 주문 ID와 다른 값 하나를 각각 `ThreadLocal`에 넣었다. 주문 ID만 `ContextRegistry`에 등록하고 제출자에서 `captureAll()`로 스냅샷을 만들었다. 워커 한 개를 재사용하면서 두 값을 읽었다.

| 값을 읽은 시점 | 주문 ID | 미등록 값 |
|---|---|---|
| 제출자가 캡처할 때 | 42 | A |
| 제출자가 값을 바꾼 뒤 | 43 | B |
| 워커가 작업을 받기 전 | W | X |
| 워커가 스냅샷을 적용한 동안 | 42 | X |
| 워커가 범위를 닫은 뒤 | W | X |

워커에는 **캡처 시점**의 주문 ID가 보인다. 등록한 접근자(accessor)가 읽은 값만 담았으므로 미등록 값은 X로 유지된다. DB 트랜잭션도 이 설정으로 전달되지 않는다.

워커에서 `snapshot.setThreadLocals()`가 반환한 범위(scope)를 `try-with-resources`로 닫았다. 정상 종료와 예외 종료 모두 다음 작업에서 W가 다시 보였다.

### 타이머와 게이지의 집계 범위

- **카디널리티(cardinality)** — 한 태그의 서로 다른 값 개수와 전체 태그 조합 수를 구분한다. [[#주문 조회의 업무 태그와 타이머|주문 번호와 타이머 예]]에서 같은 주문이어도 `order.type`이나 오류 태그까지 달라지면 타이머가 더 나뉠 수 있다.
- **게이지(Gauge)의 관측 대상** — Micrometer 1.17.1의 기본 게이지는 관측 객체를 약한 참조(weak reference)로 보유한다. `AtomicInteger`를 등록한 뒤 애플리케이션에서 참조를 유지하지 않으면 GC 후 `NaN` 등이 나타날 수 있다.

  같은 이름·태그로 새 객체를 등록하면 어느 값을 읽을까? Micrometer 1.18.1의 `SimpleMeterRegistry`에서 대기 주문 수를 담은 두 객체를 모두 유지했다.

  ```java
  var first = registry.gauge("orders.queued", new AtomicInteger(2));
  var next = registry.gauge("orders.queued", new AtomicInteger(7));
  next.set(9);
  ```

  `next.get()`은 9였지만 `registry.get("orders.queued").gauge().value()`는 2였다. 게이지 하나가 처음 객체를 계속 보고 있어서 `first.set(3)`을 실행하자 3으로 바뀌었다.
- **순간값과 누적값**: Gauge는 관측 시점의 값이므로 두 수집 사이의 짧은 큐 길이 급증을 놓칠 수 있다. 누적 요청 수는 Counter, 지연 분포는 Timer 등 목적에 맞는 meter로 기록하고 Gauge만으로 피크가 없었다고 판단하지 않는다.
- **최댓값과 백분위** — 기본 `Timer`의 `max`는 [[#Timer의 최댓값이 0이 되어도 누적 건수는 남는다|시간 창이 지나면 0으로 돌아갈 수 있다]]. `publishPercentiles` 값은 각 인스턴스의 지연을 요약한다. 서비스 전체 p99는 [[ELK와 Prometheus Grafana#히스토그램은 버킷을 합산한 뒤 백분위수를 계산한다|인스턴스별 분포를 합친 뒤 계산한다]].

### Boot 설정을 바꾼 뒤 확인할 지표

- **노출과 전송 구분** — trace exporter는 수집 백엔드로 데이터를 보내며 Actuator의 웹 endpoint 노출 목록으로 켜는 기능이 아니다. `httpexchanges` 등 관리 엔드포인트의 접근 권한과 trace exporter의 인증·민감 정보 제거는 각각 설정한다.
- **Boot 4.2 업그레이드 후 대시보드** — OpenTelemetry 관측 규약으로 전환하면 아래 HTTP 요청 이름과 같은 일부 커스터마이징이 적용되지 않는다. 전환 전후의 실제 이름·속성을 확인해 대시보드와 경보를 맞춘다. 활성 관측용 `LongTaskTimer`도 기본 등록되지 않는다. 기존 타이머가 필요할 때만 마지막 설정을 켠다.

  ```properties
  management.observations.conventions=open-telemetry
  # OpenTelemetry 규약에서 적용되지 않는 이름 설정의 예
  management.observations.http.server.requests.name=custom.http.requests
  management.metrics.observations.include-active-long-task-timer=true
  ```
- **처리된 5xx의 오류 속성**: Framework 7.1은 표준 예외 리졸버와 `ResponseEntityExceptionHandler`가 5xx 응답으로 처리한 예외를 서버 관측에 기록한다. 기본 Micrometer 규약에서 이전에도 같은 요청의 `outcome`은 `SERVER_ERROR`였으나 `error`가 `none`이었다. 전환 뒤 `error` 기준 경보가 늘면 배포 전후 상태 코드와 예외 태그 분포를 함께 비교한다.

### Timer의 최댓값이 0이 되어도 누적 건수는 남는다

Micrometer 1.18.0의 `SimpleMeterRegistry`에 테스트 시계를 넣어 누적형 `Timer`를 읽었다. `distributionStatisticExpiry`를 2초, `distributionStatisticBufferLength`를 3으로 지정했다. 처음 250ms를 기록하고, 7초에 20ms를 한 번 더 기록했다.

| 시계 | 누적 건수 | 누적 시간 | `max` |
|---|---:|---:|---:|
| 0초 | 1 | 250ms | 250ms |
| 5초 | 1 | 250ms | 250ms |
| 6초 | 1 | 250ms | 0ms |
| 7초 | 2 | 270ms | 20ms |

이 구성의 최댓값은 `2초 × 3 = 6초` 뒤 비었다. 같은 타이머의 누적 건수와 시간은 남아 있다. `max`가 0인 구간을 읽을 때 그동안 기록된 새 요청이 있었는지도 함께 확인한다.

### 타이머의 300ms가 Prometheus에서 0.3으로 보이는 이유

주문 조회 세 건에 299ms, 300ms, 301ms가 걸렸다. 이 중 **300ms 이하**인 두 건을 세려면 앱의 `order.lookup` 타이머에 300ms 경계를 지정한다. Spring Boot 4.2.1과 Micrometer 1.18.1에서 Actuator와 `micrometer-registry-prometheus`를 사용했다. 다음은 `application.properties`에 넣을 설정이다.

```properties
management.metrics.distribution.slo.order.lookup=300ms
```

로컬에서 `/actuator/prometheus`를 노출하고 `order.type=standard`인 타이머에 세 시간을 차례로 기록했다. `order_lookup_seconds_bucket`의 상한 `le`는 **초** 단위다. `le="0.3"`에는 경계와 같은 300ms도 포함된다.

| 방금 기록한 값 | 0.3초 이하 누계 | 전체 누계 |
|---|---:|---:|
| 299ms | 1 | 1 |
| 300ms | 2 | 2 |
| 301ms | 2 | 3 |

이때 전체 누계는 `order_lookup_seconds_count`에서 읽었다. 별도 히스토그램 설정 없이 위 한 줄을 빼면 전체 3건은 보이지만 해당 버킷은 나오지 않았다. [[SLI SLO와 에러 버짓#클래식 버킷 하나가 빠지면 비율은 어떻게 달라질까?|일부 인스턴스에만 설정을 적용했을 때의 비율]]도 확인한다.

#### 조회식의 값을 그대로 설정에 쓰면

| 설정값 | 이 타이머에서의 결과 |
|---|---|
| `300ms`, `PT0.3S`, `300` | 세 경우 모두 300ms |
| `0.3s` | 설정을 읽을 때 변환 실패 |
| `0.3` | 설정은 읽지만 타이머 등록 실패 |

단위 없는 숫자를 타이머에 적용할 때 Boot가 정수 밀리초로 바꾼다. 마지막 값은 소수부가 잘려 0ms가 되고, Micrometer가 0 이하인 경계를 거부한다. 지연 목표에는 `300ms`처럼 단위까지 쓴다.

### 주문 조회 한 건이 HTTP 타이머에 기록되는 시점

[[DispatcherServlet 요청 처리 흐름#주문 조회가 비동기로 완료될 때|주문 42의 비동기 조회]]를 Framework 7.1.0, Tomcat 11.0.27, Micrometer 1.18.0에서 실행했다. `ServerHttpObservationFilter`를 `REQUEST`와 `ASYNC`에 등록하고 기본 HTTP 관측 규약을 사용했다. 인터셉터는 두 번 실행됐지만, `http.server.requests`의 완료 횟수는 `Callable` 대기 중 0, 요청 종료 뒤 1이었다.

예외 이름은 `OrderNotFoundException`이다. 두 실패 경로 모두 Advice가 응답을 작성했다.

| 주문 42 | HTTP·`outcome` | `error` |
|---|---|---|
| 주문 있음 | 200 · `SUCCESS` | `none` |
| 주문 없음 | 404 · `CLIENT_ERROR` | `none` |
| 주문 없음, 예외도 기록 | 404 · `CLIENT_ERROR` | 예외 이름 |

두 404의 본문에는 같은 `ENTITY_NOT_FOUND` 코드가 있었다. 마지막 행에서만 Advice가 Framework 7.1의 `recordHandledException`으로 처리한 예외를 HTTP 관측 필터에 전달했다. 세 요청 모두 메트릭의 `uri` 태그는 `/orders/{id}`였다. 404 빈도를 볼 때는 상태 태그를, 해당 관측에 기록된 예외를 볼 때는 오류 태그를 확인한다.

### 로그에 추적 ID가 있고 전송된 스팬이 없는 경우

앞의 주문 42 조회를 Micrometer Tracing 1.8.0의 OTel 브리지와 Logback으로 실행했다. 현재 스팬의 ID를 MDC에 넣는 리스너와 스팬을 받는 인메모리 exporter를 등록한 상태에서 샘플러 결정만 바꿨다.

| 샘플러 결정 | 조회 중 로그의 ID | exporter가 받은 스팬 |
|---|---|---|
| 기록하고 샘플링 | 두 ID 있음 | 1개 |
| 버림 | 두 ID 있음 | 0개 |

MDC의 `traceId`·`spanId`는 현재 스팬의 컨텍스트에서 가져온다. OTel SDK는 버린 스팬의 컨텍스트에도 ID를 유지한다. 이 예처럼 부모 스팬이 없는 조회 범위가 끝나면 다음 로그의 두 ID는 비었다. 조회 중 ID가 있었다면 스팬 전송 여부를 볼 때 샘플러 결정도 함께 확인한다.

## 심화 Q&A

### Q. 같은 주문 조회에서 메트릭과 트레이스는 각각 무엇을 보여 줄까?

주문 두 건을 처리한 **건수와 시간**은 같은 태그로 묶은 타이머에서 읽는다. 그중 **주문 42가 어느 하위 호출을 기다렸는지** 보려면 해당 요청의 부모·자식 스팬을 잇는 트레이스가 필요하다.

Micrometer는 하나의 `Observation`을 각 핸들러에 전달한다. 메트릭 핸들러와 트레이싱 핸들러는 독립적으로 설치할 수 있고, 실제 트레이스가 저장되는지는 샘플링과 내보내기 설정에도 달려 있다.

### Q. 브리지를 바꾸면 트레이스 ID의 길이도 바뀔까?
브리지 이름만으로 ID 길이를 알 수 없다. B3는 64비트와 128비트 트레이스 ID를 모두 지원하고 W3C Trace Context는 128비트를 쓴다. Brave에서 OpenTelemetry로 옮길 때도 송신 측이 어떤 헤더를 쓰고 수신 측이 어떤 형식과 ID 길이를 읽을 수 있는지 확인한다.

### Q. 10% 샘플링에서 빠진 오류 요청을 나중에 복구할 수 있을까?

요청 시작 시 헤드 샘플러가 기록하지 않은 스팬은 오류를 확인한 뒤에도 복원할 수 없다. [[#로그에 추적 ID가 있고 전송된 스팬이 없는 경우|로그에 추적 ID가 남았더라도]] 마찬가지다. [[관측 가능성 3요소#Q. 트레이스 10%를 남기면 결제 실패 5건 중 몇 건을 볼 수 있을까?|10% 독립 추출에서 실패 다섯 건이 모두 빠질 확률]]을 고려해 오류 메트릭과 로그를 별도로 남긴다.

수집기가 오류를 보고 선택하는 테일 샘플링도 수집기까지 도착한 스팬에만 적용된다. [[분산 트레이싱#실패한 결제가 트레이스에서 빠진 경우|저장 여부를 정한 뒤에 오류 스팬이 도착한 경우]]도 확인한다.

### Q. 첫 호출 실패 뒤 두 번 더 시도하면 `@Observed`는 몇 건을 셀까?

한 메서드 안에서 최초 호출과 재시도 두 번이 끝나면 `@Observed`는 프록시를 통과한 호출 한 건을 기록한다. 각 시도를 따로 재려면 호출마다 `Observation.createNotStarted`로 관측을 만들어 시작하고 그 시도가 끝날 때 종료한다.

예를 들어 주문 조회 한 건이 외부 카탈로그를 세 번 호출해 마지막에 성공했다고 하자. Micrometer 1.18.0의 `DefaultMeterObservationHandler`로 두 경계를 계측하면 다음처럼 기록된다.

| 관측 범위 | 기록된 타이머 횟수 |
|---|---|
| 전체 요청 | 성공 1 |
| 각 시도 | 예외 2, 성공 1 |

전체 요청의 이름은 `order.lookup`, 각 시도의 이름은 `catalog.attempt`다. 실패한 두 시도의 예외 타입은 `IllegalStateException`이었다.

두 값은 각각 업무 요청과 외부 호출을 센다. 반대로 업무 메서드를 같은 이름·태그의 관측으로 두 번 감싸면 한 번의 성공이 같은 타이머에 2회 기록된다. 자동 계측된 메서드에 수동 관측을 추가하기 전에는 두 관측이 어디서 시작하고 끝나는지 확인한다.

### Q. 서로 다른 요청의 메시지를 배치로 받으면 부모 스팬은 누구일까?

한 스팬에 두 부모를 둘 수 없으므로 주문 42와 43을 함께 처리하는 스팬에는 각 메시지의 생성 문맥을 스팬 링크(span link)로 남긴다. 단건 처리라면 [[분산 트레이스 ID 전파#단건 메시지를 HTTP로 받으면 부모 스팬은 누구일까?|기존 HTTP 스팬을 부모로 두는 경우와 발행 문맥을 부모로 쓰는 경우]]를 구분한다.

이 관계와 **관측이 끝나는 시점**은 따로 확인한다. [[분산 트레이싱#주문 두 건을 한 배치로 받으면 몇 건이 관측될까?|Spring Kafka 4.1.1·4.2.1의 주문 두 건]]에서는 레코드별 관측을 켜자 리스너가 실행되기 전에 이미 관측 두 건이 끝났다.

### Q. Sleuth 3.1을 사용한 서비스와 Boot 3.0을 함께 운영할 수 있을까?

서비스 간 전파 형식이 맞으면 한 요청을 이어 볼 수 있다. Sleuth 3.1은 Boot 2 계열에서 쓰고 Boot 3.0에서는 Micrometer Tracing으로 전환한다. [[분산 트레이싱#Q. Sleuth의 추적 설정을 Boot 3.0과 맞추려면?|전환 중인 두 서비스의 전파 설정]]을 비교하고 브리지, 내보내기 경로, 비동기 구간의 문맥 전달도 확인한다.

## 관련 개념
- [관측 가능성 3요소](../../인프라와%20운영/모니터링과%20로깅/관측%20가능성%203요소.md)
- [분산 트레이싱](../../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
- [분산 트레이스 ID 전파](../../인프라와%20운영/관측성%20심화/분산%20트레이스%20ID%20전파.md)
- [ELK와 Prometheus Grafana](../../인프라와%20운영/모니터링과%20로깅/ELK와%20Prometheus%20Grafana.md)
- [컨슈머 랙과 백프레셔](../../메시지%20큐/Kafka/컨슈머%20랙과%20백프레셔.md) — 메시지 처리 스팬이 짧아도 대기열이 늘 수 있다. 파티션별 처리 진도와 유입량을 비교한다.

## 참고 자료

Boot 3.5·4.1·4.2의 계측 설정과 Framework 7.1의 서버 오류 기록을 다룬다. 구현별 예제는 Micrometer 1.17.1·1.18.0·1.18.1, Micrometer Tracing 1.8.0과 Context Propagation 1.2.1 기준이다.

### 계측 구성과 서버 오류 기록

- [Micrometer Observation Components](https://docs.micrometer.io/micrometer/reference/observation/components.html) — 핸들러·카디널리티·ObservedAspect.
- [DefaultMeterObservationHandler 1.18.0](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.0/micrometer-core/src/main/java/io/micrometer/core/instrument/observation/DefaultMeterObservationHandler.java) · [1.18.1](https://github.com/micrometer-metrics/micrometer/blob/v1.18.1/micrometer-core/src/main/java/io/micrometer/core/instrument/observation/DefaultMeterObservationHandler.java#L131-L164) — 종료된 관측의 타이머 집계와 오류 태그, 낮은 카디널리티로 분류한 값의 사용.
- [서블릿 HTTP 관측 필터 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/filter/ServerHttpObservationFilter.java) — 비동기 종료 시점과 처리된 예외를 관측에 기록하는 API.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#server-errors-are-recorded-on-the-http-server-observation) — 처리된 5xx의 관측 오류 기록.
- [Boot Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — 애너테이션 계측·컨텍스트 전파.
- [Sleuth 3.1 지원 범위](https://docs.spring.io/spring-cloud-sleuth/docs/current/reference/html/) · [Micrometer 이전 가이드](https://github.com/micrometer-metrics/tracing/wiki/Spring-Cloud-Sleuth-3.1-Migration-Guide) — Boot 2와 3.0 사이의 추적 문맥 전파.

### Boot 버전별 전송 설정

- [Boot 3.5 Tracing](https://docs.spring.io/spring-boot/3.5/reference/actuator/tracing.html) — 3.5 OTLP 설정 키.
- [Boot Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) — 자동 구성 builder·sampling·OTLP와 Boot 4.2의 W3C/B3 부가 데이터 전파·MDC 설정.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes) — 공통 OTLP 주소·OpenTelemetry 규약·활성 관측 타이머.
- [Boot 4.2.1의 공통 OTLP 설정](https://github.com/spring-projects/spring-boot/blob/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/observability.adoc) — HTTP 경로를 덧붙이는 조건과 신호별 설정의 우선순위.

### 비동기 반환과 타이머 종료

- [ObservedAspect 1.18.0 소스](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.0/micrometer-observation/src/main/java/io/micrometer/observation/aop/ObservedAspect.java) — 선언 반환형과 완료 콜백에 따라 관측을 끝내는 위치.
- [AbstractTimer 1.18.1 소스](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.1/micrometer-core/src/main/java/io/micrometer/core/instrument/AbstractTimer.java) — Supplier 반환까지의 측정 경계.
- [Java 25 CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — `whenComplete` 호출 조건과 취소의 예외 완료 처리.
- [Timer.Sample 1.18.1 소스](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.1/micrometer-core/src/main/java/io/micrometer/core/instrument/Timer.java) — stop 호출마다 기록하는 동작.

### 스팬 기록과 샘플링

- [OpenTelemetry Sampling](https://opentelemetry.io/docs/concepts/sampling/) — head/tail 결정 시점과 운영 비용.
- [OTel SDK의 샘플링](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling) — 샘플러 결정과 기록·내보내기 경로.
- [Boot 4.1.1 Tracing 고정 문서](https://github.com/spring-projects/spring-boot/blob/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/tracing.adoc) — 부모 기반 샘플링과 로컬 루트의 확률 설정.
- OTel 샘플러 설정 [4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-micrometer-tracing-opentelemetry/src/main/java/org/springframework/boot/micrometer/tracing/opentelemetry/autoconfigure/OpenTelemetryTracingProperties.java) · [4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-micrometer-tracing-opentelemetry/src/main/java/org/springframework/boot/micrometer/tracing/opentelemetry/autoconfigure/OpenTelemetryTracingProperties.java) — 두 버전의 기본 샘플러 값.
- [Boot 4.1.1 OTel 자동 구성](https://github.com/spring-projects/spring-boot/blob/v4.1.1/module/spring-boot-micrometer-tracing-opentelemetry/src/main/java/org/springframework/boot/micrometer/tracing/opentelemetry/autoconfigure/OpenTelemetryTracingAutoConfiguration.java) — 설정에 따라 사용하는 실제 샘플러와 부모 기반 분기.

### 요청 문맥과 추적 ID 전달

- [W3C Trace Context §3.2.2](https://www.w3.org/TR/trace-context/#traceparent-header-field-values) — trace-id와 호출자가 보낸 parent-id의 의미.
- [B3 Propagation](https://github.com/openzipkin/b3-propagation) — 64/128비트 trace ID와 전파 형식.
- [Logback의 MDC](https://logback.qos.ch/manual/mdc.html) — 스레드별 로그 문맥과 작업 스레드로 값을 전달하는 조건.
- [Micrometer의 MDC 리스너](https://github.com/micrometer-metrics/tracing/blob/v1.8.0/micrometer-tracing-bridges/micrometer-tracing-bridge-otel/src/main/java/io/micrometer/tracing/otel/bridge/Slf4JEventListener.java) — 스팬 범위에 맞춰 ID를 설정·복원·제거한다.
- [Context Propagation Purpose](https://docs.micrometer.io/context-propagation/reference/purpose.html) — accessor·캡처·scope의 역할.
- [ContextSnapshot 예제](https://docs.micrometer.io/context-propagation/reference/usage.html) · [Context Propagation 1.2.1 구현](https://github.com/micrometer-metrics/context-propagation/blob/v1.2.1/context-propagation/src/main/java/io/micrometer/context/DefaultContextSnapshot.java) — 캡처한 값의 적용과 범위를 닫을 때의 복원.
- [OpenTelemetry 메시징 스팬 1.46.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.46.0/docs/messaging/messaging-spans.md#L312-L362) — 개발 중 규약에서 배치의 링크와 단건 처리 스팬의 부모 선택.
- Spring Kafka의 배치 관측 [4.1.1](https://github.com/spring-projects/spring-kafka/blob/v4.1.1/spring-kafka-docs/src/main/antora/modules/ROOT/pages/kafka/micrometer.adoc) · [4.2.1](https://github.com/spring-projects/spring-kafka/blob/v4.2.1/spring-kafka-docs/src/main/antora/modules/ROOT/pages/kafka/micrometer.adoc) — 리스너 단위 관측과 `recordObservationsInBatch` 옵션.

### 타이머·게이지와 Prometheus 집계

- [Micrometer Timers](https://docs.micrometer.io/micrometer/reference/concepts/timers.html) — 시간 창과 Timer 집계.
- [Boot 4.2.1의 메트릭 설정](https://github.com/spring-projects/spring-boot/blob/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/metrics.adoc) · [Boot 4.2.1 타이머 단위 변환](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-micrometer-metrics/src/main/java/org/springframework/boot/micrometer/metrics/autoconfigure/MeterValue.java#L63-L88) — SLO 버킷 설정과 단위 없는 숫자의 처리.
- [Micrometer Prometheus 레지스트리](https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html) · [1.18.1 경계값 검증](https://github.com/micrometer-metrics/micrometer/blob/v1.18.1/micrometer-core/src/main/java/io/micrometer/core/instrument/distribution/DistributionStatisticConfig.java#L473-L480) — 타이머가 노출하는 초 단위 시계열, 같은 이름의 태그 키를 맞추는 이유와 양수 경계 조건.
- [PromQL 벡터 선택자](https://prometheus.io/docs/prometheus/latest/querying/basics/#instant-vector-selectors) — Prometheus 3.17.0에서 빈 값과 일치하는 라벨 조건이 선택하는 시계열.
- [Histograms and Percentiles](https://docs.micrometer.io/micrometer/reference/concepts/histogram-quantiles.html) — 히스토그램·백분위 집계 범위.
- [MeterRegistry 1.18.1 소스](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.1/micrometer-core/src/main/java/io/micrometer/core/instrument/MeterRegistry.java) — `gauge()`의 반환 객체와 같은 ID로 등록한 계측기의 재사용.
- [Micrometer Gauges](https://docs.micrometer.io/micrometer/reference/concepts/gauges.html) — 관측 객체 수명·순간값·같은 meter 재등록.
- [DefaultGauge 1.17.1](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.17.1/micrometer-core/src/main/java/io/micrometer/core/instrument/internal/DefaultGauge.java) — 약한 참조와 대상 소멸 시 값.
