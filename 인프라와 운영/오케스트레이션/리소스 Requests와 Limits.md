---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "resource-management", "qos", "autoscaling"]
aliases: ["Kubernetes 리소스 요청과 제한"]
updated: 2026-12-01
---

# 리소스 Requests와 Limits

## 핵심 정의
Kubernetes에서 요청량(requests)은 스케줄러가 Pod를 어느 노드에 배치할지 계산하는 기준이다. 한도(limits)는 배치된 컨테이너가 쓸 수 있는 CPU·메모리를 제한한다. CPU 한도가 `500m`인 컨테이너가 느려졌을 때와 노드에 공간이 없어 Pod가 배치되지 않을 때는 서로 다른 주체를 확인한다.

## 동작 원리 / 구조

### CPU와 메모리의 제어 방식 차이
Linux에서는 커널의 cgroups가 한도를 적용한다. CPU는 실행 시간을 나눌 수 있고, 메모리는 할당할 바이트를 실제로 확보해야 한다. 노드 전체에 메모리가 부족해 kubelet이 Pod를 축출하는 경우에는 컨테이너 한도와 노드 상태를 함께 본다.

| 구분 | CPU | 메모리 |
|---|---|---|
| 사용량을 조절하는 방법 | 실행 가능한 CPU 시간을 나눠 쓴다. | 이미 쓰는 메모리를 시간 몫으로 나눌 수 없어 회수 가능한 페이지부터 회수한다. |
| 한도에 도달하면 | CPU 할당 시간을 소진한 작업이 다음 할당까지 기다릴 수 있다. | 회수·할당 실패·OOM 종료가 가능하다. 한도에 닿았을 때의 결과는 메모리 상태에 달려 있다. |
| 측정 단위 | millicore(예: `500m` = 0.5 core) | 바이트(`Mi`, `Gi`) |

CPU의 `400m`은 0.4 CPU다. **메모리** 칸에도 같은 `400m`을 쓰면 무엇을 요청한 걸까? Kubernetes v1.37.2의 `resource.Quantity`로 읽으면 `m`은 기준 단위의 1,000분의 1이다.

| 메모리에 쓴 값 | 파서가 읽은 바이트 수 |
|---|---:|
| `400m` | 0.4 |
| `400M` | 400,000,000 |
| `400Mi` | 419,430,400 |

이 표는 입력 수량의 의미를 보여 준다. 컨테이너가 0.4바이트 단위로 메모리를 할당받는다는 뜻으로 읽으면 안 된다. 메모리 400MiB를 의도했다면 매니페스트에 `400Mi`라고 쓴다.

Linux cgroup v2에서 Kubernetes v1.37의 MemoryQoS 기능을 사용할 수 있다. 기본 kubelet 설정은 `memory.high`를 통한 메모리 스로틀링과 메모리 보호를 적용하지 않는다. 노드가 실제로 어느 설정을 쓰는지 확인한 뒤 압박 지표를 해석한다.

### 스케줄러가 사용하는 Pod의 유효 요청량

요청량은 컨테이너가 시작할 때 그만큼의 메모리를 미리 할당한다는 뜻이 아니다. 스케줄러는 요청량과 노드의 할당 가능량을 비교하며 어피니티, 테인트, 볼륨 토폴로지 같은 배치 제약도 적용한다.

Kubernetes v1.37.2에서 컨테이너별 requests만 사용하면, 리소스마다 초기화 단계와 정상 실행 단계의 요청량 중 최댓값을 선택한다. 일반 init 컨테이너는 순서대로 실행되고, 이미 시작한 재시작 가능 init 컨테이너(native sidecar)는 다음 단계에도 요청량을 더한다.

| 실행 단계 | 동시에 실행되는 컨테이너 | CPU 요청량 합계 |
|---|---|---:|
| 사이드카 시작 | 사이드카 `100m` | `100m` |
| 일반 init 실행 | 사이드카 `100m` + 일반 init `400m` | `500m` |
| 초기화 완료 | 사이드카 `100m` + 앱 `200m` | `300m` |

이 예의 유효 CPU 요청량은 가장 큰 `500m`이다. Pod 오버헤드가 있으면 이 값에 더한다. 지원 리소스가 Pod 수준 requests에 명시된 경우에는 해당 값이 컨테이너 합산값을 대체한다.

