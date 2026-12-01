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
- 서비스 메시(service mesh) 환경에서는 SPIFFE(Secure Production Identity Framework For Everyone) 표준의 X.509-SVID(SPIFFE Verifiable Identity Document) 인증서 URI SAN에 SPIFFE ID를 담아, "이 워크로드가 어떤 서비스인지"를 URI 형태(`spiffe://cluster.local/ns/default/sa/order-service`)로 표현하는 방식을 Istio 등에서 사용한다. 메시마다 신원 표현은 같지 않으며 Linkerd의 Kubernetes 워크로드 신원은 Pod의 ServiceAccount에 연결된다.

### 아키텍처 배치 패턴

아래는 두 사이드카에서 연결을 종단하는 배치다. 암호화된 홉을 확인할 때는 애플리케이션에서 프록시까지의 구간도 함께 본다.

```mermaid
flowchart LR
    A["애플리케이션 A"] --> PA["프록시 A"]
    PA -->|mTLS| PB["프록시 B"]
    PB --> B["애플리케이션 B"]
    CA["메시 CA<br/>워크로드 인증서 발급·갱신"] -.-> PA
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
- 성능 관점에서 mTLS는 TLS 1.3 기준으로도 추가 왕복(RTT)이 발생하지는 않지만(클라이언트 인증서/CertificateVerify가 기존 플로우에 포함됨), 검증해야 할 인증서 체인이 두 배로 늘고 클라이언트 측 서명·서버 측 검증 연산이 추가되므로 CPU 비용이 커진다. 따라서 커넥션 재사용(HTTP Keep-Alive, 커넥션 풀)이 특히 중요해진다.

### 새 TCP 연결도 인증서의 새 검증을 보장하지 않는다

TLS 1.3의 사전 공유 키(Pre-Shared Key, PSK) 세션 재개(session resumption)는 이전 연결의 보안 컨텍스트와 연결된다. PSK를 선택한 주 핸드셰이크에서는 서버의 Certificate/CertificateVerify가 생략되고 CertificateRequest도 보내지 않는다. 따라서 0-RTT를 사용하지 않아도, 새 TCP 연결이 매번 클라이언트 인증서를 다시 받아 체인·신원 정책을 재평가한다는 가정은 성립하지 않는다.

CA 신뢰 제거·인증서 폐기·인가 정책 변경 때는 기존 연결과 함께 재개 티켓/캐시의 유효성도 확인한다. 즉시 신원 철회가 필요하면 구현이 지원하는 재개 무효화·전체 핸드셰이크 요구와 요청별 인가를 조합한다. 재연결 시험은 세션 캐시를 공유한 재개 연결과 새 컨텍스트의 전체 핸드셰이크를 구분하며, 인증서 파일 교체만으로 두 경로가 모두 새 정책을 적용한다고 판단하지 않는다.

Go 1.26.11과 1.27.4의 `crypto/tls`에서는 `VerifyPeerCertificate`가 전체 핸드셰이크에서 실행되고 재개 시에는 생략된다. `VerifyConnection`은 두 경로에서 실행되므로, 새 TLS 연결마다 적용할 추가 신원 정책은 여기에 두는 방식을 사용할 수 있다. 기본 인증서 검증이 먼저 실패하면 이 콜백까지 도달하지 않는다. TLS 연결을 재사용하는 개별 HTTP 요청에는 요청별 인가도 필요하다.

### ALB의 mTLS passthrough와 L4 TLS 통과를 구분한다

AWS ALB의 `mutual TLS passthrough`는 TLS 암호문을 그대로 백엔드로 보내는 L4 passthrough가 아니다. ALB가 클라이언트 연결을 처리하고, 전체 인증서 체인을 URL 인코딩된 PEM 형식의 `X-Amzn-Mtls-Clientcert` 헤더로 전달하며 체인 검증은 대상 애플리케이션이 맡는다. 반면 `verify` 모드는 ALB가 클라이언트 인증서를 검증한다. 따라서 passthrough 모드에서 헤더의 subject만 추출해 인증 성공으로 처리하면 검증 책임을 빠뜨린다.

어느 모드든 백엔드가 인증서 정보를 신뢰하려면 요청이 신뢰하는 ALB 경로를 통해 왔음을 보장해야 한다. 백엔드 직접 접근과 위조 헤더를 차단하고, 인증서에서 얻은 신원을 실제 업무 권한에 매핑한다. 인증서를 전달받는 것, 유효한 체인을 확인하는 것, 해당 작업을 허용하는 것은 각각 확인해야 할 단계다.

## 심화 Q&A

### Q. mTLS가 있으면 애플리케이션 레벨 인증(JWT 등)이 필요 없는가?
아니다. mTLS는 전송 계층에서 "이 연결의 상대가 누구인지"를 증명하지만, 요청 단위의 세밀한 권한(특정 리소스에 대한 읽기/쓰기 권한, 사용자별 컨텍스트)까지는 표현하지 못한다. 서비스 간 통신에서는 mTLS로 서비스 신원을 확인한 뒤, 최초 요청을 보낸 사용자의 신원/권한은 여전히 JWT 같은 토큰으로 전파하는 조합이 일반적이다. mTLS와 [[JWT 인증]]은 대체 관계가 아니라 계층이 다른 보완 관계다.

### Q. 서비스 메시가 mTLS를 자동화해주는데, 왜 애플리케이션이 자체적으로 mTLS를 구현하는 경우가 여전히 있는가?
서비스 메시 도입 자체가 사이드카 프록시 운영 부담, 레이턴시 오버헤드, 학습 비용을 수반하므로 서비스 수가 적거나 특정 언어/프레임워크 생태계에 국한된 조직은 애플리케이션 레벨 mTLS로 충분한 경우가 많다. 반대로 다국어 마이크로서비스가 많고 신원 정책을 중앙에서 일관되게 강제해야 하는 조직은 메시 레벨이 유리하다. 선택은 조직 규모와 운영 성숙도에 달려 있다.

### Q. mTLS 환경에서 로드밸런서가 TLS를 종단(termination)하면 어떤 문제가 생기는가?
로드밸런서가 클라이언트와의 mTLS를 종단해버리면 백엔드 서버는 원래 클라이언트가 누구였는지 알 수 없다. 이를 해결하려면 로드밸런서가 검증한 클라이언트 인증서 정보(주체, SAN)를 커스텀 헤더(예: `X-Client-Cert-CN`)로 백엔드에 전달하거나, 아예 TLS Passthrough로 로드밸런서가 암호문을 그대로 전달해 백엔드가 직접 mTLS를 종단하게 해야 한다. 헤더 전달 방식을 쓸 경우 그 헤더가 외부에서 위조되지 않도록 로드밸런서 이전 구간에서 반드시 제거/덮어써야 한다.

### Q. 클라이언트 인증서의 개인키가 유출되면 API 키 유출과 비교해 대응이 어떻게 다른가?
인증서는 공개 정보이므로 인증서 파일만 공개된 것은 신원 도용이 아니다. 대응 대상은 개인키 유출이다. 새 키/인증서로 교체하고, 지원하는 폐기 확인·짧은 수명·신원 차단 정책을 적용한다. CRL/OCSP를 검사하지 않는 메시에서는 목록 게시만으로 차단되지 않는다. API 키 역시 실제 검증 지점에서 기존 키를 폐기해야 한다. 다만 mTLS는 개인키가 서명 연산에만 쓰이고 네트워크로 노출되지 않으며, 짧은 유효기간과 자동 로테이션을 전제로 운영하는 경우가 많아 유출되더라도 노출 창이 API 키보다 훨씬 짧게 설계할 수 있다.

### Q. permissive 모드에서 strict 모드로 전환할 때 흔히 겪는 장애 패턴은 무엇인가?
전환 전에 메시 밖에서 들어오는 레거시 클라이언트나, 사이드카가 주입되지 않은 배치 작업/크론잡이 남아 있으면 strict 전환 즉시 그 트래픽이 전부 거부된다. 전환 전에 모든 워크로드의 mTLS 적용 현황을 관측(observability)하고, 트래픽 미러링이나 단계적 네임스페이스 단위 롤아웃으로 누락된 워크로드를 먼저 찾아내는 절차가 필요하다.

## 관련 개념
- [[TLS Handshake 과정]]
- [[PKI와 인증서 체계]]
- [[Security Filter Chain]]
- [[JWT 인증]]

## 참고 자료

- [RFC 8446 §2.2·§4.3.2·§4.4.2.4·§4.6.1](https://www.rfc-editor.org/rfc/rfc8446.html) — TLS 1.3 클라이언트 인증서가 없는 경우의 처리, CertificateVerify, PSK 재개와 기존 보안 문맥.
- [Go 1.27.4 `crypto/tls.Config`](https://pkg.go.dev/crypto/tls@go1.27.4#Config) — 재개 시 `VerifyPeerCertificate`와 `VerifyConnection` 콜백의 차이.
- [SPIFFE Concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) — SPIFFE ID와 X.509-SVID.
- [Istio Security](https://istio.io/latest/docs/concepts/security/) — peer authentication·인증서 회전; SPIFFE 신원·PeerAuthentication 정책.
- [Spring Boot Web Servers](https://docs.spring.io/spring-boot/how-to/webserver.html) — SSL key/trust store 구성.
- [Linkerd Automatic mTLS](https://linkerd.io/docs/features/automatic-mtls/) — ServiceAccount 신원·비메시 평문 기본 허용.
- [AWS ALB Mutual authentication](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html) — passthrough/verify 책임·X-Amzn-Mtls-Clientcert 형식; L4 TLS passthrough와 구분.
