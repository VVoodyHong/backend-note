---
category: "Java/JVM과 메모리 관리"
tags: ["java", "jit", "hotspot", "성능최적화", "바이트코드"]
aliases: ["Just-In-Time Compiler", "JIT 컴파일"]
updated: 2026-12-01
---

# JIT 컴파일러

## 핵심 정의
HotSpot의 JIT(Just-In-Time) 컴파일러는 자주 실행되는 바이트코드를 기계어로 바꾼다. JVM은 실행 중 모은 호출 빈도, 분기 결과, 실제 타입을 바탕으로 어떤 코드를 언제 컴파일할지 정한다. 프로파일을 모으고 컴파일하는 예열(warm-up) 구간에는 같은 메서드도 실행 경로가 바뀔 수 있다.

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

- **인터프리터**: 초기 실행, 바이트코드를 그대로 해석하며 프로파일링 데이터 수집
- **C1 (Client Compiler)**: 빠른 컴파일, 가벼운 최적화. 시작 속도가 중요한 경우 유리
- **C2 (Server Compiler)**: 느린 컴파일이지만 인라이닝, 루프 최적화 등 훨씬 공격적인 최적화 수행. 오래 실행되는 서버 애플리케이션에 유리

같은 메서드라도 첫 요청이 인터프리터로 실행될 때와 반복 호출로 컴파일된 뒤의 경로가 다를 수 있다. 시작 지연을 비교할 때는 새 JVM의 첫 요청을, 지속 처리량을 비교할 때는 같은 입력을 반복한 구간을 관찰한다. 한 메서드가 레벨 4에 도달했다는 사실만으로 어느 구간이 빨라졌는지는 알 수 없다.

### 주요 최적화 기법
- **메서드 인라이닝(inlining)**: 짧고 자주 호출되는 메서드 호출을 호출부에 직접 삽입해 호출 오버헤드 제거
- **OSR(On-Stack Replacement)**: 메서드 호출 없이 오래 도는 루프 자체를 실행 도중 컴파일된 코드로 교체
- **탈출 분석(Escape Analysis)** — 컴파일 범위에서 객체 사용을 추적해 할당이나 잠금을 제거할 수 있는지 판단한다. [[Escape Analysis와 스칼라 치환]]에서 반환값과 실제 할당량을 비교한다.
- **역최적화(Deoptimization)**: 인라이닝이나 타입 추측의 근거가 된 가정이 런타임에 깨지면(예: 다형성 호출 지점에 새로운 타입 등장) 컴파일된 코드를 폐기하고 인터프리터로 되돌아감

## 실무 관점
- 새 인스턴스의 첫 요청은 아직 컴파일되지 않은 경로를 지날 수 있다. 클래스 로딩이나 외부 연결 준비도 첫 요청에 겹칠 수 있으므로 초기 지연이 나온 시각을 컴파일 이벤트와 대조한다.
- **완화 방법**:
  - **CDS/AppCDS (Class Data Sharing)**: 클래스 메타데이터를 미리 아카이브해 클래스 로딩 시간 단축
  - **점진적 트래픽 유입(warm-up ramp-up)**: 로드밸런서에서 신규 인스턴스에 트래픽을 서서히 늘려 붓기
  - **Project Leyden(AOT 캐시 등)**: Java 25의 JEP 514는 AOT 캐시 생성 명령을 단순화하고 JEP 515는 이전 훈련 실행의 메서드 프로파일을 재사용해 JIT이 일찍 최적화하도록 한다. 네이티브 코드 전체를 저장하는 AOT 컴파일과 구분한다
- **디버깅/관측**: `-XX:+PrintCompilation`으로 어떤 메서드가 언제 어느 티어로 컴파일되는지 확인 가능하며, JIT 관련 이상(예상보다 느린 처리량)은 JFR(Java Flight Recorder)의 컴파일 이벤트로 분석한다.
- **JDK 27의 JVMCI 제거**: HotSpot JDK 27은 실험적 컴파일러 인터페이스(JVMCI)와 관련 모듈·옵션을 제거했다. `-XX:+EnableJVMCI`, `-XX:+UseJVMCICompiler`, `-XX:+UseGraalJIT`가 실행 스크립트에 남아 있으면 OpenJDK 27.0.1.1에서 인식되지 않는 옵션으로 JVM 시작이 실패한다. 이 변경의 범위는 HotSpot의 JVMCI이며, [[Spring AOT와 네이티브 이미지]]의 이미지 생성은 GraalVM 배포판과 빌드 도구의 지원 범위를 별도로 확인한다.

### 컴파일 티어와 관측의 경계

