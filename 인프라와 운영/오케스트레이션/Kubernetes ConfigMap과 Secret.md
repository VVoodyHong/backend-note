---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "configmap", "secret", "configuration", "secrets-management"]
updated: 2026-12-20
---

# Kubernetes ConfigMap과 Secret

## 핵심 정의
Kubernetes는 이미지 하나를 여러 환경에서 실행할 수 있도록 애플리케이션 설정을 API 오브젝트로 관리한다. ConfigMap에는 포트 번호나 기능 플래그처럼 일반 설정을, Secret에는 비밀번호·토큰·인증서 개인키처럼 민감한 값을 둔다. Pod는 아래 흐름처럼 이 값을 환경 변수나 볼륨으로 읽을 수 있다.

ConfigMap은 `data`와 `binaryData`를 제공한다. Secret은 `data`와 쓰기 편의를 위한 `stringData`를 사용하며 유형에 따라 필드가 검증된다. Secret의 `data`는 JSON에서 base64로 표현되고 `stringData`에는 입력값을 평문으로 적는다.

두 오브젝트의 데이터 한도는 각각 1MiB다. [[#Q. 같은 키를 두 입력 필드에 쓰면 어느 쪽 값이 남는가?|같은 키를 두 필드에 썼을 때의 처리]]는 서로 다르다.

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

kubelet이 일반 볼륨을 갱신한 직후에 같은 컨테이너에서 값을 읽어 보자.

| 읽는 경로 | 읽은 값 | `DEBUG`가 보이는 시점 |
|---|---|---|
| 환경변수 | `INFO` | 새 컨테이너가 변경된 값을 주입받을 때 |
| 일반 볼륨의 파일을 다시 엶 | `DEBUG` | 지금 |
| 일반 볼륨에서 [[#열어 둔 설정 파일과 다시 연 파일의 값\|열어 둔 파일을 계속 읽음]] | `INFO` | 파일을 닫고 같은 경로를 다시 열 때 |
| `subPath`로 마운트한 단일 파일 | `INFO` | 새 Pod에서 다시 마운트할 때 |

이번에는 **설정을 버전별로 고정**한다. 아래 `orders-settings-v1`은 `immutable: true`여서 데이터를 바꿀 수 없다. 설정을 바꾸려면 새 이름으로 만들고 Pod 템플릿의 참조를 옮긴다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-settings-v1
immutable: true
data:
  application.yml: |
    logging:
      level:
        root: INFO
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  password: "example-only"  # 형식 설명용 가상 값
```

다음은 Deployment의 `spec.template.spec`에 넣을 조각이다. 앞에서 만든 두 오브젝트는 Pod와 같은 네임스페이스에 있다. 앱이 `/etc/app/config/application.yml`과 환경변수 `DB_PASSWORD`를 읽는다고 가정한다.

```yaml
containers:
  - name: orders
    image: registry.example.com/orders:v1
    volumeMounts:
      - name: config
        mountPath: /etc/app/config
        readOnly: true
    env:
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: password
volumes:
  - name: config
    configMap:
      name: orders-settings-v1
```

`config`는 이 Pod 안에서 마운트와 볼륨을 잇는 이름이다. 파일 이름은 ConfigMap의 키 `application.yml`에서 온다. 참조한 이름이나 필수 키가 틀리면 먼저 Pod 이벤트를 확인한다.

### 열어 둔 설정 파일과 다시 연 파일의 값

이번에는 수정 가능한 ConfigMap을 쓴다. Kubernetes v1.38.0의 볼륨 갱신은 새 디렉터리에 파일을 쓴 뒤 `..data` 심볼릭 링크를 교체한다. 로컬에서 같은 버전의 `AtomicWriter`를 실행했다. 아래 `rev-1`과 `rev-2`는 실제로 생성된 타임스탬프 디렉터리 두 개를 줄여 쓴 이름이다.

```text
교체 전  ..data → rev-1
  application.yml  INFO
  features.yml     OFF

교체 후  ..data → rev-2
  application.yml  DEBUG
  features.yml     ON
```

**두 파일을 읽는 사이에 링크가 바뀌면 어떤 조합이 나올까?** 교체 전에 `application.yml`을 열어 두고, 교체 후에야 내용을 읽었다. `features.yml`은 교체 후에 처음 열었다.

| 교체 후 읽은 값 | 로그 | 기능 |
|---|---|---|
| 먼저 열어 둔 파일과 새로 연 파일 | `INFO` | `ON` |
| 두 경로를 모두 다시 열었을 때 | `DEBUG` | `ON` |

링크는 한 번에 바뀌어도 이미 열어 둔 파일은 이전 내용을 가리킨다. [[파일 시스템 기초#Q. 로그를 `rename`하면 열린 파일도 바뀔까?|기존 파일을 읽는 쪽과 경로를 다시 찾은 쪽의 차이]]와 같은 원리다. 함께 해석할 설정은 한 파일로 제공하거나 두 파일의 리비전이 일치하는지 확인한다. 앱이 시작 시점의 값을 메모리에 저장했다면 새 파일을 다시 읽는 과정도 필요하다.

### 환경변수 키가 없을 때와 값이 비어 있을 때

환경변수는 `envFrom`으로 ConfigMap의 `data` 전체를 가져오거나 `env[].valueFrom`으로 한 키만 지정할 수 있다. 이번에는 앞의 `orders-settings-v1`과 별도로 `orders-settings`라는 ConfigMap을 쓴다. 아래는 컨테이너의 `env` 목록이다.

```yaml
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: orders-settings
        key: LOG_LEVEL
        optional: true
  - name: SUMMARY
    value: "$(LOG_LEVEL)/orders"
```

이미지나 다른 항목에 같은 환경변수가 없는 상태에서 Kubernetes v1.38.0 kubelet의 환경변수 생성 함수를 실행했다. `optional: true`인 경우다.

| `LOG_LEVEL` 입력 | `SUMMARY` 값 |
|---|---|
| 키 없음 | `$(LOG_LEVEL)/orders` |
| 빈 문자열 | `/orders` |
| `INFO` | `INFO/orders` |

**키가 없으면 환경변수가 빠지고 참조 문구가 그대로 남았다.** 키의 값이 빈 문자열이면 환경변수가 생겼고 참조한 자리가 비었다. 필수 참조인 `optional: false`(기본값)에서 키가 없으면 컨테이너 설정을 만드는 단계에서 실패했다. `binaryData`에만 키가 있어도 `configMapKeyRef`는 `data`에서 찾으므로 같은 결과가 나왔다.

**키가 있는데도 참조 문구가 남는다면 선언 순서를 본다.** `LOG_LEVEL`이 `INFO`여도 `SUMMARY`를 먼저 선언하면 그 시점에는 참조할 값이 없다. 뒤에서 `LOG_LEVEL`이 정해져도 `SUMMARY`는 다시 계산되지 않는다.

`envFrom`으로 먼저 `LOG_LEVEL=INFO`를 주입하고 `env`에서 `DEBUG`로 덮어썼다. 최종 `LOG_LEVEL`은 두 경우 모두 `DEBUG`지만 `SUMMARY`는 다른 시점의 값을 담았다.

| `env`의 첫 항목 | `SUMMARY` |
|---|---|
| `LOG_LEVEL` | `DEBUG/orders` |
| `SUMMARY` | `INFO/orders` |

선택 참조에서 키가 빠지면 `envFrom`의 `INFO`가 남고, 빈 문자열이면 그 값으로 덮어쓴다.

### Secret의 실제 보안 수준
Secret의 `data`가 API 응답에서 Base64 문자열로 보이더라도 이 값만으로 저장 시 암호화(encryption at rest) 여부는 알 수 없다. 업스트림 Kubernetes는 기본 설정에서 Secret을 암호화하지 않고 etcd에 저장한다. 자체 운영 클러스터에서는 API 서버가 **Secret을 쓸 때 적용하는 첫 번째 프로바이더**를 확인한다.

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

봉투 암호화(envelope encryption)는 데이터를 암호화하는 키와 그 키를 보호하는 상위 키를 나눈다. Kubernetes v1.38의 KMS v2에서는 API 서버가 비밀값(seed)으로부터 쓰기마다 새 데이터 암호화 키(Data Encryption Key, DEK)를 만든다. 원격 키 관리 서비스(Key Management Service, KMS)는 상위 키(Key Encryption Key, KEK)를 관리하고 seed를 보호한다.

관리형 서비스의 기본값은 다를 수 있다. Amazon EKS는 Kubernetes v1.28 이상에서 Kubernetes API 데이터 전체에 봉투 암호화를 기본 적용하고 기존 데이터도 마이그레이션한다. 자체 운영 클러스터에서 [[#Q. EncryptionConfiguration을 적용하면 기존 Secret도 암호화될까?|설정 변경 전에 저장한 데이터]]는 별도로 확인한다.

#### 저장된 값을 읽을 때마다 KMS를 호출할까?

Kubernetes v1.38.0의 KMS v2 저장소 테스트에서 **같은 암호문을 10번** 읽었다. 이미 복호화에 필요한 정보를 캐시에 올린 뒤 모의 시계를 2분 진행했다. 캐시 만료 시간은 테스트에서만 바꿨다.

| 읽기 시작 시점 | 플러그인 | 복호화 요청 | 읽기 성공 |
|---|---|---:|---:|
| 캐시 유효 | 장애 | 0회 | 10회 |
| 캐시 만료 | 장애 | 10회 | 0회 |
| 캐시 만료 | 정상 | 1회 | 10회 |

마지막 행에서는 첫 요청으로 캐시를 채웠다. 표의 복호화 요청은 API 서버의 저장소 코드가 KMS 플러그인을 부른 횟수다. **기존 값이 읽힌다는 관찰만으로는 플러그인 상태를 판단할 수 없다.** 캐시 없이도 읽을 수 있는지와 키 관리 서비스가 정상인지 따로 확인한다.

## 실무 관점

### 설정값을 바꾸면 Deployment의 Pod 템플릿도 바뀔까?

환경변수는 컨테이너를 시작할 때 주입된다. **설정을 바꾸면 새 Pod를 만들 이유도 생길까?** 빈 디렉터리에서 kubectl v1.38.0으로 Deployment 파일을 만든다. `--dry-run=client`를 사용하므로 클러스터에 생성하지 않는다.

```bash
kubectl create deployment orders \
  --image=registry.example.com/orders:v1 \
  --dry-run=client -o yaml > deployment.yaml
```

`deployment.yaml`의 `spec.template.spec.containers`에서 `name: orders`와 같은 깊이에 [[#환경변수 키가 없을 때와 값이 비어 있을 때|앞의 env 목록]]을 넣는다. 같은 디렉터리에 아래 내용을 `kustomization.yaml`로 저장한다.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
configMapGenerator:
  - name: orders-settings
    literals:
      - LOG_LEVEL=INFO
```

kubectl v1.38.0에 포함된 Kustomize v5.8.3으로 `kubectl kustomize .`를 두 번 실행했다. `INFO`를 `DEBUG`로 바꾸고 다시 실행해 출력의 ConfigMap 이름과 Deployment의 `configMapKeyRef.name`을 비교했다. 두 번째 행에서는 `kustomization.yaml`의 최상위 `generatorOptions` 아래에 `disableNameSuffixHash: true`를 지정했다.

| 이름 생성 설정 | INFO로 두 번 빌드 | DEBUG로 바꾼 빌드 |
|---|---|---|
| 기본값 | 같은 이름·같은 참조 | 이름과 참조가 함께 바뀜 |
| 해시 접미사 비활성 | 같은 이름·같은 참조 | 이름과 참조가 그대로임 |

기본 설정에서는 ConfigMap 이름 끝이 `b8tmtmkcf9`에서 `fhk8t6h5tc`로 바뀌었다. 새 매니페스트를 적용하면 Pod 템플릿의 참조가 달라져 롤아웃이 시작된다. 접미사를 끄면 ConfigMap 내용만 바뀌므로 환경변수를 다시 주입하려면 별도 롤아웃이 필요하다. 템플릿에 설정 체크섬을 넣어 변경을 감지할 수도 있다.

이 예제의 `LOG_LEVEL`은 선택 참조다. 이전 ConfigMap을 지운 뒤 참조만 되돌려도 환경변수 구성은 성공할 수 있다. [[배포 전략 Blue-Green Canary Rolling#롤백 단위와 카나리 중단 기준|롤백 후 새 Pod가 받은 로그 수준]]을 확인한다.

`envFrom.configMapRef.name`으로 참조해도 두 이름은 같은 방식으로 바뀌었다. 커스텀 리소스의 별도 필드가 ConfigMap 이름을 가진다면 `nameReference`를 구성하거나 생성된 매니페스트의 이름을 대조한다.

### Secret의 접근 범위와 복사본 확인

- Secret을 읽어야 하는 서비스 계정의 네임스페이스·동사·리소스 이름을 기준으로 Role과 RoleBinding을 좁힌다. 앱의 신원으로 외부 저장소에서 읽는 방식은 [[시크릿 관리]]에서 비교한다.
- Linux의 Secret 볼륨은 tmpfs를 사용하지만 앱이 남긴 파일·덤프·로그, Windows의 저장 경로까지 같은 보장을 제공하지는 않는다. 환경변수로 전달하면 프로세스·컨테이너 진단 정보에 값이 포함되는지도 점검한다.
- 큰 파일을 넘길 때는 ConfigMap과 Secret의 데이터 한도를 확인한다. Kubernetes v1.38.0에서 ConfigMap의 `data`와 `binaryData` 값의 합, Secret의 `data` 값의 합이 각각 1,048,576바이트이면 크기 검사를 통과했고 1바이트 더 넣으면 거절됐다.

### Pod 서비스 계정 토큰의 수명

Kubernetes v1.38의 일반 Pod API 자격 증명은 `TokenRequest`로 발급받아 projected volume에 마운트하는 서비스 계정 토큰이다. 외부 서비스용 토큰은 별도의 `audience`를 지정한다. 그 값이 API 서버의 audience와 겹치지 않으면 Kubernetes API 자격증명으로 쓸 수 없다. 검증 서비스도 자신이 받아들일 audience를 지정한다.

Pod에 바인딩한 토큰을 `TokenReview`로 확인하면 API 서버가 Pod의 존재와 UID를 검사한다. Pod를 삭제하고 같은 이름으로 다시 만들어도 기존 토큰은 유효해지지 않는다. 객체가 finalizer 때문에 남아 있으면 `deletionTimestamp` 기준 약 60초의 유예가 적용된다. OIDC 키로 오프라인 JWT 검증만 하는 서비스에는 Pod 삭제 상태가 전달되지 않으므로 만료 전까지 토큰을 받아들일 수 있다.

## 심화 Q&A

### Q. Secret의 `get` 권한만 막으면 값이 보호될까?
해당 Secret을 참조하는 Pod를 만들 수 있다면 Pod에 값이 전달될 수 있다. `list`·`watch`도 Secret 내용을 반환할 수 있으므로 메타데이터 조회 정도의 약한 권한으로 취급하지 않는다.

워크로드 생성·수정 권한, Secret 마운트 허용 정책, 네임스페이스 경계를 함께 검토한다. 외부 Secret 저장소를 쓰더라도 어떤 워크로드 신원에 어떤 경로를 허용하는지가 핵심이며, Kubernetes Secret으로 동기화한다면 그 복제본의 권한도 계속 관리해야 한다. 저장 암호화는 etcd 유출 경계를 보호하지만 정상 API 권한이나 허가된 Pod의 읽기를 차단하지 않는다.

### Q. 같은 키를 두 입력 필드에 쓰면 어느 쪽 값이 남는가?
ConfigMap은 두 필드에 같은 키를 쓰면 거부하고, Opaque Secret은 `stringData` 값을 남긴다. Kubernetes v1.38.0의 API 변환과 검증 함수에 두 오브젝트를 넘겼다. 모두 `data`에 키 `mode`와 값 `INFO`를 두고, 다른 필드에 같은 키로 `DEBUG`를 넣었다.

| 오브젝트 | `DEBUG`를 준 필드 | 결과 |
|---|---|---|
| ConfigMap | `binaryData` | 중복 오류 |
| Opaque Secret | `stringData` | `data`에 `DEBUG` 바이트 저장 |

### Q. 불변 ConfigMap을 새로 만들면 기존 Pod도 바뀌는가?
새 이름으로 만든 것만으로는 기존 Pod의 참조가 바뀌지 않는다. Deployment에서 `orders-settings-v1`을 참조하던 템플릿을 `orders-settings-v2`로 바꿔 새 Pod를 띄운다. 같은 오브젝트에서 `immutable`을 다시 끌 수 없고, 삭제 뒤 같은 이름으로 만들어도 사용 중인 Pod의 볼륨이 새 오브젝트를 따라간다고 가정할 수 없다.

### Q. 앱이 시작할 때만 Secret 파일을 읽으면 교체한 값도 반영될까?
시작할 때 읽은 값만 보관하면 이전 자격 증명을 쓴다. 실행 중 교체하려면 파일을 다시 열어 새 값으로 클라이언트나 연결 풀을 갱신한다. Linux 파일 감시기가 [[#열어 둔 설정 파일과 다시 연 파일의 값|..data 링크 교체]]를 감지하는지, [[시크릿 관리#캐시 갱신과 새 연결 생성을 따로 확인한다|새 값으로 연결을 열 수 있는지]] 확인한다.

### Q. 환경변수로 전달한 Secret은 어디까지 보이는가?
해당 컨테이너의 앱과 환경을 상속한 자식 프로세스가 읽을 수 있다. 진단 출력에 환경변수 전체를 남기지 않고, 같은 Pod에서도 값이 필요한 컨테이너에만 주입한다. 파일로 전달할 때는 마운트 대상과 파일 권한, 앱이 남긴 복사본을 확인한다.

### Q. EncryptionConfiguration을 적용하면 기존 Secret도 암호화될까?
자체 운영 클러스터에서 설정만 적용하면 **기존 Secret은 그대로 남는다.** 새로 쓰는 데이터부터 첫 번째 프로바이더가 처리한다. 이미 저장한 값을 변환하려면 기존 데이터를 읽을 프로바이더를 유지한 상태에서 공식 마이그레이션 절차에 따라 다시 쓴다.

고가용성 제어 플레인에서 키를 바꿀 때는 모든 API 서버가 새 키로도 읽을 수 있게 한 뒤 새 쓰기를 전환한다. 기존 데이터 재암호화가 끝나기 전에 이전 복호화 키나 `identity` 읽기 경로를 제거하면 기존 Secret을 읽지 못할 수 있다. 과거 etcd 백업은 별도 보관·복구 경로이므로 백업을 복구하는 데 필요한 키의 수명도 함께 관리한다.

### Q. 여러 네임스페이스의 Pod가 하나의 Secret을 참조할 수 있을까?
Pod의 `secretKeyRef`나 볼륨은 같은 네임스페이스의 Secret을 참조한다. ConfigMap 참조도 같은 범위를 쓴다. API 클라이언트가 명시적으로 권한을 받아 다른 네임스페이스의 오브젝트를 조회하는 경로는 따로 판단한다.

Reflector나 Kyverno의 생성 정책으로 값을 복제하면 각 Pod는 자기 네임스페이스의 오브젝트를 읽는다. 복제본마다 언제 갱신됐는지 확인해야 한다. External Secrets Operator를 쓰는 구성은 값을 외부 저장소에서 관리하고 각 네임스페이스의 Secret으로 동기화한다. 이때도 외부 변경과 Pod가 실제로 새 값을 읽는 시점은 각각 확인한다.

## 관련 개념
- [시크릿 관리](../IaC와%20배포/시크릿%20관리.md)
- [Kubernetes 핵심 오브젝트](Kubernetes%20핵심%20오브젝트.md)
- [외부 설정과 ConfigurationProperties](../../Spring/설정과%20확장/외부%20설정과%20ConfigurationProperties.md) — 같은 설정을 파일과 실행 인자로 전달했을 때 앱이 최종적으로 어느 값을 읽는지 비교한다.

## 참고 자료

### 환경변수와 마운트 파일 갱신

- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) — v1 API·1MiB·subPath·immutable·tmpfs.
- [Kubernetes ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) — data/binaryData·크기·동기화.
- [v1.38.0 kubelet 환경변수](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/kubelet_pods.go#L836-L990) · [환경변수 간 참조](https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/) — `envFrom`과 `env` 순서, ConfigMap이나 키가 없을 때의 처리와 치환.
- [v1.38.0 Secret 변환](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/v1/conversion.go#L229-L245) · [리소스 검증](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/validation/validation.go#L8634-L8766) — 중복 키 및 바이트 수 검사.
- [Kubernetes v1.38.0 AtomicWriter](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/volume/util/atomic_writer.go#L39-L60) — 기본 볼륨의 타임스탬프 디렉터리, `..data` 링크 교체와 변경 감시.

### 저장 암호화와 접근 권한

- [Kubernetes Encrypt data](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) — Kubernetes v1.38의 프로바이더 순서·기존 데이터 다시 쓰기·고가용성 API 서버의 키 교체.
- [Kubernetes KMS 프로바이더](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/) · [v1.38.0의 키 생성](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/kmsv2/envelope.go#L365-L405) — KMS v2에서 쓰기마다 사용하는 데이터 키와 원격 KMS로 보호한 seed의 역할.
- [v1.38.0의 캐시 조회](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/kmsv2/envelope.go#L191-L239) · [반복 읽기 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/kmsv2/envelope_test.go#L143-L237) — 플러그인 요청 조건과 캐시 만료 전후의 성공·실패 횟수.
- [Amazon EKS 기본 봉투 암호화](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html) — EKS Kubernetes v1.28 이상의 기본 암호화·기존 데이터의 관리형 마이그레이션.
- [Kubernetes Secrets good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/) — v1 Secret API의 get/list/watch·Secret 참조 Pod 생성 권한·네임스페이스 경계.
- [Kubernetes Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) — v1.38의 `TokenRequest`, audience와 `TokenReview`·오프라인 검증의 차이.
- [Kubernetes 서비스 계정 관리](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/#bound-service-account-tokens) — 바인딩된 객체의 UID와 삭제 시 자격증명 검증.

### Deployment 생성과 이름 변경

- [kubectl create deployment](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_deployment/) — `--dry-run=client`와 `-o yaml`을 조합해 적용 전 설정을 출력하는 방법.
- [Kubernetes Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) — kubectl v1.38.0의 생성 이름 해시, 기본 참조 변경과 해시 비활성화.
- [Kustomize name reference transformer](https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/examples/transformerconfigs/README.md#name-reference-transformer) — Kustomize 5.8.3 `nameReference`와 커스텀 필드 경로.
