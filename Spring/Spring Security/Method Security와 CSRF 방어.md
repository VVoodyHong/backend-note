---
category: "Spring/Spring Security"
tags: ["spring", "spring-security", "method-security", "csrf", "authorization"]
updated: 2026-12-01
---

# Method Security와 CSRF 방어

## 핵심 정의
메서드 보안(Method Security)은 서비스나 컨트롤러 호출에 인가(authorization) 규칙을 적용한다. 예를 들어 `@PreAuthorize`는 메서드 실행 전에 현재 사용자의 권한을 검사한다. Spring Security 5.6부터 `@EnableMethodSecurity`로 활성화한다. 이전 `@EnableGlobalMethodSecurity`는 폐기 예정이다.

CSRF(Cross-Site Request Forgery, 사이트 간 요청 위조) 방어는 요청이 사용자의 의도에 따라 만들어졌는지 검증한다. 브라우저가 인증 정보를 자동으로 첨부하는 상태 변경 요청에서는 사용자 권한만 검사해도 의도치 않은 요청이 통과할 수 있다. Spring Security의 CSRF 토큰 검증은 이 지점을 다룬다. URL 인가 규칙인 `authorizeHttpRequests`의 위치는 [[Security Filter Chain]]에서 확인한다.

## 동작 원리 / 구조

### Method Security

다음은 사전·사후 검사를 모두 선언한 `memberService.find(id)`에 기본 거부 처리를 적용한 예다.

```mermaid
flowchart TD
    accTitle: 서비스 실행 전과 실행 뒤의 인가
    accDescr: 사전 인가가 거부되면 실제 find 메서드가 실행되기 전에 AccessDeniedException이 발생한다. 사전 검사를 통과하면 서비스를 실행하고, 사후 인가를 통과해야 반환값이 호출자에게 전달된다. 사후 거부 시에는 서비스 실행이 이미 끝났다.
    A["폼을 여는 GET"] --> B["토큰 준비"]
    B --> C["폼·헤더에 전달"]
    C --> D["상태 변경 요청"]
    D --> E["CsrfFilter 검증"]
    E -->|일치| F["처리 계속"]
    E -->|누락·불일치| G["403"]
```

[[프록시 기반 AOP 동작 원리]]처럼 `AuthorizationManager` 기반 인터셉터가 호출을 가로채 SpEL을 평가한다. 기본 거부 처리는 `AccessDeniedException`을 전달한다. 사전 거부라면 실제 메서드가 실행되지 않고, 사후 거부라면 실행은 이미 끝났다.
- `@PreAuthorize`는 메서드 실행 **전** 파라미터 기반 검사(`hasRole`, `#id == authentication.principal.id` 등), `@PostAuthorize`는 실행 **후** 반환값 기반 검사(`returnObject.ownerId == authentication.principal.id`)에 쓴다. `@PreFilter`/`@PostFilter`는 컬렉션 파라미터/반환값에서 조건에 안 맞는 요소를 걸러낸다.
- `@EnableMethodSecurity`는 기본적으로 `@PreAuthorize`/`@PostAuthorize`와 `@PreFilter`/`@PostFilter`를 활성화한다. `securedEnabled = true`, `jsr250Enabled = true`로 `@Secured`, `@RolesAllowed`를 추가할 수 있다. Boot Security starter만 추가해서는 메서드 보안이 자동 활성화되지 않는다. 애노테이션이나 별도 pointcut이 적용되지 않은 메서드는 이 기능만으로 보호되지 않는다.

### CSRF 방어

브라우저가 폼을 열고 토큰이 필요한 경우의 흐름이다. 서버는 `POST`·`PUT`·`DELETE` 같은 상태 변경 요청의 제출값을 검사한다.

```mermaid
flowchart TD
    accTitle: 폼의 CSRF 토큰과 상태 변경 요청 검사
    accDescr: 토큰이 필요한 폼을 열 때 토큰을 읽거나 생성해 응답으로 전달한다. 다음 상태 변경 요청에서 CsrfFilter가 제출값을 해석해 저장된 토큰과 비교한다. 일치하면 진행하고 누락 또는 불일치하면 403을 반환한다.
    A["폼을 여는 GET"] --> B["필요한 토큰 준비"]
    B --> C["폼/헤더에 전달"]
    C --> D["상태 변경 요청"]
    D --> E["CsrfFilter가 비교"]
    E -->|일치| F["다음 단계"]
    E -->|누락·불일치| G["403 Forbidden"]
```
- 기본 `HttpSessionCsrfTokenRepository`는 세션에 토큰을 보관한다. SPA가 쿠키에서 읽어야 할 때는 `CookieCsrfTokenRepository`의 `withHttpOnlyFalse()`를 사용한다. 클라이언트는 `XSRF-TOKEN` 쿠키에서 읽은 값을 `X-XSRF-TOKEN` 헤더로 돌려보낸다.
- Spring Security 6부터 토큰은 지연 로딩되고 응답으로 전달하는 값에는 XOR 마스킹을 적용한다. Security 7의 `csrf.spa()`는 SPA용 쿠키 저장소와 요청 처리, 새 토큰 로딩을 구성한다. 6.x 문서의 `SpaCsrfTokenRequestHandler`와 `CsrfCookieFilter`는 애플리케이션에서 작성하는 예제 클래스일 수 있다.

