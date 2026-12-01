---
category: "Spring/Spring MVC"
tags: ["spring", "spring-mvc", "filter", "interceptor", "servlet"]
updated: 2026-12-01
---

# Filter와 Interceptor

## 핵심 정의
필터(`Filter`)는 서블릿 컨테이너의 체인에서 동작한다. `chain.doFilter()` 앞뒤에 코드를 두면 `DispatcherServlet` 호출 전후에 공통 처리를 할 수 있다.

인터셉터(`HandlerInterceptor`)는 Spring MVC가 요청을 처리할 핸들러를 선택한 다음에 동작한다. 컨트롤러를 비롯한 실제 핸들러 호출 전후에 개입하며, 선택된 핸들러를 확인할 수 있다. 두 기능에 공통 로직을 넣을 때는 실행해야 할 위치와 그때 필요한 요청 정보를 기준으로 고른다.

## 동작 원리 / 구조

두 필터가 체인을 넘기고 `preHandle()`이 허용한 동기 뷰 요청의 흐름이다. 마지막 필터부터 호출이 돌아온다.

```mermaid
sequenceDiagram
    accTitle: 동기 뷰 요청에서 필터가 감싸는 MVC 실행
    accDescr: 요청은 필터 1과 2를 차례로 통과한다. MVC가 인터셉터와 컨트롤러, 뷰를 처리한 뒤에야 필터 2, 필터 1 순으로 호출이 돌아온다.
    participant F as 필터 1
    participant G as 필터 2
    participant M as MVC
    F->>G: 요청 전달
    G->>M: 서블릿 호출
    Note over M: preHandle 허용
    M->>M: 컨트롤러 실행
    Note over M: postHandle → 뷰 렌더링<br/>→ afterCompletion
    M-->>G: 서블릿 반환
    G-->>F: 필터 2 반환
    Note over F: 바깥 필터의 응답 처리
```

| 구분 | Filter | HandlerInterceptor |
|---|---|---|
| 소속 | Servlet API | Spring MVC |
| 등록 위치 | 서블릿 컨테이너 | MVC 설정 |
| 실행 시점 | 서블릿 호출 전후 | 핸들러 선택 뒤 호출 전후 |
| 접근 가능 정보 | 서블릿 요청·응답 | 선택된 핸들러와 매핑 정보 |
| Spring 빈 관리 | 등록 방식에 따라 결정 | Spring 빈으로 등록할 때 적용 |
| 예외 처리 | 필터 자신이 던진 예외는 MVC 외부에서 처리 | 리졸버가 처리하지 않은 예외는 완료 콜백에 전달 |
| 비동기 지원 | 디스패치 유형과 리스너 설정 | 비동기 진입 전용 콜백 사용 |

서블릿 필터는 `web.xml`이나 `FilterRegistrationBean`으로 등록한다. MVC 인터셉터는 `WebMvcConfigurer`의 `addInterceptors()`에 추가한다. 두 확장 지점의 패키지도 다르다.

```java
import jakarta.servlet.Filter;
import org.springframework.web.servlet.HandlerInterceptor;
```

비동기 필터에서는 `asyncSupported`와 디스패치 유형을 확인하고, 완료 통지가 필요하면 `AsyncListener`를 사용한다. MVC의 비동기 진입 콜백은 `AsyncHandlerInterceptor`가 제공한다.

필터는 `chain.doFilter(request, response)`를 호출해야 다음 필터나 서블릿으로 넘어간다. 인터셉터는 `preHandle()`이 `false`를 반환하면 핸들러 호출을 중단한다. 이 반환값만으로 거절 상태 코드가 정해지지는 않는다.

같은 `GET /orders/42`를 Spring MVC 7.1.0의 MockMvc에서 두 번 보냈다. 응답에 앞서 쓴 내용이 없고, 두 경우 모두 인터셉터가 `false`를 반환했다.

| 상태를 지정했는가? | 컨트롤러 | HTTP 응답 |
|---|---:|---|
| 아니요 | 0회 | 200, 빈 본문 |
| 403으로 지정 | 0회 | 403, 빈 본문 |

두 번째 행은 `preHandle()` 안에서 `response.setStatus(403)`을 호출했다.

직접 요청을 중단하는 코드라면 클라이언트가 받을 상태와 본문도 그 자리에서 완성한다. 표처럼 상태를 지정하지 않으면 요청을 거절했는데도 성공으로 관측될 수 있다.

