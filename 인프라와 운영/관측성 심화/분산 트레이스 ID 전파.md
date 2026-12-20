---
category: "인프라와 운영/관측성 심화"
tags: ["operations", "observability", "distributed-tracing", "opentelemetry", "context-propagation"]
aliases: ["Trace Context Propagation", "트레이스 컨텍스트 전파", "W3C Trace Context", "traceparent"]
updated: 2026-12-20
---

# 분산 트레이스 ID 전파

## 핵심 정의
트레이스 컨텍스트 전파(trace context propagation)는 한 요청의 작업 기록인 스팬(span)을 스레드나 서비스 경계 너머까지 연결한다. 서비스를 호출할 때는 트레이스 ID와 현재 스팬 ID를 보낸다. 받은 서비스는 그 스팬을 부모로 삼아 자기 작업을 기록할 수 있다.

화면에서 스팬이 빠지면 [[#같은 요청의 기록이 어디서 끊겼는가?|각 경계에서 부모 ID가 전달됐는지]] 확인한다. ID가 전달됐어도 [[분산 트레이싱|샘플링이나 내보내기]] 과정에서 빠질 수 있다. [[#수집기가 200을 반환한 뒤 스팬을 버리는 경우|수집기가 200을 반환한 요청]]도 여기에 해당한다.

## 동작 원리 / 구조

### 프로세스 간 전파: W3C Trace Context

[[분산 트레이싱]]의 상품 주문에서 Gateway → Order → Payment 순으로 호출한다. 프로세스 간 전파(cross-process propagation)를 보기 위해 서비스마다 스팬을 하나씩 두었다. Gateway는 다음 헤더를 보낸다.

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
tracestate: vendora=value1,vendorb=value2
```

`traceparent`를 왼쪽부터 읽으면 버전 `00` → trace-id(16바이트) → parent-id(8바이트) → 플래그 `01`이다. ID는 각각 소문자 16진수 32자리와 16자리다. 둘 중 하나라도 전부 0이면 이 헤더는 유효하지 않다. 이 예에서 `01`은 sampled 비트가 켜졌다는 뜻이다.

| 어느 서비스가 받을 때인가 | 전송한 `parent-id`와 그 스팬 |
|---|---|
| Gateway에서 Order로 | `00f067aa0ba902b7` · Gateway |
| Order에서 Payment로 | `b7ad6b7169203331` · Order |

두 호출의 `trace-id`는 같다. Order는 받은 부모 ID를 기록하고, Payment를 부를 때는 **자기 스팬 ID**를 넣는다. 처음 받은 헤더를 그대로 복사하면 트레이스에서 누가 누구를 불렀는지가 달라진다.

```text
부모 ID 갱신      처음 헤더 복사
Gateway           Gateway
└─ Order          ├─ Order
   └─ Payment     └─ Payment
```

실제로는 두 경우 모두 Order가 Payment를 호출했다. 오른쪽처럼 기록되면 [[관측 가능성 3요소#주문 조회 중 DB 연결에 300ms 이상 걸린 트레이스 찾기|Order 아래의 스팬만 찾는 검색]]에서 Payment가 빠진다. 부모가 맞는데 시간축이 어긋났다면 [[분산 트레이싱#자식 스팬의 시작이 부모보다 먼저 찍히는 경우|Order와 Payment의 시계 차이]]를 확인한다.

#### 두 헤더 중 하나가 잘못되면 부모를 찾을 수 있을까?

`tracestate`는 벤더별 추적 정보를 담는다. OpenTelemetry Java 1.69.1의 W3C 전파기에 빈 `Context.root()`와 위 두 헤더를 넘겼다. 한 번에 한 헤더만 바꾸고 수신자가 얻은 부모와 `tracestate` 항목 수를 확인했다.

| 받은 헤더의 차이 | 원격 부모 | 항목 수 |
|---|---|---:|
| 원래 헤더 | Gateway | 2 |
| `tracestate`를 `VendorA=value1`로 교체 | Gateway | 0 |
| `parent-id` 16자리를 모두 0으로 교체 | 없음 | 0 |

HTTP 헤더 이름은 대소문자를 구분하지 않지만 `tracestate` 안의 키에는 대문자를 쓸 수 없다. 둘째 행은 추적 정보만 버리고 부모는 유지했다. 셋째 행은 `tracestate`가 원래대로여도 부모 ID가 유효하지 않아 연결을 복원할 수 없다.

W3C Trace Context Level 1에서는 여러 `tracestate` 헤더를 수신 순서대로 합친다. 갱신한 자기 항목은 맨 앞으로 옮기고 용량 제한이나 신뢰 경계에서는 항목을 제거할 수 있다. 별도의 W3C `baggage` 헤더에는 고객 등급처럼 다음 서비스에 넘길 속성을 담는다.

같은 헤더가 여러 번 오면 구현도 확인한다. OpenTelemetry Go 1.44.0에서 `HeaderCarrier`를 쓸 때 `TraceContext`는 `tracestate`의 첫 값을 읽고, `Baggage`는 `baggage`의 전체 값 목록을 읽는다.

Zipkin의 B3 형식은 `X-B3-TraceId`, `X-B3-SpanId`, `X-B3-Sampled` 등을 쓴다. [[#Q. B3에서 W3C Trace Context로 어떤 순서로 전환할까?|두 형식을 함께 받은 경우]]에는 어느 쪽 부모를 선택할지도 정한다.

### 프로세스 내 전파: 스레드 경계를 넘는 문제

프로세스 내 전파(in-process propagation)는 한 JVM에서 다른 스레드로 일을 넘길 때도 필요하다. 추적 컨텍스트를 `ThreadLocal`에 보관하면 워커 스레드가 제출자의 값을 자동으로 공유하지 않는다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 18
---
flowchart TB
    accTitle: 작업 제출자의 추적 컨텍스트가 워커에 전달되지 않은 경우
    accDescr: 요청 A의 추적 컨텍스트를 빼고 작업만 실행기에 제출했다. 워커에 값이 없으면 추적이 끊길 수 있다. 이전 요청 B의 값이 남아 있으면 A의 작업이 B의 트레이스에 붙을 수 있다.
    A["요청 스레드의 컨텍스트 A"] -->|작업 제출| P[ExecutorService]
    P -->|A 전달 안 됨| W["워커의 ThreadLocal 확인"]
    W -->|비어 있음| E["추적 누락 또는<br/>새 트레이스"]
    W -->|이전 값 B| B["B의 트레이스에<br/>잘못 연결"]
```

이 절과 아래 `CompletableFuture` 예제는 `io.opentelemetry:opentelemetry-api:1.69.1`과 그 전이 의존성을 사용한다. `Context`는 `io.opentelemetry.context`에서 가져온다. 자동 계측이 없는 `ExecutorService`를 `executorService`로 두고 요청 A를 처리하는 메서드에 다음 코드를 넣는다. 워커의 이전 값이 무엇이든 `doWork()`에서는 A가 현재 컨텍스트다.

```java
Context request = Context.current();
Runnable task = request.wrap(() -> {
    doWork();
});
executorService.submit(task);
```

워커가 작업을 마치면 이전 값으로 돌아간다. `CompletableFuture`에 콜백을 등록할 때는 [[#Q. 비동기 콜백에 등록 시점의 부모를 남기려면?|등록과 제출을 구분]]해야 한다.

### 비동기 메시징을 통한 전파

Kafka나 RabbitMQ에서는 발행자가 추적 정보를 메시지에 싣고 소비자가 꺼낸다. OpenTelemetry 메시징 의미 규약 1.46.0에서는 수신(Receive)·처리(Process) 스팬에 각 메시지의 생성 문맥을 **링크**로 남기는 방식을 권고한다.

```mermaid
flowchart TB
    accTitle: Kafka 메시지를 통해 생성자와 소비자의 작업 연결
    accDescr: 생성자가 메시지 헤더에 기록한 추적 컨텍스트를 소비자가 꺼낸다. 소비 스팬에 링크를 남겨 어떤 메시지의 작업인지를 연결한다.
    A["생성자"] -->|traceparent 기록| B["Kafka 메시지 헤더"]
    B -->|컨텍스트 추출| C["소비 스팬에 링크"]
```

W3C Trace Context를 사용하는 생성자는 레코드의 `headers()`에 `traceparent`를 바이트 배열로 넣고 소비자는 같은 형식으로 읽는다. Spring Kafka에서는 Micrometer Observation과 전파기 설정을 통해 이 작업을 계측할 수 있다.

#### 단건 메시지를 HTTP로 받으면 부모 스팬은 누구일까?

주문 42를 발행한 뒤 브로커가 HTTP 요청으로 메시지를 전달한다. 발행 스팬 A와 수신 서버 스팬 H는 서로 다른 트레이스에 있다. H가 활성화된 동안 처리 스팬을 시작하면 어느 트레이스에 속할까?

OpenTelemetry Java SDK 1.69.1에서 두 관계를 직접 구성하고 인메모리 exporter로 처리 스팬을 읽었다. 표의 A와 H는 각 스팬과 그 스팬이 속한 트레이스를 가리킨다.

| 처리 스팬 구성 | 부모 | 트레이스 | 링크 |
|---|---|---|---|
| 현재 HTTP 문맥 유지 | H | H와 같음 | A |
| 발행 문맥을 부모로 지정 | A | A와 같음 | A, H |

첫 행은 H를 부모로 두고 `addLink()`로 A를 연결했다. 두 번째 행은 `setParent()`로 A를 지정하고 기존 요청 H를 따라갈 수 있게 링크를 하나 더 남겼다.

메시지 생성 문맥을 부모로 쓰는 선택은 **단일 메시지의 처리 스팬**에만 해당한다. 이미 H가 활성화돼 있다면 규약은 첫 행을 기본으로 권한다. [[#Q. 서로 다른 주문을 한 배치로 처리하면 트레이스를 어떻게 이을까?|여러 주문을 함께 처리할 때]]는 각 메시지를 링크로 연결한다.

### 샘플링 결정의 전파

`trace-flags`의 최하위 비트(sampled)는 상위 스팬이 전달한 샘플링 신호다. W3C Trace Context Level 1에서 수신자는 `0x01`을 마스크로 사용해 그 비트를 읽는다. 위 Gateway 헤더에서 trace ID와 부모 ID를 유지하고 마지막 두 자리만 바꿔 OpenTelemetry Java 1.68.0의 `isSampled()`를 확인했다.

```text
0x08 & 0x01 = 0   sampled 꺼짐
0x09 & 0x01 = 1   sampled 켜짐
```

두 헤더에서 같은 원격 부모를 읽었다. `09`는 바이트의 값이 `01`과 달라도 sampled 비트가 켜져 있다.

- **헤드 샘플링**(head sampling)에서 하위 서비스가 부모 결정을 따르면 루트에서 기록 여부가 정해진다. 중간에서 다른 정책을 쓰면 일부 구간만 남을 수 있다.
- **테일 샘플링**(tail sampling)은 수집기(collector)에 도착한 스팬을 모아 보관 여부를 판단한다. [[분산 트레이싱#기록 중인 스팬은 언제 내보낼까?|SDK가 기록만 하고 내보내지 않은 스팬]]은 여기서 복구할 수 없다.

### 수집기가 같은 요청의 스팬을 모으는 기준

Collector Contrib 0.167.0의 `tail_sampling`이 요청 전체를 판단하려면 같은 trace ID의 스팬이 같은 인스턴스에 모여야 한다. 앞단의 `load_balancing` exporter는 트레이스에 기본으로 `traceID` 키를 쓴다. 라우터들이 같은 백엔드 집합을 보면 Order와 Payment의 스팬이 같은 대상으로 간다.

- 서로 다른 곳에 도착했다면 라우팅 키를 `service`로 바꿨는지, 확장·축소 중에 라우터마다 새 목록을 받은 시점이 달랐는지 확인한다.
- 같은 곳에 도착했다면 [[분산 트레이싱#실패한 결제가 트레이스에서 빠진 경우|오류가 도착하기 전의 판정과 결정 캐시]]를 확인한다.

## 실무 관점

### 같은 요청의 기록이 어디서 끊겼는가?

- **HTTP 호출** — 송신 스팬 ID가 수신 스팬의 부모 ID로 기록됐는지 본다. 기존 서비스는 B3만 보내고 새 서비스는 W3C만 읽으면 경계를 넘을 때 새 트레이스가 생긴다.
- **비동기 작업** — 제출자와 워커의 현재 스팬을 비교한다. 워커에도 ID가 있으면 [[Micrometer와 분산 트레이싱 연동#로그에 추적 ID가 있고 전송된 스팬이 없는 경우|로그에 ID가 남는 조건]]과 실제 전송 여부를 구분한다.
- **메시지 소비** — 발행 헤더와 소비 스팬의 부모·링크를 함께 확인한다.
- **외부 호출** — 자동 계측이 `baggage`도 전달할 수 있다. [[#baggage가 헤더와 스팬 속성에 남는 조건|실제 발신 헤더와 저장된 스팬 속성]]을 각각 확인한다.
- **조회 화면** — ID로 스팬이 열리면 [[관측 가능성 3요소#ID로 열리는데 조건 검색에서 보이지 않는다면|최근 기록이 검색에 잡히는 시점]]도 확인한다.

클라이언트와 빌더의 계측 지원, Observation 활성화 여부도 확인한다. 직접 만든 스레드 풀이나 외부 SDK의 콜백에는 별도 전파 설정이 필요할 수 있다.

### 수집기가 200을 반환한 뒤 스팬을 버리는 경우

앱이 스팬 한 건을 보냈다. 수집기(Collector Contrib 0.167.0)가 보낼 백엔드는 한 곳뿐이고, 그곳은 연결을 거부한다. 이때 앱이 받는 응답은 [[관측 가능성 3요소#수집기의 전송 큐에서 응답 시점과 실패 위치 찾기|어디에 큐를 두었는지]]에 따라 달라진다.

```text
앱
 ↓ 스팬 한 건
수집기
 │ load_balancing   ← 바깥 큐만 변경
 │ OTLP exporter    ← 큐·재시도 끔
 ↓ 전송 시도
백엔드              ← 연결 거부
```

수집기 안에서 `load_balancing`은 보낼 곳을 선택하고, `OTLP exporter`는 OpenTelemetry 전송 규약(OpenTelemetry Protocol, OTLP)에 따라 스팬을 보낸다. 아래는 `load_balancing`의 `sending_queue`만 바꾼 결과다.

| 바깥 큐 | 앱이 받은 HTTP 응답 | 수집기 결과 |
|---|---|---|
| 설정 생략 | 200 | 큐 수락 후 폐기 |
| 켬 | 200 | 큐 수락 후 폐기 |
| 끔 | 503 | 요청 거부 |

이 버전에서는 기본 설정을 만드는 코드가 바깥 큐를 켠다. 첫 두 경우 앱이 본 성공은 **큐에 넣었다는 뜻**이다. 실패한 전송은 수집기 로그에 `Dropping data`로 남았다. 여러 단계에 큐를 둔다면 [[관측 가능성 3요소#뒤쪽 큐가 전송 결과를 기다려도 앱은 200을 받을 수 있다|어느 큐에서 응답이 돌아왔는지]]부터 찾는다.

### 재사용 워커에서는 주입 뒤 복원까지 확인한다

OpenTelemetry Java 1.69.1의 `Context.wrap(Runnable)`은 try-with-resources로 작업을 감싼다. `makeCurrent()`가 반환한 `Scope`를 닫으면 **워커의 원래 컨텍스트**로 돌아간다. 아래에서는 같은 워커의 시작 값이 `Base`다.

```text
워커 시작       Base
A가 예외로 종료  Base → A → Base
B가 정상 종료   Base → B → Base
```

직접 `makeCurrent()`를 호출한 경우에도 예외 경로에서 `Scope`가 닫히는지 확인한다. 닫지 않으면 다음 작업에 A의 값이 남을 수 있고, 무조건 비우면 `Base`까지 사라진다.

### baggage가 헤더와 스팬 속성에 남는 조건

OpenTelemetry Java 1.68.0에서 주문 스팬과 `demo.tier=gold`를 같은 컨텍스트에 넣었다. HTTP 헤더를 대신하는 새 문자열 맵으로 전달한 뒤 수신 컨텍스트의 값과 인메모리 exporter가 받은 결제 스팬의 속성을 확인했다. 세 경우 모두 trace ID가 같았고 결제 스팬의 부모는 같은 주문 스팬이었다.

| 발신과 기록 설정 | 수신 `baggage` 값 | 결제 스팬 속성 |
|---|---|---|
| trace context와 baggage 주입 | `gold` | 없음 |
| 위와 같이 주입하고 수신 코드가 속성에 복사 | `gold` | `gold` |
| trace context만 주입 | 없음 | 없음 |

현재 컨텍스트에서 baggage를 읽을 수 있어도 스팬의 속성으로 쓰려면 별도로 추가한다. 외부 호출에서 먼저 `baggage`를 넣었던 헤더 맵을 재사용한 경우, trace context만 다시 주입해도 기존 `baggage`는 남았다. 목적지가 바뀌면 새 헤더를 만들거나 제외할 값을 먼저 지우고, 실제 발신 헤더를 확인한다.

W3C Baggage 후보 권고안 §3.3.2에서 전파해야 하는 범위는 결합된 헤더 문자열이 64개 항목 이하이고 8192바이트 이하인 경우다. 한도를 넘으면 구현이 항목을 버릴 수 있으므로 필수 업무 데이터는 별도 계약으로 전달한다.

서비스 경계에서 필요한 키만 전파하고 개인정보나 자격 증명은 넣지 않는다. 수신한 baggage에는 발급자를 증명하는 무결성 검사가 기본 제공되지 않는다. 테넌트나 역할에 대한 인가 판단은 인증 결과와 서버 정책을 사용한다.

## 심화 Q&A

### Q. WebFlux에서 스레드가 바뀌면 요청 ID는 어디서 읽는가?
요청 ID를 Reactor의 `Context`에 넣었다면 해당 구독에서 읽는다. Reactor 3.9.1은 불변 컨텍스트를 구독자(`Subscriber`)에 연결한다. 한 워커에서 여러 구독의 콜백을 실행할 수 있으므로 그 스레드의 `ThreadLocal` 값만 보고 요청을 구분하기 어렵다. [[Spring WebFlux와 리액티브 스트림#WebClient의 두 호출에 요청 ID 전달하기|두 호출에 같은 ID를 전달하는 예]]에서 구독과 값의 범위를 볼 수 있다.

### Q. 고객 등급을 다음 서비스에 보낼 때도 tracestate를 쓰는가?
고객 등급처럼 응용 코드에서 공유하는 선택 속성에는 `baggage`를 쓸 수 있다. `tracestate`는 추적 시스템이 자기 샘플링 상태 같은 정보를 전달할 때 쓴다. 예를 들어 `demo.tier=gold`를 빼도 부모 스팬은 그대로 연결된다.

### Q. 샘플링 플래그가 하위 서비스마다 다르게 해석되면 어떤 문제가 생기는가?
서비스마다 다른 정책을 쓰면 트레이스의 일부 구간이 저장되지 않을 수 있다. 예제의 `traceparent`에서 플래그가 `00`으로 들어왔다고 하자. OpenTelemetry Go SDK 1.44.0에서 기본 `ParentBased` 정책은 원격 부모의 판단을 따라 이 스팬을 저장하지 않는다. 하위 서비스가 `AlwaysOn`을 쓰면 같은 trace-id에 자기 스팬을 기록하고, 그 스팬의 부모에는 수신한 `00f067aa0ba902b7`을 남긴다.

부모 스팬이 저장되지 않았다면 관측 백엔드에는 자식만 나타날 수 있다. 부모 ID가 남아 있으므로 헤더 전파가 끊겼을 때와 구분할 수 있다. 다음 요청에는 자기 스팬 ID와 새 플래그 `01`을 보낸다. 신뢰 경계에서는 외부의 sampled 값과 서비스의 수집 정책을 함께 고려한다.

### Q. 서로 다른 주문을 한 배치로 처리하면 트레이스를 어떻게 이을까?
서로 다른 트레이스의 메시지를 한 스팬으로 처리한다면 각 발행 작업을 스팬 링크로 남긴다. 주문 42와 43을 각각 트레이스 A와 B에서 발행하고 소비자가 두 메시지를 한 번에 받았다고 하자. OpenTelemetry Java SDK 1.68.0에서 배치 스팬을 구성한 뒤 내보낸 기록을 비교했다.

| 배치 스팬을 만든 방식 | 배치 자체의 trace ID | 발행 작업을 찾는 단서 |
| --- | --- | --- |
| 주문 42를 부모로 지정 | A | 부모 ID로 주문 42만 연결 |
| 새 트레이스에 주문 42와 43의 링크를 추가 | 새 ID C | 링크 두 개로 각 발행 작업 연결 |

스팬이 가질 수 있는 부모는 최대 하나다. 스팬 링크에는 참조하는 작업의 trace ID와 span ID가 모두 들어간다. 두 번째 행에서 두 주문은 각각 원래 트레이스에 남고, 배치의 링크를 따라 어느 발행 작업이 포함되었는지 확인할 수 있다.

### Q. B3에서 W3C Trace Context로 어떤 순서로 전환할까?
먼저 호출 경로에서 B3만 읽는 서비스와 W3C를 읽는 서비스를 찾는다. 주문 서비스가 두 포맷을 읽고 기존 재고 서비스가 B3만 읽는다면, 재고 경로에 B3를 계속 전파하면서 W3C를 읽을 수 있게 옮긴다.

| 진입점이 받은 헤더 | 이 서비스에서 먼저 정할 정책 |
|---|---|
| B3 또는 W3C 중 하나만 유효 | 유효한 포맷의 문맥을 선택 |
| 둘 다 유효하고 같은 트레이스 | 선택한 문맥을 하위 서비스가 읽는 형식으로 전파 |
| 둘 다 유효하지만 서로 다른 트레이스 | 어느 포맷을 우선할지 정하고 불일치를 관측 |

W3C 헤더에는 트레이스 A, B3 헤더에는 B를 담아 OpenTelemetry Java 1.68.0의 합성 전파기로 읽었다. 두 헤더가 유효할 때는 **나중에 읽은 쪽**이 남았다. W3C → B3 순서면 B, B3 → W3C 순서면 A였다. 같은 W3C 헤더 뒤에 유효하지 않은 B3를 읽었을 때는 A가 유지됐다.

이 순서가 서비스마다 다르면 요청 한 건이 두 트레이스로 나뉠 수 있다. 수신 스팬의 **트레이스 ID**가 A와 B 중 어느 쪽인지 먼저 본다. 이어서 그 헤더의 **송신 스팬 ID**가 수신 스팬의 부모 ID와 같은지 확인한다.

### Q. 비동기 콜백에 등록 시점의 부모를 남기려면?
콜백을 등록하는 위치에서 현재 컨텍스트를 캡처한다. 실행기가 **작업을 제출받을 때** 캡처하면 이미 다른 스팬으로 바뀌었을 수 있다.

JDK 25·27과 OpenTelemetry Java 1.69.1에서 자동 계측 없이 워커 한 개를 썼다. 스팬 A에서 `whenCompleteAsync`로 콜백을 등록하고, 스팬 B에서 `CompletableFuture`를 완료한다. **등록과 완료 중 어느 쪽이 먼저인지**를 바꿨다. A와 B는 같은 트레이스에 속하므로 콜백에서 현재 스팬의 ID를 읽었다.

| 완료 순서 | 제출 시 캡처 | 등록 시 캡처 |
|---|---|---|
| B 완료 → A 등록 | A | A |
| A 등록 → B 완료 | B | A |

이미 완료된 경우에는 A가 등록하면서 작업을 바로 제출했다. 아직 기다리는 경우에는 B가 완료하면서 제출했다. A에서 만든 `Context.current().wrap(pool)`을 B에서 다시 쓰면 B가 제출해도 A가 찍힌다. 등록 시점의 스팬을 고정하려면 **콜백마다** 실행기를 감싼다.

#### 같은 트레이스의 두 스팬으로 순서를 바꿔 보기

위 HTTP 예의 Gateway를 A, Order를 B로 쓴다. `io.opentelemetry:opentelemetry-api:1.69.1`을 추가한 프로젝트에서 다음 코드를 `Observe.java`로 실행한다. 직접 클래스 경로를 구성한다면 같은 버전의 `opentelemetry-context`와 `opentelemetry-common`도 필요하다.

각 반복마다 **새 Future**에 A가 콜백을 등록하고 B가 완료한다. 첫 줄은 제출 시 캡처한 B의 ID, 둘째 줄은 등록 시 캡처한 A의 ID다.

```java
import io.opentelemetry.api.trace.*;
import io.opentelemetry.context.Context;
import java.util.concurrent.*;

class Observe {
    static CompletableFuture<String> observe(
            CompletableFuture<String> future,
            Executor pool, boolean keepA) {
        Executor callbacks = keepA
                ? Context.current().wrap(pool)
                : Context.taskWrapping(pool);
        return future.whenCompleteAsync((value, error) -> {
            var current = Span.current().getSpanContext();
            System.out.println(current.getSpanId());
        }, callbacks);
    }

    static Context context(String spanId) {
        var span = SpanContext.create(
                "4bf92f3577b34da6a3ce929d0e0e4736", spanId,
                TraceFlags.getSampled(), TraceState.getDefault());
        return Context.root().with(Span.wrap(span));
    }

    public static void main(String[] args) {
        var a = context("00f067aa0ba902b7");
        var b = context("b7ad6b7169203331");
        try (var pool = Executors.newSingleThreadExecutor()) {
            for (boolean keepA : new boolean[]{false, true}) {
                var input = new CompletableFuture<String>();
                CompletableFuture<String> observed;
                try (var scope = a.makeCurrent()) {
                    observed = observe(input, pool, keepA);
                }
                try (var scope = b.makeCurrent()) {
                    input.complete("ok");
                }
                observed.join();
            }
        }
    }
}
```

`Span.wrap()`은 기존 ID를 감싼다. 새 스팬을 만들지 않으므로 출력은 차례로 `b7ad6b7169203331`, `00f067aa0ba902b7`이다. B의 `try` 블록을 A의 블록 바로 앞으로 옮겨 먼저 완료하면 두 줄 모두 A의 ID다.

`observed.join()`은 출력까지 끝나길 기다린다. `input`을 `IllegalStateException`으로 예외 완료해도 콜백의 ID는 같다. 이때는 `join()`에서 `CompletionException`을 처리해야 다음 반복으로 넘어간다.

## 관련 개념
- [분산 트레이싱](../../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
- [관측 가능성 3요소](../모니터링과%20로깅/관측%20가능성%203요소.md)
- [컨슈머 랙과 백프레셔](../../메시지%20큐/Kafka/컨슈머%20랙과%20백프레셔.md) — 메시지 처리 스팬 앞에 빠진 대기 시간이 파티션 어디에서 생겼는지 살핀다.
- [Spring Event와 비동기 처리](../../Spring/인프라%20연동/Spring%20Event와%20비동기%20처리.md) — 요청 스레드의 추적 값을 전달하기 전에 실제로 어느 실행기가 이벤트를 받는지 확인한다.
- [Micrometer와 분산 트레이싱 연동](../../Spring/캐시와%20관측성/Micrometer와%20분산%20트레이싱%20연동.md)

## 참고 자료

### HTTP 헤더 해석과 전파

- [W3C Trace Context Level 1](https://www.w3.org/TR/trace-context/) — `traceparent`·`tracestate` 검증, 여러 헤더 필드의 결합, §3.2.2.5 sampled 비트 해석과 변경 규칙.
- [OpenTelemetry Java v1.68.0 W3C 파서](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/api/all/src/main/java/io/opentelemetry/api/trace/propagation/W3CTraceContextPropagator.java#L209-L222) · [플래그 읽기](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/api/all/src/main/java/io/opentelemetry/api/trace/ImmutableTraceFlags.java#L56-L59) — 플래그의 두 자리를 변환한 뒤 sampled 비트만 확인.
- [OpenTelemetry Java 1.69.1 W3C 전파기](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/api/all/src/main/java/io/opentelemetry/api/trace/propagation/W3CTraceContextPropagator.java#L139-L184) — 잘못된 부모와 잘못된 `tracestate`를 처리하는 두 반환 경로.
- [W3C Baggage 후보 권고안 §3.3.2](https://www.w3.org/TR/baggage/#limits) — 결합 헤더의 항목 수·바이트 수와 초과분 처리.
- [OTel Baggage 문서](https://opentelemetry.io/docs/concepts/signals/baggage/) — 신뢰 경계, baggage 값과 스팬 속성의 분리. [Propagators API](https://opentelemetry.io/docs/specs/otel/context/api-propagators/#textmap-propagator) — 전달 객체에 헤더를 주입하는 범위와 재사용 시 기존 값 처리.
- [OpenTelemetry Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) — 프로세스 내외 context·baggage.
- [OpenTelemetry Go v1.44.0 propagation](https://github.com/open-telemetry/opentelemetry-go/tree/v1.44.0/propagation) — `TraceContext`와 `Baggage`가 헤더 필드 값을 읽는 방식.

### 작업 제출과 메시지의 부모 스팬

- [OpenTelemetry Java 1.69.1 Context](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/context/src/main/java/io/opentelemetry/context/Context.java) — `taskWrapping`과 `wrap`의 캡처 시점, 작업 종료 시 이전 컨텍스트 복원.
- [OpenJDK 25.0.3 CompletableFuture](https://github.com/openjdk/jdk25u/blob/jdk-25.0.3%2B9/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java#L850-L922) — 완료 여부에 따른 콜백 등록과 실행기 제출 경로.
- [Java SE 25 CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — `whenCompleteAsync()`가 돌려주는 단계의 완료와 `join()`의 예외 처리.
- [Reactor 3.9.1 Context](https://projectreactor.io/docs/core/3.9.1/reference/advancedFeatures/context.html) — 구독자별 컨텍스트와 값의 전달 방향.
- [OpenTelemetry 메시징 의미 규약 1.46.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.46.0/docs/messaging/messaging-spans.md#L312-L362) — 개발 중인 Process·Receive의 링크 규칙과 단건 처리 시 기존 HTTP 문맥을 잇는 두 방법.
- [OpenTelemetry Java 1.69.1 SpanBuilder](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/api/all/src/main/java/io/opentelemetry/api/trace/SpanBuilder.java) — 현재 문맥에서 부모를 정하는 시점, 명시적 부모와 링크 지정.
- [OpenTelemetry Java v1.68.0 SpanBuilder](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/api/all/src/main/java/io/opentelemetry/api/trace/SpanBuilder.java), [합성 전파기](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/context/src/main/java/io/opentelemetry/context/propagation/MultiTextMapPropagator.java) — 부모 지정, 링크 추가, 추출 결과를 다음 전파기에 전달하는 방식.
- [OpenTelemetry 1.69.1 Span](https://github.com/open-telemetry/opentelemetry-java/blob/v1.69.1/api/all/src/main/java/io/opentelemetry/api/trace/Span.java) · [Context 모듈 의존성](https://repo.maven.apache.org/maven2/io/opentelemetry/opentelemetry-context/1.69.1/opentelemetry-context-1.69.1.pom) — `Span.wrap()`과 `opentelemetry-common` 의존성.

### 샘플링과 수집기 라우팅

- [OpenTelemetry Sampling](https://opentelemetry.io/docs/concepts/sampling/) — head/tail sampling 조건.
- [OpenTelemetry Tracing SDK](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling) — OpenTelemetry Go SDK 1.44.0에 적용되는 부모 trace-id 보존, 스팬 생성과 `ParentBased`·`AlwaysOn`의 샘플링 결정.
- [Collector Contrib Load Balancing Exporter 0.167.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/exporter/loadbalancingexporter/README.md) — `traceID` 기본 라우팅, 백엔드 집합 변경과 exporter 두 층.
- [Collector Contrib `load_balancing` factory 0.167.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/exporter/loadbalancingexporter/factory.go#L41-L54) — 바깥쪽 exporter의 기본 큐 설정.
- [Collector Contrib Tail Sampling Processor 0.167.0](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.167.0/processor/tailsamplingprocessor/README.md) — 동일 트레이스 라우팅, 기본 결정 타이머, 버퍼 한도와 지연 스팬의 결정 캐시.
