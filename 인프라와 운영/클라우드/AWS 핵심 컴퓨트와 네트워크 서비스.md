---
category: "인프라와 운영/클라우드"
tags: ["operations", "aws", "ec2", "lambda", "elb", "컴퓨트"]
updated: 2026-12-01
---

# AWS 핵심 컴퓨트와 네트워크 서비스

## 핵심 정의
AWS에서 애플리케이션을 운영할 때는 코드를 어디서 실행하는지와 사용자의 요청이 그곳까지 어떻게 도달하는지를 함께 정한다. EC2(Elastic Compute Cloud)는 가상 서버를 제공한다. ECS(Elastic Container Service)와 EKS(Elastic Kubernetes Service)는 컨테이너 배치를 조정하고, Fargate는 컨테이너가 실행될 서버 관리 부담을 줄인다. Lambda는 함수를 호출 단위로 실행한다.

네트워크 경로에서는 Route 53으로 이름을 찾고, CloudFront나 Elastic Load Balancing(ELB) 같은 구성 요소를 거쳐 애플리케이션에 도달할 수 있다. Direct Connect·Transit Gateway 같은 구성 요소는 사설망과 연결하거나 네트워크 사이의 경로를 잇는 데 쓰인다.

## 동작 원리 / 구조

### 컨테이너 배치와 실행 환경

예를 들어 주문 API를 컨테이너로 띄운다면 먼저 컨테이너를 배치할 서비스(ECS 또는 EKS)를 선택한다. 그다음 컨테이너가 실제로 동작할 실행 환경을 고른다.

```mermaid
flowchart LR
    accTitle: 주문 컨테이너를 배치하는 서비스와 실행 환경
    accDescr: ECS는 태스크를, EKS는 Pod를 배치한다. 지원되는 구성에서 실행 환경으로 EC2 또는 Fargate를 선택할 수 있다.
    App[주문 API 컨테이너] --> ECS[ECS에서 태스크 배치]
    App --> EKS[EKS에서 Pod 배치]
    ECS --> EC2[EC2 인스턴스에서 실행]
    EKS --> EC2
    ECS --> Fargate[Fargate에서 실행]
    EKS --> Fargate
```

그림에 표시한 두 가지 실행 환경은 두 서비스가 공통으로 지원하는 예다. ECS Managed Instances처럼 서비스별로 제공되는 추가 선택지도 있다. 가상 서버에서 프로세스를 직접 운영하면 EC2, 이벤트로 함수를 실행하는 모델을 택하면 Lambda를 검토한다.

- EC2: 게스트 OS와 애플리케이션을 관리하며 물리 인프라·가상화는 AWS가 담당. 인스턴스 패밀리(범용 M, 컴퓨트 최적화 C, 메모리 최적화 R, 가속 컴퓨팅 P/G 등)와 세대(예: C7g, M7i, R8g)로 구분되며, Graviton4(Arm 기반 C8g/M8g/R8g)와 Graviton5를 구분한다. M9g/M9gd의 Graviton5 GA는 2026-06-10 발표로 확인했으며 리전·규모별 제공 여부를 조회해야 한다. 인텔/AMD 기반 x86 인스턴스와 Arm 기반 Graviton 인스턴스는 동일 워크로드에서도 가격 대비 성능 차이가 커서 신규 구축 시 Graviton 우선 검토가 일반적이다.
- 구매 옵션: On-Demand(온디맨드, 사용한 만큼 과금), Reserved Instance/Savings Plans(1~3년 약정 할인), Spot Instance(유휴 용량을 저가로, 회수 가능성 있음). 상시 운영 서버는 Savings Plans, 배치/비동기 워커는 Spot이 비용 효율적이다.
- ECS는 AWS 자체 스케줄러를 사용하고, EKS는 쿠버네티스(Kubernetes) API로 워크로드를 정의한다. Fargate를 선택하면 AWS가 실행 인프라를 관리한다. 컨테이너 이미지의 패치, IAM 권한, 태스크·Pod와 리소스 설정은 운영자가 관리한다.
- Lambda는 이벤트에 응답해 함수를 실행한다. 한 번의 함수 실행은 최대 15분이다. 처음 환경을 준비하는 콜드 스타트(cold start), 동시에 실행할 수 있는 수, 여러 호출에 걸친 대기 필요성을 따로 본다.

