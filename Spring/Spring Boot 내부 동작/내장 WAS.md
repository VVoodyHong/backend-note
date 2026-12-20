---
category: "Spring/Spring Boot 내부 동작"
tags: ["spring", "spring-boot", "tomcat", "내장서버", "was"]
aliases: ["Embedded Web Application Server"]
updated: 2026-12-20
---

# 내장 WAS

## 핵심 정의
내장 WAS(Embedded Web Application Server)를 쓰면 애플리케이션이 자신의 JVM에서 웹 서버를 함께 시작한다. 실행 가능한 자바 아카이브(Java Archive, JAR)나 웹 아카이브(Web Archive, WAR)에 서버를 포함하므로 앱 코드와 서버 버전을 함께 배포한다. 외부 WAS에 WAR를 배포하면 이미 실행 중인 서버가 앱을 불러온다.

서버와 앱이 한 프로세스에서 돌아가도 [[#포트가 열린 뒤 준비 상태가 바뀌는 시점|포트가 열린 시점과 앱이 요청을 받을 준비를 마친 시점]]은 다를 수 있다.

Spring Boot 4에서 `spring-boot-starter-webmvc`는 폐기 예정인 `spring-boot-starter-web`을 대체하며 기본 서버인 Tomcat을 포함한다. `spring-boot-starter-webflux`의 기본 서버는 Netty다. 필요하면 서버 스타터를 교체해 Jetty를 쓸 수 있다.

## 동작 원리 / 구조

```mermaid
---
config:
  flowchart:
    rankSpacing: 28
---
flowchart TD
    accTitle: Tomcat의 요청 수신과 Boot의 트래픽 준비 시점
    accDescr: SpringApplication.run이 컨텍스트를 새로 고치는 동안 onRefresh에서 서버 팩토리가 Tomcat을 만든다. Tomcat이 시작하면 포트에서 요청을 받을 수 있다. 새로 고침이 끝난 뒤 Runner를 실행하고 동기 준비 이벤트 리스너가 반환하면 ACCEPTING_TRAFFIC으로 바꾼다. 그 뒤 run이 반환된다.
    R["SpringApplication.run()<br/>onRefresh에서 팩토리로 Tomcat 생성"]
    R --> S["Tomcat 시작<br/>포트에서 요청 수신"]
    S --> A["refresh 완료<br/>Runner → 동기 준비 리스너"]
    A --> E["ACCEPTING_TRAFFIC<br/>run() 반환"]
```

### 포트가 열린 뒤 준비 상태가 바뀌는 시점

Boot 4.2.0과 내장 Tomcat 11.0.27에서 같은 포트로 `GET /hello`와 `GET /actuator/health/readiness`를 각각 보냈다. 기본 프로브 그룹과 동기 이벤트 발행을 사용했다.

| 확인 시점 | `/hello` | readiness 프로브 |
|---|---:|---|
| Runner 실행 중 | 200 | 503 · `OUT_OF_SERVICE` |
| 동기 준비 이벤트 리스너 실행 중 | 200 | 503 · `OUT_OF_SERVICE` |
| `run()` 반환 뒤 | 200 | 200 · `UP` |

Boot는 `ApplicationReadyEvent`의 동기 리스너가 반환한 뒤 `ACCEPTING_TRAFFIC`을 발행한다. Boot 4.1.1에서도 Runner 실행 중 `/hello`가 200을 반환하는 동안 내부 준비 상태는 `REFUSING_TRAFFIC`이었다.

배포에서 요청을 보낼 시점은 준비 프로브로 판단한다. 프로브가 예상과 달리 200이라면 [[Actuator와 헬스체크#준비 그룹에 DB와 Redis만 넣으면 어떻게 될까?|앱의 준비 상태를 검사 목록에 넣었는지]]와 [[Actuator와 헬스체크#상태 집계와 HTTP 응답 코드의 경계|상태별 HTTP 코드]]를 확인한다.

### 웹 서버 구성 요소

1. `ServletWebServerApplicationContext`가 컨텍스트를 갱신하다 `onRefresh()`에서 웹 서버 생성을 시작한다.
2. `ServletWebServerFactory` 빈이 서버를 만든다. 자동 구성은 클래스패스와 이미 등록된 빈을 확인해 [[#Q. Tomcat과 Jetty를 모두 넣으면 어느 서버가 뜰까?|사용할 팩토리]]를 결정한다.
3. Boot는 `WebServer` 인터페이스의 `start()`, `stop()`, `getPort()`로 서버를 시작·정지하거나 실제 포트를 조회한다.

### 실행 JAR에서 가장 먼저 호출되는 클래스

실행 JAR에서 앱 클래스는 `BOOT-INF/classes/`에, 내장 Tomcat을 포함한 의존 JAR는 `BOOT-INF/lib/`에 있다. 런처는 `org/springframework/boot/loader/` 아래에 있다.

```text
target/app.jar
├── META-INF/MANIFEST.MF
├── BOOT-INF/
│   ├── classes/
│   └── lib/
└── org/…/loader/
```

Boot 4.2.1의 Maven 플러그인으로 패키징한 주문 앱에서 실행 순서를 확인했다. `unzip`이 있다면 프로젝트 루트에서 매니페스트를 읽을 수 있다.

```shell
unzip -p target/app.jar META-INF/MANIFEST.MF
```

- `Main-Class`는 `org.springframework.boot.loader.launch.JarLauncher`다. `java -jar target/app.jar`를 실행하면 JVM이 이 런처를 먼저 부른다.
- `Start-Class`는 `lab.Orders`다. 런처는 앱 클래스와 의존 JAR를 읽을 수 있게 준비하고 `lab.Orders`의 `main()`을 호출한다.

앱의 `main()`이 `SpringApplication.run()`을 호출하면 처음 그림의 서버 초기화가 시작된다.

## 실무 관점

### 포트와 요청 처리 한도

통합 테스트에서 `server.port=0`으로 빈 포트를 배정받으면 어디로 요청할까? Boot 4.2.1에서 기동 후에도 `server.port`는 `0`이었다. 이 실행에서 `local.server.port`와 `WebServer.getPort()`는 둘 다 `49768`이었다. 클라이언트에는 실행마다 달라질 수 있는 **실제 포트**를 넘긴다.

플랫폼 스레드 기반 Tomcat에서는 연결을 기다리는 곳과 요청을 실행하는 곳이 다르다.

- `server.tomcat.max-connections`는 서버가 받아 처리할 연결 수를 제한한다.
- `server.tomcat.accept-count`는 연결 한도에 도달했을 때 운영체제가 관리하는 대기열에 관한 설정이다.
- `server.tomcat.threads.max`와 `min-spare`는 이미 받은 요청을 실행할 워커 수를 조정한다.

HTTP/2, 압축(`server.compression.enabled`), TLS도 `server.*` 설정으로 관리한다. Boot 3.4부터는 정상 종료(graceful shutdown)가 기본이다. `server.shutdown=immediate`로 대기를 끌 수 있다. `spring.lifecycle.timeout-per-shutdown-phase`로 정한 단계별 한도와 로드밸런서의 대상 해제 시각, 진행 중 요청의 최대 시간을 함께 확인한다.

### 프록시가 넘긴 외부 주소와 경로

Boot 4.1에서 내장 서버가 전달 헤더를 해석하도록 `server.forward-headers-strategy=native`를 썼다면 4.2의 새 키와 값은 `server.request.header.forwarded.strategy=web-server`다. 이전 키와 새 키를 모두 정의하면 기동에 실패한다.

기본 헤더 형식은 `X-Forwarded-*`다. 아래 예에서는 신뢰하는 프록시가 표준 `Forwarded`와 경로 접두사 `X-Forwarded-Prefix`를 보낸다. 내장 Tomcat에서 두 값을 함께 읽으려면 **프레임워크 필터**에 해석을 맡긴다.

```properties
server.request.header.forwarded.strategy=framework
server.request.header.forwarded.naming=rfc-7239
server.request.header.forwarded.use-prefix=true
```

Boot 4.2.1과 Tomcat 11.0.30에 프록시 뒤의 요청을 재현했다. `GET /orders/42`에 다음 두 헤더를 주고 컨트롤러에서 `request.getRequestURL()`을 읽었다.

```http
Forwarded: proto=https;host=orders.example.com
X-Forwarded-Prefix: /shop
```

두 경우 모두 스킴과 호스트는 `https://orders.example.com`이었다. `use-prefix`만 바꾸면 뒤에 붙는 경로가 달라졌다.

| 접두사 반영 | 경로 |
|---|---|
| 기본값 `false` | `/orders/42` |
| `true` | `/shop/orders/42` |

같은 설정에서 처리 전략을 `web-server`로 바꾸면 이 Tomcat은 RFC 7239 형식을 지원하지 않아 기동에 실패했다. 운영에서는 경계 프록시가 외부에서 온 전달 헤더를 제거한 뒤 신뢰할 값으로 다시 쓴다. 리다이렉트가 반환하는 주소도 실제 프록시를 거쳐 확인한다.

### 요청 헤더 제한에 걸리면 필터는 실행될까?

Boot 4.2.0과 내장 Tomcat 11.0.27에 HTTP/1.1로 `GET /orders/42`를 보냈다. `X-Request-Id` 값의 길이만 바꾸고, 서버에서 요청 필터와 컨트롤러의 진입을 셌다. 비교할 작은 한도는 다음과 같이 설정했다.

```properties
server.max-http-request-header-size=256B
```

| 서버의 한도 | 값 32바이트 | 값 400바이트 |
|---|---|---|
| 256바이트 | 200 | 400 |
| 기본값 8KiB | 200 | 200 |

세 200 응답에서는 필터와 컨트롤러가 각각 한 번 실행됐다. 400은 Tomcat이 요청을 읽는 중에 반환했고 두 곳의 진입 횟수는 0이었다. 이 Tomcat 한도에는 요청 줄과 전체 헤더가 들어간다. 애플리케이션 로그 없이 400이 돌아오면 프록시와 내장 커넥터가 적용하는 헤더 한도를 각각 확인한다.

## 심화 Q&A

### Q. 외부 Tomcat에 WAR를 배포하면 서버 패치는 누가 맡을까?
외부 서버를 운영하는 팀이 Tomcat을 패치한다. 서버를 여러 앱이 공유하면 변경이 각 앱에 미치는 영향도 확인한다. 내장 Tomcat은 새 버전을 포함한 앱을 다시 빌드해 배포한다.

외부 서버용 서블릿 앱은 WAR로 패키징하고 `SpringBootServletInitializer`를 구성한다. Maven에서는 `spring-boot-starter-tomcat`을 `provided`로 지정해 컨테이너 의존성 충돌을 피한다. Boot 4.1.1의 실행 가능한 WAR에는 이 의존성이 `WEB-INF/lib-provided`에 남아 `java -jar` 실행도 가능하다. WebFlux는 이 WAR 배포 방식을 지원하지 않는다.

### Q. WAS 스레드 수를 늘리면 처리량도 늘어날까?
DB 커넥션 풀이 이미 포화 상태라면 WAS 스레드를 늘려도 DB 대기열이 길어지고 문맥 전환 비용으로 처리량이 떨어질 수 있다. WAS 스레드 수는 CPU 코어, DB 커넥션 수, 외부 API의 처리 용량과 함께 정한다.

### Q. 정상 종료를 켜도 배포 중 요청이 끊기는 이유는?
로드밸런서에서 인스턴스를 제외하기 전에 JVM이 종료되면 진행 중인 요청이 끊기거나 새 요청이 도착하지 못할 수 있다. 정상 종료를 켜도 서버가 진행 중인 요청을 기다리는 동안 로드밸런서가 종료 중인 인스턴스에 새 요청을 보낼 수 있다. 준비 상태 변경, 라우팅 대상 제외, 서버 종료 시각을 함께 확인한다.

### Q. MVC에서 WebFlux로 옮길 때 JDBC 호출은 어디서 기다릴까?
JDBC 호출은 호출한 스레드에서 기다린다. Netty 기반 WebFlux에서 이벤트 루프가 직접 호출하면 이 루프가 맡은 다른 요청도 늦어진다. 블로킹 호출은 별도의 제한된 스케줄러에 맡기거나 하위 드라이버까지 논블로킹으로 구성한다.

동기 MVC에서는 요청을 실행하는 동안 워커를 점유한다. 유휴 keep-alive 연결마다 작업 스레드를 붙여 두지는 않는다. 서블릿 비동기 처리나 가상 스레드도 선택할 수 있다.

### Q. Tomcat과 Jetty를 모두 넣으면 어느 서버가 뜰까?
Boot 4.2.1의 이 MVC 앱에서는 Jetty가 먼저 팩토리 빈을 등록했다. Tomcat 11.0.30과 Jetty 12.1.16을 사용했다. 모든 구성에서 `GET /hello`는 200이어서 상태 코드만으로 서버를 구별할 수 없었다.

| MVC 스타터의 서버 의존성 | 기동한 서버 |
|---|---|
| 기본 Tomcat | Tomcat |
| Tomcat에 Jetty 추가 | Jetty |
| 두 서버를 두고 클래스패스 역순 | Jetty |
| Tomcat 제외 후 Jetty 추가 | Jetty |

두 서버의 팩토리 등록 조건은 현재 컨텍스트에 `ServletWebServerFactory`가 없는지 검사한다. 조건 평가 리포트에서 Tomcat 쪽은 이미 등록된 `jettyServletWebServerFactory`를 발견해 등록을 건너뛰었다. [[자동 구성 원리#Q. 기본 빈의 조건을 먼저 검사하면 빈이 두 개 생길까?|빈 정의를 평가한 순서]]가 영향을 준다.

이 순서에 의존하지 않으려면 `spring-boot-starter-tomcat`을 제외하고 `spring-boot-starter-jetty`를 추가한다. Boot 3.x에서 쓰던 Undertow 스타터는 4.0부터 지원 대상에서 빠졌다.

### Q. 가상 스레드에서도 Tomcat의 `max`가 적용될까?
Boot 4.1.1의 `server.tomcat.threads.max`는 가상 스레드의 동시 요청 수를 제한하지 않는다. Java 21 이상으로 `spring.threads.virtual.enabled=true`를 사용하면 Tomcat 자동 구성이 `VirtualThreadExecutor`를 설치한다. Java 25.0.2·Tomcat 11.0.24에서 `max=1`이어도 요청 3개가 가상 스레드에서 동시에 컨트롤러에 진입했다.

연결 한도와 DB 풀 크기는 그대로다. 하위 자원을 보호하려면 세마포어·벌크헤드(Bulkhead) 등으로 동시 실행 수와 대기량·대기 시간을 제한한다.

## 관련 개념
- [자동 구성 원리](자동%20구성%20원리.md)
- [Actuator와 헬스체크](Actuator와%20헬스체크.md)
- [가상 스레드](../../Java/동시성과%20멀티스레딩/가상%20스레드.md) — 서블릿 요청을 처리하는 스레드를 바꿨을 때 DB 연결을 기다리는 요청 수가 어떻게 달라지는지 본다.

## 참고 자료

Spring Boot 4.1.1·4.2.0·4.2.1에서 Servlet 6.1과 Tomcat 11·Jetty 12.1을 다룬다. 정상 종료 기본값은 Boot 3.4 이후, 전달 헤더 설정은 4.2, 실행 JAR은 4.2.1 기준이다.

### 웹 서버 선택과 기동·종료

- [Boot 시스템 요구사항](https://docs.spring.io/spring-boot/system-requirements.html) — 지원 서블릿 컨테이너.
- [Boot 4.0 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes) — starter 재구성과 Undertow 지원 제거.
- [Servlet 웹 애플리케이션](https://docs.spring.io/spring-boot/reference/web/servlet.html) — 내장 서버와 자동 구성.
- Boot 4.2.1 [Tomcat](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-tomcat/src/main/java/org/springframework/boot/tomcat/autoconfigure/servlet/TomcatServletWebServerAutoConfiguration.java#L44-L61) · [Jetty](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-jetty/src/main/java/org/springframework/boot/jetty/autoconfigure/servlet/JettyServletWebServerAutoConfiguration.java#L49-L60) — 현재 컨텍스트의 서블릿 서버 팩토리를 검사하는 조건.
- [SpringApplication 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/core/spring-boot/src/main/java/org/springframework/boot/SpringApplication.java)·[4.2.0 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/SpringApplication.java) — 웹 컨텍스트 refresh, 러너 실행, 준비 완료 통지 순서.
- [Boot 4.2.1 실행 JAR](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/specification/pages/executable-jar/launching.adoc) — `Main-Class` 런처와 `Start-Class` 애플리케이션 클래스.
- [Boot 4.1.1 Traditional Deployment](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/how-to/pages/deployment/traditional-deployment.adoc) — 서블릿 WAR 패키징·외부 컨테이너·provided 의존성 보존과 WebFlux WAR 미지원.
- [Boot 4.2.0 시작 이벤트](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/context/event/EventPublishingRunListener.java) — 준비 이벤트 발행과 트래픽 수락 상태 전환의 순서.
- [Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html) — 종료 동작과 유예 시간의 한계.

### 포트와 스레드·연결 제한

- [Boot 4.2.1 웹 서버 포트](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/how-to/pages/webserver.adoc) — 포트 자동 배정과 서버 초기화 뒤의 실제 포트 조회.
- [Boot 4.2.1 서버 속성](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) · [Tomcat 11 HTTP 커넥터](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html) — 처리 스레드 수, 연결 한도와 운영체제의 연결 대기열.
- [Boot Virtual Threads](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.virtual-threads) — 가상 스레드 활성화 조건과 풀 설정 제약.
- [Tomcat 가상 스레드 자동 구성 소스 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-tomcat/src/main/java/org/springframework/boot/tomcat/autoconfigure/TomcatVirtualThreadsWebServerFactoryCustomizer.java) — Tomcat 프로토콜 핸들러에 가상 스레드 실행기를 설치하는 설정 클래스.

### 전달 헤더와 요청 크기 검사

- [Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#forwarded-headers) — 전달 헤더 키 교체·기본 헤더·컨테이너 지원 범위.
- [ForwardedHeaderFilter 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/web/filter/ForwardedHeaderFilter.html) — 신뢰 경계에서의 전달 헤더 제거.
- [Boot 4.2.0의 요청 헤더 설정](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-web-server/src/main/java/org/springframework/boot/web/server/autoconfigure/ServerProperties.java) — 기본 한도와 Tomcat의 합산 범위.
- [Tomcat 11.0.27의 HTTP/1.1 처리](https://raw.githubusercontent.com/apache/tomcat/11.0.27/java/org/apache/coyote/http11/Http11Processor.java) — 헤더 구문 분석 오류에서 400을 생성하는 경로.
