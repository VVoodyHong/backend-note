---
category: "Spring/웹 심화"
tags: ["spring", "cors", "spring-mvc"]
aliases: ["CORS", "Cross-Origin Resource Sharing"]
updated: 2026-12-01
---

# CORS 설정

## 핵심 정의
교차 출처 리소스 공유(Cross-Origin Resource Sharing, CORS)는 브라우저에서 다른 출처의 응답을 스크립트에 공개할지 정한다. 출처(origin)는 스킴·호스트·포트로 비교한다. 브라우저는 응답 헤더를 검사하고, 사전 요청(preflight)이 필요한 경우 실제 요청 전에 전송 허용 여부도 확인한다.

사전 요청이 필요 없는 요청은 서버에 도달한 뒤 브라우저가 응답을 차단할 수 있다. 서버의 인증·인가와 CSRF 방어는 실제 요청에서 따로 적용한다. Spring MVC에서는 `@CrossOrigin`, `addCorsMappings()`, `CorsFilter`로 적용 범위를 설정한다.

## 동작 원리 / 구조

### CORS 프리플라이트(Preflight)

```mermaid
sequenceDiagram
    accTitle: 다른 오리진의 JSON POST가 전송되는 조건
    accDescr: 브라우저는 먼저 OPTIONS로 출처, POST 메서드, content-type 헤더 허용 여부를 확인한다. 사전 검사가 실패하면 실제 POST를 보내지 않는다. 통과하더라도 실제 응답을 스크립트에 공개할 때 CORS 헤더를 다시 본다.
    participant B as 브라우저
    participant S as API 서버
    B->>S: OPTIONS /api/users<br/>POST와 content-type 허용 문의
    S-->>B: 출처·메서드·헤더 허용 정보
    alt 사전 검사 통과
        B->>S: POST /api/users<br/>Origin과 JSON 본문
        S-->>B: 실제 응답
        Note over B: 응답의 CORS 헤더를 검사해<br/>스크립트 공개 여부 결정
    else 사전 검사 실패
        Note over B: 실제 POST를 보내지 않음
    end
```

그림의 첫 화살표에서 브라우저가 보낸 요청 헤더를 펼쳐 보면, 어느 출처가 어떤 메서드와 헤더를 쓰려는지 알 수 있다.

```http
OPTIONS /api/users HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type
```

Spring Framework 7.1.0의 아래 `CorsFilter` 정책에서 `https://app.example.com`의 `POST` 사전 요청은 200과 그 출처의 `Access-Control-Allow-Origin`을 받았다. `https://review.example.com`은 목록에 없어 403이며 그 헤더가 없다. 두 `OPTIONS`는 필터에서 끝나고, 허용된 경우에만 브라우저가 별도의 `POST`를 보낸다.

사전 요청은 다른 출처에 보내는 모든 요청에서 발생하지는 않는다. 예를 들어 표준에서 허용하는 헤더만 쓰는 일반 `GET`은 바로 전송할 수 있다. 같은 `GET`에 `Authorization` 헤더를 추가하거나, `POST` 본문을 `Content-Type: application/json`으로 전송하면 사전 요청 대상이 된다. 앞서 허용한 결과가 브라우저에 캐시돼 있으면 `OPTIONS`가 생략될 수 있다.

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

`allowCredentials(true)`(credentials=include 모드의 응답 공유 허용)와 `allowedOrigins("*")`는 스펙상 동시에 쓸 수 없다. 자격 증명을 포함한 요청을 허용하려면 출처를 와일드카드가 아닌 구체적인 값으로 지정해야 하며, Spring은 `allowedOriginPatterns()`로 패턴 기반 매칭을 지원한다.

## 실무 관점

