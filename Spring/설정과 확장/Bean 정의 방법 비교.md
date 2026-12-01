---
category: "Spring/설정과 확장"
tags: ["spring", "bean", "configuration", "beandefinition"]
updated: 2026-12-01
---

# Bean 정의 방법 비교

## 핵심 정의
빈 정의(`BeanDefinition`)는 Spring이 어떤 빈을 어떻게 만들지 `BeanFactory`에 전달하는 메타데이터다. XML의 `<bean>`, `@Component`를 찾는 컴포넌트 스캔(component scan), `@Configuration`의 `@Bean` 메서드는 각각 다른 입력에서 이 정의를 만든다.

코드로 등록할 때는 `BeanDefinitionRegistryPostProcessor`, `ImportBeanDefinitionRegistrar` 또는 함수형 빈 등록(functional bean registration)을 쓸 수 있다. 이미 작성한 클래스에서 빈 후보를 찾는 경우와 외부 라이브러리 객체의 생성 방법을 지정하는 경우처럼, 어디서 정의를 만들고 언제 등록해야 하는지에 따라 선택이 달라진다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 빈 정의를 등록한 뒤 객체를 만드는 시점
    accDescr: XML·스캔·Bean 메서드 등의 입력은 빈 정의로 등록된다. 일반 싱글톤은 기동 중에, 지연 싱글톤이나 프로토타입은 의존성을 해석하거나 조회하는 시점에 만들어질 수 있다.
    A["XML · 스캔<br/>@Bean"] --> F["빈 정의 등록"]
    B["정의 후처리기<br/>함수형 등록"] --> F
    F -->|일반 싱글톤| G["기동 중 생성"]
    F -->|지연 · 프로토타입| H["필요할 때 생성<br/>재사용은 스코프에 따름"]
