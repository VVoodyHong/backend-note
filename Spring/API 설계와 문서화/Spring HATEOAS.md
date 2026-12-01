---
category: "Spring/API 설계와 문서화"
tags: ["spring", "hateoas", "rest", "hypermedia", "spring-mvc"]
updated: 2026-12-01
---

# Spring HATEOAS

## 핵심 정의
HATEOAS(Hypermedia As The Engine Of Application State)는 REST 응답에 다음에 사용할 수 있는 리소스와 동작의 링크를 포함하는 제약이다. 예를 들어 회원 응답에 자기 주소인 `self`와 주문 목록인 `orders`의 링크가 있으면, 클라이언트는 다음 URL을 조립할 필요 없이 관계 이름을 보고 링크를 따른다.

직접 작성한 `@RestController`에서는 Spring HATEOAS의 `EntityModel`·`CollectionModel`로 응답 데이터를 감싸고, `Link`·`WebMvcLinkBuilder`로 링크를 붙인다. 공통 타입은 `RepresentationModel`이다. 저장소 자체를 HTTP로 노출하는 경로는 [[Spring Data REST]]에서 다룬다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 회원의 단건 표현과 목록 표현
    accDescr: 단건 HAL은 회원 모델의 self와 orders 링크를 담는다. 목록에서는 항목별 링크에 목록·페이지 링크를 더한다. 클라이언트는 orders 링크를 따라 다음 요청을 보낸다.
    A["MemberDto"] --> B["EntityModel&lt;MemberDto&gt;<br/>self · orders 링크"]
    B -->|단건| Hal["HAL 응답"]
    B -->|목록의 각 항목| C["CollectionModel 또는 PagedModel<br/>목록·페이지 링크 추가"]
    C --> Hal
    Hal --> D["클라이언트가 orders 관계의<br/>href로 다음 요청"]
```

- 아래 예제는 `methodOn`으로 회원 조회 메서드를 지정하고, `linkTo`와 `withSelfRel()`로 자기 링크를 만든다. `get(12L)`에 대응하는 경로는 `/members/12`다. 매핑을 바꾸면 링크도 새 경로를 따른다.
- `RepresentationModelAssembler<T, D>` 인터페이스를 구현해 도메인 객체 → 하이퍼미디어 모델 변환 로직을 한 곳에 모으는 것이 관례다.
- 미디어 타입은 기본 HAL(`application/hal+json`) 외에 폼 정보를 포함한 HAL-FORMS, Collection+JSON, UBER 등을 선택할 수 있다. `@EnableHypermediaSupport`로 지원 포맷을 선언한다.
- Affordance API(`Affordances`)를 쓰면 링크에 "이 리소스에 대해 PUT/DELETE도 가능하다"는 메타데이터(HAL-FORMS의 `_templates`)까지 표현할 수 있다.

```java
@RestController
class MemberController {

