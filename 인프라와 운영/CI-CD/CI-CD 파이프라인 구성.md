---
category: "인프라와 운영/CI-CD"
tags: ["operations", "ci-cd", "devops", "자동화", "파이프라인"]
updated: 2026-12-01
---

# CI-CD 파이프라인 구성

## 핵심 정의
개발자가 변경을 병합할 때마다 빌드와 테스트를 수행해 통합 문제를 일찍 찾는 방식이 지속적 통합(Continuous Integration, CI)이다. 지속적 전달(Continuous Delivery, CD)은 검증한 아티팩트를 언제든 운영에 배포할 수 있게 준비하고 배포 시점은 별도로 결정한다. 지속적 배포(Continuous Deployment, CD)는 검증을 통과한 변경을 자동으로 운영까지 배포한다.

파이프라인은 변경을 검사하고, 배포할 산출물(아티팩트)을 만들고, 그 산출물이 운영에서 동작하는지 확인하는 과정을 코드로 정의한다. 아래 예제에서는 커밋 SHA로 소스 코드를 찾고, 이미지 다이제스트(digest)로 실행할 이미지의 내용을 식별한다.

## 동작 원리 / 구조

### PR 검증과 운영 배포가 갈리는 지점

주문 서비스에 변경을 제안하면 PR에서는 컴파일과 테스트 결과를 확인한다. 변경이 `main`에 들어가면 그 커밋으로 이미지를 게시한다. 운영 환경은 게시 단계가 돌려준 다이제스트로 배포 대상을 고른다.

```mermaid
flowchart TD
    accTitle: PR 검사와 운영 배포가 나뉘는 흐름
    accDescr: 빌드와 테스트를 통과한 PR은 검사 결과를 남긴다. main에서는 이미지 다이제스트를 기록하고 배포 정책을 거쳐 같은 이미지를 배포한 뒤 실제 요청 결과를 확인한다.
    A["빌드와 테스트 통과"] --> E{"어떤 변경인가?"}
    E -->|PR| R["검사 결과를<br/>PR에 표시"]
    E -->|main| F["이미지 게시<br/>다이제스트 기록"]
    F --> G["이미지 검사 및<br/>환경별 배포 조건 확인"]
    G --> J["통과한 다이제스트로 배포"]
    J --> K["롤아웃 · 실제 요청 확인"]
```

| 어느 시점인가 | 확인할 근거 |
|---|---|
| 병합 전 | Gradle·Maven의 빌드와 테스트 결과, 필요한 정적 분석과 커버리지 기준 |
| 이미지 게시 후 | 레지스트리가 받은 이미지의 다이제스트와 그 이미지의 스캔 결과 |
| 배포 후 | 컨테이너 교체 상태와 사용자가 실제로 보내는 요청의 결과 |

### 어떤 결과가 다음 단계로 넘어가는가?

PR에서는 `build-test`가 빌드와 테스트 결과를 남긴다. `main`에 반영되면 이미지 게시 단계가 레지스트리에 올린 이미지의 다이제스트를 받아 배포 단계로 넘긴다. 빌드 로그의 커밋 SHA와 운영에서 실행할 이미지의 다이제스트를 구분해서 읽는다.

```text
게시 결과   sha256:…
job 출력   digest = sha256:…
배포 대상   저장소/app@sha256:…
```

`kubectl set image`의 `image updated`는 Deployment에 변경을 반영했다는 뜻이다. 컨테이너 교체 완료는 `rollout status`에서, 실제 요청의 성공은 스모크 테스트에서 각각 확인한다.

### GitHub Actions에서 다이제스트를 넘기는 경로

아래 워크플로에서 `publish` 단계가 다이제스트를 `GITHUB_OUTPUT`에 쓰는 줄과 `deploy`가 읽는 줄을 따라가면 된다. Gradle wrapper·JaCoCo 작업·Dockerfile을 갖춘 프로젝트를 가정한다. 예시 주소와 네임스페이스를 바꾸고 레지스트리·클러스터 인증을 설정한다. 대상 Deployment와 컨테이너 이름은 모두 `app`이다. 위 흐름의 이미지 스캔과 스모크 테스트는 별도로 추가할 단계다.

