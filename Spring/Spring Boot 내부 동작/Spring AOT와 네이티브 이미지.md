---
category: Spring/Spring Boot 내부 동작
tags: [spring, spring-boot, aot, graalvm]
aliases: [Spring AOT, GraalVM Native Image]
updated: 2026-12-20
---

# Spring AOT와 네이티브 이미지

## 핵심 정의
Spring AOT(Ahead-of-Time)는 애플리케이션이 시작할 때 수행할 빈 구성 분석 일부를 빌드 시점으로 옮긴다. 결과물은 컨텍스트 초기화 코드와 런타임 힌트(Runtime Hints)다. 이 초기화 코드는 JVM에서도 실행할 수 있다.

GraalVM 네이티브 이미지(Native Image) 빌드는 도달 가능한 코드와 메타데이터를 분석해 대상 OS와 아키텍처용 실행 파일을 만든다. Spring AOT가 만든 초기화 코드를 JVM에서 먼저 실행하고, 네이티브 바이너리는 실제 배포할 플랫폼에서 [[#실행 파일에서 실제로 읽힌 리소스|영수증 템플릿이 실제로 읽히는지]] 검증한다.

## 동작 원리 / 구조

### 두 단계 빌드

Spring이 빌드 시점의 클래스패스·프로파일·설정 조건으로 빈 정의를 정하고 컨텍스트 초기화 코드, 필요한 프록시 바이트코드와 런타임 힌트를 생성한다. 이 산출물에서 JVM 검증 경로와 네이티브 이미지 빌드 경로가 갈린다.

```mermaid
flowchart TD
    accTitle: Spring AOT 산출물로 JVM에서 실행하거나 네이티브 이미지를 빌드하는 경로
    accDescr: Spring이 빌드 환경에서 사용할 빈 정의를 정하고 초기화 코드와 힌트를 만든다. 초기화 코드를 포함한 JAR를 JVM에서 실행해 볼 수 있다. GraalVM은 코드의 도달 가능성과 힌트를 분석해 대상 플랫폼에서 실행할 바이너리를 만든다.
    A["1. Spring AOT 처리"] --> B["초기화 코드 · 프록시 · 힌트"]
    B --> C["JAR로<br/>JVM 검증"]
    B --> D["2. GraalVM<br/>네이티브 컴파일"]
    D --> E["대상 플랫폼<br/>실행 파일"]
```

네이티브 배포를 할 때는 마지막 실행 파일로 기동뿐 아니라 요청 처리·직렬화·인증·종료까지 확인한다.

GraalVM 네이티브 이미지의 폐쇄 세계 가정(Closed-world Assumption) 때문에 빌드 후 임의의 클래스를 추가해 로딩하는 플러그인 구조는 일반 JVM과 같은 방식으로 기대할 수 없다. 동적으로 이름을 조합해 접근하는 클래스·리소스는 정적 분석만으로 필요성을 알아내기 어렵다.

### 빌드 시 고정되는 것과 실행 시 읽는 것

| 결정 시점 | 설정 |
|---|---|
| 빌드 시 빈 선택 | `@Profile`, 빈 존재를 정하는 `@ConditionalOnProperty` |
| AOT 처리의 전제 | 고정된 클래스패스와 빈 정의 집합 |
| 런타임 외부 설정 가능 | 기존 빈의 URL·자격 증명 등 빈 선택에 관여하지 않는 값 |

`app.feature-enabled=true`는 영수증 빈을 등록하는 조건이다. 별도 연결 빈은 생성자에서 `app.target`을 읽는다. 빌드할 때 조건은 `true`, 주소는 `build`였다. **같은 실행 JAR**에 `--app.feature-enabled=false --app.target=live`를 주면 어떻게 될까?

### JVM에서 먼저 확인

Spring Boot 4.2.1의 `spring-boot-starter-parent`와 `spring-boot-maven-plugin`을 사용하는 예다. `pom.xml`에서 이 플러그인의 `<executions>` 안에 다음 실행을 등록한다. 빌드 중 조건을 평가할 때 넘길 값은 이 실행의 `<arguments>`에 둔다.

```xml
<execution>
    <id>process-aot</id>
    <goals><goal>process-aot</goal></goals>
    <configuration>
        <arguments>
            <argument>--app.feature-enabled=true</argument>
            <argument>--app.target=build</argument>
        </arguments>
    </configuration>
</execution>
```

`mvn package`로 생성 코드를 포함한 실행 JAR를 만든다. 예제의 파일명은 `target/app.jar`다. **AOT 옵션을 넘기는 위치**만 바꿔 같은 JAR를 실행했다.

```shell
# JVM 시스템 속성으로 전달
java -Dspring.aot.enabled=true -jar target/app.jar \
  --app.feature-enabled=false --app.target=live

# 애플리케이션 인자로 전달
java -jar target/app.jar --spring.aot.enabled=true \
  --app.feature-enabled=false --app.target=live
```

| 확인한 값 | JVM 속성 | 앱 인자 |
|---|---|---|
| AOT 코드 사용 | 예 | 아니요 |
| 영수증 빈 | 있음 | 없음 |
| 연결 주소 | `live` | `live` |

Boot 4.1.1·4.2.0에서도 일반 실행은 시작 시 조건을 평가했고 AOT 실행은 빌드 시 등록한 영수증 빈을 유지했다. 실행 중 바뀔 기능 플래그는 이미 등록한 빈이 읽도록 설계할 수 있다.

이 예에서 `AotDetector.useGeneratedArtifacts()`가 참인 실행은 첫 번째뿐이었다. 두 번째 실행의 앱 인자는 AOT 코드 사용 여부를 결정하는 JVM 시스템 속성을 설정하지 않는다.

`-D`는 이미 생성한 코드를 쓰는 옵션이다. Maven의 생성 코드는 `target/spring-aot/main/sources`, 힌트 리소스는 `target/spring-aot/main/resources`에서 확인한다.

### 런타임 힌트

Spring이 컨트롤러·설정 속성 등에서 추론하는 힌트 외에 애플리케이션 고유의 동적 접근이 있으면 `RuntimeHintsRegistrar`와 `@ImportRuntimeHints`로 보완할 수 있다. 예를 들어 이름을 조합해 읽는 템플릿 리소스가 실제로 패키징되는지 확인한다.

```java
final class ReceiptHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(RuntimeHints hints, ClassLoader loader) {
        hints.resources().registerPattern("receipts/*.txt");
    }
}
```

필요한 설정에 `@ImportRuntimeHints(ReceiptHints.class)`를 붙인다. 테스트에서는 클래스패스에 `receipts/ko.txt`와 `receipts/en.json`을 넣고 같은 패턴을 등록했다. Framework 7.1.1에서 테스트 메서드의 `path`만 바꿔 힌트와 실제 파일을 따로 확인했다.

```java
var path = "receipts/fr.txt";
var hints = new RuntimeHints();
var loader = ReceiptHints.class.getClassLoader();
new ReceiptHints().registerHints(hints, loader);

boolean matches = RuntimeHintsPredicates.resource()
    .forResource(path).test(hints);
boolean exists = loader.getResource(path) != null;
```

| 리소스 | 패턴 일치 | 파일 존재 |
|---|---|---|
| `receipts/ko.txt` | 예 | 예 |
| `receipts/fr.txt` | 예 | 아니요 |
| `receipts/en.json` | 아니요 | 예 |

`fr.txt`는 패턴에 맞아도 파일이 없어 읽을 수 없다. `en.json`은 JVM에서 읽히지만 이 등록기의 `*.txt` 패턴에는 포함되지 않는다.

#### 실행 파일에서 실제로 읽힌 리소스

Boot 4.2.1과 GraalVM Community 25.6.5.1로 macOS arm64용 실행 파일을 만들었다. 앞의 두 파일을 `src/main/resources/receipts/`에 두고, 경로를 **실행 인자**로 받아 `loader.getResourceAsStream(path)`으로 읽었다. 파일 이름을 코드에 상수로 쓰면 빌드 도구가 그 접근을 미리 알아낼 수 있기 때문이다.

첫 실행 파일에는 위 등록기만 적용했다. 두 번째 빌드에서는 `registerHints()`의 텍스트 패턴 아래에 다음 한 줄을 추가했다.

```java
hints.resources().registerPattern("receipts/en.json");
```

| 파일 | AOT JVM | 첫 빌드 | 힌트 추가 후 |
|---|---|---|---|
| `ko.txt` | 3바이트 | 3바이트 | 3바이트 |
| `fr.txt` | 없음 | 없음 | 없음 |
| `en.json` | 15바이트 | 없음 | 15바이트 |

두 실행 파일 모두 영수증 빈은 유지했고 연결 주소는 실행 시 지정한 `live`였다. 달라진 것은 `en.json`을 열 수 있는지였다. 파일이 누락되면 먼저 빌드 입력에 파일이 있는지 확인하고, 그다음 생성된 `reachability-metadata.json`의 `resources` 목록에서 해당 경로를 찾는다.

## 실무 관점

### 추적 기록에 경로가 있는데 왜 파일이 없을까?

GraalVM의 추적 에이전트(Tracing Agent)는 JVM에서 실행한 동적 접근을 기록한다. **열려고 한 파일**과 **실제로 읽은 파일**을 구분해야 한다.

앞의 Boot 4.2.1 JAR를 GraalVM Community 25.6.5.1의 `java`로 실행했다. 파일 경로를 인자로 하나씩 주고 `reachability-metadata.json`의 `resources`에서 `receipts/` 아래의 경로만 골랐다.

| 요청한 파일 | 읽은 결과 | 실행 후 기록 |
|---|---|---|
| `ko.txt` | 3바이트 | `ko.txt` |
| `en.json` | 15바이트 | `ko.txt`와 `en.json` |
| `fr.txt` | 없음 | `fr.txt` |

첫 실행은 빈 디렉터리에서 시작했다. 두 번째는 같은 디렉터리에 결과를 합쳤고, 세 번째는 새 디렉터리에 기록했다. 프로젝트 루트에서 다음 세 호출을 한 셸에서 실행한다. 첫 기록만 보려면 두 번째 호출 전에 `$out/reachability-metadata.json`을 연다.

```shell
trace_receipt() {
  java "-agentlib:native-image-agent=$1" \
    -Dspring.aot.enabled=true -jar target/app.jar \
    --app.feature-enabled=false --app.target=live \
    "receipts/$2"
}

out=$(mktemp -d)
trace_receipt "config-output-dir=$out" ko.txt
trace_receipt "config-merge-dir=$out" en.json
other=$(mktemp -d)
trace_receipt "config-output-dir=$other" fr.txt
```

첫 기록에 빠진 `en.json`은 그 실행에서 읽지 않았다. 세 번째 기록의 `fr.txt`는 처음부터 파일이 없었다. 기록을 합쳐도 파일이 생기지는 않는다. 배포할 때는 [[#실행 파일에서 실제로 읽힌 리소스|최종 바이너리에서 읽은 바이트 수]]까지 확인한다.

### 배포 전에 비교할 값

- **빈 구성** — 빌드할 때 쓴 프로파일과 조건을 남긴다. 위 영수증 빈처럼 일반 JVM과 AOT JVM에서 등록 결과가 갈리면 먼저 빈 선택 시점을 확인한다.
- **요청 경로** — 대상 OS와 아키텍처별로 빌드한 실행 파일에 정상 요청과 실패 요청을 모두 보낸다. 오류 응답에만 쓰는 DTO 직렬화나 특정 언어의 리소스 조회, 리플렉션·동적 프록시·JNI 호출도 검사한다.
- **비용** — 짧은 작업은 기동부터 첫 결과까지 걸린 시간을, 장시간 실행하는 서버는 부하가 안정된 뒤의 처리량과 메모리 사용량을 비교한다. 배포 주기에 미치는 영향을 보려면 빌드 시간도 함께 잰다.

## 심화 Q&A

### Q. AOT로 실행한 JVM에서 파일이 읽히면 검증이 끝날까?
JVM은 클래스패스에 있는 `en.json`을 읽었지만 첫 네이티브 실행 파일에는 해당 리소스가 빠졌다. 같은 경로를 대상 바이너리에서 열어야 두 결과를 구분할 수 있다.

### Q. 환경마다 DB 주소가 다르면 매번 빌드해야 할까?
빈 구성 자체가 같고 URL을 런타임에 읽는다면 보통 그럴 필요가 없다. 반면 프로파일·속성으로 JDBC/JPA 등 빈 집합 자체를 전환하려 하면 AOT 빌드 시 선택과 충돌한다. 연결 값과 빈 선택 조건을 구분한다.

### Q. 리플렉션 힌트를 넓게 잡으면 파일도 포함될까?
리소스 조회에는 리소스 힌트를 사용한다. 리플렉션 힌트는 동적으로 찾는 생성자·메서드·필드 등에 필요하다. 지나치게 넓게 등록하면 포함 코드와 메타데이터가 늘 수 있으므로 라이브러리가 제공하는 힌트와 직접 추가할 접근 경로를 나눠 본다.

### Q. JVM AOT 캐시가 Spring AOT를 대신할 수 있을까?
Spring AOT는 빌드할 때 빈을 선택하고 초기화 코드를 만든다. [[JIT 컴파일러#Java 25 AOT 캐시 배포 경계|Java 25의 JVM AOT 캐시]]는 클래스 로딩·링킹을 앞당기고 훈련 중 수집한 메서드 프로파일을 재사용한다. JVM 캐시가 있어도 앞의 영수증 빈을 고르는 Spring 초기화 코드는 별도로 생성해야 한다.

## 관련 개념

- [자동 구성 원리](자동%20구성%20원리.md)
- [Conditional과 조건부 빈](../설정과%20확장/Conditional과%20조건부%20빈.md)
- [외부 설정과 ConfigurationProperties](../설정과%20확장/외부%20설정과%20ConfigurationProperties.md)
- [ApplicationContext](../IoC와%20DI/ApplicationContext.md)
- [애노테이션과 리플렉션](../../Java/언어%20핵심/애노테이션과%20리플렉션.md) — 네이티브 이미지에서 런타임에 클래스나 필드를 찾는 코드가 왜 별도 힌트를 요구하는지 살펴본다.
- [JIT 컴파일러](../../Java/JVM과%20메모리%20관리/JIT%20컴파일러.md) — 같은 서비스의 첫 요청과 워밍업 뒤 요청을 JVM 실행과 비교할 때 참고한다.

## 참고 자료

- [Boot 4.2.1의 AOT 실행](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/packaging/aot.adoc) · [AotDetector 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/aot/AotDetector.java) — JVM 시스템 속성과 생성 코드 사용 여부.
- [GraalVM JDK 25 추적 에이전트](https://www.graalvm.org/jdk25/reference-manual/native-image/metadata/AutomaticMetadataCollection/) — JVM의 동적 접근 기록과 여러 실행 결과를 합치는 옵션.
- [GraalVM Community 25.6.5.1](https://github.com/graalvm/graalvm-ce-builds/releases/tag/graal-25.6.5.1) · [JDK 25 Native Image 메타데이터](https://www.graalvm.org/jdk25/reference-manual/native-image/metadata/) — 리소스 경로 상수의 자동 등록과 실행 시 정해지는 경로의 `glob` 설정.
- [Introducing GraalVM Native Images — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/packaging/native-image/introducing-graalvm-native-images.adoc) — 폐쇄 세계 가정과 Spring 생성 산출물.
- [ResourceHintsPredicates 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/aot/hint/predicate/ResourceHintsPredicates.java) · [Java 25 ClassLoader](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassLoader.html) — 힌트 일치와 실제 리소스 조회의 차이.
- [Ahead of Time Optimizations — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aot.adoc) — 빈 구성 고정·RuntimeHints API·AOT JVM 실행.
- [Maven AOT 처리 — Boot 4.2.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/build-plugin/spring-boot-maven-plugin/src/docs/antora/modules/maven-plugin/pages/aot.adoc) · [ProcessAotMojo](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/build-plugin/spring-boot-maven-plugin/src/main/java/org/springframework/boot/maven/ProcessAotMojo.java) — 빌드 환경의 조건 평가와 `process-aot`에 넘길 인자.
- [Advanced Native Images Topics — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/packaging/native-image/advanced-topics.adoc) — 실행 JAR의 플랫폼별 변환과 추적 기반 힌트 수집.