    @GetMapping("/members/{id}")
    public EntityModel<MemberDto> get(@PathVariable("id") Long id) {
        MemberDto dto = memberService.find(id);
        return EntityModel.of(dto,
            linkTo(methodOn(MemberController.class).get(id)).withSelfRel(),
            linkTo(methodOn(OrderController.class).findByMember(id)).withRel("orders"));
    }
}
```

### 회원 링크를 따라 주문 목록을 읽는 두 요청

`OrderController.findByMember`는 `/members/{id}/orders`에 매핑하고 주문 41번과 42번을 반환하도록 했다. 주문 DTO에는 `@Relation(collectionRelation = "orders")`를 지정했다. HAL을 지원하는 Spring HATEOAS 3.2.0과 MockMvc에서 두 요청 모두 `Accept: application/hal+json`으로 보냈다.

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

첫 응답을 받을 때까지 주문 컨트롤러 본문은 한 번도 실행되지 않았고, 두 번째 응답을 받은 뒤에는 한 번 실행됐다. 응답에 링크를 **만드는 것**과 클라이언트가 그 링크를 **따라가는 것**을 나누어 볼 수 있다.

## 실무 관점
- **선택 기준**: 클라이언트가 링크와 relation의 의미를 해석해야 탐색 결합도를 줄일 수 있다. 고정 URL만 사용하는 클라이언트에서는 링크 생성 비용을 정당화할 요구가 있는지 먼저 확인한다.
- **그럼에도 쓰는 상황**: API 소비자가 다양하고 서버 주도로 워크플로우를 유연하게 바꿔야 하는 내부 플랫폼 API, 또는 리소스 상태에 따라 가능한 동작이 달라지는 상태 기계형 도메인(주문 상태별 취소/환불 가능 여부 등)에서는 `_links`로 "지금 가능한 동작"을 클라이언트에 알려주는 것이 URL 하드코딩보다 결합도를 낮춘다.
- **URL 결합도 감소**: 메서드 이름·인자 변경은 링크 작성 코드의 컴파일 오류로 드러날 수 있고 매핑 문자열만 바꾸면 링크가 새 URL을 따른다. 경로 변경 자체가 컴파일 오류를 내는 것은 아니다. methodOn은 반환 타입 등 프록시 생성 제약이 있어 모든 메서드에 적용할 수 있는 방식은 아니다.
- **목록의 링크 조립** — `methodOn(...)`은 실제 메서드를 실행하지 않고 URL을 만들 호출 정보를 캡처한다. 각 항목을 변환하는 assembler에서 서비스나 리포지토리를 호출하면 목록 크기만큼 조회가 반복될 수 있다. 조회는 서비스에서 묶고, assembler는 이미 읽은 객체에 링크를 붙인다. 관련 비용은 [[N+1 문제]]에서 다룬다.
- **포맷과 URL**: HAL은 링크·embedded 리소스를, HAL-FORMS는 동작·입력 메타데이터를 표현한다. 소비자가 지원하는 형식으로 정한다. 프록시 뒤의 절대 URL은 신뢰 경계에서 정리한 Forwarded 헤더를 사용하고, 외부 입력을 그대로 신뢰해 호스트가 바뀌지 않도록 한다.
### 빈 목록을 HAL로 표현하기

주문이 없어도 빈 컬렉션의 원소 타입을 알려 주면 Spring이 타입별 `RepresentationModelProcessor`를 선택할 수 있다. Spring HATEOAS 3.2.0에서 같은 self 링크를 붙인 두 모델을 직렬화했다.

```java
// 빈 컬렉션의 원소 타입 지정
CollectionModel.empty(OrderDto.class);

// 빈 목록을 embedded 리소스로 명시
HalModelBuilder.emptyHalModel()
    .embed(List.of(), OrderDto.class);
