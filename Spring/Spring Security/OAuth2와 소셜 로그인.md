---
category: "Spring/Spring Security"
tags: ["spring", "oauth2", "oidc", "social-login", "spring-security"]
updated: 2026-12-01
---

# OAuth2와 소셜 로그인

## 핵심 정의
OAuth 2.0은 사용자가 승인한 범위에서 클라이언트가 리소스에 접근하도록 위임하는 표준(RFC 6749)이다. 사용자가 인가 서버에서 인증하고 범위를 승인하면 클라이언트는 그 범위(scope)의 접근 토큰(Access Token)을 받아 리소스 서버에 보낸다.

소셜 로그인에서 클라이언트가 로그인한 사용자의 신원도 확인해야 하면 OpenID Connect(OIDC)를 함께 사용한다. OIDC는 OAuth 2.0 흐름에 ID 토큰(ID Token)과 사용자 인증 계약을 추가한다.

Spring Boot 4.1.1의 스타터는 `org.springframework.boot:spring-boot-starter-security-oauth2-client`다. Boot 3 계열의 `spring-boot-starter-oauth2-client`는 4.1.1에서 폐기 예정 호환 스타터로 남아 있다. Spring Security OAuth2 Client와 JOSE 모듈이 Authorization Code 방식 로그인을 지원한다.

## 동작 원리 / 구조

```mermaid
sequenceDiagram
    accTitle: 브라우저가 전달하는 코드와 서버가 교환하는 토큰
    accDescr: 브라우저가 인가 서버의 로그인과 동의를 거쳐 code와 state를 Spring 앱의 콜백으로 전달한다. 이 서버 측 앱이 인가 서버와 코드를 교환하고 토큰을 받는다.
    participant B as 브라우저
    participant C as Spring 앱
    participant P as 인가 서버
    B->>C: 로그인 시작
    C-->>B: 인가 URL로 리다이렉트
    B->>P: 인가 요청 후 로그인·동의
    P-->>B: 콜백 URL로 리다이렉트
    B->>C: code와 state 전달
    C->>P: 코드 교환 · PKCE verifier
    P-->>C: Access Token<br/>OIDC이면 ID Token 포함
```

브라우저는 인가 코드를 콜백에 전달한다. 위 예제의 서버 측 Spring 앱이 `state`를 확인하고, 등록한 클라이언트 인증 방식과 PKCE를 적용해 코드를 토큰으로 교환한다. 사용자 정보가 더 필요하면 앱이 Access Token으로 제공자의 UserInfo API를 호출한다. OIDC에서는 검증된 ID Token과 사용자 정보의 식별자가 일치하는지 확인한 뒤 자체 계정에 연결한다.

Spring Security의 핵심 컴포넌트:
- `ClientRegistration`: 각 소셜 로그인 제공자(provider)별 client-id, client-secret, authorization-uri, token-uri, scope 등 설정 정보.
- 로그인 요청 저장소는 최초 요청의 `state`와 PKCE verifier 등 콜백 검증에 필요한 상태를 보관한다. 기본 구현은 HTTP 세션을 사용한다. 아래의 발급 완료 토큰 저장소와는 수명이 다르다.

  ```java
  AuthorizationRequestRepository<OAuth2AuthorizationRequest>
      requests = new HttpSessionOAuth2AuthorizationRequestRepository();
  ```
- `OAuth2AuthorizedClientService`: 발급받은 Access Token/Refresh Token을 저장·조회.
- `OAuth2UserService`는 OAuth2 사용자 정보 응답을 사용자 객체로 매핑한다. `OidcUserService`는 검증된 ID Token과 필요할 때 조회한 UserInfo 응답으로 OidcUser를 구성하므로 항상 추가 UserInfo HTTP 요청이 발생하는 것은 아니다. OAuth2용 userService와 OIDC용 oidcUserService를 구분해 확장한다.

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: [openid, profile, email]
          kakao:
            client-id: ${KAKAO_CLIENT_ID}
            client-secret: ${KAKAO_CLIENT_SECRET}
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/kakao"
            client-authentication-method: client_secret_post
        provider:
          kakao:
            authorization-uri: https://kauth.kakao.com/oauth/authorize
            token-uri: https://kauth.kakao.com/oauth/token
            user-info-uri: https://kapi.kakao.com/v2/user/me
            user-name-attribute: id
```

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/login/**").permitAll()
            .anyRequest().authenticated())
        .oauth2Login(oauth2 -> oauth2
            .userInfoEndpoint(userInfo -> userInfo.userService(customOAuth2UserService))
            .successHandler(oAuth2AuthenticationSuccessHandler));
    return http.build();
}
```

