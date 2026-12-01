---
category: "인프라와 운영/CI-CD"
tags: ["operations", "배포전략", "kubernetes", "무중단배포", "devops"]
updated: 2026-12-01
---

# 배포 전략 Blue-Green Canary Rolling

## 핵심 정의
새 버전으로 바꾸는 동안 어떤 인스턴스가 요청을 받는지에 따라 배포 전략이 달라진다. 블루-그린(Blue-Green)은 두 환경을 준비하고 트래픽을 전환한다. 카나리(Canary)는 새 버전에 일부 요청을 보내 결과를 지켜보면서 비중을 높인다. 롤링 업데이트(Rolling Update)는 같은 환경의 기존 인스턴스를 몇 개씩 교체한다.

운영 중단을 줄이려면 두 버전이 동시에 동작하는 구간과 되돌릴 단위를 함께 확인한다. 여유 자원, 트래픽을 되돌리는 시간, 데이터 호환성이 전략을 선택하는 기준이다.

## 동작 원리 / 구조

**Blue-Green**
```mermaid
flowchart LR
    LB[로드밸런서/라우터] -->|100% 트래픽| Blue[Blue 환경 v1]
    Green[Green 환경 v2] -. 대기 .- LB
    subgraph 전환 후
    LB2[로드밸런서] -->|100% 트래픽| Green2[Green 환경 v2]
    Blue2[Blue 환경 v1] -. 대기 .- LB2
    end
```
- 신버전(Green)을 구버전(Blue)과 동일한 규모로 별도로 띄운 뒤, 검증이 끝나면 라우터/DNS/로드밸런서 설정을 한 번에 전환한다.
- 라우팅을 Blue로 되돌려 신규 요청 경로를 빠르게 복구할 수 있지만 설정 전파·기존 연결과 데이터 변경은 별도로 처리한다.
- 두 환경을 동시에 운영해야 하므로 순간적으로 인프라 리소스가 2배 필요하다.

**Canary**
```mermaid
flowchart LR
    LB[로드밸런서/서비스 메시] -->|95%| V1[기존 버전]
    LB -->|5%| V2[신규 버전]
```
- 신버전에 트래픽의 일부(예: 5% → 25% → 50% → 100%)만 단계적으로 보내며 에러율, 지연시간 등 지표를 관찰한다.
- 지표가 기준을 벗어나면 자동/수동으로 트래픽을 0%로 되돌린다(자동화하면 Progressive Delivery, Argo Rollouts/Flagger가 대표적).
- 특정 사용자군(내부 직원, 특정 지역)만 신버전으로 보내는 방식도 넓은 의미의 카나리아에 포함된다.

**Rolling Update**
```mermaid
sequenceDiagram
    participant K as Deployment Controller
    K->>P1: v2 Pod 생성과 v1 Pod 종료 조정
    Note over K: maxUnavailable/maxSurge 범위 내에서 순차 진행
    K->>P2: v2 Pod 생성과 v1 Pod 종료 조정
    K->>P3: v2 Pod 생성과 v1 Pod 종료 조정
```
- Kubernetes Deployment의 기본 전략이며, `maxSurge`(추가로 띄울 수 있는 초과 Pod 비율/개수)와 `maxUnavailable`(허용 가능한 사용 불가 Pod 비율/개수)로 속도와 안전성을 조절한다. 기본값은 둘 다 25%다.
- 별도 완전한 환경 없이 점진 교체하지만 surge와 종료 유예 중 Pod에 추가 용량이 필요할 수 있다. 보통 신구 버전이 공존하며 replica 수와 전략에 따라 공존 없이 중단이 생길 수도 있다.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

| 전략 | 인프라 비용 | 롤백 속도 | 신구 버전 공존 | 주요 리스크 |
|---|---|---|---|---|
| Blue-Green | 높음(2배 순간 필요) | 매우 빠름(라우팅 전환) | Green 사전 검증부터 Blue drain·롤백 보존까지 공존 가능 | DB 스키마 호환성, 세션 처리 |
| Canary | 중간 | 빠름(트래픽 비율 조정) | 검증 기간 동안 지속 | 관측 지표 설계, 트래픽 분할 인프라 필요 |
| Rolling | 낮음 | 느림(재배포 필요) | 보통 공존; replica·전략에 따라 공존 없이 중단 가능 | 하위 호환 API/DB 필수 |

