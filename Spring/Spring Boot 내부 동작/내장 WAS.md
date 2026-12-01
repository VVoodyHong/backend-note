---
category: "Spring/Spring Boot 내부 동작"
tags: ["spring", "spring-boot", "tomcat", "내장서버", "was"]
updated: 2026-12-01
---

# 내장 WAS

## 핵심 정의
내장 WAS(Embedded Web Application Server)는 애플리케이션 JVM이 웹 서버를 함께 시작하는 배포 방식이다. 실행 가능한 JAR 또는 WAR에 서버를 포함하면 배포 단위에 애플리케이션 코드와 서버 버전이 함께 들어간다. 외부 WAS에 WAR를 배포할 때는 외부에서 관리하는 서버 프로세스가 애플리케이션을 로드한다.

Spring Boot의 기본 서버는 서블릿 스택에서 Tomcat, `spring-boot-starter-webflux`를 쓰는 리액티브 스택에서 Netty다. 서버를 Jetty로 바꿀 수도 있다. Spring Boot 4.1.x의 기본 Tomcat은 11.0.x(Servlet 6.1)다. Spring Boot 4의 `spring-boot-starter-webmvc`는 폐기 예정인 `spring-boot-starter-web`을 대체하며 `spring-boot-starter-tomcat`을 포함한다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: Tomcat의 요청 수신과 Boot의 트래픽 준비 시점
    accDescr: 컨텍스트를 새로 고치는 중에 내장 Tomcat이 커넥터를 시작한다. 이후 Runner가 끝나고 준비 상태가 전환된다. TCP 연결이 열린 시점과 기동 작업이 끝난 시점은 다를 수 있다.
    R["SpringApplication.run()"] --> C["컨텍스트 refresh 시작"]
    C --> F["onRefresh에서 웹 서버 팩토리 호출"]
    F --> T["내장 Tomcat 생성"]
    T --> S["refresh 중 start()<br/>커넥터에서 요청 수신"]
    S --> A["refresh 완료 후 Runner 실행"]
    A --> E["준비 상태 전환 후 run() 반환"]