```yaml
name: ci-cd
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

env:
  IMAGE_REPOSITORY: registry.example.com/team/app
  APP_NAMESPACE: example-app

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '21'
      - run: ./gradlew build
      - run: ./gradlew jacocoTestReport # 프로젝트에 JaCoCo 플러그인 설정 필요

  build-image:
    needs: build-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    outputs:
      digest: ${{ steps.publish.outputs.digest }}
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      # 이 job에서 레지스트리 로그인과 Buildx 구성을 추가한다.
      - id: publish
        shell: bash
        run: |
          metadata="$RUNNER_TEMP/image-metadata.json"
          docker buildx build --push \
            --tag "${IMAGE_REPOSITORY}:${GITHUB_SHA}" \
            --metadata-file "$metadata" .
          digest="$(jq -er '."containerimage.digest"' "$metadata")"
          if [[ ! "$digest" =~ ^sha256:[a-f0-9]{64}$ ]]; then
            printf '%s\n' 'Invalid image digest' >&2
            exit 1
          fi
          printf 'digest=%s\n' "$digest" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build-image
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: production-app
    steps:
      # 이 job에서 kubectl 설치와 클러스터 인증을 추가한다.
      - env:
          IMAGE_DIGEST: ${{ needs.build-image.outputs.digest }}
        run: |
          kubectl -n "$APP_NAMESPACE" set image deployment/app \
            "app=${IMAGE_REPOSITORY}@${IMAGE_DIGEST:?missing digest}"
      - run: kubectl -n "$APP_NAMESPACE" rollout status deployment/app --timeout=5m
```

### 커버리지 보고서가 생기면 PR을 통과하는가?

커버리지 보고서가 생겨도 목표 미달로 빌드가 실패하는지는 별개다. Gradle 9.8.1에서 배송비 계산의 두 분기 중 하나만 테스트하자 `build jacocoTestReport`는 성공했고, 보고서의 분기 커버리지는 50%였다. 최소 100%로 설정한 `jacocoTestCoverageVerification`을 실행하면 실패했다. 같은 규칙으로 PR을 차단하려면 테스트 뒤 검증 작업이 실행되도록 `check`에 연결하거나 CI에서 명시적으로 실행한다.

### 빌드와 배포가 각각 가져야 할 권한

레지스트리 쓰기 권한은 `build-image`에, 대상 Deployment 수정·조회 권한은 `deploy`에 둔다. 비공개 이미지의 pull 권한은 Pod가 실행되는 쪽에도 있어야 한다. 저장소 설정에서 `production` 환경을 먼저 만들고 배포 가능 브랜치와 필요한 승인을 설정한다. 승인 여부는 저장소에 설정한 환경 보호 규칙이 결정한다. OIDC를 쓰는 job은 job 수준 `id-token: write`와 해당 공급자의 신뢰 설정을 추가한다.

GitOps 방식(Argo CD, Flux)에서는 배포할 구성을 Git에 선언한다. 되돌릴 때는 Git의 선언을 이전 구성으로 복구한 뒤 동기화 결과를 확인한다. Argo CD 3.6.3에서는 자동 동기화(automated sync)가 켜진 Application에서 Argo CD의 이력 롤백을 수행할 수 없으므로, 이미지·설정 버전을 되돌리는 Git 변경과 그 반영 여부를 확인하는 절차를 둔다.

예제의 Java 21은 프로젝트가 선택한 기준 버전이며 최신 버전을 뜻하지 않는다. GitHub Actions major tag도 이동할 수 있으므로 운영에서는 검증한 full commit SHA로 고정하고 업데이트를 관리한다. 각 job은 별도 러너이므로 인증·도구 설정이 공유되지 않는다. PR의 비신뢰 코드를 운영 자격증명으로 실행하지 않고, 배포 job은 보호된 환경·동시성 정책과 실제 롤아웃 결과 확인을 구성한다. Git revert는 원하는 코드 상태를 되돌릴 뿐 이미 실행한 데이터 변경을 취소하지 않는다.