Deployment `apps/v1`의 `maxUnavailable` 기본 25%는 내림, `maxSurge` 기본 25%는 올림으로 계산하며 둘 다 0일 수 없다. 종료 중 Pod가 자원을 계속 쓰면 롤아웃 동안 실제 Pod 수와 사용량이 `replicas + maxSurge` 기준을 넘어갈 수 있다. Kubernetes v1.37의 `DeploymentReplicaSetTerminatingReplicas`는 기본 활성화된 베타 기능이며, API 서버와 컨트롤러 매니저가 켜 둔 경우 `.status.terminatingReplicas`로 종료 중 개수를 확인한다. `progressDeadlineSeconds` 초과는 진행 실패 상태를 보고한다. 기본 Deployment의 복구는 별도 조치가 필요하며 PDB는 롤링 업데이트 속도를 제어하지 않는다.

## 실무 관점
- 세 전략 모두 "구버전과 신버전이 동시에 떠 있는 동안 DB 스키마와 API가 서로 호환되어야 한다"는 전제가 깔린다. 이를 어기면(예: 컬럼 삭제를 배포와 동시에 실행) 구버전 인스턴스가 에러를 낸다. 스키마 변경은 확장(add) → 배포 → 정리(cleanup, 이전 컬럼 제거)의 다단계로 나누는 것이 원칙(expand-contract 패턴).
- Blue-Green은 상태 저장(stateful) 컴포넌트(세션, 커넥션 풀, 캐시 워밍업)가 있으면 전환 직후 Green이 아직 "차가운" 상태라 지연이 튈 수 있다. 사전 워밍업 트래픽을 흘려주는 것이 좋다.
- Canary는 표본 크기가 작을 때(트래픽이 적은 서비스) 통계적으로 유의미한 판단이 어렵다. 최소 트래픽/시간 기준을 정해두고 자동 판단 로직을 설계해야 한다.
- Rolling 중에는 `readinessProbe`로 새 Pod의 요청 수락 시점을 결정하고, `minReadySeconds`로 Deployment가 새 Pod를 Available로 세는 시점을 늦출 수 있다. `minReadySeconds`는 Service의 라우팅을 늦추지 않으므로 준비 시작 직후에도 실제 요청을 받을 수 있어야 한다.
- 흔한 장애 사례: 세션 클러스터링 없이 Blue-Green 전환 시 로그인 세션이 끊기는 문제, Canary 단계에서 신버전이 이벤트를 중복 발행해 하위 시스템에 이중 처리가 발생하는 문제(멱등성 미보장), Rolling 중 커넥션 풀이 종료 중인 Pod로 계속 요청을 보내 순간 에러(그레이스풀 셧다운 미흡).
- Spring Boot 4.2.0은 내장 웹 서버의 정상 종료(graceful shutdown)를 기본으로 활성화한다. `spring.lifecycle.timeout-per-shutdown-phase`는 종료 단계별 상한이다. Kubernetes의 Pod 종료 유예에는 `preStop`과 애플리케이션 전체 종료 시간이 함께 들어가므로, 단계별 설정과 실제 드레인 시간을 대조한다.
- 비용과 복잡도의 고정 순서는 없다. Blue-Green은 용량 비용, Canary는 트래픽 제어와 관측, Rolling은 신구 호환성과 종료 처리가 주요 부담이다. 서비스 중요도와 조직의 관측 성숙도에 맞게 선택한다.

### 롤백 단위와 카나리 중단 기준

Kubernetes v1.37의 Deployment revision은 Pod template을 보관한다. `rollout undo`는 그 template을 되돌리며, 같은 이름의 ConfigMap·Secret 내용이나 외부 DB 변경까지 복구하지 않는다. 이전 ReplicaSet을 정리하면 해당 revision으로 되돌릴 수도 없다. 이미지와 설정 버전을 함께 식별하고, rollback 기간 동안 필요한 revision·설정·데이터 호환성을 보존한다.

배포 파이프라인에서 `kubectl rollout status`는 기본적으로 최신 revision을 추적한다. 검증 중 다른 배포가 시작되면 그 revision의 완료를 보고할 수 있다. 여러 배포 주체가 같은 Deployment를 갱신하는 경우, 대상 revision을 확인하고 `--revision=N`으로 고정한다. 이 옵션은 추적 중 다른 revision이 시작되었을 때 실패로 드러낸다. `ProgressDeadlineExceeded`는 진행 정체를 나타내므로 ReplicaSet 생성 오류, Pod Pending, 이미지 pull, readiness 상태를 대조해 지연 원인을 좁힌다.

