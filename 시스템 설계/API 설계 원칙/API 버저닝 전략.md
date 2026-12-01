---
category: "시스템 설계/API 설계 원칙"
tags: ["system-design", "api-design", "versioning", "rest", "spring"]
aliases: ["API Versioning"]
updated: 2026-12-01
---

# API 버저닝 전략

## 핵심 정의
API 버저닝(API versioning)은 기존 계약을 바꾸어야 할 때 이전 계약과 새 계약을 함께 운영하는 방법이다. 주문 응답의 구조를 바꾸더라도, 배포가 아직 끝나지 않은 모바일 앱은 기존 응답을 받을 수 있어야 한다. 다른 팀이나 외부 파트너처럼 서버가 배포 시점을 정할 수 없는 클라이언트가 많을수록, 요청이 사용할 버전을 명확하게 식별하고 이전 버전을 언제 종료할지 합의해야 한다.

## 동작 원리 / 구조

### 버저닝 방식 비교

| 위치 | 요청 예시 | 구분 기준 |
|---|---|---|
| URI 경로 | `/api/v2/orders` | 경로만 보고 버전을 식별할 수 있다. 버전마다 URI가 달라진다. |
| 쿼리 | `/api/orders?version=2` | 경로는 같다. 캐시 정책에서 `version` 쿼리가 키에 포함되는지 본다. |
| 요청 헤더 | `API-Version: 2` | URI가 같으므로 이 헤더를 구분한다. 누락 시 쓸 버전이나 오류를 계약에 정한다. |
| 미디어 타입 | `Accept`에 v2 타입 지정 | 같은 URI에서 표현을 협상한다. 서버가 지원하는 미디어 타입을 클라이언트가 알아야 한다. |

### Spring MVC에서의 구현 예시

URI가 버전을 결정하는 예다. 각 컨트롤러를 클래스 이름에 맞는 파일에 두고 Spring MVC의 컴포넌트 스캔에 포함한다. 본문은 형식 비교를 위해 입력 ID와 고정 예시 값을 반환한다.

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

같은 URI에서는 Spring MVC가 요청의 `Accept`와 매핑의 `produces`를 대조해 처리기를 고른다. 아래 예제는 응답에 `Vary: Accept`를 추가해 공유 캐시도 같은 기준으로 두 표현을 구별하게 한다.

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
public class OrderMediaTypeController {
    record OrderV1Response(long id) {}
    record OrderV2Response(long id, String status) {}

    @GetMapping(value = "/orders/{id}",
            produces = "application/vnd.myapi.v1+json")
    public ResponseEntity<OrderV1Response> getOrderV1(@PathVariable("id") long id) {
        return ResponseEntity.ok().varyBy("Accept").body(new OrderV1Response(id));
    }

