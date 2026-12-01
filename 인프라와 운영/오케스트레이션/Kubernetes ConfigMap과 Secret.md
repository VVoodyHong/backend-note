---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "configmap", "secret", "configuration"]
updated: 2026-12-01
---

# Kubernetes ConfigMap과 Secret

## 핵심 정의
Kubernetes는 이미지 하나를 여러 환경에서 실행할 수 있도록 애플리케이션 설정을 API 오브젝트로 관리한다. ConfigMap에는 포트 번호나 기능 플래그처럼 일반 설정을, Secret에는 비밀번호·토큰·인증서 개인키처럼 민감한 값을 둔다. Pod는 아래 흐름처럼 이 값을 환경 변수나 볼륨으로 읽을 수 있다.

ConfigMap은 `data`와 `binaryData`를 제공한다. Secret은 `data`와 쓰기 편의를 위한 `stringData`를 사용하며 유형에 따라 필드가 검증된다. Secret의 `data`는 JSON에서 base64로 표현되고 `stringData`에는 입력값을 평문으로 적는다.

두 오브젝트 모두 데이터 총량이 1MiB로 제한되어 대용량 파일이나 바이너리 저장 용도로는 적합하지 않다.

## 동작 원리 / 구조

### 주입 방식
```mermaid
flowchart TD
    accTitle: ConfigMap과 Secret이 컨테이너에 전달되는 두 경로
    accDescr: 키와 값을 환경변수로 주입하거나 볼륨에 파일로 마운트한다. 앱이 값을 읽는 위치와 시점은 주입 경로에 따라 달라진다.
    CM["ConfigMap / Secret"]
    CM --> E["환경변수로 주입"]
    CM --> V["볼륨의 파일로 노출"]
    E --> P["앱에서 값 읽기"]
    V --> P
```

실행 중 값을 바꿀 수 있는 ConfigMap에서 로그 수준을 `INFO`에서 `DEBUG`로 변경했다고 하자. 같은 Pod에서 어느 값을 읽는지는 주입 방법과 애플리케이션이 다시 읽는 시점에 달려 있다.

| 같은 컨테이너가 값을 읽는 경로 | 변경이 전달된 뒤의 값 | 새 설정을 적용하는 시점 |
|---|---|---|
| 시작할 때 주입한 환경변수 | `INFO` | 새로 시작한 컨테이너가 환경변수를 받을 때 |
| 일반 볼륨에서 경로를 다시 열어 읽음 | `DEBUG` | kubelet이 볼륨을 갱신하고 앱이 파일을 다시 열 때 |
| 일반 볼륨이지만 변경 전에 열어 둔 파일을 계속 읽음 | `INFO` | 파일을 닫고 같은 경로를 다시 열면 `DEBUG` |
| `subPath`로 마운트한 단일 파일 | `INFO` | 새 Pod에서 다시 마운트할 때 |

환경변수로 모든 키를 가져오려면 `envFrom`, 특정 키를 가져오려면 `env.valueFrom`을 사용한다. 아래 예제처럼 `immutable: true`인 ConfigMap은 데이터 수정을 거부한다. 새 이름으로 설정을 만들고 Pod 템플릿의 참조를 바꾸면 구버전과 신버전의 사용 대상을 구분할 수 있다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-7f9c2a
immutable: true
data:
  application.yml: |
    server:
      port: 8080
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:            # 쓰기 전용 평문 입력; API 서버가 data로 병합
  password: "s3cr3t"
```

두 오브젝트를 Pod와 같은 네임스페이스에 만든 뒤 Pod 템플릿에서 사용 경로를 지정한다. 예를 들어 설정 볼륨을 `/etc/app/config`에 마운트하면 `application.yml` 키는 `/etc/app/config/application.yml` 파일이 된다. 앱이 이 경로에서 설정을 읽도록 따로 구성한다. DB 비밀번호를 환경변수로 쓴다면 `env[].valueFrom.secretKeyRef`에 이름 `db-secret`과 키 `password`를 지정한다. Pod 이벤트에서 참조 이름이나 키가 틀렸는지 확인할 수 있다.

### Secret의 실제 보안 수준
업스트림 기본 설정에서 Secret은 암호화되지 않은 채 etcd에 저장된다. base64는 API JSON의 표현이다. 자체 운영 클러스터는 API 서버의 저장 시 암호화(encryption at rest) 설정을 확인한다. 관리형 서비스의 기본값은 별도다. Amazon EKS는 Kubernetes v1.28 이상에서 Kubernetes API 데이터 전체에 봉투 암호화를 기본 적용하고 기존 데이터의 마이그레이션도 수행한다.

```mermaid
flowchart TB
    accTitle: API 서버가 etcd에 쓰기 전에 적용하는 저장 암호화
    accDescr: 대상 리소스에 설정한 첫 프로바이더가 암호화를 지원하면 암호화해서 저장한다. 설정이 없거나 첫 프로바이더가 identity면 이 계층의 암호화가 적용되지 않는다.
    A["API 서버에 쓰기 요청"] --> B{"첫 프로바이더"}
    B -->|암호화| C["암호문"]
    B -->|identity 또는 미설정| D["원래 값"]
    C --> E[(etcd)]
    D --> E
