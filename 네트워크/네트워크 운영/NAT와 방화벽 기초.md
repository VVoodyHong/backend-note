---
category: "네트워크/네트워크 운영"
tags: ["network", "nat", "방화벽", "security"]
aliases: ["Network Address Translation", "Firewall"]
updated: 2026-12-20
---

# NAT와 방화벽 기초

## 핵심 정의
NAT(Network Address Translation)는 네트워크 경계에서 패킷의 IP 주소나 포트를 바꾼다. 방화벽(Firewall)은 정책에 따라 패킷 전달을 허용하거나 막는다. 공유기가 두 역할을 모두 맡아도 변환된 주소와 요청·응답 방향의 허용 여부는 따로 확인한다.

## 동작 원리 / 구조

### NAT 매핑 테이블
두 내부 호스트가 각자 출발지 포트 `51000`에서 서버 `198.51.100.20:443`에 TCP로 연결한다. 포트 주소 변환(Port Address Translation, PAT 또는 NAPT)은 두 연결에 [[#Q. PAT 구조에서 SNAT 포트 고갈이 발생하는 원리와 이를 완화하는 방법은?|서로 다른 공인 포트]]를 배정해 공인 주소 `203.0.113.10` 하나를 공유하게 한다.

| 내부 단말과 IP | 내부 포트 | 공인 포트 |
|---|---:|---:|
| A · `10.0.0.5` | 51000 | 40001 |
| B · `10.0.0.6` | 51000 | 40002 |

```mermaid
sequenceDiagram
    accTitle: 같은 내부 포트를 쓰는 두 단말에 응답을 되돌리는 NAT
    accDescr: 서버는 하나의 외부 IP로 응답하지만 목적지 포트가 다르다. NAT는 40001로 온 응답을 내부 A의 51000번으로, 40002로 온 응답을 내부 B의 51000번으로 돌려보낸다.
    participant S as 서버
    participant G as NAT
    participant A as 내부 A
    participant B as 내부 B
    S->>G: 응답 목적지 203.0.113.10:40001
    G->>A: 10.0.0.5:51000으로 전달
    S->>G: 응답 목적지 203.0.113.10:40002
    G->>B: 10.0.0.6:51000으로 전달
```

이 두 TCP 응답은 보낸 서버의 IP와 포트, 목적지 공인 IP까지 같다. NAT는 서로 다른 목적지 포트 `40001`과 `40002`를 보고 위 표에서 각 응답을 받을 내부 주소와 포트를 찾는다.

### NAT 종류
- **정적 NAT**는 한 내부 주소와 한 외부 주소를 고정해 연결한다.
- **동적 NAT**는 사용 가능한 외부 주소를 풀에서 골라 배정한다.
- **PAT 또는 NAPT**는 포트까지 변환해 여러 내부 호스트가 한 외부 주소를 동시에 쓸 수 있게 한다.

### 필터링/매핑 동작 방식 (RFC 4787)

RFC 4787은 **UDP**에 대해 두 질문으로 동작을 구분한다. 예전의 Full Cone, Restricted Cone, Port Restricted Cone, Symmetric NAT 같은 이름만으로 두 동작을 모두 판단하기는 어렵다.

1. **매핑**을 볼 때는 같은 내부 IP와 포트로 다른 곳에 송신해도 기존 외부 주소와 포트를 다시 쓰는지 확인한다.
2. **필터링**을 볼 때는 기존 매핑으로 패킷을 보낼 수 있는 외부 송신자의 범위를 확인한다.

| 구분 | 매핑 재사용 조건 | 필터가 허용하는 송신자 |
|---|---|---|
| 상대와 무관 | 목적지가 달라도 재사용 | 누구든 허용 |
| 주소에 의존 | 목적지 IP가 같음 | 전에 보낸 IP |
| 주소와 포트에 의존 | 목적지 IP와 포트가 모두 같음 | 전에 보낸 IP와 포트 |

매핑과 필터링은 이 표의 서로 다른 행을 따를 수 있다. TCP 연결에는 별도의 연결 상태와 만료 조건이 적용된다.

예를 들어 내부 단말 `10.0.0.5:51000`이 UDP 서버 `198.51.100.20:443`으로 보낸 뒤 공인 매핑 `203.0.113.10:40001`이 생겼다. NAT는 송신에 목적지 독립 매핑을, 수신에 주소·포트 의존 필터링을 적용한다고 가정한다.

| 같은 매핑이 활성 상태일 때 | NAT 판단 |
|---|---|
| 아직 통신한 적 없는 `198.51.100.20:8443`에서 `40001`로 패킷이 들어옴 | 매핑이 있어도 수신 필터가 막는다. |
| 내부 단말이 같은 소스 포트로 `198.51.100.20:8443`에 보냄 | 기존 공인 매핑을 재사용한다. |
| 이제 `198.51.100.20:8443`에서 `40001`로 응답이 옴 | 수신 필터를 통과해 내부 단말로 전달된다. |

UDP 출발지에 새 공인 포트가 할당되는 재바인딩(NAT rebinding)이 일어나면 상대에 보이는 포트가 달라진다. 같은 애플리케이션 연결을 이어갈 수 있는지는 상위 프로토콜이 판단한다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교#QUIC에서 새 UDP 경로로 옮길 때|QUIC에서 UDP 포트를 바꾼 예]]는 같은 연결에서 새 경로로 전환하거나 기존 경로를 이어 쓰는 경우를 보여 준다.

### 방화벽 종류
| 방식 | 무엇을 확인하는가? |
|---|---|
| 상태를 추적하지 않음(Stateless) | 개별 패킷의 IP·포트와 방향을 검사한다. |
| 상태 추적(Stateful) | 허용한 연결의 응답인지 추적한다. |

웹 방화벽(Web Application Firewall, WAF)은 **어느 계층의 정보를 검사하는지**에 따른 분류다. 연결 상태를 추적하는지와 별개로 HTTP 메서드·경로·본문 같은 요청 내용을 검사한다.

AWS에서는 보안 그룹이 추적 중인 연결의 응답을 허용한다. 서브넷의 네트워크 접근 제어 목록(NACL)은 요청과 응답을 각각 검사한다. [[#Q. 보안 그룹과 NACL의 응답 규칙은 어떻게 다를까?|같은 TCP 연결에서 요청과 응답의 목적지 포트가 달라지는 예]]를 확인한다.

## 실무 관점
- **AWS의 NAT 게이트웨이** — 같은 퍼블릭 NAT 게이트웨이를 지나도 경로에 따라 상대에게 보이는 출발지가 달라진다. [[VPC 구조#NAT의 흐름 로그에서 외부 목적지를 찾는 법|흐름 로그의 관측 지점]]과 상대가 기록한 주소를 대조한다.
  - 같은 VPC의 인터넷 게이트웨이(IGW)를 거쳐 인터넷으로 나가면 Elastic IP가 보인다.
  - Transit Gateway나 Virtual Private Gateway를 거쳐 사설망으로 보내면 NAT 게이트웨이의 사설 IP가 보인다. 프라이빗 NAT 게이트웨이도 사설 IP를 쓴다.
- **Kubernetes** — 파드의 네트워크를 구성하는 CNI 플러그인, ip-masq-agent, 서비스 프록시의 동작에 따라 출발지 주소 변환(SNAT)으로 파드 IP가 노드 IP로 바뀔 수 있다. 이때 외부 서비스가 기록한 IP만으로 호출한 파드를 구별하기 어렵다.

### 같은 6만 연결이 한도를 넘는 경우

AWS NAT Gateway는 IPv4 주소 하나당 **고유 목적지별로** 동시 연결을 최대 55,000개 지원한다. 목적지는 IP·포트·프로토콜 조합이다. 게이트웨이의 IPv4 주소가 하나이고 총 6만 개의 TCP 연결이 필요하다고 하자. A와 B는 서로 다른 목적지 IP다.

| 연결 수요 | 한도 초과 |
|---|---:|
| A의 443번에 60,000개 | 5,000개 |
| A와 B의 443번에 각각 30,000개 | 0개 |
| A의 443번과 8443번에 각각 30,000개 | 0개 |

도메인 이름이 둘이어도 같은 IP의 TCP 443으로 연결하면 첫 행에 해당할 수 있다. 이 계산에서는 다른 연결과 인스턴스 자원 제한을 제외했다. 실제로 새 연결이 실패했다면 [[#AWS NAT의 유휴 종료와 포트 할당 실패를 나눠 본다|포트 할당 오류]]와 아래 연결 추적 한도를 나눠서 확인한다.

### 규칙 변경과 이미 성립한 연결

AWS EC2 보안 그룹의 허용 규칙을 지웠을 때 기존 연결이 유지되는지는 연결 추적(connection tracking) 여부에 달려 있다. 추적 중인 흐름은 기존 연결의 제한 시간이 끝날 때까지 허용될 수 있다. 비추적(untracked) 흐름은 자신을 허용하던 규칙을 바꾸면 즉시 끊길 수 있다.

침해 대응에서 새 연결 차단과 이미 연결된 공격자 차단을 구분한다. AWS는 추적 상태와 무관한 즉시 네트워크 차단에 NACL을 사용할 수 있다고 설명한다. NACL은 서브넷 전체에 영향을 주므로 대응 절차에서는 대상·양방향 경로·운영 접근 경로를 검토한다.

SNAT 포트가 남아 있어도 EC2 인스턴스의 연결 추적 한도를 소진하면 새 연결의 패킷이 드롭될 수 있다. 지원되는 ENA 지표 중 `conntrack_allowance_available`은 남은 추적 용량, `conntrack_allowance_exceeded`는 한도를 넘겨 드롭된 패킷 수를 나타낸다. NAT의 포트 할당 실패와 따로 확인한다.

### AWS NAT의 유휴 종료와 포트 할당 실패를 나눠 본다

AWS NAT Gateway를 지나는 TCP 연결에서 **350초 이상 트래픽이 없으면** 유휴 제한에 도달한다. 이때 앱의 풀에는 여전히 연결이 남아 있을 수 있다. 예를 들어 내부 호스트가 360초간 아무 패킷도 주고받지 않은 연결에 다시 쓰면 NAT가 RST로 응답한다. 풀에서 꺼낸 연결의 오류인지 새 연결 자체의 실패인지 먼저 구분한다.

CloudWatch에서는 두 지표를 나눠 본다.

- `IdleTimeoutCount` — 정상 종료되지 않은 연결이 350초간 비활성 상태로 있다가 유휴 상태로 전환된 횟수다. 실제로 요청이 실패했는지는 같은 시각에 풀에서 꺼낸 연결의 오류 기록과 대조한다.
- `ErrorPortAllocation` — 새 출발지 포트를 할당하지 못한 횟수다. 신규 연결 수와 목적지별 집중도를 확인한다. 기존 연결에 유지 패킷을 보내도 새 포트가 부족한 문제는 해결되지 않는다.

## 심화 Q&A

### Q. STUN 주소만 알면 WebRTC가 직접 연결될까?
목적지에 따라 매핑이 달라지는 NAT에서는 STUN 서버가 본 외부 IP와 포트가 다른 피어에 연결할 때도 유지된다고 보장할 수 없다. 상대가 공인 주소에서 수신할 수 있거나 연결 검사 중 피어 반사(peer-reflexive) 후보를 발견하면 직접 연결이 가능할 수도 있다.

ICE(Interactive Connectivity Establishment)는 호스트·서버 반사(server-reflexive)·중계 후보를 모은다. 후보 쌍마다 실제로 연결할 수 있는지 검사해 경로를 고른다. 허용된 직접 경로가 없을 때를 대비해 TURN 중계 서버와 자격 증명·접근 경로도 준비한다. STUN이 실패한 뒤에만 TURN 후보를 찾는 고정 순서는 없다.

### Q. 보안 그룹과 NACL의 응답 규칙은 어떻게 다를까?
AWS 보안 그룹은 연결 상태를 추적해(stateful) 해당 응답을 허용한다. 서버 서브넷의 NACL은 상태를 추적하지 않아(stateless) 응답 방향 규칙도 필요하다. 클라이언트가 쓰는 임시 포트는 `51000`, 서버 포트는 `443`이다. [[#NAT 매핑 테이블|두 단말의 PAT 매핑]]을 적용한 경우와 포트를 변환하지 않은 경우를 비교하자.

| 서버에서 본 경로 | 요청 목적지 | 응답 목적지 |
|---|---:|---:|
| 포트 변환 없음 | 443 | 51000 |
| 내부 A의 PAT | 443 | 40001 |
| 내부 B의 PAT | 443 | 40002 |

서버는 **요청에서 본 출발지 포트**로 응답한다. 서버 서브넷의 NACL은 요청 인바운드와 응답 아웃바운드를 각각 검사하므로 그 위치에서 보이는 포트 범위를 확인한다.

### Q. 풀에 남아 있던 DB 연결을 다시 쓸 때 첫 쿼리가 실패하는 이유는?
앱에 소켓이 남아 있어도 NAT가 유휴 매핑을 먼저 정리하면 다음 전송이 실패할 수 있다. [[#AWS NAT의 유휴 종료와 포트 할당 실패를 나눠 본다|360초 뒤 재사용한 예]]에서는 기존 매핑이 사라져 RST가 왔다.

TCP keepalive는 유휴 연결에 확인 패킷을 보낸다. 첫 패킷까지의 시간과 이후 전송 간격을 NAT의 유휴 제한과 대조한다. 한편 HTTP Keep-Alive는 다음 요청에 같은 연결을 다시 쓴다는 뜻이다. 풀에서는 [[HTTP Keep-Alive와 커넥션 풀링#Q. 프록시 앞뒤의 유휴 연결을 같은 시간 동안 유지해야 하는가?|다음 요청 전에 유휴 연결을 회수]]할 수도 있다.

### Q. PAT 구조에서 SNAT 포트 고갈이 발생하는 원리와 이를 완화하는 방법은?
여러 앱이 하나의 공인 IP를 거쳐 같은 API에 연결하면 필요한 포트를 함께 쓴다. [[#같은 6만 연결이 한도를 넘는 경우|목적지별 동시 연결 한도가 55,000개인 예]]에서 앱 인스턴스 12개가 연결을 5,000개씩 요구하면 5,000개가 초과한다.

같은 요청량도 [[HTTP Keep-Alive와 커넥션 풀링#Q. 커넥션 풀 크기를 과도하게 크게 잡으면 어떤 부작용이 생기는가?|풀별 연결 상한]]을 4,000개로 두면 이 앱이 동시에 쓸 연결은 최대 48,000개다. 남은 요청은 연결을 재사용하거나 기다려야 하므로 호출 기한과 대기량도 확인한다. 필요한 동시 연결 수를 줄이기 어렵다면 게이트웨이의 추가 IP 지원과 목적지별 여유를 검토한다.

### Q. 방화벽 규칙에서 순서(rule order)가 왜 중요한가?
AWS NACL은 번호가 낮은 규칙부터 검사해 처음 일치한 규칙을 적용한다. 100번에서 한 대역 전체를 차단하고 110번에서 그 안의 특정 주소를 허용했다고 하자. 그 주소도 100번에서 차단된다.

AWS 보안 그룹은 적용된 그룹들의 허용 규칙을 합쳐 판단한다. 명시적 거부나 첫 일치 순서가 없으므로 한 그룹에서 허용 규칙을 지웠어도 다른 그룹이 같은 트래픽을 허용하는지 확인한다.

### Q. 외부 API가 본 공인 IP로 웹훅도 받을 수 있는가?
외부 API에 보낸 요청의 응답은 기존 NAT 매핑으로 돌아올 수 있다. 나중에 웹훅을 보내는 외부 서비스는 **새 TCP 연결**을 연다. 앞서 본 공인 출발지 주소가 새 연결도 받아 준다고 볼 수 없다.

송신 경로의 주소는 NAT 설정과 상대 서버가 기록한 출발지에서 확인한다. 외부에서 공개 웹훅을 받을 때는 인터넷에 노출한 로드밸런서 등 실제로 연결을 받아 앱까지 전달하는 엔드포인트의 HTTPS URL을 등록한다.

## 관련 개념
- [OSI 7계층과 TCP-IP 4계층](../네트워크%20기초/OSI%207계층과%20TCP-IP%204계층.md)
- [리버스 프록시](../DNS와%20로드밸런싱/리버스%20프록시.md)
- [L4와 L7 로드밸런싱](../DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [HTTP Keep-Alive와 커넥션 풀링](HTTP%20Keep-Alive와%20커넥션%20풀링.md)

## 참고 자료

### 주소 변환과 연결 후보

- [RFC 3022: Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022.html#section-2.2) — 내부 주소·포트를 외부 주소·포트에 연결하고 역방향 응답을 되돌리는 NAPT.
- [RFC 4787: NAT UDP Requirements](https://www.rfc-editor.org/rfc/rfc4787.html) — UDP NAT 매핑·필터링 독립성과 §4.1의 매핑 재사용 조건.
- [RFC 5128 §3.2](https://www.rfc-editor.org/rfc/rfc5128.html#section-3.2) — 공인 주소로 수신 가능한 피어와 직접 연결하는 사례.
- [RFC 8445 §2·§7.2.5.3.1](https://www.rfc-editor.org/rfc/rfc8445.html#section-7.2.5.3.1) — UDP ICE 후보 수집·연결 검사·피어 반사 후보 학습.
- [Kubernetes IP Masquerade Agent](https://kubernetes.io/docs/tasks/administer-cluster/ip-masq-agent/) — 파드 주소를 노드 주소로 변환하는 경우와 예외 대역.

### 방화벽과 응답 경로

- [AWS WAF 요청 검사 대상](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-fields-list.html) — HTTP 메서드·경로와 본문 검사 범위.
- [AWS Security Group 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) — 여러 보안 그룹을 연결했을 때 허용 규칙을 합치는 방식.
- [NACL 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/nacl-rules.html) — 낮은 번호부터 비교하고 처음 일치하는 규칙을 적용하는 순서.
- [AWS EC2 Security Group Connection Tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) — 추적/비추적 연결의 규칙 변경·NACL 차단·ENA conntrack 지표.
- [AWS 사용자 지정 네트워크 ACL](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html) — 요청과 응답 방향별 규칙, 접속 주체에 따라 달라지는 임시 포트 범위.

### NAT 게이트웨이 한도와 지표

- [AWS NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) — public·private NAT 유형과 IGW·TGW·VGW 경로별 출발지 주소.
- [AWS NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html) — 고유 목적지별 포트 예산·프로토콜·MTU.
- [AWS NAT Gateway troubleshooting](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html) — 350초 유휴 제한·재사용 시 RST.
- [NAT gateway metrics](https://docs.aws.amazon.com/vpc/latest/userguide/metrics-dimensions-nat-gateway.html) — 유휴 상태로 전환된 연결 수(`IdleTimeoutCount`)와 포트 할당 실패 횟수(`ErrorPortAllocation`).
