---
category: "Java/컬렉션과 스트림"
tags: ["java", "stream-api", "functional-programming", "jcf", "병렬-처리"]
updated: 2026-12-20
---

# Stream API

## 핵심 정의
`Stream API`는 컬렉션이나 배열 등의 원소를 어떤 순서로 걸러 내고 변환해 결과를 만들지 표현하는 API로, Java 8에서 도입됐다. 예를 들어 `filter()`와 `map()`은 처리 단계만 쌓고, `findFirst()` 같은 최종 연산이 호출돼야 결과에 필요한 계산이 실행된다.

## 동작 원리 / 구조

### 파이프라인 구성
기본 JShell에서 `[1, 2, 4]`의 첫 짝수를 찾아 10배로 바꾼다. 순차 실행에서 `Optional[20]`이 출력될 때 마지막 `4`도 검사할까?

```java
System.out.println(List.of(1, 2, 4).stream()
        .filter(n -> n % 2 == 0)
        .map(n -> n * 10)
        .findFirst());
```

`stream()`이 소스를 열고, `filter`와 `map`은 처리 단계를 연결한다. 최종 연산 `findFirst()`가 결과를 요청하면 다음 순서로 진행된다.

| 원소 | 적용한 연산 | 다음 동작 |
|---:|---|---|
| 1 | `filter`에서 홀수라 제외 | 2로 진행 |
| 2 | `filter`를 지나 `map`에서 20으로 변환 | 20을 선택하고 종료 |
| 4 | 연산에 도달하지 않음 | 읽지 않음 |