    @GetMapping(value = "/orders/{id}",
            produces = "application/vnd.myapi.v2+json")
    public ResponseEntity<OrderV2Response> getOrderV2(@PathVariable("id") long id) {
        return ResponseEntity.ok().varyBy("Accept")
                .body(new OrderV2Response(id, "PENDING"));
    }
}
```

`GET /orders/42`에서 `Accept: application/vnd.myapi.v1+json`이면 `{"id":42}`, `application/vnd.myapi.v2+json`이면 `{"id":42,"status":"PENDING"}`을 반환한다. 같은 URL에 지원하지 않는 v3 타입만 요청하면 이 매핑에서는 HTTP 406으로 응답한다.

### 버전을 지원해도 해당 경로가 400을 줄 수 있다

Spring MVC의 `configureApiVersioning`에서 `useRequestHeader("API-Version")`을 설정하면 같은 경로에 버전별 메서드를 둘 수 있다. 고정 버전은 그 버전만, 기준 버전(`+`)은 이후 지원 버전까지 처리할 수 있다. 위의 `produces`는 미디어 타입을 고르는 별도 조건이다.

`GET /api/orders/42`에 기준 매핑 `2+`와 고정 매핑 `2.2`를 두고 2.1·2.2·2.3을 지원 목록에 추가했다. Spring Framework 7.0.9·7.1.0에서 같은 요청의 헤더만 바꾼 결과다.

| `API-Version` | 어떤 매핑을 선택하는가? |
|---|---|
| `2.1` | `2+`가 처리한다. 200 |
| `2.2` | 더 최근에 도입된 고정 매핑 `2.2`가 처리한다. 200 |
| `2.3` | 최신 후보 `2.2`는 고정 매핑이다. 이전 `2+`로 돌아가지 않아 400 |
| `3` | 지원 목록에 없는 버전이므로 매핑 선택 전에 400 |

2.2에서 바꾼 주문 표현을 2.3에서도 제공하려면 `2.2+`로 선언하거나 2.3 매핑을 추가한다. 지원 목록에 버전을 등록하는 것과 각 경로에 그 버전의 처리기가 있는 것은 별개의 조건이다.

### 같은 URL의 v1과 v2를 캐시에서 구분하기

두 앱이 같은 공개 주문 상태 코드 목록 `GET /order-statuses`를 읽고 `API-Version` 헤더로 버전을 고른다. NGINX 1.30.8의 빈 프록시 캐시에서 버전을 **1 → 2 → 2** 순서로 요청했다. 오리진은 60초간 공유 캐시에 저장해도 되는 응답을 보낸다.

| 오리진의 응답 헤더 | 첫 번째 v2 요청 | 두 번째 v2 요청 |
|---|---|---|
| `Vary` 없음 | 캐시에서 v1 반환 | 다시 v1 반환 |
| `Vary: API-Version` | 오리진에서 v2를 받아 저장 | 캐시에서 v2 반환 |

첫 행에서는 v2를 요청했어도 오리진에 v2 요청이 한 번도 도착하지 않았다. HTTP 캐시에는 `Vary: API-Version`을 보내고, `Accept`로 표현을 고르면 `Vary: Accept`를 보낸다. CloudFront처럼 캐시 키와 오리진에 전달할 값을 따로 설정할 수 있는 CDN에서는 버전 헤더나 쿼리가 **캐시 키에도 포함되는지** 확인한다.

### 하위 호환을 유지하는 변경 vs 깨는 변경

새 서버에 기존 앱의 요청을 그대로 보냈을 때 그 앱이 같은 의미로 결과를 읽을 수 있는지 살핀다. 주문 응답에 선택 필드가 하나 늘어도 미지 필드를 허용하는 앱은 기존 필드를 읽을 수 있다. 반면 필드 이름·타입이나 오류 코드의 의미가 달라지면 앱의 기존 분기가 깨질 수 있다. 요청에 필수 파라미터를 새로 요구하거나 정렬 순서·기본 페이지 크기를 바꿀 때도 같은 기준을 적용한다.

### 폐기(deprecation) 프로세스

```mermaid
graph LR
    accTitle: 주문 API v1 종료와 v2 전환 기간
    accDescr: v2를 출시한 뒤 v1을 병행한다. 권고와 종료 일정을 알리고 v1 요청량을 확인한 뒤 종료한다.
    A["v1 운영"] --> B["v2 출시 · v1 병행<br/>종료 일정 안내"]
    B --> C["v1 호출량 확인"]
    C --> D["v1 종료"]
```

v1을 계속 제공하면서 전환 일정을 응답 헤더로 알릴 수 있다. 아래 응답의 `Deprecation`은 2026년 9월 8일 00:00 UTC부터 v1 사용을 중단하도록 권고한다. `Sunset`은 12월 31일의 지정 시각 이후 이 URI가 응답을 멈출 수 있음을 알린다. 두 날짜 사이에는 기존 주문 응답을 계속 제공할 수 있다.

```
Deprecation: @1788825600
Sunset: Thu, 31 Dec 2026 23:59:59 GMT
Link: </docs/v2>; rel="deprecation"
```

이 예에서 `/docs/v2`는 같은 오리진에 있는 전환 안내 문서다. `Link`는 기존 호출자를 그 문서로 안내하고, API 자체의 응답은 위 일정에 따라 계속 제공한다.

## 실무 관점

- **구버전을 누가 쓰는가?** 서버와 함께 배포되지 않는 모바일 앱이나 파트너가 있다면 버전별 호출량과 마지막 사용 시점을 확인한다. 폐기 일정과 새 계약으로 옮기는 방법을 해당 소비자에게 전달한다.
- **어떤 변경이 기존 호출을 깨는가?** 선택 필드 하나를 추가할 때마다 경로를 늘리기 전에 구버전 앱이 새 표현을 읽는지 검사한다. 새 버전을 유지하는 동안에는 지원하는 각 버전의 응답과 기본 동작을 시험해야 한다.
- **점진적 전환의 대상은 무엇인가?** 같은 v2 계약을 구현하는 신구 서버 사이는 카나리 배포로 트래픽을 나눌 수 있다. v1을 요청한 앱에 호환되지 않는 v2 응답을 보내려면 앱이 새 계약을 선택하는 절차가 필요하다.

### 필드 추가와 응답 값의 확장을 같은 호환성으로 보지 않는다

주문 42의 상태가 `PENDING`인 응답을 읽던 앱에서 무엇을 바꾸면 역직렬화가 실패할까? Jackson 3.1.8로 같은 주문을 읽었다. 앱은 처음 보는 필드를 무시하며, 기존 enum에는 `PENDING`, `SHIPPED`, 기본값 후보 `UNKNOWN`이 있다.

| 서버가 보낸 변경 | 구버전 앱이 읽은 결과 |
|---|---|
| 기존 응답 그대로 | `PENDING` |
| 새 필드 `channel: "WEB"` 추가 | 새 필드를 건너뛰고 `PENDING` |
| 기존 `status` 값을 `"ON_HOLD"`로 변경 | 알려진 enum 값이 없어 변환 실패 |

셋째 응답은 **이미 있던 필드에 새 값**을 보낸 경우다. 구버전 앱이 모르는 값을 받을 수 있다면 `UNKNOWN`에 `@JsonEnumDefaultValue`를 붙이고 Jackson 3.1.8에서 다음 읽기 옵션을 켤 수 있다.

```java
JsonMapper.builder()
    .enable(EnumFeature.READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE)
    .build();
