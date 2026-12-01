---
category: "Spring/Spring MVC"
tags: ["spring", "spring-mvc", "bean-validation", "jakarta-validation", "hibernate-validator"]
aliases: ["Jakarta Validation"]
updated: 2026-12-01
---

# Bean Validation

## 핵심 정의
빈 검증(Bean Validation, Jakarta Validation)은 객체의 필드, 메서드 인자, 반환값에 선언한 제약을 검사하는 명세다. Spring MVC에서 요청 본문 DTO의 필드를 검증하는 경로와 메서드 인자나 반환값에 직접 붙인 제약을 검증하는 경로는 진입 조건과 예외 타입이 다르다.

`@Valid`를 붙인 요청 DTO는 객체 내부의 제약을 검사한다. `@RequestParam`의 값 범위를 검사하려면 `@Min`처럼 인자에 직접 제약을 붙인다. 아래 예는 `spring-boot-starter-validation`과 Hibernate Validator를 사용한다.

## 동작 원리 / 구조

그림은 `POST /users`의 본문을 `CreateUserRequest`로 바꾼 뒤 검증하는 경로다. 별도 `BindingResult`가 없고 검증이 본문 인자에 적용된 경우를 가정한다.

```mermaid
flowchart TD
    accTitle: POST /users 본문 검증 결과
    accDescr: 본문을 DTO로 변환한 뒤 Valid 또는 Validated를 보고 검증한다. 제약을 만족하면 컨트롤러를 호출한다. 위반하면 MethodArgumentNotValidException이 예외 처리로 넘어간다.
    A["POST /users"] --> B["본문 → DTO"]
    B --> C["@Valid · @Validated"]
    C --> D["LocalValidatorFactoryBean"]
    D --> E["Hibernate Validator"]
    E -->|통과| F["컨트롤러 호출"]
    E -->|위반| G["검증 예외"]
    G --> H["예외 응답"]
```

`HandlerMethodArgumentResolver`가 본문 인자를 준비한다. 검증이 실패하면 `MethodArgumentNotValidException`이 `HandlerExceptionResolver` 경로로 전달된다.

주요 제약 어노테이션 예시:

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
@RequiredArgsConstructor
public class UserController {

