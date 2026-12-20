---
category: "네트워크/네트워크 보안"
tags: ["network", "vpn", "ipsec", "wireguard", "네트워크-보안"]
aliases: ["Virtual Private Network", "가상 사설망"]
updated: 2026-12-20
---

# VPN 기초

## 핵심 정의
암호화 VPN(Virtual Private Network, 가상 사설망)은 공용망에 통신을 보호하는 경로인 터널(tunnel)을 만든다. 사용자와 사내망을 잇거나 데이터센터를 가상 사설 클라우드(Virtual Private Cloud, VPC)에 연결할 때 쓴다. [[#Q. 재택 근무자의 외부 웹 요청도 사내 VPN을 거치는가?|재택근무 중 외부 웹 요청까지 터널을 지나는지]]는 단말의 라우팅 설정에 달렸다.

아래의 거점 간 IP 터널에서는 송신 게이트웨이가 원본 패킷을 암호화해 새 패킷 안에 넣는다. 공용망 장비는 바깥 주소를 보고 전달하고, 수신 게이트웨이가 복호화한 뒤 원래 목적지로 보낸다.

## 동작 원리 / 구조

### 터널링의 기본 개념: 캡슐화

거점 A의 호스트가 거점 B의 서버로 보낸 패킷을 따라가 보자. 보내는 쪽 `GW-A`가 원본을 감싸는 캡슐화(encapsulation)를 맡고, 받는 쪽 `GW-B`가 원본을 꺼낸다. 이 예에서는 내부 주소를 변환하는 NAT를 쓰지 않는다.

```text
출발망 · 원본 IP 패킷
  [호스트 A → 서버 B] + 데이터

공용망 · 터널 패킷
  바깥 헤더 [GW-A → GW-B]
  암호문    [원본 IP 패킷]

도착망 · GW-B가 복호화
  [호스트 A → 서버 B] + 데이터
```

공용망에서 보이는 목적지는 `GW-B`다. 서버 B가 받은 패킷에는 원래 출발지인 호스트 A의 주소가 남는다.

### 주요 VPN 방식 비교

안쪽에는 사내 서버로 가는 패킷이 있고, 바깥에는 두 VPN 피어 사이의 전송이 있다. 터널 안에 TCP가 보인다는 것만으로 바깥도 TCP라고 판단할 수 없다.

| 방식 | 피어 간 전송 | 키 협상과 패킷 보호 |
|---|---|---|
| IPsec ESP 터널 | 보통 ESP, NAT 통과 시 UDP로 캡슐화 가능 | IKEv2가 보안 연결을 협상하고 ESP가 원본 IP 패킷을 보호 |
| OpenVPN의 IP 터널 | 설정에 따라 UDP 또는 TCP | TLS 제어 채널로 키 협상, 별도 데이터 채널로 패킷 보호 |
| WireGuard | UDP | Noise 기반 핸드셰이크와 정해진 암호 조합으로 IP 패킷을 보호 |

단말이 WireGuard 터널을 거쳐 사내 HTTPS 서버에 접속한다. 터널 인터페이스에는 사내 서버로 가는 TCP 443 트래픽이, 물리 인터페이스에는 VPN 피어로 가는 UDP 패킷이 보인다.

OpenVPN은 TCP 443으로도 구성할 수 있다. 포트가 같아도 HTTPS와는 다른 프로토콜이다. 안팎의 TCP가 각각 재전송하면 지연이 겹칠 수 있다.

### 배치 패턴

```mermaid
graph TD
    accTitle: 거점 간 VPN과 원격 단말 VPN의 터널 끝점
    accDescr: 거점 간 IPsec 터널은 사내 게이트웨이와 클라우드 게이트웨이 사이에서 끝나며 각 게이트웨이는 연결된 네트워크로 패킷을 전달한다. 원격 접속 터널은 재택 단말에서 게이트웨이까지 열리고, 내부 자원 접근은 그 뒤 정책에 따른다.
    subgraph S["거점 간 VPN"]
    DC["사내망"] <--> CG["사내<br/>게이트웨이"]
    CG <-->|IPsec 터널| VG["클라우드<br/>게이트웨이"]
    VG <--> VPC["VPC"]
    end
    subgraph R["원격 접속 VPN"]
    User[재택 단말] <-->|VPN 터널| GW[게이트웨이]
    GW --> Internal[내부망]
    end
```

거점 간 VPN(Site-to-Site VPN)에서는 사내 게이트웨이와 클라우드 게이트웨이가 터널의 양 끝이다. 터널을 통해 연결할 사내망과 VPC의 주소 범위를 정한다. 원격 접속 VPN(Remote Access VPN)에서는 재택 단말이 한쪽 끝이다. 단말은 사내 API나 DB로 가는 패킷을 게이트웨이로 보낼 수 있다.

VPN이라는 이름 자체가 암호화를 보장하지는 않는다(예: 일부 사업자 사설망 서비스). 여기서는 IPsec ESP 터널·OpenVPN·WireGuard를 가정한다. 터널의 외부 IP와 트래픽 크기·타이밍은 관찰 가능하며, VPN 종료 지점 이후의 보호에는 TLS와 애플리케이션 인가가 필요하다.

## 실무 관점
- **거점 연결.** 데이터센터와 VPC를 연결할 때 인터넷 VPN은 기존 회선을 쓸 수 있다. 여러 거점을 한 게이트웨이에 모으면 해당 게이트웨이 장애의 영향 범위와 백업 경로도 함께 확인한다.
- **원격 접속.** VPN 게이트웨이는 외부에서 접속하는 장비다. 패치와 다중 인증(MFA)을 적용하고 접속한 계정이 사용할 수 있는 내부 서비스도 제한한다. WireGuard를 쓰는 경우 피어 공개키와 직원 계정의 등록·회수 절차를 연결한다.
- **작은 요청만 성공할 때.** 바깥 경로에서 조각내지 않고 보낼 수 있는 최대 패킷 크기(경로 MTU)에는 터널 헤더까지 들어가야 한다. [[#큰 요청에서만 멈출 때 터널 MTU 계산|같은 경로에서 통과하는 패킷과 넘치는 패킷]]을 비교해 본다.

### 큰 요청에서만 멈출 때 터널 MTU 계산

Linux v6.18 WireGuard에서 **바깥 IPv6 경로 MTU가 1,500바이트**이고 확장 헤더는 없다고 하자. 데이터 패킷 하나에는 IPv6 헤더 40바이트, UDP 헤더 8바이트, WireGuard 헤더 16바이트와 인증 태그 16바이트가 붙는다. 고정으로 늘어나는 길이는 80바이트다.

이 구현은 안쪽 IP 패킷의 길이를 16바이트 배수로 맞추기 위해 패딩을 넣되, 그 패킷에 적용되는 터널 MTU까지만 채운다. **바깥 길이 = 안쪽 길이 + 패딩 + 80**으로 계산한 결과다. 표의 단위는 바이트다.

| 터널 MTU | 안쪽 길이 | 패딩 | 바깥 길이 |
|---:|---:|---:|---:|
| 1,420 | 1,420 | 0 | 1,500 |
| 1,440 | 1,420 | 4 | 1,504 |
| 1,440 | 1,440 | 0 | 1,520 |

첫 두 행에서 안쪽 길이는 같다. 1,420을 16의 배수로 올리면 1,424다. 첫 행은 터널 MTU에 이미 닿아 패딩이 없지만, 둘째 행은 4바이트가 더 붙으면서 바깥 경로 MTU를 넘는다. Ethernet 프레임까지 감싸는 [[OSI 7계층과 TCP-IP 4계층#Q. VXLAN을 쓰면 MTU가 얼마나 줄어들까?|VXLAN의 바이트 계산]]과도 비교할 수 있다.

작은 요청만 통과하면 터널 인터페이스 MTU, 피어까지의 경로 MTU, ICMPv6 Packet Too Big 통지의 전달 여부를 확인한다. TCP 한 세그먼트에 넣을 데이터의 최대 크기(MSS)를 조정해도 UDP 데이터그램의 크기는 그대로다.

### WireGuard AllowedIPs와 방화벽을 구분한다

WireGuard의 `AllowedIPs`는 송신할 때 **목적지 IP로 피어를 선택**하고, 수신할 때 **복호화한 패킷의 출발지 IP와 인증된 피어가 맞는지** 검사한다.

재택 단말 `10.0.0.2`가 정산 API `10.40.8.20`을 호출한다. 단말에서는 게이트웨이 피어에 `10.40.0.0/16`을, 게이트웨이에서는 이 단말 피어에 `10.0.0.2/32`를 설정했다. 주소 변환 없이 요청과 응답이 터널을 지나도록 경로를 구성했다.

| 터널에서의 방향 | 피어 선택 · 목적지 | 수신 검사 · 출발지 |
|---|---|---|
| 요청 · 단말 → 게이트웨이 | `10.40.8.20` | `10.0.0.2` |
| 응답 · 게이트웨이 → 단말 | `10.0.0.2` | `10.40.8.20` |

게이트웨이의 `/32`는 요청을 보낸 단말과 응답을 받을 단말을 가리킨다. 단말이 **어떤 서버와 포트에 접근할 수 있는지**는 게이트웨이의 방화벽과 서비스의 인가 정책으로 따로 제한한다.

**두 피어의 주소 범위가 겹치면 어느 쪽을 선택할까?** 단말에서 피어 A에 `10.40.0.0/16`, B에 `10.40.8.0/24`를 등록했다. wireguard-go `b3bc704ef0ee`의 `AllowedIPs`에 두 주소를 조회했다. 등록 순서를 바꿔도 결과는 같았다.

```text
10.40.8.20 → /16과 /24에 포함 → B
10.40.9.20 → /16에만 포함     → A
```

두 범위에 모두 들어가면 더 긴 접두사인 `/24`를 선택한다. 수신할 때도 같은 표로 안쪽 출발지를 찾는다. 정산 API `10.40.8.20`의 응답이 A에서 왔다면 조회 결과 B와 일치하지 않아 버린다. 이는 터널을 통과하는 패킷의 처리 규칙이다. OS가 먼저 어떤 인터페이스를 고르는지는 별도다.

단말의 WireGuard 피어가 하나이고 그 피어의 `AllowedIPs`가 `0.0.0.0/0`이면 수신할 때 그 피어에서 온 모든 IPv4 출발지를 허용한다. 송신 경로를 점검할 때는 다음 세 단계를 구분한다.

1. OS가 목적지로 가는 패킷을 터널 인터페이스에 보냈는가?
2. WireGuard가 그 목적지를 맡은 피어를 찾았는가?
3. 게이트웨이의 전달과 방화벽 정책이 해당 서비스로 가는 통신을 허용하는가?

## 심화 Q&A

### Q. VPN이 연결돼도 서비스에 mTLS를 적용하는 이유는?
사이트 간 VPN으로 여러 서비스가 같은 터널을 써도 mTLS를 쓰면 각 연결에서 상대 서비스의 신원을 확인할 수 있다. 예를 들어 VPN이 정산 API까지 패킷을 운반하면 정산 API는 인증된 호출 서비스별로 접근 정책을 적용한다. [[mTLS와 상호 인증#새 TCP 연결도 인증서의 새 검증을 보장하지 않는다|전체 핸드셰이크와 세션 재개에서의 검증 차이]]도 확인한다.

### Q. WireGuard가 암호 스위트를 고정하면 운영에서 무엇이 달라지는가?
연결마다 두 피어의 허용 목록을 맞춰 조합을 고르지 않는다. WireGuard는 키 교환의 Curve25519와 데이터 보호의 ChaCha20-Poly1305처럼 역할별 알고리즘을 프로토콜에서 정한다. 조합을 바꾸려면 프로토콜과 구현을 갱신해 피어에 배포해야 한다.

### Q. 전용선으로 옮기면 사이트 간 VPN을 빼도 되는가?
회선과 암호화 구간을 따로 결정한다. 인터넷 혼잡에 따른 지연 변동을 줄이거나 사설 경로로 대용량 전송을 지속해야 한다면 전용선을 검토한다.

AWS Direct Connect의 기본 연결은 전송 중 암호화를 제공하지 않는다. 지원 회선의 MACsec은 고객 장비와 Direct Connect 위치 사이를 보호한다. 전용선 위에 Site-to-Site VPN을 구성하면 IPsec 터널 양 끝점 사이가 보호된다.

### Q. 재택 근무자의 외부 웹 요청도 사내 VPN을 거치는가?
풀 터널링(full tunneling)은 일반 인터넷 목적지의 기본 경로까지 VPN으로 보내 중앙 게이트웨이에서 정책을 적용한다. 스플릿 터널링(split tunneling)은 지정한 사내 경로만 VPN으로 보낸다. 화상 회의 같은 외부 트래픽이 게이트웨이 대역폭을 쓰지 않으며 해당 정책은 단말이나 외부 서비스에서 적용한다.

Windows 11 스플릿 터널에서 사내 대역 `10.40.0.0/16`만 VPN 경로로 등록했다고 하자. 아래는 다른 예외 경로가 없는 IPv4 단말의 예다.

| 목적지 | 선택한 경로 | 출구 |
|---|---|---|
| 정산 API `10.40.8.20` | 사내 `/16` | VPN |
| 외부 웹 `203.0.113.8` | 기본 `/0` | 로컬 회선 |

정산 API의 IP로는 연결되는데 `pay.corp.example` 이름만 풀리지 않는다면, 먼저 그 이름을 어느 DNS 서버에 질의했는지 본다. Windows DNS 클라이언트의 이름 확인 정책(NRPT)과 목적지 IP의 라우팅은 서로 다른 설정이다.

### Q. VPN 로그인 뒤에도 정산 앱의 접근 권한을 따로 확인하는 이유는?
VPN 로그인은 사용자가 게이트웨이에 연결할 자격을 확인한다. 이 자격만으로 내부 서비스 전부에 접근할 수 있으면 게이트웨이가 침해됐을 때 영향 범위도 커진다.

회계 담당자가 정산 앱에 접속한다면 VPN 계정에는 다중 인증(MFA)을 적용하고, 접속 뒤에는 [[NAT와 방화벽 기초|방화벽]]에서 정산 앱에 필요한 주소와 포트만 허용한다. 앱은 사용자별 조회 권한을 검사한다. 자원 단위로 접근을 중개하는 제로 트러스트 네트워크 접근(ZTNA)도 이런 경계를 구현하는 방법이다.

### Q. IPsec 연결에서 IKE와 데이터 경로를 어떻게 구분할까?
IKE 협상 자체가 실패하면 먼저 양쪽 게이트웨이의 암호 스위트와 DH 그룹 제안이 맞는지 확인한다. 서로 호환되는 조합이 없으면 협상이 실패하며, 반복 시도 끝에 타임아웃으로 나타날 수 있다. 구축 단계에서 IKE SA와 CHILD SA의 설정을 각각 대조한다. IKEv1에서는 Phase 1·2라는 명칭을 쓴다.

IKE 협상이 끝나도 ESP 데이터 경로는 막힐 수 있다. NAT 통과(NAT-T)를 위해 ESP를 UDP로 감싼다면 UDP 4500 경로를 확인한다.

## 관련 개념
- [NAT와 방화벽 기초](../네트워크%20운영/NAT와%20방화벽%20기초.md)
- [mTLS와 상호 인증](mTLS와%20상호%20인증.md)
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)
- [VPC 구조](../../인프라와%20운영/클라우드/VPC%20구조.md) — AWS에서 VPN이 전파한 경로와 정적 경로가 같은 목적지에 맞으면 어느 쪽을 쓸까?

## 참고 자료

- [Windows VPN Routing](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-routing) · [VPN Name Resolution](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/vpn/vpn-name-resolution) — Windows 10·11의 터널 경로 선택과 DNS 이름별 정책.
- [AWS Direct Connect 전송 암호화](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html) — 기본 암호화 여부와 MACsec·IPsec의 보호 구간.
- [RFC 4459](https://www.rfc-editor.org/rfc/rfc4459.html) · [RFC 8201](https://www.rfc-editor.org/rfc/rfc8201.html) — 터널 경로 MTU와 IPv6 Packet Too Big 통지.
- [RFC 9000 §14](https://www.rfc-editor.org/rfc/rfc9000.html#section-14) · [RFC 8439 §2.5](https://www.rfc-editor.org/rfc/rfc8439.html#section-2.5) — IPv6·UDP 헤더와 Poly1305 인증 태그 길이.
- [Linux v6.18 WireGuard 데이터 헤더](https://github.com/torvalds/linux/blob/v6.18/drivers/net/wireguard/messages.h#L105-L117) · [패딩 상한](https://github.com/torvalds/linux/blob/v6.18/drivers/net/wireguard/send.c#L141-L160) — 데이터 헤더와 터널 MTU를 반영한 패딩 계산.
- [RFC 7296: IKEv2](https://www.rfc-editor.org/rfc/rfc7296.html) — 게이트웨이 간 IPsec 터널 예시(§1.1.1), 초기 교환과 NAT-T.
- [WireGuard Protocol & Cryptography](https://www.wireguard.com/protocol/) — WireGuard의 Noise 핸드셰이크와 고정된 알고리즘 구성.
- [OpenVPN 2.6 Manual](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual.html) — 제어 채널과 데이터 채널의 역할, `--proto`로 선택하는 UDP·TCP 전송 방식.
- [wireguard-go b3bc704ef0ee 주소 조회](https://raw.githubusercontent.com/WireGuard/wireguard-go/b3bc704ef0ee21a36298601a9e1e5ff90377ac52/device/allowedips.go) · [송신](https://raw.githubusercontent.com/WireGuard/wireguard-go/b3bc704ef0ee21a36298601a9e1e5ff90377ac52/device/send.go) · [수신](https://raw.githubusercontent.com/WireGuard/wireguard-go/b3bc704ef0ee21a36298601a9e1e5ff90377ac52/device/receive.go) — 일치하는 가장 긴 접두사의 피어 선택과 출발지 검증.
- [WireGuard Cryptokey Routing](https://www.wireguard.com/#cryptokey-routing) — AllowedIPs의 송신 목적지 선택과 수신 출발지 검사.
- [RFC 9846 §2.2·§4.4.2](https://www.rfc-editor.org/rfc/rfc9846.html#section-2.2) — TLS 1.3 세션 재개와 PSK 핸드셰이크의 클라이언트 인증서 요청 범위.
