---
category: "Spring/테스트 전략"
tags: ["spring", "mockmvc", "웹계층테스트", "spring-mvc", "슬라이스테스트"]
updated: 2026-12-20
---

# MockMvc

## 핵심 정의
MockMvc는 `spring-test`에서 Spring MVC에 모의 요청을 보내는 도구다. `DispatcherServlet`이 실제 MVC 흐름을 실행하므로 라우팅·바인딩·검증·예외 처리·직렬화 결과를 테스트에서 확인할 수 있다.

무엇을 확인할 수 있는지는 테스트에 등록한 컨트롤러·필터·변환기·예외 처리기 등에 달려 있다. 예를 들어 [[#HEAD 응답에 본문이 기록됐는데 실제로도 전송될까?|HEAD 응답에 기록된 두 바이트]]가 실제로 전송됐는지 확인하려면 서버 포트로 요청해 클라이언트가 받은 내용을 본다.

## 동작 원리 / 구조

### 요청 처리 흐름
```mermaid
---
config:
  flowchart:
    rankSpacing: 24
---
flowchart TD
    accTitle: 모의 요청이 MVC 응답으로 돌아오는 두 경로
    accDescr: MockMvc가 만든 요청이 등록한 필터와 DispatcherServlet을 거친다. 정상 반환은 메시지 컨버터가 쓰고, 처리 가능한 예외는 리졸버가 응답으로 바꾼다. 테스트는 이 모의 응답의 상태·헤더·본문을 검사한다.
    T["perform()으로<br/>모의 요청 생성"] -->|필터 통과| D["DispatcherServlet<br/>핸들러 조회"]
    D --> H["어댑터가 바인딩·검증<br/>컨트롤러 호출"]
    H -->|정상 반환| R["컨버터가<br/>본문 기록"]
    H -->|처리할 예외| E["예외 리졸버가<br/>오류 응답"]
    R --> V["상태·헤더·본문 검증"]
    E --> V
```

실제 MVC 구성 요소를 모의 Servlet API 위에서 실행하므로 네트워크 왕복이 없다. 필터도 테스트에 등록하면 실행되며, 직렬화 자체가 생략되는 것은 아니다. 실제 HTTP 방식보다 대체로 기동 비용이 작지만 전체 속도는 컨텍스트 구성과 외부 연동에 따라 달라진다.

### 두 가지 구성 방식

애플리케이션의 `UserController`가 생성자에서 `UserService`를 받는 예다. 직접 구성할 때는 테스트 메서드에 아래 코드를 넣고 준비한 `userService`로 컨트롤러를 만든다.

```java
MockMvc mockMvc = MockMvcBuilders
        .standaloneSetup(new UserController(userService))
        .build();
```

MVC 슬라이스에서는 아래 테스트 클래스에 `MockMvc`를 주입받는다. Boot 4.2.1에서 `spring-boot-starter-webmvc-test`를 테스트 의존성에 넣었다. `@WebMvcTest`는 Boot의 `org.springframework.boot.webmvc.test.autoconfigure`, `@MockitoBean`은 Framework의 `org.springframework.test.context.bean.override.mockito`에서 가져온다.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mockMvc;
    @MockitoBean UserService userService; // 협력 빈은 목으로 대체
}
```

| 구성 방법 | 검증 범위 |
|---|---|
| `standaloneSetup` | 직접 등록한 컨트롤러와 별도로 등록한 MVC 구성 요소 |
| `webAppContextSetup` | 제공한 웹 컨텍스트의 MVC 구성 |
| `@WebMvcTest` | 선택한 MVC 슬라이스의 설정 |

직접 구성에서는 앱의 인터셉터·컨버터·전역 예외 처리기를 필요한 만큼 등록한다. 슬라이스 밖의 설정이 필요하면 그 설정을 테스트에 포함한다.

[[API 버저닝 전략#앱이 Accept를 생략하면 어느 버전이 올까?|주문 42의 기본 응답 버전]] 예제에서 `Accept`를 생략했다. 웹 컨텍스트 구성은 v2로 200을 반환했고, `standaloneSetup`에 콘텐츠 협상 매니저만 지정한 구성은 v1 핸들러를 선택한 뒤 406을 반환했다. `andReturn()`으로 받은 `MvcResult`의 `getHandler()`로 핸들러 선택 여부를 확인할 수 있다.

### 같은 응답에서 필터 헤더가 빠지는 경우

Boot 4.2.0·Spring MVC 7.1.0에서 같은 사용자 조회 `GET /api/users/1`을 실행했다. MVC 인터셉터는 `X-Example-Mvc`를, 서블릿 필터 빈은 `X-Example-Filter`를 응답에 넣는다. 네 경로 모두 `200`과 `{"name":"kim"}`을 반환했다.

| 요청 경로 | MVC 헤더 | 필터 헤더 |
|---|---|---|
| `standaloneSetup` | 없음 | 없음 |
| `webAppContextSetup` | 있음 | 없음 |
| 웹 컨텍스트 + `addFilters(...)` | 있음 | 있음 |
| 내장 Tomcat 11.0.27로 HTTP 요청 | 있음 | 있음 |

`webAppContextSetup`은 웹 컨텍스트의 MVC 설정을 사용한다. 직접 구성할 때는 빌더에 추가한 서블릿 필터를 실행한다. Boot 4.2.0의 `@AutoConfigureMockMvc`로 구성하면 기본값 `addFilters=true`에 따라 컨텍스트에서 등록 대상인 필터를 모의 요청 체인에 넣는다.

### HEAD 응답에 본문이 기록됐는데 실제로도 전송될까?

Boot 4.2.1에서 `@GetMapping("/orders/42")`가 문자열 `ok`를 반환한다. 같은 웹 컨텍스트로 구성한 `webAppContextSetup`과 내장 Tomcat 11.0.30에 대한 HTTP/1.1 요청을 비교했다. 두 경로 모두 GET과 HEAD에서 컨트롤러를 한 번씩 호출했고 `Content-Length: 2`를 받았다.

| 요청 | MockMvc에 기록된 본문 | HTTP 클라이언트가 읽은 본문 |
|---|---|---|
| GET | `ok` | `ok` |
| HEAD | `ok` | 없음 |

이 구성에서 MockMvc는 응답에 쓰인 두 바이트를 보관했다. Tomcat은 HEAD 요청에서 본문을 보내지 않았다. [[HTTP Keep-Alive와 커넥션 풀링#본문이 없는 응답은 어디에서 끝나는가?|HEAD의 길이 헤더]]는 같은 GET에서 받을 바이트 수다. 실제 전송량을 검증하려면 서버 포트로 요청해 클라이언트가 받은 바이트를 센다.

### 같은 사용자 응답을 두 API로 검증하기
기본 API는 `perform(...).andExpect(...)`를 사용한다. Framework 6.2에 추가된 `MockMvcTester`는 AssertJ 기반 API를 제공한다. 요청 처리 중 resolver가 해결하지 못한 예외를 즉시 던지는 대신 `MvcTestResult`에 담아 검증할 수 있다는 차이가 있다. 검증(assertion) 실패 자체를 삼키거나 나중으로 미루는 기능은 아니다.

협력 서비스가 사용자 1번의 이름을 `kim`으로 반환하도록 준비한다. `GET /api/users/1`에 대해 `200`과 `{"name":"kim"}`을 검증한다. 테스트 클래스패스에 AssertJ와 JSONPath를 두고, 앞 절에서 준비한 같은 `mockMvc`를 사용하면 두 API가 같은 MVC 설정을 검증한다.

```java
// MockMvc
mockMvc.perform(get("/api/users/1"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.name").value("kim"));

// MockMvcTester (AssertJ)
MockMvcTester mockMvcTester = MockMvcTester.create(mockMvc);
assertThat(mockMvcTester.get().uri("/api/users/1"))
        .hasStatusOk()
        .bodyJson().extractingPath("$.name").isEqualTo("kim");
```

#### 같은 모의 서비스를 쓰는데 두 번째 테스트만 404라면

위 슬라이스에서 `UserService.find(1L)`이 사용자를 반환하면 컨트롤러는 200과 이름을, `null`이면 404를 돌려주도록 했다. 보안 필터 없이 같은 주소를 두 테스트 메서드에서 한 번씩 조회했다.

JUnit Jupiter 6.1.3의 `@TestInstance(PER_CLASS)`로 테스트 인스턴스를 공유했다. 두 메서드는 같은 컨텍스트와 같은 모의 서비스를 썼다. 아래 설정을 실행한 시점만 다르다.

```java
when(userService.find(1L)).thenReturn(new User("kim"));
```

| 설정 시점 | 첫 테스트 | 둘째 테스트 |
|---|---|---|
| `@BeforeAll`에서 한 번 | 200 | 404 |
| `@BeforeEach`에서 매번 | 200 | 200 |

Framework 7.1.1의 `@MockitoBean`은 기본적으로 각 테스트 메서드가 끝나면 모의 객체의 응답 설정과 호출 이력을 지운다. 첫 행의 둘째 테스트도 서비스까지 도달했지만 미리 지정한 응답이 없어 `null`을 받았다. 공통 응답은 `@BeforeEach`에서, 한 테스트에만 필요한 응답은 그 메서드에서 지정한다.

#### 응답에 필드가 하나 더 있어도 통과할까?

같은 응답에 `role`을 추가해 `{"name":"kim","role":"user"}`를 반환했다. Spring MVC 7.1.1과 JSONassert 1.5.3에서 위 `jsonPath` 검증은 그대로 통과했다. 전체 JSON을 넘겨도 비교 모드에 따라 결과가 달랐다.

```java
String expected = "{\"name\":\"kim\"}";
var result = mockMvc.perform(get("/api/users/1"));
result.andExpect(content().json(expected)); // 통과
result.andExpect(content().json(expected, JsonCompareMode.STRICT));
```

마지막 검증은 `Unexpected: role`로 실패했다. `name`만 필요하면 경로를 검사하고, 허용하지 않은 필드가 응답에 포함되는지도 보려면 `org.springframework.test.json.JsonCompareMode.STRICT`로 비교한다.

다른 필드의 추가는 허용하되 **`role` 키만 금지**한다면 `jsonPath("$.role").doesNotHaveJsonPath()`를 쓴다. 같은 응답에서 `role` 값을 `null`로 바꿔 두 검증을 비교했다.

```java
var withNull = mockMvc.perform(get("/api/users/1"));
var role = jsonPath("$.role");
withNull.andExpect(role.doesNotExist());        // 통과
withNull.andExpect(role.doesNotHaveJsonPath()); // 실패
```

첫 검증은 키가 없거나 값이 `null`이면 통과한다. 둘째 검증은 `"role":null`처럼 키 자체가 있으면 실패한다. `role`을 생략하면 둘 다 통과했다.

## 실무 관점
- `@WebMvcTest`는 선택된 MVC 구성에 집중하므로 일반 `@Service`/`@Repository`는 스캔하지 않는다. 협력 빈은 `@MockitoBean`으로 대체하거나 필요한 실제 빈을 `@Import`한다. `@MockitoBean`은 Framework 6.2부터 제공되며, Boot의 `@MockBean`은 3.4에서 deprecated되고 4.0에서 제거됐다.
- **응답 검증 범위** — [[#응답에 필드가 하나 더 있어도 통과할까?|추가 필드를 검출하는 테스트]]처럼 API 계약에 맞춰 비교 대상을 고른다.
- **멀티파트 파싱 경계** — MockMvc의 `multipart(...)`는 `MockMultipartHttpServletRequest`를 구성해 컨트롤러의 파일 처리를 검사한다. [[파일 업로드 처리#파일이 한 개면 파트도 한 개일까?|파일명 속성이 생략됐을 때의 파싱 결과]]와 크기 초과 처리는 `RANDOM_PORT`에서 실제 요청 바이트를 보내 확인한다. 프록시의 제한·경로 재작성은 배포 경로에서 따로 확인한다.
- 요청·응답 출력에는 `alwaysDo(print())`나 로그 핸들러를 사용할 수 있지만 매 요청 출력인지 실패 시 출력인지 설정을 구분한다. 토큰·개인정보가 테스트 로그에 남지 않도록 출력 대상을 관리한다.

### 보안 필터와 서비스 중 어디까지 실행됐을까?

필터를 제거하면 운영 환경의 요청 인가 경로도 빠진다. 필터를 켠 상태에서 먼저 익명 요청을 보낸다. 설정에 따라 401, 로그인 리다이렉트, 403을 받을 수 있다.

**로그인한 사용자도 403을 받는다면** 인증, CSRF 토큰, 권한을 하나씩 바꿔 본다. 예를 들어 CSRF 검사가 필요한 POST에서 `@WithMockUser`가 사용자 인증을 준비해도 토큰은 따로 필요하다. `with(csrf())`를 추가하고 [[Method Security와 CSRF 방어#같은 403이라도 서비스가 거부했을까?|컨트롤러에 도달하기 전과 서비스 호출 시점의 403]]을 구분한다.

**토큰 검증까지 확인하려면** Bearer 헤더를 보내고 리소스 서버 필터, 실제 `JwtDecoder`와 운영 권한 변환기를 사용한다. 디코더를 모의 객체로 교체하면 실제 서명·발급자·수신 대상 검증은 빠진다. [[Security Filter Chain#`jwt()`로 만든 테스트 요청은 어디까지 확인할까?|테스트용 인증을 직접 넣은 두 요청]]은 권한에 따라 403과 200을 받았지만 디코더 호출은 모두 0회였다.

## 심화 Q&A

### Q. 컨트롤러만 등록한 테스트에서 무엇이 빠질까?
직접 구성한 `standaloneSetup`에는 앱에서 등록한 전역 예외 처리기나 컨버터가 빠질 수 있다. 앱의 MVC 설정이 필요하면 웹 컨텍스트를 사용하고, `@WebMvcTest`에서는 필요한 설정이 슬라이스에 포함됐는지 확인한다.

[[#같은 응답에서 필터 헤더가 빠지는 경우|같은 응답에서 두 헤더를 검사한 예]]에서 웹 컨텍스트를 사용하자 MVC 인터셉터가 넣는 헤더는 나타났다. 직접 만든 빌더에서는 필터까지 추가해야 두 헤더가 모두 나타났다.

### Q. MockMvc에서 200인 주소가 배포 뒤 404가 된다면?
서버가 애플리케이션을 구분하는 컨텍스트 경로(context path)와 컨트롤러에 매핑한 경로를 나눠 본다. 사용자 조회는 `/api/users/1` 그대로 두고 Boot 4.2.1에서 `server.servlet.context-path=/shop`을 설정했다. 같은 웹 컨텍스트로 MockMvc와 내장 Tomcat 11.0.30을 비교했다.

| GET 경로 | 모의 요청 | 서버 |
|---|---:|---:|
| `/api/users/1` | 200 | 404 |
| `/shop/api/users/1` | 404 | 200 |

기본 모의 요청은 `/shop`을 매핑할 경로의 일부로 본다. 아래처럼 전체 주소 중 어디까지가 컨텍스트 경로인지 지정하면 모의 요청도 200이 된다. 두 경로에서 404가 난 요청은 모두 컨트롤러에 도달하지 않았다.

```java
mockMvc.perform(get("/shop/api/users/1").contextPath("/shop"))
       .andExpect(status().isOk());
```

실제 서버에서는 서블릿 매핑과 프록시의 경로 재작성도 확인한다. 앱의 [[Spring HATEOAS#회원의 주문 링크에 버전 헤더가 필요한 경우|API 버전 헤더]]처럼 핸들러 선택에 필요한 입력도 테스트에 포함한다.

### Q. `RestTestClient`는 항상 네트워크를 거칠까?
`RestTestClient`를 `bindToServer()`로 연결하면 실제 HTTP 요청을 보낸다. `bindToApplicationContext(...)`로 연결하면 MockMvc가 모의 서블릿 객체로 처리한다. 같은 MVC 애플리케이션에 WebTestClient를 모의 연결할 때는 `MockMvcWebTestClient`를 사용한다.

Boot 4.2는 `TestRestTemplate`을 deprecated 처리하고 `@AutoConfigureRestTestClient`를 전환 경로로 안내한다. 실제 포트나 서버 스레드의 트랜잭션을 검증하려면 서버를 실행하는 테스트 구성이 필요하다.

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
```

실제 서버에서 테스트가 준비한 주문이 404라면 [[Spring 테스트 트랜잭션과 커밋 검증#랜덤 포트의 서버가 준비 데이터를 읽는 조건|별도 HTTP 요청이 준비 행을 읽는지]] 확인한다.

### Q. MockMvc에서 쿠키만 보내면 세션도 이어질까?
기본 `standaloneSetup`에서 `cookie(...)`로 쿠키만 넣어도 직전 요청의 모의 세션이 복원되지는 않는다. 세션을 이어 쓰려면 해당 `MockHttpSession`을 다음 요청에 전달한다.

Framework 7.0.9·7.1.0·7.1.1에서 `POST /api/users/1/view`로 세션에 `viewedUserId=1`을 저장했다. 같은 경로의 `GET`은 `getSession(false)`로 기존 세션만 읽고, 값이 없으면 `none`을 반환한다. 두 GET에 세션 ID를 담은 동일한 테스트용 `JSESSIONID` 쿠키를 넣었다.

`getSession(false)`의 반환 타입은 `HttpSession`이고, 요청 빌더의 `.session(...)`은 `MockHttpSession`을 받는다. 테스트 메서드 안에서 첫 요청이 세션을 만들었는지와 그 타입을 함께 확인한다. `Cookie`는 `jakarta.servlet.http`, `MockHttpSession`은 `org.springframework.mock.web`에서 가져온다.

```java
var path = "/api/users/1/view";
var first = mockMvc.perform(post(path)).andReturn();
var session = first.getRequest().getSession(false);
if (!(session instanceof MockHttpSession saved)) {
    throw new AssertionError("세션이 생성되지 않았다");
}
var cookie = new Cookie("JSESSIONID", saved.getId());

mockMvc.perform(get(path).cookie(cookie))
    .andExpect(content().string("none"));
mockMvc.perform(get(path).cookie(cookie)
        .session(saved))
    .andExpect(content().string("1"));
```

| 다음 GET에 전달한 것 | 기존 세션 | `200` 본문 |
|---|---|---|
| 쿠키만 | 없음 | `none` |
| 쿠키와 `.session(saved)` | 같은 객체 | `1` |

두 번째 GET은 같은 세션을 받은 컨트롤러의 동작을 검증한다. 서버가 쿠키로 세션을 찾는 과정까지 확인하려면 실제 HTTP 요청을 보낸다.

### Q. 같은 404라도 예외를 거쳤는지 알 수 있을까?
`MockMvcTester`의 `.failure()`로 MVC가 처리한 예외까지 확인할 수 있다. Framework 7.1.0에서 같은 `GET /api/users/1`이 두 구성 모두 404를 반환했다.

1. 컨트롤러가 `ResponseEntity.notFound().build()`를 반환했다. HTTP 상태는 404지만 예외가 없어 `.doesNotHaveFailed()`가 통과했다.
2. 컨트롤러가 `MissingUser`를 던지고 `@ExceptionHandler`가 404를 반환했다. 이때는 `.failure().isInstanceOf(MissingUser.class)`가 통과했다.

응답 계약을 검사할 때는 상태를 검증하고, 특정 예외가 그 상태로 변환되는지도 계약이라면 예외 검증을 더한다.

### Q. 비동기 작업은 201을 돌려줬는데 왜 응답에 200이 보일까?
작업 결과를 MVC가 응답에 쓰기 전일 수 있다. Spring MVC 7.1.1에서 `POST /orders`가 `Callable<ResponseEntity<String>>`을 반환하게 했다. 작업 결과는 상태 201, 본문 `order 42`다.

| 관찰 시점 | 모의 응답 상태 | 응답 본문 |
|---|---:|---|
| 비동기 처리 시작 | 200 | 비어 있음 |
| 작업 결과를 읽은 직후 | 200 | 비어 있음 |
| 완료 디스패치 후 | 201 | `order 42` |

중간의 200은 모의 응답의 초기값이다. 테스트가 `asyncDispatch`로 같은 요청을 다시 MVC에 넘기면 그때 반환값을 응답에 쓴다. 컨트롤러 메서드 자체는 한 번만 실행됐다.

```java
MvcResult result = mockMvc.perform(post("/orders"))
    .andExpect(request().asyncStarted())
    .andReturn();

// 가운데 행의 작업 결과만 기다린다. 단위는 밀리초다.
var value = result.getAsyncResult(3000);

mockMvc.perform(asyncDispatch(result))
    .andExpect(status().isCreated())
    .andExpect(content().string("order 42"));
```

앞서 만든 `MockMvcTester`에서 최종 응답만 검사하려면 `mockMvcTester.post().uri("/orders").exchange()` 한 번으로 완료 디스패치까지 진행한다. `asyncExchange()`는 첫 처리 결과 `first`를 돌려준다. 시작 여부는 `assertThat(first).request().hasAsyncStarted(true)`로 검사한다.

`asyncExchange()` 뒤 같은 주소에 다시 `post()` 요청을 만들어 `exchange()`를 호출하면 주문 생성 메서드가 총 두 번 실행된다. DB에 쓴 값이 있다면 [[Spring 테스트 트랜잭션과 커밋 검증#MockMvc 비동기 쓰기와 테스트 롤백|테스트 롤백 뒤 남는 행]]도 확인한다.

### Q. 보호된 주문 API가 `@WebMvcTest`에서 200을 돌려준다면?
익명 호출도 200을 받았다면 해당 슬라이스에 운영 보안 체인이 들어왔는지 확인한다.

1. Boot 4.1.1의 MVC 테스트 스타터에는 보안 테스트 모듈이 포함되지 않는다. 자동 구성을 쓴다면 `spring-boot-security-test`가 클래스패스에 있는지 확인한다. 이를 가져오는 `spring-boot-starter-security-test`를 쓸 수 있다.
2. 앱의 커스텀 `SecurityFilterChain` 설정이 슬라이스에 포함됐는지 본다. 별도 설정 클래스에 있으면 필요에 따라 `@Import`한다.
3. 같은 경로로 익명과 허용된 사용자 요청을 각각 보낸다. API의 인증 진입점이 정한 거부 응답과 허용 응답을 모두 확인한다. [[Security Filter Chain]]

## 관련 개념
- [단위 테스트와 통합 테스트 경계](단위%20테스트와%20통합%20테스트%20경계.md)
- [TestContainers](TestContainers.md) — MockMvc에서 받은 HTTP 상태와 실제 DB의 제약·커밋 결과를 같은 테스트에서 확인할 때 참고한다.

## 참고 자료

Spring Framework 6.2–7.1과 Boot 3.4–4.2의 MVC 테스트를 다룬다. 보안 테스트 모듈은 Boot 4.1.1과 Security 7.1.1, HTTP 응답 비교는 내장 Tomcat 11.0.27·11.0.30 기준이다.

### MockMvc 구성과 필터 등록

- [MockMvc overview](https://docs.spring.io/spring-framework/reference/testing/mockmvc/overview.html) — 모의 서블릿 기반 MVC 검증.
- [StandaloneMockMvcBuilder 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/setup/StandaloneMockMvcBuilder.java#L376-L461) — 처리기 매핑을 만드는 시점과 어댑터에 협상 설정을 전달하는 경로.
- [MockMvc setup](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/setup.html) — standalone과 WebApplicationContext 구성.
- [MockMvc 필터 등록 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-test/src/main/java/org/springframework/test/web/servlet/setup/AbstractMockMvcBuilder.java) · [Boot 4.2.0 MockMvc 자동 구성](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-webmvc-test/src/main/java/org/springframework/boot/webmvc/test/autoconfigure/AutoConfigureMockMvc.java) — 직접 빌더의 필터 목록과 자동 구성의 `addFilters` 기본값.
- [Boot testing](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) — WebMvcTest 범위와 실제 서버 테스트.
- [Boot 4.2.1 WebMvcTest](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-webmvc-test/src/main/java/org/springframework/boot/webmvc/test/autoconfigure/WebMvcTest.java#L6-L10) · [Framework 7.1.1 MockitoBean](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/bean/override/mockito/MockitoBean.java#L186-L192)과 [초기화 리스너](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/bean/override/mockito/MockitoResetTestExecutionListener.java#L89-L115) — 테스트 모듈 경로와 테스트 메서드 종료 후 모의 객체 초기화.
- [Boot 4 migration](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — MockBean 제거와 테스트 모듈 변경.
- [Boot 4.1.1 Security MockMvc imports](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-security-test/src/main/resources/META-INF/spring/org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc.imports) — 보안 테스트 모듈의 자동 설정 등록.
- [Boot 4.1.1 Security test starter](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/starter/spring-boot-starter-security-test/build.gradle) — 보안 테스트 스타터의 모듈 의존성.

### 요청·응답과 본문 검증

- [MockMvc Performing Requests](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/requests.html) — Spring Framework 7.1의 컨텍스트 경로·서블릿 경로 설정과 모의 멀티파트 요청 구성.
- Framework 7.1.1 [세션 조회](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/mock/web/MockHttpServletRequest.java#L1304-L1309) · [세션 전달](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/request/AbstractMockHttpServletRequestBuilder.java#L629-L633) — 모의 요청에서 받은 세션의 선언 타입과 다음 요청에 전달할 타입.
- [MockMvc 요청 빌더 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-test/src/main/java/org/springframework/test/web/servlet/request/AbstractMockHttpServletRequestBuilder.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-test/src/main/java/org/springframework/test/web/servlet/request/AbstractMockHttpServletRequestBuilder.java) — 쿠키와 모의 세션을 요청에 별도로 설정한다.
- [Spring Security MockMvc CSRF](https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/csrf.html) — 7.2.1에서 요청에 유효한 토큰과 유효하지 않은 토큰을 넣는 방법.
- [Spring Security MockMvc OAuth 2.0 Testing](https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/oauth2.html) — `jwt()`가 만드는 테스트 인증과 `JwtDecoder`가 관여하는 요청을 구분.
- [Spring MVC의 HEAD 처리](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html#mvc-ann-requestmapping-head-options) · [Tomcat 11.0.30 HTTP/1.1 응답](https://github.com/apache/tomcat/blob/11.0.30/java/org/apache/coyote/http11/Http11Processor.java#L980-L985) — GET 매핑의 HEAD 처리와 본문 전송 생략.
- [JsonPathResultMatchers 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/result/JsonPathResultMatchers.java) — 한 필드를 가리키는 경로에서 `null`과 경로 부재를 구별하는 검증.
- [ContentResultMatchers 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/test/web/servlet/result/ContentResultMatchers.html) — `json()`의 기본 비교 모드와 명시적 `JsonCompareMode`.

### 비동기 디스패치와 테스트 클라이언트

- [MockMvcTester 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/assertj/MockMvcTester.java#L389-L405) · [비동기 시작 검증](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/web/servlet/assertj/AbstractHttpServletRequestAssert.java#L93-L98) — 자동 완료 디스패치와 요청 상태 검사.
- [Async requests](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/async-requests.html) — 수동 asyncDispatch.
- [MockMvcTester 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/test/web/servlet/assertj/MockMvcTester.html) · [Framework 7.1.0 예외 조회 구현](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-test/src/main/java/org/springframework/test/web/servlet/assertj/MvcTestResultAssert.java#L207-L213) — AssertJ 검증, 미해결·처리된 예외 조회 순서.
- [MockMvcWebTestClient](https://docs.spring.io/spring-framework/reference/testing/webtestclient.html) — MockMvc와 WebFlux 바인딩 구분.
- [RestTestClient](https://docs.spring.io/spring-framework/reference/testing/resttestclient.html) — MockMvc 바인딩과 실제 HTTP 연결.
- [Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes) — TestRestTemplate 사용 중단과 AutoConfigureRestTestClient.
