---
category: "Java/컬렉션과 스트림"
tags: ["java", "stream-api", "functional-programming", "jcf", "병렬-처리"]
updated: 2026-12-01
---

# Stream API

## 핵심 정의
`Stream API`는 컬렉션이나 배열 등의 원소를 어떤 순서로 걸러 내고 변환해 결과를 만들지 표현하는 API로, Java 8에서 도입됐다. 예를 들어 `filter()`와 `map()`은 처리 단계만 쌓고, `findFirst()` 같은 최종 연산이 호출돼야 결과에 필요한 계산이 실행된다.

## 동작 원리 / 구조

### 파이프라인 구성
입력 `[1, 2, 4]`에서 첫 짝수를 찾아 10배 값을 돌려주는 순차 파이프라인이다.

```java
var result = List.of(1, 2, 4).stream()
        .filter(n -> n % 2 == 0)
        .map(n -> n * 10)
        .findFirst();
```

`stream()`이 소스를 열고, `filter`와 `map`은 처리 단계를 연결한다. 최종 연산 `findFirst()`가 결과를 요청하면 다음 순서로 진행된다.

| 원소 | 적용한 연산 | 다음 동작 |
|---:|---|---|
| 1 | `filter`에서 홀수라 제외 | 2로 진행 |
| 2 | `filter`를 지나 `map`에서 20으로 변환 | 20을 선택하고 종료 |
| 4 | 연산에 도달하지 않음 | 읽지 않음 |

반환값은 `Optional.of(20)`이다. 순차 `filter().map().findFirst()`는 원소 하나씩 조건을 확인하고 변환한다. 결과가 확정되면 뒤 원소의 처리를 멈출 수 있다(short-circuiting). 병렬 실행에서는 다른 분할의 콜백이 이미 진행 중일 수 있다.

처리 단계를 연결하는 것과 실제로 원소를 읽는 시점도 다르다. `Stream.of(1, 2, 3)`으로 만든 `source`에서 홀수를 고르는 `odd = source.filter(n -> n % 2 != 0)`를 연결했다고 하자. OpenJDK 25·27에서 `source.count()`는 원소를 읽기 전이어도 `IllegalStateException`을 던지며, `odd.toList()`는 `[1, 3]`을 반환한다. 입력 하나로 결과를 두 개 만들려면 각각 새 스트림을 연다. 모든 재사용이 예외로 감지된다는 보장은 없다.

중간 연산은 하나도 없어도 되고, 일부는 기존 스트림을 그대로 반환할 수 있다. `sorted` 같은 상태 유지 연산은 원소를 버퍼링할 수 있다. 크기를 아는 소스의 `count()`에서 결과에 영향 없는 중간 연산이 생략되면 `peek`의 콜백도 실행되지 않을 수 있다.

`findFirst()`와 `findAny()`는 원소가 없으면 빈 `Optional`을 반환한다. 선택한 원소가 `null`이면 `NullPointerException`을 던진다.

### Collector와 reduce
`collect(Collectors.toList())`, `Collectors.groupingBy()`, `Collectors.joining()` 등은 가변 리듀스(mutable reduction) 연산으로, 내부적으로 공급자(supplier), 누산자(accumulator), 결합자(combiner), 최종 변환 함수(finisher)와 특성(characteristics)으로 구성된 `Collector` 인터페이스를 구현한다. `reduce()`는 항등원과 결합 법칙 등의 계약에 따라 요소를 하나의 결과로 접는다. 타입 자체가 불변이어야 한다는 제약은 없지만, 공유된 가변 초기값을 누적 버퍼로 수정하면 병렬 리듀스 계약을 깨기 쉽다. 공유 초기값을 동기화한 리스트로 바꿔도 분할 결과가 같은 객체에 누적되는 문제는 남는다. 가변 컨테이너는 분할마다 supplier로 생성하는 `collect`를 사용한다.

두 하위 작업이 각각 `[1, 2]`, `[3, 4]`를 더한 뒤 합친다고 하자. `reduce(0, Integer::sum)`이면 3과 7을 더해 10이 된다. 1을 항등원 자리에 잘못 두면 각 분할이 1부터 시작해 4와 8을 합쳐 12가 된다. 같은 잘못된 식을 순차로 실행한 결과는 11이다. 병렬 분할 개수는 고정되지 않으므로 덧셈의 항등원 0을 써야 실행 방식에 관계없이 같은 합을 얻는다.