```
키 수명주기 분리가 필요한 운영 환경에서는 KMS 프로바이더(AWS KMS, GCP KMS 등)를 통한 봉투 암호화(envelope encryption)를 검토하며, 암호화 키 자체를 클러스터 외부에 두는 방식이다.

Secret의 1MiB 제한은 `data` 값의 합, ConfigMap의 제한은 `data`와 `binaryData`의 합에 적용한다. 두 리소스 모두 `immutable`을 켠 뒤에는 끌 수 없다. 삭제 후 같은 이름으로 다시 생성할 수는 있지만 사용 중인 Pod에는 재생성이 필요할 수 있다.

Kubernetes v1.37.2의 기본 볼륨 갱신은 새 디렉터리에 파일을 쓴 뒤 `..data` 심볼릭 링크를 교체한다. 링크 교체 전에 열어 둔 파일 디스크립터에는 이전 내용이 남는다. 여러 설정이 함께 바뀌어야 한다면 하나의 파일에 담거나, 여러 파일을 읽는 사이 링크 대상이 바뀌면 다시 읽는다.

## 실무 관점
### 설정값을 바꾸면 Deployment의 Pod 템플릿도 바뀔까?

환경변수는 컨테이너를 띄울 때 주입된다. Kustomize의 `configMapGenerator`에 `LOG_LEVEL=INFO`를 넣고, Deployment의 `envFrom.configMapRef.name`은 생성 전 이름인 `orders-settings`로 썼다. kubectl v1.37.2의 `kubectl kustomize`로 같은 입력을 두 번 빌드한 뒤 값만 `DEBUG`로 바꿔 빌드했다.

| 이름 생성 설정 | INFO로 두 번 빌드 | DEBUG로 바꾼 빌드 |
|---|---|---|
| 기본값 | 같은 이름·같은 Pod 템플릿 | ConfigMap 이름과 Pod가 참조하는 이름이 함께 바뀜 |
| 해시 접미사 비활성 | 같은 이름·같은 Pod 템플릿 | ConfigMap 내용만 바뀌고 Pod의 참조는 그대로 |

기본 설정에서 생성된 이름의 끝은 `b8tmtmkcf9`에서 `fhk8t6h5tc`로 바뀌었다. 새 매니페스트를 적용하면 Deployment는 달라진 Pod 템플릿을 보고 롤아웃할 수 있다. 접미사를 끄고 이름을 유지하면 **이 값 변경만으로는** Deployment 템플릿이 바뀌지 않는다. 이 경우 별도의 롤아웃이나 템플릿 체크섬 변경이 필요하다. 이전 리비전을 되돌릴 기간에는 그 리비전이 참조하는 ConfigMap도 보존한다.

Kustomize가 기본으로 인식하는 참조와도 구분한다. 커스텀 리소스의 별도 필드가 ConfigMap 이름을 가진다면 `nameReference`를 구성하거나 생성된 매니페스트의 이름을 대조한다.

### Secret의 접근 범위와 복사본 확인

- Secret을 읽어야 하는 서비스 계정의 네임스페이스·동사·리소스 이름을 기준으로 Role과 RoleBinding을 좁힌다. 앱의 신원으로 외부 저장소에서 읽는 방식은 [[시크릿 관리]]에서 비교한다.
- Linux의 Secret 볼륨은 tmpfs를 사용하지만 앱이 남긴 파일·덤프·로그, Windows의 저장 경로까지 같은 보장을 제공하지는 않는다. 환경변수로 전달하면 프로세스·컨테이너 진단 정보에 값이 포함되는지도 점검한다.
- **네임스페이스 스코프 한계**: ConfigMap/Secret은 네임스페이스 리소스라 여러 네임스페이스에서 같은 값을 쓰려면 복제해야 한다. Kyverno의 generate 정책, Reflector 같은 컨트롤러로 동기화하거나, 애초에 External Secrets Operator로 외부 저장소에서 각 네임스페이스에 배포하는 방식을 쓴다.
- **1MiB 크기 제한**: TLS 인증서 체인이 길거나 대용량 설정 파일을 통째로 넣으면 한도를 넘을 수 있다. 이 경우 초기화 컨테이너(init container)에서 외부 스토리지(S3 등)로부터 내려받는 방식으로 우회한다.

### Pod 서비스 계정 토큰의 수명

Kubernetes v1.37의 일반 Pod API 자격증명은 `TokenRequest`로 발급받아 projected volume에 마운트하는 서비스 계정 토큰이다. 외부 서비스용 토큰은 별도의 `audience`를 지정한다. 그 값이 API 서버의 audience와 겹치지 않으면 Kubernetes API 자격증명으로 쓸 수 없다. 검증 서비스도 자신이 받아들일 audience를 지정한다.

Pod에 바인딩한 토큰을 `TokenReview`로 확인하면 API 서버가 Pod의 존재와 UID를 검사한다. Pod를 삭제하고 같은 이름으로 다시 만들어도 기존 토큰은 유효해지지 않는다. 객체가 finalizer 때문에 남아 있으면 `deletionTimestamp` 기준 약 60초의 유예가 적용된다. OIDC 키로 오프라인 JWT 검증만 하는 서비스에는 Pod 삭제 상태가 전달되지 않으므로 만료 전까지 토큰을 받아들일 수 있다.

## 심화 Q&A

### Q. Secret의 get 권한을 막았는데도 Pod 생성 권한으로 내용을 읽을 수 있는가?
A. 해당 Secret을 참조하는 Pod를 만들 수 있다면 그 Pod 안에서 값을 읽어 노출시킬 수 있다. 따라서 Secret의 `get`만 제거해도 네임스페이스 안의 비밀이 격리된다고 판단하면 안 된다. `list`·`watch`도 Secret 내용을 반환할 수 있으므로 메타데이터 조회 정도의 약한 권한으로 취급하지 않는다.

워크로드 생성·수정 권한, Secret 마운트 허용 정책, 네임스페이스 경계를 함께 검토한다. 외부 Secret 저장소를 쓰더라도 어떤 워크로드 신원에 어떤 경로를 허용하는지가 핵심이며, Kubernetes Secret으로 동기화한다면 그 복제본의 권한도 계속 관리해야 한다. 저장 암호화는 etcd 유출 경계를 보호하지만 정상 API 권한이나 허가된 Pod의 읽기를 차단하지 않는다.


### Q. ConfigMap과 Secret을 API 스펙 수준에서 굳이 분리해 둔 이유는 무엇이고, base64 인코딩 외에 실질적으로 다른 점이 있는가?
A. base64 인코딩 외에 API 서버 차원에서 Secret에는 몇 가지 추가 처리가 있다. 기본 표 형태 get/describe는 값을 직접 표시하지 않지만 get -o yaml/json은 base64 값을 노출하고, 일부 클러스터 구성에서는 Secret만 별도의 암호화 정책(EncryptionConfiguration의 `resources` 목록)을 적용하기 쉽게 분리되어 있다. 즉 "민감정보는 이 타입에 넣어야 한다"는 관례와 도구 생태계(RBAC 정책, 스캐너)가 Secret 타입을 기준으로 동작하도록 만들어져 있다는 점이 실질적 차이이며, 암호화 강제 여부 자체는 클러스터 설정에 달려 있다.

### Q. 불변(immutable) ConfigMap을 쓰면 설정 변경 시 Pod가 항상 재시작되는가? 볼륨 마운트의 "재시작 없는 반영" 이점을 포기하는 셈 아닌가?
A. 같은 객체의 데이터를 변경할 수 없으므로 새 이름을 참조하는 방식을 권장한다. 이때 Deployment의 Pod 템플릿을 갱신해 롤링 업데이트를 유발해야 하고, 이는 "재시작 없이 반영"이라는 편의는 포기하는 대신 변경 이력 추적, API 서버 부하 감소, 실수 방지라는 이득을 얻는 설계다. 민감하지 않고 자주 바뀌는 설정(피처 플래그 등)은 가변 ConfigMap + 볼륨 마운트로 빠르게 반영하고, 구조적으로 중요한 설정은 불변 방식으로 배포 파이프라인에 태우는 식으로 혼용하는 것이 일반적이다.

### Q. Secret을 볼륨으로 마운트했는데 애플리케이션이 시작 시점에 한 번만 읽고 캐싱한다면, 로테이션이 실제로 반영되는가?
시작할 때 읽은 값만 보관하는 앱은 볼륨 파일이 교체돼도 이전 자격증명을 쓴다. 실행 중 재적용하려면 마운트 디렉터리에서 갱신을 감지하고, 경로를 다시 열어 읽고, 새 값으로 클라이언트나 연결 풀을 갱신해야 한다. Linux 파일 감시기를 쓴다면 위의 `..data` 링크 교체가 감지되는지 확인한다. 마지막 검증은 새 자격증명으로 **새 연결이 성공하는가**다.

### Q. 왜 Secret을 환경변수로 주입하는 것이 "가장 쉬운데 가장 위험한 방식"이라고 하는가, 구체적으로 어떤 공격 경로가 있는가?
A. 애플리케이션 내부 코드와 기본적으로 환경을 상속한 자식 프로세스가 값을 읽을 수 있다. 다른 프로세스의 /proc/<pid>/environ 접근은 UID·ptrace·namespace 권한에 달려 있다. 원격 코드 실행이나 환경을 노출하는 디버그 엔드포인트는 유출 경로지만 SSRF만으로 파일 읽기가 자동 성립하지는 않는다. 파일 마운트도 해당 UID의 코드 실행으로 읽힐 수 있으므로 접근 권한·덤프·로그 노출을 함께 통제한다.

### Q. EncryptionConfiguration을 적용해 등록한 이후, 이미 etcd에 저장되어 있던 기존 Secret들은 자동으로 암호화되는가?
A. 자체 운영 클러스터에서 첫 번째 provider가 이후 쓰기에 사용된다. 이전에 저장한 Secret을 변환하려면 기존 데이터를 읽을 provider를 유지한 상태에서 공식 마이그레이션 절차에 따라 다시 쓴다. 적용 여부는 설정 파일의 존재와 기존 데이터의 암호화 여부를 각각 확인한다.

고가용성 제어 플레인에서 키를 바꿀 때는 모든 API 서버가 새 키로도 읽을 수 있게 한 뒤 새 쓰기를 전환한다. 기존 데이터 재암호화가 끝나기 전에 이전 복호화 키나 `identity` 읽기 경로를 제거하면 기존 Secret을 읽지 못할 수 있다. 과거 etcd 백업은 별도 보관·복구 경로이므로 백업을 복구하는 데 필요한 키의 수명도 함께 관리한다.

### Q. 여러 네임스페이스에 동일한 Secret을 복제해서 쓰는 것과, 클러스터 범위(cluster-scoped)로 공유 가능한 방식의 차이는 무엇인가?
A. Kubernetes의 Secret/ConfigMap은 설계상 네임스페이스 스코프 리소스라 다른 네임스페이스 객체를 Pod의 secretKeyRef/volume으로 직접 참조할 수 없다. API 클라이언트는 권한을 받으면 다른 네임스페이스를 조회할 수 있다. 복제 방식(Reflector, Kyverno generate policy 등)을 쓰면 네임스페이스별 격리(다른 팀이 실수로 접근하기 어려움)는 유지하면서 값만 동기화할 수 있지만, 복제본 수만큼 갱신 지연과 정합성 관리 비용이 생긴다. 반대로 External Secrets Operator처럼 외부 저장소를 단일 진실 공급원(source of truth)으로 두고 각 네임스페이스가 필요한 시점에 동기화받는 구조가 관리 비용과 감사 추적 측면에서 더 널리 쓰인다.

## 관련 개념
- [시크릿 관리](../IaC와%20배포/시크릿%20관리.md)
- [Kubernetes 핵심 오브젝트](Kubernetes%20핵심%20오브젝트.md)
- [리소스 Requests와 Limits](리소스%20Requests와%20Limits.md)

## 참고 자료

- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) — v1 API·1MiB·subPath·immutable·tmpfs.
- [Kubernetes ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) — data/binaryData·크기·동기화.
- [Kubernetes Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) — kubectl v1.37의 생성 이름 해시, 기본 참조 변경과 해시 비활성화.
- [Kustomize name reference transformer](https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.1/examples/transformerconfigs/README.md#name-reference-transformer) — Kustomize 5.8.1 `nameReference`와 커스텀 필드 경로.
- [Kubernetes v1.37.2 AtomicWriter](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/volume/util/atomic_writer.go#L39-L60) — 기본 볼륨의 타임스탬프 디렉터리, `..data` 링크 교체와 변경 감시.
- [Kubernetes Encrypt data](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) — Kubernetes v1.37의 provider 순서·기존 데이터 다시 쓰기·고가용성 API 서버의 키 교체.
- [Amazon EKS 기본 봉투 암호화](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html) — EKS Kubernetes v1.28 이상의 기본 암호화·기존 데이터의 관리형 마이그레이션.
- [Kubernetes Secrets good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/) — v1 Secret API의 get/list/watch·Secret 참조 Pod 생성 권한·네임스페이스 경계.
- [Kubernetes Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) — v1.37의 `TokenRequest`, audience와 `TokenReview`·오프라인 검증의 차이.
- [Kubernetes 서비스 계정 관리](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/#bound-service-account-tokens) — 바인딩된 객체의 UID와 삭제 시 자격증명 검증.
