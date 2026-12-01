---
category: "Spring/설정과 확장"
tags: ["spring", "spring-boot", "configuration", "validation"]
aliases: ["ConfigurationProperties", "외부화 설정", "Externalized Configuration"]
updated: 2026-12-01
---

# 외부 설정과 ConfigurationProperties

## 핵심 정의
외부화 설정(Externalized Configuration)은 같은 애플리케이션으로 실행 환경마다 다른 설정값을 사용하는 방식이다. Spring의 `Environment`는 여러 프로퍼티 소스(Property Source)를 우선순위에 따라 읽는다. Spring Boot의 `@ConfigurationProperties`는 관련 값을 지정된 타입의 설정 객체로 묶고 변환·검증한다. `@Value`는 개별 값과 표현식을 주입할 때 쓴다.

예를 들어 HTTP 타임아웃을 적용하려면 어느 프로퍼티 소스에서 값이 왔는지, 설정 객체에 어떤 값이 바인딩됐는지, 클라이언트 생성 코드가 그 값을 사용하는지까지 확인한다.

## 동작 원리 / 구조

### 주소 하나만 설정하면 어떤 값이 채워지는가?

설정 파일에 주소 하나만 넣어 클라이언트 빈을 시작해 보자.

```properties
app.client.base-url=https://api.example.com
```