| 목록을 얻는 방법 | 호출자가 기대할 수 있는 결과 |
|---|---|
| `stream.toList()` (Java 16+) | 구조를 수정할 수 없는 리스트. 원소는 같은 참조일 수 있음 |
| `Collectors.toList()` | 결과의 구체 타입·가변성은 계약에 없음 |
| `toCollection` 수집기 | 호출자가 지정한 컬렉션을 새로 만듦 |

수집기는 `stream.collect(...)`에 넘긴다. 수정 가능한 `ArrayList`가 필요하면 `Collectors.toCollection`의 인자로 `ArrayList::new`를 지정한다.

### 병렬 스트림
병렬 스트림은 `Spliterator`로 데이터를 분할해 처리하고 결과를 결합한다. OpenJDK 25는 호출 스레드가 ForkJoin 워커라면 그 워커의 풀에서 하위 작업을 실행하고, 그 밖에서는 공용 `ForkJoinPool`을 사용한다. Stream API가 실행기를 지정하는 계약은 제공하지 않으므로, 다른 JDK나 배포판에서 특정 풀을 전제하는 코드는 실제 실행 환경에서 확인한다. [[Fork-Join 프레임워크]] 참고. 데이터 소스가 잘 분할 가능(splittable)하고, 요소 수가 충분히 많고, 연산이 무상태(stateless)이며 CPU 바운드일 때 이득을 얻기 쉽다. 실제 손익은 연산 비용과 분할·병합·스케줄링 비용을 측정해 판단한다.

### Stream Gatherers (Java 24+)
JEP 485로 Java 24에서 정식 도입되어 Java 25에도 포함된 기능으로, `Gatherer` 인터페이스를 통해 기존에 제공된 중간 연산의 조합만으로 표현하기 어려웠던 1:다, 다:1, 다:다 변환이나 상태를 유지하는 커스텀 중간 연산(예: 슬라이딩 윈도우, 고정 크기 배치 묶기)을 직접 정의할 수 있다. `stream.gather(Gatherers.windowFixed(3))` 같은 형태로 사용한다.

## 실무 관점
- 단순 반복문으로 처리해도 되는 짧은 로직을 억지로 스트림 체인으로 바꾸면 가독성이 오히려 떨어지고 디버깅이 어려워진다. 복잡한 필터링/변환/집계가 섞인 로직에서 선언적 표현의 이점이 크다.
- `parallelStream()`은 만능 성능 향상 도구가 아니다. 요소당 연산량에 비해 분할 비용이 크거나, I/O 바운드 작업(DB 호출, 외부 API 호출)이 섞여 있거나, 공용 `ForkJoinPool`을 다른 비동기 작업(`CompletableFuture` 등)과 공유하는 상황에서는 오히려 성능이 저하되거나 스레드 풀 고갈로 서비스 전체에 영향을 줄 수 있다.
- 스트림 파이프라인 내부의 람다 밖으로 해당 함수형 인터페이스가 선언하지 않은 체크 예외(checked exception)를 던지면 컴파일 오류가 나므로, 람다 안에서 처리하거나 언체크 예외로 감싸는 패턴이 필요하다.
- `Collectors.groupingBy()`와 `Collectors.toMap()`은 키 충돌이나 `null` 처리에서 실무 장애를 일으키는 대표적인 지점이다. `toMap()`은 중복 키가 있으면 기본적으로 `IllegalStateException`을 던진다. 중복이 허용되는 도메인에서만 병합 함수(merge function)를 정하고, 데이터 오류라면 이를 임의의 값 선택으로 숨기지 않는다.
- 무한 스트림(`Stream.iterate`, `Stream.generate`)은 전체 소비 연산에서 종료하지 않을 수 있다. findFirst·anyMatch 같은 단락 연산은 limit 없이도 끝날 수 있고, 반대로 limit이 있어도 앞선 sorted나 일치 원소 없는 filter 때문에 종료하지 않을 수 있다.
- 스트림 연산 중 부수 효과(side effect)를 주는 코드(`forEach` 안에서 외부 변수 변경 등)는 병렬 스트림에서 스레드 안전 문제를 유발할 수 있으므로 지양하고, 순수 함수 기반 파이프라인을 유지하는 것이 원칙이다.

