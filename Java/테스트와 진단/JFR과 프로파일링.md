---
category: "Java/테스트와 진단"
tags: ["java", "jfr", "프로파일링", "jdk-mission-control", "성능진단"]
aliases: ["Java Flight Recorder", "자바 플라이트 레코더"]
updated: 2026-12-01
---

# JFR과 프로파일링

## 핵심 정의
JFR(JDK Flight Recorder)은 JVM에서 GC, 락, 할당, I/O 등의 이벤트를 기록해 느려진 요청과 같은 시점에 일어난 일을 찾는 도구다. 이벤트를 순환 버퍼(circular buffer)에 쌓고 `.jfr` 파일로 저장하거나 실행 중 읽을 수 있다. OpenJDK 11에 통합됐다.

## 동작 원리 / 구조

### 이벤트 수집 흐름
GC 정지가 언제 시작됐는지 사후에 보려면 파일을 덤프하고, 실행 중 긴 정지에 반응하려면 스트림에 콜백을 등록한다. 두 경로 모두 기록 대상으로 설정한 이벤트를 사용한다.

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
```bash
# JVM 시작 시점부터 레코딩 (애플리케이션 구동과 동시에)
java -XX:StartFlightRecording=filename=recording.jfr,duration=60s,settings=profile.jfc -jar app.jar

# 실행 중인 프로세스에 동적으로 부착 (jcmd)
pid=12345  # jcmd -l 등으로 확인한 대상 JVM의 PID로 교체
jcmd "$pid" JFR.start name=diag settings=profile duration=120s filename=diag.jfr
jcmd "$pid" JFR.dump name=diag filename=snapshot.jfr
jcmd "$pid" JFR.stop name=diag
```

JVM 시작 옵션과 `jcmd`는 서로 다른 시작 방법이다. `jcmd` 예제에서 `dump`는 중간 스냅샷을 `snapshot.jfr`에 저장하고, `stop`은 녹화를 끝내 `diag.jfr`를 남긴다. 바로 `stop`을 실행하면 지정한 120초 전에 끝난다. 상대 경로는 대상 JVM의 작업 디렉터리를 기준으로 해석한다.

`default.jfc`는 오버헤드를 극도로 낮춘 상시 운영용 설정, `profile.jfc`는 더 많은 정보를 수집하는 단기 진단용 설정이다. JEP 328의 1%는 SPECjbb2015 기본 설정에서의 성공 목표이며 모든 워크로드·이벤트 조합의 보장이 아니다.

### 샘플링 정확도 개선(JDK 25)
- **호출 스택을 언제 읽는가?** JEP 518은 실행 중인 Java 스레드를 잠깐 멈춰 현재 명령과 스택의 위치를 기록한 뒤 실행을 재개한다. 다음 세이프포인트에 도달하면 **샘플 요청 당시**의 호출 스택을 재구성한다. 임의의 위치에서 스택 전체를 해석할 때 생기던 불안정성을 줄인다.
- **무엇을 기준으로 표본을 쌓는가?** JEP 509는 Linux에서 스레드가 실제로 사용한 CPU 시간을 기준으로 `jdk.CPUTimeSample`을 기록한다. JDK 25에서는 실험적 기능이고 기본 설정은 꺼져 있다. CPU 시간이 거의 늘지 않는 소켓 대기는 길어도 이 표본을 거의 남기지 않는다.

### 가상 스레드를 멈춘 네이티브 호출

