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
flowchart LR
    CM[ConfigMap/Secret] -->|1. envFrom / valueFrom| Env[환경변수]
    CM -->|2. volumes.configMap/secret| Vol[볼륨 마운트<br/>파일로 노출]
    Env --> Pod[Pod 컨테이너]
    Vol --> Pod
```

- **환경변수 주입**: `envFrom` 또는 `env.valueFrom.configMapKeyRef`/`secretKeyRef`로 특정 키를 환경변수로 매핑. 컨테이너 시작 시점에 값이 확정되며, 이후 ConfigMap/Secret이 바뀌어도 **재시작 없이는 반영되지 않는다**.
- **볼륨 마운트**: `volumes.configMap`/`volumes.secret`으로 파일 시스템에 마운트. kubelet이 동기화 루프에서 주기적으로(기본 동기화 주기, 캐시 지연 존재) 변경을 감지해 파일 내용을 갱신하므로 컨테이너 재시작 없이 반영될 수 있다. 단 subPath 마운트는 자동 갱신되지 않으며 애플리케이션이 파일 변경을 감지해 재로드하는 로직이 없다면 여전히 반영되지 않는다.
- **불변(immutable) 오브젝트**: `immutable: true`로 생성하면 이후 데이터 변경이 API 서버 단에서 거부된다. kubelet이 해당 오브젝트를 watch할 필요가 없어져 대규모 클러스터에서 API 서버 부하가 줄고, 실수로 운영 중인 설정을 덮어쓰는 사고도 방지한다. 값을 바꾸려면 새 이름(버전/해시 포함)으로 다시 만들고 워크로드가 참조하는 이름을 바꿔야 한다.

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

### Secret의 실제 보안 수준
업스트림 기본 설정에서 Secret은 암호화되지 않은 채 etcd에 저장된다. base64는 API JSON의 표현이다. 자체 운영 클러스터는 API 서버의 저장 시 암호화(encryption at rest) 설정을 확인한다. 관리형 서비스의 기본값은 별도다. Amazon EKS는 Kubernetes v1.28 이상에서 Kubernetes API 데이터 전체에 봉투 암호화를 기본 적용하고 기존 데이터의 마이그레이션도 수행한다.

```mermaid
flowchart TB
    A[kubectl apply] --> B[API Server]
    B -->|첫 provider가 암호화를 지원| C[해당 provider로 암호화]
    B -->|설정 없음 또는 첫 provider가 identity| D[저장 암호화 없이 저장]
    C --> E[(etcd)]
    D --> E
