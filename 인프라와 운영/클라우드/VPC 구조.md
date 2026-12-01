---
category: "인프라와 운영/클라우드"
tags: ["operations", "aws", "vpc", "network", "보안그룹"]
updated: 2026-12-01
---

# VPC 구조

## 핵심 정의
VPC(Virtual Private Cloud)는 AWS 계정 안에서 리소스의 IP 주소와 연결 경로를 정하는 가상 네트워크다. IP 주소 범위는 CIDR(Classless Inter-Domain Routing) 표기로 정하고, 서브넷(subnet)으로 나눈다. 서비스가 패킷을 외부로 보낼 수 있는지는 그 서비스가 속한 서브넷의 라우팅 테이블(route table), 연결한 게이트웨이(gateway), 별도의 보안 정책을 순서대로 보면 판단할 수 있다.

## 동작 원리 / 구조

### 기본 구성 요소
```mermaid
flowchart TD
    accTitle: 프라이빗 서브넷의 IPv4 요청이 인터넷으로 나가는 예
    accDescr: 애플리케이션 서브넷의 대상 경로가 퍼블릭 서브넷의 zonal NAT Gateway를 가리킨다. NAT가 있는 서브넷은 인터넷 게이트웨이를 통해 외부로 나간다.
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph AZ["AZ-a"]
            App["프라이빗 서브넷 10.0.11.0/24<br/>애플리케이션"] --> NAT["퍼블릭 서브넷 10.0.1.0/24<br/>zonal NAT Gateway"]
        end
        NAT --> IGW[Internet Gateway]
    end
    IGW --> Internet[인터넷]
```

| AZ-a의 가상 IPv4 인터넷 송신 | 예시 목적지 경로 |
|---|---|
| 프라이빗 서브넷 `10.0.11.0/24` | `0.0.0.0/0` → AZ-a의 public NAT Gateway |
| NAT가 속한 퍼블릭 서브넷 `10.0.1.0/24` | `0.0.0.0/0` → Internet Gateway |

첫 행은 앱이 보낼 다음 대상을, 둘째 행은 NAT가 주소를 바꾼 패킷이 인터넷으로 나갈 대상을 보여 준다. 두 경로가 있어야 요청이 나가고 이미 시작한 연결의 응답은 NAT를 거쳐 돌아온다. AZ-b에도 같은 구성을 두려면 프라이빗 서브넷 `10.0.12.0/24`를 퍼블릭 서브넷 `10.0.2.0/24`의 NAT로 라우팅한다.

- **CIDR 블록**은 주소 범위를 나타낸다. 그림의 `10.0.11.0/24`에는 주소가 256개 있다. AWS의 일반 IPv4 서브넷에서는 처음 네 주소와 마지막 주소를 예약하므로 리소스에 할당할 수 있는 범위는 `10.0.11.4`부터 `10.0.11.254`까지 251개다. 서브넷 하나는 한 가용 영역(AZ)에 속한다.
- **퍼블릭 서브넷 vs 프라이빗 서브넷**: 인터넷 대상 트래픽에 대해 Internet Gateway(IGW)로 향하는 직접 경로(IPv4의 흔한 예: 0.0.0.0/0)가 있으면 퍼블릭, 없으면 프라이빗이다. 즉 "퍼블릭/프라이빗"은 서브넷 속성이 아니라 연결된 라우팅 테이블의 경로 설정으로 결정된다.
- **Internet Gateway(IGW)**: VPC와 인터넷 간 양방향 통신을 위한 관문. 리전 내 이중화되어 있으며 별도 IGW 병목을 만들지 않도록 수평 확장되지만 인스턴스·경로·서비스 한도까지 무제한이라는 뜻은 아니다.
- **NAT Gateway**: 프라이빗 서브넷의 리소스가 아웃바운드로만 인터넷에 나갈 수 있게 해주는 관리형 게이트웨이(예: 패치 다운로드, 외부 API 호출). zonal public NAT를 쓰는 구조에서는 AZ마다 배치해 AZ 간 의존성을 줄인다. 단일 zonal NAT를 여러 AZ가 공유하면 해당 AZ 장애 시 나머지 AZ의 아웃바운드까지 영향을 받는다.
- **라우팅 테이블(Route Table)**: 서브넷 단위로 연결되며, 목적지 CIDR별로 다음 홉(로컬, IGW, NAT, VPC Peering, Transit Gateway, VPC Endpoint)을 지정한다.

