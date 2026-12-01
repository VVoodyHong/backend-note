---
category: "Java/JVM과 메모리 관리"
tags: ["java", "gc튜닝", "jvm옵션", "성능최적화", "트러블슈팅"]
updated: 2026-12-01
---

# GC 튜닝

## 핵심 정의
GC 튜닝은 처리량, 요청 지연, 메모리 사용량 중 어느 목표를 개선할지 정하고 힙과 가비지 컬렉터 설정을 조정하는 작업이다. 예를 들어 요청이 잠시 멈추는 원인을 살펴볼 때는 먼저 GC 로그에서 실제 정지 시각과 길이를 확인한다.

측정값으로 가설을 세우고 설정을 바꾼 뒤 같은 지표를 다시 확인한다. 이 순서로 비교하면 설정 변경이 목표를 개선했는지 판단할 수 있다.

## 동작 원리 / 구조

### 튜닝 프로세스
같은 부하로 설정을 한 가지씩 바꾼다. 변경 전후에는 처음 정한 요청 지연·처리량·메모리 목표를 같은 기준으로 비교한다.

| 먼저 본 신호 | 함께 확인할 것 | 다음 판단 |
|---|---|---|
| 요청 지연이 튄 시각 | 같은 시각의 GC 정지 구간과 길이 | GC 정지가 지연과 겹치는지 본 뒤 수집기와 정지 구간별 비용 조사 |
| `Pause Full`이 반복됨 | Full GC 원인과 수집 직후 생존량 | 명시적 GC 요청인지, 살아 있는 객체가 계속 늘어나는지 구분 |
| 프로세스 메모리가 예산 초과 | GC 후 사용 힙, committed heap, 힙 밖 메모리 | 어느 영역이 늘었는지 확인한 뒤 그 영역의 예산과 설정 조정 |

### GC 로그 확인
Java 9 이상에서는 통합 JVM 로깅을 사용한다. 아래 JVM 인수는 GC 관련 로그를 `gc.log`에 기록하며 실제 시각, JVM 가동 시간, 로그 수준, 태그를 함께 남긴다.

