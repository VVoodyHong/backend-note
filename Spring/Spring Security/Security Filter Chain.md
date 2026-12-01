---
category: "Spring/Spring Security"
tags: ["spring", "spring-security", "filter-chain", "servlet-filter", "authentication"]
aliases: ["SecurityFilterChain", "보안 필터 체인"]
updated: 2026-12-01
---

# Security Filter Chain

## 핵심 정의
스프링 시큐리티의 보안 필터 체인(Security Filter Chain)은 HTTP 요청에 인증(authentication)과 인가(authorization) 등을 수행하는 서블릿 필터의 실행 순서를 정의한다. Spring Security 6부터는 `SecurityFilterChain` 타입의 빈을 등록한다. 이전의 `WebSecurityConfigurerAdapter`는 제거됐다.

요청은 서블릿 컨테이너의 `DelegatingFilterProxy`를 통해 Spring이 관리하는 `FilterChainProxy`로 넘어온다. `FilterChainProxy`는 요청에 처음 매칭된 체인 하나를 선택해 그 안의 필터를 실행한다. 여러 체인을 설정할 때는 어느 체인이 먼저 선택되는지와 선택된 체인 안의 인가 규칙을 따로 확인한다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 처음 일치하는 보안 체인과 요청 종료
    accDescr: FilterChainProxy가 순서대로 처음 일치하는 체인을 고른다. 선택한 필터가 직접 응답하면 MVC에는 도달하지 않는다. 모두 통과하면 서블릿으로 진행한다.
    A["서블릿 요청"] --> P["DelegatingFilterProxy<br/>FilterChainProxy에 위임"]
    P --> M{"처음 일치하는<br/>체인이 있나?"}
    M -->|예| F["해당 체인 실행"]
    M -->|없음| N["다음 서블릿 필터"]
    F -->|통과| N
    F -->|응답 종료| R["인증·인가 응답"]
    N --> D["MVC 요청이면<br/>DispatcherServlet"]
```

주요 특징:
- `FilterChainProxy`는 등록된 `SecurityFilterChain` 목록을 순서대로 검사하며, 요청 경로에 대해 `securityMatcher()` 조건이 처음으로 매칭되는 체인 하나만 실행한다. 나머지 체인은 무시된다.
- 선택된 체인에는 그 체인에 설정된 필터만 들어 있다. CORS·CSRF를 사용하면 필요에 따라 해당 필터를 거친다. 아래의 Bearer 전용 API 체인은 CSRF를 껐으므로 그 체인에는 `CsrfFilter`가 없다.
- Spring Boot 환경에서는 `@EnableWebSecurity` 없이도 `SecurityFilterChain` 빈만 등록하면 자동 구성이 적용된다.
- Security 7 코드는 authorizeHttpRequests와 requestMatchers/securityMatcher를 사용한다. 제거된 구 API와 6.x의 deprecation 안내를 혼용하지 않는다.

### GET 경로에 따라 달라지는 인증 응답

세션과 Bearer 토큰 없이 `Accept: text/html`로 요청했다. Spring Security 7.2.0에서 세 경로에 각각 GET 핸들러를 등록하고, API 체인을 첫 번째, 폼 로그인 체인을 두 번째에 뒀다.

| GET 경로 | 선택된 체인 | HTTP 응답 |
|---|---|---|
| `/api/public/info` | API | 200 |
| `/api/orders` | API | 401, Bearer 인증 요구 |
| `/orders` | 웹 | 302, 로그인으로 이동 |

두 번째 요청의 `WWW-Authenticate` 헤더는 Bearer 인증을 요구했다. 세 번째 요청의 리다이렉트 목적지는 `/login`이었다. `securityMatcher()`로 고른 첫 번째 체인이 응답하면 그 요청이 다음 체인으로 넘어가지 않는다.

아래 구성에서 API는 Bearer 헤더 전용이며 쿠키·자동 브라우저 인증을 받지 않는다. 사용할 키와 발급자 등 디코더 설정은 [[JWT 인증]]에서 다룬다.

```java
@Bean
@Order(1)
public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .csrf(AbstractHttpConfigurer::disable)
        .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        )
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
    return http.build();
}

@Bean
@Order(2)
public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