### 평탄화한 내부 스트림과 수집 결과의 계약
Java 25 `flatMap`은 실제로 매핑해 소비한 내부 스트림을 닫는다. 다만 바깥의 I/O 스트림을 닫는 책임은 별개이고, 미리 만든 스트림들을 `Stream<Stream<T>>`에 담은 뒤 바깥만 닫아도 아직 방문하지 않은 내부 스트림까지 찾아 닫지는 않는다. 파일 스트림은 가능한 한 mapper가 호출될 때 열고, 바깥 파이프라인도 try-with-resources로 관리한다. 지연 실행 결과를 반환할 때의 자원 소유권은 [[try-with-resources]]를 따른다.

수집 결과가 `HashMap`이라고 해서 수집 과정의 null 정책도 HashMap.put과 같지는 않다. OpenJDK 25의 두 인자 `toMap`은 value mapper의 null을 거부하고, HashMap을 공급하는 네 인자 버전도 `Map.merge`의 non-null 입력값 계약을 따른다. `groupingBy` 역시 분류 함수가 null 키를 반환하면 실패한다. 반면 `toMap`의 충돌 병합 함수가 null을 반환하면 그 키의 매핑을 제거하며, 이후 같은 키가 다시 들어오면 새 매핑이 생길 수 있다. null을 “아무 변경 없음”으로 사용하지 말고 입력 정규화·제외·도메인 오류 중 정책을 먼저 정한다.

## 심화 Q&A

### Q. 스트림의 중간 연산이 왜 지연 평가되는가, 그리고 이것이 성능에 어떤 이점을 주는가?
`filter()`와 `map()`처럼 무상태인 단계는 원소 하나에 연이어 적용할 수 있다. 위 순차 예제는 `2`에서 첫 결과 `20`이 나와 `4`를 읽기 전에 끝난다. 반면 정렬되지 않은 `[3, 1, 2]`에서 `sorted().findFirst()`를 호출하면 더 작은 값이 뒤에 있는지 확인하려고 소스 전체를 살펴야 한다. 단락 연산의 효과는 앞 단계가 결과를 얼마나 빨리 넘길 수 있는지에 달려 있다.

### Q. `map()`과 `flatMap()`의 근본적인 차이는 무엇이며, 언제 `flatMap()`이 필요한가?
`map()`은 요소를 1:1로 변환해 `Stream<Stream<T>>`처럼 중첩 구조가 생길 수 있는 반면, `flatMap()`은 각 요소를 하나의 스트림으로 변환한 뒤 그 결과들을 평탄화(flatten)해 하나의 스트림으로 합친다. 예를 들어 `List<List<String>>`을 `List<String>`으로 펼치거나, 한 사용자 객체가 가진 여러 주문 목록을 전체 주문 스트림으로 합칠 때 `flatMap()`을 쓴다. 매핑 함수가 `null`을 돌려준 경우에는 빈 내부 스트림으로 처리한다. 전달하는 함수 자체는 `null`을 허용하지 않는다.

### Q. `reduce()`의 3-인자 버전(`identity, accumulator, combiner`)은 왜 필요한가?
순차 스트림에서는 `combiner`가 실제로 호출되지 않지만, 병렬 스트림에서는 데이터가 여러 부분으로 나뉘어 각 부분마다 독립적으로 `accumulator`가 적용된 뒤, 부분 결과들을 `combiner`로 합쳐야 하기 때문에 필요하다. `combiner`를 잘못 구현하면(예: 항등원과 결합 법칙을 만족하지 않는 연산) 병렬 실행 시 순차 실행과 다른 결과가 나올 수 있다.

### Q. 병렬 스트림에서 `ArrayList`처럼 분할이 쉬운 구조와 `LinkedList`처럼 분할이 어려운 구조는 성능 차이가 나는가?
그렇다. 병렬화 효율은 `Spliterator`의 분할 특성에 크게 좌우된다. 배열 기반 구조(`ArrayList`, 배열)는 인덱스 기준으로 균등 분할이 쉬워 병렬 처리 이점이 크지만, `LinkedList`는 순차 접근만 가능해 분할 비용이 크고 병렬화 이점이 거의 없거나 오히려 손해를 볼 수 있다.

