---
category: "Spring/웹 심화"
tags: ["spring", "spring-mvc", "controlleradvice", "exceptionhandler", "problemdetail"]
updated: 2026-12-01
---

# 전역 예외 처리와 ControllerAdvice

## 핵심 정의
`@ControllerAdvice`(REST API에서는 `@RestControllerAdvice`)는 여러 컨트롤러에 공통으로 적용할 예외 처리, 데이터 바인딩(`@InitBinder`), 모델 속성(`@ModelAttribute`) 로직을 한 곳에 모아 등록하는 어노테이션이다. 그 안의 `@ExceptionHandler` 메서드가 적용 대상 컨트롤러의 요청 처리 중 발생한 예외에 매칭되어, 각 컨트롤러마다 try-catch를 반복하지 않고 일관된 에러 응답을 만들 수 있게 해준다.

Spring Framework는 RFC 9457의 Problem Details를 `ProblemDetail`/`ErrorResponse`로 지원한다. MVC의 `ResponseEntityExceptionHandler`를 상속하면 MethodArgumentNotValidException, HttpMessageNotReadableException 등 표준 예외 응답을 확장할 수 있다. WebFlux는 별도 패키지의 동명 클래스와 다른 예외 타입을 사용한다. 아래 흐름과 예제는 MVC 기준이다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    A[Controller에서 예외 발생] --> B[HandlerExceptionResolverComposite]
    B --> C1["ExceptionHandlerExceptionResolver<br/>(@ExceptionHandler 탐색)"]
    B --> C2["ResponseStatusExceptionResolver<br/>(@ResponseStatus 탐색)"]
    B --> C3["DefaultHandlerExceptionResolver<br/>(스프링 표준 예외 처리)"]
    C1 --> D{일치하는 핸들러 존재?}
    D -->|같은 컨트롤러 내 @ExceptionHandler| E[로컬 핸들러 우선 실행]
    D -->|없음| F["@ControllerAdvice 빈 탐색"]
    F --> G[Advice 순서 우선, 해당 빈 안에서 예외 매칭]
    G --> H[HttpMessageConverter로 응답 직렬화]
    F -->|매칭 없음| C2
    C2 -->|미해결| C3
    C3 -->|미해결| I[컨테이너 오류 경로 / Boot 오류 처리]
```

리졸버는 예외 타입과 요청한 응답 미디어 타입에 맞는 로컬 핸들러를 먼저 찾는다. 해당 매핑이 없으면 적용 대상인 `@ControllerAdvice`를 우선순위 순으로 탐색해 처음 일치하는 빈을 사용한다.

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    // 아래 두 예외는 애플리케이션이 정의한 업무 예외다.
    @ExceptionHandler(OrderNotFoundException.class)
    public ProblemDetail handleNotFound(OrderNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, "요청한 리소스를 찾을 수 없습니다.");
        problem.setTitle("리소스를 찾을 수 없음");
        problem.setProperty("errorCode", "ENTITY_NOT_FOUND");
        return problem;
    }

    @ExceptionHandler(InvalidOrderRequestException.class)
    public ProblemDetail handleInvalidRequest(InvalidOrderRequestException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "요청 값이 올바르지 않습니다.");
    }

    // MethodArgumentNotValidException 등 스프링 표준 예외는
    // ResponseEntityExceptionHandler가 이미 ProblemDetail로 처리해준다.
    // 필요 시 handleMethodArgumentNotValid()를 오버라이드해 커스터마이징한다.
}
```

Boot 4.1.1에서 `spring.mvc.problemdetails.enabled` 기본값은 false다. true이면 표준 MVC 예외를 처리하는 Problem Details 지원이 자동 구성된다. 직접 ResponseEntityExceptionHandler 기반 advice를 등록한 경우와 자동 구성의 중복·우선순위를 구분한다.

Framework 7.1 MVC에서는 `WebMvcConfigurer.configureProblemDetails`에서 `renderUnhandledExceptions(true)`를 설정해 `@ExceptionHandler`가 처리하지 않은 예외도 Problem Details로 렌더링할 수 있다. 표준 예외의 상태는 보존하고, 일반 미처리 예외는 내부 메시지를 담지 않은 500으로 렌더링한다. HTML을 선호하는 클라이언트를 위해서는 오류 뷰를 별도로 구성할 수 있다.

