---
category: "인프라와 운영/컨테이너"
tags: ["operations", "docker", "container", "이미지빌드", "devops"]
updated: 2026-12-01
---

# Docker 이미지와 레이어 구조

## 핵심 정의
Docker 이미지(image)는 컨테이너가 사용할 파일과 실행 설정을 담은 읽기 전용 템플릿이다. 주문 앱의 JAR를 이미지에 한 번 넣으면 여러 컨테이너가 같은 파일 레이어(layer)를 공유할 수 있다. 실행 중 한 컨테이너에서 바꾼 파일은 그 컨테이너의 쓰기 레이어에 남는다.

## 동작 원리 / 구조

### 레이어와 캐시
다음 Dockerfile에서 주문 앱의 JAR만 바뀌었다고 하자. 기본 이미지와 JRE는 그대로 쓰고, `COPY`가 새 JAR를 넣는다.

```dockerfile
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
ARG JAR_FILE=build/libs/app.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

빌드 컨텍스트의 기본 경로 `build/libs/app.jar`에 실행 가능한 JAR가 있어야 한다. 실제 파일명이 다르면 `--build-arg JAR_FILE=경로`로 지정한다. `.dockerignore`가 그 경로를 빌드 컨텍스트에서 제외하면 `COPY`가 실패한다.

```mermaid
flowchart TD
    accTitle: 두 컨테이너가 같은 이미지를 사용할 때의 파일 계층
    accDescr: 기본 이미지와 앱 파일의 읽기 전용 레이어를 함께 사용한다. 실행한 각 컨테이너에는 별도의 쓰기 레이어가 생긴다.
    subgraph Image[공유하는 읽기 전용 이미지]
        Base["Ubuntu · JRE"] --> Jar["앱 레이어<br/>app.jar"]
    end
    Jar --> A["컨테이너 A<br/>A의 쓰기 레이어"]
    Jar --> B["컨테이너 B<br/>B의 쓰기 레이어"]
