---
category: "인프라와 운영/오케스트레이션"
tags: ["operations", "kubernetes", "health-check", "graceful-shutdown", "deployment"]
aliases: ["Kubernetes Probes", "Pod Graceful Termination", "livenessProbe", "readinessProbe", "startupProbe"]
updated: 2026-12-20
---

# Kubernetes 프로브와 안전한 종료

## 핵심 정의
Kubernetes의 프로브(probe)는 각 노드에서 컨테이너를 관리하는 에이전트인 kubelet이 수행하는 검사다. 컨테이너가 시작을 마쳤는지, 요청을 받을 준비가 됐는지, 재시작이 필요한지를 각각 확인한다.

Pod를 내릴 때는 종료 대상에 새 요청이 들어오는 것을 줄이고, 이미 시작한 작업을 마칠 시간을 준다. 이를 안전한 종료(graceful termination)라고 한다. 종료 전에 실행하는 훅이 있다면 [[#종료 유예 60초를 어떻게 나눠 쓰는가?|앱이 남은 요청을 처리할 시간]]을 따로 계산한다.

Kubernetes v1.38의 Linux Pod에서 HTTP 서비스를 예로 든다. 요청이 오지 않으면 [[#READY가 1/1인데 Service가 요청을 보내지 않는 경우|컨테이너와 Pod의 준비 상태]]를 비교한다. 애플리케이션의 상태 정의는 [[Actuator와 헬스체크]], Spring 웹 서버의 종료 구현은 [[내장 WAS]]에서 이어서 읽는다.

## 동작 원리 / 구조

### 세 가지 프로브의 역할

아래 YAML은 `restartPolicy: Always`인 Deployment의 예다. **startup이 성공한 뒤에야 readiness와 liveness가 시작된다.** 같은 `/livez`가 실패해도 startup 성공 전후로 적용하는 임계치가 다르다.

| 프로브와 경로 | 검사 목적 | 이 예의 연속 실패 결과 |
|---|---|---|
| startup · `/livez` | 초기화가 끝났는가? | 36회 실패하면 컨테이너 재시작 |
| readiness · `/readyz` | 새 요청을 받아도 되는가? | 2회 실패하면 Pod가 미준비로 바뀐다. 컨테이너는 계속 실행 |
| liveness · `/livez` | 스스로 회복할 수 있는가? | 3회 실패하면 같은 Pod 안에서 컨테이너 재시작 |

startup과 liveness로 종료된 컨테이너를 다시 시작할지는 재시작 정책이 정한다. readiness는 일반 Service에서 새 요청을 보낼 대상에 영향을 준다.

Deployment의 `.spec.template`에 아래 조각을 넣고 기존 `app` 컨테이너의 이미지 등은 유지한다. kubelet은 이름이 `http`인 포트를 8080으로 해석하고 Pod IP로 요청을 보낸다. 앱이 두 경로에서 응답하는지, 기동 시간과 부하 중 응답 시간에 맞는 설정인지 확인한다.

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

startup에 잡은 시간은 `36회 × 5초`, 약 3분이다. **정확히 180초 뒤에 재시작한다는 뜻은 아니다.** 첫 검사부터 5초 간격으로 즉시 실패하면 첫 실패와 36번째 실패 사이는 35개 간격, 175초다. 컨테이너가 시작된 뒤 첫 검사까지 걸린 시간과 종료 유예는 따로 본다.

예를 들어 `demo` 네임스페이스에서 Pod에 `app=app` 라벨을 붙였다면 다음 순서로 확인한다.

```bash
kubectl -n demo get pods -l app=app
kubectl -n demo describe pods -l app=app
```

컨테이너가 하나인 Pod에서 readiness가 실패 임계치에 도달하면 `READY`가 `0/1`로 바뀌고 컨테이너는 계속 실행된다. startup이나 liveness 실패로 kubelet이 컨테이너를 다시 시작하면 `RESTARTS`가 증가한다. `describe`의 이벤트에서 어떤 프로브가 실패했는지 대조한다.

### 초기 지연은 언제부터 세는가?

Kubernetes v1.38.0의 기본 kubelet 프로브 처리기는 컨테이너가 실행된 시각(`StartedAt`)부터 초기 지연을 센다. 앞 사양에서 readiness에 `initialDelaySeconds: 10`을 추가했다.

로컬에서 경과 시간과 startup 성공 여부를 지정하고, 각 조건에서 검사 처리기를 한 번씩 호출했다. 마지막 열은 readiness용 HTTP 서버가 실제로 받은 요청 수다.

| 실행 후 경과 | startup | 검사 요청 |
|---|---|---:|
| 9초 | 성공 | 0건 |
| 10초 | 성공 | 1건 |
| 12초 | 대기 | 0건 |
| 12초 | 성공 | 1건 |

startup이 일찍 성공해도 초기 지연 동안은 검사하지 않는다. 반대로 12초 만에 성공했다면 이미 10초가 지났다. 이때부터 검사할 수 있으며 22초까지 기다릴 필요가 없다. 실제 전송 시각은 다음 검사 기회에 달려 있다.

### 몇 번 연속 실패해야 서비스에서 빠지는가?

이미 Ready였고 `failureThreshold: 2`인 앱에 **실패 → 성공 → 실패 → 실패**가 이어지면 마지막 실패에서 미준비로 전환된다. 중간의 성공이 앞 실패의 연속 횟수를 끊기 때문이다. 그 직후 진행한 두 번의 검사도 성공했다고 하자. Kubernetes v1.38.0의 kubelet 프로브 처리기에서 복구 임계치만 바꾼 결과다.

| 복구 설정 | 첫 성공 뒤 | 두 번째 성공 뒤 |
| --- | --- | --- |
| `successThreshold: 1` (기본값) | Ready | Ready |
| `successThreshold: 2` | 미준비 유지 | Ready |

이 표는 kubelet의 검사 결과를 보여 준다. Service와 프록시가 이 변경을 반영하는 시각은 따로 확인한다.

### HTTP 상태 코드만 보고 성공을 알 수 있을까?

HTTP 프로브는 응답 상태와 리다이렉트 경로를 본다. Kubernetes v1.38.0에서 같은 readiness 검사 요청에 서버 응답만 바꾼 예다.

| 검사 경로가 보낸 응답 | HTTP 검사 결과 |
|---|---|
| 503 | 실패. readiness의 연속 실패 횟수에 반영 |
| 302 → 같은 호스트의 로그인 화면이 200 | 성공. 로그인 화면을 실제로 조회 |
| 302 → 다른 호스트 | 이동하지 않고 경고. kubelet은 성공으로 처리하고 `ProbeWarning` 이벤트 기록 |

준비되지 않은 앱이 로그인 화면으로 보내면 검사는 통과할 수 있다. 전용 `/readyz`에서 준비 상태를 직접 상태 코드로 반환한다. [[Actuator와 헬스체크#트래픽을 거부했는데 왜 준비 검사가 성공할까?|Spring Boot의 준비 상태 매핑]]에서는 응답 본문이 `OUT_OF_SERVICE`인데도 200을 보내 검사가 성공한 경우를 볼 수 있다.

TCP 프로브는 연결 수립까지 확인한다. HTTPS 프로브는 인증서를 검증하지 않아 인증서 유효성 감시는 별도로 둔다. `timeoutSeconds`의 기본값은 1초이므로 CPU 제한이나 긴 GC 일시 정지 중에는 건강한 프로세스도 실패할 수 있다.

#### HTTP 본문이 중간에 끊긴 경우

Kubernetes v1.38.0의 readiness 처리기에서 이미 검사에 성공한 컨테이너를 사용했다. `failureThreshold: 1`로 두고, 다음 검사 주기에 로컬 HTTP 서버의 응답만 바꿨다.

| 검사에 보낸 응답 | 요청 횟수 | 저장된 readiness 결과 |
|---|---:|---|
| 200 · 짧은 본문을 끝까지 보냄 | 1 | 성공 |
| 200 · 12KiB 본문 | 1 | 성공 |
| 200 · 8바이트 중 2바이트만 보내고 종료 | 3 | 직전 성공 유지 |
| 503 · 같은 방식으로 본문이 끊김 | 3 | 직전 성공 유지 |
| 503 · 정상적으로 응답 완료 | 1 | 실패로 바뀜 |

이 구현은 상태 코드를 판정하기 전에 본문을 최대 10KiB까지 읽는다. 크기 제한에 도달하면 읽기를 마치고 상태 코드를 판정한다. 반면 `Content-Length: 8`인데 2바이트에서 연결이 닫히면 읽기 오류다. 세 번 모두 오류가 나면 kubelet은 경고를 남기고 이번 검사 결과를 버린다.

실패 임계치를 다시 2회로 두고 다음 세 주기를 실행했다. 두 번째 주기에서는 세 요청 모두 같은 방식으로 본문이 끊겼다.

```text
검사 주기    연속 실패 수    준비 상태
503 완료          1         준비
본문 오류         1         준비
503 완료          2         미준비
```

본문 오류는 실패 횟수를 늘리지도, 앞의 실패를 지우지도 않았다. 가운데에 정상적인 200 응답을 넣으면 연속 실패 수가 0으로 돌아가 마지막 503에서 준비 상태가 유지된다.

### READY가 1/1인데 Service가 요청을 보내지 않는 경우

`READY`가 `1/1`이면 컨테이너 한 개가 준비된 것이다. `spec.readinessGates`로 추가한 조건까지 모두 참이어야 kubelet이 Pod의 `Ready`를 `True`로 기록한다.

이번에는 `demo` 네임스페이스의 `orders` Pod가 추가 조건 `orders.example.com/registered`를 요구한다. 앱 컨테이너는 준비됐고 외부 컨트롤러가 등록 결과를 Pod 상태에 기록한다. Kubernetes v1.38.0에서 이 조건만 바꿔 `kubectl -n demo get pod orders -o wide`의 두 열과 Pod 상태를 비교했다.

| 추가 조건 상태 | `READY` · `READINESS GATES` | Pod 조건 `Ready` |
|---|---|---|
| 아직 기록되지 않음 | `1/1` · `0/1` | `False` |
| `Unknown` 또는 `False` | `1/1` · `0/1` | `False` |
| `True` | `1/1` · `1/1` | `True` |

처음 두 행에서는 일반 Service의 준비된 대상으로 쓸 수 없다. `kubectl -n demo describe pod orders`의 `Readiness Gates`에는 추가 조건의 이름과 상태가 표시된다. **Pod가 준비되지 않은 사유**는 다음 명령으로 `Ready` 조건에서 읽는다.

```sh
kubectl -n demo get pod orders \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].reason}'
```

추가 조건을 기록하기 전에는 `describe`의 상태가 `<none>`이었고 위 명령은 `ReadinessGatesNotReady`를 출력했다. 조건이 `Unknown`이나 `False`일 때도 같은 사유였다. 이때는 외부 컨트롤러의 등록 결과를 대조한다. 조건이 `True`가 된 예에서는 사유가 비어 있었다.

Pod까지 준비됐는데 Service로 요청이 오지 않으면 [[Kubernetes 핵심 오브젝트#새 Pod의 IP는 보이는데 포트가 비어 있다면|EndpointSlice의 주소와 포트]]를 함께 본다. 가령 준비 검사를 숫자 포트로 통과해도 Service가 찾는 포트 이름이 Pod에 없을 수 있다.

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

앱이 종료 신호를 받은 뒤에도 프록시와 로드 밸런서는 라우팅 정보를 갱신 중일 수 있다. 반대로 프록시에서 요청을 끊었어도 [[Docker 이미지와 레이어 구조#ENTRYPOINT 형식은 종료 신호 전달에도 영향을 준다|셸이 종료 신호를 받은 뒤 JVM이 계속 실행되는 경우]]가 있다. 유예 시간이 끝나면 kubelet은 남은 프로세스를 강제로 종료한다.

종료에 들어간 Pod의 EndpointSlice에서 세 값을 함께 읽는다.

- `terminating: true`이면 Pod 종료가 진행 중이다. 이때도 endpoint 항목은 남아 있을 수 있다.
- `ready: false`이면 일반 트래픽의 준비된 대상으로 취급하지 않는다. `publishNotReadyAddresses: true`인 Service는 예외다.
- `serving: true`이면 종료 중에도 아직 요청을 처리할 수 있다. kube-proxy는 정책 범위 안에 준비된 대상이 없으면, 종료 중이고 여전히 처리 가능한 대상으로 전달할 수 있다.

노드 A의 마지막 Pod가 종료되는 동안 외부 로드 밸런서가 아직 A로 요청을 보낸다고 하자. 노드 B의 Pod는 계속 준비 상태다. kube-proxy v1.38.0의 엔드포인트 선택 함수로 A의 조건과 `externalTrafficPolicy` 값을 바꿔 대조했다.

| A의 종료 중 Pod 조건 | `Local` | `Cluster` |
|---|---|---|
| `serving: true` | 종료 중인 A의 Pod | 준비된 B의 Pod |
| `serving: false` | A에서 선택할 대상 없음 | 준비된 B의 Pod |

`Local`은 요청을 받은 노드 안에서, `Cluster`는 클러스터 전체에서 대상을 찾는다. 내부 요청이면 [[Kubernetes 핵심 오브젝트#가까운 Pod를 우선하는 정책과 노드 제한|내부 정책과 가용 구역의 위치 선호]]를 확인한다. 배포 중 경로를 추적할 때는 그 시점의 EndpointSlice 조건과 외부 로드 밸런서가 노드를 제외한 시각, 기존 연결이 닫힌 시각을 대조한다.

### 종료 유예 60초를 어떻게 나눠 쓰는가?

Pod의 `terminationGracePeriodSeconds` 기본값은 30초다. 위 YAML은 이를 60초로 늘렸다. 여기에 `preStop` 훅을 추가하면 **훅과 앱이 같은 60초를 나눠 쓴다.** 다른 지연을 생략하고 훅에 15초가 걸렸다고 하자.

| 시점 | 그때 일어나는 일 |
|---|---|
| 0초 | 종료 유예 시작, `preStop` 실행 |
| 15초 | 훅 완료, 앱에 종료 신호 전달. 남은 예산 45초 |
| 60초 | 종료 유예 만료 |

종료 신호를 받은 앱은 남은 45초 안에 진행 중인 요청을 마치고 자원을 정리해야 한다. 훅이 시간을 초과했을 때 받을 수 있는 짧은 추가 유예는 처리 예산에서 뺀다. 로드 밸런서의 반영 시점도 이 시간표와 독립적이다.

보통 컨테이너 안에서 프로세스 번호(PID)가 1인 프로세스가 종료 신호 `SIGTERM`을 받는다. 이미지의 `STOPSIGNAL`과 런타임에 따라 신호가 달라질 수 있다. 셸이 PID 1이라면 [[Docker 이미지와 레이어 구조#ENTRYPOINT 형식은 종료 신호 전달에도 영향을 준다|JVM까지 종료 신호가 전달되는지]]도 확인한다.

Kubernetes v1.38에서는 kubelet 재시작 등의 상황에서 같은 수명주기 훅이 두 번 호출될 수 있다. 소비자를 멈추거나 임시 파일을 정리하는 작업은 두 번 실행해도 결과가 같도록 만든다. HTTP 훅 수신자가 중단되면 재전송하지 않는 경로도 있어, 반드시 완료해야 하는 업무에는 훅과 별도의 복구 수단이 필요하다.

### 삭제와 프로브 실패의 종료 예산을 구분한다

위 Pod의 기본 유예는 60초다. 여기에 liveness 프로브의 `terminationGracePeriodSeconds`만 8초로 지정하고 Kubernetes v1.38.0의 kubelet이 선택한 시간을 비교했다. 관측한 값은 종료 훅 실행 시간을 빼기 전의 예산이다.

| 종료를 시작한 이유 | 선택한 시간 |
|---|---:|
| Pod의 기본 유예로 종료 | 60초 |
| startup 실패 · 별도 설정 없음 | 60초 |
| liveness 실패 | 8초 |
| 삭제 유예 20초가 이미 기록된 상태에서 liveness 실패 | 20초 |

삭제 유예가 기록되면 그 값이 우선한다. 삭제 중이 아니라면 startup·liveness에 지정한 유예부터 본다. readiness 실패는 컨테이너를 종료하지 않으므로 같은 필드를 넣으면 API 검증에서 거절된다. [[리소스 Requests와 Limits#노드 메모리 압박의 대기 시간과 종료 유예|노드 압박에 의한 축출]]에서는 kubelet의 축출 정책도 확인한다.

#### 어떤 종료 신호가 전달되는가?

`lifecycle.stopSignal`은 이미지의 `STOPSIGNAL`에 우선한다. `ContainerStopSignals`는 Kubernetes v1.37까지 기본 비활성 알파였고 v1.38에서 기본 활성 베타가 됐다. v1.38.0의 Pod 검증 함수에 `stopSignal: SIGTERM`을 설정해 넣었을 때 `spec.os.name`을 생략하면 거절됐고 `linux`를 지정하면 통과했다.

#### 종료 훅을 건너뛰는 재시작

Kubernetes v1.38에서 기본 활성화된 베타 기능 `RestartAllContainersOnContainerExits`를 사용하면 컨테이너별 종료 규칙에 `RestartAllContainers`를 지정할 수 있다. 종료 코드가 그 규칙에 맞으면 Pod UID와 볼륨을 유지한 채 초기화 컨테이너부터 다시 실행한다. 이때는 `preStop`과 Pod 수준의 종료 유예를 건너뛴다.

## 실무 관점

- **검사 범위** — 외부 DB가 느릴 때 liveness까지 실패하면 문제가 없는 앱 컨테이너들도 재시작을 반복할 수 있다. readiness는 [[Actuator와 헬스체크#준비 그룹에 DB와 Redis만 넣으면 어떻게 될까?|공유 의존성과 앱 자신의 준비 상태]]를 구분해 정한다. 부가 기능만 실패했다면 [[우아한 성능 저하]]도 검토한다. 본문에 트래픽 거부가 보이는데도 검사가 성공한다면 [[Actuator와 헬스체크#트래픽을 거부했는데 왜 준비 검사가 성공할까?|준비 그룹의 HTTP 매핑]]을 본다.
- **종료 예산** — 종료 신호 전달과 라우팅 변경, 마지막 HTTP 응답, 메시지 처리 확인(ack), 앱과 사이드카 정리에 걸린 시간을 잰다. 오래 걸리는 작업은 체크포인트에서 재개하거나 중복 실행해도 안전하게 만든다.
- **교체 용량** — `minReadySeconds`에 따라 [[배포 전략 Blue-Green Canary Rolling#새 Pod는 언제 요청을 받고 언제 Available로 세는가?|Service와 Deployment가 Pod를 세는 시점]]이 다르다. [[배포 전략 Blue-Green Canary Rolling#종료 중인 Pod 때문에 새 Pod를 만들 수 없는 경우|종료 중인 Pod가 차지하는 할당량]]까지 계산한다.
- **부하 중 검증** — 롤링 배포, Pod 삭제, 노드 드레인을 각각 시험한다. 5xx·연결 초기화·요청 완료율·메시지 재전달·강제 종료를 비교한다.

## 심화 Q&A

### Q. readiness가 false가 되었는데 요청이 계속 들어올 수 있는가?
준비 상태가 바뀌어도 이미 열린 연결로 후속 요청이 들어올 수 있다. 새 연결이라면 프록시가 준비 상태를 갱신했는지, 종료 중인 엔드포인트가 선택됐는지 확인한다. Pod IP 직접 호출과 `publishNotReadyAddresses` 설정도 확인한다.

일반 HTTP와 WebSocket이 함께 열리는 서버는 [[WebSocket#HTTP 연결을 닫은 뒤에도 남는 WebSocket|업그레이드된 연결이 닫힌 시점]]도 확인한다.

### Q. preStop에 sleep을 넣으면 무중단 배포가 보장되는가?
고정 대기만으로는 라우팅 변경이 끝났는지 알 수 없다. 예를 들어 10초를 기다려도 로드 밸런서가 12초에 반영하면 앱이 종료를 시작한 뒤 요청이 올 수 있다. 반대로 60초 중 50초를 기다리면 앱이 진행 중인 작업을 끝낼 시간은 10초뿐이다. 전파 지연과 마지막 요청의 완료 시각을 함께 측정한다.

### Q. PDB는 롤링 업데이트의 중단도 제한할까?
PodDisruptionBudget(PDB)은 Deployment가 롤링 업데이트 중 내릴 Pod 수를 제한하지 않는다. 다만 배포 중 사용할 수 없는 Pod도 중단 예산을 소모한다. 세 개 중 두 개를 유지해야 할 때 하나가 이미 미준비라면, 노드 드레인으로 준비된 Pod를 하나 더 내리려고 할 때 거부될 수 있다.

- Deployment는 `maxUnavailable`로 업데이트 중 사용할 수 없는 Pod 수를, `maxSurge`로 목표보다 더 만들 수 있는 Pod 수를 제한한다.
- 노드 드레인처럼 Eviction API로 Pod를 내릴 때는 PDB가 허용하는 중단 수를 확인한다.
- 노드가 고장 나거나 Pod를 직접 삭제하면 이 축출 절차를 거치지 않는다.
- 미준비 Pod를 먼저 내릴 수 있는지는 [[Kubernetes 핵심 오브젝트#노드 드레인에서 중단 예산이 소진되는 경우|상태와 정책을 바꾼 네 가지 축출 결과]]에서 비교한다.
- 스케줄러가 우선순위 때문에 기존 Pod를 내리는 [[Kubernetes 핵심 오브젝트#우선순위가 높은 Pod도 중단 예산을 지킬까?|선점]]에서는 PDB 위반을 피할 후보를 우선한다.

### Q. 사이드카가 앱보다 먼저 내려가면 어떤 문제가 생기는가?
앱이 완료하려는 요청의 프록시나 마지막 로그 전송 경로가 사라질 수 있다. 일반 컨테이너끼리는 종료 순서가 보장되지 않는다. Kubernetes native sidecar(`initContainers`의 `restartPolicy: Always`)는 main container 종료 뒤 정의의 역순으로 종료되지만, 전체 유예 시간이 부족하면 강제 종료될 수 있다. 서비스 메시의 구체적인 drain 정책은 구현별로 검증한다.

### Q. Pod를 강제 삭제하면 프로세스도 멈췄을까?
강제 삭제는 노드의 종료 확인을 기다리지 않고 API 오브젝트를 없앨 수 있다. 통신이 끊긴 노드에서 이전 프로세스가 계속 실행되면 새 Pod와 같은 일을 할 수 있다. 작업을 인계한 뒤 [[분산 락#Fencing 토큰은 획득 응답에서 받은 값을 유지한다|이전 소유자의 쓰기를 차단]]하고 중복 처리에 대비한다.

## 관련 개념

- [Kubernetes 핵심 오브젝트](Kubernetes%20핵심%20오브젝트.md)
- [리소스 Requests와 Limits](리소스%20Requests와%20Limits.md)
- [배포 전략 Blue-Green Canary Rolling](../CI-CD/배포%20전략%20Blue-Green%20Canary%20Rolling.md)
- [Actuator와 헬스체크](../../Spring/Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)
- [내장 WAS](../../Spring/Spring%20Boot%20내부%20동작/내장%20WAS.md) — Pod가 내려갈 때 웹 서버가 새 요청과 이미 처리 중인 요청을 어떻게 다루는지 본다.
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md) — 종료 전에 요청을 처리했지만 응답이 끊긴 경우 같은 주문을 다시 받아도 되는지 판단한다.

## 참고 자료

### 프로브 판정과 준비 조건

- [Kubernetes Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) — Kubernetes v1.38의 검사 판정·HTTPS 인증서 검증 생략·HTTP redirect·프로브별 종료 유예(v1.28 stable).
- [Configure Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/), [v1.38.0 kubelet 프로브 처리기](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/prober/worker.go#L362-L380) · [결과 누적](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/prober/probe_result.go#L73-L99) — HTTP probe YAML과 연속 성공·실패 임계치, `StartedAt` 기준 초기 지연, startup 상태·timeout 및 검사 실행 오류 뒤 결과 유지.
- [kubelet HTTP 프로브 구현](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/probe/http/http.go) · [프로브 결과 처리](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/prober/prober.go) — v1.38.0의 리다이렉트, 본문 읽기 제한·오류, 내부 재시도와 경고 이벤트.
- [Pod 준비 조건](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-readiness-status) · [v1.38.0 kubelet 판정](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/status/generate.go#L135-L180) — 컨테이너와 `readinessGates` 상태에 따른 Pod의 `Ready` 조건과 사유.
- [v1.38.0 `describe pod`](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/describe/describe.go#L847-L871) · [kubectl JSONPath](https://kubernetes.io/docs/reference/kubectl/jsonpath/) — 추가 조건 상태 표시와 `Ready` 조건 필터.

### 트래픽 제거와 배포 중단

- [EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions) — Kubernetes v1.38의 ready/serving/terminating·종료 중 endpoint fallback·publishNotReadyAddresses 예외.
- [Kubernetes Service 프록시의 종료 중 endpoint 라우팅](https://kubernetes.io/docs/reference/networking/virtual-ips/#traffic-to-terminating-endpoints) — Local 정책과 외부 LB 반영 지연.
- [kube-proxy v1.38.0 `CategorizeEndpoints`](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/proxy/topology.go#L42-L128) — Cluster·Local 정책별 종료 중 endpoint 선택 조건.
- [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) — Kubernetes v1.38의 PDB와 Eviction API·rolling update·비자발적 중단의 경계.
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.38에서 롤링 배포의 추가·비가용 Pod 수, 최소 준비 시간, 종료 중 Pod의 자원 사용.

### 종료 신호와 유예 시간

- [Kubernetes Pod Termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/) — v1.38의 삭제 경로, 종료 유예, EndpointSlice, `lifecycle.stopSignal`.
- [Kubernetes v1.38.0 kubelet의 유예 시간 선택](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/kuberuntime/kuberuntime_container.go#L1546-L1576) · [기능 게이트](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) — 삭제 유예와 프로브 설정의 우선순위, 종료 신호 지정과 전체 재시작의 기본값.
- [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) — Kubernetes v1.38 `PreStop`과 공유 종료 예산, 훅의 중복 전달과 HTTP 훅 재전송 제약.
- [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers) — v1.38에서 모든 컨테이너를 인플레이스 재시작할 때의 상태·종료 절차.
- [Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) — Kubernetes v1.38의 native sidecar의 종료 순서와 유예 시간.
- [kubectl delete](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_delete/) — Kubernetes v1.38의 강제 삭제와 실제 프로세스 종료 확인의 차이.
