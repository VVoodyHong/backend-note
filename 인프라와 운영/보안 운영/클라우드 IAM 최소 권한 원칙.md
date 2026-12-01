---
category: "인프라와 운영/보안 운영"
tags: ["operations", "aws", "iam", "클라우드보안", "접근제어"]
updated: 2026-12-01
---

# 클라우드 IAM 최소 권한 원칙

## 핵심 정의
최소 권한 원칙(Principle of Least Privilege)은 사용자, 역할(role), 서비스 같은 주체(principal)에 맡겨진 작업에 필요한 권한만 부여한다는 원칙이다. AWS IAM(Identity and Access Management)에서 기본은 거부(default deny)다. 허용 정책을 작성할 때 누가 호출하는지, 어떤 액션을 실행하는지, 어떤 리소스에 어떤 조건으로 접근하는지를 정한다.

클라우드 환경에서는 하나의 잘못 설정된 정책이 EC2 인스턴스 하나가 아니라 계정 전체, 나아가 조직 전체의 리소스에 접근할 수 있는 권한으로 이어질 수 있어, 계정 경계와 역할 위임 범위를 함께 통제해야 한다.

## 동작 원리 / 구조

### 권한 평가 흐름
아래 그림은 **리소스 정책이 별도로 권한을 주지 않고, 자격 증명 정책(identity-based policy)의 Allow로 요청하는 예**다. 실제 요청은 적용 가능한 명시적 거부를 먼저 확인한다. 같은 계정의 리소스 정책이 특정 사용자나 세션을 직접 허용하면 판단 경로가 달라질 수 있다. 아래의 ‘Boundary를 평가할 때 ARN 종류 구분’에서 두 경로를 비교한다.

```mermaid
flowchart TD
    accTitle: 자격 증명 정책에 의존하는 요청의 평가 예
    accDescr: 예제 경로에서는 명시적 거부가 없고 적용되는 조직 정책과 권한 경계 및 세션 정책 범위를 만족하며 자격 증명 정책이 허용해야 한다.
    Req["요청"] --> Explicit["명시적 Deny 없음"]
    Explicit --> Org["RCP·SCP 범위 충족"]
    Org --> Identity["자격 증명 정책의 Allow"]
    Identity --> Limit["Boundary·세션 정책<br/>범위 충족"]
    Limit --> Grant["허용"]
```

이 경로에서는 적용되는 조건을 모두 통과해야 허용된다. 어느 정책에서든 요청에 적용되는 명시적 거부(explicit deny)가 있으면 즉시 거부한다. 이후 AWS는 RCP와 SCP 범위를 확인하고 리소스 정책과 자격 증명 정책의 허용 여부를 평가한다. 리소스 정책이 부여하는 권한에 따라 Boundary·세션 정책의 평가가 달라지는 경우는 아래에서 다룬다.
- **경계 계층**: SCP(Service Control Policy)는 적용 대상 계정의 주체가 행사할 수 있는 권한 범위를 제한하고, Permission Boundary는 IAM 사용자/역할의 identity policy가 부여할 수 있는 최대 범위를 제한한다. 둘 다 그 자체로 권한을 부여하지 않는다. resource policy가 주체나 세션에 직접 부여한 권한까지 항상 같은 교집합으로 제한하는 것은 아니므로 아래 예외를 함께 확인한다.
- **정책 조건(Condition)**: 단순히 액션과 리소스만 제한하는 것을 넘어, 소스 IP, MFA 사용 여부, 태그, 요청 시간대 같은 조건으로 권한을 더 세밀하게 제약할 수 있다. `aws:PrincipalOrgID` 조건으로 조직 외부 계정의 접근을 차단하거나, `aws:MultiFactorAuthPresent`로 민감한 작업에 MFA를 강제하는 식이다.

### 권한 축소 워크플로
```mermaid
flowchart TD
    accTitle: CloudTrail 이력에서 권한 초안을 만들고 사용 여부 재검토
    accDescr: 수집한 API 호출에서 정책 초안을 만든 뒤 필요한 범위로 좁힌다. 적용 후 마지막 사용 이력을 살펴 권한을 다시 검토한다.
    Trace["CloudTrail<br/>API 호출 이력 수집"] --> Draft["Access Analyzer<br/>호출 이력으로 정책 초안 생성"]
    Draft --> Apply["사용자 관리형 정책으로 좁혀 적용"]
    Apply --> Watch["Access Advisor<br/>권한의 마지막 사용 확인"]
    Watch -->|축소 검토| Apply
```

