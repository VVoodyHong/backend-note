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
- Lambda: 이벤트 기반 함수 실행. 콜드 스타트(cold start), 최대 실행 시간(15분) 제한, 동시성(concurrency) 제한이 설계 시 주요 고려사항이다.

### 트래픽 경로 (인터넷 → 애플리케이션)
```mermaid
flowchart LR
    U[클라이언트] -.DNS 질의/응답.-> R53[Route 53 DNS]
    U -->|HTTPS 요청| CF[CloudFront CDN]
    CF --> ALB[Application Load Balancer]
    ALB --> TG1[대상 그룹: IP 등]
    TG1 --> ECSApp[ECS 태스크]
    ALB --> TG2[대상 그룹: 인스턴스]
    TG2 --> ASG[Auto Scaling Group의 EC2]
    ALB --> TG3[대상 그룹: Lambda]
    TG3 --> LMB[Lambda 함수]
```

이 경로에서 DNS는 이름을 해석한다. 실제 HTTPS 요청은 CloudFront로 들어가며, ALB에서 규칙에 맞는 대상 그룹과 등록 대상을 고른다.
- ALB(Application Load Balancer): L7(HTTP/HTTPS) 라우팅, 경로/호스트 기반 라우팅, WebSocket 지원. 마이크로서비스 백엔드에 가장 흔히 쓰임.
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

대상 그룹에 등록된 대상이 모두 비정상이라면 ALB는 해당 그룹의 비정상 대상에도 라우팅할 수 있다(fail-open). 헬스체크가 공유 DB 장애 때문에 모든 대상에서 실패해도 앱은 계속 요청을 받을 수 있으므로, 해당 장애에서 어떤 요청을 처리하거나 빠르게 실패시킬지 정한다.

가중치가 있는 리스너 규칙에서 카나리 그룹이 비거나 비정상 대상만 남아도 ALB는 정상 그룹으로 자동 전환하지 않는다. 배포 자동화에 정상 그룹으로 되돌리는 조건과 규칙 변경을 포함한다. 장애를 조사할 때는 그룹별 `HealthyHostCount`와 대상 상태를 확인하고 ALB 자체의 `HTTPCode_ELB_5XX_Count`와 대상이 반환한 `HTTPCode_Target_5XX_Count`를 대조한다. 등록 대상이 없으면 `HealthyHostCount`가 보고되지 않으므로 알람의 결측 데이터 처리도 확인한다.

### 가용 영역별 대상 용량과 교차 영역 부하 분산

AWS ELB에서 교차 영역 부하 분산(cross-zone load balancing)을 켜면 로드밸런서 노드가 활성화된 가용 영역(AZ)의 대상에 분산할 수 있다. 끄면 같은 AZ의 대상만 사용한다. ALB는 로드밸런서 수준에서는 항상 켜져 있고 대상 그룹 수준에서 끌 수 있다. NLB와 GWLB는 로드밸런서 수준에서 기본이 꺼져 있다. NLB의 `instance`·`ip` 대상 그룹은 설정을 재정의할 수 있으며 `alb` 대상 그룹은 NLB 설정을 따른다.

교차 분산을 끈 구성에서는 AZ별 유입량과 대상 수를 함께 확인한다. 두 AZ에 같은 유입량이 들어오더라도 대상 수가 적은 AZ에서는 인스턴스당 부하가 높아진다. NLB에서 교차 분산을 켜면 AZ 간 데이터 전송 비용도 검토한다.

### Lambda 동시성 예약과 실행 환경 사전 초기화를 구분한다

예약된 동시성(reserved concurrency)은 함수가 사용할 동시 실행 몫을 확보하면서 그 함수의 최대 동시 실행 수도 제한한다. 실행 환경을 미리 초기화하는 설정은 아니므로 콜드 스타트 해결책으로만 적용하지 않는다. 하위 DB·API를 보호하려고 상한을 낮추면 호출 경로에 따라 스로틀링·대기·재시도가 늘 수 있어 함께 관측한다.

프로비저닝된 동시성(provisioned concurrency)은 지정한 버전이나 별칭(alias)의 실행 환경을 미리 준비한다. `$LATEST`에는 적용할 수 없으며 호출 대상도 설정한 버전/별칭을 가리켜야 한다. 이 용량을 넘으면 허용된 전체 동시성 안에서 on-demand 실행으로 넘어갈 수 있어 콜드 스타트가 다시 나타날 수 있다. 사전 준비 용량과 함수 상한을 별도로 보고, 배포 시 별칭이 이동한 뒤에도 실제 호출 경로가 준비된 환경을 사용하는지 확인한다.

