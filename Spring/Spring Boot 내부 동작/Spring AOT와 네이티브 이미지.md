---
category: Spring/Spring Boot 내부 동작
tags: [spring, spring-boot, aot, graalvm]
aliases: [Spring AOT, GraalVM Native Image]
updated: 2026-12-01
---

# Spring AOT와 네이티브 이미지

## 핵심 정의
Spring AOT(Ahead-of-Time)는 애플리케이션이 시작할 때 수행할 빈 구성 분석 일부를 빌드 시점으로 옮긴다. 결과물은 컨텍스트 초기화 코드와 런타임 힌트(Runtime Hints)다. 이 초기화 코드는 JVM에서도 실행할 수 있다.

GraalVM 네이티브 이미지(Native Image) 빌드는 도달 가능한 코드와 메타데이터를 분석해 대상 OS와 아키텍처용 실행 파일을 만든다. Spring AOT가 만든 초기화 코드를 JVM에서 먼저 실행하고, 네이티브 바이너리는 실제 배포할 플랫폼에서 검증할 수 있다.

## 동작 원리 / 구조

### 두 단계 빌드

1. **Spring 분석**: 빌드 시점 클래스패스·프로파일·조건부 설정으로 사용할 빈 정의를 결정한다.
2. **Spring 산출물 생성**: 컨텍스트 초기화 Java 코드, 필요한 프록시 바이트코드, 리플렉션·리소스 등의 힌트를 만든다.
3. **네이티브 컴파일**: GraalVM이 애플리케이션과 라이브러리의 도달 가능한 코드 및 힌트를 분석해 실행 파일을 만든다.
4. **실행 검증**: 대상 플랫폼에서 실제 기동·요청·직렬화·인증·종료 경로를 확인한다.

GraalVM 네이티브 이미지의 폐쇄 세계 가정(Closed-world Assumption) 때문에 빌드 후 임의의 클래스를 추가해 로딩하는 플러그인 구조는 일반 JVM과 같은 방식으로 기대할 수 없다. 동적으로 이름을 조합해 접근하는 클래스·리소스는 정적 분석만으로 필요성을 알아내기 어렵다.

### 빌드 시 고정되는 것과 실행 시 읽는 것

| 설정 | AOT 적용 시 의미 |
|---|---|
| `@Profile`, 빈 존재 여부에 영향을 주는 `@ConditionalOnProperty` | 빌드 시점 빈 선택에 사용 |
| 클래스패스와 빈 정의 집합 | AOT 처리 시 고정된 구성을 전제로 함 |
| 이미 존재하는 빈이 읽는 URL·자격 증명 등의 값 | 그 값이 빈 선택에 관여하지 않는다면 런타임 외부 설정으로 제공 가능 |

`app.feature-enabled=true`는 영수증 빈을 등록하는 조건이다. 별도 연결 빈은 생성자에서 `app.target`을 읽는다. 빌드할 때 조건은 `true`, 주소는 `build`였다. **같은 실행 JAR**에 `--app.feature-enabled=false --app.target=live`를 주면 어떻게 될까?

| JVM 실행 방식 | 영수증 빈 | 연결 빈이 읽은 주소 |
|---|---|---|
| 일반 실행 | 없음 | `live` |
| AOT 생성 코드 사용 | 있음 | `live` |

Boot 4.1.1·4.2.0에서 두 결과를 확인했다. 일반 실행은 시작할 때 등록 조건을 평가했고, AOT 실행은 빌드에서 생성한 빈 등록 코드를 사용했다. 연결 빈의 생성자에는 두 실행 모두 런타임 주소가 들어갔다. 요청마다 바뀌는 기능 플래그는 이미 등록한 빈이 읽도록 설계할 수 있다.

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

이 등록기는 필요한 설정에 `@ImportRuntimeHints(ReceiptHints.class)`로 연결한다. 예를 들어 클래스패스에는 `receipts/ko.txt`만 넣고 위 패턴을 등록했다. Framework 7.1.0에서 두 가지 질문의 답은 달랐다.

| 조회한 리소스 | 힌트 패턴과 일치하는가? | 클래스패스에 파일이 있는가? |
|---|---|---|
| `receipts/ko.txt` | 예 | 예 |
| `receipts/fr.txt` | 예 | 아니요 |

힌트에 등록된 패턴 검사는 파일의 존재까지 확인하지 않는다. 아래 검사가 통과해도 프랑스어 영수증을 제공하려면 실제 파일을 빌드 입력에 넣고 대상 실행 파일에서 읽어 봐야 한다.

```java
RuntimeHintsPredicates.resource()
    .forResource("receipts/fr.txt")
    .test(hints);
```

### JVM에서 먼저 확인

Maven의 `spring-boot:process-aot`는 AOT 결과를 생성한다. 빌드에 해당 goal을 연결해 결과를 포함한 실행 JAR를 만든 뒤 다음과 같이 확인한다.

