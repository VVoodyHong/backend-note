---
category: "네트워크/네트워크 보안"
tags: ["network", "pki", "인증서", "tls", "암호화"]
aliases: ["Public Key Infrastructure", "Certificate Authority", "공개키 기반구조"]
updated: 2026-12-20
---

# PKI와 인증서 체계

## 핵심 정의
PKI(Public Key Infrastructure, 공개키 기반구조)는 사람·서버·서비스의 신원을 공개키와 연결하고 그 관계를 검증하는 체계다. X.509 인증서에는 주체(subject), 공개키, 유효기간, 발급자(issuer) 정보와 발급자의 서명이 들어 있다. 인증기관(Certificate Authority, CA)의 발급, 인증서 검증, 폐기 절차가 이 체계를 이룬다.

TLS 연결에서 서버가 `api.example.com`의 인증서를 보내 왔다. 클라이언트는 **그 인증서에 서명한 기관을 왜 믿어도 될까?** 아래에서는 서버가 보낸 인증서와 클라이언트가 이미 신뢰하는 인증서를 구분한다.

## 동작 원리 / 구조

### 신뢰 체인 (Chain of Trust)

```mermaid
---
config:
  flowchart:
    rankSpacing: 28
---
flowchart TB
    accTitle: 인증서에 서명하는 방향과 클라이언트가 신뢰를 시작하는 위치
    accDescr: 루트가 중간 CA 인증서에, 중간 CA가 서버 인증서에 서명한다. 클라이언트는 자체 신뢰 저장소의 앵커에 이르는 경로를 검사하며, 서버가 알려 준 루트를 그 자체로 신뢰하지 않는다.
    Client["클라이언트 신뢰 저장소"] -. 사전 신뢰 .-> Root["루트 CA"]
    Root -->|중간 CA 인증서 서명| Intermediate["중간 CA"]
    Intermediate -->|서버 인증서 서명| Leaf["api.example.com 인증서"]
```

**실선은 누가 서명하는지** 보여 준다. 루트 CA는 중간 CA의 인증서에, 중간 CA는 서버가 사용할 리프(leaf) 인증서에 서명한다.

**점선은 클라이언트가 이미 신뢰하는 대상**을 가리킨다. 신뢰 앵커(trust anchor)는 검증자가 신뢰할 발급자 이름과 공개키 등을 사전에 정한 값이다. 보통 신뢰 저장소의 루트 인증서 형태로 제공한다.

