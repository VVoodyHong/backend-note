---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "container-orchestration", "deployment", "statefulset", "devops"]
aliases: ["쿠버네티스 오브젝트"]
updated: 2026-12-01
---

# Kubernetes 핵심 오브젝트

## 핵심 정의
Kubernetes 오브젝트(Object)는 클러스터가 관리하는 대상을 API에 기록한 것이다. 예를 들어 Deployment의 `spec`에 복제본을 두 개 두겠다고 적으면, 컨트롤러(controller)가 현재 상태를 살펴 부족한 수만큼 실행 상태를 맞춰 간다. 이 반복 조정을 조정 루프(reconciliation loop)라고 한다. 아래 그림에서는 Deployment와 ReplicaSet이 실행 단위인 Pod에 어떻게 이어지는지, Service나 설정 오브젝트가 그 주위에서 어떤 역할을 맡는지 확인할 수 있다.

오브젝트는 apiVersion/kind/metadata를 사용하지만 ConfigMap·Secret처럼 spec 대신 data 등의 필드를 사용하는 유형도 있다. 일반적으로, etcd에 저장된 원하는 상태를 각종 컨트롤러가 watch하여 실제 상태로 수렴시키는 것이 Kubernetes 전체의 동작 원리다.

## 동작 원리 / 구조

### 계층 구조
```mermaid
graph TD
    Deploy[Deployment] --> RS[ReplicaSet]
    RS --> Pod1[Pod]
    RS --> Pod2[Pod]
    STS[StatefulSet] --> PodA["Pod (안정적 식별자)"]
    STS --> PodB["Pod (안정적 식별자)"]
    PodA --> PVC1[PersistentVolumeClaim]
    PodB --> PVC2[PersistentVolumeClaim]
    DS[DaemonSet] --> NodePod1["Pod (노드마다 1개)"]
    Svc[Service] -.selector.-> Pod1
    Svc -.selector.-> Pod2
    CM[ConfigMap/Secret] -.mount/env.-> Pod1
```

- **Pod**: 하나 이상의 컨테이너가 네트워크 네임스페이스(IP)를 공유하고 명시적으로 마운트한 볼륨을 공유할 수 있는 최소 배포 단위. Pod 자체는 자기 치유(self-healing)를 하지 않으며, 상위 컨트롤러(Deployment, StatefulSet 등)가 없으면 삭제되어도 재생성되지 않는다.
- **ReplicaSet**: 지정된 수의 동일한 Pod 복제본을 유지. 보통 Deployment가 내부적으로 생성/관리하며 직접 다루는 일은 드물다.
- **Deployment**: ReplicaSet을 소유하며 롤링 업데이트(rolling update), 롤백(rollback), 리비전 히스토리를 관리한다. Pod는 상호 교체 가능(interchangeable)하다고 가정하며, 재생성 시 Pod 이름은 바뀌며 볼륨 지속성은 PVC 등 명시한 저장 설정에 달린다. 무상태(stateless) 애플리케이션에 적합.
- **StatefulSet**: Pod마다 안정적인 네트워크 식별자(`<name>-N` 형태 호스트네임)와 전용 PersistentVolumeClaim을 유지한다. 순서 보장 생성·스케일다운(OrderedReady, 기본값)과 Headless Service를 통한 개별 DNS 접근이 특징이다. StatefulSet 객체 자체를 삭제할 때의 Pod 종료 순서까지 보장하는 것은 아니다. 기본적으로 스케일 다운/삭제 시에도 볼륨은 자동 삭제되지 않아 데이터 유실을 방지하지만, `persistentVolumeClaimRetentionPolicy`(`whenDeleted`/`whenScaled`)를 설정하면 삭제·스케일다운 시점에 PVC를 자동 정리하도록 명시적으로 바꿀 수도 있다.
- **DaemonSet**: 클러스터의 모든(또는 특정 라벨의) eligible node마다 Pod 하나를 유지하도록 조정. 로그 수집기, 노드 모니터링 에이전트, CNI 플러그인 등 노드 단위 인프라 컴포넌트에 사용.
- **Job/CronJob**: 완료를 목표로 하는 단발성/주기적 배치 작업. `completions`, `parallelism`, `backoffLimit`으로 재시도와 병렬성을 제어.
- **Service**: 라벨 셀렉터(selector)로 묶인 Pod 집합에 안정적인 가상 IP(ClusterIP)와 DNS 이름을 부여. `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName` 타입이 있으며 kube-proxy의 Linux iptables/nftables/IPVS 모드 또는 이를 대체하는 네트워크 구현이 전달을 처리한다. Headless Service는 ClusterIP가 없고 ExternalName은 DNS CNAME이며 selector 없는 Service도 가능하다.
- **ConfigMap/Secret**: 설정값과 민감정보를 컨테이너 이미지와 분리해 환경변수 또는 볼륨 마운트로 주입. Secret은 기본적으로 base64 인코딩일 뿐 암호화가 아니므로, etcd 암호화(encryption at rest)나 외부 Secret 관리 도구(Vault, External Secrets Operator)를 함께 고려해야 한다.