### 트래픽 경로 (인터넷 → 애플리케이션)
```mermaid
flowchart TD
    accTitle: DNS 조회 뒤 주문 요청이 ALB 대상에 이르는 경로
    accDescr: 클라이언트는 Route 53으로 이름을 확인한다. HTTPS 요청은 CloudFront를 거쳐 필요할 때 오리진 ALB로 가며 리스너 규칙이 대상 그룹을 선택한다.
    User[클라이언트] -.DNS 질의.-> DNS[Route 53]
    User -->|HTTPS 요청| CF[CloudFront]
    CF -->|오리진 요청| ALB[ALB]
    ALB --> TG["리스너 규칙으로<br/>대상 그룹 선택"]
    TG --> IP["IP<br/>태스크"]
    TG --> EC2["인스턴스<br/>EC2"]
    TG --> Fn["함수<br/>Lambda"]
```

Route 53은 이름을 해석한다. CloudFront가 캐시에서 응답할 수 없거나 캐싱을 사용하지 않으면 오리진인 ALB에 요청을 보낸다. ALB는 리스너 규칙에 맞는 대상 그룹을 고르고 그 그룹에 등록된 대상으로 전달한다. 그림의 세 갈래는 그룹을 만들 때 선택하는 대상 유형(`ip`, `instance`, `lambda`)이다. 그룹 하나에는 한 유형만 등록하며, ECS 태스크 IP와 EC2 인스턴스는 각 유형의 예다.
- ALB(Application Load Balancer)는 L7의 HTTP·HTTPS 요청을 호스트와 경로에 따라 보낸다. WebSocket도 지원한다.
- NLB(Network Load Balancer): L4(TCP/UDP), 초저지연·고정 IP 필요 시, 정적 IP나 TLS passthrough가 필요한 gRPC 서비스 등에 사용.
- GWLB(Gateway Load Balancer): L3 트래픽을 방화벽/IDS 같은 어플라이언스로 투명하게 우회시키는 용도. Geneve 캡슐화로 원본 패킷을 전달한다.
- Route 53: DNS뿐 아니라 헬스체크 기반 장애 조치(failover), 지연 시간 기반 라우팅(latency-based routing), 가중치 라우팅(weighted routing) 등 트래픽 정책을 제공.
- CloudFront: 엣지 캐싱, TLS 종료(termination), Origin Shield로 오리진 부하 감소.

ALB도 gRPC target group을 지원하므로 gRPC라는 이유만으로 NLB를 선택하지 않는다. NLB의 TCP listener는 TLS passthrough, TLS listener는 TLS termination에 사용한다. CloudFront origin-facing prefix list는 다른 고객의 CloudFront도 포함하므로 자기 distribution 인증을 대신하지 않는다. VPC Origins는 조회 문서에서 gRPC를 지원하지 않는 등 기능·리전 제약이 있다.

## 실무 관점
- 상시 트래픽이 있고 지연에 민감한 API 서버는 EC2/ECS + ALB 조합이 기본값이고, 트래픽이 간헐적이거나 이벤트 기반(파일 업로드 처리, 배치 트리거)이면 Lambda가 비용 효율적이다. 다만 Lambda는 실행 시간·메모리·동시성 한도가 있어 장시간 스트리밍이나 대용량 배치에는 부적합하다.
- ECS와 EKS 선택은 조직의 쿠버네티스 숙련도가 갈림길이다. 이미 온프레미스에서 K8s를 운영 중이면 EKS로 이식성을 확보하고, 신규 팀이거나 운영 부담을 줄이고 싶으면 ECS(특히 Fargate 조합)가 학습 비용이 낮다.
- Auto Scaling Group(ASG)과 ALB 대상 그룹(target group)을 함께 쓸 때는 대상 등록 직후부터 실제 요청을 처리할 준비가 될 때까지의 시간을 확인한다. ALB는 새 대상의 최초 헬스체크 성공 후 트래픽을 보낼 수 있다. 대상 등록 해제(deregistration)는 새 요청의 배정을 멈추고 진행 중 요청에 최대 deregistration delay만큼 시간을 준다. 앱이 그 전에 진행 중 연결을 끊으면 클라이언트는 5xx를 받을 수 있다. 등록 해제 시점, 앱 종료 신호, 장기 요청 종료 시점을 부하 중에 대조한다.
- Spot 중단 알림은 보통 2분 전이지만 best effort이며 hibernation은 즉시 시작되어 2분 유예가 없다. 따라서, 상태를 갖지 않는(stateless) 워커나 체크포인팅이 가능한 배치 등에 적용하고 알림 없이 장애가 나도 복구할 수 있어야 한다. 세션을 물고 있는 서비스에 무분별하게 적용하면 사용자 요청이 끊기는 장애로 이어진다.
- Lambda 콜드 스타트는 VPC 내부 리소스(RDS 등)에 연결할 때 ENI(Elastic Network Interface) 생성 지연으로 특히 커졌던 과거 이슈가 있었으나, Hyperplane ENI 공유 방식 개선으로 상당히 완화되었다. 그래도 초저지연이 필요한 동기 API 경로에는 프로비저닝된 동시성(provisioned concurrency)을 고려한다.
- CloudFront 캐시 무효화(invalidation)는 비용과 지연이 있으므로, 정적 자산에 버전이 붙은 파일명을 사용하고 응답을 실제로 바꾸는 쿼리/헤더만 cache key에 반영한다. 무분별한 key 확장은 hit ratio를 낮춘다.

