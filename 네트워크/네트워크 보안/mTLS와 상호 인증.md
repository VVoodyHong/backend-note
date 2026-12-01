---
category: "네트워크/네트워크 보안"
tags: ["network", "mtls", "tls", "인증", "service-mesh"]
aliases: ["mTLS", "Mutual TLS"]
updated: 2026-12-01
---

# mTLS와 상호 인증

## 핵심 정의
상호 TLS(mutual TLS, mTLS)는 TLS 연결의 양쪽이 상대 신원을 확인하는 방식이다. 인증서 기반 전체 핸드셰이크에서는 클라이언트가 서버 인증서를 확인하고, 서버도 요청한 클라이언트 인증서를 검증한다. 서비스 A가 서비스 B에 연결하는 예라면 B도 연결 상대가 신뢰하는 서비스인지 판단할 수 있다.

연결에서 얻은 서비스 신원은 접근 정책에 사용할 수 있다. 요청을 보낸 최종 사용자의 권한은 애플리케이션에서 별도로 평가한다. 아래 흐름은 TLS 1.3에서 양쪽 인증서를 교환하는 경우다.

## 동작 원리 / 구조

### mTLS 핸드셰이크 흐름 (TLS 1.3 인증서 기반 전체 핸드셰이크)

```mermaid
sequenceDiagram
    accTitle: 두 서비스가 서로의 인증서와 개인키 보유를 확인하는 절차
    accDescr: 서버 B가 클라이언트 인증서를 요청하며 자신의 인증서와 서명을 보낸다. A가 B를 검증하고 자신의 인증서와 서명을 반환하면 B가 A의 체인과 서비스 신원을 검사한다.
    participant C as Client(서비스 A)
    participant S as Server(서비스 B)
    C->>S: ClientHello
    S-->>C: ServerHello, EncryptedExtensions
    S-->>C: CertificateRequest (클라이언트 인증서 요구)
    S-->>C: Certificate (서버 인증서), CertificateVerify, Finished
    Note over C: 서버 인증서 체인 검증
    C->>S: Certificate (클라이언트 인증서)
    C->>S: CertificateVerify (클라이언트 개인키로 서명)
    C->>S: Finished
    Note over S: 클라이언트 인증서 체인 검증<br/>+ 서비스 신원(SAN, SPIFFE ID 등) 확인
    Note over C,S: 양방향 인증 완료 후 애플리케이션 데이터 송수신
```

인증서 기반 전체 핸드셰이크에서 서버는 `CertificateRequest`를 보내고, 적합한 인증서가 있는 클라이언트는 `Finished` 앞에 자신의 `Certificate`와 개인키 소유를 증명하는 `CertificateVerify`를 보낸다. 나머지 키 교환과 암호화 흐름은 [[TLS Handshake 과정]]에서 다룬다.

적합한 인증서가 없는 클라이언트는 빈 `Certificate` 메시지로 응답한다. RFC 8446은 이 경우 서버가 클라이언트 미인증 상태로 계속하거나 `certificate_required`로 연결을 종료할 수 있게 한다. 운영에서는 인증서를 **요청하는 구성**과 **필수로 요구하는 구성**을 구분하고, 인증서가 없는 호출이 연결과 업무 요청 각 단계에서 어떻게 처리되는지 확인한다.

### 신원 확인 방식
- 서버는 클라이언트 인증서가 신뢰 체인(사설 CA 등)에서 유효한지 확인한 뒤, 인증서의 주체(subject) 또는 SAN(Subject Alternative Name)을 애플리케이션 신원으로 매핑한다.
- **워크로드 신원** — Istio처럼 SPIFFE를 사용하는 메시에서는 X.509-SVID 인증서의 URI SAN에 SPIFFE ID가 들어간다. 아래 값은 `cluster.local` 신뢰 도메인에서 `default` 네임스페이스의 주문 서비스 계정을 식별하는 예다. Linkerd의 Kubernetes 워크로드 신원도 Pod의 ServiceAccount에 연결되지만 인증서의 이름 표현은 메시마다 다를 수 있다.

  ```text
  spiffe://cluster.local/ns/default/sa/order-service
  ```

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