```shell
java -Dspring.aot.enabled=true -jar target/app.jar
```

`spring.aot.enabled`는 JVM 시스템 속성이다. AOT 산출물 없이 이 옵션만 붙여도 필요한 코드가 생성되는 것은 아니다. Maven에서는 생성 코드를 `target/spring-aot/main/sources`, 힌트 리소스를 `target/spring-aot/main/resources`에서 확인할 수 있다.

## 실무 관점

- 기동 시간·메모리·처리량·빌드 시간을 함께 측정한다. 네이티브 이미지가 모든 워크로드에서 더 높은 처리량을 낸다고 가정하지 않는다. 짧게 실행되는 작업과 장시간 고부하 서버의 판단 기준이 다르다.
- JSON 직렬화, 리플렉션 기반 라이브러리, 리소스 로딩, 동적 프록시, JNI 등 동적 접근 경로를 확인한다. “서버가 떴다”만으로 충분하지 않다.
- 실행 JAR를 각 플랫폼에서 네이티브로 변환할 수 있지만, 동일 네이티브 바이너리를 모든 OS·아키텍처에서 실행하는 것은 아니다. 대상 빌드·테스트 행렬을 명시한다.
- AOT 때 선택한 프로파일과 조건을 빌드 기록에 남긴다. 일반 JVM 테스트만 통과시키면 AOT 전용 구성 오류를 놓칠 수 있다.
- 추적 에이전트(Tracing Agent)가 모은 힌트는 실제로 실행한 경로의 관찰 결과다. 드문 예외·다른 DTO·언어별 리소스 경로가 빠질 수 있다.

## 심화 Q&A

### Q. AOT JVM 실행이 성공하면 네이티브 검증을 생략할 수 있는가?
A. JVM에서 AOT 초기화가 성공해도 리플렉션 등 동적 접근에 필요한 힌트가 빠져 있으면 네이티브 실행 파일에서 실패할 수 있다. JVM 실행으로는 생성한 Spring 초기화 코드를 먼저 점검하고, 주요 실행 경로는 대상 네이티브 실행 파일에서도 확인한다.

### Q. 환경마다 다른 DB URL 때문에 매번 다시 빌드해야 하는가?
A. 빈 구성 자체가 같고 URL을 런타임에 읽는다면 보통 그럴 필요가 없다. 반면 프로파일·속성으로 JDBC/JPA 등 빈 집합 자체를 전환하려 하면 AOT 빌드 시 선택과 충돌한다. 연결 값과 빈 선택 조건을 구분한다.

### Q. 모든 타입에 넓게 리플렉션 힌트를 주면 해결되는가?
A. 누락 일부를 가릴 수 있지만 필요한 접근 범위를 설명하기 어렵고 포함 코드·메타데이터가 늘 수 있다. 사용 라이브러리의 지원 상태를 먼저 확인하고 실제 경로에 필요한 힌트를 등록·검증한다.

### Q. Java의 JVM AOT 캐시와 같은 기능인가?
A. Spring AOT는 애플리케이션 빌드에서 빈 구성과 초기화 코드를 생성하고, JVM AOT 캐시는 JVM의 클래스 로딩·링킹을 앞당긴다. 이름이 같아도 활성화 방법과 제한, 생성 산출물을 혼용하지 않는다.

## 관련 개념

- [자동 구성 원리](자동%20구성%20원리.md)
- [Conditional과 조건부 빈](../설정과%20확장/Conditional과%20조건부%20빈.md)
- [외부 설정과 ConfigurationProperties](../설정과%20확장/외부%20설정과%20ConfigurationProperties.md)
- [ApplicationContext](../IoC와%20DI/ApplicationContext.md)
- [애노테이션과 리플렉션](../../Java/언어%20핵심/애노테이션과%20리플렉션.md) — 네이티브 이미지에서 런타임에 클래스나 필드를 찾는 코드가 왜 별도 힌트를 요구하는지 살펴본다.
- [JIT 컴파일러](../../Java/JVM과%20메모리%20관리/JIT%20컴파일러.md) — 같은 서비스의 첫 요청과 워밍업 뒤 요청을 JVM 실행과 비교할 때 참고한다.

## 참고 자료

- [Introducing GraalVM Native Images — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/packaging/native-image/introducing-graalvm-native-images.adoc) — 폐쇄 세계 가정과 Spring 생성 산출물.
- [Ahead of Time Optimizations — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aot.adoc) — 빈 구성 고정·RuntimeHints API·AOT JVM 실행.
- [Maven AOT 처리 — Boot 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/build-plugin/spring-boot-maven-plugin/src/docs/antora/modules/maven-plugin/pages/aot.adoc) — 빌드 환경의 조건 평가와 `process-aot` 실행 연결.
- [Advanced Native Images Topics — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/packaging/native-image/advanced-topics.adoc) — 실행 JAR의 플랫폼별 변환과 추적 기반 힌트 수집.