## 실무 관점
- **SecurityContext 저장**: SecurityContextHolderFilter는 저장소에서 컨텍스트를 읽지만 자동 저장하지 않는다. 커스텀 세션 로그인에서 이후 요청에도 인증을 유지하려면 인증 성공 뒤 SecurityContextRepository.saveContext(...)를 호출해야 한다. 기본 인증 필터가 수행하는 저장 경로와 구분한다.
- API 서버와 웹(폼 로그인) 서버가 하나의 애플리케이션에 공존할 때, 멀티 체인 구성(`securityMatcher` + `@Order`)으로 API는 stateless JWT 인증, 웹은 세션 기반 인증처럼 서로 다른 보안 정책을 분리 적용하는 것이 정석이다.
- `@Order`를 명시하지 않으면 체인 등록 순서가 모호해지고, 의도치 않게 더 넓은 매처가 먼저 매칭되어 특정 체인이 아예 실행되지 않는 장애가 흔하다. 가장 구체적인 매처를 낮은 순번(먼저 평가)으로 둬야 한다.
- `addFilterBefore/After`는 지정한 기준 필터와의 상대 위치를 정한다. 커스텀 필터가 로그인 사용자를 기록하려면 인증 필터 이후에 두고, 해당 경로에서 실제로 그 인증 필터를 쓰는지도 확인한다. 인증 결과에 의존하는 처리가 먼저 실행되면 아직 사용자가 설정되지 않았을 수 있다.
- `permitAll()`은 로그인·공개 API·공개 정적 리소스 등 의도한 익명 접근에만 적용한다. 공개 경로와 HTTP 메서드를 명시하고 넓은 와일드카드에 민감한 새 API가 포함되는지 검사한다.
- **공개 경로에도 필터는 실행**: `permitAll()`은 인가 규칙이며 인증·CSRF 등 앞쪽 필터를 생략하지 않는다. 7.1.1 기본 Resource Server 필터는 공개 API라도 Bearer 토큰이 있으면 인증을 시도하고, 만료·유효하지 않은 토큰의 인증 실패는 인가 단계 전에 401로 끝날 수 있다. 토큰 없는 공개 요청과 잘못된 토큰을 첨부한 요청을 따로 확인한다. 브라우저용 공개 POST 역시 `permitAll()`만으로 CSRF 검사가 해제되지는 않는다.
- CSRF는 세션 기반 웹 폼에서는 활성화 유지, stateless REST API에서는 보통 비활성화하지만 무조건 끄기보다 인증 방식(쿠키 세션 vs 헤더 토큰)에 따라 판단해야 한다.

### 오류 디스패치의 인가

Spring Security 7.2는 보안 필터가 적용되는 서블릿 디스패치에서 `REQUEST`뿐 아니라 `FORWARD`·`ERROR` 같은 유형도 기본적으로 인가한다. 예를 들어 API 요청의 예외가 오류 렌더링 경로로 넘어가면 그 디스패치에서 `SecurityFilterChain` 선택과 인가 규칙이 다시 적용될 수 있다. 원래 API는 허용됐는데 예상한 오류 응답 대신 403이 나온다면 필터 등록의 dispatcher type과 오류 렌더링 경로의 정책을 확인한다.

`dispatcherTypeMatchers(...)`로 정책을 정할 수 있다. 오류 응답을 렌더링하는 데 필요한 범위를 명시하고, 실제 예외로 생성한 ERROR 디스패치와 공개 URL에 대한 일반 요청을 각각 검증한다.

### 체인 매칭 범위와 로그인 엔드포인트

기본 `GET /login`·`POST /login`은 `formLogin()`을 설정한 체인이 실행될 때 처리된다. 예를 들어 `securityMatcher("/secured/**")`는 `/login`을 포함하지 않는다. 다른 체인이나 컨트롤러도 이 주소를 처리하지 않으면 404가 된다.

로그인 페이지·처리 URL을 매처 범위에 넣거나 해당 URL을 처리하는 체인을 따로 둔다. `loginPage()`로 커스텀 URL을 지정하면 애플리케이션이 실제 페이지를 제공한다.

## 심화 Q&A

