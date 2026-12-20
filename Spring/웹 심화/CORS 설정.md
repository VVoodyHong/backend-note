---
category: "Spring/웹 심화"
tags: ["spring", "cors", "spring-mvc"]
aliases: ["CORS", "Cross-Origin Resource Sharing"]
updated: 2026-12-20
---

# CORS 설정

## 핵심 정의
교차 출처 리소스 공유(Cross-Origin Resource Sharing, CORS)는 브라우저에서 다른 출처의 응답을 스크립트에 공개할지 정한다. 출처(origin)는 스킴·호스트·포트로 비교한다. 브라우저는 응답 헤더를 검사하고, 사전 요청(preflight)이 필요한 경우 실제 요청 전에 전송 허용 여부도 확인한다.

사전 요청을 생략한 경우에도 서버가 처리한 응답을 브라우저가 차단할 수 있다. 본문은 보이는데 `ETag`를 읽지 못하면 [[#요청 헤더 허용과 응답 헤더 공개|응답 헤더 공개 범위]]를 확인한다. 서버의 인증·인가와 CSRF 방어는 실제 요청에서 따로 적용한다. Spring MVC에서는 `@CrossOrigin`, `addCorsMappings()`, `CorsFilter`로 적용 범위를 설정한다.

## 동작 원리 / 구조

### CORS 프리플라이트(Preflight)

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 24
---
sequenceDiagram
    accTitle: 다른 오리진의 JSON POST가 전송되는 조건
    accDescr: 브라우저에 이 요청의 허용 캐시가 없으면 OPTIONS로 출처, POST 메서드와 content-type 헤더의 허용 여부를 묻는다. 사전 검사가 실패하면 실제 POST를 보내지 않는다. 새로 허용받거나 유효한 허용 캐시를 쓰면 실제 POST를 보낸다. 응답의 CORS 헤더를 검사해 스크립트에 공개할지 결정한다.
    participant B as 브라우저
    participant S as API 서버
    opt 허용 캐시 없음
        B->>S: OPTIONS /api/users<br/>POST · content-type 허용 문의
        S-->>B: 출처·메서드·헤더 허용 정보
    end
    alt 새 허용 또는 캐시 적중
        B->>S: POST /api/users<br/>Origin · JSON 본문
        S-->>B: 실제 응답
        Note over B: 응답 CORS 헤더 확인<br/>스크립트 공개 결정
    else 사전 검사 실패
        Note over B: 실제 POST 미전송
    end
```

그림의 첫 화살표에서 브라우저가 보낸 요청 헤더를 펼쳐 보면, 어느 출처가 어떤 메서드와 헤더를 쓰려는지 알 수 있다.

```http
OPTIONS /api/users HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type
```

Spring Framework 7.1.0의 `CorsFilter`에 아래 MVC 예제와 같은 출처·`POST`·`Content-Type` 허용 규칙을 등록했다. 두 `OPTIONS` 모두 필터에서 끝났다.

- `https://app.example.com`에서 보내면 200과 해당 출처의 `Access-Control-Allow-Origin`을 받았다.
- `https://review.example.com`에서 보내면 그 헤더 없이 403을 받았다.

기본 허용 목록의 헤더만 쓰는 일반 `GET`은 바로 보낼 수 있다. `Authorization`을 붙인 조회나 `Content-Type: application/json`으로 보내는 `POST`는 사전 요청 대상이다. 브라우저에 이전 허용 결과가 남았다면 `OPTIONS`를 생략할 수 있다.

### 요청 헤더 허용과 응답 헤더 공개

다음은 MVC에서 `/api/**`에 적용할 설정이다. `allowedHeaders`는 브라우저가 보낼 요청 헤더, `exposedHeaders`는 스크립트에서 읽을 응답 헤더를 지정한다. `ETag`·`Location`은 따로 공개해야 읽을 수 있다. `Set-Cookie`는 공개 목록에 적어도 스크립트가 읽을 수 없다.

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("https://app.example.com")
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            .allowedHeaders("Authorization", "Content-Type")
            .exposedHeaders("ETag", "Location")
            .allowCredentials(true)
            .maxAge(3600);
    }
}
```

`allowCredentials(true)`는 브라우저가 `credentials: "include"`로 받은 응답을 공개할 수 있게 한다. 이때 `Access-Control-Allow-Origin`에는 요청한 출처가 와야 한다. Spring에서도 `allowedOrigins("*")`와 함께 쓸 수 없다. 패턴이 필요하면 `allowedOriginPatterns()`에 신뢰할 출처만 지정한다.

## 실무 관점

### 보안 필터와 MVC의 실행 순서

[[#쿠키 인증 조회의 사전 요청|사전 요청에는 로그인 쿠키가 없다]]. 인증을 요구하기 전에 CORS 처리 위치부터 정한다.

Framework 7.1은 CORS 설정을 조회하던 `HandlerMappingIntrospector`를 제거했다. Security 7.2의 `cors(withDefaults())`가 별도 `CorsFilter`나 `CorsConfigurationSource`를 고르지 못하면 MVC의 `PreFlightRequestHandler`가 사전 요청을 맡는다. 실제 요청의 CORS 처리는 MVC 매핑이 맡는다.

- **체인별 정책** — API와 관리 경로에 다른 정책이 필요하면 각 `SecurityFilterChain`의 `cors(...)`에서 `CorsConfigurationSource`를 지정한다. 같은 체인에 이 소스와 사전 요청 처리기를 직접 함께 지정하면 기동에 실패한다.
- **실제 오류 응답** — 사전 요청이 성공해도 실제 요청이 MVC 매핑에 닿기 전에 보안 필터가 401·403으로 거절할 수 있다. 브라우저 스크립트에서 오류 본문을 읽어야 한다면 그 응답의 `Access-Control-Allow-Origin`도 확인한다.
### 사전 요청 캐시와 응답 캐시

`Access-Control-Max-Age`는 브라우저가 사전 요청의 허용 결과를 저장할 수 있는 시간이다. Fetch는 네트워크 파티션, 호출한 출처, 요청 URL, 자격 증명 조건, 허용된 메서드·헤더 이름을 비교한다.

Chrome 159에서 서로 다른 로컬 포트로 페이지와 API를 열었다. API는 `GET`과 `X-Trace`를 허용하고 `Access-Control-Max-Age: 3600`을 보냈다. 실제 응답에는 `Cache-Control: no-store`를 붙였다. 같은 탭에서 아래 순서로 조회했다.

| 요청 URL | `X-Trace` | 서버가 받은 요청 |
|---|---:|---|
| `/api/orders?id=42` | 1 | OPTIONS → GET |
| `/api/orders?id=42` | 2 | GET |
| `/api/orders?id=43` | 2 | OPTIONS → GET |

둘째 요청은 헤더 **값**만 달라서 허용 결과를 재사용했다. 셋째는 쿼리가 바뀌어 새 URL로 허용 여부를 물었다. 세 번 모두 실제 조회는 서버에 도착했다.

이어서 두 번째 요청을 그대로 반복했다. API는 매번 200과 본문 `OK`, `ETag: "v7"`을 보냈다. 실제 응답의 CORS 헤더만 바꿨다.

| 바꾼 조건 | 스크립트가 읽은 결과 |
|---|---|
| `ETag` 공개 생략 | 본문 `OK`, 태그 조회는 `null` |
| 허용 출처 누락 | `fetch`가 `TypeError`로 실패 |
| 같은 허용 출처 두 번 | `fetch`가 `TypeError`로 실패 |
| 출처 한 번과 태그 공개 | 본문 `OK`, 태그 `"v7"` |

네 번 모두 새 `OPTIONS` 없이 `GET`을 보냈다. 사전 요청을 생략해도 브라우저는 매번 **실제 응답을 공개할지** 확인한다.

프록시와 CDN은 출처에 따라 다른 HTTP 응답을 섞지 않아야 한다. Framework 7.0.9의 `DefaultCorsProcessor`는 CORS 설정이 있는 경우 `Vary`에 `Origin`, `Access-Control-Request-Method`, `Access-Control-Request-Headers`를 추가한다. 중간 계층이 이를 캐시 키에 반영하는지 확인한다. `Vary: Origin`만으로는 같은 출처의 사용자별 응답을 구분할 수 없다.

### 쿠키 인증 조회의 사전 요청

Chrome 159.0.8154.58에 테스트 세션 쿠키를 심고, 같은 호스트에서 포트가 다른 로컬 API로 주문을 조회했다. 브라우저에 `credentials: "include"`와 사용자 정의 헤더를 지정해 사전 요청이 생기도록 했다. API의 사전 요청 처리 순서만 바꿨다.

| 서버가 사전 요청을 처리한 방식 | 쿠키와 최종 조회 여부 |
|---|---|
| 로그인 쿠키부터 확인 | `OPTIONS`에 쿠키 없음 → 401 → 조회 요청 없음 |
| 허용 출처·메서드·헤더 확인 | `OPTIONS`에 쿠키 없음 → 204 → 쿠키를 실은 `GET`에 200 |

두 `OPTIONS`에는 브라우저가 실제 요청에서 쓸 헤더의 **이름**이 들어왔다. 로그인 확인은 쿠키가 도착한 실제 `GET`에서 적용했다. 이 예의 두 주소는 오리진이 다르지만 같은 사이트에 있다. 다른 사이트를 호출하면 쿠키 정책에 따라 실제 요청의 쿠키도 달라질 수 있다.

## 심화 Q&A

### Q. 403은 사전 요청에서 났을까, 실제 요청에서 났을까?
`/api/users`의 `OPTIONS`와 `POST`를 찾고, 실제 요청이 서버에 도착했는지부터 확인한다.

| 기록에서 본 결과 | 확인 지점 |
|---|---|
| `OPTIONS` 403, `POST` 없음 | 사전 요청이 거부됐다. 출처·요청 메서드·요청 헤더의 허용 범위를 본다. |
| `POST` 403 | 실제 요청을 받은 계층이 거절했다. CORS 검사와 인증·인가 중 어디에서 처리했는지 로그를 확인한다. |
| `POST` 200, 스크립트가 응답을 못 읽음 | 실제 200 응답의 `Access-Control-Allow-Origin` 등 CORS 헤더를 확인한다. |

Framework 7.1.0의 위 `CorsFilter` 실험에서 허용 범위 밖의 Origin으로 모의 `POST`를 직접 전달하자, `DefaultCorsProcessor`가 다음 필터를 부르기 전 403을 반환했다. 인증 오류 응답을 스크립트가 읽을 수 있는지는 실제 응답 헤더로 따로 확인한다.

### Q. `GET`도 언제 사전 요청을 보낼까?
`GET`에도 `Authorization`처럼 기본 허용 목록 밖의 요청 헤더를 붙이면 사전 요청 대상이다. 요청에 넣은 `Content-Type: application/json`도 해당한다. `Accept: application/json`만 보냈거나 서버가 JSON으로 응답한 경우에는 그 이유로 사전 요청을 보내지 않는다.

`Authorization`은 `Access-Control-Allow-Headers: *`만으로 허용되지 않는다. 이때 Spring의 **설정값**과 브라우저가 받는 **응답값**을 구분한다. Framework 7.1.1의 `CorsFilter`에 허용된 출처에서 `GET`과 `authorization`을 요청하는 모의 `OPTIONS`를 보냈다. `allowedHeaders`만 바꿔 상태와 `Access-Control-Allow-Headers`의 값을 비교했다.

| 설정값 | 상태 · 응답값 |
|---|---|
| `Content-Type` | 403 · 없음 |
| `Authorization` | 200 · `authorization` |
| `*` | 200 · `authorization` |

마지막 행에서도 Spring이 요청한 이름을 응답에 직접 적었다. `Authorization` 헤더를 명시하는 것과 자격 증명 모드를 `include`로 지정하는 것은 별개다.

### Q. `OPTIONS`가 200인데 왜 `GET`이 오지 않을까?
브라우저가 요청한 헤더 중 일부만 허용되면 200을 받고도 실제 요청을 보내지 않는다. Chrome 159에서 다른 포트의 로컬 API로 `Authorization`과 `Content-Type: application/json`을 함께 쓰는 조회를 시도했다. Spring 7.1.1의 `CorsFilter`에 사전 요청을 전달해 그 응답을 브라우저에 돌려줬다.

| 허용한 요청 헤더 | `OPTIONS` | 이후 `GET` |
|---|---|---|
| `Content-Type`만 | 200 | 없음 |
| 두 헤더 모두 | 200 | 200 |

첫 행의 `Access-Control-Allow-Headers`에는 `content-type`만 있었다. Spring은 허용한 이름을 응답에 실었고 브라우저는 `authorization`이 빠진 것을 확인했다. 사전 요청의 상태 코드와 함께 요청한 이름과 허용된 이름을 대조한다.

### Q. 메서드의 `@CrossOrigin`이 전역 허용 목록을 좁힐까?
출처 목록은 대체로 합쳐지고, `maxAge`처럼 값이 하나인 속성은 메서드 설정이 우선한다. 위 전역 MVC 설정을 유지하고 `POST /api/users` 메서드에만 다음 선언을 추가했다.

```java
@CrossOrigin(origins = "https://review.example.com", maxAge = 90)
```

Spring MVC 7.1.1의 MockMvc에서 `review`를 명시한 위 설정과 출처를 생략한 `@CrossOrigin(maxAge = 90)`을 비교했다. 각 설정에서 사전 요청의 출처만 바꿨다. 표의 `app`은 `https://app.example.com`을 가리킨다.