예제는 checkout 이후 인증된 Git 명령이 필요하지 않아 `persist-credentials: false`를 지정했다. checkout v6의 기본값 true는 인증 정보를 `$RUNNER_TEMP` 아래 별도 파일에 두고 후속 Git 명령이 사용하게 한다. 저장 위치가 `.git/config` 밖으로 바뀌어도 빌드 스크립트가 인증된 Git 명령을 사용할 수 있다는 수명은 남는다. checkout 이후의 인증 설정을 줄이는 조치와 함께 토큰 권한 최소화·비신뢰 빌드 격리를 유지한다. 인증이 필요한 private submodule·후속 fetch 등은 필요한 단계에 한정해 설계한다.

## 실무 관점

- **배포 승인**은 누가 무엇을 확인해야 하는지로 정한다. 수동 승인이 필요한 환경에서도 승인 대기 중인 이미지와 실제 배포 이미지가 같은 다이제스트인지 확인한다.
- **피드백 시간**은 PR에서 첫 실패를 알기까지 걸린 시간과 전체 배포 소요 시간을 나눠 본다. 독립된 테스트를 병렬화하고, 느린 검사도 어느 시점에 배포를 막을지 정한다. Gradle의 프로젝트 병렬 실행과 JUnit의 테스트 병렬 실행은 서로 다른 설정이다.
- **재현 가능한 빌드**를 위해 의존성 잠금 파일이 달라지면 기존 캐시를 계속 쓸 수 있는지 확인한다. 아티팩트는 같은 다이제스트로 승격하고 환경별 설정과 시크릿은 실행 시 주입한다. Git SHA 태그도 다시 지정할 수 있어 배포 대상을 고정하려면 다이제스트를 쓴다.
- **배포 자격 증명**은 필요한 job에만 둔다. OIDC 단기 토큰을 발급하는 클라우드 역할, 로그 마스킹, 단계별 타임아웃을 해당 job의 권한과 실행 시간에 맞춘다.

### PR 코드·아티팩트와 배포 권한의 신뢰 경계

GitHub Actions의 `pull_request_target`·`workflow_run`은 특권 컨텍스트에서 실행될 수 있다. 이 워크플로가 비신뢰 PR의 head를 checkout해 실행하면, 워크플로 파일 자체가 안전해도 빌드 스크립트·테스트·설치 훅을 통해 자격증명과 저장소 권한을 악용할 수 있다. 비신뢰 코드를 평가하는 단계와 배포 권한을 가진 단계를 분리한다.

단계를 나누는 것만으로 안전해지는 것도 아니다. 비신뢰 단계가 만든 아티팩트·캐시·스크립트를 후속 특권 단계가 실행하거나 설정으로 해석하면 경계가 다시 연결된다. 후속 작업은 산출물의 출처·대상 커밋·형식을 검증하고, 처리 목적에 필요한 데이터만 받아야 한다. 승인 게이트는 이런 입력을 자동으로 신뢰할 수 있게 바꾸지 않는다.

PR 제목·브랜치명 등 외부 입력을 `${{ ... }}`로 `run` 스크립트 본문에 직접 삽입하는 것도 피한다. 액션의 데이터 인자나 중간 환경변수로 넘긴 뒤 올바르게 인용하고, `eval` 등으로 다시 코드화하지 않는다. 토큰 권한을 최소화하는 것과 스크립트 주입을 막는 것은 함께 필요하다.

### 동시 실행 제한과 배포 순서·취소를 구분한다

GitHub Actions의 같은 concurrency group은 실행 중인 작업 수를 제한하지만 모든 커밋을 순서대로 배포하는 큐를 자동으로 뜻하지 않는다. 기본 `queue: single`에서는 새 작업이 기존 pending 작업을 대체한다. 여러 대기를 보존하려면 `queue: max`의 정책을 확인하고, 이 설정은 `cancel-in-progress: true`와 함께 사용할 수 없다. 처리 순서도 커밋 시각이 아니라 그룹에서 대기를 시작한 시각에 영향을 받으므로 배포 직전 대상 커밋·이미지·환경의 적합성을 다시 확인한다.

워크플로 취소는 러너의 작업 프로세스를 중단하는 절차이지, 이미 Kubernetes나 클라우드에 제출한 변경을 취소·롤백하는 트랜잭션이 아니다. 취소 뒤에는 외부 배포 상태를 대조하고 다음 실행이 이어받을지 복구할지 정한다. 서로 다른 브랜치가 같은 운영 환경을 변경한다면 브랜치별 그룹만으로 배포 충돌을 막을 수 없으므로 보호할 배포 대상 기준으로 그룹을 설계한다.

