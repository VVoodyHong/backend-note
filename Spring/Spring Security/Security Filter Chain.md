---
category: "Spring/Spring Security"
tags: ["spring", "spring-security", "filter-chain", "servlet-filter", "authentication"]
aliases: ["SecurityFilterChain", "보안 필터 체인"]
updated: 2026-12-20
---

# Security Filter Chain

## 핵심 정의
스프링 시큐리티의 보안 필터 체인(Security Filter Chain)은 HTTP 요청에 인증(authentication)과 인가(authorization) 등을 수행하는 서블릿 필터의 실행 순서를 정의한다. Spring Security 6부터는 `SecurityFilterChain` 타입의 빈을 등록한다. 이전의 `WebSecurityConfigurerAdapter`는 제거됐다.

요청은 서블릿 컨테이너의 `DelegatingFilterProxy`를 통해 Spring이 관리하는 `FilterChainProxy`로 넘어온다. `FilterChainProxy`는 요청에 처음 매칭된 체인 하나를 선택해 그 안의 필터를 실행한다. 예를 들어 [[#GET 경로에 따라 달라지는 인증 응답|같은 GET 요청이 경로에 따라 200·401·302로 갈리면]] 어떤 체인이 선택됐고 그 안에서 어떤 규칙을 적용했는지 차례로 확인한다.

## 동작 원리 / 구조

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 18
---
flowchart TD
    accTitle: 처음 일치하는 보안 체인과 요청 종료
    accDescr: FilterChainProxy가 처음 일치하는 보안 체인을 고른다. 그 안의 필터가 직접 응답하면 MVC에 도달하지 않는다. 체인을 통과하거나 일치하는 체인이 없으면 남은 서블릿 필터로 진행한다.
    A["서블릿 요청"] --> P["DelegatingFilterProxy<br/>→ FilterChainProxy"]
    P --> M{"일치 체인?"}
    M -->|첫 일치| F["선택한 체인 실행"]
    M -->|없음| N["남은 서블릿 필터<br/>MVC라면<br/>DispatcherServlet"]
    F -->|통과| N
    F -->|직접 응답| R["인증·인가 응답<br/>요청 종료"]
```

- 어떤 체인을 선택했는지 알면 [[CORS 설정#보안 필터와 MVC의 실행 순서|다른 출처의 요청을 처리하는 CORS 필터]]와 [[Method Security와 CSRF 방어#CSRF 방어|요청 위조를 막는 CSRF 필터]]가 그 안에 있는지 확인한다. 아래의 Bearer 전용 API 체인은 CSRF 방어를 껐으므로 `CsrfFilter`가 없다.
- 아래 예는 Spring Boot의 서블릿 보안 자동 구성을 사용한다. `securityMatcher`는 이 체인이 맡을 경로를, `requestMatchers`는 그 안에서 적용할 인가 규칙을 고른다.

### GET 경로에 따라 달라지는 인증 응답

세션과 Bearer 토큰 없이 `Accept: text/html`로 요청했다. Spring Security 7.2.0과 7.2.1에서 세 경로에 각각 GET 핸들러를 등록하고, API 체인을 첫 번째, 폼 로그인 체인을 두 번째에 뒀다.

| GET 경로 | 선택된 체인 | HTTP 응답 |
|---|---|---|
| `/api/public/info` | API | 200 |
| `/api/orders` | API | 401, Bearer 인증 요구 |
| `/orders` | 웹 | 302, 로그인으로 이동 |

`/api/public/info`와 `/api/orders`는 모두 첫 번째 체인을 탔다. 그 안에서 공개 경로만 `permitAll()`과 일치했다. `/api/orders`에는 인증이 필요해 `WWW-Authenticate` 헤더로 Bearer 인증을 요구했다. `/orders`는 처음부터 API 체인의 범위 밖이어서 두 번째 체인이 `/login`으로 보냈다.

아래 구성에서 API는 Bearer 헤더 전용이며 쿠키·자동 브라우저 인증을 받지 않는다. 사용할 키와 발급자 등은 [[JWT 인증#발급자 메타데이터 조회와 키 로딩|JWT 디코더의 자동 구성]]에서 다룬다.

```java
@Bean
@Order(1)
public SecurityFilterChain apiFilterChain(HttpSecurity http)
        throws Exception {
    http
        .securityMatcher("/api/**")
        .csrf(AbstractHttpConfigurer::disable)
        .sessionManagement(sm -> sm.sessionCreationPolicy(
            SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        )
        .oauth2ResourceServer(oauth2 ->
            oauth2.jwt(Customizer.withDefaults()));
    return http.build();
}

@Bean
@Order(2)
public SecurityFilterChain webFilterChain(HttpSecurity http)
        throws Exception {
    http
        .authorizeHttpRequests(auth ->
            auth.anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

**로그인 폼이 보여도 사용자 저장소가 준비됐다는 뜻은 아니다.** Boot 4.2.1과 Security 7.2.1에서 위 두 체인과 테스트용 `JwtDecoder` 빈을 등록했다. MockMvc에서 `GET /orders`는 `/login`으로 보냈고, `GET /login`은 200과 로그인 폼을 반환했다. 이때 `UserDetailsService` 빈은 0개였다.

Boot는 `JwtDecoder` 빈이 있으면 기본 사용자를 제공하는 자동 구성을 적용하지 않는다. 폼으로 실제 로그인까지 하려면 앱에 맞는 `UserDetailsService`나 인증 제공자를 연결한다.

### 주문 조회에서 Bearer 오류를 구별하기

앞의 `anyRequest().authenticated()`는 인증 여부만 검사한다. 이번에는 **주문을 읽을 권한**까지 요구한다. API 체인의 `authorizeHttpRequests` 안에서 공개 경로 규칙 다음, `anyRequest()` 앞에 다음 규칙을 추가한다.

```java
.requestMatchers(HttpMethod.GET, "/api/orders/**")
    .hasAuthority("SCOPE_orders.read")
```

Spring Security 7.2.0과 7.2.1의 기본 Bearer 응답을 MockMvc에서 확인했다. `GET /api/orders/42`는 `orders.read` 스코프를 요구한다. 기본 변환기는 이 값을 `SCOPE_orders.read` 권한으로 매핑한다. 실제 리소스 서버 필터와 JWT 디코더를 연결했고, 토큰 세 개는 모두 테스트 발급자가 이 API용으로 서명했다.

주문 권한은 `orders.read`, 프로필 권한은 `profile.read`다. 마지막 열은 `WWW-Authenticate` 헤더의 `error` 값이다.

| 토큰과 권한 | 상태 | `error` |
|---|---:|---|
| 토큰 없음 | 401 | 없음 |
| 만료 · 주문 | 401 | `invalid_token` |
| 유효 · 프로필 | 403 | `insufficient_scope` |
| 유효 · 주문 | 200 | 헤더 없음 |

앞의 세 요청은 컨트롤러에 도달하기 전에 끝났고 응답의 `WWW-Authenticate`는 `Bearer`로 시작했다. 401에는 `resource_metadata`도 들어 있었고, 403의 기본 헤더는 필요한 권한 이름을 `scope`로 알려 주지 않았다. 응답 본문을 공통 오류 형식으로 바꿀 때도 이 헤더를 유지한다.

#### `jwt()`로 만든 테스트 요청은 어디까지 확인할까?

Spring Security 7.2.1에서 같은 두 체인과 주문 읽기 규칙을 등록했다. Spring Security를 적용한 MockMvc 테스트에서 `scope`를 `"profile.read"`와 `"orders.read"`로 바꾸며 다음 요청을 각각 보냈다. `jwt()`는 `SecurityMockMvcRequestPostProcessors`의 테스트 헬퍼다.

```java
mvc.perform(get("/api/orders/42")
    .with(jwt().jwt(j -> j.claim("scope", scope))));
```

프로필 권한은 403, 주문 권한은 200이었다. 컨트롤러 본문은 각각 0회, 1회 실행됐고 **두 요청에서 모두 `JwtDecoder` 호출은 0회**였다.

`jwt()`는 테스트용 인증 객체를 만들어 요청에 넣는다. 스코프에 따른 인가는 확인할 수 있지만, 앞 표의 만료 오류처럼 실제 토큰을 읽고 거부하는 조건은 디코더가 실행되는 테스트에서 따로 검증한다.

## 실무 관점
- **인증 상태를 저장하는 시점** — `SecurityContextHolderFilter`는 저장소에서 컨텍스트를 읽지만 자동으로 저장하지 않는다. 직접 구현한 세션 로그인에서 다음 요청에도 인증을 유지하려면 성공 뒤 `SecurityContextRepository.saveContext(...)`를 호출한다. 기본 인증 필터가 수행하는 저장 경로와 구분한다.
- **필터 순서** — `addFilterBefore`와 `addFilterAfter`는 기준 필터에 대한 상대 위치를 정한다. 로그인 사용자를 기록하려면 해당 경로에서 실제로 실행되는 인증 필터 뒤에 둔다.
- **공개 범위** — `permitAll()`을 적용할 경로와 HTTP 메서드를 정한다. 넓은 와일드카드에 새 API가 들어가지 않는지 확인한다.
- **CSRF** — 쿠키나 브라우저 자동 인증을 쓰는 상태 변경 요청에서는 CSRF 방어를 유지한다. [[Method Security와 CSRF 방어#같은 403이라도 서비스가 거부했을까?|발행 요청 두 건의 403]]은 컨트롤러에 도달했는지에 따라 원인이 달랐다.

### 공개 API에서 401이 나올 때

`permitAll()`은 선택된 체인 안의 **인가 규칙**이다. 앞쪽 인증 필터가 응답을 끝내면 이 규칙까지 오지 않는다. Security 7.2.1의 MockMvc에서 위 두 체인에 테스트용 `JwtDecoder`를 연결했다. `GET /api/public/info`에 Bearer 헤더를 보낼 때만 디코더가 실행되고 만료 오류를 반환하도록 했다.

| Bearer 헤더 | 디코더 | 컨트롤러 | HTTP |
|---|---:|---:|---:|
| 없음 | 0회 | 1회 | 200 |
| 있음 | 1회 | 0회 | 401 |

두 번째 요청은 Bearer 인증 필터의 실패 처리기에서 끝났다. 이 테스트는 인증 실패 뒤의 흐름을 확인한다. 토큰의 만료 판정 자체는 [[#주문 조회에서 Bearer 오류를 구별하기|실제 디코더를 쓴 주문 예제]]에서 확인한다.

브라우저용 체인의 공개 POST도 마찬가지로 앞쪽 필터를 거친다. `permitAll()`을 지정해도 CSRF 검사는 유지된다.

### 오류 디스패치의 인가

공개 API의 컨트롤러가 예외를 던졌는데 로그인 화면으로 이동했다. 앞의 두 체인을 Boot 4.2.1·Security 7.2.1·Tomcat 11.0.30에 등록했다. 세션과 토큰 없이 `Accept: text/html`로 요청하고 리다이렉트를 따라가기 전에 응답을 확인했다.

| 요청 | 첫 체인 | 오류 처리 체인 | HTTP |
|---|---|---|---:|
| 공개 API 정상 반환 | API | 없음 | 200 |
| 공개 API에서 예외 | API | 웹 | 302 |
| 직접 `GET /error` | 웹 | 없음 | 302 |

두 번째 요청에서 일어난 일을 디스패치 순서대로 보면 302의 출처가 드러난다.

1. `REQUEST /api/public/info`는 API 체인의 인가를 통과했다. 컨트롤러가 던진 `IllegalStateException`을 MVC에서 처리하지 못했다.
2. 컨테이너가 `ERROR /error`로 넘겼다. 이 경로는 `/api/**` 밖이라 웹 체인이 선택됐고, 로그인하지 않은 사용자를 로그인 화면으로 보냈다.

Boot 4.1.1·4.2.0·4.2.1은 기본적으로 모든 서블릿 디스패치 유형에 보안 필터를 등록한다. `authorizeHttpRequests`는 `FORWARD`·`ERROR`에도 적용된다. `dispatcherTypeMatchers(...)`로 오류 처리 정책을 정할 때는 컨테이너가 보낸 `ERROR`와 사용자가 직접 보낸 `REQUEST`를 따로 확인한다.

### 체인 매칭 범위와 로그인 엔드포인트

기본 `GET /login`·`POST /login`은 `formLogin()`을 설정한 체인이 실행될 때 처리된다. 예를 들어 `securityMatcher("/secured/**")`는 `/login`을 포함하지 않는다. 다른 체인이나 컨트롤러도 이 주소를 처리하지 않으면 404가 된다.

로그인 페이지·처리 URL을 매처 범위에 넣거나 해당 URL을 처리하는 체인을 따로 둔다. `loginPage()`로 커스텀 URL을 지정하면 애플리케이션이 실제 페이지를 제공한다.

## 심화 Q&A

### Q. 어느 보안 체인과도 일치하지 않은 경로는 어떻게 처리될까?
`FilterChainProxy`에서 실행할 체인이 없으므로 다음 서블릿 필터로 넘어간다. 기본 정책을 적용하려면 마지막 체인의 `securityMatcher` 범위를 좁히지 않고 그 안에 `anyRequest()` 규칙을 둔다. `anyRequest()`는 이미 선택된 체인의 인가 규칙이므로 앞선 체인의 범위를 넓히지 않는다.

### Q. 커스텀 필터가 던진 인증 예외는 어디서 처리할까?
필터의 위치에 따라 다르다. `ExceptionTranslationFilter`는 `chain.doFilter()`로 뒤쪽 필터를 호출한다. 그 호출에서 전파된 `AuthenticationException`이나 `AccessDeniedException`을 받아 HTTP 응답으로 바꾼다.

그 앞에 둔 커스텀 인증 필터가 직접 인증에 실패했다면 해당 필터에서 실패 핸들러나 `AuthenticationEntryPoint`를 호출한다. [[#공개 API에서 401이 나올 때|Bearer 인증 실패]]도 이렇게 처리된다.

인증은 `AuthorizationFilter`의 접근 검사 전에 끝나야 한다. 같은 필터가 두 번 실행된다면 보안 체인에 추가한 필터 빈을 Boot가 서블릿 필터로도 등록했는지 확인한다.

### Q. 한 앱에서 세션 로그인과 JWT 인증을 함께 쓰려면?
경로별로 보안 체인을 나누고 웹 체인은 세션 로그인과 CSRF 방어를 유지한다. 예제의 API 체인은 `Authorization: Bearer …` 헤더로만 인증하고 브라우저가 자동으로 보내는 자격 증명은 쓰지 않아 CSRF 검사를 껐다. JWT를 인증 쿠키로 받는다면 `STATELESS`여도 CSRF 방어가 필요할 수 있다.

### Q. `anyRequest()` 뒤에 특정 경로의 인가 규칙을 추가해도 될까?
`anyRequest()`로 남은 요청의 처리를 정한 뒤 `requestMatchers()`를 추가하면 설정 오류가 날 수 있다. 인가 단계는 선언 순서대로 검사해 처음 일치한 규칙 하나를 적용한다. 위 주문 예제처럼 구체적인 규칙을 먼저 쓰고 `anyRequest()`를 마지막에 둔다.

### Q. Spring Security 6에서 기존 상속 구성을 어떻게 옮길까?
기존 `WebSecurityConfigurerAdapter`의 `configure(HttpSecurity)`에 있던 규칙을 `SecurityFilterChain` 빈을 만드는 메서드로 옮긴다. 이 메서드에서 `http.build()`를 반환한다. 여러 체인을 썼다면 각 빈에 순서와 적용 범위를 지정한다. [[#GET 경로에 따라 달라지는 인증 응답|같은 세 경로]]를 전환 전후에 요청해 어떤 체인이 인증을 요구하는지 비교한다.

## 관련 개념
- [JWT 인증](JWT%20인증.md)
- [OAuth2와 소셜 로그인](OAuth2와%20소셜%20로그인.md) — 로그인 시작 요청과 콜백을 서로 다른 인스턴스가 받는다면 첫 요청에서 보관한 값을 어디서 찾는지 확인한다.
- [Filter와 Interceptor](../Spring%20MVC/Filter와%20Interceptor.md)

## 참고 자료

Spring Security 7.1.1의 필터 순서와 7.2.0·7.2.1의 경로별 인증 응답·Bearer 오류·디스패치 인가를 다룬다. MockMvc의 `jwt()`와 Boot 4.2.1의 사용자 자동 구성 예제는 Security 7.2.1 기준이다.

### 체인 선택과 필터 순서

- [Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html) — 체인 선택과 예외 변환 필터.
- [Authorize HttpServletRequests 7.2.0](https://github.com/spring-projects/spring-security/blob/7.2.0/docs/modules/ROOT/pages/servlet/authorization/authorize-http-requests.adoc) · [7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/docs/modules/ROOT/pages/servlet/authorization/authorize-http-requests.adoc) — 기본 디스패치 인가와 `dispatcherTypeMatchers`.
- Boot 필터 등록 기본값 [4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-security/src/main/java/org/springframework/boot/security/autoconfigure/web/servlet/SecurityFilterProperties.java) · [4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-security/src/main/java/org/springframework/boot/security/autoconfigure/web/servlet/SecurityFilterProperties.java) · [4.2.1](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security/src/main/java/org/springframework/boot/security/autoconfigure/web/servlet/SecurityFilterProperties.java#L45-L48) — 모든 디스패치 유형을 포함하는 자동 설정.
- [Security 7.1.1 Java Configuration 고정 문서](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/docs/modules/ROOT/pages/servlet/configuration/java.adoc) — securityMatcher와 기본 로그인 URL 범위·커스텀 로그인 페이지의 책임.
- [FilterOrderRegistration 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java) — AuthorizationFilter보다 앞선 CSRF 필터 순서.
- [CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html) — 헤더 전용 인증과 CSRF 구분.
- [CsrfFilter 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/web/src/main/java/org/springframework/security/web/csrf/CsrfFilter.java) — CSRF 검사 실패 시 다음 필터로 진행하지 않는 경로.

### 인증 결과와 Bearer 오류 응답

- [Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) — 기본 JWT 인증 구성.
- [BearerTokenAuthenticationFilter 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/authentication/BearerTokenAuthenticationFilter.java) · [7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/authentication/BearerTokenAuthenticationFilter.java#L212-L216) — Bearer 인증 실패 시 실패 핸들러 호출.
- [RFC 6750 §3.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-3.1) — Bearer 오류 코드와 HTTP 상태.
- Spring Security 7.2.0의 [인증 시작점](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/BearerTokenAuthenticationEntryPoint.java)과 [인가 거부 처리기](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/access/BearerTokenAccessDeniedHandler.java), 7.2.1의 [401 처리](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/BearerTokenAuthenticationEntryPoint.java#L67-L95)와 [403 처리](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/access/BearerTokenAccessDeniedHandler.java#L60-L76) — Bearer 헤더에 넣는 오류 정보.
- [Authentication persistence](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html) — SecurityContextHolderFilter의 읽기와 명시적 저장.

### 기본 사용자와 테스트 인증

- [Boot 4.2.1 UserDetailsServiceAutoConfiguration](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/module/spring-boot-security/src/main/java/org/springframework/boot/security/autoconfigure/UserDetailsServiceAutoConfiguration.java) — 서블릿 앱에서 `JwtDecoder` 등의 빈이 있으면 기본 사용자 구성을 건너뛰는 조건.
- [Spring Security의 MockMvc JWT 테스트](https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/oauth2.html) · [7.2.1 테스트 요청 처리기](https://github.com/spring-projects/spring-security/blob/7.2.1/test/src/main/java/org/springframework/security/test/web/servlet/request/SecurityMockMvcRequestPostProcessors.java#L1141-L1147) — 테스트용 인증 객체를 요청에 넣는 단계.
