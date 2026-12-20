---
category: "Spring/Spring MVC"
tags: ["spring", "spring-mvc", "dispatcherservlet", "handlermapping", "front-controller"]
aliases: ["Spring MVC", "디스패처 서블릿"]
updated: 2026-12-20
---

# DispatcherServlet 요청 처리 흐름

## 핵심 정의
디스패처 서블릿(`DispatcherServlet`)은 Spring MVC로 들어온 요청을 받아 처리할 코드에 넘겨주는 공통 진입점이다. 이를 프론트 컨트롤러(front controller)라고 한다.

주문 한 건을 조회할 때 `HandlerMapping`이 이 요청을 처리할 컨트롤러 메서드(핸들러)를 찾고 `HandlerAdapter`가 호출한다. 결과는 응답 본문으로 쓰거나, `ViewResolver`로 찾은 뷰(View)를 렌더링한다. 예외는 `HandlerExceptionResolver`가 처리한다.

클라이언트가 304를 받으면 주문 조회도 생략됐을까? [[#같은 304에서도 주문을 조회했는가?|조회 전과 반환값 처리 중 어느 때에 캐시를 검증했는지]]에 따라 달라진다.

서블릿 컨테이너(Servlet Container)는 `DispatcherServlet`을 `HttpServlet`로 실행한다. Spring Boot에서는 `DispatcherServletAutoConfiguration`이 이 서블릿을 등록하고 기본 경로 `/`에 매핑한다.

## 동작 원리 / 구조

동기 요청이 정상 처리되는 순서를 디스패처가 호출하는 구성 요소별로 살펴보자. 응답을 클라이언트에 전송하는 시점은 서블릿 응답 버퍼와 응답 래퍼에 따라 달라진다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 14
---
flowchart TD
    accTitle: 동기 MVC에서 응답 본문과 뷰 이름이 갈리는 위치
    accDescr: 디스패처가 핸들러를 찾고 preHandle을 통과하면 어댑터가 컨트롤러를 호출한다. 컨버터의 본문 쓰기는 postHandle 전에, 뷰 해석과 렌더링은 postHandle 뒤에 일어난다. 정상 처리의 마지막에는 afterCompletion을 호출한다.
    A["핸들러·인터셉터 조회<br/>→ preHandle() 통과"]
    A --> C["어댑터가 컨트롤러 호출"]
    C -->|본문| E["① 컨버터가 쓰기<br/>② postHandle()"]
    C -->|뷰 이름| F["① ModelAndView<br/>② postHandle()<br/>③ 뷰 해석·렌더링"]
    E --> H["afterCompletion()"]
    F --> H
```

예를 들어 `GET /catalog`를 처리하는 `@Controller` 메서드가 있다고 하자.

1. **핸들러 조회** — `RequestMappingHandlerMapping`이 경로와 HTTP 메서드 등을 확인한다. 선택한 메서드와 적용할 인터셉터 목록을 `HandlerExecutionChain`에 담는다.
2. **호출 여부 결정** — 등록 순서대로 `preHandle()`을 실행한다. 모두 `true`를 반환하면 디스패처가 `RequestMappingHandlerAdapter`를 선택한다.
3. **인자 준비와 호출** — 어댑터가 `HandlerMethodArgumentResolver`로 검색 조건 같은 인자를 준비하고 필요한 검증을 거쳐 컨트롤러를 호출한다. 반환값은 `HandlerMethodReturnValueHandler`가 처리한다.
4. **결과 처리** — `@ResponseBody`로 상품 목록을 반환하면 `HttpMessageConverter`가 본문을 쓴 뒤 `postHandle()`이 실행된다. 뷰 이름을 반환하면 `postHandle()` 뒤에 `ViewResolver`로 뷰를 찾아 렌더링한다.
5. **완료** — `preHandle()`이 `true`를 반환한 인터셉터들의 `afterCompletion()`을 역순으로 호출한다.

인자 준비나 컨트롤러 호출, 반환값 처리 중 예외가 나면 `postHandle()`을 건너뛰고 [[#Q. 컨트롤러 예외는 어떤 순서로 처리할까?|예외 리졸버 체인]]으로 넘어간다. 아래에서는 같은 검색 조건도 컨트롤러가 선언한 타입에 따라 어떻게 달라지는지 살펴본다.

### 태그 값 하나와 반복 파라미터의 바인딩

Framework 7.1.0의 MockMvc에서 상품 검색 `GET /catalog`에 `tag`를 보냈다. 컨트롤러는 `@RequestParam("tag")`의 대상 타입을 `List<String>`으로 선언했다.

| 쿼리 파라미터 | 컨트롤러가 받은 목록 |
|---|---|
| `tag=desk,wood` | `["desk", "wood"]` |
| `tag=desk&tag=wood` | `["desk", "wood"]` |
| `tag=desk%2Cwood` | `["desk", "wood"]` |
| `tag=desk%2Cwood`와 `tag=metal` | `["desk,wood", "metal"]` |

Spring MVC의 기본 변환은 파라미터 값 하나를 문자열로 받아 쉼표를 구분자로 처리한다. 이름이 같은 값이 여러 개면 배열의 각 값을 목록에 넣는다. URL에서 `%2C`로 보낸 쉼표도 변환 전에 디코딩된다.

쉼표가 태그 이름의 일부라면 각 파라미터 값을 그대로 읽는 계약을 정할 수 있다. `@RequestParam`에 파라미터 이름을 적지 않고 `MultiValueMap<String, String>`을 받았다. 이 맵에서 세 번째 요청의 `tag`를 읽으니 요소 하나인 `["desk,wood"]`가 나왔다. 목록 변환에 앞서 전송 URI를 읽는 단계는 [[RESTful API 설계 원칙#경로와 쿼리에서 +가 다르게 읽힐 때|같은 문자가 경로와 쿼리에서 달라지는 예]]를 참고한다.

같은 `GET /catalog`에서 단일 `String` 태그를 받도록 바꾸고 `@RequestParam`에 `defaultValue = "all"`을 지정했다. 기본 바인딩을 사용한 Spring MVC 7.1.0·Tomcat 11.0.27에서 세 요청은 모두 200이었고, 컨트롤러가 받은 문자열은 달랐다.

| 요청의 쿼리 | `tag` 값 | 길이 |
|---|---|---:|
| 없음 | `all` | 3 |
| `tag=` | `all` | 3 |
| `tag=%20` | 공백 한 자(`U+0020`) | 1 |

### 공백 한 글자를 숫자 인자로 받으면 어떻게 될까?

Spring MVC 7.1.1의 MockMvc에서 `GET /preview`가 아래 인자를 받아 숫자를 그대로 반환하도록 했다. 기본 변환기와 MVC 내장 메서드 검증을 사용했다.

```java
@RequestParam(name = "pageSize", defaultValue = "10") @Min(1) Integer pageSize
```

| `pageSize` 입력 | 최종 처리 | 응답 |
|---|---|---|
| 생략 또는 빈 값 | 기본값 10 | 200 |
| `%20` | 기본값 10 | 200 |
| `abc` | 정수 변환 실패 | 400 |
| `0` | 최솟값 검증 실패 | 400 |
| `1` | 입력값 1 | 200 |

공백 하나는 앞의 문자열 인자에는 그대로 남았지만, 이번 숫자 인자에서는 변환 후 값이 없어 기본값이 적용됐다. `abc`는 `MethodArgumentTypeMismatchException`, `0`은 `HandlerMethodValidationException`으로 처리됐다. 두 400 모두 인터셉터의 `preHandle()`은 실행됐지만 컨트롤러 본문과 `postHandle()`은 실행되지 않았다.

#### 같은 숫자 인자를 두 번 보내면?

같은 핸들러에 `pageSize`를 두 번 보내면 MVC는 두 문자열을 배열로 받은 뒤 단일 `Integer`로 변환한다. 기본 배열 변환기가 **먼저 시도하는 값은 첫 원소**다.

| `pageSize`를 보낸 순서 | 결과 |
|---|---|
| `1` 다음 `0` | 200 · `1` |
| `0` 다음 `1` | 400 · 최솟값 위반 |
| `abc` 다음 `1` | 400 · 변환 실패 |
| 빈 값 다음 `1` | 200 · 기본값 `10` |
| `%20` 다음 `1` | 400 · 변환 실패 |

첫 행은 `?pageSize=1&pageSize=0`이다. 하나의 값에 쉼표를 넣은 `?pageSize=1,0`은 정수로 변환할 수 없어 400이다.

마지막 두 행에서는 **빈 문자열과 공백 한 글자**가 갈린다.

- `?pageSize=&pageSize=1`은 첫 원소가 빈 문자열이다. 정수 변환 결과가 `null`이어서 기본값 10을 쓴다.
- `?pageSize=%20&pageSize=1`은 첫 원소가 공백이다. 첫 변환이 실패하면 기본 숫자 편집기가 배열을 쉼표로 합친 `" ,1"`을 받는다. 공백 하나만 들어왔을 때와 달리 빈 값으로 처리할 수 없다.

중복 자체를 거절해야 한다면 숫자로 바꾸기 전에 파라미터 값이 몇 개인지 확인한다.

## 실무 관점
- **입력 필드 제한** — `@InitBinder`에서 `name`만 허용해도 [[#허용 목록에서 뺀 색상이 객체에 들어간 이유|값을 넣는 단계]]에 따라 다른 항목이 채워질 수 있다.
- **500인데 완료 콜백의 예외가 비어 있을 때** — Framework 7.1.0 MockMvc에서 주문 생성 응답을 JSON으로 쓰다가 실패했다. 기본 예외 리졸버가 500으로 처리했고, 인터셉터는 `postHandle()` 없이 `afterCompletion()`에서 `ex = null`을 한 번 받았다. 같은 조건에서 [[Transactional 동작 원리#MVC가 응답 JSON을 만들기 전에 커밋하는 경우|응답이 실패한 뒤에도 남은 주문]]을 확인할 수 있다.
- **핸들러 조회 순서** — 여러 `HandlerMapping`이 등록되면 `Ordered` 순서에 따라 조회한다. [[#Q. 첫 번째 `HandlerMapping`이 요청을 거절하면 다음 매핑을 볼까?|앞선 매핑이 핸들러를 찾지 못한 경우와 405를 낸 경우]]를 구분한다.
- 요청 경로와 메서드가 맞아도 `Content-Type`이 `consumes`와 다르거나 `Accept`에 맞는 응답 타입이 없으면 컨트롤러에 들어가기 전 415·406이 될 수 있다. [[전역 예외 처리와 ControllerAdvice#요청과 응답의 미디어 타입|같은 주문 요청의 응답 비교]]에서 어떤 헤더를 바꿨는지 확인할 수 있다. 예외 처리기를 고를 때는 컨트롤러의 로컬 처리기와 여러 Advice의 우선순위도 구분한다.
- **인증과 로깅** — [[Filter와 Interceptor#Q. 인증을 MVC 인터셉터에만 맡기면 무엇을 놓칠까?|서블릿 단계의 인증 처리]]와 선택된 핸들러를 확인하는 인터셉터의 역할을 나눈다.
- **404의 원인** — Framework 6.1부터 `DispatcherServlet`은 핸들러가 없으면 기본적으로 `NoHandlerFoundException`을 던진다. 정적 리소스 핸들러를 찾았지만 파일이 없으면 `NoResourceFoundException`이다. 두 경우를 구분한 뒤 누락된 매핑이나 리소스를 확인한다.

### 허용 목록에서 뺀 색상이 객체에 들어간 이유

Spring MVC 7.1.1의 MockMvc로 프로필 미리보기를 요청했다. 폼과 JSON에 모두 `name=Kim`, `color=blue`에 해당하는 값을 보냈다. 컨트롤러에는 다음 설정을 넣었다.

```java
@InitBinder
void select(WebDataBinder binder) {
    binder.setAllowedFields("name");
}
```

폼은 `@ModelAttribute`로, JSON은 `@RequestBody`로 받았다. 일반 클래스는 기본 생성자와 두 프로퍼티의 setter를 갖는다. 레코드는 `record Choice(String name, String color) {}`로 선언했다.

| 입력과 대상 | 객체의 `color` | `color` 제외 기록 |
|---|---|---|
| 폼 → 일반 클래스 | `null` | 있음 |
| 폼 → 레코드 | `blue` | 있음 |
| JSON → 일반 클래스 | `blue` | 없음 |

세 요청 모두 `name`은 `Kim`이고 바인딩 오류는 0건이었다. 차이는 **객체에 값을 넣은 시점**이다.

- 폼에서는 MVC가 객체를 생성한 뒤 프로퍼티 바인딩을 시도한다. 이 두 번째 단계에서 `color`를 제외한다. 레코드는 이미 생성자로 색상을 받았다.
- JSON에서는 메시지 컨버터가 본문을 읽어 객체를 만든 뒤 MVC가 검증용 바인더를 만든다.

따라서 `BindingResult.getSuppressedFields()`는 프로퍼티 바인딩에서 제외한 필드를 알려 준다. 두 번째 행처럼 객체에 이미 그 값이 있을 수 있다. 요청 전용 DTO에는 수정할 항목만 두고 소유자·테넌트는 서버에서 결정한다. 값 검증과 사용자의 수정 권한 검사도 각각 필요하다.

### 같은 304에서도 주문을 조회했는가?

Framework 7.1.0의 MockMvc에서 `GET /orders/123`과 서버의 ETag `"v3"`를 고정하고 비교 시점만 바꿨다. 두 방식 모두 컨트롤러에 한 번 들어왔다.

| ETag를 검사한 위치 | 클라이언트 태그 `"v3"` | 클라이언트 태그 `"v2"` |
|---|---|---|
| 컨트롤러가 조회 전 검사 | 304, 주문 조회 0회 | 200, 주문 조회 1회 |
| MVC가 반환값 처리 중 검사 | 304, 주문 조회 1회 | 200, 주문 조회 1회 |

첫째 방식은 조회에 앞서 `WebRequest.checkNotModified`를 부르고 조건이 맞으면 `null`을 반환했다. 둘째 방식은 조회한 주문과 ETag를 `ResponseEntity`에 담은 뒤 MVC가 `If-None-Match`를 평가했다. 두 304 모두 HTTP 본문이 비었지만, 주문을 조회하는 일이 생략된 것은 첫째 방식이었다.

### 본문을 바꾸기 전에 선택되는 컨버터

Boot 4.2.0의 Spring MVC 7.1.0·Tomcat 11.0.27에서 `GET /orders/42`로 주문 상태 `FOUND`를 조회했다.

요청의 `Accept`와 컨트롤러의 `produces`를 `application/json`으로 맞추고, `shape`에 따라 DTO 또는 JSON 문자열을 반환했다. 두 경로의 `ResponseBodyAdvice`는 `beforeBodyWrite()`에서 원래 값을 `data`로 감싼 `new Envelope(body)`를 반환했다.

| `shape` 값 | 선택된 컨버터 | HTTP |
|---|---|---|
| `dto` | Jackson JSON | 200 |
| `string` | 문자열 | 500 |

첫 행에서는 응답의 `data.state`에 `FOUND`가 들어갔다.

문자열 경로는 `StringHttpMessageConverter`가 그 자리에서 `Envelope`를 쓰려다 `ClassCastException`이 났다. MVC는 `beforeBodyWrite()`를 호출하기 전에 컨버터를 고르고, 이후에도 같은 컨버터로 쓴다. 공통 응답 타입을 만들 때는 컨트롤러가 그 타입을 반환하게 하거나 `supports()`에서 선택된 컨버터가 새 타입을 쓸 수 있는 경로만 고른다.

### 주문 조회가 비동기로 완료될 때

`GET /orders/42`의 컨트롤러가 `Callable`을 반환한다. 같은 인터셉터가 두 디스패치에서 모두 `true`를 반환하고 주문 조회가 정상 완료되는 예다.

```mermaid
flowchart TD
    accTitle: 주문 조회 한 건의 초기 디스패치와 비동기 재디스패치
    accDescr: 초기 REQUEST에서 컨트롤러가 Callable을 반환한다. 요청 스레드의 비동기 시작 콜백과 작업 스레드의 조회 중 어느 쪽이 먼저 끝나도 ASYNC에서 preHandle을 다시 호출한다. MVC는 기존 결과를 응답으로 쓰고 postHandle과 afterCompletion을 호출한다.
    A["REQUEST · preHandle()"] --> B["컨트롤러가 Callable 반환"]
    B --> C["요청 스레드<br/>비동기 시작 콜백"]
    B --> D["작업 스레드<br/>주문 조회 완료"]
    C --> E["ASYNC · preHandle()"]
    D --> E
    E --> F["기존 결과를 응답 본문으로 작성"]
    F --> G["postHandle() → afterCompletion()"]
```

**비동기 시작 콜백이 먼저 실행된다는 보장은 없다.** MVC는 `Callable`을 실행기에 제출한 뒤 최초 요청 처리를 빠져나오면서 `AsyncHandlerInterceptor`의 `afterConcurrentHandlingStarted()`를 호출한다. 이미 작업 스레드가 조회를 끝냈을 수도 있다.

Framework 7.1.1과 Tomcat 11.0.30에서 실행기에 대기 조건을 넣어 두 순서를 만들었다.

| 실행기에서 정한 조건 | 먼저 | 다음 |
|---|---|---|
| 작업이 끝나야 제출 호출이 반환됨 | 조회 완료 | 시작 콜백 |
| 콜백이 호출돼야 작업을 시작함 | 시작 콜백 | 조회 완료 |

두 경우 모두 그 뒤에 `ASYNC`의 `preHandle()`이 실행됐고 클라이언트는 200과 본문 `42`를 받았다. 한 요청에서 `preHandle()`은 두 번, 컨트롤러 본문은 한 번 실행됐다. 요청 수를 `preHandle()`에서 기록한다면 `REQUEST`와 `ASYNC`를 구분한다. [[Micrometer와 분산 트레이싱 연동#주문 조회 한 건이 HTTP 타이머에 기록되는 시점|같은 요청의 HTTP 타이머]]는 두 디스패치를 하나의 완료로 센다.

두 디스패치에 같은 요청 ID가 찍혀도 `Callable`의 로그 문맥은 다를 수 있다. [[Filter와 Interceptor#Q. 비동기 요청에서 같은 필터가 두 번 실행될 수 있을까?|필터와 워커에서 읽은 요청 ID]]에서 대조한다.

### DeferredResult에 넘긴 오류 값에 따라 달라지는 처리

같은 `GET /orders/42`에서 주문을 찾지 못했다. Spring MVC 7.1.0·Tomcat 11.0.27에서 워커가 `setErrorResult(...)`로 넘긴 값만 바꿨다. 클라이언트는 두 호출 모두 HTTP 404와 `errorCode`가 `ENTITY_NOT_FOUND`인 동일한 본문을 받았다.

두 값은 `ASYNC` 재디스패치에서 다르게 처리됐다.

- `OrderNotFoundException`을 넘기면 MVC가 예외를 던지고 `@ExceptionHandler`가 응답을 만든다.
- 404를 지정한 `ResponseEntity`를 넘기면 MVC가 그 값을 응답으로 쓴다. `@ExceptionHandler`는 실행되지 않는다.

두 경우 모두 `setErrorResult(...)`는 값을 받아들여 `true`를 반환했고, 최종 재디스패치는 한 번이었다. `DeferredResult.onError`는 컨테이너의 비동기 오류를 받는 콜백이므로, 워커가 위 오류 값을 넘겼을 때는 두 경우 모두 호출되지 않았다.

### Servlet 비동기 응답의 타임아웃과 연결 종료

Spring MVC 7.1.0과 Tomcat 11.0.27에 직접 요청했다. 타임아웃 응답을 바꾸는 예외 처리기는 등록하지 않았다. 스트리밍 예제에서는 서버가 응답을 열어 둔 채 이벤트를 연이어 보내는 SSE(Server-Sent Events)를 사용했다. 첫 이벤트는 `data: READY`다.

| 서버와 클라이언트의 진행 | 관찰 결과 |
|---|---|
| `DeferredResult`가 첫 응답 전에 만료됨 | 서버는 `onTimeout`을 호출하고 클라이언트는 503을 받음 |
| `SseEmitter`가 첫 이벤트를 보낸 뒤 만료됨 | 서버는 `onTimeout`을 호출함. 클라이언트는 먼저 받은 200과 `READY`를 확인하고 스트림 종료를 관찰 |
| 클라이언트가 첫 이벤트를 받고 연결을 닫음 | 다음 SSE 주석 전송에서 I/O 오류 발생. `onError`와 `onCompletion` 호출 |

첫 두 경로의 차이는 **응답을 커밋한 시점**이다. SSE는 이미 200을 보냈으므로 만료된 뒤에 503으로 바꿀 수 없다.

세 번째 경로에서는 다음 쓰기에서 `AsyncRequestNotUsableException`이 발생했다. 전송이 드문 SSE는 주기적으로 주석을 보내 연결 종료를 감지할 수 있다. 전송 중 I/O 오류는 컨테이너가 MVC에 알린다. 구독 해제나 타이머 정지는 완료 콜백에 둔다.

응답이 프록시까지 쓰였는데 이벤트가 도착하지 않는 경우에는 [[HTTP 호출 타임아웃과 재시도 예산#서버가 쓴 시각과 클라이언트가 읽은 시각|구간별 전송 시각]]을 비교한다.

## 심화 Q&A

### Q. 두 번째 인터셉터가 `false`를 반환하면 어디까지 실행될까?
I1이 `true`, I2가 `false`를 반환하면 컨트롤러와 `postHandle()`을 건너뛴다. 완료 콜백은 I1에만 오므로 I2가 직접 확보한 자원은 반환 전에 정리한다. 응답도 I2가 정해야 한다. `false`만 반환했을 때와 상태를 지정했을 때의 차이는 [[Filter와 Interceptor#요청을 중단했는데 왜 200일까?|같은 요청의 200과 403]]에서 확인할 수 있다.

### Q. 컨트롤러 예외는 어떤 순서로 처리할까?
기본 MVC 구성은 먼저 `@ExceptionHandler`를 찾는다. 순서대로 예외 처리기(resolver)를 호출하다가 한 곳에서 예외를 처리하면 멈춘다.

1. `ExceptionHandlerExceptionResolver`가 컨트롤러나 `@ControllerAdvice`의 `@ExceptionHandler`를 찾는다.
2. `ResponseStatusExceptionResolver`가 `@ResponseStatus`가 붙은 예외 등을 처리한다.
3. `DefaultHandlerExceptionResolver`가 `TypeMismatchException` 같은 표준 MVC 예외를 HTTP 상태 코드로 변환한다.

어느 리졸버도 처리하지 못하면 예외가 서블릿 컨테이너로 전파된다.

### Q. 첫 번째 `HandlerMapping`이 요청을 거절하면 다음 매핑을 볼까?
`DispatcherServlet`은 앞선 `HandlerMapping`이 `null`을 반환하면 다음 매핑을 시도한다. 핸들러를 찾으면 그 매핑을 사용한다. 매핑이 도중에 예외를 던지면 뒤의 매핑을 조회하지 않고 예외 처리로 넘어간다.

예를 들어 `GET /orders/1` 컨트롤러를 먼저 조회하고, 뒤의 `SimpleUrlHandlerMapping`에는 `/orders/1`과 `/fallback-only`를 모두 등록한다. Framework 7.0.9·7.1.0에서 다음과 같이 처리됐다.

| 요청 | 첫 매핑 | 최종 처리 |
|---|---|---|
| `GET /orders/1` | 핸들러 반환 | 컨트롤러에서 200 |
| `POST /orders/1` | 메서드 불일치 예외 | 예외 처리기에서 405 |
| `GET /fallback-only` | `null` | 뒤의 매핑에서 200 |

두 번째 요청은 URL이 일치해도 POST를 허용하지 않아 `405 Method Not Allowed`와 `Allow: GET`을 반환했다. 뒤의 매핑을 사용한 경로는 앞에 등록된 URL이 없던 세 번째 요청뿐이다.

### Q. `postHandle()`은 언제 생략되고 언제 늦게 실행될까?
- **생략** — `preHandle()`에서 `false`를 반환하거나, 인자 바인딩·검증·컨트롤러·반환값 처리 중 예외가 발생하면 `postHandle()`이 실행되지 않는다. 리졸버가 예외를 해결하면 `afterCompletion()`의 `ex`는 `null`일 수 있다.
- **비동기 처리** — 첫 디스패치에서는 생략한다. 재디스패치하면 다시 `preHandle()`부터 실행하고 처리 성공 뒤에 `postHandle()`을 호출한다. 재디스패치 없이 끝난 요청은 MVC 인터셉터의 완료 콜백도 받지 못한다.
- **동기 REST 응답** — 정상 경로에서 `postHandle()`이 실행될 때는 본문을 이미 썼다. 본문을 쓰기 전에 바꾸려면 `ResponseBodyAdvice`를 사용한다. [[Filter와 Interceptor#응답 캐시에는 네 글자가 있는데 클라이언트에 안 보이는 경우|응답 래퍼를 쓰는 경우]]에는 본문 작성과 클라이언트 전송 사이에 필터의 복사 단계도 있다.

### Q. `DispatcherServlet`을 둘로 나누면 무엇을 공유할까?
`/api/*`와 `/admin/*`가 각각 자식 `WebApplicationContext`를 두면 핸들러 매핑과 예외 처리 방식을 다르게 구성할 수 있다. 두 자식이 같은 루트의 싱글톤 서비스를 주입받으면 그 인스턴스는 공유한다.

[[ApplicationContext#Q. 부모와 자식에 같은 타입의 빈이 있으면 어느 쪽을 쓸까?|부모와 자식의 빈 조회 범위]]를 확인한다. 두 서블릿에서 공통인 요청 로그는 양쪽 경로에 매핑한 필터에 둘 수 있다.

### Q. `DeferredResult`의 타임아웃과 완료는 어느 스레드에서 처리되는가?
작업 스레드는 `setResult()`로 결과를 정하고, 타임아웃 시에는 서블릿 컨테이너 스레드에서 `onTimeout`을 실행한다. 결과가 정해지면 MVC가 `ASYNC` 재디스패치를 요청한다. 최초 `REQUEST`가 비동기로 전환되는 시점에는 `afterConcurrentHandlingStarted`에서 요청 스레드의 `ThreadLocal`을 정리한다.

대체 결과가 없는 타임아웃은 `AsyncRequestTimeoutException`으로 기본 503 응답 경로를 탄다. 이미 결과가 정해졌거나 요청이 만료되면 뒤늦은 `setResult`는 `false`를 반환한다. 재디스패치를 처리하는 스레드에도 로그용 문맥(Mapped Diagnostic Context, MDC)이 필요하면 `ASYNC`에도 동작하는 필터 등에서 다시 설정한다. 작업이 끝나면 [[관측 가능성 3요소#신호가 하나로 모이는 흐름|다음 요청의 로그에 앞 요청의 ID가 남지 않게]] 이전 값을 복원한다.

`DeferredResult.onCompletion`은 컨테이너의 비동기 종료 통지를 받는 콜백이다. 재디스패치의 MVC `afterCompletion`과 시점이 다르고, 클라이언트 수신 완료와는 별개다. Boot의 기본 503 타임아웃 경로에서 내장 Tomcat 11.0.24·11.0.27은 해당 콜백을 두 번 호출할 수 있다. 완료 시 리소스 정리는 중복 호출에도 안전하게 구현한다.

작업 스레드가 [[Bean 스코프#비동기에서 같은 요청 스코프 빈을 읽는 위치|요청 빈을 조회할 수 있는지]]와 [[Bean 스코프#같은 요청 객체를 찾았다면 자원도 열려 있을까?|그 빈이 쓸 자원이 아직 열려 있는지]]는 각각 확인해야 한다.

## 관련 개념
- [Filter와 Interceptor](Filter와%20Interceptor.md) — `REQUEST`와 `ASYNC`에서 같은 요청 ID를 읽었다면 작업 스레드의 로그에도 그 값이 남는지 확인한다.
- [Bean Validation](Bean%20Validation.md)

## 참고 자료

Spring MVC 6.1–7.1에서 콜백과 어댑터 선택은 7.0.9·7.1.0, 인자 변환과 바인딩은 7.1.1을 기준으로 한다. 시간 초과 뒤 완료 통지는 Boot 4.1.1·4.2.0의 내장 Tomcat 11.0.24·11.0.27에서 비교했다.

### 핸들러 선택과 인터셉터 호출

- [DispatcherServlet 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/web/servlet/DispatcherServlet.html) — 처리 전략과 no-handler 예외.
- [DispatcherServlet 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java#L940-L985) · [WebAsyncManager 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/context/request/async/WebAsyncManager.java#L347-L364) — 인터셉터 통과, 어댑터 호출, 작업 제출과 비동기 시작 콜백의 위치.
- [DispatcherServlet 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java) — `preHandle` 이후 어댑터 선택과 동기·비동기 콜백.
- [DispatcherServlet 7.1.0 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java) — 중단 조건과 `getHandlerAdapter` 호출 순서.
- [RequestMappingInfoHandlerMapping 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/RequestMappingInfoHandlerMapping.java) — URL에 맞는 매핑을 찾았으나 HTTP 메서드가 일치하지 않을 때의 예외.
- [HandlerInterceptor 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html) — preHandle·postHandle·afterCompletion 호출 조건.

### 요청 인자와 본문 바인딩

- [RequestParamMethodArgumentResolver 7.1.0](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/web/method/annotation/RequestParamMethodArgumentResolver.java#L179-L186) — 값 하나는 문자열, 여러 값은 배열로 전달.
- [이름 기반 인자 기본값 — Spring 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/method/annotation/AbstractNamedValueMethodArgumentResolver.java#L107-L132) — 누락·빈 문자열과 타입 변환 후의 기본값 처리.
- [문자열 변환](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-core/src/main/java/org/springframework/core/convert/support/StringToCollectionConverter.java) · [배열 변환](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-core/src/main/java/org/springframework/core/convert/support/ArrayToCollectionConverter.java) — Spring 7.1.0의 컬렉션 바인딩.
- [ArrayToObjectConverter](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/core/convert/support/ArrayToObjectConverter.java) · [StringToNumberConverterFactory](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/core/convert/support/StringToNumberConverterFactory.java) — Framework 7.1.1에서 반복 파라미터의 첫 원소 선택과 빈 문자열의 숫자 변환.
- [TypeConverterDelegate](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-beans/src/main/java/org/springframework/beans/TypeConverterDelegate.java) · [CustomNumberEditor](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-beans/src/main/java/org/springframework/beans/propertyeditors/CustomNumberEditor.java) — Framework 7.1.1의 변환 실패 후 배열 처리와 공백 판정.
- [DataBinder 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/validation/DataBinder.java#L1461-L1468) · [ModelAttributeMethodProcessor](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/method/annotation/ModelAttributeMethodProcessor.java#L134-L154) — 객체 생성 후 프로퍼티 바인딩과 허용하지 않은 필드의 제외 기록.
- [MVC InitBinder](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-initbinder.html) — 요청 전용 모델과 허용 필드.
- [RequestResponseBodyMethodProcessor 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/RequestResponseBodyMethodProcessor.java#L141-L152) — 메시지 컨버터의 본문 읽기와 바인더 생성 순서.
- [MVC Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html) — 개별 인자 검증과 메서드 검증을 선택하는 조건과 예외 타입.

### 조건부 응답과 본문 변환

- [MVC HTTP 캐시 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc/mvc-caching.adoc) — 컨트롤러에서 먼저 검사하는 경로와 반환한 응답을 검사하는 경로.
- [ResponseBodyAdvice 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseBodyAdvice.java) — 컨버터 선택과 `beforeBodyWrite()` 호출 순서.

### 비동기 결과와 재디스패치

- [AsyncHandlerInterceptor 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/servlet/AsyncHandlerInterceptor.html) — 최초 비동기 요청·재디스패치의 콜백 순서와 타임아웃 경계.
- [RequestMappingHandlerAdapter 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/RequestMappingHandlerAdapter.java) — 재디스패치에서 이미 완료된 비동기 결과를 가져오는 경로.
- [DeferredResult 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/async/DeferredResult.java) — 타임아웃·완료 콜백과 결과를 한 번만 받을 수 있는 조건.
- [MVC 비동기 결과 처리 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ServletInvocableHandlerMethod.java) — 재디스패치에서 예외는 던지고 다른 값은 반환하는 경계.
- [Spring MVC 7.1.0 비동기 요청](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html#mvc-ann-async-disconnects) · [ResponseBodyEmitter 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseBodyEmitter.java) — 스트림을 쓰는 중 연결 종료를 감지하고 오류·완료 콜백을 처리하는 범위.

### 타임아웃과 컨테이너 완료 통지

- [Spring MVC 7.1.0 비동기 타임아웃 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/async/TimeoutDeferredResultProcessingInterceptor.java) — 대체 결과가 없을 때 예외로 재디스패치하는 503 경로.
- [AsyncContextImpl 11.0.27](https://raw.githubusercontent.com/apache/tomcat/11.0.27/java/org/apache/catalina/core/AsyncContextImpl.java) — 컨테이너 내부 재디스패치 뒤 완료 통지.
- [AsyncStateMachine 11.0.27](https://raw.githubusercontent.com/apache/tomcat/11.0.27/java/org/apache/coyote/AsyncStateMachine.java) — 연결 후처리의 비동기 완료 통지.
