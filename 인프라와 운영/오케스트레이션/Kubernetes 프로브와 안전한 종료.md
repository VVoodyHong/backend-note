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

startup이 설정되면 성공할 때까지 readiness와 liveness를 실행하지 않는다. readiness 실패 자체는 재시작 명령이 아니다. Deployment의 일반적인 `restartPolicy: Always`에서는 liveness/startup 실패 후 해당 컨테이너를 재시작하며 Pod 전체를 다른 노드로 옮기는 것은 아니다.

다음은 Pod template의 설정 조각이다. 앱이 `/livez`와 `/readyz`를 구현해야 하며 수치는 예시다. 기동 시간 분포와 부하 중 응답시간을 측정해 조정한다.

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

HTTP 검사는 200 이상 400 미만을 성공으로 판단한다. TCP 연결 성공은 업무 처리 가능성을 확인하지 못하며, HTTPS 프로브는 인증서를 검증하지 않으므로 TLS 인증서 유효성 감시를 대신하지 못한다. `timeoutSeconds` 기본값은 1초다. CPU throttling이나 긴 GC 중에는 건강한 프로세스도 검사에 실패할 수 있다.

### Pod 삭제와 트래픽 제거

```mermaid
flowchart TD
    D[Pod 삭제 요청] --> K[kubelet: 종료 유예 예산 시작]
    D --> E[EndpointSlice 상태 갱신]
    K --> H[preStop 실행 - 설정되어 있다면]
    H --> T[컨테이너 종료 신호 전달]
    T --> A[앱의 진행 중 작업 정리와 종료]
    K -.예산 만료.-> X[남은 프로세스 강제 종료]
    E --> P[Service 프록시와 외부 LB에 변경 전파]
```

두 경로 사이에 전역적인 완료 순서는 없다. 종료 중 endpoint는 즉시 삭제되기보다 `terminating: true`, 일반 트래픽용 `ready: false`로 표시된다(`publishNotReadyAddresses: true` 서비스는 ready 예외). `serving`은 종료 여부와 별개로 endpoint가 여전히 트래픽을 처리할 수 있는지를 나타낸다. kube-proxy는 트래픽 정책의 선택 범위에 `ready: true`인 endpoint가 없으면 `serving: true`이면서 `terminating: true`인 endpoint로 전달할 수 있다. `Cluster` 정책은 클러스터 전체에서 판단하고, `Local` 정책은 해당 노드에서 판단한다. 내부 트래픽과 외부 트래픽에는 각각 `internalTrafficPolicy`와 `externalTrafficPolicy`가 적용된다.

예를 들어 `externalTrafficPolicy: Local`인 LoadBalancer Service에서 어떤 노드의 마지막 Pod가 종료되면, 외부 LB가 해당 노드를 제외하기 전까지 kube-proxy는 아직 트래픽을 처리할 수 있는 종료 중 Pod로 요청을 전달할 수 있다. 다른 노드에 Ready Pod가 있어도 해당 노드의 로컬 라우팅은 별도로 동작한다. 배포 검증 때는 EndpointSlice의 세 조건, LB의 노드 헬스체크, 기존 연결 종료 시점을 함께 본다.

Pod의 `terminationGracePeriodSeconds` 기본값은 30초이며 **preStop과 애플리케이션 종료가 같은 예산을 나눠 쓴다**. `preStop` 뒤에 보통 SIGTERM이 컨테이너의 PID 1로 전달되고, 예산이 끝나면 남은 프로세스를 강제 종료한다. 이미지의 `STOPSIGNAL`과 런타임에 따라 종료 신호가 다를 수 있다. hook 초과 시의 짧은 추가 유예를 정상 운영 예산으로 계산하지 않는다.

위 설정의 유예 60초에서 다른 지연을 생략하고 `preStop`에 15초가 걸린 경우다.

```text
0초                   15초                         60초
│---- preStop 15초 ----│---- 앱에 남은 예산 45초 ----│
유예 시작             앱 종료 신호                  유예 만료
```

이 예산에 진행 중 요청의 최대 소요 시간과 앱의 종료 시간 제한이 들어오는지 확인한다. EndpointSlice 갱신과 LB의 전파 시점은 이 시간표와 별개다.