### Lambda의 재시도 주체는 호출 방식에 따라 달라진다

Lambda의 직접 동기 호출은 호출자가 응답을 받아 재시도 여부를 결정한다. Lambda 내부 큐를 사용하는 비동기 호출에서는 함수 오류에 기본 두 번을 추가로 시도한다. 스로틀링(429)이나 서비스 오류(5xx)는 기본 최대 6시간 동안 큐에서 재시도할 수 있다. 함수가 성공 응답을 반환했어도 이벤트가 중복 전달될 수 있으므로 업무 단위로 중복을 처리한다.

SQS 이벤트 소스 매핑은 SQS에서 배치를 읽는다. 기본 설정에서는 배치 처리에 실패하면 가시성 제한 시간(visibility timeout)이 지난 뒤 성공했던 메시지까지 다시 처리될 수 있다. 부분 배치 응답(`ReportBatchItemFailures`)을 켜면 실패한 항목을 지정할 수 있다. FIFO 큐에서는 순서를 지키기 위해 첫 실패 이후 처리하지 않은 항목도 함께 돌려준다. 재시도·격리 설정은 호출 방식에 맞추고, 메시지 전달과 업무 효과의 경계는 [[멱등성과 메시지 순서 보장]]을 참고한다.

## 심화 Q&A

### Q. ALB와 NLB 중 어떤 것을 선택할지 판단 기준은?
A. HTTP 레벨 라우팅(경로/호스트 기반), 인증 통합(Cognito), WebSocket이 필요하면 ALB. 반대로 TCP/UDP 프로토콜 자체를 그대로 전달해야 하거나(예: 커스텀 프로토콜, gRPC의 TLS passthrough), 고정 IP가 필요하거나(방화벽 화이트리스트 연동), 극단적으로 낮은 지연과 높은 처리량이 필요하면 NLB를 선택한다. 두 개를 체이닝(ALB 앞에 NLB)해서 고정 IP와 L7 라우팅을 동시에 확보하는 패턴도 실무에서 쓰인다.

### Q. ECS Fargate와 EC2 기반 ECS의 트레이드오프는?
A. Fargate는 서버 관리(패치, 용량 계획, 스케일링 인프라)를 AWS에 위임하는 대신 자원 조합·할인·가동률에 따라 비용 구조가 다르며, 인스턴스 레벨 커스터마이징(특정 GPU, 커널 파라미터 튜닝, 로컬 캐시 데몬)이 제한적이다. 트래픽 변동이 크고 운영 인력이 적은 조직은 Fargate가 총소유비용(TCO) 관점에서 유리할 수 있고, 대규모로 안정적인 트래픽이 있고 인스턴스당 밀도를 최적화하고 싶은 조직은 EC2 기반이 유리하다.

### Q. Lambda의 동시성 제한이 걸렸을 때 왜 특정 요청만 실패하는가?
A. Lambda는 계정의 리전별 한도와 함수별 reserved concurrency 등에 의해 동시 실행(concurrent execution)이 제한되고, 한도를 초과하면 초과분 요청이 스로틀링(throttling, 429/Too Many Requests 또는 비동기 호출 시 재시도 큐)된다. 특정 함수가 트래픽을 독점하면 같은 계정의 다른 함수까지 영향을 받을 수 있어, 중요한 함수에는 예약된 동시성(reserved concurrency)을 설정해 격리하는 것이 일반적이다. 다만 예약된 동시성을 과도하게 배분하면 계정 전체 한도를 소모해 다른 함수의 가용 동시성이 줄어드는 트레이드오프가 있다.

### Q. Spot Instance를 상용 서비스에 안전하게 쓰려면 어떤 설계가 필요한가?
A. 최소 On-Demand 비율을 보장하는 Mixed Instance Policy(ASG 내 On-Demand/Spot 혼합), 여러 인스턴스 타입/AZ에 분산해 특정 풀의 회수 확률을 낮추는 다양화(diversification), 그리고 2분 전 인터럽션 통지를 감지해 연결 드레이닝과 워크 재배치를 트리거하는 훅(hook)이 필요하다. 세션 상태를 인스턴스 로컬에 두지 않고 외부 스토어(Redis, DynamoDB)로 분리하는 것이 전제 조건이다.