```

그림의 웹 서버 시작과 기동 완료는 다른 시점이다. Boot 4.1.1·4.2.0의 내장 Tomcat에서 `ApplicationRunner` 실행 중에도 포트가 열려 있었고, 별도 요청 `GET /hello`는 200을 반환했다. 같은 시점의 readiness는 `REFUSING_TRAFFIC`이었다. 러너가 끝나 기동을 완료한 뒤 `ACCEPTING_TRAFFIC`으로 바뀌었다. 배포가 트래픽을 보내기 시작할 시점은 포트 연결과 별도로 [[Actuator와 헬스체크]]의 준비 상태를 확인한다.

핵심 구성 요소:
- `ServletWebServerApplicationContext`: 서블릿 기반 웹 애플리케이션 컨텍스트, 일반 `refresh()` 과정에서 `onRefresh()` 시점에 웹 서버를 생성한다.
- `ServletWebServerFactory` (구현체: `TomcatServletWebServerFactory`, `JettyServletWebServerFactory`): classpath에 있는 서버 라이브러리에 따라 자동 구성이 해당 팩토리 빈을 등록한다.
- `WebServer` 인터페이스: `start()`, `stop()`, `getPort()` 등 생명주기 메서드를 추상화해 특정 서버 구현에 종속되지 않게 한다.

실행 가능한 JAR에 들어 있는 파일과 디렉터리다.
```text
myapp.jar
├── META-INF/MANIFEST.MF
├── BOOT-INF/
│   ├── classes/    앱 클래스
│   └── lib/        내장 Tomcat 등 의존 JAR
└── org/springframework/boot/loader/
```
매니페스트는 애플리케이션보다 먼저 실행할 런처를 지정한다.

```text
Main-Class: org.springframework.boot.loader.launch.JarLauncher
```

런처는 `loader/`의 클래스로더로 `BOOT-INF/lib/`의 라이브러리와 앱 클래스를 함께 로딩한 뒤 애플리케이션의 `main`을 실행한다.

## 실무 관점
- **Undertow 지원 범위** — Spring Boot 3.x에서 쓸 수 있었던 Undertow 스타터는 4.0부터 지원 대상에서 빠졌다.
- 플랫폼 스레드 기반 Tomcat에서 동시 요청이 밀리면 먼저 어디서 기다리는지 본다. `max-connections`는 서버가 동시에 받아 처리할 연결 수, `accept-count`는 연결 한도에 도달했을 때 운영체제가 대기시킬 연결에 관한 설정이다. 이미 받은 요청을 실행하는 작업 스레드는 `server.tomcat.threads.max`·`min-spare`로 조정한다. 워커가 모두 DB 풀을 기다린다면 스레드만 늘려도 DB의 동시 처리량은 그대로다. 가상 스레드를 사용한 경우는 아래 Q&A에서 따로 다룬다.
- `server.port=0`으로 랜덤 포트를 할당해 통합 테스트에서 포트 충돌을 피하는 패턴이 흔하다.
- Boot 3.4부터 graceful shutdown이 기본 활성화된다. server.shutdown=immediate로 끌 수 있으며 종료 대기는 spring.lifecycle.timeout-per-shutdown-phase로 조정한다. 종료 유예 시간, 로드밸런서 대상 해제, 진행 중 요청의 최대 시간을 맞춰 검증한다. preStop 하나로 무중단이 보장되지는 않는다.
- 서블릿 애플리케이션을 외부 WAS에 배포하려면 WAR 패키징과 `SpringBootServletInitializer`를 구성하고, Maven에서는 `spring-boot-starter-tomcat`을 `provided`로 지정해 컨테이너 의존성 충돌을 피한다. Boot 4.1.1의 실행 가능한 WAR 재패키징은 이 의존성을 `WEB-INF/lib-provided`에 남겨 `java -jar` 실행도 지원하므로, `provided`가 서버 라이브러리를 산출물에서 완전히 제거한다는 뜻은 아니다. WebFlux는 이 WAR 배포 방식을 지원하지 않는다.
- HTTP/2, 압축(`server.compression.enabled`), TLS 설정 등도 내장 서버 설정 프로퍼티(`server.*`)로 관리되며 별도 WAS 설정 파일이 필요 없다는 점이 큰 이점이다.
- **리버스 프록시 뒤의 외부 주소** — Boot 4.2로 올릴 때 내장 서버가 전달 헤더를 해석하도록 유지하려면 설정의 키와 값을 함께 바꾼다. 이전 키와 새 키를 모두 정의하면 기동에 실패한다.

  ```properties
  # Boot 4.1
  server.forward-headers-strategy=native
  ```

  ```properties
  # Boot 4.2
  server.request.header.forwarded.strategy=web-server
  ```
- **전달 헤더 형식과 경로** — 기본 헤더 형식은 `X-Forwarded-*`다. 표준 `Forwarded` 헤더를 읽고 `X-Forwarded-Prefix`도 반영하는 Tomcat 설정의 예다.

  ```properties
  server.request.header.forwarded.strategy=framework
  server.request.header.forwarded.naming=rfc-7239
  server.request.header.forwarded.use-prefix=true
  ```
- **전달 헤더의 신뢰 경계** — 경계 프록시가 외부 헤더를 제거하고 신뢰할 값으로 다시 쓴다. 실제 프록시를 거쳐 리다이렉트의 스킴·호스트·경로를 확인한다.

## 심화 Q&A

### Q. 내장 Tomcat과 외부(standalone) Tomcat에 WAR로 배포하는 방식의 근본적인 차이는 무엇이고, 언제 후자를 선택해야 하는가?
A. 내장 방식은 애플리케이션과 서버 버전이 1:1로 묶여 배포되므로 환경 간 버전 불일치 문제가 사라지고 CI/CD가 단순해진다. 반면 여러 애플리케이션이 하나의 WAS 인스턴스를 공유해야 하거나, 조직의 운영 정책상 WAS를 중앙에서 별도로 패치/관리해야 하는 레거시 인프라에서는 외부 WAS + WAR 배포가 더 적합하다. 최근에는 컨테이너 오케스트레이션 환경 확산으로 내장 방식이 사실상 기본값이 되었다.

### Q. 내장 서버의 스레드 풀 크기를 늘리는 것이 항상 처리량을 높이는가?
A. DB 커넥션 풀이 이미 포화 상태라면 WAS 스레드를 늘려도 DB 대기열이 길어지고 문맥 전환 비용으로 처리량이 떨어질 수 있다. WAS 스레드 수는 CPU 코어, DB 커넥션 수, 외부 API의 처리 용량과 함께 정한다.

### Q. Graceful shutdown 없이 배포하면 구체적으로 어떤 실패 패턴이 나타나는가?
A. 로드밸런서가 인스턴스를 트래픽 대상에서 제거하기 전에 JVM이 즉시 종료되면, 이미 라우팅된 요청이 커넥션 리셋(connection reset)으로 실패한다. `server.shutdown=graceful`을 켜면 새 요청은 거부하되 진행 중인 요청은 타임아웃 내에 완료시키지만, 로드밸런서의 헬스체크 해제 타이밍과 `preStop` 지연이 맞물리지 않으면 여전히 일부 요청 유실이 발생할 수 있어 인프라 설정과 함께 검증해야 한다.

### Q. 서블릿 스택(Tomcat)에서 리액티브 스택(Netty/WebFlux)으로 전환할 때 스레드 모델 차이가 실무에 미치는 영향은?
A. 일반적인 MVC 동기 처리는 요청 실행 동안 스레드를 점유하지만 유휴 keep-alive 연결마다 작업 스레드가 필요한 것은 아니다. Servlet 비동기 처리나 가상 스레드도 사용할 수 있다. Netty WebFlux는 이벤트 루프로 논블로킹 I/O를 처리하므로 그 위에 JDBC 같은 블로킹 작업을 실행하면 공유 루프가 막힌다. 블로킹 호출을 별도 제한된 스케줄러로 분리하거나 하위 드라이버까지 논블로킹으로 구성한다.

### Q. 같은 JVM에 여러 내장 서버 구현체(Tomcat, Jetty)가 classpath에 동시에 존재하면 어떻게 되는가?
A. 서버 자동 구성은 클래스 존재 여부와 WebServerFactory 빈 조건, 구성 순서에 따라 적용된다. 혼합 클래스패스에서 임의 선택을 기대하지 말고 기본 서버 스타터를 제외한 뒤 원하는 서버만 추가한다. 조건 평가 리포트와 실제 WebServerFactory 빈으로 결과를 확인한다.

### Q. 가상 스레드를 켠 뒤 `server.tomcat.threads.max`로 요청 동시성을 제한할 수 있는가?
A. Boot 4.1.1에서 Java 21 이상으로 `spring.threads.virtual.enabled=true`를 사용하면 Tomcat 자동 구성이 `VirtualThreadExecutor`를 설치한다. 이때 기존 작업 스레드 풀의 `max`를 요청 동시성 상한으로 사용할 수 없다. Java 25.0.2·Tomcat 11.0.24에서 `max=1`이어도 가상 스레드 요청 3개가 동시에 컨트롤러에 진입함을 확인했다. 연결 제한과 DB 풀 크기는 별개로 남으며, 하위 자원 보호가 필요하면 세마포어·벌크헤드(Bulkhead) 등으로 진행 중 작업과 대기량·대기 시간을 제한한다. 가상 스레드가 저렴하다는 사실이 DB 처리 용량을 늘리지는 않는다.

## 관련 개념
- [자동 구성 원리](자동%20구성%20원리.md)
- [Actuator와 헬스체크](Actuator와%20헬스체크.md)
- [가상 스레드](../../Java/동시성과%20멀티스레딩/가상%20스레드.md) — 서블릿 요청을 처리하는 스레드를 바꿨을 때 DB 연결을 기다리는 요청 수가 어떻게 달라지는지 본다.

## 참고 자료

적용 범위: Boot 4.1.1의 Servlet 6.1·Tomcat 11·Jetty 12.1, Boot 3.4 이후 graceful shutdown 기본값, Boot 4.2의 전달 헤더 설정.

- [Boot 시스템 요구사항](https://docs.spring.io/spring-boot/system-requirements.html) — 지원 서블릿 컨테이너.
- [Boot 4.0 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes) — starter 재구성과 Undertow 지원 제거.
- [Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html) — 종료 동작과 유예 시간의 한계.
- [Servlet 웹 애플리케이션](https://docs.spring.io/spring-boot/reference/web/servlet.html) — 내장 서버와 자동 구성.
- [SpringApplication 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/core/spring-boot/src/main/java/org/springframework/boot/SpringApplication.java)·[4.2.0 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/SpringApplication.java) — 웹 컨텍스트 refresh, 러너 실행, 준비 완료 통지 순서.
- [Boot Virtual Threads](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.virtual-threads) — 가상 스레드 활성화 조건과 풀 설정 제약.
- [Tomcat 가상 스레드 자동 구성 소스 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-tomcat/src/main/java/org/springframework/boot/tomcat/autoconfigure/TomcatVirtualThreadsWebServerFactoryCustomizer.java) — Tomcat 프로토콜 핸들러에 가상 스레드 실행기를 설치하는 설정 클래스.
- [Boot 4.1.1 Traditional Deployment](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/how-to/pages/deployment/traditional-deployment.adoc) — 서블릿 WAR 패키징·외부 컨테이너·provided 의존성 보존과 WebFlux WAR 미지원.
- [Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#forwarded-headers) — 전달 헤더 키 교체·기본 헤더·컨테이너 지원 범위.
- [ForwardedHeaderFilter API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/ForwardedHeaderFilter.html) — 신뢰 경계에서의 전달 헤더 제거.
