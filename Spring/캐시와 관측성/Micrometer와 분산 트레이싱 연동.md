---
category: "Spring/캐시와 관측성"
tags: ["spring", "spring-boot", "micrometer", "observability", "tracing", "opentelemetry"]
updated: 2026-12-01
---

# Micrometer와 분산 트레이싱 연동

## 핵심 정의
Micrometer는 애플리케이션에서 요청 수와 처리 시간 같은 메트릭(metric)을 계측하고 Prometheus·Datadog 등으로 내보내는 공통 추상화다. Micrometer Tracing은 한 요청이 여러 서비스를 지나는 경로를 스팬(span)으로 기록하고, 관련 스팬을 트레이스(trace)로 묶는다. Brave 또는 OpenTelemetry 브리지를 통해 스팬 생성과 컨텍스트 전파를 처리한다.

Micrometer Observation API에서는 HTTP 요청 처리처럼 한 번의 작업을 관측으로 표현한다. 등록된 핸들러가 그 관측을 메트릭과 트레이스로 기록할 수 있다. Spring Boot 3부터 이 조합을 사용한다. 이전 Spring Cloud Sleuth는 수명이 종료됐으며 Spring Boot 3를 지원하지 않는다.

## 동작 원리 / 구조

### 계측 계층 구조

```mermaid
flowchart TD
    accTitle: 한 번의 Observation을 메트릭과 트레이스에 기록하는 경로
    accDescr: 등록한 메트릭 핸들러는 요청 타이머를 기록하고 트레이싱 핸들러는 스팬을 기록한다. 트레이싱을 구성했다면 선택한 브리지와 전송 경로가 뒤따른다.
    A["요청 한 건"] --> O["Micrometer Observation"]
    O --> M["메트릭 핸들러<br/>타이머 기록"]
    O --> T["트레이싱 핸들러<br/>스팬 기록"]
    T --> B["Brave 또는 OpenTelemetry<br/>선택한 exporter로 전송"]
```

등록된 `ObservationHandler`가 Observation 생명주기에 반응한다. 메트릭 핸들러와 트레이싱 핸들러를 함께 구성하면 같은 관측에서 타이머와 스팬을 만들 수 있지만, 핸들러가 없으면 해당 신호는 생성되지 않으며 스팬의 기록·전송 여부는 샘플링 정책에도 좌우된다.

Boot 자동 구성에는 Brave 또는 OpenTelemetry 중 사용할 트레이서와 exporter 조합을 명확하게 선택한다. 두 브리지를 무심코 추가하면 어떤 빈이 구성되는지 불명확해질 수 있지만 항상 특정 형태의 중복 스팬이나 기동 실패가 발생한다고 단정하지 않는다. 기존 백엔드와 전파 규약, 필요한 exporter 지원으로 선택한다.

### 요청 하나가 트레이스로 기록되는 흐름

```mermaid
sequenceDiagram
    accTitle: 두 서비스를 잇는 세 스팬의 부모 관계
    accDescr: 첫 HTTP 요청에 추적 헤더가 없어 서비스 A가 새 트레이스를 시작한다. A의 외부 호출 스팬 A2는 A1의 자식이다. 서비스 B는 전달받은 A2를 부모로 B1을 시작해 같은 트레이스에 참여한다.
    participant Client
    participant SvcA as Service A (Controller)
    participant SvcB as Service B

    Client->>SvcA: HTTP 요청 (traceparent 없음)
    Note over SvcA: 서버 스팬 A1 시작, 새 트레이스 T
    Note over SvcA: 외부 호출의 클라이언트 스팬 A2 시작 (부모 A1)
    SvcA->>SvcB: traceparent로 T와 A2 전달
    Note over SvcB: 같은 T에서 서버 스팬 B1 시작 (부모 A2)
    SvcB-->>SvcA: 응답
    Note over SvcA: 호출 스팬 A2 종료 후 요청 처리 계속
    SvcA-->>Client: 응답
```

