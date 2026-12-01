---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "health-check", "graceful-shutdown", "deployment"]
aliases: ["Kubernetes Probes", "Pod Graceful Termination"]
updated: 2026-12-01
---

# Kubernetes 프로브와 안전한 종료

## 핵심 정의
Kubernetes에서 프로브(probe)는 kubelet이 컨테이너에 대해 내리는 세 가지 판단의 입력이다. 시작했는지, 요청을 받을 준비가 됐는지, 다시 시작해야 하는지를 각각 확인한다. Pod를 지울 때는 새 요청 유입을 줄이고, 이미 시작한 작업을 마무리한 뒤 프로세스를 종료한다. 이 과정을 안전한 종료(graceful termination)라고 한다. 사용자의 요청이 끝까지 처리됐는지는 프로브 결과와 Pod 삭제 여부 외에 애플리케이션과 트래픽 경로에서도 확인해야 한다.

이 노트는 Kubernetes v1.37 공식 문서를 기준으로 일반적인 Linux Pod의 HTTP 서비스 운영을 다룬다. 애플리케이션의 상태 정의는 [[Actuator와 헬스체크]], Spring 웹 서버의 종료 구현은 [[내장 WAS]]에서 이어서 읽는다.

## 동작 원리 / 구조

### 세 가지 프로브의 역할

| 프로브 | 확인할 상태 | 실패 임계치 도달 시 |
|---|---|---|
| startup | 초기화가 완료되어 정상 상태 검사를 시작할 수 있는가 | 컨테이너 종료 후 restart policy에 따라 처리 |
| readiness | 지금 이 인스턴스로 새 서비스 요청을 보내도 되는가 | 컨테이너는 계속 실행하되 Pod Ready가 false로 전환 |
| liveness | 프로세스가 스스로 회복하지 못해 재시작이 필요한가 | 컨테이너 종료 후 restart policy에 따라 처리 |

startup이 설정되면 성공할 때까지 readiness와 liveness는 실행되지 않는다. 아래 사양을 쓰는 일반적인 Deployment(`restartPolicy: Always`)에서 같은 컨테이너에 일어난 세 상황을 비교한다.

| 상황 | 라우팅·재시작 결과 |
|---|---|
| 초기화 중 `/livez` startup 검사에 아직 성공하지 않음 | readiness/liveness 대기. startup 실패가 36회 연속이면 컨테이너 종료·재시작 |
| 시작 뒤 `/readyz`만 2회 연속 실패 | 준비되지 않은 상태로 표시. 일반 Service의 신규 트래픽 대상에서 제외되는 방향으로 전파되며 컨테이너는 계속 실행 |
| 시작 뒤 `/livez` liveness 검사가 3회 연속 실패 | 해당 컨테이너를 종료·재시작. Pod를 다른 노드로 옮기는 동작은 아님 |

다음 조각은 Deployment의 `.spec.template`에 넣는다. 기존 컨테이너 `app`의 이미지와 나머지 설정은 함께 유지한다. kubelet은 Pod IP로 요청을 보내며 `http`라는 이름을 컨테이너 포트 8080으로 해석한다. 요청 경로는 `/livez`와 `/readyz`다. 앱이 두 경로를 제공하고 Pod IP로 요청을 받을 수 있게 구성한 뒤 기동 시간과 부하 중 응답시간을 측정한다.

```yaml
spec:
  terminationGracePeriodSeconds: 60
  containers:
    - name: app
      # image 등 나머지 필드는 실제 워크로드에서 설정
      ports:
        - name: http
          containerPort: 8080
      startupProbe:
        httpGet: {path: /livez, port: http}
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 36
      readinessProbe:
        httpGet: {path: /readyz, port: http}
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 2
      livenessProbe:
        httpGet: {path: /livez, port: http}
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3
```

예를 들어 `demo` 네임스페이스에서 Pod에 `app=app` 라벨을 붙였다면 다음 순서로 확인한다.

```bash
kubectl -n demo get pods -l app=app
kubectl -n demo describe pods -l app=app
```

컨테이너가 하나인 Pod에서 readiness만 실패하면 `READY`가 `0/1`로 바뀌고 그 실패로 인한 `RESTARTS` 증가는 없다. startup이나 liveness 실패로 kubelet이 컨테이너를 다시 시작하면 `RESTARTS`가 증가한다. `describe`의 이벤트에서 어떤 프로브가 실패했는지 대조한다.

