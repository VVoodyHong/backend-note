---
category: "Spring/Spring Security"
tags: ["spring", "oauth2", "oidc", "social-login", "spring-security", "authentication"]
aliases: ["OAuth 2.0"]
updated: 2026-12-20
---

# OAuth2와 소셜 로그인

## 핵심 정의
OAuth 2.0은 사용자가 승인한 범위에서 클라이언트가 리소스에 접근하도록 위임하는 표준(RFC 6749)이다. 사용자가 인가 서버에서 인증하고 범위를 승인하면 클라이언트는 그 범위(scope)의 접근 토큰(Access Token)을 받아 리소스 서버에 보낸다.

소셜 로그인에서 클라이언트가 로그인한 사용자의 신원도 확인해야 하면 OpenID Connect(OIDC)를 함께 사용한다. OIDC는 OAuth 2.0 흐름에 ID 토큰(ID Token)과 사용자 인증 계약을 추가한다. 같은 사용자가 [[#두 탭에서 로그인을 시작했다면|두 탭에서 로그인을 시작한 경우]]에는 돌아온 응답이 어느 시도에 해당하는지도 구분해야 한다.

## 동작 원리 / 구조

이 예제에서 Spring 앱은 PKCE(Proof Key for Code Exchange)로 로그인 시작과 코드 교환을 연결한다. 앱은 매번 새 검증값(`code_verifier`)을 만들고, 여기서 계산한 `code_challenge`를 인가 요청에 넣는다. 검증값 자체는 서버 측 앱에 보관한다.

```mermaid
sequenceDiagram
    accTitle: 브라우저가 전달하는 코드와 서버가 교환하는 토큰
    accDescr: Spring 앱이 만든 challenge와 state를 브라우저가 인가 서버로 보낸다. 로그인 뒤 앱은 콜백의 state를 대조하고, 인가 코드와 보관한 verifier를 인가 서버에 보내 토큰을 받는다.
    participant B as 브라우저
    participant C as Spring 앱
    participant P as 인가 서버
    B->>C: 로그인 시작
    C-->>B: 인가 URL로 리다이렉트
    B->>P: state와 challenge<br/>로그인·동의
    P-->>B: 콜백 URL로 리다이렉트
    B->>C: code와 state 전달
    C->>P: code와 verifier
    P-->>C: Access Token<br/>OIDC이면 ID Token 포함
```

**콜백에서 누가 무엇을 비교할까?** Spring 앱은 브라우저가 돌려준 `state`를 [[#두 탭에서 로그인을 시작했다면|로그인할 때 세션에 저장한 요청]]과 대조한다. 코드 교환 때는 인가 서버가 `code_verifier`로 계산한 값과 인가 코드에 묶어 둔 `code_challenge`를 비교한다.

OIDC에서 사용자 정보가 더 필요하면 앱은 Access Token으로 UserInfo API를 호출한다. 검증된 ID Token과 UserInfo의 사용자 식별자가 일치하는지 확인한 뒤 자체 계정에 연결한다.

### 로그인 전후에 보관하는 값
- `ClientRegistration`은 제공자별 클라이언트 ID·비밀, 인가·토큰 주소, 요청할 범위를 담는다.
- 로그인 요청 저장소는 최초 요청의 `state`와 PKCE verifier 등 콜백 검증에 필요한 상태를 보관한다. 기본 구현은 HTTP 세션을 사용한다. 아래의 발급 완료 토큰 저장소와는 수명이 다르다.

  ```java
  AuthorizationRequestRepository<OAuth2AuthorizationRequest>
      requests = new HttpSessionOAuth2AuthorizationRequestRepository();
  ```
- `OAuth2AuthorizedClientService`는 코드 교환 뒤 받은 Access Token을 애플리케이션에서 저장·조회한다. Refresh Token도 발급됐다면 함께 보관할 수 있다.
- `OAuth2UserService`는 OAuth2 사용자 정보 응답을 사용자 객체로 매핑한다. `OidcUserService`는 검증된 ID Token과 필요할 때 조회한 UserInfo 응답으로 OidcUser를 구성하므로 항상 추가 UserInfo HTTP 요청이 발생하는 것은 아니다. OAuth2용 userService와 OIDC용 oidcUserService를 구분해 확장한다.

### 제공자 등록과 사용자 정보 매핑

Spring Boot 4.1.1의 스타터는 `org.springframework.boot:spring-boot-starter-security-oauth2-client`다. Boot 3 계열의 `spring-boot-starter-oauth2-client`는 4.1.1에서 폐기 예정 호환 스타터로 남아 있다. Spring Security OAuth2 Client와 JOSE 모듈이 인가 코드(Authorization Code) 방식 로그인을 지원한다.

다음은 Boot 앱의 `application.yml`에 구글과 카카오를 등록하는 예다. 제공자에서 발급한 클라이언트 ID와 비밀은 환경 변수로 주입한다. 구글은 `openid`를 요청하고, 카카오는 아래 사용자 정보 API에서 `id`를 읽는 구성이다.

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

이 설정에서 카카오는 OAuth2 사용자 정보 처리 경로를, 구글은 `openid`를 요청해 OIDC 경로를 탄다. 아래 코드는 카카오용 `customOAuth2UserService`와 공통 로그인 성공 처리기 `oAuth2AuthenticationSuccessHandler`를 보안 설정 클래스에 주입해 둔 경우다. 구글의 사용자 매핑까지 바꾸려면 `userInfoEndpoint`에서 `oidcUserService(...)`도 설정한다.

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/login/**").permitAll()
            .anyRequest().authenticated())
        .oauth2Login(oauth2 -> oauth2
            .userInfoEndpoint(info ->
                info.userService(customOAuth2UserService))
            .successHandler(oAuth2AuthenticationSuccessHandler));
    return http.build();
}
```

## 실무 관점
- **제공자 설정** — 카카오는 OIDC를 지원하며 앱 설정과 요청 scope에 따라 활성화한다. 위 카카오 YAML은 OAuth2 사용자 정보 API 방식의 예시다. OIDC 모드를 사용하려면 제공자의 discovery·openid scope·콘솔 설정을 맞춘다.
- **회원 연동** — OIDC 외부 계정 키는 발급자 `iss`와 식별자 `sub`의 쌍이다. 검증한 ID Token의 `sub`가 `reader-7`일 때 Spring Security 7.2.0의 `OidcUserService`가 UserInfo를 처리한 결과다.

  | UserInfo의 `sub` | 결과 |
  |---|---|
  | `reader-7` | 해당 사용자 반환 |
  | `reader-8` 또는 누락 | 인증 실패 |

  실패 코드는 `invalid_user_info_response`다. 이메일이 같아도 두 식별자를 대신할 수 없다. 순수 OAuth 사용자 정보 API를 쓸 때는 제공자와 그 제공자의 안정적인 사용자 ID를 계정 키로 사용한다.
- **로그인에 쓰는 세 가지 상태** — [[#두 탭에서 로그인을 시작했다면|콜백까지 유지할 인가 요청]], 로그인한 사용자를 식별하는 자체 세션, 제공자 API에 보낼 토큰의 저장 위치와 수명을 따로 정한다. 주문 API의 [[#Q. 로그인한 앱은 어떤 토큰으로 주문 API를 호출할까?|수신 대상과 토큰의 용도]]도 구분한다.
- **로그인 요청 검증** — 브라우저 세션에 연결한 `state`는 로그인 CSRF를 방어한다. PKCE는 인가 코드가 다른 요청에 사용되는 위험을 줄인다. [[#Q. 인가 코드와 PKCE를 함께 쓰는 이유는?|어느 단계에 어떤 값이 필요한지]] 구분한다.
- **콜백 주소와 제공 범위** — 콜백 요청이 돌아오지 않으면 제공자 콘솔의 redirect URI를 실제 요청의 스킴·호스트·경로와 대조한다. 개발의 HTTP 주소와 운영의 HTTPS 주소는 구분해 등록한다. 로그인은 됐는데 이메일이 없다면 요청한 scope와 제공자의 동의·제공 범위를 확인한다.

## 심화 Q&A

### Q. 구글과 카카오 예제는 어떤 응답으로 사용자를 식별할까?
위 설정에서 구글은 `openid`를 요청해 ID Token을 받고, 카카오는 사용자 정보 API의 `id`를 읽는다. OIDC에서는 ID Token의 서명, 발급자(`iss`), 수신 대상(`aud`), 만료와 필요한 `nonce` 등을 검증한 뒤 발급자와 사용자 식별자(`sub`)를 함께 사용한다. UserInfo가 필요하면 제공자 메타데이터에서 실제 주소를 확인한다.

### Q. 로그인 시작과 콜백을 어떻게 같은 시도로 연결하는가?
서버는 로그인 시작 시 예측하기 어려운 `state`를 만들어 해당 브라우저 세션의 인가 요청과 함께 보관한다. 콜백을 받으면 저장된 요청을 찾고 `state`를 비교한다. 연결할 요청이 없거나 값이 다르면 그 결과로 로그인하지 않는다. 코드 교환 시 제시하는 PKCE verifier는 해당 인가 코드에 연결된 별도의 값이다.

#### 두 탭에서 로그인을 시작했다면

Spring Security 7.2.1의 `HttpSessionOAuth2AuthorizationRequestRepository`에 같은 세션의 요청 두 개를 차례로 저장했다. A와 B는 서로 다른 `state`를 가진 로그인 시도다. 아래 콜백에서는 요청을 꺼내며 제거하는 `removeAuthorizationRequest()`의 반환값을 확인했다.

```text
A 시작 → 세션에 A 저장
B 시작 → 같은 자리에 B 저장
A 복귀 → 일치 없음 · B 유지
B 복귀 → B 반환 후 제거
```

같은 순서로 두 로그인을 시작하되 각자 다른 세션을 쓰자 두 콜백이 각각 A와 B를 받았다. 차이는 **세션 하나에 인가 요청 하나만 보관**한다는 점이다. 여러 탭에서만 로그인이 실패하면 요청이 같은 서버에 도착했는지와 함께 두 탭이 세션을 공유했는지, 어느 탭에서 나중에 시작했는지도 확인한다.

### Q. 서로 다른 제공자가 같은 이메일을 보내면 계정을 합쳐도 될까?
이메일만으로 계정을 합치지 않는다. 이메일은 제공되지 않거나 검증되지 않았을 수 있다. OIDC에서는 발급자와 사용자 식별자의 쌍 `(iss, sub)`을 저장한다. 제공자 A의 사용자 42와 제공자 B의 사용자 42는 두 개의 식별자다. 반대로 제공자 A의 사용자 42가 이메일 주소를 바꿔도 기존 식별자는 그대로다. 사용자가 두 로그인을 하나로 연결하려면 기존 계정에 인증된 상태에서 새 제공자 인증까지 마쳐 두 계정의 통제권을 확인한다.

### Q. 로그인한 앱은 어떤 토큰으로 주문 API를 호출할까?
주문 API가 신뢰하는 발급자에게 주문 API용으로 발급받은 액세스 토큰을 보낸다. 주문 앱 `orders-web`이 소셜 로그인으로 받은 ID Token의 `aud`에는 로그인 클라이언트인 `orders-web`의 `client_id`가 들어간다. 함께 받은 Access Token을 제공자의 UserInfo에 쓰는 구성에서는 그 토큰을 제공자 API에 보낸다.

주문 앱이 자체 API에 JWT 액세스 토큰을 쓰기로 했다면, [[JWT 인증#`aud`가 하나일 때와 여러 개일 때|주문의 수신 대상 orders-api]]를 발급 정책과 검증기 양쪽에 등록할 수 있다. RFC 9068을 따르는 리소스 서버는 토큰의 `aud`에 자신의 식별자가 있어야 받아들인다. API에서 검사하는 서명·발급자·수신 대상의 관계는 [[JWT 인증#Q. 같은 발급자의 JWT를 두 API가 다르게 판단할 수 있을까?|JWT의 신뢰 조건]]에서 이어서 확인한다.

### Q. 다른 인스턴스에서 제공자 토큰을 찾지 못하는 이유는?
기본 `InMemoryOAuth2AuthorizedClientService`는 발급받은 토큰을 자기 메모리에 보관한다. 같은 클라이언트 등록 정보를 쓰는 두 서비스 객체 A·B를 만들고 A에만 `google`로 로그인한 `mina`의 테스트용 인가 클라이언트를 저장했다. Spring Security 7.2.1의 `loadAuthorizedClient(등록 ID, 사용자 이름)` 호출 결과다.

| 조회한 곳 | 등록 ID | 사용자 | 결과 |
|---|---|---|---|
| A | `google` | mina | 찾음 |
| A | `kakao` | mina | 없음 |
| A | `google` | jin | 없음 |
| B | `google` | mina | 없음 |

A에서도 등록 ID와 사용자 이름이 모두 일치해야 찾았다. B는 같은 키로 조회해도 A의 저장 내용을 볼 수 없다. 인스턴스끼리 공유하거나 재시작 뒤에도 조회해야 한다면 `JdbcOAuth2AuthorizedClientService` 같은 영속 저장 구현을 검토한다. 웹 요청 사이의 저장·조회는 `OAuth2AuthorizedClientRepository`, 앱 단위 관리는 `OAuth2AuthorizedClientService`가 담당한다.

로그인 시작 요청과 콜백이 서로 다른 인스턴스로 가는 경우에는 **인증 요청 저장소**도 공유돼야 한다. 발급된 토큰을 JDBC에 저장해도 로그인 중인 `state`·verifier가 들어 있는 세션은 자동 공유되지 않는다. 요청 저장소와 로그인 후 세션, 발급된 토큰 각각의 수명·공유 범위를 확인한다.

### Q. 인가 코드와 PKCE를 함께 쓰는 이유는?
코드를 토큰으로 바꾸는 앱이 최초 요청 때 준비한 검증값도 가지고 있는지 확인하기 위해서다. Spring Security 7.2.1에서 `openid` 범위를 요청하고 기본 인가 요청 생성기와 토큰 요청 변환기가 만든 파라미터를 비교했다.

클라이언트 인증 방식은 기밀 클라이언트에서 `client_secret_basic`, 공개 클라이언트에서 `none`으로 지정했다. 표는 `requireProofKey`를 바꿨을 때 PKCE를 사용했는지 보여 준다.

| 설정 | 기밀 | 공개 |
|---|---|---|
| 생략 | 사용 | 사용 |
| `true` | 사용 | 사용 |
| `false` | 미사용 | 사용 |

PKCE를 쓴 경우 인가 URL에는 `code_challenge`와 변환 방식 `S256`이 들어갔다. 토큰 요청에는 인가 코드와 함께 **세션에서 꺼낸 검증값**이 `code_verifier`로 들어갔다. 제공자에게 요청을 보내기 전까지의 비교다.

Spring Security 7.1.1과 7.2.1은 모두 `ClientSettings` 빌더에서 `requireProofKey`의 기본값을 `true`로 둔다. 공개 클라이언트라면 이 값과 관계없이 기본 인가 요청 생성기가 PKCE를 적용한다.

RFC 9700은 브라우저에 액세스 토큰을 직접 전달하는 implicit 방식보다 code 응답을 권고하고, 사용자의 비밀번호를 클라이언트가 직접 받는 Resource Owner Password Credentials grant를 금지한다. TLS, 정확한 리다이렉트 URI와 안전한 토큰 저장도 필요하다.

## 관련 개념
- [JWT 인증](JWT%20인증.md)
- [Security Filter Chain](Security%20Filter%20Chain.md)
- [RESTful API 설계 원칙](../../시스템%20설계/API%20설계%20원칙/RESTful%20API%20설계%20원칙.md) — 로그인 콜백에 저장하는 상태와 이후 API 요청마다 전달하는 인증 정보를 구분한다.

## 참고 자료

OpenID Connect Core 1.0과 RFC 9700을 기준으로 한다. 스타터는 Boot 4.1.1, PKCE는 Spring Security 7.1.1·7.2.1, OIDC UserInfo 검증은 7.2.0, 인가 요청과 인가 클라이언트 저장소 예제는 7.2.1을 다룬다.

### 로그인 구성과 제공자 등록

- [OAuth2 Login Core](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/core.html) — 로그인·클라이언트 설정.
- [Boot 4.1.1 OAuth2 starter](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/starter/spring-boot-starter-security-oauth2-client/build.gradle) — OAuth2 정식 스타터 이름.
- [Boot 4.1.1 compatibility starter](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/starter/spring-boot-starter-oauth2-client/build.gradle) — 호환 스타터 deprecation.
- [카카오 로그인](https://developers.kakao.com/docs/ko/kakaologin/common) — OIDC 지원과 제공자 엔드포인트.

### 인가 요청과 PKCE

- [RFC 7636 §4](https://www.rfc-editor.org/rfc/rfc7636.html#section-4) · [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) — PKCE 검증 절차, CSRF 방어와 비밀번호 기반 그랜트 금지.
- [세션 기반 인가 요청 저장소 7.2.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/HttpSessionOAuth2AuthorizationRequestRepository.java) — 저장된 인가 요청과 `state`의 대조 및 제거 시점.
- [OAuth2 Authorization Grants](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/authorization-grants.html) — PKCE와 인증 요청 저장소.
- [ClientRegistration 7.1.1](https://github.com/spring-projects/spring-security/blob/7.1.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/registration/ClientRegistration.java) · [7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/registration/ClientRegistration.java#L791-L817) — `ClientSettings.Builder`의 `requireProofKey` 기본값.
- [Spring Security 7.1.1 인가 요청 생성](https://github.com/spring-projects/spring-security/blob/7.1.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/DefaultOAuth2AuthorizationRequestResolver.java) · [7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/DefaultOAuth2AuthorizationRequestResolver.java#L194-L211) — 클라이언트 인증 방식과 설정에 따른 PKCE 적용 조건.
- [7.2.1의 PKCE 설정](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/OAuth2AuthorizationRequestCustomizers.java#L74-L92) · [코드 교환 파라미터](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/endpoint/OAuth2AuthorizationCodeGrantRequest.java#L74-L86) — 인가 요청 속성에 둔 검증값을 토큰 요청에 넣는 순서.

### 토큰 대상·사용자 확인과 저장

- [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) — §2의 ID Token `aud`, ID Token 검증, `iss`·`sub` 식별자 및 §5.3.2의 UserInfo `sub` 일치 요구.
- [RFC 9068 §4](https://www.rfc-editor.org/rfc/rfc9068.html#section-4) — JWT 액세스 토큰의 수신 대상에 대한 리소스 서버 검증.
- [OidcUserService 7.2.0](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/oidc/userinfo/OidcUserService.java) — 조건부 UserInfo 조회와 `sub` 누락·불일치 처리.
- [OAuth2 Client Core](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/core.html) — Service/Repository 역할과 JDBC 저장.
- [인메모리 인가 클라이언트 서비스 7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/InMemoryOAuth2AuthorizedClientService.java#L75-L100) — 등록 ID와 사용자 이름을 사용한 저장과 조회.
