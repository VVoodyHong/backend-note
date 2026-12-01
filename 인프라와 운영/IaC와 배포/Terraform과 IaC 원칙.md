---
category: "인프라와 운영/IaC와 배포"
tags: ["operations", "terraform", "iac", "devops", "provisioning"]
aliases: ["Infrastructure as Code", "IaC"]
updated: 2026-12-01
---

# Terraform과 IaC 원칙

## 핵심 정의
코드형 인프라(Infrastructure as Code, IaC)는 서버, 네트워크, 데이터베이스 설정을 코드로 정의하고 버전 관리하는 방식이다. 예를 들어 네트워크 구성이 바뀌면 코드 리뷰에서 변경 내용을 확인하고 같은 선언으로 다른 환경에도 적용할 수 있다. 직접 수정한 운영 환경과 코드 사이의 차이를 설정 드리프트(configuration drift)라고 한다. 코드 변경과 실제 상태를 대조해 이 차이를 찾고 처리한다.

Terraform은 HashiCorp가 만든 선언적 IaC 도구로, HCL(HashiCorp Configuration Language)로 원하는 상태(desired state)를 기술하면 프로바이더(provider)를 통해 AWS/GCP/Azure 등 다양한 클라우드/SaaS API를 호출해 실제 상태를 그 선언에 맞춘다. Ansible 플레이북이 작업 순서를 기술하면서도 모듈에 원하는 상태를 선언할 수 있는 것과 비교하면, Terraform은 "무엇(What)"을 선언하고 실행 계획 수립은 도구에 위임한다.

## 동작 원리 / 구조

### 핵심 워크플로
```mermaid
flowchart TD
    A[HCL 코드 작성] --> B[terraform init<br/>프로바이더/모듈 다운로드]
    B --> C[terraform plan<br/>현재 상태를 확인하고 변경안 계산]
    S[(기록된 state)] --> C
    P[프로바이더가 읽은 실제 상태] -->|일반 갱신 모드| C
    C --> D{리뷰/승인}
    D -- 승인 --> E[terraform apply<br/>API 호출로 리소스 생성/변경]
    E --> F[state 파일 갱신]
    F -.현재 상태 기록.-> C
```

일반 갱신을 포함한 계획에서는 구성의 목표와 실제 상태를 대조한다. state는 코드의 리소스 주소가 실제 인프라의 어느 리소스를 가리키는지 연결한다. 조회를 제한하는 계획 옵션은 아래 드리프트 탐지 절에서 설명한다.

- **State**: Terraform이 관리하는 리소스 주소와 원격 ID 및 마지막으로 관측한 속성를 JSON으로 기록한 파일(`terraform.tfstate`). 실제 클라우드 리소스와 HCL 코드 사이의 매핑 정보(리소스 ID 포함)를 담고 있어, state를 잃으면 기존 리소스의 연결 관계를 알 수 없어 재생성 계획이나 이름 충돌이 생길 수 있다.
- **Provider**: 특정 API(AWS, Kubernetes, GitHub 등)와 통신하는 플러그인. `terraform init`이 `required_providers` 블록을 보고 다운로드한다.
- **Plan/Apply 분리**: `plan`은 실제 변경 없이 "무엇을 생성/변경/삭제할지" 계산만 하고, `apply`가 실제로 API를 호출한다. 이 분리 덕분에 파괴적 변경을 미리 검토할 수 있다.
- **의존성 그래프**: 리소스 간 참조(`aws_instance.web.id`처럼)를 통해 Terraform이 자동으로 DAG(방향성 비순환 그래프)를 구성하고, 병렬 실행 가능한 리소스는 동시에 생성한다.
- **모듈(Module)**: 재사용 가능한 리소스 묶음. 루트 모듈이 하위 모듈을 호출하는 방식으로 팀/환경 간 코드 중복을 줄인다.

### 원격 State와 잠금(Locking)
로컬 state 파일을 여러 명이 공유하면 동시 apply 시 충돌이 발생하므로, 실무에서는 반드시 원격 백엔드(S3, Terraform Cloud/HCP Terraform 등)에 state를 저장하고 잠금을 건다.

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
S3 백엔드는 Terraform 1.10부터 `use_lockfile`로 DynamoDB 없이 S3 자체의 조건부 쓰기(conditional write)만으로 잠금을 구현할 수 있게 되었고, 조회한 S3 backend 문서는 use_lockfile을 제공하고 기존 DynamoDB 잠금을 deprecated로 표시한다. Deprecated는 즉시 제거되었다는 뜻은 아니다. 신규 구성은 `use_lockfile`을 쓰고, 기존 DynamoDB 잠금을 쓰던 팀은 점진적으로 마이그레이션하는 것이 권장된다.