AWS Managed Policy를 초기 초안으로 활용할 수 있지만 운영에 넓은 권한을 먼저 열어야 하는 것은 아니다. 필요한 권한을 식별하고 실제 사용 이력(CloudTrail, Access Advisor의 last accessed 정보)을 근거로 점진적으로 좁혀나가는 반복적 축소(iterative narrowing) 방식이다. IAM Access Analyzer는 CloudTrail 로그를 분석해 지원하는 서비스의 액션/서비스 수준 사용 정보를 기반으로 정책 초안을 생성한다. 리소스 범위·조건은 추가 보완이 필요하다.

## 실무 관점
- **와일드카드 남용**: `"Action": "s3:*"`, `"Resource": "*"`처럼 서비스 전체나 모든 리소스에 권한을 여는 패턴이 가장 흔한 위반이다. 특정 버킷의 특정 prefix에 대한 `GetObject`/`PutObject`만 필요한데도 관리 편의를 위해 전체를 열어두면, 해당 역할의 자격증명이 유출됐을 때 피해 범위가 계정 전체 S3로 확대된다.
- **역할 위임 체인**: EC2의 instance profile, ECS의 task role, Lambda의 execution role처럼 애플리케이션에 임시 자격증명을 전달할 때, 애플리케이션 하나가 필요로 하는 권한보다 훨씬 넓은 "공용" 역할을 여러 서비스가 공유하는 경우가 많다. 서비스별로 역할을 분리해 침해 영향을 제한한다. ECS의 task execution role은 이미지 pull·로그 전송·task 정의의 시크릿 주입 등을 수행하는 ECS/Fargate 에이전트용이다. 컨테이너 애플리케이션의 S3 호출 등에 필요한 task role과 구분한다.
- **Permission Boundary와 위임 관리** — 플랫폼팀이 팀별 역할 관리를 위임할 때는 수정 가능한 역할을 팀 범위로 묶고, 해당 역할을 만들 때 승인된 boundary를 의무화한다. boundary 정책의 수정과 역할에 붙인 boundary의 교체·제거는 플랫폼팀이 맡는다. 역할을 생성하거나 기존 정책을 연결하는 흐름에서 이 두 조건을 함께 확인한다.
- **장기 자격증명 대신 역할 기반 임시 자격증명**: IAM 사용자의 액세스 키를 코드에 심는 대신, EC2는 instance profile, ECS 애플리케이션은 task role, Lambda는 execution role을, CI 파이프라인은 OIDC 연동 역할(AssumeRoleWithWebIdentity)을 쓰는 것이 표준이다. 자세한 로테이션/유출 대응은 [[시크릿 관리]]에서 다룬 내용과 이어진다.
- **정기 감사의 필요성**: 프로젝트 초기에 최소 권한으로 설계해도 시간이 지나며 임시로 추가한 권한이 방치되는 권한 잠식(permission creep)이 발생한다. IAM Access Analyzer의 외부 접근 분석과 Access Advisor의 미사용 권한 리포트를 정기적으로(예: 분기별) 검토해 사용하지 않는 권한을 제거해야 한다.
- **임시 역할의 수명** — 테스트나 PoC에 사용한 관리자 역할은 종료 뒤 제거하거나 위임 관계를 닫는다. 운영 중에도 누가 이 역할을 사용할 수 있는지와 실제 권한 범위를 확인한다.

### 조직 정책의 적용 대상을 확인한다

AWS Organizations의 서비스 제어 정책(Service Control Policy, SCP)은 멤버 계정의 주체가 행사할 수 있는 권한을 제한한다. 리소스 제어 정책(Resource Control Policy, RCP)은 지원 서비스에서 멤버 계정의 리소스에 대한 권한 상한을 정한다. 따라서 지원되는 리소스에 조직 외부 계정이 접근하는 요청도 RCP의 평가를 받을 수 있다. 관리 계정의 리소스는 RCP 적용 대상에서 제외된다.