- **애플리케이션 레벨 mTLS**: Spring Boot 등에서 직접 SSL 컨텍스트를 구성해 클라이언트 인증서 검증을 수행. 구현이 애플리케이션 코드/설정에 결합된다.
- **인프라 레벨 mTLS(서비스 메시)**: Istio, Linkerd 같은 서비스 메시가 사이드카 프록시(sidecar proxy) 간 통신에 mTLS를 자동 적용하고, 인증서 발급/로테이션도 메시가 대신 처리한다. 애플리케이션 코드는 mTLS를 전혀 인지하지 않고 평문으로 통신하는 것처럼 작성해도 된다.

## 실무 관점
- 제로 트러스트(Zero Trust) 아키텍처의 핵심 구성 요소로 자주 언급된다. 네트워크 위치(사내망 여부) 대신 연결 상대의 인증된 신원을 근거로 정책을 적용한다. TLS 세션 재개에서는 기존 인증 상태를 이어받을 수 있으므로 매 연결마다 인증서를 다시 제시한다고 일반화하지 않는다.
- 서비스 개수가 많아지면 인증서 발급/로테이션을 수동으로 관리하기 불가능해지므로, 사설 PKI 자동화(내부 CA + 짧은 유효기간 + 자동 로테이션)가 사실상 전제 조건이다. 이 부분은 [[PKI와 인증서 체계]]에서 다루는 자동 발급 파이프라인과 직결된다.
- Spring Boot에서 mTLS를 직접 구성할 경우 `server.ssl.client-auth=need`로 클라이언트 인증서를 필수화하고, 트러스트 저장소(truststore)에 허용할 CA를 등록한다. 아래는 개념적인 설정 예시다.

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

- 흔한 실수는 클라이언트 인증서 검증까지만 하고 애플리케이션 레벨 인가(authorization)를 생략하는 것이다. mTLS는 "누구인지"만 증명할 뿐, "무엇을 할 수 있는지"는 별도의 인가 로직(예: Spring Security의 `X509AuthenticationFilter`로 인증서 주체를 `Authentication` 객체로 매핑한 뒤 권한 부여)이 필요하다. 이 부분은 [[Security Filter Chain]]과 연결된다.
- Istio에서 mTLS를 `PERMISSIVE` 모드로 켜두면 mTLS와 평문 트래픽이 혼재된 과도기를 지원하지만, 이를 "strict"로 전환하지 않고 방치하면 평문 우회 경로가 계속 열려 있는 상태로 남는다. 마이그레이션 후 평문을 금지하려는 범위에는 `STRICT`를 적용한다. Linkerd는 같은 모드명을 사용하는 것으로 가정하지 말고 비메시 소스의 평문 허용 여부를 authorization policy로 제한한다.
- 인증서 회전에 실패하면 만료 후 그 인증서를 새로 검증하는 전체 handshake는 실패해야 한다. 세션 재개와 이미 성립한 연결은 별도 수명주기를 가지므로 연결 최대 수명·재개 정책과 긴급 신원 차단 정책도 마련한다. 만료 인증서 검증을 끄는 fail-open을 통상적인 복구 수단으로 삼지 않는다.
- 위 TLS 1.3 전체 핸드셰이크에서 클라이언트의 인증서와 CertificateVerify는 기존 메시지 흐름 안에 들어간다. 인증 자체로 왕복을 추가하지 않지만, 클라이언트의 서명과 서버의 추가 인증서 경로·서명 검증에는 비용이 든다. 따라서 커넥션 재사용(HTTP Keep-Alive, 커넥션 풀)이 특히 중요해진다.

### 새 TCP 연결도 인증서의 새 검증을 보장하지 않는다

TLS 1.3의 사전 공유 키(Pre-Shared Key, PSK) 세션 재개(session resumption)는 이전 연결의 보안 컨텍스트와 연결된다. PSK를 선택한 주 핸드셰이크에서는 서버의 Certificate/CertificateVerify가 생략되고 CertificateRequest도 보내지 않는다. 따라서 0-RTT를 사용하지 않아도, 새 TCP 연결이 매번 클라이언트 인증서를 다시 받아 체인·신원 정책을 재평가한다는 가정은 성립하지 않는다.