### 코드 조직 예시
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

sensitive는 출력 마스킹이며 state/plan 저장을 생략하는 기능이 아니다. Terraform 1.10+의 ephemeral과 1.11+의 provider write-only 인수는 지원 범위에서 저장을 피할 수 있다. saved plan에 확정된 값이 apply 때 임의로 재평가되는 것은 아니며 count/for_each의 인스턴스 식별값은 plan 단계에 알아야 한다. prevent_destroy는 리소스 블록 자체를 설정에서 제거하거나 외부 API로 삭제하는 행위를 막지 못한다.

## 실무 관점
- **환경별 state 격리**: dev/staging/prod를 하나의 state로 묶으면 dev 작업 실수가 prod에 영향을 줄 수 있다. 워크스페이스(workspace)보다는 디렉터리/백엔드 키를 완전히 분리하는 방식을 더 안전하게 본다.
- **State 파일에 시크릿이 평문으로 남는 문제**: 데이터베이스 비밀번호를 리소스 속성으로 넘기면 state 파일에 평문으로 저장된다. state는 절대 git에 커밋하지 않고, 원격 백엔드의 서버 측 암호화(SSE-KMS)와 접근 제어(IAM/버킷 정책)를 반드시 설정해야 한다. 외부 저장소를 data source로 읽어도 값이 state에 남을 수 있다. 지원되는 provider의 ephemeral·write-only 속성 또는 런타임 직접 조회를 검토한다.
- **drift 감지**: 누군가 콘솔에서 수동으로 리소스를 바꾸면 실제 상태와 state가 어긋난다(drift). 정상 refresh를 적용한 `terraform plan`을 주기적으로 실행해 drift를 확인하고, 외부 변경을 설정으로 수용할지 계획을 적용해 되돌릴지 판단한다.
- **`terraform import`와 삭제 방지**: 이미 존재하는 리소스를 Terraform 관리 하에 두려면 import가 필요하며 실수하기 쉽다. 운영 DB처럼 절대 삭제되면 안 되는 리소스는 `lifecycle { prevent_destroy = true }`로 보호한다.
- **모듈 버전 고정**: 원격 모듈(Terraform Registry, git)을 버전 핀 없이 쓰면 모듈 작성자의 변경이 그대로 반영되어 예기치 않은 리소스 변경이 발생한다. `version` 또는 git 태그로 고정한다.
- **`create_before_destroy`**: 교체가 필요한 리소스의 생성·삭제 순서를 바꾸는 옵션이며 무중단 배포 보장은 아니다. 새 리소스의 생성 완료와 애플리케이션의 준비 완료는 다를 수 있으므로, LB 등록·헬스 체크·트래픽 전환·기존 연결 드레이닝을 별도로 설계한다. 구·신 리소스가 함께 존재할 이름·용량·쿼터도 필요하다. 이 동작은 의존 리소스로 전파되며 destroy-time provisioner를 실행하지 않으므로, 삭제 시 스크립트에만 해제·정리 작업을 맡기면 누락될 수 있다.
- **비용 관리**: `plan` 결과를 Infracost 같은 도구와 CI에 연계해 리소스 변경이 초래할 비용 증가를 배포 전에 가시화하는 패턴이 흔하다.

### 공유 관리 속성의 변경 감지

Terraform 1.17 문서의 `ignore_changes`는 리소스 생성 시 지정한 속성의 설정값을 사용하고, 기존 리소스의 업데이트를 계획할 때 그 속성의 차이를 무시한다. 예를 들어 외부 시스템이 관리하는 태그에만 적용하면 Terraform 업데이트가 외부 변경을 덮어쓰지 않는다. 리소스를 교체하는 경우에는 새 리소스의 생성 설정도 확인해야 한다.

`ignore_changes = all`을 설정해도 Terraform은 리소스를 생성하거나 삭제할 수 있다. 드리프트(drift) 알림이 필요하다면 Terraform이 수정하지 않기로 한 속성도 담당 시스템에서 따로 관측한다.

