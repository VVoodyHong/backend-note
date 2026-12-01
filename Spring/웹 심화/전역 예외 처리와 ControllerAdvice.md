---
category: "Spring/웹 심화"
tags: ["spring", "spring-mvc", "controlleradvice", "exceptionhandler", "problemdetail"]
updated: 2026-12-01
---

# 전역 예외 처리와 ControllerAdvice

## 핵심 정의
`@ControllerAdvice`는 여러 Spring MVC 컨트롤러가 공유하는 예외 처리(`@ExceptionHandler`), 데이터 바인딩(`@InitBinder`), 모델 속성(`@ModelAttribute`)을 등록하는 애노테이션이다. MVC가 요청 처리 중 던져진 예외를 해석하면 매칭되는 핸들러가 오류 응답을 만든다. API 응답 본문으로 쓰려면 `@RestControllerAdvice`를 사용할 수 있다.

오류 본문을 RFC 9457 Problem Details 형식으로 표현할 때는 `ProblemDetail`과 `ErrorResponse`를 쓴다. MVC의 `ResponseEntityExceptionHandler`를 상속하면 잘못된 요청 본문과 검증 실패 등 표준 예외의 응답을 조정할 수 있다. 아래 흐름은 MVC 기준이다. WebFlux는 패키지와 처리 대상 예외가 다른 동명의 클래스를 사용한다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: MVC 예외를 처리할 핸들러를 고르는 순서
    accDescr: 먼저 컨트롤러의 로컬 핸들러를 찾고, 없으면 적용되는 Advice를 순서대로 검사한다. 어느 쪽도 처리하지 못한 예외는 다음 리졸버를 거쳐 컨테이너 오류 경로까지 갈 수 있다.
    A["MVC 처리 중 예외"] --> B["① 로컬 @ExceptionHandler"]
    B -->|매칭 없음| C["② 적용되는 Advice<br/>우선순위 순으로 첫 매칭 탐색"]
    C -->|매칭 없음| D["③ 상태 코드·표준 예외 리졸버"]
    D -->|미해결| E["컨테이너 오류 경로"]