OpenJDK 25·27의 기본 64비트 HotSpot에서 레벨 0은 인터프리터, 1–3은 프로파일 수집 정도가 다른 C1, 4는 C2다. 호출·루프 횟수와 컴파일 대기열 부하 등에 따라 중간 티어를 건너뛸 수 있다. `-XX:TieredStopAtLevel=1`을 지정하면 C1 레벨 1까지만 사용한다. `-XX:-TieredCompilation`을 지정하면 계층형 정책이 꺼지고 C2 컴파일은 계속 가능하다.

`PrintCompilation`에서 OSR 엔트리와 일반 메서드 엔트리를 구분한다. `made not entrant`는 기존 코드로 새로 진입하지 못하게 했다는 표시이며, 상위 티어로 교체될 때도 나와 이것만으로 최적화 가정이 깨진 장애라고 판단할 수 없다. 처리량 저하와 연관된 반복 역최적화인지 컴파일·실행 프로파일을 함께 본다.

`main`에서 아래 루프를 한 번 길게 돌린 뒤 짧은 호출을 반복한다.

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

```bash
javac TierProbe.java
java -Xbatch -XX:+PrintCompilation \
    -XX:CompileCommand=dontinline,TierProbe::sum TierProbe
```

HotSpot 25.0.2에서 같은 `sum`에 나온 두 레벨 4 기록이다. 앞의 시각과 컴파일 ID는 실행할 때마다 달라질 수 있다.

```text
11   10 %  b  4   TierProbe::sum @ 4 (24 bytes)
16   11    b  4   TierProbe::sum     (24 bytes)
```

첫 줄의 `%`와 `@ 4`는 이미 실행 중인 루프가 바이트코드 위치 4에서 컴파일된 코드로 넘어갈 수 있다는 뜻이다(OSR). 둘째 줄에는 `%`가 없다. 이후 메서드를 새로 호출할 때 사용할 진입점이다. `b`는 예제의 `-Xbatch`로 컴파일이 포그라운드에서 진행된 표시다. 프로그램이 출력한 합계는 `70000000`이다.

### Java 25 AOT 캐시 배포 경계

Java 25에서는 `java -XX:AOTCacheOutput=app.aot -cp app.jar App`으로 훈련 실행과 캐시 생성을 연결하고, 다음 실행은 `-XX:AOTCache=app.aot`를 지정한다. JEP 515의 저장된 프로파일은 운영 중 추가 프로파일링·재최적화를 막지 않는다. [[Spring AOT와 네이티브 이미지]]의 빈 초기화 코드 생성과는 별도 단계다.

캐시는 애플리케이션·JDK·OS/CPU 조합에 맞춰 만든다. 비어 있지 않은 클래스 디렉터리를 classpath에 넣은 개발 실행을 그대로 캐시 생성 명령으로 옮기지 말고 JAR 등 지원되는 패키징을 사용한다. 기본 `AOTMode=auto`는 캐시를 못 읽으면 캐시 없이 계속 실행하므로 기동 성공만으로 적용 여부를 판단하지 않고 `-Xlog:aot`를 확인한다. 지정한 캐시를 못 읽으면 기동을 실패시키려는 경우 JDK 25에서는 `-XX:AOTMode=on`을 쓴다. JDK 27에서는 같은 동작의 별칭 `-XX:AOTMode=required`를 권장한다.

JEP 514의 한 단계 명령은 캐시를 조립하는 별도 JVM을 띄운다. 훈련 JVM과 같은 힙 크기가 전달되므로, 두 JVM의 힙과 비힙 메모리를 감당할 생성 환경이 필요하다. 예를 들어 두 JVM 모두 `-Xms4g -Xmx4g`면 힙만 합계 8GB가 필요할 수 있다. 메모리가 빠듯하면 훈련과 생성 단계를 분리하거나 생성 JVM의 `JDK_AOT_VM_OPTIONS`를 검토한다.

## 심화 Q&A

### Q. JIT warm-up 문제를 완화하기 위한 실질적인 방법에는 어떤 것들이 있는가?
근본적으로는 애플리케이션이 실제로 실행되며 프로파일을 쌓아야 하므로 완전히 없앨 수는 없지만, CDS/AppCDS로 클래스 로딩·검증 비용을 줄이고, 배포 파이프라인에서 신규 인스턴스에 트래픽을 점진적으로 유입시켜 실 트래픽 자체를 준비 운동으로 활용하는 방법이 널리 쓰인다. Java 25 AOT 캐시는 로드·링크된 클래스 정보 및 JEP 515의 메서드 프로파일을 다음 실행에 재사용한다. 프로파일이 새 트래픽을 대표하는지 검증해야 하며 Java 25 기능을 네이티브 JIT 코드 캐시로 설명하면 부정확하다.