```

첫 번째 모델의 JSON에는 `_links`만 있었다. 두 번째 빌더에 링크를 더해 `build()`하면 위 DTO의 `@Relation`에 따라 빈 배열 `"_embedded": {"orders": []}`도 보인다. [[Spring Data REST#검색 결과가 0건일 때|저장소 검색 엔드포인트]]도 빈 배열을 내려줄 수 있다. 컨트롤러를 직접 작성한다면 빈 결과에서 클라이언트가 읽을 필드를 응답 계약에 포함한다.

## 심화 Q&A

### Q. Spring HATEOAS와 Spring Data REST의 근본적인 차이는 무엇인가?
A. Spring Data REST는 내장 범용 컨트롤러를 통해 저장소를 HTTP 리소스로 노출한다. 저장소마다 새 컨트롤러 클래스를 생성하는 뜻은 아니다. Spring HATEOAS는 직접 작성한 API에 표현 모델·링크·하이퍼미디어 지원을 추가하는 라이브러리다.
### Q. HAL과 HAL-FORMS의 차이는 실무에서 어떤 의미를 가지는가?
회원 12의 이름을 바꾸는 동작을 생각해 보자. 위 예제의 자기 링크에 `PATCH` 동작을 추가하고, 이름을 `rename`, 쓰기 가능한 입력 필드를 `name`으로 지정했다. 같은 `GET /members/12`에 요청의 `Accept`만 바꿔 Spring HATEOAS 3.1.2와 3.2.0의 응답을 비교했다.

| 요청한 표현 | 서버가 알려 준 정보 |
|---|---|
| HAL | `_links.self.href`는 `/members/12`다. `orders` 링크도 있지만 이름 변경에 쓸 메서드·입력 필드는 없다. |
| HAL-FORMS | 같은 링크에 더해 `_templates.rename`이 생긴다. 메서드는 `PATCH`, 입력 속성은 `name`이다. |

각 미디어 타입은 `application/hal+json`, `application/prs.hal-forms+json`이다. `PATCH` 핸들러 등록과 표현에 동작 정보를 붙이는 일은 별개다. 클라이언트가 템플릿을 읽으면 이름 입력 폼을 구성할 수 있다.

### Q. 상태별 링크와 Affordance 메타데이터는 어떻게 활용하는가?
A. 상태별 취소·결제 링크를 제공하면 클라이언트가 현재 가능한 동작을 발견할 수 있다. Spring의 Affordance API는 여기에 메서드·입력 등 동작 메타데이터를 붙인다. 링크 숨김은 인가가 아니며 응답 이후 상태가 달라질 수도 있으므로 실행 API에서 권한과 상태 전이를 다시 검증한다.
### Q. 하이퍼미디어 응답을 테스트할 때 일반 JSON 응답 테스트와 무엇이 다른가?
A. 필드 값 검증 외에 `_links.self.href`, `_links.orders.href` 같은 링크의 존재와 URL 패턴을 함께 검증해야 한다. MockMvc의 `jsonPath("$._links.self.href")` 검증이나 Spring HATEOAS가 제공하는 `LinkDiscoverer`를 활용해 링크 relation 이름으로 링크를 찾아 검증하는 방식이 흔히 쓰인다. 링크 relation 이름이 오타로 잘못 바뀌면 클라이언트가 조용히 해당 기능을 잃어버리므로 이 부분 테스트를 누락하기 쉽다.
### Q. 클라이언트가 `_links`를 전혀 활용하지 않는 조직에서도 Spring HATEOAS 도입을 정당화할 수 있는 경우가 있는가?
경로 변경에 대응하려는 목적이라면 실제 클라이언트가 무엇을 쓰는지 본다. 위 회원 응답에서 읽은 `orders.href`를 따라가는 클라이언트는 경로가 바뀌어도 같은 관계를 찾을 수 있다. `"/members/" + id + "/orders"`를 직접 조립하는 클라이언트에는 이전 경로를 유지하거나 별도로 이전할 계약이 필요하다.

## 관련 개념
- [Spring Data REST](../데이터%20접근%20심화/Spring%20Data%20REST.md)
- [전역 예외 처리와 ControllerAdvice](../웹%20심화/전역%20예외%20처리와%20ControllerAdvice.md)
- [N+1 문제](../데이터%20접근과%20트랜잭션/N+1%20문제.md) — 회원마다 링크를 조립할 때 추가 조회가 생긴다면 SQL 횟수부터 확인한다.

## 참고 자료

- [Spring HATEOAS 3.1.2 Reference](https://docs.spring.io/spring-hateoas/docs/3.1.2/reference/html/) — 표현 모델·`methodOn` 제약·전달 헤더·빈 컬렉션 처리와 HAL-FORMS 동작 템플릿.
- [Spring HATEOAS 3.2.0 Media types](https://github.com/spring-projects/spring-hateoas/blob/3.2.0/src/main/asciidoc/mediatypes.adoc) — HAL 표현과 HAL-FORMS 동작 템플릿.
- [HATEOAS 3.1.2 CollectionModel 소스](https://github.com/spring-projects/spring-hateoas/blob/3.1.2/src/main/java/org/springframework/hateoas/CollectionModel.java) — 빈 CollectionModel의 원소 타입 추론과 fallback type.
- [3.1.2 빈 컬렉션 처리 문서](https://github.com/spring-projects/spring-hateoas/blob/3.1.2/src/main/asciidoc/server.adoc) — empty 타입 지정과 withFallbackType 사용.
