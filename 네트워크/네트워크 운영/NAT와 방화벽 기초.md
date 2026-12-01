---
category: "네트워크/네트워크 운영"
tags: ["network", "nat", "방화벽", "security"]
updated: 2026-12-01
---

# NAT와 방화벽 기초

## 핵심 정의
NAT(Network Address Translation)는 패킷이 네트워크 경계를 지날 때 IP 주소와 필요한 경우 포트도 바꾼다. 예를 들어 여러 사설 주소의 요청이 하나의 공인 주소를 공유할 때는 연결별 포트 매핑으로 돌아온 응답을 원래 내부 호스트에 보낸다. IPv4 주소 부족을 줄이는 이 방식은 RFC 3022에서 설명한다.

방화벽(Firewall)은 허용·차단 정책을 검사해 패킷을 전달할지 결정한다. 공유기나 클라우드 게이트웨이가 두 동작을 함께 수행할 수 있다. 흐름이 예상과 다르면 어떤 주소와 포트로 변환됐는지, 어느 방향의 트래픽을 정책이 허용했는지 각각 확인한다.

## 동작 원리 / 구조

### NAT 매핑 테이블
NAT 장비는 내부(사설) 주소:포트와 외부(공인) 주소:포트 간 매핑을 테이블로 관리한다. 가장 흔한 형태는 PAT(Port Address Translation, NAPT라고도 함)로, 여러 내부 호스트가 하나의 공인 IP를 포트 번호로 구분해 공유한다.

두 내부 호스트가 같은 서버 `198.51.100.20:443`에 연결한다. NAT의 공인 주소 `203.0.113.10`은 하나지만, 같은 내부 포트 51000을 서로 다른 공인 포트로 매핑한다.

| 내부 IP | 내부 포트 | 공인 포트 |
|---|---:|---:|
| `10.0.0.5` | 51000 | 40001 |
| `10.0.0.6` | 51000 | 40002 |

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

두 클라이언트가 같은 포트 `51000`으로 같은 서버에 연결해도, 서버가 보는 출발 포트는 서로 다르다. 응답은 그 외부 포트로 돌아오고 NAT가 표에서 해당 내부 연결을 찾는다.

### NAT 종류
- **Static NAT**: 내부 IP 1개 : 외부 IP 1개를 고정으로 매핑. 외부에 서비스를 노출해야 하는 서버에 사용.
- **Dynamic NAT**: 내부 다수 IP를 공인 IP 풀에서 그때그때 하나씩 배정.
- **PAT/NAPT**: 포트 번호까지 활용해 다수의 내부 IP가 하나의 공인 IP를 동시에 공유(가장 일반적인 형태, 가정용 공유기와 클라우드 NAT Gateway가 기본으로 사용).

### 필터링/매핑 동작 방식 (RFC 4787)
과거에는 Full Cone, Restricted Cone, Port Restricted Cone, Symmetric NAT라는 4분류(RFC 3489 기반)가 널리 쓰였지만, 실제 장비 동작이 이 분류에 깔끔하게 들어맞지 않는 경우가 많아 현재는 RFC 4787이 정의한 두 가지 축으로 NAT 동작을 더 정밀하게 설명한다.
- **Mapping Behavior**: 같은 내부 IP:Port에서 나가는 트래픽에 대해, 목적지가 달라져도 항상 같은 외부 IP:Port를 재사용하는지(Endpoint-Independent) 아니면 목적지마다 다른 매핑을 새로 만드는지(Address/Port-Dependent).
- **Filtering Behavior**: 외부에서 들어오는 패킷을 받아줄지 판단하는 기준이 기존 매핑에 대해 외부 송신자의 IP/포트와 관계없이 허용하는지(Endpoint-Independent), 내부에서 이전에 보낸 목적지 IP로 제한하는지(Address-Dependent), 그 IP와 포트 모두로 제한하는지(Address-and-Port-Dependent)로 나눈다.
- 목적지 의존 매핑에서는 STUN 서버가 관측한 주소를 다른 피어와의 통신에 그대로 사용할 수 있다고 보장하지 않는다. P2P 연결 수립(NAT Traversal)은 상대의 주소·필터링·연결 검사 결과에도 좌우된다. 직접 경로가 성립하지 않을 때 사용할 TURN 중계 후보를 준비하되 NAT 유형만으로 직접 연결 불가를 확정하지 않는다.

### 방화벽 종류
| 종류 | 판단 기준 | 특징 |
|---|---|---|
| 패킷 필터링(Stateless) | 개별 패킷의 출발지/목적지 IP·포트 | 빠르지만 연결 상태를 기억하지 못해 왕복 트래픽 규칙을 양방향으로 명시해야 함 |
| Stateful Inspection | 연결(세션) 단위 상태 추적 | 요청에 대한 응답 트래픽을 자동으로 허용, 대부분의 현대 방화벽/보안 그룹이 채택 |
| L7/애플리케이션 방화벽(WAF) | HTTP 메서드, URL 패턴, 페이로드 내용 | SQL Injection, XSS 등 애플리케이션 계층 공격 탐지 |

