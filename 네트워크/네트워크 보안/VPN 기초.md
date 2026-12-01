---
category: "네트워크/네트워크 보안"
tags: ["network", "vpn", "ipsec", "wireguard", "네트워크-보안"]
updated: 2026-12-01
---

# VPN 기초

## 핵심 정의
암호화 VPN(Virtual Private Network, 가상 사설망)은 공용 네트워크 위의 터널(tunnel)로 사용자와 사내망, 또는 데이터센터와 클라우드 네트워크를 연결한다. 아래 IP 터널 예에서는 송신 쪽에서 원본 패킷을 캡슐화(encapsulation)하고 암호화한다. 수신 게이트웨이는 복호화해 내부 목적지로 보낸다.

터널 밖의 네트워크 장비는 바깥 헤더를 보고 게이트웨이로 전달한다. 원본 목적지와 패킷 내용은 암호화된 안쪽에 있다. 아래 도식에서 인터넷 구간에 보이는 주소와 내부망에서 쓰는 주소를 구분한다.

## 동작 원리 / 구조

### 터널링의 기본 개념: 캡슐화

사이트 간 IP 터널을 지나는 같은 패킷을 위치별로 보면 목적지가 다르다.

```text
출발망 · 원본 패킷
  [내부 호스트 A → 내부 서버 B] + 업무 데이터

공용망 · 터널을 지나는 패킷
  바깥 헤더 [VPN 게이트웨이 A → VPN 게이트웨이 B]
  암호문
    [내부 호스트 A → 내부 서버 B] + 업무 데이터

도착망 · 터널 끝에서 복호화
  원본 패킷을 내부 서버 B로 전달
```

도착망의 서버 B가 받는 패킷에는 내부 호스트 A가 출발지로 남는다. 이 예는 터널 양쪽에서 주소 변환(NAT)을 하지 않는 구성이다.

### 주요 VPN 방식 비교

안쪽에는 사내 서버로 가는 패킷이 있고, 바깥에는 두 VPN 피어 사이의 전송이 있다. 터널 안에 TCP가 보인다는 것만으로 바깥도 TCP라고 판단할 수 없다.

| 방식 | 피어 사이에서 보이는 전송 | 키와 데이터의 처리 |
|---|---|---|
| IPsec ESP 터널 | 보통 ESP, NAT 통과 시 UDP로 캡슐화 가능 | IKEv2가 보안 연결을 협상하고 ESP가 원본 IP 패킷을 보호 |
| OpenVPN의 IP 터널 | 설정에 따라 UDP 또는 TCP | TLS 제어 채널에서 키를 협상하고 별도 데이터 채널에서 패킷을 보호 |
| WireGuard | UDP | Noise 기반 핸드셰이크와 정해진 암호 조합으로 IP 패킷을 보호 |

예를 들어 사내 HTTPS 호출을 WireGuard 터널로 보내면, 단말의 터널 인터페이스에서는 내부 목적지로 가는 TCP 443 트래픽이 보인다. 물리 인터페이스에서는 VPN 피어로 향하는 UDP 패킷이 보인다. TCP 443인 OpenVPN 구성도 가능하지만 포트를 공유하는 HTTPS와는 프로토콜이 다르며, 내부 TCP와 외부 TCP가 각각 재전송할 때 지연이 겹칠 수 있다.

### 배치 패턴

```mermaid
graph TD
    accTitle: 거점 간 VPN과 원격 단말 VPN의 터널 끝점
    accDescr: 거점 간 터널은 사내 데이터센터와 클라우드 쪽 게이트웨이를 연결한다. 원격 접속 터널은 재택 단말에서 게이트웨이까지 열리고, 내부 자원 접근은 그 뒤 정책에 따른다.
    subgraph S["거점 간 VPN"]
    DC[사내 데이터센터] <-->|IPsec 터널| VPC[클라우드 VPC]
    end
    subgraph R["원격 접속 VPN"]
    User[재택 단말] <-->|"WireGuard 또는<br/>OpenVPN"| GW[VPN 게이트웨이]
    GW --> Internal[내부망]
    end
```

- **Site-to-Site VPN**: 두 네트워크(예: 사내 데이터센터와 AWS VPC) 전체를 연결. AWS Site-to-Site VPN, GCP Cloud VPN 등 클라우드 제공사가 관리형으로 제공하며 대부분 IPsec 기반이다.
- **Remote Access VPN**: 개별 사용자의 단말이 원격으로 내부망에 접속. 재택/원격 근무 환경에서 사내 리소스(내부 API, DB 등)에 접근할 때 쓰인다.

