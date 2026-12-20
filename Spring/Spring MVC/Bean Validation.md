---
category: "Spring/Spring MVC"
tags: ["spring", "spring-mvc", "bean-validation", "jakarta-validation", "hibernate-validator"]
aliases: ["Jakarta Validation", "빈 검증"]
updated: 2026-12-20
---

# Bean Validation

## 핵심 정의
빈 검증(Bean Validation, Jakarta Validation)은 객체의 필드, 메서드 인자, 반환값에 선언한 제약을 검사하는 명세다. Spring MVC에서는 [[#같은 DTO 오류인데 예외 타입이 달라지는 경우|사용자 이름이 빈 문자열인 요청]]을 받아도 제약을 붙인 위치에 따라 다른 예외가 발생한다.

요청 본문을 받는 데이터 전달 객체(Data Transfer Object, DTO)의 필드를 검사하려면 컨트롤러 인자에 `@Valid`를 붙인다. 쿼리 값의 범위는 `@RequestParam` 인자에 `@Min` 같은 제약을 직접 붙여 검사한다. [[#같은 메서드 검증 예외인데 400과 500이 갈리는 경우|입력과 반환값 중 어느 쪽이 규칙을 어겼는지]]에 따라 HTTP 응답도 달라진다. 아래 예는 `spring-boot-starter-validation`과 Hibernate Validator를 사용한다.

## 동작 원리 / 구조

그림은 `POST /users`의 본문을 `CreateUserRequest`로 바꾼 뒤 검증하는 경로다. 별도 `BindingResult`가 없고 검증이 본문 인자에 적용된 경우를 가정한다.

```mermaid
flowchart TD
    accTitle: POST /users 본문 검증 결과
    accDescr: POST /users의 본문을 DTO로 변환하고 Valid 또는 Validated가 붙은 인자를 검사한다. 이 예에서는 BindingResult가 없어 제약을 위반하면 컨트롤러를 건너뛰고 예외를 처리한다. 검증을 통과하면 컨트롤러를 호출한다.
    A["POST /users<br/>본문을 DTO로 변환"] -->|"@Valid · @Validated"| B["LocalValidatorFactoryBean<br/>Hibernate Validator 호출"]
    B -->|통과| C["컨트롤러 호출"]
    B -->|위반| D["검증 예외<br/>예외 응답 처리"]
```

`HandlerMethodArgumentResolver`가 본문 인자를 준비한다. 검증이 실패하면 `MethodArgumentNotValidException`이 `HandlerExceptionResolver` 경로로 전달된다.

`username`과 `email`은 필수다. `age`와 `apiKey`는 값이 있을 때만 범위와 형식을 검사한다. 다음 두 클래스는 각각 별도 파일로 등록한다.

```java
public record CreateUserRequest(
    @NotBlank
    @Size(min = 2, max = 20)
    String username,

    @Email
    @NotBlank
    String email,

    @Min(0)
    @Max(150)
    Integer age,

    @Pattern(regexp = "^[A-Z0-9]{8,}$")
    String apiKey
) {}
```

```java
@RestController
public class UserController {

    @PostMapping("/users")
    public ResponseEntity<Void> create(
            @Valid @RequestBody CreateUserRequest request) {
        return ResponseEntity.ok().build();
    }
}
```

### 같은 등록 요청의 성공과 실패

`POST /users`에 `Content-Type: application/json`을 보내고 본문만 바꾼다. Framework 7.1.0과 Jackson 3.1.8의 기본 MVC 검증을 사용했고, 컨트롤러 클래스에는 `@Validated`를 붙이지 않았다. 정상 요청의 본문은 다음과 같다.

```json
{
  "username": "Mina",
  "email": "mina@example.com"
}
```

| 본문 | 결과 |
|---|---|
| 위 JSON | 메서드 실행, 200과 빈 응답 본문 |
| 여는 중괄호 `{`만 전송 | JSON 변환에서 400 |
| 본문 0바이트 또는 JSON `null` | 필수 본문 누락으로 400 |
| 같은 JSON에서 `username`만 `""` | DTO 검증에서 400 |

`age`와 `apiKey`는 선택 항목이다. 나이를 생략해도 `"age": null`을 보내도 `Integer age`는 `null`이다. 다른 필드가 유효하면 200이다.

위 표의 400 응답은 어느 단계에서 중단됐을까?

- JSON을 읽지 못했거나 필수 본문이 없으면 `HttpMessageNotReadableException`이 발생한다. DTO 검증까지 가지 못한다.
- 위 `create()`에서 DTO 변환 뒤 필드 제약을 위반하면 `MethodArgumentNotValidException`이 발생한다. [[#메서드 검증이 실행되는 위치|오류를 컨트롤러에서 직접 받는 방법]]도 있다.

### 같은 DTO 오류인데 예외 타입이 달라지는 경우

위 기본 핸들러의 본문 인자에 `@NotNull`만 더해 `username`이 `""`인 같은 요청을 보냈다. Framework 7.0.9·7.1.0에서 두 경우 모두 `username`의 `@NotBlank`·`@Size` 위반으로 400이었고 컨트롤러는 실행되지 않았다.

- **`@Valid`만 선언** — 객체 검증에서 `MethodArgumentNotValidException`이 발생했다.
- **본문 인자에 `@NotNull` 추가** — 본문이 DTO로 변환돼 직접 제약은 통과했다. `@Valid`로 이어진 필드 위반은 내장 메서드 검증의 `HandlerMethodValidationException`에 담겼다.

같은 DTO에서 `required = false`로 바꾸면 본문 0바이트와 문서 전체가 JSON `null`인 입력을 모두 Java `null`로 받는다. 그 인자에 `@NotNull`을 추가하면 두 입력 모두 메서드 검증에서 `HandlerMethodValidationException`과 400이 된다. 빈 객체 `{}`는 DTO로 변환되므로 `@Valid`만으로도 필수 필드의 위반이 드러난다.

생략을 허용한 값에 기본값을 넣을 시점도 확인한다. [[OpenAPI와 Swagger 문서화#문서에 적힌 기본값은 요청에서 언제 채워질까?|같은 주문 미리보기 요청]]은 `@Min(1)`이 적용된 `pageSize`를 생략했을 때와 `0`을 보냈을 때를 비교한다.

### 중첩 객체가 없을 때와 비어 있을 때

등록 요청에서 프로필만 떼어 보자. Spring MVC 7.1.1·Hibernate Validator 9.1.6.Final의 MockMvc에서 컨트롤러가 `@Valid @RequestBody Member`를 받는다. `profile`에 `@NotNull`을 추가하는 경우와 비교했다.

```java
record Profile(@NotBlank String displayName) {}
record Member(@Valid Profile profile) {}
```

| 본문의 `profile` | `@Valid`만 | `@NotNull`도 지정 |
|---|---:|---:|
| 누락 또는 `null` | 200 | 400 |
| 빈 객체 `{}` | 400 | 400 |
| 이름이 `Mina`인 객체 | 200 | 200 |

`@Valid`는 참조가 있을 때 안으로 들어가 검사한다. `{"profile":{}}`이면 오류 필드는 `profile.displayName`이다. `{"profile":null}`일 때 필수 제약에 걸리는 필드는 `profile` 자체다. 400인 경우 모두 컨트롤러 본문에 진입하지 않았다.

### 메서드 검증이 실행되는 위치

Spring MVC에서는 **객체를 바인딩할 때**와 **메서드를 호출할 때** 검증할 수 있다. 예외 처리기에서 둘을 구분해야 같은 응답 형식으로 변환할 수 있다.

- **객체 한 개** — `@RequestBody`나 `@ModelAttribute`로 받은 객체만 검증하다 실패하면 `BindException`의 하위 타입인 `MethodArgumentNotValidException`이 발생한다. 해당 인자 바로 뒤에 `Errors`나 `BindingResult`를 두면 직접 처리할 수 있다.
- **메서드 검증**(method validation) — Framework 6.1부터 MVC는 인자나 반환값에 직접 붙인 제약을 검사하고 위반을 `HandlerMethodValidationException`으로 알린다. 한 객체의 오류를 직접 받아도 다른 인자의 위반은 별도로 전달될 수 있다.

Framework 7.0.9·7.1.0에서 `@Valid @RequestBody List<DTO>`의 요소 검증도 내장 메서드 검증에 해당했다. 두 예외에 적용할 [[전역 예외 처리와 ControllerAdvice#예외 응답의 상태 코드와 헤더|공통 응답 처리]]를 확인한다.

#### 컨트롤러에 `@Validated`를 붙인 경우

미리보기 요청에서 `@RequestParam @Min(1) int pageSize`에 0을 전달했다. Framework 7.1.1의 MockMvc와 Hibernate Validator 9.1.6.Final에서 컨트롤러의 클래스 애너테이션과 메서드 검증용 AOP 프록시만 바꿨다.

| 클래스에 `@Validated` | 검증 프록시 | 본문 실행 | 검사한 곳 |
|---|---|---:|---|
| 없음 | 없음 | 0회 | MVC |
| 있음 | 없음 | 1회 | 없음 |
| 있음 | 있음 | 0회 | 프록시 |

MVC·WebFlux에서 클래스에 `@Validated`가 있으면 내장 메서드 검증을 건너뛴다. 둘째 행은 검증 프록시도 없어서 0이 본문까지 들어왔다. 개별 요청 본문을 바인딩할 때의 검증은 별도 경로다.

셋째 행은 일반 서비스 빈과 같은 방식이다. `MethodValidationPostProcessor`가 만든 프록시가 인자와 반환값을 검사한다. 기본 예외는 `ConstraintViolationException`이고 `adaptConstraintViolations`를 켜면 `MethodValidationException`이 된다.

#### WebFlux에서 본문을 구독하는 시점

Framework 7.1.1의 WebTestClient에서 클래스에 `@Validated`를 붙이지 않은 컨트롤러를 호출했다. 어느 값을 검증하느냐에 따라 메서드 본문에 들어가는 시점이 다르다.

- `@RequestParam @Min(1)`에 0을 주면 메서드 실행 **전**에 `HandlerMethodValidationException`이 발생했다.
- `@Valid @RequestBody Mono<DTO>`로 빈 이름을 받으면 메서드가 한 번 실행됐다. 반환한 파이프라인에서 요청 본문을 구독하고 디코딩한 뒤 `@NotBlank` 위반이 `WebExchangeBindException`으로 전달됐다.

같은 구성에서 직접 반환한 빈 문자열의 `@NotBlank`와 `@Valid`를 붙인 `Mono<DTO>` 응답의 빈 이름은 그대로 전달됐다. 직접 반환값은 AOP 메서드 검증으로, Publisher가 발행한 값은 응답 파이프라인에서 검사할 수 있다.

### 비동기 미리보기의 입력 오류는 어디에서 보일까?

주문 미리보기의 `pageSize`에 `@Min(1)`을 적용한 두 빈을 호출했다. `@Validated` 서비스는 입력을 검증한 뒤 별도의 `@Async` 워커에 위임한다. 워커도 `@Validated`와 같은 인자 제약을 선언한다. Framework 7.1.0과 Hibernate Validator 9.1.6.Final에서 메서드 검증과 `@EnableAsync`를 켰다. 어드바이스 순서는 기본값으로 두고 두 프록시에 `pageSize=0`을 전달했다.

| 처음 호출한 빈 | 호출자가 확인한 실패 | 작업 제출 |
|---|---|---|
| 미리보기 서비스 | 호출에서 바로 예외 | 0회 |
| 미리보기 워커 | 실패한 `CompletableFuture` | 1회 |

두 경우 모두 미리보기 작업 본문은 실행되지 않았다. 서비스는 `ConstraintViolationException`을 바로 던졌다. 워커에서 반환한 Future의 `join()`은 `CompletionException`을 던졌고 원인도 같은 제약 위반이었다. 정상 입력 `pageSize=1`로 서비스를 호출하면 워커가 한 번 실행되고 Future에서 1을 받았다.

## 실무 관점
### 같은 메서드 검증 예외인데 400과 500이 갈리는 경우

앞의 미리보기에서 컨트롤러가 제목을 반환한다고 하자. `@RequestParam @Min(1) int pageSize`를 받고, 반환값에 `@NotBlank`를 붙인 메서드가 빈 문자열을 돌려준다. Spring MVC 7.1.1의 MockMvc에서 쿼리 값만 바꿨다.

| `pageSize` | 중단된 단계 | 메서드 실행 | HTTP |
|---|---|---:|---:|
| `x` | 정수 변환 | 0회 | 400 |
| `0` | 입력 검증 | 0회 | 400 |
| `1` | 반환값 검증 | 1회 | 500 |

첫 행은 `MethodArgumentTypeMismatchException`이다. 둘째와 셋째 행은 모두 `HandlerMethodValidationException`이지만 `isForReturnValue()`는 마지막에만 `true`다. 서버가 잘못 만든 응답을 입력 오류로 돌려보내지 않도록 예외 처리기에서도 이 값을 구분한다.

### 검증 그룹과 제약의 위치

생성과 수정이 같은 필드를 쓰되 조건이 다르면 검증 그룹을 고를 수 있다. 입력 구조도 달라지면 DTO를 나누는 편이 각 요청의 계약을 읽기 쉽다.

#### 본문 옆에 지정한 그룹은 언제 적용될까?

등록 요청을 두 필드로 줄였다. `username`은 기본 그룹(`Default`), `code`는 생성 그룹(`OnCreate`)에서 검사한다. 두 그룹은 서로 상속하지 않는다.

```java
interface OnCreate {}

record Input(
    @NotBlank String username,
    @NotBlank(groups = OnCreate.class) String code
) {}
```

`@Validated(OnCreate.class) @RequestBody Input input`만 받으면 빈 `code`는 400이다. 이제 본문에 `@Valid`를 붙이고 쿼리 인자 `@RequestParam("n") @Min(1) int n`을 추가한다. 직접 제약인 `@Min`이 내장 메서드 검증을 켠다. 이때는 **메서드에 지정한 그룹이 본문과 쿼리 양쪽에 적용**된다.

Spring MVC 7.1.1·Hibernate Validator 9.1.6.Final의 MockMvc에서 `Mina`, `OK`, `1` 중 한 값만 바꿨다. 컨트롤러 클래스에는 `@Validated`를 붙이지 않았다. 각 열은 별개의 요청이다.

| 그룹 지정 위치 | 이름 `""` | 코드 `""` | `n=0` |
|---|---:|---:|---:|
| 본문에만 생성 | 400 | 200 | 400 |
| 메서드에 생성 | 200 | 400 | 200 |
| 메서드에 기본·생성 | 400 | 400 | 400 |

첫 행에서 메서드는 기본 그룹만 검사한다. 둘째 행에서 생성 그룹만 고르면 기본 그룹의 `@Min(1)`도 빠진다. 마지막 행처럼 세 조건을 모두 지키려면 메서드에 `@Validated({Default.class, OnCreate.class})`를 붙인다.

#### 프로필에서만 기본 그룹을 검사하려면?

다시 쿼리 인자 없이 `@Validated(OnCreate.class)`로 본문을 검사한다. Mina의 `POST /users`에 `profile.displayName`을 빈 문자열로 넣었다. `profile`에 `@Valid`, 이름에 기본 그룹의 `@NotBlank`를 붙였다. Framework 7.0.9·7.1.0과 Hibernate Validator 9.1.6.Final의 MockMvc 결과다.

| `profile`의 그룹 변환 | 검사한 그룹 | HTTP · 호출 |
|---|---|---|
| 없음 | `OnCreate` | 200 · 1회 |
| 생성 → 기본 | `Default` | 400 · 0회 |

둘째 행에서는 `profile`의 `@Valid` 옆에 `@ConvertGroup(from = OnCreate.class, to = Default.class)`를 붙였다. 이 참조를 따라갈 때 그룹이 바뀌어 `profile.displayName` 위반이 `MethodArgumentNotValidException`에 담겼다.

요청 전체에서 기본 그룹도 포함하려면 두 그룹을 명시하거나 `OnCreate extends Default`로 선언한다. 앞 그룹이 통과했을 때만 뒤 그룹을 검사하려면 `@GroupSequence`로 순서를 지정한다.

### 여러 진입점이 같은 규칙을 지킬 때

- **중첩 컬렉션** — `@NotEmpty List<@NotNull @Valid ChildDto>`에서 목록의 존재와 크기, 각 요소의 존재, 요소 내부의 제약을 따로 검사한다.
- **배치와 웹** — 회원 등록 배치는 MVC를 거치지 않는다. 두 경로의 공통 제약은 서비스에 두고 각각 검증 프록시를 통해 호출하는지 확인한다.
- **인터페이스와 구현체** — 상위 선언에 없던 `@NotNull`을 구현체의 인자에 추가하면 호출자가 지켜야 할 조건이 늘어난다. 기본 Hibernate Validator는 이 선언에 `ConstraintDeclarationException`을 던진다. 공통 입력 제약은 상위 계약에 선언한다. 서로 상속 관계가 없는 여러 인터페이스가 같은 메서드를 선언하면 인자 제약에 추가 제한이 있다. 반환값 제약은 구현체에서 강화할 수 있다.
- **DB 유일성** — 두 요청이 동시에 이메일 중복 검사를 통과할 수 있다. 최종 유일성은 DB의 `UNIQUE` 제약으로 보장하고 충돌을 처리한다.

### 한 필드에 여러 오류가 생길 때

처음의 `CreateUserRequest`에서 `username`에는 길이와 공백 조건이 모두 있다. Spring MVC 7.1.1과 Hibernate Validator 9.1.6.Final에서 `"X"`는 `@Size`만, 공백 두 개는 `@NotBlank`만, 빈 문자열은 둘 다 위반했다.

필드명마다 메시지 하나만 저장하면 마지막 입력의 오류 하나가 사라진다. `getFieldErrors()`로 같은 필드의 오류를 모으고 `getGlobalErrors()`로 [[에러 응답 표준화#검증에 실패했는데 오류 배열이 비어 있다면?|객체 전체의 오류]]도 확인한다. 기본 메시지 번들은 `ValidationMessages.properties`다. Spring의 `MessageSource`와 연동해 로케일별 메시지를 제공할 수 있다.

## 심화 Q&A

### Q. `@Valid`와 `@Validated`를 같이 쓰면?
같은 본문 인자에 둘을 붙여도 개별 객체 검증을 두 번 하지 않는다. Spring MVC 7.1.1에서 `CreateUserRequest`의 `username`을 빈 문자열로 보내고 검증기 호출을 셌다. `@Valid`만, 그룹 없는 `@Validated`만, 둘 다 붙인 세 경우 모두 한 번 호출됐다. MVC가 검증 설정을 찾으면 검증한 뒤 애노테이션 탐색을 끝낸다.

역할은 다른 곳에서 갈린다. 내장 메서드 검증에서 중첩 객체까지 따라가는 역할은 `@Valid`가 맡는다. `@Validated`는 그룹을 지정할 수 있고 서비스 클래스에 붙이면 AOP 메서드 검증의 대상도 표시한다.

### Q. `ConstraintValidator`에 Spring 빈을 주입할 수 있나?
Spring의 `LocalValidatorFactoryBean`이 검증기를 만들 때는 `AutowireCapableBeanFactory`를 통해 의존성을 주입할 수 있다. 리포지토리를 주입해 이메일 중복을 미리 검사한다면 요청마다 DB 조회가 늘어난다. 검증기 인스턴스는 여러 호출에서 재사용될 수 있으므로 검사 중인 이메일을 필드에 저장하지 않는다.

### Q. `BindingResult` 앞에 헤더 인자를 끼우면 어떻게 될까?
`@Valid @RequestBody`와 `BindingResult` 사이에 헤더 인자를 넣으면 본문 검증 오류가 컨트롤러에 전달되기 전에 예외가 발생한다. 컨트롤러에서 필드 오류를 처리하려면 본문 인자 바로 뒤에 `BindingResult`를 둔다.

Framework 7.0.9·7.1.0의 MockMvc에서 [[#같은 등록 요청의 성공과 실패|등록 요청 예제]]의 `username`을 `""`로 보내고 `X-Request-Id` 헤더를 추가했다. DTO와 헤더 값은 두 호출에서 같았다. 컨트롤러는 필드 오류를 받으면 직접 422를 반환하도록 구성했다.

| 인자 순서 | 컨트롤러 호출 | HTTP 응답 |
|---|---:|---|
| DTO → `BindingResult` → 헤더 | 1회 | 직접 만든 422 |
| DTO → 헤더 → `BindingResult` | 0회 | 기본 처리의 400 |

둘째 구성은 DTO의 `@NotBlank`·`@Size` 오류를 확인한 시점에 `MethodArgumentNotValidException`이 발생했다. 같은 헤더로 유효한 `username`을 보내면 두 구성 모두 200이었다. 정상 입력만으로는 검증 실패가 어디에서 처리되는지 알 수 없다.

### Q. 프로필이 회원을 다시 가리키면 검증은 어디서 멈출까?
현재 경로에서 이미 만난 객체로 돌아갈 때 그 참조를 더 따라가지 않는다. 같은 객체라도 다른 경로에서는 검사할 수 있다.

회원 한 명의 기본 프로필(`primary`)과 결제 프로필(`billing`)이 같은 객체다. 프로필의 `owner`는 이 회원을 가리킨다. 세 참조에 모두 `@Valid`를 붙이고 프로필의 `@NotBlank String displayName`을 `""`로 뒀다.

```text
회원
├ primary → 프로필 A
└ billing → 프로필 A

프로필 A
└ owner → 회원 (중단)
```

Hibernate Validator 9.1.6.Final의 `validate(member)`는 `primary.displayName`과 `billing.displayName` 두 경로를 보고했다. `billing`만 `null`로 바꾸면 첫 경로만 남는다. 두 참조를 유지하고 공유한 이름을 `Mina`로 바꾸면 위반이 사라진다.

### Q. 두 날짜의 순서는 어느 필드에서 검사할까?
시작일과 종료일을 함께 보는 클래스 수준 제약으로 검사한다. 각 날짜에 붙인 `@NotNull`은 값의 유무만 검사한다. 기간 DTO를 받는 `ConstraintValidator`를 만들고 클래스에 제약을 선언하면 둘의 순서를 비교할 수 있다. 오류를 객체 전체에 둘지, 수정할 필드의 경로로 연결할지도 이때 정한다.

### Q. 공백만 들어온 이름을 `@NotEmpty`로 걸러낼 수 있나?
`@NotEmpty`는 길이가 1인 일반 공백을 허용한다. 이 값은 `@NotBlank`에서 거부된다. Jakarta Validation 3.1과 Hibernate Validator 9.1.6.Final에서 확인한 문자열 결과다.

| 입력 | NotNull | NotEmpty | NotBlank |
|---|---|---|---|
| `null` | 거부 | 거부 | 거부 |
| `""` | 통과 | 거부 | 거부 |
| 일반 공백 | 통과 | 통과 | 거부 |
| 줄 바꿈 방지 공백 | 통과 | 통과 | 통과 |

두 공백 행은 각각 문자 한 개(`U+0020`, `U+00A0`)를 넣은 결과다.

`@NotBlank`는 Java의 `Character.isWhitespace` 기준을 쓴다. 화면상 비어 보이는 모든 이름을 막아야 한다면 허용 문자와 정규화 기준을 별도로 정하고, 실제 입력 문자로 검증한다.

### Q. 같은 `@Min` 위반도 MVC와 서비스에서 예외가 다른 이유는?
`pageSize=0`을 MVC 메서드 검증에서 거부하면 `HandlerMethodValidationException`이 발생한다. 서비스의 검증 프록시가 같은 제약 위반을 발견하면 기본적으로 `ConstraintViolationException`이 발생한다.

[[#컨트롤러에 `@Validated`를 붙인 경우|컨트롤러의 클래스 애너테이션과 프록시]]를 먼저 확인한다. [[#같은 메서드 검증 예외인데 400과 500이 갈리는 경우|숫자로 바꿀 수 없는 입력]]은 제약 검사에 도달하기 전에 타입 변환에서 멈춘다.

## 관련 개념
- [DispatcherServlet 요청 처리 흐름](DispatcherServlet%20요청%20처리%20흐름.md)
- [전역 예외 처리와 ControllerAdvice](../웹%20심화/전역%20예외%20처리와%20ControllerAdvice.md) — 객체 검증과 메서드 검증에서 발생한 서로 다른 예외를 공통 오류 응답으로 처리한다.

## 참고 자료

Jakarta Validation 3.1과 Spring MVC 6.1–7.1의 검증 규칙을 다룬다. MVC·WebFlux 예제는 Spring Framework 7.0.9·7.1.0·7.1.1과 Hibernate Validator 9.1.3.Final·9.1.6.Final 기준이다.

### 본문 변환과 MVC 검증 오류

- [MVC Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html) — 인자 검증·메서드 검증·BindingResult.
- [MVC 본문 처리 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/RequestResponseBodyMethodProcessor.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/RequestResponseBodyMethodProcessor.java) — 본문 변환·필수 조건·객체 검증과 예외 처리 진입.
- [오류 인자 해석 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/method/annotation/ErrorsMethodArgumentResolver.java) — 바로 앞 모델 객체에 대응하는 `BindingResult` 인자 해석 계약.
- [HandlerMethod 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/method/HandlerMethod.java) — 직접 제약·컨테이너 요소 검증과 클래스 수준 `@Validated`의 내장 검증 분기.
- [ValidationAnnotationUtils 7.1.0](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context/src/main/java/org/springframework/validation/annotation/ValidationAnnotationUtils.java#L55-L76) · [MVC 본문 검증 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodArgumentResolver.java#L274-L283) — 검증 힌트와 본문 인자의 애노테이션 탐색 종료 조건.
- [HandlerMethodValidationException 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/method/annotation/HandlerMethodValidationException.java) — 입력과 반환값 검증 실패의 HTTP 상태 코드.
- [Spring Framework 7.1.1 Errors](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/validation/Errors.java) — 같은 필드의 복수 오류와 객체 전체에 연결된 오류 조회.

### 메서드 검증과 비동기 처리

- [내장 검증 선택 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/method/HandlerMethod.java#L449-L480) · [AOP 검증 설정](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/validation/beanvalidation/MethodValidationPostProcessor.java) — 클래스의 `@Validated`와 인자·반환값의 검증 주체, 예외 변환 옵션.
- [Spring Bean Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html) — DI와 AOP 메서드 검증.
- [AsyncAnnotationBeanPostProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncAnnotationBeanPostProcessor.java) — 기본 구성에서 비동기 어드바이스를 기존 어드바이스 앞에 배치하는 동작.
- [WebFlux InvocableHandlerMethod 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/result/method/InvocableHandlerMethod.java) — 내장 인자 검증 후 메서드 호출·결과 반환 경로.
- [WebFlux AbstractMessageReaderArgumentResolver 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/result/method/annotation/AbstractMessageReaderArgumentResolver.java) — 디코딩 시 검증과 `WebExchangeBindException`.

### 제약 선언과 검증 그룹

- [Jakarta Validation 3.1 명세](https://jakarta.ee/specifications/bean-validation/3.1/jakarta-validation-spec-3.1.html) — 제약·null·§5.7.1의 객체 그래프 순회, 그룹 상속·순서·[변환](https://jakarta.ee/specifications/bean-validation/3.1/jakarta-validation-spec-3.1#constraintdeclarationvalidationprocess-groupsequence-groupconversion), §5.6.5의 메서드 입력 제약 강화 제한과 반환값 제약.
- [Hibernate Validator 9.1.3.Final 고정 문서](https://github.com/hibernate/hibernate-validator/blob/9.1.3.Final/documentation/src/main/asciidoc/reference/_ch03.adoc) — 메서드 상속 규칙과 선언 오류.
- [검증 그룹 결정 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/validation/annotation/ValidationAnnotationUtils.java#L74-L98) — 메서드와 대상 타입의 그룹 조회.