### 컨트롤 루프
모든 컨트롤러는 "관찰(Observe) → 비교(Diff) → 조정(Act)"의 무한 루프로 동작한다. API Server가 etcd 변경을 이벤트로 전파하면 각 컨트롤러의 informer가 이를 캐싱하고, 워크큐에 넣어 조정(reconcile) 함수를 호출하는 구조다. 이 패턴이 커스텀 컨트롤러/오퍼레이터(Operator) 설계의 기반이 된다.

| 복제본 두 개를 유지하는 경우 | 원하는 수 | 관찰한 수 | 다음 동작 |
|---|---:|---:|---|
| 두 Pod가 실행 중 | 2 | 2 | 현재 구성을 유지 |
| 한 Pod가 삭제되어 활성 Pod가 한 개 | 2 | 1 | ReplicaSet이 대체 Pod 생성 |
| 새 Pod는 생성됐지만 아직 준비 중 | 2 | 2 | Pod 수가 맞아도 서비스 요청을 받을 준비는 별도로 확인 |

컬렉션을 감시할 때는 먼저 LIST의 컬렉션 `metadata.resourceVersion`을 얻고, 같은 값을 WATCH에 넣어 그 이후의 변경을 받는다. 과거 리비전이 보관 범위를 벗어나 `410 Gone`이 오면 목록을 새로 읽어 로컬 상태를 다시 맞춘다. Kubernetes 1.37.2에서 기본 활성화된 베타 서버 기능 `WatchList`를 쓰면 `watch=true`, `sendInitialEvents=true`, `resourceVersionMatch=NotOlderThan`으로 기존 상태를 합성 `ADDED` 이벤트로 받을 수 있다. `allowWatchBookmarks=true`도 지정하면 `k8s.io/initial-events-end`가 붙은 `BOOKMARK`로 초기 상태의 끝을 확인한다. 일반 WATCH의 진행 `BOOKMARK`는 도착 여부와 주기가 보장되지 않는다. `client-go` 1.37 계열(모듈 버전 `v0.37.x`)의 Reflector는 서버가 이 기능을 지원하지 않으면 일반 LIST/WATCH로 되돌아간다.

Linux kube-proxy IPVS 모드는 v1.35부터 deprecated이며 새 구성은 해당 클러스터가 지원하는 nftables/iptables 또는 대체 dataplane을 검토한다. kubelet은 상위 컨트롤러가 없는 Pod에서도 restartPolicy에 따라 컨테이너를 재시작한다. Job 재시도는 같은 작업을 중복 실행할 수 있어 부작용을 멱등하게 처리한다. PDB는 Eviction API를 통한 자발적 중단을 제어하며 노드 장애나 Deployment rollout 가용성 자체를 보장하지 않는다.