Boot의 HTTP 자동 전파를 받으려면 자동 구성된 `WebClient.Builder`나 `RestClient.Builder`로 클라이언트를 만든다. 기존 `RestTemplateBuilder` 지원은 Boot 4.2에서 deprecated다. Feign도 관측 capability와 registry가 연결돼야 한다. 전파 헤더(W3C/B3)는 트레이서 구현체와 별개의 설정이다. Kafka 등 메시징은 해당 클라이언트·리스너의 observation 옵션을 켜야 하며, MDC의 `traceId`/`spanId`는 로그 패턴에 포함해 로그와 트레이스를 연결한다.

T·A1·A2·B1은 관계를 보여 주는 설명용 이름이다. W3C `traceparent`에서 받는 쪽이 읽는 `parent-id`는 보내는 쪽 스팬 A2의 ID다.

### 설정 예시 (Spring Boot 3.5, OTLP HTTP 기준)

Actuator, `micrometer-tracing-bridge-otel`, `opentelemetry-exporter-otlp` 의존성이 있다는 전제다.

```yaml
management:
  tracing:
    sampling:
      probability: 0.1   # 기본 확률 10%; 전송량·관측 요구에 맞게 조정
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

```java
@RestController
@RequiredArgsConstructor
class OrderController {

    private final ObservationRegistry observationRegistry;
    private final OrderService orderService;

