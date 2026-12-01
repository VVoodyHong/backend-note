---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "container-orchestration", "deployment", "statefulset", "devops"]
aliases: ["쿠버네티스 오브젝트"]
updated: 2026-12-01
---

# Kubernetes 핵심 오브젝트

## 핵심 정의
Kubernetes 오브젝트(Object)는 클러스터가 관리하는 대상을 API에 기록한 것이다. Deployment의 `spec`에 복제본 두 개를 지정하면 컨트롤러(controller)가 현재 상태를 조회해 부족한 복제본을 보충한다. 이 반복 조정을 조정 루프(reconciliation loop)라고 한다.

오브젝트는 `apiVersion`, `kind`, `metadata`로 종류와 이름 등을 표현한다. 원하는 상태는 일반적으로 `spec`에 두고, ConfigMap·Secret처럼 데이터를 담는 유형은 `data` 같은 필드를 사용한다.

## 동작 원리 / 구조

### Deployment로 만든 Pod를 연결하는 오브젝트

```mermaid
flowchart TD
    accTitle: Deployment의 Pod 소유 관계와 Service의 선택 기준
    accDescr: Deployment와 ReplicaSet이 Pod 개수를 유지한다. Service는 소유자와 별개로 라벨이 맞는 Pod를 선택하고 Pod는 설정을 참조한다.
    Deploy[Deployment] -->|관리| RS[ReplicaSet]
    RS -->|개수 유지| Pod["Pod<br/>라벨 app=api"]
    Svc["Service<br/>셀렉터 app=api"] -.선택 기준.-> Pod
    Pod -.설정 참조.-> Config["ConfigMap / Secret"]
```

Deployment와 ReplicaSet이 Pod의 수명주기를 관리한다. EndpointSlice 컨트롤러는 Service의 셀렉터로 대상 Pod를 찾아 접속 주소·포트·준비 상태를 기록한다. Pod 설정은 ConfigMap이나 Secret을 참조할 수 있다.

- **Pod**: 하나 이상의 컨테이너가 네트워크 네임스페이스(IP)를 공유하고 명시적으로 마운트한 볼륨을 공유할 수 있는 최소 배포 단위. 기존 Pod 안에서 종료된 컨테이너는 kubelet이 재시작 정책에 따라 다시 실행할 수 있다. Pod 자체를 삭제했을 때 대체 Pod를 만드는 주체는 ReplicaSet 등 상위 컨트롤러다.
- **ReplicaSet**: 지정된 수의 동일한 Pod 복제본을 유지. 보통 Deployment가 내부적으로 생성/관리하며 직접 다루는 일은 드물다.
- **Deployment**: ReplicaSet을 소유하며 롤링 업데이트(rolling update), 롤백(rollback), 리비전 히스토리를 관리한다. Pod는 상호 교체 가능(interchangeable)하다고 가정하며, 재생성 시 Pod 이름은 바뀌며 볼륨 지속성은 PVC 등 명시한 저장 설정에 달린다. 무상태(stateless) 애플리케이션에 적합.
- **StatefulSet**: 각 Pod에 `<name>-N` 형태의 안정적인 식별자를 부여한다. `volumeClaimTemplates`를 선언하면 복제본별 PVC가 생겨 해당 Pod가 재생성돼도 같은 저장소를 연결할 수 있다. 기본 `OrderedReady`는 생성·스케일다운 순서를 조정하지만 StatefulSet 객체 자체를 삭제할 때 Pod 종료 순서까지 보장하지 않는다. PVC의 기본 보존 정책은 유지이며 `persistentVolumeClaimRetentionPolicy`의 `whenDeleted`와 `whenScaled`로 바꿀 수 있다.
- **DaemonSet**: 클러스터의 모든(또는 특정 라벨의) eligible node마다 Pod 하나를 유지하도록 조정. 로그 수집기, 노드 모니터링 에이전트, CNI 플러그인 등 노드 단위 인프라 컴포넌트에 사용.
- **Job/CronJob**: Job은 완료할 작업을 정의하고 `completions`, `parallelism`, `backoffLimit`으로 완료 횟수·병렬 처리·실패 재시도를 설정한다. CronJob은 지정한 일정에 따라 `jobTemplate`의 Job을 생성한다. 실패 후 재시도로 같은 업무가 다시 실행될 수 있어 외부 부작용에는 중복 방지가 필요하다.
- **Service**: 라벨 셀렉터(selector)로 묶인 Pod 집합에 안정적인 가상 IP(ClusterIP)와 DNS 이름을 부여. `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName` 타입이 있으며 kube-proxy의 Linux iptables/nftables/IPVS 모드 또는 이를 대체하는 네트워크 구현이 전달을 처리한다. Headless Service는 ClusterIP가 없고 ExternalName은 DNS CNAME이며 selector 없는 Service도 가능하다.
- **ConfigMap/Secret**: 설정값과 민감정보를 컨테이너 이미지와 분리해 환경변수 또는 볼륨 마운트로 주입. Secret은 기본적으로 base64 인코딩일 뿐 암호화가 아니므로, etcd 암호화(encryption at rest)나 외부 Secret 관리 도구(Vault, External Secrets Operator)를 함께 고려해야 한다.