### 보안 계층: Security Group vs Network ACL
| 구분 | Security Group | Network ACL |
|---|---|---|
| 적용 단위 | ENI(인스턴스) | 서브넷 |
| 상태 | Stateful(응답 트래픽 자동 허용) | Stateless(인/아웃바운드 각각 명시 필요) |
| 규칙 방식 | Allow만 존재 | Allow/Deny 모두 가능 |
| 평가 순서 | 모든 규칙을 종합 평가 | 번호 순서대로 첫 매치 적용 |

- EC2에서는 보안 그룹을 네트워크 인터페이스(ENI)에 연결한다. ENI가 여러 개인 한 인스턴스는 인터페이스마다 적용하는 그룹이 다를 수 있다. NACL은 서브넷 경계에서 송신·수신 방향을 각각 평가하고 명시적 거부 규칙도 지원한다. 따라서 앱에서 나간 요청의 응답이 돌아오지 않으면 앱 ENI의 보안 그룹과 트래픽이 통과하는 서브넷 경계의 NACL을 구분해 확인한다.

### 리소스 간 연결 패턴
- **VPC Peering**: 두 VPC를 1:1로 연결. CIDR이 겹치면 불가능하고, 전이적(transitive) 라우팅이 안 되어 A-B, B-C를 연결해도 A-C는 직접 통신이 안 된다.
- **Transit Gateway**: 다수의 VPC/온프레미스 네트워크를 허브-스포크(hub-and-spoke) 구조로 중앙 연결. 피어링의 N² 연결 복잡도 문제를 해소한다.
- **VPC Endpoint**: 인터넷을 거치지 않고 AWS 서비스(S3, DynamoDB 등)에 접근. 대표적으로 Gateway Endpoint(라우팅 테이블 경로, S3/DynamoDB, endpoint 자체 추가요금 없음)와 Interface Endpoint(PrivateLink ENI, 지원 서비스별 시간·데이터 처리 과금)가 있다. GWLB Endpoint 등 다른 유형도 있다.
- **Direct Connect / Site-to-Site VPN**은 온프레미스와 VPC를 연결한다. 사설 회선인 Direct Connect도 기본적으로 전송 암호화를 제공하지 않는다. 보호할 구간에 따라 TLS, 지원되는 회선의 MACsec 또는 VPN을 검토한다.

### NAT를 어느 가용 영역에 두는가?

첫 그림의 zonal public NAT는 서브넷이 속한 AZ에 있다. Regional NAT Gateway는 서브넷을 지정하지 않고 VPC에 만든다. 자동 모드에서는 워크로드가 생긴 AZ로 확장한다. 신규 AZ 확장에 최대 60분이 걸릴 수 있어 그동안의 송신은 기존 AZ를 경유할 수 있다. 수동 모드에서는 운영자가 AZ와 IP 주소를 관리한다. 사설 NAT(private NAT)에는 zonal NAT Gateway를 쓴다.

대상 주소도 확인한다. IPv6 목적지는 IPv6 인터넷 경로로 보낸다. IPv6 전용 앱이 IPv4 전용 대상을 부를 때는 DNS64가 합성한 IPv6 주소를 NAT64 경로로 보내 IPv4로 변환한다. 퍼블릭 서브넷의 리소스를 인터넷에서 직접 호출할 조건은 아래 심화 Q&A에서 따로 다룬다.