`replace_triggered_by`는 변수의 직접 비교 대신 관리 리소스의 계획 변경을 본다. Terraform 1.17.2에서는 일반 값을 `terraform_data.input`으로 받아 갱신을 만들고, 그 리소스를 교체 조건에 넣을 수 있다. `for_each` 리소스 전체를 참조하면 한 인스턴스의 갱신도 전체 참조의 교체 조건을 만족한다. `terraform_data.revision[each.key]`처럼 키를 지정하면 해당 인스턴스만 대상으로 삼는다. `.id`처럼 속성까지 지정하면 그 속성이 바뀌는 경우에 교체한다.

### 리소스 갱신과 드리프트 탐지

Terraform 1.17부터 `-minimal-refresh`는 기존 state를 기준으로 먼저 계획하고 변경 예정인 리소스만 다시 조회해 계획을 고친다. `-refresh=false`는 관리 리소스의 일반 조회를 건너뛴다. 두 옵션 모두 최초 계획이 변경을 예상하지 않은 리소스의 외부 수정·삭제를 놓칠 수 있다. `-minimal-refresh`는 리소스 스키마 버전이 바뀌면 계획 결과와 별도로 다시 조회한다.

`-refresh-only`는 외부 변경을 state와 루트 모듈 출력에 맞추는 별도 모드다. 예를 들어 `hashicorp/local` 2.9.1은 외부에서 내용을 바꾼 `local_file`을 사라진 것으로 판단한다. 이때 refresh-only 적용은 해당 주소를 state에서 제거하며 파일 내용은 그대로 둔다. 설정이 그 파일을 계속 관리한다면 다음 일반 plan에서 생성이 잡힐 수 있다.

### 검증 실패가 변경 적용에 미치는 영향

`check` 블록의 `assert` 실패는 경고를 내고 일반 `plan`·`apply`를 계속한다. 그 결과를 CI의 배포 차단 조건으로 삼으려면 파이프라인에도 판정 기준을 둔다. 리소스의 `precondition`이 실패하면 그 리소스의 변경을 막는다. `postcondition`은 변경된 값을 확인한 뒤 평가할 수 있으며, 실패하면 그 리소스에 의존하는 후속 변경을 막는다. 조건에 필요한 값이 apply 중에야 계산된다면 plan에서 통과한 작업도 apply 중에 멈출 수 있다. 이때 이미 적용된 변경은 state에서 확인한다.

### 잠금 장애와 저장된 plan의 운영 경계

State 잠금은 해당 backend가 제공하는 동일 state의 협력적 배타 제어다. 다른 state로 같은 리소스를 관리하거나 콘솔에서 변경하는 작업까지 잠그지 않는다. 잠금 대기 때문에 `-lock=false`로 우회하면 동시 writer가 생길 수 있다. 실행 중인 CI job·작업자·backend와 lock ID를 먼저 대조하고, 자동 해제에 실패한 **자신의 잠금**이며 기존 실행이 끝났음을 확인한 경우에만 `force-unlock`을 검토한다. lock ID는 해제 대상을 식별할 뿐 소유 프로세스의 종료를 보증하지 않는다.

`terraform plan -out=...`으로 저장한 파일에는 구성·영속 입력 변수·계획 값이 들어가며 터미널에서 가린 민감 값도 포함될 수 있다. CI 아티팩트 권한·보존 기간·다운로드 로그를 state 수준으로 관리한다. Terraform 1.17.2의 로컬 백엔드는 다른 state 계보(lineage)에서 만든 plan을 거부하며, 같은 계보라도 저장 뒤 state 일련번호가 바뀌면 `Saved plan is stale`을 반환한다. 일련번호가 같아도 `file()`에 넘긴 파일 내용이 계획과 적용 사이에 바뀌면 함수 결과 불일치로 실패할 수 있다. CI에서는 승인한 plan과 그때 읽은 파일을 함께 보존하고, 적용에 실패하면 실제 변경과 새 plan을 대조한다.

`ephemeral` 입력은 저장한 plan에 값이 남지 않아 적용 시 필요한 값을 다시 공급한다. 다만 Terraform 1.16부터 지원하는 `terraform_data.store`는 apply 때 받은 `store.input`을 출력 속성으로 복사해 state에 의도적으로 보존한다. `sensitive = true`도 그 state 저장을 막지 않는다. `version`을 지정해 두면 입력이 바뀌어도 버전 변경 전까지 이전 출력이 유지된다. plan과 state의 저장 여부를 따로 확인한다.