| 출처 | `review` 명시 | 출처 생략 |
|---|---|---|
| `app` | 200 | 200 |
| `review` | 200 | 403 |
| `other` | 403 | 403 |

`review`를 명시하면 전역의 `app`에 그 출처가 추가된다. 생략하면 전역에 명시한 `app`만 남는다. 특정 경로의 허용 출처를 줄이려면 더 넓은 전역 규칙과 겹치는지 확인한다.

200 응답의 `Access-Control-Allow-Origin`은 요청한 출처였고 `Access-Control-Max-Age`는 전역 3,600초 대신 메서드의 90초였다. 403에는 두 헤더가 없었다.

### Q. 프록시를 거친 뒤에만 응답을 읽지 못한다면?
프록시 전후의 `Access-Control-Allow-Origin` 개수를 비교한다. 앱과 프록시가 같은 출처를 한 번씩 쓰면 [[#사전 요청 캐시와 응답 캐시|200을 받고도 읽지 못한 경우]]와 같아진다. 응답 헤더를 쓸 계층을 한 곳으로 정한다.

## 관련 개념

- [Filter와 Interceptor](../Spring%20MVC/Filter와%20Interceptor.md) — CORS 헤더 없이 인증 실패 응답이 돌아오면 요청이 MVC 인터셉터까지 도달했는지 먼저 구분한다.
- [Security Filter Chain](../Spring%20Security/Security%20Filter%20Chain.md)
- [Method Security와 CSRF 방어](../Spring%20Security/Method%20Security와%20CSRF%20방어.md)
- [파일 업로드 처리](파일%20업로드%20처리.md)

## 참고 자료

브라우저의 요청 단계는 Fetch Living Standard와 Chrome 159, CORS 응답은 Spring Framework 7.0.9·7.1.0·7.1.1을 기준으로 한다. 필터와 MVC 연동은 Framework 7.1과 Security 7.2.0을 다룬다.

- [Framework 7.1.1 CorsConfiguration](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/cors/CorsConfiguration.java) — 출처 목록의 병합과 `checkHeaders()`가 허용한 요청 헤더 이름을 반환하는 조건.
- [Spring MVC CORS](https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html) — 전역·로컬 구성 병합·자격증명·요청 헤더 허용과 exposedHeaders 구분.
- [Spring Security CORS](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html) — 인증 전 preflight 처리, 여러 `CorsConfigurationSource`가 있을 때 체인별 명시적 설정.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#handlermappingintrospector-removed) — HandlerMappingIntrospector 제거와 MVC의 preflight 빈.
- [CorsConfigurer 7.2.0 소스](https://github.com/spring-projects/spring-security/blob/7.2.0/config/src/main/java/org/springframework/security/config/annotation/web/configurers/CorsConfigurer.java) — 소스·필터·preflight 처리기 선택과 충돌 조건.
- [Fetch Living Standard](https://fetch.spec.whatwg.org/) — preflight·자격 증명 모드·헤더 공개·`Access-Control-Max-Age`와 §4.9의 전용 캐시.
- [DefaultCorsProcessor 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/cors/DefaultCorsProcessor.java) — `checkHeaders()`의 반환값으로 사전 요청을 거부하거나 허용한 이름을 응답에 넣는 조건.
- [DefaultCorsProcessor 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-web/src/main/java/org/springframework/web/cors/DefaultCorsProcessor.java) — Origin 검사·403 거부·CORS가 아닌 요청의 통과 경로와 `Vary` 설정.