Kubernetes v1.37의 수명주기 훅(lifecycle hook)은 kubelet 재시작 등의 상황에서 같은 이벤트에 두 번 호출될 수 있다. `PreStop`에서 소비자 정지나 임시 파일 정리를 한다면 반복 호출에도 상태가 일관되게 남도록 구성한다. HTTP 훅 수신자가 중단된 경우에는 재전송하지 않는 경로도 있으므로, 업무상 반드시 처리해야 하는 정리를 훅 호출에만 맡기지 않는다.

### 삭제와 프로브 실패의 종료 예산을 구분한다

Kubernetes v1.37에서 API의 `lifecycle.stopSignal`은 기본 비활성화된 알파 기능 `ContainerStopSignals`와 Pod의 `spec.os.name`을 요구한다. 지정하면 이미지의 `STOPSIGNAL`에 우선한다.

Pod 삭제에는 Pod 수준 종료 유예가 적용되지만, liveness/startup 실패로 해당 컨테이너를 종료할 때는 프로브의 `terminationGracePeriodSeconds`가 있으면 그 값을 우선한다. 이 기능은 v1.28부터 stable이며 readiness에는 설정할 수 없다. 따라서 정상 배포 종료는 성공해도 liveness 실패 때 더 짧은 예산으로 요청·메시지 처리가 끊길 수 있다. 두 종료 경로를 따로 시험한다. v1.37의 기본 활성화 베타 `RestartAllContainersOnContainerExits`로 컨테이너 종료 시 전체 인플레이스 재시작을 선택할 수도 있다. 이 경로는 Pod UID와 볼륨을 유지하며 init부터 다시 실행하지만 `preStop`과 Pod 수준 종료 유예를 건너뛴다.

HTTP 프로브가 로그인 페이지로 redirect되거나 본문에 오류를 담은 200을 반환하면 상태 판단이 왜곡될 수 있다. v1.37의 kubelet HTTP 프로브는 다른 호스트로 redirect되면 따라가지 않고 성공과 `ProbeWarning`을 기록한다. 전용 health 경로에서 redirect 없이 상태 코드를 반환하고, 프로브 성공과 warning 이벤트를 함께 확인한다.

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

- [[Kubernetes 핵심 오브젝트]]
- [[리소스 Requests와 Limits]]
- [[배포 전략 Blue-Green Canary Rolling]]
- [[Actuator와 헬스체크]]
- [[내장 WAS]]
- [[멱등성 키 설계]]

## 참고 자료

- [Kubernetes Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) — Kubernetes v1.37의 검사 판정·HTTPS 인증서 검증 생략·HTTP redirect·프로브별 종료 유예(v1.28 stable).
- [Configure Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/) — Kubernetes v1.37: HTTP probe YAML과 임계치·timeout 구성.
- [Kubernetes Pod Termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/) — v1.37의 삭제 경로, 종료 유예, EndpointSlice, `lifecycle.stopSignal`.
- [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers) — v1.37에서 모든 컨테이너를 인플레이스 재시작할 때의 상태·종료 절차.
- [Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) — Kubernetes v1.37: native sidecar의 종료 순서와 유예 시간.
- [kubectl delete](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_delete/) — Kubernetes v1.37: 강제 삭제와 실제 프로세스 종료 확인의 차이.
- [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) — Kubernetes v1.37 `PreStop`과 공유 종료 예산, 훅의 중복 전달과 HTTP 훅 재전송 제약.
- [EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions) — Kubernetes v1.37의 ready/serving/terminating·종료 중 endpoint fallback·publishNotReadyAddresses 예외.
- [Kubernetes Service 프록시의 종료 중 endpoint 라우팅](https://kubernetes.io/docs/reference/networking/virtual-ips/#traffic-to-terminating-endpoints) — Local 정책과 외부 LB 반영 지연.
- [kube-proxy v1.37.2 `CategorizeEndpoints`](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/proxy/topology.go#L42-L128) — Cluster·Local 정책별 종료 중 endpoint 선택 조건.
- [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) — Kubernetes v1.37: PDB와 Eviction API·rolling update·비자발적 중단의 경계.
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.37: maxSurge/maxUnavailable·minReadySeconds·종료 중 Pod의 자원 사용.