## 실무 관점
- **Deployment vs StatefulSet 선택 기준**: 애플리케이션이 어떤 인스턴스가 요청을 처리해도 무관하면 Deployment, 노드 식별자·순서·전용 스토리지가 필요하면(DB, 메시지 브로커, 분산 캐시 클러스터 등) StatefulSet을 쓴다. StatefulSet을 무상태 서비스에 잘못 적용하면 배포 속도가 느려지고(OrderedReady 기본값 때문에 순차 롤아웃) 불필요한 운영 복잡도만 늘어난다.
- **리소스 요청/제한(requests/limits) 미설정**: `requests`를 지정하지 않으면 스케줄러가 노드 여유 자원을 제대로 판단하지 못해 특정 노드에 Pod가 몰리는 문제가 생긴다. limits만 있으면 admission 기본값이 없는 해당 리소스의 request를 limit 값으로 복사한다. 최종 QoS와 예약량을 생성된 Pod에서 확인한다.
- **liveness/readiness probe 설계 실수**: liveness probe가 너무 민감하면(예: DB 커넥션 실패를 liveness 실패로 처리) 컨테이너가 불필요하게 재시작을 반복하며 장애를 오히려 증폭시킨다. readiness와 liveness의 책임을 분리하는 것이 핵심.
- **롤링 업데이트 파라미터**: `maxSurge`/`maxUnavailable`을 트래픽 특성에 맞게 조정. 카나리(canary) 배포나 블루/그린(blue-green)이 필요하면 Deployment의 기본 롤링 업데이트만으로는 부족하고 Argo Rollouts, Flagger 같은 프로그레시브 딜리버리 도구를 함께 쓴다.
- **ConfigMap/Secret 변경 후 미반영**: ConfigMap 볼륨은 subPath를 제외하면 파일에 변경이 전파될 수 있지만(캐시 지연·앱 재로드 필요), 환경변수로 주입하면 Pod를 재시작해야 반영된다. 이를 놓쳐 "설정을 바꿨는데 반영이 안 된다"는 장애가 흔하다. Checksum 어노테이션을 배포 템플릿에 넣어 강제로 롤아웃을 트리거하는 패턴을 자주 사용한다.
- **PodDisruptionBudget(PDB) 누락**: 노드 드레인(drain)이나 클러스터 업그레이드 시 PDB가 없으면 한 번에 너무 많은 레플리카가 동시에 내려가 서비스 가용성이 떨어질 수 있다.

### Deployment 셀렉터는 배포 버전과 독립적으로 유지한다

Kubernetes v1.37의 `apps/v1` Deployment에서 `.spec.selector`는 Pod 템플릿의 라벨과 일치해야 하며 생성 후에는 바꿀 수 없다. 배포마다 바뀌는 버전 라벨을 셀렉터에 넣으면 다음 버전에서 라벨과 셀렉터를 함께 바꿀 수 없다. 컨트롤러별로 고유한 고정 라벨을 셀렉터에 쓰고, 버전 라벨은 Pod 템플릿에 따로 둔다.

구·신 Deployment를 동시에 띄우는 배포에서도 컨트롤러 셀렉터가 겹치지 않게 한다. 같은 요청을 처리할 Pod를 고르는 Service 셀렉터와, Pod 수명주기를 관리할 컨트롤러 셀렉터는 각각 설계한다.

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

### CronJob의 일정은 업무 실행을 한 번으로 확정하지 않는다

CronJob은 예정 시각에 Job을 생성하는 컨트롤러다. 일정 처리는 근사적이어서 같은 시각에 Job이 두 개 생기거나 생성이 누락될 수 있고, Job 내부의 재시도도 별도로 존재한다. 정산·일별 알림처럼 중복이 문제가 되는 작업은 업무 날짜·테넌트·작업 종류 등으로 실행 키를 정하고 [[멱등성 키 설계]]의 중복 제거·결과 기록을 적용한다.