### ALB 헬스체크와 대상 그룹 간 전환

| 하나의 대상 그룹에서 확인한 상태 | ALB의 선택 |
|---|---|
| 등록된 대상 일부만 비정상 | 정상인 대상으로 라우팅 |
| 등록된 대상이 모두 비정상 | fail-open으로 비정상 대상에도 라우팅할 수 있음 |
| 등록된 대상이 하나도 없음 | 해당 그룹에서 고를 대상이 없어 503이 발생할 수 있음 |

공유 DB 장애로 모든 헬스체크가 실패해도 앱이 요청을 계속 받을 수 있다. 이때 앱이 처리 가능한 경로와 빠르게 실패시킬 경로를 정한다.

가중치가 있는 리스너 규칙에서 카나리 그룹이 비거나 비정상 대상만 남아도 ALB는 정상 그룹으로 자동 전환하지 않는다. 배포 자동화에 정상 그룹으로 되돌리는 조건과 규칙 변경을 포함한다. 장애를 조사할 때는 그룹별 `HealthyHostCount`와 대상 상태를 확인하고 ALB 자체의 `HTTPCode_ELB_5XX_Count`와 대상이 반환한 `HTTPCode_Target_5XX_Count`를 대조한다. 등록 대상이 없으면 `HealthyHostCount`가 보고되지 않으므로 알람의 결측 데이터 처리도 확인한다.

### 가용 영역별 대상 용량과 교차 영역 부하 분산

AWS ELB에서 교차 영역 부하 분산(cross-zone load balancing)을 켜면 로드밸런서 노드가 활성화된 가용 영역(AZ)의 대상에 분산할 수 있다. 끄면 같은 AZ의 대상만 사용한다. ALB는 로드밸런서 수준에서는 항상 켜져 있고 대상 그룹 수준에서 끌 수 있다. NLB와 GWLB는 로드밸런서 수준에서 기본이 꺼져 있다. NLB의 `instance`·`ip` 대상 그룹은 설정을 재정의할 수 있으며 `alb` 대상 그룹은 NLB 설정을 따른다.

ALB 대상 그룹에서 교차 분산을 끈 예다. AZ-a와 AZ-b에 각각 초당 120건이 들어오고, 각 영역 안에서 같은 비용의 요청을 균등하게 나눈다고 하자. AZ-a에 정상 대상이 1대면 그 1대가 초당 120건을 받는다. AZ-b에 3대가 있으면 각 대상은 40건을 받는다. 전체 평균인 대상당 60건만 보면 AZ-a의 부하를 놓친다. 영역별 유입량과 정상 대상 수를 같이 본다. NLB의 교차 분산을 켤 때는 AZ 간 데이터 전송 비용도 검토한다.

### Lambda 동시성 예약과 실행 환경 사전 초기화를 구분한다

예약된 동시성(reserved concurrency)은 함수가 사용할 동시 실행 몫을 확보하면서 그 함수의 최대 동시 실행 수도 제한한다. 실행 환경을 미리 초기화하는 설정은 아니므로 콜드 스타트 해결책으로만 적용하지 않는다. 하위 DB·API를 보호하려고 상한을 낮추면 호출 경로에 따라 스로틀링·대기·재시도가 늘 수 있어 함께 관측한다.

