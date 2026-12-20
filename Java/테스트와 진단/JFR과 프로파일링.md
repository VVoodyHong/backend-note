---
category: "Java/테스트와 진단"
tags: ["java", "jfr", "프로파일링", "jdk-mission-control", "성능진단", "jvm"]
aliases: ["Java Flight Recorder", "자바 플라이트 레코더", "JDK Flight Recorder"]
updated: 2026-12-20
---

# JFR과 프로파일링

## 핵심 정의
JFR(JDK Flight Recorder)은 JVM의 GC, 락, 할당, I/O 이벤트를 기록한다. 요청이 느려진 시점에 어떤 일이 있었는지 찾거나 [[#Q. 응답이 걸린 1초 중 실제로 CPU를 쓴 경로는 어떻게 찾는가?|1초 걸린 응답에서 CPU를 쓴 경로와 소켓 응답을 기다린 경로]]를 구분할 때 쓴다.

이벤트를 순환 버퍼(circular buffer)에 쌓고 `.jfr` 파일로 저장하거나 실행 중 읽을 수 있다. OpenJDK 11에 통합됐다.

## 동작 원리 / 구조

### 이벤트 수집 흐름
같은 GC 정지도 [[#레코딩 시작 방법|파일에 녹화해 나중에 확인]]하거나 [[#이벤트 스트리밍|실행 중 스트림으로 읽어 알릴]] 수 있다. 먼저 기록할 이벤트를 켠다.

```mermaid
flowchart TD
    accTitle: 수집한 JFR 이벤트를 파일과 실시간 콜백으로 읽기
    accDescr: 활성화한 이벤트가 JFR에 수집된다. JFR.dump로 기록 파일을 만들어 도구에서 과거 구간을 보거나 RecordingStream에 등록한 콜백으로 구독 이벤트를 처리할 수 있다.
    A["활성화한 GC·할당·락·샘플 이벤트"] --> B["JFR이 이벤트 수집"]
    B --> C["파일로 확인<br/>jcmd JFR.dump"]
    B --> D["실행 중 구독<br/>RecordingStream"]
    C --> E["JDK Mission Control에서<br/>기록된 구간 분석"]
    D --> F["구독한 이벤트를<br/>콜백에서 처리"]
```

### 레코딩 시작 방법

JVM을 새로 시작한다면 실행할 `app.jar`가 있는 디렉터리에서 녹화 옵션을 넘긴다. 아래 명령은 기동부터 최대 60초간 녹화한다. 수집할 이벤트는 설정 파일 `profile.jfc`가 정한다. 녹화가 끝나면 결과 파일 `recording.jfr`가 생긴다.

```bash
recording=filename=recording.jfr,duration=60s,settings=profile.jfc
java "-XX:StartFlightRecording=$recording" -jar app.jar
```

**이미 실행 중인 JVM**에서는 별도 터미널에서 `jcmd -l`로 대상의 프로세스 ID(PID)를 확인한다. `12345`를 그 값으로 바꾸고 다음 두 블록을 같은 셸에서 실행한다.

- `diag`는 녹화 이름이다. 이미 실행 중인 녹화와 겹치면 두 블록에서 모두 다른 이름으로 바꾼다.
- `diag.jfr`와 `snapshot.jfr`는 대상 JVM의 작업 디렉터리에 저장한다. **기존 기록을 보존하려면 새 파일명을 쓴다.** JBR 25와 Oracle JDK 27에서 첫 녹화를 끝내고 같은 경로로 다시 시작하자 두 번째 `JFR.start` 직후 `diag.jfr`가 0바이트가 됐다.

```bash
pid=12345
jcmd "$pid" JFR.start name=diag settings=profile \
    duration=120s filename=diag.jfr
```

`JFR.start`가 성공하면 관찰할 작업을 실행한다. 120초가 지나 자동으로 녹화가 끝나기 전에 중간 결과를 저장하고 종료한다.

```bash
jcmd "$pid" JFR.dump name=diag filename=snapshot.jfr
jcmd "$pid" JFR.check name=diag
jcmd "$pid" JFR.stop name=diag
```

| 명령 | 확인할 결과 |
|---|---|
| `JFR.dump` | 지금까지의 기록이 `snapshot.jfr`에 저장됨 |
| `JFR.check` | `name=diag`인 녹화가 `running` |
| `JFR.stop` | 녹화가 종료되고 `diag.jfr`에 저장됨 |

`dump` 뒤에도 녹화는 계속된다. 바로 `stop`을 실행하면 120초가 되기 전에 끝난다.

녹화 중간과 종료 시점의 이벤트 수를 비교하려면 `jcmd`가 출력한 저장 경로를 확인한다. 두 파일이 있는 디렉터리에서 다음 명령을 실행해 같은 이벤트의 `Count`를 읽는다.

```bash
jfr summary snapshot.jfr
jfr summary diag.jfr
```

**같은 이름으로 두 번 시작하면 어느 녹화가 끝날까?** JBR 25와 Oracle JDK 27에서 `name=diag`를 그대로 두고 저장 파일만 `first.jfr`, `second.jfr`로 바꿔 두 녹화를 겹쳐 실행했다.

```text
JFR.check           → 1, 2 실행 중
JFR.check name=diag → 1만 표시
JFR.stop name=diag  → 1 종료
JFR.check           → 2 실행 중
```

이름이 겹쳤다면 `jcmd "$pid" JFR.check`로 전체 목록을 보고 `JFR.start` 응답의 녹화 번호와 맞춘다. 원하는 녹화 번호가 2라면 `dump`·`check`·`stop`에서 `name=2`로 지정할 수 있다.

`default.jfc`는 상시 녹화를 위해 수집 비용을 낮춘 설정이다. `profile.jfc`는 단기 진단을 위해 더 많은 정보를 수집한다. JEP 328의 1%는 SPECjbb2015 기본 설정에서 세운 목표다. 실제 비용을 따질 때는 [[#Q. JFR 상시 녹화 비용은 어떤 설정에 따라 달라지는가?|이벤트별 표집 주기와 기록할 최소 지속 시간]]을 구분한다.

### 컴파일 기록 없이 역최적화만 보이는 경우

[[JIT 컴파일러#한 번의 긴 호출과 여러 번의 짧은 호출|TierProbe의 합계 계산]]을 JBR 25.0.3과 Oracle JDK 27.0.1.1에서 녹화 설정을 바꿀 때마다 새 JVM으로 실행했다. 매번 `PrintCompilation`에는 `sum`의 레벨 4 작업이 두 건 있었다. 그 두 ID로 `jdk.Compilation`과 `jdk.Deoptimization`을 찾은 결과는 두 JDK에서 같았다.

| 설정과 컴파일 문턱 | 컴파일 | 역최적화 |
|---|---:|---:|
| `default.jfc` · 1,000ms | 0건 | 1건 |
| `profile.jfc` · 100ms | 0건 | 1건 |
| 기본 설정에서 0ms로 변경 | 2건 | 1건 |

두 이벤트는 따로 수집한다. 0ms로 낮춘 실행에서 두 컴파일은 각각 1ms도 걸리지 않았다. 짧은 컴파일은 빠져도 그 코드가 나중에 겪은 역최적화는 남을 수 있다. [[JIT 컴파일러#컴파일에 성공한 뒤에도 역최적화될까?|같은 ID의 컴파일 이벤트]]가 보이지 않으면 녹화 시작 시각과 이벤트별 수집 문턱을 확인한다.

### 샘플링 정확도 개선(JDK 25)
- **호출 스택을 언제 읽는가?** JEP 518은 실행 중인 Java 스레드를 잠깐 멈춰 현재 명령과 스택의 위치를 기록한 뒤 실행을 재개한다. 다음 세이프포인트에서 [[#Q. 협력적 샘플링은 세이프포인트 편향을 어떻게 줄이는가?|샘플 요청 당시의 스택을 재구성]]해 임의의 위치에서 스택 전체를 해석할 때의 불안정성을 줄인다.
- **무엇을 기준으로 표본을 쌓는가?** JEP 509는 Linux에서 스레드가 실제로 사용한 CPU 시간을 기준으로 `jdk.CPUTimeSample`을 기록한다. JDK 25에서는 실험적 기능이고 기본 설정은 꺼져 있다. CPU 시간이 거의 늘지 않는 소켓 대기는 길어도 이 표본을 거의 남기지 않는다.

### 가상 스레드를 멈춘 네이티브 호출

HotSpot 25·27에서 캐리어가 점유돼도 `jdk.VirtualThreadPinned`가 항상 남지는 않는다.

- 외부 함수에서 Java로 돌아와 `LockSupport.park()`에 도달하면 이벤트에 대기 동작(`blockingOperation`)과 원인(`pinnedReason`)이 표시될 수 있다.
- 외부 함수 안에서만 `nanosleep()`하면 캐리어를 계속 써도 Java의 `park` 이벤트가 없을 수 있다.

이벤트 없이 실행이 밀릴 때는 [[힙덤프와 스레드덤프 분석#가상 스레드 덤프와 JSON 형식|가상 스레드 덤프]]와 캐리어 상태도 확인한다.

### 민감정보 가림의 범위(JDK 27)
JDK 27(JEP 536)은 일부 명령행 인자와 최초 환경 변수·시스템 속성 값을 프로세스 안에서 가린다. `-XX:FlightRecorderOptions:redact-key=+audit.hidden`처럼 `+` 접두어를 쓰면 기본 키 필터에 애플리케이션 필터를 추가할 수 있다. `+` 없이 지정하면 기본 필터를 교체하므로 의도하지 않은 노출이 없는지 확인한다.

가림 기능은 `jdk.JVMInformation`·`jdk.InitialSystemProperty`·`jdk.InitialEnvironmentVariable`에서 정해진 항목에 적용된다. 사용자 정의 이벤트나 `jdk.ProcessStart`의 임의 문자열까지 정제하지는 않는다.

Oracle JDK 27+35에서 테스트용 password 속성과 추가한 키는 `[REDACTED]`로 기록됐지만 사용자 정의 이벤트의 테스트 문자열은 그대로 남았다. 녹화 파일 접근을 제한하고 이벤트에 남기는 데이터도 최소화한다.

`jdk.JavaExceptionThrow`를 켜고 테스트 문자열 `demo-message`를 메시지에 넣은 예외 객체 둘을 만들었다. JBR 25·Oracle JDK 27에서 다음과 같이 기록됐다.

| 예외 객체의 사용 | `throw` 실행 | 이벤트 수 |
|---|---:|---:|
| 만들기만 함 | 0회 | 1건 |
| 같은 객체를 두 번 던짐 | 2회 | 1건 |

이 예에서 JFR은 `Throwable` 생성자가 실행될 때 이벤트를 기록했다. 이벤트 수는 예외 객체 생성량이다. 실패한 요청 수는 요청 결과 지표에서 확인한다.

Oracle JDK 27에서 `audit.hidden` 속성에 가림 규칙을 적용했다. `jdk.InitialSystemProperty`의 값은 `[REDACTED]`로 바뀌었지만 두 예외의 `message`에는 그 속성에서 읽은 `demo-message`가 남았다.

### 이벤트 스트리밍
`RecordingStream`은 **이 코드를 실행하는 JVM**의 이벤트를 읽는다. JDK 25 이상 JShell에서 아래 블록을 실행하면 10초간 JShell 코드가 실행되는 JVM을 관찰한다. 그동안 500ms를 넘는 GC 정지가 없다면 출력 없이 끝난다. 별도 서버 프로세스를 녹화하려면 [[#레코딩 시작 방법|서버 PID로 시작하는 녹화]]를 사용한다.

```java
import java.time.Duration;
import jdk.jfr.consumer.RecordingStream;

try (RecordingStream rs = new RecordingStream()) {
    rs.setMaxAge(Duration.ofMinutes(5));
    rs.setMaxSize(64L * 1024 * 1024);
    rs.enable("jdk.GCPhasePause").withThreshold(Duration.ofMillis(100));
    rs.onEvent("jdk.GCPhasePause", event -> {
        if (event.getDuration().compareTo(Duration.ofMillis(500)) > 0) {
            System.out.println("긴 GC 정지 " + event.getDuration());
        }
    });
    rs.setEndTime(java.time.Instant.now().plusSeconds(10));
    rs.start();
}
```

이 스트림만 해당 이벤트를 켰다면 100ms는 **수집 기준**, 500ms는 **출력 기준**이다. 90ms 정지는 수집하지 않는다. 200ms와 정확히 500ms인 정지는 콜백에 도달해도 출력하지 않는다. 500.5ms면 `Duration` 비교에서 500ms를 넘으므로 출력한다.

스트림은 지정한 종료 시각까지의 이벤트를 읽고 `start()`에서 반환한다. 종료 시각을 지정하지 않는다면 다른 스레드에서 스트림을 닫아 대기를 끝낼 수 있다. `try` 블록이 끝나야 호출되는 `close()`만으로는 `start()`의 대기가 끝나지 않는다.

스트림에 `work-thread`가 남긴 이벤트를 `main`이 읽는 경우, `start()`로 실행하면 콜백의 `Thread.currentThread()`는 `main`이다. `startAsync()`로 바꾸면 별도 스레드가 콜백을 실행한다. 두 경우 모두 `event.getThread()`는 이벤트를 남긴 `work-thread`다. 콜백에서 자료를 큐로 넘긴다면 [[#스트리밍 콜백 밖으로 이벤트를 넘길 때의 수명|이벤트 객체를 다시 쓰는지]]도 확인한다.

#### ZGC의 수집 주기와 정지·할당 대기

별도 녹화에서 이벤트의 수집 문턱을 0으로 두고 `GarbageCollection`, `GCPhasePause`, `ZAllocationStall`을 기록했다. macOS ARM64의 Oracle JDK 27에서 ZGC, 64MiB 힙, `ActiveProcessorCount=2`로 실행했다. `main`은 256KiB 배열을 3,000개 할당했다.

| 같은 수집 `gcId=3` | 관측값 |
|---|---:|
| `jdk.GarbageCollection` 지속 시간 | 3.224ms |
| `sumOfPauses` | 5.917µs |
| 같은 번호의 `jdk.GCPhasePause` 중 최장 | 3.750µs |

첫 행은 동시 작업을 포함한 수집 주기다. 요청과 겹친 정지는 개별 `GCPhasePause`의 시각과 길이로 판단한다.

`ZAllocationStall`은 새 객체를 만들 공간이 생기기까지 스레드가 기다린 시간이다. 같은 기록에서 `main`의 `jdk.ZAllocationStall` 한 건은 1.956ms였고 겹친 정지는 합쳐서 6.208µs였다. 정지가 짧아도 할당 대기가 보이면 할당률과 힙 여유를 살핀다.

## 실무 관점
- 요청이 느렸던 구간이 녹화에 들어 있는지부터 본다. 이벤트가 꺼져 있거나 수집 문턱보다 짧은 작업은 빠질 수 있다. 반대로 [[#동시에 실행하는 녹화의 설정|다른 녹화가 함께 돌면]] 내 설정에서 제외한 이벤트가 남기도 한다.
- JDK Mission Control(JMC)의 자동 분석(Automated Analysis) 탭에서 GC 압박·락 경합·예외 폭주 신호를 찾고 해당 시간의 이벤트와 대조한다. JNI나 커널 호출까지 봐야 할 때는 [[#Q. JFR과 async-profiler 중 무엇을 먼저 써야 하는가?|프로파일러의 지원 환경]]을 확인한다.
- 디스크 녹화는 필요한 시각까지 남기면서 저장 공간을 넘지 않도록 시간·크기 상한을 정한다. JDK 25의 `JFR.start`에서 `maxage` 기본값은 0s, `maxsize`는 0으로 둘 다 무제한이다.

### 할당 이벤트와 스레드의 할당량을 구분한다

TLAB(Thread Local Allocation Buffer)은 스레드가 힙 할당에 쓰는 전용 구간이다. G1을 쓰는 JDK 25.0.2에서 힙을 64 MiB, TLAB를 64 KiB로 두고 실행했다. `main`이 `int` 두 개를 가진 `Point`를 20만 개 할당해 하나씩 `volatile` 필드에 저장했다.

| 같은 실행 구간의 측정 | 포함 범위 | 관측값 |
| --- | --- | ---: |
| `ThreadMXBean` 누적값의 차이 | `main`의 힙 할당량 추정 | 4,800,000 B |
| `Point`의 새 TLAB 이벤트 | 새 TLAB를 가져오면서 할당한 객체 | 75건 · 1,800 B |

두 번째 행은 `jdk.ObjectAllocationInNewTLAB`의 `allocationSize` 합이다. `tlabSize`는 그때 확보한 버퍼의 크기다. 이후 같은 TLAB 안에서 할당한 객체는 두 번째 행에 잡히지 않는다. 할당이 활발한 클래스나 호출 경로를 찾을 때는 `jdk.ObjectAllocationSample`의 표본 가중치도 함께 볼 수 있다.

### 동시에 실행하는 녹화의 설정

JFR은 동시에 실행 중인 녹화의 이벤트 설정을 합쳐 수집한다. 한 녹화가 더 짧은 이벤트나 스택까지 요구하면 다른 녹화 파일에도 그 정보가 포함될 수 있다.

스트리밍 예제와 같은 100ms 문턱을 녹화 A에 두고, 같은 사용자 정의 이벤트에 0ms 문턱을 설정한 녹화 B를 잠시 겹쳤다. 각 구간에서 지속 시간이 0인 이벤트를 한 번씩 기록하려 했다. JBR 25와 Oracle JDK 27에서 종료한 A의 파일을 읽은 결과다.

| 이벤트를 넣은 시점 | A 파일에 기록된 건수 |
|---|---:|
| B를 시작하기 전 | 0건 |
| A와 B가 함께 실행 중 | 1건 |
| B를 종료한 뒤 | 0건 |

두 녹화가 겹친 동안에도 `A.getSettings()`에서 읽은 문턱은 100ms였다. 프로세스는 더 낮은 0ms를 적용해 겹친 구간의 이벤트 한 건을 두 파일에 모두 남겼다.

상시 녹화 중 임시 profile 녹화를 시작할 때 전체 오버헤드·저장량을 관찰하고, 작업 후 임시 녹화가 종료됐는지 `JFR.check`로 확인한다.

### 스트리밍 콜백 밖으로 이벤트를 넘길 때의 수명
`RecordedEvent` 객체를 큐에 그대로 넣으면 나중에 읽을 때 값이 바뀌어 있을 수 있다. Java 25의 `EventStream`은 기본적으로 같은 객체를 여러 이벤트에 재사용할 수 있다.

번호 1, 2, 3을 차례로 담은 같은 종류의 사용자 정의 이벤트를 녹화했다. `EventStream.openFile()`로 읽고 `setOrdered(false)`로 배치 정렬을 껐다. 콜백에서 번호를 즉시 복사한 결과와 객체 참조만 보관했다가 마지막에 읽은 결과를 비교했다.

| 재사용 설정 | 즉시 복사 | 나중 조회 |
|---|---|---|
| `setReuse(true)` | 1, 2, 3 | 3, 3, 3 |
| `setReuse(false)` | 1, 2, 3 | 1, 2, 3 |

JBR 25와 Oracle JDK 27의 첫째 행에서는 첫 객체와 마지막 객체가 같은 참조였다. 재사용이 허용돼도 매번 같은 객체가 돌아온다고 보장되지는 않는다. 비동기 처리에는 콜백 안에서 필요한 필드만 불변 객체로 복사하거나, 스트림을 시작하기 전에 `setReuse(false)`로 새 객체를 받는다.

기본 정렬은 **한 배치 안에서** 이벤트 종료 시각을 기준으로 한다. 녹화 시작 후 120ms에 끝난 이벤트가 첫 배치에 오고 110ms에 끝난 이벤트가 다음 배치에 올 수 있다. 전체 시계열이 필요하면 받는 쪽에서 배치 경계를 넘는 순서도 처리한다.

콜백에서 느린 외부 호출을 하면 뒤따르는 이벤트 소비도 늦어진다. 별도 큐로 넘길 때는 큐의 용량과 가득 찼을 때 버릴 데이터도 정한다.

## 심화 Q&A

### Q. JFR과 async-profiler 중 무엇을 먼저 써야 하는가?
지원되는 HotSpot에서 상시 녹화한 GC·락·I/O를 한 시간축에서 보려면 JFR부터 연다. 특정 구간에서 JNI나 커널 호출까지 살펴야 한다면 운영체제와 JVM의 지원 범위를 확인한 뒤 async-profiler로 해당 구간의 화염 그래프(flame graph)를 만든다.

### Q. 협력적 샘플링은 세이프포인트 편향을 어떻게 줄이는가?
Java 코드를 실행하던 위치를 **샘플 요청 시점**에 먼저 기록한다. 긴 루프에서 다음 세이프포인트까지 한참 걸려도 그 지점에 도달한 뒤 요청 당시의 호출 스택을 재구성할 수 있다.

인트린식 내부에서는 마지막 Java 프레임만 기록할 수 있어 편향이 남는다. 네이티브 코드 실행 중에는 기존 표집 방식을 쓴다.

### Q. 응답이 걸린 1초 중 실제로 CPU를 쓴 경로는 어떻게 찾는가?
그 1초에 수집한 CPU 표본을 호출 경로별로 묶는다. 특정 계산 메서드에 집중됐다면 그 연산 비용을 조사한다. 표본이 적은데 응답이 느리다면 소켓 읽기나 `park` 같은 대기 이벤트의 지속 시간과 맞춰 본다.

[[스레드 생명주기와 상태#Q. `RUNNABLE`인데 CPU를 거의 안 쓰는 이유는?|같은 RUNNABLE을 비교한 실험]]에서 소켓 상대가 한 바이트를 보낸 뒤 `jdk.SocketRead`가 기록됐다. 이벤트의 `duration`은 약 215ms였다. 이 값은 읽기 호출에 걸린 경과 시간이다. 읽는 스레드의 CPU 시간은 데이터를 기다리는 동안 거의 증가하지 않았다.

기존 실행 샘플은 벽시계 주기로 대상 스레드를 고른다. 스레드별 CPU 사용량에 비례하는 표본도, 모든 스레드의 I/O 대기를 빠짐없이 기록한 시간표도 아니다.

### Q. JFR 상시 녹화 비용은 어떤 설정에 따라 달라지는가?
`jdk.ExecutionSample`의 표집 주기와 `jdk.ThreadSleep`의 기록 기준인 최소 지속 시간에 따라 기록되는 이벤트 수와 비용이 달라진다.

JBR 25와 Oracle JDK 27에서 `Configuration.getConfiguration("default").getSettings()`로 확인한 두 값은 모두 20ms였다. `"profile"`에서는 둘 다 10ms였다.

문턱을 적용할 때는 요청한 시간과 실제 걸린 시간을 구분한다. macOS에서 `default` 녹화만 실행하고 `Thread.sleep(14)`를 호출했더니 두 JVM 모두 `jdk.ThreadSleep` 이벤트가 남았다. 요청한 `time`은 14ms였지만 실제 `duration`은 약 21ms로 20ms를 넘었다. 스케줄링에 따라 같은 호출이 더 일찍 끝나면 이 설정에서 기록되지 않을 수 있다.

### Q. JFR 레코딩만으로 메모리 누수 원인을 특정할 수 있는가?
표본만으로는 무엇이 객체를 계속 붙잡는지 확정하기 어렵다. 할당 이벤트는 객체 생성 경로를, `jdk.OldObjectSample`은 오래 남은 객체의 표본을 보여준다.

JDK 27의 세대형 ZGC에서는 `jdk.OldObjectSample`을 켜도 기록되지 않는다. 할당 이벤트와 GC 후 점유 추이로 의심 범위를 좁히고 [[힙덤프와 스레드덤프 분석#힙덤프 분석 개념|힙덤프의 보유 크기와 GC 루트 경로]]를 확인한다.

### Q. GC 정지를 조사할 때 파일과 이벤트 스트리밍 중 무엇을 쓰는가?
이미 끝난 요청의 지연을 살필 때는 [[#레코딩 시작 방법|JFR.dump로 스냅샷을 저장]]하고 JMC에서 요청과 정지의 시작·종료 시각을 대조한다.

알림이나 자동 확장에 연동할 때는 `RecordingStream`을 쓴다. [[#이벤트 스트리밍|500ms를 넘은 정지]]를 발견해도 이벤트 수집과 버퍼 비우기(flush)를 거친 뒤 콜백이 실행되므로 알림에는 지연이 생긴다.

예제처럼 애플리케이션 JVM 안에서 읽는 경우, 콜백이 무겁거나 블로킹되면 필요한 이벤트 값을 복사해 별도 실행기나 큐로 넘길 수 있다. 외부 프로세스에서도 `EventStream.openRepository(Path)`나 원격 관리 API로 이벤트를 읽을 수 있다.

## 관련 개념
- [힙덤프와 스레드덤프 분석](힙덤프와%20스레드덤프%20분석.md) — 시간축에서 발견한 지연이 포착된 순간, 어느 객체나 락을 누가 잡고 있었는지 좁힌다.
- [GC 튜닝](../JVM과%20메모리%20관리/GC%20튜닝.md) — JFR의 GC 사건과 GC 로그의 실제 정지 구간이 같은 요청 시간에 겹쳤는지 본다.
- [메모리 누수](../JVM과%20메모리%20관리/메모리%20누수.md) — 할당량이 많았던 시점과 GC 후에도 남은 객체 수의 증가를 구분한다.

## 참고 자료

### 녹화 시작과 설정, 파일 확인

- [JEP 328](https://openjdk.org/jeps/328) — OpenJDK 11 공개 구현·버퍼·1% 성능 목표 범위.
- [JDK 25 jcmd](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html) · [JDK 27 jcmd](https://docs.oracle.com/en/java/javase/27/docs/specs/man/jcmd.html) — `JFR.start`·`check`·`dump`·`stop`, profile/default 설정과 보관 한도.
- [OpenJDK 25 AbstractDCmd](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.jfr/share/classes/jdk/jfr/internal/dcmd/AbstractDCmd.java#L238-L254) · [OpenJDK 27](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/jdk.jfr/share/classes/jdk/jfr/internal/dcmd/AbstractDCmd.java#L238-L254) — 녹화 번호로 한 건을 찾거나, 이름이 일치하는 첫 녹화를 반환하는 구현.
- [OpenJDK 25 WriteablePath](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.jfr/share/classes/jdk/jfr/internal/WriteablePath.java#L38-L49) · [OpenJDK 27](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/jdk.jfr/share/classes/jdk/jfr/internal/WriteablePath.java#L38-L49) — 녹화 대상 경로를 검사할 때 `Files.newBufferedWriter(path)`로 열어 기존 파일을 비우는 구현.
- [JDK 25 jfr](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jfr.html) — `summary`로 녹화 파일의 이벤트별 건수와 크기 확인.
- [JMC 9 Flight Recorder](https://docs.oracle.com/en/java/java-components/jdk-mission-control/9/user-guide/using-jdk-flight-recorder.html) — 자동 분석과 이벤트 탐색.
- Java SE 25 [Configuration](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/Configuration.html)과 [Threshold](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/Threshold.html) — 녹화 설정 조회와 이벤트 지속 시간 기준.
- OpenJDK 25 [기본 설정](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.jfr/share/conf/jfr/default.jfc#L595-L598) · [프로파일 설정](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.jfr/share/conf/jfr/profile.jfc#L595-L598)과 OpenJDK 27 [기본 설정](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/jdk.jfr/share/conf/jfr/default.jfc#L609-L612) · [프로파일 설정](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/jdk.jfr/share/conf/jfr/profile.jfc#L609-L612) — `jdk.Compilation` 활성화와 최소 지속 시간.
- [Java SE 25 SettingControl.combine](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/SettingControl.html#combine(java.util.Set)) — 여러 녹화의 이벤트 설정 결합.
- [OpenJDK 25 ThresholdSetting](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.jfr/share/classes/jdk/jfr/internal/settings/ThresholdSetting.java#L62-L79) — 여러 문턱 중 최솟값을 고르는 구현.

### CPU 표집과 가상 스레드 진단

- [JEP 518](https://openjdk.org/jeps/518) — JDK 25 cooperative sampling의 정지·요청·재구성 및 남는 편향.
- [JEP 509](https://openjdk.org/jeps/509) — JDK 25 Linux 실험적 CPU-time 표집과 기본 비활성.
- [async-profiler 4.5 릴리스](https://github.com/async-profiler/async-profiler/releases/tag/v4.5) · [프로파일링 범위](https://github.com/async-profiler/async-profiler/blob/v4.5/README.md) — 지원 플랫폼과 CPU·할당·네이티브 프로파일.
- [JEP 491](https://openjdk.org/jeps/491) — JDK 24 이후 네이티브 콜백에서 Java 대기가 남기는 핀닝 이벤트의 범위.
- [JDK 27 Virtual Threads](https://docs.oracle.com/en/java/javase/27/core/virtual-threads.html) — `jdk.VirtualThreadPinned`에 기록되는 대기 동작·원인과 가상 스레드 덤프.

### 민감정보 가림과 예외 메시지

- [JDK 27 Release Notes](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) — JEP 536 기본 가림 기능과 세대형 ZGC의 `jdk.OldObjectSample` 제한(JDK-8382740).
- [JDK 27 java: FlightRecorderOptions](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — 시작 시 레코딩 설정과 redact-key/argument 필터 추가·교체·적용 이벤트.
- [OpenJDK 25 Throwable](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/lang/Throwable.java#L280-L288) · [OpenJDK 25 ExceptionThrownEvent](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/jdk.jfr/share/classes/jdk/jfr/events/ExceptionThrownEvent.java) — 예외 생성 시 이벤트 수집 호출과 `message` 필드.

### 이벤트 스트림과 시간 측정

- [JEP 349](https://openjdk.org/jeps/349) — JDK 14 스트리밍·외부 소비·flush 지연.
- [Java SE 25 RecordingStream](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/consumer/RecordingStream.html) — 현재 JVM의 이벤트, 보관 범위, 종료 시각과 `start()`·`startAsync()` 콜백 실행 스레드.
- [Java SE 25 EventStream](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/consumer/EventStream.html) — 콜백의 이벤트 수명·재사용과 배치별 종료 시각 정렬.
- [Java SE 25 RecordedEvent](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/consumer/RecordedEvent.html) — `getThread()`의 이벤트 스레드와 `getDuration()`이 읽는 지속 시간.
- [OpenJDK 25 SocketReadEvent](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/jdk/internal/event/SocketReadEvent.java#L121-L135) — 소켓 읽기 전후의 시각 차이를 이벤트 지속 시간으로 기록하는 구현.
- [OpenJDK 25 Thread](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/lang/Thread.java#L471-L481) — 수면 요청 시간을 `ThreadSleepEvent.time`에 기록하는 경로.

### GC 정지와 스레드별 할당

- [OpenJDK 27 GarbageCollection](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/hotspot/share/jfr/metadata/metadata.xml#L399-L405) · [ZAllocationStall](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/hotspot/share/jfr/metadata/metadata.xml#L1201-L1204) — 수집 ID와 정지 시간 합계·최댓값, 할당 대기 이벤트에 기록하는 페이지 종류와 크기.
- [OpenJDK 25 JFR 이벤트 메타데이터](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml#L733-L749) — 새 TLAB의 `allocationSize`·`tlabSize`와 할당 표본의 `weight`.
- [Java SE 25 ThreadMXBean](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.management/com/sun/management/ThreadMXBean.html#getCurrentThreadAllocatedBytes()) — 현재 플랫폼 스레드의 누적 힙 할당량 추정.
