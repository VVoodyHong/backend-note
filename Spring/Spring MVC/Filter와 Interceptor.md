---
category: "Spring/Spring MVC"
tags: ["spring", "spring-mvc", "servlet-filter", "interceptor", "servlet"]
aliases: ["서블릿 필터", "인터셉터"]
updated: 2026-12-20
---

# Filter와 Interceptor

## 핵심 정의
필터(`Filter`)는 서블릿 컨테이너가 요청을 서블릿에 전달하기 전과 호출이 돌아온 뒤에 실행할 코드를 담는다. 한 번의 전달을 디스패치(dispatch)라고 한다. `chain.doFilter()` 앞뒤에서 현재 디스패치의 공통 처리를 할 수 있다. 서블릿 비동기 처리가 시작되면 체인이 반환된 뒤에도 응답은 열려 있을 수 있다.

인터셉터(`HandlerInterceptor`)는 Spring MVC가 요청을 처리할 핸들러를 선택한 다음에 동작한다. 컨트롤러를 비롯한 실제 핸들러 호출 전후에 개입하며, 선택된 핸들러를 확인할 수 있다. 예를 들어 인터셉터에서 [[#요청을 중단했는데 왜 200일까?|컨트롤러 호출을 막아도 200이 나갈 수 있다]]. 요청을 중단할 위치와 응답을 완성할 코드를 함께 정한다.

## 동작 원리 / 구조

두 필터가 체인을 넘기고 `preHandle()`이 허용한 동기 뷰 요청의 흐름이다. 마지막 필터부터 호출이 돌아온다.

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 24
---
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
| 예외 처리 | 필터 자체 예외는 MVC 밖 | `preHandle()` 통과 시 완료 콜백에서 미처리 예외 확인 |
| 비동기 지원 | 디스패치 유형과 리스너 설정 | 비동기 진입 전용 콜백 사용 |

서블릿 필터는 `web.xml`이나 `FilterRegistrationBean`으로 등록한다. MVC 인터셉터는 `WebMvcConfigurer`의 `addInterceptors()`에 추가한다. 두 확장 지점의 패키지도 다르다.

```java
import jakarta.servlet.Filter;
import org.springframework.web.servlet.HandlerInterceptor;
```

비동기 필터에서는 `asyncSupported`와 디스패치 유형을 확인하고, 완료 통지가 필요하면 `AsyncListener`를 사용한다. MVC의 비동기 진입 콜백은 `AsyncHandlerInterceptor`가 제공한다.

### 요청을 중단했는데 왜 200일까?

필터는 `chain.doFilter(request, response)`를 호출해야 다음 필터나 서블릿으로 넘어간다. 인터셉터는 `preHandle()`이 `false`를 반환하면 핸들러 호출을 중단한다. 이 반환값만으로 거절 상태 코드가 정해지지는 않는다.

같은 `GET /orders/42`를 Spring MVC 7.1.0의 MockMvc에서 두 번 보냈다. 응답에 앞서 쓴 내용이 없고, 두 경우 모두 인터셉터가 `false`를 반환했다.

| 상태를 지정했는가? | 컨트롤러 | HTTP 응답 |
|---|---:|---|
| 아니요 | 0회 | 200, 빈 본문 |
| 403으로 지정 | 0회 | 403, 빈 본문 |

두 번째 행은 `preHandle()` 안에서 `response.setStatus(403)`을 호출했다.

직접 요청을 중단하는 코드라면 클라이언트가 받을 상태와 본문도 그 자리에서 완성한다. 표처럼 상태를 지정하지 않으면 요청을 거절했는데도 성공으로 관측될 수 있다.

## 실무 관점

### 요청 본문을 기록하면 컨트롤러가 다시 읽을 수 있을까?

`ContentCachingRequestWrapper`는 입력 스트림에서 읽은 바이트를 보관한다. 캐시 복사본을 읽어도 입력 스트림은 처음 위치로 돌아가지 않는다.

Framework 7.0.9·7.1.0의 MockMvc에서 `POST /orders/42`로 `application/octet-stream` 본문 `ABCD`를 보냈다. 필터는 본문을 직접 읽지 않고 컨트롤러가 읽은 뒤에 `getContentAsByteArray()`로 복사본을 확인했다. 두 경우 모두 체인 진입 전 캐시는 비어 있었다.

| 캐시 한도 | 체인 반환 뒤 캐시 | 컨트롤러가 읽은 값 |
|---|---|---|
| 4바이트 | `ABCD` | `ABCD` |
| 2바이트 | `AB` | `ABCD` |

이 한도는 복사본에 적용된다. 같은 `ABCD`와 한도 4바이트로 Spring MVC 7.1.1에서 **누가 먼저 읽는지** 바꿨다.

- 필터가 스트림을 끝까지 읽고 넘기면 캐시에는 `ABCD`가 있지만 컨트롤러의 필수 `@RequestBody`는 본문을 읽지 못해 400이 됐다.
- 필터와 핸들러가 모두 본문을 읽지 않으면 요청이 끝나도 캐시는 0바이트였다.

스트림을 두 번 읽어야 한다면 크기를 제한한 재생용 래퍼가 필요하다. 인증 정보나 파일 본문은 그대로 로그에 남기지 않는다.

### 응답 캐시에는 네 글자가 있는데 클라이언트에 안 보이는 경우

`ContentCachingResponseWrapper`에 `ABCD`를 쓰고 `flushBuffer()`를 호출하면 래퍼에 4바이트, 원래 응답에 0바이트가 남는다. `copyBodyToResponse()`를 호출해야 원래 응답으로 4바이트가 넘어가고 캐시는 비워진다. 응답 내용을 검사할 때는 **복사 전에** 읽는다.

이 차이를 클라이언트에서 확인해 보자. Spring MVC 7.1.1과 Tomcat 11.0.30에서 `GET /orders/42`에 동기 컨트롤러가 본문 `ABCD`를 반환한다. 인터셉터는 `preHandle()`에서 `X-Stage` 헤더를 `before`로 설정하고 `postHandle()`에서 `after`로 바꾼다. 필터에서 래퍼 사용 여부와 본문 복사 여부만 바꿨다.

**세 응답 모두 200이었다.** 커밋 여부는 `postHandle()`에 들어와 `response.isCommitted()`로 확인했고, 헤더와 본문은 HTTP 클라이언트에서 읽었다.

| 필터 처리 | 커밋됨 | 헤더 | 본문 |
|---|---|---|---|
| 래퍼 없음 | 예 | `before` | `ABCD` |
| 래퍼 사용 후 복사 | 아니요 | `after` | `ABCD` |
| 래퍼 사용 후 복사 생략 | 아니요 | `after` | 비어 있음 |

래퍼가 없을 때는 본문 변환기가 쓴 응답이 이미 커밋되어 헤더 변경이 반영되지 않았다. 나머지 두 경우에는 본문이 아직 래퍼에 있어 헤더가 바뀌었다. 마지막 행에서는 필터 안에 4바이트가 남은 채 요청이 끝났다.

### 필터를 적용할 요청과 순서

- **스트리밍 경로 제외** — Spring MVC 7.1.0은 `SseEmitter`와 `StreamingResponseBody` 처리 시 `ShallowEtagHeaderFilter`의 캐시를 비활성화한다. 자체 필터가 만든 응답 래퍼도 대용량 다운로드·SSE(Server-Sent Events)의 전체 본문 캐시에서 제외한다. 버퍼를 쓰는 비동기 경로는 최종 완료와 오류 처리 시점에 누가 본문을 넘길지 정한다.
- **중첩 ERROR 디스패치** — 일부 서블릿 컨테이너는 `sendError` 뒤 같은 스레드의 REQUEST 체인 안에서 ERROR 디스패치를 시작하며, 기존 래퍼가 빠질 수 있다. Framework 7.1의 `OncePerRequestFilter`는 `doFilterNestedErrorDispatch` 훅을 제공한다. ERROR에도 적용하는 필터는 여기서 래퍼를 다시 씌울 수 있다. 실제 서버에서 오류 응답이 최종 본문까지 변환되는지 확인한다.
- **실행 순서** — 예를 들어 인증 필터가 파라미터를 읽기 전에 문자 인코딩이 설정되어야 한다. Boot에서는 `@Order`나 `FilterRegistrationBean.setOrder()`로 필터 순서를 지정한다. MVC 인터셉터는 `registry.addInterceptor(...).order(...)`로 지정한다.
- **예외 처리 연계** — 리졸버가 처리한 예외는 `afterCompletion()`의 예외 인자에 남지 않는다. [[DispatcherServlet 요청 처리 흐름#공백 한 글자를 숫자 인자로 받으면 어떻게 될까?|숫자 인자의 두 가지 400 응답]]은 모두 핸들러를 고른 뒤 컨트롤러를 호출하기 전에 결정됐다. 그때 어떤 예외가 났는지 알아야 한다면 리졸버에서 관찰한다.
- **적용 경로 제한** — 필터는 `FilterRegistrationBean`의 `addUrlPatterns()`로 서블릿 URL 패턴을 등록한다. MVC 인터셉터는 `addPathPatterns()`로 포함할 경로를, `excludePathPatterns()`로 제외할 경로를 지정한다. 정적 리소스와 상태 점검 경로가 실제 등록 범위에 드는지 확인한다.

## 심화 Q&A

### Q. 인증을 MVC 인터셉터에만 맡기면 무엇을 놓칠까?
MVC가 핸들러를 고르기 전에 끝나는 요청이나 경로가 다르게 매칭되는 요청은 인터셉터에서 확인하지 못할 수 있다. 인증·인가는 Spring Security의 필터 체인과 메서드 보안에서 처리한다. 인터셉터는 선택된 `HandlerMethod` 정보를 로그에 남길 때 유용하다. 정적 리소스·에러 요청도 구성에 따라 MVC를 통과하므로 리소스 종류만으로 실행 위치를 가정하지 않는다.

### Q. `doFilter()` 다음 줄은 언제 실행되지 않을까?
하위 체인에서 예외가 필터까지 전파되면 `chain.doFilter(...)` 다음 줄을 건너뛴다. 반대로 컨트롤러 예외를 MVC 리졸버가 오류 응답으로 변환해 반환하면 그 줄은 실행된다. 두 경우의 소요 시간을 모두 기록하려면 `try { chain.doFilter(request, response); } finally { ... }`에서 기록한다. 이미 응답이 커밋되었을 수 있고, 비동기 요청이면 이 디스패치가 끝나도 요청 전체는 계속될 수 있다.

### Q. 응답 본문을 바꾸려면 언제 개입해야 할까?
`@ResponseBody`·`ResponseEntity`의 반환값을 바꾸려면 메시지 컨버터가 쓰기 전에 [[DispatcherServlet 요청 처리 흐름#본문을 바꾸기 전에 선택되는 컨버터|ResponseBodyAdvice]]를 적용한다. `postHandle()`과 `afterCompletion()`은 본문을 작성한 뒤에 실행된다. 필터가 이미 작성된 본문을 바꿔야 한다면 [[#응답 캐시에는 네 글자가 있는데 클라이언트에 안 보이는 경우|래퍼에서 원래 응답으로 복사할 시점]]까지 관리한다.

### Q. 비동기 요청에서 같은 필터가 두 번 실행될 수 있을까?
필터가 최초 요청과 비동기 재디스패치에 모두 적용되면 한 요청에서 두 번 실행될 수 있다. 관련 서블릿과 필터에 `asyncSupported`를 켜고 필터 등록 범위에 `REQUEST`와 `ASYNC`를 넣어야 한다. `OncePerRequestFilter`는 비동기 디스패치를 건너뛸지도 직접 결정한다.

Framework 7.1.0에서 서블릿 컨테이너의 매핑을 통과했다고 가정하고 같은 모의 요청의 `REQUEST`와 `ASYNC`를 `OncePerRequestFilter`에 차례로 전달했다. `shouldNotFilterAsyncDispatch()`의 반환값만 바꿔 `doFilterInternal()`이 어느 디스패치에서 실행되는지 확인했다.

| 비동기 디스패치 제외 | 필터 실행 시점 |
|---|---|
| 기본값 `true` | `REQUEST`만 |
| `false`로 재정의 | `REQUEST`, `ASYNC` |

최초 `doFilter()`의 `finally`는 그 디스패치의 종료를 기록한다. 전체 비동기 요청의 완료는 `AsyncListener` 등의 콜백에서 따로 관찰한다. MVC 인터셉터의 실행 시점은 [[DispatcherServlet 요청 처리 흐름#주문 조회가 비동기로 완료될 때|주문 조회 한 건의 두 디스패치]]에서 확인한다.

같은 Spring 버전과 Tomcat 11.0.27에서 요청 ID를 `orders-42`로 정했다. 필터는 두 디스패치에서 같은 요청 속성을 읽어 직접 관리하는 `ThreadLocal` 로그 문맥에 넣었다. `Callable`은 별도 작업 스레드에서 실행했고 ID를 값으로 전달했다.

```text
REQUEST 필터 → 문맥에 orders-42
워커        → 전달받은 ID 사용
               필터의 문맥은 비어 있음
ASYNC 필터   → 문맥에 orders-42
```

필터의 로그 문맥은 각 디스패치에서 `finally`로 정리한다. 워커 로그에도 같은 ID가 필요하면 인자로 넘기거나 해당 실행기에 전파를 구성한다. 서버 접근 로그에서 요청 수를 셀 때는 최초 디스패치를, 최종 처리 시간을 잴 때는 비동기 완료를 기준으로 삼는다.

### Q. 두 번째 인터셉터가 예외를 던지면 누가 완료 통지를 받을까?
첫 인터셉터의 `preHandle()`이 `true`를 반환하고 두 번째 `preHandle()`에서 예외가 났다면 첫 인터셉터만 `afterCompletion()`을 받는다.

Spring MVC 7.0.9·7.1.0의 MockMvc에 리졸버를 하나만 등록했다. 같은 `GET /orders/42`를 두 번 보내고 리졸버의 동작만 바꿨다. 두 요청에서 첫 `preHandle()`은 `true`를 반환했고, 둘째는 같은 예외를 던졌다. 컨트롤러와 두 번째 `afterCompletion()`의 실행은 0회였다.

- **503 응답으로 처리** — 리졸버는 503을 설정하고 빈 `ModelAndView`를 반환했다. 첫 `afterCompletion()`은 `ex = null`을 받았다. 이어 `chain.doFilter()`가 정상 반환해 바깥 필터에서 503을 읽었다.
- **리졸버가 `null` 반환** — 첫 `afterCompletion()`은 원래 예외를 받았다. 그 뒤 바깥 필터에는 원래 예외를 원인으로 담은 `ServletException`이 전파됐다.

### Q. CORS를 필터에서 처리할 때와 MVC에서 처리할 때의 차이는?
`CorsFilter`는 MVC 핸들러를 찾기 전에 요청을 처리한다. 단, 필터·보안 체인의 경로와 디스패치 유형, `CorsConfigurationSource`의 경로가 모두 맞아야 한다. ASYNC나 ERROR 재디스패치에서는 `OncePerRequestFilter`가 건너뛸 수도 있다.

MVC 전역 설정인 `addCorsMappings()`는 `HandlerMapping`에서 적용된다. 인증이 앞에서 요청을 거절하면 MVC까지 도달하지 못하므로, Spring Security에서는 프리플라이트를 인증보다 먼저 처리하도록 CORS를 통합한다. 실제 서비스에서 정상 응답과 인증 실패 응답의 CORS 헤더를 각각 확인한다.

## 관련 개념
- [DispatcherServlet 요청 처리 흐름](DispatcherServlet%20요청%20처리%20흐름.md)
- [Security Filter Chain](../Spring%20Security/Security%20Filter%20Chain.md) — 필터가 요청을 끝내면 MVC에 도달하지 않는다. 공개 경로에서 401을 보낸 필터를 찾는 순서다.

## 참고 자료

Jakarta Servlet 기반 Spring MVC 7.0.9·7.1.0·7.1.1의 필터·인터셉터와 요청·응답 본문 캐시를 다룬다.

### 요청 중단과 콜백 실행 순서

- [HandlerInterceptor 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html) — 인가 계층 권고와 완료 예외.
- [HandlerExecutionChain 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java#L131-L167) — `preHandle`을 통과한 위치와 완료 콜백의 역순 실행.
- [MVC Interception](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping-interceptor.html) — postHandle 이전 응답 작성과 ResponseBodyAdvice 대안.
- [AsyncHandlerInterceptor 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/web/servlet/AsyncHandlerInterceptor.html) — 최초 요청이 비동기 처리로 넘어갈 때의 콜백과 재디스패치 시 호출 순서.
- [CorsFilter 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/filter/CorsFilter.html) — CORS 정책 처리와 필터 매핑 경계.
- [OncePerRequestFilter 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html) — 7.1.0의 ASYNC·ERROR 실행 조건과 같은 스레드에서 중첩된 ERROR의 래핑.

### 본문 캐시와 응답 커밋

- [요청 본문 캐시 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-web/src/main/java/org/springframework/web/util/ContentCachingRequestWrapper.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/util/ContentCachingRequestWrapper.java) — 읽힌 바이트의 복사, 캐시 한도와 기본 초과 처리.
- [Spring Framework 7.1.1 ContentCachingRequestWrapper](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/util/ContentCachingRequestWrapper.java) — 실제 읽은 바이트의 복사와 원래 입력 스트림에 대한 위임.
- [ContentCachingResponseWrapper 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/util/ContentCachingResponseWrapper.html) · [7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/util/ContentCachingResponseWrapper.java) — `flushBuffer`와 `copyBodyToResponse`의 본문 복사·캐시 초기화.
- [Tomcat 11.0.30 ResponseFacade](https://github.com/apache/tomcat/blob/11.0.30/java/org/apache/catalina/connector/ResponseFacade.java#L330-L336) — 응답이 이미 커밋된 뒤의 `setHeader()` 처리.
- [SSE 반환 처리기 (7.1.0)](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseBodyEmitterReturnValueHandler.java) · [본문 스트리밍 처리기 (7.1.0)](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/StreamingResponseBodyReturnValueHandler.java) — `ShallowEtagHeaderFilter`의 캐시를 비활성화하는 경계.