프로비저닝된 동시성(provisioned concurrency)은 지정한 버전이나 별칭(alias)의 실행 환경을 미리 준비한다. `$LATEST`에는 적용할 수 없으며 호출 대상도 설정한 버전/별칭을 가리켜야 한다. 이 용량을 넘으면 허용된 전체 동시성 안에서 on-demand 실행으로 넘어갈 수 있어 콜드 스타트가 다시 나타날 수 있다. 사전 준비 용량과 함수 상한을 별도로 보고, 배포 시 별칭이 이동한 뒤에도 실제 호출 경로가 준비된 환경을 사용하는지 확인한다.

### 한 시간 뒤에 재개하는 Lambda 작업

주문 42를 기록하고 한 시간 뒤 알림을 만드는 작업을 생각해 보자. Lambda Durable Functions에서는 완료된 단계의 결과를 체크포인트에 남긴다. SDK의 대기(`wait`)에서 실행을 중단하고, 나중에 핸들러를 다시 시작해 완료된 단계를 재사용할 수 있다. **호출 한 번의 한도는 15분**이고, 직접 비동기 호출한 durable execution의 전체 경과 시간은 최대 1년까지 설정할 수 있다. 동기 호출이나 함수 URL을 쓰려면 전체 실행 시간 제한을 30분 이하로 설정해야 한다.

JavaScript SDK 3.2.0의 로컬 예에서 두 단계는 실제 DB 기록·알림 전송을 대신해 호출 횟수와 결과만 남겼다. 테스트 러너 1.4.0의 가상 시계로 한 시간을 건너뛴 결과다.

<details>
<summary>주문 기록 → 한 시간 대기 → 알림 생성. 핸들러가 다시 시작되면 첫 단계도 다시 실행될까?</summary>

핸들러에는 두 번 진입했다. 주문 기록 단계는 한 번 실행됐고, 재개할 때는 저장한 결과 42를 읽었다. 알림 생성 단계도 한 번 실행되어 `reminder-42`를 반환했다.

</details>

위 결과는 첫 단계의 완료를 기록한 뒤 대기한 경우다. 기본 단계에서 외부 쓰기가 끝난 직후 결과를 기록하기 전에 중단되면 그 단계가 다시 실행될 수 있다. 결제나 발송에는 [[멱등성 키 설계|같은 주문을 다시 처리할 때의 결과]]를 정한다.

### Lambda의 재시도 주체는 호출 방식에 따라 달라진다

Lambda의 직접 동기 호출은 호출자가 응답을 받아 재시도 여부를 결정한다. Lambda 내부 큐를 사용하는 비동기 호출에서는 함수 오류에 기본 두 번을 추가로 시도한다. 스로틀링(429)이나 서비스 오류(5xx)는 기본 최대 6시간 동안 큐에서 재시도할 수 있다. 함수가 성공 응답을 반환했어도 이벤트가 중복 전달될 수 있으므로 업무 단위로 중복을 처리한다.

SQS 이벤트 소스 매핑은 SQS에서 배치를 읽는다. 기본 설정에서는 배치 처리에 실패하면 가시성 제한 시간(visibility timeout)이 지난 뒤 성공했던 메시지까지 다시 처리될 수 있다. 부분 배치 응답(`ReportBatchItemFailures`)을 켜면 실패한 항목을 지정할 수 있다. FIFO 큐에서는 순서를 지키기 위해 첫 실패 이후 처리하지 않은 항목도 함께 돌려준다. 재시도·격리 설정은 호출 방식에 맞추고, 메시지 전달과 업무 효과의 경계는 [[멱등성과 메시지 순서 보장]]을 참고한다.

## 심화 Q&A

### Q. ALB와 NLB 중 어떤 것을 선택할지 판단 기준은?
A. HTTP 경로·호스트 라우팅, 인증 통합(Cognito), WebSocket에는 ALB를 검토한다. 고정 IP나 TCP/UDP 전달이 필요하면 NLB를 검토한다. 예를 들어 TLS를 백엔드에서 종료하려면 NLB의 TCP 리스너로 암호화된 연결을 전달할 수 있다.

고정 IP와 HTTP 경로 라우팅을 함께 쓰려면 NLB의 TCP 리스너가 ALB를 대상으로 하는 TCP 대상 그룹에 전달하도록 구성한다. 두 로드 밸런서는 같은 계정·VPC에 있어야 하며, 대상 그룹 포트는 ALB 리스너 포트와 일치해야 한다. NLB의 HTTP/HTTPS 헬스체크는 ALB를 거쳐 대상까지 도달하므로 해당 경로의 정상 응답을 확인한다.