HotSpot 25·27에서 외부 함수 호출이 Java 콜백으로 돌아와 `LockSupport.park()`에 도달하면 `jdk.VirtualThreadPinned`에 대기 동작(`blockingOperation`)과 원인(`pinnedReason`)이 표시될 수 있다. 외부 함수 내부에서만 `nanosleep()`하는 경우에는 캐리어가 묶여도 Java park 이벤트가 생기지 않을 수 있다. 이벤트가 없는데 실행이 밀리면 가상 스레드 덤프와 캐리어 상태도 확인한다. [[힙덤프와 스레드덤프 분석#가상 스레드 덤프와 JSON 형식]] 참고.

### 민감정보 가림의 범위(JDK 27)
JDK 27(JEP 536)은 일부 명령행 인자와 최초 환경 변수·시스템 속성 값을 프로세스 안에서 가린다. `-XX:FlightRecorderOptions:redact-key=+audit.hidden`처럼 `+` 접두어를 쓰면 기본 키 필터에 애플리케이션 필터를 추가할 수 있다. `+` 없이 지정하면 기본 필터를 교체하므로 의도하지 않은 노출이 없는지 확인한다.

이 기능은 best-effort이며 `jdk.JVMInformation`, `jdk.InitialSystemProperty`, `jdk.InitialEnvironmentVariable`의 명시된 항목에 적용된다. 사용자 정의 이벤트, `jdk.ProcessStart`, 임의의 문자열 필드까지 자동 정제하는 기능은 아니다. Oracle JDK 27+35에서 테스트용 password 속성과 추가한 키는 `[REDACTED]`로 기록되었지만 사용자 정의 이벤트의 테스트 문자열은 그대로 남았다. 녹화 파일 접근 통제와 이벤트 데이터 최소화는 계속 필요하다.

### 이벤트 스트리밍
```java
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

이 스트림만 해당 이벤트를 활성화했다고 하자. 정지가 90ms면 100ms 수집 문턱에 미치지 못한다. 200ms면 콜백까지 전달되지만 출력하지 않는다. 정확히 500ms도 출력하지 않고, 500.5ms면 출력한다. `Duration`끼리 비교해 밀리초 아래의 차이를 유지한다.

스트림은 지정한 종료 시각까지의 이벤트를 읽고 `start()`에서 반환한다. 종료 시각을 지정하지 않는다면 다른 스레드에서 스트림을 닫아 대기를 끝낼 수 있다. `try` 블록이 끝나야 호출되는 `close()`만으로는 `start()`의 대기가 끝나지 않는다.

스트림에 `work-thread`가 남긴 이벤트를 `main`이 읽는 경우, `start()`로 실행하면 콜백의 `Thread.currentThread()`는 `main`이다. `startAsync()`로 바꾸면 별도 스레드가 콜백을 실행한다. 두 경우 모두 `event.getThread()`에서 읽는 이벤트 발생 스레드는 `work-thread`다.

## 실무 관점
- 지연이 생긴 요청의 시작·끝과 녹화 구간이 겹치는지 먼저 확인한다. 그 구간에 GC 정지·할당·락 경합 중 무엇을 기록하도록 설정했는지도 함께 본다. 이벤트가 꺼져 있거나 수집 문턱보다 짧은 작업은 녹화 파일에 나타나지 않을 수 있다.
- async-profiler 같은 서드파티 도구는 `AsyncGetCallTrace`(비공식, POSIX 시그널 기반, Windows 미지원) 방식을 오래 써왔는데, JFR은 HotSpot에 통합되어 배포·운영하기 쉽지만 크래시가 불가능한 것은 아니다. 도구별 지원 JVM·OS·이벤트를 확인해야 한다. 다만 async-profiler는 네이티브 프레임(JNI, 커널) 가시성이 더 좋아 상호 보완적으로 쓰는 경우가 많다.
- **장애 시점까지 보관하는 레코딩** — 디스크 레코딩의 시간과 크기 상한을 정한다. 보관된 구간이 너무 짧으면 장애 시점의 이벤트가 이미 밀려나고, 제한 없이 계속 쓰면 디스크가 찰 수 있다. JDK 25의 `JFR.start`에서 `maxage` 기본값은 0s, `maxsize`는 0(무제한)이다. 필요한 구간을 남기도록 둘을 설정한다.
- 튜닝 포인트: JDK Mission Control(JMC)의 자동 분석(Automated Analysis) 탭은 GC 압박, 락 경합, 예외 폭주 같은 패턴을 규칙 기반으로 미리 짚어주므로, 원시 이벤트를 처음부터 뒤지기 전에 먼저 확인하는 것이 효율적이다.

### 할당 이벤트와 스레드의 할당량을 구분한다

G1을 쓰는 JDK 25.0.2에서 힙 64MiB와 고정 TLAB 크기 64KiB로 실행했다. `main`이 `int` 필드 두 개를 가진 `Point`를 20만 개 할당해 하나씩 `volatile` 필드에 저장했다. `ThreadMXBean`으로 읽은 누적 할당량 차는 4,800,000 B였다. 같은 구간에서 `Point`의 `jdk.ObjectAllocationInNewTLAB`는 75건, 이벤트의 `allocationSize` 합은 1,800 B였다.

TLAB(Thread Local Allocation Buffer)은 스레드가 힙 할당에 쓰는 전용 구간이다. 위 이벤트에는 새 TLAB를 얻으면서 할당한 객체의 크기(`allocationSize`)와 확보한 버퍼 크기(`tlabSize`)가 들어간다. 이미 확보한 TLAB 안에서 이어지는 할당은 이 이벤트가 생기지 않는다. 할당이 활발한 클래스나 호출 경로를 찾을 때는 `jdk.ObjectAllocationSample`의 표본 가중치도 함께 쓸 수 있다.

### 동시에 실행하는 녹화의 설정

JFR 녹화 여러 개는 이벤트 수집 비용과 데이터 범위를 완전히 격리하지 않는다. 실행 중인 녹화들이 요구한 이벤트를 충족하도록 설정을 합성하므로, 한 녹화가 더 낮은 threshold나 스택 수집을 요구하면 다른 녹화 파일에도 그 추가 정보가 포함될 수 있다. 녹화 하나의 설정만 보고 프로세스 전체의 수집량이나 파일의 데이터 범위를 판단하지 않는다.

상시 녹화 중 임시 profile 녹화를 시작할 때 전체 오버헤드·저장량을 관찰하고, 작업 후 임시 녹화가 종료됐는지 `JFR.check`로 확인한다.

### 스트리밍 콜백 밖으로 이벤트를 넘길 때의 수명
Java 25 `EventStream`은 기본적으로 같은 `RecordedEvent` 객체를 여러 이벤트에 재사용할 수 있다. 콜백에서 받은 객체를 그대로 리스트·큐에 저장하거나 다른 실행기의 작업으로 넘기면, 나중에 읽는 값이 다음 이벤트의 값으로 바뀔 수 있다. 비동기 전달 전 콜백 안에서 필요한 필드를 불변 DTO로 복사하거나, 시작 전에 `setReuse(false)`를 설정해 이벤트마다 새 객체를 받는다. 재사용을 끄면 할당량이 늘므로 필요한 값만 복사하는 방식과 함께 비교한다.

기본 정렬은 한 번의 배치 안에서 이벤트 종료 시각 순서로 적용된다. 예를 들어 녹화 시작 후 120ms에 끝난 이벤트가 첫 배치에 있고, 110ms에 끝난 이벤트가 다음 배치에 도착할 수 있다. 전체 시계열이 필요하면 배치 경계를 넘는 순서까지 집계 쪽에서 처리한다. 콜백에서 느린 외부 호출을 하면 후속 이벤트 소비도 지연된다. 별도 큐로 넘길 때는 큐 용량·드롭 정책도 정한다. 객체 수명 문제를 해결해도 무제한 큐에 진단 데이터가 쌓이는 문제까지 해결되지는 않는다.

## 심화 Q&A

### Q. JFR과 async-profiler 중 무엇을 먼저 써야 하는가?
A. 지원되는 HotSpot 배포판에서 운영 환경 상시 관찰과 통합 이벤트가 중요하면 JFR이 기본 선택지다. 네이티브 코드(JNI, 커널 시스템콜) 구간까지 봐야 하거나 화염 그래프(flame graph) 생성 자동화가 필요한 정밀 진단 상황에서는 async-profiler를 보조적으로 사용한다. 두 도구는 배타적이지 않고, JFR로 상시 관찰하다가 이상 구간이 잡히면 async-profiler로 더 깊게 파는 흐름이 실무적이다.

### Q. 세이프포인트 편향(safepoint bias)이 왜 문제였고, JFR Cooperative Sampling은 이를 어떻게 해결했는가?
A. 긴 계산 루프에 세이프포인트가 드물면, 그 지점에서만 실행 위치를 표집하는 프로파일러는 루프가 사용한 시간을 과소평가할 수 있다. 협력적 샘플링은 표집 위치를 먼저 기록하므로 다음 세이프포인트의 위치를 표본으로 오인하는 문제를 줄인다. 모든 편향을 없애지는 못하며 인트린식 내부에서는 마지막 Java 프레임만 기록할 수 있다. native code 실행 중 샘플에는 기존 접근을 유지한다.

### Q. JFR의 CPU-Time 프로파일링과 기존 실행 시간 샘플링의 차이는 무엇이고 언제 유용한가?
A. 응답에 1초가 걸렸다면 그 1초를 계산에 썼을 수도, 응답을 기다리며 보냈을 수도 있다. CPU 표본이 특정 계산 메서드에 집중되면 그 경로의 연산 비용을 조사한다. 표본이 적은데 응답이 느리다면 소켓 읽기나 `park` 같은 대기 이벤트의 지속 시간과 맞춰 본다.

기존 실행 샘플은 벽시계 주기로 대상 스레드를 고른다. 스레드별 CPU 사용량에 비례하는 표본도, 모든 스레드의 I/O 대기를 빠짐없이 기록한 시간표도 아니다.

### Q. 운영 환경에서 JFR을 상시 켜두는 것이 왜 가능한가, 오버헤드는 어떻게 통제하는가?
A. JFR은 이벤트 발생 지점에 이미 계측 훅이 내장돼 있어 별도 바이트코드 재작성이 필요 없고, 이벤트 기록도 스레드 로컬 버퍼에 락 경합 없이 적재하는 구조라 오버헤드가 낮다. `default.jfc`는 스택 샘플링 주기를 길게, 세부 이벤트 threshold를 높게 잡아 오버헤드를 최소화하고, 더 정밀한 진단이 필요할 때만 일시적으로 `profile.jfc`나 커스텀 설정으로 전환하는 방식으로 통제한다.

### Q. JFR 레코딩만으로 메모리 누수 원인을 특정할 수 있는가?
A. 할당(allocation) 이벤트는 객체가 만들어지는 코드 경로를 보여주고, `jdk.OldObjectSample`은 오래 남은 객체의 표본을 보여준다. JDK 27의 세대형 ZGC에서는 `jdk.OldObjectSample`을 명시적으로 켜도 기록되지 않는다. 이 조합에서는 할당 이벤트와 GC 후 점유 추이로 의심 범위를 좁히고, [[힙덤프와 스레드덤프 분석]]에서 다루는 힙덤프로 전체 객체 그래프와 GC 루트까지의 참조 경로를 확인한다.

### Q. JFR 이벤트 스트리밍(Event Streaming API)은 전통적인 파일 덤프 방식과 무엇이 다르고 언제 선택하는가?
A. 파일 덤프는 진행 중인 레코딩에서도 스냅샷을 저장해 오프라인으로 JMC에서 분석하는 사후(post-mortem) 방식이다. 스트리밍 API는 이벤트를 실시간으로 소비할 수 있어, GC 일시 정지가 임계치를 넘으면 수집·flush 지연 후 알림을 보내는 등 온라인 모니터링/오토스케일링 트리거에 연동할 수 있다. 다만 위 RecordingStream 예제의 소비 로직은 애플리케이션 프로세스 안에서 돌기 때문에, 소비 로직이 무겁거나 블로킹되면 애플리케이션에 부담을 줄 수 있어 필요한 이벤트 값을 복사해 별도 실행기/큐로 넘기는 방식을 고려한다. EventStream.openRepository(Path)나 원격 관리 API를 통한 프로세스 밖 소비도 가능하며, 스트리밍은 이벤트 발생과 동기화된 즉시 콜백이 아니다.

## 관련 개념
- [힙덤프와 스레드덤프 분석](힙덤프와%20스레드덤프%20분석.md) — 시간축에서 발견한 지연이 포착된 순간, 어느 객체나 락을 누가 잡고 있었는지 좁힌다.
- [GC 튜닝](../JVM과%20메모리%20관리/GC%20튜닝.md) — JFR의 GC 사건과 GC 로그의 실제 정지 구간이 같은 요청 시간에 겹쳤는지 본다.
- [메모리 누수](../JVM과%20메모리%20관리/메모리%20누수.md) — 할당량이 많았던 시점과 GC 후에도 남은 객체 수의 증가를 구분한다.

## 참고 자료

- [JEP 328](https://openjdk.org/jeps/328) — OpenJDK 11 공개 구현·버퍼·1% 성능 목표 범위.
- [JEP 518](https://openjdk.org/jeps/518) — JDK 25 cooperative sampling의 정지·요청·재구성 및 남는 편향.
- [JEP 509](https://openjdk.org/jeps/509) — JDK 25 Linux 실험적 CPU-time 표집과 기본 비활성.
- [JEP 349](https://openjdk.org/jeps/349) — JDK 14 스트리밍·외부 소비·flush 지연.
- [JDK 25 jcmd](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html) — JFR.check·dump·녹화 명령, profile/default 설정과 보관 한도.
- [JMC 9 Flight Recorder](https://docs.oracle.com/en/java/java-components/jdk-mission-control/9/user-guide/using-jdk-flight-recorder.html) — 자동 분석과 이벤트 탐색.
- [async-profiler 공식 저장소](https://github.com/async-profiler/async-profiler) — async-profiler 4.5 지원 플랫폼과 CPU·할당·네이티브 프로파일.
- [JEP 491](https://openjdk.org/jeps/491) — JDK 24 이후 네이티브 콜백에서 Java 대기가 남기는 핀닝 이벤트의 범위.
- [JDK 27 Virtual Threads](https://docs.oracle.com/en/java/javase/27/core/virtual-threads.html) — `jdk.VirtualThreadPinned`에 기록되는 대기 동작·원인과 가상 스레드 덤프.
- [JDK 27 Release Notes](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) — JEP 536 기본 가림 기능과 세대형 ZGC의 `jdk.OldObjectSample` 제한(JDK-8382740).
- [JDK 27 java: FlightRecorderOptions](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — redact-key/argument 필터 추가·교체·적용 이벤트.
- [Java SE 25 SettingControl.combine](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/SettingControl.html#combine(java.util.Set)) — 여러 녹화의 이벤트 설정 결합.
- [Java SE 25 EventStream](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/consumer/EventStream.html) — 콜백의 이벤트 수명·재사용과 배치별 종료 시각 정렬.
- [Java SE 25 RecordingStream](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/consumer/RecordingStream.html) — 보관 범위, 종료 시각과 `start()`·`startAsync()` 콜백 실행 스레드.
- [Java SE 25 RecordedEvent](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/consumer/RecordedEvent.html) — `getThread()`의 이벤트 스레드.
- [OpenJDK 25 JFR 이벤트 메타데이터](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml) — 새 TLAB의 `allocationSize`·`tlabSize`와 할당 표본의 `weight`.
