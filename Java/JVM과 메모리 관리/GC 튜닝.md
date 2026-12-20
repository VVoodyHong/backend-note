---
category: "Java/JVM과 메모리 관리"
tags: ["java", "gc튜닝", "jvm옵션", "성능최적화", "troubleshooting", "gc", "jvm"]
updated: 2026-12-20
---

# GC 튜닝

## 핵심 정의
가비지 컬렉션(Garbage Collection, GC) 튜닝은 수집이 처리량·요청 지연·메모리 사용량에 미치는 영향을 측정해 힙과 수집기 설정을 조정하는 일이다. 10ms 걸린 요청 B 근처에 1.755ms짜리 정지가 찍혔다면 먼저 두 구간이 실제로 겹쳤는지 확인한다.

## 동작 원리 / 구조

### GC 로그 확인
HotSpot 25.0.2에서 힙을 128MiB로 두고 객체를 할당했다. 아래는 `-Xlog:gc`로 남긴 로그 한 줄이다. `Pause Young`은 G1이 새 객체가 모이는 Young 영역을 수집하려고 애플리케이션을 멈춘 구간이다.

```log
[0.174s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 48M->15M(128M) 1.755ms
```

| 줄에서 본 값 | 의미 |
|---|---|
| `0.174s` | JVM 시작 뒤 수집 요약이 기록된 시각 |
| `48M->15M(128M)` | 사용량 48→15MiB, 확보된 힙 128MiB |
| `1.755ms` | 이 정지의 길이 |

요약이 찍힌 `0.174s`를 정지 종료 시각으로 잡으면 JVM 시작 뒤 174ms다. 정지 길이를 빼면 시작은 약 `174 − 1.755 ≈ 172.2ms`다. 요청 A·B도 JVM 시작을 기준으로 맞춰 보자.

```text
JVM 시작 뒤 경과 시간 (ms)
요청 A    160~165
요청 B    170~180
GC 정지   약 172.2~174
```

