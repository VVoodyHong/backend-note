---
category: "Spring/웹 심화"
tags: ["spring", "spring-webflux", "reactive-streams", "project-reactor", "netty", "backpressure"]
aliases: ["WebFlux", "스프링 웹플럭스", "Reactive Streams"]
updated: 2026-12-20
---

# Spring WebFlux와 리액티브 스트림

## 핵심 정의
Spring WebFlux는 Spring Framework 5에 도입된 리액티브 웹 프레임워크다. 네트워크 I/O를 기다리는 동안 같은 스레드로 다른 요청을 처리하도록 논블로킹(non-blocking) 방식으로 설계됐다. 컨트롤러는 `ResponseEntity`를 바로 반환할 수도 있고, 비동기 결과를 Project Reactor의 `Mono`나 `Flux`로 표현할 수도 있다.

리액티브 스트림(Reactive Streams)은 발행자(Publisher)와 구독자(Subscriber) 사이에서 데이터를 주고받는 규칙을 정의한다. 구독자가 [[#구독자가 요청하는 요소 수|처리할 수 있는 요소 수]]를 알려 전송량을 조절하는 방식을 배압(backpressure)이라고 한다. Java 9부터는 `java.util.concurrent.Flow`에도 이 계약을 반영했다.

## 동작 원리 / 구조

### 조회 결과가 비었을 때의 HTTP 상태

`Mono`는 최대 한 요소, `Flux`는 여러 요소를 전달할 수 있다. 상품 42의 재고를 조회하는 `Mono`가 값 없이 완료됐다. Spring WebFlux 7.1.0에서 같은 빈 결과를 다음 두 가지로 응답했다.

| 핸들러 반환 | HTTP 결과 |
|---|---|
| 빈 `Mono<String>` | 200, 빈 본문 |
| 404를 담은 `Mono<ResponseEntity<…>>` | 404, 빈 본문 |

두 번째는 조회 값을 `ResponseEntity.ok`로 감싼 뒤, `defaultIfEmpty`에 `ResponseEntity.notFound().build()`를 넣은 경우다. 조회 완료 후 값 유무를 보고 상태를 고른다.

### 구독자가 요청하는 요소 수

Reactor Core 3.9.1에서 `Flux.just("A", "B", "C")`를 구독했다. `Publisher`가 `onSubscribe`로 건넨 `Subscription`을 받아 구독자(`Subscriber`)가 두 요소를 요청하고, 뒤이어 한 요소를 더 요청했다.

```text
구독자  request(2)
발행자  onNext(A), onNext(B)
        C는 요청 대기
구독자  request(1)
발행자  onNext(C), onComplete()
```

구독자는 `Subscription.cancel()`로 중단을 요청할 수도 있다. 발행자가 오류로 끝나면 `onComplete()` 대신 `onError(...)`를 보낸다. 두 역할을 겸하는 `Processor`는 앞 단계의 구독자이자 다음 단계의 발행자다.

`request(2)`의 단위는 요소다. A와 B가 각각 1 KiB여도 수요 두 개를 충족한다. HTTP/2에서 수신자가 허용하는 `DATA` 바이트 수는 [[HTTP 1.1과 HTTP 2 HTTP 3 비교#멀티플렉싱과 흐름 제어의 경계|스트림과 연결의 윈도우]]로 따로 제어한다.

#### 한 개만 요청했는데 왜 다섯 개를 읽었을까?

이번에는 `Flux.range(1, 5)`가 1부터 5까지 보낸다. 마지막 구독자가 `request(1)`을 한 번만 호출한다. 중간에 목록을 만드는 연산자를 두면 **마지막 구독자가 요청한 한 개는 목록 하나**다.

Reactor Core 3.9.1에서 원본 바로 뒤의 `doOnRequest`로 요청량을, `doOnNext`로 원본이 보낸 정수를 기록했다. 마지막 구독자는 `BaseSubscriber`의 `hookOnSubscribe`에서 한 번 요청한 뒤 추가로 요청하지 않았다.

| 중간 연산 | 원본에 도착한 요청량 | 원본이 보낸 정수 |
|---|---|---|
| 없음 | 1 | 1 |
| `buffer(2)` | 2 | 1, 2 |
| `collectList()` | 무제한 | 1부터 5 |
| 두 개씩 요청해 목록으로 모음 | 2 → 2 → 2 | 1부터 5 |

첫 구독자는 정수 `1`을, 둘째는 목록 `[1, 2]`를 받은 채 다음 요청을 멈췄다. 셋째와 넷째는 모두 `[1, 2, 3, 4, 5]`를 한 번 받고 완료됐다.

```text
collectList()
  원본 요청량 = Long.MAX_VALUE
  모은 정수   = 5개

limitRate(2, 0).collectList()
  원본 요청량 = 2 + 2 + 2
  모은 정수   = 2 + 2 + 1
```

마지막 요청은 두 개까지 받을 수 있지만 원본에 남은 정수는 5 하나였다. `limitRate`로 한 번에 요청할 양을 줄여도 `collectList()`가 끝까지 보관할 목록 크기는 줄지 않는다.

### 서버가 응답을 쓰는 흐름

Spring Boot WebFlux의 기본 서버는 그림의 Reactor Netty다. Framework 7·Boot 4에서 지원하는 Tomcat과 Jetty에서는 Servlet 비동기 I/O를 사용한다. 실제로 실행되는 스레드는 서버와 스케줄러에 따라 달라진다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
---
flowchart TD
    accTitle: Reactor Netty에서 응답 Publisher를 구독한 뒤 일어나는 일
    accDescr: 핸들러가 Mono나 Flux를 반환하면 서버가 응답을 쓰기 위해 구독한다. 비차단 I/O의 결과 신호가 도착할 때 응답을 쓴다. 그 사이 이벤트 루프는 다른 연결을 처리할 수 있다.
    R["클라이언트 요청"] --> E["Netty 이벤트 루프"]
    E --> H["핸들러 선택·실행"]
    H --> P["응답 Mono 또는 Flux 반환"]
    P --> S["응답 작성을 위해 구독"]
    S --> I["비차단 I/O 요청"]
    I -->|결과 신호| W["연산 후 응답 쓰기"]
    I -.->|기다리는 사이| O["이벤트 루프가<br/>다른 연결 처리"]
```

Spring MVC의 동기 요청과 WebFlux의 Reactor Netty 실행 경로를 비교한다. 두 스택 모두 애노테이션 컨트롤러와 함수형 라우팅을 사용할 수 있다.

| 항목 | Spring MVC | WebFlux |
|---|---|---|
| Boot 기본 서버 | Tomcat | Netty |
| 요청 처리 | 스레드가 응답까지 점유됨 | 이벤트 루프가 여러 연결 처리 |
| 동시성 | 플랫폼 스레드 풀 또는 가상 스레드 | 논블로킹 I/O와 배압 |
| 데이터 접근 | JDBC·JPA 등 블로킹 호출 | 논블로킹 드라이버 권장 |
| 함수형 API | WebMvc.fn | WebFlux.fn |

MVC에서 스레드를 늘려도 하위 서비스와 커넥션 풀의 한도는 별개다. WebFlux에서 블로킹 호출이 필요하면 이벤트 루프와 분리된 실행기에 맡긴다. 콜백이 다른 스레드에서 실행되면 현재 스택만으로 최초 호출부를 찾기 어려울 수 있다.

Servlet MVC도 비동기 처리를 지원한다. [[DispatcherServlet 요청 처리 흐름#주문 조회가 비동기로 완료될 때|초기 디스패치와 재디스패치]]를 위 WebFlux 흐름과 비교할 수 있다.

함수형 라우팅에서 두 스택은 각각의 `RouterFunction` 타입을 사용한다. 예를 들어 Framework 7.0.9·7.1.0의 Servlet MVC에서 `RouterFunction<ServerResponse>` 빈으로 `GET /orders/1`을 처리할 수 있다. 함수형 라우팅을 선택하는 것과 리액티브 스택으로 실행하는 것은 별개다.

### 사용자는 있는데 부가 정보가 비어 있다면?

사용자 조회와 부가 정보 조회가 모두 빈 `Mono`로 끝날 수 있다. 사용자 42를 찾았다면 부가 정보가 없어도 원래 사용자를 반환하려 한다. 아래는 `@RestController`의 메서드다. 두 서비스는 `Mono<User>`를 반환하고 `UserResponse.from`은 사용자를 응답 객체로 바꾼다.

```java
@GetMapping("/users/{id}")
public Mono<UserResponse> getUser(@PathVariable("id") Long id) {
    return userRepository.findById(id)
        .switchIfEmpty(Mono.error(new UserNotFoundException(id)))
        .flatMap(user -> enrichmentService.enrich(user)
                .defaultIfEmpty(user))
        .map(UserResponse::from);
}
```

Reactor Core 3.9.1에서 사용자 값을 `Mina`로 단순화하고 부가 정보는 비워 두었다. 사용자 없음 검사를 마지막에 한 번만 하는 체인과 위처럼 조회별로 처리하는 체인을 비교했다.

| 사용자 조회 | 끝에서 한 번 검사 | 조회별로 처리 |
|---|---|---|
| 비어 있음 | 사용자 없음 | 사용자 없음 |
| `Mina` | 사용자 없음 | `Mina` |

끝에서 만난 빈 완료만으로는 어느 조회에서 값이 사라졌는지 알 수 없다. 위 코드는 사용자 조회가 비면 오류로 끝난다. 사용자가 있으면 `defaultIfEmpty(user)`가 부가 정보의 빈 결과만 보완한다.

**`UserNotFoundException`이 발생하면 HTTP 상태도 404일까?** WebFlux 7.1.1에서 별도 예외 처리기 없이 `WebTestClient`로 위 컨트롤러를 호출했다. 사용자 99는 없고, 사용자 42는 `Mina`이며 부가 정보가 없다.

- `GET /users/99`에서 `UserNotFoundException`이 일반 `RuntimeException`의 하위 타입이면 500이었다. 이 예외 클래스에 `@ResponseStatus(HttpStatus.NOT_FOUND)`를 붙이면 404였다. 두 경우 모두 부가 조회는 0회였다.
- `GET /users/42`에서는 부가 조회가 한 번 실행됐다. 두 설정 모두 200과 `Mina`를 담은 응답을 받았다.

### WebClient의 두 호출에 요청 ID 전달하기

주문 42를 조회한 뒤 상품 서비스에 후속 호출을 보낸다. 공통 WebClient 필터는 구독할 때 `Mono.deferContextual`로 `requestId`를 읽고, 값이 있으면 송신 요청의 `X-Request-Id` 헤더에 복사한다. 이 예제의 테스트 서버는 받은 헤더를 응답 본문에 쓴다. `fetch`는 그 본문을 읽고, `appendCatalog`는 `/catalog/42`를 호출해 두 응답을 순서대로 묶는다.

```java
Mono<String> order = fetch("/orders/42");

var orderOnly = order
    .contextWrite(ctx -> ctx.put("requestId", "orders-42"))
    .flatMap(appendCatalog);

var orderAndCatalog = order.flatMap(appendCatalog)
    .contextWrite(ctx -> ctx.put("requestId", "orders-42"));
```

Spring Framework 7.1.0과 Reactor Core 3.9.0에서 각각 구독해 서버가 받은 헤더를 확인했다.

주문 조회에는 두 체인 모두 `orders-42`가 전달됐다. 차이는 이어서 호출한 상품 서비스에서 나타났다.

| 구독한 체인 | 상품 서비스가 받은 헤더 |
|---|---|
| `orderOnly` | 없음 |
| `orderAndCatalog` | `orders-42` |

Reactor Context는 구독할 때 체인 끝에서 소스 쪽으로 전달된다. 첫 체인의 `contextWrite`는 주문 조회에 전달할 Context를 바꾼다. 두 번째 체인에서는 `flatMap`도 그 값을 받아 내부의 상품 조회에 전달한다. 반대로 [[Spring Cache 추상화#지역별 가격을 캐시하려면 어디서 지역을 읽어야 할까?|판매 지역에 따라 달라지는 책 가격]]에서는 캐시가 별도로 구독하면서 요청의 지역 정보가 전달되지 않았다.

### 부분 응답을 다시 요청하면 어느 줄을 받는가?

서버가 `A`를 보낸 직후 연결을 닫았다. 클라이언트는 다시 요청할까? 다시 요청한다면 첫 줄을 두 번 받을까?

`GET /orders/42/export`에 서버는 HTTP/1.1의 200과 `text/plain`을 보낸다. `Connection: close`를 쓰고 `Transfer-Encoding`은 생략했다. 재요청이 오면 `A\nB\n` 네 바이트를 모두 보낸다. 여기서 `\n`은 줄바꿈 한 바이트(LF)다.

`lines`는 WebClient가 `bodyToFlux(String.class)`로 읽는 문자열 스트림이다. Framework 7.1.1, Reactor Core 3.9.1, Reactor Netty 1.4.1에서 `lines.retry(1)`을 구독했다. 길이는 첫 응답의 `Content-Length`, GET은 서버가 받은 총 요청 수다.

| 길이 | 첫 본문 | GET | 받은 줄 |
|---|---|---:|---|
| 4 | `A\n` | 2회 | A → A → B |
| 4 | `A` | 2회 | A → B |
| 없음 | `A\n` | 1회 | A |
| 없음 | `A` | 1회 | A |

- **재요청 여부**는 HTTP가 본문 끝을 어떻게 판단하는지에 달렸다. 네 바이트를 예고하면 도중에 끊겼을 때 `PrematureCloseException`이 발생한다. 길이가 없는 두 행에서는 연결 종료로 응답이 정상 완료돼 재시도할 오류가 없다.
- **첫 줄의 중복 여부**는 오류 전에 문자열 디코더가 어디까지 전달했는지에 달렸다. 첫 행에서는 줄바꿈을 만나 이미 `A`를 전달했다. 둘째 행에서는 `A`를 보관하던 중 오류가 났다. 마지막 행처럼 정상 완료되면 줄바꿈 없이 남은 문자열도 전달한다.

`lines.collectList().retry(1)`로 바꾸면 앞의 두 행 모두 구독자는 `[A, B]`를 한 번 받는다. 실패한 시도의 목록을 버리고 새로 모으기 때문이다. 뒤의 두 행은 `[A]`로 끝난다. 전체 응답이 끝날 때까지 기다리며 받은 요소를 메모리에 보관하는 비용이 든다.

중간에 프록시가 있다면 [[Nginx 리버스 프록시 설정#응답이 끊긴 뒤 다시 요청한 쪽은 누구일까?|같은 GET 두 건을 누가 보냈는지]] 접근 로그에서 구분한다. 연결이 계속 열려 있어도 [[HTTP 호출 타임아웃과 재시도 예산#바이트가 오는데 줄을 기다리다 시간 초과가 난 경우|바이트를 받는 시각과 한 줄을 받는 시각]]은 다를 수 있다.

## 실무 관점
- **선택 기준** — 스트리밍과 여러 비동기 호출의 조합이 필요한지, JDBC·JPA 호출이 얼마나 걸리는지 확인한다. MVC와 가상 스레드도 같은 부하에서 지연·처리량·자원 사용량을 비교한다.
- **블로킹 호출 격리** — 이벤트 루프에서 JDBC나 동기 HTTP를 호출해야 한다면 실제 호출을 지연시킨 뒤 별도 실행기에 맡긴다. 아래처럼 작성하면 구독할 때 `blockingCall()`이 실행된다. `Mono.just(blockingCall())`는 그 전에 이미 호출해 버린다. 별도 풀의 동시성·대기열·제한 시간도 정한다.

  ```java
  Mono.fromCallable(() -> blockingCall())
      .subscribeOn(Schedulers.boundedElastic());
  ```
- **디버깅/운영**: `Hooks.onOperatorDebug()`는 연산자 조립 때 스택을 캡처하므로 비용이 크다. 필요한 지점의 checkpoint 또는 바이트코드 계측으로 비용을 줄이는 `ReactorDebugAgent`를 검토한다. 두 방식을 같은 오버헤드로 간주하지 말고 배포·계측 범위와 실제 부하에서 측정한다.
- **구독의 종료와 DB 커밋** — HTTP 200과 이벤트 하나를 받았어도 응답 Flux를 감싼 트랜잭션은 아직 진행 중일 수 있다. 서버에 취소가 전달된 뒤의 실제 행 수는 [[Transactional 동작 원리#리액티브 반환과 취소|SSE 정상 완료와 취소]]에서 확인한다.
- **배압의 한계** — [[#한 개만 요청했는데 왜 다섯 개를 읽었을까?|목록 한 개를 만들 때 읽는 원소 수]]와 각 원소의 크기를 확인한다. 무제한으로 요청하거나 버퍼에 상한이 없으면 메모리가 고갈될 수 있다. 외부 소스의 속도를 제어하기 어렵다면 동시 요청 수와 큐·버퍼 용량도 따로 제한한다.

### 캐시를 재시도 앞에 둘 때와 뒤에 둘 때

`cache()`는 값·빈 완료·오류를 모두 보관한다. Reactor Core 3.8.7·3.9.0에서 첫 호출은 실패하고 두 번째는 `ready`를 내는 `source`를 준비했다. 체인마다 새 원본으로 시작해 완성된 같은 `Mono`를 두 번 구독했다. 캐시 만료 시간은 지정하지 않았다.

| `source`에 적용한 순서 | 두 구독 결과 · 원본 합계 |
|---|---|
| `cache().retry(1)` | 오류 → 오류 · 1회 |
| `retry(1).cache()` | `ready` → `ready` · 2회 |

첫 체인의 재시도는 캐시에 보관된 오류를 다시 받았다. 둘째 체인은 첫 구독 중 원본을 재구독해 얻은 성공값을 저장했다. 두 구독 모두 `ready` 뒤에 완료 신호를 받았다. 빈 결과와 오류의 TTL(Time To Live)은 각각 정한다. [[HTTP 호출 타임아웃과 재시도 예산#한 구독자의 제한이 다른 구독자에게도 적용될까?|시간 초과 오류가 다음 구독자에게도 전달되는 예]]에서는 `timeout`의 위치를 바꿨다.

사용자별 `Context`에서 조회하는 `Mono`를 하나만 캐시하면 첫 사용자의 결과가 다른 사용자에게 이어질 수 있다. 캐시 수명과 키를 인증 범위에 맞추고 테넌트를 바꿔 확인한다.

## 심화 Q&A

### Q. 스레드를 두 배로 늘리면 처리량도 두 배가 될까?
처리량은 CPU·외부 I/O·큐·연결 한도 중 병목에 좌우된다. 스레드 수를 늘리면 컨텍스트 전환 비용이 증가할 수 있다. 긴 CPU 연산을 적절한 스케줄러로 옮기면 이벤트 루프 응답성을 보호할 수 있지만 CPU 용량 자체가 늘지는 않는다. 연산량·병렬화 가능성·동시성을 측정해 제한한다.

### Q. `Mono.zip()`에서 재고 조회가 실패하면 다른 조회는?
재고 조회가 실패하면 기본 `zip`은 아직 끝나지 않은 다른 구독을 취소하고 오류를 전달한다. 이미 원격 서버에서 반영한 작업은 그대로 남을 수 있다.

Reactor Core 3.9.1의 가상 시간으로 세 조회를 함께 시작했다. 재고는 100ms에 실패하고, 판매처는 300ms에 `KR`, 가격은 500ms에 `1200`을 내도록 했다.

| 조합 | 판매처·가격 | 오류 전달 |
|---|---|---|
| `zip` | 100ms에 둘 다 취소 | 100ms |
| `zipDelayError` | 두 값 모두 도착 | 500ms |

재고가 오류 없이 **값을 내지 않고 끝나도** 나머지 두 구독의 처리 시점은 같았다. 이때 최종 결과는 빈 완료다. 세 값이 다 있어야 조합할 수 있기 때문이다.

`Mono.zip(stock, Mono.zip(site, price))`를 실행했을 때 동기적으로 빈 `stock`은 안쪽 두 소스의 구독을 건너뛰었다. `stock.defaultIfEmpty("unknown")`으로 재고 미확인을 값으로 표현하자 판매처와 가격도 구독되어 `unknown/KR:1200`을 조합할 수 있었다. 품절이나 상품 없음으로 처리해야 한다면 해당 상태를 별도로 표현한다.

### Q. 구독하기 전에도 `Flux`가 사용할 값이 결정될까?
`just(...)`에 넘기는 식은 조립할 때, `defer(...)`의 람다 안에 넣은 식은 구독할 때마다 평가된다. Reactor Core 3.9.1에서 매번 `AtomicInteger n`을 0으로 초기화하고 같은 객체를 두 번 구독했다.

```java
var first = Flux.just(n.incrementAndGet());
// 다른 실행에서 n을 다시 0으로 두고 조립한다.
var second = Flux.defer(() -> Flux.just(n.incrementAndGet()));
```

| 구독한 객체 | 구독 전 `n` | 두 번 받은 값 |
|---|---:|---|
| `first` | 1 | 1 · 1 |
| `second` | 0 | 1 · 2 |

앞에서는 이미 계산한 1을 두 구독자가 받았다. 뒤에서는 구독마다 함수를 실행했다. WebFlux는 컨트롤러가 반환한 Publisher를 구독하므로 별도로 `subscribe()`해 작업을 분리할 필요가 없다.

### Q. R2DBC에서도 객체를 수정하면 자동으로 UPDATE가 나갈까?
Spring Data R2DBC로 읽은 객체의 필드만 바꿔서는 UPDATE가 실행되지 않는다. R2DBC는 관계형 DB에 비차단 방식으로 접근하는 사양이다. 주문과 주문 항목을 함께 읽을 때도 필요한 SQL과 결과 조립을 직접 정한다.

주문 수량을 바꿀 때는 UPDATE나 저장소 호출을 명시한다. Spring Data R2DBC의 매핑만으로 JPA의 영속성 컨텍스트와 변경 감지·지연 로딩이 생기지는 않는다. JPA에서 관리 객체의 변경이 SQL로 이어지는 조건은 [[JPA 영속성 컨텍스트#Flush 시점|JPA에서 변경을 DB에 보내는 시점]]에서 비교할 수 있다.

## 관련 개념
- [WebClient와 RestTemplate](WebClient와%20RestTemplate.md) — 이벤트 루프에서 `block()`이 거부됐을 때 HTTP 요청이 이미 전송됐는지 확인한다.
- [내장 WAS](../Spring%20Boot%20내부%20동작/내장%20WAS.md)
- [JPA 영속성 컨텍스트](../데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [DispatcherServlet 요청 처리 흐름](../Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)

## 참고 자료

Spring Framework 7.0·7.1의 WebFlux, Reactor Core 3.8·3.9와 Reactive Streams를 다룬다. Servlet 함수형 라우팅은 Framework 7.0.9·7.1.0, WebClient Context는 Framework 7.1.0·Reactor Core 3.9.0 기준이다. 부분 응답에서 첫 줄이 중복된 조합은 Framework 7.1.0·Reactor Core 3.9.0·Reactor Netty 1.4.0과 7.1.1·3.9.1·1.4.1이다.

### 서버 실행 모델과 응답 작성

- [Spring WebFlux 7.0](https://docs.spring.io/spring-framework/reference/7.0/web/webflux.html) — 리액티브 서버 스택.
- [WebFlux 7.0 동시성 모델](https://docs.spring.io/spring-framework/reference/7.0/web/webflux/new-framework.html) — 동시성 모델과 블로킹 라이브러리 격리.
- [Boot 4.1 가상 스레드](https://docs.spring.io/spring-boot/4.1/reference/features/spring-application.html#features.spring-application.virtual-threads) — 가상 스레드 사용 조건.
- [WebMvc.fn — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc-functional.adoc) — Servlet MVC에서 RouterFunction 빈을 사용하는 함수형 요청 처리.
- [WebFluxResponseStatusExceptionHandler 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/handler/WebFluxResponseStatusExceptionHandler.java) · [HttpWebHandlerAdapter 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/server/adapter/HttpWebHandlerAdapter.java) — `@ResponseStatus`의 적용과 미처리 예외 응답.
- [WebFlux의 ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webflux/controller/ann-methods/responseentity.html) — 응답 상태와 본문을 비동기 결과에 맞춰 확정하는 방식.
- [WebFlux Multipart](https://docs.spring.io/spring-framework/reference/web/webflux/controller/ann-methods/multipart-forms.html) — 멀티파트 스트림과 버퍼 처리.

### 구독·결과 조합과 재시도

- [RFC 9112 §6.3](https://www.rfc-editor.org/rfc/rfc9112.html#section-6.3) · [Framework 7.1.1 문자열 디코더](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java/org/springframework/core/codec/AbstractCharSequenceDecoder.java#L119-L141) — HTTP/1.1 응답 본문의 끝과 줄 구분자를 만날 때까지 데이터를 보관하는 처리.
- [Reactive Streams 1.0.4](https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md) — 발행자·구독자 사이의 수요, 완료·오류 및 취소 신호.
- [Hot and Cold — Reactor Core 3.8.7](https://projectreactor.io/docs/core/3.8.7/reference/advancedFeatures/reactor-hotCold.html) — just·defer와 구독 시점.
- [Flux 3.9.1](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Flux.java) — `just`와 `defer`의 구독별 평가 범위, `buffer`와 `limitRate`의 요청 단위.
- Reactor Core 3.9.1 [목록을 모으는 구독자](https://github.com/reactor/reactor-core/blob/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/MonoCollectList.java#L48-L58) · [첫 요청을 원본으로 전달하는 코드](https://github.com/reactor/reactor-core/blob/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Operators.java#L2051-L2064) — 목록을 보관하는 위치와 원본에 무제한으로 요청하는 조건.
- Mono API [3.8.7](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Mono.html) · [3.9.0](https://projectreactor.io/docs/core/3.9.0/api/reactor/core/publisher/Mono.html) — zip의 empty/error 취소, cache·신호별 TTL·retry·deferContextual 계약.
- [Reactor Core 3.9.1 Mono](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java) — `switchIfEmpty`와 `defaultIfEmpty`의 대체 값, [zip](https://github.com/reactor/reactor-core/blob/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java#L1198-L1220)과 [zipDelayError](https://github.com/reactor/reactor-core/blob/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java#L1460-L1482)의 종료 조건.
- [Flux 3.9.0 소스](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.0/reactor-core/src/main/java/reactor/core/publisher/Flux.java) — `retry`의 재구독과 `collectList`의 완료·오류 처리.

### 요청 문맥과 오류 추적

- [WebClient Context 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webflux-webclient/client-context.adoc) — 필터와 중첩 요청에서 Context를 읽는 위치.
- [Reactor Context 3.9.0](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.0/docs/modules/ROOT/pages/advancedFeatures/context.adoc) — Context의 전파 방향과 내부 구독.
- [Reactor debugging — Reactor Core 3.8.7](https://projectreactor.io/docs/core/3.8.7/reference/debugging.html) — Hooks·checkpoint·운영용 agent 차이.