```java
// Spring Security 7.0 이상, SPA용 HttpSecurity 설정 일부
http.csrf(csrf -> csrf.spa());
```

## 실무 관점
- **규칙을 적용할 위치** — 공개 경로와 로그인 필수 경로는 `authorizeHttpRequests`에서 구분한다. 서비스가 여러 경로에서 호출되고 “주문 소유자만 취소할 수 있다”는 규칙은 항상 적용되어야 한다면, 주문과 호출자 정보를 확인하는 규칙을 서비스 경계에 둔다.
- **정책 조합** — @EnableMethodSecurity로 활성화한 검사는 적용되는 애노테이션별로 순서대로 실행되며 모두 통과해야 한다. 같은 메서드에 `@PreAuthorize`를 거듭 선언하는 방식은 지원하지 않는다. 역할이나 소유권 중 하나만 만족하면 허용하는 정책은 하나의 표현식 또는 정책 함수에 OR 관계를 명시하고 각 허용·거부 경로를 테스트한다.
- **self-invocation 함정**: AOP 프록시 기반이므로 같은 클래스 내부에서 `this.otherMethod()`로 자기 자신의 메서드를 호출하면 프록시를 거치지 않아 `@PreAuthorize`가 적용되지 않는다. 컨트롤러/서비스 리팩터링 중 이 부분을 놓쳐 보안 검사가 우회되는 사고가 실무에서 흔하다.
- **표현식의 파라미터 이름** — Security 7.1.1·Framework 7.0.9에서 `#id`를 쓰려면 Java를 `-parameters`로 컴파일하거나 인자에 `@P("id")`처럼 이름을 지정한다. 디버그 정보(`-g`)만으로는 충분하지 않다. 위치 별칭 `#p0`와 `#a0`는 인자 순서가 바뀌면 의미도 바뀐다. 배포 빌드에서 필수 ID가 없을 때 인가가 거부되는지 확인한다.

  ```java
  import org.springframework.security.core.parameters.P;
  ```
- **Bearer API의 CSRF**: 인증을 오직 애플리케이션이 명시한 Authorization: Bearer 헤더로 받고 쿠키·브라우저 자동 HTTP 인증을 허용하지 않는 경로라면 전형적인 CSRF의 자동 자격증명 전송 조건이 없다. 이 전제를 확인한 경로에서 CSRF 제외를 검토한다. stateless나 REST라는 이름만으로 끄지 않는다.
- **`@PostAuthorize`와 커밋 순서** — Security 7.1.1·Framework 7.0.9의 기본 순서에서는 같은 메서드의 `@Transactional`이 커밋한 뒤 사후 인가가 거부될 수 있다. 쓰기 권한은 실행 전에 검사한다. 사후 실패를 롤백에 포함해야 하면 트랜잭션 어드바이스가 인가를 감싸도록 구성한다. 기본 인가 순서에서는 `@EnableTransactionManagement`의 `order`를 0으로 지정하는 방법이 있다. 사용자 offset·추가 어드바이스를 포함한 실제 커밋 결과를 확인한다. 이미 완료한 외부 API 호출은 DB 롤백 뒤에도 남는다.
- **CORS와 CSRF는 다른 문제**: [[CORS 설정|CORS]]는 브라우저가 다른 오리진의 응답을 JS가 읽지 못하게 막는 것이고, CSRF는 응답을 읽지 못해도 요청 자체가 부작용(상태 변경)을 일으키는 것을 막는 것이다. CORS를 넓게 허용했다고 CSRF 방어가 필요 없어지는 것은 아니며, 둘은 독립적으로 설정해야 한다.

## 심화 Q&A

### Q. 웹 요청과 배치 작업이 같은 발행 권한을 검사하게 하려면?
A. 발행 동작을 `@PreAuthorize`가 붙은 서비스 빈으로 분리하고, 컨트롤러와 배치가 그 빈을 주입받아 호출한다. 두 진입점 모두 같은 프록시를 거쳐 메서드 인가가 실행된다. 같은 객체 안에서 `this.publish()`로 재호출하면 새 프록시 호출이 생기지 않는다. [[프록시 기반 AOP 동작 원리]]