카나리 판정은 전체 서비스 평균과 신버전 지표를 함께 본다. 전체 평균이 정상이어도 신버전의 결제 실패가 희석될 수 있고, HTTP 오류가 없어도 비동기 소비 지연이나 잘못된 데이터 쓰기가 발생할 수 있다. 사전에 신버전 요청 수·주요 업무 성공률·지연·하위 의존성 부하의 중단 조건을 정한다. 트래픽을 0%로 바꿔도 이미 받은 요청·큐 작업·정기 작업이 끝난 것은 아니므로 이 경로의 중단과 데이터 대사까지 복구 절차에 넣는다. 이는 Deployment가 보장하는 동작과 별도로 설계할 운영 기준이다.

| 1,000건을 처리한 가상 카나리 | 요청 | 실패 | 실패율 |
|---|---:|---:|---:|
| 구버전 | 950건 | 0건 | 0% |
| 신버전 | 50건 | 10건 | 20% |
| 전체 | 1,000건 | 10건 | 1% |

같은 10건의 실패라도 전체 대시보드에는 1%, 신버전에는 20%로 보인다. 중단 판단에서는 신버전의 실패율과 표본 수를 같이 본다.

ALB 가중치 규칙에서 카나리 대상 그룹이 비거나 대상이 전부 비정상이 되어도 정상 그룹으로 자동 전환되지 않는다. 지표 판정부터 가중치 복구까지의 경로를 실제로 시험한다. ALB의 대상 상태와 드레이닝 동작은 [[AWS 핵심 컴퓨트와 네트워크 서비스#ALB 헬스체크와 대상 그룹 간 전환]]에서 다룬다.

## 심화 Q&A

### Q. Blue-Green 배포에서 라우팅을 전환한 직후 심각한 버그가 발견됐다. "즉시 롤백"이 항상 안전한 선택인가?
A. 아니다. 전환 이후 Green 버전이 이미 쓰기 작업(주문 생성, 결제 등)을 수행했고 그 데이터가 Blue 버전 스키마와 호환되지 않는다면, 단순히 라우팅만 Blue로 되돌리는 것으로는 데이터 정합성이 깨질 수 있다. 롤백 전에 신버전이 만든 데이터가 구버전에서도 처리 가능한지 확인해야 하며, 그렇지 않다면 데이터 마이그레이션이나 보정 로직이 롤백에 포함되어야 한다. 이 때문에 배포 전에 "롤백 시나리오에서 데이터는 안전한가"를 항상 점검해야 한다.

### Q. Canary 배포에서 신버전에 5%의 트래픽만 보냈는데도 에러율이 급증했다. 왜 소량 트래픽에서 문제가 더 크게 드러날 수 있는가?
A. 로드밸런서의 트래픽 분산 알고리즘에 따라 특정 사용자/세션이 지속적으로 신버전에 몰리거나(sticky session), 특정 리전/캐시 노드로 편중될 수 있어 실제로는 5%가 균등 표본이 아닐 수 있다. 또한 카나리 인스턴스 수가 적으면 커넥션 풀, 스레드 풀 같은 리소스가 상대적으로 빨리 고갈되어 동일 비율의 실제 사용자 트래픽보다 부하가 집중되는 효과가 생긴다. 트래픽 비율뿐 아니라 절대 인스턴스 수와 리소스 설정도 함께 고려해야 한다.

### Q. Rolling Update 중 `maxUnavailable: 0`, `maxSurge: 1`로 설정하면 무중단이 완전히 보장되는가?
A. 컨트롤러가 계획한 교체 과정에서 Available replica 감소를 제한하지만 노드 장애·스케줄링·readiness 오판까지 막지는 못하므로, 애플리케이션 수준의 무중단까지 보장하지는 않는다. `readinessProbe`가 실제 트래픽 처리 가능 시점보다 먼저 성공을 반환하면(예: 헬스체크는 통과했지만 캐시 워밍업이 안 끝난 상태) 준비되지 않은 Pod로 요청이 흘러 에러가 날 수 있다. 또한 종료되는 Pod가 SIGTERM 이후 진행 중인 요청을 마무리하지 못하고 강제 종료(`terminationGracePeriodSeconds` 초과)되면 순간적인 요청 실패가 발생한다. 즉 인프라 설정과 애플리케이션의 헬스체크/셧다운 로직이 함께 맞아야 한다.

### Q. 카나리 배포와 A/B 테스트는 둘 다 트래픽을 나눈다는 점에서 비슷해 보이는데 근본적으로 무엇이 다른가?
A. 카나리는 배포 안정성(신버전이 장애 없이 동작하는가)을 검증하기 위한 운영 기법으로, 목적이 달성되면(안정성 확인) 결국 100%로 승격되고 카나리 개념 자체가 사라진다. A/B 테스트는 비즈니스 지표(전환율, 클릭률 등)를 비교하기 위한 실험이고, 두 버전이 상당 기간 동시에 존재하는 것이 오히려 목적이다. 트래픽 분할이라는 메커니즘은 공유하지만 판단 기준(시스템 안정성 vs 비즈니스 지표)과 종료 조건이 다르다.

### Q. 세 전략 중 데이터베이스 마이그레이션이 필요한 배포에 가장 안전한 것은 무엇인가?
A. 특정 전략이 우월하다기보다, 전략과 무관하게 expand-contract 패턴을 따르는 것이 핵심이다. 먼저 하위 호환되는 스키마 확장(새 컬럼 추가, nullable 허용)을 배포하고, 신구 버전이 모두 새 스키마에서 동작 가능함을 확인한 뒤, 애플리케이션을 배포하고, 마지막으로 이전 스키마 요소를 정리하는 별도 배포를 수행한다. Blue-Green은 전환이 순간적이라 마이그레이션 타이밍을 맞추기 까다롭고, Rolling/Canary는 신구 버전이 상대적으로 오래 공존하므로 확장 단계의 호환성이 더욱 중요해진다.

### Q. 서비스 메시(Istio 등) 없이 Kubernetes 기본 기능만으로 Canary를 구현할 수 있는가?
A. 가능하다. 두 버전의 Deployment를 한 Service로 선택해, Ready 엔드포인트가 균등하게 선택되는 조건에서 replica 비율로 노출을 근사한다. v1 9개와 v2 1개여도 장기 연결·세션 어피니티·가용 영역별 라우팅에 따라 실제 HTTP 요청 비율은 달라질 수 있다. 버전별 Service를 두고 Gateway API를 구현하는 컨트롤러를 사용하면 `HTTPRoute.backendRefs.weight`로 요청의 가중치를 지정할 수 있다. 자동 승격이나 지표 기반 중단은 배포 자동화에서 별도로 제어한다.

## 관련 개념
- [[CI-CD 파이프라인 구성]]
- [[Kubernetes 핵심 오브젝트]] (Deployment/Service, RollingUpdate 전략)
- [[Kubernetes 프로브와 안전한 종료]] (readiness·종료 전파·drain)
- [[Actuator와 헬스체크]] (liveness/readiness 프로브, 그레이스풀 셧다운)
- [[서비스 메시]] (Istio, Argo Rollouts)

## 참고 자료

- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.37 apps/v1의 RollingUpdate 기본값·진행 상태·minReadySeconds·종료 중 Pod·Pod template rollback·ReplicaSet 보존.
- [kubectl rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/) — kubectl v1.37의 최신 revision 추적·`--revision` 고정.
- [Spring Boot Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html) — Boot 4.2.0 내장 웹 서버의 기본 정상 종료와 단계별 제한 시간.
- [AWS ALB Blue/Green 안내](https://aws.amazon.com/blogs/devops/blue-green-deployments-with-application-load-balancer/) — ALB stickiness·connection draining을 고려한 Blue/Green 전환.
- [ALB 리스너의 forward 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html#forward-actions) — 가중치 대상 그룹 간 자동 failover 미지원.
- [Kubernetes Canary Deployment](https://kubernetes.io/docs/tutorials/stateless-application/canary-deployment/) — 공유 Service와 두 배포의 Pod 비율을 이용한 카나리 노출.
- [Gateway API HTTP traffic splitting](https://gateway-api.sigs.k8s.io/guides/user-guides/traffic-splitting/) — `HTTPRoute`에서 버전별 Service에 가중치 설정.