### 컨트롤 루프
컨트롤러는 관찰한 상태와 원하는 상태를 비교하고 차이를 줄이는 작업을 반복한다. `client-go` 기반 컨트롤러에서는 인포머(informer)가 API 서버의 변경을 받아 로컬 캐시를 갱신하고, 워크큐에 들어온 키를 처리하면서 해당 오브젝트의 현재 상태를 다시 확인할 수 있다.

예를 들어 ReplicaSet의 목표를 Pod 2개로 둔다. 관찰한 활성 Pod 수와 서비스 요청을 받을 수 있는 Pod 수는 다를 수 있다.

| 상태 | 활성 수 | 다음 동작 |
|---|---:|---|
| 둘 다 실행 중 | 2 | 현재 구성 유지 |
| 하나 삭제됨 | 1 | 대체 Pod 생성 |
| 대체 Pod 준비 중 | 2 | 목표 수에 도달. 요청을 받을 준비는 별도 확인 |

### 처음 본 Pod와 새로 생긴 Pod는 어떻게 구분하는가?

컨트롤러가 처음 연결했을 때 이미 존재하는 Pod도 초기 목록에 필요하다. 일반 LIST/WATCH 방식은 목록 응답 전체의 `metadata.resourceVersion`을 다음 WATCH에 넘긴다. 과거 변경 이력이 사라져 `410 Gone`이 오면 목록부터 다시 읽어 로컬 상태를 맞춘다.

Kubernetes 1.37.2에서 기본 활성화된 베타 기능인 WatchList는 **기존 상태도 이벤트로** 보낸다. 초기 이벤트를 요청하는 WATCH에서 합성 `ADDED`는 이미 존재한 Pod를 뜻할 수 있다. 초기 상태의 끝을 알리는 북마크 뒤부터 이어지는 변경을 처리한다.

```text
초기   ADDED p1 → ADDED p2
경계   BOOKMARK(초기 상태 끝)
이후   ADDED p3
```

클라이언트는 요청에 `watch=true`, `sendInitialEvents=true`, `resourceVersionMatch=NotOlderThan`, `allowWatchBookmarks=true`를 지정한다. 초기 상태의 끝은 `k8s.io/initial-events-end` 표시로 식별한다. 이후 일반 진행 북마크는 주기적으로 도착한다고 가정할 수 없다.

`client-go` v0.37.2의 Reflector 테스트에서는 초기 북마크 전에 스트림을 끊으면 초기 상태를 다시 요청했다. 북마크 뒤 p3(리비전 3)까지 받은 다음 끊으면 리비전 3부터 변경을 구독했다. 서버가 초기 스트리밍을 지원하지 않으면 일반 LIST/WATCH로 되돌아갈 수 있다.

