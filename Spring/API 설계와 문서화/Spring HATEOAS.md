---
category: "Spring/API 설계와 문서화"
tags: ["spring", "hateoas", "rest", "hypermedia", "spring-mvc"]
updated: 2026-12-20
---

# Spring HATEOAS

## 핵심 정의
HATEOAS(Hypermedia As The Engine Of Application State)는 REST 응답에 다음에 사용할 수 있는 리소스와 동작의 링크를 포함하는 제약이다. 회원 응답에는 자기 주소인 `self`와 주문 목록인 `orders` 링크가 있다. 클라이언트는 주소를 직접 조립할 필요 없이 [[#회원 링크를 따라 주문 목록을 읽는 두 요청|회원 12의 orders 링크로 주문 41·42를 조회]]한다.

직접 작성한 `@RestController`에서는 Spring HATEOAS의 `EntityModel`·`CollectionModel`로 응답 데이터를 감싸고, `Link`·`WebMvcLinkBuilder`로 링크를 붙인다. 공통 타입은 `RepresentationModel`이다. 저장소 자체를 HTTP로 노출하는 경로는 [[Spring Data REST]]에서 다룬다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 회원의 단건 표현과 목록 표현
    accDescr: 회원 12의 단건 HAL 응답은 EntityModel이며 self와 orders 링크를 담는다. 클라이언트가 _links.orders.href로 GET을 보내면 CollectionModel로 표현한 주문 목록을 받는다. 주문 41번과 42번은 _embedded.orders에서, 목록 자체 링크는 _links.self에서 찾는다.
    A["회원 12 · EntityModel<br/>_links.self<br/>_links.orders.href"]
    B["주문 목록 · CollectionModel<br/>_links.self<br/>_embedded.orders · 41, 42"]
    A -->|orders 링크로 GET| B
```

목록의 각 항목과 목록 자체에 링크를 붙일 수 있다. 페이지를 표현하는 `PagedModel`에는 페이지 탐색 링크도 추가할 수 있다.

### 회원 12와 주문 41·42를 연결하는 코드

Spring Boot 4.2.1 MVC 앱에 `spring-boot-starter-hateoas`를 추가했다. 자동 구성된 HAL(Hypertext Application Language)은 링크를 `_links`에, 함께 보낸 리소스를 `_embedded`에 둔다.

두 코드 블록을 같은 패키지에 둔다. 두 컨트롤러에서 `WebMvcLinkBuilder`의 `methodOn`과 `linkTo`를 정적 임포트한다. 첫 블록의 `@Relation`은 `org.springframework.hateoas.server.core`에서 가져온다.

예제 데이터는 회원 12에 고정했다. 주문 목록은 두 항목과 자기 주소를 반환한다. `collectionRelation`이 정한 이름은 `_embedded.orders`에 쓰인다.

```java
record MemberDto(Long id, String name) {}

@Relation(collectionRelation = "orders")
record OrderDto(Long id) {}

@RestController
class OrderController {
    @GetMapping("/members/{id}/orders")
    public CollectionModel<OrderDto> findByMember(
            @PathVariable("id") Long id) {
        var items = List.of(new OrderDto(41L), new OrderDto(42L));
        var self = methodOn(OrderController.class).findByMember(id);
        return CollectionModel.of(items, linkTo(self).withSelfRel());
    }
}
```

회원 응답에는 주문 목록으로 가는 링크를 붙인다. `methodOn`이 메서드 호출을 기록하고 `linkTo`가 그 매핑에서 주소를 만든다.

```java
@RestController
class MemberController {

    @GetMapping("/members/{id}")
    public EntityModel<MemberDto> get(@PathVariable("id") Long id) {
        var dto = new MemberDto(id, "Jin");
        var member = methodOn(MemberController.class).get(id);
        var orders = methodOn(OrderController.class).findByMember(id);
        return EntityModel.of(dto,
            linkTo(member).withSelfRel(),
            linkTo(orders).withRel("orders"));
    }
}
```

### 회원 링크를 따라 주문 목록을 읽는 두 요청

Spring HATEOAS 3.2.0과 MockMvc에서 두 요청 모두 HTTPS 포트를 443으로 설정하고 `Accept: application/hal+json`을 보냈다.

**첫 요청**은 `GET https://api.example/members/12`다. 200 응답의 본문은 회원과 링크를 담는다.

```json
{
  "id": 12,
  "name": "Jin",
  "_links": {
    "self": {"href": "https://api.example/members/12"},
    "orders": {"href": "https://api.example/members/12/orders"}
  }
}
```

**두 번째 요청**은 위 응답의 `_links.orders.href`에 보낸 GET이다. 200 응답에서 주문 ID를 읽는 위치는 `_embedded.orders`다.

```json
{
  "_embedded": {"orders": [{"id": 41}, {"id": 42}]},
  "_links": {"self": {"href": "https://api.example/members/12/orders"}}
}
```

첫 응답을 받을 때까지 주문 컨트롤러 본문은 한 번도 실행되지 않았고, 두 번째 응답을 받은 뒤에는 한 번 실행됐다. 링크를 만들 때 `methodOn`은 컨트롤러 호출을 기록한 뒤 그 정보를 **반환 타입의 프록시**로 전달한다.

여기서 `MemberDto`가 레코드여도 링크를 만들 수 있는 이유는 프록시로 감싸는 타입이 `EntityModel`이기 때문이다. 같은 매핑에서 `MemberDto`를 직접 반환하게 바꾸자 `methodOn(MemberController.class).get(12L)`은 메서드 본문 실행 전에 `AopConfigException`으로 실패했다. [[JDK Dynamic Proxy와 CGLIB#Q. 클래스와 메서드의 `final`은 각각 무엇을 막을까?|CGLIB가 레코드를 상속할 수 없기]] 때문이다.

응답에 `_links`가 보이지 않으면 HAL 지원부터 확인한다. 같은 MVC 구성에서 스타터 대신 `spring-hateoas` 라이브러리만 추가하고 별도 HAL 설정을 하지 않았더니 같은 요청에서 링크는 `links`, 주문 목록은 `content`에 담겼다. `Accept`를 지정한 뒤 실제 JSON의 경로까지 검사한다.

#### 같은 관계로 링크를 두 개 보내면

회원 12에게 전체 주문과 결제된 주문으로 가는 주소를 모두 `orders`로 보냈다. Spring HATEOAS 3.2.0의 HAL 응답에서 **같은 관계로 보낸 링크 수**에 따라 JSON 모양이 달라졌다. 아래는 `_links.orders` 부분만 남긴 결과다. 주소는 상대 경로로 지정했다.

```json
[
  {"href": "/members/12/orders"},
  {"href": "/members/12/orders?state=PAID"}
]
```

| `orders` 링크 수 | 기본 설정 | `orders`만 배열로 고정 |
|---|---|---|
| 1 | 객체 | 원소 1개인 배열 |
| 2 | 배열 | 원소 2개인 배열 |

기본 설정에서 `_links.orders.href`만 읽던 코드는 두 번째 링크가 생기면 주소를 찾지 못한다. 처음부터 배열로 제공하려면 설정 클래스에 다음 빈을 둔다. 한 개만 보낸 `self`는 두 설정에서 모두 객체였다.

```java
@Bean
HalConfiguration hal() {
    return new HalConfiguration().withRenderSingleLinksFor(
        "orders", HalConfiguration.RenderSingleLinks.AS_ARRAY);
}
```

#### 주문 상태를 고르는 링크라면

회원 12의 주문 링크에 상태와 페이지를 선택할 수 있는 URI 템플릿이 왔다고 하자. `href`에 들어 있는 `{?state,page}`는 요청에 넣을 수 있는 쿼리 변수다. Spring HATEOAS 3.2.0에서 같은 링크를 두 주소로 펼쳤다.

```java
var orders = Link.of(
    "/members/12/orders{?state,page}", "orders");
var all = orders.expand(Map.of());
var paid = orders.expand(Map.of("state", "PAID"));
```

`all.getHref()`와 `paid.getHref()`가 반환한 순서다.

```text
/members/12/orders
/members/12/orders?state=PAID
```

값을 주지 않은 `page`는 두 주소 모두에 없다. 반면 `Map.of("state", "")`로 빈 문자열을 넘기면 주소 끝에 `?state=`가 붙는다. `expand()`는 주소만 만들므로 실제로 주문을 읽으려면 그 주소로 GET을 보낸다.

변수 값이 `A+B`면 링크에는 `A%2BB`가 들어갔다. 이미 인코딩한 `A%2BB`를 넣으면 `A%252BB`가 된다. [[HTTP Service Client와 선언형 호출#태그의 더하기 기호를 미리 인코딩해야 할까?|서버가 받은 태그 값]]에서도 두 결과를 비교할 수 있다.

### 회원의 주문 링크에 버전 헤더가 필요한 경우

같은 회원·주문 매핑에 `version = "2"`를 붙이고 Spring MVC의 `useRequestHeader("API-Version")`로 버전을 읽게 했다. Spring Framework 7.1.0과 Spring HATEOAS 3.2.0에서 기본 버전을 지정하지 않고, 첫 회원 요청에 `API-Version: 2`를 보냈다. 받은 `_links.orders.href`는 그대로 `https://api.example/members/12/orders`였다.

그 링크로 두 GET을 보내면서 `Accept: application/hal+json`은 그대로 두고 버전 헤더만 바꿨다.

| 주문 링크에 보낸 헤더 | 실제 응답 |
|---|---|
| `API-Version` 생략 | 400. 주문 컨트롤러 미실행 |
| `API-Version: 2` | 200. `_embedded.orders`에 주문 41·42 |

이 API에서 링크는 다음 요청의 주소를 알려 준다. 버전은 별도의 요청 헤더로 전달하므로, 클라이언트와 링크를 따라가는 테스트는 새 요청에도 해당 헤더를 넣어야 한다. 캐시가 버전별 응답을 구분하는 조건은 [[API 버저닝 전략#같은 URL의 v1과 v2를 캐시에서 구분하기|같은 URL의 버전별 캐시]]에서 다룬다.

## 실무 관점
- **클라이언트가 아는 정보** — 회원 응답에서 `orders`라는 관계(relation)로 주소를 찾는 클라이언트는 주문 경로가 바뀌어도 새 링크를 따라간다. 경로를 직접 조립하는 클라이언트라면 응답에 링크를 더해도 기존 주소로 요청한다.
- **상태에 따라 달라지는 링크** — 결제한 주문에서 취소 가능한 동안에만 `cancel` 링크를 제공하면 클라이언트는 관계 이름으로 다음 동작을 찾을 수 있다. 취소 요청을 처리할 때는 서버가 권한과 현재 주문 상태를 다시 확인한다.
- **주소 변경** — 매핑 문자열을 바꾸면 `linkTo`로 만든 주소도 달라진다. 메서드 이름이나 인자를 바꾸면 `methodOn`으로 호출을 기록하는 코드에서 컴파일 오류가 날 수 있다.
- **목록의 링크 조립** — `RepresentationModelAssembler<T, D>`로 도메인 객체를 응답 모델로 변환하며 링크를 붙일 수 있다. 각 항목을 변환하는 assembler에서 서비스나 리포지토리를 호출하면 목록 크기만큼 조회가 반복될 수 있다. 조회는 서비스에서 묶고, assembler는 이미 읽은 객체에 링크를 붙인다. [[N+1 문제#같은 팀 세 건에서 SELECT가 실행되는 시점|목록을 순회할 때 발생하는 조회]]를 비교한다.
- **표현 형식** — `@EnableHypermediaSupport`로 HAL-FORMS·Collection+JSON·UBER 등 소비자가 읽을 형식을 지정할 수 있다.
- **프록시 뒤의 절대 URL** — 외부 주소는 신뢰하는 프록시가 정리한 전달 헤더로 만든다. 생성한 링크의 호스트는 맞고 `/shop` 같은 경로만 빠졌다면 [[내장 WAS#프록시가 넘긴 외부 주소와 경로|서버가 전달 헤더의 경로 접두사까지 적용했는지]] 확인한다.

### 빈 목록을 HAL로 표현하기

주문이 없어도 빈 컬렉션의 원소 타입을 알려 주면 Spring이 타입별 `RepresentationModelProcessor`를 선택할 수 있다. Spring HATEOAS 3.2.0에서 같은 self 링크를 붙인 두 모델을 직렬화했다.

```java
var self = Link.of("/members/12/orders").withSelfRel();

var typed = CollectionModel.empty(OrderDto.class).add(self);

var embedded = HalModelBuilder.emptyHalModel()
    .embed(List.of(), OrderDto.class)
    .link(self)
    .build();
```

`typed`의 JSON에는 `_links`만 있었다. `embedded`에는 위 DTO의 `@Relation`에 따라 `"_embedded": {"orders": []}`도 보였다. [[Spring Data REST#검색 결과가 0건일 때|저장소 검색 엔드포인트]]도 빈 배열을 내려줄 수 있다. 직접 작성한 API라면 빈 결과에서 클라이언트가 읽을 필드를 응답 계약에 포함한다.

## 심화 Q&A

### Q. 저장소를 노출하지 않고도 링크를 만들 수 있을까?
위의 회원·주문 컨트롤러처럼 직접 만든 응답에 Spring HATEOAS로 링크를 붙이면 저장소를 공개할 필요가 없다. Spring Data REST를 사용하면 내장 범용 컨트롤러가 지원되는 저장소를 HTTP 리소스로 노출한다.

### Q. 회원 이름을 바꾸는 방법을 HAL만 보고 알 수 있을까?
앞의 HAL 응답에는 회원 주소만 있고 이름 변경에 쓸 HTTP 메서드와 입력 필드는 없다. 회원 12의 이름을 바꾸는 동작을 생각해 보자. 위 예제의 자기 링크에 `PATCH` 동작을 추가하고, 이름을 `rename`, 쓰기 가능한 입력 필드를 `name`으로 지정했다. 같은 `GET /members/12`에 요청의 `Accept`만 바꿔 Spring HATEOAS 3.1.2와 3.2.0의 응답을 비교했다.

| 요청한 표현 | 서버가 알려 준 정보 |
|---|---|
| HAL | `_links.self.href`는 `/members/12`다. `orders` 링크도 있지만 이름 변경에 쓸 메서드·입력 필드는 없다. |
| HAL-FORMS | 같은 링크에 더해 `_templates.rename`이 생긴다. 메서드는 `PATCH`, 입력 속성은 `name`이다. |

각 미디어 타입은 `application/hal+json`, `application/prs.hal-forms+json`이다. `PATCH` 핸들러 등록과 표현에 동작 정보를 붙이는 일은 별개다. 클라이언트가 템플릿을 읽으면 이름 입력 폼을 구성할 수 있다.

### Q. 응답을 받았을 때는 주문을 취소할 수 있었다면?
취소 요청이 도착했을 때 서버가 권한과 주문 상태를 다시 확인한다. 예를 들어 주문 42의 `cancel` 링크를 받은 직후 상품이 발송될 수 있다. Spring의 동작 정보(Affordance)로 취소 메서드와 입력까지 제공해도 그동안 주문 상태가 고정되지는 않는다.

### Q. 회원 응답에 주문 URL이 있으면 링크 테스트는 끝날까?
일반 필드와 함께 링크의 관계 이름, 주소, **그 주소를 따라간 결과**를 확인한다. 위 예에서는 회원 응답에서 `_links.orders.href`를 읽어 그 주소로 GET을 보내고 `_embedded.orders`에서 41·42를 확인한다. 테스트가 주문 주소를 직접 조립하면 관계 이름이 `orders`에서 바뀌어도 문제를 발견하지 못한다.

아래 코드를 `throws Exception`을 선언한 테스트 메서드에 둔다. Boot MVC 테스트에서 애플리케이션 컨텍스트로 만든 `MockMvc`를 `mvc`, Jackson 3의 `JsonMapper`를 `mapper`로 주입받는다. `get`은 `MockMvcRequestBuilders`에서, `status`와 `jsonPath`는 `MockMvcResultMatchers`에서 정적 임포트한다.

```java
RequestPostProcessor https = request -> {
    request.setSecure(true);
    request.setServerPort(443);
    return request;
};

var member = mvc.perform(get("https://api.example/members/12")
        .with(https).accept("application/hal+json"))
    .andExpect(status().isOk())
    .andExpect(jsonPath("$._links.orders.href")
        .value("https://api.example/members/12/orders"))
    .andReturn().getResponse().getContentAsByteArray();

String href = mapper.readTree(member)
    .at("/_links/orders/href").asString();

mvc.perform(get(URI.create(href))
        .with(https).accept("application/hal+json"))
    .andExpect(status().isOk())
    .andExpect(jsonPath("$._embedded.orders[0].id").value(41))
    .andExpect(jsonPath("$._embedded.orders[1].id").value(42))
    .andExpect(jsonPath("$._links.self.href").value(href));
```

**왜 두 모의 요청에 포트를 지정할까?** Framework 7.1.1에서 포트를 생략한 HTTPS 주소만 주면 모의 요청의 기본 서버 포트 80이 남았다. 응답에도 `https://api.example:80/members/12/orders`가 들어갔다. 두 요청의 서버 포트를 443으로 맞추면 앞의 JSON처럼 기본 포트 표기가 사라진다.

### Q. 클라이언트가 `_links`를 읽지 않아도 경로를 바꿀 수 있을까?
주소를 직접 조립하는 클라이언트가 남아 있다면 기존 경로를 유지하거나 이전 일정을 합의해야 한다. 예를 들어 새 주문 주소가 `/orders?member=12`라면 `orders` 링크를 따라가는 클라이언트는 새 URL을 사용할 수 있다. `"/members/" + id + "/orders"`를 만드는 코드는 계속 이전 주소를 호출한다.

## 관련 개념
- [Spring Data REST](../데이터%20접근%20심화/Spring%20Data%20REST.md)
- [내장 WAS](../Spring%20Boot%20내부%20동작/내장%20WAS.md) — 회원 링크에서 외부 경로가 빠졌다면 서버가 전달 헤더를 적용한 뒤 읽은 요청 URL부터 확인한다.
- [N+1 문제](../데이터%20접근과%20트랜잭션/N+1%20문제.md) — 회원마다 링크를 조립할 때 추가 조회가 생긴다면 SQL 횟수부터 확인한다.

## 참고 자료

### 링크 생성과 요청 경로

- [Spring HATEOAS 3.2.0 WebMvcLinkBuilder](https://github.com/spring-projects/spring-hateoas/blob/3.2.0/src/main/java/org/springframework/hateoas/server/mvc/WebMvcLinkBuilder.java) · [Relation](https://github.com/spring-projects/spring-hateoas/blob/3.2.0/src/main/java/org/springframework/hateoas/server/core/Relation.java) — 메서드 호출 기록을 이용한 링크 생성과 목록 관계 이름.
- [MockMvc 7.1.1 요청 구성](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/request/AbstractMockHttpServletRequestBuilder.java#L830-L840) · [모의 요청의 기본 포트](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/mock/web/MockHttpServletRequest.java#L132-L135) · [응답 JSON 검증](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/expectations.html) — URL에서 서버 포트를 읽는 조건과 응답 링크 검사.
- [Spring MVC API 버전 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc-versioning.adoc) — 헤더 기반 버전 판별과 필수 헤더가 생략된 경우의 400 응답.
- [Spring HATEOAS 3.2.0 Link](https://raw.githubusercontent.com/spring-projects/spring-hateoas/3.2.0/src/main/java/org/springframework/hateoas/Link.java) — `expand(Map)`으로 URI 템플릿 변수 채우기.

### HAL 표현과 빈 컬렉션

- [Boot 4.2.1 HypermediaAutoConfiguration](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/module/spring-boot-hateoas/src/main/java/org/springframework/boot/hateoas/autoconfigure/HypermediaAutoConfiguration.java) · [Spring HATEOAS 3.2.0 서버 링크](https://raw.githubusercontent.com/spring-projects/spring-hateoas/3.2.0/src/main/asciidoc/server.adoc) — MVC의 HAL 지원 조건과 `methodOn`의 호출 기록.
- [Spring HATEOAS 3.1.2 Reference](https://docs.spring.io/spring-hateoas/docs/3.1.2/reference/html/) — 표현 모델·`methodOn` 제약·전달 헤더·빈 컬렉션 처리와 HAL-FORMS 동작 템플릿.
- [Spring HATEOAS 3.2.0 HalConfiguration](https://github.com/spring-projects/spring-hateoas/blob/3.2.0/src/main/java/org/springframework/hateoas/mediatype/hal/HalConfiguration.java) — 단일 링크의 기본 표현과 관계별 배열 정책.
- [Spring HATEOAS 3.2.0 Media types](https://github.com/spring-projects/spring-hateoas/blob/3.2.0/src/main/asciidoc/mediatypes.adoc) — HAL 표현과 HAL-FORMS 동작 템플릿.
- [HATEOAS 3.1.2 CollectionModel 소스](https://github.com/spring-projects/spring-hateoas/blob/3.1.2/src/main/java/org/springframework/hateoas/CollectionModel.java) — 빈 CollectionModel의 원소 타입 추론과 fallback type.
- [3.1.2 빈 컬렉션 처리 문서](https://github.com/spring-projects/spring-hateoas/blob/3.1.2/src/main/asciidoc/server.adoc) — empty 타입 지정과 withFallbackType 사용.
- [Spring HATEOAS 3.2.0 HalModelBuilder](https://raw.githubusercontent.com/spring-projects/spring-hateoas/3.2.0/src/main/java/org/springframework/hateoas/mediatype/hal/HalModelBuilder.java) — 원소 타입을 지정한 빈 컬렉션을 HAL의 `_embedded`에 포함하는 방법.
