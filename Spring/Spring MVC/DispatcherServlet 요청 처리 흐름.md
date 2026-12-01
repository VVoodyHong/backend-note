---
category: "Spring/Spring MVC"
tags: ["spring", "spring-mvc", "dispatcherservlet", "handlermapping", "front-controller"]
updated: 2026-12-01
---

# DispatcherServlet 요청 처리 흐름

## 핵심 정의
`DispatcherServlet`은 자신에게 매핑된 요청으로 Spring MVC 처리를 시작하는 프론트 컨트롤러(Front Controller)다. `HandlerMapping`이 핸들러를 찾고 `HandlerAdapter`가 호출한다. 결과는 응답 본문으로 쓰거나, `ViewResolver`로 찾은 뷰(View)를 렌더링한다. 예외는 `HandlerExceptionResolver`가 처리한다.

서블릿 컨테이너(Servlet Container)는 `DispatcherServlet`을 `HttpServlet`로 실행한다. Spring Boot에서는 `DispatcherServletAutoConfiguration`이 이 서블릿을 등록하고 기본 경로 `/`에 매핑한다.

## 동작 원리 / 구조

아래에서 디스패처는 `DispatcherServlet`을 가리킨다. 동기 요청을 정상 처리할 때 MVC 내부에서 호출되는 순서다. 응답을 클라이언트에 전송하는 시점은 서블릿 응답 버퍼와 응답 래퍼에 따라 달라진다.

```mermaid
flowchart TD
    accTitle: 동기 MVC에서 응답 본문과 뷰 이름이 갈리는 위치
    accDescr: preHandle을 통과한 요청을 어댑터가 처리한다. 본문 응답은 어댑터가 쓰고, 뷰 이름은 postHandle 뒤 해석해 렌더링한다. 두 성공 경로의 마지막에는 afterCompletion이 호출된다.
    A["요청 매핑<br/>핸들러·인터셉터 조회"] --> B["preHandle() 통과"]
    B --> C["어댑터가 컨트롤러 호출"]
    C --> D{"동기 반환값"}
    D -->|본문| E["본문 작성<br/>postHandle()"]
    D -->|뷰 이름| F["ModelAndView<br/>postHandle()"]
    F --> G["뷰 해석·렌더링"]
    E --> H["afterCompletion()"]
    G --> H
```

세부 단계:

1. **핸들러 조회**: `HandlerMapping`이 요청 URL, HTTP 메서드 등을 기준으로 처리할 핸들러를 찾는다. `@RequestMapping` 기반이면 `RequestMappingHandlerMapping`이 담당하며, 결과로 핸들러와 적용할 `HandlerInterceptor` 목록을 담은 `HandlerExecutionChain`을 반환한다.
2. **인터셉터 preHandle** — 등록된 `HandlerInterceptor`의 `preHandle()`이 순서대로 실행된다. `false`를 반환하면 다음 인터셉터, 어댑터 선택, 컨트롤러 실행을 중단한다.
3. **어댑터 선택** — `preHandle()`을 모두 통과하면 `DispatcherServlet`이 핸들러 타입에 맞는 `HandlerAdapter`를 선택한다. `@Controller`에는 `RequestMappingHandlerAdapter`를 사용한다.
4. **컨트롤러 실행 및 데이터 바인딩**: `HandlerAdapter`가 `HandlerMethodArgumentResolver`를 이용해 `@RequestParam`, `@RequestBody`, `@PathVariable` 등 파라미터를 바인딩하고, Bean Validation을 트리거한 뒤 컨트롤러 메서드를 호출한다. 반환값은 `HandlerMethodReturnValueHandler`가 처리한다.
5. **postHandle**: 컨트롤러 메서드뿐 아니라 인자 처리·반환값 처리까지 `HandlerAdapter` 호출이 정상 완료되고 비동기 처리가 시작되지 않은 경우 호출된다. 컨트롤러가 객체를 정상 반환해도 JSON 직렬화 중 예외가 나면 생략된다. `@ResponseBody`/`ResponseEntity`는 이 시점에 메시지 컨버터가 본문을 작성한 뒤이고 `ModelAndView`도 보통 `null`이므로, 응답 변환에는 `ResponseBodyAdvice`를 사용한다. 실제 네트워크 전송·커밋 여부는 버퍼와 응답 래퍼에도 영향을 받는다. 비동기 최초 디스패치에서는 생략하며 정상 완료 재디스패치의 처리 결과에 따라 호출된다.
6. **예외 처리**: 처리 중 예외가 발생하면 `HandlerExceptionResolver` 체인(`ExceptionHandlerExceptionResolver`, `ResponseStatusExceptionResolver`, `DefaultHandlerExceptionResolver` 등)이 순서대로 예외 해석을 시도한다. `@ExceptionHandler`, `@ControllerAdvice`는 이 메커니즘 위에서 동작한다.
7. **뷰 해석 및 렌더링**: 컨트롤러가 뷰 이름을 반환하면 `ViewResolver`가 실제 `View` 객체로 변환하고 렌더링한다. `@ResponseBody`/`@RestController`의 경우 `HttpMessageConverter`가 객체를 직렬화해 응답 본문에 직접 기록하므로 이 단계는 생략된다.
8. **afterCompletion**: 해당 인터셉터의 preHandle이 성공해 true를 반환한 경우에만 역순 호출된다. 예외 리졸버가 처리한 예외는 ex 인자에 포함되지 않는다. 비동기 최초 dispatch에서는 생략된다.