## 실무 관점
- 애플리케이션 서버(EC2/ECS 태스크)는 프라이빗 서브넷에, 인터넷용 ALB와 zonal public NAT Gateway는 퍼블릭 서브넷에 두는 3-tier 구조가 기본값이다. DB(RDS)는 인터넷 경로 자체가 없는 별도의 프라이빗 서브넷(DB subnet group)에 격리하는 것이 일반적이다.
- 주소 여유는 서브넷별로 계산한다. 예를 들어 일반 IPv4 `/27` 하나는 27개를 할당할 수 있다. 같은 대역을 `/28` 두 개로 나누면 각각 11개, 합계 22개다. AZ-a에 12개가 필요하면 AZ-b의 빈 주소로 부족분을 채울 수 없다. Lambda는 서브넷과 보안 그룹 조합에 따라 Hyperplane ENI를 공유하므로 예상 동시 실행 수를 그대로 필요 주소 수로 쓰지 않는다. ENI당 지원하는 연결·포트는 최대 65,000개다.
- NAT Gateway는 데이터 처리량 기반 과금이라 트래픽이 큰 워크로드(대량 외부 API 호출, 이미지 다운로드)에서 예상외로 비용이 커지는 경우가 흔하다. S3처럼 자주 쓰는 서비스는 Gateway Endpoint로 우회시켜 NAT 트래픽과 비용을 줄인다.
- 보안 그룹 규칙에서 소스를 0.0.0.0/0으로 열어두고 포트만 제한하는 실수가 잦다. 가능하면 소스를 다른 보안 그룹 ID로 지정(예: "ALB 보안 그룹에서 오는 트래픽만 허용")해 인스턴스 IP 변경에도 규칙이 깨지지 않게 한다.
- VPC Peering을 여러 개 맺다 보면 CIDR 설계 없이 확장한 조직에서 대역이 겹쳐 이후 Transit Gateway로 전환하지 못하는 경우가 있다. 초기부터 계정/환경별로 CIDR 대역을 겹치지 않게 사전 할당하는 IP 관리 정책이 필요하다.
- 여러 AZ가 zonal NAT 하나를 공유하면 NAT가 있는 AZ에 장애가 발생했을 때 다른 AZ의 아웃바운드도 끊길 수 있다. Regional NAT로 이전할 때는 AWS의 전환 절차에서 기존 연결이 초기화될 수 있으므로, 장기 연결·재시도와 상대 시스템의 송신 IP 허용 목록을 함께 확인한다.

### Endpoint의 경로와 인가를 따로 확인

Interface Endpoint를 만들었다고 SDK 요청이 반드시 그 ENI로 향하는 것은 아니다. AWS 서비스의 기본 DNS 이름을 Endpoint로 해석하려면 private DNS 설정과 VPC의 DNS hostnames·DNS resolution을 함께 확인한다. 실제 실행 위치에서 이름이 어떤 주소로 해석되는지, 선택한 Endpoint ENI에 도달하는지, 그 보안 그룹이 호출을 허용하는지 순서대로 점검한다.

Endpoint policy는 Endpoint를 통한 서비스 접근을 제한하지만 identity policy나 리소스 정책을 대체하거나 덮어쓰지 않는다. 정책을 지정하지 않은 경우 기본 Endpoint policy는 전체 접근을 허용하며, 모든 서비스가 Endpoint policy를 지원하는 것도 아니다. 제한한 Endpoint가 있다는 사실만으로 공개 서비스 경로로의 접근까지 금지되지는 않으므로, 필요한 경우 리소스 정책의 VPC/Endpoint 조건과 실제 우회 경로를 함께 검토한다.

이 구분은 timeout과 AccessDenied를 나누는 데도 유용하다. DNS·라우팅·SG를 고쳐야 하는 연결 실패와, 요청은 서비스에 도달했지만 IAM·리소스·Endpoint 정책에서 거부된 경우를 같은 장애로 취급하지 않는다.

### 연결 차단은 기존 세션과 새 연결을 모두 확인한다

EC2 Security Group이 연결 추적(connection tracking) 중인 기존 흐름은 허용 규칙을 좁혀도 타임아웃 전까지 계속 통신할 수 있다. AWS에서 추적하지 않는 흐름은 규칙 변경 시 즉시 끊길 수 있다. 차단 여부는 기존 커넥션 풀의 재사용 요청과 새 연결로 각각 확인한다.

기존 연결을 즉시 끊어야 한다면 AWS는 상태 비저장 NACL에서 해당 트래픽을 차단하는 방법을 안내한다. 서브넷 경계에 영향을 주므로 같은 서브넷의 다른 워크로드와 응답 경로까지 검토한다. VPC의 Route 53 Resolver와 주고받는 DNS 트래픽은 Security Group으로 필터링할 수 없으며, DNS 정책이 필요하면 Route 53 Resolver DNS Firewall의 적용 범위를 확인한다.

### 중간 장비를 통과하는 보안 그룹 참조

같은 VPC에서도 서로 다른 서브넷의 인스턴스 사이를 검사 장비(middlebox)로 라우팅하면 상대 인스턴스의 보안 그룹을 참조하는 것만으로는 통신이 허용되지 않는다. AWS VPC 문서는 이 경로에서 양쪽 보안 그룹이 상대의 사설 IP나 상대 서브넷의 CIDR을 기준으로 필요한 트래픽을 허용하도록 안내한다. 경로를 바꾼 뒤에는 검사 장비의 주소 변환 여부와 반환 경로까지 대조한다.