## 실무 관점
- **역할 분담**: 인증·인가의 경계는 Spring Security의 필터 체인과 Method Security에 둔다. MVC 인터셉터는 핸들러 메타데이터를 이용하는 로깅·공통 처리에 사용한다. 컨트롤러 매핑과 인터셉터 매칭이 다를 수 있어 보안 경계로 단독 사용하지 않는다.
- **Spring Security와의 관계**: Spring Security는 `FilterChainProxy`를 통해 서블릿 `Filter` 체인 안에 여러 보안 필터를 끼워 넣는 방식으로 동작한다. `DispatcherServlet`보다 앞단에서 인증/인가를 처리하기 때문에, MVC `Interceptor`로 인증 로직을 이중 구현하면 순서 문제와 책임 중복이 생기기 쉽다.
- **요청 본문 로깅**: ContentCachingRequestWrapper는 하위 코드가 읽은 바이트를 캐시하며 getInputStream을 처음부터 다시 읽게 만들지는 않는다. chain.doFilter 뒤 getContentAsByteArray로 소비된 내용만 조회한다. 필터가 먼저 본문을 소비해야 한다면 크기를 제한한 별도 재생 가능한 래퍼가 필요하다. 인증정보·파일 본문을 그대로 로그에 남기지 않는다.
- **응답 본문 캐시의 전송 책임**: `ContentCachingResponseWrapper`에 쓴 본문은 원래 응답으로 자동 전달되지 않는다. 동기 요청의 정상 처리 경로에서 캐시를 확인한 뒤 `copyBodyToResponse()`로 전달해야 한다. 래퍼의 `flushBuffer()`만 호출해도 전송되지 않는다. 대용량 다운로드·SSE(Server-Sent Events)를 통째로 캐시하면 메모리와 전송 지연 문제가 생기므로 대상에서 제외하고, 비동기는 최종 완료 시점과 오류 처리 경로를 별도로 설계한다.
- **중첩 ERROR 디스패치** — 일부 서블릿 컨테이너는 `sendError` 뒤 같은 스레드의 REQUEST 체인 안에서 ERROR 디스패치를 시작하며, 기존 래퍼가 빠질 수 있다. Framework 7.1의 `OncePerRequestFilter`는 `doFilterNestedErrorDispatch` 훅을 제공한다. ERROR에도 적용하는 필터는 여기서 래퍼를 다시 씌울 수 있다. 실제 서버에서 오류 응답이 최종 본문까지 변환되는지 확인한다.
- **순서 문제**: 여러 `Filter`는 `@Order`나 `FilterRegistrationBean.setOrder()`로 순서를 명시하지 않으면 등록 순서에 의존하게 되어, 인코딩 필터가 인증 필터보다 늦게 실행되는 등의 미묘한 버그가 발생할 수 있다. `Interceptor`는 `registry.addInterceptor().order()`로 순서를 지정한다.
- **예외 처리 연계**: `Interceptor`의 `afterCompletion()`은 `HandlerExceptionResolver`가 예외를 처리한 뒤에 호출되므로 이미 처리된 예외의 세부 정보(원본 스택트레이스 등)에 접근하려는 목적으로는 한계가 있다. `Filter`는 `HandlerExceptionResolver`보다 바깥에 있어 예외가 서블릿까지 전파된 경우(처리되지 않은 예외)를 잡는 최후 방어선 역할(예: `Filter` 안에서 try-catch로 전역 에러 응답 포맷 통일)로도 쓰인다.
- **적용 경로 제한** — 필터는 `FilterRegistrationBean`의 `addUrlPatterns()`로 서블릿 URL 패턴을 등록한다. MVC 인터셉터는 `addPathPatterns()`로 포함할 경로를, `excludePathPatterns()`로 제외할 경로를 지정한다. 정적 리소스와 상태 점검 경로가 실제 등록 범위에 드는지 확인한다.

## 심화 Q&A

### Q. 인증 로직을 Filter와 Interceptor 중 어디에 둘지 판단하는 기준은 무엇인가?
A. 인증·인가는 Spring Security 필터와 메서드 보안을 사용한다. Interceptor가 HandlerMethod를 볼 수 있다는 이유만으로 접근 제어를 옮기면 경로 매칭 차이나 MVC 밖 경로에서 누락될 수 있다. 정적 리소스·에러 요청도 구성에 따라 MVC를 통과하므로 리소스 종류만으로 실행 위치를 가정하지 않는다.

