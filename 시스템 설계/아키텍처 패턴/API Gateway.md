---
category: "시스템 설계/아키텍처 패턴"
tags: ["system-design", "api-gateway", "msa", "라우팅", "spring-cloud-gateway"]
updated: 2026-12-01
---

# API Gateway

## 핵심 정의
API 게이트웨이(API Gateway)는 클라이언트가 접속하는 진입점에서 요청을 받아 백엔드 서비스로 보낸다. 아래 예에서는 `GET /orders/123`을 받은 게이트웨이가 인증 결과를 확인한 뒤 주문 서비스로 라우팅한다. 여러 서비스에 공통인 인증·인가, 속도 제한(rate limiting), 요청·응답 변환, 로깅, 서킷 브레이커 연동도 이 경계에서 처리할 수 있다.

클라이언트는 주문 서비스 인스턴스의 주소가 바뀌어도 게이트웨이의 같은 URI를 호출한다. 대신 게이트웨이 자체나 그 뒤의 공통 인증 경로가 느려지면 여러 서비스의 요청이 함께 지연될 수 있다.

## 동작 원리 / 구조

```mermaid
sequenceDiagram
    accTitle: 인증 결과에 따른 주문 요청 라우팅
    accDescr: 게이트웨이가 인증 서버에 토큰 검증을 요청한다. 실패하면 클라이언트에 응답하고 통과하면 주문 서비스로 보내 결과를 돌려준다.
    participant C as Client
    participant GW as API Gateway
    participant Auth as 인증 서버
    participant S1 as 주문 서비스

    C->>GW: GET /orders/123
    GW->>Auth: 토큰 검증
    Auth-->>GW: 검증 결과
    alt 인증 실패
        GW-->>C: 인증 오류 응답
    else 인증 통과 및 라우팅 허용
        GW->>S1: GET /orders/123 (라우팅)
        S1-->>GW: 응답
        GW-->>C: 응답 반환(필요 시 변환)
    end
```

그림은 인증 서버에 검증을 요청하는 구성이다. 주문 서비스는 게이트웨이의 검증과 라우팅을 통과한 요청만 받는다. 리소스에 대한 인가를 어디서 확인할지는 별도로 정한다.

### 주문 조회 한 건에 적용되는 정책

1. **라우팅**은 경로·메서드 등으로 `/orders/123`을 주문 서비스에 연결한다. 로드 밸런서는 서비스 목록에 있는 인스턴스 중 하나를 고른다. 503을 반환하는 서버를 목록에서 제외할지는 디스커버리와 헬스 체크 구성에 달려 있다.
2. **필터**는 실제 전달 전후에 동작한다. 인증이나 요청 로깅을 어느 필터에 둘지, 하위 호출이 세 번 시도되면 로그가 몇 번 남을지 구분해야 한다.
3. **실패 처리**는 작업에 맞게 정한다. 조회는 남은 시간 안에서 다시 시도하거나 대체 응답을 줄 수 있다. 결제 같은 변경은 이미 처리됐을 가능성까지 확인한다.

### Spring Cloud Gateway 5.1.0 Server WebFlux 설정 예시 (YAML)
```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: order-service
              uri: lb://ORDER-SERVICE
              predicates:
                - Path=/orders/**
              filters:
                - name: CircuitBreaker
                  args:
                    name: orderCB
                    fallbackUri: forward:/fallback/orders
          trusted-proxies: '192\.0\.2\.(10|11)'
```
위 예제는 /orders/123 경로를 그대로 백엔드에 전달한다. StripPrefix=1을 추가하면 /123으로 바뀌므로 백엔드 경로 계약에 맞춰 선택한다. `lb://`에는 Spring Cloud LoadBalancer와 인스턴스 목록이, CircuitBreaker에는 `spring-cloud-starter-circuitbreaker-reactor-resilience4j`와 fallback 핸들러가 필요하다.

Spring Cloud Gateway Server WebFlux는 WebFlux 기반 리액티브(reactive) 스택으로 동작하는 것이 기본이며, `spring-cloud-starter-gateway-server-webflux` 의존성을 사용한다(전통적인 Spring MVC 기반 환경을 위한 Gateway Server MVC 방식도 별도로 제공된다). 5.1.0에서 다운스트림의 `Forwarded`와 `X-Forwarded-*`를 만드는 `HttpHeadersFilter`는 `trusted-proxies` 설정으로 활성화한다.

## 실무 관점
주문 서비스가 담당하는 ‘이 사용자가 주문 123을 볼 수 있는가’와 게이트웨이가 공통으로 확인하는 ‘이 토큰이 유효한가’를 나눈다. 게이트웨이에서 모든 주문 규칙까지 판단하면 주문 변경 때마다 두 계층을 함께 배포해야 할 수 있다. 모바일과 웹에 필요한 화면 데이터가 크게 다를 때는 클라이언트별 집계 계층인 BFF를 둘 수 있다.