클라우드 환경에서는 이 구분이 "보안 그룹(Security Group, Stateful)"과 "네트워크 ACL(NACL, Stateless)"이라는 두 계층으로 나타나는 경우가 흔하다. 보안 그룹은 인바운드를 허용하면 그에 대한 아웃바운드 응답이 자동으로 허용되지만, NACL은 인바운드/아웃바운드 규칙을 양방향으로 각각 명시해야 한다.

RFC 4787은 UDP NAT 요구사항이며 TCP는 별도 상태·timeout을 고려한다. AWS NAT Gateway 문서는 IPv4 주소 하나당 고유 목적지(IP·port·protocol)별 동시 연결 55,000개를 설명한다. NAT 장비의 외부 IP를 알아도 인바운드 전달이 자동으로 열리는 것은 아니므로 웹훅은 LB/명시적 전달 엔드포인트에 등록한다. 방화벽은 NAT와 별도의 접근 제어다.

## 실무 관점
- **아웃바운드 전용 NAT 게이트웨이** — AWS의 사설 서브넷에서 인터넷으로 나가는 경우 public NAT gateway와 같은 VPC의 인터넷 게이트웨이(Internet Gateway, IGW)를 사용한다. 목적지는 NAT에 연결된 Elastic IP를 본다. public NAT gateway에서 Transit Gateway나 Virtual Private Gateway로 라우팅하면 NAT의 **사설 IP**가 출발지로 보인다. private NAT gateway도 연결된 사설 네트워크에 사설 IP를 사용한다. 상대 시스템의 IP 허용 목록은 실제 경로에서 관측한 출발지로 맞춘다.
- **컨테이너/오케스트레이션 환경의 NAT**: Kubernetes의 외부 통신에서 CNI·ip-masq-agent·서비스 프록시 등 구현과 설정에 따라 SNAT(Source NAT)로 파드의 내부 IP를 노드 IP로 변환하는 경우가 많다. 이 계층을 이해하지 못하면 외부 서비스 로그에 실제 파드 IP 대신 노드 IP만 찍혀 트래픽 출처 추적이 어려워지는 문제를 겪는다.
- **NAT Gateway 유휴 타임아웃**: 클라우드 NAT Gateway는 일정 시간(수 분) 이상 트래픽이 없는 커넥션을 자체적으로 정리한다. DB 커넥션 풀이나 장시간 유지되는 gRPC 스트리밍 연결이 이 타임아웃에 걸려 갑자기 끊기는 사고가 흔하며, TCP Keep-Alive 패킷을 주기적으로 보내 유휴 상태로 오인되지 않게 하거나 애플리케이션 레벨에서 재연결 로직을 갖추는 것이 대응책이다.
- **SNAT 포트 고갈(Port Exhaustion)**: 하나의 공인 IP를 공유하는 PAT 구조에서는 특정 목적지에 사용할 외부 IP·포트 조합이 유한하다. 같은 외부 포트를 서로 다른 목적지에 재사용할 수 있어 게이트웨이 전체 연결 수를 약 6만으로 단정할 수 없다. 대규모 아웃바운드 트래픽(대량의 외부 API 병렬 호출)이 몰리면 신규 커넥션을 위한 포트가 고갈되어 새 연결이 실패하는 장애로 이어질 수 있다. 완화책은 NAT Gateway를 여러 개로 분산하거나 공인 IP를 추가해 포트 예산을 늘리는 것이다.
- **흔한 실수/장애 패턴**
  - 보안 그룹만 확인하고 NACL의 아웃바운드 규칙을 빠뜨려, 인바운드는 열려 있는데 응답이 나가지 못해 타임아웃이 발생하는 경우.
  - 방화벽 규칙을 추가할 때 기존 규칙보다 뒤에 배치해, 앞선 규칙에서 이미 차단/허용이 확정되어 새 규칙이 무시되는 경우(예: AWS NACL의 첫 매치(first-match) 평가).
  - NAT 뒤의 서버가 자신의 사설 IP를 외부에 알려야 하는 상황(웹훅 콜백 URL, 헬스체크 등록)에서 사설 IP를 그대로 노출해 접근이 불가능해지는 설계 실수.

### 규칙 변경과 이미 성립한 연결

AWS EC2 보안 그룹의 연결 추적(connection tracking) 대상 흐름은 허용 규칙을 제거해도 즉시 중단되지 않고 기존 연결의 timeout까지 허용될 수 있다. 반대로 문서가 정의하는 비추적(untracked) 흐름은 이를 허용하던 규칙 변경으로 즉시 끊길 수 있다. "SG 수정은 항상 기존 연결을 끊는다"와 "항상 유지한다" 모두 부정확하다.

