---
category: "Java/JVM과 메모리 관리"
tags: ["java", "jit", "hotspot", "성능최적화", "바이트코드"]
aliases: ["Just-In-Time Compiler", "JIT 컴파일", "OSR", "On-Stack Replacement"]
updated: 2026-12-20
---

# JIT 컴파일러

## 핵심 정의
HotSpot의 JIT(Just-In-Time) 컴파일러는 자주 실행되는 바이트코드를 기계어로 바꾼다. JVM은 실행 중 모은 호출 빈도, 분기 결과, 실제 타입을 바탕으로 어떤 코드를 언제 컴파일할지 정한다. 프로파일을 모으고 컴파일하는 예열(warm-up) 구간에는 [[#컴파일에 성공한 뒤에도 역최적화될까?|같은 메서드도 실행 경로가 바뀔 수 있다]].

## 동작 원리 / 구조

### 계층형 컴파일 (Tiered Compilation)
아래는 기본 HotSpot에서 자주 볼 수 있는 계층형 컴파일 경로 중 하나다. 각 메서드가 거치는 레벨은 프로파일과 컴파일 대기열 등에 따라 달라진다.

```mermaid
flowchart TD
    accTitle: 인터프리터 실행에서 C2 컴파일과 역최적화까지
    accDescr: 한 경로에서 메서드가 인터프리터에서 C1 프로파일링 코드, 이어 C2 코드로 넘어간다. C2의 가정이 깨지면 역최적화 후 인터프리터에서 이어 실행할 수 있다.
    A["레벨 0: 인터프리터에서 실행"] -->|대표 경로, 프로파일 수집| B["레벨 3: 프로파일을 수집하는 C1 코드"]
    B -->|더 높은 최적화 선택| C["레벨 4: 최적화된 C2 코드"]
    C -.->|최적화의 가정이 깨지면| D["역최적화 후 인터프리터에서 이어서 실행"]
```

- **인터프리터**는 바이트코드를 해석하면서 실행 정보를 모은다.
- **C1**(Client Compiler)은 비교적 빨리 기계어를 만든다. 레벨 1~3에 따라 실행 정보를 모으는 정도가 다르다.
- **C2**(Server Compiler)는 자주 실행되는 경로에 시간을 더 들여 인라이닝과 루프 최적화 등을 수행한다.

같은 메서드라도 첫 요청이 인터프리터로 실행될 때와 반복 호출로 컴파일된 뒤의 경로가 다를 수 있다. 시작 지연을 비교할 때는 새 JVM의 첫 요청을, 지속 처리량을 비교할 때는 같은 입력을 반복한 구간을 관찰한다. 한 메서드가 레벨 4에 도달했다는 사실만으로 어느 구간이 빨라졌는지는 알 수 없다.

### 주요 최적화 기법
- **메서드 인라이닝(inlining)** — 컴파일러가 호출 지점에 메서드 본문을 펼친다. 호출 비용을 줄이고 앞뒤 코드를 함께 최적화할 수 있다.
- **실행 중 교체(On-Stack Replacement, OSR)** — 한 번 호출한 메서드 안에서 루프가 오래 돌면 다음 호출까지 기다리지 않고 실행 중인 루프에서 컴파일된 코드로 넘어갈 수 있다.
- **탈출 분석(Escape Analysis)** — 컴파일 범위에서 객체 사용을 추적해 할당이나 잠금을 제거할 수 있는지 판단한다. [[Escape Analysis와 스칼라 치환]]에서 반환값과 실제 할당량을 비교한다.
- **역최적화(Deoptimization)** — 기계어를 만들 때 사용한 가정이 깨지면 JVM은 실행 중인 메서드의 상태를 복원해 인터프리터에서 이어 갈 수 있다.

### 한 번의 긴 호출과 여러 번의 짧은 호출

`sum`을 한 번 길게 실행한 뒤 짧게 30,000번 호출한다. 두 경로를 컴파일할 때 **같은 메서드에 왜 진입점이 두 개 생기는지** 로그에서 찾아보자. 아래 코드를 `TierProbe.java`로 저장한다.

```java
class TierProbe {
    static int sum(int n) {
        int result = 0;
        for (int i = 0; i < n; i++) result += i & 7;
        return result;
    }

    public static void main(String[] args) {
        int first = sum(20_000_000);
        for (int i = 0; i < 30_000; i++) {
            if (sum(40) != 140) throw new AssertionError();
        }
        System.out.println(first);
    }
}
```

`i & 7`은 하위 세 비트만 남긴다. 0부터 7까지 반복하므로 여덟 번마다 합이 28씩 늘어난다. `sum(40)`은 `28 × 5 = 140`, 첫 호출은 `28 × 2,500,000 = 70,000,000`이다.

Bash에서 같은 HotSpot JDK의 도구를 사용한다. `dontinline`으로 `sum`이 호출부에 합쳐지지 않게 한다. JVM 이벤트를 기록하는 JDK Flight Recorder(JFR)에서는 [[JFR과 프로파일링#컴파일 기록 없이 역최적화만 보이는 경우|컴파일 시간 임계값]]을 0ms로 낮춰 짧은 컴파일도 남긴다. `tier.log`에는 합계 `70000000`과 컴파일 로그가, `tier.jfr`에는 이벤트가 남는다.

```bash
javac TierProbe.java
rec='filename=tier.jfr,jdk.Compilation#threshold=0ms'
java -Xbatch -XX:+PrintCompilation \
  -XX:CompileCommand=dontinline,TierProbe::sum \
  -XX:StartFlightRecording="$rec" TierProbe > tier.log
grep 'TierProbe::sum' tier.log
```

JBR 25.0.3의 레벨 4 컴파일 **시작** 두 건에서 공통된 메서드 이름과 크기(24바이트)를 생략했다. 시각과 컴파일 ID는 실행마다 달라질 수 있다.

```text
시각(ms)   ID   표시  레벨  위치
    383  1570   % b     4   @ 4
    388  1571     b     4
```

- ID 1570의 `%`가 OSR이다. 레벨 `4` 뒤의 `@ 4`는 실행 중인 루프에서 진입할 **바이트코드 위치**(bytecode index, `bci`)다.
- ID 1571에는 `%`가 없다. 이후 `sum`을 새로 호출할 때 쓸 일반 진입점이다.
- 두 행의 `b`는 `-Xbatch`로 요청 스레드가 컴파일을 기다리는 작업을 표시한다.

### 컴파일에 성공한 뒤에도 역최적화될까?

[[#한 번의 긴 호출과 여러 번의 짧은 호출|TierProbe 실행]]으로 만든 `tier.jfr`에서 `sum`의 이벤트만 추린다. 같은 실행의 `tier.log`에 나온 ID를 이벤트의 `compileId`와 맞추면 **기계어를 만든 시점과 그 코드를 벗어난 시점**을 연결할 수 있다.

```bash
events=jdk.Compilation,jdk.Deoptimization
jfr print --events "$events" tier.jfr |
  awk -v RS= '/TierProbe[.]sum/'
```

| ID | 이벤트 | 관찰한 결과 |
|---|---|---|
| 1570 | 컴파일 | C2 성공, `isOsr=true` |
| 1570 | 역최적화 | `main`에서 위치 6의 분기를 만나 인터프리터로 복귀 |
| 1571 | 컴파일 | C2 성공, `isOsr=false` |

`javap -c TierProbe`로 두 위치를 대조한다. 루프가 계속 도는 동안에는 19번에서 4번으로 돌아온다.

```text
 4  iload_2       i 읽기
 5  iload_0       n 읽기
 6  if_icmpge 22  i ≥ n이면 종료
    …             합계 갱신
16  iinc 2, 1     i 증가
19  goto 4        다시 비교
22  iload_1       합계 읽기
23  ireturn       반환
```

OSR 코드는 위치 4에서 진입했다. `jdk.Deoptimization`의 `bci=6`은 그 뒤 루프 종료 조건을 검사한 `if_icmpge`를 가리킨다. 반복 중 계속 거짓이던 `i ≥ n`이 참이 되면서 `reason="unstable_if"`, `action="reinterpret"`가 기록됐다. JFR의 `jdk.Compilation`에서 성공 필드의 실제 철자가 `succeded`이며 값은 `true`였다.

Oracle JDK 27.0.1.1에서도 두 진입점과 위치 6의 역최적화를 관찰했다. 두 JVM 모두 컴파일은 컴파일러 스레드에서 수행했다. 컴파일 이벤트의 `duration`은 그 작업에 든 시간이다. `sum` 호출 시간은 따로 측정한다.

### 컴파일 레벨과 기존 코드의 상태

OpenJDK 25·27의 기본 64비트 HotSpot은 호출·루프 횟수와 대기열 부하에 따라 중간 티어를 건너뛸 수 있다. `-XX:TieredStopAtLevel=1`은 C1 레벨 1까지만 사용한다. `-XX:-TieredCompilation`은 계층형 정책을 끄며 C2 컴파일은 계속 가능하다.

`made not entrant`는 해당 기계어로 새로 진입할 수 없다는 표시다. 앞의 실행에서 레벨 3 OSR 코드에는 상위 레벨로 교체된 이유가, 레벨 4 OSR 코드에는 `uncommon trap`이 찍혔다. 같은 표시가 보여도 직전 컴파일과 역최적화 이벤트를 함께 확인해야 이유를 구분할 수 있다.

## 실무 관점
- **첫 요청만 느리다면** 같은 코드를 지나는 후속 요청과 비교한다. `-XX:+PrintCompilation`이나 JFR에서 해당 메서드의 컴파일 시각을 대조한다. 클래스 로딩과 외부 연결 준비도 겹칠 수 있다. [[#Q. 첫 요청의 JIT 워밍업 비용은 어떻게 줄이는가?|클래스 로딩과 JIT 최적화 중 무엇이 늦는지]]에 따라 미리 준비할 작업이 달라진다.
- HotSpot JDK 27은 실험적 컴파일러 인터페이스(JVMCI)와 관련 모듈·옵션을 제거했다. OpenJDK 27.0.1.1에서 `-XX:+EnableJVMCI`, `-XX:+UseJVMCICompiler`, `-XX:+UseGraalJIT` 중 하나라도 남으면 인식되지 않는 옵션으로 JVM 시작이 실패한다.
- 네이티브 이미지 생성은 GraalVM 배포판과 빌드 도구의 지원 범위를 따로 확인한다.

### Java 25 AOT 캐시 배포 경계

AOT(Ahead-of-Time) 캐시는 미리 수행한 최적화 결과를 다음 실행에 제공한다. Java 25에서는 `java -XX:AOTCacheOutput=app.aot -cp app.jar App`으로 훈련 실행과 캐시 생성을 연결하고, 다음 실행은 `-XX:AOTCache=app.aot`를 지정한다.

JEP 515에 따라 저장한 프로파일을 읽은 뒤에도 JIT는 운영 중에 실행 정보를 더 모아 코드를 다시 최적화할 수 있다. Spring AOT도 쓴다면 [[Spring AOT와 네이티브 이미지#Q. JVM AOT 캐시가 Spring AOT를 대신할 수 있을까?|빌드할 때 빈을 선택하고 초기화 코드를 만드는 과정]]은 별도다.

캐시는 애플리케이션·JDK·OS와 CPU 조합에 맞춰 만든다. 비어 있지 않은 클래스 디렉터리 대신 JAR 등 캐시 생성이 지원되는 형식을 쓴다.

캐시 파일을 배포에서 빠뜨려도 앱이 뜰까? `main`에서 `hello`를 출력하는 앱에 존재하지 않는 `-XX:AOTCache=missing.aot`를 지정했다. JBR 25와 Oracle JDK 27 모두 `-Xlog:aot`에 파일을 찾지 못했다는 기록이 남았다.

| 모드 | `main` 실행 | 종료 코드 |
|---|---|---|
| 두 버전의 기본값 `auto` | `hello` 출력 | 0 |
| JDK 25의 `on` | 실행 전 실패 | 1 |
| JDK 27의 `required` | 실행 전 실패 | 1 |

기본 모드에서는 앱이 기동해도 캐시 적용 여부를 로그에서 따로 확인해야 한다. 캐시가 필수라면 JDK 25는 `-XX:AOTMode=on`, JDK 27은 같은 의미의 별칭 `-XX:AOTMode=required`를 쓸 수 있다.

JEP 514의 한 단계 명령은 캐시를 조립하는 별도 JVM을 띄운다. 훈련 JVM과 같은 힙 크기가 전달되므로, 두 JVM의 힙과 비힙 메모리를 감당할 생성 환경이 필요하다. 예를 들어 두 JVM 모두 `-Xms4g -Xmx4g`면 힙만 합계 8GB가 필요할 수 있다. 메모리가 빠듯하면 훈련과 생성 단계를 분리하거나 생성 JVM의 `JDK_AOT_VM_OPTIONS`를 검토한다.

JDK 28 개발판의 JEP 544는 x64와 AArch64에서 같은 생성 명령으로 일부 메서드의 최적화된 네이티브 코드도 AOT 캐시에 저장한다. 저장된 코드가 실행 환경이나 현재 작업에 맞지 않으면 HotSpot은 인터프리터와 JIT 경로로 이어서 실행한다. JDK 28의 정식 배포(GA)는 예정 단계다.

## 심화 Q&A

### Q. 첫 요청의 JIT 워밍업 비용은 어떻게 줄이는가?
클래스 로딩이 늦다면 미리 처리한 클래스 데이터를 공유하는 CDS(Class Data Sharing)를 검토한다. 애플리케이션 클래스에는 AppCDS를 적용할 수 있다.

자주 쓰는 메서드의 최적화가 늦다면 Java 25 AOT 캐시로 훈련 때 수집한 메서드 프로파일을 JIT에 제공할 수 있다. 조회 위주로 훈련했다면 쓰기 요청에서도 효과를 따로 측정한다. 새 인스턴스로 보내는 요청 비율은 점차 늘린다.

### Q. 역최적화가 일어나면 그 메서드의 기계어를 모두 버리는가?
HotSpot은 실행 중인 호출을 인터프리터로 옮긴 뒤 기존 코드에 다시 진입할 수 있을지를 별도로 판단한다. 위 예제의 `reinterpret`은 해당 코드에 새로 진입하지 못하게 하고 실행 정보를 다시 모은다. 반면 `maybe_recompile`은 기존 코드를 유지하면서 재컴파일을 시도할 수 있다.

타입을 하나로 가정한 호출 지점에 다른 타입이 들어오는 경우에도 이런 전환이 생길 수 있다. 상태 복원과 재컴파일에는 비용이 든다. 같은 위치의 전환이 반복되는지와 처리량이 떨어진 시각을 대조한다.

### Q. 탈출 분석이 항상 할당과 락을 제거하는가?
같은 소스에서도 컴파일된 호출 경로에 따라 할당이나 락이 남을 수 있다. JIT의 탈출 분석(Escape Analysis)은 중간 표현을 대상으로 하므로 실행 프로파일과 인라이닝 결과의 영향을 받는다.

JDK 25 HotSpot C2는 스칼라 치환으로 객체 할당을 제거할 수 있다. 이때 객체 전체를 스택으로 옮기지는 않는다. `StringBuffer`처럼 락 객체가 그 스레드에서만 쓰이는 것이 확인되면 락 제거(lock elision)도 가능하다.

### Q. JIT로 컴파일하면 어떤 비용이 줄어드는가?
JIT가 만든 기계어 코드는 바이트코드 명령을 하나씩 해석하는 비용을 줄인다. 인터프리터도 조회 결과를 캐시할 수 있지만, 실행할 명령을 고르고 해석하는 작업이 반복된다.

자주 실행되는 경로에서는 인라이닝·레지스터 할당·루프 최적화로 같은 계산에 필요한 명령 수까지 줄일 수 있다. 실제 차이는 입력과 JDK에 따라 달라지므로 같은 부하에서 측정한다.

### Q. Tiered Compilation에서 C1과 C2의 역할 분담은 왜 필요한가?
짧게 실행하고 끝나는 메서드는 C2의 컴파일 비용을 회수하기 어렵다. 그래서 처음부터 모든 메서드를 최고 레벨로 컴파일하지 않는다. C1은 빠르게 기계어 코드를 만들고 일부 레벨에서는 실행 정보도 모은다. C2는 자주 실행되는 경로에 컴파일 시간을 더 들여 최적화한다.

## 관련 개념
- [런타임 데이터 영역](런타임%20데이터%20영역.md)
- [Escape Analysis와 스칼라 치환](../성능%20최적화/Escape%20Analysis와%20스칼라%20치환.md) — 같은 좌표를 계산해도 `Point`의 참조를 외부에 남기면 힙 할당량이 어떻게 달라질까?
- [JVM 구조와 클래스 로더](JVM%20구조와%20클래스%20로더.md)
- [Spring AOT와 네이티브 이미지](../../Spring/Spring%20Boot%20내부%20동작/Spring%20AOT와%20네이티브%20이미지.md)

## 참고 자료

### 컴파일 레벨과 최적화

- [HotSpot JDK 25 Performance Enhancements](https://docs.oracle.com/en/java/javase/25/vm/java-hotspot-virtual-machine-performance-enhancements.html) — 계층형 컴파일·code cache·Escape Analysis.
- [OpenJDK jdk-25-ga compilationPolicy.hpp](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/compiler/compilationPolicy.hpp#L109-L157) — 레벨별 프로파일링과 중간 티어를 건너뛰는 경로 설명.
- [OpenJDK jdk-25-ga compilationPolicy.cpp](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/compiler/compilationPolicy.cpp#L1290-L1414) — 0–4 레벨 및 가능한 티어 전이.
- [OpenJDK jdk-27-ga compilationPolicy.cpp](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/hotspot/share/compiler/compilationPolicy.cpp#L1234-L1374) — 계층형 정책과 레벨 4 컴파일 경로.
- [JLS 25 §15.22.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.22.1) — 정수의 비트 단위 AND 연산.

### 컴파일 로그와 역최적화

- [JDK 25 java](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) — PrintCompilation·컴파일 옵션, 클래스 데이터 공유, AOTMode·클래스 경로 제약.
- [OpenJDK 25 CompileTask 로그 형식](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/compiler/compileTask.cpp#L235-L260) — OSR·blocking 플래그와 바이트코드 진입 위치 표시.
- OpenJDK 25의 [컴파일 작업](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/compiler/compileBroker.cpp#L2173-L2193)과 [JFR 이벤트 정의](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml#L621-L633) — 작업 시작 로그와 `jdk.Compilation`의 컴파일 ID·성공 여부·OSR 여부.
- [JDK 25 jfr](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jfr.html) · [JDK 27 jfr](https://docs.oracle.com/en/java/javase/27/docs/specs/man/jfr.html) — `print --events`의 이벤트 선택.
- [JDK 25 javap](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html) · [JVMS 25 if_icmp](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.5.if_icmp_cond) — `-c` 출력의 명령 위치와 정수 비교 분기.
- [역최적화 이벤트](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml#L682-L693) · [HotSpot의 동작 선택](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/runtime/deoptimization.cpp#L2316-L2364) — OpenJDK 25의 바이트코드 위치·이유·처리 방식과 기존 코드의 재진입 여부.

### JDK별 컴파일러와 AOT 캐시

- [JDK 27 릴리스 노트](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) — 실험적 JVMCI 인터페이스·옵션 제거(JDK-8382582)와 `AOTMode=required` 별칭(JDK-8374348).
- [JEP 514](https://openjdk.org/jeps/514) — Java 25 AOT 학습·캐시 생성 명령.
- [JEP 515](https://openjdk.org/jeps/515) — Java 25 AOT 메서드 프로파일과 자식 JVM.
- [JDK 27 java](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) — AOT 캐시 필수 모드와 자동 모드.
- [JEP 544](https://openjdk.org/jeps/544) · [OpenJDK 28 프로젝트](https://openjdk.org/projects/jdk/28/) — AOT 캐시의 네이티브 코드와 JDK 28 출시 단계.