`concurrencyPolicy: Forbid`는 같은 CronJob이 만든 Job의 동시 실행을 제한한다. 다른 CronJob이나 수동 실행까지 막는 전역 잠금으로 해석하지 않는다. 이전 Job이 끝나지 않았으면 새 일정이 건너뛰어질 수 있으므로, 모든 예정 회차가 빠짐없이 실행된다는 보장으로도 사용할 수 없다. 지연 시작 허용 범위인 `startingDeadlineSeconds`, `.spec.timeZone`, 누락 회차의 보충 절차를 업무 요건에 맞게 정한다. `suspend: true`는 이미 실행 중인 Job을 중단하지 않으며, 해제 시에는 누락 일정이 실행될 수 있어 catch-up 정책도 확인한다.

## 심화 Q&A

### Q. Deployment가 파드를 교체할 때 ReplicaSet은 왜 삭제하지 않고 남겨두는가?
A. 이전 ReplicaSet에 Pod 템플릿이 남아 있어야 해당 리비전으로 롤백할 수 있다. `kubectl rollout undo`는 선택한 ReplicaSet의 템플릿으로 Deployment의 `.spec.template`을 바꾼다. 현재 `.spec.replicas`와 배포 전략은 그대로 적용된다. 일시 중지한 Deployment는 재개한 뒤 롤백할 수 있다. 이전 ReplicaSet 정리는 롤아웃이 완료된 뒤 시작하므로 배포가 계속 멈추면 `revisionHistoryLimit`보다 많이 남을 수 있다.

### Q. StatefulSet의 Pod가 삭제 후 재생성될 때 왜 같은 PVC를 다시 연결하는가? 이게 항상 안전한가?
A. StatefulSet은 `volumeClaimTemplates`로 Pod 서수(ordinal)와 PVC를 1:1로 매핑하기 때문에 `web-0`이 재생성되면 항상 `www-web-0`이라는 동일 PVC를 바인딩한다. 다만 완전히 안전하지는 않다. StorageClass가 노드 로컬 볼륨(예: `local` provisioner)이면 Pod가 다른 노드로 재스케줄될 때 볼륨 어피니티(volume affinity) 제약 때문에 스케줄링이 실패할 수 있고, EBS처럼 AZ에 묶인 스토리지는 다른 AZ로 attach할 수 없다. CSI라는 인터페이스 자체가 AZ 범위를 정하지는 않으며 드라이버·스토리지 topology와 fencing을 확인한다.

### Q. DaemonSet과 "모든 노드에 Deployment를 노드 어피니티로 분산 배치"하는 방식의 차이는?
A. DaemonSet 컨트롤러가 eligible node마다 대상 nodeAffinity를 가진 Pod를 생성하고 기본 scheduler가 이를 바인딩한다. 리소스가 부족하면 Pending이 되거나 Priority에 따라 다른 Pod를 선점할 수 있다. 자동 toleration은 일부 노드 상태 taint에 대한 것이며 control-plane taint 등은 별도 허용이 필요할 수 있다. Deployment는 replica 수를 노드 수에 맞춰 자동 조정하지 않으므로 노드별 에이전트 유지에는 DaemonSet이 적합하다.

### Q. Service의 ClusterIP는 실제로 어디에 존재하며, 어떻게 여러 Pod로 트래픽이 분산되는가?
A. ClusterIP는 Service를 식별하는 VIP다. iptables/nftables 모드는 규칙으로 endpoint를 선택하고 주소를 변환하며, IPVS 모드에서는 dummy interface에 VIP를 바인딩할 수 있다. Cilium의 eBPF 서비스 전달은 kube-proxy 대체 구현이다. 따라서 모든 방식이 특정 인터페이스 없이 netfilter DNAT만 수행한다고 일반화할 수 없다.

