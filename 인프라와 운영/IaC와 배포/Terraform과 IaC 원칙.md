---
category: "인프라와 운영/IaC와 배포"
tags: ["operations", "terraform", "iac", "devops", "provisioning"]
aliases: ["Infrastructure as Code", "IaC"]
updated: 2026-12-01
---

# Terraform과 IaC 원칙

## 핵심 정의
코드형 인프라(Infrastructure as Code, IaC)는 서버·네트워크 등의 원하는 구성을 코드로 기록해 변경 내역을 검토하고 여러 환경에 적용하는 방식이다. Terraform은 HCL(HashiCorp Configuration Language)로 선언한 구성과 실제 리소스를 대조해 무엇을 만들고 바꾸거나 없앨지 계획한다. 적용할 때는 프로바이더(provider)가 해당 서비스의 API를 호출한다.

## 동작 원리 / 구조

### 핵심 워크플로
```mermaid
flowchart TD
    accTitle: Terraform 구성에서 상태 갱신까지
    accDescr: 초기화 후 plan으로 변경안을 확인한다. 검토한 계획을 apply하면 프로바이더가 실제 API를 호출하고 결과를 상태에 반영한다.
    A[HCL 구성] --> B["init<br/>프로바이더·모듈 준비"]
    B --> C["plan<br/>실제 상태와 변경안 확인"]
    C --> D["변경안 검토·승인"]
    D --> E["apply<br/>프로바이더 API 호출"]
    E --> F[state 갱신]
```