CA 신뢰 제거·인증서 폐기·인가 정책 변경 때는 기존 연결과 함께 재개 티켓/캐시의 유효성도 확인한다. 즉시 신원 철회가 필요하면 구현이 지원하는 재개 무효화·전체 핸드셰이크 요구와 요청별 인가를 조합한다. 재연결 시험은 세션 캐시를 공유한 재개 연결과 새 컨텍스트의 전체 핸드셰이크를 구분하며, 인증서 파일 교체만으로 두 경로가 모두 새 정책을 적용한다고 판단하지 않는다.

Go 1.26.11과 1.27.4의 `crypto/tls`에서는 `VerifyPeerCertificate`가 전체 핸드셰이크에서 실행되고 재개 시에는 생략된다. `VerifyConnection`은 두 경로에서 실행되므로, 새 TLS 연결마다 적용할 추가 신원 정책은 여기에 두는 방식을 사용할 수 있다. 기본 인증서 검증이 먼저 실패하면 이 콜백까지 도달하지 않는다. TLS 연결을 재사용하는 개별 HTTP 요청에는 요청별 인가도 필요하다.

### ALB의 mTLS passthrough와 L4 TLS 통과를 구분한다

클라이언트가 주문 API에 접속할 때 TLS 상대가 누구이고, 그 클라이언트의 인증서 체인을 누가 검증하는지 구분한다.

| 구성 | 클라이언트 TLS 종료점 | 클라이언트 체인을 검증하는 곳 |
|---|---|---|
| L4에서 TLS를 그대로 전달 | 백엔드 | 백엔드가 핸드셰이크에서 체인을 검증 |
| AWS ALB의 mTLS `passthrough` | ALB | 대상이 `X-Amzn-Mtls-Clientcert`로 전달받은 체인을 검증 |
| AWS ALB의 mTLS `verify` | ALB | ALB가 구성한 신뢰 저장소를 기준으로 검증 |

`passthrough`에서는 ALB가 전체 인증서 체인을 URL 인코딩한 PEM으로 전달한다. 대상 서비스는 전달받은 체인을 신뢰할 CA까지 검증한 뒤, 그 신원이 어떤 주문에 접근할 수 있는지 판단한다. `verify` 모드에서는 체인 검증을 ALB가 맡는다. 두 경우 모두 대상 서비스가 인증서 헤더를 신뢰하려면 요청이 해당 ALB를 거쳐 왔음을 보장해야 한다.

AWS ALB는 두 mTLS 모드에서 프런트엔드 TLS 세션 재개를 지원하지 않는다. 이미 열린 연결에서는 새 핸드셰이크 없이 후속 요청을 보낼 수 있다.

## 심화 Q&A

### Q. mTLS가 있으면 애플리케이션 레벨 인증(JWT 등)이 필요 없는가?
연결을 맺은 서비스와 그 서비스에 요청을 맡긴 사용자를 구분한다. mTLS로 연결 상대의 서비스 신원을 확인하더라도, 요청마다 사용자나 리소스별 읽기·쓰기 권한이 다르면 애플리케이션에서 따로 확인해야 한다. 서비스 간에는 mTLS로 상대를 확인하고 최초 사용자의 신원과 권한은 [[JWT 인증|JWT]] 같은 토큰으로 전파하는 구성을 쓸 수 있다.

### Q. 서비스 메시가 mTLS를 자동화해주는데, 왜 애플리케이션이 자체적으로 mTLS를 구현하는 경우가 여전히 있는가?
서비스 메시 도입 자체가 사이드카 프록시 운영 부담, 레이턴시 오버헤드, 학습 비용을 수반하므로 서비스 수가 적거나 특정 언어/프레임워크 생태계에 국한된 조직은 애플리케이션 레벨 mTLS로 충분한 경우가 많다. 반대로 다국어 마이크로서비스가 많고 신원 정책을 중앙에서 일관되게 강제해야 하는 조직은 메시 레벨이 유리하다. 선택은 조직 규모와 운영 성숙도에 달려 있다.