SCP는 관리 계정과 서비스 연결 역할(service-linked role)에 적용되지 않는다. A 계정의 앱이 B 계정의 S3 객체를 읽는다면 **어느 계정의 역할로 서명한 요청인지**부터 확인한다.

| 호출 경로 | 권한을 확인할 위치 |
|---|---|
| A 역할로 B 버킷에 직접 `GetObject` | A 역할의 객체 읽기 권한과 B 버킷 정책의 교차 계정 허용 |
| 먼저 A 역할로 B의 읽기 역할을 인수 | A 역할의 `sts:AssumeRole` 허용과 B 역할의 신뢰 정책 |
| 이어서 B 역할 세션으로 B 객체 읽기 | B 역할 세션의 읽기 권한과 B 버킷에 적용되는 정책 |

셋째 행에서는 B 역할의 임시 자격 증명으로 새 요청을 보낸다. 같은 계정의 예로, B 역할 정책이 읽기를 허용하고 다른 제한이 없으면 버킷 정책에 A 역할의 허용을 추가할 필요가 없다. 각 단계에 적용되는 명시적 거부와 조직 정책도 확인한다. 예를 들어 첫 행은 A 주체의 SCP와 B 리소스의 RCP가 권한을 제한할 수 있다.

### Boundary를 평가할 때 ARN 종류 구분

같은 계정의 resource policy에서 IAM role ARN을 허용하는 것과 STS role session ARN을 직접 허용하는 것은 평가가 다르다. AWS 문서는 전자는 permissions boundary·session policy의 implicit deny에 제한되지만, 후자의 직접 세션 허용은 identity policy·boundary·session policy의 implicit deny로 제한되지 않는다고 설명한다. 적용되는 explicit deny는 여전히 우선한다. 역할에 boundary를 추가한 뒤에는 리소스 정책의 허용 방식도 검토한다. 예를 들어 동일 계정에서 와일드카드 `Principal`을 `aws:PrincipalArn` 조건으로 제한한 허용은 `Principal`에 역할 ARN을 직접 적은 경우와 평가 결과가 달라질 수 있다. AWS는 이 경우 boundary·세션 정책의 암묵적 거부만으로 권한을 제한할 수 없다고 명시한다.

또한 boundary가 붙은 사용자·역할에 resource policy의 `Deny` + `NotPrincipal`을 적용하면, 예외로 적어 놓은 주체까지 접근이 거부될 수 있다. AWS는 이러한 제한에 `aws:PrincipalArn`과 `ArnNotEquals` 조건을 검토하도록 안내한다. 단순 문법 교체로 끝내지 말고 실제 주체 유형·교차 계정 여부·적용 정책을 포함해 허용 및 거부 사례를 확인한다.

### 역할 체인의 세션 수명은 대상 역할 설정만으로 결정되지 않는다

역할을 assume해 받은 임시 자격증명으로 다시 AssumeRole하는 역할 체인(role chaining)은 AWS CLI/API 세션이 최대 1시간으로 제한된다. 대상 역할의 최대 세션 시간을 더 길게 설정해도 이 한도는 늘어나지 않으며, 체인 호출에서 DurationSeconds를 1시간보다 크게 요청하면 실패한다. 긴 배포나 배치가 중간에 인증 실패를 겪으면 권한 정책뿐 아니라 실제 AssumeRole 경로와 반환된 자격증명의 만료 시각을 확인한다.

작업 시작 시 받은 access key·secret key·session token을 고정 환경변수로 복사했다면 원래 발급 경로의 갱신이 실행 중인 프로세스에 자동 반영된다고 가정하지 않는다. 사용하는 자격증명 공급자와 갱신 경로를 확인하고, 갱신 이후의 새 API 호출까지 시험한다. 만료로 실패한 API와 이미 완료된 외부 작업을 구분해 업무 전체를 무조건 재실행하지 않는다.

### MFA 조건은 키 부재까지 평가한다

