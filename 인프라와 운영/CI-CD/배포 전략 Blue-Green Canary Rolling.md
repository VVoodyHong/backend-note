---
category: "인프라와 운영/CI-CD"
tags: ["operations", "deployment", "kubernetes", "무중단배포", "devops"]
aliases: ["블루 그린 배포", "카나리 배포", "롤링 배포", "Rolling Update"]
updated: 2026-12-20
---

# 배포 전략 Blue-Green Canary Rolling

## 핵심 정의
새 버전으로 바꾸는 동안 어떤 인스턴스가 요청을 받는지에 따라 배포 전략이 달라진다. 블루-그린(Blue-Green)은 두 환경을 준비하고 트래픽을 전환한다. 카나리(Canary)는 새 버전에 일부 요청을 보내 결과를 지켜보면서 비중을 높인다. 롤링 업데이트(Rolling Update)는 같은 환경의 기존 인스턴스를 몇 개씩 교체한다.

[[#자원·라우팅·데이터 중 무엇을 되돌리는가?|여유 자원과 되돌리는 데 걸리는 시간]]을 고려해 전략을 고른다. 두 버전이 함께 동작할 때는 [[#사용자 키의 배정 비율과 실제 요청 비율|실제로 새 버전에 간 요청 비율]]을 본다. 문제가 생기면 [[#Q. Green이 새 상태를 저장한 뒤 바로 Blue로 되돌려도 될까?|새 버전이 저장한 값을 이전 버전도 읽을 수 있는지]]에 따라 되돌릴 방법이 달라진다.

## 동작 원리 / 구조

### Blue-Green은 새 요청의 목적지를 바꾼다

```mermaid
flowchart TD
    accTitle: Blue 환경에서 Green 환경으로 새 요청 전환
    accDescr: 이 라우터는 전환 전에는 새 요청을 모두 Blue 버전 1로 보낸다. 라우팅 설정 변경을 반영한 뒤에는 새 요청을 모두 Green 버전 2로 보낸다.
    LB[라우터] -->|전환 전 새 요청 100%| Blue[Blue v1]
    LB -->|전환 후 새 요청 100%| Green[Green v2]
```

구버전(Blue)이 요청을 처리하는 동안 신버전(Green)을 띄워 검증한다. 그림은 라우터가 설정 변경을 반영한 뒤 새 요청이 향하는 곳을 보여 준다. DNS 캐시와 기존 연결 때문에 두 버전이 한동안 함께 요청을 받을 수 있다.

두 환경을 같은 규모로 준비하면 전환 구간의 애플리케이션 용량은 평소의 두 배다. 같은 DB를 쓴다면 [[수평 확장과 무상태성#확장·배포 중 DB 연결 예산|두 환경이 동시에 열 연결 수]]를 계산한다.

### Canary는 새 버전이 받을 요청의 비중을 바꾼다

```mermaid
flowchart LR
    accTitle: 카나리에 새 요청 일부를 보내는 예
    accDescr: 이 예의 라우팅 가중치는 기존 버전 95, 새 버전 5다. 각 버전이 처리한 요청 결과를 나눠 본다.
    LB[로드밸런서/서비스 메시] -->|가중치 95| V1[기존 버전]
    LB -->|가중치 5| V2[신규 버전]
```

예를 들어 신버전 비중을 5% → 25% → 50% → 100%로 높인다. 각 단계에서 신버전의 오류율과 지연을 확인하고 기준을 벗어나면 이전 비중으로 되돌린다. 특정 사용자군부터 전환한다면 [[#사용자 키의 배정 비율과 실제 요청 비율|그 사용자들이 보낸 요청 수]]도 함께 본다.

### Rolling Update는 준비된 Pod 수를 보며 교체한다

Kubernetes `apps/v1` Deployment의 기본 전략은 `RollingUpdate`다. 목표가 3개일 때 두 한도에 기본값 25%를 적용해 보자.

- `maxSurge`는 목표보다 더 늘릴 수 있는 복제본 수다. `3 × 25% = 0.75`를 올려 1개를 더 만든다.
- `maxUnavailable`은 교체 중 허용하는 가용 복제본 부족분이다. 0.75를 내려 0개이므로 3개를 계속 사용할 수 있어야 한다.

표에서는 시작한 Pod 중 **사용 가능(Available)** 상태인 것만 센다.

| 시점 | 구버전 | 신버전 | 다음 동작 |
|---|---:|---:|---|
| 교체 전 | 3 | 0 | 신버전 Pod 1개 추가 |
| 신버전 시작 중 | 3 | 0 | 대기. 구버전을 줄이면 가용 수가 2개가 된다. |
| 신버전 1개 Available | 3 | 1 | 구버전을 하나 줄여도 3개가 남는다. |

같은 절차를 반복해 구버전을 교체한다. 네 번째 Pod를 놓을 자리나 쿼터가 없거나 그 Pod가 시작 뒤 Available이 되지 않으면, 구버전 3개를 유지한 채 교체가 정체될 수 있다. 이 경우 새 ReplicaSet 이벤트의 생성 거부, 새 Pod의 `Pending`, 프로브 실패 순으로 실제 상태를 대조한다.

아래는 목표 복제본 수가 3인 Deployment의 `.spec.strategy` 설정이다.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

두 설정값을 모두 0으로 지정할 수는 없다. 그런데 `maxSurge`만 `0`으로 바꾸면 `maxUnavailable`도 25%를 내림한 결과가 0이다. 이때 Kubernetes v1.38.0은 `maxUnavailable`을 1로 보정해 구버전 Pod 하나를 먼저 줄일 수 있게 한다.

### 종료 중인 Pod 때문에 새 Pod를 만들 수 없는 경우

구버전 2개와 신버전 1개가 Available이고, 구버전 1개는 종료 유예 중이다. 모든 Pod는 CPU `100m`를 요청한다. Kubernetes v1.38.0에서 종료 중인 Pod의 상태만 바꿔 Deployment와 자원 할당량(quota) 계산 결과를 비교했다.

| 확인하는 값 | 종료 중인 Pod가 Running | 그 Pod가 Succeeded로 변경 |
|---|---:|---:|
| Deployment의 가용 복제본 | 3 | 3 |
| quota의 `pods` 사용량 | 4 | 3 |
| quota의 `requests.cpu` 사용량 | 400m | 300m |
| quota의 `count/pods` 사용량 | 4 | 4 |

컨트롤러는 구버전과 신버전 ReplicaSet의 **목표 복제본 2 + 1**을 더한다. `3 + maxSurge 1`까지 한 자리가 남아 신버전 ReplicaSet 목표를 1에서 2로 늘릴 수 있다. 종료 중인 Pod가 아직 `Running`일 때 하나를 더 만들면 quota의 `pods`는 5, `requests.cpu`는 `500m`가 된다. 상한이 각각 4와 `400m`라면 ReplicaSet의 Pod 생성이 거부된다.

`Succeeded`가 되면 `pods`와 CPU 할당량에는 자리가 난다. `count/pods` 상한도 4라면 오브젝트가 API에서 사라질 때까지 기다려야 한다. [[리소스 Requests와 Limits#네임스페이스 단위 가드레일|Pod 수명과 오브젝트 수]]를 따로 센 결과다.

종료 중인 Pod까지 세면 실제 수는 `replicas + maxSurge`를 넘을 수 있다. Kubernetes v1.38에서 기본으로 켜진 베타 기능 `DeploymentReplicaSetTerminatingReplicas`를 API 서버와 컨트롤러 매니저가 사용하면 `.status.terminatingReplicas`로 종료 중인 수를 확인한다.

### 자원·라우팅·데이터 중 무엇을 되돌리는가?

| 전략 | 전환과 롤백 | 공존 비용과 주의점 |
|---|---|---|
| Blue-Green | 라우팅을 Blue로 복원 | Green 검증부터 Blue 드레인·보존까지 두 환경 |
| Canary | 이전 트래픽 비율로 복원 | 검증 기간 두 버전 · 분할과 관측 필요 |
| Rolling | 이전 버전을 다시 배포 | 교체 속도와 추가 용량은 전략 설정에 따름 |

라우팅을 되돌리려면 이전 대상이 살아 있어야 한다. Rolling은 이전 인스턴스가 준비될 시간까지 필요하다. 어느 전략이든 경로를 돌려도 [[#Q. Green이 새 상태를 저장한 뒤 바로 Blue로 되돌려도 될까?|신버전이 기록한 데이터]]는 남으므로 DB 스키마·API·세션의 호환성을 확인한다.

PDB(PodDisruptionBudget)는 Deployment가 새 버전으로 교체하는 속도를 제한하지 않는다. 같은 25%라도 [[Kubernetes 핵심 오브젝트#노드 드레인에서 중단 예산이 소진되는 경우|노드 드레인에서 허용할 중단 수]]와 롤링 업데이트 한도를 따로 계산한다.

## 실무 관점

- **Blue-Green** — Green의 캐시와 연결 풀을 미리 준비한다. 기존 로그인으로 Green에서 같은 사용자를 찾는지 [[수평 확장과 무상태성#라우팅 쿠키가 있으면 로그인도 유지될까?|라우팅 쿠키와 세션 저장소]]를 구분해 점검한다.
- **Canary** — 승격 전에 필요한 최소 요청 수와 관찰 시간을 정한다. HTTP 성공률 외에 새 버전이 발행한 이벤트의 누락·중복도 확인한다.
- **Rolling** — 새 Pod가 트래픽을 받는 시점과 기존 Pod가 마지막 요청을 끝내는 시점을 본다. Spring Boot 4.2.0의 정상 종료(graceful shutdown)는 기본으로 켜져 있다. `spring.lifecycle.timeout-per-shutdown-phase`는 단계별 상한이다. [[Kubernetes 프로브와 안전한 종료#종료 유예 60초를 어떻게 나눠 쓰는가?|Pod 종료 유예 시간]]에는 `preStop`과 애플리케이션 전체 종료가 함께 들어간다.

### 새 Pod는 언제 요청을 받고 언제 Available로 세는가?

새 주문 Pod가 `0초`에 Ready가 됐다가 `3초`에 준비 상태를 잃고 `4초`에 다시 Ready가 됐다. `minReadySeconds: 5`를 적용하고, Kubernetes v1.38.0에서 EndpointSlice의 `ready`와 Deployment의 가용 여부(Available)를 계산했다. Pod는 종료 중이 아니며 Service는 준비되지 않은 주소를 게시하지 않는다.

| 시각 | Pod Ready | 주소 준비 | 가용 수에 포함 |
|---|---|---|---|
| 0초 | 참 | 참 | 아직 아님 |
| 3초 | 거짓 | 거짓 | 아직 아님 |
| 4초 | 참 | 참 | 아직 아님 |
| 8초 | 참 | 참 | 아직 아님 |
| 9초 | 참 | 참 | 포함 |

**요청을 받을 수 있는 시점과 배포가 가용 복제본으로 세는 시점이 다르다.** Deployment는 마지막으로 Ready가 된 4초부터 5초를 다시 세어 9초에 가용 수에 포함한다. Service에서는 첫 Ready가 EndpointSlice와 프록시까지 전파되면 9초 전에도 새 요청이 들어올 수 있다.

이때는 **Pod 한 개**를 가용 수에 넣는 시점을 계산했다. Deployment 전체가 [[CI-CD 파이프라인 구성#Available이 참이면 새 Pod가 모두 준비됐을까?|최소 가용 수를 채운 시점]]에는 구버전 Pod가 남아 있을 수 있다.

워밍업한 뒤에 요청을 받아야 한다면 readiness 프로브가 워밍업 완료를 확인해야 한다. 컨테이너 준비 뒤 외부 등록까지 기다려야 한다면 [[Kubernetes 프로브와 안전한 종료#READY가 1/1인데 Service가 요청을 보내지 않는 경우|Pod의 추가 준비 조건]]을 확인한다.

### 진행 기한은 배포 시작부터 재는가?

Kubernetes v1.38.0에서 `progressDeadlineSeconds: 60`을 설정했다. 진행 중인 Deployment의 `Progressing` 조건이 마지막으로 갱신된 시각을 바꿔 판정 함수에 넣었다.

| 마지막 진행 기록 | 61초에 검사 | 109초에 검사 |
|---|---|---|
| 시작 시점인 0초 | 기한 초과 | 기한 초과 |
| 새 복제본이 준비된 48초 | 진행 중 | 기한 초과 |

두 번째 경우 61초에는 마지막 진행 후 13초밖에 지나지 않았다. 108초에는 정확히 60초라 초과 전이고, 109초에는 61초가 지나 초과했다. 실제 상태는 컨트롤러가 다음에 검사했을 때 반영된다.

컨트롤러는 `ProgressDeadlineExceeded`를 보고한다. 자동 롤백은 별도로 구성한다. CI에서 [[CI-CD 파이프라인 구성#종료 코드 0이면 내가 올린 버전의 배포가 끝났을까?|kubectl이 기다리는 시간과 리비전]]도 확인한다.

### 롤백 단위와 카나리 중단 기준

Kubernetes Deployment의 리비전에는 ReplicaSet이 보관한 Pod 템플릿이 있다. 주문 서비스의 7번 리비전은 이미지 `orders:v1`과 로그 수준 `INFO`, 8번은 `orders:v2`와 `DEBUG`를 썼다. **이미지를 v1으로 되돌리면 로그도 INFO로 돌아갈까?**

[[Kubernetes ConfigMap과 Secret#설정값을 바꾸면 Deployment의 Pod 템플릿도 바뀔까?|Kustomize가 생성한 ConfigMap 이름과 참조]]를 이용했다. kubectl v1.38.0의 `rollout undo`가 만드는 패치로 7번 템플릿을 복원하고, 그 결과를 같은 버전 kubelet의 환경변수 생성 함수에 넣었다. 네 경우 모두 이미지는 `orders:v1`로 돌아가고 목표 복제본 수는 4개로 유지됐다.

| ConfigMap 이름 | 롤백 시점의 설정 | 새 Pod의 `LOG_LEVEL` |
|---|---|---|
| 같은 이름 | 값이 `DEBUG`로 변경됨 | `DEBUG` |
| 버전별 이름 | 7번 설정 보존 | `INFO` |
| 버전별 이름 | 7번 삭제 · 선택 참조 | 변수 없음 |
| 버전별 이름 | 7번 삭제 · 필수 참조 | 환경변수 구성 실패 |

템플릿은 **어떤 설정을 참조할지** 복원한다. ConfigMap 내용까지 되돌려 주지는 않는다. 셋째 행은 `optional: true`여서 참조를 건너뛴다. 예제의 `SUMMARY`에도 `INFO/orders` 대신 `$(LOG_LEVEL)/orders`가 그대로 남았다. 되돌릴 기간에는 이전 ReplicaSet과 그 템플릿이 참조하는 ConfigMap을 함께 보존한다.

카나리를 중단할 때는 [[#신버전의 실패가 전체 지표에서 희석되는 경우|버전별 실패율]]을 보고 먼저 신버전으로 들어가는 요청을 줄인다. 이때 설정한 비중과 실제 요청 비율이 얼마나 일치하는지 살펴보자.

### 사용자 키의 배정 비율과 실제 요청 비율

NGINX 1.30.9에서 사용자 키의 해시 범위 중 처음 5%를 v2에 배정했다. 테스트용 `X-User` 헤더를 `user-1`부터 `user-100`까지 바꿔 가며 주문 조회를 한 번씩 보냈다. 응답 헤더에서 선택된 버전을 읽었다.

| 보낸 요청 | v2 사용자 | v2 요청 |
|---|---:|---:|
| 사용자마다 1건 | 6명 / 100명 | 6건 / 100건 |
| `user-1`이 50건 더 보냄 | 6명 / 100명 | 56건 / 150건 |

`user-1`은 항상 v2로 갔다. 사용자 비율은 6% 그대로인데 요청 비율은 약 37%로 달라졌다. 설정을 25%로 높이면 기존 6명을 포함한 28명이 v2로 갔다. 다시 5%로 낮추자 원래 6명이 남았다.

#### 사용자 키가 비어 있으면

헤더를 빼고 보낸 50건은 입력이 모두 빈 문자열이었다. 아래 `split_clients`의 `$candidate`만 사용하면 이 설정에서는 50건 모두 v2로 갔다. 키가 없으면 v1에 남기기로 하고 `http` 블록 안에서 최종 버전 `$version`을 따로 정했다.

```nginx
split_clients "$http_x_user" $candidate {
    5% v2;
    *  v1;
}
map $http_x_user $version {
    ""      v1;
    default $candidate;
}
```

실습 서버의 `/orders`가 200을 반환하는 `location` 안에 두 줄을 추가해 응답 헤더를 비교했다.

```nginx
add_header X-Candidate $candidate;
add_header X-Version $version;
```

| 보낸 `X-User` | 후보 | 최종 버전 |
|---|---|---|
| `user-1` | v2 | v2 |
| `user-2` | v1 | v1 |
| 헤더 없음 | v2 | v1 |

헤더가 없는 50건에서 최종 버전은 모두 v1이었다. `add_header`는 선택 결과를 보여 줄 뿐이다. 실제 요청을 보낼 때는 라우팅에 `$version`을 쓰고, 신뢰할 수 있는 곳에서 사용자 키를 정한다. 키가 없는 요청도 버전별 요청 수에 포함한다.

### 신버전의 실패가 전체 지표에서 희석되는 경우

카나리 배포 중 결제 1,000건에서 실패 10건이 모두 신버전에 몰렸다. 전체 지표만 보고 신버전 비중을 높여도 될까?

| 1,000건을 처리한 가상 카나리 | 요청 | 실패 | 실패율 |
|---|---:|---:|---:|
| 구버전 | 950건 | 0건 | 0% |
| 신버전 | 50건 | 10건 | 20% |
| 전체 | 1,000건 | 10건 | 1% |

전체 결제 실패율은 `10 ÷ 1,000 = 1%`다. 대시보드에서 버전별 실패율 두 개를 단순 평균하면 `10%`로 보인다. 버전마다 처리한 요청 수가 다르기 때문이다.

카나리 승격 여부는 신버전의 **실패율 20%와 표본 수 50건**을 보고 판단한다. 전체 사용자 영향은 버전별 실패·요청 건수를 각각 합산해 계산하고, [[SLI SLO와 에러 버짓#분모·누락·집계 단위 점검|어느 경계에서 요청을 셌는지]]도 확인한다.

승격 전에 요청 수·결제 성공률·지연·하위 서비스 부하의 중단 기준을 정한다. HTTP 요청이 모두 성공해도 메시지 처리가 밀리거나 잘못된 데이터가 저장될 수 있다. 새 트래픽을 0%로 줄인 뒤에도 남은 요청·큐 작업·정기 작업을 어떻게 끝내고 데이터를 대사할지 별도로 정한다.

AWS의 애플리케이션 로드 밸런서(Application Load Balancer, ALB)에서 대상 그룹별로 가중치를 줬다고 하자. 카나리 그룹이 비거나 그 안의 대상이 전부 비정상이 되어도 ALB가 해당 그룹 몫의 요청을 정상 그룹으로 자동 전환하지 않는다. 지표 판정부터 가중치 복구까지의 경로를 실제로 시험한다. [[AWS 핵심 컴퓨트와 네트워크 서비스#ALB 헬스체크와 대상 그룹 간 전환|ALB 헬스체크와 그룹 전환]]에서 가용 영역과 대상 상태의 영향을 확인한다.

가중치를 바꾼 뒤 대상에서 빠진 인스턴스를 정리할 때는 이미 들어간 요청의 응답까지 확인한다. [[L4와 L7 로드밸런싱#Q. 배포할 때 기존 연결은 언제 끊을까?|등록 해제 중 진행 요청이 끝나는 조건]]은 대상이 먼저 연결을 닫는 경우와 헬스체크로 탈락하는 경우를 함께 보여 준다.

## 심화 Q&A

### Q. Green이 새 상태를 저장한 뒤 바로 Blue로 되돌려도 될까?
Green이 쓴 데이터를 Blue가 읽을 수 있어야 안전하게 복귀할 수 있다. 같은 DB를 쓰는 두 버전에서 주문 42를 조회한다고 하자. Blue는 `PENDING`과 `SHIPPED`만 이해하고, Green은 새 상태 `ON_HOLD`도 이해한다.

```text
전환 전 · Blue
  PENDING 읽기 → 조회 성공
전환 후 · Green
  ON_HOLD 저장
복귀 후 · Blue
  ON_HOLD 읽기 → 해석 실패
```

라우팅이 Blue로 돌아와도 Green이 저장한 값은 DB에 남는다. 따라서 배포 전에 새 버전이 만든 행을 이전 버전이 읽고 처리할 수 있는지 시험한다. 읽지 못한다면 구버전 호환 처리를 배포하거나, 데이터를 어떻게 보정할지 정한 다음 트래픽을 전환한다. 외부 API 응답에 새 상태를 추가하는 경우는 [[API 버저닝 전략#필드 추가와 응답 값의 확장을 같은 호환성으로 보지 않는다|클라이언트의 enum 처리 차이]]를 참고한다.

### Q. 신버전에 요청의 5%만 보냈는데 왜 과부하가 생기는가?
신버전의 처리 용량이 5%보다 적을 수 있다. 같은 용량의 서버 100대가 초당 1,000건을 받는다면 평균은 대당 10건이다. 신버전으로 실제 도착한 초당 50건을 한 대가 받으면 평균의 5배이고, 다섯 대가 균등하게 받으면 평균과 같다. 세션 고정이나 리전별 편중이 있으면 인스턴스별 요청 수와 풀 포화도도 확인한다.

### Q. `maxUnavailable: 0`이면 무중단일까?
`maxUnavailable: 0`은 교체 중 가용 수가 목표 아래로 줄지 않도록 제어한다. 개별 요청의 성공까지 보장하지는 않는다. `maxSurge: 1`이면 컨트롤러가 목표보다 복제본을 하나 더 만들 수 있다. 새 Pod와 종료 중인 Pod 양쪽에서 다음을 확인한다.

| 실패 위치 | 먼저 대조할 시점 |
|---|---|
| 새 Pod | 준비 검사 통과와 캐시 준비 완료 |
| 종료 중인 Pod | 마지막 응답 완료와 종료 유예 만료 |

노드 장애나 스케줄링 실패도 배포 중에 생길 수 있다. 준비 검사에 성공한 뒤부터 요청을 처리할 수 있는지, 기존 요청이 `terminationGracePeriodSeconds` 안에 끝나는지 확인한다.

### Q. 카나리 배포와 A/B 테스트는 어떤 기준으로 끝내는가?
카나리는 신버전을 더 넓게 배포해도 될지 판단한다. 결제 실패율이나 지연이 커지면 배포를 멈춘다. A/B 테스트는 두 버전의 구매 전환율처럼 제품 지표의 차이를 비교한다. 배포가 안정적이어도 전환율을 판단할 표본은 부족할 수 있다.

### Q. DB 변경을 배포할 때 이전 열을 언제 지워도 될까?
현재 실행 중인 앱과 배치, **롤백 대상 버전**까지 모두 이전 열 없이 최신 주문 상태를 읽고 쓸 수 있을 때 지운다.

- 아직 `status`가 기준이라면 [[데이터베이스 마이그레이션 도구#백필 뒤 구버전이 이전 열에만 쓰면|구버전의 마지막 쓰기와 재대조]]를 마친 뒤 `order_state`로 읽기를 전환한다.
- 읽기를 전환한 뒤에도 `status`만 읽는 버전으로 돌아갈 수 있어야 한다면 두 열을 계속 갱신한다. 열만 남겨 두고 새 결제 결과를 반영하지 않으면 롤백한 앱은 오래된 상태를 읽는다.

### Q. 서비스 메시 없이 신버전 Pod 한 대에 요청의 10%를 보낼 수 있는가?
준비된 Pod 10개 중 하나를 v2로 두면 새 연결이 고르게 분산될 때 v2가 받는 **연결**은 약 10%다. 같은 Service가 v1 Pod 9개와 v2 Pod 1개를 선택해도 한 연결에서 보내는 요청 수, 세션 고정, 가용 영역별 라우팅에 따라 실제 HTTP 요청 비중은 달라진다.

요청 단위로 가중치를 주려면 버전별 Service를 두고 Gateway API를 구현한 컨트롤러에서 `HTTPRoute`의 `backendRefs`에 `weight`를 지정할 수 있다. 지표에 따른 승격과 중단은 배포 자동화에서 따로 제어한다.

## 관련 개념
- [CI-CD 파이프라인 구성](CI-CD%20파이프라인%20구성.md)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md) (Deployment/Service, RollingUpdate 전략)
- [Kubernetes 프로브와 안전한 종료](../오케스트레이션/Kubernetes%20프로브와%20안전한%20종료.md) (readiness·종료 전파·drain)
- [Actuator와 헬스체크](../../Spring/Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md) — 새 버전의 준비 상태를 어느 HTTP 응답으로 알리고, 기존 요청을 언제까지 처리할지 확인한다.
- [서비스 메시](../운영%20심화/서비스%20메시.md) — Istio로 트래픽을 나눌 때 v2 규칙에 맞는 Pod가 실제로 있는지 확인한다.

## 참고 자료

- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Kubernetes v1.38 apps/v1의 RollingUpdate 기본값·진행 상태·minReadySeconds·종료 중 Pod·Pod template rollback·ReplicaSet 보존.
- [Kubernetes v1.38.0 Deployment 컨트롤러](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/deployment/util/deployment_util.go#L774-L906) · [Pod quota 계산](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/quota/v1/evaluator/core/pods.go#L422-L451) — 진행 기한, 신버전 목표와 비율 반올림, 종료 중인 Pod의 할당량.
- [v1.38.0 EndpointSlice 조건](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/endpointslice/utils.go#L38-L53) · [Pod 가용 조건](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/api/v1/pod/util.go#L359-L375) — 엔드포인트의 준비 상태와 `minReadySeconds` 계산.
- Kubernetes v1.38.0 [kubectl의 Deployment 되돌리기](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/polymorphichelpers/rollback.go#L203-L220) · [kubelet의 환경변수 구성](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/kubelet/kubelet_pods.go#L913-L962) — 템플릿과 어노테이션 복원, ConfigMap이 없을 때 선택·필수 참조의 차이.
- [Spring Boot Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html) — Boot 4.2.0 내장 웹 서버의 기본 정상 종료와 단계별 제한 시간.
- [AWS ALB Blue/Green 안내](https://aws.amazon.com/blogs/devops/blue-green-deployments-with-application-load-balancer/) — ALB stickiness·connection draining을 고려한 Blue/Green 전환.
- [ALB 리스너의 forward 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html#forward-actions) — 가중치 대상 그룹 간 자동 failover 미지원.
- [Kubernetes Canary Deployment](https://kubernetes.io/docs/tutorials/stateless-application/canary-deployment/) — 공유 Service와 두 배포의 Pod 비율을 이용한 카나리 노출.
- [Gateway API HTTP traffic splitting](https://gateway-api.sigs.k8s.io/guides/user-guides/traffic-splitting/) — `HTTPRoute`에서 버전별 Service에 가중치 설정.
- [NGINX split_clients](https://nginx.org/en/docs/http/ngx_http_split_clients_module.html) · [map](https://nginx.org/en/docs/http/ngx_http_map_module.html) — NGINX 1.30.9에서 같은 키에 같은 버전을 지정하고 빈 키를 별도로 처리하는 방식.
- [NGINX add_header](https://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header) — `location`에서 변수 값을 응답 헤더에 넣는 방법과 적용 상태 코드.