### Q. URL 기반 `authorizeHttpRequests`와 `@PreAuthorize`의 규칙이 서로 다르게 설정되어 충돌하면 어떻게 되는가?
A. 웹 요청은 URL 인가를 통과해야 서비스 호출에 도달하고, 그다음 메서드 인가도 통과해야 본문이 실행된다. 예를 들어 URL은 인증된 사용자에게 열고 `publish()`에는 `@PreAuthorize("hasRole('ADMIN')")`를 붙인다. Security 7.2.0에서 해당 서비스 프록시를 호출하자 `ROLE_USER`는 거부되어 실행 횟수가 0이었고, `ROLE_ADMIN`은 본문을 한 번 실행했다. 배치처럼 서비스를 직접 호출하는 경로에도 메서드 규칙이 적용된다. 그 경우 호출자가 받는 것은 인가 예외이며, HTTP 403 응답은 웹 예외 처리 경로에서 만들어진다.
### Q. Bearer 헤더 전용 API에서 CSRF 위험이 줄어드는 전제는 무엇인가?
A. 공격 사이트가 피해자의 토큰을 알지 못하고 대상 API가 명시적인 Bearer 헤더만 받으면 단순 폼·이미지 요청으로 인증된 상태 변경을 일으키기 어렵다. 쿠키 인증을 함께 받거나 요청 URL·헤더를 공격자 입력으로 구성하는 클라이언트 측 CSRF가 있으면 이 전제가 깨질 수 있다. 로그인·토큰 갱신 경로의 인증 방식도 각각 점검한다.
### Q. CSRF 토큰 쿠키와 인증 쿠키는 같은 HttpOnly 설정을 써야 하는가?
A. SPA가 CSRF 토큰 쿠키를 읽어 헤더로 전송해야 할 때 해당 쿠키만 JS에 노출한다. 이 설정 자체가 XSS를 발생시키는 것은 아니며 세션 인증 쿠키까지 HttpOnly를 해제할 이유는 없다. JS에서 읽을 필요가 없으면 기본 저장소 설정을 유지한다. 동일 출처에서 악성 스크립트를 실행할 수 있는 XSS는 토큰 읽기나 사용자 권한 요청을 통해 CSRF 방어를 무력화할 수 있으므로 출력 인코딩·안전한 DOM 사용과 CSP 등을 별도로 적용한다.
### Q. `@PreFilter`/`@PostFilter`로 컬렉션을 필터링하는 방식과 서비스 계층에서 쿼리 조건으로 미리 걸러내는 방식 중 무엇이 나은가?
A. PostFilter는 반환 데이터에 대한 사후 필터라 DB에서 필요 이상으로 읽을 수 있다. PreFilter는 입력 컬렉션을 줄여 실제 작업 전에 제외하는 기능이다. 둘 다 대량 데이터의 DB 조건을 대체하지 않으며, 지원 타입·변경 가능성·페이징 total과 결과 수의 불일치를 고려한다.
### Q. CSRF 토큰이 "지연 로딩(deferred)"된다는 것이 SPA 통합에서 왜 문제가 되는가?
A. 토큰 값이 실제로 필요하기 전에는 생성·저장을 미룰 수 있어 최초 GET만으로 쿠키가 준비되지 않을 수 있다. 로그인·로그아웃 성공 시 기존 CSRF 토큰도 지워지므로 다음 변경 요청 전에 새 값을 얻어야 한다. Security 7의 spa() 또는 버전에 맞는 요청 핸들러/토큰 엔드포인트로 이 흐름을 구현한다.

## 관련 개념
- [Security Filter Chain](Security%20Filter%20Chain.md)
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [JWT 인증](JWT%20인증.md)
- [CORS 설정](../웹%20심화/CORS%20설정.md)
- [Spring 테스트 트랜잭션과 커밋 검증](../테스트%20전략/Spring%20테스트%20트랜잭션과%20커밋%20검증.md) — 사후 인가가 거절된 뒤에도 쓰기가 커밋됐는지를 별도 트랜잭션에서 확인한다.

## 참고 자료

적용 범위: Spring Security 7.1.1·7.2.0, Framework 7.0.9. CSRF spa()는 Security 7.0 도입.

- [Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html) — 인가 인터셉터 순서, 애노테이션 간 결합, 동일 애노테이션 반복 제한.
- [DefaultSecurityParameterNameDiscoverer 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/core/src/main/java/org/springframework/security/core/parameters/DefaultSecurityParameterNameDiscoverer.java) — 명시 애노테이션을 통한 보안 메서드 파라미터 이름 탐색.
- [DefaultParameterNameDiscoverer 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-core/src/main/java/org/springframework/core/DefaultParameterNameDiscoverer.java) — Java reflection 기반 이름 탐색과 -parameters 조건.
- [MethodBasedEvaluationContext 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/expression/MethodBasedEvaluationContext.java) — 이름·위치 기반 SpEL 변수 등록.
- [CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html) — deferred 토큰과 SPA 구성.
- [CsrfConfigurer API](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/config/annotation/web/configurers/CsrfConfigurer.html) — spa() API와 도입 버전.
- [AuthorizationInterceptorsOrder API](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/authorization/method/AuthorizationInterceptorsOrder.html) — 인가 어드바이스 순서.
- [EnableTransactionManagement 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/transaction/annotation/EnableTransactionManagement.html) — 트랜잭션 어드바이스의 order 설정.
- [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — 사용자 권한과 XSS의 CSRF 방어 한계.
- [EnableMethodSecurity 7.1.1 소스](https://github.com/spring-projects/spring-security/blob/7.1.1/config/src/main/java/org/springframework/security/config/annotation/method/configuration/EnableMethodSecurity.java) — 5.6 도입과 기본 활성 애노테이션.
