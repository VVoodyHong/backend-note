---
category: "인프라와 운영/클라우드"
tags: ["operations", "aws", "vpc", "network", "보안그룹"]
aliases: ["Virtual Private Cloud", "서브넷"]
updated: 2026-12-20
---

# VPC 구조

## 핵심 정의
VPC(Virtual Private Cloud)는 AWS 리소스에 쓸 주소 범위와 연결 경로를 정하는 가상 네트워크다. 예를 들어 주문 앱이 외부 결제 서버에 연결하려면, [[#NAT의 흐름 로그에서 외부 목적지를 찾는 법|앱이 보낸 패킷의 목적지]]와 응답이 돌아올 경로를 모두 확인한다. 같은 서버에 접속해도 [[#Q. 보안 그룹이 허용한 응답을 NACL이 막을 수 있을까?|응답 패킷의 목적지 포트]]에 따라 특정 연결만 차단될 수 있다.

## 동작 원리 / 구조

### 기본 구성 요소

주소 범위를 CIDR(Classless Inter-Domain Routing)로 표기하고 서브넷(subnet)으로 나눈다. 서브넷 하나는 한 가용 영역(Availability Zone, AZ)에 속한다. 아래 주문 앱에는 사설 IPv4 주소만 있다. 앱이 먼저 시작한 인터넷 연결을 위해 같은 AZ에 주소 변환(Network Address Translation, NAT) 게이트웨이를 둔다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
---
flowchart TD
    accTitle: 프라이빗 서브넷의 IPv4 요청이 인터넷으로 나가는 예
    accDescr: AZ-a의 프라이빗 서브넷에 있는 앱이 같은 AZ의 퍼블릭 서브넷에 있는 zonal NAT Gateway로 보낸다. NAT가 주소를 바꾼 패킷은 VPC의 인터넷 게이트웨이를 거쳐 나간다.
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph AZ["AZ-a"]
            App["앱 · 프라이빗 서브넷"] --> NAT["NAT · 퍼블릭 서브넷"]
        end
        NAT --> IGW[Internet Gateway]
    end
    IGW --> Internet[인터넷]
```

서브넷의 라우팅 테이블(route table)은 목적지에 따라 다음 전달 대상을 정한다. 인터넷 게이트웨이(Internet Gateway, IGW)로 직접 가는 경로가 있으면 퍼블릭 서브넷이다. 아래 앱의 프라이빗 서브넷은 **NAT를 거쳐** 나간다. 더 구체적인 경로가 없는 외부 IPv4 주소에는 기본 경로 `0.0.0.0/0`을 쓴다.

| AZ-a에서 패킷이 나가는 서브넷 | 기본 경로의 대상 |
|---|---|
| 앱 · 프라이빗 `10.0.11.0/24` | 같은 AZ의 퍼블릭 NAT |
| NAT · 퍼블릭 `10.0.1.0/24` | IGW |

1. 앱이 결제 서버로 보낸 패킷은 첫 행을 따라 NAT에 도착한다. NAT는 출발지인 앱의 사설 주소를 NAT의 사설 주소로 바꾼다.
2. 두 번째 행을 따라 IGW를 통과할 때 출발지가 NAT의 탄력적 IP(Elastic IP)로 바뀐다. 결제 서버가 보는 주소다.
3. 응답은 그 주소로 돌아온다. IGW와 NAT가 목적지 주소를 되돌려 앱에 전달한다. 이 경로로 외부에서 앱에 새 연결을 시작할 수는 없다.

아래 계산에서 `/24`는 32비트 중 앞 24비트가 고정된다는 뜻이다. AWS의 일반 IPv4 서브넷은 처음 네 주소와 마지막 주소를 예약한다.

```text
10.0.11.0/24
전체  2⁸ = 256개
할당  256 − 5 = 251개
범위  10.0.11.4 ~ 10.0.11.254
```

### 같은 목적지에 맞는 경로가 여러 개라면

라우팅 테이블에 수동으로 만든 정적 경로와 VPN이 자동 전파한 경로가 함께 있을 수 있다. AWS VPC의 경로 선택 규칙을 온프레미스 주소 `10.50.8.42`에 적용해 보자. 두 행 모두 VPN 경로는 `10.50.8.0/24`이고, 검사 장비로 보내는 정적 경로의 범위만 다르다.

| 검사 장비의 정적 경로 | 선택한 다음 홉 | 이유 |
|---|---|---|
| `10.50.0.0/16` | VPN 게이트웨이 | 전파된 `/24`가 목적지를 더 구체적으로 지정 |
| `10.50.8.0/24` | 검사 장비 | 같은 목적지 CIDR에서 정적 경로가 우선 |

목적지 IP에 맞는 가장 긴 접두사를 먼저 찾는다. 트래픽이 갑자기 검사 장비로 갔다면 동일 CIDR의 정적 경로가 생겼는지 확인하고, 요청과 응답이 출발하는 서브넷의 라우팅 테이블을 각각 대조한다.

### 보안 그룹과 네트워크 ACL

EC2에서는 보안 그룹(Security Group, SG)을 네트워크 인터페이스(Elastic Network Interface, ENI)에 붙인다. 같은 인스턴스의 ENI마다 다른 보안 그룹을 연결할 수 있다. 네트워크 접근 제어 목록(Network ACL, NACL)은 서브넷 경계에서 적용한다.

| 판단 기준 | 보안 그룹 | 네트워크 ACL |
|---|---|---|
| 응답 패킷 | 추적 중인 연결이면 자동 허용(stateful) | 반대 방향 규칙도 평가(stateless) |
| 규칙 | 허용만 지정 | 허용과 거부 지정 |
| 순서 | 연결된 그룹의 허용 규칙을 합침 | 번호가 작은 순으로 첫 일치 적용 |

요청이 도착해도 응답 방향의 포트가 막힐 수 있다. [[#Q. 보안 그룹이 허용한 응답을 NACL이 막을 수 있을까?|규칙 번호만 바꿨을 때의 결과]]를 비교한다.

### 리소스 간 연결 패턴

- **VPC 피어링**(Peering)은 주소 범위가 겹치지 않는 두 VPC를 직접 연결한다. [[#Q. A와 B, B와 C가 피어링하면 A에서 C로 갈 수 있을까?|세 번째 VPC로 중계할 수 없다]].
- **Transit Gateway**는 여러 VPC와 온프레미스 네트워크의 라우팅을 한곳에 모은다. 같은 목적지로 가는 경로가 이미 있으면 새로 연결한 VPC의 동일한 CIDR이 전파되지 않는다. 계정과 환경별로 겹치지 않는 대역을 할당한다.
- **VPC 엔드포인트**(Endpoint)로는 인터넷을 거치지 않고 지원 서비스에 접근할 수 있다. 게이트웨이 엔드포인트는 S3·DynamoDB로 가는 라우팅 테이블 경로를 쓴다. 인터페이스 엔드포인트는 AWS PrivateLink의 ENI를 쓴다. 두 방식은 [[#Endpoint의 경로와 인가를 따로 확인|주소를 찾고 경로를 고르는 과정]]이 다르다.
- **Direct Connect와 Site-to-Site VPN**은 온프레미스와 AWS를 연결한다. 전용 회선인 Direct Connect는 기본적으로 전송 데이터를 암호화하지 않는다. 보호할 구간에 따라 TLS, 지원되는 회선의 MACsec 또는 VPN을 검토한다.

### NAT를 어느 가용 영역에 두는가?

처음 그림의 **zonal NAT**는 서브넷이 속한 AZ에 있다. AZ-b의 앱도 AZ-a의 NAT를 쓰면 AZ-a 장애가 AZ-b의 인터넷 송신에 영향을 준다. AZ-b의 프라이빗 서브넷 `10.0.12.0/24`에는 같은 영역의 퍼블릭 서브넷 `10.0.2.0/24`에 둔 NAT로 경로를 잡아 의존성을 줄일 수 있다.

**Regional NAT Gateway**는 서브넷을 지정하지 않고 VPC에 만든다. 자동 모드에서는 워크로드가 생긴 AZ로 확장한다. 새 AZ로 확장하는 데 최대 60분이 걸릴 수 있어 그동안의 송신은 기존 AZ를 경유할 수 있다. 수동 모드에서는 운영자가 AZ와 IP 주소를 관리한다. 사설 NAT(private NAT)가 필요하면 zonal NAT를 사용한다.

인터넷 송신 비용은 NAT를 운영한 시간과 처리한 데이터 양을 나눠 본다. Regional NAT는 사용하는 AZ별로 시간 요금이 붙는다. NAT 경로를 바꿀 때는 외부 결제 서버에 등록한 출발지 IP도 확인한다. AWS가 안내하는 zonal에서 regional로의 전환 절차에서는 기존 연결이 초기화되므로 장기 연결과 재시도에 대비한다.

#### NAT의 흐름 로그에서 외부 목적지를 찾는 법

VPC Flow Logs는 선택한 관측 지점의 네트워크 흐름을 기록한다. AWS 공개 예제에서는 위 그림과 별개의 VPC에서 인스턴스 `10.0.1.5`가 외부 서버 `203.0.113.5`로 요청을 보냈다. 두 경우 모두 인스턴스에서 NAT로 들어오는 기록을 읽는다. zonal NAT의 사설 주소는 `10.0.0.220`이다.

| NAT | `dstaddr` | `pkt-dstaddr` |
|---|---|---|
| zonal | `10.0.0.220` | `203.0.113.5` |
| regional | `203.0.113.5` | `203.0.113.5` |

- 외부 서버를 찾을 때는 사용자 지정 형식에 패킷 목적지인 `pkt-dstaddr`를 넣는다. 첫 행은 `dstaddr`로 외부 서버를 검색하면 빠진다.
- regional NAT 자체의 기록은 `interface-id`가 `-`이므로 사용자 지정 형식의 `resource-id`로 NAT를 찾는다.
- `ACCEPT`는 해당 관측 지점에서 트래픽을 허용했다는 뜻이다. 결제 승인은 앱 로그에서 확인한다. `log-status`가 `SKIPDATA`이면 해당 집계 구간에 일부 기록이 빠졌다.

### 합성한 IPv6 주소로 보낼 때의 경로

이제 IPv6 전용 서브넷에서 IPv4만 지원하는 재고 서버 `192.0.2.34`로 연결한다. 서브넷에서 DNS64를 켜면 Route 53 Resolver는 AAAA 레코드가 없는 이 서버의 IPv4 주소 앞에 `64:ff9b::/96`을 붙여 응답한다. [[DNS 조회 과정#A만 있는 이름에서 AAAA를 받는 경우|로컬 DNS64 예제]]와 마지막 32비트는 같고, 접두사가 다르다.

```text
재고 서버 · 합성 AAAA
64:ff9b::c000:222
  → 64:ff9b::/96
  → NAT Gateway
  → IPv4 192.0.2.34

주문 서버 · 원래 AAAA
2001:db8::35
  → ::/0
  → 송신 전용 IGW
```

예제용 두 주소가 각각 인터넷의 서버를 가리킨다고 가정한다. 재고 서버 주소는 IPv6 기본 경로 `::/0`과 `/96`에 모두 맞는다. 더 구체적인 `/96`이 선택돼야 NAT 게이트웨이가 접두사를 벗기고 IPv4로 변환한다(NAT64). 주문 서버의 원래 IPv6 주소는 송신 전용 인터넷 게이트웨이(egress-only internet gateway)를 거친다.

`/96` 경로만 빠지면 DNS 응답은 같아도 재고 서버 패킷까지 `::/0`으로 간다. 송신 전용 IGW는 IPv4로 변환해 주지 않는다. 이름은 풀리는데 재고 서버만 연결되지 않으면 실제로 선택한 목적지 주소와 경로를 함께 확인한다.

## 실무 관점

### 주문 앱과 DB의 경로를 나눈다

인터넷용 애플리케이션 로드 밸런서(ALB)가 프라이빗 서브넷의 주문 앱으로 직접 전달한다. 앱은 ALB 보안 그룹을 출발지로 지정해 앱 포트를 허용한다. RDS의 DB 서브넷 그룹은 인터넷으로 향하는 경로가 없는 별도 서브넷들로 구성한다. VPC 바깥으로 가는 경로가 전혀 없는 서브넷을 격리 서브넷(isolated subnet)이라 한다.

먼저 **주문 앱용** 서브넷을 계산한다. 일반 IPv4 서브넷 하나를 `/27`로 만들면 `32 − 5 = 27`개를 할당할 수 있다. 같은 대역을 두 AZ에 `/28`씩 나눠 서브넷을 만들면 각각 `16 − 5 = 11`개다. AZ-a에 12개가 필요할 때 AZ-b에 빈 주소가 많아도 AZ-a의 부족분을 채울 수 없다.

**ALB용** 서브넷에는 별도 조건이 있다. AWS는 일반 가용 영역 두 곳 이상에서 각각 `/27` 이상의 주소 공간과 빈 IP 8개 이상을 확보하도록 안내한다. 두 조건을 AZ별로 확인한다.

| ALB용 후보 | 빈 IP | 확장에 필요한 조건 |
|---|---:|---|
| 빈 `/28` | 11개 | 주소 공간이 작음 |
| `/27`에서 20개 사용 | 7개 | 빈 IP 부족 |
| `/27`에서 19개 사용 | 8개 | 두 조건 충족 |

### Endpoint의 경로와 인가를 따로 확인

주문 앱이 같은 리전의 S3 객체를 읽는다. DNS 조회에서 서비스의 공개 주소가 보이면 NAT로 나간 것일까? **주소만으로는 알 수 없다.** 어떤 엔드포인트를 썼는지부터 확인한다.

- **게이트웨이 엔드포인트**는 리전별 S3 주소 목록(prefix list)을 향한 경로를 앱 서브넷의 라우팅 테이블에 추가한다. 이 경로가 NAT 기본 경로보다 구체적이면 S3의 공개 주소로 보내도 게이트웨이 엔드포인트를 탄다. 이때 엔드포인트 자체의 추가 요금과 NAT 처리 요금은 없다.
- **인터페이스 엔드포인트**는 ENI의 사설 주소로 연결한다. 서비스 기본 이름을 쓰면 프라이빗 DNS와 VPC의 DNS 호스트 이름·DNS 확인 설정을 살핀다. ENI의 보안 그룹, 엔드포인트 시간과 데이터 처리 비용도 확인한다.

#### 같은 S3 이름의 응답이 회사와 VPC에서 다르면?

미국 동부 버지니아 북부 리전(`us-east-1`)의 VPC에 S3 엔드포인트를 두 종류 모두 만들었다. 앱 서브넷에는 게이트웨이 엔드포인트 경로가 있다. 사내 DNS는 S3 질의를 VPC의 Route 53 Resolver 인바운드 엔드포인트로 전달한다.

두 곳에서 같은 `s3.us-east-1.amazonaws.com`의 IPv4 주소를 조회한다. 인터페이스 엔드포인트의 프라이빗 DNS는 켜고, 적용 범위를 **인바운드 질의로만 제한**하는 옵션(`PrivateDnsOnlyForInboundResolverEndpoint`)을 바꾼 예다.

| 인바운드로 제한 | VPC 안의 앱 | 사내 앱 |
|---|---|---|
| 켬 | 공개 IP → 게이트웨이 | 사설 IP → 인터페이스 |
| 끔 | 사설 IP → 인터페이스 | 사설 IP → 인터페이스 |

둘째 행에서는 VPC 내부 요청에도 인터페이스 엔드포인트의 데이터 처리 비용이 든다. 같은 이름을 조회해도 **누가 어느 리졸버에 질의했는지**에 따라 실제 목적지와 비용이 달라진다.

#### S3의 응답이 돌아왔는가?

연결 시간이 초과되면 DNS와 실제로 선택한 주소, 경로 및 보안 규칙을 확인한다. 서비스에서 `AccessDenied`가 돌아오면 사용한 자격 증명과 IAM·리소스·엔드포인트 정책을 함께 본다. S3에서는 [[클라우드 IAM 최소 권한 원칙#파일이 없는데도 403이 나오는 경우|목록 권한이 없으면 존재하지 않는 키에도 403이 오는 경우]]가 있다.

엔드포인트 정책은 그 경로의 접근을 추가로 제한한다. 정책을 지원하는 서비스에서 따로 지정하지 않으면 기본 정책은 전체 접근을 허용한다. 모든 서비스가 이 정책을 지원하지는 않는다. 특정 엔드포인트 경로만 허용해야 한다면 리소스 정책의 VPC·엔드포인트 조건과 그 밖의 접근 경로를 함께 검토한다.

### 연결 차단은 기존 세션과 새 연결을 모두 확인한다

EC2 Security Group이 연결 추적(connection tracking) 중인 기존 흐름은 허용 규칙을 좁혀도 타임아웃 전까지 계속 통신할 수 있다. AWS에서 추적하지 않는 흐름은 규칙 변경 시 즉시 끊길 수 있다. 차단 여부는 기존 커넥션 풀의 재사용 요청과 새 연결로 각각 확인한다.

기존 연결을 즉시 끊어야 한다면 AWS는 상태 비저장 NACL에서 해당 트래픽을 차단하는 방법을 안내한다. 서브넷 경계에 영향을 주므로 같은 서브넷의 다른 워크로드와 응답 경로까지 검토한다. VPC의 Route 53 Resolver와 주고받는 DNS 트래픽은 Security Group으로 필터링할 수 없으며, DNS 정책이 필요하면 Route 53 Resolver DNS Firewall의 적용 범위를 확인한다.

### 중간 장비를 통과하는 보안 그룹 참조

같은 VPC에서도 서로 다른 서브넷의 인스턴스 사이를 검사 장비(middlebox)로 라우팅하면 상대 인스턴스의 보안 그룹을 참조하는 것만으로는 통신이 허용되지 않는다. AWS VPC 문서는 이 경로에서 양쪽 보안 그룹이 상대의 사설 IP나 상대 서브넷의 CIDR을 기준으로 필요한 트래픽을 허용하도록 안내한다. 경로를 바꾼 뒤에는 검사 장비의 주소 변환 여부와 반환 경로까지 대조한다.

## 심화 Q&A

### Q. 퍼블릭 서브넷이면 인터넷에 바로 연결될까?
퍼블릭 서브넷의 EC2도 사설 IPv4만으로는 IGW를 통해 인터넷과 직접 IPv4 통신을 할 수 없다. 목적지로 가는 IGW 경로와 퍼블릭 IPv4 주소 또는 탄력적 IP, 통신을 허용하는 보안 규칙이 모두 필요하다. 서브넷에 `0.0.0.0/0 → IGW`가 있어도 사설 IPv4만 가진 인스턴스에는 이 주소 변환이 생기지 않는다.

### Q. NAT 없이 같은 리전의 S3에 접근하려면?

같은 리전의 S3 버킷이라면 앱 서브넷의 라우팅 테이블에 S3 게이트웨이 엔드포인트를 연결하고 객체를 읽을 권한을 확인한다. 경로 전환 시 기존 TCP 연결이 끊길 수 있다. 피어링·Transit Gateway·온프레미스 연결 너머의 클라이언트는 이 엔드포인트를 공유할 수 없으므로 인터페이스 엔드포인트 등 다른 경로를 검토한다.

듀얼 스택 서브넷에서 **IPv4 전용** 게이트웨이 엔드포인트를 쓰며 S3의 듀얼 스택 이름을 조회한다고 하자. DNS 응답으로 A와 AAAA를 모두 받았다. 앱이 택한 주소에 따라 경로가 달라진다.

| 선택한 주소 | 적용되는 경로 |
|---|---|
| A · IPv4 | 같은 리전 S3의 IPv4 엔드포인트 경로 |
| AAAA · IPv6 | 별도 IPv6 경로. 없으면 연결 실패 |

IPv6까지 엔드포인트로 보내려면 엔드포인트의 IP 주소 유형, DNS 레코드 설정과 실제 라우팅 테이블을 함께 확인한다.

### Q. A와 B, B와 C가 피어링하면 A에서 C로 갈 수 있을까?
두 피어링만으로는 주문 VPC A에서 공용 서비스 VPC B를 거쳐 분석 VPC C로 갈 수 없다. 각 연결은 직접 피어링한 두 VPC 사이에서만 트래픽을 전달한다.

```mermaid
flowchart TD
    accTitle: A와 C가 B의 피어링으로 연결되지 않는 예
    accDescr: 주문 A와 공용 서비스 B가 피어링하고, B와 분석 C도 피어링한다. A와 C 사이에는 직접 연결이 없으며 B를 경유할 수 없다.
    A["주문 VPC A"] <-->|"피어링"| B["공용 서비스 VPC B"]
    B <-->|"피어링"| C["분석 VPC C"]
    A -. "직접 연결 없음" .- C
```

A와 C 사이가 필요하면 두 VPC를 직접 피어링하거나 Transit Gateway 등 중계를 지원하는 구조의 라우팅을 설정한다. VPC가 N개이고 모든 쌍을 직접 피어링하면 연결은 `N(N−1)/2`개다. A·B·C 세 개면 3개, D까지 네 개면 기존 연결 3개에 D와 연결할 3개를 더해 6개다.

### Q. 보안 그룹이 허용한 응답을 NACL이 막을 수 있을까?
보안 그룹이 추적 중인 연결의 응답을 허용해도 서버 서브넷의 NACL 송신 규칙에서 응답을 거부할 수 있다.

클라이언트가 임시 포트 51000과 51001에서 서버의 HTTPS 포트 443으로 각각 연결한다. [[NAT와 방화벽 기초#Q. 보안 그룹과 NACL의 응답 규칙은 어떻게 다를까?|요청과 응답의 목적지 포트]]를 서버 서브넷에서 비교해 보자.

```text
요청  클라이언트        서버
      51000  ───────→  443
      51001  ───────→  443

응답  클라이언트        서버
      51000  ←───────  443
      51001  ←───────  443
```

수신 규칙은 두 요청을 허용한다. 송신 규칙 100은 클라이언트 대역의 TCP 포트 49152~65535를 허용한다. 같은 대역의 51000만 거부하는 규칙을 하나 더 두고 **거부 규칙 번호만** 바꿨다. 다른 일치 규칙은 없다.

| 거부 규칙 | 51000으로 응답 | 51001로 응답 |
|---|---|---|
| 90 | 90에서 거부 | 100에서 허용 |
| 110 | 100에서 허용 | 100에서 허용 |

두 번째 행에서는 두 응답 모두 규칙 100과 먼저 일치해 110까지 가지 않는다. 위 임시 포트 범위는 예시다. 같은 클라이언트에서 연결마다 결과가 갈리면 실제로 선택된 임시 포트와 처음 일치한 규칙을 대조한다.

### Q. Lambda는 언제 VPC에 연결하는가?
RDS, ElastiCache처럼 VPC에서만 접근 가능한 리소스를 직접 호출해야 하면 함수를 VPC에 연결한다. 공용 API만 호출하면 기본 Lambda 네트워크로 충분한지, 조직의 네트워크 통제 요건은 무엇인지 본다.

- **외부 결제 API**로 IPv4를 보내려면 프라이빗 서브넷에서 퍼블릭 NAT와 IGW로 이어지는 경로를 구성한다. Lambda를 퍼블릭 서브넷에 연결해도 퍼블릭 IP가 할당되지 않는다. IPv6 송신은 선택한 모든 서브넷의 듀얼 스택 구성과 Lambda의 송신 허용 설정, IPv6 경로를 확인한다.
- **AWS 서비스**는 지원되는 VPC 엔드포인트로 접근할 수 있다. 이 경로로 외부 결제 API까지 호출할 수는 없다.
- **필요한 IP 수**는 호출 수와 다르다. 같은 계정에서 서브넷과 보안 그룹 조합이 같은 함수들은 Hyperplane ENI를 공유할 수 있다. 이 인터페이스 하나는 최대 65,000개의 연결·포트를 지원한다.

### Q. IP가 남았는데 왜 EKS·ECS 배치가 막힐까?

EKS의 IPv4 접두사 위임은 온전히 빈 주소 블록을 요구한다. ECS의 `awsvpc` 태스크는 호스트에 네트워크 인터페이스를 더 연결할 수 있어야 한다.

#### EKS에서 남은 주소 30개가 두 블록에 흩어져 있다면

Linux 노드의 Amazon VPC CNI 1.9.0 이상에서 IPv4 접두사 위임(prefix delegation)을 사용한다. ENI에 할당하는 `/28` 접두사 하나에는 연속된 주소 16개가 필요하다. 앞서 `/28`로 **별도 서브넷을 만들었을 때**와 달리 여기서는 기존 `10.0.11.0/24` 서브넷 안에서 접두사를 찾는다.

후보가 `10.0.11.64/28`과 `10.0.11.80/28`뿐이라고 하자. 두 경우 모두 남은 주소는 30개다. 표에는 마지막 옥텟만 적었다.

| 사용 중인 주소 | 64~79 중 빈 주소 | 80~95 중 빈 주소 | 빈 접두사 |
|---|---:|---:|---:|
| 67, 84 | 15개 | 15개 | 0개 |
| 67, 68 | 14개 | 16개 | 1개 |

첫 행에서도 **68부터 83까지 16개가 연속으로 비어 있다.** 하지만 79와 80 사이에 `/28` 경계가 있다. 두 블록에 각각 사용 중인 주소가 하나씩 있어 접두사 할당이 `InsufficientCidrBlocks`로 실패할 수 있다. 둘째 행은 `10.0.11.80/28` 전체가 비어 있다.

접두사용 CIDR 예약은 이미 사용 중인 주소를 회수하지 않으므로 공간이 흩어지기 전에 확보한다. Pod IP를 같은 VPC의 다른 서브넷에서 받으려면 사용자 지정 네트워킹(custom networking)과 서브넷별 `ENIConfig` 설정을 함께 검토한다.

#### ECS에서 세 번째 태스크가 들어갈 자리는 어디일까?

AWS가 제시하는 Linux `c5.large` 인스턴스 한 대의 한도를 사용한다. 이 예에서 CPU·메모리·서브넷 주소는 충분하고, 모든 태스크가 `awsvpc` 모드로 각자 ENI를 하나씩 쓴다.

```text
기본
  한도 3 − 기본 1
  → 태스크 2개

ENI 트렁킹 적용
  한도 12 − 기본 1 − 트렁크 1
  → 태스크 10개
```

기본 구성은 세 번째 태스크에 연결할 ENI가 없다. 지원하는 환경에서 계정 설정 `awsvpcTrunking`을 켠 **뒤에 새로 시작한** 인스턴스에 늘어난 한도가 적용된다. 이미 실행 중인 호스트에는 그대로 두 개만 들어간다.

## 관련 개념
- [NAT와 방화벽 기초](../../네트워크/네트워크%20운영/NAT와%20방화벽%20기초.md) — 두 연결의 응답을 원래 호스트로 되돌릴 때 쓰는 포트 매핑을 확인한다.
- [VPN 기초](../../네트워크/네트워크%20보안/VPN%20기초.md) — 온프레미스와 VPC 사이에서 인터넷을 지나는 IPsec 터널과 전용 회선의 경로를 비교한다.
- [AWS 핵심 컴퓨트와 네트워크 서비스](AWS%20핵심%20컴퓨트와%20네트워크%20서비스.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md)

## 참고 자료

### 서브넷 주소와 경로 선택

- [AWS VPC 서브넷 유형](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) · [IPv4 주소 계산](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html) — 퍼블릭·프라이빗·격리 서브넷의 경로와 일반 IPv4 서브넷의 예약 주소.
- [AWS VPC 경로 우선순위](https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html) — 최장 접두사와 같은 CIDR의 정적·전파 경로 우선순위.
- [AWS Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) — IPv4 주소·라우팅·보안 그룹 조건.

### 보안 그룹과 네트워크 ACL·로그

- [VPC Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) — ENI별 허용 규칙과 연결 상태.
- [AWS VPC 보안 그룹 규칙](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html#security-group-referencing) — 보안 그룹 참조와 검사 장비를 경유하는 인스턴스 사이의 허용 조건.
- [EC2 Security Group 연결 추적](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) — 기존 추적 흐름, 미추적 흐름의 규칙 변경 반응, NACL 차단 및 Route 53 Resolver 예외.
- [VPC 네트워크 ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) · [클라이언트의 임시 포트](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html#nacl-ephemeral-ports) — 서브넷 경계의 송수신 규칙 평가 순서, 클라이언트별 포트 범위와 응답 목적지.
- [VPC Flow Logs 예제](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-records-examples.html) · [Flow Logs 필드 정의](https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html#flow-logs-fields) — zonal·regional NAT의 관측 주소, `resource-id`와 기록 상태.

### VPC 연결과 외부 통신

- [VPC 피어링](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) — 대역이 겹치는 VPC 및 제3의 VPC를 통한 중계의 제약.
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) · [연결 조건](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-getting-started-console.html) — 중앙 라우팅과 동일 CIDR의 전파 제약.
- [Direct Connect Encryption](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html) — 기본 전송 방식과 MACsec·VPN의 적용 구간.
- [AWS NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) — 퍼블릭·사설 NAT의 주소 변환.
- [AWS Regional NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html) — 자동·수동 모드, AZ 확장 지연, 사설 NAT 제약, 전환 시 연결 초기화.
- [AWS DNS64와 NAT64](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html) · [송신 전용 인터넷 게이트웨이](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html) — DNS 합성 주소와 IPv6 기본 경로의 전달 대상.

### 엔드포인트와 경로별 비용

- [AWS Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) — S3와 DynamoDB의 경로, 추가 요금 여부와 IPv4 전용 엔드포인트에 대한 AAAA 응답 처리.
- [AWS Interface Endpoint 설정](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html) — AWS Interface Endpoint의 private DNS 전제.
- [Endpoint policy](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) — AWS endpoint policy 기본 허용·서비스별 지원·다른 인가 정책과의 관계.
- [Amazon S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) · [S3 인터페이스 엔드포인트](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html) — 같은 리전의 버킷 경로, VPC 외부의 접근 제한과 인바운드 전용 프라이빗 DNS 설정.
- [VPC 요금](https://aws.amazon.com/vpc/pricing/) · [PrivateLink 요금](https://aws.amazon.com/privatelink/pricing/) — NAT와 인터페이스 엔드포인트의 시간·데이터 처리 요금.

### Lambda·EKS·ECS의 주소와 연결

- [Lambda VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — 서브넷과 보안 그룹에 따른 Hyperplane ENI 공유와 연결 수.
- [인터넷 접근](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html) — Lambda VPC의 private subnet NAT/IGW 경로·선택적 dual-stack IPv6 송신.
- [EKS IPv4 Prefix Mode](https://docs.aws.amazon.com/eks/latest/best-practices/prefix-mode-linux.html) · [서브넷 CIDR 예약](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-cidr-reservation.html) — Linux의 Amazon VPC CNI 1.9.0 이상에서 연속된 `/28` 할당과 기존 주소의 유지.
- [VPC CNI Custom Networking](https://docs.aws.amazon.com/eks/latest/userguide/cni-custom-network.html) · [ENIConfig 구성](https://docs.aws.amazon.com/eks/latest/userguide/cni-custom-network-tutorial.html) — 같은 VPC 안의 Pod용 서브넷 설정.
- [ECS Linux 인스턴스의 ENI 한도](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-instance-eni.html) — `c5.large`의 태스크 수 계산과 트렁킹 적용 시점.