HTTP 프로브는 응답 상태와 리다이렉트 경로를 본다. Kubernetes v1.37.2에서 같은 readiness 검사 요청에 서버 응답만 바꾼 예다.

| 검사 경로가 보낸 응답 | HTTP 검사 결과 |
|---|---|
| 503 | 실패. readiness의 연속 실패 횟수에 반영 |
| 302 → 같은 호스트의 로그인 화면이 200 | 성공. 로그인 화면을 실제로 조회 |
| 302 → 다른 호스트 | 이동하지 않고 경고. kubelet은 성공으로 처리하고 `ProbeWarning` 이벤트 기록 |

준비되지 않은 앱이 로그인 화면으로 보내면 검사는 통과할 수 있다. 전용 `/readyz`에서 준비 상태를 직접 상태 코드로 반환한다. TCP 프로브는 연결 수립까지 확인한다. HTTPS 프로브는 인증서를 검증하지 않아 인증서 유효성 감시는 별도로 둔다. `timeoutSeconds`의 기본값은 1초이므로 CPU 제한이나 긴 GC 일시 정지 중에는 건강한 프로세스도 실패할 수 있다.

### Pod 삭제와 트래픽 제거

```mermaid
flowchart TD
    accTitle: 삭제 요청 뒤 Pod 종료와 라우팅 반영이 진행되는 두 경로
    accDescr: kubelet은 종료 유예 중 훅과 종료 신호로 앱의 정리를 진행한다. 별도 경로에서 EndpointSlice와 프록시의 대상 정보가 갱신되므로 두 작업의 완료 시점이 다를 수 있다.
    D["Pod 삭제 요청"] --> K["kubelet<br/>종료 유예 시작"]
    D --> E["EndpointSlice<br/>종료 상태 반영"]
    K --> H["preStop (설정 시)"]
    H --> T["종료 신호"]
    T --> A["앱의 작업 정리"]
    E --> P["프록시·LB가<br/>대상 변경을 반영"]
```

앱이 종료 신호를 받은 뒤에도 프록시와 로드 밸런서는 라우팅 정보를 갱신 중일 수 있다. 유예 시간이 끝나면 kubelet은 남은 프로세스를 강제로 종료한다.

종료에 들어간 Pod의 EndpointSlice에서 세 값을 함께 읽는다.

- `terminating: true`이면 Pod 종료가 진행 중이다. 이때도 endpoint 항목은 남아 있을 수 있다.
- `ready: false`이면 일반 트래픽의 준비된 대상으로 취급하지 않는다. `publishNotReadyAddresses: true`인 Service는 예외다.
- `serving: true`이면 종료 중에도 아직 요청을 처리할 수 있다. kube-proxy는 정책 범위 안에 준비된 대상이 없으면, 종료 중이고 여전히 처리 가능한 대상으로 전달할 수 있다.

예를 들어 외부 트래픽 정책이 `Local`이면 kube-proxy는 **요청을 받은 노드 안에서** 대상을 찾는다. 그 노드의 마지막 Pod가 종료 중이고 다른 노드에는 준비된 Pod가 있어도, 외부 로드 밸런서가 이 노드를 제외하기 전까지는 종료 중 Pod가 요청을 받을 수 있다.

`Cluster` 정책의 선택 범위는 클러스터 전체다. 내부 요청이면 `internalTrafficPolicy`, 외부 요청이면 `externalTrafficPolicy`를 본다. 배포 중 들어온 요청의 경로를 추적할 때는 EndpointSlice 조건과 로드 밸런서의 헬스 체크, 기존 연결이 닫힌 시각을 대조한다.

### 종료 유예 60초를 어떻게 나눠 쓰는가?

Pod의 `terminationGracePeriodSeconds` 기본값은 30초다. 위 YAML은 이를 60초로 늘렸다. 여기에 `preStop` 훅을 추가하면 **훅과 앱이 같은 60초를 나눠 쓴다.** 다른 지연을 생략하고 훅에 15초가 걸렸다고 하자.

| 시점 | 그때 일어나는 일 |
|---|---|
| 0초 | 종료 유예 시작, `preStop` 실행 |
| 15초 | 훅 완료, 앱에 종료 신호 전달. 남은 예산 45초 |
| 60초 | 종료 유예 만료 |