### Q. 역최적화(Deoptimization)는 어떤 조건에서 발생하며 어떤 비용을 유발하는가?
C2가 "이 호출 지점은 실제로는 항상 특정 구현체 하나만 호출된다"처럼 관찰된 프로파일을 가정으로 인라이닝/타입 추측 최적화를 적용했는데, 이후 실제로 다른 구현체가 나타나 가정이 깨지면 해당 컴파일 코드를 즉시 폐기하고 인터프리터 실행으로 되돌아간다. 이 전환 자체에 비용이 들 뿐 아니라, 폐기된 컴파일 코드는 이후 다시 컴파일 대상이 되어 재컴파일 비용도 발생한다. 다형성이 심한 코드나 팩토리 패턴으로 구현체가 자주 바뀌는 경우 역최적화가 반복되며 성능 저하로 이어질 수 있다.

### Q. Escape Analysis로 인한 할당 제거/락 제거는 실제로 얼마나 신뢰할 수 있는 최적화인가?
탈출 분석(Escape Analysis)은 JIT가 중간 표현에서 수행하며 실행 중의 프로파일과 인라이닝 결과에 영향을 받는다. 같은 소스도 컴파일된 호출 경로에 따라 최적화 결과가 달라질 수 있다.

JDK 25 HotSpot C2는 스칼라 치환으로 객체 할당을 제거할 수 있다. 이때 객체 전체를 스택으로 옮기지는 않는다. `StringBuffer`처럼 락 객체가 그 스레드에서만 쓰이는 것이 확인되면 락 제거(lock elision)도 가능하다.

### Q. 인터프리터 실행과 JIT 컴파일된 코드 사이의 성능 차이는 근본적으로 어디서 오는가?
인터프리터는 바이트코드 명령 하나하나를 디스패치(dispatch)하며 해석하는 오버헤드가 매 명령마다 반복되고, 타입 체크와 호출 디스패치 비용도 발생한다. 인터프리터도 캐시를 사용할 수 있으므로 모든 조회를 매번 처음부터 한다는 뜻은 아니다. JIT 컴파일된 네이티브 코드는 이런 반복 해석 오버헤드가 없고, 인라이닝·레지스터 할당·루프 최적화 등 실제 실행 프로파일에 기반한 전역적 최적화가 적용되어 있어 같은 로직도 더 적은 명령으로 실행할 수 있다. 성능 배율은 입력과 JDK에 따라 달라 측정해야 한다.

### Q. Tiered Compilation에서 C1과 C2의 역할 분담은 왜 필요한가?
C2만 사용하면 컴파일 자체에 시간이 오래 걸려 애플리케이션 시작 초반의 응답성이 나빠지고, C1만 사용하면 장기적으로 실행되는 서버 애플리케이션에서 얻을 수 있는 깊은 최적화 기회를 놓친다. C1으로 빠르게 1차 컴파일해 초반 성능을 확보하고, 프로파일링 데이터가 충분히 쌓이면 C2로 재컴파일해 장기 처리량을 극대화하는 단계적 접근이 시작 속도와 정상 상태(steady state) 성능을 모두 확보하는 절충안이다.

## 관련 개념
- [런타임 데이터 영역](런타임%20데이터%20영역.md)
- [가비지 컬렉션 알고리즘](가비지%20컬렉션%20알고리즘.md)
- [JVM 구조와 클래스 로더](JVM%20구조와%20클래스%20로더.md)
- [Spring AOT와 네이티브 이미지](../../Spring/Spring%20Boot%20내부%20동작/Spring%20AOT와%20네이티브%20이미지.md)

## 참고 자료

- [HotSpot JDK 25 Performance Enhancements](https://docs.oracle.com/en/java/javase/25/vm/java-hotspot-virtual-machine-performance-enhancements.html) — 계층형 컴파일·code cache·Escape Analysis.
- [JEP 514](https://openjdk.org/jeps/514) — Java 25 AOT 학습·캐시 생성 명령.
- [JEP 515](https://openjdk.org/jeps/515) — Java 25 AOT 메서드 프로파일과 자식 JVM.
- [OpenJDK 25 CompileTask 로그 형식](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/compiler/compileTask.cpp) — OSR·blocking 플래그와 바이트코드 진입 위치 표시.
- [JDK 25 java](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) — PrintCompilation·컴파일 옵션과 AOTMode·클래스 경로 제약.
- [JDK 27 릴리스 노트](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) — 실험적 JVMCI 인터페이스·옵션 제거(JDK-8382582)와 `AOTMode=required` 별칭(JDK-8374348).
- [OpenJDK jdk-25-ga compilationPolicy.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/compiler/compilationPolicy.cpp) — 0–4 레벨 및 가능한 티어 전이.
- [OpenJDK jdk-27-ga compilationPolicy.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/hotspot/share/compiler/compilationPolicy.cpp) — 계층형 정책과 레벨 4 컴파일 경로.
- [OpenJDK jdk-25-ga compilationPolicy.hpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/compiler/compilationPolicy.hpp) — 레벨별 프로파일링과 중간 티어를 건너뛰는 경로 설명.
