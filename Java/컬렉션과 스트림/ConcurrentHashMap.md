---
category: "Java/컬렉션과 스트림"
tags: ["java", "concurrenthashmap", "concurrency", "멀티스레드", "jcf"]
updated: 2026-12-01
---

# ConcurrentHashMap

## 핵심 정의
두 요청이 같은 주문의 결제 시도 횟수를 하나씩 올린다고 하자. `ConcurrentHashMap`에서는 키별 갱신을 하나의 메서드로 묶을 수 있다. 안전한 메서드를 두 번 호출한다고 그 사이까지 보호되지는 않는다.

초깃값이 0이고 두 요청이 모두 끝난 뒤 같은 키를 조회한다.

| 각 요청이 한 일 | 마지막 값 |
|---|---|
| 둘 다 0을 읽고 각각 `put`으로 1을 씀 | 1 |
| 각자 `merge(id, 1, Integer::sum)` 호출 | 2 |

`null` 키와 값은 허용하지 않으므로 `get(id)`가 `null`이면 그 조회에서 매핑을 찾지 못했다는 뜻이다.

## 동작 원리 / 구조

### Java 8 이후: CAS + synchronized(bin 단위)
`Collections.synchronizedMap`으로 감싼 맵은 하나의 공통 락을 쓴다. OpenJDK의 `ConcurrentHashMap`은 서로 다른 버킷의 작업이 진행될 수 있도록 기존 값이 예상한 값일 때 교체하는 CAS와 버킷 단위 락을 조합한다. Java 8부터 세그먼트 구조가 사라지고 `HashMap`과 유사한 `Node<K,V>[] table` 구조를 사용한다. 동시성 제어 방식은 다음과 같다.

- 버킷(bin)이 비어 있을 때의 삽입은 CAS 연산(OpenJDK 25 소스는 `Unsafe.compareAndSetReference` 사용)으로 락 없이 처리한다.
- 버킷에 이미 노드가 있어 충돌이 발생하면 해당 버킷의 첫 번째 노드를 락 대상으로 `synchronized` 블록을 걸어 그 버킷 안에서 삽입이나 갱신을 조정한다.
- 리사이징 시에는 여러 스레드가 함께 참여해 테이블 이전(transfer) 작업을 분담하는 `helping resize` 메커니즘을 사용한다. 이전 중인 버킷에는 `ForwardingNode`라는 특수 노드를 두어 다른 스레드가 이를 보고 새 테이블을 찾아가도록 한다.
- `size()`는 맵 전체 락 없이 `CounterCell` 배열에 분산된 카운터를 합산하는 방식(`LongAdder`와 유사한 아이디어)으로 집계한다. 동시 갱신 중에는 일관된 스냅샷이 아니며, 갱신이 멈춘 상태에서는 정확한 크기를 반환한다(int 범위를 넘으면 Integer.MAX_VALUE).

OpenJDK 25의 일반 `put()`에서 이미 초기화된 테이블의 대상 버킷을 어떻게 처리하는지 보여 준다.

| 대상 버킷에서 읽은 것 | `put()`의 다음 동작 |
|---|---|
| 빈 슬롯 | CAS로 삽입한다. 다른 스레드가 먼저 넣어 실패하면 슬롯을 다시 읽는다. |
| 이전 표시 `ForwardingNode` | 테이블 이전을 도운 뒤 새 테이블에서 다시 찾는다. |
| 기존 리스트 또는 트리 | 처음 읽은 노드의 모니터를 잡는다. 그 노드가 여전히 첫 노드이면 삽입·갱신하고, 바뀌었으면 슬롯을 다시 읽는다. |

### 읽기 연산
Java SE 25의 `get()`은 일반적으로 갱신과 동시에 진행할 수 있다. 한 키의 삽입·갱신은 해당 매핑 값을 `null`이 아닌 결과로 반환한 조회에 happens-before한다. `null`을 반환한 조회에 이 키별 공개 보장을 적용할 수는 없다. OpenJDK 25는 테이블 슬롯의 원자적 접근과 `volatile` 노드 필드 등을 사용해 이를 구현한다. 반복자는 약한 일관성(weak consistency)을 가지며, `putAll()`이나 `clear()`와 조회가 겹치면 일부 항목에만 갱신이 반영된 상태를 볼 수 있다.

작성자 하나가 처음 비어 있는 맵에 `put("A", 1)`을 하고 그다음 `put("B", 2)`를 한다고 하자. 그 사이에 독자는 `get("A") == 1`과 `get("B") == null`을 볼 수 있다. 두 번의 `put`은 각각 안전해도 두 키를 한 버전으로 함께 게시하지는 않는다. 함께 교체해야 하는 구성값이라면 불변 객체 하나에 묶어 하나의 키로 교체하는 방법이 있다.

