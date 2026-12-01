---
category: "Spring/테스트 전략"
tags: ["spring", "mockmvc", "웹계층테스트", "spring-mvc", "슬라이스테스트"]
updated: 2026-12-01
---

# MockMvc

## 핵심 정의
MockMvc는 `spring-test`에서 Spring MVC에 모의 요청을 보내는 도구다. `DispatcherServlet`이 실제 MVC 흐름을 실행하므로 라우팅·바인딩·검증·예외 처리·직렬화 결과를 테스트에서 확인할 수 있다.

무엇을 확인할 수 있는지는 테스트에 등록한 컨트롤러·필터·변환기·예외 처리기 등에 달려 있다. 실제 포트에서 서버에 연결하거나 서블릿 컨테이너의 배포 설정까지 확인하려면 별도의 서버 테스트 경로를 사용한다.

## 동작 원리 / 구조

### 요청 처리 흐름
```mermaid
flowchart TD
    accTitle: 모의 요청이 MVC 응답으로 돌아오는 두 경로
    accDescr: MockMvc가 만든 요청이 등록한 필터와 DispatcherServlet을 거친다. 정상 반환은 메시지 컨버터가 쓰고, 처리 가능한 예외는 리졸버가 응답으로 바꾼다. 테스트는 이 모의 응답의 상태·헤더·본문을 검사한다.
    T["perform() 호출"] --> M["모의 서블릿 요청"]
    M -->|필터 통과| D["DispatcherServlet<br/>핸들러 조회"]
    D --> H["어댑터가 바인딩·검증<br/>컨트롤러 호출"]
    H -->|정상 반환| R["컨버터가<br/>본문 기록"]
    H -->|처리할 예외| E["예외 리졸버가<br/>오류 응답"]
    R --> V["상태·헤더·본문 검증"]
    E --> V
```

실제 MVC 구성 요소를 모의 Servlet API 위에서 실행하므로 네트워크 왕복이 없다. 필터도 테스트에 등록하면 실행되며, 직렬화 자체가 생략되는 것은 아니다. 실제 HTTP 방식보다 대체로 기동 비용이 작지만 전체 속도는 컨텍스트 구성과 외부 연동에 따라 달라진다.

### 두 가지 구성 방식

```java
// 1) standaloneSetup: 애플리케이션 설정을 로딩하지 않고 컨트롤러 직접 등록
mockMvc = MockMvcBuilders.standaloneSetup(new UserController(userService))
        .build();

// 2) @WebMvcTest: 선택된 MVC 슬라이스와 필요한 협력 빈으로 구성
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mockMvc;
    @MockitoBean UserService userService; // 협력 빈은 목으로 대체
}
```

| 구성 방법 | 확인할 수 있는 범위 |
|---|---|
| `standaloneSetup` | 컨트롤러를 직접 등록해 빠르고 세밀하게 검사한다. 별도로 등록하지 않은 인터셉터·컨버터·전역 예외 처리기는 빠질 수 있다. |
| `webAppContextSetup` | 제공한 웹 컨텍스트에 실제 포함된 MVC 구성 요소를 함께 검증한다. |
| `@WebMvcTest` | 선택된 MVC 슬라이스를 로딩한다. 슬라이스 밖의 애플리케이션 설정은 자동으로 포함되지 않는다. |

### 기본 검증 API vs AssertJ 기반 API
전통 API는 `perform(...).andExpect(...)`를 사용한다. Framework 6.2에 추가된 `MockMvcTester`는 AssertJ 기반 API를 제공한다. 요청 처리 중 resolver가 해결하지 못한 예외를 즉시 던지는 대신 `MvcTestResult`에 담아 검증할 수 있다는 차이가 있다. 검증(assertion) 실패 자체를 삼키거나 나중으로 미루는 기능은 아니다.

```java
// 전통 방식
mockMvc.perform(get("/api/users/1"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.name").value("kim"));

// MockMvcTester (AssertJ)
assertThat(mockMvcTester.get().uri("/api/users/1"))
        .hasStatusOk()
        .bodyJson().extractingPath("$.name").isEqualTo("kim");
```

