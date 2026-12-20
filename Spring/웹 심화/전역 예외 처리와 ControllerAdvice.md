---
category: "Spring/웹 심화"
tags: ["spring", "spring-mvc", "controlleradvice", "exceptionhandler", "problemdetail"]
aliases: ["ExceptionHandler", "RestControllerAdvice"]
updated: 2026-12-20
---

# 전역 예외 처리와 ControllerAdvice

## 핵심 정의
`@ControllerAdvice`는 여러 Spring MVC 컨트롤러가 공유하는 예외 처리(`@ExceptionHandler`), 데이터 바인딩(`@InitBinder`), 모델 속성(`@ModelAttribute`)을 등록하는 애노테이션이다. 오류를 API 응답 본문으로 쓰려면 `@RestControllerAdvice`를 쓸 수 있다.

주문 조회 경로에 POST를 보내자 405가 왔다. [[#Q. 주문 컨트롤러로 범위를 좁히면 왜 405를 놓칠까?|주문 전용 처리기가 만든 오류 본문이 없다면]] MVC가 예외를 처리할 때 주문 컨트롤러를 이미 선택했는지 확인한다.

오류 본문을 RFC 9457 Problem Details 형식으로 표현할 때는 `ProblemDetail`과 `ErrorResponse`를 쓴다. MVC의 `ResponseEntityExceptionHandler`를 상속하면 잘못된 요청 본문과 검증 실패 등 표준 예외의 응답을 조정할 수 있다. 아래 흐름은 MVC 기준이다. WebFlux는 패키지와 처리 대상 예외가 다른 동명의 클래스를 사용한다.

## 동작 원리 / 구조

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
---
flowchart TD
    accTitle: 기본 MVC 리졸버와 예외 처리기 탐색 순서
    accDescr: 첫 리졸버는 예외와 응답 미디어 타입에 맞는 로컬 처리기를 찾는다. 로컬 매칭이 없으면 적용되는 Advice를 우선순위대로 검사해 첫 매칭에서 처리한다. 미해결이면 상태 코드 리졸버와 표준 예외 리졸버를 차례로 시도한다. 기본 체인에서 끝까지 해결되지 않으면 예외가 컨테이너 오류 경로로 갈 수 있다.
    A["① 예외 처리기 리졸버<br/>로컬 @ExceptionHandler<br/>미매칭이면 적용 Advice<br/>우선순위대로 첫 매칭"]
    A -->|미해결| B["② 상태 코드 리졸버"]
    B -->|미해결| C["③ 표준 예외 리졸버"]
    C -->|미해결| D["컨테이너 오류 경로"]
```

① `ExceptionHandlerExceptionResolver`는 예외 타입과 응답 미디어 타입이 맞는 핸들러를 호출한다. 응답 본문은 메시지 컨버터가 쓴다. 미해결이면 ② `ResponseStatusExceptionResolver`와 ③ `DefaultHandlerExceptionResolver`를 차례로 시도한다.

### 주문을 찾지 못했을 때

`GET /orders/42`에 `Accept: application/problem+json`을 보내고, 주문을 찾지 못한 컨트롤러에서 `OrderNotFoundException`이 발생하는 경우를 본다. 아래 `handleNotFound()`는 이 주문에 대한 404 오류 본문을 만든다. 별도의 `handleInvalidRequest()`는 입력을 거부한 경우에 400을 반환한다.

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

Framework 7.1.0·7.1.1의 MockMvc에서 위 주문 42 조회는 HTTP 404와 `application/problem+json` 형식의 다음 본문을 반환했다.

```json
{
  "status": 404,
  "title": "리소스를 찾을 수 없음",
  "detail": "요청한 리소스를 찾을 수 없습니다.",
  "errorCode": "ENTITY_NOT_FOUND"
}
```

`type`은 오류의 종류, `instance`는 오류가 발생한 한 건을 가리킨다. 위 본문처럼 `type`이 빠지면 RFC 9457은 `about:blank`로 해석한다. 같은 핸들러를 Framework 7.0.9에서 실행하면 `instance`가 `/orders/42`로 채워졌지만 7.1에서는 자동으로 채워지지 않았다.

두 값을 구분하려면 `handleNotFound()`의 반환 직전에 다음처럼 설정할 수 있다. `r42`는 예시로 정한 이번 오류의 식별자다.

```java
problem.setType(URI.create(
        "https://api.example.com/problems/order-not-found"));
problem.setInstance(URI.create("/errors/r42"));
```

Framework 7.1.1에서 두 필드가 위 값으로 추가됐고 HTTP 상태와 `errorCode`는 그대로였다.

`Callable` 안에서 주문 42 조회가 실패하면 MVC는 `ASYNC` 재디스패치에서 예외를 처리한다. 이때도 응답은 `404`와 `ENTITY_NOT_FOUND`다. [[Micrometer와 분산 트레이싱 연동#주문 조회 한 건이 HTTP 타이머에 기록되는 시점|같은 404의 오류 태그 비교]]에서 Advice가 처리한 예외가 서버 메트릭에 언제 드러나는지 확인한다.

`DeferredResult`를 쓸 때는 [[DispatcherServlet 요청 처리 흐름#DeferredResult에 넘긴 오류 값에 따라 달라지는 처리|같은 404에서 예외 처리기가 실행된 경우]]를 비교한다.

### 405와 500을 누가 응답으로 바꿀까?

Boot 4.2.1과 Spring MVC 7.1.1에는 서로 다른 두 설정이 있다. 기본값은 둘 다 `false`다.

- **Boot**의 `spring.mvc.problemdetails.enabled=true`는 표준 MVC 예외를 처리할 Advice를 등록한다. 앞의 `GlobalExceptionHandler`처럼 `ResponseEntityExceptionHandler`를 상속한 빈이 있으면 자동 등록을 건너뛴다.
- **MVC**는 `WebMvcConfigurer`의 `configureProblemDetails`에서 `configurer.renderUnhandledExceptions(true)`를 호출하면 로컬·전역 처리기가 끝내 처리하지 못한 예외도 Problem Details로 응답한다. HTML을 선호하는 클라이언트용 오류 뷰도 구성할 수 있다.

직접 만든 Advice를 빼고 내장 Tomcat 11.0.30에 `Accept: */*`로 `/orders/42`를 요청했다. POST는 GET 전용 경로라 405가 된다. GET은 컨트롤러가 `IllegalStateException`을 던져 500이 된다.

| 켠 설정 | POST 405 | GET 500 |
|---|---|---|
| 없음 | `/error` | `/error` |
| Boot만 | Advice | `/error` |
| MVC만 | MVC | MVC |
| 둘 다 | Advice | MVC |

`/error`는 컨테이너가 오류를 다시 전달해 Boot의 기본 JSON 응답을 만든 경우다. Advice와 MVC는 첫 요청에서 `application/problem+json`으로 끝났다. 네 경우 모두 405의 `Allow: GET`은 유지됐다. MVC가 만든 500 본문에는 예외의 내부 메시지가 들어가지 않았다.

```json
{"status":500,"title":"Internal Server Error"}
```

## 실무 관점

### 예외 응답의 상태 코드와 헤더

- **검증 실패** — `HandlerMethodValidationException`의 입력 오류는 400, 반환값 오류는 500이다. `ResponseEntityExceptionHandler`를 확장할 때 전달받은 상태 코드를 보존한다. `ConstraintViolationException`도 서비스 내부 불변식·반환값 검증에서 발생할 수 있으므로 타입만 보고 모두 400으로 바꾸지 않는다.
- **허용 메서드** — 405 응답의 본문을 바꿀 때도 `Allow`를 보존한다. Framework 7.0.9의 `ResponseEntityExceptionHandler`는 표준 예외의 헤더와 상태를 함께 전달한다. `handleExceptionInternal`이나 `createResponseEntity`를 재정의할 때 받은 `HttpHeaders`를 그대로 전달한다.

### 오류 응답을 설계할 때

- **콘텐츠 협상(Content Negotiation)** — Framework 6.2부터 `@ExceptionHandler(produces = ...)`로 같은 예외의 JSON 응답과 HTML 오류 뷰를 따로 매핑할 수 있다. API가 `application/problem+json`을 약속한다면 테스트에서 요청의 `Accept`와 응답의 `Content-Type`을 함께 확인한다.
- **오류 본문** — 주문 예제의 `errorCode`처럼 클라이언트가 분기에 쓸 필드는 `ProblemDetail.setProperty()`로 추가한다. 사용자에게 보여 주는 `detail` 문구를 바꿔도 해당 코드는 유지할 수 있다.
- **오류 발생 건의 식별자** — 모든 처리기에서 같은 방식으로 `instance`를 정한다면 `ErrorResponse.Interceptor`에 모을 수 있다.
- **예외 계층 설계** — 도메인 예외에 공통 상위 타입 `BusinessException`과 업무 오류 코드를 둔다. 예외 처리기는 `@ExceptionHandler`의 대상에 `BusinessException.class`를 지정하고 오류 코드별 상태와 메시지를 응답으로 만든다.
- **로깅과 알림 분리** — 예상 가능한 입력 오류마다 스택 트레이스를 남기면 장애 징후를 찾기 어렵다. 상태 코드별 오류 빈도와 사용자 영향을 함께 보고 로그 수준과 알림 조건을 정한다.

### 오류 응답을 바꿀 수 있는 시점

- **컨트롤러 호출 전후** — `DispatcherServlet` 밖 필터의 예외는 기본적으로 Advice에 전달되지 않는다. 핸들러에 연결된 인터셉터의 `preHandle`·`postHandle` 예외는 MVC 리졸버가 처리할 수 있다. `afterCompletion` 내부의 오류는 이 경로가 보장되지 않는다. 필터가 컨트롤러 실행 전에 보내는 401·403의 헤더는 [[Security Filter Chain#주문 조회에서 Bearer 오류를 구별하기|Bearer 오류 응답]]에서 확인한다.
- **스트리밍 도중의 예외** — HTTP 상태와 본문 일부를 이미 보냈다면 `@ExceptionHandler`가 이를 새로운 500 응답으로 교체할 수 없다. 파일처럼 하나의 응답을 완성해야 하는 클라이언트는 전송 중단을 실패로 처리한다. 여러 메시지를 보내는 스트림에서 업무 오류까지 알리려면 그 프로토콜에 오류 메시지를 정의한다. [[HTTP 호출 타임아웃과 재시도 예산#200을 받은 뒤 다운로드가 시간 초과로 끝나는 경우|200 이후 본문이 끝나는 세 경로]]
- **오류 공개 범위** — 공통 처리기에서 `ex.getMessage()`를 그대로 보내면 내부 SQL이나 클래스명이 노출될 수 있다. 일반 `IllegalArgumentException`이나 JPA의 `EntityNotFoundException`을 모두 400·404로 바꾸면 서버 오류도 가려진다. 주문 예제처럼 요청과 연결되는 업무 예외에 상태와 공개할 문구를 지정한다.

### 요청과 응답의 미디어 타입

주문 생성 메서드의 `consumes`와 `produces`는 모두 `application/json`이다. `POST /orders`에 같은 본문 `{"quantity":1}`을 보내고, 본문을 설명하는 `Content-Type`과 원하는 응답을 지정하는 `Accept`만 바꿨다. 매핑 결과는 Spring MVC 7.0.9·7.1.0에서 같았다.

표의 JSON은 `application/json`, 일반 텍스트는 `text/plain`, HTML은 `text/html`이다.

| `Content-Type` | `Accept` | 상태 |
|---|---|---:|
| 일반 텍스트 | HTML | 415 |
| JSON | HTML | 406 |
| JSON | JSON | 200 |

첫 행은 `consumes`, 둘째 행은 `produces` 조건에서 탈락한다. 셋째 행에서 컨트롤러가 실행되어 JSON을 반환한다. 매핑을 통과한 뒤 압축 본문을 JSON으로 읽다가 실패한 경우는 [[HTTP 메서드와 상태 코드#JSON 요청의 미디어 타입과 압축 형식|미디어 타입이 같은 두 POST의 결과]]에서 비교한다.

오류 자체의 표현은 따로 결정한다. Jackson JSON 컨버터와 `ResponseEntityExceptionHandler`를 쓰면 호환되는 오류 응답 타입이 없을 때 `application/problem+json`으로 `ProblemDetail`을 반환할 수 있다.

같은 `Accept`에서 정상 처리, 업무 예외, 매핑 실패가 각각 어떤 본문 타입을 내는지는 [[에러 응답 표준화#Accept는 처리기 선택과 오류 형식에 모두 쓰인다|성공 응답과 Problem Details 표현 선택]]에서 비교한다.

RFC 9110에서 품질값 `q=0`은 그 타입을 허용하지 않는다는 뜻이다. 두 버전의 MVC에서는 `Accept: application/json;q=0, application/xml;q=1`에도 위 JSON 매핑이 선택되어 200이 될 수 있었다. 타입 목록과 우선순위를 엄격히 따르는 API라면 이 입력도 확인한다.

#### 더 구체적인 타입과 높은 가중치가 갈릴 때

같은 `GET /orders/42`에 `produces`가 각각 `application/json`, `text/plain`인 메서드를 두고 다음 `Accept` 헤더를 보냈다.

```http
Accept: text/plain;q=0.2
Accept: application/json;q=0.6
Accept: text/*;q=0.9
```

RFC 9110은 표현마다 가장 구체적인 범위의 가중치를 적용한다. 이 요청에서 `text/plain`은 `0.2`, JSON은 `0.6`이므로 클라이언트는 JSON을 더 선호한다.

Spring MVC 7.1.0·Tomcat 11.0.27에서는 가중치 `0.9`인 `text/*`가 매핑 비교에서 먼저 맞아 200 `text/plain`으로 `FOUND`를 반환했다. 마지막 헤더를 빼니 200 `application/json`으로 `{"state":"FOUND"}`를 반환했다.

## 심화 Q&A

### Q. 전역 처리기의 응답을 더 선호해도 로컬이 먼저일까?
클라이언트가 받아들일 수 있는 타입을 로컬 핸들러가 제공하면 로컬이 먼저다. 주문 조회의 같은 예외에 로컬은 `text/plain`, 전역은 `application/problem+json`을 `produces`로 선언했다. Framework 7.1.0의 MockMvc에서 평문만 요청하면 로컬, Problem Details만 요청하면 전역이 404로 응답했다.

7.1.1에서는 **두 타입을 모두 허용하면서 전역이 제공하는 타입을 더 선호**하도록 요청했다.

```http
Accept: application/problem+json, text/plain;q=0.1
```

응답은 여전히 **로컬의 404 평문**이었다. MVC는 로컬 처리기에서 허용할 타입을 모두 탐색한 뒤 일치하는 것이 없을 때만 전역으로 넘어간다. 상태 코드만 확인하면 어느 처리기가 응답했는지 놓친다.

### Q. 바깥 예외와 원인 중 어느 쪽의 처리기가 선택될까?
같은 Advice에서 같은 응답 미디어 타입을 비교하면 바깥 예외의 매핑을 먼저 찾는다. 일치하는 매핑이 없을 때 원인 체인을 탐색한다.

Advice가 서로 다르면 높은 우선순위의 Advice가 먼저 검사된다. 높은 Advice에 예외와 수용할 미디어 타입에 모두 맞는 매핑이 있으면, 낮은 Advice의 바깥 예외 매핑이나 `Accept`에서 더 선호한 타입보다 먼저 선택될 수 있다.

Framework 7.0.9·7.1.0 MockMvc에서 같은 `GET /orders/42`와 `Accept: text/plain`으로 `OuterException(InnerException)`을 발생시켰다. 바깥 예외에는 `RuntimeException` 매핑을, 원인에는 `InnerException` 매핑을 두었다. 두 처리기 모두 400 평문을 반환하며 배치만 바꿨다.

| 처리기 배치 | 응답 본문 |
|---|---|
| 한 Advice에 두 처리기 | `root` |
| 원인 `@Order(0)`, 바깥 `@Order(10)` | `cause` |

### Q. 예외 처리기가 실패하면 어떤 예외의 상태를 쓸까?
응답을 쓰기 전에 Advice가 실패하면 다음 리졸버가 **원본 예외**를 처리할 수 있다. 이때 원본에 지정한 404가 응답 상태로 쓰인다.

Framework 7.0.9·7.1.0의 MockMvc에서 주문 42의 조회가 `@ResponseStatus(NOT_FOUND)`를 붙인 `OrderNotFoundException`을 던지게 했다. 클라이언트는 `Accept: application/problem+json`을 보냈다. 이 예외를 받은 Advice가 본문을 만들거나 본문을 만들기 전에 `IllegalStateException`을 던지도록 바꿨다.

두 모의 응답 모두 404였다. 오류 코드 `ENTITY_NOT_FOUND`는 첫 번째 응답에만 들어갔다.

| Advice의 처리 | 본문 | 응답을 만든 경로 |
|---|---|---|
| `ProblemDetail` 반환 | 오류 코드 포함 | Advice |
| 본문 생성 전 예외 | 없음 | 원본 예외의 상태 매핑 |

둘째 행은 `ResponseStatusExceptionResolver`가 원본 예외에 지정된 404로 `sendError`를 호출했다. 새 `IllegalStateException`용 처리기는 등록돼 있었지만 호출되지 않았다. 빈 본문은 이 모의 응답에서 확인한 값이다.

같은 실패를 Boot 4.2.1 내장 Tomcat에서 `Accept: */*`로 요청하면 본문도 온다. [[#405와 500을 누가 응답으로 바꿀까?|MVC의 미처리 예외 설정]]을 끄면 `/error`가 404 JSON을 쓰고, 켜면 MVC가 원본 예외의 상태로 `{"status":404,"title":"Not Found"}`를 작성한다.

### Q. 표준 예외를 직접 나열하면 무엇을 관리해야 할까?
직접 처리하는 예외는 목록과 상태 코드·응답 헤더 매핑을 함께 관리해야 한다. [[#주문을 찾지 못했을 때|주문 예제]]처럼 업무 예외만 추가하면 기존 MVC 표준 예외는 상위 클래스가 계속 처리한다.

### Q. 주문 컨트롤러로 범위를 좁히면 왜 405를 놓칠까?
405는 MVC가 컨트롤러를 고르기 전에 발생할 수 있어 타입으로 범위를 좁힌 Advice가 적용되지 않는다. 범위를 풀면 다른 도메인의 예외도 처리할 수 있다.

Spring MVC 7.1.1의 MockMvc에서 `@GetMapping`만 선언한 `/orders/42`에 POST를 보냈다. 메서드 불일치 예외를 처리해 `method`를 본문에 쓰고 원본 상태와 헤더를 유지하는 Advice다. 두 요청 모두 컨트롤러 메서드를 선택하지 못해 `MvcResult.getHandler()`는 `null`이었다.

| Advice 적용 범위 | 상태와 `Allow` | 모의 응답 본문 |
|---|---|---|
| 제한 없음 | 405 · GET | `method` |
| 주문 컨트롤러 타입 | 405 · GET | 없음 |

둘째 행은 `assignableTypes`로 제한했다. 비교할 컨트롤러 타입이 없어 Advice를 건너뛰고 기본 리졸버가 405를 처리했다. 도메인별 처리기를 둔다면 매핑 실패에도 공통 응답이 필요한지 따로 확인한다.

여기서 `Allow: GET`만 보고 HEAD도 거부된다고 판단할 수는 없다. 같은 버전의 기본 MVC에서 `/orders/42`에 일반 OPTIONS를 보내자 `Allow: GET,HEAD,OPTIONS`가 왔다. [[MockMvc#HEAD 응답에 본문이 기록됐는데 실제로도 전송될까?|HEAD 요청도 GET 매핑을 실행]]해 200으로 응답했다.

### Q. WebFlux 예외 처리기도 `Mono`를 반환할 수 있나?
WebFlux의 `@ExceptionHandler`도 `Mono<ResponseEntity<T>>`나 `Mono<ProblemDetail>`을 반환할 수 있다. 오류 응답에 필요한 추가 데이터를 비동기로 읽는다면 반환할 `Mono`에 연결한다. 예외 처리 중에도 [[Spring WebFlux와 리액티브 스트림#실무 관점|이벤트 루프에서 블로킹 호출을 분리하는 원칙]]은 같다.

## 관련 개념
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [Filter와 Interceptor](../Spring%20MVC/Filter와%20Interceptor.md)
- [Spring WebFlux와 리액티브 스트림](Spring%20WebFlux와%20리액티브%20스트림.md)
- [DispatcherServlet 요청 처리 흐름](../Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md) — 요청에 맞는 메서드를 찾지 못한 경우와 컨트롤러 실행 중 예외가 난 경우에 어느 핸들러까지 선택됐는지 살펴본다.

## 참고 자료

예외 처리기 선택은 Spring MVC 7.0.9·7.1.0·7.1.1, Problem Details 응답은 Boot 4.2.1과 RFC 9457을 기준으로 한다.

### 예외 처리기 탐색과 호출

- [예외 처리기 탐색](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ExceptionHandlerExceptionResolver.java#L644-L682) · [HandlerTypePredicate](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/method/HandlerTypePredicate.java#L64-L88) — Framework 7.1.1에서 핸들러 타입이 없을 때 Advice 적용 범위 판정.
- MVC ExceptionHandler [7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/web/webmvc/mvc-controller/ann-exceptionhandler.adoc) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc/mvc-controller/ann-exceptionhandler.adoc) — root/cause 선택과 `produces`를 통한 오류 응답 협상.
- [ExceptionHandlerExceptionResolver 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ExceptionHandlerExceptionResolver.java) — 로컬 우선 및 정렬된 Advice별 미디어 타입 탐색.
- [ExceptionHandlerMethodResolver 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/method/annotation/ExceptionHandlerMethodResolver.java) — 같은 미디어 타입에서 바깥 예외의 타입을 먼저 검사하고 원인 체인을 재귀 탐색.
- [예외 처리기 호출 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ExceptionHandlerExceptionResolver.java) · [상태 매핑 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/annotation/ResponseStatusExceptionResolver.java) — Advice 실패 후 원본 예외의 상태를 쓰는 경로.

### 상태 코드와 응답 헤더

- [Spring MVC 7.1.1의 메서드 매핑](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/RequestMappingInfoHandlerMapping.java) — 메서드 불일치와 OPTIONS에서 허용 메서드를 구하는 과정.
- [HandlerMethodValidationException API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/method/annotation/HandlerMethodValidationException.html) — 입력·반환값 검증 실패의 HTTP 상태 차이.
- [ResponseEntityExceptionHandler 7.0.9](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.java) — 상태·헤더·본문을 최종 ResponseEntity로 전달.
- [Spring MVC 7.0.9 미지원 HTTP 메서드 예외](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-web/src/main/java/org/springframework/web/HttpRequestMethodNotSupportedException.java) — 지원 메서드가 있을 때 Allow 생성.

### Problem Details와 기본 오류 응답

- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) — §3.1의 `type`·`instance` 등 표준 필드와 §4.2.1의 `about:blank` 의미.
- [ProblemDetail 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/http/ProblemDetail.java) — `setType`·`setInstance`와 확장 속성 설정.
- [Boot 설정 속성](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) · [MVC 자동 구성 4.2.1](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-webmvc/src/main/java/org/springframework/boot/webmvc/autoconfigure/WebMvcAutoConfiguration.java#L681-L691) · [BasicErrorController](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-webmvc/src/main/java/org/springframework/boot/webmvc/autoconfigure/error/BasicErrorController.java#L86-L95) — 표준 예외 처리기의 등록 조건과 기본 오류 응답.
- [MVC 7.1.1 미처리 예외 설정](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ExceptionHandlerExceptionResolver.java#L271-L294) · [ProblemDetailExceptionHandler](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/method/annotation/ProblemDetailExceptionHandler.java#L32-L64) — 처리기 실패 후의 동작과 원본 예외의 상태 선택.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes) — instance 자동 설정 삭제 및 미처리 MVC 예외의 Problem Details 렌더링.

### 요청·응답 미디어 타입 선택

- [RFC 9110 §12.4.2·§12.5.1](https://www.rfc-editor.org/rfc/rfc9110.html) — `Accept`의 품질 값과 응답 협상.
- [RequestMappingInfoHandlerMapping 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/RequestMappingInfoHandlerMapping.java) — `consumes`와 `produces`가 불일치할 때 상태 선택.
- [Spring MVC 7.1.0 `produces` 조건 비교](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/condition/ProducesRequestCondition.java) — 정렬한 `Accept` 범위 순서로 매핑 비교.
- [Spring MVC 7.1.0 응답 표현 선택 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodProcessor.java) — 호환 미디어 타입 계산과 ProblemDetail 대체 표현 선택.