### QoS 클래스 결정 규칙
```mermaid
flowchart TD
    accTitle: 컨테이너별 CPU와 메모리 설정에 따른 Pod QoS
    accDescr: 모든 컨테이너에서 CPU와 메모리 각각의 요청량과 한도가 같은 양수면 Guaranteed다. 이 조건을 충족하지 못해도 CPU나 메모리 요청량 또는 한도 중 하나가 양수면 Burstable이다. 그런 값이 하나도 없으면 BestEffort다.
    R["모든 컨테이너의<br/>CPU · 메모리"] --> A{"모두 요청량과<br/>한도가 같은 양수?"}
    A -->|예| B[Guaranteed]
    A -->|아니요| C{"양수인 설정이<br/>하나라도 있나?"}
    C -->|예| D[Burstable]
    C -->|아니요| E[BestEffort]
```
위 도식은 개별 컨테이너에 CPU·메모리를 지정할 때 적용한다. v1.34부터 도입된 Pod 수준 리소스를 사용하면 Pod에 지정한 값도 QoS 판정에 쓰인다. Pod를 생성한 뒤에는 실행 중에 QoS 클래스를 바꿀 수 없다.

메모리 압박이 계속될 때 kubelet은 요청량 초과 여부, Pod 우선순위(Priority), 사용량에서 요청량을 뺀 양 순으로 축출 대상을 고른다. 다음은 같은 노드에 있는 두 Pod가 모두 요청량을 초과한 예다.

| Pod와 우선순위 | 메모리 요청 → 사용 | 초과량 |
|---|---|---:|
| A · BestEffort · 100 | 0 → 100Mi | 100Mi |
| B · Burstable · 0 | 200Mi → 240Mi | 40Mi |

둘 다 요청량을 넘었으므로 우선순위가 낮은 B가 먼저 선택된다. 두 Pod의 우선순위까지 같다면 초과한 바이트 수를 비교한다. 예를 들어 `20Mi` 요청에 `60Mi`를 쓰는 Pod와 `500Mi` 요청에 `600Mi`를 쓰는 Pod를 비교하면, 후자가 `100Mi`를 초과해 먼저 선택된다. 디스크가 부족할 때는 해당 저장소의 사용량과 요청량 등 그 자원에 맞는 기준을 적용한다.