### 리소스 주소 변경과 관리 해제

실제 인프라는 유지하면서 Terraform 리소스나 모듈 경로를 바꿀 경우 같은 state 안에서 `moved` 블록으로 구 주소와 새 주소를 선언한다(Terraform 1.1+). 단순히 블록 이름만 바꾸면 이전 주소의 삭제와 새 주소의 생성을 계획할 수 있다. `plan`에서 주소 이동과 함께 속성 변경에 의한 교체가 별도로 잡히는지도 검토한다. 공유 모듈에서는 이전 버전에서 바로 올라오는 환경이 있으므로 기존 `moved` 선언을 무심코 삭제하지 않는다.

실제 리소스를 남긴 채 관리에서 제외하는 경우에는 `removed` 블록의 `lifecycle { destroy = false }`로 state 연결만 해제한다. `resource` 블록을 삭제하는 순간 `prevent_destroy`도 설정에서 함께 빠질 수 있으므로, plan에서 실제 리소스 삭제가 예정되어 있는지 확인한다. 관리에서 빠진 리소스의 백업·패치·삭제 책임을 인수자에게 넘긴 뒤 적용한다.

## 심화 Q&A

### Q. Terraform state 파일을 잃어버리면 어떻게 복구하는가?
A. 원격 백엔드에 버저닝(versioning)이 켜져 있다면 이전 state snapshot으로 복구할 수 있다. 이것은 실제 클라우드 리소스를 이전 상태로 되돌리는 rollback이 아니다. 복구한 state와 실제 리소스를 대조하고 새 plan을 검토해야 한다. 그마저 없다면 각 리소스를 `terraform import`로 하나씩 다시 등록해야 하는데, 리소스 수가 많으면 사실상 재해 복구 수준의 작업이 된다. 이 때문에 원격 백엔드의 버저닝과 백업은 선택이 아니라 필수로 취급해야 한다.

### Q. `plan`에서 문제없어 보였는데 `apply` 시점에 실패하는 경우는 왜 발생하는가?
A. plan은 계산 시점의 스냅샷이므로, 같은 리소스를 다른 프로세스가 동시에 변경했거나(경쟁 상태), 클라우드 API 쿼터/일시적 오류, 혹은 권한/리소스 상태가 달라졌거나 apply까지 읽기가 지연된 data source가 예상과 다른 값을 반환한 경우 발생할 수 있다. 잠금(locking)은 Terraform 프로세스 간 동시 실행을 막아주지만, 외부에서 콘솔로 리소스를 바꾸는 것까지는 막지 못한다. apply는 여러 리소스를 묶은 원자적 트랜잭션이 아니어서 일부 변경 후 실패할 수 있고 자동 rollback하지 않는다. 성공·실패 리소스와 최신 state를 확인하고 원인을 수정한 뒤 새 plan으로 남은 변경을 검토한다. 이전 state를 덮어쓰는 것만으로 부분 적용을 취소하면 안 된다.

### Q. 선언적 도구인 Terraform이 절차적 로직(조건 분기, 반복)을 어떻게 표현하는가? 이것이 한계가 되는 지점은?
A. `count`, `for_each`, `dynamic` 블록, 삼항 연산자 형태의 표현식으로 제한적인 절차적 로직을 흉내낸다. 하지만 임의의 명령형 스크립트(예: "리소스 A가 실패하면 B로 재시도")는 표현하기 어렵고, 복잡한 조건 분기가 늘어나면 코드 가독성이 급격히 떨어진다. 이런 경우 Terraform 밖에서(CI 스크립트, 별도 오케스트레이션) 흐름 제어를 하고 Terraform은 리소스 선언에만 집중시키는 것이 유지보수에 유리하다.

### Q. 모놀리식(monolithic) 단일 state와 리소스별로 잘게 쪼갠 다중 state 중 어떤 기준으로 선택하는가?
A. 단일 state는 리소스 간 참조가 쉽고 의존성 그래프가 한눈에 보이지만, state가 커질수록 `plan` 속도가 느려지고 한 사람의 실수가 전체 인프라에 영향을 줄 반경(blast radius)이 커진다. 변경 빈도와 소유 팀이 다른 리소스(예: 네트워크 vs 애플리케이션 인프라)는 별도 state로 쪼개고 `terraform_remote_state` 데이터 소스나 SSM Parameter Store 같은 매개체로 값을 주고받는 것이 일반적이다. 다만 `terraform_remote_state`가 코드에 노출하는 값은 root output뿐이어도 독자는 전체 state snapshot을 읽을 권한이 필요하므로 시크릿 노출 경계가 넓어진다. 공유 값만 별도 Parameter Store 등에 게시하면 state와 독립적인 읽기 권한을 줄 수 있다. 너무 잘게 쪼개면 배포 순서 조율 비용이 늘어난다.

