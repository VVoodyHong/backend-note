---
category: "Spring/설정과 확장"
tags: ["spring", "conditional", "bean", "configuration"]
aliases: ["ConditionalOnProperty"]
updated: 2026-12-20
---

# Conditional과 조건부 빈

## 핵심 정의
`@Conditional`은 Spring Framework 4부터 설정 클래스, `@Bean` 메서드, `@Component` 클래스의 등록에 조건을 붙이는 기능이다. 구현한 `Condition`이 메타데이터와 환경을 평가해 `true`를 반환하면 등록을 계속한다. 어떤 빈이 빠졌다면 [[#ConfigurationPhase: 언제 조건을 평가하는가|설정 해석과 빈 등록 중 어느 단계에서]] 조건을 검사했고 결과는 어땠는지 확인한다.

`@Profile`은 `@Conditional`에 `ProfileCondition.class`를 지정해 프로파일을 평가한다. Spring Boot의 `@ConditionalOnClass`와 `@ConditionalOnMissingBean`도 조건 평가를 확장한다. 조건을 선언하는 시점과 적용 대상은 [[자동 구성 원리]]에서 다룬다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 조건 평가 결과에 따른 설정 처리
    accDescr: 파싱 또는 등록 단계에서 조건이 없거나 matches가 참이면 처리를 계속한다. 거짓이면 해당 대상이 제외된다.
    A["조건 대상 처리<br/>아래의 파싱 또는 등록 단계"] --> B{"@Conditional 존재?"}
    B -->|없음| E[현재 단계 계속 진행]
    B -->|있음| C["Condition.matches(context, metadata) 호출"]
    C -->|true| E
    C -->|false| D["조건 대상 제외"]
```

`Condition` 인터페이스는 단일 메서드로 구성된다.

```java
public interface Condition {
    boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata);
}
```

- `ConditionContext`에서 등록된 빈 정의(`BeanDefinitionRegistry`)와 프로퍼티·프로파일(`Environment`)을 확인한다. 리소스와 클래스를 읽을 `ResourceLoader`와 `ClassLoader`에도 접근할 수 있다.
- `AnnotatedTypeMetadata`에서 조건을 붙인 클래스나 메서드의 애노테이션 정보를 읽는다.

`os.name` 값에 `linux`가 포함될 때만 파일 감시 빈을 등록하는 예다. `FileWatcher`와 구현체는 앱이 제공하며, 아래 두 공개 클래스는 별도 Java 파일에 둔다.

```java
public class OnLinuxCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context,
                           AnnotatedTypeMetadata metadata) {
        String os = context.getEnvironment().getProperty("os.name", "");
        return os.toLowerCase(Locale.ROOT).contains("linux");
    }
}

