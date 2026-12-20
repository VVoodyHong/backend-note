---
category: "시스템 설계/API 설계 원칙"
tags: ["system-design", "api-design", "versioning", "rest", "spring"]
aliases: ["API Versioning"]
updated: 2026-12-20
---

# API 버저닝 전략

## 핵심 정의
API 버저닝(API versioning)은 요청·응답의 형식과 의미를 버전별로 정해, 구버전 앱과 새 앱을 함께 지원하는 방법이다. 주문 42를 조회할 때 v1 앱은 주문 번호만, v2 앱은 번호와 상태를 받는다. 서버는 앱이 어느 계약을 선택했는지 판단하고 그 버전을 언제까지 제공할지 알려야 한다.

## 동작 원리 / 구조

### 버저닝 방식 비교

| 위치 | 요청 예시 | 먼저 확인할 조건 |
|---|---|---|
| 경로 | `/api/v2/orders/42` | 버전별 URI |
| 쿼리 | `/orders/42?version=2` | `version`을 포함한 캐시 키 |
| 헤더 | `API-Version: 2` | 누락 시 기본 버전 또는 오류 |
| 미디어 타입 | `Accept`에 v2 타입 지정 | 클라이언트가 선택할 지원 타입 |

표의 네 줄은 모두 같은 주문 42를 조회하는 설계안이다. 먼저 경로로 구분하고, 다음에는 `GET /orders/42`에서 `Accept`만 바꿔 본다. [[#앱이 Accept를 생략하면 어느 버전이 올까?|앱이 헤더를 보내지 않으면]] 두 버전이 모두 후보가 될 수 있다.

### Spring MVC에서의 구현 예시

URI가 버전을 결정하는 예다. 각 컨트롤러를 클래스 이름에 맞는 파일에 두고 Spring MVC의 컴포넌트 스캔에 포함한다. `GET /api/v2/orders/42`는 요청에서 받은 ID와 고정된 상태를 담은 `{"id":42,"status":"PENDING"}`을 반환한다.

```java
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v2/orders")
public class OrderV2Controller {
    record OrderResponse(long id, String status) {}

    @GetMapping("/{id}")
    public OrderResponse getOrder(@PathVariable("id") long id) {
        return new OrderResponse(id, "PENDING");
    }
}
```

두 번째 컨트롤러는 v1과 v2가 `/orders/{id}`를 공유한다. Spring MVC는 요청의 `Accept`와 매핑의 `produces`를 대조해 처리기를 고른다. 아래 예제는 응답에 `Vary: Accept`를 추가해 공유 캐시도 같은 기준으로 두 표현을 구별하게 한다.

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
public class OrderMediaTypeController {
    record OrderV1Response(long id) {}
    record OrderV2Response(long id, String status) {}

    @GetMapping(value = "/orders/{id}",
            produces = "application/vnd.myapi.v1+json")
    public ResponseEntity<OrderV1Response> getOrderV1(
            @PathVariable("id") long id) {
        return ResponseEntity.ok().varyBy("Accept")
                .body(new OrderV1Response(id));
    }

    @GetMapping(value = "/orders/{id}",
            produces = "application/vnd.myapi.v2+json")
    public ResponseEntity<OrderV2Response> getOrderV2(
            @PathVariable("id") long id) {
        return ResponseEntity.ok().varyBy("Accept")
                .body(new OrderV2Response(id, "PENDING"));
    }
}
```

#### 앱이 Accept를 생략하면 어느 버전이 올까?

Spring MVC 7.1.1의 MockMvc에 위 컨트롤러를 등록하고 `GET /orders/42`의 `Accept`만 바꿨다. 표의 v1·v2·v3는 각각 `application/vnd.myapi.v1+json`처럼 버전을 넣은 전체 미디어 타입을 뜻한다.

| 앱이 보낸 `Accept` | HTTP 응답 |
|---|---|
| v1 | 200 · ID만 반환 |
| v2 | 200 · ID와 상태 반환 |
| v3만 지정 | 406 · 지원하는 버전이 없음 |
| `application/json`만 지정 | 406 · 두 `+json` 타입과 일치하지 않음 |
| 생략 또는 `*/*` | 200 · v1 응답 |

v1은 `{"id":42}`, v2는 `{"id":42,"status":"PENDING"}`을 반환했다. 마지막 행에서는 두 메서드 모두 후보가 된다. 이 예처럼 다른 조건과 미디어 타입의 구체성이 같으면 Spring MVC는 하위 타입 문자열까지 비교한다. 두 미디어 타입의 버전을 **v9와 v10**으로 바꿔 같은 요청을 보내니 **v10**이 선택됐다. 문자열에서 `1`이 `9`보다 앞서기 때문이다.

버전 생략 시 특정 응답을 약속했다면 기본 타입을 명시한다. `@EnableWebMvc`를 쓰는 예제 앱에서 `WebMvcConfigurer.configureContentNegotiation`에 v2를 기본 타입으로 지정했다.

```java
configurer.defaultContentType(
    MediaType.parseMediaType("application/vnd.myapi.v2+json"));
```

이제 `Accept`를 생략하거나 `*/*`로 보낼 때 모두 v2가 왔다. v1을 명시한 앱은 계속 v1을 받았다.

**같은 406이라도 어느 단계에서 실패했을까?** [[MockMvc#두 가지 구성 방식|MockMvc의 구성]]을 바꾸고 `MvcResult.getHandler()`로 처리기를 확인했다. 웹 컨텍스트는 위 설정을 쓰는 `webAppContextSetup`이다. 단독 구성은 `standaloneSetup`에 `setContentNegotiationManager`로 v2 기본값을 지정했다.

| 구성과 앱의 요청 | 선택한 처리기 | 응답 |
|---|---|---|
| 웹 컨텍스트 · v3만 요청 | 없음 | 406 |
| 단독 · `Accept` 생략 | v1 | 406 |
| 단독에서 매핑에도 v2 기본값 적용 · `Accept` 생략 | v2 | 200 |

첫째 행은 **처리기 선택**에서 실패했다. 둘째 행에서는 Spring MVC 7.1.1의 기본 매핑이 v1을 골랐지만 **응답 작성** 단계에서 v2가 필요했다. 셋째 행처럼 두 단계의 협상 설정을 맞추면 v2 응답이 온다.

#### 경로는 v2인데 Accept가 v1이면?

`GET /api/v2/orders/42`는 첫 컨트롤러가 처리한다. 위의 v2 기본 타입을 유지한 Spring MVC 7.1.1에서 이 메서드의 `produces`만 바꿨다. 표의 v1·v2는 **응답의 미디어 타입**을 가리킨다.

| 경로 매핑의 `produces` | v1만 요청 | `Accept` 생략 |
|---|---|---|
| 지정 안 함 | 200 · v1 | 200 · v2 |
| `application/json` | 406 | 406 |
| `application/json`과 v2 | 406 | 200 · v2 |

첫 행에서 v1을 요청하면 **응답 헤더는 v1인데** 본문에는 v2의 `status`가 있다. 경로가 선택한 객체를 기본 Jackson 변환기가 `application/*+json`으로 쓸 수 있기 때문이다. 둘째 행에서는 `Accept`를 생략해도 전역 기본 타입 v2가 적용돼 `application/json`과 맞지 않았다.

경로로 버전을 선택해도 허용할 응답 타입을 명시한다. 셋째 행처럼 한 URL에서 여러 타입을 반환하면 `Vary: Accept`로 캐시에도 알린다. 오류도 JSON으로 읽는 앱이라면 [[에러 응답 표준화#Accept는 처리기 선택과 오류 형식에 모두 쓰인다|성공 형식과 문제 JSON을 함께 요청한 경우]]를 확인한다.

### 버전을 지원해도 해당 경로가 400을 줄 수 있다

Spring MVC의 `configureApiVersioning`에서 `useRequestHeader("API-Version")`을 설정하면 같은 경로에 버전별 메서드를 둘 수 있다. 고정 버전은 그 버전만, 기준 버전(`+`)은 이후 지원 버전까지 처리할 수 있다. 위의 `produces`는 미디어 타입을 고르는 별도 조건이다.

`GET /api/orders/42`에 기준 매핑 `2+`와 고정 매핑 `2.2`를 두고 2.1·2.2·2.3을 지원 목록에 추가했다. Spring Framework 7.0.9·7.1.0·7.1.1에서 요청의 버전 헤더만 바꾼 결과다.

| `API-Version` | 어떤 매핑을 선택하는가? |
|---|---|
| `2.1` | `2+`가 처리한다. 200 |
| `2.2` | 더 최근에 도입된 고정 매핑 `2.2`가 처리한다. 200 |
| `2.3` | 최신 후보 `2.2`는 고정 매핑이다. 이전 `2+`로 돌아가지 않아 400 |
| `3` | 지원 목록에 없는 버전이므로 매핑 선택 전에 400 |

**같은 400이라도 실패한 지점이 다르다.** Spring MVC 7.1.1의 MockMvc에서 2.3을 요청하면 `NotAcceptableApiVersionException`, 3을 요청하면 `InvalidApiVersionException`이 남았다.

지원 목록은 그대로 두고 고정 매핑 `2.2`만 `2.2+`로 바꿨다. 이제 2.3은 이 메서드가 처리해 200이 됐다. 3은 여전히 지원 목록에 없어 400이다.

### 같은 URL의 v1과 v2를 캐시에서 구분하기

두 앱이 같은 공개 주문 상태 코드 목록 `GET /order-statuses`를 읽고 `API-Version` 헤더로 버전을 고른다. NGINX 1.30.8의 빈 프록시 캐시에서 버전을 **1 → 2 → 2** 순서로 요청했다. 오리진은 60초간 공유 캐시에 저장해도 되는 응답을 보낸다.

| 오리진의 응답 헤더 | 첫 번째 v2 요청 | 두 번째 v2 요청 |
|---|---|---|
| `Vary` 없음 | 캐시에서 v1 반환 | 다시 v1 반환 |
| `Vary: API-Version` | 오리진에서 v2를 받아 저장 | 캐시에서 v2 반환 |

첫 행에서는 v2를 요청했어도 오리진에 v2 요청이 한 번도 도착하지 않았다. HTTP 캐시에는 `Vary: API-Version`을 보내고, `Accept`로 표현을 고르면 `Vary: Accept`를 보낸다. CloudFront에서는 [[CDN 동작 원리#오리진 전달 정책과 캐시 키를 따로 검토한다|오리진에 전달하는 값과 캐시 키]]를 따로 설정할 수 있다. 버전 헤더나 쿼리가 **캐시 키에도 포함되는지** 확인한다.

### 기존 앱이 같은 요청으로 같은 결과를 얻는가?

기존 요청을 새 서버에 보내고 구버전 앱이 **같은 의미로 읽는지** 본다. 필수 파라미터, 응답 필드의 이름과 타입, 정렬 순서, 오류 코드의 의미를 확인한다. 필드 구조가 같아도 [[#필드 추가와 응답 값의 확장을 같은 호환성으로 보지 않는다|상태 값이 늘면 읽기에 실패]]하거나 [[#목록 응답 모양이 같아도 기존 앱이 깨질 수 있다|기본 페이지 크기 때문에 주문 53건이 빠질 수 있다]].

### 폐기(deprecation) 프로세스

```mermaid
graph LR
    accTitle: 주문 API v1 종료와 v2 전환 기간
    accDescr: v2를 출시한 뒤 v1을 병행한다. 권고와 종료 일정을 알리고 v1 요청량을 확인한 뒤 종료한다.
    A["v1 운영"] --> B["v2 출시 · v1 병행<br/>종료 일정 안내"]
    B --> C["v1 호출량 확인"]
    C --> D["v1 종료"]
```

`Deprecation`은 이 API가 2026년 9월 8일 00:00 UTC부터 사용 중단 권고 대상임을 알린다. `Sunset`은 12월 31일의 지정 시각 이후 이 URI가 응답을 멈출 수 있음을 알린다. 그 사이에도 기존 주문 응답을 제공할 수 있다.

```http
Deprecation: @1788825600
Sunset: Thu, 31 Dec 2026 23:59:59 GMT
Link: </docs/v2>; rel="deprecation"
```

이 예에서 `/docs/v2`는 같은 오리진에 있는 전환 안내 문서다. `Link`는 기존 호출자를 그 문서로 안내한다.

#### 오리진이 종료된 뒤에도 캐시 응답이 남을 수 있다

`Sunset`은 리소스 종료 안내다. HTTP 캐시는 응답의 `Cache-Control`과 나이로 사본의 신선도를 판단한다. NGINX 1.30.8 테스트에서는 두 경로의 `Sunset`을 같은 시각으로 정하고 종료 약 4초 전에 각 경로의 v1 응답을 저장했다. 응답의 캐시 유효 시간만 다르게 했다. 오리진은 종료 시각부터 두 경로에 `410 Gone`을 반환했다.

| 종료 전에 저장한 응답 | 저장 직후 재요청 | 종료 후 재요청 |
|---|---|---|
| `max-age=60` | `200` · 캐시 적중 | `200` · 캐시 적중 |
| `max-age=1` | `200` · 캐시 적중 | `410` · 오리진 응답 |

첫 행에서 프록시는 `Sunset`이 지난 뒤에도 새 요청을 오리진에 전달하지 않았다. 종료에 맞춰 `410`을 전달해야 한다면 사본의 유효기간, 만료된 사본의 재사용 허용 여부와 이미 저장한 사본의 무효화 시점도 함께 확인한다.

## 실무 관점

**오리진에 v1 요청이 0건이면 지원을 끝내도 될까?** NGINX 1.30.9에서 앞의 `Vary: API-Version`을 적용하고 `/order-statuses`의 v1만 캐시에 저장한 뒤 집계를 시작했다. 유효 시간 60초 안에 버전 **1 → 2 → 1 → 1 → 2** 순서로 조회했다.

프록시는 v1 세 건과 v2 두 건을 받았다. v1은 모두 캐시에 적중해 오리진에는 **첫 v2 요청 한 건**만 도착했다.

- **구버전 사용량을 확인한다.** 버전별 마지막 호출 시점은 캐시 적중도 보이는 프록시에서 확인한다. 모바일 앱이나 파트너별 활성 사용자 수는 호출 횟수와 구분해 집계한다.
- **기존 앱으로 시험한다.** 새 표현을 읽을 수 있는지, 입력을 생략했을 때도 기존 동작이 유지되는지 확인한다.
- **점진적으로 전환한다.** 같은 v2 계약을 구현하는 신구 서버에는 카나리 배포로 트래픽을 나눈다. 호환되지 않는 v2로 바꾸려면 앱도 새 계약을 선택해야 한다.

### 필드 추가와 응답 값의 확장을 같은 호환성으로 보지 않는다

주문 42의 상태가 `PENDING`인 v2 응답을 읽던 앱에서 무엇을 바꾸면 역직렬화가 실패할까? Jackson 3.1.8로 같은 주문을 읽었다. 앱은 `JsonMapper`의 기본 설정으로 처음 보는 필드를 무시한다. 기존 enum에는 `PENDING`, `SHIPPED`, 기본값 후보 `UNKNOWN`이 있다.

| 응답 변경 | 앱이 읽은 결과 |
|---|---|
| 기존 응답 그대로 | `PENDING` |
| `channel: "WEB"` 추가 | 새 필드 무시 · `PENDING` |
| `status`를 `"ON_HOLD"`로 변경 | 역직렬화 실패 |

셋째 응답은 **이미 있던 필드에 새 값**을 보낸 경우다. 앱이 `ON_HOLD`를 기존 enum으로 바꾸지 못해 `InvalidFormatException`이 발생했다. 구버전 앱이 모르는 값을 받을 수 있다면 `UNKNOWN`에 `@JsonEnumDefaultValue`를 붙이고 Jackson 3.1.8에서 다음 읽기 옵션을 켤 수 있다.

```java
JsonMapper mapper = JsonMapper.builder()
    .enable(EnumFeature.READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE)
    .build();
```

새로 만든 `mapper`로 같은 응답을 다시 읽자 `ON_HOLD`가 `UNKNOWN`으로 변환됐다. 화면에서 이 주문을 어떻게 표시할지도 정한다.

두 번째 응답은 어떨까? 기본 설정에서 `DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES`만 켜면 `channel`을 읽다가 `UnrecognizedPropertyException`이 발생했다. **새 필드를 무시하는 설정과 기존 필드의 새 값을 받아들이는 설정은 별개다.** 이미 배포된 앱의 실제 설정으로 두 응답을 모두 읽어 본다.

### 목록 응답 모양이 같아도 기존 앱이 깨질 수 있다

기존 서버는 `GET /orders`에 주문 73건을 모두 반환한다. 새 서버는 주문 필드를 그대로 두고, 한 번에 몇 건을 받을지 정하는 `size`를 추가했다. 앱이 **이 파라미터를 생략하면** 새 서버는 기본값 20을 적용한다.

| 서버 | 요청 | 주문 수 |
|---|---|---:|
| 기존 | `GET /orders` | 73건 |
| 새 서버 | `GET /orders` | 20건 |
| 새 서버 | `GET /orders?size=20` | 20건 |

첫 배열이 전부라고 판단하던 앱은 오류 없이 53건을 놓친다. 호환성 테스트에서는 기존 요청을 그대로 보내 배열의 구조와 전체 조회 건수를 함께 확인한다. 기존 계약을 유지하려면 파라미터가 생략된 요청의 동작을 보존하거나 새 버전으로 분리한다. 끝을 판단하는 신호는 [[페이지네이션 전략#응답 건수와 목록 종료 신호|다음 토큰의 유무]]를 참고한다.

## 심화 Q&A

### Q. 같은 주문의 버전마다 경로를 나누면 무엇이 달라질까?
프록시가 요청 경로만 보고 버전별로 라우팅할 수 있다. `/api/v1/orders/42`와 `/api/v2/orders/42`는 접근 로그에서도 구별된다. 같은 URI를 유지하려고 헤더로 표현을 고른다면 [[#같은 URL의 v1과 v2를 캐시에서 구분하기|캐시가 두 응답을 구분할 조건]]을 함께 정한다.

### Q. 버전 헤더를 생략하면 최신 버전을 보내도 될까?
버전 지정이 필수라면 요청을 거부하고, 생략을 허용한다면 문서에 명시한 버전으로 고정한다. 생략 시 항상 최신 버전을 선택하면 서버가 v2를 출시하는 순간 같은 주문을 요청하던 구버전 앱도 새 표현을 받게 된다.

### Q. DB 열 이름을 바꾸면 API 버전도 올려야 할까?
응답의 필드와 의미가 같다면 기존 API를 유지할 수 있다. 새 열을 만들고 데이터를 채운 뒤 읽는 쪽을 전환한다. 구버전 코드가 기존 열을 더는 쓰지 않을 때 제거한다. [[MSA와 모놀리식 비교#DB를 옮기기 전에 조회 계약부터 분리하는 예|결제 승인 시각을 옮긴 예]]에서는 조회용 뷰의 이름과 권한도 유지했다.

### Q. v1과 v2가 같은 주문 조회를 써도 될까?
응답 필드만 다르면 주문 조회를 공유하고 결과를 버전별 응답 객체로 변환한다. 위의 주문 42는 같은 조회 결과에서 v1은 ID만, v2는 ID와 상태를 꺼내면 된다.

v2에서 취소 주문을 목록에서 빼기로 했다면 어느 단계에서 버전을 구분할까? PostgreSQL 19.0에 주문 44·43·42·41을 두고 44만 취소했다. ID 내림차순으로 두 건씩 읽는다.

- v1의 첫 페이지 `44, 43`을 받아 응답을 만들 때 44를 버리면 `43`만 남는다.
- v2의 조회에서 취소 주문을 먼저 제외하고 `LIMIT 2`를 적용하면 `43, 42`를 받는다.

v2가 전체 건수도 제공한다면 같은 조건으로 3건을 센다. 이 경우에는 조회 조건과 [[페이지네이션 전략#한 건 더 읽었다면 어느 행을 커서에 담을까?|다음 페이지의 경계]]까지 v2 계약에 맞춰야 한다.

### Q. 구버전 앱에 업데이트 화면을 띄우고 지원을 끝낼 수 있을까?
구버전 앱에 그 흐름이 구현돼 있어야 한다. 기존 응답을 제공하는 유예 기간에 폐기 헤더와 앱 내 공지로 종료일과 업데이트 경로를 알린다. 영구히 종료한 URI에는 `410 Gone`을 반환할 수 있다.

## 관련 개념

- [OpenAPI와 Swagger 문서화](../../Spring/API%20설계와%20문서화/OpenAPI와%20Swagger%20문서화.md) — 새 응답을 배포하기 전에 공개 스키마와 실제 직렬화 결과가 일치하는지 확인한다.
- [API Gateway](../아키텍처%20패턴/API%20Gateway.md) — v2 요청을 두 서버에 가중치로 나누면 한 사용자의 요청은 한쪽에만 갈까?
- [MSA와 모놀리식 비교](../아키텍처%20패턴/MSA와%20모놀리식%20비교.md)

## 참고 자료

### 매핑과 응답 형식 선택

- [Spring MVC API Version](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/api-version.html) — Spring Framework 7.1.0 해석기·지원 버전 자동 감지·미지원 버전의 400 응답·폐기 처리기.
- [Spring MVC Request Mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html) — Spring Framework 7.1.0 `produces` 조건과 고정·기준 버전 매핑.
- [Spring 7.1.1 Jackson JSON 변환기](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/http/converter/json/JacksonJsonHttpMessageConverter.java) · [응답 타입 선택](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodProcessor.java) — 매핑의 `produces`가 없을 때 변환기의 `application/*+json` 지원 범위.
- [ProducesRequestCondition](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/condition/ProducesRequestCondition.java) · [MimeType](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java/org/springframework/util/MimeType.java) — Spring Framework 7.1.1에서 미디어 타입 후보의 우선순위와 하위 타입 문자열 비교.
- [WebMvcConfigurationSupport](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/config/annotation/WebMvcConfigurationSupport.java) · [StandaloneMockMvcBuilder](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/setup/StandaloneMockMvcBuilder.java) — Spring Framework 7.1.1의 웹 컨텍스트와 단독 MockMvc 구성에서 매핑·응답 처리기에 협상 설정을 전달하는 경로.
- [Spring MVC VersionRequestCondition 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/condition/VersionRequestCondition.java) — `compareTo`의 후보 우선순위와 `handleMatch`의 고정 버전 일치 검사.

### 캐시 키와 버전 구분

- [Spring Framework 7.1.0 ResponseEntity](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/http/ResponseEntity.java) — 응답 빌더의 `varyBy`로 캐시 변형 선택 헤더를 지정하는 방법.
- [RFC 9111 §4](https://www.rfc-editor.org/rfc/rfc9111.html#section-4) — 캐시 키, `Vary`에 따른 응답 선택과 사본의 신선도 판단.
- [NGINX proxy_cache](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_valid) — 1.30.8·1.30.9 프록시 캐시에서 응답의 `Cache-Control`과 `Vary`로 유효 기간과 변형을 구분하는 동작.
- [CloudFront 캐시 정책](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) — 헤더·쿼리를 캐시 키에 포함하는 AWS CloudFront 설정.

### 지원 종료와 기존 앱 호환성

- [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745.html) — Deprecation의 Structured Field Date 문법, 폐기 안내 링크, Sunset과의 관계.
- [RFC 8594 §3–4](https://www.rfc-editor.org/rfc/rfc8594.html#section-3) — `Sunset`의 종료 시각 안내와 캐시 유효기간의 구분.
- [RFC 8288 §3.2](https://www.rfc-editor.org/rfc/rfc8288.html#section-3.2) — HTTP Link 헤더에 담은 상대 참조의 해석.
- Jackson Databind 3.1.8 [DeserializationFeature](https://raw.githubusercontent.com/FasterXML/jackson-databind/jackson-databind-3.1.8/src/main/java/tools/jackson/databind/DeserializationFeature.java) · [EnumFeature](https://raw.githubusercontent.com/FasterXML/jackson-databind/jackson-databind-3.1.8/src/main/java/tools/jackson/databind/cfg/EnumFeature.java) — 처음 보는 필드와 알 수 없는 enum 값의 처리 옵션과 기본값.
- [Google AIP-180 Backwards compatibility](https://google.aip.dev/180) — 기존 클라이언트의 소스·전송·동작 호환성과 응답 enum·선택 필드·페이지네이션 변경의 영향.
- [PostgreSQL 19 SELECT](https://www.postgresql.org/docs/19/sql-select.html) — 기존 앱이 읽는 목록 예에서 `WHERE` 조건과 정렬·행 수 제한을 적용하는 순서.
