---
category: "시스템 설계/아키텍처 패턴"
tags: ["system-design", "api-gateway", "msa", "라우팅", "spring-cloud-gateway", "retry"]
aliases: ["API 게이트웨이"]
updated: 2026-12-20
---

# API Gateway

## 핵심 정의
API 게이트웨이(API Gateway)는 여러 서비스의 공통 진입점이다. 클라이언트가 보낸 `GET /orders/123`을 받아 인증 결과를 확인하고, 경로에 맞는 주문 서비스로 전달한다. 이처럼 요청을 보낼 곳을 정하는 일을 라우팅(routing)이라고 한다.

클라이언트는 주문 서비스 인스턴스의 주소가 바뀌어도 게이트웨이의 같은 URI를 호출한다. 대신 게이트웨이 자체나 그 뒤의 공통 인증 경로가 느려지면 여러 서비스의 요청이 함께 지연될 수 있다.

## 동작 원리 / 구조

```mermaid
---
config:
  sequence:
    width: 56
    messageMargin: 20
    mirrorActors: false
---
sequenceDiagram
    accTitle: 인증 결과에 따른 주문 요청 라우팅
    accDescr: 게이트웨이가 인증 서버에 토큰 검증을 요청한다. 인증에 실패하면 클라이언트에 오류를 보낸다. 인증을 통과하고 라우팅이 허용되면 주문 서비스에 요청을 전달하고 응답을 돌려준다.
    participant C as 클라이언트
    participant GW as 게이트웨이
    participant Auth as 인증 서버
    participant S1 as 주문 서비스

    C->>GW: GET /orders/123
    GW->>Auth: 토큰 검증
    Auth-->>GW: 검증 결과
    alt 인증 실패
        GW-->>C: 인증 오류 응답
    else 인증 통과 및 라우팅 허용
        GW->>S1: GET /orders/123
        S1-->>GW: 응답
        GW-->>C: 응답 반환(필요 시 변환)
    end
```

그림은 인증 서버에 검증을 요청하는 구성이다. 주문 서비스는 게이트웨이의 검증과 라우팅을 통과한 요청만 받는다. 리소스에 대한 인가를 어디서 확인할지는 별도로 정한다.

### 주문 조회 한 건에 적용되는 정책

