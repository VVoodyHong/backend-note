---
category: "Java/컬렉션과 스트림"
tags: ["java", "concurrenthashmap", "concurrency", "멀티스레드", "jcf"]
updated: 2026-12-20
---

# ConcurrentHashMap

## 핵심 정의
두 요청이 같은 주문의 결제 시도 횟수를 하나씩 올린다고 하자. `ConcurrentHashMap`에서는 키별 갱신을 하나의 메서드로 묶을 수 있다. 안전한 메서드를 두 번 호출한다고 그 사이까지 보호되지는 않는다.

초깃값이 0이고 두 요청이 모두 끝난 뒤 같은 키를 조회한다.

| 각 요청이 한 일 | 마지막 값 |
|---|---|
| 둘 다 0을 읽고 각각 `put`으로 1을 씀 | 1 |
| 각자 `merge(id, 1, Integer::sum)` 호출 | 2 |

`null` 키와 값은 허용하지 않으므로 `get(id)`가 `null`이면 [[#Q. `get(k)`는 `null`인데 곧바로 `containsKey(k)`가 참일 수 있는가?|그 조회에서 매핑을 찾지 못했다는 뜻]]이다.

## 동작 원리 / 구조

### Java 8 이후: CAS + synchronized(bin 단위)
`Collections.synchronizedMap`은 한 맵에 공통 락을 쓴다. OpenJDK의 `ConcurrentHashMap`은 Java 8부터 `Node<K,V>[]` 테이블을 쓴다. 슬롯 교체와 버킷(bin)별 잠금을 조합해 서로 다른 버킷은 동시에 갱신할 수 있다.

CAS(Compare-And-Set)는 현재 값이 예상과 같을 때만 새 값으로 교체하는 원자적 연산이다. 빈 슬롯에 노드를 넣을 때 기대하는 값은 `null`이다. 초기화가 끝난 OpenJDK 25 테이블의 일반 `put()` 경로를 따라가 보자.

| 대상 버킷의 상태 | `put()`의 다음 동작 |
|---|---|
| 빈 슬롯 | CAS로 삽입한다. 실패하면 슬롯을 다시 읽는다. |
| `ForwardingNode` | 이전을 돕고 새 테이블에서 다시 찾는다. |
| 리스트·트리 | 첫 노드의 모니터를 얻는다. 노드가 바뀌었으면 다시 읽고, 그대로면 삽입·갱신한다. |

빈 슬롯을 교체할 때는 `Unsafe.compareAndSetReference`를 쓴다. 테이블 확장 중에는 이전을 끝낸 버킷에 `ForwardingNode`를 남긴다. 이 표시를 본 다른 갱신 스레드도 아직 남은 버킷을 새 테이블로 옮기는 작업을 분담할 수 있다.

### 읽기 연산
Java SE 25의 `get()`은 일반적으로 갱신과 동시에 진행할 수 있다. 어떤 키의 갱신 결과를 조회해 `null`이 아닌 값을 받으면, 해당 갱신과 조회 사이에 happens-before 관계가 성립한다. `null`을 받은 조회에 같은 보장을 적용할 수는 없다.

OpenJDK 25는 테이블 슬롯의 원자적 접근과 노드의 `volatile` 필드 등을 활용한다. 맵 전체를 한 번에 공개하는 것은 아니어서 `putAll()`이나 `clear()`와 조회가 겹치면 일부 항목에만 변경이 반영된 상태도 보인다.

앞의 결제 횟수에서 `compute()` 콜백이 `1`을 반환하기 직전에 멈춘 상태로 다른 스레드가 같은 키의 `get(id)`를 호출해 보자. 두 호출 순서를 래치로 고정하면 다음 값을 읽는다.

| 계산 시작 전 매핑 | 콜백이 멈춘 동안 조회 | 계산을 마친 뒤 조회 |
|---|---:|---:|
| 횟수 `0` | `0` | `1` |
| 주문 항목 없음 | `null` | `1` |

두 경우 모두 `get(id)`는 콜백이 끝나기 전에 그때까지 공개된 매핑을 읽고 완료됐다.

처음 비어 있는 맵에서 작성자 한 명이 A, B 순서로 두 키를 추가한다. 독자도 A, B 순서로 각각 한 번씩 조회한다. 두 조회 사이에 쓰기가 모두 끝나면 어떤 조합이 보일까?

```text
독자  get("A") → null
작성  put("A", 1)
작성  put("B", 2)
독자  get("B") → 2
```

독자는 A 없이 B만 있는 것처럼 읽었다. 하지만 실제 맵은 비어 있다가 A만 있는 상태를 거쳐 A와 B가 모두 있는 상태가 됐다. **두 조회를 합친 결과와 일치하는 시점이 한 번도 없다.** 함께 교체해야 하는 설정이라면 두 값을 하나의 불변 객체에 묶어 한 키로 교체하고 한 번에 읽을 수 있다.

### Java 7까지: 세그먼트 락(segment lock)
테이블을 작은 `HashMap`처럼 동작하는 여러 `Segment`로 나눴다. 세그먼트마다 락이 따로 있어 서로 다른 세그먼트에는 여러 스레드가 동시에 접근할 수 있었다. 기본 동시성 수준(concurrency level)은 16이었다.

## 실무 관점

- `size()`는 OpenJDK 25에서 기본 카운터 `baseCount`와 경합을 분산하는 `CounterCell`들의 값을 더한다. 맵 전체를 잠그지 않으므로 갱신 중에는 한 시점의 크기를 보장하지 않는다. 변경이 멈추면 정확한 크기를 반환하되 `int` 범위를 넘으면 `Integer.MAX_VALUE`를 반환한다.
- 한 키의 기존 값을 읽고 갱신해야 한다면 `computeIfAbsent()`·`compute()`·`merge()`처럼 용도에 맞는 원자적 연산을 쓴다. [[#Q. `compute()`가 실패하면 목록에 추가한 품목도 사라지는가?|품목 8을 추가한 뒤 실패한 사례]]처럼 매핑을 유지해도 값 객체의 변경은 남을 수 있다. 계산 함수 안에서는 같은 맵을 갱신하지 않는다. 중첩 갱신이 진행을 막거나 재귀 갱신이 감지돼 `IllegalStateException`이 날 수 있다.
- [[#Q. `size()`로 확인한 빈자리만큼 새 키를 넣어도 되는가?|두 요청이 마지막 빈자리 하나를 동시에 볼 수 있다면]] 검사부터 추가까지 함께 보호한다. `AtomicInteger`를 별도로 두어도 맵 변경과 카운터 변경 사이에 다른 스레드가 들어올 수 있다.
- 생성자의 `concurrencyLevel`은 초기 크기를 계산할 때 쓰는 힌트다. JBR 25와 Oracle JDK 27에서 `new ConcurrentHashMap<Integer, Integer>(16, 0.75f, 1)`에 키 1과 2를 넣었다. 마지막 인자가 1이어도 [[#Q. A의 `compute()`가 끝나지 않으면 B의 갱신도 기다리는가?|키 1의 계산을 멈춘 사이에 다른 버킷의 키 2를 갱신]]할 수 있었다.

### 항목의 교체·제거와 값 객체의 수명
키 `k`의 이전 작업 `A`가 늦게 완료됐고 현재 맵에는 새 작업 `B`가 들어 있다고 하자.

| A의 완료 콜백 | 현재 매핑의 결과 |
|---|---|
| `remove(k)` | B까지 제거 |
| `remove(k, A)` | `A`와 `B`가 `equals()`에서 다르면 B 유지 |

두 작업을 나타내는 값이 서로 동등하면 조건부 제거도 B를 지울 수 있다. 작업 세대별 Future처럼 서로 다른 세대를 동등하다고 보지 않는 값을 사용한다. 시간 초과로 A를 제거해도 [[CompletableFuture#Future의 타임아웃과 공급자 작업 종료|A를 계산하던 작업은 계속될 수 있다]].

빈 맵에서 `computeIfAbsent(key, k -> new LongAdder()).increment()`를 실행하다가 두 메서드 사이에 다른 스레드가 같은 키를 지우면 어떻게 될까?

```text
A  computeIfAbsent → 카운터 C
B  remove(key) → 매핑 제거
A  C.increment()
   C.sum() → 1
   맵의 get(key) → null
```

키를 지워도 A는 카운터의 참조를 갖고 있다. 증가에는 성공해도 맵을 통한 집계에는 반영되지 않는다. 키를 지우지 않는 빈도 집계에는 이 방식을 쓸 수 있다. 제거·교체와 증가의 순서까지 중요하면 이 작업들을 키별로 직렬화하거나 집계 기간별로 카운터를 구분한다.

## 심화 Q&A

### Q. 여러 스레드가 접근할 때도 `HashMap`과 속도만 비교해도 되는가?
여러 스레드가 갱신한다면 [[컬렉션 동기화#Q. ConcurrentHashMap과 동기화한 HashMap은 어떻게 고르는가?|키별 갱신과 여러 키를 묶은 이동]] 중 필요한 동작을 보장하는 구현끼리 속도를 비교한다. 한 스레드만 쓰는 맵은 `HashMap`으로 충분할 수 있다. 이때 `ConcurrentHashMap`의 CAS·volatile 접근 비용은 남을 수 있다.

### Q. `size()`로 확인한 빈자리만큼 새 키를 넣어도 되는가?
`size()`는 자리를 예약하지 않는다. [[해시 테이블#Q. `ConcurrentHashMap`으로 바꾸면 100개 제한도 지켜질까?|마지막 한 자리를 두 스레드가 동시에 확인하면]] 서로 다른 키가 둘 다 들어갈 수 있다.

동시에 삽입·삭제하는 중에는 `baseCount`와 `CounterCell[]`의 분산된 값을 합치는 동안에도 개수가 바뀔 수 있다. 전체 개수에 상한을 두려면 확인과 삽입을 함께 제어한다.

### Q. 리사이징 중에 다른 스레드가 `get()`을 호출하면 어떻게 되는가?
OpenJDK 25에서 `get()`은 아직 옮기지 않은 버킷을 기존 테이블에서 찾는다. 옮긴 버킷의 `ForwardingNode`를 만나면 새 테이블에서 검색을 이어간다.

일반적으로 `get()`은 갱신이 끝날 때까지 기다리지 않는다. 트리 버킷에서 쓰기 경합이 있으면 리스트 경로로도 탐색한다. 같은 키에 대한 갱신과 조회가 겹치면 어느 값을 읽었는지 구분해야 하며, 전체 맵의 한 시점을 보장하지는 않는다.

### Q. A의 `compute()`가 끝나지 않으면 B의 갱신도 기다리는가?
A와 B가 같은 버킷에 있으면 B의 갱신도 A의 `compute()` 콜백이 끝날 때까지 기다릴 수 있다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 키 A·B·C를 미리 넣었다. A와 B의 해시는 1, C의 해시는 2다. 리사이즈나 트리화가 없는 상태에서 A의 `compute()` 콜백을 래치로 멈춰 놓았다.

| 다른 스레드의 호출 | A의 콜백이 대기하는 동안 |
|---|---|
| `put(B, 11)` · 같은 버킷 | `BLOCKED`. B는 기존 값 10 유지 |
| `put(C, 21)` · 다른 버킷 | 정상 반환. C는 21로 바뀜 |

B를 갱신하려는 스레드는 A의 계산 스레드가 가진 버킷 노드의 모니터를 기다렸다. 래치를 열면 B도 11로 바뀌었다. 오래 걸리는 계산을 콜백 밖으로 옮기면 계산 중복 가능성도 생기므로 `putIfAbsent`나 조건부 `replace` 등으로 결과 적용을 검증한다. 필요하면 진행 중인 작업을 나타내는 Future를 값으로 저장해 공유할 수 있다.

### Q. ConcurrentHashMap과 동기화 래퍼의 반복자는 어떻게 다른가?
`ConcurrentHashMap`의 반복자는 순회 중 변경을 허용하고 `ConcurrentModificationException`을 던지지 않는다. 도중에 추가한 항목이 보일 수도 있다. 이런 약한 일관성(weak consistency)으로는 특정 시점의 전체 맵을 복원할 수 없다.

`Collections.synchronizedMap()`으로 감싼 `HashMap`에서는 호출자가 [[컬렉션 동기화#맵의 키와 값을 순회할 때|키 집합만 순회할 때도 맵 래퍼를 잠가야 한다]]. 잠금 없이 구조를 바꿔도 예외를 항상 받는 것은 아니다.

### Q. `get(k)`는 `null`인데 곧바로 `containsKey(k)`가 참일 수 있는가?
두 호출 사이에 다른 스레드가 `put(k, v)`로 추가하면 `containsKey(k)`는 `true`가 될 수 있다. `ConcurrentHashMap`은 `null` 값을 허용하지 않아 `get(k)`의 `null`은 그때 매핑이 없었다는 뜻이다. 존재 여부와 갱신을 묶으려면 `putIfAbsent()`처럼 원자적인 연산을 쓴다.

### Q. `computeIfAbsent()`는 키마다 한 번만 실행되는가?
Java SE 25의 `ConcurrentHashMap`은 키가 없을 때 **한 호출 안에서** 매핑 함수를 한 번 실행한다. 매핑이 생기지 않았다면 다음 호출에서도 다시 실행할 수 있다.

각 행은 빈 맵에서 시작해 같은 키 `A`로 두 번 호출한 결과다. 중간에 키를 지우지 않고, 예외가 나면 호출자가 받아 두 번째 호출을 계속한다.

| 매핑 함수의 동작 | 함수 실행 횟수 | 두 번째 호출 뒤 `A` |
|---|---:|---|
| `42` 반환 | 1 | `42` 저장 |
| `null` 반환 | 2 | 매핑 없음 |
| 예외 발생 | 2 | 매핑 없음 |

첫 호출이 값을 저장하지 못하거나 이후 매핑이 제거되면 같은 키의 함수가 다시 실행될 수 있다. 결제·발송 같은 외부 작업의 중복 방지는 외부 작업의 계약에서 처리한다.

서버 두 대가 각자 로컬 맵을 갖고 있으면 같은 키에 대해 두 맵의 함수가 각각 실행될 수 있다. 조회 한 번을 같은 키의 대기자끼리 공유하려면 [[캐시 스탬피드#같은 키의 적재 요청 병합(singleflight)|적재 중인 결과를 누가 공유하는지]]부터 정한다.

### Q. `compute()`가 실패하면 목록에 추가한 품목도 사라지는가?
콜백이 예외를 던지면 키가 가리키던 객체는 그대로다. 콜백이 그 객체를 이미 수정했다면 수정된 내용도 남는다.

같은 주문의 품목 ID 목록 `[7]`에서 품목 8을 추가했다. 매번 새 맵과 같은 목록으로 시작해 `compute()` 콜백이 바꾸는 객체와 종료 방식만 바꿨다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 결과는 같았다.

| 콜백에서 한 일 | 직후 `get()` | 원래 참조와 같은가 |
|---|---|---|
| 원래 목록에 8을 추가하고 예외 | `[7, 8]` | 같다 |
| 복사본에 8을 추가하고 예외 | `[7]` | 같다 |
| 복사본에 8을 추가해 `List.copyOf()`로 반환 | `[7, 8]` | 다르다 |

값 내부를 수정하지 않고 새 불변 값을 반환하면 성공한 계산에서만 새 목록이 공개된다. 가변 값을 계속 공유한다면 그 값 자체의 동기화도 필요하다. 여러 키에 걸친 불변식은 별도 조정이 필요하다.

## 관련 개념
- [HashMap 내부 구조](HashMap%20내부%20구조.md)
- [Java Memory Model과 happens-before](../동시성과%20멀티스레딩/Java%20Memory%20Model과%20happens-before.md)
- [컬렉션 동기화](컬렉션%20동기화.md)
- [Stream API](Stream%20API.md)

## 참고 자료

- [Java SE 25 ConcurrentHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) — 키별 조회의 happens-before, 집계 조회 범위, `compute()` 예외 뒤 매핑 유지, 조건부 제거, LongAdder 빈도 맵.
- [OpenJDK 25 세 인자를 받는 생성자](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L897-L914) — `concurrencyLevel`과 초기 테이블 크기의 관계.
- [OpenJDK 25 슬롯 접근](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L770-L781) · [putVal](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L1022-L1066) · [compute](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L1913-L1964) — 빈 버킷에 넣는 CAS, 계산 중의 예약 노드와 기존 버킷의 잠금 범위.
- [OpenJDK 25 Node](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L636-L645) · [ForwardingNode.find](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L2247-L2278) · [TreeBin.find](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L2904-L2929) — 노드 필드의 가시성, 이동한 버킷과 트리에서 값을 찾는 경로.
- [OpenJDK 25 sumCount](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L2586-L2595) — 기본 카운터와 각 `CounterCell`의 값을 합산하는 과정.
- [OpenJDK 7u80 Segment](https://github.com/openjdk/jdk7u/blob/jdk7u80-b15/jdk/src/share/classes/java/util/concurrent/ConcurrentHashMap.java#L344-L353) · [기본 동시성 수준](https://github.com/openjdk/jdk7u/blob/jdk7u80-b15/jdk/src/share/classes/java/util/concurrent/ConcurrentHashMap.java#L145-L148) — 세그먼트마다 둔 `ReentrantLock`과 기본 동시성 수준 16.