## 실무 관점
- **Deployment vs StatefulSet 선택 기준**: 애플리케이션이 어떤 인스턴스가 요청을 처리해도 무관하면 Deployment, 노드 식별자·순서·전용 스토리지가 필요하면(DB, 메시지 브로커, 분산 캐시 클러스터 등) StatefulSet을 쓴다. StatefulSet을 무상태 서비스에 잘못 적용하면 배포 속도가 느려지고(OrderedReady 기본값 때문에 순차 롤아웃) 불필요한 운영 복잡도만 늘어난다.
- **리소스 요청/제한(requests/limits) 미설정**: `requests`를 지정하지 않으면 스케줄러가 노드 여유 자원을 제대로 판단하지 못해 특정 노드에 Pod가 몰리는 문제가 생긴다. limits만 있으면 admission 기본값이 없는 해당 리소스의 request를 limit 값으로 복사한다. 최종 QoS와 예약량을 생성된 Pod에서 확인한다.
- **liveness/readiness probe 설계 실수**: liveness probe가 너무 민감하면(예: DB 커넥션 실패를 liveness 실패로 처리) 컨테이너가 불필요하게 재시작을 반복하며 장애를 오히려 증폭시킨다. readiness와 liveness의 책임을 분리하는 것이 핵심.
- **롤링 업데이트 파라미터**: `maxSurge`/`maxUnavailable`을 트래픽 특성에 맞게 조정. 카나리(canary) 배포나 블루/그린(blue-green)이 필요하면 Deployment의 기본 롤링 업데이트만으로는 부족하고 Argo Rollouts, Flagger 같은 프로그레시브 딜리버리 도구를 함께 쓴다.
- **ConfigMap/Secret 변경 후 미반영**: ConfigMap 볼륨은 subPath를 제외하면 파일에 변경이 전파될 수 있지만(캐시 지연·앱 재로드 필요), 환경변수로 주입하면 Pod를 재시작해야 반영된다. 이를 놓쳐 "설정을 바꿨는데 반영이 안 된다"는 장애가 흔하다. Checksum 어노테이션을 배포 템플릿에 넣어 강제로 롤아웃을 트리거하는 패턴을 자주 사용한다.
- **PodDisruptionBudget(PDB) 누락**: 노드 드레인(drain)이나 클러스터 업그레이드 시 PDB가 없으면 한 번에 너무 많은 레플리카가 동시에 내려가 서비스 가용성이 떨어질 수 있다.

### Deployment 셀렉터는 배포 버전과 독립적으로 유지한다

Kubernetes v1.37의 `apps/v1` Deployment에서 `.spec.selector`는 Pod 템플릿의 라벨과 일치해야 하며 생성 후에는 바꿀 수 없다. 배포마다 바뀌는 버전 라벨을 셀렉터에 넣으면 다음 버전에서 라벨과 셀렉터를 함께 바꿀 수 없다. 컨트롤러별로 고유한 고정 라벨을 셀렉터에 쓰고, 버전 라벨은 Pod 템플릿에 따로 둔다.

예를 들어 같은 Service가 선택한 Pod 두 개가 모두 실행 중이고, 두 번째 Pod만 readiness 검사에 실패했다고 하자. Kubernetes v1.37.2의 EndpointSlice 컨트롤러가 두 번째 Pod의 주소를 기록하는 방식은 Service 설정에 따라 달라진다.

| 종료 중이 아닌 두 번째 Pod | endpoint의 `ready` | `serving` |
|---|---|---|
| 기본 Service | false | false |
| 준비 전 주소도 게시하는 Service | true | false |

두 번째 행은 `publishNotReadyAddresses`를 켠 경우다. 다른 멤버를 먼저 발견해야 준비를 마칠 수 있는 워크로드에서 쓸 수 있다. 이 경우 endpoint의 `ready`만으로 앱 준비가 끝났다고 판단할 수 없다. 두 행 모두 ReplicaSet이 관찰한 활성 Pod 수는 2개다. 구·신 Deployment를 동시에 운영할 때는 각 컨트롤러의 셀렉터가 겹치지 않게 한다. Service는 두 버전의 요청 대상을 같은 셀렉터로 묶을 수 있다.

### Service는 고정 포트를 각 Pod의 포트로 연결한다

Service가 `port: 80`, `targetPort: http`를 사용하고 두 Pod의 TCP 포트 이름이 모두 `http`라고 하자. 구 Pod는 8080, 신 Pod는 8081에서 듣는다. Kubernetes v1.37 EndpointSlice 컨트롤러는 포트가 다른 두 대상을 별도 슬라이스에 기록한다.

| 클라이언트 접속 주소 | EndpointSlice가 기록한 연결 대상 |
|---|---|
| `api:80` | 구 Pod IP의 8080 |
| `api:80` | 신 Pod IP의 8081 |

