---
category: "Spring/Spring Security"
tags: ["spring", "jwt", "spring-security", "stateless-auth", "token", "authentication"]
aliases: ["JSON Web Token"]
updated: 2026-12-20
---

# JWT 인증

## 핵심 정의
JWT(JSON Web Token)는 발급자나 만료 시각 같은 정보를 JSON으로 전달하는 토큰이다. 이름과 값으로 표현한 정보 하나를 클레임(claim)이라고 한다. 예를 들어 `"aud": "orders-api"`는 이 토큰을 받을 대상이 주문 API라는 뜻이다.

아래 예제는 서명된 JWS(JSON Web Signature)의 간결한 표현인 `header.payload.signature`를 쓴다. API는 서명을 검증해 변조 여부를 확인한다. 헤더와 페이로드는 Base64URL로 인코딩돼 있어 내용을 읽을 수 있다. 내용을 암호화하는 JWE(JSON Web Encryption) 형식도 있다.

API는 발급자(`iss`), 수신 대상(`aud`), 만료와 사용 시작 시각(`exp`·`nbf`), 용도와 권한을 함께 확인한다. 서명이 유효하고 주문을 읽을 권한이 있어도 [[#주문 조회 권한이 있어도 거부되는 경우|수신 대상이 다른 토큰은 거부한다]]. 사용자 인증 절차와 세션 사용 여부는 앱이 별도로 정한다.

## 동작 원리 / 구조

```mermaid
---
config:
  sequence:
    width: 58
    actorMargin: 24
    messageMargin: 16
    mirrorActors: false
---
sequenceDiagram
    accTitle: 토큰 발급과 API 검증, 갱신 요청의 목적지
    accDescr: 클라이언트는 인가 서버에서 액세스 토큰을 받아 API에 보낸다. API가 서명과 클레임을 검증하면 인증 정보를 설정하고 인가 단계로 진행한다. 검증에 실패하면 401을 돌려준다. 갱신 토큰은 인가 서버로 보낸다.
    participant C as 클라이언트
    participant I as 인가 서버
    participant R as API
    C->>I: 로그인·인가
    I-->>C: 액세스 토큰<br/>필요시 갱신 토큰
    C->>R: Bearer 요청
    R->>R: 서명·클레임 검증
    R-->>C: 검증 통과 · 인가에 따라 응답<br/>토큰 검증 실패 · 401
    C->>I: 갱신이 필요할 때 · 갱신 토큰
    I-->>C: 새 액세스 토큰
```

주문 API는 `Authorization: Bearer …` 헤더로만 인증한다. 쿠키나 브라우저가 자동으로 보내는 HTTP Basic 인증을 허용하지 않는 API 전용 설정이다. `BearerTokenAuthenticationFilter`가 토큰을 추출하면 `AuthenticationManager`를 거쳐 `JwtAuthenticationProvider`가 `JwtDecoder`로 검증한다. 아래 구성은 Boot의 Resource Server 스타터를 사용한다.

```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http)
        throws Exception {
    return http
        .csrf(AbstractHttpConfigurer::disable)
        .sessionManagement(s -> s.sessionCreationPolicy(
            SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(a ->
            a.anyRequest().authenticated())
        .oauth2ResourceServer(o ->
            o.jwt(Customizer.withDefaults()))
        .build();
}
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://idp.example.com/issuer
          audiences: orders-api
```

`issuer-uri`에는 실제 발급자 주소를 넣는다. `audiences`에는 이 API가 받아들일 수신 대상 `orders-api`를 지정했다. 허용 알고리즘·신뢰할 키·필수 클레임·시간 허용 오차는 발급 계약에 맞춘다. 잘못된 Bearer 토큰은 인증 실패로 처리하고, 커스텀 필터를 쓰더라도 예외와 SecurityContext 정리를 빠뜨리지 않는다.

### 발급자 메타데이터 조회와 키 로딩

앱이 기동하면 발급자의 공개 키도 준비돼 있을까? Spring Boot 4.2.1·Security 7.2.1에서 위 서블릿 앱을 설정별로 새로 띄웠다. 발급자 주소는 로컬 테스트 서버로 바꿨다. 이 서버는 발급자 메타데이터와 공개 키 목록(JSON Web Key Set, JWKS)을 서로 다른 주소로 제공한다.

두 앱 모두 `issuer-uri`와 `audiences`를 지정했다. 두 번째 앱에만 공개 키 목록 주소인 `jwk-set-uri`를 추가했다. 표는 MockMvc로 주문 API를 호출한 뒤 테스트 서버가 받은 **누적 요청 수**다. 각 칸은 **메타데이터 조회 · 키 목록 조회** 순이다.

| 확인 시점 | 발급자 주소만 | 키 주소도 지정 |
|---|---|---|
| 앱 기동 직후 | 0 · 0 | 0 · 0 |
| 토큰 없이 요청 → 401 | 0 · 0 | 0 · 0 |
| 유효한 토큰으로 요청 → 200 | 1 · 1 | 0 · 1 |
| 같은 토큰으로 즉시 재요청 → 200 | 1 · 1 | 0 · 1 |

첫 번째 앱은 `SupplierJwtDecoder`가 첫 JWT 디코딩까지 메타데이터 조회를 미룬다. 두 번째 앱은 키 주소를 이미 알지만 첫 검증에는 키가 필요하다. 두 앱 모두 기동에 성공해도 **첫 인증**은 발급 서버의 응답에 영향을 받을 수 있다.

키 주소를 지정해도 `issuer-uri`를 함께 두면 `iss` 검증을 유지한다. 같은 테스트 키로 서명하고 발급자만 바꾼 토큰은 두 앱 모두 401로 거부했다.

사용자 `JwtDecoder` 빈을 등록하면 Boot는 기본 디코더 구성을 건너뛴다. 이때는 초기화 시점과 키 위치를 직접 정하고, 위 설정의 발급자와 수신 대상 조건을 사용자 디코더의 검증기에 반영한다.

### 시간과 수신 대상을 검증기에 함께 등록하기

Security 7.1.1·7.2.0·7.2.1의 `JwtTimestampValidator`는 존재하는 `exp`·`nbf`를 기본 60초의 시간 오차(clock skew)를 두고 검사하며, 기본 설정에는 두 클레임의 누락을 거부하는 규칙이 없다. Access Token 계약에서 만료 시점이 필수라면 누락도 거부하도록 설정한다. 토큰 용도를 확인해 ID Token이 Access Token으로 해석되지 않게 한다.

`NimbusJwtDecoder.setJwtValidator(...)`는 설정된 클레임 검증기 전체를 교체한다. 새 검증기 조합에도 발급자·시간·수신 대상과 필요한 토큰 유형 검증을 포함한다. 다음은 신뢰할 키를 지정한 디코더에 적용할 검증기 조합이다.

```java
var timestamps = new JwtTimestampValidator();
timestamps.setAllowEmptyExpiryClaim(false); // 이 API의 Access Token 계약
var audienceValidator = new JwtClaimValidator<Collection<String>>("aud",
    values -> values != null && values.contains(expectedAudience));
decoder.setJwtValidator(JwtValidators.createDefaultWithValidators(List.of(
    new JwtIssuerValidator(expectedIssuer),
    audienceValidator,
    timestamps)));
```

`expectedIssuer`·`expectedAudience`는 서버의 신뢰 설정에서 얻는다. 기본 클레임 변환기는 문자열 하나로 받은 `aud`도 문자열 컬렉션으로 정규화한다. 위 조합은 표준 검증을 유지하면서 전달한 `JwtTimestampValidator`를 사용한다. 기본 시간 검증기와 별도의 시간 검증기를 함께 등록하면 두 시간 조건이 모두 적용되므로, 허용 오차는 이 검증기 하나에서 정한다.

#### `aud`가 하나일 때와 여러 개일 때

주문 API가 `expectedAudience`를 `orders-api`로 정한 경우다. Security 7.2.1에서 기본 클레임 변환기와 위 수신 대상 검증기만 실행했다.

| 받은 `aud` | 수신 대상 검사 |
|---|---|
| `"orders-api"` | 통과 |
| `["mobile", "orders-api"]` | 통과 |
| `"billing-api"` | 거부 |

#### 주문 조회 권한이 있어도 거부되는 경우

수신 대상과 권한은 각각 어떤 판단에 쓰일까? Security 7.2.1에서 같은 발급자의 테스트용 `Jwt` 객체에 위 클레임 검증기 조합을 실행했다. 서버 시계는 UTC 12:00, 만료 시각이 있는 경우는 12:30으로 고정했다. 검증을 통과한 경우에만 기본 권한 변환기를 실행했다.

| `aud` | `scope` | 클레임 검증 뒤 |
|---|---|---|
| `orders-api` | `orders.read` | 주문 읽기 권한 |
| `orders-api` | `profile.read` | 프로필 읽기 권한 |
| `billing-api` | `orders.read` | 수신 대상 불일치로 거부 |

첫 행에서 `exp`를 빼자 권한 변환 전에 거부됐다. 이 비교는 클레임 검증부터 시작하므로 서명 검증은 포함하지 않는다. 권한 변환기는 스코프 앞에 `SCOPE_`를 붙인다.

앞의 `authenticated()`는 인증 여부만 확인한다. 주문 조회에 `SCOPE_orders.read`를 요구하면 [[Security Filter Chain#주문 조회에서 Bearer 오류를 구별하기|프로필 권한만 가진 요청은 403]]이 된다.

#### 시간 오차가 정확히 60초인 경우

Spring Security 7.2.1에서 `setClock()`으로 서버 시계를 고정하고 기본 오차 60초로 시간 검증기만 실행했다. 시각은 UTC다. 앞의 두 행은 `nbf`를 생략했고, 뒤의 두 행은 **필수인 `exp`를 12:30:00**으로 고정했다.

| 검사할 시간 클레임 | 서버 시계 | 시간 검증 |
|---|---|---|
| `exp` 12:00:00 | 12:01:00 | 통과 |
| 같은 `exp` | 12:01:01 | 거부 |
| `nbf` 12:10:00 | 12:08:59 | 거부 |
| 같은 `nbf` | 12:09:00 | 통과 |

마지막 행에서 `exp`만 빼자 거부됐다. 예제의 `setAllowEmptyExpiryClaim(false)`가 만료 시각을 요구하기 때문이다. `nbf`도 필수라면 `setAllowEmptyNotBeforeClaim(false)`를 지정한다. 여러 인스턴스에서 결과가 다를 때는 토큰의 시각, 각 서버 시계와 적용한 시간 오차를 함께 비교한다.

## 실무 관점
- **검증에 필요한 상태** — 각 API가 서명과 클레임만으로 요청을 검증하면 로그인 세션을 매번 조회할 필요가 없다. 권한 변경이나 로그아웃을 즉시 반영해야 한다면 검증 경로에 폐기 상태를 확인할 방법을 둔다.
- **만료 시간 설계** — Access Token의 수명은 탈취 피해·재인증 비용·폐기 지연 요구로 결정한다. 특정 분/일 범위가 JWT 명세의 표준 기본값은 아니다. Refresh Token의 보관·만료·회전 정책은 별도로 설계한다.
- **저장 위치** — 브라우저의 `localStorage`에 넣은 토큰은 같은 출처의 스크립트에서 읽을 수 있다. `HttpOnly` 인증 쿠키를 쓰면 스크립트에서 직접 읽는 것을 막을 수 있지만 브라우저는 쿠키를 자동 전송할 수 있다. 이때는 [[Method Security와 CSRF 방어#CSRF 방어|쿠키 인증 경로의 CSRF 검사]]가 필요하다.
- **발급 내용과 검증 위치** — JWS의 페이로드는 읽을 수 있으므로 비밀번호나 노출하면 안 되는 개인정보를 넣지 않는다. 각 API 서버가 신뢰하는 키를 배포하고 서명과 만료를 검사한다. 페이로드 디코딩이나 클라이언트의 만료 검사만으로 서버 검증을 대신할 수 없다.
- **키 관리** — 비밀키와 개인키는 소스 저장소에 두지 않고 접근을 제한한 비밀 저장소에서 관리한다. 서명하는 서비스와 검증만 하는 서비스에 어떤 키가 필요한지 나눈다.

## 심화 Q&A

### Q. 특정 JWT를 만료 전에 거부하려면 폐기 기록을 얼마나 유지할까?
폐기 기록은 **검증기가 토큰을 받아들일 수 있는 마지막 시각**까지 유지한다. [[#시간 오차가 정확히 60초인 경우|만료 시각이 12시인 예]]에서는 12시 1분 정각에도 시간 검증을 통과했다. 만료와 동시에 폐기 기록을 지우면 이 구간에는 거부 근거가 사라진다.

발급자와 토큰 식별자(`jti`)로 폐기 상태를 기록하고 모든 인스턴스가 매 요청에 확인하도록 구성할 수 있다. [[세션 기반 인증과 토큰 기반 인증 비교#로그아웃 뒤 기존 액세스 토큰과 새 토큰 발급|갱신 토큰만 폐기한 경우와 폐기 조회를 캐시한 경우]]도 구분한다.

### Q. 갱신 토큰을 교체하면 이전 액세스 토큰도 폐기될까?
갱신 토큰 회전(Refresh Token Rotation)만으로 이미 발급된 액세스 토큰이 즉시 폐기되지는 않는다. 발급 서버는 이전 갱신 토큰을 소비하고 후속 갱신 토큰을 발급한다.

이 두 작업을 원자적으로 처리하고 어떤 토큰을 어떤 토큰으로 교체했는지 기록한다. 이미 소비한 토큰이 다시 들어오면 관련 갱신 권한을 폐기할 수 있다. 정상적인 동시 갱신·재시도와 부정 사용을 어떻게 구분하고 처리할지도 정한다.

### Q. 서명을 검증하는 각 API에 어떤 키를 배포할까?
각 API에서 직접 검증한다면 HS256은 서명에 사용한 비밀키가 필요하고 RS256은 발급자의 공개키가 필요하다. HS256의 비밀키를 받은 서비스는 직접 서명도 할 수 있다. 검증만 맡는 서비스가 많다면 발급자가 개인키를 보관하고 각 서비스가 공개키로 검증하도록 역할을 나눌 수 있다.

### Q. 접근을 즉시 차단해야 할 때 세션이 더 단순한 이유는?
관리자가 사용자를 차단한 직후부터 모든 인스턴스에서 접근을 거부해야 한다면 공유 세션 저장소에서 해당 세션을 무효화하는 방식이 단순할 수 있다. 이미 발급한 JWT도 즉시 거부하려면 API가 매번 폐기 상태나 계정 상태를 확인해야 한다.

### Q. 같은 발급자의 JWT를 두 API가 다르게 판단할 수 있을까?
각 API가 요구하는 수신 대상이 다르면 같은 JWT도 다르게 처리한다. 발급자의 서명을 확인해도 `aud`가 `orders-api`뿐인 토큰은 `billing-api`의 대상 검사를 통과하지 않는다. [[#주문 조회 권한이 있어도 거부되는 경우|수신 대상과 스코프를 하나씩 바꾼 결과]]에서도 API가 자신에게 발급된 토큰인지 먼저 확인한다.

## 관련 개념
- [Security Filter Chain](Security%20Filter%20Chain.md)
- [OAuth2와 소셜 로그인](OAuth2와%20소셜%20로그인.md)
- [TTL과 캐시 무효화 전략](../../캐시/캐시%20전략/TTL과%20캐시%20무효화%20전략.md) — 토큰을 만료 전에 철회할 때 서버에 둔 차단 기록을 언제까지 유지할지 판단한다.

## 참고 자료

JWT RFC 7519·8725, Spring Security 7.1.1·7.2.0·7.2.1의 검증기와 Boot 4.1.1·4.2.0·4.2.1의 Servlet Resource Server 디코더 자동 구성을 기준으로 한다.

### 토큰 형식과 디코더 구성

- [JWT 명세](https://www.rfc-editor.org/rfc/rfc7519.html) — JWS/JWE와 클레임.
- [JWT 보안 권고](https://www.rfc-editor.org/rfc/rfc8725.html) — 알고리즘·발급자·수신 대상 검증.
- [Spring Resource Server JWT 7.2.0](https://github.com/spring-projects/spring-security/blob/7.2.0/docs/modules/ROOT/pages/servlet/oauth2/resource-server/jwt.adoc) — 기본 디코더의 지연 탐색, JWK Set 주소 직접 지정과 `iss` 검증 유지, 기본 검증기와 추가 검증기의 결합.
- Boot 디코더 구성 [4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-security-oauth2-resource-server/src/main/java/org/springframework/boot/security/oauth2/server/resource/autoconfigure/JwtDecoderConfiguration.java) · [4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-security-oauth2-resource-server/src/main/java/org/springframework/boot/security/oauth2/server/resource/autoconfigure/JwtDecoderConfiguration.java) · [4.2.1](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security-oauth2-resource-server/src/main/java/org/springframework/boot/security/oauth2/server/resource/autoconfigure/JwtDecoderConfiguration.java#L105-L165) — 초기화 시점과 발급자·수신 대상 검증기의 조립.

### 클레임 검증과 권한 변환

- JwtTimestampValidator [7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTimestampValidator.java) · [7.2.0](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTimestampValidator.java) · [7.2.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTimestampValidator.java) — `exp`·`nbf` 누락 옵션, 기본 시간 오차와 시계 설정.
- [NimbusJwtDecoder 7.1.1 소스](https://github.com/spring-projects/spring-security/blob/7.1.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/NimbusJwtDecoder.java) — 검증기 교체 및 서명·클레임 처리 단계.
- [JwtValidators 7.1.1](https://github.com/spring-projects/spring-security/blob/7.1.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtValidators.java) · [7.2.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtValidators.java) — 전달한 시간 검증기와 기본 검증을 조합하는 경로.
- [JwtGrantedAuthoritiesConverter 7.2.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.1/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/authentication/JwtGrantedAuthoritiesConverter.java) — 스코프를 `SCOPE_` 접두사가 있는 권한으로 변환.
- [MappedJwtClaimSetConverter 7.2.0 소스](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/MappedJwtClaimSetConverter.java) · [7.2.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/MappedJwtClaimSetConverter.java) — 기본 `aud` 변환.

### 갱신 토큰 회전과 폐기

- [RFC 7009 §2.1·§3](https://www.rfc-editor.org/rfc/rfc7009.html) — 갱신 토큰 폐기 시 연관 토큰 처리와 독립 검증 시의 전파 범위.
- [OAuth 보안 권고](https://www.rfc-editor.org/rfc/rfc9700.html) — refresh token 회전과 재사용 탐지.