정지 구간은 B와 겹치며 A의 완료보다 늦다. B를 처리하는 스레드가 이때 실행 중이었는지, 하류 응답이나 큐를 기다렸는지는 요청 추적에서 함께 확인한다. 정지는 짧아졌는데 느린 요청이 늘었다면 [[#Q. G1 pause 목표를 낮췄는데 API의 P99가 오히려 나빠질 수 있는가?|정지 빈도와 대기열]]을 함께 본다.

HotSpot에서 `-Xlog:gc,safepoint`를 켜면 수집 요약과 세이프포인트 로그를 함께 읽을 수 있다. macOS ARM64에서 Oracle JDK 27의 G1과 64MiB 힙으로 실행한 같은 Young 수집에 두 시간이 기록됐다.

- GC 로그의 `Pause Young`은 1.274ms였다.
- 세이프포인트 `G1CollectForAllocation`의 `Total`은 1.346ms였다.

`Reaching safepoint`는 스레드가 실행을 멈출 수 있는 지점에 도달하기까지 걸린 시간이다. `Total`은 진입·세이프포인트 작업·종료를 포함한다. [[JFR과 프로파일링#ZGC의 수집 주기와 정지·할당 대기|ZGC에서 수집 주기와 정지의 길이가 달라지는 예]]도 참고한다.

Java 9부터 통합 JVM 로깅을 쓸 수 있다. 다음은 Bash나 zsh에서 실행하는 예다. `*`를 셸이 파일 이름으로 확장하지 않도록 JVM 인수 전체를 작은따옴표로 감싼다.

```bash
java '-Xlog:gc*:file=gc.log:time,uptime,level,tags' -version
```

콘솔에는 버전이 나오고 현재 디렉터리의 `gc.log`에는 수집기와 초기화 정보가 남는다. 실제 요청을 관찰하려면 `-version` 자리에 애플리케이션 실행 인수를 넣는다. 한 로그 줄에 실제 시각과 JVM 가동 시간(uptime)이 모두 있어 요청 시각과 GC 시각을 맞출 수 있다.

같은 부하 구간에서 다음 지표를 비교한다.
- 정지 시간(pause time)의 평균·최댓값과 99백분위수(P99). 정지 시간의 P99와 요청 지연의 P99를 따로 본다.
- GC 빈도와 유형. G1에서는 [[#Q. G1의 Mixed GC와 Full GC는 어떻게 다른가?|Mixed GC와 Full GC]]를 구분한다.
- 승격률(promotion rate) — Old로 얼마나 빨리 객체가 넘어가는지
- Full GC 발생 여부와 원인(Metaspace 부족, Promotion failure 등)

#### 실행 중인 JVM에 잠시 상세 로그 남기기

실행 중인 HotSpot 25·27의 GC 로그만 잠깐 더 자세히 보고 싶다면 `jcmd`의 `VM.log`로 출력을 추가한다. [[메모리 누수#요청 객체의 생존 수를 히스토그램으로 확인하기|Enter를 기다리는 실습용 JVM]]을 써도 된다.

1. 같은 사용자로 다른 Bash 터미널을 연다. 대상 JVM이 출력한 프로세스 번호(PID)가 12345라면 `pid=12345`를 입력한다. JVM을 다시 띄우면 새 PID를 쓴다.
2. JVM이 쓸 수 있는 새 경로를 지정한다. 다음 예에서는 두 터미널을 같은 실습 디렉터리에서 연다. 첫 `list`에서 새 파일과 `gc*=info` 설정을 확인한다.

```bash
log="$PWD/gc-${pid}.log"
jcmd "$pid" VM.log "output=\"$log\"" \
  'what=gc*=info' 'decorators=uptime,level,tags'
jcmd "$pid" VM.log list
```

경로에 공백이 있으면 셸에서 `"output=$log"`로 인자 하나를 넘겨도 JVM이 공백 뒤를 다른 인자로 읽을 수 있다. 위 명령은 경로 양쪽의 따옴표를 JVM까지 전달한다.

**관찰할 부하를 처리한 뒤** 같은 셸에서 새로 추가한 출력만 끈다. 먼저 실행한 명령에서 설정한 `pid`와 `log`를 그대로 쓴다.

```bash
jcmd "$pid" VM.log "output=\"$log\"" 'what=all=off'
jcmd "$pid" VM.log list
```

G1에서 `-Xlog:gc:file=regular.log`를 켠 채 위 명령을 실행했다. JBR 25와 Oracle JDK 27 모두 첫 `list`에는 파일 두 개가 보였고, 마지막 `list`에는 `regular.log`만 남았다. 이후에도 GC가 발생하자 `regular.log`만 늘었고 진단 파일은 그때까지 쓴 내용을 보존했다.

### 튜닝 프로세스
같은 부하로 설정을 한 가지씩 바꾼다. 변경 전후에는 처음 정한 요청 지연·처리량·메모리 목표를 같은 기준으로 비교한다.

| 먼저 본 신호 | 확인 순서 |
|---|---|
| 요청 지연 급증 | 요청과 GC 정지 구간이 겹치면 수집기와 정지 단계별 비용을 본다. |
| `Pause Full` 반복 | 로그의 [[#명시적 GC 요청과 자동 수집을 구분한다\|명시적 GC 요청]] 여부와 수집 직후 생존량의 증가 추세를 본다. |
| 메모리 예산 초과 | GC 후 사용 힙, JVM이 확보한 힙(committed heap), 힙 밖 메모리 중 늘어난 쪽의 예산과 설정을 본다. |

### 대표 튜닝 옵션
- `-Xms`, `-Xmx`는 초기·최대 힙 크기를 지정한다. [[#Q. `-Xms`와 `-Xmx`를 같게 두면 어떤 비용이 드는가?|두 값을 같게 둘 때]]는 시작 시간과 유휴 메모리 반환량도 측정한다.
- `-XX:MaxGCPauseMillis`는 G1과 Parallel의 적응형 크기 조정에 주는 목표다. ZGC의 정지 시간을 이 옵션으로 조정할 수 없다.
- `-XX:NewRatio`, `-XX:G1NewSizePercent`는 컬렉터별 Young 크기와 관련된다. `G1NewSizePercent`는 실험 옵션이다. G1에서 `-Xmn`으로 Young 크기를 고정하면 정지 시간 목표에 맞춰 크기를 조정하기 어렵다.
- `-XX:MaxRAMPercentage`는 JVM이 인식한 가용 메모리의 비율로 최대 힙을 계산하는 옵션이다. `-Xmx`를 생략했을 때 적용한다.
- `-XX:+HeapDumpOnOutOfMemoryError`는 HotSpot이 지원하는 [[힙덤프와 스레드덤프 분석#프로세스가 종료됐는데 자동 힙덤프가 없는 경우|힙 고갈 등의 메모리 부족 오류]]에서 덤프를 만든다.

#### ZGC의 힙 목표와 최대 크기

128 KiB 배열 384개를 할당하며 참조를 모두 유지한다. 배열 데이터만 48 MiB다. 이 부하를 macOS ARM64의 JBR 25와 Oracle JDK 27에서 ZGC로 실행했다. `-Xms16m`, `-XX:ActiveProcessorCount=2`, `-XX:SoftMaxHeapSize=32m`를 고정하고 `-Xmx`만 바꿨다.

배열을 모두 할당한 직후 `MemoryMXBean`으로 사용 힙을 읽었다.

| 최대 힙 | 할당 결과와 사용 힙 |
|---|---|
| `-Xmx128m` | 전체 할당 완료. JBR 25는 58 MiB, Oracle JDK 27은 62 MiB |
| `-Xmx32m` | 두 JVM 모두 할당 중 `OutOfMemoryError: Java heap space` |

ZGC는 할당 공간이 더 필요하면 `-XX:SoftMaxHeapSize` 목표를 `-Xmx` 범위 안에서 넘을 수 있다. 최대 힙을 32 MiB로 설정한 경우에는 유지해야 할 배열 데이터 48 MiB만으로도 상한을 넘는다.

## 실무 관점
- **힙을 늘리고 줄일 때 지연이 생기면** 메모리 예산 안에서 초기·최대 크기를 같게 두고 `AlwaysPreTouch`로 페이지를 미리 준비해 비용을 시작 시점으로 옮길 수 있다.
- **JDK 27로 올릴 때** G1의 `MinHeapFreeRatio`·`MaxHeapFreeRatio` 기본값은 40·70에서 0·100으로 바뀌었다. 두 비율에 따른 조정은 기본으로 꺼졌고 명시하면 다시 적용된다. 나머지 힙 크기 조정은 계속 작동하므로 Full GC 전후의 객체 사용량과 확보한 힙을 따로 비교한다.
- **컨테이너에서** HotSpot JDK 25가 지원하는 Linux 환경이라면 JVM이 컨테이너 한도를 인식한다. 구형 JDK는 업데이트에 따라 cgroup v1·v2 지원이 다르다. [[#Q. 컨테이너 환경에서 힙 크기 설정 시 흔히 놓치는 부분은 무엇인가?|힙 외 사용량과 변동 여유를 뺀 뒤]] 상한을 정하고 [[가상 메모리와 페이징#cgroup 메모리 압박을 읽는 순서|메모리 회수·OOM 종료 기록]]을 확인한다.
- **Full GC 뒤에도 생존량이 늘면** 힙덤프의 지배 트리에서 어떤 객체가 계속 메모리를 붙잡는지 본다. 배치 전체를 담은 리스트, 무제한 캐시, 세션 데이터가 예다. 기본 `jcmd GC.heap_dump`는 Full GC를 요청하므로 [[힙덤프와 스레드덤프 분석#캡처 방법|캡처 시점과 정지 영향]]도 따진다.
- **배포 전후에는** 같은 부하에서 정지 시간과 횟수, API 응답 시간의 P99를 함께 비교한다. [[#Q. G1 pause 목표를 낮췄는데 API의 P99가 오히려 나빠질 수 있는가?|한 번의 정지는 짧아졌는데 P99가 늘었다면]] GC가 CPU를 쓴 시간과 요청 대기열도 확인한다.

### 명시적 GC 요청과 자동 수집을 구분한다
GC 로그 원인이 `System.gc()`라면 라이브러리·관리 코드의 명시적 요청도 조사한다. Java 25 `System.gc()`는 최선 노력 요청이므로 반환 시 특정 객체 회수·참조 큐 통지·자원 반납 완료를 보장하지 않는다. 애플리케이션 정리 로직을 이 호출의 성공 가정에 의존시키지 않는다.

G1과 64MiB 힙으로 256KiB 배열 650개를 차례로 만든 뒤, 마지막 배열만 유지한 `main`이 `System.gc()`를 호출하는 예다. `-Xlog:gc,gc+start`를 켠 HotSpot 25.0.2에서 `GC(6)`의 시작은 0.013초, 수집 후 요약은 0.014초에 기록됐으며 요약의 정지 길이는 `0.901ms`였다. 같은 수집은 번호로 연결하고, 정지 길이는 반올림된 시각을 빼는 대신 요약에서 읽는다.

같은 프로그램에 `-XX:+DisableExplicitGC`를 추가하면 `main`은 호출 다음 줄로 진행하고 `System.gc()` 원인의 수집 기록은 사라진다. 앞선 배열 할당에서 발생한 Young GC는 남는다. G1의 `-XX:+ExplicitGCInvokesConcurrent`는 명시적 요청을 동시 수집으로 처리하도록 바꾼다. 어느 옵션을 쓰든 GC 원인과 실제 정지 시간을 먼저 확인한다.

## 심화 Q&A

### Q. `-Xms`와 `-Xmx`를 같게 두면 어떤 비용이 드는가?
유휴 시간에도 힙을 초기 크기 아래로 줄일 수 없다. 두 값을 같게 두면 힙 확장·축소에 따른 지연 변동을 줄이는 데 유리하지만 다른 프로세스와 메모리를 나눠 쓰기 어렵다. 같은 부하에서 초기 힙을 작게 둔 경우와 지연·메모리 반환량을 비교한다.

### Q. G1의 `Evacuation Failure`가 보이면 힙을 늘려야 하는가?
복사할 공간이 부족했다면 힙 여유를 검토한다. 객체가 고정된 경우에는 힙을 늘려도 고정 원인이 남는다. HotSpot JDK 25 G1의 `-Xlog:gc`에는 다음 두 원인이 함께 나올 수도 있다.

- `Allocation`은 객체를 옮길 공간이 부족하다는 뜻이다. 할당률과 승격률, 여유 리전 수를 확인한다.
- `Pinned`는 해당 리전의 객체를 이동하지 못했다는 뜻이다. JNI 임계 구역을 오래 유지하는 호출을 찾는다.

이동에 실패한 리전은 이후 수집 후보로 남는다. 충분한 공간을 확보하지 못하면 Full GC로 이어질 수 있다.

### Q. G1의 Mixed GC와 Full GC는 어떻게 다른가?
Mixed GC는 Young 영역 전체와 가비지가 많은 일부 Old 리전을 함께 회수하는 정상적인 경로다. Full GC는 힙 전체가 대상이다. 애플리케이션을 멈추고 압축까지 수행하므로 정지가 길어질 수 있다. G1은 Java 10부터 이 작업을 병렬로 수행한다(JEP 307).

Full GC가 반복되면 로그의 **원인**을 먼저 본다. [[#Q. G1의 `Evacuation Failure`가 보이면 힙을 늘려야 하는가?|객체를 옮길 공간이 부족했다면]] 여유 공간과 승격·회수 속도를 비교한다. `System.gc()`가 원인이면 명시적으로 수집을 요청한 경로와 JVM 옵션을 확인한다.

### Q. 처리량과 지연 시간 중 무엇을 우선하는가?
API 응답이 P99·P99.9 지연 시간으로 평가된다면 그 목표를 먼저 본다. 야간 배치를 정해진 시각까지 끝내야 한다면 같은 양의 데이터를 처리하는 데 걸린 시간을 비교한다.

한 JVM에서 두 작업을 함께 실행하면 같은 컬렉터를 쓴다. 한쪽의 목표를 맞출 때 다른 쪽이 계속 어긋난다면 프로세스 분리도 검토한다.

### Q. 컨테이너 환경에서 힙 크기 설정 시 흔히 놓치는 부분은 무엇인가?
컨테이너 한도에는 Java 힙 외에도 스레드 스택·메타스페이스·직접 버퍼·코드 캐시 등에서 사용한 메모리가 포함된다. 프로세스의 상주 메모리(RSS)에는 이미 물리 메모리에 올라온 힙이 포함되므로 전체 RSS를 힙 외 비용으로 빼면 힙을 두 번 센다.

컨테이너 한도가 1,024MiB라고 하자. 힙 외 사용량으로 256MiB, 변동에 대비해 128MiB를 남기면 힙 상한 후보는 `1,024 − 256 − 128 = 640MiB`다. 실제로는 동시 작업이 가장 많을 때 컨테이너 메모리 사용량과 GC 후 생존량을 함께 확인한다.

HotSpot JDK 25의 `-XX:MaxRAM`은 비율을 적용할 기준 메모리를 지정한다. JDK 27은 이 옵션에 경고를 내고 무시한다.

물리 메모리 24 GiB인 macOS ARM64에서 G1, `-Xms16m`, `-XX:ActiveProcessorCount=2`, `-XX:MaxRAMPercentage=25`를 고정했다. `-XX:+PrintFlagsFinal`로 확인한 `MaxHeapSize`다.

| 추가 설정 | JBR 25 | Oracle 27 |
|---|---:|---:|
| 없음 | 6 GiB | 6 GiB |
| `MaxRAM=512m` | 128 MiB | 6 GiB |
| 위에 `-Xmx96m` 추가 | 96 MiB | 96 MiB |

구동 중인 대상의 힙 상한은 `jcmd "$pid" VM.flags`의 `MaxHeapSize`에서 확인한다. cgroup 감지를 위한 `UseContainerSupport`는 Linux용이다.

### Q. G1 pause 목표를 낮췄는데 API의 P99가 오히려 나빠질 수 있는가?
개별 GC 정지가 짧아져도 수집 빈도와 동시 GC 작업의 CPU 비용이 늘면 요청 대기열이 길어져 API P99가 나빠질 수 있다.

같은 부하에서 정지 시간과 요청 지연의 분포를 나란히 놓고, 할당률·GC CPU·정지 빈도·처리량을 비교한다. GC 로그의 `Real`이 `User`와 `Sys`의 합보다 크게 늘면 CPU 스케줄링·스로틀링도 확인한다.

### Q. G1의 IHOP를 낮추면 항상 더 일찍 마킹하는가?
기본 적응형 IHOP(Initiating Heap Occupancy Percent)에서 지정한 값은 **초기 마킹 시작 기준**이다. 관측이 쌓이면 G1은 마킹에 걸린 시간과 그동안 Old 영역에 할당한 양을 바탕으로 시작 기준을 다시 계산한다. 이때 필요한 여유 공간도 반영한다.

JDK 25의 `-XX:InitiatingHeapOccupancyPercent`는 JDK 27에서 `-XX:G1IHOP`로 이름이 바뀌었다. 이전 이름으로 `35`를 지정하고 `-XX:+PrintFlagsFinal`을 읽으면 어느 행을 봐야 할까?

- JBR 25에서는 `InitiatingHeapOccupancyPercent = 35`가 보였다.
- Oracle JDK 27에서는 사용 중단 경고가 나왔다. 이전 이름의 행에는 기본값 `45`가 남았고, 적용된 초기값은 `G1IHOP = 35`였다.

## 관련 개념
- [가비지 컬렉션 알고리즘](가비지%20컬렉션%20알고리즘.md)
- [메모리 누수](메모리%20누수.md)
- [런타임 데이터 영역](런타임%20데이터%20영역.md)

## 참고 자료

### 로그와 진단 명령

- [JDK 25 java](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) — 통합 로그의 `uptime` 단위, `MaxRAM`과 GC 옵션, 명시적 GC 요청을 무시하거나 동시 수집으로 처리하는 설정.
- [JDK 27 jcmd](https://docs.oracle.com/en/java/javase/27/docs/specs/man/jcmd.html) · [OpenJDK 25.0.3 진단 명령 처리](https://github.com/openjdk/jdk25u/blob/jdk-25.0.3%2B9/src/hotspot/share/services/diagnosticFramework.cpp#L109-L138) — `VM.flags`·`VM.log` 출력별 설정과 따옴표로 감싼 값의 처리.
- [OpenJDK 27 SafepointTracing](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/hotspot/share/runtime/safepoint.cpp#L1001-L1017) — 세이프포인트 로그의 진입·실행·이탈·전체 시간.
- [Java SE 25 System.gc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#gc()) — 객체 회수와 즉시 실행의 보장 부재.

### 수집기별 목표와 버전 차이

- [JDK 25 G1 Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html) — evacuation failure·Adaptive IHOP·Young 크기·정지시간·처리량과 힙 선택.
- [JDK 25 G1](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html) — 수집 주기, `Evacuation Failure`의 `Allocation`·`Pinned` 원인과 리전 재수집.
- [JEP 307](https://openjdk.org/jeps/307) — Java 10 G1 Full GC 병렬화.
- [JDK 27 ZGC 가이드](https://docs.oracle.com/en/java/javase/27/gctuning/z-garbage-collector.html) — `SoftMaxHeapSize` 목표와 `-Xmx`가 허용하는 범위.
- [JDK 27 릴리스 노트](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) — G1의 힙 여유 비율 기본값 변경(JDK-8238686)과 `G1IHOP` 옵션 이름 변경(JDK-8227106).

### 컨테이너 한도와 힙 크기

- [Linux cgroup v2 Memory](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory) — 메모리 회수 실패와 cgroup OOM의 경계.
- [JDK 27 java](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — `MaxRAMPercentage`의 기준과 Linux 컨테이너 감지.
- [OpenJDK 27 HotSpot arguments.cpp](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/hotspot/share/runtime/arguments.cpp#L506-L550) — `MaxRAM`을 JDK 27에서 경고 후 무시하는 옵션 처리.
