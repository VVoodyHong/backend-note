---
category: Spring/웹 심화
tags: [spring, spring-boot, http-client]
aliases: [HTTP Interface, HttpExchange, HTTP Service Client]
updated: 2026-12-20
---

# HTTP Service Client와 선언형 호출

## 핵심 정의
HTTP Service Client는 Java 인터페이스를 HTTP 요청에 연결하는 Spring 기능이다. 인터페이스의 `@HttpExchange`·`@GetExchange`와 인자 애노테이션은 경로, 메서드, 값을 넣을 위치를 나타낸다. 프록시는 선언과 호출 인자로 요청 값을 구성하고 `RestClient`나 `WebClient`에 전송을 위임한다.

Spring Framework 7.1.1·Boot 4.2.1의 동기 호출 예제에서 `find(1L)`은 `RestClient`를 통해 `GET /items/1`을 보낸다. [[#모의 서버가 받는 요청과 실제 서버가 받는 요청|같은 메서드를 호출해도 요청이 도착하는 곳]]은 프록시에 연결한 클라이언트에 따라 달라진다.

## 동작 원리 / 구조

### 인터페이스와 클라이언트 프록시

```java
@HttpExchange("/items")
public interface InventoryApi {
    @GetExchange("/{id}")
    ResponseEntity<String> find(@PathVariable("id") long id);
}
```

프록시는 타입과 메서드의 경로를 합친 URI 템플릿과 `@PathVariable`로 받은 변수 값을 어댑터에 함께 넘긴다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 24
---
flowchart TD
    accTitle: 재고 API의 기본 HTTP 호출 경로
    accDescr: inventory.find(1L)을 호출하면 HttpServiceProxyFactory가 만든 프록시가 경로 템플릿과 URI 변수 값을 어댑터에 넘긴다. URI가 확장된 뒤 RestClient는 요청 팩토리로 실행할 요청을 만들고 WebClient는 커넥터에 전송을 맡긴다. 응답 상태 처리와 본문 변환은 하위 클라이언트가 맡는다.
    A["inventory.find(1L)"] --> P["프록시가 요청 값 구성<br/>GET /items/{id}, id = 1"]
    P --> S["RestClient<br/>어댑터"]
    P --> W["WebClient<br/>어댑터"]
    S -->|요청 팩토리| H["GET /items/1<br/>HTTP 응답"]
    W -->|커넥터| H
    H --> C["상태 처리·본문 변환"]
```

아래 동기 구성의 기본 주소는 `https://inventory.example.com`이다. `/items/1`이 200과 `in-stock`을 보내면 `RestClient`가 본문을 변환하고 `find(1L).getBody()`는 `in-stock`을 반환한다. `/items/99`가 404를 보내면 기본 상태 처리기가 `RestClientResponseException`을 던진다.

직접 프록시를 만들 때는 실제 클라이언트를 어댑터(Adapter)로 연결한다. Boot에서는 자동 구성된 `RestClient.Builder`를 주입받아 관측·커스터마이징 설정을 이어받는다.

```java
// builder는 Boot가 구성해 주입한 RestClient.Builder다.
RestClient client = builder.baseUrl("https://inventory.example.com").build();
InventoryApi inventory = HttpServiceProxyFactory
    .builderFor(RestClientAdapter.create(client))
    .build()
    .createClient(InventoryApi.class);
```

[[WebClient와 RestTemplate#동작 원리 / 구조|동기 호출과 리액티브 구독]] 중 언제 서버에 요청이 도착하는지 살펴보자. `RestClientAdapter`는 동기 반환을 지원한다. `WebClientAdapter`는 `Mono`·`Flux` 등 리액티브 반환도 지원하지만 동기 반환 타입을 사용하면 기다리는 경계가 생긴다. 인터페이스로 감쌌다는 이유로 블로킹 호출이 논블로킹으로 바뀌지는 않는다.

### 같은 태그가 URL이나 폼 본문에 들어가는 조건

`RestClientAdapter`로 만든 재고 검색 프록시에서 `POST /items/search`를 호출했다. 메서드의 `@RequestParam("tag")`는 `List<String>`이며 두 요청에 `new`와 `sale`을 넘겼다. Framework 7.0.9·7.1.0에서 `@PostExchange`의 `contentType` 선언만 바꾸자 `tag=new&tag=sale`이 들어가는 위치가 달라졌다.

| 타입 선언 | 태그가 전송된 위치 |
|---|---|
| 미지정 | URL 쿼리 · 본문은 비어 있음 |
| 폼 타입 | 요청 본문 · URL 쿼리 없음 |

폼 타입은 `application/x-www-form-urlencoded`다. 이 타입을 지정하면 프록시가 파라미터를 본문 데이터로 모으고 하위 클라이언트가 폼 형식으로 인코딩한다.

#### 태그의 더하기 기호를 미리 인코딩해야 할까?

Framework 7.1.1의 기본 `RestClientAdapter`에 태그 하나를 넘겼다. 로컬 HTTP 서버에서 쿼리와 폼의 원문을 기록하고, 같은 요청을 Boot 4.2.1의 내장 Tomcat에서도 받아 봤다. 표에는 `tag=` 뒤의 값만 적었다.

| 입력 | 쿼리 | 폼 | MVC가 받은 값 |
|---|---|---|---|
| `A+B` | `A%2BB` | `A%2BB` | `A+B` |
| `A B` | `A%20B` | `A+B` | `A B` |
| `A%2BB` | `A%252BB` | `A%252BB` | `A%2BB` |

더하기 기호가 태그의 일부라면 첫 행처럼 원래 값을 넘긴다. 미리 인코딩하면 퍼센트 기호까지 다시 인코딩된다. 값에 쉼표가 있으면 디코딩 뒤 [[DispatcherServlet 요청 처리 흐름#태그 값 하나와 반복 파라미터의 바인딩|목록으로 변환하는 단계]]도 확인한다. 두 전송 방식 모두 태그 하나 `A,B`를 보냈을 때 MVC의 `List<String>`에는 값이 두 개 들어갔다.

### Boot에서 서비스 그룹 등록하기

여러 인터페이스의 공통 설정은 HTTP 서비스 그룹(Group)으로 묶을 수 있다. 동기 클라이언트에는 `spring-boot-starter-restclient`를 포함하고 다음처럼 등록한다.

```java
@Configuration(proxyBeanMethods = false)
@ImportHttpServices(group = "inventory", types = InventoryApi.class)
class InventoryClients {
}
```

Boot 4.2.1에서 같은 `InventoryApi`를 두 경로로 호출한다. `demo.base-url`은 로컬 테스트 서버의 주소다. 수동 프록시를 만들 때는 앞의 `builder.baseUrl(...)`에 이 주소만 넣고 빈으로 등록하지 않는다. 주입받는 프록시에는 `inventory` 그룹 설정이 적용된다.

```yaml
spring:
  http:
    clients:
      read-timeout: 2s
    serviceclient:
      inventory:
        base-url: ${demo.base-url}/kr
        read-timeout: 200ms
        default-header:
          X-Warehouse: SEOUL
```

`find(1L)`을 한 번씩 호출했다. 서버가 바로 응답하면 두 호출 모두 200과 `in-stock`을 받았다. 다음은 서버가 받은 요청과, 같은 요청에서 응답 헤더 전송을 650ms 늦춘 결과다.

| 프록시 | 경로 | 창고 헤더 | 지연 시 결과 |
|---|---|---|---|
| 수동 | `/items/1` | 없음 | 200 |
| 그룹 | `/kr/items/1` | `SEOUL` | 시간 초과 |

그룹은 전역 2초보다 짧은 200ms를 썼다. 서버에는 요청이 도착했지만 호출자는 `ResourceAccessException`을 받았다. 같은 동기식 `RestClient`라도 [[WebClient와 RestTemplate#클래스는 있는데 빌더를 주입받지 못할 때|스타터 조합]]에 따라 Boot가 고른 HTTP 클라이언트가 달라졌다.

- `spring-boot-starter-webmvc`와 `spring-boot-starter-restclient`를 쓰면 JDK 클라이언트의 `HttpTimeoutException`이 원인이었다.
- 여기에 `spring-boot-starter-webclient`를 추가하면 Reactor Netty의 `ReadTimeoutException`이 원인이었다. 그룹의 제한 시간과 서버가 받은 요청은 같았다.

같은 그룹에서 메서드 인자로 `@RequestHeader("X-Warehouse") String warehouse`를 추가하고 `BUSAN`을 넘기면 해당 요청에는 `BUSAN` 하나만 실렸다. 그룹의 기본 헤더는 호출자가 값을 지정하지 않을 때 쓰인다.

## 실무 관점

### 그룹과 호출별 설정 나누기

그룹 이름을 생략하면 `default`다. 같은 원격 시스템의 인증·TLS·연결과 읽기 제한·관측 설정을 묶는다. 장애 격리가 필요하면 하위 요청 팩토리가 연결 풀까지 나누는지 확인한다.

- **오류 계약** — 두 어댑터 모두 하위 클라이언트의 `retrieve()`로 상태를 처리한다. `ResponseEntity<Void>`로 받아도 4xx·5xx는 기본적으로 예외다. `RestClientAdapter`는 `RestClientResponseException` 계열, `WebClientAdapter`는 `WebClientResponseException` 계열을 확인한다.
- **재시도** — 요청 본문을 다시 보낼 수 있는지, 작업이 멱등한지, [[HTTP 호출 타임아웃과 재시도 예산#연산자 순서와 예산|전체 시간에서 다음 시도에 쓸 시간이 얼마나 남았는지]] 확인한다.

### 지역별 기본 주소를 바꿀 때

`URI` 인자는 요청 URL 전체를, `UriBuilderFactory` 인자는 경로 템플릿을 확장할 팩토리를 바꾼다. 지역별 호스트는 서버가 관리하는 허용 대상에서 고른다.

Framework 7.1.1에서 기본 주소를 `base`로 둔 프록시를 사용했다. 위 `find`와 같은 경로에 `id=1`을 넘기고 추가 인자만 바꿨다.

| 추가 인자 | 서버가 받은 경로 |
|---|---|
| 없음 | `/items/1` |
| 전체 `URI`의 경로가 `/kr/status` | `/kr/status` |
| 팩토리의 기본 주소가 `base + "/kr"` | `/kr/items/1` |

마지막 행은 `new DefaultUriBuilderFactory(base + "/kr")`를 넘겼다. 상대 경로 템플릿이어서 기본 주소 뒤에 `/items/1`이 붙었다. 애노테이션에 절대 URL을 적었다면 그 URL에서 경로 변수를 확장한다.

### 모의 서버가 받는 요청과 실제 서버가 받는 요청

같은 `InventoryApi.find(1L)`로 Spring Framework 7.1.0에서 확인했다. 모의 서버에는 `GET /items/1`의 응답으로 `mock-stock`을, 로컬 HTTP 서버에는 `live-stock`을 설정했다.

| 클라이언트를 만든 시점 | 받은 본문 | 호출당 실제 요청 |
|---|---|---:|
| 빌더를 모의 서버에 연결하기 전 | `live-stock` | 1 |
| 빌더를 모의 서버에 연결한 뒤 | `mock-stock` | 0 |

`MockRestServiceServer`를 만들 때 `bindTo(builder)`로 연결하고 `build()`를 호출하면 빌더의 요청 팩토리가 바뀐다. 해당 빌더에서 그 뒤에 만든 클라이언트로 프록시를 구성하면 경로와 HTTP 메서드를 모의 서버에서 검증할 수 있다. 이미 만들어 둔 클라이언트는 원래 요청 팩토리를 사용한다.

인터페이스를 Mockito로 대체하면 실제 경로·쿼리·헤더·본문 변환·상태 매핑을 거치지 않는다. 소켓과 서버의 파라미터 해석까지 검사할 때는 테스트 서버에 실제 HTTP 요청을 보낸다.

## 심화 Q&A

### Q. 서버와 클라이언트가 같은 인터페이스를 쓰면 호환될까?
`@Controller`가 같은 인터페이스를 구현해도 배포된 버전이나 직렬화 설정이 다르면 요청과 응답의 형식이 어긋날 수 있다. API 변경의 하위 호환성과 실제 HTTP 응답을 별도로 검증한다.

기본값을 확인하려면 요청 JSON에 필드가 실제로 들어갔는지와 생략했을 때 서버가 무엇을 반환했는지 함께 본다. [[OpenAPI와 Swagger 문서화#문서에 적힌 기본값은 요청에서 언제 채워질까?|주문 미리보기의 pageSize 비교]]에서는 문서가 같은 두 서버에 `{}`를 보냈을 때 응답이 달랐다.

### Q. `ResponseEntity<String>`을 반환해도 왜 404가 예외가 될까?
요청을 수행한 어댑터가 먼저 404를 기본 예외로 처리하면 선언한 반환 타입까지 응답이 도달하지 않는다. 404를 도메인의 ‘조회 결과 없음’으로 받을 때는 `defaultStatusHandler`에서 **404만** 선택한다.

예를 들어 테스트 서버의 기본 주소가 `base`일 때 다음처럼 구성한다. 앞의 `InventoryApi` 프록시를 만들 때 `RestClientAdapter.create(rest)` 또는 `WebClientAdapter.create(web)`을 사용한다.

```java
var rest = RestClient.builder().baseUrl(base)
    .defaultStatusHandler(code -> code.value() == 404,
                          (request, response) -> {})
    .build();

var web = WebClient.builder().baseUrl(base)
    .defaultStatusHandler(code -> code.value() == 404,
                          response -> Mono.empty())
    .build();
```

두 경우 모두 `find(99L)`이 원래의 상태 404와 본문 `missing`을 담은 `ResponseEntity`를 반환했다. 같은 서버에서 500을 반환하자 두 프록시 모두 예외를 던졌다. Framework 7.1.1에서 동기 반환을 기다릴 수 있는 테스트 스레드로 호출했다.

`RestClient`의 상태 핸들러가 버퍼링 없이 본문 스트림을 읽으면 이후 반환값 변환에서 본문이 비어 있을 수 있다. 핸들러와 호출자 양쪽에서 본문이 필요하면 해당 요청에 `bufferContent(...)`를 적용할 수 있다.

### Q. 반환 타입을 `Optional<String>`으로 바꾸면 404가 빈 결과가 될까?

기본 상태 처리에서는 404가 예외로 전달된다. Framework 7.1.1에서 `InventoryApi.find`의 반환 타입을 `Optional<String>`으로 바꿨다. 같은 로컬 서버에 기본 `RestClient`와 404를 통과시키는 클라이언트를 연결했다.

| 응답 | 기본 처리 | 404 통과 |
|---|---|---|
| 200 · `in-stock` | 값 있음 | 값 있음 |
| 204 · 본문 없음 | 빈 결과 | 빈 결과 |
| 404 · `missing` | 예외 | 값 있음 |

마지막 칸의 값은 문자열 `missing`이다. 프록시는 상태 처리가 끝난 뒤 본문 변환 결과를 `Optional`로 감싼다. 404를 재고 없음으로 해석하려면 상태를 보고 그 의미를 결정해야 한다.

### Q. `WebClientAdapter`로 바꾸면 동기 메서드도 기다리지 않을까?
`WebClientAdapter`를 사용해도 동기 값을 반환하는 인터페이스 메서드는 내부에서 결과를 기다릴 수 있다. 리액티브 호출 경계에서는 `Mono`·`Flux` 반환값을 상위 흐름에 연결하고 타임아웃·취소·컨텍스트 전파를 함께 검증한다.

### Q. 서비스 그룹 하나가 곧 장애 격리 단위인가?
그룹을 나눠도 연결 풀을 공유하면 한쪽 호출이 연결을 모두 차지해 다른 그룹도 기다릴 수 있다. 그룹은 클라이언트 구성과 프록시 생성 단위다. 실제 격리 범위는 연결 풀·동시 호출 제한·대기열·타임아웃을 어디에 적용했는지 보고 판단한다.

## 관련 개념

- [WebClient와 RestTemplate](WebClient와%20RestTemplate.md) — 상태 처리기와 본문 변환기의 실행 순서를 비교한다.
- [HTTP 호출 타임아웃과 재시도 예산](HTTP%20호출%20타임아웃과%20재시도%20예산.md)
- [Micrometer와 분산 트레이싱 연동](../캐시와%20관측성/Micrometer와%20분산%20트레이싱%20연동.md)
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md)
- [Bulkhead 패턴](../../시스템%20설계/안정성%20패턴/Bulkhead%20패턴.md) — 클라이언트 그룹을 나눠도 연결 풀이 같다면 동시에 실행할 요청 수와 대기열을 어디서 제한할지 살펴본다.

## 참고 자료

### 프록시와 요청 주소·본문 구성

- [HTTP Service Clients — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/integration/rest-clients.adoc) — 어댑터·반환 타입·서비스 그룹 및 기본·사용자 상태 처리.
- [HttpExchange 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/service/annotation/HttpExchange.html) — `URI` 전체 주소 대체와 `UriBuilderFactory` 인자.
- [DefaultUriBuilderFactory 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/util/DefaultUriBuilderFactory.java) — 대상 호스트가 없는 URI 템플릿에 기본 주소 적용.
- [HttpRequestValues 7.1.0](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/web/service/invoker/HttpRequestValues.java#L542-L559) — 요청 파라미터의 폼 본문과 URL 쿼리 분기.
- [Spring URI 인코딩](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-uri-building.html) · [Java 25 URLEncoder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URLEncoder.html) — URI 변수와 폼 값에서 더하기 기호와 공백 처리.

### 그룹 등록과 기본 헤더

- [ImportHttpServices 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/service/registry/ImportHttpServices.html) — 타입·패키지 선택과 그룹 등록.
- [Boot 4.2.1 요청 팩토리 선택](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-http-client/src/main/java/org/springframework/boot/http/client/ClientHttpRequestFactoryBuilder.java#L208-L221) — 사용 가능한 HTTP 클라이언트를 확인하는 순서.
- [Calling REST Services](https://docs.spring.io/spring-boot/reference/io/rest-client.html) · [Boot 4.2.1의 그룹 설정](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-restclient/src/main/java/org/springframework/boot/restclient/autoconfigure/service/PropertiesRestClientHttpServiceGroupConfigurer.java#L61-L92) — `@ImportHttpServices` 등록과 그룹별 기본 주소·헤더·요청 팩토리 적용.
- [DefaultRestClient 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/client/DefaultRestClient.java#L655-L673) — 요청에 직접 지정한 헤더와 기본 헤더의 병합 순서.

### 어댑터별 응답 처리와 테스트

- [RestClientAdapter 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/client/support/RestClientAdapter.java) — URI 설정과 `retrieve()` 상태 처리.
- [WebClientAdapter 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/support/WebClientAdapter.java) — URI 설정과 리액티브 반환의 `retrieve()` 상태 처리.
- [HttpServiceMethod 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/service/invoker/HttpServiceMethod.java#L405-L445) — 동기 어댑터의 응답을 받은 뒤 `Optional`로 변환하는 순서.
- [RestClient 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/client/RestClient.java) · [WebClient 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/WebClient.java) — 빌더에서 `defaultStatusHandler()`로 상태별 응답 처리를 지정하는 방법.
- [RestClient 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/client/RestClient.java) — 응답 버퍼링과 상태 처리기 구성.
- [클라이언트 HTTP 테스트](https://docs.spring.io/spring-framework/reference/testing/spring-mvc-test-client.html) — 실제 HTTP 서버와 모의 요청 팩토리가 검증하는 범위.