## 실무 관점
- `@WebMvcTest`는 선택된 MVC 구성에 집중하므로 일반 `@Service`/`@Repository`는 스캔하지 않는다. 협력 빈은 `@MockitoBean`으로 대체하거나 필요한 실제 빈을 `@Import`한다. `@MockitoBean`은 Framework 6.2부터 제공되며, Boot의 `@MockBean`은 3.4에서 deprecated되고 4.0에서 제거됐다.
- `standaloneSetup`은 빠르지만 `@ControllerAdvice`, 커스텀 `HandlerMethodArgumentResolver`, 메시지 컨버터 설정이 자동으로 포함되지 않아, 실제 운영 환경과 다른 결과가 나올 수 있다. 전역 예외 처리나 공통 응답 포맷을 검증해야 한다면 `@WebMvcTest` 기반이 안전하다.
- **응답 검증 범위** — 하나의 `jsonPath`는 그 경로의 값만 확인한다. 필드 추가·삭제까지 공개 계약에 포함되면 전체 JSON 비교나 JSON 스키마 검증을 사용한다.
- **보안 검증**: 미인증 요청은 설정에 따라 401·로그인 리다이렉트·403이 될 수 있다. `@WithMockUser`만으로 unsafe 메서드의 CSRF 검증이 해결되지는 않으므로 `csrf()`와 인증·권한 조건을 각각 테스트한다. 필터를 제거해 모든 요청을 통과시키면 운영 인가 동작을 검증할 수 없다.
- **JWT 검증 경계** — Spring Security의 MockMvc `jwt()` 요청 후처리기는 테스트용 인증을 구성하므로 지정한 권한에 대한 인가 규칙을 검사할 수 있다. 실제 서명, 발급자, 수신 대상과 운영 권한 변환을 검증하려면 요청에 Bearer 헤더를 넣고 리소스 서버 필터와 실제 `JwtDecoder`를 사용한다. 디코더를 mock으로 대체하면 서명과 클레임 검증은 검사 범위에서 빠진다.
- **멀티파트 파싱 경계** — MockMvc의 `multipart(...)`는 `MockMultipartHttpServletRequest`를 구성하므로 컨테이너가 실제 요청 바이트를 파싱하는 과정은 거치지 않는다. 컨트롤러의 파일 처리와 실제 multipart 크기 초과·입력 파싱은 서로 다른 검증 항목이다. 실제 소켓과 서버 설정이 관여하는 경우 `RANDOM_PORT`에서 HTTP 요청을 보내고, 프록시의 제한·경로 재작성은 배포 경로에서 따로 확인한다.
- 요청·응답 출력에는 `alwaysDo(print())`나 로그 핸들러를 사용할 수 있지만 매 요청 출력인지 실패 시 출력인지 설정을 구분한다. 토큰·개인정보가 테스트 로그에 남지 않도록 출력 대상을 관리한다.

## 심화 Q&A

### Q. `standaloneSetup`과 `webAppContextSetup`(또는 `@WebMvcTest`) 중 어느 쪽이 "더 신뢰할 수 있는" 테스트인가?
A. 컨트롤러 자체의 동작을 좁게 검증하려면 `standaloneSetup`, 컨텍스트에 등록한 MVC 설정까지 검증하려면 `webAppContextSetup`을 쓴다. WebMvcTest도 슬라이스 필터 때문에 일부 Configuration과 빈을 제외하므로 필요한 advice·컨버터·보안 설정이 포함됐는지 확인한다. 전체 배선의 검증이 필요하면 실제 애플리케이션 컨텍스트 테스트를 보완한다.

### Q. MockMvc 테스트가 통과했는데 실제 배포 환경에서 404가 발생하는 경우는 왜 생기는가?
A. 대표적으로 컨텍스트 경로(context-path)나 서블릿 매핑 설정 차이, 혹은 `standaloneSetup`으로 인해 실제 라우팅 설정(예: 전역 prefix, API 버저닝 인터셉터)이 테스트에 반영되지 않았을 가능성이 크다. 또한 리버스 프록시나 게이트웨이 레벨의 경로 재작성(rewrite)은 MockMvc 범위 밖이므로, 이런 부분은 E2E 테스트나 실제 배포 환경 점검으로 커버해야 한다.

### Q. RestTestClient나 WebTestClient를 쓰면 실제 네트워크까지 검증하는가?
A. `RestTestClient`를 `bindToServer()`로 연결하면 실제 HTTP 요청을 보낸다. `bindToApplicationContext(...)`로 연결하면 MockMvc가 모의 서블릿 객체로 처리한다. 같은 MVC 애플리케이션에 WebTestClient를 모의 연결할 때는 `MockMvcWebTestClient`를 사용한다.