VPN이라는 이름 자체가 암호화를 보장하지는 않는다(예: 일부 사업자 사설망 서비스). 여기서는 IPsec ESP 터널·OpenVPN·WireGuard를 가정한다. 터널의 외부 IP와 트래픽 크기·타이밍은 관찰 가능하며, VPN 종료 지점 이후의 보호에는 TLS와 애플리케이션 인가가 필요하다.

## 실무 관점
- **거점 연결.** 데이터센터와 VPC를 연결할 때 인터넷 VPN은 기존 회선을 쓸 수 있다. 여러 거점을 한 게이트웨이에 모으면 해당 게이트웨이 장애의 영향 범위와 백업 경로도 함께 확인한다.
- **원격 접속.** VPN 게이트웨이는 외부에서 접속하는 장비다. 패치와 MFA를 적용하고 접속한 계정이 사용할 수 있는 내부 서비스도 제한한다. WireGuard를 쓰는 경우 피어 공개키와 직원 계정의 등록·회수 절차를 연결한다.
- **작은 요청만 성공할 때.** 터널 바깥의 경로 MTU에는 캡슐화 헤더까지 들어가야 한다. 원래 IP 패킷이 1,500바이트이고 바깥 경로 MTU도 1,500바이트라면 헤더가 더해진 패킷은 한 번에 지나갈 수 없다. 터널 MTU와 경로 MTU 탐색에 필요한 ICMP 전달을 확인한다. TCP MSS 조정의 효과는 TCP 연결에 한정된다.

### WireGuard AllowedIPs와 방화벽을 구분한다

`AllowedIPs`는 송신할 때 **목적지 IP로 피어(peer)를 선택**하고, 수신할 때는 인증·복호화한 패킷의 **출발지 IP가 해당 피어에 허용됐는지 검사**한다. 서버에서 클라이언트 피어에 `10.0.0.2/32`를 지정했다고 해서 그 클라이언트가 `10.0.0.2`라는 목적지에만 접근하도록 제한한 것은 아니다. 내부 서비스의 목적지·포트 제한은 터널 인터페이스의 방화벽과 애플리케이션 인가로 따로 적용한다.

클라이언트의 서버 피어에 `0.0.0.0/0`을 두면 해당 피어에서 온 임의의 IPv4 출발지를 허용하는 의미도 갖는다. OS가 패킷을 터널 인터페이스로 보내는 라우트, WireGuard가 그 안에서 피어를 고르는 설정, 게이트웨이의 전달·방화벽 정책을 나눠 확인해야 한다. 연결 성립만으로 스플릿 터널이나 내부 접근 범위가 의도대로 제한됐다고 판단하지 않는다.

## 심화 Q&A

### Q. VPN과 mTLS는 둘 다 암호화 터널을 제공하는데, 어떤 기준으로 선택하는가?
VPN은 두 지점 사이의 패킷을 터널로 운반한다. 사이트 간 연결처럼 여러 서비스의 네트워크 경로를 함께 제공할 때 적합하다.

