---
category: "인프라와 운영/관측성 심화"
tags: ["operations", "observability", "distributed-tracing", "opentelemetry", "context-propagation"]
aliases: ["Trace Context Propagation", "트레이스 컨텍스트 전파", "W3C Trace Context"]
updated: 2026-12-01
---

# 분산 트레이스 ID 전파

## 핵심 정의
트레이스 컨텍스트 전파(trace context propagation)는 한 요청의 추적 정보가 스레드나 서비스 경계를 넘을 때 다음 작업에 전달되도록 한다. 서비스를 호출하는 쪽은 같은 트레이스 ID와 현재 스팬(span)의 ID를 보낸다. 이를 받은 서비스는 전달받은 스팬을 부모로 삼아 자기 작업을 기록할 수 있다. 전체 경로에서 시간과 호출 관계를 어떻게 읽는지는 [[분산 트레이싱]]에서 다룬다.

전파는 크게 두 층위로 나뉜다. 같은 프로세스 안에서 스레드를 넘나드는 **프로세스 내 전파(in-process propagation)**와, 네트워크 호출을 통해 다른 서비스로 넘어가는 **프로세스 간 전파(cross-process propagation)**다. 실무에서 트레이스가 끊기는 대부분의 장애는 이 둘 중 하나를 놓쳤을 때 발생한다.

## 동작 원리 / 구조

### 프로세스 간 전파: W3C Trace Context

[[분산 트레이싱]]의 상품 주문 예에서 Gateway가 Order를 부르고, Order가 다시 Payment를 호출한다고 하자. 서비스마다 대표 스팬 하나를 두면 Gateway가 보내는 헤더는 다음과 같다.

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
tracestate: vendora=value1,vendorb=value2
```

`traceparent`를 왼쪽부터 읽으면 **버전 `00` → trace-id(16바이트) → parent-id(8바이트) → 플래그 `01`**이다. ID는 각각 16진수 32자리와 16자리이며, 어느 ID도 전부 0일 수 없다. 이 예에서 `01`은 sampled 비트가 켜졌다는 뜻이다.

| 어느 서비스가 받을 때인가 | 전송한 `parent-id`와 그 스팬 |
|---|---|
| Gateway에서 Order로 | `00f067aa0ba902b7` · Gateway |
| Order에서 Payment로 | `b7ad6b7169203331` · Order |

두 호출의 `trace-id`는 같다. Order는 받은 부모 ID를 기록하고, Payment를 부를 때는 **자기 스팬 ID**를 넣는다. 처음 받은 헤더를 그대로 복사하면 Payment가 Gateway의 직계 자식처럼 연결될 수 있다.

- `tracestate`에는 벤더별 추적 정보를 담는다. W3C Trace Context Level 1에서는 여러 헤더를 수신 순서대로 합치고 자기 엔트리를 갱신하면 맨 앞으로 옮긴다. 용량 제한이나 신뢰 경계에서는 엔트리를 제거할 수 있다. 유효한 `traceparent`와 잘못된 `tracestate`가 같이 왔다면 부모 연결은 유지한다. HTTP 헤더 이름은 대소문자를 구분하지 않는다.
- 별도의 W3C `baggage` 헤더는 고객 등급이나 기능 플래그처럼 다음 서비스로 넘길 속성을 담는다. 스팬의 부모는 `traceparent`에서 찾는다.
- Zipkin의 B3 전파 형식은 `X-B3-TraceId`, `X-B3-SpanId`, `X-B3-Sampled` 같은 헤더를 쓴다. 한쪽이 B3만 보내고 상대가 W3C만 읽으면 부모를 찾지 못한다. 이행 중에는 두 서비스가 함께 읽을 형식을 정하고, 두 형식을 동시에 받을 수 있다면 어느 컨텍스트를 채택할지도 정한다.

### 프로세스 내 전파: 스레드 경계를 넘는 문제

단일 JVM 안에서도 컨텍스트는 기본적으로 스레드에 종속된 저장소(ThreadLocal)에 보관되기 때문에, 요청 처리가 다른 스레드로 넘어가는 순간 컨텍스트가 끊길 수 있다.

```mermaid
flowchart TD
    accTitle: 작업 제출자의 추적 컨텍스트가 워커에 전달되지 않은 경우
    accDescr: 워커의 ThreadLocal에 값이 없으면 추적이 끊길 수 있고 이전 요청의 값이 남으면 다른 트레이스에 작업이 붙을 수 있다.
    A["요청 스레드<br/>현재 컨텍스트 A"] -->|작업 제출| P[ExecutorService]
    P -->|A를 전달하지 않음| W["워커가 작업 실행<br/>워커의 ThreadLocal 읽기"]
    W -->|비어 있음| E["추적 누락 또는<br/>새 트레이스 시작"]
    W -->|이전 요청 B가 남음| B["B의 트레이스에<br/>잘못 연결"]