## 심화 Q&A

### Q. 같은 VPC 안에서 서브넷이 "퍼블릭"이라는 것이 실제로 무엇을 의미하는가?
A. 여기서는 일반 IPv4 인터넷 통신을 기준으로 한다. 서브넷의 인터넷 접근 분류는 라우팅으로 정해진다. 해당 서브넷에 연결된 라우팅 테이블에 0.0.0.0/0 → Internet Gateway 경로가 있고, 그 서브넷의 인스턴스가 퍼블릭 IP(또는 Elastic IP)를 실제로 할당받았을 때만 인터넷과 양방향 통신이 가능하다. 라우팅 테이블만 IGW로 향해 있어도 퍼블릭 IP가 없으면 외부에서 들어오는 트래픽은 도달할 방법이 없다.

### Q. NAT Gateway 없이 프라이빗 서브넷의 인스턴스가 S3에 접근하게 하려면?
A. 같은 리전의 S3 버킷에 이 VPC의 프라이빗 서브넷에서 접근한다면 S3 Gateway Endpoint를 그 서브넷의 라우팅 테이블과 연결한다. S3 프리픽스 리스트에 해당하는 트래픽은 NAT를 거치지 않아 NAT 처리 비용이 들지 않는다. 객체를 읽으려면 엔드포인트 정책과 S3의 IAM·버킷 정책 평가도 통과해야 한다. 이 엔드포인트를 피어링·Transit Gateway·온프레미스 연결 너머의 클라이언트가 공유할 수는 없다. 그런 클라이언트의 위치와 서비스 지원 범위에 맞춰 Interface Endpoint 등 별도 경로를 검토한다.

### Q. VPC Peering이 전이적이지 않다는 것이 실무에서 왜 문제가 되는가?
A. A–B와 B–C가 피어링되어 있어도 B는 두 연결 사이의 중계점이 될 수 없다. A와 C 사이가 필요하면 별도 직접 연결이나 중계가 가능한 구조를 설계한다. VPC가 N개이고 모든 쌍을 직접 피어링할 때 연결 수는 `N(N−1)/2`다. 일부 쌍만 통신한다면 그 연결만 관리할 수 있다. 여러 VPC 사이에 중앙 라우팅이 필요할 때 Transit Gateway를 검토한다.

### Q. 보안 그룹은 stateful인데 NACL은 stateless인 것이 실제 트래픽에 어떤 차이를 만드는가?
A. 보안 그룹에서 인바운드 허용 규칙 하나만 넣으면 그에 대한 응답 트래픽은 아웃바운드 규칙 없이도 자동으로 나간다. 반면 NACL은 인바운드에서 특정 포트를 허용해도, 응답 트래픽이 임시 포트(ephemeral port, 보통 1024~65535)로 돌아오는 경로를 아웃바운드 규칙에 별도로 열어주지 않으면 차단된다. NACL 설정 시 클라이언트 임시 포트 범위를 아웃바운드에 허용하지 않아 특정 프로토콜만 간헐적으로 실패하는 문제가 흔한 원인 중 하나다.

### Q. Lambda를 VPC 안에 넣을지 말지는 어떤 기준으로 판단하는가?
A. RDS, ElastiCache처럼 VPC 내부에서만 접근 가능한 사설 리소스를 직접 호출해야 하면 VPC 연결이 필요하다. 반대로 공용 AWS 서비스 엔드포인트나 외부 API만 호출한다면 기본 Lambda 네트워크로 충분한지 먼저 검토한다. 조직의 네트워크 통제 요구가 있다면 공용 API 호출만으로 VPC 연결이 불필요하다고 단정하지 않는다.

VPC 연결 Lambda의 일반 IPv4 인터넷 송신에서는 퍼블릭 서브넷을 선택해도 퍼블릭 IP가 생기지 않아 IGW 경로만으로 인터넷에 나갈 수 없다. 프라이빗 서브넷에서 public NAT Gateway와 IGW로 이어지는 경로를 구성하고 SG·NACL·DNS도 확인한다. AWS 서비스만 호출한다면 S3/DynamoDB Gateway Endpoint나 해당 서비스 Interface Endpoint로 NAT 경로를 대체할 수 있지만, 그 Endpoint가 임의의 외부 인터넷 API까지 중계하지는 않는다. IPv6 송신은 dual-stack 서브넷·Lambda 허용 설정·IPv6 라우팅을 따로 확인한다.