### Java 7까지: 세그먼트 락(segment lock)
전체 테이블을 여러 `Segment`(내부적으로 작은 `HashMap`처럼 동작)로 나누고, 각 세그먼트마다 별도의 락을 두어 동시에 여러 스레드가 서로 다른 세그먼트에 접근할 수 있게 했다. 기본 동시성 수준(concurrency level)은 16이었다.

## 실무 관점

- `null`을 허용하지 않는 이유는 동시성 환경에서 `get(key) == null`이 "키가 없다"인지 "값이 null이다"인지 구분할 수 없어 경쟁 조건(race condition)을 유발하기 때문이다. `containsKey()`로 재확인하는 것 자체가 원자적이지 않아 신뢰할 수 없다.
- `computeIfAbsent()`, `compute()`, `merge()` 같은 원자적 연산을 적극 활용하면 별도 동기화 블록 없이 read-modify-write 패턴을 안전하게 구현할 수 있다. 단, 이 콜백 안에서는 같은 맵을 수정하지 않아야 한다. 중첩 갱신을 호출하면 교착 상태(deadlock)나 `IllegalStateException`(재귀적 갱신 감지)이 발생할 수 있어 주의해야 한다.
- 갱신 중의 `size()`로는 다른 연산까지 묶인 스냅샷을 얻을 수 없으므로, 정확한 개수에 의존하는 조건과 갱신은 하나의 원자적 설계로 묶어야 한다. 별도 AtomicInteger를 추가해도 맵 변경과 카운터 변경이 분리되면 둘 사이의 일관성이 자동으로 보장되지 않는다.
- 복합 연산(예: "값이 없으면 넣고, 있으면 갱신"을 `get` 후 `put`으로 따로 처리)은 원자성이 깨진다. 반드시 `putIfAbsent()`, `compute()` 계열의 원자적 API를 사용해야 한다.
- Java 8 전환기에 세그먼트 개수를 지정하던 `concurrencyLevel` 생성자 인자는 이제 참고값 정도로만 쓰이며 실제 동시성 수준을 좌우하지 않는다. 튜닝 포인트로 오해하지 않아야 한다.

### 항목의 교체·제거와 값 객체의 수명
키 `k`의 이전 작업 `A`가 늦게 완료됐고 현재 맵에는 새 작업 `B`가 들어 있다고 하자.

| A의 완료 콜백 | 현재 매핑의 결과 |
|---|---|
| `remove(k)` | B까지 제거 |
| `remove(k, A)` | `A`와 `B`가 `equals()`에서 다르면 B 유지 |

두 작업을 나타내는 값이 서로 동등하면 조건부 제거도 B를 지울 수 있다. 작업 세대별 Future처럼 서로 다른 세대를 동등하다고 보지 않는 값을 사용한다. 외부 작업의 종료는 [[CompletableFuture]]에서 다루는 별도 경계다.

`computeIfAbsent(key, k -> new LongAdder()).increment()`도 매핑 획득과 increment 사이의 제거를 막지는 않는다. 다른 작업이 키를 제거하면 이미 받은 LongAdder에 증가분이 쌓여 맵을 통한 집계에서 빠질 수 있다. 키를 제거하지 않는 빈도 집계와, 주기적으로 삭제·교체하는 정확한 회계 카운터를 같은 설계로 취급하지 않는다. 제거까지 포함하는 키별 작업 순서를 직렬화하거나 세대 교체 정책을 정한다.

## 심화 Q&A

### Q. `ConcurrentHashMap`이 `HashMap`보다 항상 빠른가?
아니다. 단일 스레드 환경이거나 동기화가 전혀 필요 없는 경우에는 CAS/volatile 오버헤드 때문에 순수 `HashMap`보다 느릴 수 있다. `ConcurrentHashMap`의 이점은 다중 스레드 경쟁(contention) 상황에서 드러난다.

### Q. `size()`가 정확하지 않을 수 있다는 것은 무슨 의미인가?
`size()` 호출 시점과 실제 반환 시점 사이에 다른 스레드가 계속 삽입/삭제를 하고 있다면, 반환값은 그 순간의 정확한 스냅샷이 아니라 근사치가 될 수 있다. 내부적으로 `baseCount`와 `CounterCell[]`에 분산된 값을 합산하는 방식이라 합산 도중에도 값이 바뀔 수 있기 때문이다. 정합성이 중요한 카운팅에는 부적합하다.

