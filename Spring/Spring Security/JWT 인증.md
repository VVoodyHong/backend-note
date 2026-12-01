---
category: "Spring/Spring Security"
tags: ["spring", "jwt", "spring-security", "stateless-auth", "token"]
aliases: ["JSON Web Token"]
updated: 2026-12-01
---

# JWT 인증

## 핵심 정의
JWT(JSON Web Token)는 JSON 형식의 클레임을 전달하는 토큰이다. 이 노트의 예는 `header.payload.signature`로 이루어진 서명된 JWS compact 형식이다. API는 서명으로 데이터 변조 여부를 확인한다. 헤더와 페이로드는 Base64URL로 인코딩되므로 읽을 수 있다. 내용을 암호화하는 JWE 형식도 있다.

API가 토큰을 받아들일 때는 신뢰하는 발급자(`iss`), 대상 API(`aud`), 만료와 사용 시작 시간(`exp`·`nbf`), 토큰 용도와 권한을 함께 확인한다. 사용자를 인증하는 절차와 세션 사용 여부는 애플리케이션이 별도로 정한다.

## 동작 원리 / 구조

```mermaid
---
config:
  sequence:
    width: 58
---
sequenceDiagram
    accTitle: 토큰 발급과 API 검증, 갱신 요청의 목적지
    accDescr: 클라이언트는 인가 서버에서 액세스 토큰을 받아 API에 보낸다. API가 서명과 클레임을 검증하면 인가 단계로 진행하고 실패하면 401을 돌려준다. 갱신 토큰은 인가 서버로 보낸다.
    participant C as 클라이언트
    participant I as 인가 서버
    participant R as API
    C->>I: 로그인·인가
    I-->>C: 액세스 토큰<br/>필요시 갱신 토큰
    C->>R: Bearer 토큰으로 요청
    R->>R: 서명·클레임 확인
    alt 검증 성공
        R->>R: 인증 정보 설정
        R-->>C: 인가·업무 결과
    else 검증 실패
        R-->>C: 401
    end
    opt 토큰 갱신
        C->>I: 갱신 토큰 전달
        I-->>C: 새 액세스 토큰
    end
```

Spring Security Resource Server의 기본 BearerTokenAuthenticationFilter → AuthenticationManager → JwtAuthenticationProvider → JwtDecoder 경로를 사용할 수 있다. 아래는 Bearer 헤더만으로 인증하는 API 예제다. 지원되는 Boot의 Resource Server 스타터와 issuer/audience 설정이 필요하다.

```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
    return http
        .csrf(AbstractHttpConfigurer::disable) // 쿠키·HTTP Basic 인증을 받지 않는 API
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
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
          audiences: https://api.example.com
```

issuer-uri를 사용하면 발급자 검증을 포함한 디코더를 구성하며, audiences로 이 API의 수신 대상을 제한한다. 허용 알고리즘·신뢰할 키·필수 클레임·시간 허용 오차는 발급 계약에 맞춘다. 잘못된 Bearer 토큰은 인증 실패로 처리하고, 커스텀 필터를 쓰더라도 예외와 SecurityContext 정리를 빠뜨리지 않는다.

### 발급자 메타데이터 조회와 키 로딩

Spring Security 7.2의 기본 Servlet 리소스 서버 자동 구성은 `issuer-uri`의 메타데이터 탐색을 첫 JWT 인증 요청까지 지연할 수 있다. 따라서 애플리케이션 기동이 끝났어도 첫 보호 요청이 발급 서버 장애나 네트워크 지연의 영향을 받을 수 있다. 사용자 `JwtDecoder` 빈을 등록했다면 그 빈을 만드는 시점과 초기화 경로를 따로 확인한다.

신뢰하는 키 집합 주소를 알고 있으면 `issuer-uri`와 `jwk-set-uri`를 함께 제공한다. 키 주소를 직접 지정하면 발급자 메타데이터를 통해 키 주소를 찾는 단계가 빠지고, `issuer-uri`로 `iss` 검증은 유지된다. 실제 검증에 필요한 키 조회와 회전 의존성까지 사라지는 것은 아니다.

**시간 검증과 필수값 검증은 다르다.** Security 7.1.1·7.2.0의 `JwtTimestampValidator`는 존재하는 `exp`·`nbf`를 기본 60초의 시간 오차(clock skew)를 두고 검사하며, 기본 설정에는 두 클레임의 누락을 거부하는 규칙이 없다. Access Token 계약에서 만료 시점이 필수라면 누락도 거부하도록 설정한다. 토큰 용도를 확인해 ID Token이 Access Token으로 해석되지 않게 한다.

