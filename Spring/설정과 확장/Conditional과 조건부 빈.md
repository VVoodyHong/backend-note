---
category: "Spring/설정과 확장"
tags: ["spring", "conditional", "bean", "configuration"]
updated: 2026-12-01
---

# Conditional과 조건부 빈

## 핵심 정의
`@Conditional`은 Spring Framework 4부터 설정 클래스, `@Bean` 메서드, `@Component` 클래스의 등록에 조건을 붙이는 기능이다. 구현한 `Condition`이 메타데이터와 환경을 평가해 `true`를 반환하면 등록을 계속한다. 어떤 빈이 빠졌다면 조건의 결과와 함께 설정 파싱 또는 빈 등록 중 어느 단계에서 평가했는지 본다.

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

- `ConditionContext`: `BeanDefinitionRegistry`, `Environment`(프로퍼티/프로파일 조회), `ResourceLoader`, `ClassLoader`에 접근할 수 있는 창구.
- `AnnotatedTypeMetadata`: 조건이 붙은 대상(클래스 또는 메서드)의 애노테이션 정보.

커스텀 조건 예시:

```java
public class OnLinuxCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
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

ProfileCondition은 ConfigurationCondition이 아닌 일반 Condition이다. 단계 미지정 시 평가기는 대상이 설정 클래스 후보인지 등에 따라 parse/register 단계를 추론하며 일반 Condition은 해당 평가 단계에서 적용될 수 있다. @Profile에 고정된 PARSE_CONFIGURATION 속성이 있는 것은 아니다.

### 조건의 논리 결합

@Conditional({A.class, B.class}) 또는 여러 합성 애노테이션으로 조건을 모으면 기본적으로 AND로 결합된다. 클래스 레벨 조건과 메서드 레벨 조건이 함께 있으면 두 조건 모두 참이어야 빈이 등록된다. `AnyNestedCondition`, `NoneNestedCondition` 같은 Spring Boot 제공 헬퍼 클래스를 상속하면 OR/NOT 조합의 커스텀 조건도 만들 수 있다.

## 실무 관점

기능 스위치에 `test.feature=enabled`를 입력하면 기본 `@ConditionalOnProperty` 조건은 통과한다. `true`를 명시한 기능 스위치에서는 입력 오타와 실제 활성화를 구분할 수 있다.

| 프로퍼티 값 | 기본 조건 | true 요구 |
|---|---|---|
| 누락 | 제외 | 제외 |
| `false` | 제외 | 제외 |
| `true` | 등록 | 등록 |
| `enabled` | 등록 | 제외 |

마지막 열은 `@ConditionalOnProperty`의 `havingValue`를 `"true"`로 지정한 경우다. Boot 3.5 이상에서는 기본 `@ConditionalOnBooleanProperty`도 같은 결과를 낸다. `matchIfMissing`으로 누락 시 동작을 바꿀 수 있다. 여러 `name`은 모두 만족해야 하며, 부모 키 조건으로 `values[0]` 같은 컬렉션 원소의 존재를 검사할 수 없다.
- AOT 모드에서는 빈 존재를 결정하는 프로파일·조건부 속성을 **빌드 시점**에 평가한다. 실행 때 속성만 변경하여 빈 집합을 바꿀 수 있다고 가정하지 않는다. 이미 선택된 빈의 일반 런타임 값 바인딩과는 구분한다. [[Spring AOT와 네이티브 이미지]] 참고.

- 프로파일은 환경별 빈 집합을, 속성 조건은 기능별 설정을 표현할 때 사용한다. 예를 들어 운영에서 모의 결제를 끄려는 경우 `@Profile({"prod", "!mock"})`와 `@Profile("prod & !mock")`는 다르다. Framework 7.1.0에서 `local`만 활성화하면 앞의 빈은 `!mock` 때문에 등록되고 뒤의 빈은 제외됐다. `prod`와 `mock`을 함께 켜도 앞의 빈은 `prod` 때문에 등록됐다. 배열은 대안 중 하나, 표현식의 `&`는 두 조건 모두를 검사한다.
- 일반 Condition에 REGISTER_BEAN이라는 고정 기본값이 있다고 가정하지 않는다. 단계가 중요한 조건은 ConfigurationCondition을 구현하고 평가 위치를 확인한다. 존재하지 않을 수 있는 타입은 별도 조건부 설정 클래스로 격리한다.
- `Condition.matches()` 안에서 외부 API 호출이나 DB 조회 같은 무거운 연산을 하면, 컨텍스트 파싱마다(설정 클래스/빈 후보 개수만큼) 반복 호출되어 부팅 시간이 비정상적으로 늘어난다. 조건 판단에 필요한 값은 `Environment`나 이미 로딩된 메타데이터 수준으로 한정하는 것이 원칙이다.
- 조건부 빈이 많아질수록 "왜 이 빈이 등록 안 됐는지" 추적이 어려워진다(자동 구성 맥락의 진단 방법은 [[자동 구성 원리]] 참고). 사용자 코드에서도 조건이 3개 이상 겹치는 빈은 조건 자체를 하나의 이름 있는 커스텀 애노테이션으로 합성해 의도를 드러내는 것이 유지보수에 유리하다.
- 테스트에서는 `ApplicationContextRunner`(Spring Boot Test)로 특정 프로퍼티/클래스패스 조건을 흉내 내어 조건부 빈이 예상대로 등록/제외되는지 검증할 수 있다.

## 심화 Q&A

### Q. 설정 클래스를 해석할 때와 빈을 등록할 때를 어떻게 구분하는가?
A. `ConfigurationPhase`의 `PARSE_CONFIGURATION`은 설정 클래스 파싱을 막을 수 있고 `REGISTER_BEAN`은 파싱 뒤 등록 단계에서 적용된다. 파싱 전에 제외해야 하는 선택 의존성을 너무 늦게 검사하면 메타데이터 해석 중 오류가 날 수 있다. 반대로 @Bean 메서드 조건에 parse 전용 조건을 잘못 쓰면 등록 단계에서 평가되지 않을 수 있다. 단계뿐 아니라 애노테이션을 클래스와 메서드 중 어디에 붙였는지 함께 봐야 한다.

### Q. 여러 `@Conditional` 계열 애노테이션이 하나의 빈에 걸려 있을 때 평가 순서와 short-circuit(단락 평가) 여부는 어떻게 되는가?
A. 한 등록 지점에 붙인 조건은 모두 참이어야 한다. 클래스 A가 있고 빈 B도 있어야 등록되는 예에서 A가 없으면 결과는 이미 거짓이다. 스프링은 조건을 정렬해 확인하다가 거짓을 만나면 나머지 평가를 생략할 수 있다.

조건끼리 실행 부수 효과에 의존하게 작성하지 않는다. 특히 `@ConditionalOnBean`은 그 시점까지 등록된 빈 정의를 보기 때문에, 의존하는 자동 구성 사이의 등록 순서도 맞춰야 한다.

### Q. `@Profile`과 `@ConditionalOnProperty`는 기능적으로 비슷해 보이는데 언제 무엇을 선택해야 하는가?
A. 프로파일은 환경별 빈 집합을, OnProperty는 기능별 구성 값을 표현할 때 유용하다. 둘 다 기본적으로 컨텍스트 구성 시 평가한다. 실행 중 프로퍼티만 바꿔 기존 빈이 자동 생성·삭제되는 기능 플래그가 되는 것은 아니다. 동적 전환이 필요하면 런타임 전략이나 명시적 재구성 기능을 별도로 설계한다.

### Q. `Condition` 구현체 안에서 다른 빈의 존재 여부를 확인하려고 `context.getBeanFactory()`로 직접 조회하면 어떤 위험이 있는가?
A. 아직 처리되지 않은 빈 정의는 보이지 않으며 getBean으로 인스턴스를 요청하면 조기 생성까지 유발할 수 있다. 조건은 빈 인스턴스와 상호작용하지 말고 메타데이터 수준으로 판단한다. Boot는 OnBean/MissingBean을 사용자 정의 뒤에 처리되는 자동 구성 클래스에서 쓰도록 권고하며, 자동 구성 간 의존에는 after/before를 지정한다.

### Q. 조건 평가가 컴포넌트 스캔 대상 클래스(`@Component`)와 `@Configuration`의 `@Bean` 메서드에서 동일하게 동작하는가?
A. 메커니즘은 같지만 적용 위치가 다르다. `@Component` 클래스에 붙은 조건은 컴포넌트 스캔 과정에서 후보 클래스를 걸러내는 데 쓰이고, `@Bean` 메서드에 붙은 조건은 이미 파싱된 설정 클래스 내부에서 개별 메서드 단위로 걸러낸다. 실무 영향은, 조건에 걸려 스킵된 `@Component` 클래스는 스캔 로그나 진단 도구에서 아예 후보 목록에 없던 것처럼 보이는 반면, 스킵된 `@Bean` 메서드는 설정 클래스 자체는 정상 파싱됐다는 것이 확인 가능해 원인 추적 난이도에 차이가 있다는 점이다.

### Q. `ApplicationContextRunner`로 조건부 빈을 테스트할 때 실제 애플리케이션 부팅과 다르게 나올 수 있는 부분은 무엇인가?
A. `ApplicationContextRunner`는 주어진 설정과 속성만으로 컨텍스트를 만든다. 운영 환경에서 다른 자동 구성이나 사용자 설정이 같은 타입의 빈을 등록하면 테스트와 다른 조건 결과가 나올 수 있다. 참조하는 클래스패스와 속성 조합에 더해 조건이 보는 빈 정의도 함께 재현한다.

## 관련 개념

- [자동 구성 원리](../Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Bean 정의 방법 비교](Bean%20정의%20방법%20비교.md)
- [Bean 생명주기](../IoC와%20DI/Bean%20생명주기.md)
- [ApplicationContext](../IoC와%20DI/ApplicationContext.md)

## 참고 자료

적용 범위: Spring Framework 7.0·7.0.9의 조건 평가와 7.1.0의 프로파일 조합, Boot 4.1.1 자동 구성.

- [Framework 7.1.0 `@Profile`](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/annotation/Profile.java) — 프로파일 배열의 OR와 프로파일 논리식.
- [ConditionEvaluator 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/main/spring-context/src/main/java/org/springframework/context/annotation/ConditionEvaluator.java) — 단계 추론·조건 정렬·단락 평가.
- [ProfileCondition 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/main/spring-context/src/main/java/org/springframework/context/annotation/ProfileCondition.java) — 일반 Condition 구현.
- [ConfigurationPhase API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/ConfigurationCondition.ConfigurationPhase.html) — parse/register 단계 차이.
- [자동 구성](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html) — 빈 조건의 권장 위치와 순서.
- [ConditionalOnProperty API](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/condition/ConditionalOnProperty.html) — havingValue·matchIfMissing·다중 이름·컬렉션 속성의 한계.
- [ConditionalOnBooleanProperty API](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/condition/ConditionalOnBooleanProperty.html) — Boot 3.5 도입과 기본 `true`·누락 조건.
- [Framework AOT](https://docs.spring.io/spring-framework/reference/core/aot.html) — AOT 빌드 시 빈 집합 결정.
