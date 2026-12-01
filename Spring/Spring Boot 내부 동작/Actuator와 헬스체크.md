---
category: "Spring/Spring Boot 내부 동작"
tags: ["spring", "spring-boot", "actuator", "헬스체크", "모니터링", "kubernetes"]
updated: 2026-12-01
---

# Actuator와 헬스체크

## 핵심 정의
Spring Boot Actuator는 실행 중인 애플리케이션을 관찰하고 관리한다. HTTP로 노출한 `/actuator/health`는 헬스 상태를, `/actuator/metrics`는 메트릭을 보여 준다. 환경 설정과 스레드 덤프는 별도 엔드포인트다.

헬스체크에서 `HealthIndicator`는 DB·메시지 브로커·디스크 같은 각 구성 요소의 상태를 제공한다. `health` 엔드포인트는 이를 취합해 `UP`·`DOWN`·`OUT_OF_SERVICE`·`UNKNOWN` 등으로 응답한다. 쿠버네티스나 로드밸런서는 필요한 검사 결과를 보고 프로세스를 재시작할지, 해당 인스턴스에 요청을 보낼지 결정한다.

## 동작 원리 / 구조

아래 YAML은 readiness 그룹에 DB와 Redis를 추가한다. 다른 상태가 모두 `UP`인 채 **DB만 `DOWN`**이 되면 같은 인스턴스의 세 엔드포인트는 다음과 같이 응답한다. HTTP 상태는 기본 매핑 기준이다.

| `/actuator/health` 아래 경로 | 이 설정에서 보게 되는 결과 |
|---|---|
| 기본 경로 | 전체 집계에 DB가 들어가므로 `DOWN` · 503 |
| `/liveness` | 포함된 `livenessState`가 유지되어 `UP` · 200 |
| `/readiness` | 명시적으로 포함한 DB 때문에 `DOWN` · 503 |

- 각 `HealthIndicator`는 `health()` 메서드에서 `Health.up()`/`Health.down()` 등으로 상태와 세부 정보(details)를 반환한다.
- StatusAggregator가 상태들을 우선순위로 집계한다. 기본 순서는 DOWN > OUT_OF_SERVICE > UP > UNKNOWN이다. HealthAggregator는 예전 API 명칭이므로 현재 코드에 그대로 사용하지 않는다.
- **헬스 그룹(health groups)**: `management.endpoint.health.group.<name>.include=db,redis` 형태로 특정 인디케이터만 묶어 별도 하위 경로(`/actuator/health/<name>`)로 노출할 수 있다.
- **Liveness와 Readiness 프로브** — 두 헬스 지표는 `ApplicationAvailability`에서 각각 생존·준비 상태를 읽는다. 표준 경로는 `/actuator/health/liveness`와 `/actuator/health/readiness`다. Boot 2.3에 도입된 프로브는 쿠버네티스 환경을 감지하면 기본 활성화됐다. Boot 4에서는 환경과 관계없이 다음 설정이 기본이다.

  ```properties
  management.endpoint.health.probes.enabled=true
  ```
- liveness는 기본적으로 외부 의존성(DB 등)을 포함하지 않는다. 애플리케이션 프로세스 자체의 정상 여부만 판단해야 불필요한 재시작을 방지할 수 있다는 설계 의도 때문이다. readiness는 트래픽 수신 가능 여부이므로 필요에 따라 외부 의존성 체크를 그룹에 포함시킨다.

아래 Spring Boot 4.1.1·4.2.0 예에서는 `spring-boot-starter-actuator`와 `db`·`redis` 헬스 인디케이터가 필요하다. 등록되지 않은 이름을 그룹에 포함하면 기본 멤버십 검증에서 기동에 실패한다.

`prometheus`를 HTTP로 노출하려면 `micrometer-registry-prometheus`도 의존성에 추가한다. 노출 목록은 이미 구성된 엔드포인트에 적용된다. [Prometheus 자동 구성](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-micrometer-metrics/src/main/java/org/springframework/boot/micrometer/metrics/autoconfigure/export/prometheus/PrometheusMetricsExportAutoConfiguration.java)

```yaml
management:
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, db, redis # 해당 인디케이터가 등록돼 있고 필수 의존성인 경우
        liveness:
          include: livenessState
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
```