### Q. 여러 `SecurityFilterChain`을 등록했는데 특정 경로가 어느 체인에도 안 걸리면 어떻게 되는가?
A. 매칭되는 체인이 없으면 보안 필터 없이 다음 Servlet 필터로 진행한다. 마지막 SecurityFilterChain의 securityMatcher를 제한하지 않아 전체 요청에 매칭되게 만들고 그 안에서 anyRequest 정책을 정한다. anyRequest는 체인 안의 인가 규칙이며 좁혀진 securityMatcher를 넓혀주지는 않는다.

### Q. `addFilterBefore`와 `addFilterAfter`를 잘못 쓰면 어떤 문제가 생기는가?
A. `ExceptionTranslationFilter`는 `chain.doFilter()`를 호출한 뒤쪽에서 발생한 `AuthenticationException` 또는 `AccessDeniedException`을 잡는다. 앞쪽 커스텀 인증 필터에서 던진 예외는 그 필터의 실패 핸들러나 `AuthenticationEntryPoint`에서 처리한다. 인증은 `AuthorizationFilter`가 접근을 검사하기 전에 끝나야 한다. Spring 빈인 필터를 보안 체인에도 추가한다면 Boot의 서블릿 필터 자동 등록으로 두 번 실행되는지 확인한다.

### Q. Stateless JWT 인증과 세션 기반 인증을 같은 애플리케이션에서 함께 쓸 때 필터 체인을 어떻게 나누는 것이 안전한가?
A. 예제의 API는 Authorization Bearer 헤더로만 인증하고 쿠키·브라우저가 자동 첨부하는 자격 증명을 사용하지 않는다는 전제에서 CSRF를 끈다. JWT를 쿠키에 저장했다면 STATELESS여도 CSRF 방어가 필요할 수 있다. 경로별 인증·세션·CSRF 정책을 분리하고 웹 체인은 세션 로그인과 CSRF 방어를 유지한다.

### Q. `authorizeHttpRequests`에서 규칙 선언 순서가 왜 중요한가?
A. 인가 규칙은 먼저 매칭된 규칙을 적용한다. 구체적인 공개 경로를 먼저 선언하고 anyRequest를 마지막에 둔다. anyRequest 뒤에 requestMatchers를 추가하면 단순히 가려지는 수준을 넘어 설정 오류가 발생할 수 있다.

### Q. Spring Security 6에서 `WebSecurityConfigurerAdapter`가 제거된 것이 필터 체인 구성에 어떤 실질적 차이를 만드는가?
A. 빈 구성은 설정 의존성과 여러 체인의 범위를 명시하기 쉽다. 이전 상속 구성에서도 여러 어댑터와 순서를 이용한 멀티 체인은 가능했으므로 이 기능이 처음 도입된 것으로 설명하면 안 된다. 각 체인의 매칭 범위·순서와 최종 fallback을 테스트한다.

## 관련 개념
- [JWT 인증](JWT%20인증.md)
- [OAuth2와 소셜 로그인](OAuth2와%20소셜%20로그인.md)
- [Filter와 Interceptor](../Spring%20MVC/Filter와%20Interceptor.md)

## 참고 자료

적용 범위: Spring Security 7.1.1의 필터 체인 구성, 7.2.0의 세 요청 경로와 디스패치 인가.

- [Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html) — 체인 선택과 예외 변환 필터.
- [Authorize HttpServletRequests 7.2.0](https://github.com/spring-projects/spring-security/blob/7.2.0/docs/modules/ROOT/pages/servlet/authorization/authorize-http-requests.adoc) — 기본 디스패치 인가와 `dispatcherTypeMatchers`.
- [Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) — 기본 JWT 인증 구성.
- [CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html) — 헤더 전용 인증과 CSRF 구분.
- [Authentication persistence](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html) — SecurityContextHolderFilter의 읽기와 명시적 저장.
- [Security 7.1.1 Java Configuration 고정 문서](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/docs/modules/ROOT/pages/servlet/configuration/java.adoc) — securityMatcher와 기본 로그인 URL 범위·커스텀 로그인 페이지의 책임.
- [BearerTokenAuthenticationFilter 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/authentication/BearerTokenAuthenticationFilter.java) — Bearer 토큰 인증과 실패 시 failure handler 처리.
- [FilterOrderRegistration 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java) — AuthorizationFilter보다 앞선 CSRF 필터 순서.
- [CsrfFilter 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/web/src/main/java/org/springframework/security/web/csrf/CsrfFilter.java) — CSRF 검사 실패 시 다음 필터로 진행하지 않는 경로.