반환값은 `Optional.of(20)`이다. 이처럼 결과가 확정되면 뒤 원소 처리를 멈추는 방식을 단락 평가(short-circuiting)라고 한다. [[#Q. `findFirst()`가 있어도 원소를 모두 읽을 수 있는가?|첫 값을 고르기 전에 정렬해야 한다면]] 입력을 끝까지 읽을 수 있다. 병렬 실행에서는 다른 분할의 콜백이 이미 진행 중일 수 있다.

`Stream.of(1, 2, 3)`으로 만든 `source`에서 `odd = source.filter(n -> n % 2 != 0)`를 연결한다. 아직 원소를 읽지 않았으니 두 스트림을 각각 소비해도 될까?

- OpenJDK 25·27에서 `source.count()`는 이미 중간 연산에 연결된 스트림을 다시 사용해 `IllegalStateException`을 던졌다.
- 이어서 `odd.toList()`를 쓰면 `[1, 3]`이 나왔다.

원소를 읽기 전이라도 재사용해서는 안 된다. 모든 위반이 예외로 감지되지는 않는다. 독립적인 결과 두 개가 필요하면 각각 새 스트림을 연다.

중간 연산은 하나도 없어도 되고, 일부는 기존 스트림을 그대로 반환할 수 있다. `sorted` 같은 상태 유지 연산은 원소를 버퍼링할 수 있다. 크기를 아는 소스의 `count()`에서 결과에 영향 없는 중간 연산이 생략되면 `peek`의 콜백도 실행되지 않을 수 있다.

`findFirst()`와 `findAny()`는 원소가 없으면 빈 `Optional`을 반환한다. 선택한 원소가 `null`이면 `NullPointerException`을 던진다.

### Collector와 reduce
`collect()`는 리스트나 맵 같은 결과 컨테이너를 채우는 가변 리듀스(mutable reduction)다. `Collectors.toList()`·`groupingBy()`·`joining()`이 반환하는 수집기(`Collector`)에는 다음 역할이 있다.

1. 컨테이너를 만든다(`supplier`).
2. 원소를 담는다(`accumulator`).
3. 부분 결과를 합친다(`combiner`).
4. 최종 값으로 바꾼다(`finisher`).

수집기의 특성(`characteristics`)은 수집 방식에 적용할 조건을 알린다. 예를 들어 [[#병렬 그룹 집계에서 맵은 몇 개 생기는가|짝수와 홀수를 나눠 담는 두 수집기]]는 결과가 같아도 맵을 만드는 횟수가 다를 수 있다.

`reduce()`는 항등원과 결합 법칙에 따라 원소를 하나의 누적값으로 합친다. [[#Q. `reduce()`로 문자열 길이를 더할 때 결합 함수가 왜 필요한가?|문자열 길이를 더하는 예]]에서는 원소를 누적하는 함수와 부분 합을 결합하는 함수가 받는 타입이 다르다. 가변 타입도 결과로 쓸 수 있지만, 공유 초기값 자체에 원소를 계속 추가하면 분할 결과가 같은 객체에 섞인다. 초기값을 동기화한 리스트로 바꿔도 마찬가지다.

가변 컨테이너를 채울 때는 `collect()`에 생성 함수를 넘긴다. 동시 수집을 사용하지 않는 병렬 경로에서는 각 분할이 컨테이너를 따로 채운 뒤 결합한다.

두 하위 작업이 각각 `[1, 2]`, `[3, 4]`를 더한 뒤 합친다고 하자. `reduce(0, Integer::sum)`이면 3과 7을 더해 10이 된다. 1을 항등원 자리에 잘못 두면 각 분할이 1부터 시작해 4와 8을 합쳐 12가 된다. 같은 잘못된 식을 순차로 실행한 결과는 11이다. 병렬 분할 개수는 고정되지 않으므로 덧셈의 항등원 0을 써야 실행 방식에 관계없이 같은 합을 얻는다.

`double` 덧셈은 어느 항을 먼저 묶는지에 따라서도 결과가 달라진다. `a = 1e16`, `b = -1e16`, `c = 1.0`의 순서를 그대로 둔다.

```text
(a + b) + c  → 1.0
a + (b + c)  → 0.0
```

`b + c`는 `double`로 반올림하면서 증가분 `1.0`을 잃는다. JBR 25와 Oracle JDK 27에서 이 입력을 `reduce(0.0, Double::sum)`으로 합산하면 순차 실행은 `1.0`, 병렬 실행은 `0.0`이었다. 같은 실행에서 `DoubleStream.sum()`은 둘 다 `1.0`이었다. `sum()`의 API는 덧셈 순서를 구현에 맡겨 보상 합산 같은 방법으로 정확도를 높일 수 있게 한다.

| 목록을 얻는 방법 | 결과의 계약 |
|---|---|
| `stream.toList()` | 구조 변경 불가. Java 16부터 제공 |
| `Collectors.toList()` | 구체 타입과 가변성 미지정 |
| `toCollection` 수집기 | 지정한 컬렉션을 새로 생성 |

`stream.toList()`도 [[#Q. toList 결과를 읽기 전용 설정으로 공유하면 깊은 불변성까지 확보되는가?|목록에 들어 있는 객체까지 불변으로 만들지는 않는다]]. 수집기는 `stream.collect(...)`에 넘긴다. 수정 가능한 `ArrayList`가 필요하면 `Collectors.toCollection`의 인자로 `ArrayList::new`를 지정한다.

### 병렬 스트림
병렬 스트림은 `Spliterator`로 데이터를 분할해 처리하고 결과를 결합한다. OpenJDK 25에서 호출 스레드가 ForkJoin 워커라면 하위 작업을 그 워커의 풀에 제출한다. 외부 스레드에서 시작하면 제출할 하위 작업은 공용 `ForkJoinPool`에 두며, 호출 스레드도 일부를 직접 맡을 수 있다. Stream API는 실행기와 각 콜백의 스레드 선택을 구현에 맡긴다.

공용 풀의 목표 병렬성을 `1`로 설정하고 `main`에서 `IntStream.of(1, 2).parallel()`의 `forEach()`를 실행했다. 두 콜백이 래치에서 서로의 진입을 기다리게 하자 JBR 25와 Oracle JDK 27 모두 `main`과 공용 풀 워커 한 개가 각각 콜백에 진입했다. `getPoolSize()`로 읽은 워커 수는 1이었고, 실행 시간이 겹친 콜백은 2개였다.

소스를 쉽게 나눌 수 있고 원소마다 독립적인 계산이 많을 때 병렬화로 이득을 얻기 쉽다. 같은 입력으로 [[#Q. 병렬 스트림에서 목록을 나누는 비용은 어떻게 비교하는가?|목록 분할 비용]]과 병합·스케줄링 비용을 함께 잰다.

#### 병렬 그룹 집계에서 맵은 몇 개 생기는가

공용 풀의 목표 병렬성을 2로 두고 0~7을 짝수·홀수로 나눴다. `groupingBy`와 `groupingByConcurrent`에 같은 `ConcurrentHashMap` 생성 함수를 넘겨 호출 횟수를 셌다. JBR 25와 Oracle JDK 27에서 그룹별 값을 따로 정렬하자 짝수는 `[0, 2, 4, 6]`, 홀수는 `[1, 3, 5, 7]`로 같았다.

| 수집 방식 | 맵 생성 횟수 | 누적 방식 |
|---|---:|---|
| 일반 그룹화 | 8회 | 분할별 맵을 채운 뒤 결합 |
| 동시 그룹화 | 1회 | 한 맵에 동시에 추가 |

병렬 스트림에서 수집기에 `CONCURRENT`가 있고, 스트림에 순서 요구가 없거나 수집기에 `UNORDERED`가 있으면 `collect()`는 동시 수집을 한다. `groupingByConcurrent`는 두 특성을 모두 갖는다. 분할별 맵을 만드는 횟수는 입력과 실행 환경에 따라 달라질 수 있다.

### Stream Gatherers (Java 24+)
`Gatherer`는 Java 24(JEP 485)에서 정식화된 확장 가능한 중간 연산이다. 예를 들어 최근 값 세 개를 매번 함께 계산하려면 입력 사이에서 이전 값을 보관해야 한다. 표준 구현을 사용하면 같은 입력에서 겹치지 않는 묶음과 한 칸씩 움직이는 묶음을 만들 수 있다.

```java
import java.util.stream.Gatherers;
import java.util.stream.Stream;

System.out.println(Stream.of(10, 20, 30, 40, 50)
        .gather(Gatherers.windowFixed(3)).toList());
// [[10, 20, 30], [40, 50]]
System.out.println(Stream.of(10, 20, 30, 40, 50)
        .gather(Gatherers.windowSliding(3)).toList());
// [[10, 20, 30], [20, 30, 40], [30, 40, 50]]
```

`windowFixed`는 마지막 두 값도 하나의 묶음으로 돌려준다. `windowSliding`에서는 두 번째 묶음이 첫 묶음의 `20`, `30`을 유지하고 다음 값 `40`을 포함한다. 첫 묶음을 채울 만큼 입력이 없으면 비어 있지 않은 전체 입력이 묶음 하나로 나온다. `gather` 뒤에서도 묶음을 거르거나 값으로 바꿀 수 있고, 위에서는 `toList()`에서 처리를 시작한다.

같은 `[10, 20, 30, 40, 50]`을 `n -> n / 10`으로 변환했다. `map()`과 `Gatherers.mapConcurrent(2, ...)` 모두 `isParallel()`이 `false`인 스트림에서 실행했다. JBR 25와 Oracle JDK 27에서 `10`의 계산을 래치로 멈추고 비교했다.

| 변환 방식 | 계산한 입력 | 전달한 값 |
|---|---|---|
| `map()` | 없음 | 없음 |
| `mapConcurrent(2, ...)` | `20` | 없음 |

`mapConcurrent`는 가상 스레드로 최대 두 변환을 동시에 실행하면서 입력 순서로 결과를 넘긴다. `20`의 계산을 마쳐도 `10`을 기다렸다. 래치를 풀자 두 경우 모두 `toList()`는 `[1, 2, 3, 4, 5]`를 반환했다.

## 실무 관점
- 같은 입력을 순서만 바꿔 처리하면 결과가 달라지는지 확인한다. 람다가 [[#Q. 스트림 연산에서 상태를 가진(stateful) 람다를 쓰면 왜 위험한가?|이전 호출이 갱신한 공유 변수]]를 읽는다면 병렬 실행에서 처리 순서에 따라 결과가 바뀔 수 있다.
- DB·외부 API 대기가 길면 [[Fork-Join 프레임워크#Q. 병렬 스트림의 지연이 왜 `supplyAsync()`에도 나타나는가?|병렬 스트림과 공용 풀을 공유하는 CompletableFuture]] 작업까지 늦어질 수 있다.
- [[함수형 인터페이스와 람다#Q. 람다 밖으로 전달할 수 있는 checked 예외는 누가 정하는가?|함수형 인터페이스가 허용하지 않은 체크 예외]]는 람다 안에서 처리하거나 원인을 담아 언체크 예외로 변환한다.
- `Stream.of(3, 1, 2)`에서 **처음 두 수를 정렬**하면 `limit(2).sorted().toList()`가 `[1, 3]`을 준다. **가장 작은 두 수**는 `sorted().limit(2).toList()`의 `[1, 2]`다. [[#Q. `findFirst()`가 있어도 원소를 모두 읽을 수 있는가?|전체 입력을 읽어야 첫 값이 나오는 정렬]]을 무한 스트림 앞단에 두면 뒤의 `limit()`까지 도달하지 못한다. 무한 입력에서 조건을 만족하는 값이 하나도 없다면 `filter()` 뒤에 `limit(2)`가 있어도 끝나지 않는다.
- 같은 키가 두 번 나올 수 있다면 [[#같은 키를 합칠 때 null을 돌려주면|병합 함수가 기존 값을 지우는 조건]]도 확인한다.

### 평탄화한 내부 스트림과 수집 결과의 계약
`flatMap`은 [[#Q. `map()`과 `flatMap()`으로 주문 목록 세 개를 읽으면?|여러 목록을 원소 하나씩 읽을 때]] 매퍼가 반환한 내부 스트림을 처리한 뒤 닫는다. 미리 만든 스트림들을 `Stream<Stream<T>>`에 담았다면, 바깥만 닫아도 아직 방문하지 않은 내부 스트림은 닫히지 않는다. 파일 스트림은 매퍼가 호출될 때 열고, 바깥 스트림은 try-with-resources로 관리한다. [[try-with-resources#지연 실행 결과를 반환해도 자원 수명은 연장되지 않는다|스트림을 반환할 때 누가 닫는지]]도 정해야 한다.

JBR 25와 Oracle JDK 27에서 순차 스트림 `[A, B]`를 사용했다. 매퍼는 `A`에 `A1, A2`, `B`에 `B1, B2`를 담은 스트림을 반환한다. `flatMap` 뒤에 `map`을 연결하고 `findFirst()`를 호출하면서 `onClose`로 내부와 바깥의 종료 시점을 기록했다.

- 정상일 때는 `A1`을 처리하고 `A`의 내부 스트림을 닫은 뒤 `findFirst()`가 `A1`을 담은 결과를 반환했다.
- `map()`이 `A1`을 처리하다 예외를 던지면 `A`의 내부 스트림을 닫은 뒤 그 예외가 전파됐다.

두 실행 모두 `B`의 매퍼는 호출되지 않았다. 바깥 스트림은 각 실행에서 try-with-resources 블록을 나갈 때 닫혔다.

#### 같은 키를 합칠 때 null을 돌려주면

두 인자 `Collectors.toMap()`은 키가 중복되면 `IllegalStateException`을 던진다. 중복이 허용될 때만 병합 함수를 정한다. 데이터 오류라면 임의로 한 값을 선택해 숨기지 않는다.

**어느 함수가 `null`을 돌려줬을까?** OpenJDK 25의 두 인자 `toMap`과 `HashMap`을 공급하는 네 인자 `toMap`은 값 변환 함수가 `null`을 반환하면 실패한다. `groupingBy`의 분류 함수도 `null` 키를 허용하지 않는다.

같은 키가 들어왔을 때 **병합 함수**가 `null`을 반환하면 `Map.merge()`는 그 키를 지운다. 기본 JShell에서 `[100, 200, 300]` 중 앞에서부터 한 개, 두 개, 세 개를 순차 스트림으로 다시 수집한다. 두 번째 실행에서 사라진 키는 세 번째 실행에서 어떻게 될까?

```java
for (int n = 1; n <= 3; n++) {
    var prices = Stream.of(100, 200, 300).limit(n);
    Map<String, Integer> collected = prices.collect(Collectors.toMap(
        p -> "A", p -> p, (x, y) -> null, HashMap::new));
    System.out.println(collected);
}
```

| 입력한 값 | 수집 결과 | 마지막 동작 |
|---|---|---|
| `[100]` | `{A=100}` | 새 키 등록 |
| `[100, 200]` | `{}` | 병합 결과가 `null`이라 키 제거 |
| `[100, 200, 300]` | `{A=300}` | 빈 맵에 다시 등록 |

같은 가격 세 개를 **병렬로 모아도 300이 남을까?** JBR 25와 Oracle JDK 27에서 수집기를 그대로 두고 실행 방식만 바꿨다.

```java
var merge = Collectors.toMap(
    (Integer p) -> "A", p -> p, (x, y) -> null, HashMap::new);
var prices = List.of(100, 200, 300);
System.out.println(prices.stream().collect(merge));
System.out.println(prices.parallelStream().collect(merge));
```

```text
순차    100과 200 충돌 → 삭제
       300 추가 → {A=300}

병렬    왼쪽 [100] → {A=100}
       오른쪽 [200, 300] → 삭제
       두 맵 결합 → {A=100}
```

둘째 결과는 실행 중 관찰한 값이다. 병렬 분할 경계는 고정되지 않는다. 같은 세 값을 어디서 나누느냐에 따라 결과가 달라지므로 이 수집기는 **결합 법칙**을 만족하지 않는다.

## 심화 Q&A

### Q. `findFirst()`가 있어도 원소를 모두 읽을 수 있는가?
앞 단계가 전체 입력을 봐야 첫 값을 낼 수 있다면 모두 읽는다. 정렬되지 않은 `[3, 1, 2]`에서 `sorted().findFirst()`는 뒤에 더 작은 값이 있는지 끝까지 확인한다.

`filter()`와 `map()`은 원소 하나씩 처리할 수 있다. 첫 [[#파이프라인 구성|순차 파이프라인]]에서는 `2`에서 첫 결과 `20`이 나오고 `4`를 읽기 전에 끝난다.

### Q. BigDecimal을 정렬한 뒤 distinct를 호출하면 어떤 값이 남는가?

JBR 25.0.3과 Oracle JDK 27의 순차 스트림에서는 `BigDecimal`을 자연 순서로 정렬한 뒤 `distinct()`를 호출해도 `equals()`로 같은 값이 두 번 남을 수 있다.

문자열 `"1.0"`, `"1.00"`, `"1.0"`으로 만든 세 값을 순서대로 리스트에 담는다. 자연 순서로는 모두 동률이어서 정렬 후에도 순서가 유지된다. `equals()`는 소수 자릿수도 비교하므로 중복인 것은 처음과 끝의 `1.0`이다. [[자료구조 선택 기준#같은 키의 기준부터 확인하기|같은 두 수치를 HashMap과 TreeMap에서 조회한 예]]

- `distinct().sorted().toList()`는 `[1.0, 1.00]`을 반환했다.
- `sorted().distinct().toList()`는 `[1.0, 1.00, 1.0]`을 반환했다.

두 구현은 자연 순서로 정렬된 순차 스트림에서 직전에 통과한 원소 하나와 비교한다. 가운데 `1.00` 때문에 두 `1.0`이 모두 통과했다. 이 계약 위반은 `JDK-8223933`으로 보고됐다. 이 입력을 `equals()` 기준으로 정리하려면 정렬 전에 `distinct()`를 적용한다.

### Q. `map()`과 `flatMap()`으로 주문 목록 세 개를 읽으면?
`map()`은 목록 하나당 결과 하나를 만들고, `flatMap()`은 각 목록에서 나온 스트림의 내용을 하나로 합친다. 고객 세 명의 주문 번호는 각각 `[7, 8, 10]`, `[]`, `[9]`다. JBR 25와 Oracle JDK 27에서 매번 새 스트림으로 시작했다.

- `map(List::stream).toList()`에는 고객마다 스트림 하나가 들어 있다. 빈 목록도 스트림 하나가 되므로 결과 목록의 크기는 3이다.
- `flatMap(List::stream).toList()`에는 주문 번호 4개가 `[7, 8, 10, 9]` 순서로 들어 있다. 둘째 고객은 결과에 원소를 더하지 않는다.

`flatMap()`에 넘긴 함수가 `null`을 반환하면 빈 내부 스트림으로 처리한다. 함수 자체에 `null`을 넘기는 것은 허용되지 않는다.

### Q. `reduce()`로 문자열 길이를 더할 때 결합 함수가 왜 필요한가?
누적 함수는 **정수와 문자열**을 받지만, 두 부분 합을 합칠 때는 **정수 두 개**를 받아야 한다. JShell에서 `"A"`, `"BC"`의 길이를 더해 보자.

```java
var words = List.of("A", "BC");
int total = words.parallelStream().reduce(
        0, (n, s) -> n + s.length(), Integer::sum);
System.out.println(total); // 3
```

- 차례로 누적하면 `0 → 1 → 3`이다.
- 둘로 나누면 부분 합 `1`과 `2`를 `Integer::sum`으로 합쳐 `3`을 얻는다.

결합 함수만 `Integer::max`로 바꾸면 JBR 25와 Oracle JDK 27에서 `stream()`은 여전히 `3`, `parallelStream()`은 `2`였다. 첫 부분 합 `1`에 `"BC"`의 길이를 더한 값과 `max(1, 2)`가 다르므로 이 결합 함수는 누적 함수와 맞지 않는다.

### Q. 병렬 스트림에서 목록을 나누는 비용은 어떻게 비교하는가?
`ArrayList`는 인덱스로 구간을 나누고 `LinkedList`는 노드를 따라가며 원소를 모은다. [[Fork-Join 프레임워크#Q. Fork-Join 기반 병렬 스트림이 항상 순차 스트림보다 빠르지 않은 이유는?|같은 4,096개 원소를 처음 나눈 결과]]에서 이 차이를 볼 수 있다. 실제 시간은 원소당 작업량에 따라 달라지므로 같은 입력으로 순차·병렬 실행 시간을 재고 분할과 결합 비용도 비교한다.

### Q. 스트림 연산에서 상태를 가진(stateful) 람다를 쓰면 왜 위험한가?
여러 작업이 같은 가변 상태를 읽고 쓰면 처리 순서에 따라 결과가 달라질 수 있다. 예를 들어 `map()` 안에서 외부 카운터를 `count++`로 올리면 병렬 실행에서 증가분을 잃을 수 있다. 합계가 필요하면 값을 반환해 `reduce()`로 합치고, 목록을 만든다면 [[컬렉션 동기화#Q. 병렬 스트림이 `ArrayList` 하나에 같이 쓰면 어떻게 되는가?|분할마다 따로 모으는 수집기]]를 쓴다.

### Q. Stream Gatherers는 기존 `Collector`와 어떻게 다른가?
`Collector`는 최종 결과를 모을 때 쓰고 `Gatherer`는 재사용할 중간 연산을 정의할 때 쓴다. 기존에도 `flatMap`·`mapMulti`로 한 입력에서 여러 값을 꺼내거나 `sorted`·`distinct`처럼 상태가 필요한 연산을 사용할 수 있었다. `Gatherer`는 직접 만든 중간 연산도 상태를 유지하면서 다음 단계에 결과를 넘길 수 있게 한다.

### Q. 최종 연산을 끝내면 Files.lines의 파일도 자동으로 닫히는가?
`Files.lines(path)`의 파일은 스트림을 닫을 때 정리된다. [[Java NIO#첫 줄을 읽은 뒤 열린 파일 디스크립터|첫 줄만 읽은 뒤의 열린 파일 수]]로 확인할 수 있다. `AutoCloseable`인 스트림을 try-with-resources에서 사용한다. 컬렉션으로 만든 일반 스트림에는 통상 닫아야 하는 외부 자원이 없다.

`onClose()`에 등록한 핸들러는 스트림을 닫을 때 등록 순서대로 모두 실행된다. 첫 실패가 전파되며 나머지 실패는 억제된 예외로 붙는다. 같은 예외 인스턴스는 자기 자신에게 첨부하지 않는다.

### Q. toList 결과를 읽기 전용 설정으로 공유하면 깊은 불변성까지 확보되는가?
`Stream.toList()`는 리스트의 변경 연산을 막지만 내부 가변 객체를 복사하거나 불변으로 만들지 않는다. 또한 `Collectors.toUnmodifiableList()`는 null을 거부하지만 `Stream.toList()`는 null 요소를 담을 수 있어 단순 치환할 때 의미가 달라진다. 구조의 수정 가능성, null 정책, 원소의 변경 가능성을 각각 확인한다.

## 관련 개념
- [ArrayList와 LinkedList](ArrayList와%20LinkedList.md)
- [컬렉션 동기화](컬렉션%20동기화.md)
- [ConcurrentHashMap](ConcurrentHashMap.md)
- [Fork-Join 프레임워크](../동시성과%20멀티스레딩/Fork-Join%20프레임워크.md)

## 참고 자료

### 파이프라인의 실행과 종료

- [Stream 패키지 명세](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html) — Java SE 25 비간섭·상태·병렬 리듀스.
- [Stream API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html) — Java SE 25 지연·단락과 연산 생략, `reduce` 누적·결합 함수의 호환 조건, `findFirst`·`findAny`의 null 처리, `toList`의 수정 제한, `flatMap`의 내부 스트림 종료와 null 결과, `forEach`의 스레드 선택.
- [OpenJDK 25 ReferencePipeline.flatMap](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/stream/ReferencePipeline.java#L273-L316) — 매퍼가 반환한 내부 스트림을 닫는 범위와 단락 실행 경로.
- [Java SE 25 BaseStream.onClose](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/BaseStream.html#onClose(java.lang.Runnable)) — 종료 핸들러의 실행 순서와 예외 처리.

### 누적과 결합, 키가 겹칠 때의 처리

- [Collector API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collector.html) · [Stream.collect 계약](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html#collect(java.util.stream.Collector)) — Java SE 25 수집 함수·특성·결합과 동시 수집의 조건.
- [Java SE 25 DoubleStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/DoubleStream.html) — `reduce`의 결합 법칙과 `sum`의 덧셈 순서·정확도.
- [Collectors API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html) — Java SE 25 수집 결과·중복 키·null과 toUnmodifiableList·toMap·groupingBy 계약.
- [OpenJDK jdk-25+36 Collectors.uniqKeysMapAccumulator](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/stream/Collectors.java#L174-L186) · [groupingBy](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/stream/Collectors.java#L1105-L1116) · [병합 함수를 받는 toMap](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/stream/Collectors.java#L1634-L1649) — 값과 분류 키의 `null` 검사, 병합 함수를 `Map.merge()`에 넘기는 경로.
- [Java SE 25 Map.merge](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#merge(K,V,java.util.function.BiFunction)) — 병합 결과가 null일 때 매핑 제거.

### 병렬 작업의 분할과 Gatherer

- [Java SE 25 ForkJoinPool](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html) — 공용 풀의 목표 병렬성과 시작된 워커 수의 구분.
- [OpenJDK jdk-25-ga AbstractTask.getLeafTarget](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/stream/AbstractTask.java#L160-L168) · [compute](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/stream/AbstractTask.java#L301-L329) — 워커 소속 풀의 병렬성을 반영한 분할과 하위 작업 제출.
- [Java SE 25 ForkJoinTask.fork](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinTask.html#fork()) — 현재 작업의 풀 또는 공용 풀에서의 하위 작업 실행.
- [Gatherer API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html) — Java SE 25 커스텀 중간 연산, Since 24.
- [Java SE 25 Gatherers](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherers.html)와 [Java SE 27 mapConcurrent](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/Gatherers.html#mapConcurrent(int,java.util.function.Function)) — 고정·이동 창의 묶음 경계와 동시 변환의 상한·출력 순서.

### 정렬한 값의 중복 제거

- [Java SE 25 Stream.distinct](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html#distinct()) — `equals()` 기준과 순서가 있는 스트림의 중복 제거 계약.
- [OpenJDK 25 DistinctOps](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/stream/DistinctOps.java#L119-L154) · [OpenJDK 27 DistinctOps](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/stream/DistinctOps.java#L119-L154) — 자연 순서로 정렬된 순차 처리 경로의 `lastSeen` 비교.
- [OpenJDK JDK-8223933 수정 제안 #32670](https://github.com/openjdk/jdk/pull/32670) — 순차 정렬 스트림의 중복 제거 문제와 철회된 제안.