```
키 수명주기 분리가 필요한 운영 환경에서는 KMS 프로바이더(AWS KMS, GCP KMS 등)를 통한 봉투 암호화(envelope encryption)를 검토하며, 암호화 키 자체를 클러스터 외부에 두는 방식이다.

크기 제한은 Secret data 값의 합, ConfigMap data와 binaryData의 합에 적용되며 metadata를 포함한 직렬화 파일 전체가 정확히 1MiB라는 뜻이 아니다. immutable은 false로 되돌릴 수 없고 삭제 후 재생성은 가능하지만 기존 Pod 마운트 재사용에 의존하지 않는다. Kubernetes v1.37.2의 기본 볼륨 갱신은 새 디렉터리에 파일을 쓴 뒤 `..data` 심볼릭 링크를 교체한다. 이미 열린 파일 디스크립터를 다시 읽으면 이전 내용이 남으므로 변경 감지 후 경로를 새로 열어야 한다. 링크 전환 전후에 파일을 하나씩 열면 서로 다른 버전을 섞어 읽을 수 있다. 함께 바뀌어야 하는 설정은 단일 파일로 전달하거나, 여러 파일을 읽는 동안 `..data` 대상이 바뀌면 다시 읽는다.

## 실무 관점
- **변경 후 롤아웃 강제**: 환경변수로 주입한 설정은 재시작 전까지 반영되지 않는다는 점을 놓쳐 "설정을 바꿨는데 왜 안 먹히지" 하는 문제가 잦다. Helm/Kustomize에서 ConfigMap 내용의 해시를 Pod 템플릿의 annotation에 넣어(`checksum/config`) 내용이 바뀌면 Pod 스펙 자체가 바뀐 것으로 인식시켜 자동 롤아웃을 트리거하는 패턴을 쓴다.
- **불변 ConfigMap + 버전 네이밍 패턴**: `app-config-<content-hash>` 형태로 이름을 짓고 Deployment가 항상 최신 이름을 참조하도록 하면, 설정 변경이 곧 새 리소스 생성이 되어 변경 이력이 명확히 남고 롤백도 이전 이름으로 되돌리면 된다. Kustomize 5.8.1의 `configMapGenerator`는 내용 해시가 붙은 이름을 만들고 Deployment의 `configMapRef` 같은 표준 참조를 함께 바꾼다. 커스텀 리소스가 별도 필드로 참조하면 `nameReference`를 구성하거나 렌더링 결과에서 참조를 검증한다. `disableNameSuffixHash: true`에서는 데이터만 바뀌어 Pod 템플릿이 이전과 같을 수 있으므로 자동 롤아웃이 필요하면 템플릿도 갱신한다.
- **RBAC 최소 권한**: 네임스페이스 전체에 대한 `get secrets` 권한을 광범위하게 부여하면, 특정 앱만 필요로 하는 시크릿을 다른 서비스 계정도 읽을 수 있게 된다. Role/RoleBinding을 리소스 이름 단위로 좁히거나, 애초에 Secret 오브젝트 자체를 최소화하고 [[시크릿 관리]]에서 다루는 외부 저장소를 쓰는 방향으로 가는 것이 최근 흐름이다.
- **Secret이 로그/디스크에 남는 경로**: 환경변수는 `docker inspect`, 코어 덤프, 예외 스택 트레이스로 노출될 수 있고, Linux의 Secret 볼륨은 tmpfs를 사용하지만 Windows나 swap·덤프·애플리케이션 복사까지 디스크 무기록을 보장하지 않는다. 민감도가 높을수록 볼륨 마운트를 선호하는 이유 중 하나다.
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
A. 아니다. kubelet이 파일 내용을 갱신해도 그것은 파일 시스템 레벨의 변화일 뿐이고, 애플리케이션 프로세스가 그 파일을 다시 읽지 않으면 메모리에 캐싱된 옛 값을 계속 쓴다. Kubernetes v1.37.2의 기본 ConfigMap·Secret 볼륨은 새 디렉터리에 데이터를 준비하고 `..data` 심볼릭 링크를 교체한다. 기존 파일 디스크립터를 계속 읽으면 이전 내용이 남을 수 있으므로 갱신을 감지한 뒤 경로를 다시 열어 읽는다. Linux에서 직접 감시한다면 마운트 디렉터리의 `..data` 링크 교체를 감지할 수 있는지 확인한다. 파일을 읽은 뒤 실제 연결 풀이나 TLS 설정이 갱신되는지도 따로 검증한다.

### Q. 왜 Secret을 환경변수로 주입하는 것이 "가장 쉬운데 가장 위험한 방식"이라고 하는가, 구체적으로 어떤 공격 경로가 있는가?
A. 애플리케이션 내부 코드와 기본적으로 환경을 상속한 자식 프로세스가 값을 읽을 수 있다. 다른 프로세스의 /proc/<pid>/environ 접근은 UID·ptrace·namespace 권한에 달려 있다. 원격 코드 실행이나 환경을 노출하는 디버그 엔드포인트는 유출 경로지만 SSRF만으로 파일 읽기가 자동 성립하지는 않는다. 파일 마운트도 해당 UID의 코드 실행으로 읽힐 수 있으므로 접근 권한·덤프·로그 노출을 함께 통제한다.

### Q. EncryptionConfiguration을 적용해 등록한 이후, 이미 etcd에 저장되어 있던 기존 Secret들은 자동으로 암호화되는가?
A. 자체 운영 클러스터에서 첫 번째 provider가 이후 쓰기에 사용된다. 이전에 저장한 Secret을 변환하려면 기존 데이터를 읽을 provider를 유지한 상태에서 공식 마이그레이션 절차에 따라 다시 쓴다. 적용 여부는 설정 파일의 존재와 기존 데이터의 암호화 여부를 각각 확인한다.

고가용성 제어 플레인에서 키를 바꿀 때는 모든 API 서버가 새 키로도 읽을 수 있게 한 뒤 새 쓰기를 전환한다. 기존 데이터 재암호화가 끝나기 전에 이전 복호화 키나 `identity` 읽기 경로를 제거하면 기존 Secret을 읽지 못할 수 있다. 과거 etcd 백업은 별도 보관·복구 경로이므로 백업을 복구하는 데 필요한 키의 수명도 함께 관리한다.

### Q. 여러 네임스페이스에 동일한 Secret을 복제해서 쓰는 것과, 클러스터 범위(cluster-scoped)로 공유 가능한 방식의 차이는 무엇인가?
A. Kubernetes의 Secret/ConfigMap은 설계상 네임스페이스 스코프 리소스라 다른 네임스페이스 객체를 Pod의 secretKeyRef/volume으로 직접 참조할 수 없다. API 클라이언트는 권한을 받으면 다른 네임스페이스를 조회할 수 있다. 복제 방식(Reflector, Kyverno generate policy 등)을 쓰면 네임스페이스별 격리(다른 팀이 실수로 접근하기 어려움)는 유지하면서 값만 동기화할 수 있지만, 복제본 수만큼 갱신 지연과 정합성 관리 비용이 생긴다. 반대로 External Secrets Operator처럼 외부 저장소를 단일 진실 공급원(source of truth)으로 두고 각 네임스페이스가 필요한 시점에 동기화받는 구조가 관리 비용과 감사 추적 측면에서 더 널리 쓰인다.

## 관련 개념
- [[시크릿 관리]]
- [[Kubernetes 핵심 오브젝트]]
- [[리소스 Requests와 Limits]]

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