### Q. CloudFront와 ALB를 함께 쓸 때 오리진 검증(origin verification)이 왜 필요한가?
A. CloudFront 없이 ALB에 직접 요청을 보내는 우회 경로가 열려 있으면 CDN의 캐싱/WAF 보호를 건너뛸 수 있다. 전통적으로는 커스텀 헤더(비밀 값)를 CloudFront가 오리진 요청에 추가하고 ALB 리스너 규칙에서 해당 헤더를 검증하는 방식, 또는 ALB 보안 그룹에서 AWS 관리형 프리픽스 리스트(`com.amazonaws.global.cloudfront.origin-facing`)만 허용해 CloudFront 외 경로를 차단하는 방식을 함께 썼다. OAC는 S3뿐 아니라 Lambda function URL 등 지원 origin에서도 사용되지만 ALB에 직접 적용하는 기능은 아니다. , ALB/NLB를 완전히 프라이빗 서브넷에 두고 싶다면 CloudFront VPC Origins 기능을 사용해 퍼블릭 IP 없이 CloudFront와 VPC 내부 오리진을 직접 연결하는 방식이 더 근본적인 해법이다.

### Q. EC2 인스턴스 세대 업그레이드(예: M6 → M7 → M8) 시 성능 외에 무엇을 점검해야 하는가?
A. Nitro 시스템 버전에 따른 네트워크 카드/드라이버 호환성(ENA 드라이버 버전), 인스턴스 스토어 유무와 타입 변경(NVMe SSD 지원 여부), Arm(Graviton) 전환 시 애플리케이션과 의존 라이브러리의 아키텍처 호환성(멀티 아키텍처 컨테이너 이미지 빌드 필요 여부)을 함께 검토해야 한다. 단순 인스턴스 타입 교체만으로 끝나지 않는 경우가 많다.

## 관련 개념
- [[VPC 구조]]
- [[Kubernetes 핵심 오브젝트]]
- [[L4와 L7 로드밸런싱]]
- [[배포 전략 Blue-Green Canary Rolling]]

## 참고 자료

- [Amazon ECS 구성](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-configuration.html#capacity) · [Amazon EKS의 Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) — 컨테이너 배치와 실행 환경의 선택 범위.
- [AWS M9g/M9gd GA](https://aws.amazon.com/about-aws/whats-new/2026/06/ec2-m9g-m9gd-instances-graviton5-processors-available/) — Graviton5 기반 인스턴스의 정식 출시와 지원 리전.
- [AWS Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) — 일반 함수 900초·계정/리전 동시성.
- [EC2 Spot interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html) — 2분·best effort·hibernate 예외.
- [Lambda VPC networking](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — 공유 Hyperplane ENI.
- [NLB Listeners](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html) — TCP/TLS/UDP 계열 지원.
- [ALB Target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) — HTTP/2·gRPC·대상 유형.
- [AWS ELB 동작 방식](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html#cross-zone-load-balancing) — 교차 AZ 부하 분산에서 노드의 대상 범위와 ALB·NLB·GWLB 기본값.
- [AWS NLB 대상 그룹 속성](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html) — 대상 유형별 교차 AZ 설정 상속과 전송 비용.
- [ALB 대상 그룹 헬스체크](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) — 신규 대상 최초 성공·전체 등록 대상 비정상 시 fail-open.
- [ALB 리스너의 forward 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html#forward-actions) — 대상 그룹 가중치·빈 그룹과 비정상 그룹의 동작.
- [ALB 대상 등록 해제 지연](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#deregistration-delay) — 진행 중 요청과 연결 조기 종료.
- [ALB CloudWatch 지표](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html) — HealthyHostCount·ALB와 대상의 5xx 구분.
- [CloudFront Origin restrictions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-origin.html) — OAC 호환origin.
- [CloudFront VPC origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) — private origins·gRPC/리전 제약.
- [Lambda 비동기 호출 오류 처리](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html) — AWS Lambda 관리형 비동기 큐의 함수 오류·스로틀링 재시도 기본값과 중복 전달.
- [Lambda SQS 오류 처리](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) — SQS 이벤트 소스 매핑의 배치 재전달·부분 응답·FIFO 순서.
- [Lambda reserved concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html) — reserved concurrency의 전용 몫·상한.
- [provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html) — 사전 초기화·버전/별칭·$LATEST 제외·초과 트래픽 on-demand 실행.