### Q. 스트림 연산에서 상태를 가진(stateful) 람다를 쓰면 왜 위험한가?
`filter`나 `map`에 전달한 람다 내부에서 외부의 공유 변수를 수정하면, 순차 스트림에서는 우연히 문제없이 동작하는 것처럼 보여도 병렬 스트림으로 바꾸는 순간 경쟁 조건(race condition)이 발생해 결과가 실행할 때마다 달라질 수 있다. 스트림 연산은 부작용이 없는 순수 함수로 작성하는 것이 원칙이며, 상태가 필요하면 `Collectors`나 `reduce()` 같은 스트림 자체의 집계 메커니즘을 활용해야 한다.

### Q. Stream Gatherers는 기존 `Collector`와 어떻게 다른가?
`Collector`는 스트림을 최종적으로 하나의 결과로 모으는 최종 연산 도구인 반면, `Gatherer`는 중간 연산 자체를 커스텀할 수 있게 해준다. 기존에도 flatMap·mapMulti의 1:다 변환과 sorted·distinct 같은 상태 유지 연산은 있었다. 부족했던 것은 임의의 중간 연산을 재사용 가능한 표준 확장 객체로 정의하는 방법이었다. Gatherer는 이런 1:다, 다:다, 상태 유지 중간 연산을 표준 API 안에서 선언적으로 구성할 수 있게 한다.

### Q. 최종 연산을 끝내면 Files.lines의 파일도 자동으로 닫히는가?
A. `Files.lines(path)`의 파일을 닫으려면 `AutoCloseable`인 스트림을 `try-with-resources`로 관리한다. 최종 연산은 처리 결과를 만들며 스트림의 `close()`는 별도로 호출된다. 반대로 컬렉션에서 만든 일반 스트림에는 통상 닫아야 할 외부 자원이 없다. 단락 연산으로 일부만 읽었어도 자원 정리는 동일하다. 여러 `onClose` 핸들러는 스트림을 닫을 때 등록 순서로 모두 실행된다. 첫 실패가 전파되며 나머지 실패는 suppressed 예외로 붙는다. 같은 예외 인스턴스는 자기 자신에게 첨부하지 않는다.

### Q. toList 결과를 읽기 전용 설정으로 공유하면 깊은 불변성까지 확보되는가?
A. `Stream.toList()`는 리스트의 변경 연산을 막지만 내부 가변 객체를 복사하거나 불변으로 만들지 않는다. 또한 `Collectors.toUnmodifiableList()`는 null을 거부하지만 `Stream.toList()`는 null 요소를 담을 수 있어 단순 치환할 때 의미가 달라진다. 구조의 수정 가능성, null 정책, 원소의 변경 가능성을 각각 확인한다.

## 관련 개념
- [ArrayList와 LinkedList](ArrayList와%20LinkedList.md)
- [컬렉션 동기화](컬렉션%20동기화.md)
- [ConcurrentHashMap](ConcurrentHashMap.md)
- [Fork-Join 프레임워크](../동시성과%20멀티스레딩/Fork-Join%20프레임워크.md)

## 참고 자료

- [Java SE 25 BaseStream.onClose](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/BaseStream.html#onClose(java.lang.Runnable)) — 종료 핸들러의 실행 순서와 예외 처리.
- [Stream API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html) — Java SE 25 지연·단락과 연산 생략, `findFirst`·`findAny`의 null 처리, `toList`의 수정 제한, `flatMap`의 내부 스트림 종료와 null 결과.
- [OpenJDK jdk-25-ga AbstractTask](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/stream/AbstractTask.java) — 워커 소속 풀의 병렬성을 반영한 분할과 하위 작업 제출.
- [Java SE 25 ForkJoinTask.fork](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinTask.html#fork()) — 현재 작업의 풀 또는 공용 풀에서의 하위 작업 실행.
- [Collector API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collector.html) — Java SE 25 네 함수와 특성·결합 계약.
- [Collectors API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html) — Java SE 25 수집 결과·중복 키·null과 toUnmodifiableList·toMap·groupingBy 계약.
- [Gatherer API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html) — Java SE 25 커스텀 중간 연산, Since 24.
- [Stream 패키지 명세](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html) — Java SE 25 비간섭·상태·병렬 리듀스.
- [Java SE 25 Map.merge](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#merge(K,V,java.util.function.BiFunction)) — 병합 결과가 null일 때 매핑 제거.
- [OpenJDK jdk-25+36 Collectors](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/java.base/share/classes/java/util/stream/Collectors.java) — collector의 null 검사와 Map.merge 사용 경로.