일반 갱신을 포함한 계획에서는 이전 state로 실제 리소스를 찾아 프로바이더로 조회하고, 그 결과를 구성의 목표와 대조한다. apply가 갱신한 state는 다음 계획에서 다시 읽는다. 조회를 제한하는 옵션은 [[Terraform과 IaC 원칙#리소스 갱신과 드리프트 탐지]]에서 다룬다.

- **State**: Terraform이 관리하는 리소스 주소와 원격 ID 및 마지막으로 관측한 속성을 기록한다. 로컬의 기본 파일은 `terraform.tfstate`다. state를 잃으면 코드에서 기존 리소스를 찾을 수 없어 재생성 계획이나 이름 충돌이 생길 수 있다.
- **Provider**: 특정 API(AWS, Kubernetes, GitHub 등)와 통신하는 플러그인. `terraform init`이 `required_providers` 블록을 보고 다운로드한다.
- **Plan/Apply 분리** — 화면에 막 출력한 `terraform plan`을 읽고 인수 없이 `apply`하면 새 계획을 계산한다. 같은 계획을 적용하려면 먼저 `terraform plan -out=reviewed.tfplan`으로 계획 A를 저장한 뒤 검토한다. 검토가 끝나면 `terraform apply reviewed.tfplan`으로 계획 A를 제출한다.

  이때도 state나 프로바이더 API의 사전 조건이 바뀌면 적용에 실패할 수 있다.
- **의존성 그래프**: 리소스 간 참조(`aws_instance.web.id`처럼)를 통해 Terraform이 자동으로 DAG(방향성 비순환 그래프)를 구성하고, 병렬 실행 가능한 리소스는 동시에 생성한다.
- **모듈(Module)**: 재사용 가능한 리소스 묶음. 루트 모듈이 하위 모듈을 호출하는 방식으로 팀/환경 간 코드 중복을 줄인다.

### 원격 State와 잠금(Locking)
팀에서 함께 관리하는 인프라는 S3나 HCP Terraform 등에서 state를 공유한다. 같은 state에 두 작업이 동시에 쓰는 일을 막으려면 해당 백엔드의 잠금 기능을 사용한다. 아래 S3 구성에서 `key`는 state의 위치이고 `use_lockfile`은 그 state에 쓰는 작업을 조정한다.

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

여기서 `create_before_destroy`는 인스턴스를 교체할 때 새 리소스를 먼저 만든다. `prevent_destroy`까지 켜면 기존 리소스 삭제가 필요한 교체는 계획 단계에서 거부된다. 보호 설정을 포함한 리소스 블록 자체를 삭제하거나 콘솔에서 직접 삭제할 때의 경계는 아래 심화 Q&A에서 다룬다.

## 실무 관점
- **환경별 state 격리**: dev/staging/prod를 하나의 state로 묶으면 dev 작업 실수가 prod에 영향을 줄 수 있다. 워크스페이스(workspace)보다는 디렉터리/백엔드 키를 완전히 분리하는 방식을 더 안전하게 본다.
- **State 접근 권한**은 값을 볼 수 있는 권한으로 취급한다. 일반 리소스 속성이나 data source로 읽어 들인 값은 state에 남을 수 있다. 원격 저장소의 저장 시 암호화와 읽기 권한을 확인한다. S3에서는 버킷·IAM 정책과 사용하는 암호화 키의 권한을 함께 검토한다.
- **drift 감지**: 누군가 콘솔에서 수동으로 리소스를 바꾸면 실제 상태와 state가 어긋난다(drift). 정상 refresh를 적용한 `terraform plan`을 주기적으로 실행해 drift를 확인하고, 외부 변경을 설정으로 수용할지 계획을 적용해 되돌릴지 판단한다.
- **`terraform import`와 삭제 방지**: 이미 존재하는 리소스를 Terraform 관리 하에 두려면 import가 필요하며 실수하기 쉽다. 운영 DB처럼 절대 삭제되면 안 되는 리소스는 `lifecycle { prevent_destroy = true }`로 보호한다.
- **`create_before_destroy`**: 교체가 필요한 리소스의 생성·삭제 순서를 바꾸는 옵션이며 무중단 배포 보장은 아니다. 새 리소스의 생성 완료와 애플리케이션의 준비 완료는 다를 수 있으므로, LB 등록·헬스 체크·트래픽 전환·기존 연결 드레이닝을 별도로 설계한다. 구·신 리소스가 함께 존재할 이름·용량·쿼터도 필요하다. 이 동작은 의존 리소스로 전파되며 destroy-time provisioner를 실행하지 않으므로, 삭제 시 스크립트에만 해제·정리 작업을 맡기면 누락될 수 있다.
- **비용 관리**: `plan` 결과를 Infracost 같은 도구와 CI에 연계해 리소스 변경이 초래할 비용 증가를 배포 전에 가시화하는 패턴이 흔하다.

### 같은 설정으로 모듈을 다시 설치하면 같은 코드가 오는가?

`.terraform.lock.hcl`은 선택한 **프로바이더 버전과 패키지 체크섬**을 기록한다. 원격 모듈의 버전은 모듈의 `source`와 버전 지정 방식에서 확인한다. Registry 모듈은 정확한 `version`을 지정할 수 있고, Git 모듈은 `ref`에 커밋 SHA를 지정할 수 있다.

Terraform 1.17.2에서 로컬 Git 모듈이 돌려주는 값을 `blue`에서 `green`으로 바꿨다. 두 작업 디렉터리 모두 변경 전에 한 번 초기화했다. 같은 디렉터리에서 다음 명령을 실행하고 적용한 결과다.

| 모듈이 가리키는 대상 | 다시 `init` | `init -upgrade` |
|---|---|---|
| `main` 브랜치 | blue | green |
| 첫 커밋의 SHA | blue | blue |

기존 디렉터리에는 설치한 모듈이 남아 있다. 새 CI 러너에서 매번 초기화한다면 브랜치가 이동한 뒤 첫 실행부터 새 커밋을 가져올 수 있다. 팀이 공유하는 state의 잠금, 프로바이더 잠금 파일, 모듈 버전 지정은 각각 다른 대상에 적용된다.

### 공유 관리 속성의 변경 감지

Terraform 1.17 문서의 `ignore_changes`는 리소스 생성 시 지정한 속성의 설정값을 사용하고, 기존 리소스의 업데이트를 계획할 때 그 속성의 차이를 무시한다. 예를 들어 외부 시스템이 관리하는 태그에만 적용하면 Terraform 업데이트가 외부 변경을 덮어쓰지 않는다. 리소스를 교체하는 경우에는 새 리소스의 생성 설정도 확인해야 한다.

`ignore_changes = all`을 설정해도 Terraform은 리소스를 생성하거나 삭제할 수 있다. 드리프트(drift) 알림이 필요하다면 Terraform이 수정하지 않기로 한 속성도 담당 시스템에서 따로 관측한다.

`replace_triggered_by`는 변수의 직접 비교 대신 관리 리소스의 계획 변경을 본다. Terraform 1.17.2에서는 일반 값을 `terraform_data.input`으로 받아 갱신을 만들고, 그 리소스를 교체 조건에 넣을 수 있다. `for_each` 리소스 전체를 참조하면 한 인스턴스의 갱신도 전체 참조의 교체 조건을 만족한다. `terraform_data.revision[each.key]`처럼 키를 지정하면 해당 인스턴스만 대상으로 삼는다. `.id`처럼 속성까지 지정하면 그 속성이 바뀌는 경우에 교체한다.

### 리소스 갱신과 드리프트 탐지

콘솔에서 인프라를 직접 바꿔 구성 코드와 실제 상태가 어긋나는 현상을 설정 드리프트(configuration drift)라고 한다. 예를 들어 운영자가 방화벽 규칙을 직접 바꿨다면, 변경을 코드에 반영해 유지할지 원래 선언대로 되돌릴지 먼저 정한다.

Terraform 1.17부터 `-minimal-refresh`는 기존 state를 기준으로 먼저 계획하고 변경 예정인 리소스만 다시 조회해 계획을 고친다. `-refresh=false`는 관리 리소스의 일반 조회를 건너뛴다. 두 옵션 모두 최초 계획이 변경을 예상하지 않은 리소스의 외부 수정·삭제를 놓칠 수 있다. `-minimal-refresh`는 리소스 스키마 버전이 바뀌면 계획 결과와 별도로 다시 조회한다.

`-refresh-only`는 외부 변경을 state와 루트 모듈 출력에 맞추는 별도 모드다. 예를 들어 `hashicorp/local` 2.9.1은 외부에서 내용을 바꾼 `local_file`을 사라진 것으로 판단한다. 이때 refresh-only 적용은 해당 주소를 state에서 제거하며 파일 내용은 그대로 둔다. 설정이 그 파일을 계속 관리한다면 다음 일반 plan에서 생성이 잡힐 수 있다.

### 검증 실패가 변경 적용에 미치는 영향

`check` 블록의 `assert` 실패는 경고를 내고 일반 `plan`·`apply`를 계속한다. 그 결과를 CI의 배포 차단 조건으로 삼으려면 파이프라인에도 판정 기준을 둔다. 리소스의 `precondition`이 실패하면 그 리소스의 변경을 막는다. `postcondition`은 변경된 값을 확인한 뒤 평가할 수 있으며, 실패하면 그 리소스에 의존하는 후속 변경을 막는다. 조건에 필요한 값이 apply 중에야 계산된다면 plan에서 통과한 작업도 apply 중에 멈출 수 있다. 이때 이미 적용된 변경은 state에서 확인한다.

Terraform 1.17.2에서 자동화가 `terraform plan -detailed-exitcode`를 쓴다면 종료 코드별로 다음 동작을 결정한다.

| 종료 코드 | 결과 | 자동화의 다음 동작 |
|---:|---|---|
| `0` | 변경 없이 계획 완료 | 적용 생략 |
| `1` | 계획 실패 | 오류 기록 후 중단 |
| `2` | 변경 있는 계획 완료 | 계획 파일 검토 단계로 전달 |

쉘의 `set -e`가 켜져 있으면 조건문 등으로 종료 코드를 잡아 `2`를 처리한다. 검토를 위해 저장하려면 같은 명령에 `-out`을 지정한다.

### 잠금 장애와 저장된 plan의 운영 경계

State 잠금은 해당 backend가 제공하는 동일 state의 협력적 배타 제어다. 다른 state로 같은 리소스를 관리하거나 콘솔에서 변경하는 작업까지 잠그지 않는다. 잠금 대기 때문에 `-lock=false`로 우회하면 동시 writer가 생길 수 있다. 실행 중인 CI job·작업자·backend와 lock ID를 먼저 대조하고, 자동 해제에 실패한 **자신의 잠금**이며 기존 실행이 끝났음을 확인한 경우에만 `force-unlock`을 검토한다. lock ID는 해제 대상을 식별할 뿐 소유 프로세스의 종료를 보증하지 않는다.

`terraform plan -out=...`으로 저장한 파일에는 구성·영속 입력 변수·계획 값이 들어가며 터미널에서 가린 민감 값도 포함될 수 있다. CI 아티팩트 권한·보존 기간·다운로드 로그를 state 수준으로 관리한다. Terraform 1.17.2의 로컬 백엔드는 다른 state 계보(lineage)에서 만든 plan을 거부하며, 같은 계보라도 저장 뒤 state 일련번호가 바뀌면 `Saved plan is stale`을 반환한다. 일련번호가 같아도 `file()`에 넘긴 파일 내용이 계획과 적용 사이에 바뀌면 함수 결과 불일치로 실패할 수 있다. CI에서는 승인한 plan과 그때 읽은 파일을 함께 보존하고, 적용에 실패하면 실제 변경과 새 plan을 대조한다.

`ephemeral` 입력은 저장한 plan에 값이 남지 않아 적용 시 필요한 값을 다시 공급한다. 다만 Terraform 1.16부터 지원하는 `terraform_data.store`는 apply 때 받은 `store.input`을 출력 속성으로 복사해 state에 의도적으로 보존한다. `sensitive = true`도 그 state 저장을 막지 않는다. `version`을 지정해 두면 입력이 바뀌어도 버전 변경 전까지 이전 출력이 유지된다. plan과 state의 저장 여부를 따로 확인한다.

### 리소스 주소 변경과 관리 해제

실제 인프라는 유지하면서 Terraform 리소스나 모듈 경로를 바꿀 경우 같은 state 안에서 `moved` 블록으로 구 주소와 새 주소를 선언한다(Terraform 1.1+). 단순히 블록 이름만 바꾸면 이전 주소의 삭제와 새 주소의 생성을 계획할 수 있다. `plan`에서 주소 이동과 함께 속성 변경에 의한 교체가 별도로 잡히는지도 검토한다. 공유 모듈에서는 이전 버전에서 바로 올라오는 환경이 있으므로 기존 `moved` 선언을 무심코 삭제하지 않는다.

실제 리소스를 남긴 채 관리에서 제외하는 경우에는 `removed` 블록의 `lifecycle { destroy = false }`로 state 연결만 해제한다. `resource` 블록을 삭제하는 순간 `prevent_destroy`도 설정에서 함께 빠질 수 있으므로, plan에서 실제 리소스 삭제가 예정되어 있는지 확인한다. 관리에서 빠진 리소스의 백업·패치·삭제 책임을 인수자에게 넘긴 뒤 적용한다.

## 심화 Q&A

### Q. 출력 목록에서 가려진 값을 CI가 읽을 수 있는가?

읽을 수 있다. Terraform 1.17.2에서 예시 문자열 `blue`를 루트 출력 `label`에 넣고 `sensitive = true`로 표시했다. `terraform output`의 목록에는 `label = <sensitive>`가 나타났지만, `terraform output -raw label`은 `blue`를 반환했다. `terraform output -json`에도 실제 값과 민감 표시가 함께 들어갔다. JSON 결과를 그대로 빌드 로그나 아티팩트에 남기면 값을 읽을 수 있다.

값의 저장까지 피해야 할 때는 Terraform 1.10+의 `ephemeral`이나 1.11+ 프로바이더가 지원하는 쓰기 전용 인수를 검토한다. 적용 중 받은 값을 다시 state에 저장하는 경우는 [[Terraform과 IaC 원칙#잠금 장애와 저장된 plan의 운영 경계|저장한 plan과 state의 경계]]에서 이어 본다.

### Q. Terraform state 파일을 잃어버리면 어떻게 복구하는가?
A. 버저닝을 켠 원격 백엔드나 백업에 이전 스냅샷이 있으면 state의 리소스 매핑을 복원할 수 있다. 그동안 실제 DB나 네트워크에 적용된 변경은 남으므로 복원 후 실제 리소스와 새 plan을 대조한다. 스냅샷이 없으면 기존 리소스의 ID와 구성 주소를 다시 맞춰야 한다. Terraform 1.17에서는 `import` 블록 여러 개를 한 plan에서 검토할 수 있고, 프로바이더가 해당 리소스 유형의 조회를 지원하면 일괄 검색·가져오기도 가능하다. 복구 시간을 줄이려면 state의 버전 또는 백업과 복원 절차를 함께 갖춘다.

### Q. `plan`에서 문제없어 보였는데 `apply` 시점에 실패하는 경우는 왜 발생하는가?
A. plan은 계산 시점의 스냅샷이므로, 같은 리소스를 다른 프로세스가 동시에 변경했거나(경쟁 상태), 클라우드 API 쿼터/일시적 오류, 혹은 권한/리소스 상태가 달라졌거나 apply까지 읽기가 지연된 data source가 예상과 다른 값을 반환한 경우 발생할 수 있다. 잠금(locking)은 Terraform 프로세스 간 동시 실행을 막아주지만, 외부에서 콘솔로 리소스를 바꾸는 것까지는 막지 못한다. apply는 여러 리소스를 묶은 원자적 트랜잭션이 아니어서 일부 변경 후 실패할 수 있고 자동 rollback하지 않는다. 성공·실패 리소스와 최신 state를 확인하고 원인을 수정한 뒤 새 plan으로 남은 변경을 검토한다. 이전 state를 덮어쓰는 것만으로 부분 적용을 취소하면 안 된다.

### Q. 목록 가운데 워커 하나를 빼면 왜 관계없는 워커까지 교체될 수 있는가?

Terraform의 `count`는 인덱스, `for_each`는 키로 각 인스턴스를 식별한다. 인스턴스의 개수나 키는 plan 단계에서 결정할 수 있어야 한다. Terraform 1.17.2의 내장 `terraform_data`로 워커 이름이 바뀌면 교체하도록 `triggers_replace`를 설정했다. 이름 목록 `[a, b, c]`에서 b만 빼고 저장한 plan을 비교한 결과다.

| 주소를 정하는 기준 | b를 뺀 뒤 계획 |
|---|---|
| `count`로 위치 사용 | 0번의 a 유지. 1번의 b를 c로 교체하고 기존 2번 c 삭제 |
| `for_each`로 이름 사용 | a와 c 유지. 키가 b인 인스턴스만 삭제 |

첫 계획은 ‘c가 새로 필요하다’고 선언한 적이 없어도 1번 주소에 매핑된 이름이 달라져 교체된다. 실제 리소스에서 속성 변경이 제자리 갱신인지 교체인지는 프로바이더와 수명주기 설정에 달려 있다. 구성 파일 안에서 여러 개를 만들 때는 개수뿐 아니라 **시간이 지나도 유지할 식별자**를 고른다.

### Q. 모놀리식(monolithic) 단일 state와 리소스별로 잘게 쪼갠 다중 state 중 어떤 기준으로 선택하는가?
함께 바뀌고 같은 팀이 운영하는 리소스는 한 state에서 직접 참조하기 쉽다. 네트워크와 앱처럼 변경 주기·소유 팀·배포 권한이 다르면 분리할 이유가 생긴다. 분리한 뒤에는 서브넷을 만든 다음 앱을 배포하는 순서와, 두 팀이 주고받을 값을 정해야 한다.

Terraform 1.17.2에서 네트워크 state에 `subnet_id`와 `owner`를 저장하고 루트 출력에는 `subnet_id`만 공개한 예다.

```text
앱에서 원격 state의 outputs 조회   → subnet_id
네트워크 state 파일 자체를 읽음    → subnet_id와 owner 모두 확인
```

`terraform_remote_state`가 표현식에 제공하는 값은 루트 출력이지만, 데이터를 가져오는 주체에는 원본 스냅샷 읽기 권한이 필요하다. 앱 팀이 서브넷 ID만 알아야 한다면 그 값만 Parameter Store 같은 별도 저장소에 게시하고 읽기 권한을 부여할 수 있다.

### Q. `terraform destroy`나 실수로 인한 리소스 삭제를 방지하기 위한 다층 방어는 무엇인가?
A. 코드 레벨에서는 `lifecycle { prevent_destroy = true }`, CI 레벨에서는 prod 워크스페이스에 대한 apply/destroy 파이프라인 분리와 수동 승인 게이트, 클라우드 레벨에서는 IAM 정책으로 특정 역할의 삭제 권한 자체를 제한하는 방어가 함께 필요하다. 코드만 믿으면 `prevent_destroy`를 실수로 지우고 apply하는 순간 방어가 무력화되므로 최소 하나는 코드 밖(IAM, 승인 절차)에 둬야 한다.

### Q. GitOps 기반 Kubernetes 배포(Argo CD 등)와 Terraform의 역할 분담은 어떻게 하는가?
A. 일반적으로 Terraform은 클러스터 자체, VPC, IAM, 관리형 데이터베이스 같은 상대적으로 변경 빈도가 낮은 "기반(foundation)" 인프라를 담당하고, 애플리케이션 매니페스트처럼 배포마다 바뀌는 리소스는 Argo CD/Flux 같은 GitOps 도구가 담당하도록 경계를 나눈다. 둘 다로 같은 Kubernetes 리소스를 관리하면 소유권 충돌(누가 최종 상태를 결정하는지)이 발생하므로, `kubernetes_manifest` 같은 Terraform 프로바이더로 애플리케이션 배포까지 관리하는 것은 지양하는 편이다.

## 관련 개념
- [시크릿 관리](시크릿%20관리.md) — 설정에서 민감값을 옮긴 뒤 실행 중인 앱이 새 자격 증명을 받는 과정까지 따라간다.
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md)
- [Kubernetes ConfigMap과 Secret](../오케스트레이션/Kubernetes%20ConfigMap과%20Secret.md)
- [VPC 구조](../클라우드/VPC%20구조.md)

## 참고 자료

- [Terraform for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) — 인스턴스를 키로 식별하는 주소.

- [Terraform 의존성 잠금 파일](https://developer.hashicorp.com/terraform/language/files/dependency-lock) — 1.17.x의 프로바이더 버전·체크섬과 원격 모듈의 버전 선택.
- [Terraform output](https://developer.hashicorp.com/terraform/cli/commands/output) — 1.17.x에서 이름 지정·JSON·원문 출력 시 민감한 값이 표시되는 조건.
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) — use_lockfile·DynamoDB deprecation.
- [Terraform lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) — 1.17.x의 생성·삭제 순서, 삭제 보호의 설정 범위, 속성 변경 무시와 교체 조건 참조 단위.
- [Terraform `terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) — 1.17.x의 `triggers_replace` 교체 조건과 `store`의 입력·state 출력·버전 규칙.
- [Terraform 1.16.0 출시 노트](https://github.com/hashicorp/terraform/releases/tag/v1.16.0) — `terraform_data.store` 도입.
- [Terraform sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) — sensitive·ephemeral(1.10+)·write-only(1.11+).
- [Terraform 구성 검증](https://developer.hashicorp.com/terraform/language/validate) — Terraform 1.17.x의 `check` 경고, 사전·사후 조건 평가 시점과 실패 영향.
- [Terraform apply](https://docs.hashicorp.com/terraform/tutorials/cli/apply) — Terraform 부분 적용·자동 rollback 부재.
- [terraform_remote_state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) — 원격 state의 전체 snapshot 접근 경고.
- [Terraform State Locking](https://developer.hashicorp.com/terraform/language/state/locking) — Terraform 1.16.x의 backend별 잠금 지원·자신의 lock 해제 조건.
- [plan 명령](https://developer.hashicorp.com/terraform/cli/commands/plan) — Terraform 1.17.x의 갱신 모드, `-detailed-exitcode`의 결과 구분과 저장된 plan의 민감 데이터.
- [Terraform v1.17.2 로컬 백엔드](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/backend/local/backend_local.go#L324-L344) — 저장된 plan과 현재 state의 계보·일련번호 비교.
- [Terraform 함수 호출](https://developer.hashicorp.com/terraform/language/expressions/function-calls) — 구성의 정적 파일을 읽는 `file`·`templatefile`의 실행 시점.
- [Terraform 모듈 리팩터링](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) — Terraform 1.1+ `moved` 주소 매핑 및 이력을 제거할 때의 영향.
- [Terraform state에서 리소스 해제](https://developer.hashicorp.com/terraform/language/state/remove) — Terraform 1.17.x 문서의 `removed` 및 `destroy = false` 동작.
- [Terraform 1.17 대량 가져오기](https://developer.hashicorp.com/terraform/language/v1.17.x/import/bulk) — 프로바이더가 지원하는 리소스 유형을 검색하고 가져오기 구성을 생성하는 조건.