```

JRE는 `FROM`으로 고른 기본 이미지에 있다. `COPY`는 파일 변경분을 더하고, `ENTRYPOINT`는 시작할 명령을 이미지의 실행 설정에 기록한다. 컨테이너에서 보이는 파일 트리는 OverlayFS 같은 유니온 파일시스템이 레이어를 겹친 결과다.

빌드 캐시는 명령·입력·의존 단계를 기준으로 재사용 여부를 결정한다. 순차 빌드에서는 바뀐 단계에 의존하는 작업이 다시 실행된다. BuildKit의 독립적인 stage나 `COPY --link`로 분리한 파일 레이어는 의존 관계에 따라 재사용할 수 있다.

### 레이어 다이제스트와 DiffID

OCI(Open Container Initiative) 이미지 명세 1.1.1에서 매니페스트(manifest)는 실행 설정 JSON과 파일 변경분을 담은 각 레이어를 가리킨다. 같은 레이어도 어느 바이트에서 해시를 계산하는지에 따라 식별값이 달라진다.

파일 변경분을 tar 스트림으로 묶은 뒤 gzip으로 압축해 레지스트리에 보낸다고 하자. **DiffID**는 tar 원본 바이트의 해시이고, **매니페스트의 레이어 digest**는 레지스트리에 보낸 압축 바이트의 해시다.

파일 하나를 담은 같은 tar를 기준으로, 한 조건씩 바꿔 SHA-256을 계산하면 다음처럼 갈린다.

| 기준에서 바꾼 조건 | DiffID | 레이어 digest |
|---|---|---|
| gzip 헤더의 시각만 변경 | 같음 | 달라짐 |
| tar 안에 기록된 파일 시각만 변경 | 달라짐 | 달라짐 |

두 번째 행에서도 파일의 **내용**은 같다. 두 경우 모두 레이어 digest가 달라져 이를 참조하는 매니페스트의 digest도 바뀐다. 반면 Docker의 `COPY` 캐시는 원본 파일의 수정 시각만 바뀌어도 기존 결과를 재사용할 수 있다. 캐시를 재사용할지 결정하는 단계와 새로 만든 tar를 식별하는 단계는 입력이 다르다.

이미지 설정의 `rootfs.diff_ids`에는 DiffID가 적용 순서대로 담긴다. ChainID는 한 레이어에 이르기까지 앞서 적용한 레이어의 순서도 반영한다.

### Copy-on-Write와 스토리지 드라이버
Linux OverlayFS에서 컨테이너가 읽기 전용 레이어의 파일 내용을 처음 수정하면, 해당 파일을 쓰기 레이어로 복사한 뒤 수정한다(copy-on-write, CoW). 같은 이미지로 실행한 다른 컨테이너는 원래 파일을 계속 읽는다. Docker Engine 29.0 이후 신규 설치는 기본적으로 containerd 이미지 저장소와 스냅샷터를 사용한다. 업그레이드한 설치에서는 기존 `overlay2` 드라이버를 유지할 수 있다.

볼륨을 별도로 마운트하지 않은 예다. 같은 이미지에서 시작한 A와 B는 `/app/settings`의 기본값을 읽는다.

- A가 값을 수정하면 A의 쓰기 레이어에 복사본이 생긴다. A는 새 값을 읽는다.
- B의 쓰기 레이어는 바뀌지 않았다. B는 이미지 레이어에서 기본값을 계속 읽는다.

### 이미지 삭제와 레이어 잔존
`docker rmi`로 이미지를 지워도 다른 이미지가 참조 중인 레이어는 실제로 삭제되지 않고 참조 카운트만 줄어든다. image prune은 기본적으로 dangling 이미지를 지우고 -a는 컨테이너가 참조하지 않는 미사용 이미지까지 대상으로 한다. build cache는 builder/buildx prune으로 관리하며 이미지 삭제 때 참조 없는 blob이 자동 정리될 수도 있다.

예제 JRE21 tag는 선택한 기준이며 최신성·불변성을 보장하지 않는다. build arg로 정확히 하나의 실행 JAR를 지정해 plain JAR나 여러 JAR wildcard 충돌을 피한다. 뒤 레이어에서 파일을 삭제해도 이전 레이어 blob에는 내용이 남는다. 시크릿은 COPY/ARG/ENV 대신 BuildKit secret mount로 전달하고 최종 산출물에 복사되지 않게 한다. RUN의 네트워크 패키지 저장소 변경은 명령이 같으면 캐시를 자동 무효화하지 않으며 COPY/ADD는 mtime만 바뀐 경우 캐시를 유지한다.

## 실무 관점
- **레이어 순서 최적화**: 변경 빈도가 낮은 것(OS 패키지 설치, 의존성 설치)을 앞쪽에, 변경 빈도가 높은 것(애플리케이션 코드)을 뒤쪽에 배치해 캐시 재사용률을 높인다. Spring Boot의 경우 의존성(`build.gradle`, `pom.xml`)을 먼저 `COPY`하고 의존성 다운로드를 수행한 뒤, 소스 코드를 나중에 `COPY`하는 방식이 표준 패턴이다.
- **멀티스테이지 빌드(multi-stage build)**. 빌드와 실행 스테이지를 분리해 최종 이미지에는 JRE와 실행 산출물을 남긴다. Spring Boot 4.2.0에서 `spring-boot:build-image`는 클라우드 네이티브 빌드팩(Cloud Native Buildpacks)으로 이미지를 만든다. Dockerfile에서 레이어드 JAR(layered JAR)를 직접 조립하는 방식은 아래 질문에서 다룬다.
- **흔한 실수**: `COPY . .`를 최상단에서 실행해 코드 한 줄만 바뀌어도 이후 의존성 설치 레이어까지 캐시가 깨지는 패턴. `.dockerignore`를 설정하지 않아 `.git`, `node_modules`, 빌드 산출물 등이 컨텍스트로 전송되며 빌드가 느려지고 이미지가 비대해지는 문제.
- **이미지 크기와 보안**: 불필요한 레이어(디버그 도구, 캐시 파일)가 남으면 이미지가 커지고 공격 표면(attack surface)도 늘어난다. `alpine`이나 `distroless` 같은 경량 base 이미지, 멀티스테이지에서 최종 스테이지에 빌드 도구를 포함하지 않는 방식으로 대응한다.
- **튜닝 포인트**: `RUN` 명령어를 `&&`로 묶어 하나의 레이어로 합치면 레이어 수와 중간 산출물을 줄일 수 있지만, 캐시 세분화(granularity)와는 트레이드오프가 있다. BuildKit의 캐시 마운트(`--mount=type=cache`)를 사용하면 Gradle/Maven 의존성 캐시를 레이어에 굽지 않고 빌드 간 재사용할 수 있다.

### 빌드 시크릿을 바꿔도 캐시는 자동 무효화되지 않는다

BuildKit 시크릿 마운트의 내용은 빌드 캐시 체크섬에 포함되지 않는다. 시크릿 ID·마운트 경로 같은 속성은 포함되지만, 토큰 값만 교체하면 해당 RUN 단계가 캐시로 재사용될 수 있다. 따라서 토큰을 회수한 뒤 빌드가 성공했다는 사실만으로 새 토큰의 인증이나 의존성 다운로드를 실제로 수행했다고 판단하지 않는다.

새 인증 정보로 단계를 다시 실행해야 한다면 비밀이 아닌 교체 리비전을 캐시 무효화용 build argument로 전달하거나 필요한 단계의 캐시를 비활성화한다. 실제 시크릿 값을 ARG에 넣어 무효화하지 않는다. 또한 시크릿 마운트는 명령 실행 중 전달 수단이다. 빌드 명령이 그 값을 로그에 출력하거나 결과 파일에 복사하면 그 출력까지 보호해 주지 않으므로, 이미지·빌드 로그·산출물을 따로 확인한다.

### ENTRYPOINT 형식은 종료 신호 전달에도 영향을 준다

위 예제의 exec 형식 `ENTRYPOINT ["java", "-jar", "app.jar"]`는 셸을 거치지 않고 JVM을 실행한다. Linux 컨테이너에서 `ENTRYPOINT java -jar app.jar` 같은 셸 형식으로 바꾸면 `/bin/sh -c`가 앞에 남아 종료 신호가 JVM에 전달되지 않을 수 있다. 애플리케이션에 우아한 종료(graceful shutdown)를 설정했어도 신호를 받지 못하면 종료 유예 시간 뒤 강제 종료될 수 있으므로, 실행 설정도 [[Kubernetes 프로브와 안전한 종료]]와 함께 점검한다.

초기화 스크립트를 진입점으로 쓸 때는 마지막에 `exec java -jar /app/app.jar`처럼 주 프로세스로 교체하거나 신호 전달·자식 프로세스 회수를 명시적으로 처리한다. exec 형식은 셸의 환경변수 치환도 수행하지 않으므로 `"$JAVA_OPTS"`를 JSON 인자로 넣으면 하나의 리터럴 인자가 된다. JVM 옵션을 전달하는 경로와 실제 프로세스 인자를 확인하고, 셸 확장을 추가하려다 신호 전달을 다시 끊지 않도록 한다.

## 심화 Q&A

### Q. `COPY`와 `ADD`는 캐시 무효화 관점에서 어떻게 다른가?
A. BuildKit에서 로컬 입력을 사용하는 `COPY`와 `ADD`는 내용과 권한 같은 파일 메타데이터를 캐시 판정에 사용한다. 수정 시각(`mtime`)만 바뀌면 캐시를 유지한다. 로컬 파일을 그대로 복사할 때는 `COPY`를 쓰고, 로컬 tar 자동 풀기나 원격 소스가 필요할 때 `ADD`를 사용한다. 원격 HTTP 파일의 내용까지 고정하려면 지원되는 Dockerfile 프런트엔드에서 `ADD --checksum=sha256:…`로 기대 다이제스트를 명시한다.

### Q. 같은 base 이미지를 쓰는 컨테이너 10개를 띄우면 디스크 사용량이 10배가 되는가?
A. 같은 Docker 호스트의 이미지 저장소에서 같은 이미지를 쓰는 컨테이너 10개는 읽기 전용 이미지 레이어를 공유한다. 각 컨테이너의 쓰기 가능 레이어는 별도다. 컨테이너별 가상 크기(virtual size)를 합산하면 공유 부분을 여러 번 셈하게 된다. 서로 다른 호스트의 로컬 저장소는 각각 계산한다. 앱이 이미지의 큰 파일 일부만 수정해도 스토리지 드라이버의 복사 단위에 따라 실제 사용량이 수정한 바이트 수보다 많이 늘 수 있다.

### Q. 레이어드 JAR(layered jar)와 일반 fat JAR를 그대로 이미지에 넣는 방식의 차이는 무엇인가?
A. 실행 JAR를 한 번에 `COPY`하면 코드 일부가 바뀌어도 그 JAR 전체가 새 레이어에 들어간다. Spring Boot 4.2.0에서는 빌드 스테이지에서 `java -Djarmode=tools -jar application.jar extract --layers --destination extracted`로 꺼낸다. 런타임 스테이지에서는 `dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application`의 **각 디렉터리 내용**을 차례로 같은 작업 디렉터리에 복사한다.

이 작업 디렉터리에서 추출된 `application.jar`를 실행하고 같은 위치의 `lib/`를 유지한다. 다른 입력이 그대로이고 앱 코드만 바뀌면 앞의 의존성 레이어를 재사용할 수 있다. SNAPSHOT 의존성이나 Boot 로더도 바뀌면 해당 복사 단계의 캐시를 따로 본다.

### Q. 이미지 다이제스트(digest)와 태그(tag)의 차이는 무엇이며 왜 프로덕션에서 다이제스트 고정이 권장되는가?
A. 태그(예: `myapp:latest`)는 레지스트리 정책에 따라 다른 이미지를 가리킬 수 있다. 다이제스트(`sha256:...`)는 매니페스트 또는 이미지 인덱스 내용의 해시다. 배포에서 다이제스트를 고정하면 참조 대상을 재현할 수 있다. 롤백하려면 그 대상과 레이어도 계속 가져올 수 있어야 한다. 예를 들어 ECR에서 이미지가 수명주기 정책으로 삭제되거나 아카이브되면 해당 다이제스트를 적어둬도 곧바로 가져올 수 없으므로 배포·롤백에 필요한 보존 기간을 맞춘다.

### Q. 멀티 아키텍처(multi-arch) 이미지는 레이어 구조와 어떤 관계가 있는가?
A. 멀티 아키텍처 이미지는 하나의 이미지 인덱스(manifest list) 아래 아키텍처별(amd64, arm64 등) 매니페스트와 그에 대응하는 레이어 셋이 별도로 존재하는 구조다. 즉 아키텍처별 바이너리 레이어는 다르지만 동일한 내용의 리소스 레이어는 digest가 같으면 공유 가능하며, 클라이언트는 자신의 아키텍처에 맞는 매니페스트만 pull한다. `docker buildx`로 여러 아키텍처를 한 번에 빌드해 하나의 태그 아래 인덱스로 묶는 것이 일반적인 방식이다.

### Q. 컨테이너를 삭제하지 않고 재시작만 반복하면 쓰기 가능 레이어는 어떻게 되는가?
A. 같은 컨테이너를 재시작하면 쓰기 가능 레이어는 유지되고, 컨테이너를 삭제하면 그 레이어도 사라진다. 앱이 컨테이너 내부 파일에 직접 쓰는 로그·임시 파일은 그 레이어에 쌓인다. 반면 표준 출력·표준 오류로 보낸 로그는 설정한 로깅 드라이버가 처리한다. 기본 `json-file` 드라이버는 별도 설정 없이는 로그를 회전하지 않으므로, 호스트 디스크가 찼는데 쓰기 레이어가 작다면 드라이버와 로그 회전 설정도 확인한다. 컨테이너를 교체해도 남겨야 하는 데이터는 별도 볼륨에 둔다.

## 관련 개념
- [컨테이너 네트워킹](컨테이너%20네트워킹.md)
- [컨테이너 이미지 보안 스캔](../보안%20운영/컨테이너%20이미지%20보안%20스캔.md)
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md)

## 참고 자료

- [OCI Image Manifest](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md) — 1.1.1의 이미지 config와 레이어 blob 디스크립터.
- [OCI Image Configuration](https://github.com/opencontainers/image-spec/blob/v1.1.1/config.md#layer-diffid) — 1.1.1의 DiffID, 적용 순서를 반영하는 ChainID, `rootfs.diff_ids`.
- [OCI Image Layer Filesystem Changeset](https://github.com/opencontainers/image-spec/blob/v1.1.1/layer.md#file-attributes) — 1.1.1 레이어 tar의 파일 속성과 미디어 유형.
- [Docker 이미지 다운로드](https://docs.docker.com/reference/cli/docker/image/pull/) — 이미지 다이제스트로 참조 고정.
- [ECR 수명주기 정책](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html) — 삭제·아카이브 규칙과 인덱스가 참조하는 이미지의 처리.
- [Docker containerd image store](https://docs.docker.com/engine/storage/containerd/) — Engine29.0+ 신규설치 기본.
- [Docker Cache invalidation](https://docs.docker.com/build/cache/invalidation/) — 파일checksum·mtime 제외·RUN캐시; Dockerfile frontend docker/dockerfile:1·BuildKit의 시크릿 내용/속성 캐시 참여 차이.
- [Docker Pruning](https://docs.docker.com/engine/manage-resources/pruning/) — dangling image·unused image·build cache 구분.
- [Docker Build secrets](https://docs.docker.com/build/building/secrets/) — BuildKit RUN 시크릿 마운트 수명; 명령 출력·산출물 유출과 구분.
- [Spring Boot Dockerfiles](https://docs.spring.io/spring-boot/reference/packaging/container-images/dockerfiles.html) — Boot 4.2.0의 `jarmode=tools` 레이어 추출과 별도 `COPY`.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) — Dockerfile frontend `docker/dockerfile:1`의 `ADD` 로컬 tar 처리·HTTP `--checksum`, Linux 컨테이너의 exec/shell `ENTRYPOINT`와 변수 치환.
- [Docker의 OverlayFS 동작](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/) — 읽기 전용 하위 레이어의 파일을 처음 변경할 때의 복사 단위.
- [Docker 스토리지 드라이버](https://docs.docker.com/engine/storage/drivers/) — 공유 레이어와 컨테이너별 가상 크기, 쓰기 레이어 집계에서 빠지는 로깅 드라이버 파일.
- [Docker 로깅 드라이버 설정](https://docs.docker.com/engine/logging/configure/) — 기본 json-file 드라이버의 로그 회전 설정과 적용 범위.
