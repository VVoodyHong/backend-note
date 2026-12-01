---
category: Spring/웹 심화
tags: [spring, spring-boot, http-client]
aliases: [HTTP Interface, HttpExchange, HTTP Service Client]
updated: 2026-12-01
---

# HTTP Service Client와 선언형 호출

## 핵심 정의
HTTP Service Client는 Java 인터페이스를 HTTP 요청에 연결하는 Spring 기능이다. 인터페이스의 `@HttpExchange`·`@GetExchange`와 인자 애노테이션은 경로, 메서드, 값을 넣을 위치를 나타낸다. 프록시는 호출 인자를 이 선언에 맞춰 요청으로 바꾼 뒤 `RestClient`나 `WebClient`에 전송을 위임한다.

아래 인터페이스에서 `find(1L)`을 호출하면 요청 경로가 `/items/1`로 정해지고 하위 클라이언트가 전송한다. 타임아웃, 실패 처리, 재시도는 이 실행 경로에서 확인한다. 예시는 Spring Framework 7.0.9와 Spring Boot 4.1.1의 동기 `RestClient` 구성이다.

## 동작 원리 / 구조

### 인터페이스와 클라이언트 프록시

```java
@HttpExchange("/items")
public interface InventoryApi {
    @GetExchange("/{id}")
    ResponseEntity<String> find(@PathVariable("id") long id);
}
```

타입의 공통 경로와 메서드 경로를 합치고 인자로 URI 변수를 확장한다.

```text
호출            inventory.find(1L)
경로 선언       /items + /{id}, id = 1
하위 클라이언트 GET https://inventory.example.com/items/1
```

예를 들어 `/items/1`이 HTTP 200과 `in-stock`을 보내면 `find(1L).getBody()`는 `in-stock`이다. `/items/99`가 404라면 기본 `RestClient` 구성에서는 호출 중 `RestClientResponseException`이 발생한다. 본문은 하위 클라이언트의 메시지 컨버터가 변환한다. Java 타입이 일치한다는 사실만으로 원격 서버의 JSON 필드·미디어 타입·상태 코드 계약이 검증되지는 않는다.

직접 프록시를 만들 때는 실제 클라이언트를 어댑터(Adapter)로 연결한다. Boot에서는 자동 구성된 `RestClient.Builder`를 주입받아 관측·커스터마이징 설정을 이어받는다.

```java
// builder는 Boot가 구성해 주입한 RestClient.Builder다.
RestClient client = builder.baseUrl("https://inventory.example.com").build();
InventoryApi inventory = HttpServiceProxyFactory
    .builderFor(RestClientAdapter.create(client))
    .build()
    .createClient(InventoryApi.class);
```

`RestClientAdapter`는 동기 반환을 지원한다. `WebClientAdapter`는 `Mono`·`Flux` 등 리액티브 반환도 지원하지만 동기 반환 타입을 사용하면 기다리는 경계가 생긴다. 인터페이스로 감쌌다는 이유로 블로킹 호출이 논블로킹으로 바뀌지는 않는다.

### Boot 4.1.1의 그룹 등록

여러 인터페이스의 공통 설정은 HTTP 서비스 그룹(Group)으로 묶을 수 있다. 동기 클라이언트에는 `spring-boot-starter-restclient`를 포함하고 다음처럼 등록한다.

```java
@Configuration(proxyBeanMethods = false)
@ImportHttpServices(group = "inventory", types = InventoryApi.class)
class InventoryClients {
}
```

```yaml
spring:
  http:
    serviceclient:
      inventory:
        base-url: https://inventory.example.com
        connect-timeout: 1s
        read-timeout: 2s
```

이 방식은 프록시를 빈으로 등록하므로 같은 인터페이스를 수동 `@Bean`으로 중복 등록하지 않는다. 그룹을 지정하지 않으면 이름은 `default`다. 그룹에 지정한 연결·읽기 타임아웃은 `spring.http.clients`의 같은 항목보다 우선한다. 같은 호스트라도 인증·제한이 다르면 그룹을 나눌 수 있으며, 연결 풀의 실제 공유·격리는 하위 요청 팩토리 설정을 확인한다. 호출 전체 데드라인은 별도로 정한다.

## 실무 관점