## 실무 관점
- **검증 실패의 상태 코드 보존**: `HandlerMethodValidationException`의 입력 오류는 400, 반환값 오류는 500이다. `ResponseEntityExceptionHandler`를 확장할 때 전달받은 상태 코드를 보존한다. `ConstraintViolationException`도 서비스 내부 불변식·반환값 검증에서 발생할 수 있으므로 타입만 보고 모두 400으로 바꾸지 않는다.
- **오류 응답의 콘텐츠 협상(Content Negotiation)**: Framework 6.2부터 `@ExceptionHandler(produces = ...)`로 같은 예외의 JSON 응답과 HTML 오류 뷰를 따로 매핑할 수 있다. 클라이언트의 `Accept` 헤더에 맞는 핸들러를 찾으므로 Java 예외 타입만 같으면 같은 응답이 나온다고 가정할 수 없다. API가 `application/problem+json`을 계약으로 쓰면 테스트에서 `Accept`와 실제 `Content-Type`도 확인한다.
- **요청과 오류 응답의 미디어 타입** — Spring MVC 7.0.9·7.1.0에서 경로와 메서드가 맞고 `consumes`와 `produces`가 모두 맞지 않으면 `Content-Type` 불일치로 415를 먼저 반환한다. `consumes`만 맞으면 `Accept` 불일치가 406을 만들 수 있다. RFC 9110에서 `q=0`은 해당 타입을 허용하지 않는다는 뜻이다. 두 버전에서 `produces = "application/json"`인 매핑은 `Accept: application/json;q=0, application/xml;q=1`에도 JSON 200을 반환할 수 있으므로, 엄격한 협상 계약은 이 입력까지 검증한다. Jackson JSON 컨버터와 `ResponseEntityExceptionHandler`를 사용하면 호환되는 오류 응답 타입이 없을 때 406·415의 `ProblemDetail`을 `application/problem+json`으로 돌려줄 수 있다.
- **표준 응답 헤더 보존**: 에러 본문을 바꿀 때 전달받은 `HttpHeaders`도 유지한다. 예를 들어 지원 메서드가 알려진 405 응답의 `Allow`를 버리면 클라이언트가 허용 메서드를 알 수 없다. Framework 7.0.9의 `ResponseEntityExceptionHandler`는 표준 예외의 헤더·상태를 함께 전달하므로 `handleExceptionInternal`이나 `createResponseEntity`를 재정의할 때 본문만 새로 만들고 이 정보를 보존한다.
- **응답 포맷 표준화**: 팀 전체 API가 동일한 에러 응답 스키마(코드, 메시지, 타임스탬프, 필드별 검증 오류 목록 등)를 쓰도록 `@RestControllerAdvice` 하나에 모으는 것이 일반적이다. `ProblemDetail`의 `setProperty()`로 표준 필드 외 커스텀 필드(에러 코드, traceId 등)를 추가할 수 있다.
- **오류 발생 건의 식별자**: Framework 7.0에서는 비어 있는 `ProblemDetail.instance`를 요청 경로로 채웠지만 7.1부터 자동 설정이 사라졌다. 이 필드를 사용하는 클라이언트와 계약 테스트를 점검한다. 필요하면 응답 생성 시 `setInstance(URI)`로 지정하거나 `ErrorResponse.Interceptor`에서 설정한다. RFC 9457의 `instance`는 개별 오류 발생 건을 가리키는 URI 참조이며 생략할 수 있다.
- **예외 계층 설계**: 도메인 예외를 `BusinessException` 같은 공통 상위 타입으로 묶고 에러 코드(enum)를 필드로 갖게 설계하면, `@ExceptionHandler(BusinessException.class)` 하나로 다양한 도메인 예외를 처리하면서도 각 예외가 자신의 상태 코드/메시지를 결정하게 할 수 있다.
- **로깅과 알림 분리**: 예상 가능한 입력 오류마다 스택 트레이스를 남기면 노이즈가 커진다. 오류 종류·빈도·사용자 영향을 기준으로 로그 수준과 알림을 정한다. 401/403 급증도 공격이나 인증 장애일 수 있고, 모든 5xx 한 건을 즉시 호출 알림으로 보낼 필요도 없다. HTTP 상태만으로 귀책과 알림 정책을 결정하지 않는다.
- **처리 경계**: DispatcherServlet 밖 Filter의 예외는 기본적으로 ControllerAdvice 대상이 아니다. 반면 핸들러에 연결된 Interceptor의 preHandle/postHandle 예외는 MVC 리졸버 경로로 처리될 수 있다. 핸들러를 아직 찾지 못한 오류와 afterCompletion 내부 오류는 같은 경로로 보장하지 않는다. 보안 인증 실패는 해당 EntryPoint/FailureHandler로 처리한다.
- **비동기/스트리밍 응답과의 충돌**: `@ExceptionHandler`가 실행되는 시점에 이미 응답이 커밋(commit)된 상태(예: 스트리밍 응답 일부가 이미 전송된 경우)라면 에러 응답 바디를 새로 쓸 수 없어 클라이언트에는 불완전한 응답만 도달한다. 스트리밍 API는 별도의 에러 프레이밍 전략이 필요하다.
- **민감 정보 노출 방지**: 내부 예외 메시지·SQL·클래스명은 로그와 외부 응답에서 구분한다. catch-all에서 ex.getMessage()를 그대로 노출하지 않는다. 예상하지 못한 예외까지 404/400으로 매핑하면 서버 결함을 숨기므로 예제처럼 요청 리소스 부재·입력 오류를 나타내는 업무 예외를 구분한다. 일반 `IllegalArgumentException`이나 JPA의 `EntityNotFoundException` 전체를 각각 400·404로 매핑하지 않는다.

