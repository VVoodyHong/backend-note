---
category: "네트워크/HTTP와 HTTPS"
tags: ["network", "tls", "https", "암호화", "security"]
aliases: ["TLS 핸드셰이크", "Transport Layer Security", "TLS 1.3"]
updated: 2026-12-20
---

# TLS Handshake 과정

## 핵심 정의
HTTPS로 주문을 조회하기 전에 클라이언트는 접속한 서버의 신원을 확인하고, 양쪽은 통신을 보호할 키를 준비한다. 이 절차가 TLS(Transport Layer Security) 핸드셰이크(handshake)다. 필요하면 서버도 [[#Q. TLS 1.3에서 클라이언트 인증서는 언제 보낼까?|클라이언트 인증서를 검증]]한다.

서버 인증서와 임시 키 교환을 쓰는 TLS 1.3(RFC 9846) 예다. TCP 연결은 이미 열려 있어 DNS 조회와 연결 수립 시간은 제외했다. 서버가 `HelloRetryRequest`로 새 제안을 요구하지 않으면 클라이언트는 첫 `ClientHello`부터 한 번 왕복한 뒤(1-RTT) 첫 HTTP 요청을 보낼 수 있다.

## 동작 원리 / 구조

### TLS 1.3 전체 핸드셰이크 (신규 연결, 1-RTT)

| 그림에서 보는 메시지 | 확인하는 것 |
|---|---|
| `ClientHello` → `ServerHello` | 버전과 보호 알고리즘 조합(암호 스위트)을 정하고 임시 공개키를 평문으로 주고받는다. |
| `Certificate` → `CertificateVerify` | 암호화된 메시지로 서버 신원과 인증서 개인키의 소유를 확인한다. |
| 양쪽의 `Finished` | 그때까지 교환한 핸드셰이크 메시지의 무결성을 확인한다. |

```mermaid
---
config:
  sequence:
    mirrorActors: false
    messageMargin: 18
    noteMargin: 6
    boxMargin: 5
---
sequenceDiagram
    accTitle: TLS 1.3에서 서버 인증 후 첫 HTTP 요청을 보내는 순서
    accDescr: 클라이언트가 버전과 암호 스위트와 키 공유값을 제안하고 서버가 선택 결과를 응답한다. 양쪽은 핸드셰이크 키를 파생한다. 클라이언트는 서버가 보낸 인증서와 서명, Finished를 검증한 뒤 자신의 Finished와 암호화한 HTTP 요청을 보낸다.
    participant C as 클라이언트
    participant S as 서버
    C->>S: ClientHello · 값 제안
    S-->>C: ServerHello · 값 선택
    Note over C,S: 양쪽이 핸드셰이크 키 파생
    S-->>C: EncryptedExtensions, Certificate
    S-->>C: CertificateVerify, Finished
    Note over C: 서버 인증·Finished 검증
    C->>S: Finished
    C->>S: 암호화된 첫 HTTP 요청
```

양쪽은 각자의 임시 개인키와 상대의 공개키로 같은 공유 비밀(shared secret)을 계산한다. 여기서 파생한 대칭키 중 핸드셰이크 키가 `ServerHello` 뒤의 인증서와 `Finished`를 보호한다. HTTP 요청의 경로·헤더·본문은 별도로 파생한 애플리케이션 트래픽 키로 보호한다.

서버는 자신의 `Finished`를 보낸 뒤 클라이언트의 `Finished`를 받기 전에도 애플리케이션 데이터를 보낼 수 있다. 그 시점에는 상대가 핸드셰이크를 끝냈는지 아직 확인하지 못했다. 그림은 클라이언트의 첫 HTTP 요청을 따라간다.

### 암호 스위트, 키 교환 그룹과 인증 서명

TLS 1.3의 암호 스위트(cipher suite)는 레코드의 암호화와 변조 검사를 함께 맡는 AEAD 알고리즘과 키 파생에 쓰는 해시 조합을 정한다. 예를 들어 `TLS_AES_128_GCM_SHA256`은 AES-128-GCM과 SHA-256을 지정한다. 서버 인증서의 키 종류나 임시 키 교환 그룹까지 이 이름으로 정하지는 않는다. 클라이언트는 `supported_groups`·`key_share`로 키 교환을, `signature_algorithms`로 서명 방식의 지원을 별도로 알린다.

TLS 1.3 핸드셰이크가 실패하면 양쪽 암호 스위트 목록뿐 아니라 사용할 수 있는 키 교환 그룹과 인증서·`CertificateVerify` 서명 호환성을 함께 확인한다.

**키 교환 그룹만 바꿔 보기.** 같은 로컬 Go 1.27.5 서버의 `/orders/42`를 두 번 조회했다. 클라이언트가 제안한 키 교환 그룹만 바꿨고 두 연결 모두 TLS 1.3과 같은 RSA 공개키 인증서를 사용했다.

두 연결의 레코드 보호 스위트는 모두 `TLS_AES_128_GCM_SHA256`이었다.

| 협상한 그룹 | 주문 조회 |
|---|---:|
| `X25519` | 200 |
| `X25519MLKEM768` | 200 |

두 번째 그룹은 X25519 키 교환과 ML-KEM-768의 키 캡슐화를 결합한다. 협상한 그룹을 따로 확인해야 스위트 이름이 같아도 두 연결을 구별할 수 있다. Java에서는 JEP 527이 JDK 27의 지원을 설명하고, Oracle JDK 25.0.5에도 해당 그룹이 백포트됐다. 실제 사용 여부는 양쪽 TLS 구현과 협상한 `ServerHello`의 `key_share`를 확인한다.

### 같은 호스트에서 HTTP 버전을 고르는 과정

클라이언트는 SNI(Server Name Indication)로 접속할 호스트 이름을 알리고, ALPN(Application-Layer Protocol Negotiation)으로 사용할 수 있는 애플리케이션 프로토콜을 제시한다. 서버가 여러 프로토콜을 지원하면 제시받은 목록에서 하나를 고른다.

OpenSSL 3.6.3의 로컬 TLS 1.3 서버가 `h2`와 `http/1.1`을 이 순서로 선호하게 설정했다. 서버 인증서와 클라이언트가 확인할 이름 `api.example.test`를 고정하고 새 연결마다 ALPN만 바꿨다.

| 클라이언트의 제안 | TLS 연결과 ALPN 결과 |
|---|---|
| `h2`, `http/1.1` | 성공 · `h2` |
| `http/1.1` | 성공 · `http/1.1` |
| `mqtt` | 실패 · 공통 프로토콜 없음 |
| ALPN 생략 | 성공 · 선택한 프로토콜 없음 |

마지막 두 연결에서 클라이언트는 모두 `No ALPN negotiated`를 출력했다. **서버가 지원하지 않는 값만 보낸 경우**에는 `no_application_protocol` 경고와 함께 연결에 실패했다. ALPN을 생략한 경우에는 TLS 연결이 성립했다. 이 출력 한 줄만으로 HTTP/1.1 선택 여부를 판단할 수 없다.

[[PKI와 인증서 체계#체인 검증 성공과 서버 이름 일치|인증서의 이름 확인]]도 ALPN과 별도다. HTTP/2로 연결했다면 [[HTTP 1.1과 HTTP 2 HTTP 3 비교#서로 다른 호스트 이름이 한 HTTP/2 연결을 쓸 때|연결에 기록된 SNI와 나중에 받은 요청의 이름]]이 달라지는 경우도 있다.

### 다음 연결이 사용할 세션 티켓

세션을 재개하면 새 연결에서 이전 핸드셰이크에 연결된 사전 공유 키(PSK, Pre-Shared Key)를 사용한다. 첫 핸드셰이크가 성공한 시점과 클라이언트가 재개용 티켓을 처리한 시점은 다를 수 있다. Go 1.27.5의 TCP 기반 TLS 1.3에서 같은 호스트로 새 연결을 세 번 만들고 같은 세션 캐시를 사용했다.

| 연결 | 앱에서 읽은 데이터 | 핸드셰이크 결과 | 종료 전 티켓 캐시 |
|---|---|---|---|
| 첫째 | 읽기 없이 종료 | 전체 | 비어 있음 |
| 둘째 | `ready` | 전체 | 저장됨 |
| 셋째 | `ready` | 재개 | 저장됨 |

이 구현은 데이터를 읽는 과정에서 서버의 `NewSessionTicket` 메시지를 처리한다. 캐시에 티켓이 생긴 뒤 새 연결을 만들자 `DidResume`이 `true`였다. 관찰한 값은 재개 여부다. 0-RTT 조기 데이터 전송은 별도 조건을 만족할 때 사용한다.

### 0-RTT 조기 데이터
서버가 티켓에서 조기 데이터를 허용하면 클라이언트는 첫 `ClientHello`에 이어 서버의 답을 받기 전에 암호화한 요청을 보낼 수 있다. 0-RTT는 이 요청을 보내기까지 기다린 왕복 횟수를 뜻한다.

조기 데이터는 재생될 수 있고 순방향 비밀성(forward secrecy)을 제공하지 않는다. 요청이 반복돼도 데이터·권한·자원 사용에 문제가 없는지 확인한 작업에만 허용한다.

### TLS 1.2 대비 차이 요약

Python 3.14.6과 OpenSSL 3.5.7에서 클라이언트와 서버가 메모리 버퍼로 TLS 메시지를 주고받게 했다. 첫 연결에서 티켓을 받은 뒤 세션을 재개했고 조기 데이터는 쓰지 않았다. 표의 **처음 두 행**은 첫 HTTP 요청을 보내기 전 클라이언트가 서버 답을 기다린 횟수다. 나머지 행은 각 버전의 기능을 비교한다.

| 항목 | TLS 1.2 | TLS 1.3 |
|---|---|---|
| 전체 핸드셰이크 | 2 RTT | 1 RTT |
| 세션 재개 | 1 RTT | 1 RTT |
| 키 합의 예 | 정적 RSA 또는 DHE | ECDHE·하이브리드 그룹·PSK |
| 레코드 보호 | CBC·AEAD 등 | AEAD만 허용 |
| 보호 구간 | 후반 일부 | 키 합의 이후 |

TLS 1.3에서는 세션을 재개해도 이 조건에서는 1 RTT를 기다렸다. [[#0-RTT 조기 데이터|서버의 답을 기다리지 않고 보낼 수 있는 요청]]은 따로 정한다. 신규 연결에서는 인증서로 서버를 인증하고 첫 `key_share`를 사용했다. 이 값을 쓸 수 없다면 [[#Q. TLS 1.3에서 첫 `key_share`를 쓸 수 없으면 협상이 실패하는가?|HelloRetryRequest로 추가 왕복하는 조건]]을 확인한다.

재개 시에는 PSK만 쓰거나 (EC)DHE를 결합할 수 있다. PSK만 쓰면 인증서와 DH 교환이 생략될 수 있으며 순방향 비밀성도 달라진다. TLS 1.2의 정적 RSA 키 교환은 순방향 비밀성을 제공하지 않는다. RC4는 RFC 7465에서 금지했다.

## 실무 관점

### 장수명 연결의 키 갱신과 인증서 교체

#### 트래픽 키를 갱신하는 방향

TLS 1.3의 `KeyUpdate`는 기존 애플리케이션 트래픽 비밀에서 다음 세대 키를 도출하도록 알린다. RFC 9846은 키 사용 한도에 도달하기 전에 키를 갱신하거나 연결을 닫도록 요구한다. 이때 인증서를 다시 검증하거나 새로 (EC)DHE 키 교환을 하지는 않는다.

이전 키를 지우면 과거 트래픽을 보호하는 데 도움이 된다. 현재 트래픽 비밀이 노출된 경우에는 갱신 뒤의 키도 위험하다. 노출 원인을 제거한 뒤 새 키 교환으로 연결을 다시 수립한다.

양쪽은 송신과 수신에 서로 다른 키를 쓴다. 클라이언트가 `KeyUpdate`를 보내면 클라이언트의 송신 키와 서버의 수신 키가 바뀐다. 서버가 반대 방향 키도 갱신하려면 서버가 `KeyUpdate`를 보낸다.

OpenSSL 3.6.3의 TLS 1.3 연결에서 클라이언트가 키 갱신을 요청한 뒤 `PING`을 쓰고, 서버가 읽은 뒤 `PONG`을 보냈다. `PONG`까지 읽는 동안 양방향에서 관측한 `KeyUpdate` 수는 다음과 같다.

클라이언트가 보낸 값은 `update_not_requested`(0) 또는 `update_requested`(1)이다.

| 값 | 클라이언트 → 서버 | 서버 → 클라이언트 |
|---|---:|---:|
| 0 | 1회 | 0회 |
| 1 | 1회 | 1회 |

두 실험 모두 `PING`과 `PONG`을 정상적으로 읽었다. 값 `1`을 받은 서버는 다음 애플리케이션 데이터를 보내기 전에 자신의 `KeyUpdate`를 먼저 보낸다. 값 `0`이면 그 메시지에 답해서 키를 갱신할 의무가 없다.

#### 인증서를 바꾼 뒤 새 연결과 기존 연결

Node.js 26.5.0의 TLS 1.3 서버에서 인증서 01로 첫 연결을 열어 티켓을 받았다. 같은 테스트 CA가 발급한 인증서 02를 `setSecureContext()`로 적용하면서 티켓을 검증하는 키는 명시적으로 유지했다. 이후 그 키까지 `setTicketKeys()`로 바꿨다.

| 클라이언트가 보낸 요청 | TLS 1.3에서 관측한 결과 |
| --- | --- |
| 인증서 교체 뒤, 이전 티켓으로 새 연결 | 재개 성공 · 새 인증서 일련번호 없음 |
| 인증서 교체 뒤, 티켓 없이 새 연결 | 전체 핸드셰이크 · 인증서 02 확인 |
| 티켓 키도 교체하고 이전 티켓으로 새 연결 | 재개하지 않고 전체 핸드셰이크 · 인증서 02 확인 |
| 두 교체가 끝난 뒤, 첫 연결로 다시 요청 | 계속 응답 · 첫 연결이 확인한 인증서 01 |

클라이언트에서 `isSessionReused()`와 `getPeerCertificate()`를 확인했다. 모든 행에서 애플리케이션 응답이 왔지만, 재개한 연결은 새 인증서를 확인하지 않았다. 인증서 배포를 검증할 때는 전체 핸드셰이크에서 일련번호를 본다. 기존 연결까지 새 인증 절차를 밟아야 하면 드레이닝과 재연결 시점도 정한다.

### 핸드셰이크가 실패한 구간 찾기

- Spring Boot의 내장 Tomcat이 직접 TLS를 처리하는지, 프록시에서 연결을 끝내는지 확인한다. 프록시가 백엔드로 HTTPS 요청을 보내면 새 TLS 연결에서 [[mTLS와 상호 인증#프록시가 TLS를 종단하면 백엔드는 누구를 확인할까?|검증하는 상대가 달라진다]].
- JVM에서 외부 API를 호출할 때는 실제 JDK와 `SSLContext`, HTTP 클라이언트에 설정한 TLS 버전과 상대의 지원 범위를 대조한다.
- 일부 클라이언트에서만 체인 검증이 실패하면 중간 인증서 캐시가 비어 있는 클라이언트로 확인한다. 서버가 리프와 필요한 중간 인증서를 함께 보내지 않으면 캐시나 인증기관 정보 접근(Authority Information Access, AIA)으로 체인을 완성할 수 있는 환경에서만 성공할 수 있다.
  - OpenJDK 25.0.2와 27.0.1.1의 기본 PKIX에서는 AIA `caIssuers` 조회가 꺼져 있다. 켜더라도 `com.sun.security.allowedAIALocations`가 허용한 위치만 조회한다.
- 한 서버만 다른 애플리케이션 프로토콜을 지원하면 [[#같은 호스트에서 HTTP 버전을 고르는 과정|ALPN 협상 실패]]가 발생할 수 있다. 인증서 갱신을 확인하려면 티켓을 이용한 재개와 전체 핸드셰이크를 구별한다.

### TCP가 닫히면 TLS 데이터도 끝난 것일까?

TLS 1.3에서 송신자는 `close_notify`로 더 보낼 메시지가 없음을 알린다. 이 알림보다 먼저 TCP 연결이 닫히면 수신자는 상대가 보낸 데이터가 모두 도착했는지 TLS 종료만으로 확인할 수 없다.

Python 3.14.6과 OpenSSL 3.5.7에서 같은 TLS 1.3 서버로부터 `AB` 두 바이트를 읽었다. 서버는 그다음 TLS 종료 알림을 보내거나 TCP 소켓을 바로 닫았다. Python의 다음 `recv()` 결과를 비교했다.

마지막 열은 Python의 `suppress_ragged_eofs=False` 설정이다.

| 서버 쪽 종료 | 기본값 | 오류 노출 |
|---|---|---|
| `close_notify` 전송 | `b''` | `b''` |
| 알림 없이 TCP 종료 | `b''` | `SSLEOFError` |

HTTP/1.1은 TLS 종료와 별개로 메시지 경계를 확인한다. RFC 9112 §9.8은 TLS 종료 알림이 없어도 `Content-Length`만큼 받았거나 청크 형식의 끝까지 받았다면 응답을 완료한 것으로 취급하길 권고한다. 본문 길이를 연결 종료로만 구분하는 HTTPS 응답에는 유효한 TLS 종료 알림이 필요하다.

**TLS 종료 알림을 받아도 HTTP 응답은 미완성일 수 있다.** Go 1.27.5의 `net/http`로 TLS 1.3 위에서 HTTP/1.1 응답 `200`과 본문 `AB`를 받았다. 서버는 `Transfer-Encoding: chunked`를 썼고 세 경우 모두 `close_notify`를 보냈다. `\r\n`은 한 줄의 끝이다.

| `AB` 청크 뒤에 보낸 바이트 | `io.ReadAll` 결과 |
|---|---|
| `0\r\n` | `AB`와 오류 |
| `0\r\n\r\n` | `AB`, 오류 없음 |
| `0\r\nX-Result: ok\r\n\r\n` | `AB`, 오류 없음. 트레일러 수신 |

`0\r\n`은 마지막 청크다. 그 뒤에 `X-Result: ok` 같은 추가 필드인 트레일러(trailer)를 둘 수 있다. 필드가 없어도 이 구간을 끝내는 빈 줄이 필요하다. 첫 행에서 Go는 `unexpected EOF reading trailer`를 반환했다. 본문 바이트 수가 맞아도 읽기 오류까지 확인한다.

## 심화 Q&A

### Q. TLS 1.3에서 첫 `key_share`를 쓸 수 없으면 협상이 실패하는가?
인증서 기반 (EC)DHE에서는 다른 공통 그룹이 있으면 서버가 새 키 공유값을 요청할 수 있다. 공통 그룹이 없으면 실패한다. 클라이언트가 `x25519`와 `secp256r1`을 지원하고 첫 `key_share`에는 `x25519`만 보냈다고 하자.

| 서버가 허용한 그룹 | 다음 메시지 |
|---|---|
| `x25519` | 첫 `key_share`를 사용해 `ServerHello` 전송 |
| `secp256r1` | `HelloRetryRequest`로 `secp256r1` 요청. 클라이언트가 새 키 공유값을 보내면서 한 번 더 왕복 |
| `secp384r1` | 공통 그룹이 없어 핸드셰이크 실패 |

재접속 중에도 `HelloRetryRequest`를 받으면 두 번째 ClientHello에서 `early_data`를 제거해야 한다. 처음 보낸 0-RTT 요청의 처리 여부는 따로 확인한다.

### Q. TLS 1.3의 순방향 비밀성에 예외가 있을까?
TLS 1.3의 인증서 기반 (EC)DHE와 PSK에 (EC)DHE를 결합한 재개는 임시 키 교환으로 순방향 비밀성을 제공한다. PSK-only 재개와 0-RTT 조기 데이터에는 같은 보장이 없다.

인증서 기반 (EC)DHE에서 임시 타원곡선 또는 유한체 DH 키를 쓰면 장기 인증 키가 유출돼도 과거 트래픽이 보호된다. TLS 1.2의 RSA 키 교환에서는 서버의 장기 개인키가 유출되면 과거에 기록된 세션도 위험해진다.

### Q. 서버는 0-RTT 요청의 재생에 어떻게 대비할까?
서버는 요청의 재생·재순서화가 데이터·권한·자원 사용에 미치는 영향을 확인해 재생 안전한 작업만 허용한다. 티켓 재사용 제한과 anti-replay 저장소를 적용할 때는 여러 서버·리전에서의 중복 수락 범위도 고려한다. 중복 실행의 안전성을 입증하지 못하면 0-RTT를 비활성화한다.

게이트웨이가 원본 서버의 `Early-Data`와 425 지원 여부를 모른다고 하자. RFC 8470은 클라이언트와의 핸드셰이크가 끝날 때까지 전달을 미루거나 425로 거부하길 권고한다. [[HTTP 메서드와 상태 코드#425 Too Early와 TLS 조기 데이터|앞선 구간의 조기 데이터를 표시하는 헤더와 재시도 규칙]]도 확인한다.

### Q. ECH로 SNI를 보호해도 어떤 정보가 보이는가?
ECH(Encrypted Client Hello, RFC 9849)를 써도 외부 ClientHello와 접속 대상 IP는 관찰할 수 있다. ECH는 실제 SNI가 담긴 내부 ClientHello를 서비스의 ECH 공개키로 보호한다. 클라이언트는 접속 전에 공개키와 ECH 설정을 받아야 한다. 대표적인 배포 경로는 DNS의 HTTPS·SVCB 레코드다.

### Q. TLS를 어디서 종단하느냐에 따라 인증서 관리는 어떻게 달라지는가?
로드밸런서가 TLS를 종단하면 공개 인증서와 협상 정책을 그곳에서 관리한다. 백엔드까지의 HTTP 구간은 평문이다. 이 구간을 TLS로 보호하고 백엔드에서 프록시까지 인증해도 [[mTLS와 상호 인증#프록시가 TLS를 종단하면 백엔드는 누구를 확인할까?|백엔드가 확인한 인증서]]는 프록시의 것이다.

클라이언트와의 TLS 연결을 그대로 전달하면 애플리케이션이 직접 클라이언트 인증서를 요청하고 검증할 수 있다. 그 대신 각 인스턴스에서 서버 인증서 교체와 TLS 정책을 관리해야 한다. 앞단에서 HTTP 경로별로 분기해야 하는지도 함께 본다.

### Q. TLS 1.3에서 클라이언트 인증서는 언제 보낼까?
서버가 전체 핸드셰이크 중 `CertificateRequest`로 인증서를 요청했다고 하자. 적합한 인증서가 있는 클라이언트는 자기 `Finished` 전에 인증서와 개인키 소유를 증명하는 서명을 보낸다. 두 방향의 메시지와 인증서가 없는 경우는 [[mTLS와 상호 인증#mTLS 핸드셰이크 흐름 (TLS 1.3 인증서 기반 전체 핸드셰이크)|mTLS의 인증서 교환 흐름]]에서 확인한다.

## 관련 개념
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [HTTP 메서드와 상태 코드](HTTP%20메서드와%20상태%20코드.md)

## 참고 자료

### 핸드셰이크와 프로토콜 협상

- [RFC 9846: TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846.html) — 2026년 7월 RFC 8446을 대체했다. §4.2–4.5는 협상·인증, §4.7.1·§4.7.3은 세션 티켓·키 갱신, §5.5와 §7–8은 키 사용 한도·키 파생·0-RTT를 다룬다.
- [RFC 10024: TLS 1.3 하이브리드 키 교환](https://www.rfc-editor.org/rfc/rfc10024.html) · [JEP 527](https://openjdk.org/jeps/527) · [Oracle JDK 25.0.5 릴리스 노트](https://www.oracle.com/java/technologies/javase/25all-relnotes.html#JDK-8314323) — X25519MLKEM768의 협상 및 JSSE 지원.
- [RFC 7301 §3.2](https://www.rfc-editor.org/rfc/rfc7301.html#section-3.2) — 클라이언트의 ALPN 제안과 서버의 프로토콜 선택.
- [OpenSSL 3.6 s_server](https://docs.openssl.org/3.6/man1/openssl-s_server/) — `-alpn`으로 지정하는 서버의 프로토콜 선호 순서.
- [기존 TLS 1.2 핸드셰이크 명세 §7.3](https://www.rfc-editor.org/rfc/rfc5246.html#section-7.3) · [RFC 9846 부록 D](https://www.rfc-editor.org/rfc/rfc9846.html#appendix-D) — 전체·축약 핸드셰이크 흐름과 TLS 1.2에 적용되는 새 요구사항.
- [RFC 7465: Prohibiting RC4 Cipher Suites](https://www.rfc-editor.org/rfc/rfc7465.html) — TLS의 RC4 암호 스위트 금지.

### 세션 재사용과 키 갱신

- [Go 1.27.5 TLS 클라이언트](https://github.com/golang/go/blob/go1.27.5/src/crypto/tls/handshake_client_tls13.go#L834-L888) — `handleNewSessionTicket`에서 TLS 1.3 세션 티켓을 캐시에 저장하는 조건.
- [Python 3.14 SSLContext.wrap_bio](https://docs.python.org/3.14/library/ssl.html#ssl.SSLContext.wrap_bio) — 전송 소켓과 분리해 TLS 메시지를 교환하고 세션을 재사용하는 인터페이스.
- [RFC 8470: Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470.html) — HTTP 조기 데이터의 재생 위험과 425 응답 뒤에 요청을 다시 보낼 때의 조건.
- [RFC 9846 §4.7.3](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.7.3) · [OpenSSL 3.6 `SSL_key_update`](https://docs.openssl.org/3.6/man3/SSL_key_update/) — 방향별 트래픽 키 갱신, 상대 키 갱신 요청과 송신 시점.
- [Node.js 26.5.0 TLS 서버](https://nodejs.org/download/release/v26.5.0/docs/api/tls.html#serversetsecurecontextoptions) · [티켓 키 교체](https://nodejs.org/download/release/v26.5.0/docs/api/tls.html#serversetticketkeyskeys) — 새 연결에 적용되는 서버 인증서와 티켓 키.

### 인증서와 연결 종료

- [Java PKI Programmer's Guide](https://docs.oracle.com/en/java/javase/25/security/java-pki-programmers-guide.html#GUID-EB250086-0AC1-4D60-AE2A-FC7461374746__GUID-60E7054D-3704-4401-ABBF-852929BBFE59) — Java 25의 AIA `caIssuers` 기본값과 URI 허용 필터.
- [RFC 9846 §6.1](https://www.rfc-editor.org/rfc/rfc9846.html#section-6.1) · [RFC 9112 §9.8](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.8) — TLS 종료 알림과 HTTPS의 메시지 완료 조건.
- [RFC 9112 §7.1](https://www.rfc-editor.org/rfc/rfc9112.html#section-7.1) · [Go 1.27.5 응답 처리](https://raw.githubusercontent.com/golang/go/go1.27.5/src/net/http/transfer.go) — 마지막 청크 뒤의 트레일러와 빈 줄, `readTrailer`의 종료 오류.
- [Python 3.14 `SSLContext.wrap_socket`](https://docs.python.org/3.14/library/ssl.html#ssl.SSLContext.wrap_socket) — 예상하지 못한 EOF를 호출자에게 보여 주는 옵션.
- [RFC 9849: TLS Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html) · [RFC 9848: DNS 서비스 바인딩과 ECH](https://www.rfc-editor.org/rfc/rfc9848.html) — 내부·외부 ClientHello와 접속 전 ECH 설정 전달.