## 실무 관점
- 기본적으로 `show-details`는 `never`이므로 세부 원인(details)이 응답에 담기지 않는다. 운영 트러블슈팅을 위해 `when-authorized`(설정된 health roles에 따라 인가된 사용자에게) 또는 내부망 한정으로 `always`를 설정하는 경우가 많다. 외부에 무분별하게 노출하면 내부 인프라 정보(DB 호스트 등) 유출 위험이 있다.
- DB나 캐시를 liveness에 포함하면 외부 장애가 났을 때 프로세스가 정상인 파드도 재시작될 수 있다. Liveness는 프로세스 자체 상태를 본다. 외부 의존성을 readiness에 넣을지는 요청을 계속 받아도 되는지로 판단한다.
- 웹에 기본 노출되는 엔드포인트는 `health`다. 운영 환경에서는 필요한 항목을 명시한다. 다음 예는 `info`도 노출한다.

  ```properties
  management.endpoints.web.exposure.include=health,info
  ```
- **노출과 인증은 별도 설정**: Boot 4.1.1의 endpoint `access`는 사용 가능한 작업, `web.exposure`는 HTTP 노출, `SecurityFilterChain`은 요청자의 인증·인가를 제어한다. `access=unrestricted`나 `include` 자체가 인증 정책은 아니다. 사용자 정의 체인을 하나라도 등록하면 Boot의 기본 보안 구성이 물러나므로 관리 경로와 일반 API를 모두 보호하는 체인이 필요하다. `health.show-details=when-authorized`도 상세 정보 표시 조건일 뿐 엔드포인트 접근 제한을 대신하지 않는다.
- `HealthIndicator`를 커스텀으로 만들 때 외부 호출에 타임아웃을 걸지 않으면, 그 자체가 헬스체크 응답 지연 및 스레드 점유로 이어져 오히려 헬스체크가 장애의 원인이 될 수 있다.
- **관리 포트 분리** — 관리 포트에서 상태 점검이 성공해도 실제 서비스 포트가 요청을 받지 못할 수 있다. 다음 설정은 애플리케이션 포트에도 `/livez`와 `/readyz`를 추가한다. 관리 포트를 분리하지 않은 경우에도 쓸 수 있다.

  ```properties
  management.endpoint.health.probes.add-additional-paths=true
  ```

  서비스 컨텍스트 경로가 `/shop`이면 준비 상태는 `/shop/readyz`에서 확인한다. 관리 포트에 다음처럼 별도 기본 경로를 주면 표준 헬스 주소는 `/ops/actuator/health`가 된다.

  ```properties
  management.server.base-path=/ops
  management.endpoints.web.base-path=/actuator
  ```
- **프로브의 추가 경로** — readiness 그룹에 `additional-path`를 지정하면 기본 추가 경로를 대신한다. 아래 설정에서 관리 서버의 기본 경로가 `/ops`라면 관리 포트의 `/ops/traffic`으로 조회한다. 표준 readiness 그룹 경로도 계속 쓸 수 있다.

  ```yaml
  management:
    endpoint:
      health:
        group:
          readiness:
            additional-path: "management:/traffic"
  ```
- **공유 의존성의 readiness**: 기본 readiness 그룹에는 외부 인디케이터가 자동 포함되지 않는다. 공용 DB를 모든 파드의 readiness에 넣으면 DB 장애 때 모든 파드가 트래픽 대상에서 제외될 수 있다. DB 없이 제공할 수 있는 기능, 호출자 오류 처리와 대체 응답을 고려해 포함 여부를 정한다. readiness 실패가 항상 최선의 장애 대응은 아니다.
- 기동 중인 인스턴스에서 포트가 열렸다는 사실과 트래픽을 받을 준비가 됐다는 사실은 다르다. Boot에서 컨텍스트 refresh 전에는 liveness가 `BROKEN`, readiness가 `REFUSING_TRAFFIC`이다. refresh 후 Runner 실행 중에는 liveness가 `CORRECT`로 바뀌지만 readiness는 그대로다. [[내장 WAS]]의 예에서는 이때 일반 요청이 이미 200을 반환했다. 기동에 긴 시간이 필요한 파드는 Kubernetes `startupProbe`의 허용 시간도 함께 정한다.
- **시작 단계와 운영 지표** — `SpringApplication`에 `BufferingApplicationStartup`을 설정하면 `startup` 엔드포인트를 노출할 수 있다. `/actuator/startup`의 `GET`은 종료된 단계의 스냅샷을 반환하고, `POST`는 반환한 단계를 버퍼에서 비운다. `management.endpoints.access.max-permitted=read-only`에서는 조회를 허용하고 비우기 작업을 제한한다. `/actuator/metrics`의 Micrometer 카운터는 별도 레지스트리에 있어 시작 타임라인을 비워도 유지된다.