```

기본 MVC 리졸버 체인에서 ①·②는 `ExceptionHandlerExceptionResolver`가 맡는다. 예외 타입과 응답 미디어 타입이 맞는 핸들러가 있으면 그 자리에서 처리하고, 본문은 메시지 컨버터가 쓴다. 둘 다 없으면 ③에서 `ResponseStatusExceptionResolver`와 `DefaultHandlerExceptionResolver`를 차례로 시도한다.

아래 예외 두 개는 주문 API가 정의한 업무 예외다. 조회한 주문이 없으면 404와 서비스의 오류 코드를 만들고, 입력을 거부하면 400을 반환한다.

```java
@RestControllerAdvice
class GlobalExceptionHandler extends ResponseEntityExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail handleNotFound() {
        var problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND, "요청한 리소스를 찾을 수 없습니다.");
        problem.setTitle("리소스를 찾을 수 없음");
        problem.setProperty("errorCode", "ENTITY_NOT_FOUND");
        return problem;
    }

    @ExceptionHandler(InvalidOrderRequestException.class)
    ProblemDetail handleInvalidRequest() {
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST, "요청 값이 올바르지 않습니다.");
    }
}
```

예외 타입을 애노테이션에 적었으므로 이 예에서는 메서드 인자로 예외를 받지 않아도 된다. 입력 검증처럼 표준 MVC 예외는 상위 클래스가 처리한다. 표준 검증 응답을 바꿀 때는 `handleMethodArgumentNotValid()`를 재정의한다.

`GET /orders/42`에서 첫 예외를 발생시키고 클라이언트가 `application/problem+json`을 요청하게 했다. Framework 7.1.0의 MockMvc 응답은 HTTP 404였고 본문에 다음 필드가 있었다.

```json
{
  "status": 404,
  "title": "리소스를 찾을 수 없음",
  "detail": "요청한 리소스를 찾을 수 없습니다.",
  "errorCode": "ENTITY_NOT_FOUND"
}
```

같은 핸들러를 7.0.9에서 실행하면 `instance`가 `/orders/42`로 채워졌다. 7.1.0에서 이 필드까지 응답 계약으로 삼으려면 핸들러나 인터셉터가 직접 설정해야 한다.

Boot 4.1.1에서 `spring.mvc.problemdetails.enabled` 기본값은 false다. true이면 표준 MVC 예외를 처리하는 Problem Details 지원이 자동 구성된다. 직접 ResponseEntityExceptionHandler 기반 advice를 등록한 경우와 자동 구성의 중복·우선순위를 구분한다.

Framework 7.1 MVC에서는 `WebMvcConfigurer`의 `configureProblemDetails`에서 `renderUnhandledExceptions(true)`를 설정해 `@ExceptionHandler`가 처리하지 않은 예외도 Problem Details로 렌더링할 수 있다. 표준 예외의 상태는 보존하고, 일반 미처리 예외는 내부 메시지를 담지 않은 500으로 렌더링한다. HTML을 선호하는 클라이언트를 위해서는 오류 뷰를 별도로 구성할 수 있다.

## 실무 관점
- **검증 실패의 상태 코드 보존**: `HandlerMethodValidationException`의 입력 오류는 400, 반환값 오류는 500이다. `ResponseEntityExceptionHandler`를 확장할 때 전달받은 상태 코드를 보존한다. `ConstraintViolationException`도 서비스 내부 불변식·반환값 검증에서 발생할 수 있으므로 타입만 보고 모두 400으로 바꾸지 않는다.
- **오류 응답의 콘텐츠 협상(Content Negotiation)**: Framework 6.2부터 `@ExceptionHandler(produces = ...)`로 같은 예외의 JSON 응답과 HTML 오류 뷰를 따로 매핑할 수 있다. 클라이언트의 `Accept` 헤더에 맞는 핸들러를 찾으므로 Java 예외 타입만 같으면 같은 응답이 나온다고 가정할 수 없다. API가 `application/problem+json`을 계약으로 쓰면 테스트에서 `Accept`와 실제 `Content-Type`도 확인한다.
- **표준 응답 헤더 보존**: 에러 본문을 바꿀 때 전달받은 `HttpHeaders`도 유지한다. 예를 들어 지원 메서드가 알려진 405 응답의 `Allow`를 버리면 클라이언트가 허용 메서드를 알 수 없다. Framework 7.0.9의 `ResponseEntityExceptionHandler`는 표준 예외의 헤더·상태를 함께 전달하므로 `handleExceptionInternal`이나 `createResponseEntity`를 재정의할 때 본문만 새로 만들고 이 정보를 보존한다.
- **응답 포맷 표준화**: 팀 전체 API가 동일한 에러 응답 스키마(코드, 메시지, 타임스탬프, 필드별 검증 오류 목록 등)를 쓰도록 `@RestControllerAdvice` 하나에 모으는 것이 일반적이다. `ProblemDetail`의 `setProperty()`로 표준 필드 외 커스텀 필드(에러 코드, traceId 등)를 추가할 수 있다.
- **오류 발생 건의 식별자** — RFC 9457의 선택 필드 `instance`는 개별 오류 발생 건을 가리키는 URI 참조다. 요청 경로 또는 별도 식별자를 계약으로 쓰는 서비스는 `setInstance(URI)`나 `ErrorResponse.Interceptor`에서 그 값을 설정할 수 있다.
- **예외 계층 설계** — 도메인 예외에 공통 상위 타입 `BusinessException`과 업무 오류 코드를 둔다. 예외 처리기는 `@ExceptionHandler`의 대상에 `BusinessException.class`를 지정하고 오류 코드별 상태와 메시지를 응답으로 만든다.
- **로깅과 알림 분리**: 예상 가능한 입력 오류마다 스택 트레이스를 남기면 노이즈가 커진다. 오류 종류·빈도·사용자 영향을 기준으로 로그 수준과 알림을 정한다. 401/403 급증도 공격이나 인증 장애일 수 있고, 모든 5xx 한 건을 즉시 호출 알림으로 보낼 필요도 없다. HTTP 상태만으로 귀책과 알림 정책을 결정하지 않는다.
- **처리 경계**: DispatcherServlet 밖 Filter의 예외는 기본적으로 ControllerAdvice 대상이 아니다. 반면 핸들러에 연결된 Interceptor의 preHandle/postHandle 예외는 MVC 리졸버 경로로 처리될 수 있다. 핸들러를 아직 찾지 못한 오류와 afterCompletion 내부 오류는 같은 경로로 보장하지 않는다. 보안 인증 실패는 해당 EntryPoint/FailureHandler로 처리한다.
- **스트리밍 도중의 예외** — HTTP 상태와 본문 일부를 이미 보냈다면 `@ExceptionHandler`가 이를 새로운 500 응답으로 교체할 수 없다. 파일처럼 하나의 응답을 완성해야 하는 클라이언트는 전송 중단을 실패로 처리한다. 여러 메시지를 보내는 스트림에서 업무 오류까지 알리려면 그 프로토콜에 오류 메시지를 정의한다. [[HTTP 호출 타임아웃과 재시도 예산#200을 받은 뒤 다운로드가 시간 초과로 끝나는 경우|200 이후 본문이 끝나는 세 경로]]
- **민감 정보 노출 방지**: 내부 예외 메시지·SQL·클래스명은 로그와 외부 응답에서 구분한다. catch-all에서 ex.getMessage()를 그대로 노출하지 않는다. 예상하지 못한 예외까지 404/400으로 매핑하면 서버 결함을 숨기므로 예제처럼 요청 리소스 부재·입력 오류를 나타내는 업무 예외를 구분한다. 일반 `IllegalArgumentException`이나 JPA의 `EntityNotFoundException` 전체를 각각 400·404로 매핑하지 않는다.

### 요청과 응답의 미디어 타입

주문 생성 메서드는 JSON을 받아 JSON을 반환한다(`consumes`와 `produces`가 모두 `application/json`). 같은 경로에 같은 `POST`를 보내고 헤더만 바꿨다. Spring MVC 7.0.9·7.1.0에서 다음과 같이 동작한다.

| 요청 본문 | 원하는 응답 | 상태 |
|---|---|---|
| 일반 텍스트 | HTML | 415 |
| JSON | HTML | 406 |
| JSON | JSON | 200 |

요청 본문은 `Content-Type`, 원하는 응답은 `Accept`로 지정했다. 표의 값은 각각 `text/plain`, `text/html`, `application/json`을 뜻한다. 첫 행에서는 본문을 읽을 타입부터 맞지 않는다. 둘째 행에서는 요청 타입이 맞아 반환할 표현을 검사하는 단계까지 간다. 셋째 행에서야 컨트롤러가 실행된다.

415·406 모두 위 메서드는 실행되지 않는다. 오류 자체의 표현도 따로 결정한다. Jackson JSON 컨버터와 `ResponseEntityExceptionHandler`를 쓰면 호환되는 오류 응답 타입이 없을 때 `application/problem+json`으로 `ProblemDetail`을 반환할 수 있다.

RFC 9110에서 품질값 `q=0`은 그 타입을 허용하지 않는다는 뜻이다. 두 버전의 MVC에서는 `Accept: application/json;q=0, application/xml;q=1`에도 위 JSON 매핑이 선택되어 200이 될 수 있었다. 타입 목록과 우선순위를 엄격히 따르는 API라면 이 입력도 확인한다.

## 심화 Q&A

### Q. 같은 컨트롤러에 로컬 `@ExceptionHandler`가 있고 전역 `@ControllerAdvice`에도 같은 예외 타입 핸들러가 있으면 어느 것이 실행되는가?
A. `Accept`까지 맞는 로컬 핸들러가 먼저다. Framework 7.1.0 MockMvc에서 주문 조회가 같은 예외를 던지도록 두고, 로컬에는 `produces="text/plain"`, 전역에는 `produces="application/problem+json"`을 선언했다. `Accept: text/plain`은 로컬이 만든 평문 404를, `Accept: application/problem+json`은 전역이 만든 Problem Details 404를 받았다. 상태 코드만 검사하면 실제 어떤 핸들러가 선택됐는지 구별할 수 없다.

### Q. 바깥 예외(root)와 그 원인(cause)을 처리하는 핸들러가 모두 있으면 어느 것이 실행되는가?
A. 같은 Advice에서 같은 응답 미디어 타입을 비교하면 바깥 예외의 매핑을 먼저 찾는다. 일치하는 매핑이 없을 때 원인 체인을 탐색한다. 예를 들어 `OuterException`이 `InnerException`을 감싸면, 바깥 예외에 맞는 `RuntimeException` 핸들러가 정확한 `InnerException` 핸들러보다 앞설 수 있다.

Advice가 서로 다르면 높은 우선순위의 Advice가 먼저 검사된다. 높은 Advice에 예외와 수용할 미디어 타입에 모두 맞는 매핑이 있으면, 낮은 Advice의 바깥 예외 매핑이나 `Accept`에서 더 선호한 타입보다 먼저 선택될 수 있다.
### Q. `@ExceptionHandler` 메서드 안에서 또 다른 예외가 발생하면 어떻게 처리되는가?
A. MVC의 ExceptionHandlerExceptionResolver는 핸들러 호출 실패를 기록하고 보통 null을 반환해 원본 예외를 다음 리졸버가 처리하게 한다. 새 예외로 ControllerAdvice 탐색을 무한히 반복하지 않는다. 이후 리졸버가 원본을 처리할 수 있으며 끝까지 처리되지 않을 때 컨테이너 오류 경로로 간다. 이미 커밋된 응답이나 클라이언트 연결 종료는 별도 제약이 있다.
### Q. `ResponseEntityExceptionHandler`를 상속하지 않고 직접 모든 표준 예외를 `@ExceptionHandler`로 나열하면 어떤 단점이 있는가?
A. `ResponseEntityExceptionHandler`는 MVC 표준 예외의 HTTP 상태 매핑을 제공한다. 요청 본문 파싱·검증·미디어 타입 등에서 바꿀 응답만 오버라이드하면 프레임워크가 지원하는 나머지 기본 경로도 유지할 수 있다.
### Q. `@ControllerAdvice`의 `basePackages`나 `assignableTypes`를 지정하지 않으면 어떤 위험이 있는가?
A. 아무 제약도 지정하지 않은 `@ControllerAdvice`는 애플리케이션 컨텍스트 안의 모든 컨트롤러에 전역 적용된다. 멀티 모듈이나 여러 도메인 컨트롤러가 뒤섞인 큰 애플리케이션에서는, 특정 도메인 전용으로 만든 예외 처리 애드바이스가 의도치 않게 다른 도메인 컨트롤러의 예외까지 가로채 잘못된 에러 응답 포맷을 반환하는 문제가 생길 수 있다. 도메인별로 애드바이스를 분리해야 한다면 `assignableTypes`나 `basePackages`로 적용 범위를 명시적으로 제한하는 것이 안전하다.
### Q. WebFlux 환경에서 `@ExceptionHandler`는 리액티브 타입을 반환할 수 있는가?
A. 가능하다. WebFlux의 `@ExceptionHandler` 메서드는 `Mono<ResponseEntity<T>>`나 `Mono<ProblemDetail>`처럼 리액티브 반환 타입을 지원하며, 에러 응답을 만들기 위해 추가로 비동기 호출(예: 에러 로그를 외부 시스템에 남기는 호출)이 필요한 경우에 유용하다. 다만 이 비동기 처리 안에서 다시 블로킹 코드를 실행하면 [[Spring WebFlux와 리액티브 스트림]]에서 다루는 이벤트 루프 블로킹 문제가 예외 처리 경로에서도 그대로 재현된다는 점을 주의해야 한다.

## 관련 개념
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [Filter와 Interceptor](../Spring%20MVC/Filter와%20Interceptor.md)
- [Spring WebFlux와 리액티브 스트림](Spring%20WebFlux와%20리액티브%20스트림.md)
- [DispatcherServlet 요청 처리 흐름](../Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)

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
- [Spring MVC 7.1.0 응답 표현 선택 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodProcessor.java) — 호환 미디어 타입 계산과 ProblemDetail 대체 표현 선택.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes) — instance 자동 설정 삭제 및 미처리 MVC 예외의 Problem Details 렌더링.
- [ResponseEntityExceptionHandler 7.0.9](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.java) — 상태·헤더·본문을 최종 ResponseEntity로 전달.
- [Spring MVC 7.0.9 미지원 HTTP 메서드 예외](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-web/src/main/java/org/springframework/web/HttpRequestMethodNotSupportedException.java) — 지원 메서드가 있을 때 Allow 생성.