서버는 TLS `Certificate` 메시지에 리프와 필요한 중간 인증서를 담는다. 클라이언트가 이미 가진 루트는 생략할 수 있다. 서버가 루트까지 함께 보내도 클라이언트가 그 루트를 새로 신뢰하지는 않는다. 클라이언트는 신뢰 앵커까지 이어지는 경로의 서명·유효기간·CA 자격·키 용도·이름 제약 등을 검증하고, [[#체인 검증 성공과 서버 이름 일치|접속할 서비스 이름]]도 확인한다.

### 리프는 그대로인데 신뢰 검증이 달라질 수 있을까?

사설 루트를 A에서 B로 교체한다고 하자. 두 루트가 이름과 공개키가 같은 중간 CA에 각각 인증서를 발급했다. `api.example.test`의 리프 인증서는 그대로 둔 채, 검증자에게 건넨 중간 인증서와 신뢰 저장소만 바꿨다. Go 1.27.5의 `x509.Verify`에서 확인한 결과다.

| 검증자의 신뢰 저장소 | Root A가 서명한 중간 인증서 | Root B가 서명한 중간 인증서 |
|---|---|---|
| Root A만 | 통과 | 실패 |
| Root B만 | 실패 | 통과 |
| 두 루트 모두 | 통과 | 통과 |

서버 이름과 리프가 같아도, 제공한 인증서가 검증자의 신뢰 앵커까지 이어져야 한다. 루트를 교체할 때는 받아들일 신뢰 앵커를 먼저 배포하고, 서버가 새 중간 인증서를 내보냈을 때 실제 클라이언트가 어떤 체인을 검증하는지 확인한다.

### 인증서 발급 절차 (예: ACME 프로토콜)

인증서 발급을 자동화하는 ACME에서 신청자가 `api.example.com`의 인증서를 주문했다. CA가 도메인 제어를 확인해 주문이 `ready`가 되면 신청자가 인증서 서명 요청(CSR)을 제출한다. 발급이 끝나 `valid`가 되면 인증서를 내려받는다. 그림에서는 신청자가 주문 상태를 반복 조회하는 메시지를 생략했다.

```mermaid
---
config:
  sequence:
    messageMargin: 16
    noteMargin: 5
    mirrorActors: false
---
sequenceDiagram
    accTitle: ACME HTTP-01에서 도메인 확인 뒤 인증서를 받는 과정
    accDescr: 클라이언트가 주문을 만들고 도메인의 웹 서버에 확인값을 배치한다. CA가 이를 직접 조회한다. 주문이 준비되면 클라이언트가 CSR을 제출하고 발급이 끝난 뒤 인증서를 받는다.
    participant App as 신청자
    participant CA as 인증 기관
    participant Web as 도메인 서버
    App->>CA: newOrder · api.example.com
    CA-->>App: 주문·인증 URL
    App->>CA: 인증 URL 조회
    CA-->>App: HTTP-01 챌린지
    App->>Web: 지정 경로에 검증 값 배치
    App->>CA: 준비 완료 통지
    CA->>Web: 지정 경로 조회
    Web-->>CA: 검증 값
    App->>CA: ready 뒤 finalize에 CSR 제출
    CA-->>App: 주문 상태
    App->>CA: valid 뒤 인증서 URL에 요청
    CA-->>App: 인증서 체인
```

HTTP-01에서 신청자는 CA에 파일을 첨부해 보내는 대신 CA가 해당 도메인에서 읽을 수 있게 값을 게시한다. DNS-01이라면 지정된 TXT 레코드를 게시하고 CA가 DNS에서 확인한다. 이 과정은 도메인을 제어한다는 사실을 증명한다.

CSR(Certificate Signing Request)에는 발급받을 공개키와 도메인 식별자가 들어간다. 신청자는 대응하는 개인키로 CSR에 서명하며 개인키는 보관한다. 발급이 끝나면 ACME 클라이언트가 주문의 `certificate` URL에 POST-as-GET을 보내 인증서 체인을 가져온다. 조직 확인이 필요한 OV·EV 인증서는 도메인 검증과 별도로 조직 신원을 확인한다.

### 인증서 폐기 확인

폐기 목록은 CRL(Certificate Revocation List), 인증서 한 장의 상태를 조회하는 프로토콜은 OCSP(Online Certificate Status Protocol)다.

| 방식 | 상태 정보를 얻는 경로 | 갱신·조회 비용 |
|---|---|---|
| CRL | CA가 배포한 목록 | 목록 크기와 배포 주기에 영향받음 |
| OCSP | 검증자가 응답자에게 조회 | 조회 부하와 접속 대상 노출 가능성 |
| OCSP Stapling | TLS 서버가 응답을 첨부 | 서버가 기한 안에 응답을 갱신 |

OCSP 응답은 서명되며 미리 생성되거나 캐시될 수 있다. 검증자는 직접 조회했든 서버에서 받아 왔든 서명, 대상 인증서, 응답의 시간 유효성을 확인한다.

### 인증서 유효기간 단축 추세
CA/Browser Forum의 TLS 기준 §6.3.2는 공개 신뢰 TLS 가입자 인증서의 **발급일**에 따라 유효기간을 정한다. 표의 권고는 넘지 않도록 권하는 기간(`SHOULD NOT`), 상한은 초과할 수 없는 기간(`MUST NOT`)이다.

| 발급일 | 권고 | 상한 |
|---|---:|---:|
| 2026-03-15 ~ 2027-03-14 | 199일 | 200일 |
| 2027-03-15 ~ 2029-03-14 | 99일 | 100일 |
| 2029-03-15부터 | 46일 | 47일 |

예를 들어 2027년 3월 14일에 발급한 인증서는 다음 날 새 상한이 적용돼도 기존 만료일이 앞당겨지지 않는다. 3월 15일에 갱신해 새로 발급받는 인증서에는 100일 상한이 적용된다. 사설 PKI의 유효기간은 해당 조직의 정책도 확인한다.

**인증서가 유효하면 도메인 검증도 재사용할 수 있을까?** 같은 기준 §4.2.1은 2029년 3월 15일부터 발급하는 인증서의 도메인·IP 주소 검증 자료를 최대 10일 전까지의 것으로 제한한다.

2029년 4월 1일에 도메인을 검증하고 그 시각부터 46일간 유효한 인증서를 발급받았다고 하자. 4월 21일 같은 시각에 기존 인증서의 수명은 26일 남았다. 그러나 검증 자료는 20일 전의 것이므로 새 인증서를 발급하려면 다시 검증해야 한다.

## 실무 관점
- **신뢰 저장소** — 사내 서비스에 사설 CA가 발급한 인증서를 쓰면 조직이 해당 신뢰 앵커를 클라이언트에 배포한다. Java 앱은 전용 truststore나 SSL bundle을 쓸 수 있다. JVM 전역 `cacerts`를 직접 바꾸면 다른 앱과 JDK 교체에도 영향을 줄 수 있다.
- **중간 인증서 누락** — `PKIX path building failed`가 발생하면 신뢰 앵커뿐 아니라 중간 인증서도 확인한다. [[TLS Handshake 과정#핸드셰이크가 실패한 구간 찾기|캐시나 별도 조회]]로 체인을 완성할 수 있는 클라이언트만 성공할 수 있다. `openssl s_client -showcerts`는 서버가 전송한 목록을 보여 준다. 클라이언트가 실제로 검증한 경로는 별도로 확인한다.
- **갱신과 배포** — [[#Q. 인증서 유효기간이 47일로 단축되면 운영상 어떤 변화가 필요한가?|발급 뒤 실제 서버가 보낸 만료일]]까지 추적한다.
- **폐기 확인** — Let’s Encrypt는 2025년에 OCSP 지원을 종료하고 CRL을 제공한다. OCSP Stapling을 설정하기 전에 CA가 제공하는 방식과 클라이언트의 검증 정책을 확인한다.

### 체인 검증 성공과 서버 이름 일치

신뢰한 CA가 서명한 인증서라도 접속하려는 서비스의 인증서인지 별도로 확인한다. RFC 9525는 인증서의 주체 대체 이름(SAN, Subject Alternative Name) 중 `dNSName`으로 DNS 이름을 검증한다. 주체의 Common Name(CN)에 있는 도메인 문자열로 대체 검증하는 동작은 이 명세에서 허용하지 않는다.

`*.example.com`의 와일드카드는 맨 왼쪽의 한 레이블에 대응한다. 이 이름을 DNS SAN에 넣은 테스트 인증서에 OpenSSL 3.6.3의 `verify -verify_hostname`을 사용해, 신뢰할 인증서를 고정하고 이름만 바꿔 보았다.

| 클라이언트가 확인한 DNS 이름 | 검증 결과 |
|---|---|
| `api.example.com` | 통과 · `api` 한 레이블 |
| `example.com` | 이름 불일치 · 앞 레이블 없음 |
| `a.b.example.com` | 이름 불일치 · 앞 레이블 두 개 |

같은 `a.b.example.com`의 A 레코드는 [[DNS 조회 과정#하위 레코드 한 줄이 와일드카드 응답을 바꾼다|DNS 존의 와일드카드 예]]에서 합성된다. 인증서의 `dNSName`을 비교하는 단계에서는 앞의 `a.b`가 두 레이블이므로 위 결과가 나왔다.

- IP 주소로 서비스를 식별하면 SAN의 `iPAddress`와 주소 바이트가 일치해야 한다. DNS 이름 인증서가 있다는 이유로 그 이름이 해석된 모든 IP를 IP 식별자로 신뢰하지 않는다.
- SNI는 서버가 인증서를 선택하도록 이름을 전달하는 기능이다. 신뢰 경로 검증이나 클라이언트의 서비스 이름 검증을 대신하지 않는다. 사설 Root를 truststore에 추가한 뒤 hostname verification까지 끄는 방식으로 연결 오류를 덮지 않는다.

#### 접속 주소, SNI와 검증할 이름

OpenSSL 3.6의 `s_client`에서 서버에 알릴 이름과 인증서에서 확인할 이름을 각각 지정할 수 있다.

| `s_client` 옵션 | 하는 일 |
|---|---|
| `-servername api.example.com` | 서버에 SNI 이름을 보내 인증서 선택을 돕는다. |
| `-verify_hostname api.example.com` | 인증서가 이 DNS 이름에 맞는지 검증한다. |
| `-verify_ip 127.0.0.1` | 인증서의 IP SAN에 이 주소가 들어 있는지 검증한다. |
| `-verify_return_error` | 검증 실패 시 명령도 실패로 끝낸다. |

사설 CA를 신뢰해야 하는 환경에서는 `-CAfile` 등으로 신뢰 앵커를 지정한다. 인증서의 이름 검증과 [[TLS Handshake 과정#같은 호스트에서 HTTP 버전을 고르는 과정|같은 호스트에서 HTTP 버전을 고르는 과정]]은 별개다.

#### Java에서 IP에 직접 연결하고 서비스 이름을 확인할 때

JDK 25에서 `SSLSocket`을 직접 만든다면 **접속한 IP와 인증서에서 확인할 이름**을 구분한다. `factory`는 테스트 CA를 신뢰하도록 만든 `SSLSocketFactory`, `tcp`는 로컬 서버의 `127.0.0.1`과 `port`에 이미 연결한 소켓이다. `host`에는 클라이언트가 확인할 서비스 이름을 넣는다.

```java
try (var socket = (SSLSocket) factory.createSocket(tcp, host, port, true)) {
    SSLParameters params = socket.getSSLParameters();
    params.setEndpointIdentificationAlgorithm("HTTPS");
    socket.setSSLParameters(params);
    socket.startHandshake();
}
```

매번 새 TCP 연결을 열고 DNS SAN이 `api.example.com` 하나인 같은 서버 인증서를 받았다. `host`가 `api.example.com`이면 TLS 1.3 연결이 성립했다. `files.example.com`과 `127.0.0.1`은 모두 `startHandshake()`에서 `SSLHandshakeException`이 발생했다. 마지막 값은 실제로 접속한 IP여도 인증서에 그 IP가 없었다.

#### 인증서에 IP 주소까지 넣으면 달라지는 결과

OpenSSL 3.6.3에서 같은 테스트 CA가 발급한 인증서 두 장을 비교했다. 둘 다 SAN에 `api.example.com`을 넣고, 한 장에는 IP SAN으로 `127.0.0.1`도 넣었다. 두 인증서는 체인과 서버 용도 검사를 통과했다. `s_client`의 TCP 접속 주소는 모두 `127.0.0.1`, 서버에서 관찰한 SNI는 모두 `api.example.com`이었다.

| 인증서의 SAN | 클라이언트가 확인한 값 | 결과 · 종료 코드 |
|---|---|---|
| DNS 이름만 | DNS `api.example.com` | 통과 · 0 |
| DNS 이름만 | DNS `files.example.com` | 이름 불일치 · 1 |
| DNS 이름만 | IP `127.0.0.1` | IP 불일치 · 1 |
| DNS 이름과 IP | IP `127.0.0.1` | 통과 · 0 |

같은 소켓 주소로 연결해도 검증 기준이 DNS 이름인지 IP인지에 따라 결과가 달라진다. 연결을 진단할 때는 실제 접속 주소, SNI, 클라이언트가 확인한 식별자를 각각 본다.

## 심화 Q&A

### Q. 루트 CA를 오프라인에 두고 중간 CA에서 발급하는 이유는?
중간 CA가 일상적인 리프 발급을 맡으면 루트 개인키를 사용하는 횟수를 줄일 수 있다. 중간 CA의 개인키를 분실하거나 유출했다면 해당 중간 인증서를 폐기하고 대체 체인을 배포한다. 루트가 손상되면 검증자들의 신뢰 앵커 교체까지 필요할 수 있다. 루트를 오프라인이나 HSM에 보관해도 운영자 권한·백업·서명 절차는 따로 관리한다.

### Q. 인증서 유효기간이 47일로 단축되면 운영상 어떤 변화가 필요한가?
갱신을 자동화할 때는 인증서 발급부터 실제 서비스 반영까지 확인한다. 발급에 성공해도 실행 중인 서버가 이전 인증서를 계속 내보낼 수 있다.

1. [[#인증서 유효기간 단축 추세|기존 검증 자료의 재사용 기한]]을 확인하고, 재검증과 발급 실패를 복구할 시간을 남겨 둔다.
2. 새 인증서와 중간 체인을 각 TLS 종료점에 배포하고 서버가 다시 읽도록 한다.
3. [[TLS Handshake 과정#인증서를 바꾼 뒤 새 연결과 기존 연결|세션을 재개하지 않는 전체 핸드셰이크]]로 각 종료점이 보낸 인증서의 일련번호와 만료일을 확인한다.

### Q. 폐기 상태를 확인할 때 OCSP 응답의 서명 시각만 보면 될까?
서명 시각(`producedAt`)만으로는 상태가 최신인지 알 수 없다. CRL 배포나 OCSP 응답 갱신에는 시간이 걸리고 RFC 6960은 OCSP 응답을 미리 만드는 것도 허용한다.

예를 들어 `thisUpdate`가 10시, `producedAt`이 10시 5분, `nextUpdate`가 11시인 응답을 받았다. 서명·서명 권한·대상 인증서가 모두 맞더라도 두 가지 시간 조건을 확인한다.

- `thisUpdate`는 표시한 상태가 맞다고 확인한 시각이다. 검증자가 보기에 충분히 최근이어야 한다.
- `nextUpdate`가 있으면 현재보다 뒤여야 한다. 시계 오차를 무시하면 10시 55분에는 이 조건을 만족하지만 **11시 정각부터** 만족하지 않는다.

서버가 첨부한 응답(OCSP Stapling)도 같은 조건으로 검사한다. 유효한 상태를 얻지 못했을 때 연결을 실패시킬지(hard-fail), 폐기 확인 없이 계속할지(soft-fail)는 클라이언트 정책과 확장 지원에 달려 있다. 응답이 누락되거나 만료된 경우도 확인한다.

### Q. 사설 CA를 교체했는데 새 컨테이너만 검증에 실패하는 이유는?
기존 서버의 신뢰 저장소만 갱신했다면 이전 이미지로 새로 뜬 컨테이너에는 새 루트가 없을 수 있다. 사설 루트를 신뢰할 클라이언트의 범위와 배포·회수 책임을 조직이 직접 정한다.

루트 키의 보관·백업과 서명 권한, 중간 CA 교체와 폐기 절차를 정한다. [[#리프는 그대로인데 신뢰 검증이 달라질 수 있을까?|새 체인으로 전환하는 과정]]에서는 기존 인스턴스와 새 이미지로 만든 인스턴스에서 모두 확인한다.

### Q. 왜 같은 이름에 RSA와 ECDSA 인증서를 둘 다 쓸까?
클라이언트마다 지원하는 서명 방식이 다를 수 있다. 같은 이름에 RSA와 ECDSA 인증서를 모두 둔 서버(dual cert)는 SNI로 서비스 이름을 확인할 수 있다. 클라이언트의 `signature_algorithms`와 호환 조건을 보고 인증서를 고른다. TLS 1.3에서는 [[TLS Handshake 과정#암호 스위트, 키 교환 그룹과 인증 서명|암호 스위트 이름]]만 보고 어떤 인증서가 선택됐는지 알 수 없다.

### Q. 인증서 피닝을 쓰면 갱신 뒤에도 접속할 수 있는가?
피닝(certificate pinning)으로 고정한 인증서나 공개키가 새 검증 경로에도 있어야 한다. 신뢰 체인과 서비스 이름을 검증한 뒤 이 조건을 추가로 확인한다. 예를 들어 앱이 서버 공개키 A만 허용하는데 서버가 B로 교체되면 새 인증서가 유효해도 예전 앱은 접속하지 못한다.

공개키를 고정했다면 인증서가 갱신돼도 같은 공개키를 쓸 때는 이 조건을 만족한다. 새 키로 바꿀 때는 예비 키를 미리 배포하고, 앱을 아직 갱신하지 않은 사용자까지 고려해 교체 시점과 복구 방법을 정한다.

## 관련 개념
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)
- [mTLS와 상호 인증](mTLS와%20상호%20인증.md)
- [시크릿 관리](../../인프라와%20운영/IaC와%20배포/시크릿%20관리.md) — 발급받은 인증서를 신뢰할지 판단한 뒤, 짝이 되는 개인키를 어디에 보관하고 언제 교체할지 이어서 본다.

## 참고 자료

### 인증 경로와 발급

- [RFC 5280: X.509 PKI](https://www.rfc-editor.org/rfc/rfc5280.html#section-6.1.1) — 경로 검증·인증서 확장·CRL과 §6.1.1의 신뢰 앵커 입력.
- [RFC 9846 §4.3.3·§4.5.1](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.5.1) — TLS 1.3의 서명 알고리즘, 인증서 체인 순서와 신뢰 앵커 생략 조건.
- [Go 1.27.5의 `Certificate.Verify`](https://pkg.go.dev/crypto/x509@go1.27.5#Certificate.Verify) — 리프, 중간 인증서와 신뢰 앵커를 사용해 검증 경로를 만드는 동작.
- [RFC 8555: ACME](https://www.rfc-editor.org/rfc/rfc8555.html) — §7.4–7.5의 주문 생성과 식별자 검증, `finalize`에서 인증서 서명 요청을 제출하는 순서.

### 폐기 확인과 유효기간

- [Let’s Encrypt Ending OCSP Support](https://letsencrypt.org/2024/12/05/ending-ocsp/) — OCSP 종료와 CRL 사용.
- [RFC 6960 §2.4·§2.5·§3.2](https://www.rfc-editor.org/rfc/rfc6960.html) — OCSP 응답 사전 생성·thisUpdate/nextUpdate/producedAt 의미·수락 조건.
- [CA/Browser Forum TLS Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/) — §4.2.1의 도메인·IP 검증 자료 재사용 한도와 §6.3.2의 공개 신뢰 가입자 인증서 유효기간.

### 서버 이름 검증과 피닝

- [RFC 9525 §1.3·§6](https://www.rfc-editor.org/rfc/rfc9525.html) — TLS 서버의 SAN·와일드카드·IP 식별자 검증과 CN 배제, 클라이언트 업무 신원 매핑과의 차이.
- [OpenSSL 3.6 s_client](https://docs.openssl.org/3.6/man1/openssl-s_client/) · [OpenSSL 3.6 verify](https://docs.openssl.org/3.6/man1/openssl-verify/) — 서버가 보낸 인증서 목록, SNI, 서비스 이름 및 서버에 접속하지 않고 DNS 이름 식별자를 확인하는 옵션.
- [Java SE 25 JSSE Guide](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html) — Java 25에서 `SSLSocket`이나 `SSLEngine`을 직접 쓸 때 호스트 이름 검증을 설정하는 주체.
- [SSLParameters endpoint identification](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/javax/net/ssl/SSLParameters.html#setEndpointIdentificationAlgorithm(java.lang.String)) — Java 25에서 서버 이름 확인에 `HTTPS` 알고리즘을 지정하는 방법.
- [Java 25 SSLSocketFactory](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/javax/net/ssl/SSLSocketFactory.html) — 연결된 소켓 위에 TLS를 적용할 때 전달하는 상대 이름과 포트.
- [Android 네트워크 보안 설정](https://developer.android.com/privacy-and-security/security-config#CertificatePinning) — 검증한 체인의 공개키와 피닝 조건, 예비 키 배포.