### 상태 집계와 HTTP 응답 코드의 경계

Boot 4.1.1의 기본 HTTP 매핑은 `DOWN`·`OUT_OF_SERVICE`가 503이고, 매핑이 없는 `UP`·`UNKNOWN` 등은 200이다. 상태 집계 결과와 HTTP 코드 변환은 별도 단계다. 응답 본문이 `DOWN`인지와 프로브가 실패 HTTP 코드를 받는지를 함께 확인한다.

`management.endpoint.health.status.http-mapping`에 사용자 매핑을 하나라도 지정하면 기본 매핑을 대체한다. 예를 들어 `fatal=503`만 지정하면 전체 `/actuator/health`의 `DOWN`·`OUT_OF_SERVICE`는 200으로 응답한다. 기존 상태 코드를 유지하려면 `down=503`, `out-of-service=503`도 함께 명시한다.

`management.endpoint.health.group.<name>`으로 정의한 그룹은 전역 매핑을 상속하며 그룹의 `status.http-mapping`을 지정해 바꿀 수 있다. Boot 4.1.1이 자동으로 만드는 `liveness`·`readiness` 그룹은 자체 기본 매퍼를 쓴다. 예를 들어 전역에 `fatal=503`만 지정해도 기본 readiness 경로의 `REFUSING_TRAFFIC`은 `OUT_OF_SERVICE`와 HTTP 503으로 응답한다. readiness 그룹을 직접 정의했다면 실제 프로브 경로에서 상태와 HTTP 코드를 함께 확인한다.

Boot 4.1.1에서 `readiness` 그룹의 HTTP 매핑만 따로 지정하고 `include`·`exclude`를 생략하면 등록된 전체 인디케이터가 그룹에 들어간다. Boot 4.2.0부터 `include`·`exclude`를 모두 생략한 프로브 그룹은 표시 설정이나 HTTP 매핑을 바꿔도 전용 인디케이터(`livenessState` 또는 `readinessState`)를 유지한다.

## 심화 Q&A

### Q. liveness와 readiness를 같은 헬스 그룹으로 통합해서 운영하면 어떤 문제가 생기는가?
A. 외부 의존성 장애가 liveness까지 실패시키면 정상 프로세스를 반복 재시작할 수 있다. 해당 인스턴스만 요청을 처리할 수 없다면 readiness로 트래픽을 제외하되, 모든 인스턴스가 공유하는 의존성이라면 전체 서비스 제외와 대체 응답 중 어느 쪽이 나은지 판단한다. liveness 분리와 외부 의존성의 readiness 포함 여부는 별개 결정이다.

### Q. `HealthIndicator`가 예외를 던지면 어떻게 처리되는가?
A. AbstractHealthIndicator는 doHealthCheck에서 발생한 Exception을 잡아 DOWN으로 만드는 기본 구현을 제공한다. HealthIndicator 인터페이스를 직접 구현한 코드의 모든 예외까지 같은 방식으로 변환된다고 가정하지 않는다. 사용자 검사는 실패를 Health로 변환하고 외부 호출에 명시적 타임아웃을 둔다.

### Q. 헬스체크 결과를 캐시하면 장애를 얼마나 늦게 발견할 수 있는가?
A. 기본 health 캐시 TTL은 0ms다. 5초를 설정하는 예는 다음과 같다.

```properties
management.endpoint.health.cache.time-to-live=5s
```

엔드포인트 캐시는 입력 없는 읽기 연산에 적용된다. 그룹·경로·인증 정보가 달라지는 호출에서는 실제 프로브 경로로 캐시 사용 여부를 확인한다. 외부 검사를 따로 캐싱한다면 상태 변화를 늦게 감지할 수 있는 시간에 프로브 주기도 포함한다.