## 실무 관점
- **제공자 설정**: 카카오는 OIDC를 지원하며 앱 설정과 요청 scope에 따라 활성화한다. 위 카카오 YAML은 OAuth2 사용자 정보 API 방식의 예시다. OIDC 모드를 사용하려면 제공자의 discovery·openid scope·콘솔 설정을 맞춘다. 예제는 `userInfoEndpoint` 안에서 `userService(...)`를 지정해 카카오 OAuth2 사용자 정보를 읽는다. `openid`를 요청하는 구글 경로까지 바꾸려면 같은 DSL의 `oidcUserService(...)`를 설정한다.
- **회원 연동** — OIDC 외부 계정 키는 발급자 `iss`와 식별자 `sub`의 쌍이다. 검증한 ID Token의 `sub`가 `reader-7`일 때 Spring Security 7.2.0의 `OidcUserService`가 UserInfo를 처리한 결과다.

  | UserInfo의 `sub` | 결과 |
  |---|---|
  | `reader-7` | 해당 사용자 반환 |
  | `reader-8` 또는 누락 | 인증 실패 |

  실패 코드는 `invalid_user_info_response`다. 이메일이 같아도 두 식별자를 대신할 수 없다. 순수 OAuth 사용자 정보 API를 쓸 때는 제공자와 그 제공자의 안정적인 사용자 ID를 계정 키로 사용한다.
- **토큰 저장**: 기본 InMemoryOAuth2AuthorizedClientService는 재시작·다중 인스턴스 공유에 한계가 있다. 외부 API 지속 호출과 갱신이 필요하면 JdbcOAuth2AuthorizedClientService 또는 적절한 공유 저장 구현을 고려한다. 토큰 저장과 로그인 HttpSession 공유는 별개의 문제다.
- **로그인 후 자체 인증 수단 발급**: 소셜 로그인 성공 후 그 자체로 API 인증에 쓰기보다, 자체 JWT 또는 세션을 발급해 이후 요청은 자체 토큰으로 처리하는 구조가 일반적이다. 소셜 제공자의 Access Token을 그대로 자사 API 인증에 재사용하면 제공자 쪽 토큰 정책 변경에 서비스 전체가 종속된다.
- **state와 PKCE**: state는 인증 요청과 콜백을 브라우저 세션에 결합해 로그인 CSRF를 방어한다. PKCE는 코드와 원래 요청의 verifier를 결합해 코드 탈취·주입을 완화한다. 각각의 검증을 생략하지 말고 제공자와 클라이언트 타입에 맞춰 적용한다.
- **PKCE와 클라이언트 종류** — Spring Security 7.1.1의 `ClientRegistration`에서 `ClientSettings` 빌더는 기본적으로 `requireProofKey=true`다. 따라서 기본 인가 요청 생성기는 client secret이 있는 기밀 클라이언트의 Authorization Code 흐름에도 PKCE를 넣는다.

  공개 클라이언트(인증 방식 `none`)에서는 이 값을 `false`로 바꿔도 PKCE가 적용된다. 기밀 클라이언트에서 미지원 제공자와 연동할 때는 해당 등록의 설정을 확인한다.
- **콜백 주소와 제공 범위** — 콜백 요청이 돌아오지 않으면 제공자 콘솔의 redirect URI를 실제 요청의 스킴·호스트·경로와 대조한다. 개발의 HTTP 주소와 운영의 HTTPS 주소는 구분해 등록한다. 로그인은 됐는데 이메일이 없다면 요청한 scope와 제공자의 동의·제공 범위를 확인한다.

## 심화 Q&A

### Q. OAuth2와 OIDC의 근본적인 차이는 무엇이며, 소셜 로그인 구현에 어떤 실질적 차이를 만드는가?
A. OAuth2는 리소스 접근 위임을 다루고 OIDC는 openid scope, ID Token과 인증 의미를 추가한다. ID Token의 서명·iss·aud·만료와 필요한 nonce 등을 검증한 뒤 신원을 받아들인다. /userinfo는 관례적인 경로 예시이며 실제 주소는 discovery로 찾는다. email 클레임은 항상 있거나 인증됐다고 보장되지 않는다.

### Q. 로그인 시작과 콜백을 어떻게 같은 시도로 연결하는가?
A. 서버는 로그인 시작 시 예측하기 어려운 `state`를 만들어 해당 브라우저 세션의 인가 요청과 함께 보관한다. 콜백을 받으면 저장된 요청을 찾고 `state`를 비교한다. 연결할 요청이 없거나 값이 다르면 그 결과로 로그인하지 않는다. 코드 교환 시 제시하는 PKCE verifier는 해당 인가 코드에 연결된 별도의 값이다.

### Q. 여러 소셜 제공자가 동일한 이메일을 반환할 때 계정을 자동 병합해도 되는가?
A. OIDC에서는 발급자와 사용자 식별자의 쌍 `(iss, sub)`을 저장한다. 제공자 A의 사용자 42와 제공자 B의 사용자 42는 두 개의 식별자다. 반대로 제공자 A의 사용자 42가 이메일 주소를 바꿔도 기존 식별자는 그대로다. 사용자가 두 로그인을 하나로 연결하려면 기존 계정에 인증된 상태에서 새 제공자 인증까지 마쳐 두 계정의 통제권을 확인한다.