### 네임스페이스 단위 가드레일
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
spec:
  limits:
    - default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      type: Container
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.cpu: "40"
```
이 예에서 CPU·메모리 설정을 모두 생략한 일반 컨테이너에는 `LimitRange`가 요청량 `100m / 128Mi`와 한도 `500m / 512Mi`를 채운다. `ResourceQuota`는 이 값을 포함해 네임스페이스의 요청량·한도 합계를 검사한다. `LimitRange`로 개별 값의 하한·상한을 강제하려면 `min`·`max`도 지정한다. 기본값은 이후 생성하는 Pod에 적용된다.

Pod 수의 `pods` quota에는 `Succeeded`·`Failed` 상태가 들어가지 않는다. API에 보관 중인 완료 Pod까지 제한하려면 `count/pods`를 쓴다. `Terminating`·`NotTerminating` 범위는 Pod의 `spec.activeDeadlineSeconds` 설정 유무로 나뉜다. 삭제 중인 Pod의 `deletionTimestamp`는 이 범위 판정에 쓰이지 않는다.

### In-place Pod Resize
Kubernetes v1.35에서 정식 기능이 된 제자리 크기 조정(in-place resize)은 기존 Pod의 CPU·메모리 설정을 바꾼다. 요청한 값은 `spec.containers[*].resources`, kubelet이 실제로 반영한 값은 `status.containerStatuses[*].resources`에서 확인한다. 노드 용량이 부족하면 두 값이 한동안 다를 수 있다.

- 자원별 `resizePolicy[*].restartPolicy`가 `NotRequired`면 실행 중인 컨테이너에 적용하고, `RestartContainer`면 적용할 때 컨테이너를 재시작한다. 두 경우 모두 같은 Pod 안에서 일어난다.
- QoS 클래스가 달라져야 한다면 새 Pod가 필요하다. 별도로 설치하는 VPA 1.8.1은 설정한 모드에 따라 축출 후 재생성하거나 제자리 조정을 재시도한다. [[오토스케일링#VPA (Vertical Pod Autoscaler)]]

## 실무 관점
### CPU 한도만 적으면 어떻게 배치될까?

컨테이너 하나가 있는 Pod에 `limits.cpu: 500m`만 지정했다고 하자. Pod 수준 설정과 별도의 admission 기본값이 없으면 Kubernetes가 CPU 요청량에도 `500m`를 채운다. 스케줄러는 CPU 요청량을 수용할 노드를 찾고, 메모리 요청량과 한도는 비어 있으므로 이 Pod의 QoS는 **Burstable**이다. 생성된 Pod의 `spec.containers[].resources`와 `status.qosClass`에서 결과를 확인할 수 있다.

- **CPU 지연**은 커널이 시간을 배분하는 주기 단위로 생긴다. 1분 평균 사용량이 `500m` 아래여도 일부 주기에서는 예산을 모두 쓸 수 있다. 요청 지연과 스로틀링된 주기 수를 같은 시간대에서 비교한다.
- **수평·수직 확장을 함께 쓸 때** CPU 사용률은 사용량을 요청량으로 나눈 값이다. VPA가 요청량을 두 배로 올리면 같은 부하에서도 HPA가 보는 CPU 사용률은 절반으로 낮아진다. 수평 확장의 기준이 요청 처리량이라면 RPS를, CPU 절대 사용량이라면 `AverageValue`를 검토한다.
- **네임스페이스 예산**은 팀이 만들 수 있는 Pod들의 요청량·한도 합계를 제한한다. 팀별 기본값과 상한을 적용할 때는 앞의 `LimitRange`와 `ResourceQuota`를 함께 읽는다.

### JVM heap 밖의 메모리와 메모리 볼륨

`emptyDir.medium: Memory`는 메모리 기반 파일 시스템(tmpfs)을 사용하며, kubelet은 그 사용량을 로컬 ephemeral-storage가 아니라 컨테이너 메모리 사용량으로 추적한다. JVM heap이 여유로워도 직접 버퍼·스레드 스택·기타 네이티브 메모리와 이런 볼륨 사용량이 겹치면 컨테이너 메모리 한도에 도달할 수 있다. heap 그래프만으로 OOM 원인을 제외하지 않는다.

메모리 기반 `emptyDir` 파일은 Java GC가 지워주지 않는다. 파일의 `sizeLimit`, 생성량·삭제 시점, 컨테이너 memory limit을 함께 설계하고 실패한 업로드·압축 작업의 임시 파일도 정리한다. `sizeLimit`을 지정하지 않으면 볼륨이 Pod 메모리 한도까지 자랄 수 있고, 메모리 한도조차 없으면 노드 메모리를 고갈시킬 수 있다. 볼륨 상한과 heap 상한을 각각 최대 메모리 한도와 같게 설정해도 둘이 동시에 그만큼 쓸 수 있다는 보장은 없다.

### 노드의 스왑 사용과 컨테이너의 스왑 사용을 구분한다

Kubernetes v1.37의 Linux 노드에서 `failSwapOn: false`는 스왑이 있는 노드에서 kubelet이 시작하도록 허용하는 설정이다. 워크로드의 스왑 사용은 `memorySwap.swapBehavior`가 제어하고 기본값은 `NoSwap`이다. 이 조합에서는 노드 서비스가 스왑을 쓸 수 있어도 Kubernetes 워크로드에는 허용되지 않는다.

`LimitedSwap`을 사용할 때는 노드와 컨테이너의 스왑 지표를 구분해 본다. 메모리 압박에서 지연이 늘었다면 OOM과 재시작 횟수 외에도 kubelet이 노출하는 컨테이너 스왑 사용량과 애플리케이션 지연을 함께 확인한다.

### 메모리가 남아 있어도 디스크 사용량 때문에 축출될 수 있다

디스크 기반 emptyDir, 컨테이너의 쓰기 레이어, 로그는 로컬 임시 저장소(local ephemeral storage)를 소비한다. 이 사용량은 메모리 기반 emptyDir와 다르게 `ephemeral-storage`로 관리한다. CPU·메모리만 정상이어도 업로드 임시 파일이나 로그가 커져 Pod가 축출될 수 있으므로, 종료 이유·노드 저장소 압박·각 저장 위치의 사용량을 함께 확인한다.

Kubernetes v1.37에서 kubelet이 이 자원을 측정하는 구성이라면 컨테이너의 쓰기 레이어와 로그가 해당 limit을 넘거나, 전체 컨테이너와 emptyDir 합이 Pod의 합산 limit을 넘으면 축출 대상으로 표시한다. 이는 파일 쓰기마다 즉시 차단하는 디스크 할당 한도와 다르다. 지원하지 않는 파일 시스템 배치는 집계가 부정확할 수 있고, 디렉터리 주기 스캔 방식은 삭제했지만 열린 파일의 점유량을 놓칠 수 있다. “파일을 지웠는데 공간이 안 돌아옴”은 열린 파일 핸들과 실제 파일 시스템 사용량을 따로 확인한다.

## 심화 Q&A

### Q. requests < limits와 requests = limits 전략 중 어느 것이 적합한가?
먼저 같은 부하에서 **배치에 필요한 용량**과 **피크에 허용할 사용량**을 나눠 본다. CPU를 평소 200m, 짧은 피크에 600m 쓰는 앱에서 요청량과 한도를 모두 200m로 두면 노드에 여유가 있어도 CPU 한도가 피크를 늦출 수 있다. 둘 다 600m로 두면 스케줄러는 배치 때마다 600m를 계산한다. 요청량 200m와 더 큰 한도는 피크에 여지를 주지만 여러 Pod의 피크가 겹칠 때를 시험해야 한다.

CPU 한 쌍만 보고 Pod의 QoS를 정할 수는 없다. 메모리와 다른 컨테이너의 설정도 확인한다. 지연이 중요한 업무라면 실제 피크의 스로틀링·대기와 노드 여유를 측정하고, 복제와 장애 분산은 별도로 설계한다.

### Q. 메모리 limits 초과가 OOMKill로 이어지는 이유와 예외는 무엇인가?
A. 메모리는 CPU처럼 시간 몫만 줄여 이미 사용 중인 데이터를 없앨 수 없다. 커널은 reclaim 등을 시도하고 할당을 충족할 수 없으면 cgroup 내 프로세스를 OOM kill할 수 있으므로 limit 도달 순간 항상 즉시 종료되는 것은 아니다. exit code 137은 SIGKILL 종료를 뜻하므로 그것만으로 OOM을 확정하지 않고 reason=OOMKilled·커널/cgroup 이벤트를 함께 확인한다.

### Q. CPU limits로 인한 스로틀링을 CPU 사용률 지표만 보고는 왜 눈치채기 어려운가?
평균 사용률을 구하는 구간보다 커널이 CPU 시간을 배분하는 주기가 훨씬 짧기 때문이다. 예를 들어 Linux에서 주기 100ms, 한도 `500m`, 별도 버스트 허용량이 없으면 한 주기의 예산은 CPU 시간 50ms다. 코어 두 개에서 스레드가 25ms씩 동시에 실행되면 벽시계로 25ms가 지나 이미 예산을 쓸 수 있다. 이후 실행할 일이 남았어도 다음 주기까지 기다릴 수 있다. 요청이 지연된 구간에서 아래 두 카운터의 증가량을 비교한다. 첫째는 한도 때문에 실행이 제한된 주기 수, 둘째는 전체 주기 수다.

```text
container_cpu_cfs_throttled_periods_total
container_cpu_cfs_periods_total
```

### Q. In-place Pod Resize에서 QoS와 실제 적용 여부를 어떻게 확인하는가?
A. v1.37 문서는 resize가 기존 QoS를 유지해야 한다고 명시한다. Burstable도 requests가 이미 스케줄링에 반영되므로 “여유분만 썼기 때문”으로 설명하면 틀린다. 원하는 spec 변경 후 status.containerStatuses의 resources와 resize 조건·observedGeneration을 확인한다. QoS 변경이 필요한 경우 새 Pod로 교체한다.

### Q. VPA가 Off 모드(추천만)로 오래 운영되다가 Recreate/InPlaceOrRecreate 모드로 전환할 때 흔히 겪는 실패 패턴은 무엇인가?
A. 대표적으로 requests/limits를 아예 설정하지 않아 BestEffort였던 Pod에 VPA가 처음으로 값을 채워 넣으면 QoS가 BestEffort에서 Burstable로 바뀌게 되는데, QoS는 불변이므로 in-place 리사이즈가 아니라 Pod 삭제 후 재생성으로 처리된다. 이 때문에 "리사이즈라 무중단일 것"이라 기대했던 워크로드가 실제로는 축출/재스케줄링을 겪어 순간적인 처리 실패가 발생한다. minAllowed는 추천값 하한이며 기존 Off 모드 Pod의 값을 즉시 채우지는 않는다. 새 Pod admission 또는 명시적 rollout으로 초기 요청량을 설정하고 재시작 가능성을 점검한다.

### Q. ResourceQuota를 네임스페이스에 걸었는데 Pod가 생성되지 않는다면 어떤 순서로 원인을 좁혀가야 하는가?
A. 먼저 quota가 제한하는 리소스와 Pod에 최종 적용되는 requests/limits를 확인한다. 원본 YAML에 requests가 없더라도 해당 limit에서 복사되거나 LimitRange 기본값이 주입될 수 있으므로 “명시하지 않았으면 무조건 거부”로 판단하지 않는다. 기본값 주입 뒤에도 필수 값이 없으면 거부될 수 있다. 반대로 주입된 값 때문에 예상보다 quota 사용량이 커지거나 request가 limit보다 커지는 조합도 점검한다.

`kubectl describe quota`의 사용량·상한과 실제 오류의 `must specify`·`exceeded quota`를 대조한다. quota 위반은 API admission에서 403으로 거부되며, 노드 용량 부족으로 이미 생성된 Pod가 Pending인 상황과 다르다. Deployment 객체 생성은 성공했어도 하위 Pod 생성이 거부될 수 있으므로 워크로드의 상태·이벤트까지 확인한다. ResourceQuota는 네임스페이스 예산이며 그만큼의 노드 자원을 미리 확보하는 예약도 아니다.

## 관련 개념
- [Kubernetes 프로브와 안전한 종료](Kubernetes%20프로브와%20안전한%20종료.md)
- [Kubernetes 핵심 오브젝트](Kubernetes%20핵심%20오브젝트.md)
- [오토스케일링](오토스케일링.md) — CPU 요청량을 바꾸면 HPA의 사용률 분모와 복제본 계산이 어떻게 달라지는지 본다.
- [Kubernetes ConfigMap과 Secret](Kubernetes%20ConfigMap과%20Secret.md)

## 참고 자료

- [Kubernetes Swap Memory Management](https://kubernetes.io/docs/concepts/cluster-administration/swap-memory-management/) — Kubernetes v1.37 Linux의 `failSwapOn`, `NoSwap` 기본값, `LimitedSwap`과 관측 지표.
- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — v1.37 문서·requests/limits·defaulting·Pod-level resources; 메모리 emptyDir 집계·sizeLimit·언어 GC와 파일 수명 구분.
- [Kubernetes v1.37.2 Pod 리소스 계산](https://github.com/kubernetes/kubernetes/blob/v1.37.2/staging/src/k8s.io/component-helpers/resource/helpers.go) — `PodRequests`와 `AggregateContainerRequests`의 init·사이드카 합산, Pod-level requests와 오버헤드.
- [Kubernetes Node pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction) — v1.37의 메모리 압박 시 요청량 초과, 우선순위, 초과 사용량에 따른 축출 순서.
- [Kubernetes v1.37.2 kubelet 축출 비교](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/kubelet/eviction/helpers.go#L693-L732) — 메모리 사용량과 요청량의 차이 비교.
- [cAdvisor의 Prometheus 지표](https://github.com/google/cadvisor/blob/master/docs/storage/prometheus.md) — CFS에서 집계한 전체 실행 주기 수와 제한된 주기 수.
- [Linux CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html) — Linux의 CPU 시간 할당량, 주기와 스로틀링.
- [Kubernetes In-place resize](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/) — v1.35 stable·v1.37 제약·resizePolicy.
- [VPA 1.8.1 API](https://raw.githubusercontent.com/kubernetes/autoscaler/vertical-pod-autoscaler-1.8.1/vertical-pod-autoscaler/docs/api.md) — 제자리 변경과 축출을 제어하는 `updateMode`.
- [Kubernetes Pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — v1.37·Pod-level 조건·MemoryQoS 선택 설정.
- [Kubernetes Local ephemeral storage](https://kubernetes.io/docs/concepts/storage/ephemeral-storage/) — Kubernetes v1.37의 ephemeral storage 집계·한도·축출·파일 시스템 배치·열린 삭제 파일 스캔 제약.
- [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) — Kubernetes v1.37의 quota 위반 403, Deployment의 Pod 생성, Pod 객체 수와 범위 조건.
- [네임스페이스 CPU 기본값](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/) — Kubernetes v1.37 일반 컨테이너 CPU/메모리 requests/limits 기본값 주입.
- [LimitRange admission](https://kubernetes.io/docs/concepts/policy/limit-range/#limitrange-and-admission-checks-for-pods) — Kubernetes v1.37의 admission 기본값, requests/limits 충돌과 기존 Pod에 대한 적용 범위.