보통 컨테이너 PID 1이 SIGTERM을 받으며 이미지의 `STOPSIGNAL`과 런타임에 따라 신호가 달라질 수 있다. 훅이 시간을 초과했을 때 받을 수 있는 짧은 추가 유예는 정상 처리 예산에서 뺀다. 이 예에서 진행 중인 요청과 앱 자원 정리에 쓸 수 있는 시간은 45초다. 로드 밸런서의 반영 시점은 이 시간표와 독립적이다.

Kubernetes v1.37에서는 kubelet 재시작 등의 상황에서 같은 수명주기 훅이 두 번 호출될 수 있다. 소비자를 멈추거나 임시 파일을 정리하는 작업은 두 번 실행해도 결과가 같도록 만든다. HTTP 훅 수신자가 중단되면 재전송하지 않는 경로도 있어, 반드시 완료해야 하는 업무에는 훅과 별도의 복구 수단이 필요하다.

### 삭제와 프로브 실패의 종료 예산을 구분한다

Kubernetes v1.37에서 API의 `lifecycle.stopSignal`은 기본 비활성화된 알파 기능 `ContainerStopSignals`와 Pod의 `spec.os.name`을 요구한다. 지정하면 이미지의 `STOPSIGNAL`에 우선한다.

Pod 삭제에는 Pod 수준 종료 유예가 적용되지만, liveness/startup 실패로 해당 컨테이너를 종료할 때는 프로브의 `terminationGracePeriodSeconds`가 있으면 그 값을 우선한다. 이 기능은 v1.28부터 stable이며 readiness에는 설정할 수 없다. 따라서 정상 배포 종료는 성공해도 liveness 실패 때 더 짧은 예산으로 요청·메시지 처리가 끊길 수 있다. 두 종료 경로를 따로 시험한다. v1.37의 기본 활성화 베타 `RestartAllContainersOnContainerExits`로 컨테이너 종료 시 전체 인플레이스 재시작을 선택할 수도 있다. 이 경로는 Pod UID와 볼륨을 유지하며 init부터 다시 실행하지만 `preStop`과 Pod 수준 종료 유예를 건너뛴다.

## 실무 관점

- **검사 범위**: 외부 DB·API 장애를 liveness에 넣으면 재시작으로 해결되지 않는 장애에 모든 컨테이너가 재시작할 수 있다. readiness에 공유 의존성을 넣을 때도 모든 Pod가 한꺼번에 제외되는 결과를 평가한다. 부가 기능만 실패한 경우에는 [[우아한 성능 저하]]가 더 적합할 수 있다.
- **종료 예산**: 전파 대기·진행 중 HTTP 요청·메시지 소비 중단과 ack·애플리케이션 정리·사이드카 종료에 필요한 시간을 측정한다. 긴 작업은 단순 대기보다 재개·멱등성·체크포인트가 필요하다. 프로세스가 종료 신호를 실제로 받는지도 확인한다.
- **롤링 배포**: `maxUnavailable`은 가용 Pod 감소, `maxSurge`는 추가 Pod 생성을 제어한다. `minReadySeconds`는 잠깐 Ready가 된 Pod를 곧바로 available로 세는 것을 늦춘다. 종료 중인 Pod가 자원을 계속 사용하므로 surge만으로 피크 자원량을 계산하지 않는다.
- **실무 확인 포인트**: 정상 부하를 유지하며 rollout·Pod 삭제·노드 drain을 각각 시험한다. 5xx, connection reset, 요청 완료율, 메시지 재전달, 강제 종료를 함께 관찰하고 프로브 성공률만으로 배포 성공을 판단하지 않는다.

## 심화 Q&A

### Q. readiness가 false가 되었는데 요청이 계속 들어올 수 있는가?
A. 있다. Service·프록시·외부 LB가 상태 변경을 반영하는 데 시간이 걸리고, 기존 연결은 각자의 생명주기를 갖는다. 종료 중 endpoint로의 fallback, 직접 Pod IP 접속, `publishNotReadyAddresses`도 점검한다. 장애를 분석할 때는 기존 연결의 후속 요청인지, 새 연결이 종료 중 endpoint에 배정됐는지 구분해 앱과 앞단 LB의 drain을 확인한다.

### Q. preStop에 sleep을 넣으면 무중단 배포가 보장되는가?
A. 고정 대기는 라우팅 변경이 전파될 시간을 줄 수 있지만 실제 전파 완료를 확인하지 않으며 그동안 종료 예산을 소비한다. 충분하지 않으면 늦게 도착한 요청이 실패하고 너무 길면 실제 작업 정리 시간이 부족해진다. 측정한 전파 지연과 앱의 graceful shutdown을 조합하고 부하 테스트로 확인한다.