### Q. 소셜 로그인에서 받은 Access Token을 자사 리소스 서버 인증에 그대로 재사용하면 안 되는 이유는?
A. 소셜 제공자의 Access Token은 그 제공자의 API(예: 사용자 프로필 조회)에 접근하기 위한 용도로 발급된 것이며, audience(수신 대상)가 자사 서버가 아니다. 이를 자사 API 인증에 재사용하면 토큰 검증 책임이 외부 제공자에 종속되고, 제공자가 토큰 형식이나 만료 정책을 바꾸면 서비스 인증이 깨진다. 로그인 성공 후에는 자체 세션 또는 JWT를 별도로 발급하는 것이 표준적인 패턴이다.

### Q. `OAuth2AuthorizedClientService`를 기본 InMemory 구현 그대로 운영 환경에 쓰면 어떤 문제가 생기는가?
A. 토큰이 공유되지 않으면 다른 인스턴스의 외부 API 호출·갱신이 실패할 수 있고 재시작하면 소실된다. 지속 보관이 필요한 경우 JdbcOAuth2AuthorizedClientService 등으로 대체한다. OAuth2AuthorizedClientRepository는 HTTP 요청 맥락의 저장·조회 추상화이고 Service와 같은 인터페이스가 아니다. 모든 소셜 로그인에서 제공자 토큰의 영구 저장이 필수인 것은 아니다.

로그인 시작 요청과 콜백이 서로 다른 인스턴스로 가는 경우에는 **인증 요청 저장소**도 공유돼야 한다. 발급된 토큰을 JDBC에 저장해도 로그인 중인 `state`·verifier가 들어 있는 세션은 자동 공유되지 않는다. 요청 저장소와 로그인 후 세션, 발급된 토큰 각각의 수명·공유 범위를 확인한다.

### Q. Authorization Code Grant 대신 Implicit Grant나 Resource Owner Password Grant를 소셜 로그인에 쓰지 않는 이유는?
A. RFC 9700은 브라우저에 Access Token을 직접 발급하는 implicit 방식 대신 code 응답을 권고하며 Resource Owner Password Credentials grant는 MUST NOT으로 금지한다. Authorization Code와 PKCE는 코드 가로채기·재사용을 완화하지만 토큰이 절대로 노출되지 않는다는 보장은 아니다. TLS, 정확한 redirect URI와 토큰의 안전한 저장도 필요하다.

## 관련 개념
- [JWT 인증](JWT%20인증.md)
- [Security Filter Chain](Security%20Filter%20Chain.md)
- [RESTful API 설계 원칙](../../시스템%20설계/API%20설계%20원칙/RESTful%20API%20설계%20원칙.md) — 로그인 콜백에 저장하는 상태와 이후 API 요청마다 전달하는 인증 정보를 구분한다.

## 참고 자료

적용 범위: Spring Security 7.1.1의 PKCE와 7.2.0의 OIDC UserInfo 검증, OpenID Connect Core 1.0, RFC 9700 및 Boot 4.1.1 starter 구성.

- [OAuth2 Login Core](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/core.html) — 로그인·클라이언트 설정.
- [OAuth2 Client Core](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/core.html) — Service/Repository 역할과 JDBC 저장.
- [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html#UserInfoResponse) — ID Token 검증, `iss`·`sub` 식별자 및 §5.3.2의 UserInfo `sub` 일치 요구.
- [OAuth 보안 권고](https://www.rfc-editor.org/rfc/rfc9700.html) — PKCE·CSRF·password grant 금지.
- [카카오 로그인](https://developers.kakao.com/docs/ko/kakaologin/common) — OIDC 지원과 제공자 엔드포인트.
- [Boot 4.1.1 OAuth2 starter](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/starter/spring-boot-starter-security-oauth2-client/build.gradle) — OAuth2 정식 스타터 이름.
- [Boot 4.1.1 compatibility starter](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/starter/spring-boot-starter-oauth2-client/build.gradle) — 호환 스타터 deprecation.
- [OidcUserService 7.2.0](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/oidc/userinfo/OidcUserService.java) — 조건부 UserInfo 조회와 `sub` 누락·불일치 처리.
- [OAuth2 Authorization Grants](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/authorization-grants.html) — PKCE와 인증 요청 저장소.
- [ClientRegistration 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/registration/ClientRegistration.java) — ClientSettings.Builder의 requireProofKey 기본값.
- [Spring Security 7.1.1 인가 요청 생성 소스](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/DefaultOAuth2AuthorizationRequestResolver.java) — 공개 클라이언트 또는 proof key 설정에 따른 PKCE 적용 조건.