### Q. `terraform destroy`나 실수로 인한 리소스 삭제를 방지하기 위한 다층 방어는 무엇인가?
A. 코드 레벨에서는 `lifecycle { prevent_destroy = true }`, CI 레벨에서는 prod 워크스페이스에 대한 apply/destroy 파이프라인 분리와 수동 승인 게이트, 클라우드 레벨에서는 IAM 정책으로 특정 역할의 삭제 권한 자체를 제한하는 방어가 함께 필요하다. 코드만 믿으면 `prevent_destroy`를 실수로 지우고 apply하는 순간 방어가 무력화되므로 최소 하나는 코드 밖(IAM, 승인 절차)에 둬야 한다.

### Q. GitOps 기반 Kubernetes 배포(Argo CD 등)와 Terraform의 역할 분담은 어떻게 하는가?
A. 일반적으로 Terraform은 클러스터 자체, VPC, IAM, 관리형 데이터베이스 같은 상대적으로 변경 빈도가 낮은 "기반(foundation)" 인프라를 담당하고, 애플리케이션 매니페스트처럼 배포마다 바뀌는 리소스는 Argo CD/Flux 같은 GitOps 도구가 담당하도록 경계를 나눈다. 둘 다로 같은 Kubernetes 리소스를 관리하면 소유권 충돌(누가 최종 상태를 결정하는지)이 발생하므로, `kubernetes_manifest` 같은 Terraform 프로바이더로 애플리케이션 배포까지 관리하는 것은 지양하는 편이다.

## 관련 개념
- [[시크릿 관리]]
- [[CI-CD 파이프라인 구성]]
- [[Kubernetes ConfigMap과 Secret]]
- [[VPC 구조]]

## 참고 자료

- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) — use_lockfile·DynamoDB deprecation.
- [Terraform lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) — 1.17.x의 생성·삭제 순서, 삭제 보호의 설정 범위, 속성 변경 무시와 교체 조건 참조 단위.
- [Terraform `terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) — 1.17.x의 변수 변경 연결, `store`의 입력·state 출력·버전 규칙.
- [Terraform 1.16.0 출시 노트](https://github.com/hashicorp/terraform/releases/tag/v1.16.0) — `terraform_data.store` 도입.
- [Terraform sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) — sensitive·ephemeral(1.10+)·write-only(1.11+).
- [Terraform 구성 검증](https://developer.hashicorp.com/terraform/language/validate) — Terraform 1.17.x의 `check` 경고, 사전·사후 조건 평가 시점과 실패 영향.
- [Terraform apply](https://docs.hashicorp.com/terraform/tutorials/cli/apply) — Terraform 부분 적용·자동 rollback 부재.
- [terraform_remote_state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) — 원격 state의 전체 snapshot 접근 경고.
- [Terraform State Locking](https://developer.hashicorp.com/terraform/language/state/locking) — Terraform 1.16.x의 backend별 잠금 지원·자신의 lock 해제 조건.
- [plan 명령](https://developer.hashicorp.com/terraform/cli/commands/plan) — Terraform 1.17.x의 `-minimal-refresh`, `-refresh-only`, `-refresh=false`와 saved plan의 민감 데이터 저장.
- [Terraform v1.17.2 로컬 백엔드](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/backend/local/backend_local.go#L324-L344) — 저장된 plan과 현재 state의 계보·일련번호 비교.
- [Terraform 함수 호출](https://developer.hashicorp.com/terraform/language/expressions/function-calls) — 구성의 정적 파일을 읽는 `file`·`templatefile`의 실행 시점.
- [Terraform 모듈 리팩터링](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) — Terraform 1.1+ `moved` 주소 매핑 및 이력을 제거할 때의 영향.
- [Terraform state에서 리소스 해제](https://developer.hashicorp.com/terraform/language/state/remove) — Terraform 1.17.x 문서의 `removed` 및 `destroy = false` 동작.