### Q. 리사이징 중에 다른 스레드가 `get()`을 호출하면 어떻게 되는가?
문제없이 동작한다. 리사이징 중에는 아직 옮겨지지 않은 버킷은 기존 테이블에서, 이미 옮겨진 버킷은 `ForwardingNode`를 통해 새 테이블에서 값을 찾도록 설계되어 있다. `get()`은 일반적으로 업데이트에 블로킹되지 않는다. 트리 버킷에 쓰기 경합이 있으면 락을 기다리는 대신 리스트 경로를 탐색할 수도 있다. 전체 맵의 스냅샷은 아니며 같은 키의 동시 갱신과 read가 겹칠 때 관찰 시점을 구분해야 한다.

### Q. `compute()` 콜백 안에서 오래 걸리는 작업(예: 외부 API 호출)을 하면 왜 위험한가?
`compute()`는 해당 버킷을 잠근 상태에서 콜백을 실행한다. 콜백이 오래 걸리면 같은 버킷의 일부 갱신 연산을 수행하려는 다른 스레드가 블로킹되어 사실상 병목 지점이 된다. 무거운 계산을 밖으로 옮길 수 있지만 중복 실행과 경쟁 갱신이 생길 수 있다. `putIfAbsent`, 조건부 replace 등으로 결과 적용을 검증하고, 필요하면 Future를 값으로 저장해 진행 중 작업을 공유한다.

### Q. ConcurrentHashMap과 동기화 래퍼의 반복자는 어떻게 다른가?
`HashMap`을 `Collections.synchronizedMap`으로 감싸면 순회할 때 원본 래퍼를 잠근 채 반복자를 끝까지 사용한다. 다른 스레드가 구조를 바꾸면 감싸진 `HashMap`의 반복자는 `ConcurrentModificationException`을 던질 수 있지만 감지가 보장되지는 않는다. `ConcurrentHashMap`의 반복자는 동시 변경을 허용해 이 예외를 던지지 않는다. 순회 중 추가된 항목이 보일 수도 있어 전체 맵의 한 시점 스냅샷은 얻을 수 없다.

### Q. 왜 `null` 값을 허용하지 않는가? `Map` 인터페이스 규약 위반 아닌가?
`Map` 계약은 구현체가 `null`을 거부할 수 있도록 허용한다. `ConcurrentHashMap`에서 `get(k)`가 `null`이면 그 읽기에서 매핑을 찾지 못했다는 뜻이다. 다른 스레드가 곧바로 `put(k, v)`를 할 수 있으므로 바로 뒤의 `containsKey(k)`는 `true`일 수도 있다. 존재 여부 판단과 갱신을 묶을 때는 `putIfAbsent` 같은 원자적 연산을 쓴다.

### Q. computeIfAbsent는 키마다 외부 API를 한 번만 호출하도록 보장하는가?
A. Java SE 25의 보장은 해당 메서드 호출의 원자성이다. 키가 없으면 그 호출의 함수가 한 번 실행되지만, 함수가 null을 반환하거나 예외를 던져 매핑이 생기지 않거나 이후 키를 지우면 다음 호출에서 다시 실행될 수 있다. 외부 부수 효과의 exactly-once 보장이 아니므로 결제·발송 같은 작업의 중복 방지를 이 메서드에 맡기지 않는다.

서버 두 대가 각자 로컬 맵을 갖고 있으면 같은 키에 대해 두 맵의 함수가 각각 실행될 수 있다. 조회 한 번을 같은 키의 대기자끼리 공유하려면 [[캐시 스탬피드#같은 키의 적재 요청 병합(singleflight)|적재 중인 결과를 누가 공유하는지]]부터 정한다.

### Q. compute에서 가변 값을 수정하다 예외가 나면 값도 롤백되는가?
A. `compute()`의 콜백이 기존 값 객체를 변경한 뒤 예외를 던지면, 매핑은 기존 객체를 계속 가리키고 객체 내부의 변경은 남는다. `map.compute(k, (key, old) -> { old.add(x); throw error; })`는 DB 트랜잭션이 아니다. 가변 값의 독립 동기화가 필요하고, 갱신 전후 상태를 통째로 교체하려면 불변 값으로 새 결과를 만든다. 여러 키에 걸친 불변식도 개별 compute만으로 원자화되지 않는다.

## 관련 개념
- [HashMap 내부 구조](HashMap%20내부%20구조.md)
- [Java Memory Model과 happens-before](../동시성과%20멀티스레딩/Java%20Memory%20Model과%20happens-before.md)
- [컬렉션 동기화](컬렉션%20동기화.md)
- [Stream API](Stream%20API.md)

## 참고 자료

- [Java SE 25 ConcurrentHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) — 키별 조회의 happens-before, 집계 조회 범위, 원자적 콜백·조건부 제거, LongAdder 빈도 맵.
- [OpenJDK 25 ConcurrentHashMap 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java) — 테이블 슬롯의 원자적 접근, 노드의 volatile 필드, CAS·helpTransfer·TreeBin 읽기 경로·count 집계.
