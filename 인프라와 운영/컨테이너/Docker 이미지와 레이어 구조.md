---
category: "인프라와 운영/컨테이너"
tags: ["operations", "docker", "container", "이미지빌드", "devops"]
aliases: ["Dockerfile"]
updated: 2026-12-20
---

# Docker 이미지와 레이어 구조

## 핵심 정의
Docker 이미지(image)는 컨테이너가 쓸 파일과 실행 설정을 담은 읽기 전용 템플릿이다. 주문 앱의 JAR를 이미지에 한 번 넣으면 여러 컨테이너가 같은 파일 레이어(layer)를 공유할 수 있다.

같은 이미지로 A와 B를 띄우고 A에서 설정을 고쳤다. B에서 [[#Copy-on-Write와 스토리지 드라이버|원래 값이 보이는 이유]]는 두 컨테이너의 쓰기 레이어가 분리돼 있기 때문이다. 반대로 새 이미지로 바꿨는데도 이전 설정이 보이면 [[#이미지 안에 넣은 설정 파일이 실행 중 보이지 않을 때|그 경로에 연결된 볼륨]]을 확인한다.

## 동작 원리 / 구조

### 레이어와 캐시
주문 앱의 실행 JAR만 바뀌었다고 하자. 기본 이미지의 Java 실행 환경(Java Runtime Environment, JRE)은 그대로 두고 `COPY`로 새 JAR를 넣는다. 다음은 프로젝트 루트가 빌드 컨텍스트(빌더에 보낼 파일의 범위)이고 `build/libs/app.jar`가 이미 빌드된 경우다.

```dockerfile
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
ARG JAR_FILE=build/libs/app.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

`docker build`에서 `--build-arg JAR_FILE=경로`로 실행할 JAR 하나를 지정할 수도 있다. JAR가 여럿이면 와일드카드가 의존성이 빠진 JAR까지 선택할 수 있다. 지정한 파일이 `.dockerignore`로 제외되면 `COPY`는 실패한다.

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

### Copy-on-Write와 스토리지 드라이버
Linux OverlayFS에서 읽기 전용 레이어의 파일 내용을 처음 수정하면 해당 파일을 컨테이너의 쓰기 레이어로 복사한 뒤 수정한다(copy-on-write, CoW). 같은 이미지의 다른 컨테이너는 원래 파일을 읽는다.

Docker Engine 29.0 이후 신규 설치는 기본적으로 containerd 이미지 저장소와 스냅샷터를 사용한다. 업그레이드한 설치에서는 기존 `overlay2` 드라이버를 유지할 수 있다.

이번에는 앱 대신 설정 파일을 비교한다. `orders:v1`의 `/app/settings/default.yml`에 `mode: v1`이 있다. Linux의 Docker Engine 29.10.2에서 마운트 없이 컨테이너 A와 B를 띄우고 A만 값을 `custom`으로 바꾼 뒤 둘 다 멈췄다.

| 다음에 파일을 읽은 곳 | 읽은 값 |
|---|---|
| A를 다시 시작 | `custom` |
| 같은 이미지의 B | `v1` |
| A를 지운 뒤 같은 이름으로 새로 생성 | `v1` |

`docker diff orders-a`에서 `C /app/settings/default.yml`의 `C`는 변경(changed)을 뜻한다. B의 변경 목록은 비어 있었다. 컨테이너 이름이 같아도 새로 만들면 쓰기 레이어가 달라진다.

### 이미지 안에 넣은 설정 파일이 실행 중 보이지 않을 때

이미지를 `orders:v2`로 교체했는데도 `mode: v1`이 보이면 어느 파일을 읽었을까?

빈 실습 디렉터리에 다음 Dockerfile을 저장한다. Linux에서 Alpine 3.25.1의 `cat`이 작업 디렉터리의 파일을 읽는다.

```dockerfile
FROM alpine:3.25.1
WORKDIR /app/settings
COPY default.yml .
CMD ["cat", "default.yml"]
```

로컬의 `orders:v1`과 `orders:v2` 태그를 실습 이미지에 붙인다. 이미 사용 중인 태그라면 빌드와 실행 양쪽에 다른 이름을 쓴다. 같은 셸에서 세 컨테이너를 차례로 실행한다.

```sh
for version in v1 v2; do
  echo "mode: $version" > default.yml
  docker build -t "orders:$version" .
done

cfg=$(docker volume create)
mount="type=volume,src=$cfg,dst=/app/settings"
docker run --rm --mount "$mount" orders:v1
docker run --rm --mount "$mount" orders:v2
docker run --rm orders:v2
docker volume rm "$cfg"
```

출력은 `mode: v1` → `mode: v1` → `mode: v2`였다. 첫 실행에서 Docker가 빈 볼륨에 `v1` 파일을 복사한다. `--rm`으로 컨테이너를 지워도 이름으로 연결한 볼륨은 남아 두 번째 실행에서도 `v1`을 읽는다. 세 번째는 마운트 없이 이미지에서 `v2`를 읽는다. 마지막 명령은 실습용 볼륨을 지운다.

같은 `orders:v2`를 두고 `/app/settings`의 마운트 조건만 바꿔 보자.

| 마운트 조건 | `default.yml`을 읽은 결과 |
|---|---|
| 빈 호스트 디렉터리 바인드 | 파일이 없다. |
| 빈 볼륨 · 기본 옵션 | `mode: v2`가 복사된다. |
| 빈 볼륨 · `volume-nocopy` | 파일이 없다. |
| 앞서 `v1`에서 채운 볼륨 | `mode: v1`이 남는다. |

볼륨에 다른 파일만 있어도 빈 볼륨으로 취급하지 않으므로 `default.yml`은 복사되지 않는다. 바인드 마운트에서는 호스트 디렉터리에 뒤늦게 추가한 파일도 같은 경로에서 읽을 수 있다.

마운트는 같은 경로의 이미지 파일을 가린다. 운영 설정이 오래됐다면 실제 연결된 볼륨과 이관할 값을 확인한다.

#### Compose에서 재시작하면 어떤 값이 바뀔까?

Docker Compose 5.8.1로 `orders:v1`에 이름 있는 볼륨 `settings`를 연결했다. 앞과 같은 경로를 마운트하고 파일을 비교할 수 있게 실행 명령은 `sleep 600`으로 바꿨다. 마운트 밖의 `/tmp/flag`에는 `old`를 썼다.

이제 `compose.yaml`에서 이미지 태그와 환경변수 `MODE`를 둘 다 `v1`에서 `v2`로 바꾼다. 아래는 `docker compose` 뒤에 붙인 명령 순서와 컨테이너 안에서 읽은 값이다.

| 명령 | `MODE` | `flag` | 볼륨 |
|---|---|---|---|
| `restart api` | `v1` | `old` | `v1` |
| `up -d --no-recreate` | `v1` | `old` | `v1` |
| `up -d` | `v2` | 없음 | `v1` |

처음 두 행은 컨테이너 ID가 그대로였다. 마지막에 Compose가 변경을 반영해 새 컨테이너를 만들면서 쓰기 레이어가 바뀌었다. 볼륨은 다시 연결했다. 여기서 `up -d --force-recreate`로 한 번 더 교체해도 볼륨의 `default.yml`은 여전히 `mode: v1`이었다.

### 레이어 다이제스트와 DiffID

OCI(Open Container Initiative) 이미지 명세 1.1.1에서 매니페스트(manifest)는 실행 설정 JSON과 파일 변경분을 담은 각 레이어를 가리킨다. 같은 레이어도 어느 바이트에서 해시를 계산하는지에 따라 식별값이 달라진다.

파일 변경분을 tar 스트림으로 묶은 뒤 gzip으로 압축해 레지스트리에 보낸다고 하자. **DiffID**는 tar 원본 바이트의 해시이고, **매니페스트의 레이어 digest**는 레지스트리에 보낸 압축 바이트의 해시다.

파일 하나를 담은 같은 tar를 기준으로, 한 조건씩 바꿔 SHA-256을 계산하면 다음처럼 갈린다.

| 기준에서 바꾼 조건 | DiffID | 레이어 digest |
|---|---|---|
| gzip 헤더의 시각만 변경 | 같음 | 달라짐 |
| tar 안에 기록된 파일 시각만 변경 | 달라짐 | 달라짐 |

두 번째 행에서도 파일 **내용**은 같다. 두 경우 모두 레이어 digest가 달라져 이를 참조하는 매니페스트의 digest도 바뀐다. Docker의 `COPY` 캐시는 원본의 수정 시각만 바뀌었다면 기존 결과를 재사용할 수 있다. 캐시 판정과 새로 만든 tar 식별에 쓰는 입력이 다르기 때문이다.

이미지 설정의 `rootfs.diff_ids`에는 DiffID가 적용 순서대로 담긴다. 압축 헤더만 바꾼 첫 행에서는 설정 JSON이 동일해 OCI 이미지 ID도 같았다.

ChainID는 파일 시스템 레이어를 적용한 조합과 순서를 식별한다. 똑같은 앱 레이어를 기본 이미지 A와 B에 각각 올리면 앱 레이어 자체의 DiffID는 같다. 앞서 적용한 기본 레이어가 다르므로 두 파일 시스템의 ChainID는 달라진다.

### 위 레이어에서 삭제한 파일이 아래 레이어에 남는 경우

앞의 `/app/settings/default.yml`을 두 번째 **이미지 레이어**에서 삭제하고, 세 번째 레이어에 다른 내용으로 다시 넣었다. OCI 1.1.1에서는 `app/settings/.wh.default.yml`처럼 삭제할 파일 이름 앞에 `.wh.`를 붙인 빈 파일로 아래 레이어의 경로를 가린다. 이 표시를 삭제 표식(whiteout)이라 한다.

go-containerregistry 0.22.1로 각 단계의 합쳐진 파일 목록을 만들고 첫 레이어 tar도 따로 읽었다.

| 적용한 레이어 | 합쳐진 `default.yml` | 첫 레이어의 `default.yml` |
|---|---|---|
| 1 · 기본 설정 추가 | `mode: old` | `mode: old` |
| 1 + 2 · 삭제 표식 추가 | 경로 없음 | `mode: old` |
| 1 + 2 + 3 · 같은 경로에 재생성 | `mode: new` | `mode: old` |

삭제 표식은 합쳐진 목록에서 숨겨졌다. 세 경우 모두 첫 레이어의 다이제스트가 같았다. 최종 파일 목록과 이미지가 참조하는 레이어는 별도로 확인한다. 빌드에 필요한 시크릿은 BuildKit secret mount로 전달하고 빌드 명령이 값을 결과 파일이나 로그에 복사하지 않는지 확인한다.

### 이미지 삭제와 레이어 잔존

`docker image rm`으로 이미지를 하나 지워도 다른 이미지가 참조하는 레이어는 남는다. 호스트의 디스크를 정리할 때는 이미지와 빌드 캐시를 구분한다.

- `docker image prune`은 기본적으로 태그가 없고 컨테이너가 참조하지 않는 이미지(dangling image)를 정리한다. `-a`를 붙이면 태그가 있어도 컨테이너가 참조하지 않는 이미지가 대상이 된다.
- 빌드 캐시는 빌더에 따라 `docker builder prune` 또는 `docker buildx prune`의 정리 범위를 따로 확인한다.

## 실무 관점

### 파일이 같은데 빌드마다 이미지 ID가 달라질 때

앞의 `default.yml`을 넣는 이미지를 같은 태그로 두 번 빌드했다. 두 번째에는 `touch default.yml`로 수정 시각만 바꿨다. Linux의 Docker Engine 29.10.2, containerd 이미지 저장소, Buildx 0.39.1, BuildKit 0.35.2에서 `docker build --progress=plain -t orders:v1 .`의 로그를 비교했다.

```text
이미지 인덱스           변경
├─ 실행 매니페스트      동일
│  ├─ 이미지 설정       동일
│  └─ 파일 레이어       동일
└─ 빌드 증명 매니페스트  변경
```

`COPY`는 `CACHED`였다. 빌드 출처와 과정에 관한 증명 자료(provenance attestation)는 별도 매니페스트로 인덱스에 들어갔다. 이 예에서 `docker image inspect`의 `.Id`는 **인덱스**의 다이제스트와 일치했다. OCI의 설정 JSON으로 계산한 ImageID만 보면 두 빌드는 같았다.

같은 실험에서 이번에는 `CMD`에 넘길 파일 이름만 절대 경로로 바꿨다. `.RootFS.Layers`는 그대로였지만 실행 설정이 달라져 실행 매니페스트도 바뀌었다. 파일 변경을 확인하려면 레이어를, 실행 방식까지 비교하려면 설정도 본다.

### 소스 한 줄을 고쳤는데 의존성까지 다시 받는다면

- `COPY . .` 뒤에 의존성 다운로드가 있으면 소스가 달라질 때 이 단계도 다시 실행될 수 있다. 의존성 선언·잠금 파일과 빌드에 필요한 설정을 먼저 복사하고, 자주 바뀌는 앱 소스를 뒤에 둔다.
- 네트워크 저장소의 내용만 달라져도 같은 `RUN` 명령은 캐시를 쓸 수 있다. 반대로 `RUN`을 다시 실행해도 `--mount=type=cache`에 저장한 Gradle·Maven 다운로드 파일은 재사용할 수 있다.
- 내려받은 뒤 바로 지울 임시 파일은 같은 `RUN` 안에서 처리한다. 관련 없는 작업까지 한 명령으로 묶으면 일부만 바뀌어도 전체를 다시 실행한다.
- 멀티스테이지 빌드(multi-stage build)는 컴파일 도구가 있는 단계와 실행 단계를 나눈다. 실행 이미지에는 필요한 JRE와 산출물만 복사한다. Spring Boot 4.2.1의 Maven 플러그인에서 `spring-boot:build-image`를 사용하면 빌드팩(Cloud Native Buildpacks)이 앱을 이미지로 만든다.

### 빌드 시크릿을 바꿔도 캐시는 자동 무효화되지 않는다

BuildKit은 시크릿의 ID와 마운트 경로를 빌드 캐시 판정에 쓰지만, 시크릿의 내용은 제외한다. 이 차이를 확인하려고 실제 인증 정보 대신 실습 파일을 사용했다. 다음은 Alpine 이미지의 Dockerfile에서 파일이 비어 있는지만 검사하는 단계다.

```dockerfile
ARG REV=1
RUN --mount=type=secret,id=sample,required=true \
    test -s /run/secrets/sample
```

빌드마다 `--secret id=sample,src=input.txt`로 같은 위치의 파일을 넘겼다. 세 번째에만 `--build-arg REV=2`를 추가했다.

| 실습 파일과 리비전 | 검사 단계 |
|---|---|
| 첫 빌드 · 내용 있음 · 1 | 실행 후 성공 |
| 빈 파일로 교체 · 1 | `CACHED`로 성공 |
| 빈 파일 유지 · 2 | 다시 실행해 종료 코드 1 |

두 번째 성공으로는 새 값이 유효한지 알 수 없다. 새 인증 정보로 다운로드를 다시 해야 한다면 **비밀이 아닌 리비전**을 바꾸거나 해당 단계의 캐시를 끈다. 실제 시크릿 값은 `ARG`에 넣지 않는다. 마운트가 사라진 뒤에도 명령이 로그나 산출물에 복사한 값은 남을 수 있다.

### Deployment의 이미지 태그를 바꾸면 가져오기 정책도 바뀔까?

Kubernetes v1.38.0에서 Deployment 기본값을 적용하는 코드에 같은 주문 이미지를 넘겼다. 처음 만들 때 `imagePullPolicy`를 비워 두고, 변경할 때는 기존 객체에서 이미지 필드만 바꿨다.

| Deployment 요청 | 적용된 정책 |
|---|---|
| `orders:v1`으로 생성 | `IfNotPresent` |
| 위 Deployment에서 `orders:latest`로 변경 | `IfNotPresent` |
| `orders:latest`로 새로 생성 | `Always` |
| 태그 없이 다이제스트만 지정해 생성 | `IfNotPresent` |
| `:latest`와 다이제스트를 함께 지정해 생성 | `Always` |

두 번째 행은 생성 시 채운 필드가 그대로 남은 경우다. 마지막 행에서 **가져올 대상은 다이제스트**가 정한다. 정책의 기본값을 정하는 코드는 태그 `latest`를 읽으므로, 태그가 없는 바로 윗행과 결과가 다르다.

`Always`이면 kubelet은 **컨테이너를 시작할 때마다** 런타임에 이미지 가져오기를 요청한다. 이미 있는 레이어는 런타임이 재사용할 수 있다. 배포 결과는 Deployment와 Pod의 이미지 참조·정책, 컨테이너 상태의 이미지 정보를 대조한다.

### ENTRYPOINT 형식은 종료 신호 전달에도 영향을 준다

`ENTRYPOINT ["java", "-jar", "app.jar"]`는 셸을 거치지 않고 JVM을 실행하는 exec 형식이다. Linux 컨테이너에서 셸 형식인 `ENTRYPOINT java -jar app.jar`를 쓰면 `/bin/sh -c`가 앞에 남아 종료 신호가 JVM에 전달되지 않을 수 있다. 이 경우 앱에서 안전한 종료(graceful shutdown)를 설정해도 유예 시간이 지나면 강제 종료될 수 있다.

초기화 스크립트를 진입점으로 쓸 때는 마지막에 `exec java -jar /app/app.jar`처럼 주 프로세스로 교체하거나 신호 전달·자식 프로세스 회수를 명시적으로 처리한다. exec 형식은 JSON 배열에 든 문자열을 그대로 프로세스 인수로 넘긴다.

macOS에서 종료 훅을 등록한 JVM을 셸로 시작했다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 JVM이 준비된 뒤 처음 시작한 프로세스의 PID에만 `SIGTERM`을 보냈다. 컨테이너 없이 셸과 JVM의 관계를 비교한 결과다.

| 셸에서 JVM을 시작한 방식 | 신호를 보낸 PID | JVM에서 확인한 결과 |
|---|---|---|
| JVM을 자식으로 실행하고 `wait` | 셸 | 셸이 종료된 뒤 JVM은 실행 중. 훅 실행 기록 없음 |
| `exec`로 셸을 JVM으로 교체 | JVM | 종료 훅 실행 후 종료 |

앱의 종료 훅이 보이지 않으면 먼저 컨테이너의 주 프로세스에 누가 올라왔는지와 앱에 신호가 도착했는지를 확인한다. 앱이 신호를 받은 뒤 사용할 시간은 [[Kubernetes 프로브와 안전한 종료#종료 유예 60초를 어떻게 나눠 쓰는가?|종료 유예 예제]]에서 따로 본다.

### exec 형식에서 JVM 옵션은 어떻게 전달할까?

`app.mode`를 `staging`으로 설정하려고 환경변수에 `-Dapp.mode=staging`을 넣었다. 같은 두 JDK에서 셸 없이 `java -jar app.jar`를 실행했다.

| 설정 | 앱의 `app.mode` |
|---|---|
| `JAVA_OPTS`만 설정 | `null` |
| `JAVA_TOOL_OPTIONS`만 설정 | `staging` |

`JAVA_OPTS`는 시작 스크립트가 읽는 관례다. `JAVA_TOOL_OPTIONS`의 값은 JVM을 초기화할 때 옵션으로 읽힌다.

배열에 변수를 직접 추가해도 셸의 변수 치환은 일어나지 않는다. 아래 예에서는 런처가 문자 그대로 `$JAVA_OPTS`라는 메인 클래스를 찾다가 실패했다. 앱의 속성 조회까지 도달하지 못했다.

```dockerfile
ENTRYPOINT ["java", "$JAVA_OPTS", "-jar", "app.jar"]
```

명령행으로 넘길 때는 `-jar app.jar` 앞뒤로 **누가 옵션을 읽는지**가 달라진다. 위 환경변수를 모두 뺀 뒤, `app.jar`의 `main`에서 `System.getProperty("app.mode")`와 인수 배열을 차례로 출력했다. 두 JDK에서 결과가 같았다.

```sh
java -Dapp.mode=staging \
  -jar app.jar
# staging []

java -jar app.jar \
  -Dapp.mode=staging
# null [-Dapp.mode=staging]
```

첫 명령에서는 JVM이 `-D`를 읽고, 둘째 명령에서는 앱이 `args[0]`으로 그 문자열을 받는다. `ENTRYPOINT ["java", "-jar", "app.jar"]`로 만든 이미지라면 `docker run`에서 이미지 이름 뒤에 옵션을 붙였을 때 **둘째 순서**가 된다. 앱은 기동해도 시스템 속성 조회 결과는 `null`이다.

## 심화 Q&A

### Q. `COPY`와 `ADD`는 캐시 무효화 관점에서 어떻게 다른가?
BuildKit에서 로컬 입력을 사용하는 `COPY`와 `ADD`는 내용과 권한 같은 파일 메타데이터를 캐시 판정에 사용한다. 수정 시각(`mtime`)만 바뀌면 캐시를 유지한다. 로컬 파일을 그대로 복사할 때는 `COPY`를 쓰고, 로컬 tar 자동 풀기나 원격 소스가 필요할 때 `ADD`를 사용한다. 원격 HTTP 파일의 내용까지 고정하려면 지원되는 Dockerfile 프런트엔드에서 `ADD --checksum=sha256:…`로 기대 다이제스트를 명시한다.

### Q. 같은 이미지로 컨테이너 10개를 띄우면 용량은?
같은 Docker 호스트의 이미지 저장소에서 같은 이미지를 쓰는 컨테이너 10개는 읽기 전용 이미지 레이어를 공유한다. 각 컨테이너의 쓰기 가능 레이어는 별도다. 컨테이너별 가상 크기(virtual size)를 합산하면 공유 부분을 여러 번 셈하게 된다. 서로 다른 호스트의 로컬 저장소는 각각 계산한다. 앱이 이미지의 큰 파일 일부만 수정해도 스토리지 드라이버의 복사 단위에 따라 실제 사용량이 수정한 바이트 수보다 많이 늘 수 있다.

### Q. Spring Boot 실행 JAR를 레이어별로 풀면 어떤 빌드 캐시를 다시 쓸까?
앱 코드만 바뀌면 의존성 복사 단계의 캐시를 다시 쓸 수 있다. 실행 JAR 전체를 한 번에 `COPY`하면 코드 일부가 바뀌어도 JAR 전체가 새 레이어에 들어간다. Spring Boot 4.2.1의 레이어 정보가 있는 `application.jar`를 빈 작업 디렉터리에 준비하고 다음처럼 푼다.

```sh
java -Djarmode=tools -jar application.jar \
  extract --layers --destination extracted
```

런타임 스테이지에서는 아래 네 디렉터리의 **내용**을 같은 작업 디렉터리에 차례로 복사한다. 예제 앱은 시작할 때 `SpringBootVersion.getVersion()`과 자체 버전 문자열을 출력한다. 컴파일한 앱의 문자열만 `v1`에서 `v2`로 바꾸고 추출과 복사를 반복했다.

버전을 바꿔 비교할 때는 **버전마다 빈 디렉터리에서 시작**한다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 `v1`을 푼 뒤 원본 JAR만 `v2`로 바꾸고 같은 명령을 실행하자 `extracted`가 비어 있지 않아 종료 코드 1로 실패했다. 기존 `runtime/`을 실행하면 여전히 `APP=v1`이었다.

| `extracted/` 아래 경로 | 두 번째 빌드의 `COPY` |
|---|---|
| `dependencies/` | 캐시 사용 |
| `spring-boot-loader/` | 캐시 사용 |
| `snapshot-dependencies/` | 캐시 사용 |
| `application/` | 다시 실행 |

이 예에서 가운데 두 디렉터리는 비어 있었다. 의존성이나 로더가 달라졌다면 해당 복사 단계도 확인한다.

**추출한 `application.jar` 하나만 실행해도 될까?** 두 JDK에서 `extracted/application/`의 JAR만 실행하자 `SpringBootVersion`을 찾지 못해 `NoClassDefFoundError`로 끝났다. 추출에 성공한 원본 JAR의 디렉터리에서 새 `runtime/`에 네 레이어를 합친다. 아래 괄호 안에서만 디렉터리를 바꾸고 구성에 실패하면 실행 전에 멈춘다.

```sh
(
  set -e
  mkdir runtime
  for layer in dependencies spring-boot-loader \
               snapshot-dependencies application
  do
    cp -R "extracted/$layer/." runtime/
  done
  cd runtime
  java -jar application.jar
)
```

이제 JAR 옆 `lib/`에서 의존성을 찾는다. 두 JDK 모두 두 번째 빌드의 출력은 `Boot=4.2.1 APP=v2`로 시작했다.

### Q. 다이제스트를 고정하면 언제든 이전 이미지로 돌아갈 수 있을까?
같은 대상을 지정할 수 있어도 실제 롤백에는 이미지와 레이어가 남아 있어야 한다. 태그(`myapp:latest`)는 레지스트리 정책에 따라 다른 대상을 가리킬 수 있다. 다이제스트(`sha256:...`)는 매니페스트나 이미지 인덱스의 내용을 식별한다.

예를 들어 Amazon ECR에서 아카이브한 이미지는 목록에 `ARCHIVED`로 남지만 가져오기 요청에는 404가 돌아온다. 복원 요청을 보낸 뒤에도 **복원이 끝나야** 가져올 수 있다. 바로 롤백해야 하는 기간을 삭제·아카이브 정책에 반영한다.

### Q. 멀티 아키텍처(multi-arch) 이미지는 레이어 구조와 어떤 관계가 있는가?
이미지 인덱스에 플랫폼별 실행 매니페스트가 있다. 예를 들어 Linux의 amd64와 arm64가 서로 다른 JRE를 사용하면 클라이언트는 지정한 플랫폼에 맞는 매니페스트를 고른다. 두 매니페스트에서 같은 다이제스트를 가리키는 앱 레이어는 공유할 수 있다. `docker buildx`로 여러 플랫폼의 이미지를 빌드해 하나의 태그로 묶을 수 있다.

### Q. 쓰기 레이어가 작은데도 호스트 디스크에 로그가 쌓일 수 있는가?
기본 `json-file` 드라이버는 앱의 표준 출력·표준 오류를 쓰기 레이어 밖의 호스트 파일에 기록한다. 별도 설정 없이는 로그를 회전하지 않으므로 쓰기 레이어가 작아도 이 파일이 호스트 디스크를 채울 수 있다. 사용 중인 로깅 드라이버와 회전 설정을 확인한다.

앱이 마운트가 없는 경로에 직접 쓴 로그 파일은 컨테이너의 쓰기 레이어에 쌓인다. 컨테이너를 교체해도 남겨야 하는 데이터는 별도 볼륨에 둔다.

## 관련 개념
- [컨테이너 네트워킹](컨테이너%20네트워킹.md)
- [컨테이너 이미지 보안 스캔](../보안%20운영/컨테이너%20이미지%20보안%20스캔.md) — 멀티플랫폼 이미지를 게시할 때 인덱스와 실행할 플랫폼의 매니페스트 중 무엇을 검사했는지 구분한다.
- [CI-CD 파이프라인 구성](../CI-CD/CI-CD%20파이프라인%20구성.md)

## 참고 자료

### 레이어와 컨테이너별 변경

- [OCI Image Manifest](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md) · [OCI Image Layer의 Whiteouts](https://github.com/opencontainers/image-spec/blob/v1.1.1/layer.md#whiteouts) — 1.1.1의 이미지 config, 레이어 디스크립터와 삭제 표시의 적용 범위.
- [OCI Image Configuration](https://github.com/opencontainers/image-spec/blob/v1.1.1/config.md#layer-diffid) — 1.1.1의 DiffID, 적용 순서를 반영하는 ChainID, 이미지 설정의 `rootfs.diff_ids`와 ImageID.
- [OCI Image Layer Filesystem Changeset](https://github.com/opencontainers/image-spec/blob/v1.1.1/layer.md#file-attributes) — 1.1.1 레이어 tar의 파일 속성과 미디어 유형.
- [go-containerregistry 0.22.1 Extract](https://pkg.go.dev/github.com/google/go-containerregistry@v0.22.1/pkg/v1/mutate#Extract) — 레이어를 합친 파일 목록을 제공하는 함수.
- [Docker containerd image store](https://docs.docker.com/engine/storage/containerd/) — Engine 29.0부터 새로 설치할 때의 기본 이미지 저장소.
- [Docker의 OverlayFS 동작](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/) — 읽기 전용 하위 레이어의 파일을 처음 변경할 때의 복사 단위.
- [Docker 스토리지 드라이버](https://docs.docker.com/engine/storage/drivers/) — 공유 레이어와 컨테이너별 가상 크기, 쓰기 레이어 집계에서 빠지는 로깅 드라이버 파일.
- [컨테이너 파일 변경 조회](https://docs.docker.com/reference/cli/docker/container/diff/) — Docker Engine 29.10.2의 `A`, `C`, `D` 파일 상태.

### 마운트와 컨테이너 재생성

- [Docker Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/#bind-mounting-over-existing-data) — 마운트가 기존 파일을 가리는 동작.
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/#mounting-a-volume-over-existing-data) — Engine 29의 빈 볼륨 초기 복사, 채워진 볼륨과 `volume-nocopy` 조건.
- [Compose `restart`](https://docs.docker.com/reference/cli/docker/compose/restart/) · [Compose `up`](https://docs.docker.com/reference/cli/docker/compose/up/) — Compose 5.8.1의 설정 변경 적용 시점과 컨테이너 재생성 시 볼륨 유지.

### 이미지 보관과 가져오기

- [Docker Pruning](https://docs.docker.com/engine/manage-resources/pruning/) — 태그 유무, 컨테이너의 참조 여부와 빌드 캐시 정리 범위.
- [Docker 이미지 다운로드](https://docs.docker.com/reference/cli/docker/image/pull/) — 이미지 다이제스트로 참조 고정.
- [ECR 수명주기 정책](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html) · [아카이브](https://docs.aws.amazon.com/AmazonECR/latest/userguide/archive-image.html) · [복원](https://docs.aws.amazon.com/AmazonECR/latest/userguide/restore-image.html) — 삭제·아카이브 규칙과 인덱스 참조, 아카이브 중 가져오기 실패와 복원 완료 시점.
- [Kubernetes 이미지 가져오기 정책](https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy) · [v1.38.0 컨테이너 기본값](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/v1/defaults.go#L82-L96) · [이미지 참조 파싱](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/util/parsers/parsers.go#L29-L54) — 새 객체의 기본 정책, 기존 필드 유지, 레이어 재사용.

### 빌드 캐시와 결과물

- [Docker Cache invalidation](https://docs.docker.com/build/cache/invalidation/) — BuildKit 0.35.2의 파일 수정 시각, `RUN`과 시크릿 마운트의 캐시 판정.
- [빌드 증명 저장 구조](https://docs.docker.com/build/metadata/attestations/attestation-storage/) · [이미지 정보 조회](https://docs.docker.com/reference/cli/docker/image/inspect/) — Docker Engine 29.10.2와 Buildx 0.39.1에서 비교한 인덱스와 실행·증명 매니페스트.
- [빌드 캐시 최적화](https://docs.docker.com/build/cache/optimize/) · [멀티 플랫폼 빌드](https://docs.docker.com/build/building/multi-platform/) — 캐시 마운트, 빌드 순서, 플랫폼별 매니페스트.
- [Docker Build secrets](https://docs.docker.com/build/building/secrets/) — BuildKit의 `RUN` 단계에서 마운트가 유지되는 범위.
- [Spring Boot Dockerfiles](https://docs.spring.io/spring-boot/reference/packaging/container-images/dockerfiles.html) · [Maven 플러그인](https://docs.spring.io/spring-boot/maven-plugin/build-image.html) — Spring Boot 4.2.1의 `jarmode=tools` 레이어 추출과 별도 `COPY`, 빌드팩으로 이미지 생성.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) — Dockerfile frontend `docker/dockerfile:1`의 `ADD` 로컬 tar 처리·HTTP `--checksum`, Linux 컨테이너의 exec/shell `ENTRYPOINT`와 변수 치환.

### JVM 실행과 컨테이너 로그

- [Java SE 25 Runtime](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.html#shutdown) — JVM 종료 시퀀스와 운영체제 신호로 시작되는 종료 훅.
- [Java 25 실행 명령](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) · [Java 27 실행 명령](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — 실행 JAR 뒤의 인수를 `main`으로 넘기는 규칙.
- [JVM TI 25.0의 JAVA_TOOL_OPTIONS](https://docs.oracle.com/en/java/javase/25/docs/specs/jvmti.html#tooloptions) — JVM 시작 옵션을 환경변수에서 읽는 범위.
- [Docker 로깅 드라이버 설정](https://docs.docker.com/engine/logging/configure/) — 기본 json-file 드라이버의 로그 회전 설정과 적용 범위.