운영 중에는 **하나의 진입 요청이 몇 번의 하위 호출과 얼마의 대기를 만들었는지** 확인한다. 전체 마감 시간 안에 연결·응답·재시도·응답 전달 여유를 배분한다. 호출자가 포기한 시각과 주문 서비스가 실제 작업을 멈춘 시각은 다를 수 있다. 아래 예에서는 전달 헤더, 타임아웃, 재시도의 세 설정을 각각 요청 결과와 연결한다.

### 전달 헤더의 신뢰 경계를 배치에 맞춘다

Spring Cloud Gateway Server WebFlux 5.1.0의 `trusted-proxies`는 전달 헤더 처리에서 신뢰할 프록시를 정하는 Java 정규식이다. 예제의 문서용 주소를 실제로 관리하는 프록시 주소로 바꾸고, 외부 요청이 최초로 진입하는 프록시에서 전달 헤더를 제거하거나 정해진 값으로 다시 쓴다. 신뢰하지 않는 프록시의 전달 헤더 처리에는 5.0.4와 5.1.0 릴리스에서 수정이 반영되었다. 같은 5.0 계열에서도 사용하는 패치 버전을 확인한다. 백엔드는 지정한 프록시 경로에서만 전달 헤더를 신뢰하도록 설정한다. 직접 진입 경로가 남는 배치에서는 네트워크 접근 정책도 함께 확인한다.

### 라우트별 타임아웃의 단위를 확인한다

Spring Cloud Gateway Server WebFlux 5.1.0에서 같은 2초도 설정 위치에 따라 표기가 달라진다. 다음은 주문 라우트에 연결 500ms, 응답 2초를 적용할 때의 비교다.

| 설정 위치 | `connect-timeout` | `response-timeout` |
|---|---|---|
| 전역 HTTP 클라이언트 | `500` (밀리초) | `2s` (Duration) |
| 주문 라우트의 `metadata` | `500` (밀리초) | `2000` (밀리초) |

라우트에서 `response-timeout`을 생략하면 전역 설정을 상속한다. 음수로 지정하면 그 라우트에서 전역 응답 타임아웃이 해제된다.

**응답의 어느 부분이 늦었는가?** 전역 한도를 250ms로 둔 게이트웨이 뒤에서 주문 서비스가 800ms 동안 기다리는 위치만 바꿨다. 로컬 HTTP 서버 두 개 사이에서 관찰한 결과다.

| 하위 서비스가 기다린 위치 | 250ms 적용 | 라우트에서 해제 |
|---|---|---|
| 응답 헤더를 보내기 전 | 504 | 200 |
| 헤더와 첫 본문 바이트를 보낸 뒤 | 마지막 바이트까지 약 0.81초 걸려 200 완료 | 200 |