`NimbusJwtDecoder.setJwtValidator(...)`는 설정된 클레임 검증기 전체를 교체한다. 새 검증기 조합에도 발급자·시간·수신 대상과 필요한 토큰 유형 검증을 포함한다. 다음 예제는 신뢰할 키로 이미 구성한 디코더에 Security 7.1.1·7.2.0의 검증기를 연결한다.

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

예제는 `exp`를 필수로 검사하고 `nbf`의 누락은 허용한다. 발급 계약에서 `nbf`도 필수라면 `setAllowEmptyNotBeforeClaim(false)`를 적용한다. 테스트에서는 `setClock()`으로 현재 시각을 고정해 `exp`·`nbf`의 허용 범위 안팎과 필수값 누락, 발급자·수신 대상 불일치를 각각 확인한다.

서명 알고리즘은 대칭키 방식(HS256 등, 서버가 하나의 비밀키로 서명·검증 모두 수행)과 비대칭키 방식(RS256/ES256 등, 개인키로 서명하고 공개키로 검증)으로 나뉜다. 마이크로서비스 환경에서는 인증 서버만 개인키를 갖고 리소스 서버들은 공개키로 검증하는 비대칭키 방식이 키 노출 위험을 줄여 더 널리 쓰인다.

## 실무 관점
- **세션 대비 트레이드오프**: 서버가 상태를 갖지 않아 수평 확장(scale-out)이 쉽고 로드밸런서 뒤에서 세션 동기화가 필요 없다는 장점이 있는 반면, 발급된 토큰을 서버 쪽에서 즉시 무효화(revoke)하기 어렵다는 것이 가장 큰 단점이다.
- **만료 시간 설계**: Access Token의 수명은 탈취 피해·재인증 비용·폐기 지연 요구로 결정한다. 특정 분/일 범위가 JWT 명세의 표준 기본값은 아니다. Refresh Token의 보관·만료·회전 정책은 별도로 설계한다.
- **로그아웃/강제 만료 문제**: JWT 자체는 서버 저장소 없이 검증되므로, 로그아웃해도 만료 전까지는 토큰이 유효하다. 이를 보완하려면 블랙리스트(주로 Redis에 토큰 또는 jti를 저장)를 두거나, Refresh Token만 서버에 저장해 회전(rotation)시키고 Access Token은 아주 짧게 유지하는 전략을 쓴다.
- **저장 위치**: 브라우저에서 JWT를 localStorage에 저장하면 XSS(Cross-Site Scripting)에 노출되기 쉽고, 쿠키에 저장하면 CSRF 대응이 필요하다. `HttpOnly` + `Secure` + `SameSite` 쿠키에 저장하고 CSRF 토큰을 병행하는 방식이 비교적 안전하다고 알려져 있다.
- **발급 내용과 검증 위치** — JWS의 페이로드는 읽을 수 있으므로 비밀번호나 노출하면 안 되는 개인정보를 넣지 않는다. 각 API 서버가 신뢰하는 키를 배포하고 서명과 만료를 검사한다. 페이로드 디코딩이나 클라이언트의 만료 검사만으로 서버 검증을 대신할 수 없다.
- **키 관리**: 대칭키 방식에서 비밀키가 소스코드나 설정 파일에 하드코딩되어 저장소에 커밋되는 사고가 잦다. 비밀키/개인키는 별도 시크릿 관리 도구(Vault, AWS Secrets Manager 등)나 환경변수로 분리해야 한다.

## 심화 Q&A

### Q. JWT를 발급한 서버가 특정 토큰만 즉시 무효화하고 싶을 때 어떤 방법이 가능한가?
A. 매 요청에 jti 등의 폐기 목록을 조회하면 특정 토큰을 차단할 수 있다. 여러 인스턴스에서 폐기 상태를 일관되게 적용하고 토큰 만료까지 기록을 유지한다. Refresh Token 삭제는 새 Access Token 발급을 막지만 이미 발급된 Access Token은 만료나 별도 폐기 검사 전까지 유효하다. 짧은 만료만으로 즉시 무효화를 보장하지 않는다.

### Q. Refresh Token Rotation은 왜 필요한가?
A. 회전은 갱신 시 이전 토큰을 소비하고 후속 토큰을 발급한다. 발급 서버가 토큰 계보·소비 상태를 유지해 재사용을 탐지하고 연관 갱신 권한을 폐기해야 효과가 있다. 소비와 교체를 원자적으로 처리하며 정상 동시 갱신·재시도와 공격 재사용을 구분할 정책을 정한다. 회전 자체가 기존 Access Token까지 즉시 폐기하지는 않는다.