### Q. mTLS 환경에서 로드밸런서가 TLS를 종단(termination)하면 어떤 문제가 생기는가?
로드밸런서가 클라이언트와의 mTLS를 종단해버리면 백엔드 서버는 원래 클라이언트가 누구였는지 알 수 없다. 이를 해결하려면 로드밸런서가 검증한 클라이언트 인증서 정보(주체, SAN)를 커스텀 헤더(예: `X-Client-Cert-CN`)로 백엔드에 전달하거나, 아예 TLS Passthrough로 로드밸런서가 암호문을 그대로 전달해 백엔드가 직접 mTLS를 종단하게 해야 한다. 헤더 전달 방식을 쓸 경우 그 헤더가 외부에서 위조되지 않도록 로드밸런서 이전 구간에서 반드시 제거/덮어써야 한다.

### Q. 클라이언트 인증서의 개인키가 유출되면 API 키 유출과 비교해 대응이 어떻게 다른가?
대응 대상은 인증서에 대응하는 개인키 유출이다. 새 키와 인증서를 배포하고, 연결을 검증하는 구성 요소에서 기존 인증서를 폐기하거나 해당 신원을 차단한다. CRL·OCSP를 확인하지 않는 메시에서는 목록을 게시해도 차단되지 않는다.

API 키도 요청을 검증하는 지점에서 기존 키를 폐기해야 한다. mTLS에서 개인키는 네트워크로 보내지 않고 서명 연산에 사용한다. 짧은 인증서 수명과 자동 회전은 유출된 자격증명이 사용될 수 있는 기간을 줄인다.

### Q. permissive 모드에서 strict 모드로 전환할 때 흔히 겪는 장애 패턴은 무엇인가?
전환 전에 메시 밖에서 들어오는 레거시 클라이언트나, 사이드카가 주입되지 않은 배치 작업/크론잡이 남아 있으면 strict 전환 즉시 그 트래픽이 전부 거부된다. 전환 전에 모든 워크로드의 mTLS 적용 현황을 관측(observability)하고, 트래픽 미러링이나 단계적 네임스페이스 단위 롤아웃으로 누락된 워크로드를 먼저 찾아내는 절차가 필요하다.

## 관련 개념
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)
- [PKI와 인증서 체계](PKI와%20인증서%20체계.md)
- [Security Filter Chain](../../Spring/Spring%20Security/Security%20Filter%20Chain.md) — TLS를 종단한 뒤 애플리케이션에서 요청별 인가를 적용하는 경로를 확인한다.
- [JWT 인증](../../Spring/Spring%20Security/JWT%20인증.md) — 양쪽 서비스가 인증된 연결에서도 최종 사용자의 신원과 권한은 요청별로 확인할 수 있다.

## 참고 자료

- [RFC 8446 §2.2·§4.3.2·§4.4.2.4·§4.6.1](https://www.rfc-editor.org/rfc/rfc8446.html) — TLS 1.3 클라이언트 인증서가 없는 경우의 처리, CertificateVerify, PSK 재개와 기존 보안 문맥.
- [RFC 5280 §4.2.1.12](https://www.rfc-editor.org/rfc/rfc5280.html#section-4.2.1.12) — 클라이언트·서버 인증의 확장 키 용도.
- [OpenSSL 3.6 인증서 검증 옵션](https://docs.openssl.org/3.6/man1/openssl-verification-options/#certificate-extensions) — `sslclient` 목적에서의 EKU 검사.
- [Go 1.27.4 `crypto/tls.Config`](https://pkg.go.dev/crypto/tls@go1.27.4#Config) — 재개 시 `VerifyPeerCertificate`와 `VerifyConnection` 콜백의 차이.
- [SPIFFE Concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) — SPIFFE ID와 X.509-SVID.
- [Istio Security](https://istio.io/latest/docs/concepts/security/) — peer authentication·인증서 회전; SPIFFE 신원·PeerAuthentication 정책.
- [Spring Boot Web Servers](https://docs.spring.io/spring-boot/how-to/webserver.html) — SSL key/trust store 구성.
- [Linkerd Automatic mTLS](https://linkerd.io/docs/features/automatic-mtls/) — ServiceAccount 신원·비메시 평문 기본 허용.
- [AWS ALB Mutual authentication](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html) — passthrough/verify 검증 주체·전달 헤더, 두 모드의 TLS 세션 재개 제약.
