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
flowchart TB
    subgraph VPC["VPC (10.0.0.0/16)"]
        subgraph AZ1["AZ-a"]
            PUB1["Public Subnet 10.0.1.0/24"]
            PRI1["Private Subnet 10.0.11.0/24"]
        end
        subgraph AZ2["AZ-b"]
            PUB2["Public Subnet 10.0.2.0/24"]
            PRI2["Private Subnet 10.0.12.0/24"]
        end
        IGW[Internet Gateway]
        NAT1[NAT Gateway - AZ-a]
        NAT2[NAT Gateway - AZ-b]
    end
    Internet((인터넷)) --- IGW
    IGW --- PUB1
    IGW --- PUB2
    PUB1 --- NAT1
    PUB2 --- NAT2
    PRI1 -.아웃바운드만.-> NAT1
    PRI2 -.아웃바운드만.-> NAT2
```

| AZ-a의 가상 IPv4 인터넷 송신 | 예시 목적지 경로 |
|---|---|
| 프라이빗 서브넷 `10.0.11.0/24` | `0.0.0.0/0` → AZ-a의 public NAT Gateway |
| NAT가 속한 퍼블릭 서브넷 `10.0.1.0/24` | `0.0.0.0/0` → Internet Gateway |

첫 행은 앱이 보낼 다음 대상을, 둘째 행은 NAT가 바꾼 패킷이 인터넷으로 나갈 대상을 보여 준다. 두 라우팅 테이블의 인터넷 경로가 모두 필요하다.

- **CIDR 블록**: VPC 생성 시 IP 대역을 지정(예: 10.0.0.0/16). 서브넷은 이 대역을 AZ(Availability Zone)별로 쪼갠 하위 집합이다. 일반 IPv4 서브넷마다 5개 IP(네트워크 주소, VPC 라우터, DNS, 향후 예약, 브로드캐스트)는 AWS가 예약해 실제 사용 가능 IP 수는 CIDR 크기보다 적다.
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

- 보안 그룹은 기본적으로 인스턴스 단위 방화벽이고, NACL은 서브넷 경계의 2차 방어선이다. 실무에서는 보안 그룹만으로 충분한 경우가 많고, NACL은 특정 IP 대역을 서브넷 단위로 명시적 차단(deny)해야 할 때 추가한다.

### 리소스 간 연결 패턴
- **VPC Peering**: 두 VPC를 1:1로 연결. CIDR이 겹치면 불가능하고, 전이적(transitive) 라우팅이 안 되어 A-B, B-C를 연결해도 A-C는 직접 통신이 안 된다.
- **Transit Gateway**: 다수의 VPC/온프레미스 네트워크를 허브-스포크(hub-and-spoke) 구조로 중앙 연결. 피어링의 N² 연결 복잡도 문제를 해소한다.
- **VPC Endpoint**: 인터넷을 거치지 않고 AWS 서비스(S3, DynamoDB 등)에 접근. 대표적으로 Gateway Endpoint(라우팅 테이블 경로, S3/DynamoDB, endpoint 자체 추가요금 없음)와 Interface Endpoint(PrivateLink ENI, 지원 서비스별 시간·데이터 처리 과금)가 있다. GWLB Endpoint 등 다른 유형도 있다.
- **Direct Connect / Site-to-Site VPN**: 온프레미스 데이터센터와 VPC를 사설 회선(Direct Connect) 또는 IPsec 터널(VPN)로 연결.

그림은 zonal public NAT를 AZ별 퍼블릭 서브넷에 배치한 IPv4 예다. Regional NAT Gateway는 서브넷 지정 없이 VPC 단위로 생성한다. 자동 모드에서는 워크로드가 생긴 AZ로 확장하며, 신규 AZ의 확장에는 최대 60분이 걸릴 수 있다. 그동안 기존 AZ를 경유할 수 있다. 수동 모드에서는 AZ와 IP 주소를 직접 관리한다. 사설 NAT(private NAT)는 zonal NAT Gateway를 사용한다. Public subnet 경로만으로 모든 리소스가 공개되는 것은 아니며 IPv4 public 주소·SG·NACL·앱 listen 조건이 필요하다. IPv6 대상에는 IPv6용 인터넷 게이트웨이 경로를 사용한다. IPv6 전용 워크로드가 IPv4 전용 대상에 접속하려면 DNS64로 주소를 합성하고 그 합성 주소를 NAT64가 처리할 수 있는 게이트웨이로 라우팅한다. Direct Connect의 사설 회선은 기본 암호화를 의미하지 않으며 TLS·지원 MACsec·VPN을 검토한다.

## 실무 관점
- 애플리케이션 서버(EC2/ECS 태스크)는 프라이빗 서브넷에, 인터넷용 ALB와 zonal public NAT Gateway는 퍼블릭 서브넷에 두는 3-tier 구조가 기본값이다. DB(RDS)는 인터넷 경로 자체가 없는 별도의 프라이빗 서브넷(DB subnet group)에 격리하는 것이 일반적이다.
- 서브넷 CIDR을 처음부터 너무 작게 잡으면(예: /28) 나중에 ECS 태스크나 Lambda-in-VPC의 ENI가 IP를 소진해 스케일 아웃이 막히는 장애가 발생한다. Lambda는 subnet+security-group 조합별 Hyperplane ENI를 공유하며 ENI당 최대65,000 연결/포트를 지원한다. 동시 실행당 ENI 하나라는 계산은 틀리며 워크로드·ENI 조합·연결 수에 따라 주소 여유를 산정한다.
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
A. Gateway VPC Endpoint를 만들어 프라이빗 서브넷의 라우팅 테이블에 S3 프리픽스 리스트로 향하는 경로를 추가하면 된다. 인터넷 IGW/NAT를 통하지 않으므로 해당 트래픽의 NAT 처리 과금을 피할 수 있다. 지연 우위는 환경에 따라 측정한다. 다만 Gateway Endpoint는 S3와 DynamoDB만 지원하며, 다른 서비스(SQS, Secrets Manager 등)는 Interface Endpoint(PrivateLink)가 필요하다.

### Q. VPC Peering이 전이적이지 않다는 것이 실무에서 왜 문제가 되는가?
A. Peering은 전이 라우팅을 지원하지 않으므로 A-B와 B-C만으로 A-C 중계가 되지 않으며 경로를 수동 추가해도 이 제약을 해소하지 못한다. VPC가 3개 이상으로 늘어나면 모든 VPC 쌍의 직접 연결이 필요하면 피어링 수가 N(N-1)/2로 조합 폭발이 일어나고 각 피어링마다 라우팅 테이블/보안 그룹을 개별 관리해야 한다. 이 문제 때문에 VPC가 일정 수를 넘어가면 Transit Gateway로 허브-스포크 구조로 전환하는 것이 표준적인 해법이다.

### Q. 보안 그룹은 stateful인데 NACL은 stateless인 것이 실제 트래픽에 어떤 차이를 만드는가?
A. 보안 그룹에서 인바운드 허용 규칙 하나만 넣으면 그에 대한 응답 트래픽은 아웃바운드 규칙 없이도 자동으로 나간다. 반면 NACL은 인바운드에서 특정 포트를 허용해도, 응답 트래픽이 임시 포트(ephemeral port, 보통 1024~65535)로 돌아오는 경로를 아웃바운드 규칙에 별도로 열어주지 않으면 차단된다. NACL 설정 시 클라이언트 임시 포트 범위를 아웃바운드에 허용하지 않아 특정 프로토콜만 간헐적으로 실패하는 문제가 흔한 원인 중 하나다.

### Q. Lambda를 VPC 안에 넣을지 말지는 어떤 기준으로 판단하는가?
A. RDS, ElastiCache처럼 VPC 내부에서만 접근 가능한 사설 리소스를 직접 호출해야 하면 VPC 연결이 필요하다. 반대로 공용 AWS 서비스 엔드포인트나 외부 API만 호출한다면 기본 Lambda 네트워크로 충분한지 먼저 검토한다. 조직의 네트워크 통제 요구가 있다면 공용 API 호출만으로 VPC 연결이 불필요하다고 단정하지 않는다.

VPC 연결 Lambda의 일반 IPv4 인터넷 송신에서는 퍼블릭 서브넷을 선택해도 퍼블릭 IP가 생기지 않아 IGW 경로만으로 인터넷에 나갈 수 없다. 프라이빗 서브넷에서 public NAT Gateway와 IGW로 이어지는 경로를 구성하고 SG·NACL·DNS도 확인한다. AWS 서비스만 호출한다면 S3/DynamoDB Gateway Endpoint나 해당 서비스 Interface Endpoint로 NAT 경로를 대체할 수 있지만, 그 Endpoint가 임의의 외부 인터넷 API까지 중계하지는 않는다. IPv6 송신은 dual-stack 서브넷·Lambda 허용 설정·IPv6 라우팅을 따로 확인한다.

### Q. 서브넷 CIDR 크기를 설계할 때 IP 고갈 외에 EKS/ECS 환경에서 특히 주의할 점은?
A. EKS의 기본 VPC CNI(Container Network Interface)는 파드(pod)마다 VPC 내 실제 IP를 하나씩 소비하는 구조라, 노드당 파드 밀도가 높아지면 일반 EC2보다 훨씬 빠르게 서브넷 IP가 고갈된다. 이런 환경에서는 서브넷을 더 크게 잡거나, 파드 전용 보조 CIDR(secondary CIDR, 예: 100.64.0.0/16 같은 별도 대역)을 추가해 기본 VPC 대역과 분리하는 구성이 흔히 쓰인다.

## 관련 개념
- [[AWS 핵심 컴퓨트와 네트워크 서비스]]
- [[L4와 L7 로드밸런싱]]
- [[Kubernetes 핵심 오브젝트]]

## 참고 자료

- [AWS VPC 보안 그룹 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html#security-group-referencing) — 보안 그룹 참조와 검사 장비를 경유하는 인스턴스 사이의 허용 조건.
- [AWS VPC subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html) — 일반 IPv4 예약5주소·CIDR.
- [AWS Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) — IPv4 public주소·routing·SG.
- [AWS Regional NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html) — 자동·수동 모드, AZ 확장 지연, 사설 NAT 제약, 전환 시 연결 초기화.
- [AWS DNS64와 NAT64](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html) — IPv6 전용 워크로드가 IPv4 전용 대상에 접속할 때 필요한 DNS와 라우팅.
- [AWS NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) — public/private NAT.
- [Lambda VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — subnet+SG 조합별 Hyperplane ENI 공유·public subnet의 public IP 미할당·IPv4 인터넷 접근 경계.
- [AWS Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) — S3/DynamoDB·endpoint 자체 추가요금없음.
- [VPC Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) — stateful allow·ENI.
- [EC2 Security Group 연결 추적](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) — 기존 추적 흐름, 미추적 흐름의 규칙 변경 반응, NACL 차단 및 Route 53 Resolver 예외.
- [VPC NACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) — stateless·번호순.
- [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) — CIDR중복·nontransitive.
- [Direct Connect Encryption](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html) — 기본비암호화·MACsec/VPN.
- [AWS Interface Endpoint 설정](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html) — AWS Interface Endpoint의 private DNS 전제.
- [Endpoint policy](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) — AWS endpoint policy 기본 허용·서비스별 지원·다른 인가 정책과의 관계.
- [인터넷 접근](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html) — Lambda VPC의 private subnet NAT/IGW 경로·선택적 dual-stack IPv6 송신.