- **Security 연동** — 사전 요청에는 로그인 쿠키가 없으므로 인증 앞에서 처리한다. Framework 7.1은 CORS 설정 조회에 쓰이던 `HandlerMappingIntrospector`를 제거했다. Security 7.2에서 `cors(withDefaults())`가 별도 `CorsFilter`나 `CorsConfigurationSource`를 고르지 못하면 MVC의 `PreFlightRequestHandler`가 사전 요청을, MVC 매핑이 실제 요청의 CORS를 처리한다. 별도 정책 소스는 체인별로 지정할 수 있다. 같은 체인에 source와 preflight handler를 직접 함께 지정하면 기동에 실패한다.
- **체인별 정책과 실패 응답** — API와 관리용 경로에 서로 다른 `CorsConfigurationSource`가 필요하면 각 `SecurityFilterChain`의 `cors(...)`에서 사용할 소스를 명시한다. MVC의 사전 요청 처리기를 사용하면 실제 요청에서 컨트롤러 매핑에 도달하기 전에 보안 필터가 401·403을 반환할 수 있다. 브라우저에 이 오류 본문을 제공해야 한다면 실제 오류 응답의 `Access-Control-Allow-Origin`도 확인한다. 사전 요청 단계에서 허용됐다는 사실만으로 오류 응답이 스크립트에 공개되지는 않는다.
- **자격증명 모드** — credentials=include인 요청은 Allow-Origin의 *를 허용하지 않는다. 명시적 Authorization 헤더가 있다는 사실만으로 항상 include 모드인 것은 아니다. Bearer 헤더는 Access-Control-Allow-Headers에 명시적으로 허용해야 한다. 모든 origin에 매칭되는 allowedOriginPatterns("*") 역시 인증된 응답을 폭넓게 공개하므로 신뢰할 출처로 제한한다.
- **응답 헤더 읽기**: `allowedHeaders`는 요청 헤더 허용이고 `exposedHeaders`는 브라우저 스크립트에 응답 헤더를 공개하는 설정이다. 응답이 200이어도 `ETag`·`Location`처럼 CORS 기본 공개 목록 밖의 헤더는 별도 노출 없이는 읽지 못한다. 예제는 두 헤더를 사용하는 API를 전제로 하며, `Set-Cookie`는 노출 목록에 적어도 스크립트가 읽을 수 없다.
- **캐시와 Origin**: 출처에 따라 `Access-Control-Allow-Origin`을 다르게 반환하면 프록시·CDN이 그 응답을 섞지 않아야 한다. 7.0.9의 구성된 `DefaultCorsProcessor`는 `Vary: Origin, Access-Control-Request-Method, Access-Control-Request-Headers`를 추가한다. 중간 계층이 이 헤더를 제거하거나 캐시 키에서 무시하는지 확인한다. `Vary: Origin`은 사용자별 응답 캐시 격리까지 보장하지 않는다.

`Access-Control-Max-Age`는 브라우저의 preflight 허용 결과를 저장하는 시간이다. Fetch의 preflight 캐시는 HTTP 응답 캐시와 별도로 동작하며, 출처·요청 URL·자격 증명 조건과 허용한 메서드·헤더를 확인한다. 허용 캐시가 남은 동안에는 OPTIONS가 생략될 수 있다. 이때 실제 응답의 CORS 헤더가 빠지면 스크립트는 응답을 읽지 못하지만, 서버가 이미 요청을 받은 상태일 수 있으므로 실제 요청의 인가를 유지한다.

## 심화 Q&A

### Q. 브라우저가 막은 요청인지, 서버가 403을 돌려준 요청인지 어떻게 나누는가?
A. 브라우저는 다른 오리진에서 온 응답을 페이지에 공개할지 CORS 헤더로 판단한다. 서버도 허용한 오리진을 검사할 수 있다. Spring Framework 7.0.9에서 구성된 `DefaultCorsProcessor`는 허용되지 않은 Origin이 들어오면 자체적으로 403을 반환한다.