- **오류 계약** — `RestClientAdapter`와 `WebClientAdapter`는 둘 다 하위 클라이언트의 `retrieve()` 상태 처리를 적용한다. `ResponseEntity<T>`나 `ResponseEntity<Void>`의 4xx·5xx도 기본적으로 예외다. 동기 어댑터의 `RestClientResponseException` 계열과 리액티브 어댑터의 `WebClientResponseException` 계열을 구분해 실제 프록시 호출에서 매핑을 확인한다.
- **클라이언트별 경계**: 인증 헤더·TLS·연결/읽기 제한·관측은 하위 클라이언트와 그룹 구성의 책임이다. 인터페이스마다 호출 계약을 복사하기보다 같은 원격 시스템의 공통 정책을 묶는다.
- **동적 주소** — Framework 7.0.9·7.1.0에서 메서드의 `URI` 인자는 `@HttpExchange`에 선언한 URL을 요청별로 대체한다. `DefaultUriBuilderFactory`를 인자로 넘기면 상대 경로 템플릿을 새 기본 주소에서 확장한다. 애너테이션에 절대 URL을 선언했다면 그 URL에서 경로 변수를 확장한다. 지역별 호스트는 서버가 관리하는 허용 대상 중에서 선택하고, 경로 변수는 `@PathVariable`에 전달한다.
- **재시도**: 상태 코드·예외뿐 아니라 요청 본문 재전송 가능성·멱등성·남은 시간 예산을 확인한다. 관련 원리는 [[HTTP 호출 타임아웃과 재시도 예산]]에 둔다.
- **계약 테스트**: 실제 HTTP 경로·쿼리·헤더·미디어 타입과 정상/오류 본문을 검사한다. 인터페이스를 Mockito로 대체한 서비스 테스트만으로 직렬화·상태 매핑을 검증할 수 없다.

## 심화 Q&A

### Q. 같은 인터페이스를 서버 컨트롤러와 클라이언트가 공유하면 호환성이 자동 보장되는가?
A. `@Controller`가 HTTP 인터페이스를 구현하는 구성은 가능하다. 다만 서버·클라이언트의 배포 시점과 직렬화 설정이 다를 수 있어 공통 Java 타입만으로 실행 중 계약까지 보장되지는 않는다. API 변경의 하위 호환성과 실제 HTTP 응답을 별도로 검증한다.

### Q. 반환 타입을 `ResponseEntity<String>`으로 바꿨는데 왜 404 예외가 계속 발생하는가?
A. 요청을 수행한 어댑터가 먼저 404를 기본 예외로 처리하면 선언한 반환 타입까지 응답이 도달하지 않는다. 404를 도메인의 ‘조회 결과 없음’으로 받을 때는 `defaultStatusHandler`에서 **404만** 선택한다.

- `RestClient`의 핸들러는 예외를 던지지 않고 반환한다.
- `WebClient`의 핸들러는 `Mono.empty()`를 반환한다.

두 경우 모두 원래 404 상태와 본문을 `ResponseEntity`로 읽을 수 있었다(Framework 7.0.9·7.1.0). 같은 설정에서 다른 오류는 기존 상태 처리기를 거친다.

`RestClient`의 상태 핸들러가 버퍼링 없이 본문 스트림을 읽으면 이후 반환값 변환에서 본문이 비어 있을 수 있다. 핸들러와 호출자 양쪽에서 본문이 필요하면 해당 요청에 `bufferContent(...)`를 적용할 수 있다.

### Q. `WebClientAdapter`로 바꾸기만 하면 기존 동기 인터페이스도 이벤트 루프에서 안전한가?
A. `WebClientAdapter`를 사용해도 동기 값을 반환하는 인터페이스 메서드는 내부에서 결과를 기다릴 수 있다. 리액티브 호출 경계에서는 `Mono`·`Flux` 반환값을 상위 흐름에 연결하고 타임아웃·취소·컨텍스트 전파를 함께 검증한다.

### Q. 서비스 그룹 하나가 곧 장애 격리 단위인가?
A. 그룹은 클라이언트 구성과 프록시 생성 단위다. 필요한 장애 격리는 연결 풀·동시 호출 제한·대기열·타임아웃 같은 실제 자원 정책으로 확인한다. 이름만 나눠 같은 하위 자원에 무제한 요청을 보내면 격리 효과를 얻을 수 없다.

## 관련 개념

- [WebClient와 RestTemplate](WebClient와%20RestTemplate.md)
- [HTTP 호출 타임아웃과 재시도 예산](HTTP%20호출%20타임아웃과%20재시도%20예산.md)
- [Micrometer와 분산 트레이싱 연동](../캐시와%20관측성/Micrometer와%20분산%20트레이싱%20연동.md)
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md)
- [Bulkhead 패턴](../../시스템%20설계/안정성%20패턴/Bulkhead%20패턴.md)

## 참고 자료

- [HTTP Service Clients — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/integration/rest-clients.adoc) — 어댑터·반환 타입·서비스 그룹 및 기본·사용자 상태 처리.
- [Calling REST Services — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/io/rest-client.adoc) — @ImportHttpServices와 spring.http.serviceclient 설정.
- [HttpExchange 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/service/annotation/HttpExchange.html) — `URI` 전체 주소 대체와 `UriBuilderFactory` 인자.
- [DefaultUriBuilderFactory 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/util/DefaultUriBuilderFactory.java) — 대상 호스트가 없는 URI 템플릿에 기본 주소 적용.
- [RestClientAdapter 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/client/support/RestClientAdapter.java) — 본문 유무와 관계없이 `retrieve()` 사용.
- [WebClientAdapter 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/support/WebClientAdapter.java) — 리액티브 반환에 적용하는 `retrieve()` 상태 처리.
- [RestClient 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/client/RestClient.java) — 응답 버퍼링과 상태 처리기 구성.
- [ImportHttpServices 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/service/registry/ImportHttpServices.html) — 타입·패키지 선택과 그룹 등록.
