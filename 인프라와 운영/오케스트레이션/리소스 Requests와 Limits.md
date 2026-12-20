---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "resource-management", "qos", "autoscaling"]
aliases: ["Kubernetes 리소스 요청과 제한", "CPU 스로틀링"]
updated: 2026-12-20
---

# 리소스 Requests와 Limits

## 핵심 정의
Kubernetes에서 요청량(requests)은 스케줄러가 Pod를 배치할 때 필요한 용량을 계산하는 기준이다. 한도(limits)는 실행 중 쓸 수 있는 CPU나 메모리를 제한한다.

컨테이너가 하나인 주문 API가 CPU `200m`(0.2 CPU)를 요청하고 한도를 `500m`로 정했다. 초기화 작업과 Pod 오버헤드는 없다.

| 확인할 때 | 비교할 값 | 예시 결과 |
|---|---|---|
| 배치 전 | 배정 가능 `150m`와 요청 `200m` | 해당 노드에 배치 불가 |
| 실행 중 | 수요 `600m`와 한도 `500m` | CPU 대기 발생 가능 |

두 번째 행은 용량이 충분한 다른 노드에 배치한 뒤의 상황이다. 노드의 CPU가 한가해도 [[#Q. 평균 CPU 사용률이 낮아도 왜 스로틀링이 생길까?|스레드 두 개가 한 주기의 CPU 시간을 일찍 소진]]하면 컨테이너는 기다린다.

## 동작 원리 / 구조

### CPU와 메모리의 제어 방식 차이
Linux에서는 커널이 컨트롤 그룹(control groups, cgroups) 단위로 한도를 적용한다. CPU는 실행 시간을 나눌 수 있고, 메모리는 할당할 바이트를 실제로 확보해야 한다. 노드 전체에 메모리가 부족해 kubelet이 Pod를 축출하는 경우에는 컨테이너 한도와 노드 상태를 함께 본다.

| 구분 | CPU | 메모리 |
|---|---|---|
| 사용량 조절 | 실행 시간 배분 | 회수 가능한 페이지부터 회수 |
| 한도에 도달하면 | 다음 할당까지 CPU 대기 가능 | 회수·할당 실패·OOM 종료 |
| 측정 단위 | millicore(예: `500m` = 0.5 core) | 바이트(`Mi`, `Gi`) |

메모리에 여유가 없으면 커널이 회수할 수 있는 페이지와 새 할당에 필요한 양이 중요하다. 확보할 메모리가 부족할 때 커널이 프로세스를 종료하는 경우를 OOM(Out of Memory) 종료라고 한다.

CPU의 `400m`은 0.4 CPU다. **메모리** 칸에도 같은 `400m`을 쓰면 무엇을 요청한 걸까? Kubernetes v1.38.0의 `resource.Quantity`로 읽으면 `m`은 기준 단위의 1,000분의 1이다.

| 메모리에 쓴 값 | 파서가 읽은 바이트 수 |
|---|---:|
| `400m` | 0.4 |
| `400M` | 400,000,000 |
| `400Mi` | 419,430,400 |

이 표는 입력 수량의 의미를 보여 준다. 컨테이너가 0.4바이트 단위로 메모리를 할당받는다는 뜻으로 읽으면 안 된다. 메모리 400MiB를 의도했다면 매니페스트에 `400Mi`라고 쓴다.

Kubernetes v1.38에서 Linux cgroup v2의 `MemoryQoS` 기능 게이트는 기본으로 켜져 있다. 실제로 kubelet이 `memory.high`를 설정할지는 `memoryThrottlingFactor`로, 메모리 보호를 적용할지는 `memoryReservationPolicy`로 정한다. 기본 설정은 전자를 생략하고 후자를 `None`으로 두므로 둘 다 적용하지 않는다.

### 스케줄러가 사용하는 Pod의 유효 요청량

메모리 요청량을 지정해도 컨테이너 시작과 동시에 그만큼을 할당하지는 않는다. 스케줄러는 요청량과 노드의 할당 가능량을 비교하며 어피니티, 테인트, 볼륨 토폴로지 같은 배치 제약도 적용한다.

Kubernetes v1.38.0에서 컨테이너별 requests만 사용하면, 리소스마다 초기화 단계와 정상 실행 단계의 요청량 중 최댓값을 선택한다. 일반 init 컨테이너는 순서대로 실행되고, 이미 시작한 재시작 가능 init 컨테이너(native sidecar)는 다음 단계에도 요청량을 더한다.

| 실행 단계 | 동시에 실행되는 컨테이너 | CPU 요청량 합계 |
|---|---|---:|
| 사이드카 시작 | 사이드카 `100m` | `100m` |
| 일반 init 실행 | 사이드카 `100m` + 일반 init `400m` | `500m` |
| 초기화 완료 | 사이드카 `100m` + 앱 `200m` | `300m` |

할당 가능량에서 기존 Pod의 요청량을 뺀 값이 `450m`인 노드에 배치해 보자. 정상 실행에는 `300m`면 충분하지만 초기화할 때 `500m`가 필요해 배치할 수 없다.

같은 컨테이너를 두고 **초기화 순서만** 바꾸면 어떻게 될까? Kubernetes v1.38.0의 `PodRequests` 계산 결과다.

```text
사이드카 먼저
100 → 100 + 400 → 100 + 200
최대 500m  →  배치 불가

일반 init 먼저
400 → 100 → 100 + 200
최대 400m  →  CPU 조건 통과
```

둘째 경우에는 일반 init이 끝난 뒤 사이드카를 시작한다. 초기화 과정에 사이드카의 네트워크나 로그 수집이 필요하면 이 순서를 바꿀 수 없다.

Pod 단위 CPU 요청량을 명시하면 그 값이 컨테이너 합산보다 우선하고, Pod 오버헤드는 마지막에 더한다. 예를 들어 오버헤드가 `30m`면 위 두 결과는 각각 `530m`, `430m`다. 여기에 Pod 단위 요청량을 `600m`로 지정하면 두 경우 모두 `630m`가 된다.

#### CPU가 남아 있는데 두 번째 Pod를 배치하지 못하는 경우

주문 서비스 첫 Pod는 가용 영역(Availability Zone, AZ) `AZ-a`에 있다. 영역마다 노드 하나가 있고 각 노드의 할당 가능 CPU는 `1000m`이다. 두 Pod는 각각 `100m`를 요청하므로 AZ-a에는 `900m`가 남는다. 아래 설정을 Deployment의 `spec.template.spec`에 넣고, Pod 템플릿의 라벨에 `app: orders`를 둔다.

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    minDomains: 2
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: orders
```

Kubernetes v1.38.0의 자원과 영역 분산 필터에 같은 두 번째 Pod를 넣고, 대상 영역과 `minDomains`만 바꿨다. 영역 간 차이를 계산할 때는 새 Pod를 추가한 뒤의 해당 영역 Pod 수에서 **추가 전의 비교 최솟값**을 뺀다.

| 영역 · `minDomains` | 최솟값 | 배치 가능 영역 |
| --- | ---: | --- |
| AZ-a만 · 생략 | 1 | AZ-a · 차이 1 |
| AZ-a만 · `2` | 0 | 없음 · AZ-a의 차이 2 |
| AZ-a와 AZ-b · `2` | 0 | AZ-b · 차이 1 |

모든 행에서 CPU 검사는 통과했다. 두 번째 행에서는 후보 영역 수가 `minDomains`보다 작아 스케줄러가 최솟값을 0으로 잡는다. AZ-a에 두 번째 Pod를 놓으면 `2 - 0 = 2`라서 `maxSkew: 1` 조건에 걸린다. CPU가 충분한데 Pending이면 `FailedScheduling` 이벤트에서 자원 부족과 영역 분산 제약을 구별한다.

### QoS 클래스 결정 규칙

Kubernetes는 CPU와 메모리 설정으로 Pod의 서비스 품질(Quality of Service, QoS) 클래스를 정한다. 컨테이너별로 설정했다면 초기화 컨테이너도 포함해 확인한다. `Guaranteed`를 받으려면 모든 컨테이너에서 두 자원의 요청량과 한도가 각각 같은 양수여야 한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 13
    nodeSpacing: 12
    diagramPadding: 5
---
flowchart TB
    accTitle: 컨테이너별 CPU와 메모리 설정에 따른 Pod QoS
    accDescr: 모든 컨테이너에서 CPU와 메모리 각각의 요청량과 한도가 같은 양수면 Guaranteed다. 이 조건을 충족하지 못해도 CPU나 메모리 요청량 또는 한도 중 하나가 양수면 Burstable이다. 그런 값이 하나도 없으면 BestEffort다.
    A{"모든 컨테이너에서<br/>요청과 한도가 같은 양수?"}
    A -->|예| B["Guaranteed"]
    A -->|아니요| C{"양수인 값이 있나?"}
    C -->|예| D["Burstable"]
    C -->|아니요| E["BestEffort"]
```

#### Pod 전체에 자원을 지정한 경우

Pod 단위 자원(`spec.resources`)은 Kubernetes v1.38에서 정식 기능이 됐다. Pod 단위에 CPU나 메모리를 지정하면 그 수준의 값으로 QoS를 판정한다.

앱 한 개의 CPU 요청량과 한도는 `100m`와 `200m`, 메모리는 `64Mi`와 `128Mi`다. 컨테이너는 그대로 두고 v1.38.0의 Pod 생성 단계에서 Pod 단위 설정만 바꿨다. 표에 기입한 값은 요청량과 한도에 똑같이 지정했다.

| Pod CPU | Pod 메모리 | QoS |
|---|---|---|
| 모두 생략 | 모두 생략 | Burstable |
| `500m` | `256Mi` | Guaranteed |

첫 행에서 `resources: {}`처럼 빈 설정만 넣어도 컨테이너 기준으로 계산한다. 둘째 행은 Pod 전체의 CPU와 메모리가 각각 같은 양수로 설정됐기 때문에 Guaranteed다. 생성 뒤에는 [[#In-place Pod Resize|제자리 크기 조정]]으로 이 클래스를 바꿀 수 없다.

#### 메모리가 부족하면 BestEffort부터 내릴까?

kubelet은 요청량을 초과했는지, 우선순위(Priority)가 낮은지, 요청량을 몇 바이트 초과했는지를 차례로 비교한다. v1.38.0의 메모리 압박 시 정렬 함수에 다음 두 Pod를 넣었다.

| Pod | 요청 → 사용 | 초과량 |
|---|---|---:|
| A · BestEffort | 0 → 100Mi | 100Mi |
| B · Burstable | 200Mi → 240Mi | 40Mi |

두 Pod 모두 요청량을 초과했다. B의 우선순위를 0으로 두고 A의 우선순위만 바꿨다.

| A 우선순위 | 먼저 선택 | 이유 |
|---:|---|---|
| 100 | B | B의 우선순위가 더 낮음 |
| 0 | A | 동순위에서 A의 초과량이 더 큼 |

초과량은 절대 크기로 비교한다. 동순위에서 `20Mi` 요청에 `60Mi`를 쓰는 Pod보다 `500Mi` 요청에 `600Mi`를 쓰는 Pod가 먼저 선택됐다. 각각 `40Mi`, `100Mi`를 초과했기 때문이다. 디스크가 부족할 때는 해당 저장소의 사용량과 요청량 등 그 자원에 맞는 기준을 적용한다.

### 네임스페이스 단위 가드레일

두 설정을 같은 실습 전용 네임스페이스에 둔다. 기본값과 총량 제한은 그 안의 다른 앱에도 영향을 준다.

CPU 입력을 모두 생략한 컨테이너 하나를 만들면 `LimitRange`가 요청량 `100m`, 한도 `500m`를 채운다. `ResourceQuota`는 채워진 값을 포함해 전체 요청량과 한도가 팀의 상한 안에 드는지 검사한다.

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

#### Pod의 CPU 요청량과 한도 중 하나만 지정한 경우

Kubernetes v1.38.0에서 일반 컨테이너 `orders`의 CPU 입력만 바꿨다. Pod 기본값 함수, 위 `LimitRange`의 주입, 생성 검증 순으로 실행했다. 메모리는 입력에서 생략해 세 경우 모두 `128Mi` 요청과 `512Mi` 한도가 채워졌다.

| 처음 설정한 CPU | 채워진 요청량 / 한도 | 생성 검증 |
|---|---|---|
| 둘 다 생략 | `100m` / `500m` | 통과 |
| 한도만 `600m` | `600m` / `600m` | 통과 |
| 요청량만 `600m` | `600m` / `500m` | 거부. 요청량이 한도 초과 |

한도만 있으면 Pod의 기본값 처리에서 먼저 같은 요청량을 채운다. `LimitRange`는 여전히 비어 있는 항목을 채우므로 두 번째 행의 요청량에도 `100m`를 덮어쓰지 않는다. `LimitRange`로 개별 값의 하한·상한을 강제하려면 `min`·`max`도 지정한다. 기본값은 이후 생성하는 Pod에 적용된다.

#### 같은 600m 한도인데 한쪽만 거부되는 이유

위 설정에서 `requests.cpu` 상한은 20 CPU, 즉 `20,000m`다. 이미 `19,500m`를 요청했고 메모리와 CPU 한도에는 여유가 있다. 컨테이너가 하나인 Pod에 CPU 한도만 적고 v1.38.0의 생성 검증과 할당량 검사를 실행했다.

| `600m`를 적은 위치 | 추가 요청 | 검사 결과 |
|---|---:|---|
| 컨테이너 한도 | 600m | 20,100m로 거부 |
| Pod 전체 한도 | 100m | 19,600m로 허용 |

첫 행에서는 앞에서 본 대로 컨테이너 한도에서 요청량을 복사했다. 두 번째 행의 `spec.resources.limits.cpu`는 **Pod 전체의 한도**다. 개별 컨테이너의 CPU 설정은 비어 있어 `LimitRange`가 요청량 `100m`와 한도 `500m`를 넣었다. 그런 뒤 Pod 단위 요청량이 비어 있어 컨테이너 요청량 합계인 `100m`를 사용했다.

각 행은 기존 요청량 `19,500m`에서 출발했다. 거부된 요청은 사용량에 더해지지 않는다.

이번에는 `19,400m`에서 두 Pod를 **하나씩 이어서** 요청한다. 첫 요청이 승인된 뒤 갱신한 사용량을 두 번째 검사에 넘겼다. 남은 `600m`는 두 Pod를 함께 받기에는 부족하다.

| 먼저 요청한 Pod | 승인 뒤 합계 | 다음 요청 |
|---|---:|---|
| 컨테이너 한도 | 20,000m | 100m 거부 |
| Pod 전체 한도 | 19,500m | 600m 거부 |

처음 요청량이 `19,300m`면 어느 쪽부터 시작해도 둘 다 허용되고 합계는 정확히 `20,000m`다.

#### 삭제 중인 Pod는 할당량에서 언제 빠질까?

`pods`는 주로 실행이 끝나지 않은 Pod를 세고 `count/pods`는 API에 남은 모든 Pod 오브젝트를 센다. 다음은 CPU 요청량 `100m`인 Pod가 API에 남아 있을 때 v1.38.0의 할당량 계산 함수가 반환한 값이다.

| 상태 | `pods` | CPU | 객체 수 |
|---|---:|---:|---:|
| Running | 1 | 100m | 1 |
| Succeeded | 0 | 0 | 1 |
| Failed | 0 | 0 | 1 |

노드와 연락이 끊겨 **삭제를 요청했는데도 Running으로 남는 경우**에는 별도의 시간 조건이 있다. 시각 0초에 삭제를 요청했고 유예 시간이 30초라고 하자.

```text
삭제 요청             0초
deletionTimestamp    30초
추가로 더할 유예      30초
비교 기준       30 + 30 = 60초
```

API 서버는 삭제 요청 시각에 유예를 더해 `deletionTimestamp`를 정한다. 할당량 계산 함수의 기준은 `deletionTimestamp + deletionGracePeriodSeconds`다. 현재 시각이 이 기준을 **지나야** 집계에서 뺀다. 가상 시계를 30초, 60초로 옮겨도 `pods`는 1이었다. 61초에는 `pods`와 CPU 요청량이 0으로 바뀌고 `count/pods`만 1이었다.

이 계산은 컨테이너의 종료 유예를 늘리지 않는다. 실제 할당량 표시가 바뀌는 때는 컨트롤러가 다시 집계한 시점에 달려 있다. Pod가 먼저 종료 상태에 도달하면 위 표대로 실행 자원 집계에서 빠진다.

할당량의 `Terminating` 범위도 이름에 주의한다. 이는 `spec.activeDeadlineSeconds`로 실행 기한을 둔 Pod를 고른다. 기한을 둔 실행 중 Pod는 삭제를 요청하기 전부터 해당하고, 기한을 생략한 위 예시는 삭제 도중에도 `NotTerminating`에 속한다.

### In-place Pod Resize

제자리 크기 조정(in-place resize)은 Pod를 유지하면서 CPU·메모리 설정을 변경한다. 컨테이너별 자원 조정은 Kubernetes v1.35, Pod 전체의 자원 조정은 v1.38에서 정식 기능이 됐다.

- 컨테이너별 설정은 `spec.containers[*].resources`와 `status.containerStatuses[*].resources`를 대조한다. 자원별 `resizePolicy[*].restartPolicy`가 `NotRequired`면 재시작 없이 변경할 수 있고, `RestartContainer`면 같은 Pod 안에서 컨테이너를 재시작한다.
- Pod 단위 설정은 원하는 값 `spec.resources`, kubelet이 할당한 요청량 `status.allocatedResources`, 실제 반영한 값 `status.resources`를 대조한다. 뒤의 두 필드는 Pod 오버헤드까지 포함한다.

#### CPU 요청량을 줄였는데 다음 Pod가 대기하는 경우

노드의 할당 가능량은 `1000m`다. 실행 중인 Pod 하나의 CPU 요청량을 `600m`에서 `400m`로 줄인다. 오버헤드는 계속 `30m`이고 새 Pod는 총 `450m`가 필요하다. Kubernetes v1.38.0의 스케줄러에 다음 상태를 차례로 넣었다. 표의 단위는 모두 `m`이다.

| 목표 | 할당 | 반영 | 배치 계산에 쓰는 양 |
|---:|---:|---:|---:|
| 600 | 630 | 630 | 630 |
| 400 | 630 | 630 | 630 |
| 400 | 430 | 630 | 630 |
| 400 | 430 | 430 | 430 |

이 경우 스케줄러는 `목표 + 오버헤드`, 할당량, 반영량 중 가장 큰 값을 쓴다. 셋째 행까지는 `1000 − 630 = 370m`만 남아 새 Pod가 CPU 검사에서 탈락한다. 마지막 행에서는 `570m`가 남아 통과한다. 상태 갱신 주기에 따라 중간 행은 보이지 않을 수 있다.

같은 Pod를 네임스페이스 할당량(`ResourceQuota`) 계산에 넣어도 `requests.cpu`에 잡힌 양은 마지막 열과 같았다. 반면 복제본 수를 조절하는 [[오토스케일링#요청량을 줄인 직후 HPA와 스케줄러가 보는 값|수평 오토스케일러(HPA)의 CPU 사용률 계산]]은 둘째 행부터 새 목표 `400m`를 분모로 쓴다.

반대로 늘릴 때는 대기 사유를 본다. 현재 할당과 반영이 둘 다 `430m`일 때 `PodResizePending`의 사유가 `Deferred`라면 목표 요청량 `600m`와 오버헤드를 합친 `630m`를 계산에 반영했다. 목표가 `1200m`이고 이 노드에서 적용할 수 없는 `Infeasible`이면 목표를 제외하고 기존 `430m`만 반영했다.

## 실무 관점
### CPU 한도만 적으면 어떻게 배치될까?

컨테이너 하나에 `limits.cpu: 500m`만 적으면 Kubernetes가 같은 요청량을 채운다. 첫 예시처럼 초기화 작업과 오버헤드가 없을 때, 노드에 최소 `500m`가 남아야 CPU 검사를 통과한다. 추가 기본값이 없다면 메모리 설정은 비어 있어 QoS는 **Burstable**이다. [[#Pod의 CPU 요청량과 한도 중 하나만 지정한 경우|앞의 LimitRange]]를 적용하면 메모리에도 값이 들어간다. 생성된 Pod의 `spec.containers[].resources`와 `status.qosClass`를 확인한다.

- 1분 평균 사용량이 한도 아래여도 [[#Q. 평균 CPU 사용률이 낮아도 왜 스로틀링이 생길까?|CPU 할당 주기마다 대기가 생기는지]] 살핀다.
- 수직 오토스케일러(VPA)가 요청량을 바꾸면 [[오토스케일링#Q. VPA가 CPU 요청량만 바꿨는데 왜 HPA가 복제본을 줄일까?|같은 부하에서도 HPA가 보는 사용률]]이 달라진다. 트래픽에 맞춰 확장하려면 초당 요청 수(requests per second, RPS)를 검토한다. 파드당 CPU 사용량 자체를 기준으로 삼으려면 `AverageValue`를 쓸 수 있다.

### JVM heap 밖의 메모리와 메모리 볼륨

`emptyDir.medium: Memory`에 쓰는 파일은 메모리 기반 파일 시스템(tmpfs)에 저장된다. kubelet은 이를 컨테이너 메모리로 집계한다. JVM 힙에 여유가 있어도 직접 버퍼, 스레드 스택, 그 밖의 네이티브 메모리와 파일이 한도를 함께 소진할 수 있다.

Java GC는 이 파일을 지우지 않는다. 실패한 업로드·압축 작업도 임시 파일을 정리하고 힙과 파일을 동시에 쓸 때의 합계로 `sizeLimit`을 정한다. 이 상한을 생략하면 볼륨이 Pod 메모리 한도까지 자랄 수 있고, 메모리 한도도 없으면 노드 메모리를 고갈시킬 수 있다.

### 노드의 스왑 사용과 컨테이너의 스왑 사용을 구분한다

Kubernetes v1.38의 Linux 노드에서 `failSwapOn: false`는 스왑이 있는 노드에서 kubelet이 시작하도록 허용하는 설정이다. 워크로드의 스왑 사용은 `memorySwap.swapBehavior`가 제어하고 기본값은 `NoSwap`이다. 이 조합에서는 노드 서비스가 스왑을 쓸 수 있어도 Kubernetes 워크로드에는 허용되지 않는다.

v1.38의 `WorkloadControlledSwap`은 기본으로 꺼진 알파 기능이다. 이 정책을 쓰려면 API 서버와 대상 노드의 kubelet에서 기능 게이트를 켜고, 노드의 `swapBehavior`도 이 값으로 지정한다. 이 노드에서는 컨테이너나 Pod에 `limits.swap`을 정해 사용을 허용한다. `requests.swap`은 API 검증에서 거부된다.

`LimitedSwap`을 사용할 때는 노드와 컨테이너의 스왑 지표를 구분해 본다. 메모리 압박에서 지연이 늘었다면 OOM과 재시작 횟수 외에도 kubelet이 노출하는 컨테이너 스왑 사용량과 애플리케이션 지연을 함께 확인한다.

### 노드 메모리 압박의 대기 시간과 종료 유예

kubelet은 메모리 압박이 언제부터 지속됐는지로 축출을 시작할 시점을 판단한다. 축출을 결정한 뒤 Pod에 줄 종료 유예는 따로 계산한다. Kubernetes v1.38.0의 kubelet 테스트에서 가용 메모리의 soft 임계값을 `2Gi`, 유지 시간을 2분, 종료 유예 상한을 5초로 두었다. 즉시 판단하는 hard 임계값은 `1Gi`였다.

| 노드의 메모리 관측 | 해당 관측에서 내린 축출 판단 | 종료 호출에 넘긴 유예 |
|---|---|---:|
| 처음 `1500Mi`를 관측 | 지속 시간 확인 중 | 없음 |
| 3분 뒤에도 `1500Mi` | soft 임계값으로 축출 | 5초 |
| 회복 후 `500Mi`를 관측 | hard 임계값으로 바로 축출 | 1초 |

soft 임계값의 2분은 **축출 전** 기다리는 시간이다. 그 뒤 적용하는 종료 유예는 kubelet 상한과 Pod에 지정된 종료 유예 중 작은 값이다. hard의 1초는 v1.38.0 코드가 종료 작업에 전달한 값이다. 노드 압박으로 하는 축출에는 API의 중단 예산(PDB) 검사 경로가 적용되지 않는다. 원인을 조사할 때는 `Evicted` 이벤트와 노드의 자원 상태를 함께 확인한다.

### 메모리가 남아 있어도 디스크 사용량 때문에 축출될 수 있다

디스크 기반 `emptyDir`, 컨테이너의 쓰기 레이어와 로그는 `ephemeral-storage`로 집계한다. Kubernetes v1.38에서 kubelet이 이 자원을 측정하면 다음 경우에 Pod를 축출 대상으로 표시한다.

- 한 컨테이너의 쓰기 레이어와 로그 합계가 해당 컨테이너의 한도를 넘었다.
- 전체 컨테이너의 사용량과 `emptyDir` 합계가 Pod의 합산 한도를 넘었다.

파일을 쓰는 순간에 차단하는 방식은 아니다. 지원하지 않는 파일 시스템 배치에서는 집계가 부정확할 수 있고, 디렉터리를 주기적으로 훑으면 이미 삭제했어도 열린 파일의 점유량을 놓칠 수 있다. 공간이 돌아오지 않으면 열린 파일 핸들과 실제 파일 시스템 사용량을 확인한다.

## 심화 Q&A

### Q. CPU 요청량과 한도는 언제 같게 둘까?
배치할 때부터 피크에 필요한 용량을 계산에 넣고 싶다면 요청량과 한도를 피크에 맞출 수 있다. CPU를 평소 `200m`, 짧은 피크에 `600m` 쓰는 앱 하나를 생각해 보자. 초기화 작업이나 Pod 오버헤드는 없다.

| 요청량 | 한도 | 배치와 실행에 미치는 영향 |
|---:|---:|---|
| 200m | 200m | 노드에 여유가 있어도 피크 때 제한될 수 있음 |
| 600m | 600m | 배치할 때부터 600m가 필요함 |
| 200m | 600m | 200m로 배치할 수 있어 여러 Pod의 피크가 겹칠 때 경합할 수 있음 |

CPU 한 쌍만 보고 Pod의 QoS를 정할 수는 없다. 메모리와 다른 컨테이너의 설정도 확인한다. 지연이 중요한 업무라면 실제 피크의 스로틀링·대기와 노드 여유를 측정하고, 복제와 장애 분산은 별도로 설계한다.

### Q. 메모리 limits 초과가 OOMKill로 이어지는 이유와 예외는 무엇인가?
커널이 페이지를 회수해도 새 할당을 충족할 수 없으면 메모리 부족(Out of Memory, OOM)으로 cgroup 안의 프로세스를 종료할 수 있다. 회수에 성공하면 한도에 닿아도 계속 실행할 수 있다.

종료 코드 137은 `SIGKILL`로 종료됐을 때도 보인다. OOM 여부는 컨테이너의 `reason: OOMKilled`와 커널·cgroup 이벤트를 함께 확인한다.

### Q. 평균 CPU 사용률이 낮아도 왜 스로틀링이 생길까?
평균 사용률을 구하는 구간보다 커널이 CPU 시간을 배분하는 주기가 훨씬 짧기 때문이다. Linux에서 할당 주기 100ms, 한도 `500m`, 별도 버스트 허용량이 없다고 하자. 한 주기에 허용된 CPU 시간은 `100ms × 0.5 = 50ms`다. 두 코어에서 스레드가 동시에 실행되는 이상적인 예다.

```text
시간(ms)  0    25            100
코어 1    |실행|     대기      |
코어 2    |실행|     대기      |

CPU 시간     25 + 25 = 50ms
남은 대기   100 − 25 = 75ms
```

벽시계로 25ms가 지나면 한 주기의 예산을 다 쓸 수 있다. 이때 요청이 남아 있으면 다음 주기까지 기다릴 수 있다. 요청이 느렸던 구간에서 같은 컨테이너의 cAdvisor 카운터 두 개를 비교해 보자.

- 전체 주기 수는 `container_cpu_cfs_periods_total`에 쌓인다.
- 실행이 제한된 주기 수는 `container_cpu_cfs_throttled_periods_total`에 쌓인다.

컨테이너가 재시작하지 않았고 두 카운터가 초기화되지 않았다고 가정한다.

| 누적 카운터 | 시작 | 끝 | 증가분 |
|---|---:|---:|---:|
| 전체 주기 | 1,000 | 1,100 | 100 |
| 제한된 주기 | 50 | 70 | 20 |

이 구간에서는 100주기 중 20주기(20%)에 실행 제한이 있었다. **총 몇 초 동안 제한됐을까?**

두 개의 가상 표본에 위 주기 수를 넣고 누적 제한 시간만 달리해 cAdvisor 0.61.0 지표 생성기에 넘겼다. `container_cpu_cfs_throttled_seconds_total`은 한쪽에서 3초에서 3.20초로, 다른 쪽에서 3초에서 4.25초로 늘었다. 같은 20%라도 제한 시간 증가분은 0.20초와 1.25초로 다르다. 이 값은 컨테이너 단위이므로 개별 요청의 지연은 같은 구간의 요청 기록에서 확인한다.

### Q. In-place Pod Resize에서 QoS와 실제 적용 여부를 어떻게 확인하는가?
API는 크기를 바꿔도 기존 QoS가 유지되는지 검사한다. 검증을 통과한 뒤에는 Pod 상태에서 실제 자원이 바뀌었는지 따로 확인한다. 앞의 [[#Pod 전체에 자원을 지정한 경우|Pod 전체에 CPU와 메모리를 지정해 Guaranteed가 된 예]]에서 Pod CPU 요청량과 한도는 모두 `500m`다. Kubernetes v1.38.0의 크기 조정 검증기에 두 변경을 넣었다.

| CPU 요청량 | CPU 한도 | API 검증 |
|---|---|---|
| 400m | 500m | QoS 변경으로 거부 |
| 400m | 400m | 통과 |

첫 행은 요청량이 한도 안에 들어와도 Guaranteed 조건을 잃는다. 둘째 행은 API가 변경을 허용한다. 이후에는 `observedGeneration`과 크기 조정 조건을 읽고 [[#In-place Pod Resize|실제 반영된 자원]]을 확인한다.

### Q. VPA 추천을 적용하면 기존 Pod가 교체될 수도 있나?

VPA 1.8.1에서 `Recreate`는 Pod를 교체하고, `InPlaceOrRecreate`도 제자리 변경이 불가능하면 Pod를 교체할 수 있다. 예를 들어 CPU와 메모리 설정이 전혀 없는 BestEffort Pod에 `150m` 요청량을 추가하면 Burstable로 바뀐다. 이 입력은 v1.38.0의 제자리 변경 검증에서 거부됐다.

`Off`에서는 추천값에 하한(`minAllowed`)을 둬도 기존 Pod에 자동으로 적용되지 않는다. 먼저 새 Pod가 받을 요청량과 QoS를 확인한다. 교체를 허용할 수 없다면 [[오토스케일링#VPA (Vertical Pod Autoscaler)|InPlace의 기능 게이트와 실패 시 동작]]도 확인한다.

### Q. ResourceQuota를 적용한 뒤 Pod가 생성되지 않으면 무엇부터 볼까?
먼저 Pod가 API에서 거부됐는지, 생성된 뒤 `Pending`인지 구분한다. 할당량 위반은 생성 요청에 HTTP 403이 돌아온다. Deployment 자체가 생성돼도 하위 Pod는 거부될 수 있다. 이미 만들어진 Pod가 `Pending`이면 스케줄러가 보고한 배치 조건도 확인한다.

거부된 경우 같은 네임스페이스에서 `kubectl describe quota`의 사용량·상한을 API 오류의 `must specify`·`exceeded quota`와 대조한다. CPU·메모리 요청량을 생략하면 한도에서 복사되거나 LimitRange가 채울 수 있다. 기본값을 반영한 뒤에도 필수 값이 비었거나 요청량이 한도보다 높은지 확인한다.

`orders-worker`와 `export-job`의 Pod가 같은 네임스페이스에서 각각 CPU `100m`를 요청했다. `count/pods` 상한이 2라면 내보내기 완료 뒤 언제 새 Pod를 만들 수 있을까? Kubernetes v1.38.0의 할당량 집계 결과다.

| 시점 | `pods` | CPU 요청 | 객체 수 |
|---|---:|---:|---:|
| 둘 다 실행 중 | 2 | 200m | 2 |
| 내보내기 성공 | 1 | 100m | 2 |
| 완료 Pod 삭제 후 | 1 | 100m | 1 |

두 번째 행에서는 **완료된 Pod도 `count/pods`에 포함**된다. 마지막 행에 이르러야 이 상한에 자리가 생긴다. [[배포 전략 Blue-Green Canary Rolling#종료 중인 Pod 때문에 새 Pod를 만들 수 없는 경우|배포 중 종료 유예가 할당량을 차지하는 예]]에서도 실제 남은 Pod 수와 사용량을 대조한다.

## 관련 개념
- [Kubernetes 프로브와 안전한 종료](Kubernetes%20프로브와%20안전한%20종료.md)
- [Kubernetes 핵심 오브젝트](Kubernetes%20핵심%20오브젝트.md)
- [오토스케일링](오토스케일링.md) — CPU 요청량을 바꾸면 HPA의 사용률 분모와 복제본 계산이 어떻게 달라지는지 본다.
- [런타임 데이터 영역](../../Java/JVM과%20메모리%20관리/런타임%20데이터%20영역.md) — 컨테이너의 메모리 사용량과 힙 점유량이 다르다면 힙 밖에서 쓰는 공간을 살펴본다.

## 참고 자료

### CPU·메모리 제어와 Pod 배치

- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — v1.38의 CPU·메모리 단위, Pod 단위 자원과 메모리 기반 `emptyDir` 집계.
- [Kubernetes v1.38.0 수량 파서](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apimachinery/pkg/api/resource/quantity.go) — 십진 접두사와 이진 접두사.
- [Linux CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html) — Linux의 CPU 시간 할당량, 주기와 스로틀링.
- [cAdvisor 0.61.0의 Prometheus 지표](https://github.com/google/cadvisor/blob/v0.61.0/lib/metrics/prometheus.go#L209-L253) — CFS 전체 주기, 제한된 주기와 제한된 시간의 카운터.
- [Kubernetes v1.38.0 Pod 리소스 계산](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/component-helpers/resource/helpers.go) — `PodRequests`와 `AggregateContainerRequests`의 init·사이드카 합산, Pod 단위 요청량과 크기 조정 중 오버헤드 처리.
- [Kubernetes v1.38.0 스케줄러 자원 계산](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/scheduler/framework/types.go#L1379-L1395) · [CPU 적합성 검사](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/scheduler/framework/plugins/noderesources/fit.go) — 배치된 Pod의 할당·반영 상태를 고려하는 조건.
- [Kubernetes Pod 토폴로지 분산](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/#spread-constraint-definition) — 후보 영역 수, `minDomains`, `maxSkew`와 `DoNotSchedule`.

### QoS 판정과 리소스 변경

- [Kubernetes Pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — v1.38의 Pod 단위 판정과 MemoryQoS 선택 설정.
- [Kubernetes v1.38.0 QoS 판정 구현](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/v1/helper/qos/qos.go#L37-L151) — Pod 수준 값 우선, 빈 설정이면 컨테이너 기준으로 판정.
- [Kubernetes v1.38.0 기능 게이트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/features/kube_features.go) — `PodLevelResources`와 빈 Pod 수준 리소스 처리의 버전별 활성화.
- [Kubernetes In-place resize](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/) — v1.35의 컨테이너 단위 정식 전환, v1.38의 QoS와 재시작 정책.
- [Pod 단위 크기 조정](https://kubernetes.io/docs/tasks/configure-pod-container/resize-pod-resources/) · [v1.38.0 API 검증](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/validation/validation.go#L6677-L6704) — v1.38의 Pod 단위 정식 전환, 할당·적용 상태와 QoS 변경 제한.
- [VPA 1.8.1 API](https://raw.githubusercontent.com/kubernetes/autoscaler/vertical-pod-autoscaler-1.8.1/vertical-pod-autoscaler/docs/api.md) — 제자리 변경과 축출을 제어하는 `updateMode`.

### 기본값과 네임스페이스 할당량

- [네임스페이스 CPU 기본값](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/) — Kubernetes v1.38 일반 컨테이너 CPU/메모리 requests/limits 기본값 주입.
- [LimitRange admission](https://kubernetes.io/docs/concepts/policy/limit-range/#limitrange-and-admission-checks-for-pods) — Kubernetes v1.38의 admission 기본값, requests/limits 충돌과 기존 Pod에 대한 적용 범위.
- [Kubernetes v1.38.0의 Pod 기본값](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/v1/defaults.go#L164-L197) · [LimitRange 기본값 주입](https://github.com/kubernetes/kubernetes/blob/v1.38.0/plugin/pkg/admission/limitranger/admission.go#L546-L564) — 컨테이너에 한도만 명시했을 때 요청량을 복사하는 단계와 남은 필드의 주입.
- [v1.38.0 Pod 생성 처리](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/registry/core/pod/strategy.go#L80-L105) · [Pod 단위 기본값 계산](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/api/pod/util.go#L1752-L1939) — 컨테이너별 설정을 채운 뒤 Pod 요청량과 한도를 산출하는 순서.
- [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) — Kubernetes v1.38의 quota 위반 403, Deployment의 Pod 생성, Pod 객체 수와 범위 조건.
- [Kubernetes v1.38.0 Pod quota 계산](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/quota/v1/evaluator/core/pods.go) — 오브젝트 수, 완료·삭제 중 사용량, 크기 조정 중 상태를 반영한 요청량, `Terminating` 범위 판정.
- [v1.38.0 삭제 예정 시각](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apiserver/pkg/registry/rest/delete.go#L154-L166) · [할당량 집계 제외 조건](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/quota/v1/evaluator/core/pods.go#L537-L556) — 유예를 적용하는 두 시점.
- [v1.38.0 할당량 검사](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apiserver/pkg/admission/plugin/resourcequota/controller.go#L413-L633) — 기존 사용량과 추가 요청의 합계, 거부 응답.

### 스왑과 노드 압박에 따른 축출

- [Kubernetes Swap Memory Management](https://kubernetes.io/docs/concepts/cluster-administration/swap-memory-management/) — Kubernetes v1.38 Linux의 `failSwapOn`, `NoSwap` 기본값, `LimitedSwap`, `WorkloadControlledSwap`의 게이트와 한도.
- [Kubernetes Node pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction) — v1.38의 메모리 압박 시 요청량 초과, 우선순위, 초과 사용량에 따른 축출 순서.
- [Kubernetes v1.38.0 kubelet 축출 비교](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/eviction/helpers.go#L693-L747) — 메모리 사용량과 요청량의 차이 비교.
- [Kubernetes v1.38.0 메모리 압박 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/eviction/eviction_manager_test.go#L651-L832) · [축출 처리](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/eviction/eviction_manager.go#L431-L454) — 임계 지속 시간, 종료 유예와 Pod 상태.
- [Kubernetes Local ephemeral storage](https://kubernetes.io/docs/concepts/storage/ephemeral-storage/) — Kubernetes v1.38의 ephemeral storage 집계·한도·축출·파일 시스템 배치·열린 삭제 파일 스캔 제약.
