---
category: "Spring/API 설계와 문서화"
tags: ["spring", "openapi", "swagger", "springdoc", "api-docs"]
aliases: ["OAS"]
updated: 2026-12-01
---

# OpenAPI와 Swagger 문서화

## 핵심 정의
OpenAPI Specification(OAS)은 HTTP API의 경로·메서드·입출력 스키마·인증 방식을 JSON이나 YAML로 표현하는 표준이다. 특정 구현 언어에 종속되지 않는다. Swagger는 규격의 이전 이름이며 Swagger UI와 Swagger Editor 같은 도구에 남아 있다.

Spring Boot에서 `springdoc-openapi`는 컨트롤러를 읽어 런타임에 OpenAPI 3 문서를 생성한다. Swagger UI는 그 문서를 읽어 API를 탐색하고 호출할 수 있게 보여 준다.

Boot 3.x는 springdoc 2.x, Boot 4.x는 3.x 계열을 쓴다. 예제 구성은 Boot 4.1.1·springdoc 3.1.1과 Boot 4.2.0·springdoc 3.2.1에서 확인했다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 컨트롤러에서 Swagger UI까지의 문서 경로
    accDescr: springdoc이 매핑과 DTO에서 명세를 조립한다. 브라우저의 Swagger UI는 생성된 문서를 요청해 그 안의 경로와 스키마를 보여 준다.
    C["컨트롤러 · DTO"] --> E["springdoc"]
    E --> J["OpenAPI 문서<br/>/v3/api-docs"]
    U["Swagger UI"] -->|문서 요청| J
    J -->|응답| V["경로와 스키마 표시"]