네트워크 기록에서 프리플라이트와 실제 요청을 구분하고, 각각 서버에 도착했는지와 받은 상태를 확인한다. 오리진은 호출자의 사용자 신원이 아니므로 실제 API의 인증·인가도 따로 적용한다.

### Q. `GET` 요청인데도 프리플라이트가 발생하는 경우는 언제인가?
A. GET에도 Authorization이나 safelist에 없는 요청 헤더를 붙이면 preflight 대상이다. 요청 Content-Type을 application/json으로 설정한 경우도 해당한다. 서버가 JSON 응답을 반환한다는 이유나 Accept: application/json만으로 preflight가 필요한 것은 아니다.

### Q. 메서드의 `@CrossOrigin`과 MVC 전역 CORS 설정을 함께 적용하면 어떤 값이 남는가?
A. `WebMvcConfigurer`의 `addCorsMappings()`로 지정한 전역 설정에 메서드의 `@CrossOrigin` 설정을 조합한다. 출처·메서드·헤더 같은 목록은 보통 둘을 합친다. allowCredentials·maxAge 같은 단일값은 로컬이 덮어쓴다. 로컬 allowedOrigins를 더 좁게 적으면 전역 허용 목록을 빼준다고 가정하면 안 된다. 합쳐진 실제 정책을 테스트한다.

### Q. 프록시나 로드밸런서(예: Nginx, ALB)를 앞단에 둔 환경에서 CORS 응답 헤더가 애플리케이션 설정대로 나가는데도 브라우저에서 CORS 오류가 발생하는 경우 흔한 원인은?
A. 프록시 레벨에서 별도로 CORS 헤더를 추가하거나 동일 헤더를 중복으로 설정해 `Access-Control-Allow-Origin` 헤더가 응답에 두 번 포함되는 경우가 흔한 원인이다. 브라우저는 이 헤더가 정확히 하나의 값만 있어야 유효하다고 판단하므로, 애플리케이션과 프록시 양쪽에서 각각 CORS를 설정하면 헤더 중복으로 요청이 실패한다. CORS 설정 책임을 애플리케이션과 인프라 계층 중 한 곳으로 명확히 일원화해야 한다.

## 관련 개념

- [Filter와 Interceptor](../Spring%20MVC/Filter와%20Interceptor.md) — CORS 헤더 없이 인증 실패 응답이 돌아오면 요청이 MVC 인터셉터까지 도달했는지 먼저 구분한다.
- [Security Filter Chain](../Spring%20Security/Security%20Filter%20Chain.md)
- [Method Security와 CSRF 방어](../Spring%20Security/Method%20Security와%20CSRF%20방어.md)
- [파일 업로드 처리](파일%20업로드%20처리.md)

## 참고 자료

적용 범위: Fetch Living Standard, Framework 7.0.9·7.1.0의 CORS 응답 처리, Framework 7.1·Security 7.2.0의 연동.

- [Spring MVC CORS](https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html) — 전역·로컬 구성 병합·자격증명·요청 헤더 허용과 exposedHeaders 구분.
- [Spring Security CORS](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html) — 인증 전 preflight 처리, 여러 `CorsConfigurationSource`가 있을 때 체인별 명시적 설정.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#handlermappingintrospector-removed) — HandlerMappingIntrospector 제거와 MVC의 preflight 빈.
- [CorsConfigurer 7.2.0 소스](https://github.com/spring-projects/spring-security/blob/7.2.0/config/src/main/java/org/springframework/security/config/annotation/web/configurers/CorsConfigurer.java) — 소스·필터·preflight 처리기 선택과 충돌 조건.
- [Fetch Living Standard](https://fetch.spec.whatwg.org/) — preflight·자격 증명 모드·헤더 공개·`Access-Control-Max-Age`와 전용 캐시.
- [DefaultCorsProcessor 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-web/src/main/java/org/springframework/web/cors/DefaultCorsProcessor.java) — Origin 검사·403 거부·CORS가 아닌 요청의 통과 경로와 `Vary` 설정.