## 심화 Q&A

### Q. 같은 컨트롤러에 로컬 `@ExceptionHandler`가 있고 전역 `@ControllerAdvice`에도 같은 예외 타입 핸들러가 있으면 어느 것이 실행되는가?
A. 요청의 응답 미디어 타입까지 맞는 로컬 `@ExceptionHandler`가 우선한다. 예컨대 로컬 핸들러가 `text/html`만 만들고 클라이언트는 `application/json`만 허용하면 JSON을 만드는 전역 Advice가 선택될 수 있다. 오류 응답 협상은 성공 응답의 매핑과 별도로 확인한다.
### Q. 바깥 예외(root)와 그 원인(cause)을 처리하는 핸들러가 모두 있으면 어느 것이 실행되는가?
A. 같은 빈에서 동일한 응답 미디어 타입을 고를 때는 바깥 예외에 일치하는 매핑부터 찾고, 일치하는 것이 없으면 원인 체인을 내려간다. 예를 들어 `OuterException`이 `InnerException`을 감쌀 때 `RuntimeException`을 처리하는 핸들러도 `InnerException`을 정확히 처리하는 핸들러보다 먼저 선택될 수 있다. 두 핸들러가 서로 다른 Advice에 있으면 우선순위가 높은 Advice의 원인 매핑이 낮은 Advice의 바깥 예외 매핑보다 앞설 수 있다. 높은 Advice에 예외와 수용 가능한 응답 미디어 타입에 모두 일치하는 매핑이 있으면, 낮은 Advice가 `Accept`에서 더 선호하는 타입을 지원하더라도 높은 Advice가 선택된다.
### Q. `@ExceptionHandler` 메서드 안에서 또 다른 예외가 발생하면 어떻게 처리되는가?
A. MVC의 ExceptionHandlerExceptionResolver는 핸들러 호출 실패를 기록하고 보통 null을 반환해 원본 예외를 다음 리졸버가 처리하게 한다. 새 예외로 ControllerAdvice 탐색을 무한히 반복하지 않는다. 이후 리졸버가 원본을 처리할 수 있으며 끝까지 처리되지 않을 때 컨테이너 오류 경로로 간다. 이미 커밋된 응답이나 클라이언트 연결 종료는 별도 제약이 있다.
### Q. `ResponseEntityExceptionHandler`를 상속하지 않고 직접 모든 표준 예외를 `@ExceptionHandler`로 나열하면 어떤 단점이 있는가?
A. Spring MVC가 내부적으로 던지는 예외는 `MethodArgumentNotValidException`, `HttpMessageNotReadableException`, `HttpMediaTypeNotSupportedException`, `MissingServletRequestParameterException` 등 수십 종에 달하고, 각 예외마다 적절한 HTTP 상태 코드 매핑이 이미 프레임워크에 내장되어 있다. 이를 직접 나열하면 신규 스프링 버전에서 추가되는 예외 타입을 놓치기 쉽고 상태 코드 매핑 실수도 잦아진다. `ResponseEntityExceptionHandler`를 상속하면 기본 매핑을 그대로 물려받고 필요한 것만 오버라이드할 수 있어 유지보수 비용이 훨씬 낮다.
### Q. `@ControllerAdvice`의 `basePackages`나 `assignableTypes`를 지정하지 않으면 어떤 위험이 있는가?
A. 아무 제약도 지정하지 않은 `@ControllerAdvice`는 애플리케이션 컨텍스트 안의 모든 컨트롤러에 전역 적용된다. 멀티 모듈이나 여러 도메인 컨트롤러가 뒤섞인 큰 애플리케이션에서는, 특정 도메인 전용으로 만든 예외 처리 애드바이스가 의도치 않게 다른 도메인 컨트롤러의 예외까지 가로채 잘못된 에러 응답 포맷을 반환하는 문제가 생길 수 있다. 도메인별로 애드바이스를 분리해야 한다면 `assignableTypes`나 `basePackages`로 적용 범위를 명시적으로 제한하는 것이 안전하다.
### Q. WebFlux 환경에서 `@ExceptionHandler`는 리액티브 타입을 반환할 수 있는가?
A. 가능하다. WebFlux의 `@ExceptionHandler` 메서드는 `Mono<ResponseEntity<T>>`나 `Mono<ProblemDetail>`처럼 리액티브 반환 타입을 지원하며, 에러 응답을 만들기 위해 추가로 비동기 호출(예: 에러 로그를 외부 시스템에 남기는 호출)이 필요한 경우에 유용하다. 다만 이 비동기 처리 안에서 다시 블로킹 코드를 실행하면 [[Spring WebFlux와 리액티브 스트림]]에서 다루는 이벤트 루프 블로킹 문제가 예외 처리 경로에서도 그대로 재현된다는 점을 주의해야 한다.