`aws:MultiFactorAuthPresent`의 `false`와 키 부재는 다르다. 장기 액세스 키로 서명한 CLI/API 요청이나 연합 신원에는 이 키가 없으므로 `Deny`에 `Bool: false`만 붙이면 그 요청은 해당 거부 조건에 걸리지 않는다. 다른 정책에 Allow가 남아 있으면 “MFA 없는 호출을 막았다”는 의도와 달리 접근이 가능할 수 있다.

두 정책 모두 `Deny`에서 같은 키를 `false`와 비교한다. 달라지는 것은 조건 연산자다.

| 요청의 MFA 키 | `Bool` | `BoolIfExists` |
|---|---|---|
| `true` | 이 Deny 미적용 | 이 Deny 미적용 |
| `false` | 거부 | 거부 |
| 키 없음 | 이 Deny 미적용 | 거부 |

키 부재까지 막으려는 대화형 사용자 정책은 `BoolIfExists: false`의 거부 범위를 검토한다. 이를 워크로드 역할이나 연합 사용자에게 일괄 적용하면 정상 자동화도 차단할 수 있다. 연합 인증의 MFA는 IdP가 검증한 인증 방법을 세션 태그 등으로 전달하는 별도 신뢰 계약이 필요하다. 반대로 `Allow`의 `BoolIfExists: true`는 키 없는 장기 자격증명도 통과시키므로 엄격한 MFA 필수 조건으로 해석하지 않는다. 적용할 작업·리소스·주체를 좁히고 키 true/false/부재의 세 경우를 각각 검증한다.

## 심화 Q&A

### Q. SCP와 Permission Boundary는 둘 다 "상한선"을 정의하는데 실무에서 어떻게 구분해서 쓰는가?
A. 서비스 제어 정책(SCP)은 조직 루트·OU·계정에 연결해 멤버 계정의 IAM 주체가 행사할 수 있는 권한의 상한을 정한다. 멤버 계정의 관리자 권한에도 이 상한이 적용된다. 관리 계정의 IAM 주체와 서비스 연결 역할(service-linked role)은 SCP 제한 대상에서 제외된다. 권한 경계(permissions boundary)는 개별 IAM 사용자·역할에 부여할 자격 증명 정책의 상한을 정한다. 어느 쪽도 그것만으로 동작을 허용하지 않는다.