    @PostMapping("/users")
    public ResponseEntity<Void> create(@Valid @RequestBody CreateUserRequest request) {
        // 검증 실패 시 이 코드는 실행되지 않고
        // MethodArgumentNotValidException이 발생한다.
        return ResponseEntity.ok().build();
    }
}
```

동작 흐름:

1. `RequestMappingHandlerAdapter`가 파라미터를 바인딩하는 과정에서 `@Valid`(표준) 또는 `@Validated`(Spring 전용, 그룹 지정 가능)를 발견하면 검증을 트리거한다.
2. 실제 검증은 `LocalValidatorFactoryBean`이 감싸고 있는 `jakarta.validation.Validator` 구현체(Hibernate Validator)가 수행한다.
3. Spring MVC의 개별 객체 검증은 `@RequestBody`와 `@ModelAttribute` 모두 `MethodArgumentNotValidException`으로 처리된다. 이 예외는 `BindException`의 하위 타입이다. 메서드 인자에 직접 제약을 붙이면 `HandlerMethodValidationException`을 사용하는 내장 메서드 검증이 우선한다. Framework 7.0.9·7.1.0에서는 `@Valid @RequestBody List<DTO>`의 요소 검증도 이 경로를 선택한다.
4. 해당 객체 인자 바로 뒤에 Errors/BindingResult를 두면 그 객체의 오류를 직접 처리할 수 있다. 다른 인자의 메서드 검증 실패까지 모두 흡수하는 것은 아니다.
5. 입력 본문 검증이 실패하면 `MethodArgumentNotValidException`을 처리하는 `@ExceptionHandler`에서 오류 응답을 만든다. 여러 컨트롤러가 공유할 포맷이면 그 핸들러를 `@ControllerAdvice`에 둔다.

Framework 7.0.9·7.1.0의 기본 MVC 검증에서 같은 사용자 등록 본문은 문제가 발견되는 단계에 따라 다르게 처리됐다. 컨트롤러 클래스에는 AOP 검증용 `@Validated`를 붙이지 않았다.

1. **JSON 문법 오류** — DTO를 만들기 전에 `HttpMessageNotReadableException`이 발생한다. 인자 뒤에 `BindingResult`를 선언해도 이 변환 오류를 받을 수 없다.
2. **올바른 JSON, 빈 `username`** — DTO는 생성되고 `@Valid` 검증에서 실패한다. 바로 뒤에 `BindingResult`가 있으면 컨트롤러가 오류를 받고, 없으면 `MethodArgumentNotValidException`이 발생한다.
3. **본문 없음** — `@Valid @RequestBody(required = false)`는 `null`을 전달한다. 같은 인자에 `@NotNull`까지 붙이면 MVC 내장 메서드 검증이 `HandlerMethodValidationException`으로 거부한다.

메서드 검증(Method Validation)의 실행 경계는 빈 종류에 따라 다르다. 일반 빈에서는 클래스에 `@Validated`를 붙이고 `MethodValidationPostProcessor`가 만든 프록시를 거쳐야 인자·반환값 제약 검사가 실행된다. 기본적으로 `ConstraintViolationException`을 사용한다. Spring Framework 6.1부터 MVC는 컨트롤러의 메서드 인자와 반환값을 내장 검증하고 `HandlerMethodValidationException`으로 위반을 전달한다.

MVC·WebFlux에서 컨트롤러 클래스에 `@Validated`가 있으면 내장 메서드 검증을 건너뛴다. 직접 선언한 메서드 제약은 일반 빈과 같은 AOP 검증 구성이 있어야 실행된다. 개별 요청 본문 바인딩의 검증은 별도 경로다.

Framework 7.0.9·7.1.0에서 WebFlux 내장 메서드 검증은 핸들러 인자의 `@RequestParam @Min` 위반을 `HandlerMethodValidationException`으로 알린다. `@Valid @RequestBody Mono<DTO>`는 본문을 구독해 디코딩한 객체를 검사한다. 다른 인자가 통과해도 본문 위반은 `WebExchangeBindException`으로 전달된다.

이 내장 경로에서는 `@NotBlank`를 붙인 직접 반환값이나 `@Valid`를 붙인 `Mono<DTO>` 응답 값이 그대로 전달될 수 있다. 직접 반환값에는 AOP 메서드 검증을 적용하고, Publisher가 내보낸 값은 응답 파이프라인에서 검사할 수 있다.

일반 빈의 AOP 검증은 기본적으로 ConstraintViolationException을 던지지만, MethodValidationPostProcessor의 adaptConstraintViolations=true를 설정하면 MethodValidationException으로 결과를 변환할 수 있다. 예제의 age와 apiKey는 null을 허용하며 필수 입력이라면 NotNull/NotBlank를 추가한다.

## 실무 관점
- **입력과 반환값의 책임 구분**: MVC의 `HandlerMethodValidationException`은 입력 검증 실패면 400, 컨트롤러 반환값 검증 실패면 500을 사용한다. 서버가 만든 잘못된 결과를 일괄 400으로 바꾸면 결함을 클라이언트 잘못으로 숨긴다. 커스텀 처리기에서도 `isForReturnValue()`·기존 상태 코드로 구분한다.
- **`@Valid`와 `@Validated`의 실무 차이**: `@Valid`는 표준(Jakarta)이라 중첩 객체 검증(`@Valid` 필드 안의 또 다른 `@Valid` 객체)에 주로 쓰이고, `@Validated`는 Spring 전용이라 검증 그룹(Validation Group)을 지정하거나 클래스 레벨에 붙여 메서드 파라미터 검증(AOP 기반)을 활성화할 때 쓴다. 생성/수정 시나리오에서 필드별로 요구되는 제약이 다르면 그룹 인터페이스를 정의해 `@Validated(OnCreate.class)` 식으로 분기하는 패턴이 흔하다.
- **DTO 분리 vs 그룹 검증**: 그룹 검증은 코드 가독성이 떨어지고 그룹 조합이 늘어나면 관리가 어려워지므로, 실무에서는 생성/수정 요청 DTO 자체를 분리하는 방식을 더 선호하는 경향이 있다. 그룹 검증은 필드가 많고 DTO 분리 비용이 큰 경우의 절충안으로 쓴다.
- **그룹 추가 후 필수 입력 검증 누락**: 그룹을 생략한 제약은 `Default` 그룹에 속한다. `@Validated(OnCreate.class)`로 바꾸면 `Default` 제약까지 자동으로 실행되는 것이 아니다. 두 그룹을 명시하거나 `OnCreate extends Default`로 포함하고, 기존 필수 필드가 여전히 거부되는지 회귀 테스트한다. `@Valid` 중첩 검증에도 요청한 그룹이 전파되므로 자식 DTO의 그룹도 맞추거나 `@ConvertGroup`으로 변환한다. `@GroupSequence`는 앞 그룹의 위반이 있으면 뒤 그룹을 실행하지 않는다. 이를 모든 오류를 한 번에 수집하는 옵션으로 해석하지 않는다.
- **MVC 메서드의 그룹 선택** — `@RequestBody` 인자에 붙인 `@Validated(OnCreate.class)`는 개별 객체 바인딩의 검증 힌트다. 같은 핸들러가 `@Valid` 본문과 `@Min` 같은 직접 인자 제약을 함께 선언해 내장 메서드 검증으로 전환하면 그룹은 메서드 수준에서 지정한다. Framework 7.0.9·7.1.0에서는 인자에만 `@Validated(OnCreate.class)`가 있을 때 메서드 검증이 `Default` 그룹을 사용했다. 기본 제약과 생성 제약을 모두 적용하려면 메서드에 `@Validated({Default.class, OnCreate.class})`를 지정한다.
- **중첩 컬렉션 검증**: 필드 @Valid List<ChildDto> 또는 List<@Valid ChildDto>로 요소 객체를 cascade 검증한다. 컬렉션의 NotEmpty, 요소의 NotNull, 요소 내부 제약은 서로 다른 조건이다.
- **서비스 계층 검증 누락**: 컨트롤러 진입점에서만 검증하고 내부 서비스 메서드나 배치/메시지 컨슈머 진입점에서는 검증을 생략하는 경우가 많아, API가 아닌 경로로 들어오는 데이터에 대해 검증 공백이 생긴다. 서비스 계층에도 `@Validated` + 메서드 검증을 적용해 방어선을 이중화하는 것이 안전하다.
- **인터페이스와 구현체의 제약 위치**: 상위 타입의 메서드를 구현·재정의하면서 구현체의 파라미터에만 `@NotNull` 등을 추가하면 입력 계약을 강화하므로 표준 규칙을 위반한다. 상위 선언에 제약이 없어도 마찬가지이며, 기본 Hibernate Validator에서는 `ConstraintDeclarationException`이 발생한다. 공통 입력 제약은 상위 계약에 선언하고 구현체에서 상속받는다. 반환값 제약은 강화할 수 있으므로 두 방향을 구분한다. 같은 메서드를 서로 상속 관계가 아닌 여러 인터페이스에서 받는 경우에는 파라미터 제약에 추가 제한이 있으므로 계약을 합치기 전에 확인한다.
- **에러 응답 포맷 표준화**: `MethodArgumentNotValidException`을 그대로 노출하면 스택트레이스나 내부 필드명이 그대로 클라이언트에 전달될 수 있다. `@RestControllerAdvice`에서 `BindingResult.getFieldErrors()`를 순회해 필드명-메시지 맵으로 재구성한 표준 에러 응답을 만드는 것이 일반적이다.
- **국제화(i18n)**: 메시지는 기본적으로 `ValidationMessages.properties`에서 로드되며, Spring의 `MessageSource`와 연동하면 로케일별 메시지 커스터마이징이 가능하다.
- **DB 검증의 한계**: ConstraintValidator의 DB 호출은 지연을 늘리고 사전 중복 조회 뒤 동시 INSERT의 경쟁을 막지 못한다. 유일성은 DB UNIQUE 제약으로 최종 보장하고 충돌을 변환한다. Validator는 여러 호출에서 재사용될 수 있으므로 요청별 상태를 인스턴스 필드에 보관하지 않는다.

## 심화 Q&A

### Q. `@Valid`와 `@Validated`를 함께 검증 그룹 없이 사용했을 때 실질적인 동작 차이가 있는가?
A. 컨트롤러 파라미터 레벨에서 그룹을 지정하지 않고 단순히 위반 여부만 검사하는 경우 두 어노테이션의 동작은 사실상 동일하다. 차이가 드러나는 지점은 두 가지다. 첫째, `@Validated`는 `value()` 속성으로 검증 그룹을 지정할 수 있지만 `@Valid`는 표준 스펙상 그룹 파라미터가 없다. 둘째, 클래스 레벨에 붙여 메서드 파라미터/반환값에 대한 AOP 기반 검증(`MethodValidationInterceptor`)을 활성화하는 것은 `@Validated`만 가능하며 `@Valid`로는 되지 않는다.

### Q. 커스텀 `ConstraintValidator`를 만들 때 Spring 빈을 주입받을 수 있는가?
A. 가능하다. Spring이 등록하는 `LocalValidatorFactoryBean`은 `ConstraintValidator` 인스턴스를 생성할 때 Spring의 `AutowireCapableBeanFactory`를 통해 생성하도록 구성되어 있으므로, `ConstraintValidator` 구현체에 `@Autowired`로 리포지토리나 서비스를 주입해 DB 조회 기반 검증(예: 이메일 중복 체크)을 구현할 수 있다. 다만 이 방식은 매 요청마다 DB 접근이 발생할 수 있어 트래픽이 큰 엔드포인트에서는 신중히 사용해야 한다.

### Q. `BindingResult`를 파라미터로 선언한 경우와 선언하지 않은 경우, 검증 실패 시 흐름이 어떻게 달라지는가?
A. 검증할 객체 인자 바로 뒤에 BindingResult/Errors를 두면 그 객체 오류를 컨트롤러에서 처리할 수 있다. 메서드 검증에서 다른 인자에도 오류가 있으면 HandlerMethodValidationException이 발생한다. 위치가 잘못되면 원래 검증 예외가 먼저 발생하거나 Errors 인자 해석에 실패할 수 있어 무조건 하나의 예외 타입이라고 단정하지 않는다.

### Q. 중첩 객체 검증(`@Valid` cascading)에서 순환 참조가 있는 그래프를 검증하면 어떻게 되는가?
A. 명세는 현재 검증 경로에서 이미 방문한 인스턴스의 cascade를 중단해 무한 재귀를 막도록 정의한다. 같은 객체가 다른 경로로 도달하면 그 경로에서는 검증될 수 있다. 이는 단순 전역 방문 집합과 다르다. API DTO를 엔티티와 분리하면 불필요한 그래프 탐색과 직렬화 결합도 줄일 수 있다.

### Q. 클래스 레벨 검증(Class-Level Constraint)은 언제 필요하며 필드 레벨 검증과 무엇이 다른가?
A. 비밀번호와 비밀번호 확인 필드가 일치하는지처럼 두 개 이상의 필드를 함께 봐야 판단 가능한 제약은 필드 하나만으로 표현할 수 없다. 이런 경우 클래스 전체를 대상으로 하는 커스텀 `ConstraintValidator<MyConstraint, MyDto>`를 만들어 클래스 레벨 어노테이션으로 적용한다. 필드 레벨 검증은 각 필드가 독립적으로 위반 여부를 판정하지만, 클래스 레벨 검증은 여러 필드 값을 함께 참조해 하나의 위반 결과를 만든다는 점이 다르다.

### Q. `@NotNull`, `@NotEmpty`, `@NotBlank`를 잘못 선택하면 어떤 실무 문제가 생기는가?
회원 이름 필드에 같은 값을 넣어 세 제약을 비교해 보자. Jakarta Validation 3.1과 Hibernate Validator 9.1.6.Final에서 확인한 문자열 결과다.

| 입력 | NotNull | NotEmpty | NotBlank |
|---|---|---|---|
| `null` | 거부 | 거부 | 거부 |
| `""` | 통과 | 거부 | 거부 |
| 일반 공백 | 통과 | 통과 | 거부 |
| 줄 바꿈 방지 공백 | 통과 | 통과 | 통과 |

두 공백 행은 각각 문자 한 개(`U+0020`, `U+00A0`)를 넣은 결과다.

`@NotBlank`는 Java의 `Character.isWhitespace` 기준을 쓴다. 화면상 비어 보이는 모든 이름을 막아야 한다면 허용 문자와 정규화 기준을 별도로 정하고, 실제 입력 문자로 검증한다.

### Q. 컨트롤러 메서드의 `@RequestParam`에 `@Min` 같은 제약을 걸었을 때, 위반 시 발생하는 예외가 서비스 계층의 `@Validated` 메서드 검증과 다른 이유는 무엇인가?
A. 서비스 빈은 `MethodValidationPostProcessor`가 만든 프록시에서 검증한다. MVC의 내장 메서드 검증은 요청 인자를 해석한 뒤 실행되어 `HandlerMethodValidationException`에 인자별 결과를 담는다. 정수 `@RequestParam`에 문자열이 들어오면 타입 변환에서 먼저 실패해 `MethodArgumentTypeMismatchException`이 발생한다. 컨트롤러에 클래스 수준 `@Validated`가 있다면 어떤 검증 경로가 실제로 구성됐는지 확인한다.

## 관련 개념
- [DispatcherServlet 요청 처리 흐름](DispatcherServlet%20요청%20처리%20흐름.md)
- [Filter와 Interceptor](Filter와%20Interceptor.md)

## 참고 자료

적용 범위: Jakarta Validation 3.1, Spring Framework 6.1–7.1 MVC 검증. MVC·WebFlux 구현은 Framework 7.0.9·7.1.0 및 Hibernate Validator 9.1.3.Final·9.1.6.Final 기준.

- [MVC Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html) — 인자 검증·메서드 검증·BindingResult.
- [RequestResponseBodyMethodProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/RequestResponseBodyMethodProcessor.java) — 본문부터 변환한 뒤 객체 검증을 수행하는 순서와 본문 필수 조건.
- [HandlerMethod 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/method/HandlerMethod.java) — 직접 제약·컨테이너 요소 검증과 클래스 수준 `@Validated`의 내장 검증 분기.
- [WebFlux InvocableHandlerMethod 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webflux/src/main/java/org/springframework/web/reactive/result/method/InvocableHandlerMethod.java) — 내장 인자 검증 후 메서드 호출·결과 반환 경로.
- [WebFlux AbstractMessageReaderArgumentResolver 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webflux/src/main/java/org/springframework/web/reactive/result/method/annotation/AbstractMessageReaderArgumentResolver.java) — 디코딩 시 검증과 `WebExchangeBindException`.
- [ValidationAnnotationUtils 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/validation/annotation/ValidationAnnotationUtils.java) — 개별 검증 힌트와 메서드 검증 그룹 선택.
- [Spring Bean Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html) — DI와 AOP 메서드 검증.
- [Jakarta Validation 3.1 명세](https://jakarta.ee/specifications/bean-validation/3.1/jakarta-validation-spec-3.1.html) — 제약·null·객체 그래프, 그룹 상속·순서·변환, §5.6.5의 메서드 입력 제약 강화 제한과 반환값 제약.
- [HandlerMethodValidationException API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/web/method/annotation/HandlerMethodValidationException.html) — 입력과 반환값 검증 실패의 HTTP 상태 코드.
- [Hibernate Validator 9.1.3.Final 고정 문서](https://github.com/hibernate/hibernate-validator/blob/9.1.3.Final/documentation/src/main/asciidoc/reference/_ch03.adoc) — 메서드 상속 규칙과 선언 오류.