### Q. PDB가 있으면 Deployment 롤링 업데이트에서도 최소 가용 수가 보장되는가?
A. PodDisruptionBudget(PDB)은 Eviction API를 따르는 자발적 중단을 제한한다. Deployment의 자체 rolling update는 PDB에 의해 제한되지 않으므로 rollout 전략을 별도로 설정한다. 노드 고장 같은 비자발적 중단도 PDB가 막지 못하며 직접 Pod 삭제는 Eviction API와 다르다.

### Q. 사이드카가 앱보다 먼저 내려가면 어떤 문제가 생기는가?
A. 앱이 완료하려는 요청의 프록시나 마지막 로그 전송 경로가 사라질 수 있다. 일반 컨테이너끼리는 종료 순서가 보장되지 않는다. Kubernetes native sidecar(`initContainers`의 `restartPolicy: Always`)는 main container 종료 뒤 정의의 역순으로 종료되지만, 전체 유예 시간이 부족하면 강제 종료될 수 있다. 서비스 메시의 구체적인 drain 정책은 구현별로 검증한다.

### Q. 강제 삭제로 Terminating을 없애면 기존 프로세스도 멈췄다고 볼 수 있는가?
A. 아니다. 강제 삭제는 노드에서 종료되었다는 확인을 기다리지 않고 API 객체를 없앨 수 있다. 통신이 끊긴 노드에서 이전 프로세스가 계속 실행되는 상황에서는 새 Pod와 업무를 중복 수행할 수 있다. 상태 저장 작업은 소유권·fencing·멱등성을 별도로 보호해야 한다.

## 관련 개념

- [Kubernetes 핵심 오브젝트](Kubernetes%20핵심%20오브젝트.md)
- [리소스 Requests와 Limits](리소스%20Requests와%20Limits.md)
- [배포 전략 Blue-Green Canary Rolling](../CI-CD/배포%20전략%20Blue-Green%20Canary%20Rolling.md)
- [Actuator와 헬스체크](../../Spring/Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)
- [내장 WAS](../../Spring/Spring%20Boot%20내부%20동작/내장%20WAS.md) — Pod가 내려갈 때 웹 서버가 새 요청과 이미 처리 중인 요청을 어떻게 다루는지 본다.
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md)

## 참고 자료

- [Kubernetes Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) — Kubernetes v1.37의 검사 판정·HTTPS 인증서 검증 생략·HTTP redirect·프로브별 종료 유예(v1.28 stable).
- [Configure Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/) — Kubernetes v1.37: HTTP probe YAML과 임계치·timeout 구성.
- [Kubernetes Pod Termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/) — v1.37의 삭제 경로, 종료 유예, EndpointSlice, `lifecycle.stopSignal`.
- [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers) — v1.37에서 모든 컨테이너를 인플레이스 재시작할 때의 상태·종료 절차.
- [Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) — Kubernetes v1.37: native sidecar의 종료 순서와 유예 시간.
- [kubectl delete](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_delete/) — Kubernetes v1.37: 강제 삭제와 실제 프로세스 종료 확인의 차이.
- [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) — Kubernetes v1.37 `PreStop`과 공유 종료 예산, 훅의 중복 전달과 HTTP 훅 재전송 제약.
- [kubelet HTTP 프로브 구현](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/probe/http/http.go) · [프로브 결과 처리](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/kubelet/prober/prober.go) — v1.37.2의 리다이렉트 처리와 경고 이벤트.
- [EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions) — Kubernetes v1.37의 ready/serving/terminating·종료 중 endpoint fallback·publishNotReadyAddresses 예외.
- [Kubernetes Service 프록시의 종료 중 endpoint 라우팅](https://kubernetes.io/docs/reference/networking/virtual-ips/#traffic-to-terminating-endpoints) — Local 정책과 외부 LB 반영 지연.
- [kube-proxy v1.37.2 `CategorizeEndpoints`](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/proxy/topology.go#L42-L128) — Cluster·Local 정책별 종료 중 endpoint 선택 조건.
- [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) — Kubernetes v1.37: PDB와 Eviction API·rolling update·비자발적 중단의 경계.
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.37에서 롤링 배포의 추가·비가용 Pod 수, 최소 준비 시간, 종료 중 Pod의 자원 사용.