### Q. Identity 정책에서는 허용했는데 Resource 정책에서는 언급이 없으면 접근이 되는가?
A. 같은 계정에서는 자격 증명 정책의 허용이 적용되고 권한 상한을 충족하면, 별도 리소스 정책 없이도 허용될 수 있다. IAM 역할의 신뢰 정책이나 KMS 키 정책처럼 리소스 정책의 명시적 허용이 필요한 경우에는 해당 정책을 확인한다. 교차 계정에서 양쪽의 허용을 확인하는 순서는 [[#조직 정책의 적용 대상을 확인한다]]를 참고한다.

### Q. AWS Managed Policy와 실사용 이력을 초기 권한 설계에 어떻게 활용하는가?
A. AWS Managed Policy의 액션을 초안 후보로 검토하고, 워크로드의 정상 호출·배포·복구 흐름에서 필요한 권한을 추린다. CloudTrail의 호출 액션과 결과를 대조하고 지원되는 리소스 ARN·조건을 적용한다. 스테이징에서 정상 동작과 의도한 접근 거부를 모두 검증한 뒤 운영 정책을 교체한다.

### Q. IAM Access Analyzer가 생성해주는 정책만 그대로 적용하면 최소 권한이 완성되는가?
A. CloudTrail 기반 정책 생성은 거부된 호출도 분석하므로 후보마다 업무상 허용해야 할 동작인지 확인한다. 반대로 S3 객체 접근 같은 데이터 이벤트의 액션 수준 권한과 `iam:PassRole`은 생성 정책에서 자동으로 도출되지 않는다. `PassRole` 검증은 CloudTrail의 별도 이벤트 대신 역할을 전달한 리소스 생성·변경 API 기록에서 수행한다. 예를 들어 Lambda 함수 생성 이벤트에서 전달된 실행 역할을 확인할 수 있다.

정책을 교체하기 전에 저빈도 배치·복구 작업을 재현하고, 데이터 접근은 실제 호출과 리소스 ARN을, 역할 전달은 허용된 역할 ARN과 대상 서비스를 점검한다. 적용 뒤 새로 발생한 `AccessDenied`는 업무 실패와 의도한 거부로 구분한다.

### Q. 최소 권한을 지나치게 강하게 적용하면 어떤 운영 리스크가 생기는가?
A. 장애 대응처럼 예외적으로 넓은 권한이 즉시 필요한 상황에서, 평소에 너무 좁게 잠가둔 정책 때문에 대응이 지연될 수 있다. 이런 경우를 위해 평상시에는 최소 권한을 유지하되, 승인 절차를 거쳐 제한된 시간 동안만 넓은 권한을 부여하는 임시 권한 상승(just-in-time elevation, 예: IAM Identity Center의 임시 세션이나 별도의 break-glass 역할)을 별도로 설계해두는 것이 트레이드오프를 해소하는 방법이다.

### Q. Kubernetes RBAC과 AWS IAM의 최소 권한 개념은 어떻게 연결되는가?
A. 두 시스템 모두 "주체(principal)-액션-리소스"를 명시적으로 매칭시키는 default-deny 모델을 공유한다. EKS 환경에서는 IRSA(IAM Roles for Service Accounts)나 Pod Identity로 Kubernetes ServiceAccount와 AWS IAM 역할을 연결하는데, 이때 파드 하나에 클러스터 전체가 공유하는 넓은 IAM 역할을 붙이면 Kubernetes RBAC으로 파드 간 권한을 아무리 세밀하게 나눠도 AWS 리소스 접근 권한은 여전히 뭉뚱그려진 채로 남는다. 두 레이어의 최소 권한을 함께 설계해야 한 쪽에서 뚫려도 다른 쪽이 방어선이 된다.

## 관련 개념
- [SSRF와 아웃바운드 요청 검증](../../보안/애플리케이션%20보안/SSRF와%20아웃바운드%20요청%20검증.md)
- [시크릿 관리](../IaC와%20배포/시크릿%20관리.md) — 권한을 줄이거나 키를 교체한 뒤 기존 연결과 새 인증이 각각 어떻게 동작하는지 본다.
- [VPC 구조](../클라우드/VPC%20구조.md)
- [AWS 핵심 컴퓨트와 네트워크 서비스](../클라우드/AWS%20핵심%20컴퓨트와%20네트워크%20서비스.md)
- [컨테이너 이미지 보안 스캔](컨테이너%20이미지%20보안%20스캔.md)

## 참고 자료

- [AWS IAM policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) — 동일 계정 리소스 정책의 역할·세션별 평가, `aws:PrincipalArn`의 적용 범위와 명시적 거부.
- [AWS IAM 교차 계정 평가](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html) — 요청 계정의 자격 증명 정책과 리소스 계정의 리소스 정책 평가.
- [IAM Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) — identity 권한 상한과 resource grants; identity 정책 교집합·동일 계정 role/session ARN 직접 허용·Deny+NotPrincipal 주의.
- [AWS Organizations RCP](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) — 지원 서비스, 외부 주체의 멤버 계정 리소스 접근, 관리 계정 제외와 권한 상한.
- [AWS Organizations SCP](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) — management account·service-linked role 제외.
- [ECS 역할 구분](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html) — ECS task role과 execution role 구분.
- [task execution role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html) — ECS task execution role의 권한 범위.
- [AWS STS AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) — 교차 계정 역할 인수의 신뢰 정책, 임시 자격 증명의 권한과 역할 체인의 1시간 한도.
- [AWS IAM aws:MultiFactorAuthPresent](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-multifactorauthpresent) — 장기 키/연합 신원의 MFA 키 부재·Deny Bool/BoolIfExists·Allow BoolIfExists; 조건 미적용과 최종 Allow 구분.
- [IAM Access Analyzer 정책 생성](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html) — CloudTrail 기반 후보 생성·거부 이벤트 포함·데이터 이벤트 액션 및 PassRole 제약.
- [AWS IAM PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) — 역할 전달 범위와 리소스 생성·변경 이벤트 감사.