Boot 4.2는 `TestRestTemplate`을 deprecated 처리하고 `@AutoConfigureRestTestClient`를 전환 경로로 안내한다. 실제 포트나 서버 스레드의 트랜잭션을 검증하려면 서버를 실행하는 테스트 구성이 필요하다.

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
```

### Q. `MockMvcTester`(AssertJ 기반)가 기존 `perform().andExpect()` 방식보다 나은 이유는 구체적으로 무엇인가?
A. 미해결 요청 처리 예외를 `MvcTestResult`에 담아 `.failure()`로 검증할 수 있고, AssertJ 기반 상태·헤더·JSON 검증을 일관되게 작성할 수 있다. assertion이 실패하면 여전히 AssertionError로 테스트가 실패한다. 기존 andExpect 테스트를 일괄 변경할 필요 없이 팀이 사용하는 assertion 방식에 맞춰 선택한다.

### Q. 비동기 컨트롤러(`Callable`, `DeferredResult`, 코루틴 서스펜드 함수 등)를 MockMvc로 테스트할 때 주의점은?
A. 비동기 컨트롤러가 작업 뒤 201을 반환하는 예다. 첫 요청에서는 작업이 시작됐는지 검사하고, 그 결과로 두 번째 디스패치를 실행해 HTTP 상태를 확인한다.

```java
MvcResult result = mockMvc.perform(post("/orders"))
    .andExpect(request().asyncStarted())
    .andReturn();

mockMvc.perform(asyncDispatch(result))
    .andExpect(status().isCreated());
```

실제 컨테이너가 없는 MockMvc에서는 완료 디스패치를 테스트가 수행한다. 워커가 DB에 값을 썼다면 응답 검증과 별도로 테스트 종료 후 남은 행도 확인한다. [[Spring 테스트 트랜잭션과 커밋 검증#MockMvc 비동기 쓰기와 테스트 롤백|동기 요청과 Callable의 DB 결과]]

### Q. `@WebMvcTest`에서 시큐리티 설정을 완전히 재현하지 못하는 경우는 언제인가?
A. 보호된 주문 API를 익명으로 호출했는데 테스트에서 200이 나왔다면, 먼저 그 슬라이스에 운영 보안 체인이 들어왔는지 확인한다.

1. Boot 4.1.1의 MVC 테스트 스타터에는 보안 테스트 모듈이 포함되지 않는다. 자동 구성을 쓴다면 `spring-boot-security-test`가 클래스패스에 있는지 확인한다. 이를 가져오는 `spring-boot-starter-security-test`를 쓸 수 있다.
2. 앱의 커스텀 `SecurityFilterChain` 설정이 슬라이스에 포함됐는지 본다. 별도 설정 클래스에 있으면 필요에 따라 `@Import`한다.
3. 같은 경로로 익명과 허용된 사용자 요청을 각각 보낸다. API의 인증 진입점이 정한 거부 응답과 허용 응답을 모두 확인한다. [[Security Filter Chain]]

## 관련 개념
- [단위 테스트와 통합 테스트 경계](단위%20테스트와%20통합%20테스트%20경계.md)
- [TestContainers](TestContainers.md) — MockMvc에서 받은 HTTP 상태와 실제 DB의 제약·커밋 결과를 같은 테스트에서 확인할 때 참고한다.

## 참고 자료

적용 범위: Spring Framework 6.2–7.1, Boot 3.4–4.2. 보안 테스트 모듈 구성은 Boot 4.1.1·Security 7.1.1 기준.

- [MockMvc overview](https://docs.spring.io/spring-framework/reference/testing/mockmvc/overview.html) — 모의 서블릿 기반 MVC 검증.
- [MockMvc setup](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/setup.html) — standalone과 WebApplicationContext 구성.
- [MockMvc Performing Requests](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/requests.html) — Spring Framework 7.1의 `multipart()`와 모의 멀티파트 요청 구성.
- [Spring Security MockMvc OAuth 2.0 Testing](https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/oauth2.html) — `jwt()`가 만드는 테스트 인증과 `JwtDecoder`가 관여하는 요청을 구분.
- [Async requests](https://docs.spring.io/spring-framework/reference/testing/mockmvc/hamcrest/async-requests.html) — 수동 asyncDispatch.
- [MockMvcTester](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/test/web/servlet/assertj/MockMvcTester.html) — 미해결 요청 예외와 AssertJ 검증.
- [Boot testing](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) — WebMvcTest 범위와 실제 서버 테스트.
- [Boot 4 migration](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — MockBean 제거와 테스트 모듈 변경.
- [MockMvcWebTestClient](https://docs.spring.io/spring-framework/reference/testing/webtestclient.html) — MockMvc와 WebFlux 바인딩 구분.
- [RestTestClient](https://docs.spring.io/spring-framework/reference/testing/resttestclient.html) — MockMvc 바인딩과 실제 HTTP 연결.
- [Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes) — TestRestTemplate 사용 중단과 AutoConfigureRestTestClient.
- [Boot 4.1.1 Security MockMvc imports](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-security-test/src/main/resources/META-INF/spring/org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc.imports) — 보안 테스트 모듈의 자동 설정 등록.
- [Boot 4.1.1 Security test starter](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/starter/spring-boot-starter-security-test/build.gradle) — 보안 테스트 스타터의 모듈 의존성.