Boot 4.1.1과 4.2.0에서 [[#불변 설정 객체와 기동 시 검증|예제의 설정 record]]에 바인딩하면 주소는 입력한 URI, 연결 대기 시간은 2초, 최대 동시 요청 수는 32가 됐다. 여기에 `app.client.max-in-flight=0`만 더하면 검증 오류로 기동이 실패했다. 제약 검증에는 `spring-boot-starter-validation`이 필요하다.

### 설정값의 출처와 우선순위

Boot 4.1.1에서 흔히 쓰는 운영 입력을 낮은 순서부터 요약하면 다음과 같다. JNDI·Servlet 초기화 값·테스트·Devtools 등 전체 목록은 공식 문서를 따른다.

1. `SpringApplication`의 `setDefaultProperties(...)`로 제공한 기본값
2. Config Data에 해당하는 `application.properties`, YAML 및 import
3. 운영체제 환경 변수
4. `-D`로 전달한 Java 시스템 프로퍼티
5. `SPRING_APPLICATION_JSON`
6. 명령행 인자 `--…`(명령행 바인딩을 활성화한 경우)

같은 위치의 `.properties`와 YAML이 함께 있으면 `.properties`가 우선한다. 기본 검색에서는 외부 설정 파일이 JAR 내부보다, 같은 위치 그룹에서는 프로파일별 파일이 일반 파일보다 우선한다. 같은 그룹의 여러 활성 프로파일이 같은 키를 설정하면 뒤에 나열한 프로파일의 값이 우선한다. import·location 그룹을 지정했다면 해당 규칙도 함께 적용한다.

`spring.config.location`은 기본 검색 위치를 **교체**하고, `spring.config.additional-location`은 위치를 **추가**한다. 둘은 설정 파일을 찾기 전에 읽으므로 환경 변수·시스템 프로퍼티·명령행처럼 초기 입력으로 전달한다.

### 설정 가져오기와 wildcard

`spring.config.import`는 가져온 값을 선언한 문서의 값보다 우선 적용한다. 같은 문서의 import 목록 안에서는 뒤 위치가 우선한다. 상대 경로는 그 import를 선언한 파일을 기준으로 해석한다. 활성 프로파일의 파일 변형도 함께 읽으며, `spring.config.activate.on-profile`로 조건이 붙은 문서의 import는 해당 문서가 활성일 때 처리한다.

`optional:`은 설정 파일이나 검색 위치의 부재를 허용한다. 파일이 존재하면 구문 오류처럼 읽기에 실패한 이유는 여전히 기동에 영향을 준다. `file:/etc/myapp/*/extra.properties`처럼 외부 wildcard를 `spring.config.import` 또는 검색 위치에 사용하면 일치 경로를 절대 경로의 사전순으로 읽는다. 필수 wildcard와 일치하는 파일이 하나도 없으면 기동이 실패한다. 디렉터리 형태의 클래스패스에서는 동작한 `classpath:` wildcard도 JAR 내부 디렉터리에서는 실패할 수 있으므로 배포 환경에서는 `file:` 외부 경로를 사용한다.

### 불변 설정 객체와 기동 시 검증

```java
import java.net.URI;
import java.time.Duration;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.context.annotation.Configuration;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties("app.client")
public record ClientProperties(
        @NotNull URI baseUrl,
        @DefaultValue("2s") Duration connectTimeout,
        @DefaultValue("32") @Min(1) int maxInFlight) {
}

@Configuration(proxyBeanMethods = false)
@EnableConfigurationProperties(ClientProperties.class)
class ClientConfiguration {
}
```

```yaml
app:
  client:
    base-url: https://api.example.com
    connect-timeout: 2s
    max-in-flight: 32
```

위 YAML의 `2s`를 시스템 프로퍼티 `-Dapp.client.connect-timeout=3s`가 덮어쓴다. 이어 명령행 인자 `--app.client.connect-timeout=1s`가 우선하므로, 명령행 속성이 활성화된 기본 구성에서는 `ClientProperties.connectTimeout()`에 1초가 바인딩된다. HTTP 클라이언트까지 적용하는 코드는 이 바인딩 이후에 실행된다.

단일 생성자나 일반 record는 생성자 바인딩(Constructor Binding)을 사용할 수 있다. 등록은 `@EnableConfigurationProperties` 또는 `@ConfigurationPropertiesScan`으로 한다. 같은 타입을 `@Component` 등 일반 빈 생성 경로로도 중복 등록하지 않는다. 일반 클래스의 생성자 매개변수 이름에는 `-parameters` 컴파일 설정을 확인한다.

처음의 한 줄 입력으로 돌아가면 record의 `connectTimeout()`은 2초를 반환한다. 그 기본값이 실제 프로퍼티 소스에도 들어갔는지는 같은 컨텍스트에서 조회할 수 있다.

```java
environment.getProperty("app.client.connect-timeout"); // null
```

따라서 이 키의 존재를 요구하는 `@ConditionalOnProperty` 빈은 등록되지 않는다.

## 실무 관점

- **완화된 바인딩(Relaxed Binding)**: YAML은 `connect-timeout`처럼 kebab-case로 작성한다. 환경 변수는 점을 밑줄로, 하이픈은 제거하고 대문자로 바꿔 `APP_CLIENT_CONNECTTIMEOUT`으로 표현한다. 임의로 `CONNECT_TIMEOUT`을 넣어 같은 키라고 가정하지 않는다.
- **단위**: `Duration`의 단위 없는 숫자는 기본 밀리초다. `2s`, `500ms`처럼 명시하고 기존 숫자 타입에서 변경할 때 의미가 달라지지 않는지 검사한다.
- **컬렉션 병합**: 높은 우선순위의 리스트는 낮은 리스트 전체를 교체한다. Map은 여러 소스의 항목을 합치며 같은 세부 프로퍼티는 우선순위로 결정한다. 값이 객체인 Map에서는 같은 키 아래의 서로 다른 필드도 병합된다. Boot 4.1.1·4.2.0에서 `SPRING_APPLICATION_JSON`의 `[]`는 기존 리스트를 비웠고, `{}`는 다른 소스에 실제 하위 키가 있는 Map의 항목을 유지했다.
- **Map 키 보존**: `/tenant-a` 같은 키는 YAML에서 `"[/tenant-a]"`처럼 대괄호와 따옴표로 보존한다. 점이 있는 `a.b`는 `Map<String, String>`에서는 그대로 남지만 `Map<String, Object>`에서는 중첩 구조로 해석될 수 있어 `"[a.b]"`가 필요하다. 환경 변수에서 바인딩한 Map 키는 소문자로 변환되므로 대소문자를 구분하는 외부 식별자에는 파일·JSON 등 원래 키를 보존할 입력을 사용한다.
- **JSON의 null 처리 변경**: Jackson 3을 사용하면 Boot 4.1.1에서 `SPRING_APPLICATION_JSON`의 null은 누락으로 처리되어 낮은 우선순위 소스의 값을 사용한다. Boot 4.2.0은 파싱 결과의 null·빈 객체·빈 배열을 빈 문자열로 등록한다. Jackson 3과 Gson이 없는 경우의 기본 파서는 두 버전 모두 JSON의 null 토큰을 문자열 `"null"`로 읽는다. 값을 비우거나 기능을 끌 때는 실제 파서와 대상 타입의 바인딩을 확인하고, 기능 해제는 명시적인 활성화 속성으로 표현한다.
- **검증 범위**: 필수값과 숫자 범위뿐 아니라 양수 timeout·허용 URI scheme 등 업무상 제약도 필요하다. 중첩 객체 검증에는 `@Valid`, 중첩 객체 자체의 필수 여부에는 `@NotNull`을 별도로 적용한다. 선언한 제약을 바인딩 시 실제로 실행하는지 실패 기동 테스트로 확인한다.
- **진단과 비밀**: 값이 틀리면 최종값과 출처를 함께 확인한다. Actuator `env`·`configprops`는 인증·노출 정책 안에서 사용하고 비밀값을 로그에 출력하지 않는다. 프로파일은 비밀 저장소가 아니다.
- **갱신 경계** — 디스크 파일이나 환경 변수를 바꿨다고 기존 설정 객체와 클라이언트가 자동 재구성되지는 않는다. 메모리의 `MapPropertySource`에서 값이나 소스를 바꿔 새로 바인딩해도, 이미 컨테이너에 등록된 JavaBean·record 설정 객체는 기존 값을 유지한다. 실행 중 갱신은 [[Spring Cloud Config와 서비스 디스커버리]]의 지원 범위와 이미 실행 중인 작업의 설정 일관성을 따로 설계한다.
- **완화된 바인딩 캐시** — 기본적으로 불변 설정 소스의 바인딩 메타데이터를 캐싱한다. 가변 `MapPropertySource`에 `ConfigurationPropertyCaching`을 명시적으로 활성화하면 기존 키의 값은 최신 값을 읽어도, 새로 추가한 camelCase 키가 완화된 이름으로 즉시 탐색되지 않을 수 있다. `clear()`로 캐시를 비우면 다음 바인딩에서 키를 다시 찾는다.

## 심화 Q&A

### Q. 운영 YAML의 값과 실제 애플리케이션 값이 다른 이유는?
환경 변수·시스템 프로퍼티·명령행·외부 프로파일 파일 등이 덮어썼을 수 있다. 실제 시작 인자와 활성 프로파일, Config Data 위치·import, 사용자 PropertySource를 확인한다. 설정 파일 한 개를 읽어 최종값이라고 판단하지 않는다.

### Q. `@PropertySource`로 로깅이나 spring.main 설정을 추가하면 왜 늦을 수 있는가?
해당 프로퍼티 소스는 컨텍스트 refresh 중 추가되지만 일부 로깅·SpringApplication 설정은 그 전에 읽는다. 기동 초기부터 필요한 값은 Config Data나 초기 환경 입력으로 전달한다.

### Q. 생성자 바인딩 record에 서비스 빈을 같이 주입하면 되는가?
설정 바인딩 생성자는 프로퍼티 값을 받는 경계다. 다른 빈이 필요한 구성 로직은 설정 객체를 주입받는 별도 빈으로 옮긴다. 설정 객체가 인프라 초기화까지 수행하면 바인딩·검증·빈 생성 순서가 섞여 실패 원인을 찾기 어려워진다.

### Q. 설정 키 오타도 검증 애노테이션이 모두 잡아주는가?
Boot 4.2.0의 기본 `ignoreUnknownFields=true`에서는 알 수 없는 설정 키를 건너뛰므로 검증 애노테이션만으로 키 오타를 찾을 수 없다. 예제에서 `base-url`을 올바르게 설정해도 `app.client.conect-timeout=1s`처럼 타임아웃 이름만 틀리면 `connectTimeout`의 기본값 **2초**가 남는다. 같은 접두사에 `ignoreUnknownFields=false`를 적용하면 미바인딩 키를 보고하며 기동이 실패한다.

키를 올바르게 쓰고 값만 `app.client.connect-timeout=soon`으로 바꾸면 결과가 다르다. `Duration` 변환 자체가 실패하므로 기본 옵션에서도 기동이 실패한다. `@Min` 같은 값 검증, 알 수 없는 키 검사, 타입 변환은 각각 다른 오류를 다룬다.

## 관련 개념

- [ApplicationContext](../IoC와%20DI/ApplicationContext.md)
- [Conditional과 조건부 빈](Conditional과%20조건부%20빈.md)
- [자동 구성 원리](../Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [시크릿 관리](../../인프라와%20운영/IaC와%20배포/시크릿%20관리.md)

## 참고 자료

적용 범위: Spring Boot 4.1.1·4.2.0 외부 설정과 바인딩, 4.2.0에서 변경된 JSON 설정 파싱.

- [ConfigurationProperties 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/ConfigurationProperties.java) — prefix·ignoreUnknownFields와 바인딩 계약.
- [Binder 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/bind/Binder.java) — 여러 ConfigurationPropertySource에서 타입으로 바인딩.
- [ConfigurationPropertyCaching 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/source/ConfigurationPropertyCaching.java) — 소스별 캐시 활성화와 무효화.
- [Spring Boot 4.2.0 프로퍼티 소스 조회 구현](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/source/SpringIterableConfigurationPropertySource.java) — 가변 `MapPropertySource`에서 이름 매핑과 값 조회.
- [Boot 4.1.1 Validation](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/io/validation.adoc) — Jakarta Validation 구현체와 검증 통합.
- [Boot 4.1.1 Externalized Configuration](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/external-config.adoc) — 설정 우선순위·파일 검색·생성자 바인딩·단위·검증, 컬렉션 병합·Map 키 보존과 JSON null 처리.
- [Boot 4.2.0 Externalized Configuration](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/external-config.adoc) — 상대 import·프로파일 변형·optional과 외부 wildcard.
- [LocationResourceLoader 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/config/LocationResourceLoader.java) — wildcard 확장·정렬·파일 시스템 디렉터리 요구.
- [ConfigDataEnvironment 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataEnvironment.java) — 활성 프로파일 처리와 필수 위치 검사.
- [Boot 4.2.0 JSON 설정 파싱 소스](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/support/SpringApplicationJsonEnvironmentPostProcessor.java) — null·빈 객체·빈 배열의 빈 문자열 변환과 프로퍼티 소스 우선순위.
- [Boot 4.2.0 JSON 설정 테스트](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/test/java/org/springframework/boot/support/SpringApplicationJsonEnvironmentPostProcessorTests.java) — 빈 값의 Environment 조회 결과.
- [JsonParserFactory 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/json/JsonParserFactory.java) — 클래스패스에 따른 파서 선택.
- [BasicJsonParser 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/json/BasicJsonParser.java) — 숫자가 아닌 비인용 토큰 처리.
- [MapBinder 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/bind/MapBinder.java) — 하위 키 병합과 빈 Map 입력 처리.
