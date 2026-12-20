---
category: "인프라와 운영/보안 운영"
tags: ["operations", "aws", "iam", "클라우드보안", "access-control"]
aliases: ["Identity and Access Management", "Principle of Least Privilege"]
updated: 2026-12-20
---

# 클라우드 IAM 최소 권한 원칙

## 핵심 정의
최소 권한 원칙(Principle of Least Privilege)은 사용자, 역할(role), 서비스 같은 주체(principal)에 맡겨진 작업에 필요한 권한만 부여한다는 원칙이다. AWS IAM(Identity and Access Management)에서 기본은 거부(default deny)다. 허용 정책을 작성할 때 누가 호출하는지, 어떤 액션을 실행하는지, 어떤 리소스에 어떤 조건으로 접근하는지를 정한다.

예를 들어 정산 앱이 매일 정해진 이름의 파일을 한 번 읽는다고 하자. 파일 이름을 이미 알고 있다면 버킷 전체를 나열하거나 다른 파일을 쓸 필요가 없다. 이렇게 권한을 좁히면 [[#파일이 없는데도 403이 나오는 경우|파일이 없는 날에도 403을 받을 수 있다]].

## 동작 원리 / 구조

### 한 파일을 읽는 데 필요한 권한

앱은 같은 계정의 일반 Amazon S3 버킷에서 현재 버전의 `daily/42.csv`를 읽는다. 여기서는 S3가 관리하는 키로 서버 측 암호화(SSE-S3)를 사용한다. 아래는 정산 역할에 붙일 자격 증명 정책(identity-based policy)의 예다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-settlement/daily/42.csv"
    }
  ]
}
```

`Resource`는 버킷 이름 뒤에 객체 키까지 붙인 AWS 리소스 이름(Amazon Resource Name, ARN)이다. 이 문장 하나가 허용하는 범위를 보면 다음과 같다.

| 앱이 요청한 작업 | 위 정책의 허용 범위 |
|---|---|
| 현재 42번 파일 읽기 | 포함 |
| 같은 파일의 메타데이터만 읽기 | 포함 |
| 43번 파일 읽기 | 객체 ARN이 다름 |
| 42번 파일의 특정 버전 읽기 | `s3:GetObjectVersion` 필요 |
| `daily/`의 객체 목록 조회 | 버킷에 `s3:ListBucket` 필요 |

현재 파일을 읽는 `GetObject`와 메타데이터를 읽는 `HeadObject`는 여기서 같은 액션을 검사한다. 앱이 파일 이름을 찾기 위해 `ListObjectsV2`까지 호출한다면 [[#목록에 나온 파일을 모두 읽을 수 있을까?|목록을 조회할 범위]]를 따로 정한다.

### 권한 평가 흐름
앞의 허용 문장이 있어도 최종 결과는 달라질 수 있다. 버킷 정책에서 앱에 별도 허용을 주지 않은 상태로 42번 파일을 읽는 경우를 보자.

```mermaid
---
config:
  flowchart:
    rankSpacing: 26
---
flowchart TD
    accTitle: 정산 앱의 S3 파일 읽기 권한 판단
    accDescr: GetObject 요청에 적용되는 명시적 Deny가 하나라도 있으면 거부한다. 없으면 역할의 자격 증명 정책이 이 요청을 허용하고 적용되는 RCP, SCP, 권한 경계와 세션 정책의 범위에 들어야 한다. 하나라도 빠지면 거부한다.
    Req{"명시적 Deny?"}
    Req -->|있음| Deny["거부"]
    Req -->|없음| Allowed{"역할의 Allow와<br/>적용 상한 모두 충족?"}
    Allowed -->|예| Grant["허용"]
    Allowed -->|아니요| Deny
