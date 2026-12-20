---
category: "인프라와 운영/CI-CD"
tags: ["operations", "ci-cd", "devops", "자동화", "파이프라인"]
aliases: ["Continuous Integration", "Continuous Delivery", "Continuous Deployment"]
updated: 2026-12-20
---

# CI-CD 파이프라인 구성

## 핵심 정의
주문 서비스의 변경을 병합할 때마다 빌드와 테스트를 실행해 통합 문제를 일찍 찾는다. 이것이 **지속적 통합**(Continuous Integration, CI)이다. 빌드한 JAR나 컨테이너 이미지 같은 배포 산출물을 아티팩트(artifact)라고 한다.

검증을 마친 뒤 어디까지 자동으로 진행하는지에 따라 CD의 뜻이 달라진다.

- **지속적 전달**(Continuous Delivery)은 아티팩트를 언제든 운영에 배포할 수 있게 준비한다. 배포 시점은 따로 정한다.
- **지속적 배포**(Continuous Deployment)는 검증을 통과하면 운영 배포까지 진행한다.

이 과정을 코드로 연결한 것이 파이프라인이다. GitHub Actions 예제에서는 커밋 SHA로 소스 코드를 식별하고 [[#GitHub Actions에서 다이제스트를 넘기는 경로|이미지의 다이제스트(digest)]]를 배포 단계로 넘긴다. 배포 명령이 성공해도 [[#종료 코드 0이면 내가 올린 버전의 배포가 끝났을까?|어느 버전의 완료를 확인했는지]] 살펴야 한다.

## 동작 원리 / 구조

### PR 검증과 운영 배포가 갈리는 지점

주문 서비스의 PR에서는 빌드와 테스트 결과를 확인한다. 변경이 `main`에 들어가면 그 커밋으로 이미지를 게시하고, 게시한 다이제스트를 운영 배포까지 사용한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 20
---
flowchart TD
    accTitle: PR 검사와 운영 배포가 나뉘는 흐름
    accDescr: 빌드와 테스트를 통과한 PR에는 검사 결과를 남긴다. main의 변경은 이미지를 게시해 다이제스트를 기록한다. 이미지 검사와 환경별 배포 조건을 통과하면 같은 다이제스트로 배포하고, 롤아웃과 실제 요청 결과를 확인한다.
    A["빌드 · 테스트 통과"] -->|PR| R["검사 결과 표시"]
    A -->|main| F["이미지 게시<br/>다이제스트 기록"]
    F --> G["이미지 검사<br/>배포 조건 확인"]
    G --> J["같은 다이제스트로 배포"]
    J --> K["롤아웃 · 실제 요청 확인"]
```

| 어느 시점인가 | 확인할 근거 |
|---|---|
| 병합 전 | Gradle·Maven의 빌드와 테스트 결과, 필요한 정적 분석과 커버리지 기준 |
| 이미지 게시 후 | 레지스트리가 받은 이미지의 다이제스트와 그 이미지의 스캔 결과 |
| 배포 후 | 컨테이너 교체 상태와 사용자가 실제로 보내는 요청의 결과 |

### 어떤 결과가 다음 단계로 넘어가는가?

한 번의 실행에도 서로 다른 저장소와 결과물을 가리키는 값이 등장한다.

| 예제의 값 | 무엇을 가리키는가? |
|---|---|
| `actions/checkout@` 뒤의 SHA | GitHub가 실행할 액션의 코드 |
| `GITHUB_SHA` | 이번 실행에서 검사할 앱의 소스 커밋 |
| `containerimage.digest` | 레지스트리에 게시한 이미지 |

예를 들어 PR을 열면 `GITHUB_SHA`는 GitHub가 병합 결과를 미리 만든 커밋을 가리킨다. 작업 브랜치 끝의 커밋은 `github.event.pull_request.head.sha`로 찾는다. 아래 예제에서 이미지를 게시하는 시점은 `main`에 새 커밋을 푸시했을 때다. 이때는 푸시한 마지막 커밋의 SHA가 이미지 태그가 된다.

빌드가 내려받은 라이브러리는 [[의존성 취약점 관리#버전 문자열이 같은 두 JAR를 받을 때|같은 버전의 두 JAR가 갈리는 예]]처럼 입력 단계에서 체크섬을 비교할 수 있다.

```text
게시 결과   sha256:…
job 출력   digest = sha256:…
배포 대상   저장소/app@sha256:…
```

아래 배포 작업의 `kubectl set image`를 kubectl v1.38.0과 로컬 검증용 API로 실행했다. Deployment 이름은 `app`, 바꿀 컨테이너 이름도 `app`이다.

| 현재 템플릿 | 변경 요청(PATCH) | 출력 · 종료 코드 |
|---|---:|---|
| 다른 다이제스트 | 1회 | `image updated` · 0 |
| 이미 같은 다이제스트 | 0회 | 출력 없음 · 0 |
| 컨테이너 이름이 `worker`뿐 | 0회 | `app`을 찾지 못함 · 1 |

첫 행에서도 API가 바꾼 것은 Pod 템플릿이다. 컨테이너 교체 완료는 `rollout status`에서, 실제 요청의 성공은 스모크 테스트에서 확인한다.

### 종료 코드 0이면 내가 올린 버전의 배포가 끝났을까?

Deployment `app`의 7번 리비전에서 새 Pod는 목표 3개 중 1개이고 그 하나만 사용 가능하다. `kubectl rollout status deployment/app`에 주는 옵션에 따라 무엇을 기다리는지 비교하자.

| 옵션 | 이후 일어난 일 | 출력과 종료 코드 |
|---|---|---|
| `--watch=false` | 더 기다리지 않음 | 1/3 대기 중 · 0 |
| `--timeout=1s` | 상태가 그대로 유지됨 | 시간 초과 · 1 |
| 기본값 | 리비전 8로 교체 후 완료 | 배포 성공 · 0 |
| `--revision=7` | 리비전 8로 교체 | 리비전 불일치 · 1 |

`--watch=false`는 현재 상태를 한 번 확인한다. 아직 진행 중이면 코드 0으로 끝날 수 있다. 같은 1/3이어도 이미 진행 기한을 넘긴 상태(`ProgressDeadlineExceeded`)를 받았을 때는 1이었다.

기본 대기 모드에서는 **최신 리비전**을 따라간다. 아래 워크플로는 5분간 기다리되 리비전은 고정하지 않는다.

#### 다음 리비전을 미리 지정하면 기다려 줄까?

7번 배포가 끝난 뒤 새 이미지로 템플릿을 바꿨다. API에 기록된 명세의 세대(`metadata.generation`)와 컨트롤러가 확인한 세대(`status.observedGeneration`)가 잠시 다를 수 있다. 다음 두 응답을 차례로 주는 로컬 API에서 `rollout status`를 실행했다.

| 조회 시점 | 명세 세대 | 확인한 세대 | 리비전 |
|---|---:|---:|---:|
| 템플릿 변경 직후 | 20 | 19 | 7 |
| 새 배포 완료 | 20 | 20 | 8 |

첫 행에서 `--revision=8`을 주면 **7과 8이 다르다는 오류로 즉시 종료**한다. kubectl은 컨트롤러가 새 명세를 볼 때까지 기다리기 전에 리비전을 비교한다. 옵션을 빼면 이 사례에서는 둘째 행까지 기다렸다가 성공한다.

배포가 겹칠 수 있다면 새 명세를 확인한 시점에 템플릿의 다이제스트와 리비전을 함께 읽는다. 기대한 이미지인지 대조하고 확인한 리비전을 지정한다. 기다리던 도중 다른 배포로 바뀌면 위 표의 `--revision=7` 사례처럼 감지할 수 있다.

#### Available이 참이면 새 Pod가 모두 준비됐을까?

`Available=True`는 Deployment가 최소 가용 수를 확보했다는 뜻이다. **구버전 Pod도 가용 수에 들어간다.** 명세 세대는 20, 목표와 가용 복제본은 각각 3개로 두고, 앞의 로컬 API가 다음 상태 중 하나를 1초 동안 유지하도록 했다.

kubectl v1.38.0으로 실습 네임스페이스의 `app`을 조회했다. 첫 명령은 JSONPath로 조건의 값만 읽고, 둘째는 `Available` 조건을 기다린다. 셋째는 롤아웃 완료를 기다린다. 각 명령은 **같은 상태로 고정한 API에 따로** 실행했다.

```sh
available='{.status.conditions[?(@.type=="Available")].status}'
kubectl wait deployment/app --timeout=1s \
  --for="jsonpath=${available}=True"

kubectl wait deployment/app --timeout=1s \
  --for=condition=Available

kubectl rollout status deployment/app --timeout=1s
```

| API가 반환한 상태 | JSONPath | 조건 대기 | 롤아웃 |
|---|---|---|---|
| 19세대 상태만 있음 | 성공 | 시간 초과 | 시간 초과 |
| 20세대 확인 · 1개 교체 | 성공 | 성공 | 시간 초과 |
| 20세대 확인 · 3개 교체 | 성공 | 성공 | 성공 |

첫 행은 컨트롤러가 이전 세대에서 기록한 `True`다. JSONPath는 그 값만 확인했다. 조건 대기는 여기서 `status.observedGeneration`이 `metadata.generation`보다 작은지도 확인했다.

둘째 행의 가용 수는 구버전 2개와 신버전 1개의 합이다. 조건 대기는 끝났지만 롤아웃은 새 복제본이 3개 중 1개라는 메시지를 남겼다. 교체 여부를 확인하려면 [[배포 전략 Blue-Green Canary Rolling#새 Pod는 언제 요청을 받고 언제 Available로 세는가?|새 Pod를 가용 수에 넣는 시점]]과 교체된 수를 함께 본다.

### GitHub Actions에서 다이제스트를 넘기는 경로

세 작업(job)은 각각 새 `ubuntu-latest` 러너에서 실행된다. 아래 YAML은 `.github/workflows/ci-cd.yml` 한 파일에 둔다. `main`에 푸시하면 다이제스트가 다음 순서로 이동한다.

1. **게시 단계**인 `publish`가 `GITHUB_OUTPUT`에 `digest`를 쓴다.
2. **이미지 작업**인 `build-image`가 `steps.publish.outputs.digest`를 자기 작업의 `outputs.digest`로 공개한다.
3. **배포 작업**인 `deploy`가 `needs.build-image.outputs.digest`를 읽어 Deployment에 넣을 이미지 주소를 만든다.

**빌드한 JAR도 다음 작업에 있을까?** `needs: build-test`는 실행 순서를 정한다. 첫 러너의 `build/libs/`는 다음 러너에 없으므로 Dockerfile이 어디에서 앱을 가져오는지 확인한다.

- 아래 예제는 이미지 작업이 소스를 다시 체크아웃하고 Dockerfile 안에서 앱을 빌드한다. 테스트 작업에서 만든 JAR와 이미지에 넣은 JAR는 별도 빌드의 결과다.
- `COPY build/libs/app.jar …`로 테스트한 JAR를 넣으려면 첫 작업에서 해당 파일을 아티팩트로 업로드하고 이미지 작업에서 같은 경로로 내려받는다.

프로젝트는 Java 21, Gradle Wrapper와 JaCoCo 플러그인을 쓴다. 예시 주소와 네임스페이스를 바꾸고 각 러너에 주석으로 표시한 도구와 인증을 설정한다. 대상 Deployment와 컨테이너 이름은 모두 `app`이다. 아래 YAML은 다이제스트 전달과 롤아웃 확인까지 보여 준다. [[컨테이너 이미지 보안 스캔#스캔 파이프라인|게시 전 검사와 배포 전 다이제스트 검사]], 배포 뒤 실제 요청을 보내는 스모크 테스트는 별도로 추가한다.

#### 빌드·게시·배포 워크플로 YAML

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
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6
        with:
          persist-credentials: false
      - uses: actions/setup-java@b6effb05e454b25005698d916606bdc6ffcbf961 # v5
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
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6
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
      - run: |
          kubectl -n "$APP_NAMESPACE" rollout status \
            deployment/app --timeout=5m
```

#### 다이제스트를 얻지 못했을 때

위 Bash 단계에서 이미지 게시 결과를 나타내는 메타데이터 파일만 바꿨다. `containerimage.digest`가 `sha256:`과 소문자 16진수 64자리로 구성됐을 때만 `GITHUB_OUTPUT`에 값이 남았다. 이때 배포 작업의 이미지 인수는 `app=registry.example.com/team/app@sha256:…`가 된다. `…`는 실제로 들어갈 64자리를 줄여 쓴 것이다.

- 이미지 설정 파일을 가리키는 `containerimage.config.digest`만 있으면 `jq -e`가 실패한다.
- 값이 `sha256:123`이면 읽기는 되지만 길이 검사에서 멈춘다.

두 경우 모두 `build-image`가 실패해 `deploy`는 건너뛴다. 게시 작업이 성공했어도 배포 작업에 값이 전달되지 않으면 `${IMAGE_DIGEST:?missing digest}`에서 `missing digest` 오류로 멈춘다. 다이제스트 형식 검사만으로는 이미지 출처나 스캔 결과를 확인할 수 없다.

### 커버리지 보고서가 생기면 PR을 통과하는가?

보고서 생성과 기준 위반 검사는 별도 작업이다. Gradle 9.9.4에 Java·JaCoCo 플러그인을 적용했다. 배송비는 주문액 5만 원 이상이면 무료, 미만이면 3천 원이다. 5만 원 주문만 테스트하고 분기 커버리지 기준을 100%로 정했다.

| 실행한 작업 | 커버리지 결과 | 빌드 |
|---|---|---|
| 테스트 자료 없이 검증만 요청 | 검증 생략 | 성공 |
| `build` 후 보고서 생성 | 두 분기 중 하나 실행 · 50% | 성공 |
| 그 실행 자료로 검증 | 50%로 기준 미달 | 실패 |

첫 행의 `clean jacocoTestCoverageVerification`은 테스트 자료를 지우고 검증을 요청했다. 검증 작업이 `test`를 실행하지 않아 `SKIPPED`로 끝났다. 반대로 마지막 행에서 49,999원 주문 테스트를 추가한 뒤 **검증만 다시 실행**해도 여전히 50%로 실패했다. 이전 테스트의 실행 자료가 남아 있었다.

Java·JaCoCo 플러그인을 적용한 단일 프로젝트의 `build.gradle`에서 **분기 기준**과 **실행 순서**를 함께 설정한다. 마지막 두 줄만 넣으면 테스트는 먼저 실행되지만 100% 기준은 적용되지 않는다.

```groovy
jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                counter = 'BRANCH'
                minimum = 1.0
            }
        }
    }
}
jacocoTestCoverageVerification.dependsOn test
check.dependsOn jacocoTestCoverageVerification
```

이제 `./gradlew check`를 실행하면 5만 원 테스트만 있을 때는 검증에서 실패한다. 49,999원 주문의 배송비가 3천 원인지 검사하는 테스트까지 있으면 두 분기를 모두 실행해 통과한다.

### 건너뛴 빌드가 필수 체크에서 대기하는 경우

GitHub.com에서 `build`를 필수 체크로 지정하고 `README.md`만 바꾼 PR을 열었다고 하자. `src/**`가 바뀔 때만 빌드하는 조건을 워크플로의 `pull_request.paths`에 둘 수도, 실행된 워크플로 안에서 작업의 `if`로 검사할 수도 있다.

| 조건을 두는 곳 | 보고된 결과 | 필수 체크 |
|---|---|---|
| 워크플로 | 실행 자체가 없음 | 대기 |
| `build` 작업 | 작업 생략(`skipped`) | 충족 |

필수 확인 작업이 실패한 선행 작업 때문에 함께 건너뛰어질 수도 있다. 결과를 종합하는 작업은 `needs`와 `always()`로 실행 기회를 확보하고, 필수인 선행 작업의 실패·취소를 자체 결과에도 반영한다. 병합 큐를 사용하는 경우에는 큐가 만든 커밋에 대해 체크가 보고되도록 `merge_group` 트리거도 구성한다.

### 설정 캐시가 적중하면 컴파일도 생략될까?

Gradle 9.9.4의 작은 Java 프로젝트에서 빈 캐시로 시작해 `--configuration-cache --build-cache compileJava`를 반복했다. 설정 캐시(Configuration Cache)는 태스크를 구성한 결과를 저장한다. 빌드 캐시(Build Cache)는 태스크의 입력이 일치할 때 이전 출력 파일을 복원한다.

| 직전 실행 뒤 바꾼 것 | 설정 캐시 | `compileJava` |
| --- | --- | --- |
| 첫 실행 | 새로 저장 | 컴파일 실행 |
| 변경 없음 | 재사용 | `UP-TO-DATE` · 기존 출력 유지 |
| `build/`만 제거 | 재사용 | `FROM-CACHE` · 캐시에서 출력 복원 |
| Java 소스의 값 변경 | 재사용 | 컴파일 실행 |
| `build.gradle`의 컴파일 옵션 변경 | 다시 구성 | 컴파일 실행 |

출력을 지운 실행에서 복원한 클래스의 SHA-256은 첫 실행과 같았다. 단, 캐시를 끄고 먼저 컴파일한 뒤 빌드 캐시를 켜면 첫 결과가 달라질 수 있다. 같은 프로젝트에서 기존 출력이 있어 `UP-TO-DATE`로 끝난 뒤 출력을 지웠더니 복원할 항목이 없어 다시 컴파일했다.

### 빌드와 배포가 각각 가져야 할 권한

누가 어디에 접근하는지에 맞춰 권한을 나눈다.

- `build-image`는 레지스트리에 이미지를 게시한다. 비공개 이미지를 내려받는 권한은 Pod를 실행할 쪽에도 필요하다.
- `deploy`는 대상 Deployment를 수정하고 교체 상태를 조회한다. 저장소의 `production` 환경에서 배포 가능한 브랜치와 승인 규칙을 정한다.
- OIDC로 클라우드의 단기 자격 증명을 받는 작업에만 `id-token: write`를 준다. 공급자의 신뢰 조건과 역할 권한, 로그 마스킹과 작업별 시간 제한도 정한다.

`checkout` v6의 기본값은 `persist-credentials: true`다. 인증 정보가 `.git/config` 밖의 `$RUNNER_TEMP`에 있어도 후속 Git 명령이 사용할 수 있다. 예제는 인증이 필요한 후속 명령이 없어 `false`로 껐다. 비공개 서브모듈 조회처럼 인증이 필요한 단계는 따로 구분한다.

`uses`에서 실행할 액션은 검토한 전체 커밋 SHA로 고정한다. 주석의 `v6`만 고쳐도 실행할 코드는 그대로다. 업그레이드할 때는 해당 버전의 커밋을 확인하고 두 작업의 `checkout`을 함께 갱신한다.

## 실무 관점

- **배포 승인**은 누가 무엇을 확인해야 하는지로 정한다. 수동 승인이 필요한 환경에서도 승인 대기 중인 이미지와 실제 배포 이미지가 같은 다이제스트인지 확인한다.
- **피드백 시간**은 PR에서 첫 실패를 알기까지 걸린 시간과 전체 배포 소요 시간을 나눠 본다. 독립된 테스트를 병렬화하고, 느린 검사도 어느 시점에 배포를 막을지 정한다. Gradle의 프로젝트 병렬 실행과 JUnit의 테스트 병렬 실행은 서로 다른 설정이다. 다음 실행이 빨라졌다면 [[#설정 캐시가 적중하면 컴파일도 생략될까?|설정과 태스크 출력 중 재사용한 결과]]를 로그에서 확인한다.
- **빌드 재현성**을 확인할 때는 의존성 잠금 파일과 캐시 입력을 비교한다. 커밋 SHA를 이미지 태그로 써도 태그는 다시 지정할 수 있다. 환경마다 같은 다이제스트를 쓰고 설정과 시크릿은 실행 시 주입한다. [[Docker 이미지와 레이어 구조#Deployment의 이미지 태그를 바꾸면 가져오기 정책도 바뀔까?|이미지 필드만 바꾼 Deployment에 남는 가져오기 정책]]도 확인한다.

### PR 코드·아티팩트와 배포 권한의 신뢰 경계

GitHub Actions의 `pull_request_target`·`workflow_run`은 특권 컨텍스트에서 실행될 수 있다. 이 워크플로가 비신뢰 PR의 head를 checkout해 실행하면, 워크플로 파일 자체가 안전해도 빌드 스크립트·테스트·설치 훅을 통해 자격증명과 저장소 권한을 악용할 수 있다. 비신뢰 코드를 평가하는 단계와 배포 권한을 가진 단계를 분리한다.

단계를 나누는 것만으로 안전해지는 것도 아니다. 비신뢰 단계가 만든 아티팩트·캐시·스크립트를 후속 특권 단계가 실행하거나 설정으로 해석하면 경계가 다시 연결된다. 후속 작업은 산출물의 출처·대상 커밋·형식을 검증하고, 처리 목적에 필요한 데이터만 받아야 한다. 승인 게이트는 이런 입력을 자동으로 신뢰할 수 있게 바꾸지 않는다.

PR 제목·브랜치명 등 외부 입력을 `${{ ... }}`로 `run` 스크립트 본문에 직접 삽입하는 것도 피한다. 액션의 데이터 인자나 중간 환경변수로 넘긴 뒤 올바르게 인용하고, `eval` 등으로 다시 코드화하지 않는다. 토큰 권한을 최소화하는 것과 스크립트 주입을 막는 것은 함께 필요하다.

### 동시 실행 제한과 배포 순서·취소를 구분한다

위 워크플로는 `deploy` job 하나에 `production-app` 그룹을 둔다. 커밋 A를 배포하는 동안 B·C가 차례로 푸시됐다고 하자. 먼저 푸시한 B는 테스트가 느려서, C의 배포 job이 먼저 대기열에 들어간다.

| 그룹에 들어온 순서 | 기본 `queue: single`에서의 결과 |
|---|---|
| A 배포 시작 | A 실행 중 |
| C의 빌드가 끝나고 배포 대기 | C 대기 |
| B의 빌드가 뒤늦게 끝나고 배포 대기 | C 취소, B 대기 |
| A 배포 완료 | B 차례 |

마지막 푸시는 C였지만 대기열에는 B가 남았다. `queue: max`는 B와 C를 모두 보존할 수 있어도 대기에 들어온 시각을 기준으로 삼는다. C가 먼저 배포되고 더 오래된 B가 뒤따를 수 있다. `queue: max`와 `cancel-in-progress: true`는 함께 쓸 수 없다.

- **배포 직전** — 지금 배포하려는 커밋·이미지·환경이 여전히 목표와 일치하는지 확인한다. 다른 브랜치가 같은 환경을 바꿀 수 있다면 공통 배포 대상 기준으로 그룹을 정한다.
- **취소 직후** — 러너의 작업을 중단해도 이미 외부에 제출한 변경은 남을 수 있다. Kubernetes나 클라우드의 실제 상태를 확인한 뒤 다음 작업이 이어받을지 되돌릴지 정한다.

### GitOps 동기화와 Kubernetes 필드 소유권

GitOps에서는 Git에 배포할 상태를 선언하고 Argo CD나 Flux가 클러스터에 반영한다. 같은 복제본 수를 자동 조절기도 바꾼다면 누가 다음 값을 결정할까?

Kubernetes 1.38.0의 서버 측 적용(Server-Side Apply, SSA)은 `managedFields`에 필드별 관리자를 기록한다. 같은 값을 적용하면 소유권을 공유할 수 있다. 다른 관리자가 소유한 값을 바꾸려 하면 기본적으로 `409 Conflict`가 난다. `--force-conflicts`를 쓰면 값을 바꾸면서 소유권도 가져온다. 단독 소유자가 필드를 생략하면 값이 삭제되거나 기본값으로 돌아갈 수 있다.

`git` 관리자가 `orders` Deployment의 `spec.replicas: 3`을 단독으로 소유하고 있다. Kubernetes v1.38.0의 필드 관리자에서 이 값을 임시 관리자에게 넘겨 보자.

```text
git이 바로 생략
  → 필드 제거

임시 관리자도 3 적용
  → 두 관리자가 공동 소유
  → git이 생략
  → 3 유지 · 임시 관리자만 소유
```

첫 경로에서는 Deployment의 기본값이 적용되면 복제본 수가 1이 될 수 있다. 둘째 경로에서 임시 관리자가 강제 적용 없이 4로 바꾸려 하자 공동 소유 중에는 충돌했고, `git`이 소유권을 놓은 뒤에는 성공했다. 실제 이관에서는 `kubectl get deployment orders -o yaml --show-managed-fields`로 값과 소유자를 확인한다.

#### 복제본 수가 유지돼도 관리자가 달라질 수 있다

Argo CD 3.6.7은 `ServerSideApply=true`로 서버 측 적용을 할 때 `--force-conflicts`를 지정한다. Git의 `orders` 명세는 복제본을 3개로 정했지만 자동 조절기가 5개로 늘려 그 필드를 소유하고 있다. 다른 필드의 변경으로 동기화가 일어날 때 Argo CD는 복제본 수를 어떻게 보낼까?

- `ignoreDifferences`만 설정하면 비교 화면에서 차이를 숨겨도 적용 요청에는 **Git 값 3**이 들어간다.
- `RespectIgnoreDifferences=true`도 설정하면 이미 있는 리소스에서 무시 대상 필드의 **실제 값 5**를 복사해 보낸다. 최초 생성 때는 읽을 값이 없어 Git 명세를 적용한다.

각 실험은 자동 조절기가 복제본 5를 단독으로 소유한 상태에서 시작했다. Kubernetes v1.38.0의 필드 관리자에 아래 세 요청을 각각 강제 적용한 뒤 `managedFields`를 비교했다.

| Git 쪽 적용 요청에 들어간 값 | 반영 후 복제본 수와 소유자 |
|---|---|
| Git 값 `3` | 3, Git 관리자 |
| 현재 값 `5` | 5, 자동 조절기와 Git 관리자 공동 소유 |
| `spec.replicas` 생략 | 5, 자동 조절기 |

소유권 이관을 확인할 때는 실제 적용 요청에 복제본 필드가 들어가는지와 `managedFields`의 관리자를 함께 본다.

## 심화 Q&A

### Q. 승인 대기 중 새 이미지가 나오면 무엇을 배포할까?
처음 검증하고 승인한 이미지의 다이제스트를 사용한다. 자동 배포할 때도 검증을 통과한 다이제스트를 운영까지 전달한다. 같은 커밋을 다시 빌드해 다른 이미지가 나왔다면 앞의 검사로 그 내용을 확인할 수 없기 때문이다. 변경 위험과 실패를 탐지하고 복구하는 데 걸리는 시간을 보고 별도 승인이 필요한지 정한다.

### Q. 같은 커밋으로 다시 실행하면 통과하는 테스트는 무엇부터 살피는가?
간헐적으로 실패하는 테스트(flaky test)는 실패한 실행의 조건을 남기고 한 가지씩 바꾼다.

- 단독 실행에서만 통과하면 앞 테스트가 바꾼 DB 행이나 공유 객체를 확인한다.
- 병렬 실행에서만 실패하면 포트나 테스트 데이터의 키를 나눠 다시 실행한다.
- 자정 전후에만 실패하면 [[단위 테스트와 통합 테스트 경계#Q. 자정에 만료되는 쿠폰을 기다리지 않고 검사하려면?|시계를 고정]]하고 경계 양쪽을 검사한다.

자동 재시도가 성공해도 첫 실패의 로그와 실행 순서는 보관한다. 일시적으로 분리한 검사는 별도 결과와 담당자를 추적한다.

### Q. 서비스를 독립적으로 배포할 때 어떤 조합을 더 검사하는가?
새 서버와 아직 배포 중인 구버전 소비자를 함께 검사한다. 주문 응답에 `ON_HOLD`가 추가되면 새 서버의 테스트는 통과해도 기존 앱은 [[API 버저닝 전략#필드 추가와 응답 값의 확장을 같은 호환성으로 보지 않는다|상태 값을 읽다가 실패]]할 수 있다. 소비자가 읽을 수 있는 응답과 이벤트를 계약 테스트에 넣고, 새 값을 읽는 쪽을 먼저 바꿀지 결정한다.

### Q. 이미지 스캔에서 CVE가 발견되면 언제 배포를 막는가?
배포 후보의 다이제스트가 맞는지 먼저 확인하고, 해당 구성요소와 영향받는 버전이 이미지에 포함됐는지 본다. 조치 우선순위는 심각도와 사용 경로, 수정본·완화책 유무로 정한다. 예외를 허용하는 정책이라면 담당자와 만료 조건을 기록한다. 이미지 목록 하나에 여러 플랫폼이 있을 때의 검사 단위는 [[컨테이너 이미지 보안 스캔]]에서 다룬다.

### Q. CI가 직접 배포할 때와 GitOps에서 누가 클러스터를 변경하는가?
직접 배포에서는 예제의 CI 러너가 Deployment를 수정하고 교체 상태를 조회한다. GitOps에서는 CI가 Git의 선언을 갱신하고, Argo CD가 실제 상태와 비교해 동기화한다. 변경 권한이 필요한 주체도 달라진다.

Argo CD는 자동 동기화, Git에서 삭제한 리소스 정리(`prune`), 수동 변경 복원(`selfHeal`)을 각각 설정한다. 3.6.7에서는 자동 동기화가 켜진 Application에 이력 롤백을 실행할 수 없다. Git에서 이미지와 설정을 이전 버전으로 되돌린 뒤 동기화 결과를 확인한다.

어느 방식이든 코드와 함께 DB가 되돌아가지는 않는다. DB 작업이 실패했다면 재배포 전에 [[데이터베이스 마이그레이션 도구#실패한 changeset의 열이 남는 경우|스키마에 남은 변경과 적용 이력]]을 함께 확인한다.

### Q. 병합 전에 어느 테스트까지 실행할까?
실패한 변경이 `main`에 들어왔을 때의 영향과 피드백 시간을 함께 본다. 컴파일과 단위 테스트처럼 빠른 검사는 PR에서 실행한다. 구버전 소비자를 깨뜨리는 변경이라면 계약 검사도 병합 조건에 넣는다. 긴 부하 테스트를 병합 뒤에 실행한다면 실패를 보고 어떤 이미지의 운영 배포를 멈출지 정해 둔다.

## 관련 개념
- [배포 전략 Blue-Green Canary Rolling](배포%20전략%20Blue-Green%20Canary%20Rolling.md)
- [관측 가능성 3요소](../모니터링과%20로깅/관측%20가능성%203요소.md) (모니터링/알림)
- [Kubernetes 핵심 오브젝트](../오케스트레이션/Kubernetes%20핵심%20오브젝트.md) — 배포 job이 Deployment를 갱신한 뒤 어떤 컨트롤러가 Pod를 교체하는지 본다.

## 참고 자료

### 빌드와 작업 간 파일 전달

- [GitHub 호스팅 러너](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) · [작업 간 아티팩트 공유](https://docs.github.com/en/actions/tutorials/store-and-share-data) — `ubuntu-latest` 실행 환경과 작업 간 파일 전달.
- [GitHub Actions 이벤트](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request) — `pull_request`의 병합 결과와 `push`의 마지막 커밋에 따른 `GITHUB_SHA` 값.
- [actions/setup-java v5](https://github.com/actions/setup-java/blob/b6effb05e454b25005698d916606bdc6ffcbf961/README.md) — Temurin 선택과 `java-version` 지정.
- [Gradle 9.9.4 Configuration Cache](https://docs.gradle.org/9.9.4/userguide/configuration_cache.html) · [Build Cache](https://docs.gradle.org/9.9.4/userguide/build_cache.html) — 설정 그래프와 태스크 출력의 재사용 범위.
- [Gradle 9.9.4 JaCoCo Plugin](https://docs.gradle.org/9.9.4/userguide/jacoco_plugin.html) — 보고서 생성과 커버리지 규칙 검사, 테스트와 `check` 연결.
- [Docker Buildx build](https://docs.docker.com/reference/cli/docker/buildx/build/) — `--push`, `--metadata-file`과 `containerimage.digest` 출력.
- [GitHub Actions job outputs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/pass-job-outputs) — `outputs` 및 `needs`를 통한 job 간 다이제스트 전달.

### 병합 조건과 러너 권한

- [GitHub 필수 상태 체크](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks#handling-skipped-but-required-checks) — 워크플로 생략과 개별 작업 생략, 선행 작업 결과와 병합 큐 이벤트.
- [GitHub Actions Secure Use](https://docs.github.com/en/actions/reference/security/secure-use) — 최소 권한·액션 커밋 SHA 고정·OIDC, 특권 트리거와 비신뢰 입력 처리.
- [actions/checkout v6](https://github.com/actions/checkout/blob/d23441a48e516b6c34aea4fa41551a30e30af803/README.md) · [입력 기본값](https://github.com/actions/checkout/blob/d23441a48e516b6c34aea4fa41551a30e30af803/action.yml) — `persist-credentials`의 기본값 `true`, `$RUNNER_TEMP`에 저장한 인증 정보의 사용과 정리.
- [GitHub Actions concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) — GitHub.com의 single/max 대기·cancel-in-progress 제약·대기 시작 시각.
- [Workflow cancellation](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-cancellation) — 러너 프로세스 종료 절차와 외부 배포 복구 경계.

### 배포 상태와 GitOps 동기화

- kubectl v1.38.0 [이미지 변경 요청](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/cmd/set/set_image.go#L248-L302) · [Deployment 상태 판단](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/polymorphichelpers/rollout_status.go#L66-L91) — 컨테이너 이름과 변경 유무, 리비전과 세대 비교 순서.
- [Deployment 상태 조건](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#deployment-status) · [kubectl wait](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/) — `Available`이 뜻하는 최소 가용 수와 두 가지 대기 조건.
- kubectl v1.38.0 [조건과 세대 비교](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/cmd/wait/condition.go#L70-L81) · [관찰한 세대의 출처](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/cmd/wait/condition.go#L193-L200) · [JSONPath의 값 비교](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/cmd/wait/json.go#L72-L92) — 상태의 세대가 이전 명세를 가리킬 때 달라지는 결과.
- [kubectl rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/) · [v1.38.0 대기 종료 분기](https://github.com/kubernetes/kubectl/blob/v0.38.0/pkg/cmd/rollout/rollout_status.go#L198-L226) — 최신 리비전과 지정한 리비전의 관찰, `--watch=false`의 판정 범위.
- [Argo CD 3.6.7 Auto Sync](https://github.com/argoproj/argo-cd/blob/v3.6.7/docs/user-guide/auto_sync.md) — 자동 동기화의 `selfHeal`·`prune`과 이력 롤백 제약.
- [Argo CD 3.6.7 Sync Options](https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/docs/user-guide/sync-options.md) · [동기화 대상의 필드 처리](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/sync.go#L495-L579) — 강제 적용과 `RespectIgnoreDifferences`에서 실제 값을 복사하는 범위.
- [Kubernetes Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/) · [v1.38.0 필드 관리자](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/apimachinery/pkg/util/managedfields/managedfieldstest/testfieldmanager.go) — 필드 소유권, 충돌, 값 생략과 이관.