## 관련 개념
- [[Bean Validation]]
- [[Filter와 Interceptor]]
- [[Spring WebFlux와 리액티브 스트림]]
- [[DispatcherServlet 요청 처리 흐름]]

## 참고 자료

적용 범위: Spring MVC 7.0.9·7.1.0, Boot 4.1.1 Problem Details 및 RFC 9457.

- [MVC ExceptionHandler — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc/mvc-controller/ann-exceptionhandler.adoc) — root/cause 선택과 `produces`를 통한 오류 응답 협상.
- [ExceptionHandlerExceptionResolver 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ExceptionHandlerExceptionResolver.java) — 로컬 우선 및 정렬된 Advice별 미디어 타입 탐색.
- [ExceptionHandlerMethodResolver 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/method/annotation/ExceptionHandlerMethodResolver.java) — 같은 미디어 타입에서 바깥 예외의 타입을 먼저 검사하고 원인 체인을 재귀 탐색.
- [ExceptionHandlerExceptionResolver 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/7.0.x/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ExceptionHandlerExceptionResolver.java) — 핸들러 실패 후 원본 예외 처리.
- [HandlerMethodValidationException API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/method/annotation/HandlerMethodValidationException.html) — 입력·반환값 검증 실패의 HTTP 상태 차이.
- [Boot 설정 속성](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — Problem Details 기본 설정.
- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) — Problem Details 필드와 보안 고려.
- [RFC 9110 §12.4.2·§12.5.1](https://www.rfc-editor.org/rfc/rfc9110.html) — `Accept`의 품질 값과 응답 협상.
- [RequestMappingInfoHandlerMapping 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/RequestMappingInfoHandlerMapping.java) — `consumes`와 `produces`가 불일치할 때 상태 선택.
- [AbstractMessageConverterMethodProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodProcessor.java) — 호환 미디어 타입 계산과 ProblemDetail 대체 표현 선택.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes) — instance 자동 설정 삭제 및 미처리 MVC 예외의 Problem Details 렌더링.
- [ResponseEntityExceptionHandler 7.0.9](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.java) — 상태·헤더·본문을 최종 ResponseEntity로 전달.
- [HttpRequestMethodNotSupportedException 7.0.9](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-web/src/main/java/org/springframework/web/HttpRequestMethodNotSupportedException.java) — 지원 메서드가 있을 때 Allow 생성.