### Q. ECS Fargate와 EC2 기반 ECS의 트레이드오프는?
A. Fargate는 서버 관리(패치, 용량 계획, 스케일링 인프라)를 AWS에 위임하는 대신 자원 조합·할인·가동률에 따라 비용 구조가 다르며, 인스턴스 레벨 커스터마이징(특정 GPU, 커널 파라미터 튜닝, 로컬 캐시 데몬)이 제한적이다. 트래픽 변동이 크고 운영 인력이 적은 조직은 Fargate가 총소유비용(TCO) 관점에서 유리할 수 있고, 대규모로 안정적인 트래픽이 있고 인스턴스당 밀도를 최적화하고 싶은 조직은 EC2 기반이 유리하다.

### Q. Lambda의 동시성 제한이 걸렸을 때 왜 특정 요청만 실패하는가?
함수의 예약된 동시성이 10이고 호출하는 별칭의 프로비저닝된 동시성이 4라고 하자. 다른 호출이 없고 요청이 동시에 실행되는 예다.

| 사용 중인 환경 | 다음 동기 호출 |
|---|---|
| 사전 준비한 4개가 모두 사용 중 | 함수 상한까지 여유가 있다. 온디맨드 환경에서 실행될 수 있다. |
| 함수의 10개가 모두 사용 중 | 빈 자리가 없어 스로틀링된다. 동기 호출자는 429를 받을 수 있다. |