## 실무 관점
- **요청 바인딩과 수정 권한 구분**: Spring MVC 7.0.9의 `@ModelAttribute` 프로퍼티 바인딩에는 `@InitBinder`의 `setAllowedFields("name")`처럼 허용할 필드를 지정할 수 있다. 이 설정이 `@RequestBody` JSON 역직렬화나 생성자 바인딩까지 제한하지는 않는다. 요청 전용 DTO에 수정 가능한 항목만 두고, 관리자 여부·소유자·테넌트는 서버에서 결정한다. Bean Validation의 값 검증도 사용자의 수정 권한 검사를 대신하지 않는다.
- **컨트롤러 vs REST 컨트롤러 흐름 차이**: `@Controller` + 뷰 이름 반환은 `ViewResolver`까지 전체 파이프라인을 타지만, `@RestController`(`@ResponseBody`)는 `HttpMessageConverter`가 이를 대체하므로 `postHandle` 단계의 실질적 의미가 줄어든다. REST API 위주 서비스에서 `ModelAndView` 기반 로직을 섞으면 혼란을 유발하기 쉽다.
- **HandlerMapping 우선순위**: 여러 `HandlerMapping`이 동시에 등록될 수 있으며(`RequestMappingHandlerMapping`, `SimpleUrlHandlerMapping`, `BeanNameUrlHandlerMapping` 등) `Ordered` 순서에 따라 매칭을 시도한다. 정적 리소스 매핑과 API 매핑이 충돌하면 이 순서 문제로 디버깅이 어려워질 수 있다.
- 요청 경로와 메서드가 맞아도 `Content-Type`이 `consumes`와 다르거나 `Accept`에 맞는 응답 타입이 없으면 컨트롤러에 들어가기 전 415·406이 될 수 있다. [[전역 예외 처리와 ControllerAdvice#요청과 응답의 미디어 타입|같은 주문 요청의 응답 비교]]에서 어떤 헤더를 바꿨는지 확인할 수 있다. 예외 처리기를 고를 때는 컨트롤러의 로컬 처리기와 여러 Advice의 우선순위도 구분한다.
- **인터셉터 vs 필터 선택**: 인증/인가처럼 서블릿 레벨에서 끊어야 하는 로직은 [[Filter와 Interceptor]]에서 다루는 `Filter`로, 컨트롤러 실행 컨텍스트(핸들러 정보, `@PathVariable` 등)가 필요한 로직은 `Interceptor`로 구현하는 것이 일반적이다.
- **비동기 처리** — `Callable`이나 `DeferredResult`의 최초 요청에서도 `preHandle`이 실행된다. 비동기가 시작되면 `AsyncHandlerInterceptor`의 `afterConcurrentHandlingStarted`가 호출된다. 정상 완료 뒤 재디스패치에서는 `preHandle`부터 다시 실행하고, 기존 결과를 처리한다. 원래 컨트롤러 본문을 두 번 실행하는 것은 아니다. 요청 수를 기록할 때는 REQUEST와 ASYNC 디스패치를 구분한다.
- **404 처리**: Framework 6.1부터 DispatcherServlet은 핸들러가 없으면 기본적으로 NoHandlerFoundException을 던진다. 정적 리소스 핸들러에 매칭된 뒤 파일이 없으면 NoResourceFoundException 경로다. 구버전의 throw-exception-if-no-handler-found 설정을 관성적으로 추가하거나 404를 위해 정적 리소스 매핑을 무조건 끄지 않는다.

## 심화 Q&A

### Q. `HandlerInterceptor.preHandle()`이 여러 개 등록된 상태에서 두 번째 인터셉터가 `false`를 반환하면 어떤 일이 벌어지는가?
A. I1이 `true`, I2가 `false`를 반환하면 컨트롤러와 `postHandle()`을 건너뛴다. 완료 콜백은 I1에만 오므로 I2가 직접 확보한 자원은 반환 전에 정리한다. 응답도 I2가 정해야 한다. Framework 7.1.0 MockMvc에서는 I2가 응답에 아무것도 쓰지 않고 `false`만 반환하자 클라이언트가 본 결과는 **본문 없는 200**이었다. 요청을 거절하는 코드라면 의도한 상태 코드와 본문까지 확인한다.

### Q. `@RestController`에서 예외가 발생했을 때 `HandlerExceptionResolver` 체인은 어떤 순서로 시도되는가?
A. 기본 등록 순서는 `ExceptionHandlerExceptionResolver` → `ResponseStatusExceptionResolver` → `DefaultHandlerExceptionResolver`이다. `@ExceptionHandler`/`@ControllerAdvice`가 가장 먼저 시도되고, 처리하지 못하면 `@ResponseStatus`가 붙은 예외를 처리하며, 마지막으로 Spring 내부 표준 예외(`TypeMismatchException` 등)를 HTTP 상태 코드로 변환한다. 어느 리졸버도 처리하지 못하면 예외가 서블릿 컨테이너까지 전파된다.

### Q. 동일 URL에 대해 두 개의 `HandlerMapping`이 서로 다른 핸들러를 매칭할 수 있는 상황이라면 어떻게 동작하는가?
A. `DispatcherServlet`은 앞선 `HandlerMapping`이 `null`을 반환하면 다음 매핑을 시도한다. 핸들러를 찾으면 그 매핑을 사용한다. 매핑이 도중에 예외를 던지면 뒤의 매핑을 조회하지 않고 예외 처리로 넘어간다.

예를 들어 `GET /orders/1` 컨트롤러를 먼저 조회하고, 뒤의 `SimpleUrlHandlerMapping`에는 `/orders/1`과 `/fallback-only`를 모두 등록한다. Framework 7.0.9·7.1.0에서 다음과 같이 처리됐다.

| 요청 | 앞선 컨트롤러 매핑의 결과 | 최종 처리 |
|---|---|---|
| `GET /orders/1` | 핸들러 반환 | 컨트롤러에서 200 |
| `POST /orders/1` | URL은 맞지만 메서드가 달라 예외 | 예외 처리기가 `405 Method Not Allowed`와 `Allow: GET` 반환 |
| `GET /fallback-only` | 등록된 URL이 없어 `null` | 뒤의 매핑으로 진행해 200 |

### Q. `postHandle()`이 아예 호출되지 않는 경우와, 지연되었다가 호출되는 경우, 호출은 되지만 사실상 무의미한 경우는 어떻게 다른가?
A. preHandle의 false 반환·예외, 인자 바인딩·검증·컨트롤러·반환값 처리의 예외, 비동기 최초 dispatch 등에서 postHandle이 생략된다. 비동기 재디스패치에서는 다시 preHandle부터 실행하며, postHandle은 그 처리에 성공했을 때 호출된다. 재디스패치 없이 요청이 끝나는 경우에는 MVC 인터셉터의 완료 콜백도 실행되지 않는다. REST에서도 정상 동기 처리의 postHandle은 호출되지만 본문은 이미 작성된 뒤라 응답 변환에는 ResponseBodyAdvice가 적합하다. 예외가 리졸버에서 해결되면 afterCompletion의 ex는 null일 수 있다.

### Q. `DispatcherServlet`이 여러 개 등록된 멀티 서블릿 구성은 언제 필요하며 무엇을 주의해야 하는가?
A. 서로 다른 `WebApplicationContext`(예: `/api/*`와 `/admin/*`을 분리)를 두어 빈 스코프나 설정을 완전히 격리하고 싶을 때 사용한다. 이 경우 각 `DispatcherServlet`마다 독립된 `HandlerMapping`, 인터셉터, 예외 처리 설정이 필요하며, 공통 로직(로깅, 보안 헤더 등)은 서블릿 레벨 `Filter`로 빼는 것이 중복을 줄이는 방법이다. Spring Boot는 기본적으로 단일 `DispatcherServlet`을 가정하므로 멀티 구성은 수동 설정 비용이 크다.

### Q. `DeferredResult`의 타임아웃과 완료는 어느 스레드에서 처리되는가?
A. 작업 스레드는 `setResult()`로 결과를 정하고, 타임아웃 시에는 서블릿 컨테이너 스레드에서 `onTimeout`을 실행한다. 결과가 정해지면 MVC가 `ASYNC` 재디스패치를 요청한다. 최초 `REQUEST`가 비동기로 전환되는 시점에는 `afterConcurrentHandlingStarted`에서 요청 스레드의 `ThreadLocal`을 정리한다.

대체 결과가 없는 타임아웃은 `AsyncRequestTimeoutException`으로 기본 503 응답 경로를 탄다. 이미 결과가 정해졌거나 요청이 만료되면 뒤늦은 `setResult`는 `false`를 반환한다. 재디스패치에서 MDC가 필요하면 `ASYNC`에도 동작하는 필터 등에서 다시 바인딩한다.

`DeferredResult.onCompletion`은 컨테이너의 비동기 종료 통지를 받는 콜백이다. 재디스패치의 MVC `afterCompletion`과 시점이 다르고, 클라이언트 수신 완료와는 별개다. Boot의 기본 503 타임아웃 경로에서 내장 Tomcat 11.0.24·11.0.27은 해당 콜백을 두 번 호출할 수 있다. 완료 시 리소스 정리는 중복 호출에도 안전하게 구현한다.

## 관련 개념
- [Filter와 Interceptor](Filter와%20Interceptor.md)
- [Bean Validation](Bean%20Validation.md)

## 참고 자료

적용 범위: Spring Framework 6.1–7.1 Servlet MVC. 콜백과 어댑터 선택은 7.0.9·7.1.0 기준. 기본 타임아웃 완료 통지는 Boot 4.1.1·4.2.0의 내장 Tomcat 11.0.24·11.0.27 기준.

- [DispatcherServlet API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/DispatcherServlet.html) — 처리 전략과 no-handler 예외.
- [DispatcherServlet 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java) — `preHandle` 이후 어댑터 선택과 동기·비동기 콜백.
- [DispatcherServlet 7.1.0 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java) — 중단 조건과 `getHandlerAdapter` 호출 순서.
- [RequestMappingInfoHandlerMapping 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/RequestMappingInfoHandlerMapping.java) — URL에 맞는 매핑을 찾았으나 HTTP 메서드가 일치하지 않을 때의 예외.
- [HandlerInterceptor API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html) — preHandle·postHandle·afterCompletion 호출 조건.
- [AsyncHandlerInterceptor 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/servlet/AsyncHandlerInterceptor.html) — 최초 비동기 요청·재디스패치의 콜백 순서와 타임아웃 경계.
- [DeferredResult 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/async/DeferredResult.java) — 타임아웃·완료 콜백과 결과를 한 번만 받을 수 있는 조건.
- [Spring MVC 7.1.0 비동기 타임아웃 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/async/TimeoutDeferredResultProcessingInterceptor.java) — 대체 결과가 없을 때 예외로 재디스패치하는 503 경로.
- [AsyncContextImpl 11.0.27](https://raw.githubusercontent.com/apache/tomcat/11.0.27/java/org/apache/catalina/core/AsyncContextImpl.java) — 컨테이너 내부 재디스패치 뒤 완료 통지.
- [AsyncStateMachine 11.0.27](https://raw.githubusercontent.com/apache/tomcat/11.0.27/java/org/apache/coyote/AsyncStateMachine.java) — 연결 후처리의 비동기 완료 통지.
- [DataBinder 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/validation/DataBinder.html) — setAllowedFields의 프로퍼티 바인딩 적용 범위.
- [MVC InitBinder](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-initbinder.html) — 요청 전용 모델과 허용 필드.
- [RequestResponseBodyMethodProcessor 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/servlet/mvc/method/annotation/RequestResponseBodyMethodProcessor.html) — 메시지 컨버터를 통한 요청·응답 본문 처리.
- [MVC Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html) — 인자 검증 경로.
