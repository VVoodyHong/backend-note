---
category: "Spring/API 설계와 문서화"
tags: ["spring", "openapi", "swagger", "springdoc", "api-docs"]
aliases: ["OAS"]
updated: 2026-12-20
---

# OpenAPI와 Swagger 문서화

## 핵심 정의
OpenAPI Specification(OAS)은 HTTP API의 경로·메서드·입출력 스키마·인증 방식을 JSON이나 YAML로 표현하는 표준이다. 특정 구현 언어에 종속되지 않는다. Swagger는 규격의 이전 이름이며 Swagger UI와 Swagger Editor 같은 도구에 남아 있다.

Spring Boot에서 `springdoc-openapi`는 컨트롤러의 경로와 요청·응답을 담는 데이터 전달 객체(Data Transfer Object, DTO) 등을 읽어 실행 중에 OpenAPI 3 문서를 생성한다. Swagger UI는 그 문서를 읽어 API를 탐색하고 호출할 수 있게 보여 준다. 화면에 기본값이 있더라도 [[#문서에 적힌 기본값은 요청에서 언제 채워질까?|호출자가 값을 생략하면 서버가 무엇을 받는지]]는 따로 확인한다.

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
- `SecurityScheme`으로 인증 방식을 선언하고 `SecurityRequirement`로 적용 대상을 지정한다. 실제 요청의 인증·인가는 Spring Security 등에서 별도로 처리한다.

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

같은 설정 클래스에서 다음 빈을 추가하면 공개 그룹에도 문서 최상위에 `bearerAuth` 요구가 생긴다. `info.version`의 `v1`은 회원 API의 버전이다. 문서가 따르는 OpenAPI 규격의 버전은 별도 필드 `openapi`에서 읽는다.

```java
@Bean
OpenAPI apiInfo() {
    var bearer = new SecurityScheme()
            .type(SecurityScheme.Type.HTTP)
            .scheme("bearer")
            .bearerFormat("JWT");
    var components = new Components().addSecuritySchemes("bearerAuth", bearer);
    var auth = new SecurityRequirement().addList("bearerAuth");
    return new OpenAPI()
            .info(new Info().title("Member API").version("v1"))
            .components(components)
            .addSecurityItem(auth);
}
```

#### 회원 조회 한 곳만 익명으로 열려 있다면

Boot 4.2.1과 springdoc 3.2.1에서 회원 조회 메서드의 애노테이션만 바꿨다. 컨트롤러 클래스에는 보안 요구를 선언하지 않았다. 기본 문서와 공개 그룹 문서에서 모두 `/api/public/members/{id}`의 `get`을 확인했다.

- `@Operation(security = {})`로는 연산에 `security` 필드가 생성되지 않았다. 최상위의 토큰 요구가 남는다.
- 값 없이 `@SecurityRequirements`를 붙이면 연산에 `"security": []`가 생겨 토큰 요구를 해제한다.

실제 접근 제어는 바꾸지 않았다. MockMvc로 토큰 없이 회원 12를 조회하면 두 경우 모두 200이었다. 두 번째 문서가 이 API의 동작과 일치한다.

## 실무 관점
- **문서 공개 범위** — 공개하지 않는 배포에서는 `springdoc.api-docs.enabled=false`와 `springdoc.swagger-ui.enabled=false`로 문서 생성과 UI를 각각 끌 수 있다. 문서를 제공한다면 UI 주소와 JSON·YAML 원본, 그룹별 문서 경로의 접근 권한을 함께 확인한다.
- **계약과 구현의 순서** — 코드가 먼저라면(code-first) 컨트롤러에서 문서를 생성해 중복을 줄인다. 소비자와 계약을 먼저 합의한다면(contract-first) 명세를 기준으로 서버와 클라이언트가 같은 예시를 처리하는지 확인한다.
- JPA 엔티티를 응답 타입으로 쓰면 영속 모델의 변경이 API 스키마에 반영될 수 있다. 회원 응답이 `id`, `name`만 제공한다면 두 필드를 가진 DTO를 두고 실제 JSON과 문서 스키마를 대조한다. 직렬화 설정과 연관 매핑에 따라 노출되는 필드는 달라진다.
- **버전 관리** — `/v1`과 `/v2`를 별도 그룹으로 생성하고 두 문서에서 필수 필드와 허용값이 어떻게 달라졌는지 비교한다. 기존 클라이언트가 실제 응답도 읽는지 시험한다.
- **성능** — 문서 캐시를 사용한다면 처음 문서를 생성하는 요청과 캐시된 문서를 반환하는 요청의 지연을 나눠 본다. `springdoc.packages-to-scan`으로 탐색을 줄였다면 필요한 경로가 빠지지 않았는지 확인한다.

### 문서에 적힌 기본값은 요청에서 언제 채워질까?

`POST /orders/preview`에서 `@Valid`로 검증하는 요청 DTO다. 서버는 미리보기에 사용한 `pageSize`를 JSON으로 돌려준다.

```java
record PreviewInput(
        @Schema(defaultValue = "2") @Min(1) Integer pageSize) {}
```

Boot 4.2.0·springdoc 3.2.1이 생성한 OpenAPI 3.1 요청 스키마에는 `default: 2`, `minimum: 1`이 기록됐다. 역직렬화·검증 뒤 누락된 값을 `2`로 채우는 코드만 달리해 같은 요청을 보냈다.

첫 요청은 빈 객체 `{}`다. 이어 `{"pageSize": 5}`와 `{"pageSize": 0}`을 보냈다. 각 칸은 HTTP 상태와 응답의 `pageSize`를 함께 표시한다.

| 입력 | 그대로 응답 | 누락 시 2 적용 |
|---|---|---|
| 누락 | 200 · `null` | 200 · `2` |
| 5 | 200 · `5` | 200 · `5` |
| 0 | 400 · 검증 실패 | 400 · 검증 실패 |

두 구성의 요청 스키마는 같았다. `default`를 문서에 적어도 서버가 값을 채워 주지는 않는다. 생략한 필드는 `@Min(1)` 검증을 통과했고 `0`은 기본값을 채우는 코드에 도달하기 전에 거부됐다.

[[REST와 GraphQL과 gRPC 비교#주문 목록의 기본값은 어디에서 채워질까?|GraphQL 실행기가 기본값을 채우는 주문 예]]에서는 누락된 변수와 명시한 `null`이 리졸버에 어떻게 전달되는지 확인한다.

#### 본문이 없을 때와 `pageSize`가 `null`일 때

같은 DTO를 `@Valid @RequestBody PreviewInput`으로 받은 뒤 `pageSize`가 `null`이면 2를 넣었다. Boot 4.2.1과 springdoc 3.2.1이 생성한 OpenAPI 3.1.0에서 **요청 본문은 필수지만 `pageSize` 필드는 선택**이다. 다음은 `application/json` 요청에 대해 생성된 계약과 MockMvc 응답을 비교한 결과다.

| 요청 본문 | 생성된 계약 | 서버 응답 |
|---|---|---|
| 본문 없음 | 본문 필수 | 400 |
| `{}` | 허용 | 200 · 2 |
| `{"pageSize":null}` | 타입 불일치 | 200 · 2 |

`PreviewInput` 스키마를 JSON Schema 2020-12로 검사하면 생략한 필드는 통과한다. 값을 보내면 `type: integer`를 만족해야 하므로 `null`은 실패한다. 서버는 두 JSON을 같은 Java `null`로 받아 둘 다 기본값을 적용했다.

생략과 명시적 `null`을 모두 허용하려면 위 DTO의 `pageSize`에 두 타입을 선언한다.

```java
public record PreviewInput(
    @Schema(defaultValue = "2", types = {"integer", "null"})
    @Min(1) Integer pageSize) {}
```

다시 생성한 문서의 `type`은 `["integer", "null"]`이었다. 이제 스키마 검사에서도 `{}`와 `{"pageSize":null}`은 통과하고 `{"pageSize":0}`은 실패했다. 서버 코드는 그대로다.

## 심화 Q&A

### Q. 문서에 똑같이 `default: 2`가 적힌 쿼리도 다르게 동작할까?
`pageSize`를 생략하면 `/preview`는 `null`을, `/orders`는 2를 받는다. 기본값을 OpenAPI 스키마에만 적었는지 Spring MVC의 요청 인자에도 지정했는지에 따라 결과가 다르다.

Boot 4.2.1과 springdoc 3.2.1에서 두 GET 메서드의 `pageSize`는 모두 기본값이 2인 선택적 정수(`int32`)로 문서화됐다. 두 메서드는 받은 값을 그대로 돌려준다. 아래는 컨트롤러의 파라미터 선언이다.

```java
// GET /preview
@Parameter(schema = @Schema(
    type = "integer", format = "int32", defaultValue = "2"))
@RequestParam(required = false) Integer pageSize

// GET /orders
@RequestParam(defaultValue = "2") Integer pageSize
```

| 쿼리 | `/preview` | `/orders` |
|---|---|---|
| 생략 또는 `?pageSize=` | 200 · `null` | 200 · 2 |
| `?pageSize=0` | 200 · 0 | 200 · 0 |
| `?pageSize=abc` | 400 | 400 |

`@Schema`는 문서에 기본값을 적는다. `@RequestParam`의 기본값은 Spring MVC가 인자를 만들 때 적용한다. 앞의 요청 본문과 달리 여기에는 `@Min(1)`이 없어 0도 받는다. 문서 변경을 검토할 때는 누락·빈 값·잘못된 타입을 실제로 보낸 결과와 대조한다.

### Q. `Envelope<?>`만으로 회원 응답을 검증할 수 있을까?
와일드카드만으로는 `data` 안의 회원 필드까지 검사할 수 없다. `record Envelope<T>(T data) {}`로 회원을 감싼 두 API가 모두 `{"data":{"id":12,"name":"Jin"}}`을 반환했다. Boot 4.2.1과 springdoc 3.2.1에서 생성한 OpenAPI 3.1.0의 `data`는 달랐다.

- `Envelope<MemberDto>`는 `MemberDto` 스키마를 참조한다. `id`와 `name`의 타입까지 알 수 있다.
- `Envelope<?>`는 `data`의 스키마가 `{}`였다. 이 계약만으로 회원의 필드 타입을 검증할 수 없다.

### Q. 두 응답 스키마를 모두 만족하면 왜 `oneOf`에서 실패할까?

`oneOf`는 정확히 한 분기만, `anyOf`는 한 분기 이상을 만족해야 한다. A는 정수 `id`, B는 문자열 `name`을 필수로 하고 둘 다 추가 필드를 허용한다. 위 회원 응답의 `data`만 꺼내 필드를 하나씩 빼 보자.

| 입력 | 일치 | `oneOf` | `anyOf` |
|---|---|---|---|
| `id`와 `name` | A, B | 실패 | 통과 |
| `id`만 | A | 통과 | 통과 |
| `name`만 | B | 통과 | 통과 |
| `{}` | 없음 | 실패 | 실패 |

두 종류를 배타적으로 구분하려면 각 분기가 요구하는 타입 구분값을 서로 다르게 제한한다. `discriminator`는 소비자가 분기를 고르는 데 쓰는 힌트다. 두 분기를 모두 만족한 응답의 검증 결과를 바꾸지 않는다.

### Q. Swagger UI를 열어 둔다면 어떤 경로까지 검사할까?
Swagger UI 화면과 화면이 읽는 그룹별 JSON 경로를 모두 검사한다. 공유 대상과 그룹에 맞춰 각 경로에 인증·인가를 적용한다. 예를 들어 파트너 계정으로 공개 그룹을 열고, 로그아웃한 뒤 같은 JSON URL에 직접 요청해 접근이 거부되는지 확인한다. 문서가 설명하는 실제 API의 권한도 별도로 검증한다.

### Q. OpenAPI 3.1 문서에서 어떤 스키마를 검사할까?
OpenAPI 3.1의 기본 Schema Object 방언은 JSON Schema Draft 2020-12에 OpenAPI 어휘를 더한다. 예를 들어 3.0의 `nullable`은 `type: [string, "null"]`로 표현할 수 있다. 문서에서는 `jsonSchemaDialect`, 스키마 리소스 루트에서는 `$schema`로 방언을 지정한다. 생성기와 검증기가 지원하는 방언을 확인한다.

검증 범위에 따라 공식 3.1 이상 문서 구조 스키마(`schema`)와 `schema-base`를 고른다. `schema`는 문서의 구조를 확인하고 `schema-base`는 OpenAPI 기본 방언의 Schema Object 내부까지 검사한다.

### Q. springdoc 3.2.1이 만드는 문서도 OpenAPI 3.2일까?
이 버전의 기본 출력은 OpenAPI 3.1이고 설정으로 3.0과 3.1을 선택할 수 있다. 순차 응답을 문서화할 때는 생성된 문서의 `openapi` 값과 소비 도구의 지원 버전을 먼저 확인한다.

OpenAPI 3.2.1은 `text/event-stream` 같은 순차 응답의 각 이벤트를 `itemSchema`로 기술할 수 있다. SSE는 파싱한 이벤트의 `data`를 문자열로 다루므로, 그 안의 JSON 구조를 `contentSchema`로 문서화해도 기본 검증기가 자동으로 파싱하거나 검사하지는 않는다. 실행 계약에서 필요하면 이벤트 파싱과 내부 JSON 검증을 별도로 실행한다.

### Q. 공개 그룹에 회원 조회만 넣으면 필요한 필드만 보일까?
경로 필터는 노출할 필드를 고르지 않는다. 파트너용 응답이 `id`와 `name`만 제공한다면 별도 DTO를 사용하고, 생성된 그룹 문서에서 그 DTO와 참조하는 스키마까지 확인한다. 소비자별로 계약이나 권한이 다르면 소비자별로, 같은 소비자가 여러 도메인을 탐색한다면 도메인별로 그룹을 나눌 수 있다.

### Q. 컨트롤러와 DTO에는 각각 어떤 설명을 남길까?
컨트롤러의 `@Operation`에는 요청이 하는 일을, 요청 DTO의 `@Schema`에는 필드의 의미와 입력 예를 둔다. 예를 들어 ‘주문 미리보기’는 연산에, `pageSize`의 단위와 생략 시 동작은 입력 필드에 적는다. 여러 곳에서 같은 긴 예시를 쓴다면 상수로 추출하고 생성된 문서에서 값이 그대로 보이는지 확인한다.

## 관련 개념
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [전역 예외 처리와 ControllerAdvice](../웹%20심화/전역%20예외%20처리와%20ControllerAdvice.md)
- [Security Filter Chain](../Spring%20Security/Security%20Filter%20Chain.md) — 명세에서 익명 접근을 허용한 경로에 토큰 없이 요청했을 때 실제로 어떤 체인이 응답하는지 확인한다.

## 참고 자료

명세는 OpenAPI 3.1·3.2.1을 기준으로 한다. 문서 생성 예제는 Spring Boot 4.1.1에서는 springdoc 3.1.1을, Boot 4.2.0·4.2.1에서는 springdoc 3.2.1을 사용했다.

### 문서 생성과 요청·응답 처리

- [springdoc 공식 문서](https://springdoc.org/) — springdoc와 Boot 호환 계열·애노테이션·그룹·캐시·엔드포인트.
- [springdoc 3.2.1 출력 설정](https://raw.githubusercontent.com/springdoc/springdoc-openapi/v3.2.1/springdoc-openapi-starter-common/src/main/java/org/springdoc/core/properties/SpringDocConfigProperties.java) — OpenAPI 출력 버전의 기본값과 선택지.
- [springdoc 3.2.1 SecurityService](https://github.com/springdoc/springdoc-openapi/blob/v3.2.1/springdoc-openapi-starter-common/src/main/java/org/springdoc/core/service/SecurityService.java#L114-L146) · [OpenAPIService](https://github.com/springdoc/springdoc-openapi/blob/v3.2.1/springdoc-openapi-starter-common/src/main/java/org/springdoc/core/service/OpenAPIService.java#L388-L396) — 메서드의 보안 요구를 읽고 빈 배열을 연산에 쓰는 조건.
- [Swagger Annotations 3.0.0 Schema](https://raw.githubusercontent.com/swagger-api/swagger-core/v3.0.0/modules/swagger-annotations/src/main/java/io/swagger/v3/oas/annotations/media/Schema.java) — OpenAPI 3.1에 여러 타입을 선언하는 `types`.
- [Spring Framework 7.1.1 RequestParam](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestParam.java#L79-L85) — 생략한 쿼리 파라미터와 빈 값의 처리.
- [springdoc 3.2.1 GenericResponseService](https://raw.githubusercontent.com/springdoc/springdoc-openapi/v3.2.1/springdoc-openapi-starter-common/src/main/java/org/springdoc/core/service/GenericResponseService.java) — 메서드에 선언한 제네릭 반환 타입과 응답 스키마 생성.

### 스키마 해석과 명세 검증

- [OpenAPI 3.1.1 명세](https://spec.openapis.org/oas/v3.1.1.html) — Schema Object 방언·다형성, Security Requirement의 AND·OR·익명 접근, Operation의 상위 보안 요구 재정의.
- [JSON Schema 조합](https://json-schema.org/understanding-json-schema/reference/combining) — `oneOf`와 `anyOf`의 일치 개수.
- [JSON Schema 객체 속성](https://json-schema.org/understanding-json-schema/reference/object) — 선택 속성 생략과 `null` 값의 차이.
- [JSON Schema 주석 키워드](https://json-schema.org/understanding-json-schema/reference/annotations) — `default` 선언과 인스턴스 검증의 범위.
- [OpenAPI 3.2.1 명세](https://spec.openapis.org/oas/v3.2.1.html) — 순차 미디어 타입의 `itemSchema`·SSE `contentSchema`의 기본 검증 범위.
- [OpenAPI 공식 검증 스키마](https://spec.openapis.org/oas/) — `schema`와 `schema-base`의 Schema Object 검사 범위.