    @GetMapping("/orders/{id}")
    Order get(@PathVariable("id") Long id) {
        return Observation.createNotStarted("order.lookup", observationRegistry)
            .lowCardinalityKeyValue("order.type", "standard")
            .observe(() -> orderService.findById(id));
    }
}
```

예제에서 주문 42와 43을 한 번씩 정상 조회했다고 하자. 메트릭 핸들러를 등록한 Micrometer 1.17.1·1.18.0에서 `order.type=standard`는 두 호출에 공통이다. 주문 번호를 각각 고카디널리티 값(`highCardinalityKeyValue`)으로 추가해도 다음과 같이 집계된다.

| 관측 결과 | 값 |
|---|---|
| `order.lookup` 타이머 수 | 1개 |
| 그 타이머의 `count` | 2 |
| 타이머에 붙은 업무 태그 | `order.type=standard` |

같은 주문 번호를 `lowCardinalityKeyValue`로 등록하면 메트릭에 번호 태그가 붙어 주문마다 별도 시계열이 생긴다. 요청 한 건을 따라가는 정보는 수집·보호 정책에 맞춰 트레이스 속성이나 로그에 둔다.

Boot 4.1에서는 트레이스 전용 주소를 설정한다. Boot 4.2부터는 트레이스·로그·메트릭이 함께 쓸 주소도 설정할 수 있다. 다음은 두 키의 예다.

```properties
# 트레이스 전용
management.opentelemetry.tracing.export.otlp.endpoint=http://collector:4318/v1/traces
# Boot 4.2부터 쓰는 공통 주소
management.opentelemetry.otlp.endpoint=http://collector:4318
```

둘 다 있으면 신호 전용 설정이 우선이다. HTTP 전송의 공통 주소에는 신호에 따라 `/v1/traces`, `/v1/logs`, `/v1/metrics`가 붙으므로 위 공통 값은 호스트와 포트까지만 적었다.

직접 만든 `Observation`은 레지스트리에 등록한 핸들러를 사용한다. `@Observed` 메서드를 관측하려면 `ObservedAspect`와 AOP 설정이 필요하다. Boot 자동 구성에서는 AspectJ 의존성과 아래 설정을 확인한다. 이미 관측하는 컨트롤러에 같은 계측을 다시 붙이는지도 살핀다.

```properties
management.observations.annotations.enabled=true
```

## 실무 관점
- **부모와 샘플링** — Boot의 기본 확률은 10%다. Boot 4.1.1의 기본 OpenTelemetry sampler는 `parent-based-trace-id-ratio`다. 부모가 없는 트레이스에 확률을 적용하고, 부모가 있으면 그 sampled 결정을 따른다. `probability=0`에서도 부모가 sampled인 스팬은 남을 수 있다. 헤더 신뢰 범위는 [[분산 트레이스 ID 전파]]에서 다룬다.
- **수집기에서 보관할 요청 선택** — 오류·고지연 기준을 적용할 tail sampler까지 필요한 스팬이 도착해야 한다. 애플리케이션이 먼저 버린 스팬은 수집기에서 복원할 수 없다. 보존 범위를 정할 때 전송량·버퍼·판정 대기 시간을 함께 본다.
- **의존성 조합**: Boot 4.1은 OTel+OTLP용 `spring-boot-starter-opentelemetry`, Brave+Zipkin용 `spring-boot-starter-zipkin`을 제공한다. 원하는 조합과 실제 자동 구성 빈을 확인하고, Boot 3.5의 개별 bridge/exporter 의존성 예제를 그대로 섞지 않는다.
- **비동기 경계에서 컨텍스트 전파가 끊기는 문제**가 흔하다. `@Async`, 커스텀 `ExecutorService`, 리액티브 체인에서 스레드가 바뀌면 Micrometer의 `ContextPropagation` API(예: `ContextSnapshotFactory`)나 Reactor의 `Context` 연동을 명시적으로 구성하지 않으면 자식 스팬이 부모와 연결되지 않고 별도 트레이스로 잘려 보인다.
- **전파 대상과 수명**: Context Propagation 1.2.1의 snapshot은 등록된 accessor가 읽은 값을 캡처한다. 이후 원래 `ThreadLocal`에 다른 값을 설정해도 이미 만든 snapshot이 갱신되지는 않는다. `snapshot.setThreadLocals()`로 연 scope를 닫으면 실행 스레드의 이전 값을 복원하므로 `try-with-resources`로 범위를 제한한다. 모든 `ThreadLocal`이나 DB 트랜잭션이 자동 이전되는 기능으로 해석하지 않는다.
- **네트워크 전파와 로그 필드** — Boot 4.2에서 W3C 전파는 부가 정보인 Baggage를 전달할 수 있다. B3에서 전파할 필드는 직접 지정한다. MDC에 넣어 로그와 연결할 필드는 별도로 설정한다. 아래 예에서는 하위 서비스와 로컬 로그에 같은 필드 하나를 사용한다.

  ```properties
  management.tracing.baggage.remote-fields=region
  management.tracing.baggage.correlation.fields=region
  ```
- **로그-트레이스 상관관계**는 `logging.pattern.level`에 `%X{traceId}`, `%X{spanId}`를 넣거나 Spring Boot의 기본 correlation 패턴을 사용해 구성한다. 이 조합이 없으면 트레이스로 이상 구간을 찾아도 관련 로그를 수동으로 대조해야 해 장애 대응 속도가 떨어진다. [[관측 가능성 3요소]]에서 메트릭·로그·트레이스 삼각 연계를 다룬다.
- **카디널리티(cardinality)**: 한 태그에서 나오는 서로 다른 값의 수와 전체 태그 조합이 만드는 시계열 수를 구분한다. 표준 메트릭 핸들러는 Observation에서 저카디널리티로 분류한 키와 값을 메트릭 태그로 사용한다. `highCardinalityKeyValue`는 기본적으로 트레이스에만 포함되므로 이를 썼다는 이유로 메트릭 시계열이 폭증하지 않는다. 사용자 ID·주문 번호를 low-cardinality 태그에 넣거나 커스텀 Meter 태그로 옮기는 것이 위험하다. 트레이스 속성도 개인정보·검색 비용을 고려한다.
- **Gauge의 관측 대상**: Micrometer 1.17.1의 기본 Gauge는 관측 객체를 약한 참조(Weak Reference)로 보유한다. 임시 `AtomicInteger`만 등록하고 애플리케이션이 참조를 유지하지 않으면 GC 후 `NaN` 등이 나타날 수 있다. 같은 이름·태그로 새 객체를 재등록해도 기존 meter의 관측 대상이 교체되지 않는다. 기존 객체를 갱신하거나 명시적으로 기존 meter를 제거한 뒤 재등록한다.
- **순간값과 누적값**: Gauge는 관측 시점의 값이므로 두 수집 사이의 짧은 큐 길이 급증을 놓칠 수 있다. 누적 요청 수는 Counter, 지연 분포는 Timer 등 목적에 맞는 meter로 기록하고 Gauge만으로 피크가 없었다고 판단하지 않는다.
- **비동기 작업의 측정 끝점**: Micrometer 1.17.1의 `timer.record(() -> future)`는 Supplier가 Future를 반환할 때까지 측정한다. 실제 작업 완료를 재려면 완료 경로에서 `Timer.Sample.stop(timer)`을 호출하거나 해당 비동기 타입을 지원하는 계측을 사용한다. 같은 sample의 `stop`을 여러 번 호출하면 매번 기록되므로 성공·실패·취소 경로가 중복 계측하지 않도록 한다. `@Timed`의 Future 지원 계약을 일반 `Timer.record`에 그대로 적용하지 않는다.
- **최댓값과 백분위 해석**: 기본 Timer 구현의 `max`는 시간 창이 만료되면 0으로 돌아갈 수 있어 프로세스 기동 이후 최댓값이 아니다. `publishPercentiles`로 계산한 인스턴스별 p99를 평균내도 서비스 전체 p99가 되지 않는다. 여러 인스턴스를 합쳐 평가하려면 백엔드가 지원하는 histogram과 버킷 경계를 설정하고 [[SLI SLO와 에러 버짓]]의 집계 기준을 따른다.
- **노출과 전송 구분**: trace exporter는 수집 백엔드로 데이터를 보내며 Actuator의 웹 endpoint 노출 목록으로 켜는 기능이 아니다. `httpexchanges` 등 관리 엔드포인트의 접근 권한과 trace exporter의 인증·민감 정보 제거는 각각 설정한다.
- **Boot 4.2 업그레이드 후 대시보드** — OpenTelemetry 관측 규약으로 전환하면 아래 HTTP 요청 이름과 같은 일부 커스터마이징이 적용되지 않는다. 전환 전후의 실제 이름·속성을 확인해 대시보드와 경보를 맞춘다. 활성 관측용 `LongTaskTimer`도 기본 등록되지 않는다. 기존 타이머가 필요할 때만 마지막 설정을 켠다.

  ```properties
  management.observations.conventions=open-telemetry
  # OpenTelemetry 규약에서 적용되지 않는 이름 설정의 예
  management.observations.http.server.requests.name=custom.http.requests
  management.metrics.observations.include-active-long-task-timer=true
  ```
- **처리된 5xx의 오류 속성**: Framework 7.1은 표준 예외 리졸버와 `ResponseEntityExceptionHandler`가 5xx 응답으로 처리한 예외를 서버 관측에 기록한다. 기본 Micrometer 규약에서 이전에도 같은 요청의 `outcome`은 `SERVER_ERROR`였으나 `error`가 `none`이었다. 전환 뒤 `error` 기준 경보가 늘면 배포 전후 상태 코드와 예외 태그 분포를 함께 비교한다.

## 심화 Q&A

### Q. Micrometer Metrics와 Micrometer Tracing은 왜 별도 라이브러리로 분리되어 있는가?
앞의 주문 두 건을 다시 보자. “몇 건을 얼마나 오래 처리했나?”에는 같은 낮은 카디널리티의 태그로 집계한 타이머가 답한다. “주문 42의 조회가 어느 하위 호출을 기다렸나?”에는 해당 요청의 부모·자식 span을 잇는 트레이스가 필요하다.

Micrometer는 하나의 `Observation`을 각 핸들러에 전달한다. 메트릭 핸들러와 트레이싱 핸들러는 독립적으로 설치할 수 있고, 실제 트레이스가 저장되는지는 샘플링과 내보내기 설정에도 달려 있다.

### Q. Brave에서 OpenTelemetry 브리지로 전환할 때 트레이스 ID 포맷이 달라지는가?
항상 그렇지는 않다. B3는 64비트와 128비트 trace ID를 모두 지원하고, W3C Trace Context의 trace ID는 128비트다. Brave=64비트/B3, OTel=128비트/W3C라는 일대일 대응은 성립하지 않는다. 마이그레이션에서는 ID 길이와 consume/produce 헤더 형식을 각각 확인하고, 전환 기간에는 수신 측이 기존 형식도 해석하도록 구성한다.

### Q. 샘플링 비율을 10%로 두면 정작 문제가 된 그 요청이 트레이스로 안 남을 수 있는데 어떻게 대응하는가?
요청 시작 시 head sampler가 기록하지 않기로 한 스팬은 응답 오류를 본 뒤 완전한 트레이스로 되살릴 수 없다. 모든 오류를 보존하려면 필요한 서비스들이 해당 trace의 스팬을 기록·전송하고 collector에서 오류·지연을 보고 tail sampling하도록 구성해야 한다. head와 tail을 함께 쓰면 tail 정책은 head 단계를 통과한 부분집합에만 적용된다. 로그·오류 메트릭은 샘플링과 별도로 남겨 탐지 공백을 보완한다.

### Q. `@Observed` 애너테이션 기반 계측과 `Observation.createNotStarted`로 직접 계측하는 방식의 트레이드오프는?
`@Observed`는 설정한 AOP 프록시를 통과한 메서드 호출을 감싼다. 같은 객체의 내부 호출이나 메서드 안에서 일어나는 시도 하나만 재고 싶다면 해당 블록을 `Observation`으로 직접 감쌀 수 있다.

예를 들어 주문 조회 한 건이 외부 카탈로그를 세 번 호출해 마지막에 성공했다고 하자. Micrometer 1.18.0의 `DefaultMeterObservationHandler`로 두 경계를 계측하면 다음처럼 기록된다.

| 관측 범위 | 기록된 타이머 횟수 |
|---|---|
| 전체 요청 | 성공 1 |
| 각 시도 | 예외 2, 성공 1 |

전체 요청의 이름은 `order.lookup`, 각 시도의 이름은 `catalog.attempt`다. 실패한 두 시도의 예외 타입은 `IllegalStateException`이었다.

두 값은 각각 업무 요청과 외부 호출을 센다. 반대로 업무 메서드를 같은 이름·태그의 관측으로 두 번 감싸면 한 번의 성공이 같은 타이머에 2회 기록된다. 자동 계측된 메서드에 수동 관측을 추가하기 전에는 두 관측이 어디서 시작하고 끝나는지 확인한다.

### Q. 컨슈머가 메시지를 배치로 처리하는 경우 분산 트레이싱 컨텍스트는 어떻게 되는가?
배치에는 서로 다른 부모 trace의 메시지가 섞일 수 있다. 처리 모델에 따라 메시지별 자식 스팬 또는 배치 스팬과 여러 span link로 표현하며, link는 일반 문자열 속성과 다른 관계 표현이다. 모든 배치가 반드시 하나의 새 root여야 하는 것은 아니다. Spring Kafka 배치 리스너는 단건 관측과 지원 범위가 다르므로 버전별 옵션을 확인하고 자동 부모 연결을 가정하지 않는다.

### Q. Micrometer Tracing이 도입되기 전 Spring Cloud Sleuth와 비교했을 때 실무에서 체감되는 가장 큰 차이는?
Sleuth의 마지막 마이너 계열은 3.1이며 Boot 3을 지원하지 않는다. Boot 3부터 Micrometer Tracing으로 이전할 때 bridge/exporter, `spring.sleuth.*`에서 관측·트레이싱 설정으로의 변경, 비동기 전파와 계측 적용 범위를 확인한다. Sleuth에서도 OTel 연동 프로젝트가 있었으므로 Brave만 사용 가능했다고 단정하지 않는다.

## 관련 개념
- [관측 가능성 3요소](../../인프라와%20운영/모니터링과%20로깅/관측%20가능성%203요소.md)
- [분산 트레이싱](../../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
- [분산 트레이스 ID 전파](../../인프라와%20운영/관측성%20심화/분산%20트레이스%20ID%20전파.md)
- [ELK와 Prometheus Grafana](../../인프라와%20운영/모니터링과%20로깅/ELK와%20Prometheus%20Grafana.md)
- [컨슈머 랙과 백프레셔](../../메시지%20큐/Kafka/컨슈머%20랙과%20백프레셔.md) — 메시지 처리 스팬이 짧아도 대기열이 늘 수 있다. 파티션별 처리 진도와 유입량을 비교한다.

## 참고 자료

적용 범위: Boot 3.5·4.1·4.2의 계측 설정과 Framework 7.1 서버 오류 기록. 고정 구현은 Boot 4.1.1·Micrometer 1.17.1·Context Propagation 1.2.1 기준.

- [Micrometer Observation Components](https://docs.micrometer.io/micrometer/reference/observation/components.html) — 핸들러·카디널리티·ObservedAspect.
- [DefaultMeterObservationHandler 1.18.0](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.18.0/micrometer-core/src/main/java/io/micrometer/core/instrument/observation/DefaultMeterObservationHandler.java) — 종료된 관측의 타이머 집계와 오류 태그.
- [Micrometer Timers](https://docs.micrometer.io/micrometer/reference/concepts/timers.html) — 시간 창과 Timer 집계.
- [Histograms and Percentiles](https://docs.micrometer.io/micrometer/reference/concepts/histogram-quantiles.html) — 히스토그램·백분위 집계 범위.
- [AbstractTimer 1.17.1 소스](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.17.1/micrometer-core/src/main/java/io/micrometer/core/instrument/AbstractTimer.java) — Supplier 반환까지의 측정 경계.
- [Timer.Sample 1.17.1 소스](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.17.1/micrometer-core/src/main/java/io/micrometer/core/instrument/Timer.java) — stop 호출마다 기록하는 동작.
- [Micrometer Gauges](https://docs.micrometer.io/micrometer/reference/concepts/gauges.html) — 관측 객체 수명·순간값·같은 meter 재등록.
- [DefaultGauge 1.17.1](https://raw.githubusercontent.com/micrometer-metrics/micrometer/v1.17.1/micrometer-core/src/main/java/io/micrometer/core/instrument/internal/DefaultGauge.java) — 약한 참조와 대상 소멸 시 값.
- [Context Propagation Purpose](https://docs.micrometer.io/context-propagation/reference/purpose.html) — accessor·캡처·scope의 역할.
- [Examples](https://docs.micrometer.io/context-propagation/reference/usage.html) — ContextSnapshot 캡처와 scope 복원.
- [W3C Trace Context §3.2.2](https://www.w3.org/TR/trace-context/#traceparent-header-field-values) — trace-id와 호출자가 보낸 parent-id의 의미.
- [Boot Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) — 자동 구성 builder·sampling·OTLP와 Boot 4.2의 W3C/B3 부가 데이터 전파·MDC 설정.
- [Boot 3.5 Tracing](https://docs.spring.io/spring-boot/3.5/reference/actuator/tracing.html) — 3.5 OTLP 설정 키.
- [Boot Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — 애너테이션 계측·컨텍스트 전파.
- [OpenTelemetry Sampling](https://opentelemetry.io/docs/concepts/sampling/) — head/tail 결정 시점과 운영 비용.
- [B3 Propagation](https://github.com/openzipkin/b3-propagation) — 64/128비트 trace ID와 전파 형식.
- [Kafka Observation](https://docs.spring.io/spring-kafka/reference/kafka/micrometer.html) — Kafka 관측 활성화와 배치 제약.
- [Boot 4.1.1 Tracing 고정 문서](https://github.com/spring-projects/spring-boot/blob/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/tracing.adoc) — 부모 기반 샘플링과 로컬 루트의 확률 설정.
- [OpenTelemetryTracingAutoConfiguration 4.1.1](https://github.com/spring-projects/spring-boot/blob/v4.1.1/module/spring-boot-micrometer-tracing-opentelemetry/src/main/java/org/springframework/boot/micrometer/tracing/opentelemetry/autoconfigure/OpenTelemetryTracingAutoConfiguration.java) — 기본 parent-based sampler 구성.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes) — 공통 OTLP 주소·OpenTelemetry 규약·활성 관측 타이머.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#server-errors-are-recorded-on-the-http-server-observation) — 처리된 5xx의 관측 오류 기록.