mTLS는 통신 상대의 신원을 확인해 서비스별 접근 정책에 사용한다. VPN 안의 연결에도 적용할 수 있다. 전체 핸드셰이크와 PSK 재개에서 신원이 어떻게 확인되는지는 [[mTLS와 상호 인증#새 TCP 연결도 인증서의 새 검증을 보장하지 않는다]]를 참고한다.

### Q. WireGuard가 암호 스위트를 협상하지 않고 고정하는 설계는 어떤 장단점이 있는가?
TLS처럼 다양한 암호 스위트를 협상하면 구현 실수나 레거시 호환성 요구로 약한 알고리즘이 허용될 위험이 있다. WireGuard는 키 교환의 Curve25519와 데이터 보호의 ChaCha20-Poly1305처럼 역할별 알고리즘 조합을 프로토콜에서 정한다. 연결할 때 상대와 암호 조합을 고르는 분기가 없다. 조합을 바꾸려면 구현과 프로토콜을 갱신해 해당 피어에 배포해야 한다. 알고리즘 협상을 통한 현장 선택의 유연성은 줄어든다.

### Q. Site-to-Site VPN 대신 클라우드 전용선(Direct Connect 등)을 선택해야 하는 경우는 언제인가?
인터넷 혼잡에 따른 지연 변동을 줄이거나 사설 경로로 지속적인 대용량 전송을 해야 한다면 전용선을 검토한다. **어느 회선을 쓰는지와 어디까지 암호화하는지는 별개의 결정이다.** AWS Direct Connect는 기본적으로 전송 중 암호화를 제공하지 않는다. 지원 회선의 MACsec은 고객 장비와 Direct Connect 위치 사이를 보호하고, 전용선 위에 Site-to-Site VPN을 구성하면 IPsec 터널의 두 끝점 사이를 보호한다.

### Q. Remote Access VPN에서 풀 터널링(full tunneling)과 스플릿 터널링(split tunneling)의 트레이드오프는 무엇인가?
풀 터널은 일반 인터넷 목적지의 기본 경로까지 VPN으로 보내 중앙 게이트웨이에서 정책을 적용한다. 스플릿 터널은 지정한 사내 경로만 VPN으로 보내므로 화상 회의 같은 외부 트래픽이 게이트웨이 대역폭을 쓰지 않는다. 대신 그 트래픽에 적용할 정책은 단말이나 해당 서비스에서 집행해야 한다.

Windows 11 스플릿 터널에서 사내 대역 `10.40.0.0/16`만 VPN 경로로 등록했다고 하자. 아래는 다른 예외 경로가 없는 IPv4 단말의 예다.

```text
정산 API  10.40.8.20   → 사내 /16 경로 → VPN
외부 웹   203.0.113.8  → 기본 경로     → 로컬 회선
```

정산 API의 IP로는 연결되는데 `pay.corp.example` 이름만 풀리지 않는다면, 먼저 그 이름을 어느 DNS 서버에 질의했는지 본다. Windows DNS 클라이언트의 이름 확인 정책(NRPT)과 목적지 IP의 라우팅은 서로 다른 설정이다.

### Q. VPN 게이트웨이가 침해당했을 때 피해 범위가 큰 이유는 무엇이고 어떻게 완화하는가?
VPN 로그인으로 확인한 것은 사용자가 게이트웨이에 연결할 자격이다. 예를 들어 회계 담당자가 내부 정산 앱에 접속해야 한다면, VPN 계정에는 MFA를 적용하고 접속 뒤에는 정산 앱에 필요한 주소·포트만 허용한다. 정산 앱의 사용자별 조회 권한도 별도로 검사한다. 자원 단위 접근을 중개하는 ZTNA 역시 이 경계를 구현하는 한 방법이다. [[NAT와 방화벽 기초]]

### Q. IPsec의 IKE 키 교환 단계가 실패하거나 느려지는 원인은 실무에서 주로 무엇인가?
IKE 협상 자체가 실패하면 먼저 양쪽 게이트웨이의 암호 스위트와 DH 그룹 제안이 맞는지 확인한다. 서로 호환되는 조합이 없으면 협상이 실패하며, 반복 시도 끝에 타임아웃으로 나타날 수 있다. 구축 단계에서 IKE SA와 CHILD SA의 설정을 각각 대조한다. IKEv1에서는 Phase 1·2라는 명칭을 쓴다.

IKE가 성립했는데 ESP 데이터가 오가지 않는다면 NAT-T 협상과 UDP 4500 경로를 확인한다. 두 게이트웨이 사이에서 키 교환이 끝났어도 데이터 통신은 실패할 수 있다.

## 관련 개념
- [NAT와 방화벽 기초](../네트워크%20운영/NAT와%20방화벽%20기초.md)
- [mTLS와 상호 인증](mTLS와%20상호%20인증.md)
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)
- [3-way handshake와 4-way handshake](../네트워크%20기초/3-way%20handshake와%204-way%20handshake.md)

## 참고 자료

- [Windows VPN Routing](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-routing) · [VPN Name Resolution](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-name-resolution) — Windows 10·11의 터널 경로 선택과 DNS 이름별 정책.
- [AWS Direct Connect 전송 암호화](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html) — 기본 암호화 여부와 MACsec·IPsec의 보호 구간.
- [RFC 4459](https://www.rfc-editor.org/rfc/rfc4459.html) — 캡슐화에 따른 경로 MTU와 단편화.
- [RFC 7296: IKEv2](https://www.rfc-editor.org/rfc/rfc7296.html) — IKE_SA_INIT·IKE_AUTH·NAT-T.
- [WireGuard Protocol & Cryptography](https://www.wireguard.com/protocol/) — Noise·고정 알고리즘 구성.
- [OpenVPN 2.6 Manual](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual.html) — control/data channel·UDP/TCP transport.
- [WireGuard Cryptokey Routing](https://www.wireguard.com/#cryptokey-routing) — AllowedIPs의 송신 목적지 선택과 수신 출발지 검사.
- [RFC 8446 §2.2·§4.3.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-2.2) — TLS 1.3 세션 재개와 PSK 핸드셰이크의 클라이언트 인증서 요청 범위.
