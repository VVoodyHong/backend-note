---
category: "Spring/Spring Security"
tags: ["spring", "spring-security", "method-security", "csrf", "authorization"]
aliases: ["메서드 보안"]
updated: 2026-12-20
---

# Method Security와 CSRF 방어

## 핵심 정의
메서드 보안(Method Security)은 서비스나 컨트롤러 호출에 인가(authorization) 규칙을 적용한다. 예를 들어 `@PreAuthorize`는 메서드 실행 전에 현재 사용자의 권한을 검사한다. Spring Security 5.6부터 `@EnableMethodSecurity`로 활성화한다.

CSRF(Cross-Site Request Forgery, 사이트 간 요청 위조) 방어는 다른 사이트에서 사용자의 의사와 무관하게 상태를 바꾸는 요청을 보내는 위험을 줄인다. 로그인 쿠키는 브라우저가 자동으로 붙일 수 있다. 이때 Spring Security는 요청에 함께 제출한 CSRF 토큰도 검사한다.

글을 발행하는 `POST /publish`를 예로 들면 [[Security Filter Chain#GET 경로에 따라 달라지는 인증 응답|URL 접근 규칙]]과 CSRF 검사를 통과해야 컨트롤러가 서비스를 부른다. 그다음 서비스가 발행 권한을 검사한다. [[#같은 403이라도 서비스가 거부했을까?|두 가지 403]]은 요청이 어디까지 진행됐는지 보여 준다.

## 동작 원리 / 구조

### Method Security

다음은 사전·사후 검사를 모두 선언한 `memberService.find(id)`에 기본 거부 처리를 적용한 예다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 30
    nodeSpacing: 18
---
flowchart TD
    accTitle: 서비스 실행 전과 실행 뒤의 인가
    accDescr: 서비스 프록시는 find(1) 실행 전에 읽기 권한을 확인한다. 사전 거부 시 AccessDeniedException이 발생하고 본문 실행은 0회다. 권한이 있으면 find가 실행되고, 반환값의 소유자가 호출자와 일치할 때만 회원을 반환한다. 사후 거부 시에는 본문이 이미 1회 실행됐고, 서비스에서 발생한 부수효과는 남을 수 있다.
    B["프록시의 사전 인가<br/>find(1) 읽기 권한"]
    B -->|있음| C["find 실행"]
    B -->|없음| F["거부<br/>실행 0회"]
    C --> D["사후 인가<br/>반환값의 소유자 확인"]
    D -->|일치| E["회원 반환"]
    D -->|불일치| G["거부<br/>실행 1회"]
```

1번 회원의 소유자는 `mina`다. `@EnableMethodSecurity`를 켠 설정에서 다음 두 애노테이션을 서비스의 `find` 메서드에 붙였다. 반환값은 `Member(long id, String owner)` 레코드다.

```java
@PreAuthorize("hasAuthority('member:read')")
@PostAuthorize("returnObject.owner == authentication.name")
```

Spring Security 7.2.0·7.2.1의 서비스 프록시로 같은 회원을 조회했다. `authentication.name`은 요청자의 이름이다.

| 요청자 | 호출 결과 | 본문 실행 |
|---|---|---:|
| 읽기 권한 없는 `mina` | 접근 거부 | 0회 |
| 읽기 권한 있는 `jin` | 접근 거부 | 1회 |
| 읽기 권한 있는 `mina` | 회원 반환 | 1회 |

[[프록시 기반 AOP 동작 원리#동작 원리 / 구조|프록시를 거친 호출]]에서 `AuthorizationManager` 기반 인터셉터가 SpEL을 평가한다. 기본 거부 처리는 `AccessDeniedException`을 전달한다. `jin`의 경우 반환값을 확인해야 하므로 `find`의 본문까지 실행됐다.

`@PreAuthorize`는 `#id` 같은 인자를, `@PostAuthorize`는 위의 `returnObject`처럼 반환값까지 검사한다. `@PreFilter`와 `@PostFilter`는 각각 컬렉션 인자와 반환값에서 조건에 맞지 않는 요소를 걸러낸다.

#### 메서드 보안 설정을 바꾸면 어떤 검사가 켜질까?

Boot Security 스타터만 추가하면 메서드 보안은 켜지지 않는다. `@EnableMethodSecurity`를 선언하면 기본적으로 앞의 네 애노테이션이 동작한다. `@Secured`에는 `securedEnabled = true`, `@RolesAllowed`에는 `jsr250Enabled = true`가 필요하다. 어떤 규칙이나 포인트컷도 적용되지 않는 메서드는 이 기능으로 보호되지 않는다.

Spring Security 7.2.1에서 관리자만 호출해야 하는 메서드를 두 개 뒀다. 하나에는 `@PreAuthorize("hasRole('ADMIN')")`, 다른 하나에는 `@Secured("ROLE_ADMIN")`을 붙였다. `ROLE_USER`만 가진 호출자가 서비스 프록시를 통해 두 메서드를 한 번씩 호출했다.

| 활성화 설정 | 사전 인가 메서드 | `@Secured` 메서드 |
|---|---|---|
| 기존 설정에서 `@Secured`만 활성화 | 실행 | 거부 |
| 새 설정의 기본값 | 거부 | 실행 |
| 새 설정에 `@Secured` 추가 | 거부 | 거부 |

기존 설정은 `@EnableGlobalMethodSecurity(securedEnabled = true)`다. 새 설정은 `@EnableMethodSecurity`이며 마지막 행에서만 `securedEnabled = true`를 유지했다. `prePostEnabled` 기본값은 기존 설정의 `false`에서 새 설정의 `true`로 바뀐다. 이전할 때는 기존 옵션과 새로 활성화될 검사 모두 확인한다. 같은 예에서 `ROLE_ADMIN`은 세 설정 모두 두 메서드를 실행했다.

7.2.1의 기본 프록시 모드에서 폐기 예정인 기존 설정을 재현하려면 `spring-security-access`가 필요하다. 이 모듈을 추가해도 검사 옵션을 모두 생략하고 별도 메타데이터 소스도 두지 않으면 컨텍스트 초기화가 실패했다.

### CSRF 방어

브라우저가 폼을 열고 토큰이 필요한 경우의 흐름이다. 서버는 `POST`·`PUT`·`DELETE` 같은 상태 변경 요청의 제출값을 검사한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 24
---
flowchart TD
    accTitle: 폼의 CSRF 토큰과 상태 변경 요청 검사
    accDescr: 토큰이 필요한 폼을 열 때 토큰을 읽거나 생성해 응답으로 전달한다. 다음 상태 변경 요청에서 CsrfFilter가 제출값을 해석해 저장된 토큰과 비교한다. 일치하면 진행하고 누락 또는 불일치하면 403을 반환한다.
    A["폼을 여는 GET"] --> B["필요한 토큰 준비<br/>폼 응답에 전달"]
    B --> D["상태 변경 요청<br/>폼 값 또는 헤더로 제출"]
    D --> E["CsrfFilter<br/>저장 토큰과 비교"]
    E -->|일치| F["다음 단계"]
    E -->|누락·불일치| G["403 Forbidden"]
```
- 기본 `HttpSessionCsrfTokenRepository`는 세션에 토큰을 보관한다. 단일 페이지 애플리케이션(Single-Page Application, SPA)이 쿠키에서 토큰을 읽어야 할 때는 `CookieCsrfTokenRepository`의 `withHttpOnlyFalse()`를 사용한다. 클라이언트는 `XSRF-TOKEN` 쿠키에서 읽은 값을 `X-XSRF-TOKEN` 헤더로 돌려보낸다.
- Spring Security 6부터 토큰은 지연 로딩되고 응답으로 전달하는 값에는 XOR 마스킹을 적용한다. Security 7의 `csrf.spa()`는 SPA용 쿠키 저장소와 요청 처리, 새 토큰 로딩을 구성한다. 6.x 문서의 `SpaCsrfTokenRequestHandler`와 `CsrfCookieFilter`는 애플리케이션에서 작성하는 예제 클래스일 수 있다.

```java
// Spring Security 7.0 이상, SPA용 HttpSecurity 설정 일부
http.csrf(csrf -> csrf.spa());
```

### 같은 403이라도 서비스가 거부했을까?

`POST /publish`는 로그인한 사용자에게 열어 두고, 서비스의 `publish()`에는 `@PreAuthorize("hasRole('ADMIN')")`를 붙였다. Spring Security 7.2.1의 MockMvc에서 기본 CSRF 검사를 켰다. 테스트 사용자 역할은 `user(...).roles(...)`로 정하고, 유효한 토큰을 보낼 때만 `with(csrf())`를 추가했다.

| 역할과 토큰 | 응답 | 실행된 본문 |
|---|---|---|
| `ADMIN` · 누락 | 403 | 없음 |
| `USER` · 유효 | 403 | 컨트롤러만 |
| `ADMIN` · 유효 | 200 | 컨트롤러와 서비스 |

첫 요청은 `CsrfFilter`에서 끝났다. 둘째 요청은 컨트롤러가 서비스 프록시를 호출한 뒤 메서드 인가에서 거부됐다. 권한별 테스트에서 403만 확인하면 두 경로를 구분할 수 없다. 유효한 토큰을 주고 실제로 서비스 호출 지점까지 도달했는지 확인한다.

#### 403 뒤에도 발행 기록이 남는 경우

같은 `USER`가 유효한 CSRF 토큰으로 요청했다. 이번에는 서비스에 `@Transactional`을 붙이고, 실행 전에 검사하던 역할을 `@PostAuthorize("hasRole('ADMIN')")`로 **실행 후**에 검사했다. Spring Security 7.2.1·Framework 7.1.1·H2 2.5.252에서 서비스가 발행 기록을 한 건 넣었고 응답은 두 경우 모두 403이었다.

| 트랜잭션 순서 | `INSERT` 뒤의 흐름 | 남은 행 |
|---|---|---:|
| 기본값 | 커밋 → 인가 거부 | 1 |
| `order = 0` | 인가 거부 → 롤백 | 0 |

두 번째는 `@EnableTransactionManagement(order = 0)`으로 트랜잭션이 사후 검사까지 감싸게 했다. 다른 어드바이스의 순서도 바꿨다면 커밋 결과를 다시 확인한다. **쓰기 권한은 실행 전에 검사한다.** 이미 보낸 외부 요청은 DB 롤백으로 취소되지 않는다.

## 실무 관점
- **규칙을 적용할 위치** — 공개 경로와 로그인 필수 경로는 `authorizeHttpRequests`에서 구분한다. 서비스가 여러 경로에서 호출되고 “주문 소유자만 취소할 수 있다”는 규칙은 항상 적용되어야 한다면, 주문과 호출자 정보를 확인하는 규칙을 서비스 경계에 둔다.
- **정책 조합** — `@EnableMethodSecurity`로 활성화한 검사는 적용되는 애노테이션별로 순서대로 실행되며 모두 통과해야 한다. 같은 메서드에 `@PreAuthorize`를 두 번 선언할 수 없다. [[Spring Data REST#검색 링크가 보이면 호출 권한도 있을까?|저장소 인터페이스와 검색 메서드에 하나씩 선언한 예]]에서는 메서드 규칙만 적용됐다. 여러 조건이 필요하면 한 표현식이나 정책 함수에 `and` 또는 `or`로 결합한다.
- **표현식의 파라미터 이름** — Security 7.1.1·Framework 7.0.9에서 `#id`를 쓰려면 Java를 `-parameters`로 컴파일하거나 인자에 `@P("id")`처럼 이름을 지정한다. 디버그 정보(`-g`)만으로는 충분하지 않다. 위치 별칭 `#p0`와 `#a0`는 인자 순서가 바뀌면 의미도 바뀐다. 배포 빌드에서 필수 ID가 없을 때 인가가 거부되는지 확인한다.

  ```java
  import org.springframework.security.core.parameters.P;
  ```
- **Bearer API의 CSRF** — 애플리케이션이 직접 넣은 `Authorization: Bearer` 헤더로만 인증하는 경로인지 확인한다. 쿠키나 브라우저 자동 인증도 받으면 무상태(stateless) API에서도 CSRF 위험이 남는다. [[#Q. Bearer 헤더 전용 API에서 CSRF 위험이 줄어드는 전제는 무엇인가?|인증 정보가 전달되는 조건]]부터 확인한다.
- **CORS와 CSRF** — [[CORS 설정#쿠키 인증 조회의 사전 요청|사전 요청]]이 필요한 경우에는 브라우저가 전송 전에 허용 여부를 확인한다. 사전 요청이 없는 폼 제출은 응답을 스크립트가 읽지 못해도 서버에 도달할 수 있다. 쿠키로 인증한 상태 변경 요청의 CSRF 검사는 이 경우에도 필요하다.

## 심화 Q&A

### Q. 웹 요청과 배치 작업이 같은 발행 권한을 검사하게 하려면?
발행 동작을 `@PreAuthorize`가 붙은 서비스 빈으로 분리하고 컨트롤러와 배치가 같은 프록시를 거쳐 호출하게 한다. [[프록시 기반 AOP 동작 원리#동작 원리 / 구조|같은 객체 안의 this.publish()]]는 새 프록시 호출을 만들지 않는다.

배치가 어떤 주체의 권한으로 실행되는지도 정해야 한다. Spring Security 7.2.1에서 인증 정보가 없는 스레드가 위 `hasRole('ADMIN')` 검사를 거치자 `AuthenticationCredentialsNotFoundException`이 발생했고 발행 본문은 실행되지 않았다. 웹 요청의 403과 달리 배치가 직접 이 실패를 처리해야 한다.

### Q. URL 인가를 통과해도 서비스에서 거부될까?
웹 요청은 두 규칙을 모두 통과해야 한다. [[#같은 403이라도 서비스가 거부했을까?|발행 요청]]에서 `USER`는 URL 인가를 통과했지만 메서드 인가에서 거부됐다.

배치처럼 서비스 프록시를 직접 호출해도 메서드 규칙은 적용된다. Security 7.2.0에서 `ROLE_USER`로 호출하면 인가 예외가 발생했고, `ROLE_ADMIN`으로 호출하면 본문이 한 번 실행됐다. 예외를 HTTP 403으로 바꾸는 단계는 웹 경로에 있다.

### Q. Bearer 헤더 전용 API에서 CSRF 위험이 줄어드는 전제는 무엇인가?
공격 사이트가 피해자의 토큰을 알지 못하고 대상 API가 명시적인 Bearer 헤더만 받으면 단순 폼·이미지 요청으로 인증된 상태 변경을 일으키기 어렵다. 쿠키 인증을 함께 받거나 요청 URL·헤더를 공격자 입력으로 구성하는 클라이언트 측 CSRF가 있으면 이 전제가 깨질 수 있다. 로그인·토큰 갱신 경로의 인증 방식도 각각 점검한다.

### Q. SPA의 인증 쿠키도 자바스크립트에서 읽어야 할까?
인증 쿠키는 브라우저가 요청에 첨부하므로 `HttpOnly`를 유지한다. SPA가 CSRF 토큰을 읽어 헤더에 넣는 구성에서는 **CSRF 토큰 쿠키만** 자바스크립트로 읽을 수 있게 한다.

같은 출처에서 악성 스크립트가 실행되는 XSS가 있으면 인증 쿠키를 직접 읽지 않고도 사용자 권한으로 요청을 보낼 수 있다. 출력 인코딩, 안전한 DOM 처리, 콘텐츠 보안 정책(CSP)을 별도로 적용한다.

### Q. `@PostFilter`를 쓴 뒤 원본 목록이 줄어들 수 있을까?
변경 가능한 목록이면 줄어들 수 있다. Spring Security 7.2.1에서 서비스가 회원 1번(`mina`)과 2번(`jin`)을 담은 `List<Member>`를 반환했다. 호출자는 `mina`이고 서비스 메서드에는 다음 검사를 붙였다.

```java
@PostFilter("filterObject.owner == authentication.name")
```

서비스가 필터링 전 목록의 참조를 보관했다. 프록시가 반환한 목록과 원본을 비교했다.

| 서비스가 만든 목록 | 남은 원본 ID | 호출자가 받은 ID |
|---|---|---|
| `ArrayList` | 1 | 1 |
| `List.of(...)` | 1, 2 | 1 |

이 버전의 기본 처리기는 허용한 원소를 모은 뒤 원본을 비우고 다시 채운다. `List.of(...)`는 변경을 지원하지 않아 새 목록을 반환했다. 공유 캐시의 가변 목록을 그대로 반환하면 다른 호출자가 볼 데이터까지 줄어들 수 있다.

입력의 대상을 제한하는 `@PreFilter`와 달리 `@PostFilter`는 반환할 데이터를 이미 읽은 뒤에 작동한다. 대량 조회나 페이지의 전체 건수까지 사용자별로 달라져야 한다면 조회와 건수 쿼리에 같은 권한 조건을 적용한다.

### Q. SPA가 처음 연 화면에 CSRF 토큰이 없을 수 있을까?
토큰 값이 실제로 필요하기 전에는 생성·저장을 미룰 수 있어 최초 GET만으로 쿠키가 준비되지 않을 수 있다. 로그인·로그아웃 성공 시 기존 CSRF 토큰도 지워지므로 다음 변경 요청 전에 새 값을 얻어야 한다. Security 7의 `csrf.spa()` 또는 해당 버전의 요청 핸들러와 토큰 발급 경로를 사용한다.

## 관련 개념
- [Security Filter Chain](Security%20Filter%20Chain.md)
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [JWT 인증](JWT%20인증.md)
- [CORS 설정](../웹%20심화/CORS%20설정.md)
- [Spring 테스트 트랜잭션과 커밋 검증](../테스트%20전략/Spring%20테스트%20트랜잭션과%20커밋%20검증.md) — 사후 인가가 거절된 뒤에도 쓰기가 커밋됐는지를 별도 트랜잭션에서 확인한다.

## 참고 자료

메서드 인가와 CSRF 방어는 Spring Security 7.1.1·7.2.0·7.2.1과 Framework 7.0.9·7.1.1 기준이다. `csrf.spa()`는 Security 7.0부터 지원한다.

### 인가 설정과 인터셉터 순서

- [Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html) — 인가 인터셉터 순서, 애노테이션 간 결합, 동일 애노테이션 반복 제한.
- [EnableGlobalMethodSecurity 7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/config/src/main/java/org/springframework/security/config/annotation/method/configuration/EnableGlobalMethodSecurity.java) · [EnableMethodSecurity 7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/config/src/main/java/org/springframework/security/config/annotation/method/configuration/EnableMethodSecurity.java) — 폐기 예정 표시와 애노테이션별 기본값.
- [GlobalMethodSecuritySelector 7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/config/src/main/java/org/springframework/security/config/annotation/method/configuration/GlobalMethodSecuritySelector.java#L64-L85) · [GlobalMethodSecurityConfiguration](https://github.com/spring-projects/spring-security/blob/7.2.1/config/src/main/java/org/springframework/security/config/annotation/method/configuration/GlobalMethodSecurityConfiguration.java#L354-L364) — 기존 설정이 요구하는 모듈과 활성화 조건.
- [EnableMethodSecurity 7.1.1 소스](https://github.com/spring-projects/spring-security/blob/7.1.1/config/src/main/java/org/springframework/security/config/annotation/method/configuration/EnableMethodSecurity.java) — 5.6 도입과 기본 활성 애노테이션.
- [AuthorizationInterceptorsOrder API](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/authorization/method/AuthorizationInterceptorsOrder.html) — 인가 어드바이스 순서.
- [EnableTransactionManagement 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/transaction/annotation/EnableTransactionManagement.html) — 트랜잭션 어드바이스의 order 설정.

### 메서드 인자와 인가 표현식

- [DefaultMethodSecurityExpressionHandler 7.2.1](https://github.com/spring-projects/spring-security/blob/7.2.1/core/src/main/java/org/springframework/security/access/expression/method/DefaultMethodSecurityExpressionHandler.java#L153-L178) — 허용된 원소로 원본을 바꾸고, 변경을 지원하지 않을 때 새 목록을 반환하는 경로.
- [DefaultSecurityParameterNameDiscoverer 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-security/7.1.1/core/src/main/java/org/springframework/security/core/parameters/DefaultSecurityParameterNameDiscoverer.java) — 명시 애노테이션을 통한 보안 메서드 파라미터 이름 탐색.
- [DefaultParameterNameDiscoverer 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-core/src/main/java/org/springframework/core/DefaultParameterNameDiscoverer.java) — Java reflection 기반 이름 탐색과 -parameters 조건.
- [MethodBasedEvaluationContext 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/expression/MethodBasedEvaluationContext.java) — 이름·위치 기반 SpEL 변수 등록.

### CSRF 방어와 요청 테스트

- [CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html) — deferred 토큰과 SPA 구성.
- [CsrfConfigurer API](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/config/annotation/web/configurers/CsrfConfigurer.html) — spa() API와 도입 버전.
- [MockMvc의 CSRF 테스트](https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/csrf.html) — 테스트 요청에 유효한 토큰 추가.
- [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — 사용자 권한과 XSS의 CSRF 방어 한계.