### Q. `doFilter()` 호출 이후에 작성한 응답 후처리 코드(로깅, 소요 시간 측정 등)가 실행되지 않는 경우가 있는가? 어떻게 방지하는가?
A. 하위 체인에서 예외가 필터까지 전파되면 `chain.doFilter(...)` 다음 줄을 건너뛴다. 반대로 컨트롤러 예외를 MVC 리졸버가 오류 응답으로 변환해 반환하면 그 줄은 실행된다. 두 경우의 소요 시간을 모두 기록하려면 `try { chain.doFilter(request, response); } finally { ... }`에서 기록한다. 이미 응답이 커밋되었을 수 있고, 비동기 요청이면 이 디스패치가 끝나도 요청 전체는 계속될 수 있다.

### Q. `@RestController` 응답 본문을 `postHandle()`에서 바꾸면 왜 늦는가?
A. `@ResponseBody`·`ResponseEntity`는 `HandlerAdapter` 안에서 메시지 컨버터가 본문을 쓴 뒤 `postHandle()`을 호출한다. 이 콜백과 `afterCompletion()`은 작성 결과를 관찰하는 시점이다. 쓰기 전에 반환값을 바꾸려면 `ResponseBodyAdvice`를 사용한다. 필터에서 응답을 바꾸는 경우에는 앞에서 설치한 래퍼가 본문을 버퍼링하고 최종 응답에 써야 한다.

### Q. 비동기 컨트롤러(`Callable`, `DeferredResult`)를 사용할 때 Filter는 어떻게 대응해야 하는가?
A. 비동기를 사용하려면 관련 서블릿·필터가 asyncSupported여야 하고, ASYNC dispatch에서 재실행할 필터는 그 dispatcher type에 매핑되어야 한다. 실제 기본값은 등록 방식에 따라 확인한다. OncePerRequestFilter는 shouldNotFilterAsyncDispatch 정책도 적용한다. 최초 doFilter의 finally는 전체 비동기 완료가 아니므로 최종 완료 관측에는 AsyncListener 등 별도 콜백이 필요하다.

### Q. 여러 Interceptor가 등록된 상태에서 두 번째 Interceptor의 `preHandle()`이 예외를 던지면 첫 번째 Interceptor의 `afterCompletion()`은 호출되는가?
A. 첫 인터셉터의 preHandle이 true로 완료됐다면 afterCompletion이 호출된다. 두 번째 인터셉터 자신의 완료 콜백은 호출되지 않는다. 예외가 HandlerExceptionResolver에서 해결되면 첫 번째의 ex는 null일 수 있으므로 원본 예외를 항상 받을 것으로 가정하지 않는다.

### Q. CORS 처리를 Filter로 할 때와 Spring MVC의 `addCorsMappings()`로 할 때 차이는 무엇인가?
A. `CorsFilter`는 MVC 핸들러를 찾기 전에 요청을 처리한다. 단, 필터·보안 체인의 경로와 디스패치 유형, `CorsConfigurationSource`의 경로가 모두 맞아야 한다. ASYNC나 ERROR 재디스패치에서는 `OncePerRequestFilter`가 건너뛸 수도 있다.

MVC 전역 설정인 `addCorsMappings()`는 `HandlerMapping`에서 적용된다. 인증이 앞에서 요청을 거절하면 MVC까지 도달하지 못하므로, Spring Security에서는 프리플라이트를 인증보다 먼저 처리하도록 CORS를 통합한다. 실제 서비스에서 정상 응답과 인증 실패 응답의 CORS 헤더를 각각 확인한다.

## 관련 개념
- [DispatcherServlet 요청 처리 흐름](DispatcherServlet%20요청%20처리%20흐름.md)
- [Bean Validation](Bean%20Validation.md)

## 참고 자료

적용 범위: Jakarta Servlet 기반 Spring MVC 7.0·7.0.9의 필터·인터셉터·요청/응답 캐시.

- [CorsFilter 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/filter/CorsFilter.html) — CORS 정책 처리와 필터 매핑 경계.
- [OncePerRequestFilter API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html) — 7.1.0의 ASYNC·ERROR 실행 조건과 같은 스레드에서 중첩된 ERROR의 래핑.
- [HandlerInterceptor API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html) — 인가 계층 권고와 완료 예외.
- [ContentCachingRequestWrapper API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/ContentCachingRequestWrapper.html) — 읽힌 바이트의 캐시와 크기 제한.
- [AsyncHandlerInterceptor API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/AsyncHandlerInterceptor.html) — 비동기 완료 처리.
- [ContentCachingResponseWrapper 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/util/ContentCachingResponseWrapper.html) — flushBuffer와 copyBodyToResponse의 본문 복사 계약.
- [MVC Interception](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping-interceptor.html) — postHandle 이전 응답 작성과 ResponseBodyAdvice 대안.
