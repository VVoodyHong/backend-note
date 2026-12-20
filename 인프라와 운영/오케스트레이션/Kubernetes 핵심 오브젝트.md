---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "container-orchestration", "deployment", "statefulset", "devops"]
aliases: ["쿠버네티스 오브젝트", "K8s", "Pod", "Deployment", "StatefulSet", "DaemonSet", "CronJob"]
updated: 2026-12-20
---

# Kubernetes 핵심 오브젝트

## 핵심 정의
Kubernetes 오브젝트(Object)는 클러스터가 관리하는 대상을 API에 기록한 것이다. 주문 API를 실행할 단위인 Pod를 두 개 유지하려면 Deployment에 원하는 복제본 수를 적는다. 한 개가 사라지면 [[#컨트롤 루프|컨트롤러가 부족한 수를 다시 채운다]].

- `apiVersion`·`kind`·`metadata`로 API 버전, 종류, 이름 등을 식별한다.
- Deployment의 `spec`에는 원하는 상태를 적고, `status`에서는 컨트롤러가 관찰한 상태를 읽는다. [[#새 Pod의 IP는 보이는데 포트가 비어 있다면|두 Pod가 모두 준비돼도 하나만 요청을 받는 경우]]에는 Service가 각 Pod의 포트를 찾았는지 확인한다.
- ConfigMap이나 Secret처럼 설정을 담는 오브젝트는 `data` 같은 필드에 값을 넣는다.

## 동작 원리 / 구조

### Deployment로 만든 Pod를 연결하는 오브젝트

주문 API의 Pod 두 개에 모두 `app=api` 라벨을 붙였다. **누가 두 개를 유지하는지**는 실선을, **어떤 Pod가 요청 대상인지**는 Service에서 시작하는 점선을 따라가면 된다.

```mermaid
flowchart TD
    accTitle: Deployment의 Pod 소유 관계와 Service의 선택 기준
    accDescr: Deployment와 ReplicaSet이 Pod 개수를 유지한다. Service는 소유자와 별개로 라벨이 맞는 Pod를 선택하고 Pod는 설정을 참조한다.
    Deploy[Deployment] -->|관리| RS[ReplicaSet]
    RS -->|개수 유지| Pod["Pod<br/>라벨 app=api"]
    Svc["Service<br/>셀렉터 app=api"] -.선택 기준.-> Pod
    Pod -.설정 참조.-> Config["ConfigMap / Secret"]
```

**Pod**는 컨테이너 하나 이상이 IP를 공유하는 최소 배포 단위다. 같은 볼륨을 마운트하면 파일도 공유할 수 있다. 컨테이너가 종료되면 노드의 kubelet이 재시작 정책을 보고 같은 Pod 안에서 다시 실행할 수 있다.

Pod 자체가 사라지면 **ReplicaSet**이 대체 Pod를 만든다. **Deployment**는 이 ReplicaSet을 관리한다. 새 이미지로 배포할 때는 새 ReplicaSet의 복제본을 늘리고 이전 ReplicaSet의 복제본을 줄인다. 이전 Pod의 이름이나 로컬 파일이 새 Pod로 이어진다고 가정하면 안 된다.

**Service**는 접속할 이름과 포트를 제공한다. EndpointSlice 컨트롤러는 Service의 선택 조건(selector)과 라벨이 맞는 Pod를 찾아 주소·포트·준비 상태를 EndpointSlice에 기록한다. Service가 선택한 Pod는 서로 다른 ReplicaSet에 속할 수도 있다.

### 컨트롤 루프

컨트롤러가 원하는 상태와 관찰한 상태의 차이를 반복해서 줄이는 과정을 조정 루프(reconciliation loop)라고 한다. 한 ReplicaSet이 Pod 두 개를 유지하는 동안 하나를 삭제했다. 두 Pod 모두 처음에는 Ready였고, 컨트롤러가 각 변화를 관찰한 직후의 값이다.

| 관찰 시점 | 활성 Pod | Ready | ReplicaSet의 판단 |
|---|---:|---:|---|
| 삭제 전 | 2 | 2 | 유지 |
| 하나가 사라짐 | 1 | 1 | 하나 생성 |
| 새 Pod 준비 중 | 2 | 1 | 유지 |
| 새 Pod 준비 완료 | 2 | 2 | 유지 |

교체 중에는 활성 Pod 두 개 중 하나만 Ready다. ReplicaSet은 활성 Pod가 목표만큼 있으므로 추가로 만들지 않는다. 준비가 오래 걸리면 [[Kubernetes 프로브와 안전한 종료#READY가 1/1인데 Service가 요청을 보내지 않는 경우|Pod의 Ready 조건과 Service의 연결 대상]]을 확인한다.

`client-go`를 쓰는 컨트롤러에서는 인포머(informer)가 API 서버에서 변경을 받아 로컬 캐시를 갱신한다. 같은 키가 대기하는 동안 상태가 여러 번 바뀔 수 있다. 컨트롤러는 작업 큐에서 키를 꺼낼 때 해당 대상의 현재 상태를 다시 읽고 판단한다.

### 처음 본 Pod와 새로 생긴 Pod는 어떻게 구분하는가?

**`ADDED`만으로는 새로 생긴 Pod인지 알 수 없다.** Kubernetes v1.38에서 정식 기능이 된 WatchList는 WATCH 연결 하나로 초기 목록과 이후 변경을 보낸다. 처음 연결했을 때 p1과 p2가 이미 있고, 그 뒤 p3가 생기면 다음과 같다.

```text
초기 목록   ADDED p1
            ADDED p2
경계        BOOKMARK
이후 변경   ADDED p3
```

초기 목록의 끝은 `k8s.io/initial-events-end` 표시가 있는 북마크다. 같은 `ADDED`라도 앞의 두 건은 초기 상태를 알려 주는 합성 이벤트다. 이후 일반 북마크가 일정 주기로 온다는 보장은 없다.

#### 연결이 끊기면 어디부터 다시 읽는가?

`client-go` v0.38.0의 Reflector 테스트에서는 연결이 끊긴 위치에 따라 다음 요청이 달랐다.

| 마지막으로 받은 것 | 다음 요청 |
|---|---|
| p1, 초기 북마크 전 | 초기 목록부터 다시 요청 |
| 초기 북마크 뒤 p3까지 | p3에서 받은 `resourceVersion` 값 `3`을 넘겨 이후 변경 구독 |

초기 목록을 스트리밍하는 요청은 `watch=true`, `sendInitialEvents=true`, `resourceVersionMatch=NotOlderThan`, `allowWatchBookmarks=true`를 사용한다. 서버가 이 방식을 지원하지 않으면 Reflector는 일반 LIST/WATCH로 돌아갈 수 있다.

일반 LIST/WATCH에서는 전체 목록을 먼저 받고 **목록 응답의** `metadata.resourceVersion`을 WATCH에 넘긴다. 요청한 이력이 이미 사라져 `410 Gone`이 오면 목록부터 다시 읽어 캐시를 맞춘다.

## 실무 관점

### 무엇을 유지해야 하는가?

| 유지할 조건 | 오브젝트 | 적용 예 |
|---|---|---|
| 서로 교체 가능한 복제본 수 | Deployment | 주문 API 두 개 |
| 복제본별 이름과 전용 저장소 | StatefulSet | 브로커별 데이터 |
| 조건을 만족하는 노드마다 한 개 | DaemonSet | 노드 로그 수집기 |
| 지정한 수만큼 성공 | Job | 주문 정산 |
| 일정에 따라 Job 생성 | CronJob | 매분 정산 시작 |

StatefulSet은 Pod마다 `orders-0`처럼 번호를 붙인다. `volumeClaimTemplates`로 만든 스토리지 요청(PersistentVolumeClaim, PVC)은 해당 번호에 다시 연결할 수 있다. 기본 정책 `OrderedReady`는 생성과 축소 순서를 정한다. 새 Pod 하나가 준비되지 않으면 교체도 멈출 수 있다.

Job은 `completions`로 완료 횟수, `parallelism`으로 병렬 실행 수, `backoffLimit`으로 재시도 한도를 정한다. CronJob은 Job을 만들 일정과 `jobTemplate`을 지정한다.

### 배포 후 Pod 수는 맞는데 응답이 달라질 때

- **새 Pod가 시작되지 않는다.** 생성된 Pod에 최종 반영된 자원 요청량을 본다. 원본에서 생략해도 [[리소스 Requests와 Limits#Pod의 CPU 요청량과 한도 중 하나만 지정한 경우|한도나 LimitRange에서 기본값이 채워질 수 있다]].
- **DB가 느려질 때마다 앱까지 재시작한다.** [[Kubernetes 프로브와 안전한 종료#세 가지 프로브의 역할|요청을 잠시 끊을 조건과 컨테이너를 재시작할 조건]]에 같은 검사를 썼는지 본다.
- **새 설정이 보이지 않는다.** ConfigMap과 Secret으로 주입한 값이 [[Kubernetes ConfigMap과 Secret#주입 방식|환경변수인지, 다시 열어 읽는 파일인지]] 확인한다. 환경변수는 기존 프로세스에 전파되지 않는다. [[Kubernetes ConfigMap과 Secret#설정값을 바꾸면 Deployment의 Pod 템플릿도 바뀔까?|템플릿에서 참조하는 이름이나 체크섬]]이 바뀌면 롤아웃을 시작할 수 있다.
- **신버전으로 가는 요청 비중이 예상과 다르다.** `maxSurge`와 `maxUnavailable`은 복제본 교체를 제어한다. [[배포 전략 Blue-Green Canary Rolling#Canary는 새 버전이 받을 요청의 비중을 바꾼다|실제 요청 비중을 조절하는 위치]]도 확인한다.

### Deployment 셀렉터는 배포 버전과 독립적으로 유지한다

Kubernetes v1.38의 `apps/v1` Deployment는 생성 후 `.spec.selector`를 바꿀 수 없다. Pod 템플릿의 라벨은 이 조건을 계속 만족해야 한다. 같은 Deployment의 이미지를 v1에서 v2로 바꿀 때는 다음처럼 버전 정보를 분리한다.

```text
선택 조건   app=api
이전 라벨   app=api, version=v1
새 라벨     app=api, version=v2
```

두 버전을 별도 Deployment로 관리한다면 각 컨트롤러의 선택 조건이 겹치지 않도록 고정 라벨을 하나 더 둔다. 예를 들어 각각 `slot=blue`, `slot=green`까지 요구하고, 두 버전을 묶을 Service만 `app=api` 하나로 선택한다.

#### EndpointSlice의 ready와 serving이 다를 때

Service가 선택한 Pod 두 개가 모두 실행 중인데 하나가 준비 검사에 실패했다. 종료 중인 Pod는 없다. Kubernetes v1.38.0에서 EndpointSlice 컨트롤러가 **검사에 실패한 Pod**의 주소에 기록한 값이다.

| 준비 전 주소 게시 | `ready` | `serving` |
|---|---|---|
| 끔(기본) | false | false |
| 켬 | true | false |

다른 멤버를 발견한 뒤에야 준비를 마칠 수 있는 서비스는 `publishNotReadyAddresses`를 켤 수 있다. 이때는 endpoint의 `ready`가 참이어도 앱은 아직 준비 중일 수 있다. 두 경우 모두 ReplicaSet의 활성 Pod 수는 2개다.

### Service는 고정 포트를 각 Pod의 포트로 연결한다

기본 ClusterIP Service는 가상 IP와 DNS 이름으로 접근한다. 각 노드의 포트로 연결하는 `NodePort`, 외부 로드 밸런서를 요청하는 `LoadBalancer`도 있다. 가상 IP가 없는 헤드리스(Headless) Service, DNS 별칭으로 연결하는 `ExternalName`, 셀렉터 없이 직접 연결 대상을 지정하는 Service도 구분한다. 이름 조회가 느리면 [[DNS 조회 과정#Pod에서 외부 이름을 찾는데 서비스 접미사가 붙는 이유|검색 접미사를 붙인 질의]]를 확인한다.

Service가 `port: 80`, `targetPort: http`를 사용하고 두 Pod의 TCP 포트 이름이 모두 `http`라고 하자. 구 Pod는 8080, 신 Pod는 8081에서 듣는다. Kubernetes v1.38.0 EndpointSlice 컨트롤러는 포트가 다른 두 대상을 별도 슬라이스에 기록한다.

클라이언트는 계속 `api:80`에 접속한다. Bash와 kubectl v1.38.0에서 `demo` 네임스페이스의 `api` Service에 속한 슬라이스를 모두 조회한다. 이 예에는 IPv4 대상만 있다.

```bash
cols='TYPE:.addressType,PORT:.ports[*].port'
cols+=',IP:.endpoints[*].addresses[*]'
kubectl -n demo get endpointslices \
  -l kubernetes.io/service-name=api \
  -o "custom-columns=$cols"
```

출력의 행 순서는 달라질 수 있다.

```text
TYPE   PORT   IP
IPv4   8080   192.0.2.1
IPv4   8081   192.0.2.2
```

두 Pod 모두 8080을 쓰면 같은 조건의 컨트롤러 테스트에서 한 행에 두 주소가 모였다. 같은 포트라도 IPv4와 IPv6 주소는 서로 다른 슬라이스에 담긴다. 슬라이스 하나만 조회하면 다른 대상을 놓칠 수 있다. 종료 중에는 각 주소의 [[Kubernetes 프로브와 안전한 종료#Pod 삭제와 트래픽 제거|준비 상태와 종료 여부]]도 확인한다.

#### 새 Pod의 IP는 보이는데 포트가 비어 있다면

두 Pod의 라벨은 그대로고 둘 다 Ready다. Service가 요구하는 `targetPort: http`를 유지한 채 새 Pod의 TCP 포트 이름만 `web`으로 바꿨다. 위 명령을 다시 실행하면 주소가 두 개 보인다.

```text
TYPE   PORT     IP
IPv4   8080     192.0.2.1
IPv4   <none>   192.0.2.2
```

Kubernetes v1.38.0에서 컨트롤러가 만든 두 슬라이스를 kube-proxy에 넘겼다. 새 주소의 `ready`도 참이었지만 **연결 대상은 `192.0.2.1:8080` 하나**였다. 이름으로 지정한 포트는 프로토콜까지 일치해야 한다. 새 Pod가 `http`를 UDP로만 선언한 경우에도 TCP 대상에서 빠졌다.

그렇다면 Service에 숫자로 `targetPort: 8081`을 쓰면 될까? 이제 양쪽 모두 8081로 연결한다. **기존 Pod는 8080에서만 듣는다.** 두 버전이 함께 요청을 받아야 한다면 각 Pod가 실제로 듣는 TCP 포트에 같은 이름 `http`를 붙인다.

### 가까운 Pod를 우선하는 정책과 노드 제한

내부 요청이 노드 A에서 `api` Service로 들어온다. Pod A·B는 구역 1의 서로 다른 노드에, Pod C는 구역 2에 있다. 아래 그림은 세 Pod의 위치를 보여 준다.

```mermaid
flowchart TD
    accTitle: 노드 A가 보는 같은 노드와 다른 구역의 Pod
    accDescr: 구역 1에는 요청이 들어오는 노드 A의 Pod A와 다른 노드의 Pod B가 있다. 구역 2에는 Pod C가 있다.
    C["내부 요청<br/>노드 A"] --> S["api Service"]
    S -. 같은 노드 .-> A["Pod A<br/>구역 1"]
    S -. 같은 구역 .-> B["Pod B<br/>구역 1"]
    S -. 다른 구역 .-> D["Pod C<br/>구역 2"]
```

Kubernetes v1.38.0의 EndpointSlice 힌트 생성과 kube-proxy 선택 함수를 연결해 내부 요청의 후보를 확인했다. 요청은 노드 A에서 보낸다. 별도 표시가 없는 Pod는 모두 준비된 상태다.

| 경로 설정과 준비 상태 | 후보 Pod |
|---|---|
| `PreferSameNode`, 모두 준비됨 | A |
| `PreferSameZone`, 모두 준비됨 | A, B |
| `PreferSameNode`, A 준비 안 됨 | B |
| `PreferSameNode`, A와 B 준비 안 됨 | C |
| `internalTrafficPolicy: Local`, A 준비 안 됨 | 없음 |

처음 네 행은 `internalTrafficPolicy: Cluster`다. 가까운 대상이 없으면 더 멀리 보낼 수 있다. 마지막 행은 `PreferSameNode`와 함께 `Local`을 지정해 같은 노드 밖으로 보내지 않았다. 이 버전의 kube-proxy는 준비된 대상의 노드·구역 힌트가 일부 빠지면 해당 범위의 필터링을 생략한다. 예상 밖의 구역으로 가면 노드의 구역 라벨과 EndpointSlice 힌트를 확인한다.

### 외부 HTTP 라우팅을 맡는 오브젝트와 컨트롤러

Kubernetes v1.38의 `networking.k8s.io/v1` Ingress는 호스트·경로를 Service에 연결하는 규칙을 선언한다. 실제 라우팅에는 해당 `IngressClass`를 처리하는 컨트롤러가 필요하다. Ingress API는 안정 버전으로 유지되며 기능 추가가 동결되어 있다. 신규 구성은 Kubernetes가 권장하는 Gateway API의 `GatewayClass`, `Gateway`, `HTTPRoute`와 이를 구현하는 컨트롤러를 검토한다.

커뮤니티 컨트롤러인 Ingress NGINX(`kubernetes/ingress-nginx`)의 유지보수는 2026년 3월 종료되었다. 기존 배포는 계속 실행될 수 있으나 보안 업데이트는 종료됐다. 교체할 때는 호스트·경로 규칙 외에도 현재 컨트롤러의 어노테이션으로 설정한 리다이렉트·타임아웃·클라이언트 주소 전달을 새 구현에서 확인한다.

### 노드 드레인에서 중단 예산이 소진되는 경우

노드를 비우는 드레인(drain) 작업은 보통 축출(Eviction) API를 사용한다. PodDisruptionBudget(PDB)은 이때 동시에 중단할 수 있는 Pod 수를 제한한다.

주문 API Pod 세 개에 `minAvailable: 2`를 설정했다. 셋 중 하나가 이미 준비 상태를 잃었다면 **Ready 2개 − 필요한 2개 = 추가 중단 여유 0개**다. `disruptionsAllowed`가 0이면 미준비 Pod도 내릴 수 없을까?

Kubernetes v1.38.0의 축출 처리기에 한 PDB가 선택한 `Running` Pod를 넣었다. PDB 상태는 최신이고 요청 중 Pod 변경은 없다. 아래 정책은 `unhealthyPodEvictionPolicy`의 기본값 `IfHealthyBudget`과 `AlwaysAllow`다.

| Ready 수 | 축출 대상 | 정책 | HTTP |
|---:|---|---|---:|
| 2 | Ready | AlwaysAllow | 429 |
| 2 | 미준비 | 기본 | 200 |
| 1 | 미준비 | 기본 | 429 |
| 1 | 미준비 | AlwaysAllow | 200 |

첫 행에서는 Ready Pod를 내리면 한 개만 남는다. 둘째 행에서는 미준비 Pod를 내려도 두 개가 남아 기본 정책이 허용한다. 셋째와 넷째 행처럼 이미 한 개가 부족할 때는 `AlwaysAllow`가 미준비 Pod의 축출을 허용한다. HTTP 200은 축출 요청을 받아들였다는 뜻이다. 대체 Pod의 준비는 별도로 확인한다.

#### 429가 계속될 때 확인할 값

1. PDB의 `currentHealthy`와 `desiredHealthy`를 비교한다. Ready Pod라면 `disruptionsAllowed`가 1이어도 `status.observedGeneration`이 `metadata.generation`보다 작으면 이전 설정의 값이라 거부될 수 있다.
2. 미준비 Pod는 다시 읽어 본다. 둘째 행에서 삭제 직전 Pod 버전 충돌을 일으키자 **200이 429로 바뀌었다**. 호출자가 버전을 지정하지 않은 이 경로에서 처리기는 Pod가 그사이 준비됐을 가능성에 대비해 `resourceVersion`을 삭제 조건에 넣는다. 충돌하면 다시 판단하도록 429를 반환한다.
3. API 호출량 제한도 429를 낼 수 있으므로 응답 사유를 본다. 500과 여러 PDB를 가리키는 오류가 함께 보이면 같은 Pod에 적용되는 셀렉터가 겹쳤는지 확인한다.

#### 같은 25%라도 중단 허용 수가 다른 이유

세 복제본이 모두 준비된 상태에서 `maxUnavailable: 25%`를 지정했다. Kubernetes v1.38.0에서 같은 `3 × 25% = 0.75`를 두 컨트롤러가 다르게 해석한다.

| 적용 대상 | 환산 | 허용하는 변화 |
|---|---|---|
| PDB를 따르는 축출 | 올림 1 | 한 개 중단 가능 |
| 롤링 업데이트 | 내림 0 | 가용 수 3개 유지 |

이미 한 Pod가 미준비라면 PDB의 새 중단 허용 수는 0이다. 두 번째 행은 `maxSurge: 25%`라서 한 개를 더 만들 수 있다. [[배포 전략 Blue-Green Canary Rolling#Rolling Update는 준비된 Pod 수를 보며 교체한다|추가 생성도 막은 경우]]에는 Deployment가 중단 허용 수를 보정한다.

#### 우선순위가 높은 Pod도 중단 예산을 지킬까?

스케줄러의 선점(preemption)은 우선순위가 높은 Pod를 배치하기 위해 기존 Pod를 내릴 후보를 고르는 절차다. Kubernetes v1.38.0의 기본 선점 드라이런에서 노드가 한 대이고, 기존 Pod 두 개가 같은 PDB의 대상이라고 하자. 이 PDB의 `disruptionsAllowed`는 1이었다.

```text
노드의 할당 가능 CPU      500m
기존 Pod 두 개의 요청     200m + 200m
새 고우선순위 Pod의 요청  500m

기존 한 개를 내리면      300m 남음
기존 두 개를 내리면      500m 남음
```

드라이런은 기존 Pod 두 개를 선점 대상으로 골랐고 PDB 위반 수 1을 기록했다. 스케줄러는 예산을 지킬 수 있는 후보를 우선하지만, 이 예처럼 그런 후보가 없으면 예산을 넘겨 선점할 수 있다. 위의 429는 Eviction API가 드레인 요청을 거부한 결과이고, 여기서는 선점 후보 선택을 확인했다.

### StatefulSet 삭제와 롤백의 운영 경계

StatefulSet을 순서대로 종료하려면 오브젝트를 바로 삭제하기 전에 `replicas: 0`으로 축소한다. 먼저 `persistentVolumeClaimRetentionPolicy`의 삭제 정책(`whenDeleted`)과 축소 정책(`whenScaled`)을 확인한다. `whenScaled: Delete`면 0개로 줄이는 도중 PVC가 사라질 수 있어 데이터 보존과 백업을 먼저 점검한다.

`OrderedReady`와 기본 `RollingUpdate`는 번호가 큰 Pod부터 갱신한다. Kubernetes v1.38.0 컨트롤러의 테스트 환경에 `orders-0`부터 `orders-2`까지 세 Pod를 두고, 새 이미지의 `orders-2`가 Ready가 되지 않는 경우를 확인했다.

| 조치 | 원하는 이미지 | 관찰한 `orders-2` |
|---|---|---|
| 새 템플릿 적용 | `v2-bad` | `v2-bad`로 생성 · Ready 미충족 |
| 템플릿 복원 | `v1` | 기존 `v2-bad`가 남아 대기 |
| 복원 뒤 문제의 Pod 삭제 | `v1` | `v1`로 다시 생성 |

`orders-0`과 `orders-1`은 세 단계 내내 `v1`을 유지했다. 템플릿의 이미지와 이미 실행 중인 Pod의 이미지를 따로 확인하면 롤백이 멈춘 위치를 찾을 수 있다. 정상 종료와 스토리지 소유권 확인은 [[Kubernetes 프로브와 안전한 종료]]의 경계를 함께 적용한다.

### PVC 접근 모드는 애플리케이션의 단일 작성자 보장과 다르다

`ReadWriteOnce`(RWO)는 한 노드에서 읽기·쓰기 마운트할 수 있다는 뜻이다. 같은 노드의 여러 Pod가 같은 볼륨에 접근할 수 있으므로, RWO라는 이유만으로 작성자가 하나라고 가정하지 않는다. 롤링 배포 중 구·신 Pod가 같은 PVC를 쓰면 애플리케이션이 동시 접근을 지원하는지 별도로 확인한다.

단일 Pod 접근이 필요하면 `ReadWriteOncePod`(RWOP)를 검토한다. 이 기능은 Kubernetes v1.29부터 안정화됐다. 스토리지를 연결하는 표준 인터페이스(Container Storage Interface, CSI)를 쓰는 볼륨이어야 하며 드라이버와 사이드카가 이 모드를 지원해야 한다.

접근 모드(access mode)는 볼륨을 연결하고 마운트하는 조건이다. `ReadOnlyMany`를 적어도 파일 시스템의 쓰기가 자동으로 차단되지는 않는다. 마운트의 `readOnly` 설정과 스토리지 권한을 확인하고 장애 때 새 Pod로 소유권을 넘기는 과정도 검증한다.

#### Pod가 쓸 볼륨의 가용 영역은 언제 정해질까?

여러 가용 영역에 노드가 있고 볼륨은 특정 영역에 묶인다고 하자. 동적 프로비저닝을 지원하는 StorageClass에 `volumeBindingMode: WaitForFirstConsumer`를 지정하면 첫 Pod의 배치 조건을 확인한 뒤 볼륨을 만들 수 있다. 이미 바인딩된 볼륨의 가용 영역은 이후 Pod를 옮겨도 그대로다.

이 설정에서 Pod에 `spec.nodeName`을 직접 쓰면 스케줄러를 우회해 PVC가 `Pending`에 머물 수 있다. 노드에 제약을 둘 때는 스케줄러가 평가하는 `nodeSelector`나 노드 어피니티를 사용한다.

### CronJob의 일정은 업무 실행을 한 번으로 확정하지 않는다

CronJob 컨트롤러는 같은 예정 시각의 Job을 두 개 만들거나 한 회차를 놓칠 수 있다. 만들어진 Job 안에서도 재시도가 일어난다. 정산처럼 중복에 민감한 업무는 날짜·테넌트·종류로 실행 키를 정하고 [[멱등성 키 설계|같은 키의 처리 결과]]를 기록한다.

- `concurrencyPolicy: Forbid`는 같은 CronJob이 만든 Job의 동시 실행을 제한한다. 다른 CronJob이나 수동 실행에는 적용되지 않는다. 이전 Job이 끝나지 않으면 다음 회차를 건너뛸 수 있다.
- `suspend: true`는 이미 실행 중인 Job을 멈추지 않는다. 중단 해제나 컨트롤러 복구 때에는 `.spec.timeZone`과 지연 시작 한도(`startingDeadlineSeconds`)를 기준으로 어느 회차가 선택될지 확인한다.

Spring 예약을 CronJob으로 옮긴다면 [[Spring Scheduling#매월 1일과 월요일을 함께 넣으면 언제 실행할까?|매월 1일과 월요일을 함께 지정한 식의 예정일]]을 확인한다. 두 파서가 날짜 조건을 조합하는 방식이 달라 같은 의도로 작성한 식도 실행일이 바뀔 수 있다.

#### 11초 전에 놓친 회차를 지금 시작할 수 있을까?

매분 실행하는 주문 정산의 마지막 예정 시각은 10:00:00이었다. 컨트롤러가 다시 확인한 시각은 11:52:11이다. 이전 작업은 끝났고 시각은 모두 UTC다.

Kubernetes v1.38.0의 일정 선택 함수는 마지막 예정 시각과 `현재 시각 − startingDeadlineSeconds` 중 더 늦은 시각을 기준으로 삼는다. 그 시각을 **지나서** 지금까지 도래한 일정 중 가장 최근 한 건을 고른다.

| 시작 제한 | 기준 시각 | 선택한 일정 |
|---|---|---|
| 생략 | 10:00:00 | 11:52:00 |
| 120초 | 11:50:11 | 11:52:00 |
| 12초 | 11:51:59 | 11:52:00 |
| 11초 | 11:52:00 | 없음 |
| 5초 | 11:52:06 | 없음 |

12초와 11초의 차이는 기준 시각 자체를 포함하는지다. 11초로 두면 다음 후보가 11:53:00이라 아직 이르다. 제한을 생략하면 놓친 112회가 계산 범위에 들어간다. 100회를 넘어 `TooManyMissedTimes` 경고가 나와도 선택한 일정은 11:52 한 건이다.

Job의 `batch.kubernetes.io/cronjob-scheduled-timestamp`에는 확인 시각인 11:52:11과 구별되는 **예정 시각 11:52:00**이 남는다. 빠진 회차는 이 값과 별도의 정산 완료 기록을 대조해 보충한다.

#### 선택한 Job은 얼마나 오래 실행할 수 있는가?

CronJob 템플릿의 `jobTemplate.spec.activeDeadlineSeconds`가 Job 전체의 실행 기한을 정한다. Kubernetes v1.38.0의 컨트롤러 테스트에서는 시작 후 15초가 지난 Job에 10초 제한을 두자 재시도 여유가 있어도 실행 중인 Pod를 종료하고 `DeadlineExceeded`를 기록했다. 같은 Job에서 Pod를 새로 만들어도 실행 기한은 이어진다.

### Job이 끝난 뒤 언제 정리되는가?

앞의 11시 52분 정산을 이어 보자. 시작 제한은 12초, 실행 기한은 10초, 완료 후 보존 시간(`ttlSecondsAfterFinished`)은 30초다. 일시 중단은 없고, 컨트롤러가 일정을 확인한 시각에 바로 Job이 시작됐다고 가정한다.

```text
11:52:00  정산 예정
11:52:11  Job 시작 (11초 늦음)
11:52:19  Complete (8초 실행)
11:52:49  TTL 만료 (완료 후 30초)
```

시작이 11초 늦어도 실행 기한 10초는 Job의 `status.startTime`부터 센다. 이 예에서는 기한인 11:52:21 전에 끝났다. 완료한 Job을 남겨 둘 시간(Time to Live, TTL)은 `Complete` 또는 `Failed`가 된 시각부터 센다. 만료되면 컨트롤러가 Job과 소속 리소스를 정리할 수 있다.

다음은 **TTL을 바꾸는 별도 실험**이다. Kubernetes v1.38.0의 TTL 컨트롤러에 가짜 시계와 API 클라이언트를 연결했다. 완료 행은 모두 60초 전에 `Complete`가 됐다.

| Job 상태 | 최초 TTL | 재조회 TTL | 삭제 요청 |
|---|---:|---:|---|
| 실행 중 | 0초 | 재조회 없음 | 없음 |
| 완료 | 30초 | 30초 | 보냄 |
| 완료 | 30초 | 60초 | 보냄 |
| 완료 | 30초 | 90초 | 보류 |

재조회에서 TTL이 60초면 이미 만료됐고, 90초면 30초가 남는다. 이전 TTL이 지난 뒤 연장 요청에 성공해도 이미 정리가 시작됐다면 보존을 보장할 수 없다. CronJob의 성공·실패 이력 제한은 남길 Job 개수를 정한다. 정산 결과는 두 정리 기준과 별도로 보관한다.

### Indexed Job의 부분 성공과 조기 종료

정산 입력을 번호별로 나누는 Indexed Job은 `backoffLimitPerIndex`로 각 번호의 재시도를 관리한다. 예를 들어 `restartPolicy: Never`에서 번호별 한도가 1이면 첫 실패 뒤 한 번 더 시도할 수 있고, 그 시도도 실패하면 해당 번호가 `failedIndexes`에 들어간다. 성공한 번호는 `completedIndexes`에서 확인한다.

Kubernetes v1.38.0의 Job 컨트롤러에 같은 번호별 한도 1을 주고, 입력 Pod의 상태를 바꿔 조정 결과를 비교했다. 아래 사례의 각 번호는 같은 Job 안의 처리 단위다.

| 입력 상태 | Job에서 관찰한 결과 |
|---|---|
| 0번 재시도 소진, 1번 미실행 | `failedIndexes: "0"`. 1번 Pod 생성 |
| 0번 재시도 소진, 1번 성공 | `completedIndexes: "1"`. 전체 `Failed`, 사유 `FailedIndexes` |
| 실패 허용 1개, 0·2번 소진, 1번 성공, 3번 실행 중 | `failedIndexes: "0,2"`. `FailureTarget` 기록 후 3번 종료 시작 |

셋째 줄의 `maxFailedIndexes: 1`은 실패한 번호가 1개를 **초과**할 때 남은 작업을 중단하는 조건이다. 이 값을 사용하지 않아도 모든 번호가 끝난 시점에 실패한 번호가 남으면 전체 Job은 실패할 수 있다. 보충 실행을 만들 때는 전체 상태와 성공·실패 번호, 외부 저장소의 정산 완료 기록을 함께 대조한다.

## 심화 Q&A

### Q. 이전 ReplicaSet으로 롤백하면 복제본 수도 돌아갈까?

`kubectl rollout undo`를 실행하면 선택한 리비전의 Pod 템플릿을 복원하고 현재 복제본 수와 배포 전략은 유지한다. 예를 들어 v1을 두 개 운영하다가 v2로 배포하고 다섯 개로 늘린 뒤 v1으로 롤백하면 목표는 **v1 다섯 개**다. kubectl v1.38.0의 롤백 패치는 `spec.template`과 일부 어노테이션을 복원한다.

이전 ReplicaSet에 그 템플릿이 남아 있어야 한다. 설정을 외부에서 주입한다면 [[배포 전략 Blue-Green Canary Rolling#롤백 단위와 카나리 중단 기준|되돌린 Pod가 어떤 설정을 읽는지]]도 확인한다.

일시 중지한 Deployment는 재개한 뒤 롤백할 수 있다. 이전 ReplicaSet 정리는 롤아웃이 완료된 뒤 시작하므로 배포가 계속 멈추면 `revisionHistoryLimit`보다 많이 남을 수 있다.

### Q. 같은 이름의 PVC가 보이면 이전 데이터가 남았을까?

기존 PVC를 다시 연결했다면 이전 볼륨을 이어 쓸 수 있다. 이름이 같은 새 PVC를 만들었을 수도 있으므로 UID와 연결된 영구 볼륨(PersistentVolume, PV)을 확인한다.

예를 들어 템플릿 이름이 `data`이고 기존 PVC가 남아 있다면, 교체된 `orders-0`은 `data-orders-0`을 다시 사용한다. Kubernetes v1.38에서 `whenScaled`의 기본값은 `Retain`이다. `Delete`로 두고 1개에서 0개로 줄여 PVC가 삭제됐다면, 복제본 수를 다시 늘려도 같은 이름으로 새 PVC가 생길 수 있다. 예전 데이터를 다시 읽을 수 있는지는 기존 PV와 실제 볼륨의 보존·재연결 상태에 달려 있다.

PVC가 유지돼도 노드 로컬 볼륨은 노드 어피니티에, EBS 볼륨은 가용 영역에 제약을 받는다. 대체 Pod가 볼륨을 사용할 수 있는지는 CSI 드라이버·스토리지 토폴로지와 동시 쓰기 차단(fencing)을 확인한다.

### Q. 노드가 세 대에서 네 대로 늘면 로그 수집기도 늘어날까?

추가한 노드가 배치 조건을 만족하면 DaemonSet은 그 노드에도 Pod를 만든다. 복제본 세 개를 서로 다른 노드에 분산한 Deployment는 여전히 세 개가 목표다.

DaemonSet 컨트롤러는 Pod의 노드 어피니티(`nodeAffinity`)로 대상 노드를 지정하고 기본 스케줄러가 연결한다. 노드에 자원이 부족하면 Pod가 대기하거나 우선순위에 따라 다른 Pod를 선점할 수 있다. 일부 노드 상태는 자동으로 허용하지만, 제어 영역 노드의 테인트(taint) 등에는 별도 허용 설정(toleration)이 필요할 수 있다.

### Q. 네트워크 인터페이스에 ClusterIP가 보이지 않아도 연결되는 이유는?

ClusterIP는 Service를 식별하는 가상 IP(VIP)다. Linux kube-proxy의 iptables·nftables 모드는 규칙으로 연결 대상을 고르고 목적지 주소를 바꾼다. 인터페이스의 주소 목록만 보고 전달 여부를 판단할 수 없다.

IPVS 모드에서는 가상 인터페이스에 VIP를 연결할 수 있다. 이 모드는 v1.35부터 사용 중단 예정(deprecated)이다. kube-proxy를 대체하는 네트워크 구현도 있으므로 먼저 클러스터의 전달 방식을 확인한다.

### Q. Guaranteed로 설정하면 자원이 부족해도 Pod가 남을까?

노드가 필요한 자원을 확보하지 못하면 Guaranteed Pod도 축출될 수 있다. CPU와 메모리의 요청량과 한도를 같게 지정하면 자원 수요를 계획하기 쉽지만, 트래픽 변화가 큰 서비스는 여유가 있을 때 요청량 이상을 쓰도록 Burstable로 운영할 수도 있다.

Kubernetes v1.38에서 Pod 단위 CPU·메모리를 지정한 경우와 컨테이너별 자원만 지정한 경우는 [[리소스 Requests와 Limits#QoS 클래스 결정 규칙|Guaranteed 판정에 쓰는 값]]이 다르다. 배치된 Pod의 `status.qosClass`와 실제 자원 사용량을 함께 본다.

### Q. Job의 재시도 횟수는 Pod 목록만 보면 알 수 있을까?
`restartPolicy: OnFailure`이면 같은 Pod 안에서 컨테이너만 재시작할 수 있다. 같은 배치 프로그램이 시작 후 예외로 종료했을 때 `backoffLimit`과 대조할 기록이 달라진다.

| 재시작 정책 | 재시도 예 | 먼저 볼 기록 |
|---|---|---|
| `Never` | Job이 새 Pod를 만듦 | 실패한 Pod와 새 Pod의 UID |
| `OnFailure` | kubelet이 컨테이너를 재시작 | 같은 Pod의 `restartCount` |

Job 컨트롤러는 실패한 Pod 수를 세고, `OnFailure`에서는 Pending 또는 Running Pod의 컨테이너 재시작 횟수도 별도로 평가한다. Pod 목록에 항목 하나만 보인다고 재시도가 없었다고 판단하지 않는다. 새 Pod를 만드는 재시도에는 Job 컨트롤러의 지수 백오프가 적용된다.

재시도 중에는 **Pod 교체**와 **Job 전체의 실패**도 구분한다. Kubernetes v1.38에서 두 판단의 시점은 다음과 같다.

- `podFailurePolicy`가 없으면 기본 `TerminatingOrFailed` 정책에 따라 종료 중 Pod의 대체 Pod를 만들 수 있다. 둘이 겹치면 실제 실행 수가 `parallelism`을 넘을 수 있다. `podReplacementPolicy: Failed`는 기존 Pod가 `Failed`에 도달한 뒤 대체한다.
- Job에 `FailureTarget`이 기록되면 실패가 결정된 것이다. 해당 Job의 모든 Pod가 종료된 뒤에야 Job에 `Failed`가 기록된다. `FailureTarget`만 보고 대체 Job을 시작하면 기존 Pod와 외부 작업이 겹칠 수 있다.

## 관련 개념
- [Kubernetes 프로브와 안전한 종료](Kubernetes%20프로브와%20안전한%20종료.md)
- [Kubernetes ConfigMap과 Secret](Kubernetes%20ConfigMap과%20Secret.md) — 설정을 바꿨을 때 기존 프로세스가 새 값을 읽는 조건.
- [리소스 Requests와 Limits](리소스%20Requests와%20Limits.md) — 배치에 쓰는 요청량과 실행 중 제약.
- [오토스케일링](오토스케일링.md)
- [서비스 메시](../운영%20심화/서비스%20메시.md)
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md)

## 참고 자료

### 오브젝트와 변경 감지

- [Kubernetes 오브젝트](https://kubernetes.io/docs/concepts/overview/working-with-objects/) · [컨트롤러](https://kubernetes.io/docs/concepts/architecture/controller/) · [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) — v1.38의 목표와 관찰 상태, 조정 루프와 공유 자원.
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) · [v1.38.0 컨트롤러](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/replicaset/replica_set.go) — 활성 Pod와 작업 큐의 키 처리.
- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/) — v1.38의 LIST/WATCH 재연결, `410 Gone`, 초기 상태 스트리밍과 `BOOKMARK`.
- [Kubernetes Feature Gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) — v1.38의 `WatchList`와 `WatchListClient` 정식 전환.
- [client-go v0.38.0 Reflector](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/client-go/tools/cache/reflector.go#L477-L502) · [연결 종료 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/client-go/tools/cache/reflector_watchlist_test.go#L495-L562) — 일반 LIST로 재시도하는 조건과 초기 북마크 전후 재연결.
- [Kubernetes v1.38.0 Watch Cache](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apiserver/pkg/storage/cacher/cacher_whitebox_test.go#L1678-L1784) — 초기 상태 종료 북마크의 주석.

### 배포와 롤백

- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.38 `apps/v1`의 셀렉터 불변성, Pod 템플릿 롤백, 완료 후 ReplicaSet 정리.
- [kubectl v1.38.0 롤백 패치](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/polymorphichelpers/rollback.go#L119-L220) — 복원하는 템플릿과 어노테이션의 범위.
- [Kubernetes DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) — v1.38의 노드 선택과 자동으로 추가되는 허용 설정.

### Service와 EndpointSlice

- [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/) · [kubectl get](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/) — v1.38의 Service 유형, 이름이 있는 포트와 열 선택 출력.
- [Kubernetes EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) — Kubernetes v1.38의 Service 라벨, 컨트롤러 소유권과 이름 있는 포트별 슬라이스 그룹.
- [v1.38.0 EndpointSlice 상태 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/endpointslice/utils_test.go) — 같은 Pod의 준비 상태와 Service의 준비 전 주소 게시 설정에 따른 `ready`·`serving` 값.
- Kubernetes v1.38.0 [대상 포트 선택](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/endpointslice/utils.go#L328-L360) · [조회 실패 처리](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/endpointslice/utils.go#L76-L102) · [슬라이스 구성](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/endpointslice/reconciler.go#L182-L223) · [kube-proxy의 대상 목록](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/proxy/endpointslicecache.go#L166-L192) — 이름과 프로토콜 일치 조건, 포트가 비어 있는 슬라이스의 처리.
- [Kubernetes v1.38.0 EndpointSlice 조정 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/endpointslice/reconciler_test.go#L1312-L1377) — 이름이 같고 대상 포트가 다른 Pod의 슬라이스 분리.
- [Kubernetes Virtual IPs](https://kubernetes.io/docs/reference/networking/virtual-ips/) — iptables/IPVS/nftables·IPVS v1.35 deprecated.
- [Kubernetes Service 트래픽 분포](https://kubernetes.io/docs/reference/networking/virtual-ips/#considerations-for-using-traffic-distribution-control) — v1.38의 위치 선호 조건과 Local 우선순위.
- [Kubernetes v1.38.0 kube-proxy 대상 선택](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/proxy/topology.go) — 노드·구역 힌트가 빠졌을 때와 내부 정책별 후보 목록.

### 외부 트래픽 라우팅

- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) — v1.38의 Ingress 규칙·컨트롤러와 동결된 API의 지원 범위.
- [Kubernetes Ingress NGINX 지원 종료 공지](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/) — 커뮤니티 컨트롤러의 지원 종료와 다른 구현으로 이전할 때의 제약.
- [Gateway API HTTPRoute](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/) — `gateway.networking.k8s.io/v1`의 Gateway 연결 및 HTTP 라우팅 대상.

### 축출과 중단 예산

- [Kubernetes Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) — Kubernetes v1.38의 축출, 비자발적 중단과 롤링 배포가 중단 예산에 미치는 영향.
- [PodDisruptionBudget 설정](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy), [비율 환산](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#rounding-logic-when-specifying-percentages) — Kubernetes v1.38의 건강 상태 기준과 `maxUnavailable` 올림.
- [API 주도 축출](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/#how-api-initiated-eviction-works), [v1.38.0 축출 처리기](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/registry/core/pod/storage/eviction.go) — 성공·거부 응답, `observedGeneration`과 삭제 직전의 버전 충돌.
- [Kubernetes Pod 우선순위와 선점](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#poddisruptionbudget-is-supported-but-not-guaranteed) · [v1.38.0 선점 드라이런](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/scheduler/framework/plugins/defaultpreemption/default_preemption_test.go#L1312-L1346) — PDB를 넘겨 후보를 선택하는 조건.
- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — v1.38의 자원 요청량과 한도, Pod 단위 자원.
- [Kubernetes Pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — v1.38의 컨테이너 단위와 Pod 단위 Guaranteed 판정 기준.
- [Kubernetes Node pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) — requests 초과·priority·사용량 순서.

### StatefulSet과 영구 볼륨

- [StatefulSets 공식 문서](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) — Kubernetes v1.38의 StatefulSet 삭제 순서·PVC `whenScaled`. [Forced rollback](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#forced-rollback)에서 템플릿 복원과 Pod 재생성의 순서를 확인한다.
- [Kubernetes Persistent Volumes — Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) — Kubernetes v1.38의 RWO 노드/RWOP Pod 범위·CSI 전제·v1.29 stable·일반 access mode의 쓰기 보호 비보장.
- [Kubernetes StorageClass Volume Binding Mode](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode) — Kubernetes v1.38의 `WaitForFirstConsumer`, 드라이버 지원과 `nodeName` 우회 제약.

### CronJob 일정과 Job 실행

- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) — Kubernetes v1.38 CronJob의 Job 중복·누락, `concurrencyPolicy`, 시작 제한과 시간대.
- [Kubernetes v1.38.0 CronJob 일정 선택과 Job 생성](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/cronjob/utils.go#L100-L265) — 최근 일정 반환, 누락 경고, 예정 시각 기록.
- [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) — Kubernetes v1.38의 재시작 집계와 백오프, `podReplacementPolicy`, 실패 조건과 종료 시점.
- [Kubernetes v1.38.0 Job 실행 기한 계산](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/job/job_controller.go#L1712-L1719) · [실행 기한 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/job/job_controller_test.go#L2580-L2661) — 실행 기한이 지난 뒤 Pod 종료와 실패 조건.
- [Kubernetes 완료 Job 자동 정리](https://kubernetes.io/docs/concepts/workloads/controllers/ttlafterfinished/) · [v1.38.0 TTL 컨트롤러](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/ttlafterfinished/ttlafterfinished_controller.go#L206-L261) — 완료·실패 후 TTL, 삭제 직전 최신 상태 확인과 연장 경쟁 조건.
- [Kubernetes v1.38.0 Indexed Job 테스트](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/job/job_controller_test.go#L5020-L5525) — 번호별 재시도, 부분 성공과 조기 종료.
