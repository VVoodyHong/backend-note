---
category: "Java/성능 최적화"
tags: ["java", "jit", "escapeanalysis", "메모리최적화", "hotspot"]
aliases: ["탈출 분석", "Escape Analysis", "Scalar Replacement"]
updated: 2026-12-20
---

# Escape Analysis와 스칼라 치환

## 핵심 정의
탈출 분석(Escape Analysis, EA)은 [[JIT 컴파일러#계층형 컴파일 (Tiered Compilation)|HotSpot의 최적화 컴파일러 C2]]가 객체 참조의 사용 범위를 추적하는 분석이다. 컴파일 범위 안에서 사용을 추적할 수 있으면 객체의 할당을 없앨 수 있고, 다른 스레드가 참조하지 못하는 객체는 잠금도 제거할 수 있다.

스칼라 치환(scalar replacement)은 객체에 필요한 필드 값을 레지스터나 스택에 개별 값으로 유지하는 최적화다. 아래 예에서는 같은 제곱거리를 반환하면서 `Point`를 만드는 [[#반환값과 실제 할당량을 함께 관찰한다|힙 할당량을 줄일 수 있다]].

## 동작 원리 / 구조

### 탈출 상태 분류
C2는 객체를 다음 세 가지 상태로 분류한다.

| C2 상태 | 참조가 닿는 범위 |
|---|---|
| `NoEscape` | 분석하는 컴파일 범위 안에 머문다. |
| `ArgEscape` | 호출 인자로 전달되거나 인자가 참조한다. 호출 중 전역으로 빠져나가지는 않는다. |
| `GlobalEscape` | 컴파일 범위 밖으로 반환되거나 전역에서 접근할 수 있는 객체에 저장된다. |

`NoEscape`는 스칼라 치환의 후보다. `GlobalEscape`로 분류되면 이 분석으로 힙 할당을 없앨 수 없다. 할당 제거와 별개로, 다른 스레드에서 볼 수 없는 객체라면 C2가 잠금을 제거할 수 있는지도 살핀다.

### 스칼라 치환 예시
아래 두 선언을 `Distance` 클래스 안에 둔다. `new Distance().distanceSquared(1, 2, 4, 6)`은 `(-3)² + (-4)² = 25`를 반환한다.

```java
static final class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

// 좌표가 각각 -10_000~10_000인 예시라서 제곱합이 int 범위에 든다.
public int distanceSquared(int x1, int y1, int x2, int y2) {
    Point p1 = new Point(x1, y1);
    Point p2 = new Point(x2, y2);
    int dx = p1.x - p2.x;
    int dy = p1.y - p2.y;
    return dx * dx + dy * dy;
}
```
두 `Point`는 생성자가 `this`를 유출하지 않고 메서드 안에서 필드만 읽으므로 `NoEscape` 후보다. C2가 스칼라 치환에 성공하면 각 점의 `x`, `y`를 꺼내는 자리에 인자로 받은 좌표를 바로 쓸 수 있다. `Point`를 실제로 만들어도 계산 결과는 `25`다. 두 실행을 구별하려면 할당량이 필요하다.

### 반환값과 실제 할당량을 함께 관찰한다

`Distance.java`의 `class Distance` 안에 [[#스칼라 치환 예시|Point 클래스와 distanceSquared 메서드]]와 아래 `main`을 함께 둔다. `x`가 바뀌어도 두 좌표의 차이는 항상 `(-3, -4)`다. 20만 번 더한 합은 `25 × 200,000 = 5,000,000`이고, 할당을 없애도 이 합은 같아야 한다.

```java
public static void main(String[] args) {
    var bean = (com.sun.management.ThreadMXBean)
        java.lang.management.ManagementFactory.getThreadMXBean();
    var d = new Distance();
    for (int round = 0; round <= 8; round++) {
        long before = bean.getCurrentThreadAllocatedBytes();
        int sum = 0;
        for (int i = 0; i < 200_000; i++) {
            int x = i % 9_000;
            sum += d.distanceSquared(x, 2, x + 3, 6);
        }
        long bytes = bean.getCurrentThreadAllocatedBytes() - before;
        if (round == 8) System.out.println(sum + " " + bytes);
    }
}
```

플랫폼 스레드 `main`에서 할당량 측정을 지원하는 HotSpot을 사용했다. 앞선 여덟 번은 예열이다. 마지막 줄의 두 수는 아홉 번째 반복의 합과 이 스레드가 해당 구간에 할당한 힙 바이트 추정치다.

같은 JDK로 컴파일하고 실행한다. `dontinline`으로 측정 메서드가 호출자에 합쳐지지 않게 하고, 둘째 실행에서만 탈출 분석을 끈다.

```bash
javac Distance.java
java -Xbatch -XX:-TieredCompilation \
  -XX:CompileCommand=dontinline,Distance::distanceSquared Distance
java -Xbatch -XX:-TieredCompilation -XX:-DoEscapeAnalysis \
  -XX:CompileCommand=dontinline,Distance::distanceSquared Distance
```

macOS arm64에서 관찰한 값이다. 합은 모두 5,000,000이었다.

| JDK | EA 켬 | EA 끔 |
|---|---:|---:|
| 21.0.13.1, 25.0.2, 25.0.3 | 0 B | 9,600,000 B |
| 27.0.1.1 | 0 B | 6,400,000 B |

EA를 끈 할당량을 20만 회로 나누면 한 호출에서 만든 두 `Point`의 합계는 JDK 21·25에서 48B, JDK 27에서 32B였다. EA를 켠 실행은 같은 값을 계산하면서 측정 구간의 할당 증가량이 0B였다.

JDK 27은 이 실행에서 기본값인 압축 헤더를 썼다. JDK 25·27에서 EA를 끄고 `UseCompactObjectHeaders`만 바꿨다. 두 JDK 모두 압축 헤더를 켜면 6,400,000 B, 끄면 9,600,000 B를 할당했다.

이번에는 같은 부하에서 EA를 켰다. `published`를 클래스의 `static volatile Point` 필드로 선언하고 `p2`를 만든 직후에 `published = p1;`만 추가했다.

합은 여전히 5,000,000이었다. 원래 코드는 두 JVM 모두 할당 증가량이 0 B였다. `p1`을 공개하자 JBR 25.0.3에서는 4,800,000 B, Oracle JDK 27.0.1.1에서는 3,200,000 B만큼 늘었다. 호출 횟수로 나누면 `p1` 한 개의 크기다.

### 락 제거 (Lock Elision)
객체가 한 스레드 안에서만 쓰이고 잠금이 프로그램 동작에 영향을 주지 않는다고 C2가 확인하면 잠금 연산을 생략할 수 있다. 메서드 안에서 만든 `StringBuffer`의 내부 잠금이 한 예다.

## 실무 관점
- **컴파일 시점** — C2는 프로그램 실행 중에 만든 중간 표현을 정적으로 분석한다. 소스에서 `javac`가 미리 결정하는 최적화가 아니다. 호출 경로, 실행 중 모은 정보, 인라이닝 깊이와 컴파일 단계에 따라 같은 코드의 할당 제거 여부도 달라진다.
- **최적화를 방해하는 흔한 패턴**:
  - 객체를 이미 탈출한 컬렉션이나 객체의 필드에 대입(로컬 객체의 필드에 저장했다는 사실만으로 GlobalEscape는 아님)
  - 인라인되지 않을 만큼 크거나 깊은 호출 체인에 객체를 전달
  - 가상 메서드 호출(virtual call)로 인해 인라이닝이 실패하는 경우
  - 예외 객체 생성 후 `throw`하는 경우 (탈출로 간주)
  - 배열 길이나 접근 인덱스를 컴파일 시점에 확정하기 어려운 경우
- **개발 빌드에서 보는 최적화 로그** — OpenJDK 25의 `-XX:+PrintEscapeAnalysis`와 `-XX:+PrintEliminateAllocations`는 `develop` 플래그다. 일반 release(product) 빌드는 `-XX:+UnlockDiagnosticVMOptions`를 붙여도 제공하지 않는다. fastdebug·slowdebug 등 해당 플래그가 포함된 빌드가 필요하다.
- **측정 범위** — `getCurrentThreadAllocatedBytes()`는 스레드 전체의 누적 할당을 추정한다. 측정 구간에서 출력 등 다른 할당을 피한다. 가상 스레드에서는 `-1`을 반환한다. [[JFR과 프로파일링#할당 이벤트와 스레드의 할당량을 구분한다|JFR의 할당 이벤트]]와도 집계 범위가 다르다.
- **컴파일 로그에서 확인하기** — HotSpot 실행에 아래 옵션을 함께 주면 컴파일 단계를 출력하고 JITWatch에서 볼 로그를 남긴다.

  ```text
  -XX:+UnlockDiagnosticVMOptions
  -XX:+PrintCompilation
  -XX:+LogCompilation
  ```
- **배포 환경에서 다시 측정하기** — 위 `Point`처럼 참조 하나만 외부에 저장해도 할당량이 바뀔 수 있다. 운영 환경의 호출 경로로 다시 측정하고, 객체 할당이 실제로 지연이나 GC 부담으로 이어지는지 확인한다.

## 심화 Q&A

### Q. 탈출 분석이 적용되면 객체 풀이 여전히 유용한가?
로컬 `Point` 두 개의 할당이 이미 사라진 실행에서는 풀을 만들어도 줄일 할당이 없다. 외부로 넘기는 경우에는 할당이 남을 수 있지만 풀에서 빌리고 반납하는 비용과 오래 보관하는 메모리도 든다. 먼저 JFR로 할당이 집중되는 호출 경로를 확인한다.

### Q. `ArgEscape`면 호출 인자의 할당도 없앨 수 있는가?
`ArgEscape`만으로 할당 제거를 기대할 수 없다. HotSpot 25 C2는 호출 인자나 그 인자가 참조하는 객체가 호출 중 전역으로 빠져나가지 않는다고 판단하면 이 상태로 분류할 수 있다.

같은 스레드에서만 쓴다는 근거로 잠금을 제거할 수 있어도, 호출된 코드가 객체 자체를 요구하면 필드 값만 넘겨서는 실행할 수 없다. 스칼라 치환을 판단하려면 컴파일 범위 안에서 객체를 사용하는 경로들도 살펴야 한다.

### Q. 배열 객체도 스칼라 치환 대상이 되는가?
작고 길이가 고정된 배열은 후보가 된다. C2가 각 원소를 개별 값으로 다뤄야 하므로 길이를 컴파일 시점에 알 수 없거나 배열이 크면 할당이 남을 수 있다.

길이가 같아도 인덱스를 어떻게 읽는지에 따라 할당 결과가 달라질 수 있다. 길이 2의 `int[] values = {value, value + 3}`를 만들어 두 원소의 합을 반환한다. 두 번째 방식에 주는 `i`는 0과 1을 번갈아 사용한다.

| 배열을 읽는 식 | 20만 회의 할당 증가량 |
|---|---:|
| `values[0] + values[1]` | 0 B |
| `values[i] + values[i ^ 1]` | 4,800,000 B |

JBR 25·Oracle JDK 27에서 EA를 켠 각 JVM의 두 메서드가 C2로 따로 컴파일된 뒤, 동일 입력을 `main`에서 순서대로 측정했다. 두 경우 모두 호출 결과를 합하면 40,000,400,000이었다. 두 메서드 모두 배열 참조는 자기 안에서만 쓰지만, 이 실행에서 가변 인덱스를 쓰는 메서드는 배열 할당을 유지했다.

**할당 증가량이 0 B면 EA 덕분일까?** 같은 두 JVM에서 `Object[] p = {a, b};`를 만들고 `p[0] == p[1]`만 검사했다. 20만 회 중 절반은 같은 참조를 넘겼다. 위와 같은 예열과 인라이닝 제한을 적용하면 EA를 켜도 꺼도 0 B였다. 같은 코드를 인터프리터로만 실행한 `-Xint`에서는 4,800,000 B였다. 한쪽 실행에서 할당이 보이지 않는다는 사실만으로 어느 최적화가 작동했는지 단정할 수 없다.

### Q. 스칼라 치환된 객체를 디버거로 관찰하면 어떻게 보이는가?
HotSpot은 디버거가 지역 객체를 읽으려 할 때 스칼라로 남겨 둔 필드 값에서 객체를 다시 만들 수 있다. 앞의 `Point`라면 계산 중 두 좌표만 사용했어도 디버거에는 `x`와 `y`가 있는 객체로 보일 수 있다.

지역 변수를 조회하는 과정에서 역최적화와 객체 재구성(materialization)이 일어날 수 있으므로 디버거에 객체가 보인다고 평소에도 할당됐다고 단정할 수 없다.

### Q. 값 객체도 힙 할당이 생길 수 있는가?
값 객체라도 특정한 메모리 배치나 할당 제거가 보장되지는 않는다. JDK 28 개발판에 반영된 Project Valhalla의 JEP 401은 객체 동일성(identity)이 없는 불변 값 객체를 프리뷰 기능으로 다룬다. JVM이 더 다양한 표현을 선택할 수 있게 하는 설계다.

탈출 분석은 이미 존재하는 코드에도 적용하는 최적화 분석이다. HotSpot C2는 객체를 통째로 스택에 옮기지 않고 스칼라 치환으로 할당을 없앨 수 있다.

### Q. `StringBuffer.append()`에서 어떤 락을 제거할 수 있는가?
C2는 버퍼를 한 스레드에서만 쓰고 동기화가 없어도 동작이 같다고 판단하면 `StringBuffer.append()`의 내부 잠금을 생략할 수 있다. `StringBuilder.append()`에는 처음부터 그 잠금이 없다. 두 클래스 모두 버퍼를 외부에 넘긴다면 실제 할당 여부를 따로 확인한다.

### Q. NoEscape라면 반드시 스칼라 치환되는가?
OpenJDK 25 C2는 탈출 상태와 `scalar_replaceable` 여부를 따로 관리한다. 외부에 저장하지 않아도 동적인 배열 길이, 분석하기 어려운 메모리 접근이나 객체 병합 때문에 할당이 남을 수 있다.

### Q. 새 객체를 반환하는 메서드도 할당 제거가 가능한가?
호출자가 메서드를 인라인하고 반환된 객체가 최종 컴파일 범위 밖으로 나가지 않으면 할당 제거 후보가 된다. 반대로 전역에 게시하는 드문 분기 하나가 분석 결과에 영향을 줄 수 있다. 반환을 피하려고 가변 출력 인자를 받도록 API를 바꾸기 전에 실제 할당량과 인라이닝 결과를 확인한다.

## 관련 개념
- [JIT 컴파일러](../JVM과%20메모리%20관리/JIT%20컴파일러.md)
- [GC 튜닝](../JVM과%20메모리%20관리/GC%20튜닝.md)
- [String 연산과 StringBuilder 최적화](String%20연산과%20StringBuilder%20최적화.md)

## 참고 자료

- [JDK 25 java](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) — `-Xbatch`, `-XX:CompileCommand`의 `dontinline`과 탈출 분석 옵션.
- [HotSpot JDK 25 Performance Enhancements](https://docs.oracle.com/en/java/javase/25/vm/java-hotspot-virtual-machine-performance-enhancements.html) — Escape 상태·할당 제거·스택 할당 미지원.
- [OpenJDK jdk-25-ga escape.hpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/opto/escape.hpp) — C2 탈출 상태, 분석 범위와 별도로 관리하는 스칼라 치환 조건.
- [JEP 401 Value Objects](https://openjdk.org/jeps/401) — JDK 28 개발판의 값 객체 프리뷰와 메모리 배치·최적화의 보장 범위.
- [OpenJDK 25 배열 할당](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/opto/escape.cpp#L1988-L1998) · [접근 경로 검사](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/opto/escape.cpp#L2976-L3040) — C2가 길이를 확정할 수 없거나 크기 상한을 넘는 배열, 접근 위치가 불명확한 객체를 스칼라 치환에서 제외하는 조건.
- [OpenJDK 25 JVMTI 지역 변수 접근](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/prims/jvmtiImpl.cpp)과 [역최적화 구현](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/hotspot/share/runtime/deoptimization.cpp) — `deoptimize_objects()`의 호출 조건과 `realloc_objects()`를 통한 객체 재구성.
- [OpenJDK 25 C2 플래그 선언](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/hotspot/share/opto/c2_globals.hpp#L544-L551) — EA 및 할당 제거 출력 옵션이 디버그 빌드용 `develop` 플래그인지 확인할 수 있다.
- [OpenJDK jdk-25+36 빌드 문서](https://github.com/openjdk/jdk/blob/jdk-25%2B36/doc/building.md#L769-L771) — --with-debug-level의 release·fastdebug·slowdebug 등 구분.
- [Java SE 25 com.sun.management.ThreadMXBean](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.management/com/sun/management/ThreadMXBean.html) — 스레드의 누적 힙 할당량 추정치와 가상 스레드의 `-1` 반환.