### GitOps 동기화와 Kubernetes 필드 소유권

Kubernetes 1.37.2의 서버 측 적용(Server-Side Apply, SSA)은 `managedFields`로 필드별 관리자를 추적한다. 두 관리자가 같은 값을 적용하면 소유권을 공유할 수 있고, 다른 관리자가 소유한 값을 변경하려 하면 기본 요청은 `409 Conflict`가 된다. `--force-conflicts`를 사용하면 값을 바꾸면서 해당 필드 소유권도 가져온다. 다른 관리자가 없는 필드를 기존 관리자가 적용에서 빼면 값이 삭제되거나 기본값으로 돌아갈 수 있다.

Argo CD 3.6.3의 `ServerSideApply=true`는 `--force-conflicts`를 사용한다. HPA가 관리할 `spec.replicas`처럼 다른 컨트롤러가 맡을 필드는 필드 이관과 Git 설정을 함께 조정한다. Argo CD의 `ignoreDifferences`만 지정하면 비교에서 제외돼도 동기화 시 적용될 수 있다. `RespectIgnoreDifferences=true`도 쿠버네티스에 대상이 이미 있을 때 적용되므로 최초 생성 시에는 Git의 명세를 확인한다.

## 심화 Q&A

### Q. 운영 배포 시점을 따로 정할 때와 자동 배포할 때 같은 아티팩트를 어떻게 다루는가?
두 경우 모두 빌드·테스트·검사를 통과한 아티팩트의 digest를 운영까지 전달한다. Continuous Delivery에서는 배포 가능 상태에서 멈췄다가 릴리스 시점을 정하고, Continuous Deployment에서는 정해 둔 검증을 통과하면 운영 배포까지 진행한다. 검토를 위해 기다린 뒤 같은 소스를 재빌드해 다른 digest를 배포하면 앞 단계의 검증 결과와 대상이 달라진다. 별도 승인이 필요한지는 변경 위험, 실패 탐지 시간, 복구 가능성을 기준으로 정한다.

### Q. 파이프라인에서 테스트 단계가 실패했는데 재실행하면 통과하는 flaky test가 반복된다면 어떻게 접근하는가?
A. 재시도 로직으로 덮지 않고 원인을 분리해야 한다. 흔한 원인은 (1) 테스트 간 공유 상태/실행 순서 의존, (2) 외부 리소스(포트, DB) 경합, (3) 비동기 처리에 대한 타이밍 가정. Testcontainers처럼 격리된 환경을 쓰고, 시간 의존 로직은 Clock 주입으로 제어 가능하게 바꾼다. 임시방편으로 격리된 flaky 테스트 태그를 붙여 별도 리포트로 추적하되, 방치하면 파이프라인 신뢰도 자체가 무너진다.

### Q. 모놀리스에서 마이크로서비스로 전환할 때 CI-CD 파이프라인 구조는 어떻게 달라지는가?
A. 모놀리스는 단일 파이프라인으로 빌드-테스트-배포가 한 흐름이지만, 서비스별로 파이프라인이 분리되면 서비스 간 계약(API 스펙, 이벤트 스키마)을 깨지 않는지 검증하는 단계가 추가로 필요하다. Consumer-Driven Contract 테스트(Pact 등)나 스키마 레지스트리 검증을 파이프라인에 넣고, 배포 순서/버전 호환성(하위 호환 API 유지)을 관리하는 것이 핵심 차이다. 또한 서비스 수만큼 파이프라인이 늘어나므로 공통 파이프라인 템플릿(재사용 가능한 워크플로)으로 관리 비용을 줄인다.

### Q. 빌드 아티팩트에 취약점 스캔을 넣었는데 CVE가 발견되면 무조건 배포를 막아야 하는가?
배포 후보의 다이제스트가 맞는지 먼저 확인하고, 해당 구성요소와 영향받는 버전이 이미지에 포함됐는지 본다. 조치 우선순위는 심각도와 사용 경로, 수정본·완화책 유무로 정한다. 예외를 허용하는 정책이라면 담당자와 만료 조건을 기록한다. 이미지 목록 하나에 여러 플랫폼이 있을 때의 검사 단위는 [[컨테이너 이미지 보안 스캔]]에서 다룬다.