```

대표적인 단절 지점:
- `@Async`, `CompletableFuture`, 커스텀 `ExecutorService`로 넘어가는 별도 스레드
- 리액티브 스택(WebFlux)에서 하나의 요청이 여러 스레드를 오가며 실행되는 경우 → ThreadLocal이 아니라 Reactor `Context`/`Context View`를 통해 전파해야 함
- 배치 작업에서 워커 스레드 풀로 작업을 분배하는 경우
- 메시지 큐 발행/구독처럼 애초에 동기 호출이 아닌 경우 (아래 별도 서술)

Micrometer Observation API/OpenTelemetry Java 계측은 `TaskDecorator`(Spring `ThreadPoolTaskExecutor`), Reactor의 `Context` 연동, 각 클라이언트 라이브러리(RestTemplate, WebClient, Kafka, JDBC 등)에 대한 자동 계측을 제공해 이런 지점들을 감싸주지만, **자동 적용 범위는 agent/라이브러리 버전과 활성화한 계측에 달려 있다.** 자동 전파가 적용되지 않는 경계에 컨텍스트를 캡처·복원하는 래핑 코드를 적용한다.

```java
// 예시: 커스텀 Executor에 트레이스 컨텍스트를 수동으로 전파
Runnable task = Context.current().wrap(() -> doWork());
executorService.submit(task);
```

### 비동기 메시징을 통한 전파

Kafka, RabbitMQ 같은 메시지 큐는 요청-응답처럼 컨텍스트가 콜스택을 따라 자연스럽게 흐르지 않는다. 발행자가 명시적으로 트레이스 컨텍스트를 메시지에 실어 보내고, 컨슈머가 이를 추출해 소비 스팬과 연결한다. 대조한 OpenTelemetry messaging 규약은 메시지 생성 context와의 link를 기본 연결로 권고한다. 단일 메시지 Process 스팬은 계측 정책에 따라 이를 부모로 삼을 수도 있다.

```mermaid
flowchart LR
    accTitle: Kafka 메시지를 통해 생성자와 소비자의 작업 연결
    accDescr: 생성자가 메시지 헤더에 기록한 추적 컨텍스트를 소비자가 꺼낸다. 소비 스팬에 링크를 남겨 어떤 메시지의 작업인지를 연결한다.
    A["생성자"] -->|traceparent 기록| B["Kafka 메시지 헤더"]
    B -->|컨텍스트 추출| C["소비 스팬에 링크"]