```

거부를 판단할 때는 요청에 적용되는 명시적 거부(`Deny`)부터 본다. 거부가 없으면 역할의 허용(`Allow`)과 함께 다음 제한도 확인한다.

- **조직**의 서비스 제어 정책(Service Control Policy, SCP)은 호출하는 쪽의 권한을, 리소스 제어 정책(Resource Control Policy, RCP)은 대상 리소스에 대한 권한을 제한한다.
- **역할**의 권한 경계(permissions boundary)는 역할의 자격 증명 정책으로 부여할 수 있는 최대 범위를 정한다. **세션**에 정책을 추가하면 그 세션에서 사용할 권한이 더 줄어들 수 있다.
- **조건**(`Condition`)이 있으면 요청의 출발지, 주체가 속한 조직, 태그나 요청 시각 등이 그 조건에 맞는지도 본다.

상한만으로 읽기 권한이 생기지는 않는다. 같은 계정에서 리소스 정책이 직접 권한을 부여한 경우는 [[#Boundary를 평가할 때 ARN 종류 구분|권한을 받은 주체의 ARN]]을 따로 확인한다.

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

IAM Access Analyzer는 CloudTrail에서 지원되는 서비스의 사용 이력을 읽어 정책 초안을 만든다. 마지막 접근 이력(Access Advisor)은 평소 사용하지 않는 권한을 찾는 단서다. 저빈도 복구 작업이 수집 기간에 없었거나 권한 오류로 끝난 요청이 기록됐을 수 있으므로 [[#Q. IAM Access Analyzer의 정책 초안에서 무엇을 다시 확인할까?|초안에 들어간 요청과 빠진 요청]]을 함께 검토한다.

## 실무 관점

### 파일이 없는데도 403이 나오는 경우

앞의 역할이 42번 파일을 읽도록 허용돼 있다. 그런데 아직 업로드되지 않아 해당 키가 없다. 일반 버킷의 `GetObject`·`HeadObject`에서 S3가 반환하는 상태는 버킷 목록 권한에 따라 다르다.

| 버킷 목록 조회 권한 | 존재하지 않는 객체의 응답 |
|---|---|
| 없음 | 403 |
| 있음 | 404 |

**403만으로 파일의 존재 여부를 단정할 수 없다.** 오류를 404로 바꾸려고 목록 권한부터 늘리면 읽기 역할의 업무 범위도 넓어진다. 먼저 업로드 결과와 버킷·객체 키, 실제 요청 주체, 적용되는 정책을 대조한다.

### 목록에 나온 파일을 모두 읽을 수 있을까?

이번에는 버전 관리를 켜지 않은 버킷에 `daily/42.csv`, `daily/43.csv`, `daily-old/41.csv`가 있다. 정산 앱이 `daily/` 아래 파일 이름을 확인해야 해서 [[#한 파일을 읽는 데 필요한 권한|앞의 정책]]의 `Statement` 배열에 두 번째 문장을 넣었다. 다른 허용이나 제한은 없다고 하자.

```json
{
  "Effect": "Allow",
  "Action": "s3:ListBucket",
  "Resource": "arn:aws:s3:::example-settlement",
  "Condition": {
    "StringEquals": { "s3:prefix": "daily/" }
  }
}
```

| 앱의 요청 | 두 문장으로 가능한 작업 |
|---|---|
| 목록 조회, 접두사 `daily/` | 42번과 43번의 키가 보임 |
| 목록 조회, 접두사 `daily` 또는 `daily/42` | 둘 다 조건 불일치 |
| 42번과 43번을 각각 읽기 | 42번만 허용 |

`StringEquals`는 **요청에 넣은 접두사**를 정확히 비교한다. `daily/42`로 더 좁혀 요청해도 `daily/`와 다르다. 조건이 맞은 첫 행에서는 S3가 그 접두사로 시작하는 **객체 키**를 나열한다. 43번이 목록에 있어도 그 객체의 내용을 읽을 권한은 여전히 없다.

### 어떤 역할을 바꿔야 할까?

ECS에서 정산 앱이 쓰는 역할과 컨테이너를 시작하는 에이전트의 역할은 다르다. 같은 작업 정의에서 오류가 생겨도 발생한 단계를 보면 점검할 역할을 좁힐 수 있다.

| 실패한 작업 | 먼저 확인할 역할 |
|---|---|
| Fargate가 이미지를 가져오거나 작업 정의의 시크릿을 주입 | 작업 실행 역할(task execution role) |
| 실행된 앱이 S3에서 42번 파일을 읽음 | 작업 역할(task role) |

EC2에서는 인스턴스 프로파일로 연결한 역할, Lambda에서는 실행 역할을 확인한다. CI는 OIDC(OpenID Connect) 연동으로 역할의 임시 자격 증명을 받을 수 있다. 여러 앱이 한 역할을 공유하면 정산 앱에 준 허용을 다른 앱도 쓰게 된다. 업무별로 역할을 나누고 [[시크릿 관리|자격 증명의 발급과 갱신 경로]]를 확인한다.

권한 관리 자체를 위임할 때도 범위를 정한다. 예를 들어 팀이 자기 역할을 만들 때 승인된 경계를 붙이도록 하고, 경계 정책의 편집과 교체·제거는 플랫폼 팀에 맡긴다. 임시 역할을 만들었다면 작업 뒤 신뢰 관계와 정책이 남아 있는지도 점검한다.

### 조직 정책의 적용 대상을 확인한다

AWS Organizations에서 SCP는 멤버 계정의 주체에, RCP는 지원 서비스의 멤버 계정 리소스에 적용한다. 외부 계정에서 요청해도 대상 리소스의 RCP가 적용될 수 있다. 관리 계정의 주체는 SCP 대상에서, 관리 계정의 리소스는 RCP 대상에서 빠진다. 두 정책 모두 서비스 연결 역할(service-linked role)의 권한을 제한하지 않는다.

A 계정의 앱이 B 계정의 S3 객체를 읽는다. 아래 표에서 **첫 행은 직접 요청**이고, **나머지 두 행은 먼저 역할을 바꾼 뒤 읽는 흐름**이다.

| 호출 경로 | 권한을 확인할 위치 |
|---|---|
| A 역할로 B 버킷에 직접 `GetObject` | A 역할의 객체 읽기 권한과 B 버킷 정책의 교차 계정 허용 |
| 먼저 A 역할로 B의 읽기 역할을 인수 | A 역할의 `sts:AssumeRole` 허용과 B 역할의 신뢰 정책 |
| 이어서 B 역할 세션으로 B 객체 읽기 | B 역할 세션의 읽기 권한과 B 버킷에 적용되는 정책 |

직접 요청에는 A 주체의 SCP와 B 리소스의 RCP가 적용될 수 있다. 셋째 행에서는 보안 토큰 서비스(Security Token Service, STS)에서 받은 B 역할의 임시 자격 증명으로 읽기 요청에 서명한다. B 역할이 읽기를 허용하고 다른 제한이 없다면 버킷 정책에 A 역할의 허용을 추가할 필요가 없다. 각 요청에 적용되는 명시적 거부도 확인한다.

### Boundary를 평가할 때 ARN 종류 구분

권한 경계(permissions boundary)를 적용한 역할을 점검할 때는 같은 계정의 리소스 정책이 **누구에게** 허용을 주는지 확인한다. 리소스 정책은 작업을 허용하지만 역할의 권한 경계에는 그 작업이 빠져 있다고 하자. 명시적 거부가 없다면 경계의 **암묵적 거부**가 이 허용을 막을까?

| 리소스 정책의 허용 대상 | 경계가 막는가? |
|---|---|
| `Principal`에 역할 ARN 지정 | 예 |
| `Principal`에 STS 역할 세션 ARN 지정 | 아니요 |
| `Principal`에 `*`, `aws:PrincipalArn` 조건에 역할 ARN 지정 | 아니요 |

적용되는 명시적 거부는 어느 행에서든 우선한다. 역할에 경계를 붙인 사실만으로 판단하지 말고, 기존 리소스 정책의 주체와 조건까지 대조한다.

권한 경계가 있는 사용자·역할에 리소스 정책의 `Deny`와 `NotPrincipal`을 함께 적용하면, 예외로 적어 놓은 주체까지 접근이 거부될 수 있다. AWS는 이러한 제한에 `aws:PrincipalArn`과 `ArnNotEquals` 조건을 검토하도록 안내한다. 단순 문법 교체로 끝내지 말고 실제 주체 유형·교차 계정 여부·적용 정책을 포함해 허용 및 거부 사례를 확인한다.

### 역할 체인의 세션 수명은 대상 역할 설정만으로 결정되지 않는다

역할을 인수해 받은 임시 자격 증명으로 다시 `AssumeRole`을 호출하는 역할 체인(role chaining)에서 CLI·API로 받는 다음 역할 세션은 최대 1시간이다. 대상 역할이 최대 4시간으로 설정돼 있어도 `DurationSeconds`에 7,200초를 요청하면 호출이 실패한다. 3,600초로 줄여 성공했다면 실제 만료 시각은 응답에서 확인한다.

작업 시작 시 받은 access key·secret key·session token을 고정 환경변수로 복사했다면 원래 발급 경로의 갱신이 실행 중인 프로세스에 자동 반영된다고 가정하지 않는다. 사용하는 자격증명 공급자와 갱신 경로를 확인하고, 갱신 이후의 새 API 호출까지 시험한다. 만료로 실패한 API와 이미 완료된 외부 작업을 구분해 업무 전체를 무조건 재실행하지 않는다.

### MFA 조건은 키 부재까지 평가한다

다중 인증(Multi-Factor Authentication, MFA)을 검사할 때 `aws:MultiFactorAuthPresent`가 `false`인 요청과 키가 아예 없는 요청을 구분한다. 장기 액세스 키로 서명한 CLI·API 요청이나 연합 신원의 요청에는 이 키가 없다.

두 정책 모두 `Deny`에서 같은 키를 `false`와 비교한다. **이 거부 조건을 통과한 요청**이 실제로 허용되는지는 다른 정책과 제한도 확인해야 한다.

| 요청의 MFA 키 | `Bool` | `BoolIfExists` |
|---|---|---|
| `true` | 이 Deny 미적용 | 이 Deny 미적용 |
| `false` | 거부 | 거부 |
| 키 없음 | 이 Deny 미적용 | 거부 |

키 부재까지 막으려면 `Deny`의 `BoolIfExists: false`가 어떤 주체에 적용되는지 살핀다. 워크로드 역할이나 연합 사용자에게 일괄 적용하면 정상 자동화도 차단할 수 있다. 연합 인증의 MFA 여부는 신원 제공자(IdP)가 검증한 인증 방법을 세션 태그 등으로 전달해 확인한다.

`Allow`에서 `BoolIfExists: true`를 쓰면 키가 없는 요청도 그 조건을 만족한다. MFA를 필수로 두려는 정책은 해당 작업·리소스·주체에 대해 표의 세 경우를 각각 검증한다.

## 심화 Q&A

### Q. 팀의 역할 관리에 권한 경계를 붙였다면 조직 정책도 필요한가?

팀이 만드는 개별 역할의 상한과 멤버 계정 전체에 적용할 상한이 다르면 둘을 함께 쓸 수 있다. 예를 들어 팀 내부의 정산 역할은 읽기로 제한하고, 조직 단위(OU) 아래 모든 멤버 계정에 적용할 공통 제한은 SCP에 둔다. SCP의 제한은 멤버 계정의 관리자 권한에도 적용된다.

### Q. 자격 증명 정책에서 허용했다면 리소스 정책에도 허용이 필요한가?
같은 계정에서는 자격 증명 정책의 허용이 적용되고 권한 상한을 충족하면, 별도 리소스 정책 없이도 허용될 수 있다. IAM 역할의 신뢰 정책이나 KMS 키 정책처럼 리소스 정책의 명시적 허용이 필요한 경우에는 해당 정책을 확인한다. 교차 계정에서 양쪽의 허용을 확인하는 순서는 [[#조직 정책의 적용 대상을 확인한다]]를 참고한다.

### Q. 관리형 정책에서 필요한 AWS 권한을 어떻게 추릴까?
AWS 관리형 정책(AWS Managed Policy)의 액션을 초안 후보로 검토하고, 워크로드의 정상 호출·배포·복구 흐름에서 필요한 권한을 추린다. CloudTrail의 호출 액션과 결과를 대조하고 지원되는 리소스 ARN·조건을 적용한다. 스테이징에서 정상 동작과 의도한 접근 거부를 모두 검증한 뒤 운영 정책을 교체한다.

### Q. IAM Access Analyzer의 정책 초안에서 무엇을 다시 확인할까?
거부된 호출이 업무에 필요한지, 실제 사용했는데도 빠진 권한이 있는지 확인한다. CloudTrail이 기록한 API 호출과 정책 생성기가 반영한 범위가 다를 수 있다.

| 항목 | 정책 생성 | 검토할 근거 |
|---|---|---|
| 거부된 API 호출 | 분석에 포함 | 업무상 허용이 필요한가? |
| S3 객체 접근 | 개별 액션 추출 불가 | [[감사 로그와 보안 모니터링#CloudTrail 조회 결과 없음이 활동 없음의 증거는 아니다\|별도로 수집한 S3 데이터 이벤트]] |
| `iam:PassRole` | 초안에 빠짐 | 역할을 넘긴 API 호출 기록 |

예를 들어 Lambda 함수 생성 요청에서 어떤 실행 역할을 전달했는지 확인한다. CloudTrail에는 `iam:PassRole` 자체가 별도 호출로 기록되지 않는다.

정책을 교체하기 전에 저빈도 배치·복구 작업을 재현하고, 데이터 접근은 실제 호출과 리소스 ARN을, 역할 전달은 허용된 역할 ARN과 대상 서비스를 점검한다. 적용 뒤 새로 발생한 `AccessDenied`는 업무 실패와 의도한 거부로 구분한다.

### Q. 장애 대응에만 필요한 권한도 상시 허용할까?

평소의 정산 역할을 유지하면서 복구 작업이 필요할 때만 승인받아 별도 역할을 쓰게 할 수 있다. 누가 누구에게 요청할지, 얼마 동안 쓸 수 있는지, 사용 기록을 어디에 남길지 정하고 복구 훈련에서 접근과 만료를 함께 확인한다.

### Q. EKS 앱에서 RBAC과 IAM은 각각 무엇을 검사할까?
주문 앱이 ConfigMap은 읽어도 S3에 정산 파일을 쓰지 못할 수 있다. Pod의 서비스 계정으로 Kubernetes API를 호출할 때는 역할 기반 접근 제어(Role-Based Access Control, RBAC)를 확인한다. S3 요청은 앱이 실제로 사용한 AWS 자격 증명을 기준으로 살펴본다.

| 거절된 요청 | 먼저 확인할 권한 |
|---|---|
| 주문 네임스페이스에서 ConfigMap 한 개 읽기 | 해당 ServiceAccount가 그 ConfigMap을 `get`할 수 있는가? |
| S3 범용 버킷에 정산 파일 쓰기 | 실제 호출 주체가 그 객체 경로에 `s3:PutObject`를 할 수 있는가? |

IRSA(IAM Roles for Service Accounts) 또는 EKS Pod Identity로 ServiceAccount와 IAM 역할을 연결할 수 있다. 배포 환경에서 Kubernetes API와 S3 API 각각에 어떤 자격 증명이 사용됐는지 확인한다.

#### Pod Identity를 연결한 뒤 SDK가 쓰는 자격 증명

EKS Pod Identity를 연결해도 앱이 기존의 환경 변수 자격 증명이나 IRSA를 먼저 선택할 수 있다. IRSA는 웹 신원 토큰으로 STS에서 임시 자격 증명을 받는다. EKS Pod Identity는 컨테이너 자격 증명 공급자가 에이전트에서 받아 온다.

AWS SDK for Java 2.61.4와 Go v2의 `config` 1.34.2에서 기본 공급자를 비교했다. 각 행에서 새 설정으로 시작했다. 공유 설정 파일이나 JVM 시스템 속성의 키는 없었고 STS와 에이전트 응답은 로컬 서버가 대신했다.

정상 경로에서는 두 SDK가 같은 선택을 했다. 아래 호출 수는 각 SDK가 자격 증명을 처음 조회할 때의 값이다.

| 앱이 받은 설정 | 선택한 경로 | STS · 에이전트 호출 수 |
|---|---|---|
| 환경 변수 키 + IRSA + 컨테이너 | 환경 변수 | 0 · 0 |
| IRSA + 컨테이너 | 웹 신원 토큰 | 1 · 0 |
| 컨테이너만 | 컨테이너 | 0 · 1 |

**IRSA 설정은 있지만 조회가 실패하면** 결과가 달라졌다. 환경 변수 키를 빼고 웹 신원 토큰 파일 경로와 역할 ARN을 지정했다. 컨테이너 공급자는 정상으로 유지했다.

| 웹 신원 토큰 경로 | Java의 첫 조회 | Go의 첫 조회 |
|---|---|---|
| 파일이 없음 | 에이전트 사용 | 조회 실패 |
| 파일은 있지만 STS가 403 반환 | 에이전트 사용 | 조회 실패 |

파일이 없을 때 두 SDK 모두 STS를 호출하지 않았다. 두 번째 행에서는 각각 STS를 한 번 호출했다. Java는 첫 조회 중 공급자에서 예외가 발생하면 다음 공급자를 시도했다. Go는 설정을 읽을 때 웹 신원 공급자를 선택했고, 자격 증명 조회가 실패해도 에이전트를 호출하지 않았다.

파일이 없던 첫 행에서 토큰 파일을 복구한 뒤 Java의 같은 기본 공급자로 조회하자 이전에 성공한 컨테이너 공급자를 다시 썼다. 기본 공급자를 새로 만들자 웹 신원 토큰을 사용했다. **설정이 바뀐 시각과 실행 중인 앱이 다른 역할을 사용하기 시작한 시각은 다를 수 있다.**

전환한 앱에서는 실제 S3 요청과 같은 설정으로 STS `GetCallerIdentity`의 ARN을 확인한다. 기대한 역할이 맞으면 정산 경로에 쓸 수 있는지도 별도로 확인한다.

## 관련 개념
- [SSRF와 아웃바운드 요청 검증](../../보안/애플리케이션%20보안/SSRF와%20아웃바운드%20요청%20검증.md)
- [시크릿 관리](../IaC와%20배포/시크릿%20관리.md) — 권한을 줄이거나 키를 교체한 뒤 기존 연결과 새 인증이 각각 어떻게 동작하는지 본다.
- [VPC 구조](../클라우드/VPC%20구조.md)
- [AWS 핵심 컴퓨트와 네트워크 서비스](../클라우드/AWS%20핵심%20컴퓨트와%20네트워크%20서비스.md)
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md) — 빌드와 배포를 서로 다른 주체로 나눌 때 이미지 게시와 Deployment 수정에 필요한 권한을 구분한다.

## 참고 자료

### 정책 평가와 S3 작업

- [AWS IAM policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) — 동일 계정 리소스 정책의 역할·세션별 평가, `aws:PrincipalArn`의 적용 범위와 명시적 거부.
- [AWS IAM 교차 계정 평가](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html) — 요청 계정의 자격 증명 정책과 리소스 계정의 리소스 정책 평가.
- [S3 GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html) · [HeadObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html) — 일반 버킷에서 버전 지정 여부에 따른 액션, 객체가 없을 때의 403과 404.
- [S3 ListObjectsV2](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html) · [S3 정책 조건](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html) · [PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html) — 목록 조회의 접두사 조건과 범용 버킷의 객체 쓰기 권한.
- [IAM 문자열 조건](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html#Conditions_String) — `StringEquals`의 대소문자 구분과 완전 일치.
- [IAM Access Analyzer 정책 생성](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html) — CloudTrail 기반 후보 생성·거부 이벤트 포함·데이터 이벤트 액션 및 PassRole 제약.

### 역할과 조직의 권한 경계

- [ECS 역할 구분](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html) — ECS task role과 execution role 구분.
- [task execution role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html) — ECS task execution role의 권한 범위.
- [AWS IAM PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) — 역할 전달 범위와 리소스 생성·변경 이벤트 감사.
- [IAM Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) — 자격 증명 정책의 상한, 세션에 직접 부여한 권한과 `NotPrincipal`의 주의점.
- [AWS Organizations RCP](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) — 지원 서비스, 외부 주체의 멤버 계정 리소스 접근, 관리 계정 제외와 권한 상한.
- [AWS Organizations SCP](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) — 관리 계정의 주체와 서비스 연결 역할의 적용 예외.
- [AWS STS AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) — 교차 계정 역할 인수의 신뢰 정책, 임시 자격 증명의 권한과 역할 체인의 1시간 한도.
- [AWS IAM aws:MultiFactorAuthPresent](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-multifactorauthpresent) — 장기 키·연합 신원에서 키가 없을 때 `Bool`과 `BoolIfExists`의 평가.

### 자격 증명 선택과 호출자 확인

- [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) — 서비스 계정에 리소스와 작업별 권한을 연결하는 방식.
- [EKS Pod Identity 동작](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-how-it-works.html) · [EKS의 공급자 선택](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-minimum-sdk.html) — 컨테이너 공급자와 기존 공급자의 우선순위.
- [AWS SDK for Go v2 설정](https://github.com/aws/aws-sdk-go-v2/blob/config/v1.34.2/config/resolve_credentials.go#L103-L199) · [웹 신원 공급자 생성](https://github.com/aws/aws-sdk-go-v2/blob/config/v1.34.2/config/resolve_credentials.go#L489-L534) — `config` v1.34.2의 공급자 선택과 실제 조회 시점.
- [AWS SDK for Java 2.x의 기본 공급자](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html) · [공급자 체인 구현](https://github.com/aws/aws-sdk-java-v2/blob/2.61.4/core/auth/src/main/java/software/amazon/awssdk/auth/credentials/AwsCredentialsProviderChain.java#L102-L137) — 2.61.4의 첫 조회와 마지막으로 성공한 공급자 재사용.
- [AWS STS GetCallerIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetCallerIdentity.html) — 요청에 사용한 IAM 주체의 ARN 확인.