@Configuration
@Conditional(OnLinuxCondition.class)
public class LinuxOnlyConfig {
    @Bean
    public FileWatcher fileWatcher() { return new InotifyFileWatcher(); }
}
```

### ConfigurationPhase: 언제 조건을 평가하는가

`@Conditional`을 커스텀 애노테이션으로 합성할 때 `ConfigurationCondition` 인터페이스로 평가 시점(phase)을 지정할 수 있다.

| 평가 단계 | 조건이 거짓일 때 |
|---|---|
| `PARSE_CONFIGURATION` | 설정 클래스와 그 안의 `@Bean` 메서드 파싱을 건너뛴다. |
| `REGISTER_BEAN` | 파싱한 설정을 기준으로 대상 빈의 등록을 건너뛴다. |

설정 클래스 전체의 파싱을 제어하려면 첫 단계, `@ConditionalOnMissingBean`처럼 등록된 빈을 보고 결정하려면 두 번째 단계를 사용한다.

`@Profile`을 처리하는 `ProfileCondition`은 평가 단계를 따로 지정하지 않는다. 따라서 설정 클래스에 붙이면 파싱할 때, `@Bean` 메서드에 붙이면 빈을 등록할 때도 검사할 수 있다.

### 조건의 논리 결합

`@Conditional({A.class, B.class})` 또는 여러 합성 애노테이션으로 조건을 모으면 기본적으로 AND로 결합된다. 클래스 레벨 조건과 메서드 레벨 조건이 함께 있으면 두 조건 모두 참이어야 빈이 등록된다. `AnyNestedCondition`, `NoneNestedCondition` 같은 Spring Boot 제공 헬퍼 클래스를 상속하면 OR/NOT 조합의 커스텀 조건도 만들 수 있다.

## 실무 관점

### 설정 객체가 `false`를 읽었는데 빈은 왜 등록됐을까?

기본 `@ConditionalOnProperty`는 `test.feature=enabled` 같은 문자열에도 일치한다. 아래에서 ‘true 요구’는 `havingValue = "true"`를 지정한 경우다.

| 프로퍼티 값 | 기본 조건 | true 요구 |
|---|---|---|
| 누락 | 제외 | 제외 |
| `false` | 제외 | 제외 |
| `true` | 등록 | 등록 |
| `enabled` | 등록 | 제외 |

Boot 3.5 이상에서 기본 `@ConditionalOnBooleanProperty`도 마지막 열과 같은 결과를 낸다. `matchIfMissing`으로 누락 시 동작을 바꿀 수 있다. 여러 `name`은 모두 만족해야 한다.

Boot 4.2.1에서 같은 키를 `Boolean`으로 바인딩한 값과 등록 결과를 대조했다. `MapPropertySource`에 넣은 값은 모두 문자열이다. 따옴표 안의 마지막 공백도 값에 포함된다.

| 입력 | 바인딩 | 기본 조건 | true 요구 |
|---|---|---|---|
| `"false "` | false | 등록 | 제외 |
| `"TRUE"` | true | 등록 | 등록 |
| `"TRUE "` | true | 등록 | 제외 |
| `"1"` | true | 등록 | 제외 |

조건은 대소문자를 구분하지 않고 **원래 문자열**을 비교한다. `Boolean` 변환기는 양쪽 공백을 제거하고 `1`도 참으로 읽는다. 설정 객체와 빈 목록이 어긋나면 환경에 남은 문자열과 변환된 값을 함께 확인한다.

### 같은 목록이 바인딩돼도 빈 등록이 달라질 때

Boot 4.1.1·4.2.0에서 기본 `@ConditionalOnProperty`로 `report.targets`를 확인해 `reportRunner` 빈을 등록하게 했다. YAML의 `report` 아래에서 `targets` 값의 표기만 바꾸고, 같은 키를 `List<String>`으로 바인딩했다.

| YAML의 값 | 바인딩한 목록 | 빈 등록 |
|---|---|---|
| `[reports]` | `[reports]` | 제외 |
| `reports` | `[reports]` | 등록 |

목록 형식은 환경에 `report.targets[0]`을, 문자열 형식은 `report.targets`를 만든다. 조건은 지정한 부모 키의 존재와 값을 직접 확인하므로 등록 결과가 갈렸다. 목록에 원소가 있을 때만 빈을 등록하려면 바인딩한 목록을 검사하는 조건을 사용한다.

AOT 모드에서는 빈 존재를 결정하는 프로파일·조건부 속성을 **빌드 시점**에 평가한다. 이미 선택된 빈의 일반 설정값은 런타임에 바인딩할 수 있다. [[Spring AOT와 네이티브 이미지#빌드 시 고정되는 것과 실행 시 읽는 것|같은 JAR에서 영수증 빈과 주소를 대조한 예]]를 확인한다.

### 실제 결제를 운영 환경에서만 켜려면 프로파일을 어떻게 묶을까?

`prod`가 활성 상태이고 `mock`이 꺼져 있을 때만 **실제 결제 빈**을 등록하려고 한다. Framework 7.1.1에서 이 빈에 붙인 `@Profile`만 바꾸고, 모의 결제 빈에는 `@Profile("mock")`을 붙였다.

- 배열로 지정한 `@Profile({"prod", "!mock"})`은 두 조건 중 하나만 맞아도 된다.
- 식으로 지정한 `@Profile("prod & !mock")`은 두 조건을 모두 요구한다.

| 활성 프로파일 | 배열 | 식 |
|---|---|---|
| `prod` | 등록 | 등록 |
| `prod, mock` | 등록 | 제외 |
| `local` | 등록 | 제외 |
| `local, mock` | 제외 | 제외 |
| 기본 `default` | 등록 | 제외 |

표에서 확인한 대상은 실제 결제 빈이다. `prod, mock`을 함께 켜면 배열 조건에서는 `prod`만으로 참이 돼 실제 결제와 모의 결제 빈이 **둘 다 등록**된다. 반대로 `local`만 켜면 `!mock`이 참이어서 실제 결제 빈이 등록된다. 두 조건이 모두 필요한 이 예에서는 `prod & !mock`을 쓴다.

## 심화 Q&A

### Q. 파싱 전용 조건을 `@Bean`에 붙여도 검사할까?
`PARSE_CONFIGURATION` 전용 조건을 `@Bean` 메서드에 붙이면 등록 단계에서 아예 검사하지 않을 수 있다. Framework 7.1.1에서 `matches()`가 항상 `false`를 반환하는 `ConfigurationCondition`을 만들고 파일 감시 빈 하나를 등록해 봤다.

| 조건을 붙인 곳 | 평가 단계 | `matches()` | 감시 빈 |
|---|---|---:|---|
| 설정 클래스 | 파싱 | 1회 | 없음 |
| `@Bean` 메서드 | 파싱 | 0회 | 등록 |
| `@Bean` 메서드 | 등록 | 1회 | 없음 |

둘째 행에서는 빈 정의를 등록할 때 `REGISTER_BEAN` 단계만 적용하므로 파싱 전용 조건을 건너뛰었다.

### Q. `@Conditional`에 적은 순서로 전부 검사할까?
Spring은 조건을 정렬한 뒤 현재 단계에서 처음 거짓이 나온 곳까지만 검사한다. 이런 판정을 단락 평가(short-circuit evaluation)라고 한다.

Framework 7.1.1에서 파일 감시 빈의 `@Bean` 메서드에 `@Conditional({B.class, A.class})`를 붙였다. A에는 `@Order(10)`, B에는 `@Order(20)`을 지정했다.

```text
A 거짓 → B 검사 생략 → 등록 안 함
A 참   → B 거짓      → 등록 안 함
A 참   → B 참        → 등록
```

선언에 B가 먼저 나와도 호출은 A부터였다. 한 조건이 다른 조건의 실행 결과를 어딘가에 써 둔다고 가정하면 안 된다. `@ConditionalOnBean`으로 보는 빈 정의의 처리 순서는 [[자동 구성 원리#Q. 기본 빈의 조건을 먼저 검사하면 빈이 두 개 생길까?|자동 구성 사이의 순서]]로 따로 맞춘다.

### Q. 프로필과 설정값 중 무엇으로 빈을 고를까?
환경별로 빈 집합을 고를 때는 `@Profile`, 기능 하나를 설정값으로 켤 때는 `@ConditionalOnProperty`가 적합하다. 둘 다 컨텍스트 구성 시 평가하므로 실행 도중 값만 바꿔서는 기존 빈이 추가되거나 사라지지 않는다. 동적으로 전환하려면 등록된 빈이 실행 시점에 그 값을 읽게 한다.

지연 초기화는 이미 등록한 빈의 생성을 늦춘다. [[자동 구성 원리#사용자 빈이 자동 기본 빈의 등록에 미치는 영향|customWorker 등록 실측]]에서 활성 프로파일을 바꾼 시점은 첫 객체 생성 전이었다. 컨텍스트는 이미 구성됐으므로 `customWorker` 정의는 추가되지 않았다.

### Q. 조건에서 `getBean()`으로 객체를 조회하면 무엇이 문제일까?
아직 처리되지 않은 정의는 보이지 않고, 등록한 빈은 `getBean()` 호출로 너무 일찍 생성될 수 있다. 조건은 메타데이터만 보고 판정한다. Boot는 `@ConditionalOnBean`과 `@ConditionalOnMissingBean`을 사용자 빈 정의 뒤에 처리되는 자동 구성에서 쓰도록 권장한다.

### Q. 조건이 거짓이면 설정 클래스의 모든 빈이 빠질까?
`@Bean` 메서드 한 개의 조건이 거짓이어도 같은 설정 클래스에서 조건을 통과한 다른 메서드는 빈을 등록할 수 있다. 반면 스캔 중 `@Component` 클래스 자체의 조건이 맞지 않으면 그 클래스는 빈 후보에서 빠진다.

### Q. `ApplicationContextRunner`에서만 빈이 빠진다면?
기본 러너가 Boot의 설정 파일을 읽었는지부터 확인한다. Boot 4.2.1에서 클래스패스의 `application.properties`에 `test.feature=true`를 두었다. 같은 설정 클래스에서 `@ConditionalOnProperty(name = "test.feature", havingValue = "true")`로 기능 빈을 등록했다.

| 실행 방법 | 환경에서 읽은 값 | 기능 빈 |
|---|---|---|
| 기본 러너 | 없음 | 제외 |
| 설정 파일 초기화기 추가 | `true` | 등록 |
| 러너에 값 직접 지정 | `true` | 등록 |
| 앱 기동 | `true` | 등록 |

둘째 행은 러너에 `withInitializer(new ConfigDataApplicationContextInitializer())`를 붙였다. 셋째 행의 `withPropertyValues("test.feature=true")`는 조건 자체를 시험한다. 실제 파일에서 그 값을 불러왔는지까지 확인하려면 초기화기를 붙이거나 넷째 행처럼 `SpringApplication.run()`으로 기동한다.

속성의 출처가 Config Data라면 실제 기동에서 값을 읽은 경로도 확인한다. [[외부 설정과 ConfigurationProperties#설정 위치를 같은 그룹으로 묶으면 어느 파일이 이길까?|같은 활성 프로파일에서 설정 위치만 비교한 예]]에서는 `SpringApplication`으로 시작해 최종값과 파일을 대조했다.

## 관련 개념

- [자동 구성 원리](../Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Bean 정의 방법 비교](Bean%20정의%20방법%20비교.md)
- [외부 설정과 ConfigurationProperties](외부%20설정과%20ConfigurationProperties.md) — 목록의 각 원소가 어떤 프로퍼티 키에서 왔는지, 설정 소스를 바꾸면 어떤 원소가 사라지는지 대조한다.
- [ApplicationContext](../IoC와%20DI/ApplicationContext.md)

## 참고 자료

조건 평가는 Spring Framework 7.0·7.0.9·7.1.1, 프로파일 조합은 7.1.0·7.1.1 기준이다. 자동 구성은 Boot 4.1.1, 속성 조건은 4.1.1·4.2.0·4.2.1을 다룬다.

### 조건 평가 시점과 프로파일

- [ConfigurationPhase 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/context/annotation/ConfigurationCondition.ConfigurationPhase.html) — parse/register 단계 차이.
- [ConditionEvaluator 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/annotation/ConditionEvaluator.java) — 평가 단계 일치 여부와 조건 정렬·단락 평가.
- [Framework 7.1.0 `@Profile`](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/annotation/Profile.java) — 프로파일 배열의 OR와 프로파일 논리식.
- [ProfileCondition 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/annotation/ProfileCondition.java) — 일반 Condition 구현.
- [자동 구성](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html) — 빈 조건의 권장 위치와 순서.
- [Framework AOT](https://docs.spring.io/spring-framework/reference/core/aot.html) — AOT 빌드 시 빈 집합 결정.

### 속성값 비교와 테스트 설정

- [ConditionalOnProperty API](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/condition/ConditionalOnProperty.html) — havingValue·matchIfMissing·다중 이름·컬렉션 속성의 한계.
- [OnPropertyCondition 4.2.1](https://github.com/spring-projects/spring-boot/blob/v4.2.1/core/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/condition/OnPropertyCondition.java#L155-L176) · [StringToBooleanConverter 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java/org/springframework/core/convert/support/StringToBooleanConverter.java#L24-L44) — 문자열 조건과 Boolean 변환의 공백 처리.
- [OnPropertyCondition 4.2.0 소스](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/condition/OnPropertyCondition.java#L154-L175) — 지정 키의 존재와 값 비교.
- [ConditionalOnBooleanProperty API](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/condition/ConditionalOnBooleanProperty.html) — Boot 3.5 도입과 기본 `true`·누락 조건.
- [Boot 테스트 유틸리티](https://docs.spring.io/spring-boot/reference/testing/test-utilities.html) — 설정 파일을 테스트 환경에 넣는 `ConfigDataApplicationContextInitializer`.
