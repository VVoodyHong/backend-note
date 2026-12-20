---
category: "Spring/설정과 확장"
tags: ["spring", "spring-boot", "configuration", "validation"]
aliases: ["ConfigurationProperties", "외부화 설정", "Externalized Configuration"]
updated: 2026-12-20
---

# 외부 설정과 ConfigurationProperties

## 핵심 정의
외부화 설정(Externalized Configuration)은 같은 애플리케이션을 실행하면서 환경별로 주소나 대기 시간 같은 값을 바꿀 수 있게 한다. HTTP 연결 대기 시간을 바꿨는데 적용되지 않았다면 세 곳을 확인한다.

1. **입력** — Spring의 `Environment`가 여러 프로퍼티 소스(property source) 중 우선순위에 따라 어느 값을 읽었는가?
2. **설정 객체** — Boot의 `@ConfigurationProperties`가 관련 값을 어떤 타입과 단위로 변환했는가? 변환한 값이 업무 규칙에도 맞는가?
3. **사용처** — HTTP 클라이언트를 만드는 코드가 [[#연결 제한이 200ms인데 왜 650ms 뒤 응답을 받았을까?|의도한 단계에 시간 제한을 적용]]했는가?

설정을 객체로 묶을 때는 `@ConfigurationProperties`, 개별 값이나 표현식을 주입할 때는 `@Value`를 쓴다.

## 동작 원리 / 구조

### 주소 하나만 설정하면 어떤 값이 채워지는가?

먼저 `application.properties`에 주소 하나만 넣고 설정 객체를 등록한다.

```properties
app.client.base-url=https://api.example.com
```

Boot 4.1.1과 4.2.0에서 [[#불변 설정 객체와 기동 시 검증|예제의 설정 record]]에 바인딩했다. 주소는 입력한 URI, 연결 대기 시간은 2초, 최대 동시 요청 수는 32가 됐다.

여기에 `app.client.max-in-flight=0`을 더하면 검증 오류로 기동이 실패했다. `@Min` 같은 제약을 검사하려면 Jakarta Validation 구현체가 필요하다. `spring-boot-starter-validation`을 추가하면 Hibernate Validator가 함께 들어온다.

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

### 설정 위치를 같은 그룹으로 묶으면 어느 파일이 이길까?

Boot 4.2.0에서 활성 프로파일을 `prod,live`로 고정했다. `common/`의 `application-live.properties`에는 `app.client.max-in-flight=32`를, `site/`의 `application-prod.properties`에는 같은 키의 값 16을 넣었다. 명령행의 `spring.config.location`에서 두 디렉터리를 잇는 기호만 바꿨다.

```text
file:./common/,file:./site/
file:./common/;file:./site/
```

| 위치 구분자 | 어떤 값이 우선했는가? | 빈에 바인딩된 값 |
|---|---|---|
| 쉼표 `,` | 뒤 위치 `site`의 `prod` 설정 | 16 |
| 세미콜론 `;` | 뒤 프로파일 `live`의 설정 | 32 |

쉼표는 위치를 서로 다른 그룹으로 두고, 세미콜론은 같은 그룹으로 묶는다. 두 실행 모두 `prod`와 `live`가 활성 상태였고 `@Profile("live")` 빈도 등록됐다. 프로파일이 활성인지와 최종 속성이 어느 파일에서 왔는지를 각각 확인한다.

### 파일과 명령행이 서로 다른 프로파일을 지정할 때

이번에는 같은 디렉터리에 `application-prod.properties`와 `application-live.properties`를 두고 `app.client.max-in-flight`는 각각 16과 32로 유지했다. `application.properties`에는 `prod`, 명령행에는 `live`를 지정했다. 두 곳에서 `spring.profiles.` 뒤의 키만 함께 바꾸며 `@Profile("prod")` 빈과 최종 바인딩 값을 확인했다.

| 프로파일 키 | 실제 활성 순서 | `prod` 빈 | 바인딩된 값 |
|---|---|---|---:|
| `active` | `live` | 미등록 | 32 |
| `include` | `live`, `prod` | 등록 | 16 |

Boot 4.1.1·4.2.0에서 `active`는 우선순위가 높은 명령행 값으로 기본 파일의 목록을 교체했다. `include`는 프로퍼티 소스마다 읽어 두 프로파일을 모두 활성화했다. 이 사례에서는 `prod`가 활성 순서의 뒤에 놓여 같은 디렉터리의 `live` 파일에 있는 32보다 `prod` 파일의 16이 우선했다.

### 설정 가져오기와 wildcard

`spring.config.import`는 가져온 값을 선언한 문서의 값보다 우선 적용한다. 같은 문서의 import 목록 안에서는 뒤 위치가 우선한다. 상대 경로는 그 import를 선언한 파일을 기준으로 해석한다. 활성 프로파일의 파일 변형도 함께 읽으며, `spring.config.activate.on-profile`로 조건이 붙은 문서의 import는 해당 문서가 활성일 때 처리한다.

`optional:`은 파일이나 검색 위치가 없어도 기동할 수 있게 한다. 존재하는 파일의 구문 오류까지 무시하지는 않는다.

`file:/etc/myapp/*/extra.properties`처럼 외부 경로에 와일드카드(wildcard)를 쓰면 `spring.config.import`와 검색 위치 모두 절대 경로의 사전순으로 읽는다. 필수 경로에 일치하는 파일이 하나도 없으면 기동이 실패한다. `classpath:`로 개발 디렉터리에서 읽던 패턴도 JAR 내부에서는 실패할 수 있어 배포 시에는 `file:` 외부 경로를 사용한다.

### 불변 설정 객체와 기동 시 검증

처음의 주소 한 줄로 기동한 예다. 애플리케이션이 스캔하는 패키지의 `ClientProperties.java`에 아래 두 타입을 둔다. 주소는 필수다. 연결 대기 시간과 최대 동시 요청 수를 생략했을 때의 값은 `@DefaultValue`가 정한다.

```java
import java.net.URI;
import java.time.Duration;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import org.springframework.boot.context.properties.*;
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

**정수로 바인딩할 수 있어도 요청 수로 쓸 수 있을까?** Boot 4.2.1에서 스타터 없이 Hibernate Validator 9.1.6.Final을 직접 포함했다. 처음 주소와 함께 `app.client.max-in-flight=0`을 넣고 위 타입의 `@Validated` 한 줄만 바꿨다.

| `@Validated` | 기동 결과 |
|---|---|
| 유지 | `@Min(1)` 위반으로 실패 |
| 제거 | `maxInFlight`가 0인 채 기동 |

첫 행의 바인딩 실패 원인은 `BindValidationException`이었다. 값이 없을 때 쓰는 기본값 32는 두 경우 모두 적용되지 않았다.

### 파일과 실행 인자에서 같은 대기 시간을 지정하면

이번에는 앞의 `application.properties` 대신 아래 `application.yaml`을 사용한다. 같은 대기 시간을 파일, 시스템 프로퍼티, 명령행 인자에서 서로 다르게 지정한다.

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

#### 미설정과 빈 환경 변수는 빈 등록에서 갈린다

주소만 지정한 설정에서 환경 변수 `APP_CLIENT_CONNECTTIMEOUT`을 생략하거나 `APP_CLIENT_CONNECTTIMEOUT=`로 빈 문자열을 지정했다. Boot 4.1.1·4.2.0에서 `Environment`의 값, 위 record의 `Duration`, 같은 키를 검사하는 기본 `@ConditionalOnProperty`의 결과를 확인했다.

| 환경 변수 | `Environment` | record 값 | 조건부 빈 |
|---|---|---|---|
| 미설정 | `null` | 2초 | 미등록 |
| 빈 문자열 | `""` | 2초 | 등록 |

이 `Duration` 변환 경로는 빈 문자열을 `null`로 바꾸고 생성자 바인더가 `@DefaultValue("2s")`를 적용한다. 기본 `@ConditionalOnProperty`는 프로퍼티의 존재와 값이 `false`인지 확인한다. 빈 문자열도 존재하므로 위 둘째 경우에는 빈이 등록된다.

## 실무 관점

- **완화된 바인딩(Relaxed Binding)** — 환경 변수 이름은 설정 키의 점을 밑줄로 바꾸고 하이픈을 제거한 뒤 대문자로 쓴다. `app.client.connect-timeout`의 표준 표기는 `APP_CLIENT_CONNECTTIMEOUT`이다.

  Boot 4.2.1에서 호환 표기인 `APP_CLIENT_CONNECT_TIMEOUT=1s`만 넣어도 같은 record에 1초가 바인딩됐다. 여기에 `APP_CLIENT_CONNECTTIMEOUT=4s`도 넣으면 표준 표기를 먼저 찾아 **4초**가 됐다. 같은 환경 변수 소스에 두 표기가 남아 있는지 확인한다.
- **단위** — `Duration`에는 `2s`, `500ms`처럼 단위를 명시한다. 아래의 클라이언트 예제에서 같은 숫자 `2`가 어떻게 달라지는지 볼 수 있다.
- **검증 범위** — 주소가 필수여도 허용할 URI 스킴은 따로 정한다. 중첩 객체 안의 제약을 검사하려면 `@Valid`를, 객체 자체가 필수라면 `@NotNull`도 붙인다. 잘못된 입력으로 기동이 실패하는지 확인한다.
- **설정 진단** — 최종값과 출처를 함께 본다. Actuator의 `env`·`configprops`는 접근을 제한하고 비밀값을 로그에 남기지 않는다. 프로파일로 설정을 나눠도 비밀값이 보호되지는 않는다.

### 바인딩한 대기 시간을 HTTP 클라이언트가 받아들이는가?

주소를 유지하고 `app.client.connect-timeout`만 바꿨다. Boot 4.2.1에서 위 record를 `props`로 받은 뒤 Java 25의 HTTP 클라이언트를 생성했다.

```java
var client = HttpClient.newBuilder()
        .connectTimeout(props.connectTimeout())
        .build();
```

| 입력 | 설정 객체 | 클라이언트 |
|---|---|---|
| 생략 | 2초 | 2초 |
| `2` | 2밀리초 | 2밀리초 |
| `2s` | 2초 | 2초 |
| `0s` | 0초 | 생성 실패 |
| `soon` | 변환 실패 | 생성 전 중단 |

`@DefaultValue("2s")`는 단위 없는 숫자를 초로 바꾸지 않는다. `0s`는 유효한 `Duration`이지만 위 record에는 양수 제약이 없다. `connectTimeout()`이 0 이하인 값을 `IllegalArgumentException`으로 거부한다. 요청을 보내기 전에 바인딩과 클라이언트 생성을 따로 확인할 수 있다.

#### 연결 제한이 200ms인데 왜 650ms 뒤 응답을 받았을까?

`app.client.connect-timeout=200ms`가 위 클라이언트에 적용됐다. 이 값은 새 연결을 맺을 때 쓰인다. 연결한 뒤 응답 헤더를 기다리는 시간은 어떻게 될까?

Boot 4.2.1과 JDK 25·27에서 주소를 로컬 HTTP 서버의 `/orders/42`로 바꿨다. 요청마다 새 클라이언트를 사용했다. 서버는 요청을 받으면 650ms를 기다린 뒤 200 헤더를 보냈다.

| 연결 제한 | 요청 제한 | 서버가 받은 횟수 | 호출 결과 |
|---|---|---:|---|
| 200ms | 생략 | 1회 | 200 응답 |
| 200ms | 200ms | 1회 | 시간 초과 |

둘째 행에서만 `HttpRequest.Builder.timeout(...)`을 설정했다. 연결은 끝났지만 응답 헤더를 받기 전에 `HttpTimeoutException`이 발생했다. 설정값이 같아도 [[HTTP 호출 타임아웃과 재시도 예산#제한을 거는 위치|어느 구간을 재는지]]에 따라 호출 결과가 달라진다.

### 같은 시간 제한을 바꿨는데 목록에서 서버가 사라진 경우

기본 설정에 서버 두 대가 있다. `kr`은 2초, `jp`는 3초다. 서버 하나는 `Server(String region, Duration timeout)`으로 받는다. Boot 4.2.1의 `Binder`에 같은 서버들을 목록과 Map으로 주고, 우선순위가 높은 설정에는 각각 시간 제한 하나만 넣었다.

```properties
app.list[0].timeout=1s
app.map.kr.timeout=1s
```

| 설정 타입 | 첫 서버의 지역과 시간 | 둘째 서버 |
|---|---|---|
| 목록 | `null`, 1초 | 사라짐 |
| Map | `kr`, 1초 | `jp`, 3초 |

목록은 상위 설정이 목록 전체를 교체한다. 첫 원소에서도 다시 쓰지 않은 `region`은 빠졌다. Map은 키별로 하위 필드를 합치므로 `kr`의 지역과 `jp` 항목이 모두 남았다.

### YAML의 경로가 Map에서 달라진 경우

Boot 4.2.1에서 `app.routes` 아래에 값이 `kr`인 키를 하나씩 두었다. 두 Map 모두 키는 문자열이다. **값 타입**을 `String`과 `Object`로 바꿨을 때 어떤 키로 `kr`을 찾을 수 있을까?

| YAML 키 | 문자열 값 | 객체 값 |
|---|---|---|
| `"/tenant-a"` | `tenant-a` | `tenant-a` |
| `"[/tenant-a]"` | `/tenant-a` | `/tenant-a` |
| `"a.b"` | `a.b` | `a` 아래 `b` |
| `"[a.b]"` | `a.b` | `a.b` |

경로의 슬래시가 사라지거나 점에서 키가 나뉘면 대괄호로 키를 감싸고 YAML에서는 따옴표를 붙인다. 환경 변수의 Map 키는 소문자로 바뀐다. 대소문자가 중요한 식별자라면 파일에서 `"[Tenant-A]"`처럼 전달한다.

### 주소는 바뀌었는데 시간 제한은 그대로라면?

Boot 4.2.1의 가변 설정 소스(`MapPropertySource`)에 `app.client.baseUrl=https://a.example`만 넣었다. 첫 바인딩 뒤 주소를 `https://b.example`로 바꾸고 `app.client.connectTimeout=3s`를 **새 키로 추가**했다. 같은 소스에서 `Binder`로 매번 `ClientProperties`를 새로 만들었다.

| 이름 캐시 | 첫 바인딩 | 변경 후 | 캐시를 비운 후 |
|---|---|---|---|
| 기본 동작 | a, 2초 | b, 3초 | b, 3초 |
| 직접 활성화 | a, 2초 | b, 2초 | b, 3초 |

기본적으로 불변 소스에만 완화된 바인딩의 이름 매핑을 캐시한다. 여기서는 가변 소스에도 `ConfigurationPropertyCaching.enable()`을 적용하자 기존 키의 값은 갱신됐지만 새 키를 찾지 못해 기본 2초가 남았다. `clear()` 뒤 새로 바인딩하자 3초가 됐다.

이미 주입한 설정 빈과 HTTP 클라이언트에는 첫 값이 남을 수 있다. 실행 중 갱신이 필요하면 [[Spring Cloud Config와 서비스 디스커버리#재고 클라이언트는 어느 주소를 다시 읽는가?|기존 클라이언트와 다시 만든 클라이언트가 각각 읽은 주소]]를 비교한다.

### JSON의 빈 값과 바인딩 결과

낮은 우선순위 설정에 `target=primary`, `regions[0]=kr`, `headers.x-region=kr`가 있다. 우선하는 `SPRING_APPLICATION_JSON`에 같은 접두사로 `null`, `[]`, `{}`를 주었다. Jackson 3으로 파싱해 설정 객체에 바인딩한 결과다.

| JSON 입력 | Boot 4.1.1 | Boot 4.2.0 |
|---|---|---|
| `target: null` | `primary` | 빈 문자열 |
| `regions: []` | 빈 리스트 | 빈 리스트 |
| `headers: {}` | `x-region` 유지 | `x-region` 유지 |

Boot 4.2.0은 세 입력을 모두 빈 문자열 프로퍼티로 등록하지만, 바인딩 결과는 대상 타입마다 다르다. 위 서버 예제와 같은 병합 규칙이 적용돼 빈 목록은 기존 목록을 교체하고, Map에서는 하위 키 `x-region`이 남는다.

Jackson 3을 쓴 Boot 4.1.1의 `null`은 낮은 우선순위의 값을 그대로 둔다. Jackson 3과 Gson이 없는 경우에는 두 버전의 기본 파서가 `null`을 문자열 `"null"`로 읽는다. 값을 비우려면 실제 파서와 대상 타입으로 확인하고, 기능을 끌 때는 명시적인 활성화 속성을 사용한다. [[Conditional과 조건부 빈#설정 객체가 `false`를 읽었는데 빈은 왜 등록됐을까?|끝에 공백이 있는 false]]처럼 바인딩과 빈 등록이 값을 다르게 읽는 경우도 있다.

## 심화 Q&A

### Q. 운영 YAML의 값과 실제 애플리케이션 값이 다른 이유는?
환경 변수·시스템 프로퍼티·명령행·외부 프로파일 파일 등이 덮어썼을 수 있다. 실제 시작 인자와 활성 프로파일, Config Data 위치·import, 사용자 PropertySource를 확인한다. 설정 파일 한 개를 읽어 최종값이라고 판단하지 않는다.

### Q. `@PropertySource`로 로깅을 설정하면 왜 늦을까?
`@PropertySource`를 추가하는 컨텍스트 초기화 단계(`refresh`)보다 먼저 일부 로깅 설정과 `spring.main` 값을 읽기 때문이다. 기동 초기부터 필요한 값은 Config Data나 초기 환경 입력으로 전달한다.

### Q. 설정 record의 생성자로 서비스 빈도 받을 수 있을까?
생성자 바인딩에서는 매개변수를 설정값으로 해석한다. 위 `ClientProperties`에는 주소와 시간 제한을 두고, 서비스 빈과 설정 객체가 모두 필요하면 별도 `@Bean` 메서드의 인자로 둘을 받는다.

### Q. 설정 키 오타를 검사해도 앱이 기동하는 이유는?
Boot 4.2.1에서 `ignoreUnknownFields=false`로 바꿔도 표준 환경 변수와 Java 시스템 프로퍼티는 **미바인딩 키 검사에서 빠진다**. `@Min` 같은 값 제약 역시 설정 키의 철자를 검사하지 않는다.

앞의 주소는 유지하고 `connect`에서 `n` 하나를 뺀 `app.client.conect-timeout=1s`를 한 곳에만 넣었다. 환경 변수로는 `APP_CLIENT_CONECTTIMEOUT=1s`다. 아래 두 열은 `@ConfigurationProperties`의 `ignoreUnknownFields` 설정이다.

| 오타가 있는 출처 | 기본 `true` | `false` |
|---|---|---|
| 설정 파일 또는 명령행 | 2초 | 기동 실패 |
| Java `-D` 또는 환경 변수 | 2초 | 2초 |
| 환경 변수로 전달한 JSON | 2초 | 기동 실패 |

`SPRING_APPLICATION_JSON`은 내용을 파싱해 **별도 설정 소스**를 만들므로 검사 대상이다. 실패한 경우에는 `UnboundConfigurationPropertiesException`에 잘못 쓴 키가 남았다.

환경 변수 이름을 `APP_CLIENT_CONNECTTIMEOUT`으로 고치면 `1s`는 1초가 된다. 값이 `soon`이면 두 옵션 모두 `Duration` 변환 중 기동이 실패한다.

## 관련 개념

- [ApplicationContext](../IoC와%20DI/ApplicationContext.md)
- [Conditional과 조건부 빈](Conditional과%20조건부%20빈.md)
- [자동 구성 원리](../Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [시크릿 관리](../../인프라와%20운영/IaC와%20배포/시크릿%20관리.md) — 외부에서 비밀번호를 교체한 뒤 앱이 새 값으로 DB 연결을 맺었는지 확인한다.

## 참고 자료

외부 설정과 바인딩은 Spring Boot 4.1.1·4.2.0·4.2.1 기준이다. JSON 설정 파싱은 4.2.0의 변경 전후를 비교한다.

### 설정 위치와 프로파일·우선순위

- [Boot 4.1.1 Externalized Configuration](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/external-config.adoc) — 설정 우선순위·파일 검색·생성자 바인딩·단위·검증, 컬렉션 병합·Map 키 보존과 JSON null 처리.
- [Boot 4.2.0 Externalized Configuration](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/external-config.adoc) — 위치 그룹 우선순위, 상대 import·프로파일 변형·optional과 외부 wildcard.
- [Boot 4.1.1 Profiles](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/profiles.adoc) · [4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/profiles.adoc) — `active` 우선순위와 `include`의 소스별 처리.
- [LocationResourceLoader 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/config/LocationResourceLoader.java) — wildcard 확장·정렬·파일 시스템 디렉터리 요구.
- [ConfigDataEnvironment 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataEnvironment.java) — 활성 프로파일 처리와 필수 위치 검사.
- [SystemEnvironmentPropertyMapper 4.2.1 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/source/SystemEnvironmentPropertyMapper.java) — 같은 설정 키에 대응하는 표준 환경 변수와 호환 표기의 탐색 순서.

### 설정 객체의 바인딩과 검증

- [ConfigurationProperties 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/ConfigurationProperties.java) — prefix·ignoreUnknownFields와 바인딩 계약.
- [Binder 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/bind/Binder.java) — 여러 ConfigurationPropertySource에서 타입으로 바인딩.
- Boot 4.2.1 [바인딩 처리기 선택](https://github.com/spring-projects/spring-boot/blob/v4.2.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/ConfigurationPropertiesBinder.java#L105-L115) · [검사 대상 필터](https://github.com/spring-projects/spring-boot/blob/v4.2.1/core/spring-boot/src/main/java/org/springframework/boot/context/properties/source/UnboundElementsSourceFilter.java#L28-L40) — 미바인딩 키 검사에서 제외하는 두 설정 소스.
- [외부 설정 4.2.1](https://github.com/spring-projects/spring-boot/blob/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/external-config.adoc) — `@Validated`와 제약 검증 조건, Map 키의 대괄호 표기, 환경 변수 이름 변환, 완화된 바인딩의 캐시.
- [Boot 4.1.1 Validation](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/io/validation.adoc) — Jakarta Validation 구현체와 검증 통합.
- [Boot 4.2.0 Duration 변환](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/convert/StringToDurationConverter.java#L34-L40) · [생성자 기본값](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/bind/ValueObjectBinder.java#L75-L82) · [프로퍼티 조건](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/condition/OnPropertyCondition.java#L154-L175) — 빈 값을 바인딩한 결과와 빈을 등록할 때 보는 조건.
- [Java 25 HttpClient.Builder](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.Builder.html#connectTimeout(java.time.Duration)) · [HttpRequest.Builder](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html#timeout(java.time.Duration)) — 새 연결의 시간 제한과 요청별 시간 제한, 양수 조건.

### 목록·맵 병합과 값의 변경

- [Merging Complex Types](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.typesafe-configuration-properties.merging-complex-types) — Boot 4.2의 목록 전체 교체와 Map 하위 필드 병합.
- [MapBinder 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/bind/MapBinder.java) — 하위 키 병합과 빈 Map 입력 처리.
- [ConfigurationPropertyCaching 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/source/ConfigurationPropertyCaching.java) — 소스별 캐시 활성화와 무효화.
- [Spring Boot 4.2.0 프로퍼티 소스 조회 구현](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/properties/source/SpringIterableConfigurationPropertySource.java) — 가변 `MapPropertySource`에서 이름 매핑과 값 조회.

### JSON의 파서 선택과 빈 값 처리

- [Boot 4.2.0 JSON 설정 파싱 소스](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/support/SpringApplicationJsonEnvironmentPostProcessor.java) — null·빈 객체·빈 배열의 빈 문자열 변환과 프로퍼티 소스 우선순위.
- [Boot 4.2.0 JSON 설정 테스트](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/test/java/org/springframework/boot/support/SpringApplicationJsonEnvironmentPostProcessorTests.java) — 빈 값의 Environment 조회 결과.
- [JsonParserFactory 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/json/JsonParserFactory.java) — 클래스패스에 따른 파서 선택.
- [BasicJsonParser 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/json/BasicJsonParser.java) — 숫자가 아닌 비인용 토큰 처리.