```

| 정의 방식 | 컨테이너에 등록하는 시점 |
|---|---|
| XML | 설정 파일을 읽을 때 |
| 컴포넌트 스캔 | 클래스패스에서 후보를 찾을 때 |
| `@Bean` | 설정 클래스와 조립 코드를 해석할 때 |
| 정의 후처리기 | 빈 팩토리 후처리 단계 |
| 함수형 등록 | 컨텍스트 구성 코드가 공급 함수를 등록할 때 |

기존 XML은 프로파일로 나눌 수 있다. 스캔 대상과 `@Bean`에는 `@Conditional` 또는 `@Profile`로 조건을 둔다. 후처리기나 함수형 등록에서는 등록 코드가 조건을 판정한다. 직접 수정할 수 없는 외부 클래스의 조립 방법은 `@Bean`으로 표현할 수 있다.

위에서 정의를 등록하는 단계와 실제 객체를 만드는 단계가 나뉜다. 지연 싱글톤도 다른 일반 싱글톤의 필수 의존성이라면 그 빈을 생성하는 동안 함께 만들어진다.

표의 정의 후처리기는 `BeanDefinitionRegistryPostProcessor`를 가리킨다. 컴포넌트 스캔은 보통 ASM으로 클래스 메타데이터를 읽는다. XML에서 지정한 클래스나 `@Bean` 메서드를 호출할 때는 리플렉션을 사용할 수 있다. 함수형 등록에서 `Supplier`가 객체를 직접 만들어도 후처리와 AOT 지원 범위는 따로 확인한다.

### `@Configuration`의 full mode와 lite mode

`@Configuration(proxyBeanMethods = true)`(기본값)는 설정 클래스를 CGLIB로 서브클래싱해, 같은 클래스 안에서 `@Bean` 메서드를 직접 호출해도 매번 새 인스턴스를 만들지 않고 컨테이너에서 해당 빈의 scope에 맞게 조회하도록 가로챈다.

```java
@Configuration // proxyBeanMethods 기본값 true
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new DriverManagerDataSource("jdbc:h2:mem:orders");
    }

    @Bean
    public JdbcTemplate jdbcTemplate() {
        return new JdbcTemplate(dataSource()); // 프록시가 가로채 싱글톤 dataSource 반환
    }
}
```

Framework 7.1.0에서 `DataSource` 빈과 `JdbcTemplate.getDataSource()`가 같은 객체인지 비교했다. 아래 호출 횟수는 `dataSource()` 메서드 본문이 실행된 횟수다.

| 설정과 연결 방식 | 본문 호출 | 같은 객체 |
|---|---:|---|
| full, 메서드 직접 호출 | 1회 | 예 |
| lite, 메서드 직접 호출 | 2회 | 아니요 |
| lite, 파라미터 주입 | 1회 | 예 |

lite 모드에서는 설정 클래스의 메서드를 그대로 호출하므로 위 예는 새 데이터소스를 하나 더 만든다. 메서드가 커넥션 풀을 만드는 코드라면 두 풀로 갈라질 수 있다. 다음처럼 `JdbcTemplate` 빈만 바꾸면 두 모드에서 모두 등록된 빈을 받는다. `dataSource()` 정의는 위와 같다.

```java
@Configuration(proxyBeanMethods = false)
public class AppConfig {
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) { // 파라미터 주입으로 대체
        return new JdbcTemplate(dataSource);
    }
}
```

### 함수형 빈 등록

Spring 5부터 `GenericApplicationContext`의 `registerBean(...)`으로 컴포넌트 스캔 없이 `BeanDefinition`을 등록할 수 있다. Spring의 AOT 처리는 빌드 시점에 구성 모델을 분석해 런타임에 사용할 빈 등록 코드를 생성한다.

## 실무 관점

- 자신이 소유한(직접 작성한) 클래스는 `@Component`/`@Service`/`@Repository`로, 외부 라이브러리 클래스나 조건에 따라 다른 구현체를 만들어야 하는 경우는 `@Configuration` + `@Bean`으로 등록하는 것이 관례다.
- 컴포넌트 스캔은 편하지만 스캔 범위(`@ComponentScan(basePackages = ...)`)가 넓어질수록 부팅 시 클래스패스 탐색 비용이 커진다. 대규모 모놀리식 서비스에서는 스캔 범위를 세분화하거나 명시적 `@Import`로 필요한 설정만 로딩하는 편이 부팅 시간에 유리하다.
- `proxyBeanMethods = true`(기본값)는 안전하지만 CGLIB 프록시 생성 비용이 있다. 설정 클래스 내부에서 `@Bean` 메서드 간 직접 호출이 없다면 `proxyBeanMethods = false`로 명시해 부팅 시간을 아낄 수 있다. Spring Boot 자동 구성 클래스 다수도 이미 lite mode로 작성되어 있다.
- **lite mode에서 `@Bean` 호출** — `proxyBeanMethods=false` 설정에서 다른 `@Bean` 메서드를 직접 부르면 일반 Java 메서드로 실행돼 새 인스턴스가 만들어질 수 있다. 관리 중인 빈을 받으려면 파라미터로 주입한다.
- **팩토리 메서드의 반환 타입**: 생성 전 타입 예측에는 `@Bean` 메서드의 선언된 반환 타입이 중요하다. `Api service()`가 실제로 `ApiImpl`을 반환해도 아직 생성하지 않은 빈을 `ApiImpl`로 찾으면 후보에서 빠질 수 있고, 생성 뒤에는 결과가 달라질 수 있다. 호출자는 인터페이스로 의존해도 되지만 구현 타입·다른 인터페이스로도 조회할 빈의 팩토리 반환 타입은 충분히 구체적으로 선언한다. 기동 순서를 바꿔 우연히 주입되게 만드는 방식으로 해결하지 않는다.
- Spring AOT는 컴포넌트 스캔도 빌드 시점에 처리한다. 명시적 @Bean/Supplier만 쓰면 자동으로 네이티브 호환성이 좋아지는 것은 아니다. 빈 타입·등록 경로가 분석 가능해야 하며 임의 Supplier의 동작이나 런타임에 달라질 빈 집합은 별도 제약이 있다. 힌트는 리플렉션·리소스 접근을 지원하지만 빌드 시 제외된 빈을 되살리지 않는다.
- `BeanDefinitionRegistryPostProcessor`는 매우 강력하지만 컨테이너 초기화 순서에 개입하기 때문에, 애플리케이션 코드에서 직접 쓰기보다는 프레임워크/라이브러리 확장 지점으로 남겨두는 것이 안전하다.

## 심화 Q&A

### Q. `proxyBeanMethods = true`와 `false`의 성능 차이는 실제로 어느 정도이고, 언제 `false`를 선택해야 하는가?
A. `true`는 설정 클래스마다 CGLIB 서브클래스를 생성하는 비용이 추가되며, `@Bean` 메서드 개수와 설정 클래스 개수가 많을수록 부팅 시간에 누적된다. 대부분의 단일 애플리케이션에서는 체감하기 어려운 수준이지만, 자동 구성 클래스가 수백 개 로딩되는 Spring Boot 자체 내부에서는 의미 있는 차이가 된다. `@Bean` 메서드 간 자바 메서드 호출로 의존을 표현하지 않고 항상 파라미터 주입을 쓰는 팀 컨벤션이라면 `false`로 명시해 프록시 생성 자체를 없애는 것이 합리적이다.

### Q. 컴포넌트 스캔과 명시적 `@Bean` 등록을 함께 쓸 때 같은 타입의 빈이 중복 등록되면 어떤 일이 벌어지는가?
A. 이름 충돌은 등록 경로에 따라 스캔 충돌 예외나 `BeanDefinitionOverrideException` 등으로 나타날 수 있다. Boot는 기본적으로 빈 정의 덮어쓰기를 허용하지 않는다. 이름이 다르고 타입만 같으면 여러 빈을 등록할 수 있다.

Framework 7.0.9·7.1.0에서 단일 빈을 주입할 때는 `@Qualifier`로 후보를 좁힌다. 유일한 `@Primary`가 있으면 그 빈을, 없으면 유일하게 남은 정규 후보(`@Fallback`이 아닌 빈)를 선택할 수 있다. Java 파라미터 이름으로 일치시키려면 `-parameters`가 필요하다. 하나를 고를 수 없으면 `NoUniqueBeanDefinitionException`이 발생한다.

`List<T>`는 조건에 맞는 `@Primary`·`@Fallback` 빈을 함께 담으며 `@Order`로 순서를 정한다.

### Q. XML 기반 설정은 완전히 사라졌는가, 여전히 남아 있는 사용처가 있는가?
A. 신규 프로젝트에서는 사실상 쓰이지 않지만, XML은 여전히 Spring Framework가 지원하는 설정 방식이며 레거시 시스템 마이그레이션이나 일부 인프라 설정(예: 특정 배치 프레임워크의 잡 정의)에서 남아 있는 경우가 있다. `@ImportResource`로 XML 설정을 자바 기반 설정과 혼용할 수 있어, 점진적 마이그레이션 경로로 활용된다.

### Q. 기능을 켤 때 빈을 더하는 것과 전체 빈 정의를 후처리하는 것은 어떻게 다른가?
A. 라이브러리 사용자가 `@EnableReports`를 붙인 경우에만 리포트 빈을 추가하고 싶다면 그 애노테이션에서 `@Import`로 `ImportBeanDefinitionRegistrar`를 연결한다. 등록의 출발점은 기능을 켠 설정 클래스다.

빈을 만들기 전에 컨테이너의 기존 정의를 찾아 수정하거나 여러 정의를 더 등록해야 한다면 `BeanDefinitionRegistryPostProcessor`가 그 목록을 받는다. 어느 설정이 자신을 import했는지와 독립적으로 전체 레지스트리를 다루는 단계다.

### Q. AOT 처리와 네이티브 이미지 빌드에서 왜 함수형 등록이나 명시적 `@Bean`이 컴포넌트 스캔보다 유리한가?
A. 컴포넌트 스캔은 주로 ASM으로 클래스 메타데이터를 읽으며 곧바로 전부 리플렉션 로딩하는 방식은 아니다. Spring AOT는 빈 정의와 조건을 빌드 시 처리하고 인스턴스 생성·주입 코드를 생성한다. 일반 애플리케이션 빈을 모두 생성해 서버 전체를 실행하는 과정은 아니며 일부 인프라 빈은 필요하다. 런타임 리플렉션이 남는 경로는 RuntimeHints로 지원한다. 중요한 것은 설정 형식보다 분석 가능한 빈 정의와 빌드 때 확정되는 빈 집합이다.

### Q. 같은 인터페이스 타입의 빈을 XML, `@Component`, `@Bean` 세 가지 방식으로 동시에 등록하도록 설정이 뒤섞여 있다면 어떤 문제가 생기고 어떻게 진단하는가?
A. 먼저 이름 충돌과 조건부 등록 여부를 확인한다. `ApplicationContext`의 `getBeanDefinitionNames()`로 실제 등록 이름을 열거하고, Actuator의 `beans` 응답에서 빈의 타입과 정의 리소스를 확인한다. 스캔과 명시적 등록이 같은 역할을 하는지, 각 빈을 서로 다른 용도로 의도했는지는 그 결과로 판단한다.

## 관련 개념

- [Bean 생명주기](../IoC와%20DI/Bean%20생명주기.md)
- [Bean 스코프](../IoC와%20DI/Bean%20스코프.md)
- [자동 구성 원리](../Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Conditional과 조건부 빈](Conditional과%20조건부%20빈.md)

## 참고 자료

적용 범위: Spring Framework 7.0.9·7.1.0의 빈 정의·후보 선택과 Spring AOT 처리.

- [Lazy-initialized Beans](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-lazy-init.html) — 일반 싱글톤이 요구하는 지연 빈의 생성 시점.
- [Java 설정 기본 개념](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html) — full/lite 구성과 직접 호출.
- [Framework 7.0.9의 @Bean 고정 문서](https://github.com/spring-projects/spring-framework/blob/v7.0.9/framework-docs/modules/ROOT/pages/core/beans/java/bean-annotation.adoc) — @Bean 선언 반환형과 생성 전 타입 예측의 경계.
- [Primary and Fallback 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/annotation-config/autowired-primary.adoc) — 단일 주입의 `@Primary`·`@Fallback` 선택.
- [Autowired Qualifiers 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/annotation-config/autowired-qualifiers.adoc) — 후보 범위와 이름 매칭 및 Java 파라미터 이름 조건.
- [Autowired 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/annotation-config/autowired.adoc) — 목록 주입과 `@Order`.
- [Spring AOT](https://docs.spring.io/spring-framework/reference/core/aot.html) — 빈 정의 처리·조건 고정·생성 코드와 힌트.
- [사용자 자동 구성](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html) — 자동 구성의 빈 조건과 사용자 설정.