침해 대응에서 새 연결 차단과 이미 연결된 공격자 차단을 구분한다. AWS는 추적 상태와 무관한 즉시 네트워크 차단에 NACL을 사용할 수 있다고 설명한다. NACL은 서브넷 전체에 영향을 주므로 대응 절차에서는 대상·양방향 경로·운영 접근 경로를 검토한다.

SNAT 포트가 남아 있어도 EC2 인스턴스의 연결 추적 한도를 소진하면 새 연결의 패킷이 드롭될 수 있다. 지원되는 ENA 지표 중 `conntrack_allowance_available`은 남은 추적 용량, `conntrack_allowance_exceeded`는 한도를 넘겨 드롭된 패킷 수를 나타낸다. NAT의 포트 할당 실패와 따로 확인한다.

### AWS NAT의 유휴 종료와 포트 할당 실패를 나눠 본다

AWS NAT Gateway 문서의 유휴 제한은 350초다. 이를 넘긴 연결을 뒤쪽 자원이 다시 사용하려 하면 NAT가 FIN이 아닌 RST를 반환할 수 있으므로, 상대 애플리케이션이 정상 종료한 연결로만 해석하지 않는다. 풀에 남은 오래된 연결의 재사용 오류인지, 새 연결 자체의 실패인지 먼저 구분한다.

CloudWatch의 `IdleTimeoutCount`는 정상 종료되지 않은 연결이 350초 비활성 뒤 유휴 상태로 전환된 횟수이고, `ErrorPortAllocation`은 새 소스 포트를 할당하지 못한 횟수다. 전자의 증가만으로 요청 실패나 포트 고갈을 확정하지 않는다. 같은 시각의 풀 재사용 오류·신규 연결 수·목적지별 집중도를 대조한다. 유지 패킷으로 기존 연결을 오래 살리는 것과, 너무 많은 동시 연결 때문에 새 포트가 부족한 문제는 대응이 다르다.

## 심화 Q&A

### Q. Symmetric에 가까운 NAT 환경에서 WebRTC 같은 P2P 연결이 실패하는 이유는 무엇이고 어떻게 해결하는가?
A. 목적지 의존 매핑에서는 STUN 서버가 관측한 외부 주소:포트가 다른 피어와 통신할 때도 유지된다고 보장하지 않는다. 다만 상대가 공인 주소에서 수신 가능하거나 연결 검사 중 피어 반사(peer-reflexive) 후보를 학습하는 경로도 있어, 이 특성만으로 직접 연결이 불가능하다고 단정하지 않는다.

ICE(Interactive Connectivity Establishment)는 호스트·서버 반사(server-reflexive)·중계 후보를 모으고 후보 쌍의 실제 연결 가능성을 검사해 사용할 경로를 선택한다. 허용된 직접 경로가 성립하지 않으면 TURN 중계 후보를 사용할 수 있도록 서버·자격 증명·접근 경로를 준비한다. 이를 STUN 실패 후에만 TURN을 알아보는 고정 순서로 해석하지 않는다.

### Q. Stateful 방화벽(보안 그룹)과 Stateless 방화벽(NACL)의 차이가 실무 설정에서 어떤 실수를 유발하는가?
A. 클라이언트가 임시 포트 51000에서 서버의 HTTPS 포트 443으로 연결한다고 하자. 서버 서브넷에서 본 방향은 다음과 같다.

| 방향 | 출발 → 도착 | 서버 서브넷 NACL에서 검사할 목적지 포트 |
|---|---|---|
| 요청 인바운드 | 클라이언트 → 서버 | 443 |
| 응답 아웃바운드 | 서버 → 클라이언트 | 51000 |

NACL은 방향별로 검사하므로 실제 클라이언트가 쓰는 임시 포트 범위를 반영한다. 보안 그룹은 추적되는 연결의 시작 방향을 허용하면 그 응답은 별도 반대 방향 허용 규칙 없이 돌아간다.