1. **라우팅**은 경로·메서드 등으로 `/orders/123`을 주문 서비스에 연결한다. 로드 밸런서는 서비스 목록에 있는 인스턴스 중 하나를 고른다. 503을 반환한 서버가 목록에서 빠지는지는 서비스 주소 목록을 갱신하는 방식(서비스 디스커버리)과 상태 검사 설정에 달려 있다.
2. **필터**는 실제 전달 전후에 동작한다. 인증이나 요청 로그를 어느 필터에 두느냐에 따라 [[#게이트웨이 재시도와 필터·본문의 비용|재시도 중 같은 필터가 실행되는 횟수]]가 달라질 수 있다.
3. **실패 처리**는 작업에 맞게 정한다. 조회는 남은 시간 안에서 다시 시도하거나 대체 응답(폴백)을 줄 수 있다. [[#같은 503인데 왜 한쪽만 재시도할까?|503을 받은 뒤 어느 쪽을 먼저 할지]]는 필터 순서에도 달려 있다. 결제 같은 변경은 이미 처리됐을 가능성까지 확인한다.

### Spring Cloud Gateway 5.1.0 Server WebFlux 설정 예시 (YAML)

`application.yml`에서 `/orders/123`을 주문 서비스의 같은 경로로 전달한다. 첫 그림의 토큰 검증은 따로 설정한다.

- `lb://ORDER-SERVICE`로 연결하려면 Spring Cloud LoadBalancer와 인스턴스 목록이 필요하다.
- CircuitBreaker에는 `spring-cloud-starter-circuitbreaker-reactor-resilience4j`와 `/fallback/orders`를 처리할 게이트웨이 핸들러가 필요하다.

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
                - Method=GET,HEAD
              filters:
                - name: CircuitBreaker
                  args:
                    name: orderCB
                    fallbackUri: forward:/fallback/orders
          trusted-proxies: '192\.0\.2\.(10|11)'
```

`Path`만 지정하면 **주문 조회만 전달될까?** 로컬 주문 서버 주소를 `uri`에 직접 넣고 다른 라우트 없이 `/orders/123?include=customer`로 메서드별로 한 번씩 요청했다.

| 경로 외 조건 | 주문 서버가 받은 요청 |
|---|---|
| 없음 | GET, POST, HEAD |
| `Method=GET` | GET |
| `Method=GET,HEAD` | GET, HEAD |

마지막 행에서 POST는 게이트웨이가 404로 응답했다. 선택된 라우트가 없어 주문 서버도 폴백도 호출되지 않았다.

GET의 경로와 쿼리는 그대로 전달됐다. `filters`에 `StripPrefix=1`을 추가하자 주문 서버가 받은 주소는 `/123?include=customer`였다. 경로에서 첫 부분만 뺐고 쿼리는 남았다.

이 설정은 `spring-cloud-starter-gateway-server-webflux`용이다. MVC용 Gateway Server는 별도 구성이다. WebFlux 5.1.0에서 `trusted-proxies`를 설정하면 하위 서비스에 보낼 `Forwarded`와 `X-Forwarded-*`를 만드는 `HttpHeadersFilter`가 활성화된다.

## 실무 관점
게이트웨이는 ‘이 토큰이 유효한가’를 공통으로 확인하고, 주문 서비스는 ‘이 사용자가 주문 123을 볼 수 있는가’를 판단한다. 게이트웨이에서 주문 규칙까지 판단하면 규칙이 바뀔 때 두 계층을 함께 배포해야 할 수 있다. 모바일과 웹에 필요한 화면 데이터가 크게 다를 때는 클라이언트별 집계 계층인 BFF(Backend for Frontend)를 둘 수 있다.

**한 요청이 하위 호출을 몇 번, 얼마나 오래 기다리는지** 확인한다. 전체 마감 시간 안에 연결·응답·재시도·응답 전달 여유를 배분한다. 호출자가 포기한 뒤에도 주문 서비스는 계속 일할 수 있다.

### 전달 헤더의 신뢰 경계를 배치에 맞춘다

Spring Cloud Gateway Server WebFlux 5.1.0의 `trusted-proxies`는 전달 헤더를 처리할 때 신뢰할 프록시를 정하는 Java 정규식이다. 신뢰하지 않는 프록시의 전달 헤더 처리는 5.0.4와 5.1.0에서 수정됐다. 5.0 계열을 쓴다면 패치 버전도 확인한다.

- **외부 요청을 처음 받는 프록시**는 전달 헤더를 제거하거나 정해진 값으로 다시 쓴다.
- **게이트웨이**에서는 예제의 문서용 주소를 실제로 관리하는 프록시 주소로 바꾼다.
- **백엔드**는 지정한 프록시 경로에서만 전달 헤더를 신뢰한다. 직접 진입 경로가 남아 있다면 네트워크 접근 정책도 확인한다.

### 라우트별 타임아웃의 단위를 확인한다

Spring Cloud Gateway Server WebFlux 5.1.0에서 같은 2초도 설정 위치에 따라 표기가 달라진다. 다음은 주문 라우트에 연결 500ms, 응답 2초를 적용할 때의 비교다.

| 설정 위치 | `connect-timeout` | `response-timeout` |
|---|---|---|
| 전역 HTTP 클라이언트 | `500` (밀리초) | `2s` (Duration) |
| 주문 라우트의 `metadata` | `500` (밀리초) | `2000` (밀리초) |

라우트에서 `response-timeout`을 생략하면 전역 설정을 상속한다. 음수로 지정하면 그 라우트에서 전역 응답 타임아웃이 해제된다.

**응답의 어느 부분이 늦었는가?** 이번에는 폴백 없이 게이트웨이의 응답을 본다. 전역 응답 타임아웃을 250ms로 두고, 로컬 주문 서비스가 800ms 동안 기다리는 위치만 바꿨다.

| 하위 서비스가 기다린 위치 | 250ms 적용 | 라우트에서 해제 |
|---|---|---|
| 응답 헤더를 보내기 전 | 504 | 200 |
| 헤더와 첫 본문 바이트를 보낸 뒤 | 마지막 바이트까지 약 0.81초 걸려 200 완료 | 200 |

전역 설정을 상속할 때와 라우트에 250ms를 직접 지정할 때 결과는 같았다. 5.1.0의 `NettyRoutingFilter`가 제한하는 구간은 하위 응답 헤더와 연결을 받을 때까지다. [[리버스 프록시#느린 응답이 항상 504가 되지는 않는다|NGINX의 연속 읽기 사이 한도]]나 [[HTTP 호출 타임아웃과 재시도 예산#제한을 거는 위치|클라이언트의 전체 기한]]은 별도로 확인한다.

#### 앞의 폴백 설정이 있으면 앱도 504를 받을까?

`NettyRoutingFilter`는 응답 시간 초과를 504에 해당하는 `ResponseStatusException`으로 전파한다. 앞의 `CircuitBreaker`에 504를 실패 상태로 등록하지 않고 `/fallback/orders`가 `200 fallback`을 반환하도록 했다. Gateway 5.1.0·5.1.1의 하위 필터에서 두 경우를 모의했다.

| 하위 필터의 결과 | 폴백 호출 | 앱의 응답 |
|---|---:|---|
| 504에 해당하는 예외 전파 | 1회 | 200 fallback |
| 504 상태를 설정하고 정상 반환 | 0회 | 504 |

첫 행은 예외가 폴백을 실행시켰다. 둘째 행의 504까지 폴백으로 처리하려면 해당 상태를 실패로 지정한다.

### 게이트웨이 재시도와 필터·본문의 비용

이번에는 라우트 선택을 거치지 않고 Spring Cloud Gateway Server WebFlux 5.1.0의 기본 `Retry` 필터를 직접 호출했다. 그래서 앞의 `Method=GET,HEAD` 조건에서 걸러지던 POST도 필터에 도착한다.

서킷 브레이커는 제외하고 하위 호출은 필터 체인으로 모의했다. 요청 한 건당 **앞**은 `Retry` 앞의 필터 진입 횟수, **뒤**는 그 뒤의 하위 체인 실행 횟수다.

| 요청과 하위 결과 | 앞 | 뒤 | Retry가 돌려준 결과 |
|---|---:|---:|---|
| GET, 처음 두 번 503 후 성공 | 1회 | 3회 | 200 |
| POST, 첫 호출이 503 | 1회 | 1회 | 503 |
| GET, 매번 `IOException` | 1회 | 4회 | 예외 전파 |

기본 필터는 GET에서 5xx 응답이나 `IOException`, `TimeoutException`이 발생하면 최대 세 번 더 시도한다. 첫 호출을 포함해 최대 네 번이다. 뒤쪽 필터가 매 시도를 기록하면 첫 행에서 [[감사 로그와 보안 모니터링#Q. 같은 요청에서 발생한 두 사건과 한 사건의 재전달을 어떻게 구분하는가?|한 요청에 서로 다른 감사 이벤트]]가 세 건 남는다. 쓰기도 재시도하려면 [[멱등성 키 설계#상태 처리 세부 사항|같은 요청을 처리할 때의 계약]]을 정한다.

**HEAD도 다시 보낼까?** 라우트의 `Method`는 요청을 받을지, `Retry`는 받은 요청을 다시 보낼지 정한다. Gateway 5.1.1의 기본 필터는 첫 503에 GET만 재시도하고 HEAD는 503을 돌려줬다.

**429에 대기 시간이 있으면?** GET에 `429`와 `Retry-After: 120`을 반환하자 기본 필터는 한 번만 호출했다. `statuses`에 `TOO_MANY_REQUESTS`를 추가하자 [[Rate Limiting 알고리즘#Q. 429 응답에서 재시도 시점을 어떻게 알릴까?|서버가 알린 120초]]를 기다리지 않고 바로 재시도했다.

**응답과 예외가 번갈아 오면 횟수를 따로 셀까?** Gateway 5.1.1에서 같은 방식으로 기본 필터를 실행했다. 다섯 번째에 성공하도록 준비했지만 두 경우 모두 네 번째에서 끝났다.

```text
GET 한 건 · X는 IOException
503 → X → 503 → X   예외 전파
X → 503 → X → 503   503 반환
```

#### 주문 서버의 503은 게이트웨이 지표에 몇 건 남을까?

Gateway Server WebFlux 5.1.1에서 로컬 주문 서버로 연결하고 라우트에는 `Retry`만 설정했다. `retries: 2`로 두 번까지 더 시도한다. 앱은 각 행마다 새 `X-Request-ID`로 `GET /orders/123`을 한 번 보냈다.

Spring Boot 4.2.1 Actuator와 Micrometer 1.18.1에서 `spring.cloud.gateway.requests` 타이머의 건수 변화를 `httpStatusCode`별로 읽었다.

| 주문 서버 응답 | 200 증가분 | 503 증가분 |
|---|---:|---:|
| 200 | 1건 | 0건 |
| 503 → 503 → 200 | 1건 | 0건 |
| 503 → 503 → 503 | 0건 | 1건 |

타이머는 **앱에 보낸 최종 상태**를 한 번 기록했다. 둘째 행에서 주문 서버는 같은 `X-Request-ID`를 세 번 받았다. 이 경로에서 재시도 부하를 보려면 주문 서버 로그에서 같은 ID로 들어온 호출까지 모두 센다.

### 같은 503인데 왜 한쪽만 재시도할까?

주문 서버가 HTTP 응답을 돌려주면 경로 자체는 정상적으로 끝날 수 있다. 앞의 `CircuitBreaker`는 전파된 예외를 폴백(fallback) 핸들러로 넘기지만, **응답 상태 503도 실패로 세려면** 필터의 `args`에 `statusCodes: ["503"]`을 추가한다.

Gateway Server WebFlux 5.1.1·Resilience4j 2.4.0에서 게이트웨이에 `GET /orders/123`을 한 번씩 보냈다. 각 실행은 새 회로와 호출 횟수 0에서 시작했다. 로컬 주문 서버는 처음 두 호출에 `503 down`, 세 번째에 `200 fresh`를 보낸다. 게이트웨이의 `/fallback/orders`는 구분하기 위해 `200 fallback`을 보낸다.

첫 행만 `statusCodes`를 생략했다. `Retry`가 있는 행은 추가 시도를 두 번까지 허용했다. 표의 ‘회로’는 `CircuitBreaker` 필터다.

| 필터 등록 순서 | 주문 호출 | 회로 기록 | 클라이언트 응답 |
|---|---:|---|---|
| 회로만, 503 미지정 | 1회 | 성공 1건 | 503 down |
| 회로만, 503 지정 | 1회 | 실패 1건 | 200 fallback |
| 회로 → Retry | 3회 | 성공 1건 | 200 fresh |
| Retry → 회로 | 1회 | 실패 1건 | 200 fallback |

이 예에서 먼저 등록한 필터가 뒤의 처리를 감싼다. 회로가 바깥에 있으면 안쪽 `Retry`가 두 번의 503을 거쳐 세 번째에 성공한 뒤에야 회로가 결과를 기록한다. 순서를 바꾸면 안쪽 회로가 첫 503을 폴백으로 처리한다. 바깥 `Retry`가 받은 값은 이미 200이라 다음 호출이 없다.

마지막 행의 순서를 유지하고 **503을 실패로 세는 설정만 빼면** 어떻게 될까?

```text
주문 서버    503 → 503 → 200
안쪽 회로    성공   성공   성공
바깥 Retry   재시도 재시도 종료
```

최종 응답은 `200 fresh`다. 같은 503을 회로는 정상 반환으로 기록했고 `Retry`는 재시도 대상으로 판단했다.

위 실험에서 회로는 모두 닫혀 있었다. **한 번의 실패를 폴백으로 처리하는 시점**과 **후속 요청을 차단하는 시점**은 다르다. 운영에서는 [[우아한 성능 저하#성공 응답 안에서 빠진 기능을 세는 법|대체 응답의 비율]]도 따로 센다.

### 다시 시도할 시간과 메모리가 남아 있는가?

기본 `Retry`에는 백오프·지터·재시도 시간 상한이 없다. `timeout`을 설정하면 다음 시도에 앞서 경과 시간과 대기 시간을 합해 검사한다. Gateway 5.1.1에서 하위 필터가 첫 GET에 즉시 503, 두 번째에 200을 돌려주게 했다. 지터 없이 첫 대기를 100ms로 고정했다.

- `timeout`이 100ms면 대기만으로도 한도에 닿는다. 첫 503을 그대로 돌려줬다.
- `timeout`이 500ms면 기다린 뒤 한 번 더 호출해 200을 받았다.

처음부터 150ms 뒤에 200을 반환하도록 바꾸자 `timeout`이 100ms여도 그 200이 도착했다. 이 제한은 진행 중인 시도를 중단하지 않는다. 응답 헤더를 기다리는 시간은 라우트의 `response-timeout`으로, 본문 전송까지 포함한 시간은 상위 요청에서도 제한한다.

요청 본문이 있는 메서드를 재시도하면 본문을 `DataBuffer`로 캐시하므로, 큰 업로드와 동시 요청이 게이트웨이 메모리를 점유할 수 있다. 본문 크기·동시 요청 수·재시도 횟수를 함께 제한한다. `forward:` 대상으로 재시도할 때는 대상 핸들러가 응답을 이미 커밋하면 다시 응답을 구성할 수 없으므로, 재시도할 오류가 응답 커밋 전에 전파되는지도 확인한다.

## 심화 Q&A

### Q. 게이트웨이와 서비스 메시는 어디서 만날까?
게이트웨이가 주문 서비스로 요청을 넘기는 구간에 서비스 메시(service mesh)의 프록시가 함께 있을 수 있다. 외부에서 들어온 주문 조회(north-south)는 게이트웨이가 사용자 토큰과 요청 한도를 검사한다. 주문 서비스에서 배송 서비스로 가는 호출(east-west)에서는 [[서비스 메시#mTLS 전환에서 수신 정책과 송신 정책을 확인한다|메시의 상호 TLS 설정]]에 따라 두 서비스가 서로의 신원을 확인할 수 있다.

Istio의 사이드카(sidecar) 모드는 파드에 프록시를 함께 둔다. 앰비언트(ambient) 모드는 노드별 프록시가 전송 계층을 맡고, HTTP 정책이 필요하면 웨이포인트(waypoint) 프록시를 추가한다.

게이트웨이와 메시 프록시가 **같은 호출을 각각 다시 보낸다면** [[서비스 메시#Q. 앱과 메시가 모두 재시도하면 부하는 얼마나 늘까?|두 계층의 재시도로 한 요청이 여섯 번 전달되는 예]]처럼 실제 시도 횟수를 계산한다.

### Q. 게이트웨이를 여러 대 두면 단일 장애점이 사라질까?
모든 게이트웨이가 같은 한도 저장소에 의존한다면 그 저장소가 단일 장애점으로 남을 수 있다. 헬스 체크로 새 요청을 정상 인스턴스에 보내도 같은 저장소를 기다리기 때문이다. [[Rate Limiting 알고리즘#세 서버가 고객 한도 30건을 어떻게 나눌까?|공유 버킷과 노드별 예산]]을 비교하고 저장소 장애 때도 계속 받을 요청을 정한다.

### Q. 토큰을 검사할 때마다 인증 서버를 호출하면 어떤 비용이 들까?
동기 검증을 매번 의뢰하면 주문 API도 인증 서버의 지연과 장애에 영향을 받는다. 자체 포함 토큰을 선택한 게이트웨이는 허용한 알고리즘·키로 서명을 검증하고 발급자·대상·유효 시간도 확인한다.

폐기를 즉시 반영해야 하면 매번 최신 폐기 상태를 확인한다. 토큰 검사(introspection) 결과를 저장하면 인가 서버 호출을 줄이지만 [[세션 기반 인증과 토큰 기반 인증 비교#액세스 토큰도 폐기하면 언제부터 차단될까?|폐기 후에도 캐시가 만료될 때까지]] 이전 허용 결과를 쓸 수 있다.

### Q. 모바일과 웹의 주문 응답을 BFF로 나누면 무엇이 달라질까?
모바일에는 주문 123의 상태만, 웹에는 결제·배송을 모은 상세 응답을 줄 수 있다. BFF가 화면용 필드와 집계를 맡아도 주문과 결제 상세를 볼 권한은 각 업무 서비스에서 확인한다.

두 BFF는 배포와 실패 처리를 따로 관리해야 한다. 두 화면이 같은 데이터를 쓰면 공통 API 하나로도 충분할 수 있다.

### Q. WebFlux 필터 한 곳이 막히면 왜 다른 요청도 늦어질까?
이벤트 루프에서 동기 응답을 기다리는 동안 같은 스레드에 배정된 다른 요청도 대기한다.

Reactor Core 3.8.7·3.9.0에서 스레드 하나로 이벤트 루프를 흉내 냈다. 주문 42의 호출이 신호를 기다리는 동안 같은 루프에 `ping` 작업을 넣었다. `Mono.fromCallable`의 구독을 어느 실행기에 배정하는지만 바꿨다.

| 주문 조회 실행 위치 | 대기가 풀리기 전의 `ping` |
|---|---|
| 이벤트 루프 | 아직 실행되지 않음 |
| 별도 `newBoundedElastic` | 먼저 실행 완료 |

신호를 보내자 두 경우 모두 주문 조회가 끝났다. 동기 호출을 미뤄 구성하고 `subscribeOn()`으로 실행기를 지정하는 예는 [[Spring WebFlux와 리액티브 스트림#실무 관점|WebFlux의 블로킹 호출 격리]]에서 볼 수 있다. `boundedElastic()`은 공유 실행기다. 특정 의존성에 별도 실행기를 쓰면 동시 작업과 대기열의 상한을 정해 재사용하고 애플리케이션 종료 때 정리한다.

### Q. 새 버전에 가중치 5%를 주면 같은 사용자는 어디로 갈까?
요청별로 뽑으면 같은 사용자도 두 버전을 오갈 수 있다. Gateway WebFlux 5.1.0에서 `/orders/**`에 맞는 두 라우트를 한 그룹에 넣고 기존 버전과 새 버전의 가중치를 95와 5로 정했다.

| 게이트웨이의 선택 기준 | 사용자 A가 같은 주문을 두 번 조회할 때 |
|---|---|
| 기본 `Weight` 조건 | 요청마다 가중치로 선택해 다른 버전에 갈 수 있다. |
| 서비스가 발급한 실험 그룹 쿠키 | 쿠키와 라우팅 규칙이 유지되면 같은 버전으로 보낼 수 있다. |

카나리 배포에서 새 버전을 선택할 확률이 5%여도 100건마다 정확히 5건씩 가지는 않는다. 버전별 오류율과 지연을 비교한다. 여러 요청 도중 버전이 바뀌어도 계약을 지키는지, A/B 실험에서는 같은 사용자가 한 그룹에 남는지 확인한다.

## 관련 개념
- [MSA와 모놀리식 비교](MSA와%20모놀리식%20비교.md)
- [서킷 브레이커와 장애 격리](../확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [리버스 프록시](../../네트워크/DNS와%20로드밸런싱/리버스%20프록시.md)

## 참고 자료

### 라우팅과 전달 헤더

- [Gateway StripPrefix](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/stripprefix-factory.html) — Gateway 5.1.0의 경로 접두사 제거.
- [Gateway 5.1.0 Method·Weight 조건](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/request-predicates-factories.html) · [WeightCalculatorWebFilter 5.1.0](https://github.com/spring-cloud/spring-cloud-gateway/blob/v5.1.0/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/WeightCalculatorWebFilter.java) — 메서드 목록 매칭과 같은 그룹 내 요청별 가중치 선택.
- [Gateway CircuitBreaker](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/circuitbreaker-filter-factory.html) · [5.1.1 필터 소스](https://github.com/spring-cloud/spring-cloud-gateway/blob/v5.1.1/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/factory/SpringCloudCircuitBreakerFilterFactory.java) — Gateway 5.1.0·5.1.1의 의존성과 `forward:` 폴백, 5.1.1의 `statusCodes` 판정 시점.
- [RFC 7239 §8](https://www.rfc-editor.org/rfc/rfc7239.html#section-8) — `Forwarded` 무결성과 프록시 신뢰 경계.
- [Gateway HttpHeadersFilters](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/httpheadersfilters.html) — Gateway 5.1.0의 `trusted-proxies`와 전달 헤더 필터.
- Spring Cloud Gateway [5.1.0](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0) · [5.0.4](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.0.4) — 신뢰하지 않는 프록시의 전달 헤더 처리 수정.

### 시간 제한과 재시도

- [Gateway HTTP Timeouts](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/http-timeouts-configuration.html) — Gateway 5.1.0 전역·라우트 제한의 단위와 음수 처리.
- [Gateway 5.1.0 NettyRoutingFilter](https://raw.githubusercontent.com/spring-cloud/spring-cloud-gateway/v5.1.0/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/NettyRoutingFilter.java) — 응답 헤더와 연결을 받는 `responseFlux`의 시간 제한과 `getResponseTimeout`의 단위 변환.
- [Spring Cloud Gateway Retry GatewayFilter](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/retry-factory.html) — Gateway 5.1.0의 기본 조건·횟수, 후속 필터 재실행, 요청 본문 캐시와 응답 커밋 제약.
- Gateway Retry 필터 [5.1.0](https://raw.githubusercontent.com/spring-cloud/spring-cloud-gateway/v5.1.0/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/factory/RetryGatewayFilterFactory.java) · [5.1.1](https://raw.githubusercontent.com/spring-cloud/spring-cloud-gateway/v5.1.1/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/factory/RetryGatewayFilterFactory.java) — 메서드·상태 조건, 응답·예외의 공통 시도 횟수와 `withinTimeout`에서 다음 지연을 반영하는 방식.
- [Gateway Metrics 필터](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/global-filters.html#gateway-metrics-filter) · [GatewayMetricsFilter 5.1.1](https://raw.githubusercontent.com/spring-cloud/spring-cloud-gateway/v5.1.1/spring-cloud-gateway-server-webflux/src/main/java/org/springframework/cloud/gateway/filter/GatewayMetricsFilter.java) — 클라이언트에 보낸 상태 코드 태그와 필터 실행 순서, 응답을 확정할 때 타이머를 멈추는 경로.

### 토큰 확인과 실행 환경

- Spring Security JWT [WebFlux](https://docs.spring.io/spring-security/reference/reactive/oauth2/resource-server/jwt.html#webflux-oauth2resourceserver-jwt-validation) · [서블릿](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) — 서명·발급자·유효 시간 검사와 대상(`aud`) 검증 설정.
- [RFC 7662 §4](https://www.rfc-editor.org/rfc/rfc7662.html#section-4) — 토큰 상태 조회 결과를 캐시할 때 폐기 반영이 늦어지는 이유.
- [Istio Data Plane Modes](https://istio.io/latest/docs/overview/dataplane-modes/) — 파드별 사이드카와 노드별 앰비언트 프록시, 웨이포인트가 맡는 HTTP 정책.
- [Reactor 3.9 동기 호출 감싸기](https://projectreactor.io/docs/core/release/reference/faq.html#faq.wrap-blocking) · [Schedulers](https://projectreactor.io/docs/core/release/api/reactor/core/scheduler/Schedulers.html) — `subscribeOn`의 실행 경계와 공유·별도 bounded elastic 실행기.