4를 넘으면 초기화 지연이 생길 수 있고, 10에 도달하면 새 호출의 수락 여부가 달라진다. 비동기 호출의 대기·재시도는 [[#Lambda의 재시도 주체는 호출 방식에 따라 달라진다|호출 방식별 흐름]]에서 확인한다. 예약 몫이 없는 함수는 계정의 리전별 공용 동시성 풀도 확인한다.

### Q. Spot Instance를 상용 서비스에 안전하게 쓰려면 어떤 설계가 필요한가?
A. On-Demand와 Spot을 혼합하고 여러 인스턴스 유형·가용 영역에 분산해 특정 Spot 풀에 대한 의존도를 줄인다. 중단 알림을 받으면 새 요청을 줄이고 처리할 작업을 옮긴다. EC2의 중단 알림은 도착하지 않을 수 있으며, 최대 절전 모드(hibernate)가 시작되면 즉시 중단된다. 알림 없이 인스턴스가 사라져도 복구할 수 있게 세션을 외부에 저장하고 재시작 가능한 작업은 완료 지점을 기록한다.

### Q. CloudFront와 ALB를 함께 쓸 때 오리진 검증(origin verification)이 왜 필요한가?
A. CloudFront의 캐시·WAF 정책이 모든 요청에 적용되도록 오리진에 직접 닿는 경로를 제한한다. 인터넷 공개 ALB에서는 관리형 프리픽스 목록 `com.amazonaws.global.cloudfront.origin-facing`으로 CloudFront 오리진 주소 범위를 허용하고, ALB 리스너에서 지정한 배포가 보내는 오리진 헤더를 검증한다. 주소 범위는 여러 CloudFront 배포가 공유한다.

ALB를 프라이빗 서브넷에 두는 경우 CloudFront VPC Origins로 연결할 수 있다. 지원 리전, 서브넷의 가용 IP, 오리진에 연결한 보안 그룹을 확인한다. NLB를 오리진으로 쓰면 TLS 리스너에 대한 지원 제약도 확인한다. OAC는 S3, Lambda 함수 URL 등 지원 오리진에 적용한다.

### Q. EC2 인스턴스 세대 업그레이드(예: M6 → M7 → M8) 시 성능 외에 무엇을 점검해야 하는가?
A. 먼저 새 타입의 CPU 아키텍처와 AMI·애플리케이션 바이너리, ENA·NVMe 드라이버, 연결할 EBS 수와 종류가 맞는지 확인한다. 예를 들어 x86 이미지를 Arm(Graviton)에서 쓰려면 해당 아키텍처용 아티팩트가 필요하다.

호환되는 EBS 루트 인스턴스의 타입을 제자리에서 바꿀 때는 인스턴스를 중지한 뒤 변경한다. EC2 인스턴스 스토어의 데이터는 재부팅(reboot)에는 남지만 중지(stop)하면 사라진다. 필요한 데이터가 있다면 중지 전에 EBS나 S3 등으로 복사하고 복구할 수 있는지 확인한다.

## 관련 개념
- [CDN 동작 원리](../../네트워크/네트워크%20운영/CDN%20동작%20원리.md) — CloudFront가 오리진에 전달한 헤더가 캐시 키에도 들어가는지 확인한다.
- [VPC 구조](VPC%20구조.md)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [배포 전략 Blue-Green Canary Rolling](../CI-CD/배포%20전략%20Blue-Green%20Canary%20Rolling.md)

## 참고 자료

- [Amazon ECS 구성](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-configuration.html#ecs-configuration-capacity) · [Amazon EKS의 Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) — 컨테이너 배치와 실행 환경의 선택 범위.
- [AWS M9g/M9gd GA](https://aws.amazon.com/about-aws/whats-new/2026/06/ec2-m9g-m9gd-instances-graviton5-processors-available/) — Graviton5 기반 인스턴스의 정식 출시와 지원 리전.
- [Lambda Durable Functions 시간 설정](https://docs.aws.amazon.com/lambda/latest/dg/durable-configuration.html) · [SDK 핵심 개념](https://docs.aws.amazon.com/durable-execution/getting-started/key-concepts/) — 호출별 실행 시간, 전체 실행 시간과 동기 호출의 조건.
- [AWS Durable Execution SDK](https://github.com/aws/aws-durable-execution-sdk-js) · [단계 재실행과 멱등성](https://docs.aws.amazon.com/durable-execution/patterns/best-practices/idempotency/) — JavaScript SDK 3.2.0과 로컬 테스트 러너 1.4.0의 대기 후 재개, 체크포인트와 재시도의 경계.
- [AWS Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) — 일반 함수 900초·계정/리전 동시성.
- [EC2 Spot interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html) — 2분·best effort·hibernate 예외.
- [Lambda VPC networking](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — 공유 Hyperplane ENI.
- [NLB Listeners](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html) — TCP/TLS/UDP 계열 지원.
- [NLB의 ALB 대상](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/application-load-balancer-target.html) — 동일 계정·VPC, TCP 대상 포트와 HTTP/HTTPS 헬스체크.
- [ALB Target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) — HTTP/2·gRPC·대상 유형.
- [AWS ELB 동작 방식](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html#cross-zone-load-balancing) — 교차 AZ 부하 분산에서 노드의 대상 범위와 ALB·NLB·GWLB 기본값.
- [AWS NLB 대상 그룹 속성](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html) — 대상 유형별 교차 AZ 설정 상속과 전송 비용.
- [ALB 대상 그룹 헬스체크](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) — 신규 대상 최초 성공·전체 등록 대상 비정상 시 fail-open.
- [ALB 리스너의 forward 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html#forward-actions) — 대상 그룹 가중치·빈 그룹과 비정상 그룹의 동작.
- [ALB 대상 등록 해제 지연](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#deregistration-delay) — 진행 중 요청과 연결 조기 종료.
- [ALB CloudWatch 지표](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html) — HealthyHostCount·ALB와 대상의 5xx 구분.
- [CloudFront Origin restrictions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-origin.html) — OAC 지원 오리진.
- [CloudFront 인터넷 공개 ALB 접근 제한](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html) — 오리진 헤더, ALB 리스너 검증 및 관리형 프리픽스 목록.
- [CloudFront VPC origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) — 리전, 가용 IP, 보안 그룹과 NLB 리스너 제약.
- [Lambda 비동기 호출 오류 처리](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html) — AWS Lambda 관리형 비동기 큐의 함수 오류·스로틀링 재시도 기본값과 중복 전달.
- [Lambda SQS 오류 처리](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) — SQS 이벤트 소스 매핑의 배치 재전달·부분 응답·FIFO 순서.
- [Lambda reserved concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html) — reserved concurrency의 전용 몫·상한.
- [provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html) — 사전 초기화·버전/별칭·$LATEST 제외·초과 트래픽 on-demand 실행.
- [EC2 인스턴스 타입 변경](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html) — 호환되는 EBS 루트 인스턴스의 제자리 타입 변경과 중지 조건.
- [EC2 인스턴스 스토어 데이터 보존](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html) — 재부팅·중지·최대 절전·종료에서 인스턴스 스토어 데이터가 남는 조건.
