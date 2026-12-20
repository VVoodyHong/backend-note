---
category: "인프라와 운영/클라우드"
tags: ["operations", "aws", "ec2", "lambda", "elb", "컴퓨트"]
aliases: ["EC2", "Fargate", "ELB", "AWS Lambda"]
updated: 2026-12-20
---

# AWS 핵심 컴퓨트와 네트워크 서비스

## 핵심 정의
AWS에서 주문 API를 운영하려면 [[#컨테이너 배치와 실행 환경|주문 컨테이너를 실행할 환경]]과 [[#트래픽 경로 (인터넷 → 애플리케이션)|고객의 요청이 앱에 도달할 경로]]를 정한다.

주문을 받은 뒤 큐에 넣고 Lambda 함수로 처리한다면 [[#SQS에서 세 주문 중 한 건만 실패하면?|세 건 중 한 건이 실패할 때 어떤 주문을 다시 처리할지]]도 정한다.

## 동작 원리 / 구조

### 컨테이너 배치와 실행 환경

ECS(Elastic Container Service)는 AWS 자체 스케줄러로 태스크를 배치한다. EKS(Elastic Kubernetes Service)는 쿠버네티스(Kubernetes) API로 워크로드를 정의한다. 두 경우 모두 컨테이너가 실행될 환경도 골라야 한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 20
---
flowchart TB
    accTitle: 주문 컨테이너를 배치하는 서비스와 실행 환경
    accDescr: ECS는 태스크를, EKS는 Pod를 배치한다. 지원되는 구성에서 실행 환경으로 EC2 또는 Fargate를 선택할 수 있다.
    App[주문 API 컨테이너] --> ECS[ECS 태스크]
    App --> EKS[EKS Pod]
    ECS --> EC2[EC2 인스턴스]
    EKS --> EC2
    ECS --> Fargate[Fargate]
    EKS --> Fargate
```

EC2와 Fargate는 공통으로 선택할 수 있는 예다. ECS Managed Instances처럼 서비스별로 제공되는 선택지도 있다.

- **Fargate**에서는 AWS가 실행 인프라를 관리한다. 운영자는 컨테이너 이미지 패치, IAM 권한, 태스크·Pod와 자원 설정을 맡는다.
- **EC2**(Elastic Compute Cloud)를 직접 관리하면 게스트 OS도 맡는다. 필요한 자원에 따라 범용 M, 컴퓨트 최적화 C, 메모리 최적화 R 등을 고른다. 같은 M 계열에서도 M8g는 Graviton4, 2026년 6월 10일 정식 출시된 M9g·M9gd는 Graviton5다. 해당 리전의 제공 여부, 이미지·바이너리 호환성과 같은 부하의 처리량당 비용을 비교한다.
- **Lambda Event Functions**는 이벤트에 응답해 함수를 실행하는 선택지다. 온디맨드에서는 [[#Lambda 함수의 실행 시간과 호출자가 기다리는 시간|호출 한 번에 최대 30분]]을 설정할 수 있다.

EC2 구매 옵션은 사용량, 약정, 중단 대응으로 비교한다. On-Demand는 사용량에 따라 과금한다. Savings Plans는 시간당 사용 금액을, Reserved Instances는 인스턴스 구성을 기준으로 1년 또는 3년 약정한다. 중간부터 다시 시작할 수 있는 배치 작업은 회수될 수 있는 Spot 용량도 검토한다.

### 트래픽 경로 (인터넷 → 애플리케이션)

아래 그림은 인터넷에서 주문 API까지 들어오는 경로다. 온프레미스와 AWS의 전용 연결이나 여러 VPC 사이의 중앙 라우팅은 [[VPC 구조#리소스 간 연결 패턴|Direct Connect와 Transit Gateway의 역할]]에서 이어 본다.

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

1. **Route 53**은 장애 조치, 지연 시간, 가중치 등 라우팅 정책에 따라 DNS 응답을 고른다. [[DNS 조회 과정#주·보조 엔드포인트가 모두 비정상이면 DNS는 무엇을 반환할까?|주·보조 리전의 헬스체크와 DNS 캐시]]도 결과에 영향을 준다.
2. **CloudFront**는 엣지에서 TLS를 종료한다. 캐시에서 응답하지 못하면 오리진인 ALB로 요청을 보낸다. Origin Shield를 추가하면 여러 엣지의 요청이 오리진 앞에서 한 캐시 계층을 더 거친다.
3. **ALB**(Application Load Balancer)는 호스트와 경로 같은 HTTP 조건으로 대상 그룹을 고른다. WebSocket도 지원한다. 그림의 세 갈래는 그룹을 만들 때 선택할 수 있는 대상 유형이다. `ip`(예를 들어 ECS 태스크 IP), `instance`(EC2), `lambda` 중 **그룹마다 한 유형**만 쓴다.

Elastic Load Balancing(ELB)에서 로드 밸런서의 종류는 요청 경로에 맞춰 고른다.

- NLB(Network Load Balancer)는 고정 IP나 TCP·UDP 등의 연결 단위 전달이 필요할 때 검토한다. TCP 리스너는 TLS로 암호화된 데이터를 그대로 넘길 수 있고, TLS 리스너는 NLB에서 TLS 연결을 끝낸다. QUIC v1을 전달할 때는 `QUIC`, 같은 포트에서 TCP도 받으려면 `TCP_QUIC` 리스너를 사용한다. 두 경우 모두 보안 그룹이 없는 NLB가 필요하다.
- GWLB(Gateway Load Balancer)는 검사 대상 패킷을 방화벽 같은 가상 장비에 보낸다. 장비와 통신할 때 원본 패킷을 GENEVE로 캡슐화한다.

## 실무 관점

### 주문 요청이 느리면 어느 구간을 볼까?

- 정적 자산만 자주 오리진에 도달한다면 CloudFront의 캐시 키를 확인한다. 응답을 바꾸지 않는 헤더나 쿼리 값까지 키에 포함하면 같은 콘텐츠도 캐시 항목이 갈린다. 배포할 때만 내용이 달라지는 파일은 이름에 버전을 붙일 수 있다.
- 배포 직후 오류가 늘었다면 Auto Scaling 그룹의 인스턴스 시작, 대상 등록, 앱의 준비 완료를 구분한다. ALB에서 새 대상은 최초 검사에 한 번 성공하면 요청을 받을 수 있다. 이미 비정상인 대상의 복귀에는 연속 성공 횟수(`HealthyThresholdCount`, 기본 5회)가 적용된다.
- 기존 인스턴스를 내릴 때 오류가 늘었다면 요청이 끝나기 전에 앱이 연결을 끊었는지 본다. 등록 해제 지연(deregistration delay)의 기본값은 300초다. 진행 중인 요청과 활성 연결이 없으면 해제 처리가 즉시 끝나도 지연 시간이 지나기 전까지 상태가 `draining`으로 보일 수 있다.
- 간헐적인 Lambda 호출에서만 지연이 크면 실행 환경 초기화 시간과 실제 처리 시간을 나눠 본다. VPC의 Hyperplane 네트워크 인터페이스 공유와 [[#Lambda 동시성 예약과 실행 환경 사전 초기화를 구분한다|함수 실행 환경의 사전 초기화]]는 서로 다른 설정이다.

### ALB 헬스체크와 대상 그룹 간 전환

대상 그룹의 정상 대상 수 임계치를 기본값 1로 유지한 경우다. 임계치를 높인 예는 [[#DNS에서 빠진 AZ로 요청이 들어오면 어디로 갈까?|AZ별 DNS·라우팅 전환]]에서 이어 본다.

| 하나의 대상 그룹에서 확인한 상태 | ALB의 선택 |
|---|---|
| 등록된 대상 일부만 비정상 | 정상인 대상으로 라우팅 |
| 등록된 대상이 모두 비정상 | fail-open으로 비정상 대상에도 라우팅할 수 있음 |
| 등록된 대상이 하나도 없음 | 해당 그룹에서 고를 대상이 없어 503이 발생할 수 있음 |

공유 DB 장애로 모든 헬스체크가 실패해도 앱이 요청을 계속 받을 수 있다. 이때 앱이 처리 가능한 경로와 빠르게 실패시킬 경로를 정한다.

그룹 안에서 대상을 고르는 규칙과 **그룹 간 전환**은 다르다. 가중치가 있는 카나리 그룹이 비거나 비정상 대상만 남아도 ALB는 정상 그룹으로 자동 전환하지 않는다. 배포 자동화에 정상 그룹으로 되돌리는 조건과 규칙 변경을 포함한다.

장애 때는 그룹별 `HealthyHostCount`와 대상 상태를 본다. 등록 대상이 없으면 이 지표가 보고되지 않으므로 알람의 결측 데이터 처리도 확인한다. 5xx 응답 중 ALB가 생성한 건수는 `HTTPCode_ELB_5XX_Count`, 대상이 반환한 건수는 `HTTPCode_Target_5XX_Count`로 본다.

### gRPC 헬스체크에서 준비 상태와 상태 코드를 구분한다

ALB의 gRPC 대상 그룹은 기본 경로 `/AWS.ALB/healthcheck`에서 gRPC 상태 코드 12(`UNIMPLEMENTED`)를 성공으로 판정한다. 실제 업무 서비스의 준비 상태를 확인하려면 어떤 RPC를 호출하고 그 RPC의 어떤 코드를 정상으로 볼지 구성한다.

gRPC-Go 1.86.0의 로컬 서버에서 주문 서비스(`orders`)를 준비 완료에서 준비 안 됨으로 바꿨다. 표준 검사는 요청의 서비스 이름에 `orders`를 넣었다. 전용 검사는 주문 서비스가 준비되지 않았을 때 코드 14를 돌려주도록 구현했다. 아래는 클라이언트가 받은 **gRPC 상태 코드**다.

| 검사할 RPC | 준비 완료 | 준비 안 됨 |
|---|---|---|
| 미등록 기본 경로 | 12 | 12 |
| 표준 `Health/Check` | 0 | 0 |
| 전용 `Orders/Ready` | 0 | 14 |

- **12**는 두 경우 모두 메서드가 등록되지 않았다는 뜻이다. 기본 경로와 기본 성공 코드를 그대로 쓰면 준비 상태를 구분할 수 없다.
- 표준 검사의 **0**은 RPC가 성공했다는 뜻이다. `orders`의 응답 본문은 `SERVING`에서 `NOT_SERVING`으로 바뀌었다. 같은 서버에서 서비스 이름을 빈 문자열로 보내면 별도로 관리되는 서버 전체 상태가 두 경우 모두 `SERVING`이었다.
- 전용 `/example.Orders/Ready`는 **0**(`OK`)과 **14**(`UNAVAILABLE`)로 구분했다. ALB가 주문 API의 준비 여부를 검사하려면 전용 경로와 성공 코드 0을 함께 지정한다. [[gRPC#서비스 상태와 연결 상태|표준 클라이언트가 읽는 본문]]과 ALB의 코드 판정은 확인하는 값이 다르다.

### 가용 영역별 대상 용량과 교차 영역 부하 분산

교차 영역 부하 분산(cross-zone load balancing)을 켜면 로드 밸런서 노드가 활성화된 다른 가용 영역(AZ)의 대상에도 트래픽을 보낼 수 있다. 끄면 같은 AZ의 대상만 사용한다. **어떤 대상 그룹에 적용되는지**까지 확인한다.

- ALB는 로드 밸런서 수준에서는 항상 켜져 있고 대상 그룹 수준에서 끌 수 있다.
- NLB와 GWLB는 로드 밸런서 수준에서 기본으로 꺼져 있다. NLB의 `instance`·`ip` 대상 그룹은 이 설정을 바꿀 수 있다. `alb` 대상 그룹은 NLB의 설정을 따른다.

AZ-a와 AZ-b에 각각 초당 120건이 들어온다. 정상 대상은 AZ-a에 1대, AZ-b에 3대다. 요청 비용은 같고 선택할 수 있는 정상 대상에 균등하게 분산한다고 가정한다. **한 대가 받는 초당 요청 수**를 비교해 보자.

```text
교차 분산 끔
  AZ-a  120 ÷ 1 = 120건/초
  AZ-b  120 ÷ 3 =  40건/초

교차 분산 켬
  전체  240 ÷ 4 =  60건/초
```

전체 평균만 보면 교차 분산을 껐을 때 AZ-a의 한 대가 평균의 두 배를 처리하는 상황이 보이지 않는다. 영역별 유입량과 정상 대상 수를 같이 본다. NLB의 교차 분산을 켤 때는 AZ 간 데이터 전송 비용도 검토한다.

#### DNS에서 빠진 AZ로 요청이 들어오면 어디로 갈까?

클라이언트가 ALB에 직접 연결한다. 인스턴스 대상 그룹 하나에 AZ마다 3대가 등록됐고, 위 예처럼 AZ-a는 1대, AZ-b는 3대가 정상이다. DNS 응답에서 해당 노드의 주소를 뺄 기준과 라우팅에서 비정상 대상까지 포함할 기준을 모두 정상 비율 50% 미만으로 정한다.

대상 그룹의 교차 분산만 바꾸면 **AZ-a 노드**가 계산하는 정상 비율도 달라진다. 마지막 열은 이 노드에 요청이 도착했을 때의 후보 목록이다.

| 교차 분산 | 정상 비율 | 새 DNS 응답 | 라우팅 후보 |
| --- | --- | --- | --- |
| 끔 | 1/3 ≈ 33% | AZ-b만 | AZ-a의 등록 대상 3대 |
| 켬 | 4/6 ≈ 67% | 양쪽 AZ | 두 AZ의 정상 대상 4대 |

교차 분산이 꺼진 첫 행에서는 리졸버가 새 응답을 얻으면 AZ-b로 연결할 수 있다. 이전 DNS 주소를 캐시한 클라이언트는 레코드 TTL 60초가 지나기 전까지 AZ-a로 새 연결을 열 수 있다. 이때 라우팅 전환은 AZ-a에 남아 있는 비정상 대상도 후보에 넣는다. 일부 AZ만 기준 미달일 때의 계산이며, 모든 AZ가 기준 미달이면 ALB는 모든 영역을 다시 사용한다.

### Lambda 함수의 실행 시간과 호출자가 기다리는 시간

AWS는 2026년 11월 19일 온디맨드 Event Functions의 한 번 실행 한도를 15분에서 30분으로 늘렸다. 직접 호출인지, 이벤트 소스 매핑(Event Source Mapping, ESM)이 호출하는지에 따라 적용 범위를 확인한다.

| Event Functions 실행 환경 | 직접 동기 호출 | 비동기·ESM 호출 |
|---|---:|---:|
| 온디맨드 | 최대 30분 | 최대 30분 |
| Managed Instances | 최대 30분 | 최대 90분 |

Managed Instances에서도 Amazon MQ·Amazon DocumentDB를 연결한 ESM은 최대 15분이다. 동기 호출자가 60초만 기다리면 함수의 제한을 30분으로 늘려도 60초 뒤의 결과를 놓칠 수 있다.

#### Lambda의 제한만 30분으로 늘리면 SQS가 기다려 줄까?

표준 SQS 큐의 가시성 제한(visibility timeout)은 메시지가 수신된 뒤 다른 소비자에게 보이지 않는 기간이다. 기존 가시성 제한은 20분, 함수의 실행 제한은 15분이었다. 큐는 그대로 두고 함수 제한만 30분으로 늘린 뒤 주문 42의 처리가 25분 걸린다고 하자. 배치 대기와 호출 지연은 생략했다.

| 수신 후 | 첫 실행과 주문 42의 상태 |
|---|---|
| 0분 | 수신과 처리 시작. 다른 소비자에게 숨김 |
| 20분 | 첫 실행이 처리 중이어도 다시 수신 가능 |
| 25분 | 첫 실행 완료. 그사이에 두 번째 처리가 시작됐을 수 있음 |

Lambda는 **이벤트 소스 매핑을 생성·수정할 때** 함수 제한이 큐의 가시성 제한 이내인지 검사한다. 함수 제한만 바꿀 때는 이 검사를 하지 않는다. 큐의 설정을 먼저 조정한다.

AWS의 권장값에는 최대 배치 대기 시간도 포함한다. 함수 제한이 30분이고 최대 배치 대기가 10초면 `6 × 1,800초 + 10초 = 10,810초`다. 매핑이 설정을 받아들이는 최소 조건과 재시도를 위한 여유 시간을 구분한다. [[Dead Letter Queue#Q. SQS의 수신 횟수는 언제 늘어날까?|수신 횟수가 증가하는 시점]]도 함께 본다.

### Lambda 동시성 예약과 실행 환경 사전 초기화를 구분한다

- **예약된 동시성**(reserved concurrency)은 함수의 동시 실행 몫을 확보하고 상한을 정한다. 실행 환경을 미리 준비하지는 않는다. 하위 DB·API를 보호하려고 상한을 낮추면 스로틀링·대기·재시도를 함께 본다.
- **프로비저닝된 동시성**(provisioned concurrency)은 특정 버전이나 별칭(alias)의 실행 환경을 미리 준비한다. `$LATEST`에는 적용할 수 없다. 준비한 용량을 초과하면 온디맨드 환경에서 콜드 스타트가 생길 수 있다.

#### 실행 환경이 남았는데도 왜 429가 올까?

온디맨드 Event Function의 예약된 동시성은 10, 호출할 별칭에 미리 준비한 환경은 4개다. 다른 호출은 없고 계정과 확장 속도에는 여유가 있다. 이 별칭의 동기 호출에는 **동시 실행 수와 초당 요청 수** 두 가지 한도가 적용된다.

- 미리 준비한 용량은 동시 실행 4개 또는 초당 `4 × 10 = 40`건 중 먼저 닿는 한도까지만 쓴다. 초과분은 온디맨드 환경에서 처리할 수 있다.
- 함수 전체는 동시 실행 10개 또는 초당 `10 × 10 = 100`건이 한도다. 어느 쪽이든 넘으면 스로틀링될 수 있다.

한 건이 50ms 걸리고 요청이 균일하게 들어온다고 하자. 모든 요청을 받으려면 평균적으로 `초당 요청 수 × 0.05초`만큼의 동시 실행이 필요하다.

| 초당 요청 | 필요한 동시 실행 | 먼저 걸리는 한도 |
|---|---:|---|
| 20건 | 1개 | 사전 준비 범위 안 |
| 60건 | 3개 | 40건/초 초과로 온디맨드 사용 가능 |
| 120건 | 6개 | 함수의 100건/초도 초과 |

마지막 행의 **6은 전부 받는다고 가정한 계산값**이다. 실제로 거부된 요청은 `Throttles`에 잡히고 `Invocations`에는 들어가지 않는다. 사전 준비 용량을 넘겨 실행한 횟수는 `ProvisionedConcurrencySpilloverInvocations`에서 확인한다.

### 한 시간 뒤에 재개하는 Lambda 작업

주문 42를 기록하고 한 시간 뒤 알림을 만들려면 온디맨드 함수의 30분 제한을 어떻게 지킬까? Lambda Durable Functions는 완료된 단계의 결과를 체크포인트에 남긴다. SDK의 `wait`에서 실행을 멈추고 나중에 핸들러를 다시 시작해 저장된 결과를 쓴다.

온디맨드에서 호출 한 번은 최대 30분이다. **대기까지 포함한 전체 시간**은 직접 비동기 호출에서 최대 1년으로 설정할 수 있다. 동기 `Invoke`, 함수 URL, 이벤트 소스 매핑은 전체 시간도 최대 30분이라 이 예의 한 시간 대기에 쓸 수 없다.

JavaScript용 AWS Durable Execution SDK 3.3.0의 핸들러 안에서 아래 순서로 실행했다. `save`는 주문 번호 42를 반환하고 `notify`는 `reminder-42`를 반환하는 대역이다. 외부 쓰기는 횟수만 세고, 테스트 러너 1.4.1의 가상 시계로 한 시간을 건너뛰었다.

```javascript
const id = await ctx.step("save", () => save(42))
await ctx.wait("hour", { seconds: 3600 })
return ctx.step("send", () => notify(id))
```

<details>
<summary>주문 기록을 완료하고 한 시간 대기한 뒤 알림을 만든다. 핸들러가 재개되면 기록 단계도 다시 실행될까?</summary>
<p><strong>핸들러에는 두 번 진입했지만 주문 기록은 한 번 실행했다.</strong> 재개할 때는 저장한 결과 42를 읽었다. 알림 생성 단계도 한 번 실행해 <code>reminder-42</code>를 반환했다.</p>
</details>

같은 작업에서 기록 위치와 실패 시점을 바꿔 봤다. 아래에서 저장 횟수는 대역이 주문 기록을 실제로 반영한 횟수다. 네 경우 모두 알림은 한 번 만들었다.

| 주문 기록 조건 | 핸들러 진입 | 저장 횟수 |
|---|---|---|
| 단계 안에서 정상 완료 | 2회 | 1회 |
| 단계 밖에서 직접 기록 | 2회 | 2회 |
| 단계 안에서 기록 직후 첫 시도만 예외 | 3회 | 2회 |
| 같은 예외에 주문 번호 중복 검사 추가 | 3회 | 1회 |

셋째 행은 쓰기는 끝났지만 단계가 결과를 반환하기 전에 실패했다. 기본 재시도에서 같은 쓰기를 다시 호출했고, 이후 한 시간 대기에서 재개하면서 핸들러에 세 번째로 진입했다. 마지막 행도 쓰기를 두 번 시도했다. 대역이 이미 기록한 42를 확인하고 두 번째 반영을 생략했다. 실제 저장소에서 중복 확인과 기록을 묶는 방법은 [[멱등성 키 설계]]에서 이어 본다.

### Lambda의 재시도 주체는 호출 방식에 따라 달라진다

주문 42를 Lambda `Invoke` API로 직접 호출한다. JavaScript용 AWS SDK의 `@aws-sdk/client-lambda` 3.1194.0에 로컬 HTTP 대역을 연결하고 `maxAttempts: 1`로 한 번씩 응답을 읽었다.

| 대역의 응답 | SDK에서 확인한 값 | 호출자가 알 수 있는 것 |
|---|---|---|
| 동기 200, 정상 반환 | 결과에 주문 번호 42 | 함수가 반환한 값 |
| 동기 200, 실행 중 예외 | `FunctionError`가 `Unhandled` | 실행 중 실패. 이미 저장한 값은 따로 확인 |
| 동기 429, 동시성 초과 | 예외의 `Reason` | 이번 시도는 실행 전 거부 |
| 비동기 202 | 결과 본문 없음 | 이벤트 접수 |

직접 동기 호출은 호출자가 응답과 업무 처리 결과를 보고 재시도 여부를 결정한다. HTTP 200이어도 함수 오류가 있으면 응답 본문의 오류 상세와 주문 저장 여부를 확인한다.

Lambda 내부 큐를 사용하는 비동기 호출에서는 함수 오류에 기본 두 번을 추가로 시도한다. 스로틀링(429)이나 서비스 오류(5xx)는 기본 최대 6시간 동안 큐에서 재시도할 수 있다. 함수가 성공 응답을 반환했어도 이벤트가 중복 전달될 수 있으므로 업무 단위로 중복을 처리한다.

#### SQS에서 세 주문 중 한 건만 실패하면?

이번에는 SQS 이벤트 소스 매핑이 주문 세 건을 묶어 함수를 호출한다. 주문 41·42·43의 메시지 ID는 각각 `m1`·`m2`·`m3`이다. 순서대로 처리하다 42에서만 오류가 났다.

기본 설정에서 함수가 예외를 던지면 배치 전체가 실패한다. 가시성 제한 시간이 지난 뒤 성공했던 41도 다시 처리될 수 있다. 매핑에 부분 배치 응답(`ReportBatchItemFailures`)을 켜도 **예외가 함수 밖까지 전파되면** 결과는 같다.

부분 배치 응답을 켜고 메시지별로 예외를 잡으면 어떻게 될까? 로컬에서 같은 입력을 처리해 반환한 실패 목록을 비교했다.

- 표준 큐에서 43까지 처리하면 실패한 `m2`만 반환한다.
- FIFO 큐에서 같은 그룹의 순서를 지키려면 42에서 처리를 멈춘다. 아래처럼 실패한 `m2`와 아직 처리하지 않은 `m3`를 함께 반환한다.

```json
{
  "batchItemFailures": [
    {"itemIdentifier": "m2"},
    {"itemIdentifier": "m3"}
  ]
}
```

`itemIdentifier`에는 SQS 레코드의 `messageId`를 넣는다. 같은 주문이 새 메시지로 다시 도착해도 중복 반영을 막으려면 [[멱등성과 메시지 순서 보장|업무 단위의 중복 처리 기준]]을 따로 둔다.

#### 예약 동시성을 0으로 두면 비동기 주문 이벤트는 어디로 갈까?

예약 동시성을 0으로 바꾼 뒤 주문 42의 알림을 일반 Event Function에 직접 비동기로 호출한다고 하자. `Invoke`에서 `InvocationType=Event`의 202는 이벤트를 접수했다는 응답이다. AWS 문서에 따르면 이 상태로 들어온 새 이벤트는 함수 실행 재시도 없이 구성한 실패 경로로 전달된다.

| 비동기 호출의 실패 경로 | 나중에 가져오는 데이터 |
| --- | --- |
| 함수의 데드 레터 큐(DLQ) | 원본 주문 이벤트 |
| 실패 대상(on-failure destination) | 원본 입력을 포함한 호출 기록 |

동시성을 다시 늘린 뒤 이 주문을 처리하려면 실패 경로에 남긴 데이터를 읽어 재처리한다. SQS 이벤트 소스 매핑의 배치 확인·재수신은 위에서 설명한 다른 호출 경로다.

## 심화 Q&A

### Q. ALB와 NLB 중 어떤 것을 선택할지 판단 기준은?
주문 API를 `/orders` 경로로 분기하려면 ALB를, 대상 서버에서 직접 TLS를 종료하려면 NLB의 TCP 리스너를 검토한다.

고정 IP와 HTTP 경로 라우팅을 함께 쓰려면 NLB의 TCP 리스너가 ALB를 대상으로 하는 TCP 대상 그룹에 전달하도록 구성한다. 두 로드 밸런서는 같은 계정·VPC에 있어야 하며, 대상 그룹 포트는 ALB 리스너 포트와 일치해야 한다. NLB의 HTTP/HTTPS 헬스체크는 ALB를 거쳐 대상까지 도달하므로 해당 경로의 정상 응답을 확인한다. 이 구성에서 AWS는 ALB 대상 그룹에 DNS 전환 임계치를 설정하지 않도록 안내한다.

### Q. ECS Fargate와 EC2 기반 ECS의 트레이드오프는?
운영자가 호스트를 관리할 여력이 적고 필요한 CPU와 메모리 조합을 Fargate에서 지원하면 Fargate를 검토한다. 예를 들어 주문 API와 별도로 GPU가 필요한 배치 태스크를 운영한다고 하자. Fargate는 태스크 정의에 GPU를 지정할 수 없으므로 배치에는 GPU를 갖춘 EC2 용량을 검토한다. 두 워크로드의 실행 환경이 같을 필요는 없다.

두 환경에서 모두 실행할 수 있는 주문 API라면 같은 부하를 처리하는 비용을 비교한다. Fargate는 태스크별 자원과 실행 시간을, 직접 관리하는 EC2는 인스턴스당 태스크 수와 유휴 시간, 호스트 운영 비용을 함께 계산한다.

### Q. Lambda 호출이 429로 거절되면 어느 한도를 볼까?

직접 동기 호출에서 429가 오면 `TooManyRequestsException`의 `Reason`으로 함수와 계정 중 어디에서 거부했는지 확인한다.

- **함수의 동시 실행**이 10개에 이르면 위 예에서는 다른 함수에 여유가 있어도 이 함수의 다음 호출은 거부된다. 사유는 `ReservedFunctionConcurrentInvocationLimitExceeded`다.
- **계정의 리전별 동시 실행** 한도는 예약 몫 없이 동시에 실행되는 여러 함수가 함께 소진할 수 있다. 사유는 `ConcurrentInvocationLimitExceeded`다.

[[#실행 환경이 남았는데도 왜 429가 올까?|초당 요청 수]]를 넘은 경우는 사유에 `Rate`가 들어간다. 위 SDK로 로컬 429 응답을 읽으면 예약된 함수에서 `ReservedFunctionInvocationRateLimitExceeded`와 첫 항목을 구분할 수 있다.

앞에 API Gateway 같은 통합 계층이 있다면 외부 응답에 이 오류 원인이 남는지 확인한다. 비동기 호출의 대기·재시도는 [[#Lambda의 재시도 주체는 호출 방식에 따라 달라진다|호출 방식별 흐름]]에서 확인한다. 실행을 막으려고 상한을 0으로 두는 경우에는 [[#예약 동시성을 0으로 두면 비동기 주문 이벤트는 어디로 갈까?|새 이벤트가 도착하는 위치]]도 달라진다.

### Q. Spot Instance를 상용 서비스에 안전하게 쓰려면 어떤 설계가 필요한가?
중단 알림이 오지 않아도 복구할 수 있도록 세션을 인스턴스 밖에 저장하고 배치의 완료 지점을 주기적으로 기록한다. EC2는 중지·종료 2분 전에 알림을 보내지만 전달을 보장하지 않는다. 최대 절전 모드(hibernate)는 알림과 함께 바로 시작한다.

알림을 받으면 새 요청을 줄이고 처리 중인 작업을 옮긴다. 필요한 기본 용량에 On-Demand를 섞고, Spot은 여러 인스턴스 유형과 가용 영역에 분산해 특정 용량 풀의 회수에 대비한다.

### Q. CloudFront를 쓰는데 ALB에서도 오리진 요청을 확인하는 이유는?
인터넷에 공개한 ALB에 직접 도착한 요청에는 해당 CloudFront 배포의 캐시·웹 방화벽(WAF) 정책이 적용되지 않는다. 요청이 CloudFront에서 왔는지와 지정한 배포에서 왔는지를 나눠 확인한다.

1. ALB 보안 그룹에서 관리형 프리픽스 목록 `com.amazonaws.global.cloudfront.origin-facing`으로 CloudFront의 오리진 연결 주소 범위를 허용한다. 이 주소는 여러 배포가 공유한다.
2. 지정한 배포가 HTTPS로 오리진에 보내는 사용자 지정 헤더의 이름과 값을 비밀로 관리한다. ALB 리스너는 일치할 때만 대상 그룹으로 보내고 나머지는 거부하도록 설정한다.

프라이빗 서브넷의 ALB에는 CloudFront VPC 오리진을 검토한다. 지원 리전, 가용 IP, 보안 그룹과 프로토콜을 확인한다. VPC 오리진은 gRPC 트래픽과 TLS 리스너가 있는 NLB를 지원하지 않는다. 오리진 액세스 제어(Origin Access Control, OAC)는 S3, Lambda 함수 URL 등 지원하는 오리진에 적용한다.

### Q. EC2 인스턴스 세대를 바꿀 때 성능 외에 무엇을 점검하는가?
새 타입의 CPU 아키텍처와 AMI·애플리케이션 바이너리, ENA·NVMe 드라이버, 연결할 EBS 수와 종류가 맞는지 확인한다. 예를 들어 x86에서 Arm(Graviton)으로 옮기면 Arm용 이미지와 바이너리가 필요하다.

호환되는 EBS 루트 인스턴스의 타입을 제자리에서 바꿀 때는 인스턴스를 중지한 뒤 변경한다. EC2 인스턴스 스토어의 데이터는 재부팅(reboot)에는 남지만 중지(stop)하면 사라진다. 필요한 데이터가 있다면 중지 전에 EBS나 S3 등으로 복사하고 복구할 수 있는지 확인한다.

## 관련 개념
- [CDN 동작 원리](../../네트워크/네트워크%20운영/CDN%20동작%20원리.md) — CloudFront가 오리진에 전달한 헤더가 캐시 키에도 들어가는지 확인한다.
- [VPC 구조](VPC%20구조.md)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [배포 전략 Blue-Green Canary Rolling](../CI-CD/배포%20전략%20Blue-Green%20Canary%20Rolling.md)

## 참고 자료

### 컨테이너 배치와 EC2 선택

- [Amazon ECS 구성](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-configuration.html#ecs-configuration-capacity) · [Amazon EKS의 Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) · [Fargate 태스크 정의](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html) — 배치와 실행 환경, GPU 제약.
- [AWS M9g/M9gd GA](https://aws.amazon.com/about-aws/whats-new/2026/06/ec2-m9g-m9gd-instances-graviton5-processors-available/) — Graviton5 기반 인스턴스의 정식 출시와 지원 리전.
- [EC2 구매 옵션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html) — 온디맨드, 약정, Spot의 조건.
- [EC2 Spot interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html) — 2분·best effort·hibernate 예외.
- [EC2 인스턴스 타입 변경](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html) — 호환되는 EBS 루트 인스턴스의 제자리 타입 변경과 중지 조건.
- [EC2 인스턴스 스토어 데이터 보존](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html) — 재부팅·중지·최대 절전·종료에서 인스턴스 스토어 데이터가 남는 조건.

### CloudFront와 원본 연결

- [CloudFront Origin restrictions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-origin.html) · [Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html) — OAC 지원 오리진과 추가 캐시 계층.
- [CloudFront 인터넷 공개 ALB 접근 제한](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html) — 오리진 헤더, ALB 리스너 검증 및 관리형 프리픽스 목록.
- [CloudFront VPC origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) — 리전, 가용 IP, 보안 그룹, gRPC와 NLB 리스너 제약.

### 로드 밸런서의 대상과 상태 확인

- [NLB Listeners](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html) · [GWLB 동작 방식](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html) — TCP·TLS·UDP·QUIC 전달 조건과 GWLB의 GENEVE 캡슐화.
- [NLB의 ALB 대상](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/application-load-balancer-target.html) — 동일 계정·VPC, TCP 대상 포트와 HTTP/HTTPS 헬스체크.
- [ALB Target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) — HTTP/2·gRPC·대상 유형. [대상 그룹 상태](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html#target-group-health) — DNS·라우팅 전환 임계치, 교차 영역 적용 범위와 DNS TTL 60초.
- [ALB 대상 그룹 헬스체크](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) · [ALB 오류 원인](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html) — 신규 대상 최초 성공, fail-open, 등록 대상이 없을 때의 503.
- [ALB 상태 코드 판정](https://docs.aws.amazon.com/elasticloadbalancing/latest/APIReference/API_Matcher.html) · [gRPC-Go 1.86.0 헬스 서버](https://github.com/grpc/grpc-go/blob/v1.86.0/health/server.go#L52-L72) — gRPC 기본 성공 코드, 서버 전체 상태와 서비스별 응답 본문.
- [ALB 리스너의 forward 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html#forward-actions) — 대상 그룹 가중치·빈 그룹과 비정상 그룹의 동작.
- [ALB 대상 등록 해제 지연](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#deregistration-delay) — 진행 중 요청과 연결 조기 종료.
- [ALB CloudWatch 지표](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html) — HealthyHostCount·ALB와 대상의 5xx 구분.
- [AWS ELB 동작 방식](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html#cross-zone-load-balancing) — 교차 AZ 부하 분산에서 노드의 대상 범위와 ALB·NLB·GWLB 기본값.
- [AWS NLB 대상 그룹 속성](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html) — 대상 유형별 교차 AZ 설정 상속과 전송 비용.

### Lambda 실행 시간과 처리 용량

- [AWS Lambda Event Functions 30분 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-30-minute-ondemand-event-functions/) · [AWS Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) — 호출별 시간·실행 환경·계정/리전 동시성.
- [AWS 30분 한도와 Durable Functions](https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/#minute-timeout-and-durable-functions) · [Lambda Managed Instances 제약](https://docs.aws.amazon.com/lambda/latest/dg/lambda-managed-instances-best-practices.html#lambda-managed-instances-bp-long-running) — 호출 단위와 전체 작업 시간, Amazon MQ·DocumentDB 예외, 동기 호출자의 별도 제한.
- [Lambda Invoke API](https://docs.aws.amazon.com/lambda/latest/api/API_Invoke.html) · [InvokeCommand](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/lambda/command/InvokeCommand/) — JavaScript SDK 3.1194.0의 호출 상태, 함수 오류와 동시성 초과 원인.
- [Lambda VPC networking](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — 공유 Hyperplane ENI.
- [Lambda 동시성과 초당 요청 수](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) · [Lambda 지표](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) · [429의 사유 코드](https://docs.aws.amazon.com/botocore/latest/reference/services/lambda/client/exceptions/TooManyRequestsException.html) — 동기 호출의 요청률 상한, 사전 준비 용량 초과와 실행 전 거부.
- [Lambda reserved concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html) — reserved concurrency의 전용 몫·상한.
- [provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html) — 사전 초기화·버전/별칭·$LATEST 제외·초과 트래픽 on-demand 실행.
- [Lambda Durable Functions 시간 설정](https://docs.aws.amazon.com/lambda/latest/dg/durable-configuration.html) · [SDK 핵심 개념](https://docs.aws.amazon.com/durable-execution/getting-started/key-concepts/) — 호출별 실행 시간, 전체 실행 시간과 동기 호출의 조건.
- [AWS Durable Execution SDK](https://github.com/aws/aws-durable-execution-sdk-js) · [단계 재실행과 멱등성](https://docs.aws.amazon.com/durable-execution/patterns/best-practices/idempotency/) — JavaScript SDK 3.3.0과 로컬 테스트 러너 1.4.1의 대기 후 재개, 체크포인트와 재시도의 경계.

### Lambda의 비동기 처리와 SQS

- [Lambda 비동기 호출 기록](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html) — 예약 동시성 0인 함수의 새 이벤트, DLQ와 실패 대상에 보존하는 데이터.
- [Lambda 비동기 호출 오류 처리](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html) — AWS Lambda 관리형 비동기 큐의 함수 오류·스로틀링 재시도 기본값과 중복 전달.
- [Lambda와 SQS 매핑 설정](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html#events-sqs-queueconfig) — 매핑을 검증하는 시점과 배치 대기를 포함한 권장 가시성 제한.
- [Lambda SQS 오류 처리](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) — SQS 이벤트 소스 매핑의 배치 재전달·부분 응답·FIFO 순서.