같은 Service의 연결 대상을 조사할 때는 슬라이스 이름 하나를 추정해서 조회하지 않는다. 아래는 `api` Service가 `demo` 네임스페이스에 있을 때다. 실제 Service와 같은 네임스페이스에서 라벨로 전체 목록을 조회한다. 종료 중에는 각 endpoint의 상태까지 [[Kubernetes 프로브와 안전한 종료#Pod 삭제와 트래픽 제거]]를 따라 본다.

```bash
kubectl -n demo get endpointslices -l kubernetes.io/service-name=api
```

### 외부 HTTP 라우팅을 맡는 오브젝트와 컨트롤러

Kubernetes v1.37의 `networking.k8s.io/v1` Ingress는 호스트·경로를 Service에 연결하는 규칙을 선언한다. 실제 라우팅에는 해당 `IngressClass`를 처리하는 컨트롤러가 필요하다. Ingress API는 안정 버전으로 유지되며 기능 추가가 동결되어 있다. 신규 구성은 Kubernetes가 권장하는 Gateway API의 `GatewayClass`, `Gateway`, `HTTPRoute`와 이를 구현하는 컨트롤러를 검토한다.

커뮤니티 컨트롤러인 Ingress NGINX(`kubernetes/ingress-nginx`)의 유지보수는 2026년 3월 종료되었다. 기존 배포는 계속 실행될 수 있으나 보안 업데이트는 종료됐다. 교체할 때는 호스트·경로 규칙 외에도 현재 컨트롤러의 어노테이션으로 설정한 리다이렉트·타임아웃·클라이언트 주소 전달을 새 구현에서 확인한다.

### 노드 드레인에서 중단 예산이 소진되는 경우

노드 드레인에서 축출 요청이 거부되면 PodDisruptionBudget의 셀렉터, `currentHealthy`, `desiredHealthy`, `disruptionsAllowed`를 확인한다. 노드 장애나 롤링 업데이트로 이미 일부 Pod를 사용할 수 없다면 그 수는 중단 예산에 포함된다. Deployment의 교체 속도는 자체 `maxUnavailable`과 `maxSurge`로 제어하므로 배포와 노드 작업을 같이 진행할 때 두 상태를 함께 본다.

Kubernetes v1.37의 기본 `IfHealthyBudget` 정책은 예산을 충족하지 못할 때 실행 중이지만 Ready가 아닌 Pod의 축출도 보류한다. 드레인이 복구를 기다리며 멈추는 워크로드에서는 `unhealthyPodEvictionPolicy: AlwaysAllow`로 미준비 Pod의 축출을 허용할 수 있다. 정상 Pod의 축출은 여전히 예산을 따르며 상태 복구에 해당 미준비 Pod가 필요한지도 먼저 확인한다.

### StatefulSet 삭제와 롤백의 운영 경계

종료 순서가 필요한 StatefulSet은 객체를 바로 삭제하는 것과 `replicas: 0`으로 스케일다운한 뒤 삭제하는 것을 구분한다. 공식 문서는 순차 종료가 필요할 때 먼저 0으로 축소하는 절차를 안내한다. 다만 PVC 유지 정책의 `whenScaled: Delete`를 설정했다면 이 축소 자체가 PVC 정리를 유발할 수 있으므로, 애플리케이션의 데이터 보존·백업 정책도 함께 확인한다.

`OrderedReady`와 `RollingUpdate`에서 잘못된 이미지·설정으로 새 Pod가 끝내 Ready가 되지 않으면 rollout이 멈춘다. Kubernetes v1.37 문서는 이 상태에서 **Pod template을 이전 값으로 되돌리는 것만으로는 복구되지 않는 알려진 문제**를 명시한다. 템플릿을 복원한 다음 잘못된 설정으로 생성된 Pod를 삭제해야 복원된 템플릿으로 다시 생성한다. 이를 일반 Pod 강제 삭제의 근거로 확대하지 말고, 정상 종료·스토리지 소유권은 [[Kubernetes 프로브와 안전한 종료]]의 경계를 함께 적용한다.

### PVC 접근 모드는 애플리케이션의 단일 작성자 보장과 다르다

`ReadWriteOnce`(RWO)는 한 노드에서 읽기·쓰기 마운트할 수 있다는 뜻이다. 같은 노드의 여러 Pod가 같은 볼륨에 접근할 수 있으므로, RWO라는 이유만으로 작성자가 하나라고 가정하지 않는다. 롤링 배포 중 구·신 Pod가 같은 PVC를 쓰면 애플리케이션이 동시 접근을 지원하는지 별도로 확인한다.

단일 Pod 접근이 필요하면 `ReadWriteOncePod`(RWOP)를 검토한다. 이 기능은 Kubernetes v1.29부터 stable이며 CSI 볼륨과 지원 드라이버·sidecar 조합이 필요하다. 일반 access mode는 바인딩·마운트 조건이고, `ReadOnlyMany`를 적었다는 사실만으로 마운트된 파일시스템의 쓰기 방지가 강제되는 것도 아니다. 실제 마운트의 readOnly 설정·스토리지 권한과 장애 시 소유권 이전을 함께 검증한다.

여러 가용 영역에 노드가 있고 볼륨이 특정 영역에 묶인다면, 동적 프로비저닝을 지원하는 StorageClass의 `WaitForFirstConsumer`로 첫 Pod의 배치 조건을 확인한 뒤 볼륨을 만들 수 있다. Pod에 `spec.nodeName`을 직접 쓰면 스케줄러를 우회해 PVC가 `Pending`에 머물 수 있다. 노드에 제약을 둘 때는 스케줄러가 평가하는 `nodeSelector`나 노드 어피니티를 사용한다. 이미 바인딩된 볼륨의 가용 영역은 이후 Pod를 옮겨도 그대로다.

### CronJob의 일정은 업무 실행을 한 번으로 확정하지 않는다

CronJob은 예정 시각에 Job을 생성하는 컨트롤러다. 일정 처리는 근사적이어서 같은 시각에 Job이 두 개 생기거나 생성이 누락될 수 있고, Job 내부의 재시도도 별도로 존재한다. 정산·일별 알림처럼 중복이 문제가 되는 작업은 업무 날짜·테넌트·작업 종류 등으로 실행 키를 정하고 [[멱등성 키 설계]]의 중복 제거·결과 기록을 적용한다.

`concurrencyPolicy: Forbid`는 같은 CronJob이 만든 Job의 동시 실행을 제한한다. 다른 CronJob이나 수동 실행까지 막는 전역 잠금으로 해석하지 않는다. 이전 Job이 끝나지 않았으면 새 일정이 건너뛰어질 수 있으므로, 모든 예정 회차가 빠짐없이 실행된다는 보장으로도 사용할 수 없다. 지연 시작 허용 범위인 `startingDeadlineSeconds`, `.spec.timeZone`, 누락 회차의 보충 절차를 업무 요건에 맞게 정한다. `suspend: true`는 이미 실행 중인 Job을 중단하지 않으며, 해제 시에는 누락 일정이 실행될 수 있어 catch-up 정책도 확인한다.

## 심화 Q&A

### Q. Deployment가 파드를 교체할 때 ReplicaSet은 왜 삭제하지 않고 남겨두는가?
A. 이전 ReplicaSet에 Pod 템플릿이 남아 있어야 해당 리비전으로 롤백할 수 있다. `kubectl rollout undo`는 선택한 ReplicaSet의 템플릿으로 Deployment의 `.spec.template`을 바꾼다. 현재 `.spec.replicas`와 배포 전략은 그대로 적용된다. 일시 중지한 Deployment는 재개한 뒤 롤백할 수 있다. 이전 ReplicaSet 정리는 롤아웃이 완료된 뒤 시작하므로 배포가 계속 멈추면 `revisionHistoryLimit`보다 많이 남을 수 있다.

### Q. StatefulSet의 Pod가 삭제 후 재생성될 때 왜 같은 PVC를 다시 연결하는가? 이게 항상 안전한가?
A. 템플릿 이름이 `www`이고 기존 PVC가 남아 있다면, 장애로 교체된 `web-0`은 `www-web-0`을 다시 사용한다. 축소했다가 늘리는 경우는 보존 정책을 확인한다. Kubernetes v1.37에서 `whenScaled`의 기본값은 `Retain`이다. `Delete`로 두고 1개에서 0개로 줄여 PVC가 삭제됐다면, 복제본 수를 다시 늘려도 같은 이름으로 새 PVC가 생길 수 있다. 예전 데이터를 다시 읽을 수 있는지는 기존 PV와 실제 볼륨의 보존·재연결 상태에 달려 있다.

PVC가 유지돼도 노드 로컬 볼륨은 노드 어피니티에, EBS 볼륨은 가용 영역에 제약을 받는다. 대체 Pod가 볼륨을 사용할 수 있는지는 CSI 드라이버·스토리지 토폴로지와 동시 쓰기 차단(fencing)을 확인한다.

### Q. DaemonSet과 "모든 노드에 Deployment를 노드 어피니티로 분산 배치"하는 방식의 차이는?
A. DaemonSet 컨트롤러가 eligible node마다 대상 nodeAffinity를 가진 Pod를 생성하고 기본 scheduler가 이를 바인딩한다. 리소스가 부족하면 Pending이 되거나 Priority에 따라 다른 Pod를 선점할 수 있다. 자동 toleration은 일부 노드 상태 taint에 대한 것이며 control-plane taint 등은 별도 허용이 필요할 수 있다. Deployment는 replica 수를 노드 수에 맞춰 자동 조정하지 않으므로 노드별 에이전트 유지에는 DaemonSet이 적합하다.

### Q. Service의 ClusterIP는 실제로 어디에 존재하며, 어떻게 여러 Pod로 트래픽이 분산되는가?
A. ClusterIP는 Service를 식별하는 가상 IP(VIP)다. Linux kube-proxy의 IPVS 모드는 v1.35부터 사용 중단 예정이며, 새 구성은 클러스터가 지원하는 전달 방식을 확인한다. iptables/nftables 모드는 규칙으로 endpoint를 선택하고 주소를 변환하며, IPVS 모드에서는 dummy interface에 VIP를 바인딩할 수 있다. Cilium의 eBPF 서비스 전달은 kube-proxy 대체 구현이다. 따라서 모든 방식이 특정 인터페이스 없이 netfilter DNAT만 수행한다고 일반화할 수 없다.

### Q. requests와 limits를 동일하게 설정하는 것(Guaranteed QoS)이 항상 최선의 선택인가?
A. Kubernetes v1.37에서 컨테이너별 자원만 설정할 때는 모든 컨테이너의 CPU와 메모리에 양수인 `requests`와 각각 같은 `limits`가 있어야 Guaranteed가 된다. Pod 단위 자원(`spec.resources`)을 쓰면 Pod 단위 CPU·메모리 설정으로 판정한다. 노드가 자원을 확보할 수 없으면 Guaranteed Pod도 축출될 수 있다. 트래픽 변동이 큰 서비스는 Burstable로 운영하면서 실제 사용량과 지연을 보고 예약량 및 리밋을 조정할 수 있다. 자세한 판정과 HPA·VPA를 조합할 때의 조건은 [[리소스 Requests와 Limits]]를 참고한다.

### Q. Job의 `backoffLimit`과 `restartPolicy`는 어떻게 상호작용하는가?
A. 일반 Job의 Pod 템플릿에는 `Never` 또는 `OnFailure`를 지정한다. 컨트롤러는 실패한 Pod 수를 세고, `OnFailure`에서는 Pending 또는 Running Pod의 컨테이너 재시작 횟수도 별도로 평가한다. `Never`에서는 재시도를 새 Pod로 수행하며 Job 컨트롤러의 지수 백오프(exponential backoff)를 따른다. 같은 Pod에서 반복 재시작이 일어났다면 생성된 Pod 수와 컨테이너의 `restartCount`를 함께 확인한다.

Kubernetes v1.37.2에서는 `podFailurePolicy`가 없는 Job의 기본 `TerminatingOrFailed` 정책이 종료 중 Pod를 대체할 수 있다. 그동안 기존 Pod와 새 Pod가 겹쳐 실제 실행 수가 `parallelism`을 넘을 수 있다. `podReplacementPolicy: Failed`는 기존 Pod가 `Failed`에 도달한 뒤 대체한다. 전체 Job의 실패가 결정됐다는 `FailureTarget`과 모든 Job Pod가 종료된 뒤 기록하는 `Failed`도 구분한다. 앞 단계에서 대체 Job을 시작하면 처리 재개는 빠르지만 종료 중 Pod와 자원·외부 작업이 겹칠 수 있다.

## 관련 개념
- [Kubernetes 프로브와 안전한 종료](Kubernetes%20프로브와%20안전한%20종료.md)
- [오토스케일링](오토스케일링.md)
- [서비스 메시](../운영%20심화/서비스%20메시.md)
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md)

## 참고 자료

- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/) — v1.37의 LIST/WATCH 재연결, `410 Gone`, 초기 상태 스트리밍과 `BOOKMARK`.
- [Kubernetes Feature Gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) — v1.37의 `WatchList`, `WatchListClient` 기본값과 클라이언트 폴백.
- [Kubernetes v1.37.2 WatchList 통합 테스트](https://github.com/kubernetes/kubernetes/blob/v1.37.2/test/integration/apimachinery/watchlist_test.go) — 서버에서 WatchList가 꺼진 경우의 Reflector 폴백.
- [Kubernetes v1.37.2 Watch Cache 테스트](https://github.com/kubernetes/kubernetes/blob/v1.37.2/staging/src/k8s.io/apiserver/pkg/storage/cacher/cacher_whitebox_test.go) — 초기 상태 종료 `BOOKMARK`와 주석의 조건.
- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.37 `apps/v1`의 셀렉터 불변성, Pod 템플릿 롤백, 완료 후 ReplicaSet 정리.
- [Kubernetes DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) — apps/v1·eligible node·scheduler.
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) — v1.37의 Ingress 규칙·컨트롤러와 동결된 API의 지원 범위.
- [Kubernetes Ingress NGINX 지원 종료 공지](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/) — 커뮤니티 컨트롤러의 지원 종료와 다른 구현으로 이전할 때의 제약.
- [Gateway API HTTPRoute](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/) — `gateway.networking.k8s.io/v1`의 Gateway 연결 및 HTTP 라우팅 대상.
- [client-go v0.37.2 WatchList 테스트](https://github.com/kubernetes/client-go/blob/v0.37.2/tools/cache/reflector_watchlist_test.go) — 초기 북마크 전후 연결 종료 시 Reflector가 다시 요청하는 범위.
- [Kubernetes Virtual IPs](https://kubernetes.io/docs/reference/networking/virtual-ips/) — iptables/IPVS/nftables·IPVS v1.35 deprecated.
- [Kubernetes EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) — Kubernetes v1.37의 Service 라벨, 컨트롤러 소유권과 이름 있는 포트별 슬라이스 그룹.
- [v1.37.2 EndpointSlice 상태 테스트](https://github.com/kubernetes/kubernetes/blob/v1.37.2/staging/src/k8s.io/endpointslice/utils_test.go) — 같은 Pod의 준비 상태와 Service의 준비 전 주소 게시 설정에 따른 `ready`·`serving` 값.
- [Kubernetes v1.37.2 EndpointSlice 조정 테스트](https://github.com/kubernetes/kubernetes/blob/v1.37.2/staging/src/k8s.io/endpointslice/reconciler_test.go#L1208-L1273) — 이름이 같고 대상 포트가 다른 Pod의 슬라이스 분리.
- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — v1.37 문서·requests/limits·defaulting·Pod-level resources.
- [Kubernetes Pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — v1.37의 컨테이너 단위 및 Pod 단위 Guaranteed 판정 기준.
- [Kubernetes Node pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) — requests 초과·priority·사용량 순서.
- [StatefulSets 공식 문서](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) — Kubernetes v1.37의 StatefulSet 삭제 순서 비보장·OrderedReady 강제 롤백 복구·PVC whenScaled.
- [Kubernetes Persistent Volumes — Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) — Kubernetes v1.37의 RWO 노드/RWOP Pod 범위·CSI 전제·v1.29 stable·일반 access mode의 쓰기 보호 비보장.
- [Kubernetes StorageClass Volume Binding Mode](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode) — Kubernetes v1.37의 `WaitForFirstConsumer`, 드라이버 지원과 `nodeName` 우회 제약.
- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) — Kubernetes v1.37 CronJob의 Job 중복/누락·동일 CronJob 내 concurrencyPolicy·Forbid 지연/누락·timeZone·suspend 해제.
- [Kubernetes Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) — Kubernetes v1.37의 축출, 비자발적 중단과 롤링 배포가 중단 예산에 미치는 영향.
- [PodDisruptionBudget 설정](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy) — Kubernetes v1.37의 `IfHealthyBudget`, `AlwaysAllow` 및 건강 상태 기준.
- [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) — Kubernetes v1.37의 재시작 집계와 백오프, `podReplacementPolicy`, 실패 조건과 종료 시점.
