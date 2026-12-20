---
category: "Spring/Spring Boot 내부 동작"
tags: ["spring", "spring-boot", "actuator", "health-check", "monitoring", "kubernetes"]
updated: 2026-12-20
---

# Actuator와 헬스체크

## 핵심 정의
Spring Boot Actuator는 실행 중인 애플리케이션을 관찰하고 관리한다. HTTP로 노출한 `/actuator/health`는 헬스 상태를, `/actuator/metrics`는 메트릭을 보여 준다. 환경 설정과 스레드 덤프는 별도 엔드포인트다.

헬스체크에서 `HealthIndicator`는 DB·메시지 브로커·디스크 같은 각 구성 요소의 상태를 제공한다. `health` 엔드포인트는 이를 취합해 `UP`·`DOWN`·`OUT_OF_SERVICE`·`UNKNOWN` 등으로 응답한다. 쿠버네티스가 HTTP 검사로 요청을 보낼 대상을 고른다면 [[#트래픽을 거부했는데 왜 준비 검사가 성공할까?|앱이 트래픽을 거부할 때 실제로 어떤 HTTP 코드를 받는지]] 확인한다.

## 동작 원리 / 구조

### DB 장애가 전체 헬스에만 보이는 이유

주문 앱의 DB만 장애가 났다. 이때 **전체 헬스가 503이어도 준비 프로브가 200일 수 있다.** Boot 4.2.1에 `spring-boot-starter-actuator`를 넣고 테스트용 `db` 인디케이터는 `DOWN`, `redis`는 `UP`으로 고정했다. 앱이 기동을 마친 뒤 준비 그룹의 구성만 바꿨다.

| 헬스 경로 | 기본 그룹 | DB·Redis 포함 |
|---|---|---|
| 전체 | 503 · DOWN | 503 · DOWN |
| 생존 | 200 · UP | 200 · UP |
| 준비 | 200 · UP | 503 · DOWN |

전체는 `/actuator/health`, 생존과 준비는 각각 그 아래 `/liveness`와 `/readiness`다. 기본 준비 그룹은 애플리케이션의 준비 상태만 읽는다. 준비 그룹에 DB를 추가해야 DB 상태가 준비 응답에도 반영된다. 아래 설정은 `db`와 `redis` 인디케이터가 모두 등록된 주문 앱용이다. 등록되지 않은 이름을 넣으면 기본 멤버십 검증에서 기동에 실패한다.

```yaml
management:
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, db, redis
        liveness:
          include: livenessState
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
```

`prometheus`도 HTTP로 노출하려면 `micrometer-registry-prometheus`가 필요하다. 노출 목록은 이미 구성된 엔드포인트에 적용된다.

### 준비 그룹에 DB와 Redis만 넣으면 어떻게 될까?

이번에는 두 인디케이터가 모두 `UP`이다. Boot 4.2.1에서 준비 그룹의 `include`를 바꿔 가며 같은 서비스 포트로 준비 프로브를 조회했다. 앱이 요청을 받지 않겠다고 알리는 `REFUSING_TRAFFIC` 상태를 두 번 확인했다. 첫 번째는 Runner 실행 중이고, 두 번째는 기동한 뒤 다시 트래픽 거부 상태를 발행한 시점이다.

| 준비 그룹의 구성 | Runner 실행 중 | 기동 완료 | 다시 거부 |
|---|---:|---:|---:|
| 기본값 | 503 | 200 | 503 |
| 위 YAML | 503 | 200 | 503 |
| `db,redis`만 | 200 | 200 | 200 |

마지막 행은 DB와 Redis만 검사해 세 번 모두 `UP`을 반환했다. 앱의 준비 상태도 검사하려면 `include` 목록에 **`readinessState`를 남겨 둔다.**

각 `HealthIndicator`가 상태를 제공하고 `StatusAggregator`가 그룹 안의 상태를 모은다. 기본 우선순위는 `DOWN > OUT_OF_SERVICE > UP > UNKNOWN`이다. 임의의 그룹도 `management.endpoint.health.group.<name>.include`에 검사 대상을 지정해 `/actuator/health/<name>`에서 조회할 수 있다.

Boot 2.3에 도입된 프로브는 쿠버네티스 환경을 감지하면 기본 활성화됐다. Boot 4에서는 환경과 관계없이 `management.endpoint.health.probes.enabled=true`가 기본이다.

## 실무 관점
### 프로브가 실패하면 어떻게 대응하는가?

- liveness는 프로세스 자체 상태를 본다. 외부 의존성을 포함할 때의 재시작과 트래픽 제외는 [[#Q. 공용 DB 장애를 생존 프로브에 포함하면 어떻게 될까?|공용 DB 장애의 결과]]를 확인한다.
- Boot에서 컨텍스트 갱신 전에는 liveness가 `BROKEN`, readiness가 `REFUSING_TRAFFIC`이다. 갱신 후 Runner 실행 중에는 liveness만 `CORRECT`로 바뀐다. [[내장 WAS#포트가 열린 뒤 준비 상태가 바뀌는 시점|같은 포트의 일반 요청과 준비 프로브]]는 동기 준비 이벤트 리스너가 끝나기 전까지 각각 200과 503을 반환했다. 기동에 긴 시간이 필요한 파드는 Kubernetes `startupProbe`의 허용 시간도 정한다.
- `HealthIndicator`가 외부 시스템을 호출할 때는 타임아웃을 둔다. 응답이 늦으면 점검 요청 자체가 스레드를 오래 점유할 수 있다.

### 관리 포트를 분리한 뒤 준비 프로브가 404를 돌려준다면

관리 포트의 점검이 성공해도 실제 서비스 포트가 요청을 받지 못할 수 있다. `add-additional-paths=true`로 서비스 포트에 생존·준비 경로를 추가할 수 있다. 포트를 분리하지 않을 때도 쓸 수 있다.

서블릿 앱에서 서비스 포트를 8080, 관리 포트를 8081로 나누는 설정 예다.

```properties
server.port=8080
server.servlet.context-path=/shop
management.server.port=8081
management.server.base-path=/ops
management.endpoints.web.base-path=/actuator
management.endpoint.health.probes.add-additional-paths=true
```

- 서비스 포트에 `/shop/livez`와 `/shop/readyz`가 생긴다.
- 관리 포트에서는 `/ops/actuator/health` 아래의 `/liveness`와 `/readiness`를 그대로 쓴다.

이번에는 준비 그룹의 추가 경로를 관리 포트로 지정한다. 같은 앱의 설정에 아래 한 줄만 더하면 서비스 포트의 `/shop/readyz`도 남아 있을까?

```properties
management.endpoint.health.group.readiness.additional-path=management:/traffic
```

Boot 4.1.1·4.2.0·4.2.1에서 준비 그룹은 `readinessState`만 검사하게 하고 앱 상태를 `REFUSING_TRAFFIC`으로 두었다. 서비스 포트에서는 `/shop/readyz`, 관리 포트에서는 `/ops/traffic`을 조회했다.

| 추가 경로 | 서비스 포트 | 관리 포트 |
|---|---:|---:|
| 기본값 | 503 | 404 |
| 관리 포트로 지정 | 404 | 503 |

추가 경로가 서비스 포트에서 관리 포트로 옮겨 갔다. **404는 해당 주소에 경로가 없다는 뜻**이다. 관리 포트의 표준 경로 `/ops/actuator/health/readiness`는 두 설정에서 모두 `OUT_OF_SERVICE`와 503을 반환했다.

### 엔드포인트 접근과 상세 정보

- 웹에 기본 노출되는 엔드포인트는 `health`다. `info`도 노출하려면 `management.endpoints.web.exposure.include=health,info`를 사용한다.
- Boot 4.1.1에서 `access`는 사용 가능한 작업, `web.exposure`는 HTTP 노출, `SecurityFilterChain`은 요청자의 인증·인가를 제어한다. 사용자 정의 체인을 등록하면 Boot의 기본 보안 구성이 물러난다. [[Security Filter Chain#Q. 어느 보안 체인과도 일치하지 않은 경로는 어떻게 처리될까?|관리 경로에 적용할 체인]]을 확인한다.
- `show-details`는 상세 정보의 표시 범위를 정한다. 기본값 `never`는 숨기고, `when-authorized`는 health 역할 설정에 따라 인가된 사용자에게 표시한다. `always`를 쓰면 DB 호스트 등 내부 정보까지 보일 수 있다.

#### 기동 기록을 비우면 운영 지표도 사라질까?

`/actuator/startup`의 버퍼를 비워도 `/actuator/metrics`의 Micrometer 카운터는 별도 레지스트리에 남는다. `SpringApplication`에 `BufferingApplicationStartup`을 설정하고 `startup`을 노출하면 두 요청을 구분할 수 있다.

- `GET`은 종료된 기동 단계의 스냅샷을 반환한다.
- `POST`는 반환한 단계를 버퍼에서 비운다. `management.endpoints.access.max-permitted=read-only`이면 이 작업은 제한된다.

`metrics`를 HTTP로 노출하면 레지스트리에 등록된 지표를 조회할 수 있다. [[Spring Cache 추상화#캐시 크기는 보이는데 적중·미적중이 빠지는 경우|Caffeine 캐시 예제]]에서 통계 설정에 따라 조회 지표가 등록되는지 확인할 수 있다.

### 상태 집계와 HTTP 응답 코드의 경계

Boot 4.1.1의 `/actuator/health`에서 DB 장애로 본문 상태가 `DOWN`이라고 하자. `management.endpoint.health.status.http-mapping`의 설정에 따라 HTTP 코드는 달라진다.

| 사용자 매핑 | HTTP 코드 |
|---|---:|
| 없음 | 503 |
| `fatal=503`만 지정 | 200 |
| `fatal=503`, `down=503`, `out-of-service=503` | 503 |

기본 매핑은 `DOWN`과 `OUT_OF_SERVICE`에 503을 쓴다. 사용자 매핑이 기본값을 대체하며, 매핑이 없는 상태는 `UP`이나 `UNKNOWN`처럼 HTTP 200으로 응답한다. 프로브 결과를 읽을 때는 본문의 집계 상태와 HTTP 코드를 함께 본다.

#### 트래픽을 거부했는데 왜 준비 검사가 성공할까?

Boot 4.2.1에서 앱이 `REFUSING_TRAFFIC`을 발행했다. 전역에 다음 한 줄만 지정하고 준비 그룹의 설정을 바꿨다.

```properties
management.endpoint.health.status.http-mapping.fatal=503
```

Kubernetes v1.38.0의 HTTP 검사 코드로 로컬 앱의 `/actuator/health/readiness`를 호출했다. 세 경우 모두 검사 대상은 `readinessState` 하나였고 본문은 `{"status":"OUT_OF_SERVICE"}`였다.

| 준비 그룹의 변경 | HTTP | 검사 |
|---|---:|---|
| 자동 생성 | 503 | 실패 |
| 검사 대상만 지정 | 200 | 성공 |
| 상세 표시만 지정 | 200 | 성공 |

둘째 행은 `include=readinessState`, 셋째 행은 `show-details=never`만 지정했다.

첫 행처럼 Boot가 자동 생성하는 프로브 그룹은 자체 기본 매퍼를 사용한다. 둘째와 셋째 행은 `management.endpoint.health.group.readiness` 아래에 설정을 둬 직접 정의한 그룹이다. 그룹별 매핑이 없으면 전역 매핑을 상속한다. 전역에 `OUT_OF_SERVICE`가 빠져 있어 200을 보냈고 [[Kubernetes 프로브와 안전한 종료#HTTP 상태 코드만 보고 성공을 알 수 있을까?|HTTP 검사]]는 성공했다.

앞의 [[#준비 그룹에 DB와 Redis만 넣으면 어떻게 될까?|DB·Redis만 검사한 예]]도 트래픽을 거부하는 동안 200을 반환했다. 두 실험에서 **200을 받은 뒤 어느 설정부터 볼지**는 준비 프로브의 응답 본문으로 구분할 수 있다.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 14
    rankSpacing: 22
---
flowchart TD
    accTitle: 앱이 트래픽을 거부하는데 준비 프로브가 200을 반환한 두 경로
    accDescr: 준비 프로브 본문이 UP이면 DB와 Redis만 검사했던 그룹의 멤버를 확인한다. OUT_OF_SERVICE이면 상태가 이미 반영됐으므로 그룹이 상속한 HTTP 상태 코드 매핑을 확인한다.
    R["트래픽 거부 중<br/>준비 프로브 200"] --> S{"본문의 상태"}
    S --> U["UP"]
    S --> O["OUT_OF_SERVICE"]
    U --> G["검사 대상 확인<br/>앱 상태가 빠짐"]
    O --> M["HTTP 매핑 확인<br/>503 지정이 빠짐"]
```

이번 실험에서 다음 두 줄을 전역에 추가하니 세 경우 모두 503으로 검사에 실패했다. 특정 그룹에만 다른 코드를 쓰려면 그 그룹의 `status.http-mapping`을 별도로 지정한다.

```properties
management.endpoint.health.status.http-mapping.down=503
management.endpoint.health.status.http-mapping.out-of-service=503
```

Boot 4.1.1에서 `readiness` 그룹의 HTTP 매핑만 따로 지정하고 `include`·`exclude`를 생략하면 등록된 전체 인디케이터가 그룹에 들어간다. Boot 4.2.0부터 `include`·`exclude`를 모두 생략한 프로브 그룹은 표시 설정이나 HTTP 매핑을 바꿔도 전용 인디케이터(`livenessState` 또는 `readinessState`)를 유지한다.

## 심화 Q&A

### Q. 공용 DB 장애를 생존 프로브에 포함하면 어떻게 될까?
공용 DB 장애가 liveness에 반영되면 정상 프로세스까지 재시작을 반복할 수 있다. readiness에만 반영하면 준비되지 않은 파드를 서비스의 트래픽 대상에서 제외할 수 있다. DB를 모든 파드가 공유한다면 전체 트래픽 제외와 대체 응답 제공 중 어느 쪽이 서비스 계약에 맞는지 판단한다.

### Q. DB 점검이 예외로 끝나면 항상 503이 될까?
기본 매핑에서 검사기가 예외를 `DOWN`으로 바꾸면 503을 받는다. 검사기 밖으로 예외가 전파된 경우에는 500을 받았다.

Boot 4.2.1의 서블릿 앱에서 DB 조회를 대신하는 테스트 함수가 `IllegalStateException`을 던지게 했다. HTTP 상태 매핑은 기본값이고 별도 예외 처리기는 없다.

| DB 인디케이터 구현 | 전체 헬스 응답 |
|---|---|
| `HealthIndicator`에서 예외 전파 | 500 · 오류 본문 |
| 예외를 잡아 `Health.down()`으로 상태 생성 | 503 · `DOWN` |
| `AbstractHealthIndicator` 사용 | 503 · `DOWN` |

마지막 행은 `doHealthCheck()`에서 예외가 발생했다. 상위 클래스가 `Exception`을 잡아 `DOWN`을 만들었다. 첫 행은 상태를 반환하기 전에 검사 자체가 실패했다.

### Q. 전체 상태를 캐시하면 준비 프로브도 같은 값을 돌려줄까?
전체 조회가 캐시를 읽을 때도 그룹 경로는 다시 검사할 수 있다. 기본 `health` 캐시의 유효 시간(TTL)은 0ms다. 다음처럼 5초로 바꿨다.

```properties
management.endpoint.health.cache.time-to-live=5s
```

Boot 4.1.1·4.2.0에서 테스트용 DB 인디케이터를 등록하고 `readiness` 그룹에는 이 인디케이터만 넣었다. `/actuator/health`와 `/actuator/health/readiness`에서 둘 다 200·`UP`을 확인한 뒤 인디케이터가 `DOWN`을 반환하도록 바꿨다. 첫 조회 후 5초 안에 두 경로를 다시 호출했다.

| 다시 호출한 경로 | HTTP와 본문 상태 | 인디케이터 호출 |
|---|---|---:|
| 전체 `health` | 200 · `UP` | 0회 |
| `readiness` 그룹 | 503 · `DOWN` | 1회 |

전체 조회는 경로 인자 없이 캐시된 응답을 읽었다. 그룹 조회에는 `readiness`가 경로 인자로 전달되어 인디케이터를 다시 실행했다. 외부 검사 자체를 따로 캐싱한다면 상태 변화 감지 시간에 그 TTL과 프로브 주기도 포함한다.

### Q. `UP`과 `UNKNOWN`이 함께 있으면 무엇이 남을까?
`UP`과 `UNKNOWN`만 있으면 기본 집계 결과는 `UP`이다. Boot 4.2.1에서 `db`는 `UNKNOWN`, `redis`는 `UP`으로 두고 이 둘만 포함한 `/actuator/health/orders`를 조회했다.

| 바꾼 설정 | 본문 상태 | HTTP |
|---|---|---:|
| 기본값 | `UP` | 200 |
| 집계 순서만 변경 | `UNKNOWN` | 200 |
| 집계 순서와 코드 매핑 변경 | `UNKNOWN` | 503 |

둘째 행에서는 `management.endpoint.health.status.order`를 `down,out-of-service,unknown,up`으로 설정했다. 셋째 행에서는 `status.http-mapping`에도 `unknown`, `down`, `out-of-service`를 각각 503으로 등록했다. **집계 순서를 바꿔도 HTTP 코드는 따로 정해야 한다.** 세 경우 모두 기본 준비 그룹은 두 인디케이터를 읽지 않아 200이었다.

### Q. 관리 엔드포인트마다 접근 권한을 나눠야 하는 이유는?
엔드포인트마다 공개하는 정보와 허용하는 작업이 다르다. 예를 들어 기동 기록을 읽을 권한과 [[#기동 기록을 비우면 운영 지표도 사라질까?|기록을 비울 권한]]은 따로 정할 수 있다.

- **설정값** — Boot 4.2.1에서 `/env`·`/configprops`의 값은 기본적으로 가려진다. `show-values`로 공개 범위를 넓혀도 사용자 정의 `SanitizingFunction`이 적용되는 값은 가려질 수 있다.
- **실행 정보** — `/heapdump`에는 메모리에 남은 민감 정보가, `/threaddump`에는 내부 실행 경로가 들어갈 수 있다. `/info`도 어떤 내용이 실리는지 확인한 뒤 공개 범위를 정한다.

### Q. 준비 상태가 `UP`인데 주문 조회가 실패하는 이유는?
기본 준비 그룹은 주문 조회에 필요한 DB를 검사하지 않는다. [[#Q. DB 점검이 예외로 끝나면 항상 503이 될까?|세 가지 점검 구현]]에서 같은 함수를 호출하는 `GET /orders/42`도 함께 확인했다.

- `/actuator/health/readiness`는 DB 함수를 한 번도 부르지 않고 세 경우 모두 200과 `UP`을 반환했다.
- `/orders/42`는 요청마다 DB 함수를 한 번 불러 세 경우 모두 500으로 끝났다. 함수가 정상일 때는 200이었다.

준비 프로브와 함께 주문 조회의 오류율과 응답 시간을 확인한다. 서비스가 쓰는 포트와 관리 포트가 분리돼 있다면 실제 서비스 포트로도 점검한다.

## 관련 개념
- [내장 WAS](내장%20WAS.md) — 같은 포트에서 일반 요청에 200을 보내는 동안에도 준비 프로브는 왜 503을 반환하는지 살펴본다.
- [자동 구성 원리](자동%20구성%20원리.md)
- [Kubernetes 프로브와 안전한 종료](../../인프라와%20운영/오케스트레이션/Kubernetes%20프로브와%20안전한%20종료.md)

## 참고 자료

Spring Boot 4.1.1·4.2.0·4.2.1의 프로브를 다룬다. 기본 활성화 조건은 Boot 3.x와 비교하고, HTTP 응답 판정은 Kubernetes 1.38.0을 기준으로 한다.

### 프로브 구성과 HTTP 상태 코드

- [Actuator Endpoints — Boot 4.2.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/endpoints.adoc) — 상태 집계·프로브 그룹·추가 경로와 설정값 마스킹.
- 프로브 그룹 [4.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroups.java) · [4.2.0 소스](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroups.java) — 사용자 그룹 멤버십과 추가 경로 처리.
- [AvailabilityProbesHealthEndpointGroup 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroup.java) — Boot가 자동 생성하는 프로브 그룹의 기본 상태 매퍼.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#miscellaneous) — 프로브 그룹의 기본 멤버십 유지.
- [AbstractHealthIndicator 4.2.1](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/contributor/AbstractHealthIndicator.java#L65-L76) — 검사 중 `Exception`을 `DOWN`으로 변환하는 경로.
- Boot 4.2.1 [준비 그룹 선택](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroups.java#L68-L92) · [기본 매퍼](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroup.java#L57-L60) · [그룹 매핑 상속](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AutoConfiguredHealthEndpointGroups.java#L104-L107) — 프로브 전용 멤버십과 HTTP 매핑의 결정 조건.
- [Kubernetes v1.38.0 HTTP 검사](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/probe/http/http.go#L127-L148) — 본문을 읽은 뒤 응답 코드로 검사 결과를 정하는 과정.
- [Boot 4.1.1 Endpoints 고정 문서](https://github.com/spring-projects/spring-boot/blob/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/endpoints.adoc) — 기본·사용자 상태 매핑, 사용자 정의 그룹의 상속, endpoint access·노출·보안 체인의 범위.
- [SimpleHttpCodeStatusMapper 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/actuate/endpoint/SimpleHttpCodeStatusMapper.java) — 사용자 매핑 선택과 미등록 상태의 200 반환.

### 관리 포트와 엔드포인트 사용

- [Monitoring and Management Over HTTP — Boot 4.2.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/monitoring.adoc) — 공유·분리 포트에서 HTTP 기본 경로의 기준.
- [Actuator 설정 속성](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — health 기본값과 캐시 TTL.
- [Actuator 캐시 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/endpoint/invoker/cache/CachingOperationInvoker.java) · [4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/endpoint/invoker/cache/CachingOperationInvoker.java) — 호출에 입력값이 있으면 실제 연산을 실행한다.
- [Prometheus 자동 구성 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-micrometer-metrics/src/main/java/org/springframework/boot/micrometer/metrics/autoconfigure/export/prometheus/PrometheusMetricsExportAutoConfiguration.java) — 레지스트리 의존성과 자동 구성 조건.
- [StartupEndpointAutoConfiguration 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-actuator-autoconfigure/src/main/java/org/springframework/boot/actuate/autoconfigure/startup/StartupEndpointAutoConfiguration.java) — 버퍼형 시작 단계 기록기가 있는 경우 엔드포인트 구성.
- [StartupEndpoint 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/startup/StartupEndpoint.java) — 조회와 버퍼 비우기의 read·write 작업 구분.