```

이 설정에서는 같은 응답을 `UNKNOWN`으로 읽었다. 화면에서도 그 주문을 어떻게 표시할지 정한다. 서버가 요청에서 새 값을 받기만 할 때와, 구버전 앱에 새 값을 응답으로 돌려줄 때의 영향이 다르다.

선택적 파라미터를 추가하더라도 생략했을 때의 동작이 달라지면 기존 호출자가 깨질 수 있다. 특히 전체 목록 API에 페이지네이션을 뒤늦게 추가해 기본 응답을 일부로 제한하면, 구버전 클라이언트가 그 일부를 전체로 오인한다. 스키마 비교뿐 아니라 기존 요청을 새 서버에 그대로 보냈을 때 결과와 기본 동작이 유지되는지 확인한다.

## 심화 Q&A

### Q. URI 버저닝이 REST 원칙에 어긋난다는 주장의 근거는 무엇이고, 그럼에도 실무에서 널리 쓰이는 이유는?
경로에 버전을 넣으면 같은 주문을 가리키는 `/v1/orders/42`와 `/v2/orders/42`가 별도 URI가 된다. 리소스 식별자를 오래 유지하려는 설계에서는 표현 버전을 헤더로 옮길 이유가 된다. REST가 버전 문자열을 금지하는 것은 아니다.

경로를 나누면 프록시는 요청 URI로 캐시 항목을 구분할 수 있고, 라우팅 규칙과 액세스 로그에도 버전이 드러난다. 같은 URI에서 헤더로 표현을 고른다면 어떤 요청 헤더가 캐시 키에 포함되는지 함께 정한다.

### Q. 헤더 기반 버저닝을 선택했을 때 헤더가 누락된 요청은 어떻게 처리해야 하는가?
암묵적으로 최신 버전을 기본값으로 주면, 이후 최신 버전이 파괴적으로 바뀔 때 헤더를 명시하지 않은 기존 클라이언트가 예고 없이 깨질 위험이 있다. 따라서 헤더 누락 시에는 문서화한 특정 지원 버전으로 고정하거나 버전 지정이 필수라면 요청을 거부하고, 이를 API 문서에 명확히 기술해야 한다.

### Q. 데이터베이스 스키마 변경과 API 버저닝은 어떻게 분리해서 관리해야 하는가?
API 버전과 DB 스키마 버전이 1:1로 묶여 있으면, DB 마이그레이션 하나 때문에 API 버전을 올려야 하는 상황이 반복돼 유지보수 부담이 커진다. 실무에서는 DB 스키마 변경 시 확장-수축(expand-contract) 패턴을 써서(새 컬럼 추가 → 애플리케이션이 신구 컬럼 모두 지원 → 기존 컬럼 제거) API 응답 계층에서 흡수하고, API 버전은 클라이언트에게 실제로 보이는 계약(contract)이 바뀔 때만 올리는 것이 원칙이다.

### Q. 여러 버전을 동시에 서비스할 때 비즈니스 로직 중복을 어떻게 최소화하는가?
컨트롤러/DTO 계층만 버전별로 분리하고, 핵심 도메인 로직과 서비스 계층은 공유하는 구조를 쓴다. 버전 간 차이는 대부분 표현 계층(응답 필드 구조, 직렬화 형식)에 국한되는 경우가 많으므로, 어댑터(변환 매퍼)를 버전별로 얇게 두고 내부 서비스는 하나로 유지하면 중복을 크게 줄일 수 있다.

### Q. 클라이언트가 특정 필드 추가에도 깨지는 경우가 있는데, 그 원인은 무엇이고 어떻게 방지하는가?
클라이언트가 응답 JSON을 엄격 모드로 역직렬화(strict deserialization)하면 알 수 없는 필드에 예외를 던질 수 있다. 이것이 계약 위반인지는 기존 API가 미지 필드를 무시하도록 요구했는지에 달려 있으며, 엄격한 역직렬화 자체를 클라이언트의 잘못으로 단정하지 않는다. 새 필드를 배포한 뒤 문서에 무시 규칙을 추가해도 이미 배포된 클라이언트가 바뀌지는 않는다. 지원하는 구버전 SDK·소비자 계약으로 필드 추가의 영향을 확인하고, 기존 계약을 깨면 별도 버전이나 명시적 선택 기능으로 제공한다. 새 계약과 SDK에는 미지 필드 처리 규칙을 함께 정한다.

### Q. 모바일 앱처럼 강제 업데이트가 어려운 클라이언트에 대해 버전을 종료할 때 어떤 전략을 쓰는가?
구버전 앱이 정상 응답을 계속 해석할 수 있는 유예 기간을 둔다. 그동안 버전별 활성 사용자와 호출량을 확인하고, 폐기 헤더와 앱 내 공지로 지원 종료일과 업데이트 경로를 안내한다. 업데이트 화면은 기존 앱에 그 흐름이 구현돼 있어야 표시할 수 있다. 종료 후 URI를 영구히 폐기한다면 API 계약에 따라 410 Gone 등을 반환할 수 있다.

## 관련 개념

- [OpenAPI와 Swagger 문서화](../../Spring/API%20설계와%20문서화/OpenAPI와%20Swagger%20문서화.md) — 새 응답을 배포하기 전에 공개 스키마와 실제 직렬화 결과가 일치하는지 확인한다.
- [API Gateway](../아키텍처%20패턴/API%20Gateway.md)
- [MSA와 모놀리식 비교](../아키텍처%20패턴/MSA와%20모놀리식%20비교.md)

## 참고 자료

- [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745.html) — Deprecation의 Structured Field Date 문법, 폐기 안내 링크, Sunset과의 관계.
- [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594.html) — Sunset의 HTTP-date와 폐기 시점 의미.
- [Spring Framework 7.1.0 ResponseEntity](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/http/ResponseEntity.java) — 응답 빌더의 `varyBy`로 캐시 변형 선택 헤더를 지정하는 방법.
- [RFC 8288 §3.2](https://www.rfc-editor.org/rfc/rfc8288.html#section-3.2) — HTTP Link 헤더에 담은 상대 참조의 해석.
- [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html) — 기본 캐시 키와 Vary 선택.
- [Spring MVC API Version](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/api-version.html) — Spring Framework 7.1.0 해석기·지원 버전 자동 감지·미지원 버전의 400 응답·폐기 처리기.
- [Spring MVC VersionRequestCondition 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/condition/VersionRequestCondition.java) — 가장 가까운 후보의 선택과 고정 버전 일치 검사.
- [Spring MVC Request Mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html) — Spring Framework 7.1.0 `produces` 조건과 고정·기준 버전 매핑.
- [NGINX proxy_cache](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_valid) — 1.30.8 프록시 캐시에서 응답의 `Cache-Control`과 `Vary`로 유효 기간과 변형을 구분하는 동작.
- [CloudFront 캐시 정책](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) — 헤더·쿼리를 캐시 키에 포함하는 AWS CloudFront 설정.
- [Jackson Databind 3.1.8 EnumFeature](https://raw.githubusercontent.com/FasterXML/jackson-databind/jackson-databind-3.1.8/src/main/java/tools/jackson/databind/cfg/EnumFeature.java) — 알 수 없는 enum 입력을 기본값으로 읽는 설정과 기본 동작.
- [Google AIP-180 Backwards compatibility](https://google.aip.dev/180) — 기존 클라이언트의 소스·전송·동작 호환성과 응답 enum·선택 필드·페이지네이션 변경의 영향.
