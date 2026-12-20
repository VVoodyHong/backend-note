---
category: "Spring/웹 심화"
tags: ["spring", "spring-mvc", "webclient", "resttemplate", "http-client", "connection-pool"]
aliases: ["RestClient"]
updated: 2026-12-20
---

# WebClient와 RestTemplate

## 핵심 정의
`RestTemplate`과 `RestClient`는 응답이 올 때까지 호출 스레드가 기다리는 동기(synchronous) HTTP 클라이언트다. 서블릿 요청뿐 아니라 배치나 일반 Java 코드에서도 쓸 수 있다. `WebClient`는 Spring Framework 5에 도입된 논블로킹(non-blocking) 클라이언트다. 호출 결과를 `Mono`·`Flux`로 표현하므로 여러 호출이나 연속 응답을 리액티브 스트림으로 연결할 때 쓴다.

`WebClient`를 쓰면 [[#같은 사용자 조회를 두 번 구독하면?|한 번 만든 조회가 몇 번 전송되는지]]와 [[#응답 헤더가 왔는데 다음 요청은 왜 연결을 기다릴까?|본문을 읽던 연결을 언제 다시 쓸 수 있는지]]를 구분한다.

`RestClient`는 Framework 6.1에 도입됐다. Framework 7.0은 문서에서 `RestTemplate` 사용 중단을 안내했고, 7.1에서는 `@Deprecated(forRemoval = true)`를 붙였다. 공식 릴리스 노트는 Framework 8.0에 제거할 계획이라고 설명한다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 동기 HTTP 호출의 반환과 WebClient의 신호
    accDescr: 동기 호출에서는 호출 스레드가 응답을 기다렸다가 결과를 반환한다. WebClient로 비차단 구독한 경로에서는 I/O 완료 뒤 구독자에게 응답 신호를 전달한다.
    Start["HTTP 요청"] -->|동기 호출| Sync["호출 스레드 대기"]
    Sync --> SyncResult["응답 뒤 반환"]
    Start -->|구독| Async["이벤트 루프에<br/>I/O 등록"]
    Async --> AsyncResult["응답 신호 전달"]
```

리액티브 흐름은 WebClient가 Reactor Netty 커넥터를 쓰는 경우다. 대기 중 이벤트 루프는 다른 I/O를 처리할 수 있다.

| 클라이언트 | 반환값과 사용 경계 |
|---|---|
| `RestTemplate` | 동기 결과·`ResponseEntity`. 기존 코드의 유지와 전환. |
| `RestClient` | 동기 결과·`ResponseEntity`. fluent API로 동기 호출. |
| `WebClient` | `Mono<T>`·`Flux<T>`. 비동기 조합과 스트리밍. |

동기 클라이언트 두 개는 `spring-web`의 `ClientHttpRequestFactory`를 사용한다. `spring-webflux`의 `WebClient`는 `ClientHttpConnector`를 사용하며, 전송 구현은 클래스패스와 설정에 따라 선택한다.

### 같은 사용자 조회를 두 번 구독하면?

`userId`가 42이고 서버가 `GET /users/42`에 200과 JSON `{"id":42,"name":"Mina"}`를 반환한다. 응답 타입은 `record UserResponse(long id, String name) {}`다. JSON 변환기를 갖춘 독립 클라이언트에서 같은 사용자를 조회한다.

```java
// RestClient (동기, 서블릿 스택 신규 권장)
RestClient restClient = RestClient.create("https://api.example.com");
UserResponse user = restClient.get()
    .uri("/users/{id}", userId)
    .retrieve()
    .body(UserResponse.class);

// WebClient (비동기, 리액티브 스택)
WebClient webClient = WebClient.create("https://api.example.com");
Mono<UserResponse> userMono = webClient.get()
    .uri("/users/{id}", userId)
    .retrieve()
    .bodyToMono(UserResponse.class);
```

동기 호출은 `.body(...)`에서 요청을 보내고 `Mina`의 정보를 받았다. `WebClient`는 위 코드로 `userMono`를 만들기만 하면 요청을 보내지 않았다. Framework 7.1.1·Reactor Core 3.9.1에서 기본 주소를 테스트 서버로 바꿨다. 각 경우 두 구독이 차례로 끝날 때까지 서버가 받은 GET을 셌다.

| 두 구독에 사용한 객체 | 서버가 받은 GET |
|---|---:|
| 같은 `userMono` | 2건 |
| `userMono.cache()`로 한 번 만든 객체 | 1건 |
| 매번 새로 만든 `userMono.cache()` | 2건 |

두 번째 경우에만 같은 캐시를 공유했다. 첫 요청에 503이 오면 오류도 공유하므로 [[Spring WebFlux와 리액티브 스트림#캐시를 재시도 앞에 둘 때와 뒤에 둘 때|캐시와 재시도의 순서]]를 확인한다. 리액티브 컨트롤러에서는 반환한 `Mono`를 프레임워크가 구독한다.

#### 같은 사용자 조회를 동기로 호출할 때

Framework 7.1.1에서 `RestClient`로 위 조회를 `retrieve()`까지만 실행하면 서버가 받은 GET은 0건이다. 이어서 `toBodilessEntity()`를 호출하면 1건이 된다. 응답 본문을 읽을 필요가 없는 변경 요청도 최종 연산까지 호출한 뒤 상태를 확인한다.

### 응답 헤더가 왔는데 다음 요청은 왜 연결을 기다릴까?

HTTP/1.1 연결을 하나만 허용한 풀에서 서버가 다운로드의 헤더와 `AB`를 보내고 나머지 `CD`를 잠시 보류했다. Spring WebClient 7.1.0과 Reactor Netty 1.4.0에서 응답을 받는 방식만 바꿨다.

| 응답 처리 | `CD` 전 결과 | 연결 재사용 시점 |
|---|---|---|
| `toEntityFlux` | 200과 본문 Flux | 구독해 끝까지 읽은 뒤 |
| `toBodilessEntity` | 대기 중 | 남은 본문을 버린 뒤 |
| `exchangeToMono` | 대기 중 | 읽지 않은 본문을 해제한 뒤 |

셋째 행의 콜백은 `r -> Mono.just(r.statusCode())`였다. 콜백은 상태를 읽었지만 바깥 `Mono`의 완료는 본문 정리 뒤였다. 첫 행의 바깥 `Mono`만 먼저 끝났고, 이때 본문을 구독하지 않은 상태로는 연결이 여전히 사용 중이었다.

각 실행에서 `CD` 전 같은 서버로 보낸 `GET /ping`은 풀 대기 한도 240ms가 지나 실패했다. 서버가 받은 `/ping`은 0건이었다. 본문 소비·해제 뒤 다시 보낸 요청은 같은 TCP 연결로 서버에 도착했다. 전송 자체를 중간에 취소한 경우는 [[HTTP Keep-Alive와 커넥션 풀링#HTTP/1.1 연결을 풀에 반환할 수 있는 조건|HTTP/1.1 연결 반납 조건]]과 비교할 수 있다.

본문을 정상적으로 다 읽은 뒤에는 풀의 수명 조건도 재사용 여부를 결정한다. [[HTTP Keep-Alive와 커넥션 풀링#본문을 읽는 중에 연결 수명이 지나면|같은 ABCD를 끝까지 읽은 두 경우]]에서는 첫 응답은 같았고, 다음 `/ping`이 쓴 연결이 달랐다.

## 실무 관점

### 클래스는 있는데 빌더를 주입받지 못할 때

Boot가 구성한 관측·메시지 변환 설정을 사용하려면 빌더 빈을 주입받는다. Boot 4.2.1에서 직접 등록한 빈 없이 스타터를 하나씩 추가하고 두 빌더를 조회했다. 아래 표는 윗줄의 의존성을 유지한 채 다음 스타터를 더한 결과다. 첫 열에는 `spring-boot-starter-` 뒤에 붙는 이름을 썼다. 나머지 열은 각 클라이언트의 빌더 빈이 있는지 표시한다.

| 스타터 | RestClient | WebClient |
|---|---|---|
| `webflux` | 없음 | 없음 |
| + `restclient` | 있음 | 없음 |
| + `webclient` | 있음 | 있음 |

세 구성 모두 `WebClient.builder()`는 직접 호출할 수 있었다. `spring-boot-starter-webflux`가 가져오는 클래스와 `spring-boot-starter-webclient`가 제공하는 클라이언트 자동 구성은 구분해야 한다. 다른 의존성이 자동 구성 모듈을 이미 가져왔다면 결과가 달라질 수 있다.

**MVC 서버에서 두 빌더를 모두 주입받으려면** 어떤 구성이 필요할까? 이번에는 Boot 4.2.1에서 서버용 `spring-boot-starter-webmvc`만 두고 시작했다. 이 구성에서는 `RestClient.builder()`를 직접 호출할 수 있지만 빌더 빈은 없었고, `WebClient` 클래스도 없었다.

- `spring-boot-starter-restclient`만 더하면 `RestClient.Builder`만 주입받을 수 있었다.
- `spring-boot-starter-webclient`만 더하면 `WebClient.Builder`만 주입받을 수 있었다.
- 둘 다 더하면 두 빌더가 모두 등록됐다. 세 경우 모두 MVC 서버는 내장 Tomcat이었다.

#### 빌더를 복사하는 시점과 기본 헤더

두 빌더는 [[Bean 스코프#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|프로토타입 스코프]]라서 새로 조회하면 다른 객체가 온다. 한 번 받은 빌더를 여러 번 쓰면 설정이 남는다.

기본 주소를 로컬 서버로 설정한 빌더에 `defaultHeader("X-Warehouse", "SEOUL")`을 추가했다. 아래 클라이언트를 모두 만든 뒤 `GET /items/1`을 보냈다. 두 종류 모두 서버가 읽은 헤더 값이 같았다.

| 클라이언트를 만든 방법 | 창고 헤더 |
|---|---|
| 헤더 추가 전에 `build()` | 없음 |
| 추가한 빌더로 두 번 `build()` | 두 요청 모두 `SEOUL` |
| 추가 전에 `clone()`한 빌더 사용 | 없음 |
| 추가 후에 `clone()`한 빌더 사용 | `SEOUL` |

이미 설정을 바꾼 뒤 복사하면 그 값까지 따라온다. 여러 창고에 공통으로 쓸 설정까지만 적용한 시점에 복사한다. [[HTTP Service Client와 선언형 호출#Boot에서 서비스 그룹 등록하기|선언형 호출에서 요청별 창고를 지정한 예]]도 비교할 수 있다.

### 전송 구현과 커넥션 풀

동기 호출은 `RestClient`, 스트리밍과 비동기 조합은 `WebClient`를 고려한다. MVC 서버에서도 두 클라이언트를 함께 쓸 수 있다. 서버와 클라이언트의 스타터는 따로 고른다.

- **동기 호출** — `new RestTemplate()`과 `RestClient` 빌더가 고른 요청 팩토리는 다를 수 있다. `RestClient`는 클래스패스에 따라 Apache·Jetty·JDK HttpClient 등을 사용한다. 실제 팩토리의 풀·대기·연결·읽기 제한을 확인한다.
- **독립 WebClient** — Framework 7.1.0에서 커넥터를 생략하면 Reactor Netty, Jetty, Apache HttpComponents, JDK 순으로 찾는다. 직접 `ReactorClientHttpConnector`를 구성한다면 Reactor Netty와 `SmartLifecycle`을 제공하는 `spring-context`가 필요하다. Boot가 구성한 빌더에는 별도 커넥터가 설정될 수 있다.
- **풀의 소유자** — 기본 Reactor Netty `HttpClient`는 전역 `HttpResources`의 이벤트 루프와 풀을 함께 쓴다. `WebClient.create()` 호출 횟수만큼 풀이 생기지 않는다. 직접 `ConnectionProvider`를 만들면 풀의 최대 연결 수와 종료 시점도 관리한다.
- **응답 대기** — Reactor Netty 1.3.7은 기본적으로 `responseTimeout`을 설정하지 않는다. 응답을 읽는 간격에 제한을 둬도 전체 요청은 오래 걸릴 수 있다. [[HTTP 호출 타임아웃과 재시도 예산#제한을 거는 위치|풀 대기·연결·응답 타이머의 범위]]를 구분한다.

#### 같은 JVM 프록시 설정에서 요청이 간 곳

Framework 7.1의 기본 `ReactorClientHttpConnector`는 JVM의 `http.proxyHost`·`http.proxyPort`와 대응하는 HTTPS 속성을 읽는다. Reactor Netty 1.4.0을 고정하고 같은 JVM 설정으로 로컬 HTTP 요청을 보냈다.

- Framework 7.0.9에서는 원본 서버에 직접 연결했다.
- Framework 7.1.0에서는 프록시로 `CONNECT`를 보냈다. 직접 만든 `HttpClient`를 커넥터에 넘기면 그 클라이언트의 프록시 설정을 사용한다.

### 오류 본문이 비어 있으면 503도 정상 완료될까?

`WebClient`의 `retrieve()`는 기본적으로 503을 예외로 바꾼다. 아래는 응답이 끝까지 도착한 경우다. [[HTTP 호출 타임아웃과 재시도 예산#503이 먼저 도착했는데 재시도를 건너뛴 경우|오류 본문을 읽다가 시간이 초과된 경우]]에는 재시도 필터가 받은 예외가 달라졌다.

`onStatus`에 직접 등록한 처리기가 빈 `Mono`로 끝나면 응답이 다음 본문 처리로 넘어간다.

Framework 7.1.1에서 로컬 서버가 평문 `overloaded`를 보내거나 본문 없이 503을 반환했다. 503 처리기에서 문자열을 읽어 `IllegalStateException`으로 변환하고, 본문이 없을 때 쓸 예외를 제공하는지 바꿨다.

| 503 처리기 | 본문 있음 | 본문 없음 |
|---|---|---|
| 문자열만 예외로 변환 | 오류 | 값 없이 정상 완료 |
| 빈 본문에도 예외 지정 | 오류 | 오류 |

둘째 행은 `retrieve()` 뒤에 다음 처리를 연결했다. 본문이 없어도 재시도나 실패 기록에 필요한 오류 신호가 전달된다.

```java
.onStatus(status -> status.value() == 503,
    response -> response.bodyToMono(String.class)
        .map(IllegalStateException::new)
        .defaultIfEmpty(new IllegalStateException("empty")))
.bodyToMono(String.class)
```

반대로 처리기가 본문을 읽지 않고 바로 `Mono.empty()`를 반환하면 `overloaded`도 정상 문자열로 전달됐다. 오류 본문에 민감한 내용이 있을 수 있으므로 실제 서비스에서는 외부 문구를 그대로 예외 메시지로 노출하지 않는다.

### 기존 404 응답 처리 옮기기

`RestTemplate`의 기본 오류 처리기와 `RestClient`·`WebClient`의 `retrieve()`는 4xx·5xx를 예외로 바꾼다. Framework 7.0.9의 `RestClient.exchange(...)`는 기본 상태 처리기를 적용하지 않는다. 이때는 `WebClient.exchangeToMono(...)`와 마찬가지로 콜백에서 상태를 판정한다.

Framework 7.0.9·7.1.0에서 `GET /items/99`에 404와 평문 `missing`을 반환하는 서버를 사용했다. 기존 `RestTemplate`에는 `NoOpResponseErrorHandler`를 설정했다. 두 `RestClient` 모두 이 `restTemplate`에서 만들고 `retrieve().toEntity(String.class)`로 응답을 읽었다.

| 클라이언트 구성 | 호출 결과 |
|---|---|
| 기존 `RestTemplate` | 404와 `missing`을 반환 |
| `RestClient.create(...)` | `NotFound` 예외 |
| `RestClient.builder(...)`에 404 처리 추가 | 404와 `missing`을 반환 |

복사된 `NoOpResponseErrorHandler`가 404를 오류로 판정하지 않으면, `RestClient`는 다음 상태 처리기를 확인한다. 기본 처리기는 이 응답을 `HttpClientErrorException.NotFound`로 매핑한다. 기존처럼 이 상태와 본문을 받으려면 같은 `restTemplate`에서 빌더를 만들고 404에 일치하는 처리기를 등록한다.

```java
RestClient client = RestClient.builder(restTemplate)
    .defaultStatusHandler(
        status -> status.value() == 404,
        (request, response) -> {})
    .build();
```

Boot 4.2에서 기존 `RestTemplateBuilder`와 `RestTemplateCustomizer`는 사용 중단 대상으로 지정됐다. `RestClient.Builder`와 `RestClientCustomizer`로 옮길 때는 인터셉터와 메시지 변환기도 비교한다. `@RestClientTest`의 모의 서버는 [[HTTP Service Client와 선언형 호출#모의 서버가 받는 요청과 실제 서버가 받는 요청|빌더에 연결한 시점]] 이후의 클라이언트에 적용된다.

### 문자열 변환기만 바꾸면 바이트 응답도 읽을 수 있을까?

독립 `RestClient.builder()`의 `configureMessageConverters`에서 `withStringConverter(...)`로 문자열 변환기를 지정했다. `GET /orders/42/export`가 200과 두 바이트 `AB`를 `application/octet-stream`으로 반환하면 `body(byte[].class)`에서 다음 차이가 났다.

둘째 행은 같은 문자열 변환기를 지정하고 `disableDefaults()`를 호출한 구성이다.

| 빌더 설정 | 7.0.9 | 7.1.0 |
|---|---|---|
| 문자열 변환기 지정 | 변환기 없음 | `[65, 66]` |
| 기본값까지 비활성화 | 변환기 없음 | 변환기 없음 |

첫 행의 7.0.9에서는 커스텀 설정을 시작하면 기본 변환기 등록이 꺼졌다. 7.1.0에서는 기본 바이트 배열 변환기도 유지된다. 실패한 호출은 모두 200을 받은 뒤 `UnknownContentTypeException`으로 끝났다. Boot가 자동 구성한 `RestClient.Builder`는 이전에도 기본 변환기를 등록했다.

## 심화 Q&A

### Q. 이벤트 루프에서 `RestTemplate`으로 순서대로 호출하면?
이벤트 루프에서 `RestTemplate.getForObject()`가 응답을 기다리면 그 스레드가 맡은 다른 요청도 지연된다. 논블로킹 경로에서는 `WebClient`로 연결한다. 블로킹 API가 필요하면 `Schedulers.boundedElastic()` 같은 다른 실행 경계에서 호출한다.

### Q. `retrieve()` 대신 `exchangeToMono()`를 언제 쓸까?
응답 상태에 따라 본문을 서로 다른 타입으로 읽으려면 `exchangeToMono()`·`exchangeToFlux()`의 콜백에서 디코딩 방법을 정한다. `retrieve()`는 4xx·5xx를 기본적으로 예외로 처리하며 `onStatus`로 바꿀 수 있다.

`exchangeToMono()`는 바깥 `Mono`로 값을 전달하기 전에 읽지 않은 본문을 해제한다. 본문이 필요하면 콜백 안에서 따로 `subscribe()`를 호출하지 말고 디코딩할 `Mono`를 반환한다.

Framework 7.0.9·7.1.0과 Reactor Netty 1.4.0에서 `GET /orders/42/export`로 200과 평문 `ABCD`를 받았다.

| 응답 처리 | 호출 결과 |
|---|---|
| 콜백에서 `bodyToMono` | `ABCD` |
| 콜백에서 상태만 반환 | 200 |
| `ClientResponse` 반환 뒤 `flatMap`에서 본문 읽기 | 빈 완료 |

세 경우 모두 후속 `GET /ping`은 같은 HTTP/1.1 연결로 도착했다. [[#응답 헤더가 왔는데 다음 요청은 왜 연결을 기다릴까?|응답 본문이 늦게 도착한 경우]]에서 본문 해제 전의 풀 대기와 연결 재사용 시점을 확인할 수 있다.

### Q. `block()`이 거부되면 HTTP 요청도 나가지 않았을까?
결과 대기가 거부돼도 구독으로 시작한 요청은 이미 서버에 도착할 수 있다.

Reactor Core 3.9.1의 `Schedulers.parallel()` 워커에서 같은 사용자 조회를 비교했다. 미리 만든 응답을 `Mono.just(...)`로 감싼 테스트 대역은 `block()`에서 값을 바로 돌려줬다. 반면 Framework 7.1.1의 [[#같은 사용자 조회를 두 번 구독하면?|실제 userMono]]에 `block()`을 호출하면 `IllegalStateException`이 발생했고 로컬 서버에는 **`GET /users/42`가 한 번 도착했다.**

이 `Mono`의 `block()`은 먼저 구독한 뒤 결과를 기다릴 수 있는 스레드인지 검사한다. 대기가 거부된 것만 보고 요청이 전송되지 않았다고 판단하면 재시도에서 작업을 중복할 수 있다. MVC 워커에서도 `block()`으로 기다리면 해당 스레드를 점유하므로 `Mono`를 그대로 반환하는 방법을 고려한다.

### Q. MVC에서도 `WebClient`를 함께 쓸 때는?
MVC에서도 서버 전송 이벤트(Server-Sent Events, SSE)를 `WebClient`의 `Flux`로 읽고 일반 조회에는 `RestClient`를 쓸 수 있다. 이벤트를 한 번에 모으지 않고 도착할 때마다 처리하려면 [[Spring WebFlux와 리액티브 스트림#부분 응답을 다시 요청하면 어느 줄을 받는가?|연결이 끊긴 뒤 다시 전달되는 항목]]까지 고려한다.

### Q. `RestClient`가 이어받는 설정은?
`RestClient.create(restTemplate)`은 기존 요청 팩토리·인터셉터·변환기 설정을 바탕으로 새 클라이언트를 만든다. 추가 설정은 `RestClient.builder(restTemplate)`에서 시작한다.

- `ClientHttpRequestFactory`가 실제 전송 방식을 정한다. 커넥션 풀은 선택한 HTTP 라이브러리와 설정을 따른다.
- `ClientHttpRequestInterceptor`는 공통 요청 헤더나 로깅 같은 처리를 맡는다.
- `HttpMessageConverter`는 본문을 Java 객체로 읽고 쓴다.

이 구성 요소를 재사용해도 새로 작성한 호출의 상태 코드 처리와 본문 변환 결과는 실제 응답으로 확인한다.

## 관련 개념
- [HTTP Service Client와 선언형 호출](HTTP%20Service%20Client와%20선언형%20호출.md)
- [Spring WebFlux와 리액티브 스트림](Spring%20WebFlux와%20리액티브%20스트림.md)
- [내장 WAS](../Spring%20Boot%20내부%20동작/내장%20WAS.md)
- [HTTP Keep-Alive와 커넥션 풀링](../../네트워크/네트워크%20운영/HTTP%20Keep-Alive와%20커넥션%20풀링.md) — 응답 헤더를 받은 뒤 본문을 어디까지 읽어야 다음 요청에 같은 연결을 쓸 수 있을지 확인한다.
- [HTTP 호출 타임아웃과 재시도 예산](HTTP%20호출%20타임아웃과%20재시도%20예산.md)

## 참고 자료

HTTP 클라이언트는 Spring Framework 7.0.9·7.1.0·7.1.1과 Boot 4.1.1·4.2.1을 다룬다. 비동기 호출은 Reactor Netty 1.3.7·1.4.0·1.4.1과 Reactor Core 3.8.7·3.9.0·3.9.1 기준이다.

### 구독과 응답 본문 처리

- [Mono 3.9.1 소스](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java) — `cache()`의 완료·오류 신호 공유와 `block()`이 구독한 뒤 대기하는 순서.
- [MonoJust 3.9.1](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/MonoJust.java) · [BlockingSingleSubscriber 3.9.1](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/BlockingSingleSubscriber.java) — 조립 시 받은 값을 바로 반환하는 경로와 블로킹 대기를 거부하는 스레드 검사.
- [Mono 3.8.7 API](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Mono.html) — retry·timeout 연산자.
- [WebClient Exchange](https://docs.spring.io/spring-framework/reference/web/webflux-webclient/client-exchange.html) — exchangeToMono의 바디 해제.

### Boot의 빌더와 전송 구현

- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes) — 빌더·커스터마이저·테스트의 전환 경로.
- [Boot Calling REST Services](https://docs.spring.io/spring-boot/reference/io/rest-client.html) — 자동 구성된 Builder와 클라이언트 설정.
- Boot 4.2.1의 서버 스타터 [WebFlux](https://github.com/spring-projects/spring-boot/blob/v4.2.1/starter/spring-boot-starter-webflux/build.gradle)·[Web MVC](https://github.com/spring-projects/spring-boot/blob/v4.2.1/starter/spring-boot-starter-webmvc/build.gradle)와 클라이언트 스타터 [RestClient](https://github.com/spring-projects/spring-boot/blob/v4.2.1/starter/spring-boot-starter-restclient/build.gradle)·[WebClient](https://github.com/spring-projects/spring-boot/blob/v4.2.1/starter/spring-boot-starter-webclient/build.gradle) — 각 스타터가 가져오는 모듈.
- [WebClient 자동 구성](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-webclient/src/main/java/org/springframework/boot/webclient/autoconfigure/WebClientAutoConfiguration.java#L43-L54) · [RestClient 자동 구성](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-restclient/src/main/java/org/springframework/boot/restclient/autoconfigure/RestClientAutoConfiguration.java#L77-L82) — Boot 4.2.1의 빌더 빈 조건과 스코프.
- [Boot 4 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — MVC 스타터 명칭 변경.
- [WebClient Builder](https://docs.spring.io/spring-framework/reference/web/webflux-webclient/client-builder.html) — 공유 자원과 타임아웃.
- [DefaultWebClientBuilder 7.1.0 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/DefaultWebClientBuilder.java) — 독립 생성 경로의 클래스패스 기반 커넥터 선택.
- ReactorClientHttpConnector [7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-web/src/main/java/org/springframework/http/client/reactive/ReactorClientHttpConnector.java) · [7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/http/client/reactive/ReactorClientHttpConnector.java) — 기본 초기화의 JVM 프록시 속성 적용과 직접 받은 HttpClient 사용.
- [Reactor Netty 1.3.7 HTTP Client](https://projectreactor.io/docs/netty/1.3.7/reference/http-client.html#timeout-configuration) — 연결·풀·응답 타임아웃.

### 오류 응답과 상태 처리기

- [WebClient.ResponseSpec 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/WebClient.java) — `onStatus`의 빈 오류 신호와 후속 응답 처리.
- DefaultWebClient [7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/DefaultWebClient.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/DefaultWebClient.java) — `exchangeToMono`와 `toBodilessEntity`의 본문 해제 시점.
- [WebClient ResponseSpec 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/reactive/function/client/WebClient.ResponseSpec.html) — `onStatus`의 빈 Mono, `toEntityFlux`의 본문 구독 책임, `toBodilessEntity`.
- [NoOpResponseErrorHandler 7.1.0 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/web/client/NoOpResponseErrorHandler.java#L26-L47) — RestClient의 상태 처리기 선택과 일치 조건이 있는 빈 처리기.
- [RestClient RequestHeadersSpec 7.0.9](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/client/RestClient.RequestHeadersSpec.html) — retrieve 실행 시점과 exchange의 상태 핸들러 미적용.

### RestClient 전환과 변환기 설정

- [REST Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html) — 팩토리 선택과 RestClient 사용법.
- [Spring Framework 7.0 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes#deprecations) — RestTemplate 사용 중단 문서화 시점.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes) — RestTemplate 공식 deprecation·제거 계획, WebClient의 JVM 프록시 설정 적용.
- [RestClient.Builder의 변환기 기본값 변경](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#default-message-converters-in-restclientbuilder) — 독립 빌더의 기본 등록과 Boot 자동 구성의 적용 범위.
- [RestTemplate 7.1.0 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/web/client/RestTemplate.java) — 제거 예정 애너테이션.
- [RestClient 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/web/client/RestClient.html) — RestTemplate 설정을 바탕으로 구성.