```

- 문서 생성을 요청하면 springdoc이 컨트롤러의 경로·메서드·요청/응답 타입과 Bean Validation 제약을 읽어 스키마를 조립한다. JSON 문서는 `/v3/api-docs`, YAML 문서는 `/v3/api-docs.yaml`에서 볼 수 있다.
- `@Operation`, `@ApiResponse`, `@Parameter`, `@Schema` 같은 springdoc/swagger 애노테이션으로 자동 추론이 부족한 부분(설명, 예시 값, 에러 응답 목록)을 보강한다.
- `GroupedOpenApi` 빈으로 경로 패턴별 문서 그룹(예: 관리자 API, 공개 API)을 분리할 수 있다.
- SecurityScheme은 인증 방식의 문서 선언이고 SecurityRequirement가 적용 대상을 표현한다. 실제 인증·인가는 Spring Security가 별도로 강제해야 한다. 아래 예제는 모든 연산에 bearerAuth를 선언하므로 실제 익명 허용 API는 해당 연산의 문서 security도 재정의한다.

OpenAPI 3.1.1에서 `security` 배열의 항목 사이는 OR이고, 한 항목 안에 나열한 보안 방식 사이는 AND다. 토큰과 API 키를 모두 요구하려는데 배열 항목을 두 개로 나누면 문서는 둘 중 하나만 요구하는 계약이 된다.

| 연산의 `security` 선언 | 문서상 의미 |
|---|---|
| `[{bearerAuth: [], apiKey: []}]` | 두 인증 방식 모두 필요 |
| `[{bearerAuth: []}, {apiKey: []}]` | 둘 중 하나면 됨 |
| `[]` | 상위 보안 요구를 제거 |
| `[{}, {bearerAuth: []}]` | 익명 접근도 허용 |

이 선언을 바꿔도 서버의 접근 제어는 바뀌지 않는다. 생성된 문서의 의미와 실제 익명·인증 실패 응답을 함께 확인한다.

### 공개 그룹 하나만 요청하기

`GET /v3/api-docs/public`으로 공개 그룹에 실린 경로를 조회한다. Boot 4.2.0과 springdoc 3.2.1에서 회원 조회와 내부 상태 조회를 각각 하나씩 등록했다.

| 조회한 문서 | 공개 회원 조회 | 내부 상태 조회 |
|---|---|---|
| 기본 `/v3/api-docs` | 표시 | 표시 |
| 공개 그룹 `/v3/api-docs/public` | 표시 | 제외 |

그룹의 `paths`에는 `/api/public/members/{id}`만 있었다. 접근 제어를 따로 두지 않은 이 예에서 내부 경로 `GET /api/internal/status`를 직접 호출하면 여전히 200과 `ready`가 돌아왔다. 그룹에 포함할 경로는 다음 빈이 결정한다.

```java
@Bean
GroupedOpenApi publicApi() {
    return GroupedOpenApi.builder()
            .group("public")
            .pathsToMatch("/api/public/**")
            .build();
}
```

같은 설정 클래스에서 명세의 제목·버전과 공통 인증 요구도 따로 지정할 수 있다.

```java
@Bean
OpenAPI apiInfo() {
    var bearer = new SecurityScheme()
            .type(SecurityScheme.Type.HTTP)
            .scheme("bearer")
            .bearerFormat("JWT");
    return new OpenAPI()
            .info(new Info().title("Member API").version("v1"))
            .components(new Components().addSecuritySchemes("bearerAuth", bearer))
            .addSecurityItem(new SecurityRequirement().addList("bearerAuth"));
}
```

## 실무 관점
- **운영 환경 노출 차단**: `/v3/api-docs`, `/swagger-ui.html`은 API 구조(엔드포인트, 파라미터, 내부 DTO 필드명)를 그대로 드러낸다. 운영 환경에서는 `springdoc.api-docs.enabled=false` / `springdoc.swagger-ui.enabled=false` 프로필 분리 또는 인증이 걸린 경로 뒤로 숨겨야 한다. 이를 누락해 내부 스키마가 공개 인터넷에 노출되는 사고가 실무에서 반복적으로 발생한다.
- **code-first와 contract-first**: 코드 기반 생성은 중복 작성을 줄이지만 커스텀 직렬화·검증 그룹·조건부 응답·보안 실패·예외 응답까지 완전히 추론하지 못한다. 미리 합의할 계약이 있다면 spec-first와 생성 도구를 고려하고 어느 방식이든 실제 응답을 계약과 검증한다.
- JPA 엔티티를 응답 타입으로 쓰면 영속 모델의 변경이 API 스키마에 반영될 수 있다. 회원 응답이 `id`, `name`만 제공한다면 두 필드를 가진 DTO를 두고 실제 JSON과 문서 스키마를 대조한다. 직렬화 설정과 연관 매핑에 따라 노출되는 필드는 달라진다.
- **버전 관리**: `GroupedOpenApi`로 `/v1`, `/v2` 그룹을 나누거나 별도 문서를 유지해 하위 호환성 깨짐을 문서 diff로 조기에 감지할 수 있다. CI에 OpenAPI diff 도구(openapi-diff 등)를 붙여 breaking change를 병합 전에 잡는 팀도 많다.
- **성능**: 문서는 최초 요청 시 캐시되어 재계산 비용은 크지 않지만, 컨트롤러 수가 매우 많은 모놀리스에서는 기동 시 스캔 비용이 늘어날 수 있어 `springdoc.packages-to-scan`으로 스캔 범위를 좁히는 것이 도움이 된다.

## 심화 Q&A

### Q. code-first(springdoc) 방식에서 API 계약이 실제 구현과 어긋날 위험은 없는가?
A. 어긋날 수 있다. 애노테이션의 수동 응답 스키마, Object/제네릭 타입, 커스텀 Jackson 직렬화, 런타임 조건과 필터 응답은 문서와 다를 수 있다. MockMvc 등으로 성공·실패 응답을 생성된 스키마에 대조하고, 의도한 계약과 문서 변경도 별도로 리뷰한다.
### Q. 제네릭 타입이나 다형성(polymorphic) DTO는 OpenAPI 스키마로 어떻게 표현되는가?
응답 하나가 여러 형태를 가질 때 `oneOf`를 쓰면 **정확히 한 분기**만 만족해야 한다. 예를 들어 A는 정수 `id`, B는 문자열 `name`을 필수로 하고 두 분기 모두 추가 필드를 허용한다고 하자.

| 응답에 있는 필드 | 일치하는 분기 | `oneOf` |
|---|---|---|
| `id`만 | A | 통과 |
| `name`만 | B | 통과 |
| `id`와 `name` 모두 | A, B | 실패 |

마지막 행의 실제 본문 예는 `{"id":12,"name":"Kim"}`이다.

`anyOf`라면 마지막 응답도 통과한다. 두 종류를 배타적으로 구분하려면 각 분기가 요구하는 타입 구분값을 서로 다르게 제한할 수 있다. `discriminator`는 소비자가 분기를 고르는 데 쓰는 힌트이며, 둘 다 만족한 응답의 검증 결과를 바꾸지 않는다.

### Q. Swagger UI를 운영 환경에서 완전히 끄지 않고 안전하게 유지하려면 어떻게 해야 하는가?
A. 별도 인증이 걸린 관리자 경로로 이동시키거나, `SecurityFilterChain`에서 해당 경로를 인증된 사용자(내부 IP 대역, 사내 SSO 등)에게만 허용하도록 명시적으로 제한한다. 완전히 끄는 것이 가장 안전하지만, 파트너사에 API 명세를 실시간으로 공유해야 하는 경우 이런 접근 제어형 절충안을 쓴다.
### Q. OpenAPI 3.1은 3.0과 무엇이 다르고, springdoc 적용 시 주의할 점은?
A. OpenAPI 3.1의 기본 Schema Object 방언은 JSON Schema Draft 2020-12에 OpenAPI 어휘를 더한다. 예를 들어 3.0의 `nullable`은 `type: [string, "null"]`로 표현할 수 있다. 문서에서는 `jsonSchemaDialect`, 스키마 리소스 루트에서는 `$schema`로 방언을 지정한다. 생성기와 검증기가 지원하는 방언을 확인한다.

검증 범위에 따라 공식 3.1 이상 문서 구조 스키마(`schema`)와 `schema-base`를 고른다. `schema`는 문서의 구조를 확인하고 `schema-base`는 OpenAPI 기본 방언의 Schema Object 내부까지 검사한다.

OpenAPI 3.2.1은 `text/event-stream` 같은 순차 응답의 각 이벤트를 `itemSchema`로 기술할 수 있다. SSE는 파싱한 이벤트의 `data`를 문자열로 다루므로, 그 안의 JSON 구조를 `contentSchema`로 문서화해도 기본 검증기가 자동으로 파싱하거나 검사하지는 않는다. 실행 계약에서 필요하면 이벤트 파싱과 내부 JSON 검증을 별도로 실행한다. `itemSchema`를 쓰는 계약은 생성기와 소비 도구가 OpenAPI 3.2를 지원하는지 확인한다.
### Q. 대규모 API에서 문서를 어떻게 그룹핑하는 것이 실무적으로 유리한가?
A. 소비자별 권한·계약이 다르면 소비 주체별로, 하나의 소비자가 여러 도메인을 탐색한다면 도메인별로 나눌 수 있다. 그룹 필터는 문서에 포함할 경로를 고르는 기능이며 실제 API·필드 접근 제어가 아니다. 공유 스키마에 민감 필드가 섞이지 않는지 생성 결과를 확인한다.
### Q. 문서화 애노테이션(`@Operation`, `@Schema`)이 코드 곳곳에 흩어지면서 컨트롤러 가독성이 떨어지는 문제는 어떻게 완화하는가?
A. `@Operation(summary = ...)` 같은 짧은 설명은 컨트롤러에 남기되, 긴 설명이나 예시 페이로드는 별도 상수 클래스나 `.properties`/YAML 리소스로 분리해 참조하는 방식을 쓴다. 또는 DTO 레벨에 `@Schema`를 몰아서 선언하고 컨트롤러 메서드에는 최소한의 애노테이션만 남기면 관심사가 분리된다.

## 관련 개념
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [전역 예외 처리와 ControllerAdvice](../웹%20심화/전역%20예외%20처리와%20ControllerAdvice.md)
- [Spring Data REST](../데이터%20접근%20심화/Spring%20Data%20REST.md)

## 참고 자료

OpenAPI 3.1·3.2.1과 springdoc 3.1.1·3.2.1을 기준으로 한다.

- [springdoc 공식 문서](https://springdoc.org/) — springdoc와 Boot 호환 계열·애노테이션·그룹·캐시·엔드포인트.
- [OpenAPI 3.1.1 명세](https://spec.openapis.org/oas/v3.1.1.html) — Schema Object 방언·다형성, Security Requirement의 AND·OR·익명 접근, Operation의 상위 보안 요구 재정의.
- [OpenAPI 3.2.1 명세](https://spec.openapis.org/oas/v3.2.1.html) — 순차 미디어 타입의 `itemSchema`·SSE `contentSchema`의 기본 검증 범위.
- [OpenAPI 공식 검증 스키마](https://spec.openapis.org/oas/) — `schema`와 `schema-base`의 Schema Object 검사 범위.
