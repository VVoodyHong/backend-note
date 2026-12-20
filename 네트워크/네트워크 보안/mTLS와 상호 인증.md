---
category: "네트워크/네트워크 보안"
tags: ["network", "mtls", "tls", "authentication", "service-mesh"]
aliases: ["mTLS", "Mutual TLS"]
updated: 2026-12-20
---

# mTLS와 상호 인증

## 핵심 정의
상호 TLS(mutual TLS, mTLS)는 TLS 연결의 양쪽이 서로의 신원을 확인하는 방식이다. 서비스 A가 B에 접속할 때 A는 서버 B의 인증서를 검증하고, B도 클라이언트 A의 인증서를 요청해 검증한다.

B는 이렇게 확인한 **호출 서비스의 신원**으로 접근을 제한할 수 있다. [[#Q. mTLS가 있으면 애플리케이션 레벨 인증(JWT 등)이 필요 없는가?|최종 사용자가 해당 주문을 조회할 권한]]이 있는지는 별도로 판단한다.

## 동작 원리 / 구조

### mTLS 핸드셰이크 흐름 (TLS 1.3 인증서 기반 전체 핸드셰이크)

```mermaid
---
config:
  sequence:
    messageMargin: 20
    noteMargin: 5
    mirrorActors: false
---
sequenceDiagram
    accTitle: 두 서비스가 서로의 인증서와 개인키 보유를 확인하는 절차
    accDescr: 클라이언트 A의 Hello 뒤 서버 B가 클라이언트 인증서를 요청하고 자신의 인증서와 서명을 보낸다. A가 B를 검증한 뒤 자신의 인증서와 서명을 보내고, B가 A를 검증하면 양방향 인증이 성립한다.
    participant C as 클라이언트 A
    participant S as 서버 B
    C->>S: ClientHello
    S-->>C: ServerHello → EncryptedExtensions<br/>CertificateRequest<br/>Certificate → CertificateVerify → Finished
    Note over C: B의 인증서와 서명 검증
    C->>S: Certificate → CertificateVerify → Finished
    Note over S: A의 인증서와 서명 검증
    Note over C,S: 상호 인증 완료
```

화살표 하나는 한 방향의 전송 묶음이다. 서버 B는 `CertificateRequest`로 A의 인증서를 요청한다. 양쪽은 `Certificate`에 자신의 인증서 체인을, `CertificateVerify`에 개인키를 가졌음을 증명하는 서명을 담는다.

이 흐름에서는 A가 원래 보내야 할 `Finished`와 같은 묶음으로 인증서와 서명을 보낸다. 왕복을 추가하지 않아도 A의 서명 생성과 B의 검증 비용은 든다. 키 교환과 암호화는 [[TLS Handshake 과정]]에서 다룬다.

적합한 인증서가 없는 클라이언트는 빈 `Certificate` 메시지를 보낸다. RFC 9846에 따르면 서버는 클라이언트를 인증하지 않고 계속하거나 `certificate_required`로 연결을 끝낼 수 있다. 인증서를 **요청만 할 때**와 **필수로 요구할 때**를 나눠, 인증서 없이 연결이 성립하는지와 업무 요청까지 허용되는지 확인한다.

### 신원 확인 방식
- 서버는 신뢰하는 인증기관(CA)까지 이어지는 클라이언트 인증서를 검증한다. 인증서의 주체(subject) 또는 대체 이름(Subject Alternative Name, SAN)을 애플리케이션 신원에 연결한다.
- **워크로드 신원** — Istio는 실행 중인 서비스의 식별자(SPIFFE ID)를 인증서(X.509-SVID)의 SAN에 URI로 담는다. Linkerd도 워크로드의 신원을 Pod의 ServiceAccount에 연결하지만 이름을 표현하는 방식은 서비스 메시마다 다를 수 있다.

예를 들어 Istio의 `spiffe://cluster.local/ns/default/sa/order-service`는 신뢰 도메인 `cluster.local` 안에서 `default` 네임스페이스의 서비스 계정 `order-service`를 가리킨다.

확장 키 용도(Extended Key Usage, EKU)가 들어 있는 인증서는 그 확장이 허용한 목적으로 사용한다. OpenSSL 3.6.3에서 TLS 1.3 서버가 클라이언트 인증서를 검증할 때, 같은 CA가 발급했어도 허용된 용도에 따라 결과가 달라진다.

| 제시한 인증서의 EKU | 클라이언트 인증 결과 |
|---|---|
| `clientAuth` | TLS 연결 성립 후 앱 요청 처리 |
| `serverAuth`만 있음 | TLS 검증 실패 |

사설 CA의 인증서라면 `openssl verify -CAfile ca.pem -purpose sslclient client.pem`처럼 신뢰할 CA와 검증 용도를 함께 지정한다. 유효한 용도와 신뢰 체인을 확인한 뒤에도 어떤 업무를 허용할지는 인증서의 신원과 서버 정책으로 판단한다.

### 아키텍처 배치 패턴

아래는 두 사이드카에서 연결을 종단하는 배치다. 암호화된 홉을 확인할 때는 애플리케이션에서 프록시까지의 구간도 함께 본다.

```mermaid
flowchart LR
    accTitle: 서비스 메시의 mTLS가 실제로 종료되는 두 프록시
    accDescr: 메시 CA가 각 프록시에 워크로드 인증서를 제공한다. 그림에서 mTLS로 보호되는 구간은 프록시 A와 프록시 B 사이다. 각 앱과 자기 프록시 사이의 보호는 별도로 정한다.
    A["앱 A"] --> PA["프록시 A"]
    PA -->|mTLS| PB["프록시 B"]
    PB --> B["앱 B"]
    CA["메시 CA<br/>인증서 발급"] -.-> PA
    CA -.-> PB
```

TLS를 애플리케이션에서 끝내면 Spring Boot 같은 서버가 인증서와 신뢰 저장소를 관리한다. 위 배치에서는 두 프록시가 인증서 교환과 검증을 맡는다. 앱 B에서 상대 인증서를 직접 읽어야 한다면 [[#프록시가 TLS를 종단하면 백엔드는 누구를 확인할까?|앱까지 이어지는 구간에서 누구의 신원을 볼 수 있는지]]부터 확인한다.

## 실무 관점

### 클라이언트 인증서가 없으면 403이 올까?

Spring Boot의 `server.ssl.client-auth`가 `need`면 서버가 유효한 클라이언트 인증서를 요구한다. `want`면 인증서를 요청하되 제시하지 않은 클라이언트와도 연결을 맺을 수 있다. 아래 설정에서 `key-store`에는 서버 개인키와 인증서 체인을, `trust-store`에는 클라이언트 인증서를 검증할 CA 인증서를 넣는다.

```yaml
server:
  ssl:
    enabled: true
    client-auth: need
    trust-store: classpath:truststore.p12
    trust-store-password: ${TRUSTSTORE_PASSWORD}
    key-store: classpath:keystore.p12
    key-store-password: ${KEYSTORE_PASSWORD}
```

테스트용 두 `.p12` 파일은 클래스패스 루트에 두고 비밀번호는 `TRUSTSTORE_PASSWORD`와 `KEYSTORE_PASSWORD` 환경 변수로 제공했다. 아래 비교에서 바꾼 서버 설정은 `client-auth` 한 줄이다.

Spring Boot 4.2.1과 Tomcat 11.0.30에서 OpenSSL 3.6.3으로 매번 새 TLS 1.3 연결을 열고 `GET /orders/42`를 보냈다. 컨트롤러는 `checkout`만 허용하고 나머지 요청에 403을 반환한다.

같은 시험용 CA가 `checkout`과 `reporting`에는 유효한 클라이언트 인증서를, `service`에는 [[#신원 확인 방식|서버 인증 용도(serverAuth)만 지정한 인증서]]를 발급했다. 세 인증서를 각각 클라이언트에서 제시한 경우와 아무것도 제시하지 않은 경우를 비교한다.

| 제시한 인증서 | `want` | `need` |
|---|---|---|
| 없음 | 403 | TLS 연결 실패 |
| `checkout` | 200 | 200 |
| `reporting` | 403 | 403 |
| `service` | TLS 연결 실패 | TLS 연결 실패 |

`want`에서는 **미제출과 검증 실패**가 다르다. 인증서를 보내지 않으면 요청이 컨트롤러까지 도착해 403이 왔다. `service`를 제시하면 `want`와 `need` 모두 `certificate_unknown` 경고로 끝났고 컨트롤러 호출은 0회였다.

`need`에서 인증서를 내지 않으면 `certificate_required` 경고가 발생했다. `reporting`의 403은 인증서 검증을 통과한 뒤 주문 조회 권한이 없어 받은 응답이다.

Spring Security에서는 `X509AuthenticationFilter`로 인증서의 신원을 인증 처리에 사용하고 [[Security Filter Chain]]에서 요청별 권한을 검사할 수 있다. 서비스 메시에서는 어느 구간에 mTLS를 강제하는지도 확인한다. Istio의 `PERMISSIVE`는 평문과 mTLS를 모두 허용한다. 전환할 범위에 `STRICT`를 적용하거나, Linkerd라면 인가 정책으로 메시 밖의 호출을 제한한다.

인증서가 만료되기 전에 갱신과 배포를 확인한다. 새 CA를 적용하는 순서는 [[PKI와 인증서 체계#리프는 그대로인데 신뢰 검증이 달라질 수 있을까?|같은 리프에 두 중간 체인을 적용한 비교]]에서 확인한다.

### 새 TCP 연결도 인증서의 새 검증을 보장하지 않는다

TLS 1.3에서 기존 세션의 사전 공유 키(PSK)로 새 연결을 열면 주 핸드셰이크에서 인증서 교환을 생략한다. 0-RTT를 쓰지 않아도 마찬가지다. 그렇다면 **연결 시점에 등록한 검증 함수는 언제 다시 실행될까?**

Go 1.27.5의 `crypto/tls`에서 서버가 클라이언트 인증서를 필수로 검증하도록 했다. 같은 클라이언트가 `GET /orders/42`를 네 번 보냈다. 서버의 두 추가 검증 함수 `VerifyPeerCertificate`와 `VerifyConnection`이 **각 요청에서 새로 실행된 횟수**를 셌다.

| 요청과 연결 상태 | 인증서 함수 | 연결 함수 |
|---|---:|---:|
| 첫 연결 · 전체 핸드셰이크 | 1 | 1 |
| 같은 연결로 한 번 더 조회 | 0 | 0 |
| 새 연결 · 세션 재개 | 0 | 1 |
| 새 연결 · 빈 세션 캐시 | 1 | 1 |

세 번째 요청에서만 `DidResume`이 `true`였다. `VerifyConnection`은 재개한 연결에서도 실행됐다. 하지만 두 번째 요청에서는 이미 열린 연결을 사용해 두 함수 모두 실행되지 않았다. HTTP 핸들러는 네 번 호출됐다.

인증서를 폐기하거나 CA 신뢰를 거둘 때는 기존 연결과 재개 티켓의 유효성도 확인한다. 새 연결마다 필요한 추가 검증은 `VerifyConnection`에, 매 요청의 인가는 요청 처리 단계에 둔다. [[TLS Handshake 과정#인증서를 바꾼 뒤 새 연결과 기존 연결|인증서와 티켓 키를 따로 교체한 예]]에서도 두 경로를 비교한다.

### 프록시가 TLS를 종단하면 백엔드는 누구를 확인할까?

앞에서는 `reporting` 인증서로 주문을 조회하면 403이 왔다. 프록시를 사이에 두면 주문 서버도 `reporting`을 볼까?

Go 1.27.5의 로컬 주문 서버가 `checkout`과 프록시 `edge-workload`에만 조회를 허용하도록 했다. **직접 연결**하면 `checkout`은 200, `reporting`은 403을 받았다. 같은 서버 앞에 프록시를 두고 두 구간에서 모두 TLS 1.3과 클라이언트 인증서를 요구했다. 마지막 행에서만 프록시가 주문 서버에 제시할 인증서를 뺐다.

| 프록시가 확인한 신원 | 주문 서버가 확인한 신원 | 응답을 보낸 곳 |
|---|---|---|
| `checkout` | `edge-workload` | 주문 서버 · 200 |
| `reporting` | `edge-workload` | 주문 서버 · 200 |
| `checkout` | 인증서 없음 | 프록시 · 502 |

두 번째 행에서 `reporting`도 200을 받았다. 주문 서버가 검증한 신원은 두 요청 모두 프록시의 `edge-workload`였기 때문이다. 원래 호출자를 구별하려면 프록시에서 권한을 확인하거나 신뢰할 수 있는 방법으로 그 신원을 전달해야 한다.

마지막 행에서 프록시는 `checkout`을 인증했다. 하지만 주문 서버가 **프록시와의 TLS 연결**을 거부해 주문 핸들러는 실행되지 않았다.

### ALB의 mTLS passthrough와 L4 TLS 통과를 구분한다

클라이언트가 주문 API에 접속할 때 TLS 상대가 누구이고, 그 클라이언트의 인증서 체인을 누가 검증하는지 구분한다.

| 구성 | TLS 종료 | 체인 검증 |
|---|---|---|
| L4에서 TLS 통과 | 백엔드 | 백엔드 |
| ALB의 `passthrough` | ALB | 백엔드 |
| ALB의 `verify` | ALB | ALB |

L4에서 TLS를 통과시키면 백엔드가 클라이언트와 직접 핸드셰이크한다. AWS ALB의 두 mTLS 모드에서는 모두 ALB에서 클라이언트와의 TLS 연결이 끝난다.

- **passthrough** — ALB가 전체 체인을 URL 인코딩한 PEM으로 전달한다. 기본 헤더 이름은 `X-Amzn-Mtls-Clientcert`이며 설정으로 바꿀 수 있다. 백엔드가 신뢰할 CA까지 체인을 검증한다.
- **verify** — ALB가 구성한 신뢰 저장소를 사용해 체인을 검증한다.

두 모드 모두 백엔드는 요청이 해당 ALB를 거쳐 왔음을 확인한 뒤 인증서 헤더를 신뢰한다. 확인된 신원이 어떤 주문에 접근할 수 있는지도 백엔드에서 판단한다.

AWS ALB는 두 mTLS 모드에서 프런트엔드 TLS 세션 재개를 지원하지 않는다. 이미 열린 연결에서는 새 핸드셰이크 없이 후속 요청을 보낼 수 있다.

## 심화 Q&A

### Q. mTLS가 있으면 애플리케이션 레벨 인증(JWT 등)이 필요 없는가?
mTLS로 확인한 서비스와 요청을 맡긴 사용자를 구분한다. 사용자나 리소스마다 읽기·쓰기 권한이 다르면 앱이 요청별로 검사한다. 예를 들어 서비스끼리는 mTLS로 상대를 확인하고 최초 사용자의 신원과 권한은 [[JWT 인증|JWT]] 같은 토큰으로 전달한다.

### Q. 서비스 메시가 있어도 앱에서 직접 mTLS를 처리하는 경우는?
앱에서 클라이언트 인증서를 직접 읽어 주문 권한에 연결해야 한다면 TLS를 어디에서 끝낼지부터 정한다. [[#아키텍처 배치 패턴|두 사이드카 사이의 mTLS]]에서는 상대 인증서를 검사하는 곳이 프록시다. 앱에서 직접 mTLS를 처리하면 인증서를 읽을 수 있는 대신 인증서 교체와 신뢰 저장소 갱신까지 앱이 맡는다. 프록시가 검증과 권한 판단을 맡아도 된다면 여러 언어의 서비스에 공통 정책을 적용하기 쉽다.

### Q. TLS를 종단한 로드밸런서가 보낸 인증서 헤더를 신뢰해도 되는가?
[[#프록시가 TLS를 종단하면 백엔드는 누구를 확인할까?|두 구간의 mTLS 예제]]처럼 백엔드의 TLS 상대가 로드밸런서라면 원래 클라이언트의 신원은 별도로 확인해야 한다. 검증한 신원을 헤더로 전달할 때는 두 조건을 확인한다.

1. 로드밸런서가 외부 요청에서 같은 이름의 헤더를 제거하고 검증한 신원으로 값을 설정한다.
2. 백엔드는 신뢰하는 로드밸런서에서 온 연결에 한해 그 값을 받아들인다.

백엔드가 원래 클라이언트의 인증서를 직접 검증해야 한다면 앞단에서 TLS 연결을 그대로 통과시킬 수도 있다.

### Q. 클라이언트 개인키가 노출되면 인증서만 교체해도 되는가?
새 개인키와 인증서를 배포하고 검증 지점에서 기존 인증서나 해당 신원을 차단한다. CRL·OCSP를 확인하지 않는 메시에서는 폐기 목록을 게시해도 차단되지 않는다. [[#새 TCP 연결도 인증서의 새 검증을 보장하지 않는다|이미 열린 연결과 재개 티켓]]에 정책이 언제 반영되는지도 확인한다.

API 키도 요청을 검증하는 지점에서 기존 키를 폐기해야 한다. mTLS에서 개인키는 네트워크로 보내지 않고 서명 연산에 사용한다. 짧은 인증서 수명과 자동 회전은 유출된 자격증명이 사용될 수 있는 기간을 줄인다.

### Q. Istio를 `STRICT`로 바꾸자 야간 작업만 실패한 이유는?
Istio의 `PERMISSIVE`에서 평문으로 접속하던 작업은 대상 포트가 `STRICT`를 요구하면 연결하지 못한다. 예를 들어 상시 실행되는 주문 API의 통신만 확인하면 야간 정산 작업의 호출은 놓칠 수 있다.

정책이 적용될 워크로드와 포트, 호출 주체별 mTLS 사용 여부를 대조한다. 배치와 예약 작업의 실행 주기를 포함해 확인하고, 정책 적용 뒤에도 작업이 완료됐는지 본다.

## 관련 개념
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)
- [PKI와 인증서 체계](PKI와%20인증서%20체계.md)
- [Security Filter Chain](../../Spring/Spring%20Security/Security%20Filter%20Chain.md) — TLS를 종단한 뒤 애플리케이션에서 요청별 인가를 적용하는 경로를 확인한다.
- [JWT 인증](../../Spring/Spring%20Security/JWT%20인증.md) — 양쪽 서비스가 인증된 연결에서도 최종 사용자의 신원과 권한은 요청별로 확인할 수 있다.

## 참고 자료

### 인증서 검증과 세션 재개

- [RFC 9846 §2.2·§4.4.2·§4.5.1.3·§4.5.2·§4.7.1](https://www.rfc-editor.org/rfc/rfc9846.html) — TLS 1.3 클라이언트 인증서 요청과 부재, CertificateVerify, PSK 재개와 세션 티켓.
- [RFC 5280 §4.2.1.12](https://www.rfc-editor.org/rfc/rfc5280.html#section-4.2.1.12) — 클라이언트·서버 인증의 확장 키 용도.
- [OpenSSL 3.6 인증서 검증 옵션](https://docs.openssl.org/3.6/man1/openssl-verification-options/#certificate-extensions) — `sslclient` 목적에서의 EKU 검사.
- [Spring Boot Ssl.ClientAuth](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/web/server/Ssl.ClientAuth.html) · [Tomcat 11 TLS 설정](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html#SSL_Support) — 클라이언트 인증서 요청과 필수 검증의 차이.
- [Spring Boot Web Servers](https://docs.spring.io/spring-boot/how-to/webserver.html) · [서버 신뢰 저장소](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#application-properties.server.server.ssl.trust-store) — 4.2.1 서버 예제에서 `key-store`와 `trust-store`의 역할.
- [Go 1.27.5 `crypto/tls.Config`](https://pkg.go.dev/crypto/tls@go1.27.5#Config) — 재개 시 `VerifyPeerCertificate`와 `VerifyConnection` 콜백의 차이.

### 프록시와 서비스 신원

- [Go 1.27.5의 클라이언트 인증 설정](https://pkg.go.dev/crypto/tls@go1.27.5#ClientAuthType) · [리버스 프록시](https://pkg.go.dev/net/http/httputil@go1.27.5#ReverseProxy) — 수신 인증서 검증과 별도 업스트림 전송 설정.
- [AWS ALB Mutual authentication](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html) · [mTLS 헤더 이름 설정](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/header-modification.html) — passthrough·verify 모드의 체인 검증 주체, 기본 헤더와 이름 변경, TLS 세션 재개 제약.
- [SPIFFE Concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) — 워크로드의 신원을 나타내는 SPIFFE ID와 이를 담은 X.509-SVID.
- [Istio Security](https://istio.io/latest/docs/concepts/security/) · [PeerAuthentication](https://istio.io/latest/docs/reference/config/security/peer_authentication/) — SPIFFE 신원과 워크로드·포트별 mTLS 정책.
- [Linkerd Automatic mTLS](https://linkerd.io/docs/features/automatic-mtls/) — ServiceAccount 신원·비메시 평문 기본 허용.