```text
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

HotSpot 25.0.2에서 128MiB 힙에 객체를 할당했을 때 `-Xlog:gc`가 기록한 원문 한 줄이다.

```log
[0.174s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 48M->15M(128M) 1.755ms
```

| 줄에서 본 값 | 의미 |
|---|---|
| `0.174s` | JVM 시작 뒤 Young 수집 요약이 기록된 시각 |
| `48M->15M(128M)` | 사용량 48→15MiB, 확보된 힙 128MiB |
| `1.755ms` | 이 정지의 길이 |

요청 추적 시각을 JVM 시작 기준으로 맞춰 보자. 요청 A가 160~165ms에 끝났다면 이 정지와 겹치지 않는다. 요청 B가 170~180ms에 실행됐다면 174ms 부근에서 끝난 정지와 겹친다. B의 10ms 가운데 이 로그로 설명할 수 있는 직접 정지 시간은 약 1.755ms다. 운영 로그가 시각과 uptime을 함께 남기면 요청의 실제 시각도 같은 축에 놓을 수 있다.

확인해야 할 핵심 지표:
- 정지 시간(pause time)의 평균/최대/분포(P99)
- GC 발생 빈도와 유형(Minor/Mixed/Full)
- 승격률(promotion rate) — Old로 얼마나 빨리 객체가 넘어가는지
- Full GC 발생 여부와 원인(Metaspace 부족, Promotion failure 등)

실행 중인 HotSpot 25·27은 `jcmd`의 `VM.log`로 출력별 로그를 설정할 수 있다. JVM 프로세스가 쓸 수 있는 경로를 지정한다.

```bash
pid=12345  # 대상 JVM의 PID
log="/tmp/gc-${pid}.log"
jcmd "$pid" VM.log "output=$log" 'what=gc*=info' 'decorators=uptime,level,tags'
jcmd "$pid" VM.log list
# 수집이 끝나면 이 출력만 끈다.
jcmd "$pid" VM.log "output=$log" 'what=all=off'
```

### 대표 튜닝 옵션
- `-Xms`, `-Xmx`는 초기·최대 힙 크기를 지정한다. 지연 안정성이 중요하면 같은 값과 `AlwaysPreTouch`를, 유휴 메모리 반환이 중요하면 차등 설정을 검토한다.
- `-XX:MaxGCPauseMillis`는 G1과 Parallel의 적응형 크기 조정에 주는 목표다. ZGC의 정지 시간을 이 옵션으로 조정할 수 없다.
- `-XX:NewRatio`, `-XX:G1NewSizePercent`는 컬렉터별 Young 크기와 관련된다. G1은 자동 조정을 우선하며 `G1NewSizePercent`는 실험 옵션이다.
- `-XX:MaxRAMPercentage`는 JVM이 인식한 가용 메모리의 비율로 최대 힙을 계산하는 옵션이다. `-Xmx`를 생략했을 때 적용한다.
- `-XX:+HeapDumpOnOutOfMemoryError`는 HotSpot이 지원하는 힙 고갈 등의 OOM에서 덤프를 만든다.

## 실무 관점
- **Xms=Xmx 선택**: 메모리 확보·반납에 따른 지연이 확인되고 메모리 예산이 충분하면 고정을 검토한다. G1 문서는 `AlwaysPreTouch`와 함께 이 비용을 시작 시점으로 옮기는 방법을 제시한다. 시작 시간과 유휴 메모리 반환까지 측정해 결정한다.
- **JDK 27 G1의 힙 리사이징**: G1의 `MinHeapFreeRatio`·`MaxHeapFreeRatio` 기본값이 각각 40·70에서 0·100으로 바뀌어 이 두 비율만으로 유발되는 리사이징이 기본적으로 비활성화된다. G1의 일반 힙 크기 조정은 계속 동작하며 비율을 명시하면 해당 제약이 적용된다. 같은 `-Xms`·`-Xmx`로 JDK를 올려도 Full GC 전후 committed heap 추이가 달라질 수 있다. GC 후 객체 사용량과 committed heap을 구분해 비교한다.
- **컨테이너 메모리 리밋과의 정합성**: 힙 외에 Metaspace·스레드 스택·Direct Memory·JVM 오버헤드와 cgroup에 계상되는 사용량까지 고려한다. 한도에 도달해 회수로 해결되지 않으면 커널 OOM으로 프로세스가 강제 종료될 수 있다([[가상 메모리와 페이징]]). HotSpot JDK 25의 지원 Linux 환경에서는 컨테이너 리밋을 인식하지만, 구형 JDK 업데이트별 cgroup v1/v2 지원은 서로 다르므로 안전 마진을 남기고 힙 비율을 설정해야 한다.
- **힙 덤프 분석**: 수집 후에도 생존량이 계속 늘면, 덤프의 dominator tree에서 어떤 객체를 거쳐 큰 하위 그래프가 유지되는지 찾는다. 기본 `jcmd GC.heap_dump`는 Full GC를 요청하므로 수집 시점과 정지 영향을 함께 정한다. [[힙덤프와 스레드덤프 분석#캡처 방법]]
- **Full GC 원인 분석 사례**: 대량 데이터를 한 번에 조회해 리스트에 담는 배치 로직, 무제한으로 커지는 인메모리 캐시, 세션에 과도한 데이터를 저장하는 패턴이 반복적인 Full GC의 흔한 원인이다.
- **APM 연계**: Pinpoint, Datadog 등 APM에서 제공하는 GC 대시보드를 상시 모니터링해 배포 전후 GC 패턴 변화를 비교하는 것이 회귀를 조기에 잡는 방법이다.

### 명시적 GC 요청과 자동 수집을 구분한다
GC 로그 원인이 `System.gc()`라면 라이브러리·관리 코드의 명시적 요청도 조사한다. Java 25 `System.gc()`는 최선 노력 요청이므로 반환 시 특정 객체 회수·참조 큐 통지·자원 반납 완료를 보장하지 않는다. 애플리케이션 정리 로직을 이 호출의 성공 가정에 의존시키지 않는다.

G1과 64MiB 힙으로 256KiB 배열 650개를 차례로 만든 뒤, 마지막 배열만 유지한 `main`이 `System.gc()`를 호출하는 예다. `-Xlog:gc,gc+start`를 켠 HotSpot 25.0.2에서 `GC(6)`의 시작은 0.013초, 수집 후 요약은 0.014초에 기록됐으며 요약의 정지 길이는 `0.901ms`였다. 같은 수집은 번호로 연결하고, 정지 길이는 반올림된 시각을 빼는 대신 요약에서 읽는다.

같은 프로그램에 `-XX:+DisableExplicitGC`를 추가하면 `main`은 호출 다음 줄로 진행하고 `System.gc()` 원인의 수집 기록은 사라진다. 앞선 배열 할당에서 발생한 Young GC는 남는다. G1의 `-XX:+ExplicitGCInvokesConcurrent`는 명시적 요청을 동시 수집으로 처리하도록 바꾼다. 어느 옵션을 쓰든 GC 원인과 실제 정지 시간을 먼저 확인한다.

## 심화 Q&A

### Q. 운영 환경에서 -Xms와 -Xmx를 동일하게 설정하는 이유는 무엇이며, 항상 옳은 선택인가?
힙이 동적으로 커지고 줄어드는 리사이징 과정 자체가 OS로부터 메모리를 추가 확보하는 시스템 콜과 내부 자료구조 재조정 비용을 유발해 예측 불가능한 지연을 낳는다. 고정하면 이 변동성을 제거할 수 있다. 다만 메모리가 극히 제한적이고 워크로드 변동이 커서 유휴 시간에 메모리를 반환해야 하는 멀티테넌트/서버리스 환경에서는 오히려 동적 크기 조정이 유리할 수 있어 절대적인 규칙은 아니다.

### Q. G1의 `Evacuation Failure`가 보이면 힙을 늘려야 하는가?
A. HotSpot JDK 25 G1은 `-Xlog:gc`에 객체 이동 실패 원인을 `Allocation`, `Pinned` 또는 둘 다로 기록한다. `Allocation`은 복사할 대상 공간이 부족한 경우다. `Pinned`는 JNI 임계 구역에서 사용하는 객체처럼 해당 리전의 객체를 이동할 수 없는 경우다. G1은 일부 객체를 옮기지 못한 리전을 이후 수집 후보로 두며, 공간을 확보하지 못하면 Full GC로 이어질 수 있다. `Allocation`은 할당·승격률과 여유 리전을, `Pinned`는 JNI 임계 구역을 오래 유지하는 호출을 확인한다.

### Q. G1의 Mixed GC와 Full GC는 어떻게 다른가?
Mixed GC는 Young 영역 전체와 가비지가 많은 일부 Old 리전만 선택적으로 회수하는, G1의 정상적인 회수 경로다. Full GC는 Mixed GC로도 회수 속도가 승격 속도를 따라가지 못하거나 리전 할당에 실패했을 때의 복구 수단이며, 설정에 따라 System.gc 같은 명시적 요청으로도 발생한다. 힙 전체를 Stop-the-world 상태에서 병렬 스레드로 압축까지 수행하므로 정지 시간이 길어질 수 있다. G1의 Full GC는 Java 10(JEP 307)부터 병렬화되었다. 튜닝 목표는 Full GC가 드물도록 여유 공간과 회수 속도를 확보하는 것이며 발생을 보장하여 차단할 수는 없다.

### Q. 처리량과 지연시간 중 무엇을 우선할지는 어떤 기준으로 판단하는가?
사용자에게 직접 응답하는 API/웹 서버는 P99/P999 지연시간이 SLA에 직결되므로 지연시간을 우선하고, 야간 배치나 대용량 데이터 처리 파이프라인은 전체 작업 완료 시간이 중요하므로 처리량을 우선한다. 같은 애플리케이션 안에서도 동기 요청 처리 스레드와 백그라운드 배치 스레드가 공존한다면 한 JVM은 하나의 컬렉터를 사용하므로 워크로드에 맞는 절충점을 찾거나 요구가 충돌하는 작업을 별도 프로세스로 분리한다.

### Q. 컨테이너 환경에서 힙 크기 설정 시 흔히 놓치는 부분은 무엇인가?
`-XX:MaxRAMPercentage`만 믿고 Metaspace, 스레드 스택, Direct Memory, JVM 코드 캐시 등 Non-heap 영역을 고려하지 않으면 힙은 여유가 있는데도 컨테이너 전체 메모리 리밋에 걸려 OOMKilled 되는 경우가 흔하다. 고정 비율을 보편적인 안전값으로 취급하지 않는다. 최대 동시성의 RSS와 네이티브 메모리, 여유 공간을 측정한 뒤 컨테이너 한도에서 이를 제외한 크기로 힙 상한을 정한다.

HotSpot JDK 25에서 `-XX:MaxRAM`은 비율 기반 산정에 쓸 기준 메모리를 지정한다. JDK 27은 `-XX:MaxRAM` 값에 경고를 내고 무시하므로 같은 `MaxRAMPercentage`나 시작 명령이라도 실제 힙 상한이 달라질 수 있다. 특정 힙 상한이 필요하면 `-Xmx`를 적용하고, 대상 실행 환경에서 `jcmd "$pid" VM.flags`의 `MaxHeapSize`를 확인한다. cgroup 감지를 위한 `UseContainerSupport`는 Linux용이다.

### Q. G1 pause 목표를 낮췄는데 API의 P99가 오히려 나빠질 수 있는가?
A. 개별 GC 정지가 짧아져도 수집 빈도와 동시 GC 작업의 CPU 비용이 늘면 요청 대기열이 길어져 API P99가 나빠질 수 있다. GC pause 분포와 요청 지연 분포는 서로 다른 지표다. 같은 부하에서 할당률, GC CPU, pause 빈도, 애플리케이션 처리량을 함께 비교한다. GC 로그의 Real이 User+Sys보다 크게 늘면 CPU 스케줄링·스로틀링도 확인한다.

### Q. G1의 IHOP 숫자만 낮추면 항상 marking이 빨리 시작되는가?
A. G1의 기본 적응형 IHOP는 이전 수집에서 얻은 정보로 동시 마킹 시작 임계값을 조정한다. 관측이 쌓이기 전 초기값을 지정하는 옵션은 JDK 25의 `-XX:InitiatingHeapOccupancyPercent`에서 JDK 27의 `-XX:G1IHOP`로 이름이 바뀌었다. JDK 27에서 이전 이름은 사용 중단 예정 별칭이다. `PrintFlagsFinal`에서 별칭에 값을 전달한 경우도 실제 적용값은 `G1IHOP` 행에서 확인한다. 실제 시작 조건은 마킹 완료 시점과 Old 할당률, 적응형 계산에 필요한 여유 공간을 함께 본다. `-Xmn`으로 Young 크기를 고정하면 정지 시간 목표를 맞추는 주요 수단이 제한된다.

## 관련 개념
- [가비지 컬렉션 알고리즘](가비지%20컬렉션%20알고리즘.md)
- [메모리 누수](메모리%20누수.md)
- [런타임 데이터 영역](런타임%20데이터%20영역.md)

## 참고 자료

- [JDK 25 G1 Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html) — evacuation failure·Adaptive IHOP·Young 크기·정지시간·처리량과 힙 선택.
- [JDK 25 G1](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html) — 수집 주기, `Evacuation Failure`의 `Allocation`·`Pinned` 원인과 리전 재수집.
- [JDK 27 릴리스 노트](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) — G1의 힙 여유 비율 기본값 변경(JDK-8238686)과 `G1IHOP` 옵션 이름 변경(JDK-8227106).
- [JDK 25 java](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) — `MaxRAM`과 GC 옵션, 명시적 GC 요청을 무시하거나 동시 수집으로 처리하는 설정.
- [JDK 27 java](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — `MaxRAMPercentage`의 기준과 Linux 컨테이너 감지.
- [OpenJDK 27 HotSpot arguments.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/hotspot/share/runtime/arguments.cpp) — `MaxRAM`을 JDK 27에서 경고 후 무시하는 옵션 처리.
- [JDK 27 jcmd](https://docs.oracle.com/en/java/javase/27/docs/specs/man/jcmd.html) — `VM.flags`·`VM.log` 출력별 설정과 조회.
- [JEP 307](https://openjdk.org/jeps/307) — Java 10 G1 Full GC 병렬화.
- [Java SE 25 System.gc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#gc()) — 객체 회수와 즉시 실행의 보장 부재.
- [Linux cgroup v2 Memory](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory) — 메모리 회수 실패와 cgroup OOM의 경계.