### Q. requests와 limits를 동일하게 설정하는 것(Guaranteed QoS)이 항상 최선의 선택인가?
A. Kubernetes v1.37에서 컨테이너별 자원만 설정할 때는 모든 컨테이너의 CPU와 메모리에 양수인 `requests`와 각각 같은 `limits`가 있어야 Guaranteed가 된다. Pod 단위 자원(`spec.resources`)을 쓰면 Pod 단위 CPU·메모리 설정으로 판정한다. 노드가 자원을 확보할 수 없으면 Guaranteed Pod도 축출될 수 있다. 트래픽 변동이 큰 서비스는 Burstable로 운영하면서 실제 사용량과 지연을 보고 예약량 및 리밋을 조정할 수 있다. 자세한 판정과 HPA·VPA를 조합할 때의 조건은 [[리소스 Requests와 Limits]]를 참고한다.

### Q. Job의 `backoffLimit`과 `restartPolicy`는 어떻게 상호작용하는가?
A. 일반 Job의 Pod 템플릿에는 `Never` 또는 `OnFailure`를 지정한다. 컨트롤러는 실패한 Pod 수를 세고, `OnFailure`에서는 Pending 또는 Running Pod의 컨테이너 재시작 횟수도 별도로 평가한다. `Never`에서는 재시도를 새 Pod로 수행하며 Job 컨트롤러의 지수 백오프(exponential backoff)를 따른다. 같은 Pod에서 반복 재시작이 일어났다면 생성된 Pod 수와 컨테이너의 `restartCount`를 함께 확인한다.

Kubernetes v1.37.2에서는 `podFailurePolicy`가 없는 Job의 기본 `TerminatingOrFailed` 정책이 종료 중 Pod를 대체할 수 있다. 그동안 기존 Pod와 새 Pod가 겹쳐 실제 실행 수가 `parallelism`을 넘을 수 있다. `podReplacementPolicy: Failed`는 기존 Pod가 `Failed`에 도달한 뒤 대체한다. 전체 Job의 실패가 결정됐다는 `FailureTarget`과 모든 Job Pod가 종료된 뒤 기록하는 `Failed`도 구분한다. 앞 단계에서 대체 Job을 시작하면 처리 재개는 빠르지만 종료 중 Pod와 자원·외부 작업이 겹칠 수 있다.

## 관련 개념
- [[Kubernetes 프로브와 안전한 종료]]
- [[오토스케일링]]
- [[서비스 메시]]
- [[CI-CD 파이프라인 구성]]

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
- [Kubernetes Virtual IPs](https://kubernetes.io/docs/reference/networking/virtual-ips/) — iptables/IPVS/nftables·IPVS v1.35 deprecated.
- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — v1.37 문서·requests/limits·defaulting·Pod-level resources.
- [Kubernetes Pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — v1.37의 컨테이너 단위 및 Pod 단위 Guaranteed 판정 기준.
- [Kubernetes Node pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) — requests 초과·priority·사용량 순서.
- [StatefulSets 공식 문서](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) — Kubernetes v1.37의 StatefulSet 삭제 순서 비보장·OrderedReady 강제 롤백 복구·PVC whenScaled.
- [Kubernetes Persistent Volumes — Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) — Kubernetes v1.37의 RWO 노드/RWOP Pod 범위·CSI 전제·v1.29 stable·일반 access mode의 쓰기 보호 비보장.
- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) — Kubernetes v1.37 CronJob의 Job 중복/누락·동일 CronJob 내 concurrencyPolicy·Forbid 지연/누락·timeZone·suspend 해제.
- [Kubernetes Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) — Kubernetes v1.37의 축출, 비자발적 중단과 롤링 배포가 중단 예산에 미치는 영향.
- [PodDisruptionBudget 설정](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy) — Kubernetes v1.37의 `IfHealthyBudget`, `AlwaysAllow` 및 건강 상태 기준.
- [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) — Kubernetes v1.37의 재시작 집계와 백오프, `podReplacementPolicy`, 실패 조건과 종료 시점.
