---
category: "인프라와 운영/IaC와 배포"
tags: ["operations", "terraform", "iac", "devops", "provisioning"]
aliases: ["Infrastructure as Code", "IaC"]
updated: 2026-12-20
---

# Terraform과 IaC 원칙

## 핵심 정의
코드형 인프라(Infrastructure as Code, IaC)는 서버·네트워크 등의 원하는 구성을 코드로 기록해 변경 내역을 검토하고 여러 환경에 적용하는 방식이다. Terraform은 HCL(HashiCorp Configuration Language)로 선언한 구성과 실제 리소스를 대조해 무엇을 만들고 바꾸거나 없앨지 계획한다. 적용할 때는 프로바이더(provider)가 해당 서비스의 API를 호출한다.

주문 앱의 로그 수준을 `INFO`에서 `DEBUG`로 바꾸는 계획을 저장했다. 적용 전에 코드만 `WARN`으로 바꾸면 [[#계획을 저장한 뒤 코드를 고치면 어떤 값이 적용될까?|어떤 값이 적용될까?]] [[#잠금 장애와 저장된 plan의 운영 경계|다른 사람이 먼저 변경을 적용한 경우]]에는 저장한 계획을 쓸 수 있는지부터 확인한다.

## 동작 원리 / 구조

### 핵심 워크플로
```mermaid
---
config:
  flowchart:
    rankSpacing: 24
---
flowchart TD
    accTitle: Terraform 구성에서 상태 갱신까지
    accDescr: HCL 구성에 필요한 프로바이더와 모듈을 초기화한다. plan으로 변경안을 계산하고 사람이 검토 후 승인하면 apply가 API를 호출하고 상태를 갱신한다.
    A["HCL 구성 · init"] --> B["plan · 변경안 계산"]
    B -->|검토·승인| C["apply · API 호출"]
    C --> D["state 갱신"]
```

Terraform은 관리하는 리소스의 주소와 원격 ID, 마지막으로 관측한 속성을 상태(state)에 기록한다. 로컬 기본 파일은 `terraform.tfstate`다. 일반적인 `plan`에서는 이 기록으로 리소스를 찾아 실제 값을 조회하고, 원하는 구성과 비교한다. [[#리소스 갱신과 드리프트 탐지|조회 범위를 줄이면]] 외부에서 바뀐 값이 계획에 드러나지 않을 수 있다.

#### 계획을 저장하면 실제 값도 바뀔까?

Terraform 1.17.3에서 빈 디렉터리의 `main.tf`에 아래 두 리소스를 선언한다. 내장 `terraform_data`로 설정을 읽는 주문 앱을 표현했다. 외부 계정 없이 실행할 수 있다.

```hcl
resource "terraform_data" "settings" {
  input = "INFO"
}

resource "terraform_data" "api" {
  input = terraform_data.settings.output
}
```

같은 디렉터리에서 다음 명령을 차례로 실행한다. 두 리소스를 만드는 계획을 확인한 뒤 저장한 파일을 적용한다. 파일을 인수로 주면 추가 승인 없이 적용한다.

```bash
terraform init
terraform plan -out=reviewed.tfplan
terraform apply reviewed.tfplan
terraform show
```

이제 같은 `main.tf`의 `INFO`를 `DEBUG`로 바꾼다. 두 번째 계획을 저장한 뒤 적용하기 전에 **무엇이 바뀔 예정인지**와 **현재 두 리소스에 어떤 값이 남아 있는지**를 비교한다.

```bash
terraform plan -out=next.tfplan
terraform show next.tfplan
terraform show
```

- `terraform show next.tfplan`은 **저장한 계획**을 읽는다. `settings.input`은 `INFO → DEBUG`로 바뀔 예정이고, 두 리소스의 새 `output`은 적용해야 정해지는 값(`known after apply`)이다.
- 파일명을 뺀 `terraform show`는 **현재 state**를 읽는다. 두 `output` 모두 아직 `INFO`다.

#### 계획을 저장한 뒤 코드를 고치면 어떤 값이 적용될까?

여기서 한 가지 경로를 고른다. 입력을 `DEBUG`로 두거나 `main.tf`의 입력만 `WARN`으로 바꾼다. 둘 다 방금 저장한 `next.tfplan`을 적용한다. 마지막 명령은 현재 코드로 새 계획을 계산한다.

```bash
terraform apply next.tfplan
terraform show
terraform plan
```

| 적용 직전의 코드 | 적용 후 두 출력 | 다음 계획 |
|---|---|---|
| `DEBUG` 유지 | 모두 `DEBUG` | 변경 없음 |
| `WARN`으로 수정 | 모두 `DEBUG` | `WARN`으로 변경 2건 |

두 경우 모두 리소스 ID는 그대로다. **저장한 계획을 적용할 때는 파일 안에 확정된 작업을 실행한다.** 반면 인수 없이 `terraform apply`를 실행하면 현재 코드로 새 계획을 세운다.

두 경로를 모두 시험하려면 다른 빈 디렉터리에 [[#계획을 저장하면 실제 값도 바뀔까?|처음의 INFO 구성]]만 복사해 다시 시작한다. 이미 적용을 마친 곳에서 첫 계획을 다시 제출하면 [[#잠금 장애와 저장된 plan의 운영 경계|state가 바뀌어 거부]]된다.

#### 참조가 실행 순서를 정하는 방식

`api`는 `settings.output`을 읽어야 하므로 `settings`가 먼저 생성된다. Terraform은 이런 참조를 방향성 비순환 그래프(directed acyclic graph, DAG)로 구성해 독립된 작업을 병렬로 실행할 수 있다.

실제 인프라에서는 AWS나 Kubernetes 같은 대상의 API와 통신하는 프로바이더를 쓴다. 관련 리소스를 묶은 모듈(module)은 다른 환경에서도 재사용할 수 있다. `terraform init`은 필요한 프로바이더와 모듈을 준비한다.

### 원격 State와 잠금(Locking)
아래는 팀에서 S3로 state를 공유할 때 쓰는 별도 구성이다. 앞의 로컬 실습과 디렉터리를 분리한다. `key`는 state의 위치이고 `use_lockfile`은 그 state에 동시에 쓰려는 작업을 조정한다. HCP Terraform도 state 공유와 잠금을 지원한다.

```hcl
terraform {
  backend "s3" {
    bucket       = "my-tfstate-bucket"
    key          = "prod/network/terraform.tfstate"
    region       = "ap-northeast-2"
    use_lockfile = true   # S3 조건부 쓰기(If-None-Match) 기반 네이티브 잠금
    encrypt      = true
  }
}
```
Terraform 1.10부터 S3 백엔드는 `use_lockfile`로 잠금 파일을 관리한다. 기존 DynamoDB 잠금 방식은 1.17.x 문서에서 사용 중단 예정(deprecated)이다. 잠금 방식을 바꿀 때는 같은 state에 쓰는 모든 실행 환경의 Terraform 버전과 백엔드 설정을 맞춘다.

### 코드 조직 예시

루트 모듈에서 앱 인스턴스를 만들 때 **어디에 배치할지**와 **어떤 이미지로 시작할지**를 정한다. 아래 코드는 로컬 모듈 `vpc`가 반환한 [[VPC 구조#기본 구성 요소|프라이빗 서브넷]] 중 첫 번째에 배치한다. 시작할 머신 이미지(Amazon Machine Image, AMI)는 미리 선언한 `data.aws_ami.app`에서 가져온다.

```hcl
module "vpc" {
  source = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.app.id
  instance_type = "t3.medium"
  subnet_id     = module.vpc.private_subnet_ids[0]

  lifecycle {
    create_before_destroy = true
    # prevent_destroy = true를 함께 쓰면 교체의 기존 리소스 삭제도 거부됨
  }
}
```

`create_before_destroy`는 교체할 때 새 인스턴스를 먼저 만든다. 여기에 `prevent_destroy`까지 켜면 기존 인스턴스 삭제가 필요한 교체는 계획 단계에서 거부된다. [[#리소스 주소 변경과 관리 해제|리소스 블록 자체를 지웠을 때]]는 결과가 다르다.

### 모듈 전체에 의존하면 왜 교체가 잡힐까?

Terraform 1.17.3과 Local 프로바이더 2.9.1에서 `infra`는 설정 파일 경로를 내보내고, `app`은 그 파일을 `data.local_file`로 읽는다. 파일 내용 `INFO`는 `terraform_data.worker`의 `triggers_replace`에 들어간다. 두 구성 모두 같은 경로를 참조한 채 `infra`의 감사용 리소스만 `v1`에서 `v2`로 바꿨다.

두 번째 구성에서는 `app` 모듈 호출부에 `depends_on = [module.infra]`를 추가했다.

| 의존 범위 | 파일 읽기 | 워커 교체 계획 | 적용 결과 |
| --- | --- | --- | --- |
| 설정 경로 | plan에서 `INFO` 확인 | 없음 | ID 유지 |
| 모듈 전체 | apply에서 확인 | 삭제 후 생성 | 새 ID |

모듈 전체를 기다리면 plan에서 파일 내용이 `(known after apply)`가 된다. 그 값이 교체 조건이어서, apply에서 다시 읽은 값이 `INFO`여도 이미 계획한 워커 교체가 일어났다. 값이 필요한 의존성은 해당 모듈 출력으로 표현하고, 참조로 드러나지 않는 선행 작업이 필요할 때 `depends_on`을 사용한다.

## 실무 관점
- **환경과 권한** — 개발과 운영은 state와 백엔드 접근 권한을 나눈다. 디렉터리가 달라도 같은 state를 가리키면 관리 대상이 겹친다. 리소스 속성이 저장된 S3 버킷의 정책, IAM 권한과 암호화 키 접근도 확인한다.
- **기존 리소스 편입** — [[#가져오기 계획에 교체가 함께 잡히는 경우|추가·변경·삭제 수]]를 확인한다. 운영 DB처럼 삭제 전에 검토가 필요한 리소스는 `prevent_destroy`로 보호할 수 있다.
- **교체 순서와 비용** — 새 리소스를 먼저 만들려면 구버전과 공존할 이름·용량·쿼터와 비용을 계산한다. 로드 밸런서 등록, 상태 검사, 트래픽 전환과 기존 연결 종료도 따로 설계한다. `create_before_destroy`가 적용된 리소스에서는 삭제 시점 프로비저너가 실행되지 않으므로 삭제 스크립트가 하던 정리 작업을 옮긴다.

### 가져오기 계획에 교체가 함께 잡히는 경우

Terraform 1.17.2에서 외부 API를 호출하지 않는 내장 `terraform_data`를 사용했다. 비어 있는 로컬 state에서 항상 같은 ID `order-42`를 가져오되, 목적지 리소스의 설정만 바꿔 계획을 비교했다.

```hcl
resource "terraform_data" "order" {}

import {
  to = terraform_data.order
  id = "order-42"
}
```

| 목적지 리소스에 적은 설정 | 계획에 표시된 작업 |
|---|---|
| 위 예처럼 비워 둠 | 가져오기 1 |
| `input = "shipping"` 추가 | 가져오기 1, 변경 1 |
| 대신 `triggers_replace = "v2"` 추가 | 가져오기 1, 삭제 1, 추가 1 |

첫 번째 계획만 적용했다. state에 기록된 ID는 `order-42`였고, 같은 설정으로 다시 계획하자 변경이 없었다. 가져오기 요약만 보면 세 계획에 모두 1이 나온다. 기존 리소스 편입과 실제 변경을 다른 배포에서 처리하려면 첫 계획에서 변경·삭제·추가 수가 모두 0인지 확인한다.

### 교체 순서가 의존 대상으로 전파되는 경우

앱이 네트워크의 출력을 참조하도록 연결한 뒤 두 항목의 리비전을 v1에서 v2로 바꿨다. Terraform 1.17.2에서 실제 인프라 대신 내장 `terraform_data` 두 개로 계획과 적용 순서를 확인했다.

```text
양쪽 기본값
  앱 v1 삭제 → 네트워크 v1 삭제
  → 네트워크 v2 생성 → 앱 v2 생성

앱에 create_before_destroy 적용
  네트워크 v2 생성 → 앱 v2 생성
  → 앱 v1 삭제 → 네트워크 v1 삭제
```

앱에만 선언해도 **앱이 의존하는 네트워크**까지 새 리소스를 먼저 만들었다. 네트워크에 명시적으로 `false`를 넣어도 같았다. 적용 뒤 state에는 두 항목 모두 `create_before_destroy`가 기록됐다. 이 규칙만 바꾸면 [[#추가·변경·삭제가 모두 0건인데 저장한 계획이 거부된다면|리소스 ID는 그대로인데 state의 일련번호가 바뀔 수 있다]]. 교체 대상은 `plan`의 주소별 작업에서 확인한다.

### 같은 설정으로 모듈을 다시 설치하면 같은 코드가 오는가?

`.terraform.lock.hcl`은 선택한 **프로바이더 버전과 패키지 체크섬**을 기록한다. 원격 모듈의 버전은 모듈의 `source`와 버전 지정 방식에서 확인한다. Registry 모듈은 정확한 `version`을 지정할 수 있고, Git 모듈은 `ref`에 커밋 SHA를 지정할 수 있다.

Terraform 1.17.2에서 로컬 Git 모듈이 돌려주는 값을 `blue`에서 `green`으로 바꿨다. 두 작업 디렉터리 모두 변경 전에 한 번 초기화했다. 같은 디렉터리에서 다음 명령을 실행하고 적용한 결과다.

| 모듈이 가리키는 대상 | 다시 `init` | `init -upgrade` |
|---|---|---|
| `main` 브랜치 | blue | green |
| 첫 커밋의 SHA | blue | blue |

기존 디렉터리에는 설치한 모듈이 남아 있다. 새 CI 러너에서 매번 초기화한다면 브랜치가 이동한 뒤 첫 실행부터 새 커밋을 가져올 수 있다. 팀이 공유하는 state의 잠금, 프로바이더 잠금 파일, 모듈 버전 지정은 각각 다른 대상에 적용된다.

### 공유 관리 속성의 변경 감지

Terraform 1.17에서 외부 시스템이 관리하는 태그를 `ignore_changes`에 넣으면 기존 리소스를 갱신할 때 태그 차이를 무시한다. 새로 만들 때는 구성의 값을 쓰므로 교체 계획에서도 태그를 확인한다.

`ignore_changes = all`이어도 생성과 삭제는 가능하다. Terraform이 수정하지 않는 속성의 변경 알림은 담당 시스템에서 따로 설정한다.

#### API 리비전만 바꿨는데 워커도 교체될까?

`replace_triggered_by`는 참조한 리소스의 계획을 보고 현재 리소스를 교체할지 결정한다. 문자열 같은 일반 값도 `terraform_data`의 `input`에 넣으면 리소스의 변경으로 추적할 수 있다. Terraform 1.17.3에서 `terraform_data.revision`과 `terraform_data.service`를 각각 `for_each`로 두 개씩 만들었다. 키는 `api`와 `worker`다.

`terraform_data.revision["api"]`의 입력만 `v1`에서 `v2`로 바꿨다. 이 변경은 리비전의 ID를 유지한다. 서비스 쪽 `lifecycle` 블록에 아래 한 줄을 넣었다. 대괄호 안의 참조만 바꾸고, 적용 전후 어느 서비스의 ID가 달라지는지 확인했다.

```hcl
replace_triggered_by = [terraform_data.revision[each.key]]
```

- **같은 키**를 지정한 위 설정은 `api`만 교체했다.
- **전체**를 가리키는 `terraform_data.revision`을 넣으면 어느 키가 바뀌든 두 서비스가 모두 영향을 받아 `api`와 `worker`를 교체했다.
- **ID만** 가리키는 `terraform_data.revision[each.key].id`를 넣으면 이 속성이 그대로여서 어느 서비스도 교체하지 않았다.

### 리소스 갱신과 드리프트 탐지

콘솔에서 인프라를 직접 바꿔 구성 코드와 실제 상태가 어긋나는 현상을 설정 드리프트(configuration drift)라고 한다. 예를 들어 운영자가 방화벽 규칙을 직접 바꿨다면, 변경을 코드에 반영해 유지할지 원래 선언대로 되돌릴지 먼저 정한다.

Terraform 1.17.3과 `hashicorp/local` 2.9.1로 `local_file.a`와 `local_file.b`를 만들었다. **구성은 A만 바꾸고 실제 파일은 둘 다 외부에서 바꿨다.** 이 프로바이더는 외부에서 내용이 바뀐 파일을 조회하면 관리하던 파일이 사라진 것으로 판단한다. 같은 state에서 조회 범위를 바꿔 세 계획을 비교했다.

| 계획 방식 | A 계획 | B 계획 |
| --- | --- | --- |
| 기본 | 생성 | 생성 |
| `-minimal-refresh` | 생성 | 변경 없음 |
| `-refresh=false` | 삭제 후 생성 | 변경 없음 |

기본 계획은 둘 다 조회한다. Terraform 1.17부터 지원하는 `-minimal-refresh`는 우선 state로 계획한 뒤 변경 예정인 A를 다시 조회한다. 리소스 스키마 버전이 바뀌면 변경 예정이 아니어도 조회한다. `-refresh=false`는 일반 조회를 건너뛰어 state에 남은 A를 교체하려 한다. **B를 조회하지 않은 계획에서 변경 없음은 실제 파일이 같은지 알려 주지 않는다.**

`-refresh-only`는 외부에서 바뀐 실제 값에 맞춰 state와 루트 모듈 출력을 갱신한다. 같은 사례에 적용하니 두 주소가 state에서 빠지고 실제 파일 내용은 그대로였다. 구성에 두 선언이 남아 다음 일반 `plan`은 다시 생성 두 건을 제안했다.

### 검증 실패가 변경 적용에 미치는 영향

앞의 주문 앱에서 `settings` 입력은 `INFO`로 두고 `DEBUG`인지 검사했다. Terraform 1.17.3에서 매번 빈 state로 시작했다. `plan`은 `-detailed-exitcode`와 `-out`으로 실행했다. 종료 코드 1은 오류다. 코드 2는 적용할 변경이 있다는 뜻이므로 저장한 계획을 적용했다.

| 검사 위치 | 계획 코드 | 적용 코드 | state에 남은 항목 |
|---|---:|---|---|
| 입력의 사전 조건 | 1 | 실행 안 함 | 없음 |
| 출력의 사후 조건 | 2 | 1 · 실패 | 설정 |
| 출력의 독립 검사 | 2 | 0 · 경고 | 설정과 앱 |

- 사전 조건(`precondition`)은 계획을 세울 때 이미 아는 입력을 검사했다. 생성 전에 실패했다.
- 사후 조건(`postcondition`)은 **처음 적용할 때** 생기는 `settings.output`을 검사했다. 설정은 만들어졌고 그 값에 의존하는 앱 생성은 막혔다.
- 독립 검사(`check`)는 같은 출력에 대한 `assert` 실패를 경고로 남겼다. 앱까지 만들어졌다.

#### 같은 사후 조건이 두 번째에는 계획 단계에서 실패한 이유

새 디렉터리의 `main.tf`에 [[#계획을 저장하면 실제 값도 바뀔까?|처음의 두 리소스]]를 복사한다. `INFO`를 그대로 두고 `settings` 블록 안에 다음 조건을 추가한다. 첫 실행 뒤에는 같은 디렉터리와 state를 유지한다.

```hcl
lifecycle {
  postcondition {
    condition     = self.output == "DEBUG"
    error_message = "Expect DEBUG"
  }
}
```

먼저 `terraform init`을 한 번 실행한다. 각 시도에서 `terraform plan -out=test.tfplan`이 성공했을 때만 `terraform apply test.tfplan`을 실행한다. 실패한 뒤에는 `terraform state list`로 남은 주소를 확인한다.

```text
처음 · 빈 state
  계획  설정과 앱 생성 예정
  적용  설정만 생성, 검사 실패

재시도 · 출력 INFO가 남음
  계획  검사 실패, 적용 안 함

입력을 DEBUG로 수정
  계획  설정 갱신과 앱 생성 예정
  적용  설정과 앱 모두 DEBUG
```

검사 이름만으로 실패 시점을 정할 수 없다. 조건에 필요한 값이 언제 결정되는지와 실패 직후의 state를 같이 본다.

### 계획 로그를 남길 때 어느 종료 코드를 봐야 하는가?

Terraform 1.17.3의 `plan -detailed-exitcode`에서 0은 변경 없음, 1은 오류, 2는 검토할 변경이 있는 계획이다. [[#인덱스에서 이름 키로 옮길 때의 계획|주소만 옮기는 경우]]에도 2가 나올 수 있다.

Bash에서 `terraform plan -detailed-exitcode | tee plan.log`를 실행했다. 두 오른쪽 열은 파이프라인 전체의 종료 코드다.

| 결과 | Terraform | 기본값 | `pipefail` |
|---|---:|---:|---:|
| 변경 없음 | 0 | 0 | 0 |
| 변경 예정 | 2 | 0 | 2 |
| 구성 오류 | 1 | 0 | 1 |
| 변경 예정 · 로그 쓰기 실패 | 2 | 1 | 1 |

기본 Bash에서는 마지막 명령 `tee`가 성공하면 계획 오류가 가려진다. 반대로 마지막 행처럼 로그 디렉터리가 없으면 `pipefail`을 켜도 전체 코드 1만으로는 무엇이 실패했는지 알 수 없다.

GitHub Actions의 `shell: bash`처럼 `-e`와 `pipefail`이 켜진 단계에서는 변경 예정 코드 2도 실행을 멈출 수 있다. 두 결과를 따로 읽으려면 아래처럼 즉시 종료를 잠시 끄고 파이프 **바로 다음 줄**에서 `PIPESTATUS`를 복사한다. 로그와 계획 파일에는 접근 권한을 제한한다.

```bash
set +e
terraform plan -detailed-exitcode -out=reviewed.tfplan \
  2>&1 | tee plan.log
codes=("${PIPESTATUS[@]}")
set -e

if (( codes[1] != 0 )); then
  echo "로그 기록 실패" >&2
  exit 1
fi

case "${codes[0]}" in
  0) echo "변경 없음" ;;
  2) echo "계획 검토 필요" ;;
  *) exit 1 ;;
esac
```

스크립트는 변경이 없어도, 검토할 변경이 있어도 성공으로 끝난다. 적용을 자동화한다면 `codes[0]`이 2이고 로그 기록도 성공한 실행의 계획만 다음 단계에 전달한다.

**계획 파일이 남아 있으면 이번 실행도 성공했을까?** 첫 예제의 `INFO`를 적용한 뒤 이 스크립트로 `DEBUG` 변경을 계획했다. 같은 디렉터리에서 `main.tf`의 닫는 중괄호를 빠뜨리고 다시 실행하니 계획은 코드 1로 실패했지만 `reviewed.tfplan`에는 이전 `DEBUG` 계획이 그대로 남았다. 실행마다 다른 경로를 쓰면 이전 파일을 잘못 전달할 위험이 줄어든다.

### 잠금 장애와 저장된 plan의 운영 경계

잠금은 같은 백엔드에서 같은 state에 쓰는 작업을 조정한다. 다른 state를 쓰거나 콘솔에서 바꾸는 작업에는 적용되지 않는다. 대기 중 `-lock=false`로 실행하면 두 작업이 동시에 쓸 수 있다.

잠금 ID로 해제 대상을 알 수 있어도 기존 작업이 끝났는지는 알 수 없다. CI 실행과 작업자, 백엔드와 잠금 ID를 대조한다. 이미 끝난 **자신의 작업**이 자동으로 잠금을 풀지 못한 경우에만 `force-unlock`을 검토한다.

`terraform plan -out=...`에 저장하는 파일에는 구성, 영속 입력 변수와 계획 값이 들어간다. 터미널에서 가린 민감 값도 포함될 수 있어 CI의 권한·보존 기간·다운로드 로그를 state 수준으로 관리한다.

Terraform 1.17.3의 로컬 백엔드에서 저장한 계획의 적용이 실패하면 다음 조건을 확인한다.

- **State가 바뀌었는가?** 계보(lineage)가 다른 plan은 거절된다. 계보가 같아도 계획 뒤 일련번호가 바뀌면 `Saved plan is stale`을 반환한다.
- **계획이 읽은 입력이 바뀌었는가?** 일련번호가 같아도 `file()`이 읽은 내용이 계획·적용 사이에 바뀌면 함수 결과 불일치로 실패할 수 있다.

CI에서 승인한 plan과 그때 읽은 파일을 함께 보존한다. 적용에 실패하면 실제로 반영된 변경과 새 계획을 대조한다.

#### 추가·변경·삭제가 모두 0건인데 저장한 계획이 거부된다면

Terraform 1.17.3의 로컬 백엔드에서 [[#교체 순서가 의존 대상으로 전파되는 경우|앱과 네트워크]]를 `terraform_data`로 만들었다. 둘 다 v1이고 교체 순서는 기본값이다. 일련번호가 3일 때 두 리소스를 v2로 교체하는 계획 A를 저장했다.

A를 적용하기 전에 **v1을 유지한 채** 별도 계획 B를 만들었다. 각 경우는 새 환경에서 시작했다. B의 `plan -detailed-exitcode`는 모두 0이었다.

| A를 적용하기 전에 한 일 | 일련번호 | A 적용 |
|---|---|---|
| 주석만 바꾼 B 적용 | 3 | 성공 |
| 교체 순서를 바꾼 B 저장만 | 3 | 성공 |
| 교체 순서를 바꾼 B 적용 | 4 | 거부 |

마지막 두 경우 B에서 앱에만 `create_before_destroy = true`를 추가했다. B를 적용하면 두 리소스의 ID는 그대로지만 **두 리소스의 교체 순서가 state에 기록**된다. 이때 A는 `Saved plan is stale`로 거부됐다. 승인 대기 중인 계획이 있다면 다른 배포의 리소스 변경 건수만 보고 그 계획을 계속 쓸 수 있다고 판단하기 어렵다.

#### 일련번호가 같으면 실제 파일도 그대로일까?

State의 일련번호가 같아도 실제 리소스는 바뀔 수 있다. Terraform 1.17.3과 `hashicorp/local` 2.9.1에서 계획을 저장한 뒤 관리 파일을 도구 밖에서 `outside`로 변경했다. 두 경우 모두 적용 전 state 일련번호는 그대로였다.

| 저장한 계획 | `apply` 결과와 실제 파일 |
|---|---|
| 변경 없음 | 추가·변경·삭제 0건. 파일은 `outside`를 유지 |
| 파일을 교체해 `planned`를 쓰기로 함 | 삭제 1건과 추가 1건. 파일이 `planned`로 바뀜 |

첫째 경우에 일반 `plan`을 새로 실행하면 외부 변경을 조회해 파일 생성이 잡혔다. 저장한 계획을 적용할 때의 state 검사는 실제 리소스를 다시 조회해 드리프트를 찾는 단계와 범위가 다르다.

#### 계획에서 빠진 값이 state에는 남을까?

`ephemeral` 입력은 저장한 계획에 값이 남지 않아 적용할 때 다시 공급한다. Terraform 1.16부터 `terraform_data`의 `store` 블록은 적용할 때 `input`으로 받은 값을 출력 속성에 복사해 state에 보관할 수 있다.

Terraform 1.17.3에서 `store` 블록에 `input = var.color`와 `sensitive = true`를 설정했다. `color`는 `ephemeral = true`인 문자열 변수다. 같은 로컬 state에 세 계획을 차례로 적용했다. 색 이름은 시험용 값이다.

| `store.version` | 적용 시 입력 | 저장한 출력 |
|---|---|---|
| 1 | `blue` | `blue` |
| 1 | `green` | `blue` |
| 2 | `green` | `green` |

두 번째 계획에는 변경이 없었다. 세 번째에 버전까지 바꾸자 `store.sensitive_output`이 갱신됐다. **화면에서 가리는 값도 state에는 남는다.**

### 리소스 주소 변경과 관리 해제

**관리할 주소만 바꾼다.** Terraform 1.1부터 `moved`로 같은 state 안의 이전 주소와 새 주소를 연결할 수 있다. 이름만 바꾸면 이전 리소스 삭제와 새 리소스 생성이 잡힐 수 있다. [[#인덱스에서 이름 키로 옮길 때의 계획|세 워커를 옮기는 예]]처럼 주소를 연결한 뒤에도 교체 여부를 확인한다. 공유 모듈은 이전 버전에서 바로 갱신하는 환경을 고려해 `moved`를 유지한다.

**실제 리소스를 남기고 관리를 끝낸다.** 백업·패치·삭제 책임을 넘긴 뒤 `removed` 블록에 `lifecycle { destroy = false }`를 써서 state 연결만 해제한다.

Terraform 1.17.2와 local 프로바이더 2.9.1로 `prevent_destroy`가 걸린 로컬 파일 `order-status.txt`를 만들었다. 파일 내용은 `ready`다. 같은 state에서 설정만 바꿔 각각 계획을 확인했다.

| 바꾼 설정 | 계획 결과 |
|---|---|
| 파일 내용을 `complete`로 변경 | 이 프로바이더의 파일 교체에 삭제가 필요해 계획 실패 |
| 리소스 블록 제거 | `delete` 예정 |
| 대신 `removed`에 `destroy = false` 지정 | `forget` 예정 |

마지막 계획만 적용했다. `terraform state list`는 비었고 파일에는 `ready`가 남았다.

## 심화 Q&A

### Q. 출력 목록에서 가려진 값을 CI가 읽을 수 있는가?

CI가 해당 state의 출력을 읽을 수 있다면 `sensitive = true`로 표시해도 `-raw`와 `-json`으로 실제 값을 받을 수 있다. [[#계획에서 빠진 값이 state에는 남을까?|색 이름을 저장한 예]]에서 첫 적용 직후 `store.sensitive_output`을 루트 출력 `label`에 연결하고 `sensitive = true`로 표시했다.

- `terraform output` 목록에는 `label = <sensitive>`가 보인다.
- `terraform output -raw label`은 `blue`를 반환한다.
- `terraform output -json`에는 실제 값 `blue`와 민감 표시가 함께 들어간다. JSON 전체를 빌드 로그나 아티팩트에 남기면 값도 노출된다.

저장까지 피해야 할 값은 Terraform 1.10 이상의 `ephemeral`이나 1.11 이상에서 프로바이더가 지원하는 쓰기 전용 인수를 검토한다. 그 값을 읽은 리소스가 다시 출력으로 보관하는지도 확인한다.

### Q. Terraform state 파일을 잃어버리면 어떻게 복구하는가?
백엔드의 이전 버전이나 백업을 복원하고 실제 리소스와 새 `plan`을 대조한다. 스냅샷 이후에 DB나 네트워크에 적용한 변경은 여전히 남아 있다.

스냅샷이 없다면 기존 리소스 ID와 구성 주소를 다시 연결한다. Terraform 1.17에서는 `import` 블록 여러 개를 한 계획에서 검토할 수 있다. 프로바이더가 해당 리소스 유형의 조회를 지원하면 일괄 검색·가져오기도 가능하다.

### Q. `plan`이 성공해도 `apply` 중 일부만 반영될 수 있는가?
앞 작업은 끝났지만 뒷작업이 권한·쿼터 부족으로 거부되면 앞의 변경은 남는다. [[#같은 사후 조건이 두 번째에는 계획 단계에서 실패한 이유|적용할 때 알게 된 값이 사후 조건을 어긴 경우]]에도 일부만 반영될 수 있다. Terraform이 state를 잠가도 콘솔이나 다른 state에서 한 변경까지 막지는 못한다.

Terraform 1.17.2에서 내장 `terraform_data`로 `network`와 그 출력에 의존하는 `settings`를 정의했다. 계획은 성공했고, 적용 때 `settings`의 생성 후 로컬 작업만 실패하도록 두었다.

| 확인한 시점 | network | settings |
|---|---|---|
| 적용이 오류로 끝난 직후의 state | 생성한 기록이 남음 | 생성 기록이 남고 교체 대상(tainted) 표시 |
| 그 state에서 다시 계산한 계획 | 변경 없음 | 제거 후 재생성 |

이 예에서 앞 단계는 자동으로 되돌아가지 않았다. 실제 배포에서도 실패 메시지와 함께 적용된 리소스와 최신 state를 확인한다. 원인을 수정한 뒤 새 계획에서 남은 변경과 교체 대상을 검토한다. 옛 state를 복원해도 실제 리소스의 변경은 취소되지 않는다.

### Q. 목록 가운데 워커 하나를 빼면 왜 관계없는 워커까지 교체될 수 있는가?

`count`는 인덱스로 인스턴스를 식별하므로 가운데 원소를 빼면 뒤에 있던 워커가 앞 워커의 주소를 쓰게 된다. `for_each`에서 이름을 키로 쓰면 남은 워커의 주소는 유지된다. 개수나 키는 계획 단계에서 결정할 수 있어야 한다.

Terraform 1.17.3의 내장 `terraform_data`로 워커 이름이 바뀌면 교체하도록 `triggers_replace`를 설정했다. 이름 목록 `[a, b, c]`에서 b만 빼고 저장한 plan을 비교한 결과다.

| 주소를 정하는 기준 | b를 뺀 뒤 계획 |
|---|---|
| `count`로 위치 사용 | 0번의 a 유지. 1번의 b를 c로 교체하고 기존 2번 c 삭제 |
| `for_each`로 이름 사용 | a와 c 유지. 키가 b인 인스턴스만 삭제 |

첫 계획은 ‘c가 새로 필요하다’고 선언한 적이 없어도 1번 주소에 매핑된 이름이 달라져 교체된다. 실제 리소스에서 속성 변경이 제자리 갱신인지 교체인지는 프로바이더와 수명주기 설정에 달려 있다. 구성 파일 안에서 여러 개를 만들 때는 개수뿐 아니라 **시간이 지나도 유지할 식별자**를 고른다.

#### 인덱스에서 이름 키로 옮길 때의 계획

Terraform 1.17.3에서 위의 `terraform_data` 워커 세 개를 `count`로 만든 뒤 모두 그대로 두었다. 이번에는 `[a, b, c]`를 유지하고 `for_each`로 바꾸면서 `moved`와 주소 매핑만 달리했다. `a`를 제 이름의 키로 옮기는 블록이다.

```hcl
moved {
  from = terraform_data.worker[0]
  to   = terraform_data.worker["a"]
}
```

| 주소 매핑 | 계획 결과 |
| --- | --- |
| `moved` 없음 | 기존 인덱스 3개 삭제 · 새 키 3개 생성 |
| `0→a`, `1→b`, `2→c` | 주소 3개만 이동 · 생성·삭제 0개 |
| `0→a`, `1→c`, `2→b` | `a` 유지 · `b`와 `c` 두 개 교체 |

정확히 연결한 경우 저장한 계획을 `terraform show -json`으로 읽으면 새 주소마다 `previous_address`가 표시됐다. 생성·변경·삭제가 모두 0건이어도 **주소 이동을 state에 반영해야 해서** `plan -detailed-exitcode`는 2였다. 적용 뒤 세 ID는 유지됐고, 다음 계획의 종료 코드는 0이었다.

`b`와 `c`를 서로 바꾸면 이름이 달라져 `triggers_replace` 조건에 걸린다. 주소를 이동한 항목에 교체도 함께 잡혔는지 확인한다.

### Q. 네트워크와 앱의 state를 언제 분리할까?
네트워크와 앱의 변경 주기·소유 팀·배포 권한이 다르면 state 분리를 검토한다. 함께 바뀌고 같은 팀이 운영하는 리소스는 한 state에서 직접 참조하기 쉽다. 분리한 뒤에는 서브넷을 만든 다음 앱을 배포하는 순서와, 두 팀이 주고받을 값을 정해야 한다.

Terraform 1.17.3에서 네트워크 state에 `subnet_id`와 `owner`를 저장하고 루트 출력에는 `subnet_id`만 공개했다. 별도 앱 구성에서 `terraform_remote_state`로 이 로컬 state를 읽었다.

| 읽은 대상 | 보인 값 |
|---|---|
| 앱이 참조한 `outputs` | `subnet_id` |
| 네트워크 state 파일 | `subnet_id`, `owner` |

`terraform_remote_state`가 표현식에 제공하는 값은 루트 출력이지만, 데이터를 가져오는 주체에는 원본 스냅샷 읽기 권한이 필요하다. 앱 팀이 서브넷 ID만 알아야 한다면 그 값만 Parameter Store 같은 별도 저장소에 게시하고 읽기 권한을 부여할 수 있다.

### Q. `prevent_destroy` 외에 어떤 삭제 방지책이 필요할까?
운영 환경에서는 `apply`와 `destroy` 작업을 나누고 `apply`에 포함된 삭제도 별도 승인 대상으로 둘 수 있다. [[#리소스 주소 변경과 관리 해제|리소스 블록을 지운 계획]]에서는 원래 붙어 있던 보호도 함께 빠진다. 클라우드에서는 IAM 정책으로 일상적인 배포 역할의 삭제 권한을 제한한다.

### Q. Terraform과 Argo CD가 같은 필드를 관리해도 될까?
같은 필드에 서로 다른 값을 적용하면 충돌하거나 한쪽이 다시 덮어쓸 수 있다. 예를 들어 Terraform이 클러스터와 VPC, IAM, 관리형 DB를 만들고 Argo CD가 앱의 Deployment와 그 안의 복제본 수를 관리하게 나눈다. [[CI-CD 파이프라인 구성#복제본 수가 유지돼도 관리자가 달라질 수 있다|필드 소유자가 바뀌는 사례]]처럼 실제 적용 요청과 담당 범위를 함께 본다.

## 관련 개념
- [시크릿 관리](시크릿%20관리.md) — 설정에서 민감값을 옮긴 뒤 실행 중인 앱이 새 자격 증명을 받는 과정까지 따라간다.
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md)
- [배포 전략 Blue-Green Canary Rolling](../CI-CD/배포%20전략%20Blue-Green%20Canary%20Rolling.md) — 교체 대상보다 새 리소스를 먼저 만들어도 언제 요청을 넘기고 기존 연결을 끝낼지는 따로 정한다.
- [VPC 구조](../클라우드/VPC%20구조.md)

## 참고 자료

### 구성과 상태 비교

- [Terraform 의존성 잠금 파일](https://developer.hashicorp.com/terraform/language/files/dependency-lock) — 1.17.x의 프로바이더 버전·체크섬과 원격 모듈의 버전 선택.
- [Terraform `terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) — 1.17.x의 `triggers_replace` 교체 조건과 `store`의 입력·state 출력·버전 규칙.
- [Terraform 1.16.0 출시 노트](https://github.com/hashicorp/terraform/releases/tag/v1.16.0) — `terraform_data.store` 도입.
- [Terraform `depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on#processing-and-planning-consequences), [데이터 소스](https://developer.hashicorp.com/terraform/language/data-sources#data-source-behavior) — 모듈 의존 범위와 데이터 읽기가 apply로 밀리는 조건.
- [Terraform lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) — 1.17.x의 교체 순서와 의존 대상 전파, 삭제 보호 범위, 속성 변경 무시와 교체 조건.
- [Terraform Local Provider 2.9.1](https://github.com/hashicorp/terraform-provider-local/blob/v2.9.1/internal/provider/resource_local_file.go) — `local_file`의 읽기와 외부 변경 감지.
- [Terraform 함수 호출](https://developer.hashicorp.com/terraform/language/expressions/function-calls) — 구성의 정적 파일을 읽는 `file`·`templatefile`의 실행 시점.

### 계획 검토와 적용

- [plan 명령](https://developer.hashicorp.com/terraform/cli/commands/plan) — Terraform 1.17.x의 갱신 모드, `-detailed-exitcode`의 결과 구분과 저장된 plan의 민감 데이터.
- [Terraform show 명령](https://developer.hashicorp.com/terraform/cli/commands/show) — Terraform 1.17.x에서 경로를 생략했을 때의 최신 state와 저장한 계획 표시.
- [Terraform apply 명령](https://developer.hashicorp.com/terraform/cli/commands/apply#saved-plan-mode) — 새 계획 계산과 저장된 계획 적용의 차이.
- [Terraform 구성 검증](https://developer.hashicorp.com/terraform/language/validate) — Terraform 1.17.x의 `check` 경고, 사전·사후 조건 평가 시점과 실패 영향.
- [Terraform apply](https://docs.hashicorp.com/terraform/tutorials/cli/apply) — Terraform 부분 적용·자동 rollback 부재.
- [GNU Bash 파이프라인](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) · [PIPESTATUS](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html#index-PIPESTATUS) — Bash 3.2.57에서 파이프 전체와 각 명령의 종료 코드.
- [GitHub Actions `shell` 실행 방식](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idstepsshell) — 명시적 Bash에서 `-e`·`pipefail`을 사용하는 방식.

### 상태 잠금과 민감한 값

- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) — use_lockfile·DynamoDB deprecation.
- [Terraform State Locking](https://developer.hashicorp.com/terraform/language/state/locking) — Terraform 1.16.x의 backend별 잠금 지원·자신의 lock 해제 조건.
- [Terraform 1.17.3의 교체 순서 계산](https://github.com/hashicorp/terraform/blob/v1.17.3/internal/terraform/node_resource_plan_instance.go#L306-L313) — 직접 지정한 규칙과 의존 관계로 전파된 규칙을 인스턴스 상태에 반영하는 조건.
- [Terraform v1.17.3 로컬 백엔드](https://github.com/hashicorp/terraform/blob/v1.17.3/internal/backend/local/backend_local.go#L324-L344) — 저장된 plan과 현재 state의 계보·일련번호 비교.
- [Terraform sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) — sensitive·ephemeral(1.10+)·write-only(1.11+).
- [Terraform output](https://developer.hashicorp.com/terraform/cli/commands/output) — 1.17.x에서 이름 지정·JSON·원문 출력 시 민감한 값이 표시되는 조건.
- [terraform_remote_state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) — 원격 state의 전체 snapshot 접근 경고.

### 주소 변경과 기존 리소스 편입

- [Terraform for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) — 인스턴스를 키로 식별하는 주소.
- [Terraform 모듈 리팩터링](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) — Terraform 1.1+ `moved` 주소 매핑, `count`와 `for_each` 전환, 이력을 제거할 때의 영향.
- [Terraform state에서 리소스 해제](https://developer.hashicorp.com/terraform/language/state/remove) — Terraform 1.17.x 문서의 `removed` 및 `destroy = false` 동작.
- [Terraform 단일 리소스 가져오기](https://developer.hashicorp.com/terraform/language/import/single-resource) — 가져올 주소와 실제 리소스로 관리할 구성을 맞춰 plan에서 함께 검토하는 절차.
- [Terraform 1.17 대량 가져오기](https://developer.hashicorp.com/terraform/language/v1.17.x/import/bulk) — 프로바이더가 지원하는 리소스 유형을 검색하고 가져오기 구성을 생성하는 조건.