### Q. 여러 `HealthIndicator` 중 하나가 `UNKNOWN`을 반환하면 전체 상태에 어떤 영향을 주는가?
A. 기본 `StatusAggregator`의 우선순위(`DOWN > OUT_OF_SERVICE > UP > UNKNOWN`)에 따라 `UNKNOWN`은 `UP`보다 낮은 우선순위를 가지므로, 다른 인디케이터가 모두 `UP`이면 전체 상태는 `UP`으로 집계된다. `UNKNOWN`을 장애 신호로 쓰고 싶다면 커스텀 `StatusAggregator`로 우선순위를 재정의해야 한다.

### Q. Actuator 엔드포인트를 인증 없이 외부에 노출했을 때 발생할 수 있는 구체적인 위험은 무엇인가?
A. Boot의 `/env`·`/configprops`는 설정값을 기본적으로 마스킹한다. `show-values`의 변경과 사용자 `SanitizingFunction`에 따라 볼 수 있는 값의 범위가 달라지므로 실제 응답과 접근 권한을 확인한다. `/heapdump`·`/threaddump`에는 메모리에 남은 민감 정보나 내부 실행 구조가 포함될 수 있고, `/info`에도 외부 공개를 의도하지 않은 정보가 실릴 수 있다. 관리 경로의 인증·인가를 엔드포인트 종류에 맞게 설정한다.

### Q. 헬스체크 응답이 `UP`인데도 실제로는 요청을 정상 처리하지 못하는 상황이 왜 발생할 수 있는가?
A. 헬스체크는 등록된 `HealthIndicator`가 검사하는 범위 내에서만 상태를 판단한다. 예를 들어 스레드 풀이 고갈되어 새 요청을 받지 못하는 상황이나, 특정 외부 API(헬스 인디케이터로 등록되지 않은 의존성)가 응답 지연 중인 경우는 기본 헬스체크로는 감지되지 않는다. 헬스체크는 "필요조건"이지 "충분조건"이 아니므로, 실제 트래픽 기반 메트릭(응답 지연, 에러율)과 함께 모니터링해야 한다.

## 관련 개념
- [내장 WAS](내장%20WAS.md)
- [자동 구성 원리](자동%20구성%20원리.md)
- [Kubernetes 프로브와 안전한 종료](../../인프라와%20운영/오케스트레이션/Kubernetes%20프로브와%20안전한%20종료.md)

## 참고 자료

적용 범위: Spring Boot 4.1.1·4.2.0. 프로브 기본 활성화는 3.x와 구분.

- [Actuator Endpoints — Boot 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/endpoints.adoc) — 상태 집계·프로브 그룹·추가 경로와 설정값 마스킹.
- [Monitoring and Management Over HTTP — Boot 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/monitoring.adoc) — 공유·분리 포트에서 HTTP 기본 경로의 기준.
- [StartupEndpointAutoConfiguration 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-actuator-autoconfigure/src/main/java/org/springframework/boot/actuate/autoconfigure/startup/StartupEndpointAutoConfiguration.java) — 버퍼형 시작 단계 기록기가 있는 경우 엔드포인트 구성.
- [StartupEndpoint 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/startup/StartupEndpoint.java) — 조회와 버퍼 비우기의 read·write 작업 구분.
- [AvailabilityProbesHealthEndpointGroups 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroups.java) — 명시적 추가 경로의 기본 경로 대체와 서버별 경로 선택.
- [Actuator 설정 속성](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — health 기본값과 캐시 TTL.
- [AbstractHealthIndicator API](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/health/contributor/AbstractHealthIndicator.html) — 기본 헬스 검사 클래스.
- [Boot 4.1.1 Endpoints 고정 문서](https://github.com/spring-projects/spring-boot/blob/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/endpoints.adoc) — 기본·사용자 상태 매핑, 사용자 정의 그룹의 상속, endpoint access·노출·보안 체인의 범위.
- [AvailabilityProbesHealthEndpointGroup 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/autoconfigure/actuate/endpoint/AvailabilityProbesHealthEndpointGroup.java) — Boot가 자동 생성하는 프로브 그룹의 기본 상태 매퍼.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#miscellaneous) — 프로브 그룹의 기본 멤버십 유지.
- [SimpleHttpCodeStatusMapper 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/module/spring-boot-health/src/main/java/org/springframework/boot/health/actuate/endpoint/SimpleHttpCodeStatusMapper.java) — 사용자 매핑 선택과 미등록 상태의 200 반환.