### Q. NAT Gateway의 유휴 타임아웃이 장시간 유지되는 DB 커넥션이나 스트리밍 연결에 어떤 영향을 주는가?
A. 오래 유휴 상태인 NAT 매핑이 정리되면, 앱의 풀에 소켓이 남아 있어도 다음 전송이 실패할 수 있다. AWS에서 유휴 종료와 새 포트 할당 실패를 구별하는 방법은 [[#AWS NAT의 유휴 종료와 포트 할당 실패를 나눠 본다]]를 참고한다.

TCP keepalive를 사용할 때는 유지 패킷의 전송 간격을 NAT의 유휴 제한과 맞춘다. 앱에서 다음 요청 전에 유휴 연결을 회수하는 방식과는 별개다. [[HTTP Keep-Alive와 커넥션 풀링]]

### Q. PAT 구조에서 SNAT 포트 고갈이 발생하는 원리와 이를 완화하는 방법은?
A. PAT는 내부 IP:포트를 외부 IP:포트에 매핑하며, 목적지가 달라도 같은 외부 포트를 재사용하는지는 매핑 방식에 따라 다르다. 사용 가능한 포트 수는 유한하므로, 짧은 시간에 매우 많은 아웃바운드 커넥션(예: 대량의 외부 API 병렬 호출, 커넥션 재사용 없이 매번 새 연결을 여는 안티패턴)이 발생하면 신규 매핑을 만들 포트가 부족해져 새 연결이 거부된다. 완화책은 공인 IP를 추가해 게이트웨이당 부담을 분산하거나, 애플리케이션 쪽에서 [[HTTP Keep-Alive와 커넥션 풀링]]으로 연결을 재사용해 애초에 필요한 신규 커넥션 수 자체를 줄이는 것이다.

### Q. 방화벽 규칙에서 순서(rule order)가 왜 중요한가?
A. 평가 모델부터 구분한다. AWS NACL은 낮은 규칙 번호부터 첫 매치를 적용하지만 AWS Security Group은 적용된 그룹의 허용 규칙들을 합쳐 평가하며 명시적 deny와 first-match 순서가 없다. first-match 방식의 방화벽에서 넓은 범위를 차단하는 규칙을 세밀한 허용 규칙보다 앞에 두면, 뒤에 추가한 허용 규칙이 아무리 정확해도 절대 도달하지 못하고 무시된다. 규칙을 추가/변경할 때는 항상 전체 규칙 목록에서의 상대적 위치와 평가 방식을 함께 확인해야 한다.

### Q. NAT 뒤에 있는 서버가 자신의 공인 IP를 알아야 하는 상황(외부 서비스에 콜백 URL 등록 등)은 어떻게 처리하는가?
A. 로컬 소켓 주소만으로 NAT 매핑된 외부 IP:Port를 알 수는 없다. 다만 클라우드 메타데이터나 명시적 설정으로 배정 정보를 제공할 수도 있다. 이런 상황에서는 외부에 노출된 자기 자신의 공인 IP를 알려주는 외부 서비스(STUN 서버, 또는 단순히 공인 IP 확인용 HTTP 엔드포인트)에 질의하거나, 애초에 콜백을 받는 엔드포인트는 고정 공인 IP를 가진 Static NAT/로드밸런서 뒤에 두고 그 주소를 등록하는 설계로 우회한다. 사설 IP를 그대로 외부에 등록하는 것은 접근 불가능한 주소를 알려주는 것과 같아 반드시 피해야 한다.

## 관련 개념
- [OSI 7계층과 TCP-IP 4계층](../네트워크%20기초/OSI%207계층과%20TCP-IP%204계층.md)
- [리버스 프록시](../DNS와%20로드밸런싱/리버스%20프록시.md)
- [L4와 L7 로드밸런싱](../DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [HTTP Keep-Alive와 커넥션 풀링](HTTP%20Keep-Alive와%20커넥션%20풀링.md)

## 참고 자료

- [RFC 4787: NAT UDP Requirements](https://www.rfc-editor.org/rfc/rfc4787.html) — UDP NAT 매핑·필터링 독립성과 §4.1의 매핑 재사용 조건.
- [AWS NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) — public·private NAT 유형과 IGW·TGW·VGW 경로별 출발지 주소.
- [AWS NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html) — 고유 목적지별 포트 예산·프로토콜·MTU.
- [Linux IP sysctl](https://docs.kernel.org/networking/ip-sysctl.html) — 연결 추적·네트워크 설정.
- [AWS Security Group 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) — AWS Security Group 규칙의 합집합 평가.
- [NACL 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/nacl-rules.html) — AWS NACL의 번호순 평가.
- [AWS EC2 Security Group Connection Tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) — 추적/비추적 연결의 규칙 변경·NACL 차단·ENA conntrack 지표.
- [AWS NAT Gateway troubleshooting](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html) — 350초 유휴 제한·재사용 시 RST.
- [NAT gateway metrics](https://docs.aws.amazon.com/vpc/latest/userguide/metrics-dimensions-nat-gateway.html) — AWS NAT Gateway의 IdleTimeoutCount·ErrorPortAllocation 정의.
- [RFC 5128 §3.2](https://www.rfc-editor.org/rfc/rfc5128.html#section-3.2) — 정보 RFC의 공개 피어 직접 연결 사례; 모든 NAT 조합의 보장은 아님.
- [RFC 8445 §2·§7.2.5.3.1](https://www.rfc-editor.org/rfc/rfc8445.html#section-7.2.5.3.1) — UDP ICE 후보 수집·연결 검사·피어 반사 후보 학습.