### Q. 서브넷 CIDR 크기를 설계할 때 IP 고갈 외에 EKS/ECS 환경에서 특히 주의할 점은?
IPv4 EKS에서 Amazon VPC CNI가 일반 Pod에 주는 IP도 서브넷 공간을 사용한다. **접두사 위임(prefix delegation)**을 쓰면 노드의 네트워크 인터페이스(ENI)는 개별 IP 대신 정렬된 `/28` 블록을 할당받는다. 따라서 남은 IP의 총수와 실제로 할당할 수 있는 블록 수가 다를 수 있다.

프라이빗 서브넷 `10.0.11.0/24`에서 남은 후보 영역이 아래 두 블록뿐이라고 가정하자.

| 후보 블록 | 이미 할당된 IP | 남은 IP |
|---|---|---:|
| `10.0.11.64/28` | `10.0.11.67` | 15 |
| `10.0.11.80/28` | `10.0.11.82` | 15 |

총 30개가 비어도 온전히 비어 있는 `/28`은 0개다. 새 접두사를 할당해야 하는 노드에서는 Pod IP를 얻지 못할 수 있다. 접두사용 서브넷 CIDR 예약으로 연속 공간을 확보하거나 새 서브넷을 사용할 수 있다. VPC에 보조 CIDR를 추가한 뒤 기존 노드가 다른 서브넷에서 Pod IP를 받게 하려면 CNI의 사용자 지정 네트워킹(custom networking)과 `ENIConfig`도 구성한다.

## 관련 개념
- [VPN 기초](../../네트워크/네트워크%20보안/VPN%20기초.md) — 온프레미스와 VPC 사이에서 인터넷을 지나는 IPsec 터널과 전용 회선의 경로를 비교한다.
- [AWS 핵심 컴퓨트와 네트워크 서비스](AWS%20핵심%20컴퓨트와%20네트워크%20서비스.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md)

## 참고 자료

- [AWS VPC 보안 그룹 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html#security-group-referencing) — 보안 그룹 참조와 검사 장비를 경유하는 인스턴스 사이의 허용 조건.
- [AWS VPC subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html) — 일반 IPv4 서브넷의 예약 주소와 CIDR.
- [EKS IPv4 Prefix Mode](https://docs.aws.amazon.com/eks/latest/best-practices/prefix-mode-linux.html) · [VPC CNI Custom Networking](https://docs.aws.amazon.com/eks/latest/userguide/cni-custom-network.html) — Linux 노드의 연속 `/28` 할당 조건, 서브넷 단편화와 Pod 전용 서브넷 구성.
- [AWS Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) — IPv4 public주소·routing·SG.
- [AWS Regional NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html) — 자동·수동 모드, AZ 확장 지연, 사설 NAT 제약, 전환 시 연결 초기화.
- [AWS DNS64와 NAT64](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html) — IPv6 전용 워크로드가 IPv4 전용 대상에 접속할 때 필요한 DNS와 라우팅.
- [AWS NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) — public/private NAT.
- [Lambda VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — subnet+SG 조합별 Hyperplane ENI 공유·public subnet의 public IP 미할당·IPv4 인터넷 접근 경계.
- [AWS Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) — S3/DynamoDB·endpoint 자체 추가요금없음.
- [VPC Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) — stateful allow·ENI.
- [EC2 Security Group 연결 추적](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) — 기존 추적 흐름, 미추적 흐름의 규칙 변경 반응, NACL 차단 및 Route 53 Resolver 예외.
- [VPC 네트워크 ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) — 서브넷 경계에서 송수신 규칙을 평가하는 순서.
- [VPC 피어링](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) — 대역이 겹치는 VPC 및 제3의 VPC를 통한 중계의 제약.
- [Direct Connect Encryption](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html) — 기본비암호화·MACsec/VPN.
- [AWS Interface Endpoint 설정](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html) — AWS Interface Endpoint의 private DNS 전제.
- [Endpoint policy](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) — AWS endpoint policy 기본 허용·서비스별 지원·다른 인가 정책과의 관계.
- [인터넷 접근](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html) — Lambda VPC의 private subnet NAT/IGW 경로·선택적 dual-stack IPv6 송신.
- [Amazon S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) — 같은 리전의 버킷 경로와 VPC 밖 피어링·전용 연결을 통한 접근 제한.
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) — 여러 VPC와 온프레미스 사이의 중앙 라우팅 용도.