전역 250ms를 상속한 라우트와 직접 250ms를 설정한 라우트에서 결과가 같았다. 5.1.0의 `NettyRoutingFilter`는 하위 응답 헤더와 연결을 받는 구간에 이 제한을 적용한다. 본문 전체가 도착할 시각이나 본문 바이트 사이의 읽기 간격은 따로 제한해야 한다. [[HTTP 호출 타임아웃과 재시도 예산#제한을 거는 위치|HTTP 클라이언트에서 시간을 재는 구간]]

### 게이트웨이 재시도와 필터·본문의 비용

Spring Cloud Gateway Server WebFlux 5.1.0에서 기본 `Retry` 필터와 하위 호출을 흉내 낸 체인만 실행했다. 앞 예제의 서킷 브레이커는 제외했다. 사용자 요청 한 건에 대해 필터 진입 횟수와 하위 체인이 실행된 횟수를 비교한 결과다.

| 요청과 하위 결과 | 앞 | 뒤 | Retry가 돌려준 결과 |
|---|---:|---:|---|
| GET, 처음 두 번 503 후 성공 | 1회 | 3회 | 200 |
| POST, 첫 호출이 503 | 1회 | 1회 | 503 |
| GET, 매번 `IOException` | 1회 | 4회 | 예외 전파 |

앞 예제처럼 바깥에 서킷 브레이커와 `forward:/fallback/orders`를 두면 마지막 행의 예외도 폴백 핸들러가 처리할 수 있다. 그때 클라이언트에 보이는 상태는 폴백 응답으로 결정된다.

기본 재시도 대상은 GET의 5xx 응답, `IOException`, `TimeoutException`이다. ‘최대 3회 재시도’는 최초 호출을 포함해 최대 4번이라는 뜻이다. 뒤쪽 필터가 감사 이벤트를 기록한다면 첫 줄에서 이벤트가 세 번 남을 수 있다. 쓰기 요청까지 재시도하려면 [[멱등성 키 설계|같은 요청을 재처리할 때의 계약]]도 정한다.

기본 설정에는 백오프·지터·재시도 시간 상한이 없다. `Retry.timeout`은 경과 시간과 다음 대기 시간을 바탕으로 추가 시도를 제한한다. 진행 중인 시도에서 응답 헤더를 기다리는 시간은 라우트의 `response-timeout`이 맡는다. 본문 전송까지 포함하는 시간 예산은 상위 요청에서도 관리한다.

요청 본문이 있는 메서드를 재시도하면 본문을 `DataBuffer`로 캐시하므로, 큰 업로드와 동시 요청이 게이트웨이 메모리를 점유할 수 있다. 본문 크기·동시 요청 수·재시도 횟수를 함께 제한한다. `forward:` 대상으로 재시도할 때는 대상 핸들러가 응답을 이미 커밋하면 다시 응답을 구성할 수 없으므로, 재시도할 오류가 응답 커밋 전에 전파되는지도 확인한다.

## 심화 Q&A

### Q. API Gateway와 서비스 메시(Service Mesh)의 역할 차이는 무엇인가?
A. API Gateway는 외부 클라이언트와 내부 서비스 경계(north-south 트래픽)를 담당하는 반면, 서비스 메시(예: Istio)는 서비스 간 내부 통신(east-west 트래픽)에서 mTLS, 서비스 디스커버리, 세밀한 트래픽 제어를 프록시 계층에서 처리한다. Istio에는 sidecar와 ambient 모드가 있으므로 항상 sidecar가 필수인 것은 아니다. 두 계층은 배타적이지 않고 함께 쓰이는 경우가 많으며, 게이트웨이는 진입점 정책, 메시는 내부 통신 정책을 담당하는 식으로 역할을 나눈다.

### Q. 게이트웨이가 단일 장애점이 되는 문제를 어떻게 완화하는가?
게이트웨이 인스턴스 하나가 내려간 경우와 모든 인스턴스가 같은 외부 저장소를 기다리는 경우를 나눠 본다. 전자에는 여러 인스턴스와 헬스 체크로 새 요청을 정상 경로에 보낼 수 있다. 후자에서는 인스턴스를 더 띄워도 공통 의존성의 장애가 남는다. 예를 들어 전역 요청 한도 저장소가 응답하지 않을 때 어떤 경로는 계속 받고 어떤 경로는 거절할지 정한다. [[Rate Limiting 알고리즘#세 서버가 고객 한도 30건을 어떻게 나눌까?|공유 버킷과 노드별 예산의 차이]]

### Q. 게이트웨이에서 인증을 처리할 때 매 요청마다 인증 서버를 호출하면 어떤 문제가 생기고 어떻게 해결하는가?
동기 검증을 매번 의뢰하면 주문 API도 인증 서버의 지연과 장애에 영향을 받는다. 자체 포함 토큰을 선택한 게이트웨이는 허용한 알고리즘·키로 서명을 검증하고 발급자·대상·유효 시간도 확인한다.

이미 발급한 토큰을 언제까지 받아들일지도 정한다. 짧은 액세스 토큰과 리프레시 토큰 폐기를 조합하면 기존 액세스 토큰은 남은 유효 시간 동안 사용할 수 있다. 즉시 폐기를 반영해야 하면 게이트웨이가 공유 폐기 상태나 토큰 검사(introspection) 결과를 확인하고, 그 결과를 캐시하는 시간도 요구사항에 맞춘다. [[세션 기반 인증과 토큰 기반 인증 비교]]

### Q. BFF(Backend For Frontend) 패턴은 언제 도입하고, 단일 공통 게이트웨이와 비교했을 때 트레이드오프는 무엇인가?
A. 웹과 모바일처럼 클라이언트별로 필요한 응답 형태(필드 개수, 페이지네이션 방식, 배터리/대역폭 제약)가 크게 다를 때 BFF를 도입한다. 클라이언트별 최적화가 쉬워지는 대신 게이트웨이 코드가 중복되고 유지보수 대상이 늘어난다. 클라이언트 종류가 하나뿐이거나 응답 형태 차이가 크지 않다면 공통 게이트웨이 하나로 충분하며, BFF는 오버엔지니어링이 될 수 있다.

### Q. 리액티브 스택(WebFlux) 기반 게이트웨이에서 블로킹 코드가 섞이면 왜 심각한 문제가 되는가?
A. WebFlux는 적은 수의 이벤트 루프 스레드로 대량의 커넥션을 논-블로킹으로 처리하는 구조라, 필터나 커스텀 로직에서 블로킹 I/O(JDBC 동기 호출, Thread.sleep 등)를 실행하면 해당 이벤트 루프에 배정된 다른 요청 처리를 지연시켜 전체 처리량이 급격히 떨어진다. 블로킹 호출은 이벤트 루프 밖에서 실행하도록 `Mono.fromCallable`을 구성하고 적절한 스케줄러에 구독을 배정한다. Reactor의 `Schedulers.boundedElastic()`은 공유 스케줄러다. 특정 의존성의 부하를 격리해야 하면 상한을 정한 별도 `Schedulers.newBoundedElastic(...)`을 재사용하고 애플리케이션 종료 시 정리한다.

### Q. 카나리 배포(canary deployment)나 A/B 테스트를 게이트웨이 레벨에서 지원하려면 어떤 요소가 필요한가?
카나리에서 **일부 요청**을 새 버전으로 보낼지, A/B 실험에서 **같은 사용자를 같은 버전에 유지**할지 먼저 결정한다. 예를 들어 두 라우트가 모두 `/orders/**`에 매치되고 같은 가중치 그룹에서 기존 버전에 95, 새 버전에 5를 할당했다고 하자.

| 게이트웨이의 선택 기준 | 사용자 A가 같은 주문을 두 번 조회할 때 |
|---|---|
| Gateway WebFlux 5.1.0의 기본 `Weight` 조건 | 요청마다 그룹 내 가중치로 선택한다. 첫 조회와 다음 조회가 서로 다른 버전에 갈 수 있다. |
| 서비스가 발급한 실험 그룹 쿠키를 라우트 조건으로 사용 | 쿠키가 유지되고 두 요청에서 같은 조건을 평가하면 같은 버전으로 보낼 수 있다. |

가중치 5는 라우팅할 확률을 정한다. 짧은 관측 구간에서 매 100건 중 정확히 5건이 새 버전으로 간다는 보장은 없다. 두 버전의 오류율과 지연을 각각 관측하고, 클라이언트가 여러 요청을 묶어 완료하는 작업이라면 중간에 버전이 달라져도 계약을 지키는지 확인한다.

## 관련 개념
- [MSA와 모놀리식 비교](MSA와%20모놀리식%20비교.md)
- [서킷 브레이커와 장애 격리](../확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [리버스 프록시](../../네트워크/DNS와%20로드밸런싱/리버스%20프록시.md)

## 참고 자료

- [RFC 7239 §8](https://www.rfc-editor.org/rfc/rfc7239.html#section-8) — `Forwarded` 무결성과 프록시 신뢰 경계.
- [Gateway HttpHeadersFilters](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/httpheadersfilters.html) — Gateway 5.1.0의 `trusted-proxies`와 전달 헤더 필터.
- [Spring Cloud Gateway 5.1.0 릴리스](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0) — 신뢰하지 않는 프록시의 전달 헤더 처리 수정.
- [Spring Cloud Gateway 5.0.4 릴리스](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.0.4) — 5.0 계열의 동일 전달 헤더 처리 수정.
- [Gateway StripPrefix](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/stripprefix-factory.html) — Gateway 5.1.0의 경로 접두사 제거.
- [Gateway CircuitBreaker](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/circuitbreaker-filter-factory.html) — Gateway 5.1.0의 의존성, `forward:` 폴백 및 `lb://` 라우트.
- [Gateway 5.1.0 Weight 조건](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/request-predicates-factories.html) · [WeightCalculatorWebFilter 5.1.0](https://github.com/spring-cloud/spring-cloud-gateway/blob/v5.1.0/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/WeightCalculatorWebFilter.java) — 같은 그룹의 가중치 계산과 요청별 선택.
- [Gateway HTTP Timeouts](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/http-timeouts-configuration.html) — Gateway 5.1.0 전역·라우트 제한의 단위와 음수 처리.
- [Spring Security JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) — 서명과 claims 검증.
- [Reactor Schedulers](https://projectreactor.io/docs/core/release/api/reactor/core/scheduler/Schedulers.html) — Reactor 3.9의 공유 `boundedElastic()`과 별도 스케줄러를 만드는 `newBoundedElastic()`.
- [Istio Data Plane Modes](https://istio.io/latest/docs/overview/dataplane-modes/) — sidecar/ambient 구분.
- [Spring Cloud Gateway Retry GatewayFilter](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/retry-factory.html) — Gateway 5.1.0의 기본 조건·횟수, 후속 필터 재실행, 요청 본문 캐시와 응답 커밋 제약.
- [Gateway 5.1.0 NettyRoutingFilter](https://raw.githubusercontent.com/spring-cloud/spring-cloud-gateway/v5.1.0/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/NettyRoutingFilter.java) — 응답 헤더와 연결을 받는 publisher에 적용하는 라우트 타임아웃.
- [Gateway 5.1.0 Retry 소스](https://raw.githubusercontent.com/spring-cloud/spring-cloud-gateway/v5.1.0/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/factory/RetryGatewayFilterFactory.java) — 추가 시도에 적용되는 경과 시간과 백오프 검사.