### Q. GitOps 방식(Argo CD)과 전통적인 Push 기반 배포(CI에서 직접 kubectl apply)의 근본적인 차이는 무엇이고, 왜 GitOps가 더 안전하다고 하는가?
A. Push 방식에서는 CI 러너에 대상 리소스를 바꿀 권한을 준다. 예제처럼 특정 네임스페이스의 Deployment를 수정하고 교체 상태를 조회하는 범위로 좁힐 수 있다. 선언과 실제 상태의 차이(configuration drift)를 계속 감시하려면 별도 관측이 필요하다. GitOps에서는 Argo CD가 실제 상태를 읽고 Git 선언과 비교한다. 권한은 클러스터에 변경을 적용하는 Argo CD에 필요하고, CI의 배포 입력은 Git 변경으로 이어진다. 자동 동기화, 삭제(prune), 수동 변경을 되돌리는 selfHeal은 각각 설정으로 결정한다.

### Q. 파이프라인 단계 중 어떤 것을 PR(머지 전)에서 돌리고, 어떤 것을 머지 후에 돌려야 하는가?
A. 빠르고 결정적인 검증(컴파일, 단위 테스트, 린트, 정적 분석)은 PR 단계에서 필수로 돌려 리뷰어의 시간을 아낀다. 느리거나 외부 인프라에 의존하는 검증(E2E, 부하 테스트, 실제 스테이징 배포 후 통합 테스트)은 머지 후 파이프라인에서 처리해 PR 피드백 루프를 짧게 유지한다. 단, 머지 후 실패가 발견되면 롤백 또는 후속 커밋으로 즉시 대응할 수 있는 체계가 전제되어야 한다.

## 관련 개념
- [배포 전략 Blue-Green Canary Rolling](배포%20전략%20Blue-Green%20Canary%20Rolling.md)
- [관측 가능성 3요소](../모니터링과%20로깅/관측%20가능성%203요소.md) (모니터링/알림)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md) — 배포 job이 Deployment를 갱신한 뒤 어떤 컨트롤러가 Pod를 교체하는지 본다.

## 참고 자료

- [Gradle JaCoCo Plugin](https://docs.gradle.org/current/userguide/jacoco_plugin.html) — Gradle 9.8.1에서 확인한 보고서 생성과 커버리지 규칙 검사, `check` 연결.
- [actions/setup-java](https://github.com/actions/setup-java) — v5 README.
- [Docker Buildx build](https://docs.docker.com/reference/cli/docker/buildx/build/) — `--push`, `--metadata-file`과 `containerimage.digest` 출력.
- [GitHub Actions job outputs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/pass-job-outputs) — `outputs` 및 `needs`를 통한 job 간 다이제스트 전달.
- [Argo CD 3.6.3 Auto Sync](https://github.com/argoproj/argo-cd/blob/v3.6.3/docs/user-guide/auto_sync.md) — 자동 동기화의 `selfHeal`·`prune`과 이력 롤백 제약.
- [Argo CD 3.6.3 Sync Options](https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/docs/user-guide/sync-options.md) — SSA 강제 충돌 처리와 `RespectIgnoreDifferences`의 기존 리소스 조건.
- [Kubernetes Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/) — 1.37의 필드 소유권, 충돌, 값 생략과 이관.
- [GitHub Actions Secure Use](https://docs.github.com/en/actions/reference/security/secure-use) — 최소 권한·액션 커밋 SHA 고정·OIDC, 특권 트리거와 비신뢰 입력 처리.
- [GitHub Actions concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) — GitHub.com의 single/max 대기·cancel-in-progress 제약·대기 시작 시각; GHES 지원과 구분.
- [Workflow cancellation](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-cancellation) — 러너 프로세스 종료 절차와 외부 배포 복구 경계.
- [actions/checkout v6 README](https://github.com/actions/checkout/blob/v6/README.md) — checkout v6 major ref의 persist-credentials·RUNNER_TEMP 저장·후속 Git 인증·post-job 정리.
- [v6 action.yml](https://github.com/actions/checkout/blob/v6/action.yml) — checkout v6 major ref의 persist-credentials 기본 true 및 false 선택; 불변 커밋 고정과 구분.