### Q. HS256과 RS256 중 마이크로서비스 아키텍처에서는 왜 RS256(또는 ES256)이 선호되는가?
A. HS256은 서명과 검증에 동일한 비밀키를 쓰므로, 토큰을 검증해야 하는 모든 서비스가 그 비밀키를 알아야 한다. 서비스가 늘어날수록 비밀키 배포 범위가 넓어져 유출 위험이 커진다. RS256은 인증 서버만 개인키를 보유하고 나머지 서비스는 공개키만으로 검증하므로, 개인키 노출 지점을 인증 서버 하나로 좁힐 수 있다.

### Q. 세션 기반 인증과 비교했을 때 JWT가 오히려 불리한 상황은 언제인가?
A. 강제 로그아웃, 권한 변경 즉시 반영, 특정 사용자 세션 강제 종료 같은 요구사항이 강한 서비스(예: 관리자가 계정을 즉시 차단해야 하는 금융/보안 서비스)에서는 세션 기반(서버 측 저장소 조회) 방식이 오히려 구현이 단순하고 안전하다. JWT는 이런 요구를 만족시키려면 결국 서버 측 상태(블랙리스트 등)를 다시 두어야 해서 stateless의 이점이 희석된다.

### Q. 읽을 수 있는 JWT와 이 API에서 신뢰할 수 있는 JWT는 어떻게 구분하는가?
A. 서명된 JWT(JWS)의 페이로드는 Base64URL을 디코딩하면 읽힌다. API는 서버에 설정한 알고리즘과 신뢰하는 발급자의 키로 서명을 검증한다. 그다음 `iss`가 기대한 발급자인지, `aud`가 이 API를 포함하는지, 토큰 사용 시간이 유효한지 확인한다. 이 조건을 통과한 토큰의 권한으로 요청한 작업을 인가한다.

예를 들어 주문 API와 결제 API가 같은 발급자의 공개키를 사용해도, 수신 대상이 주문 API 하나인 토큰은 결제 API의 `aud` 검사를 통과하지 않는다.

## 관련 개념
- [Security Filter Chain](Security%20Filter%20Chain.md)
- [OAuth2와 소셜 로그인](OAuth2와%20소셜%20로그인.md)
- [TTL과 캐시 무효화 전략](../../캐시/캐시%20전략/TTL과%20캐시%20무효화%20전략.md) — 토큰을 만료 전에 철회할 때 서버에 둔 차단 기록을 언제까지 유지할지 판단한다.

## 참고 자료

적용 범위: JWT RFC 7519·8725, Spring Security 7.1.1·7.2.0의 검증기와 7.2.0의 Servlet Resource Server 키 탐색 구성.

- [JWT 명세](https://www.rfc-editor.org/rfc/rfc7519.html) — JWS/JWE와 클레임.
- [JWT 보안 권고](https://www.rfc-editor.org/rfc/rfc8725.html) — 알고리즘·발급자·수신 대상 검증.
- [Spring Resource Server JWT 7.2.0](https://github.com/spring-projects/spring-security/blob/7.2.0/docs/modules/ROOT/pages/servlet/oauth2/resource-server/jwt.adoc) — 기본 디코더의 지연 탐색, JWK Set 주소 직접 지정과 `iss` 검증 유지, 기본 검증기와 추가 검증기의 결합.
- [OAuth 보안 권고](https://www.rfc-editor.org/rfc/rfc9700.html) — refresh token 회전과 재사용 탐지.
- [JwtTimestampValidator 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTimestampValidator.java) — exp/nbf 누락 옵션, 기본 시간 오차와 Clock 설정.
- [NimbusJwtDecoder 7.1.1 소스](https://github.com/spring-projects/spring-security/blob/7.1.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/NimbusJwtDecoder.java) — 검증기 교체 및 서명·클레임 처리 단계.
- [JwtValidators 7.1.1 소스](https://github.com/spring-projects/spring-security/blob/7.1.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtValidators.java) — 전달한 시간 검증기와 기본 검증을 조합하는 경로.
- [MappedJwtClaimSetConverter 7.2.0 소스](https://raw.githubusercontent.com/spring-projects/spring-security/7.2.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/MappedJwtClaimSetConverter.java) — 기본 `aud` 변환.