```

W3C Trace Context를 사용하는 생성자는 레코드의 `headers()`에 `traceparent`를 바이트 배열로 넣고 소비자는 같은 형식으로 읽는다. Spring Kafka에서는 Micrometer Observation과 전파기 설정을 통해 이 작업을 계측할 수 있다.

한 배치에 서로 다른 트레이스의 메시지가 섞일 수도 있다. 스팬의 부모는 하나이므로, 소비자가 배치 처리를 한 스팬으로 기록하고 여러 메시지의 생성 컨텍스트를 각각 스팬 링크로 연결할 수 있다.

### 샘플링 결정의 전파

`trace-flags`의 `01` 비트(sampled)는 최초 진입점에서 결정된 뒤 하위 서비스에서 부모 기반 샘플링 정책으로 존중하는 것이 보통이지만 W3C가 절대 불변으로 규정하지는 않는다. 중간 서비스가 임의로 샘플링 여부를 재결정하면 트레이스 트리의 일부만 남는 반쪽짜리 트레이스가 만들어진다. 헤드 샘플링(head sampling)만 쓰고 하위 서비스가 부모 결정을 따르면 루트에서 기록 여부가 정해진다. 테일 샘플링(tail sampling)은 수집기(collector)에 도착한 스팬을 모아 보관 여부를 다시 판단한다. 하위 서비스의 SDK 샘플러나 exporter가 이미 버린 스팬은 수집기가 복구할 수 없다.

Collector Contrib 0.166.0의 `tail_sampling`은 같은 트레이스 ID의 스팬이 한 인스턴스에 모여야 완전한 상태로 판단할 수 있다. 기본 `trace-complete` 전략은 `decision_wait` 타이머에서 그때까지 모은 스팬으로 결정한다. 늦게 온 스팬은 기존 결정이 남아 있으면 이를 따른다. 결정 캐시가 없고 버퍼에서도 결정이 밀려났으면 늦게 도착한 부분만으로 새로 판단해 트레이스 일부만 남을 수 있다. 부하가 `num_traces`를 넘으면 판단 전에 밀려나는 트레이스도 있으므로 스팬 도착 지연과 샘플링 전 축출을 같이 관측한다.

같은 버전의 Collector `load_balancing` exporter는 트레이스에서 기본적으로 `traceID`로 라우팅한다. 라우팅 인스턴스가 같은 백엔드 집합을 보면 서비스가 달라도 같은 ID의 스팬을 같은 대상으로 보낸다. `service`를 키로 쓰거나 백엔드 집합이 바뀌면 한 트레이스가 여러 수집기에 나뉠 수 있다. tail sampling 앞에서 라우팅할 때는 확장·축소 시점의 백엔드 목록과 누락된 스팬을 함께 확인한다.

0.166.0의 `load_balancing` 소스는 바깥쪽 exporter에 기본 메모리 큐를 설정한다. 이 큐가 요청을 받으면 수신 요청이 성공해도, 내부 OTLP exporter가 선택한 백엔드의 장애로 나중에 버릴 수 있다. 바깥 큐 수락, 선택한 백엔드의 전달 결과와 두 exporter 층의 재시도 설정을 따로 본다.

traceparent v00의 ID는 정해진 길이의 소문자 16진수이며 all-zero ID는 유효하지 않다. tracestate key의 문법도 소문자 기반이므로 HTTP 헤더 이름의 대소문자 무관 규칙과 구분한다. OpenTelemetry 메시징의 단일 메시지 parent 관계와 여러 메시지의 span links는 계측 규약에 맞춰 선택하며, 배치에 있는 메시지는 동일하거나 서로 다른 트레이스에 속할 수 있다. 테일 샘플링 수집기를 여러 인스턴스로 띄울 때는 한 trace ID의 스팬을 같은 인스턴스로 보내도록 구성한다.

## 실무 관점
- **자동 계측을 우선 신뢰하되 경계 지점을 목록화한다.** Spring Boot Micrometer와 OpenTelemetry Java Agent는 서로 다른 계측 범위를 갖는다. HTTP·JDBC·Kafka·gRPC별 지원·builder 사용·Observation 활성화를 확인해야 하며 Tracing 의존성만으로 모두 계측되지는 않는다. 문제는 항상 "표준을 벗어난 지점"—커스텀 스레드 풀, 직접 만든 큐, 서드파티 SDK 내부 콜백—에서 생긴다.
- **흔한 장애 패턴 1**: 스레드 풀 기반 비동기 처리에서 컨텍스트를 안 넘겨서 자식 작업들이 전부 별도 트레이스로 보이거나, 심하면 trace ID가 아예 없는 상태로 로그가 찍힌다. MDC 로깅 패턴에 `traceId`가 비어 있는 로그가 섞여 있다면 이 문제를 의심한다.
- **흔한 장애 패턴 2**: 레거시 서비스(B3)와 신규 서비스(W3C)가 같은 호출 경로에 섞여 있을 때, 포맷을 모르는 쪽이 헤더를 무시하고 새 trace ID를 발급해 트레이스가 서비스 경계마다 조각난다. 마이그레이션 기간에는 게이트웨이나 사이드카에서 양쪽 포맷을 동시에 주입하는 방식으로 완충한다.
- **흔한 장애 패턴 3**: 메시지 큐 경유 구간에서 발행 시점의 trace context를 헤더에 싣지 않아, 컨슈머 쪽 처리가 완전히 새로운 트레이스로 시작되며 "메시지가 언제 발행됐고 언제 소비됐는지"의 인과관계가 끊긴다. [[컨슈머 랙과 백프레셔]] 원인 분석 시에도 이 연결이 없으면 특정 메시지의 지연 원인을 추적하기 어렵다.
- **튜닝/설정 포인트**: OpenTelemetry SDK의 `propagators` 설정(`tracecontext`, `baggage`, `b3` 등 콤마 구분 나열로 다중 포맷 동시 지원 가능), Spring `ThreadPoolTaskExecutor`에 `TaskDecorator` 등록, WebFlux에서는 Reactor `Context` 기반 전파 확인.
- **보안 관점**: `baggage` 헤더는 애플리케이션 값을 그대로 실어 나르므로 개인정보나 민감한 값을 담지 않는다. 외부로 나가는 요청에도 그대로 전파되기 때문에 서드파티에 내부 정보가 유출될 수 있다.

OpenTelemetry Go 1.44.0의 `TraceContext`는 `HeaderCarrier`에서 `tracestate`의 첫 값을 읽는다. 여러 헤더 필드를 받을 수 있는 경계에서는 계측이 값을 순서대로 합쳐 전달하는지 확인한다. 같은 버전의 `Baggage`는 `HeaderCarrier`의 전체 값 목록을 이용하므로 두 헤더의 수신 동작을 따로 검증한다.

### 재사용 워커에서는 주입 뒤 복원까지 확인한다

OpenTelemetry Java 1.55.0에서 `makeCurrent()`가 반환한 `Scope`를 닫으면 이전 컨텍스트가 복원된다. 닫지 않으면 같은 풀 스레드를 쓰는 다음 요청에 앞 요청의 값이 남아 트레이스가 섞일 수 있다. 단순히 trace ID가 보이는지만 확인하지 말고, 예외를 낸 요청 다음에 다른 요청을 같은 워커로 실행해 오염 여부를 검사한다.

기존 예제의 `Context.wrap(Runnable)`은 작업 실행을 try-with-resources로 감싸므로 예외가 나도 scope를 복원한다. 수동 `makeCurrent()`에도 같은 수명 관리를 적용한다. 중첩된 상위 컨텍스트가 있을 수 있으므로 작업 종료 때 무조건 빈 컨텍스트로 덮는 방식으로 대체하지 않는다.

```text
워커 시작       Base
A가 예외로 종료  Base → A → Base
B가 정상 종료   Base → B → Base
```

두 작업의 실행 결과와 관계없이 다음 작업이 시작되기 전에 원래 컨텍스트가 복원된다.

W3C Baggage 후보 권고안 §3.3.2에서 전파해야 하는 범위는 결합된 헤더 문자열이 64개 항목 이하이고 8192바이트 이하인 경우다. 한도를 넘으면 구현이 항목을 버릴 수 있으므로 업무에 필요한 필수 데이터의 전달을 baggage에 의존하지 않는다. 서비스 경계에서는 목적지별로 필요한 항목만 전파한다.

외부에서 받은 baggage에는 값의 발급자를 증명하는 무결성 검사가 기본 제공되지 않는다. 따라서 tenant·role 등의 문자열을 그대로 인가 근거로 쓰지 않고 인증 결과와 서버 측 정책으로 판단한다. 전파할 수 있는 값과 믿고 권한을 부여할 수 있는 값은 구분한다.

## 심화 Q&A

### Q. WebFlux 같은 리액티브 스택에서 ThreadLocal 기반 전파가 왜 실패하는가?
리액티브 실행 모델은 하나의 논리적 요청 처리가 이벤트 루프의 여러 워커 스레드를 오가며 콜백 형태로 실행되기 때문에, 특정 스레드에 값을 고정하는 ThreadLocal은 애초에 "요청 하나 = 스레드 하나"라는 전제가 깨진 환경에 맞지 않는다. Reactor는 이를 해결하기 위해 실행 스레드가 아니라 구독(subscription) 체인을 따라다니는 불변 `Context` 객체를 제공하며, 트레이싱 계측 라이브러리는 각 연산자 경계에서 이 Context를 읽어 트레이스 정보를 복원한다. 즉 "스레드에 값을 심는" 방식에서 "실행 체인에 값을 심는" 방식으로 패러다임이 바뀐 것이다.

### Q. tracestate와 baggage는 둘 다 key-value를 실어 나르는데 왜 분리되어 있는가?
tracestate는 트레이싱 벤더/시스템이 스팬 연결과 관련된 자기 자신의 내부 상태(예: 특정 벤더의 샘플링 결정 근거)를 다른 벤더의 개입 없이 통과시키기 위한 채널이고, 응용 계층 로직에서 읽고 쓰도록 설계되지 않았다. 반면 baggage는 처음부터 애플리케이션 코드가 명시적으로 읽고 쓰는, 요청 전역에 걸친 사용자 정의 컨텍스트(테넌트 ID, 실험군 플래그 등)를 위한 것이다. 두 헤더를 분리해두면 트레이싱 인프라의 내부 동작과 애플리케이션 비즈니스 로직이 서로 헤더 하나를 놓고 충돌하지 않는다.

### Q. 샘플링 플래그가 하위 서비스마다 다르게 해석되면 어떤 문제가 생기는가?
서비스마다 다른 정책을 쓰면 트레이스의 일부 구간이 저장되지 않을 수 있다. 예제의 `traceparent`에서 플래그가 `00`으로 들어왔다고 하자. OpenTelemetry Go SDK 1.44.0에서 기본 `ParentBased` 정책은 원격 부모의 판단을 따라 이 스팬을 저장하지 않는다. 하위 서비스가 `AlwaysOn`을 쓰면 같은 trace-id에 자기 스팬을 기록하고, 그 스팬의 부모에는 수신한 `00f067aa0ba902b7`을 남긴다.

부모 스팬이 저장되지 않았다면 관측 백엔드에는 자식만 나타날 수 있다. 부모 ID가 남아 있으므로 헤더 전파가 끊겼을 때와 구분할 수 있다. 다음 요청에는 자기 스팬 ID와 새 플래그 `01`을 보낸다. 신뢰 경계에서는 외부의 sampled 값과 서비스의 수집 정책을 함께 고려한다.

### Q. 메시지 큐를 거치는 구간에서 컨슈머가 메시지를 배치로 묶어 처리하면 트레이스를 어떻게 설계해야 하는가?
배치 메시지들이 반드시 서로 다른 트레이스인 것은 아니다. 서로 다른 생성 context를 가진 메시지들이 섞일 수 있으므로 하나만 임의로 부모로 선택하면 나머지 인과관계가 사라진다. 실무에서는 배치 처리 구간을 별도의 독립 트레이스(또는 스팬)로 두고, 그 안에서 처리되는 각 메시지의 원래 trace ID는 부모-자식 관계가 아니라 스팬 링크(span link)로 참조만 남기는 방식을 쓴다. 이렇게 하면 "이 배치가 어떤 메시지들을 포함했는가"와 "각 메시지가 원래 어떤 트레이스에서 왔는가"를 모두 보존할 수 있다.

### Q. B3와 W3C Trace Context가 혼재된 환경에서 마이그레이션 순서를 어떻게 잡아야 하는가?
먼저 진입점(API Gateway, 로드밸런서, 서비스 메시 사이드카)에서 두 포맷을 동시에 파싱하고 동시에 전파하도록 설정해 "포맷 차이로 트레이스가 끊기는 것"부터 막는다. 이후 트래픽이 많은 핵심 서비스부터 순차적으로 W3C 기본 전파로 전환하고, 레거시 서비스는 propagator 설정에서 B3를 계속 유지한 채 마지막에 걷어낸다. 한쪽만 먼저 걷어내면 그 서비스를 경유하는 트레이스가 즉시 조각나므로, 전체 호출 그래프에서 어떤 서비스가 아직 B3만 이해하는지 사전에 파악하는 작업이 선행되어야 한다.

### Q. 커스텀 스레드 풀에 트레이스 컨텍스트를 수동으로 전파할 때 놓치기 쉬운 지점은?
`Runnable`/`Callable` 제출 시점에 컨텍스트를 캡처해서 래핑하는 것만으로는 부족하고, 예외 발생 시 실행되는 콜백(`whenComplete`, 에러 핸들러)이나 재시도 로직에서 컨텍스트가 다시 원래 스레드의 것으로 되돌아가는지도 확인해야 한다. 또한 스레드 풀이 작업을 큐에 쌓아두는 시간이 길어지면 캡처된 컨텍스트와 실제 실행 시점 사이에 시차가 생겨, 스팬의 시작 시각이 "큐에 들어간 시각"인지 "실제 실행된 시각"인지에 따라 지연 원인 분석 결과가 달라질 수 있다. 큐 대기 시간 자체를 별도 스팬으로 분리해 기록하는 것이 원인 분석에 도움이 된다.

## 관련 개념
- [분산 트레이싱](../../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
- [관측 가능성 3요소](../모니터링과%20로깅/관측%20가능성%203요소.md)
- [컨슈머 랙과 백프레셔](../../메시지%20큐/Kafka/컨슈머%20랙과%20백프레셔.md) — 메시지 처리 스팬 앞에 빠진 대기 시간이 파티션 어디에서 생겼는지 살핀다.
- [서비스 메시](../운영%20심화/서비스%20메시.md)
- [Micrometer와 분산 트레이싱 연동](../../Spring/캐시와%20관측성/Micrometer와%20분산%20트레이싱%20연동.md)

## 참고 자료

- [W3C Trace Context Level 1](https://www.w3.org/TR/trace-context/) — `traceparent`·`tracestate` 검증, 여러 헤더 필드의 결합, sampled 변경 규칙.
- [W3C Baggage 후보 권고안 §3.3.2](https://www.w3.org/TR/baggage/#limits) — 결합 헤더의 항목 수·바이트 수와 초과분 처리.
- [OpenTelemetry Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) — 프로세스 내외 context·baggage.
- [OpenTelemetry Go v1.44.0 propagation](https://github.com/open-telemetry/opentelemetry-go/tree/v1.44.0/propagation) — `TraceContext`와 `Baggage`가 헤더 필드 값을 읽는 방식.
- [OpenTelemetry Messaging Spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) — semantic conventions·batch links; 개발 중 messaging 규약의 Process/Receive link 기본·단일 메시지 parent 선택.
- [OpenTelemetry Sampling](https://opentelemetry.io/docs/concepts/sampling/) — head/tail sampling 조건.
- [OpenTelemetry Tracing SDK](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling) — OpenTelemetry Go SDK 1.44.0에 적용되는 부모 trace-id 보존, 스팬 생성과 `ParentBased`·`AlwaysOn`의 샘플링 결정.
- [Collector Contrib Load Balancing Exporter 0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/README.md) — `traceID` 기본 라우팅, 백엔드 집합 변경과 exporter 두 층.
- [Collector Contrib `load_balancing` factory 0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go#L41-L54) — 바깥쪽 exporter의 기본 큐 설정.
- [Collector Contrib Tail Sampling Processor 0.166.0](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/tailsamplingprocessor/README.md) — 동일 트레이스 라우팅, 기본 결정 타이머, 버퍼 한도와 지연 스팬의 결정 캐시.
- [OpenTelemetry Java v1.55.0 Context 고정 소스](https://raw.githubusercontent.com/open-telemetry/opentelemetry-java/v1.55.0/context/src/main/java/io/opentelemetry/context/Context.java) — OpenTelemetry Java 1.55.0의 makeCurrent·Scope.close·wrap과 복원.
- [OTel Baggage 보안 고려사항](https://opentelemetry.io/docs/concepts/signals/baggage/) — Baggage의 기본 무결성 검사 부재·보안 고려사항.
