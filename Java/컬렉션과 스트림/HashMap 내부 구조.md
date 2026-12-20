---
category: "Java/컬렉션과 스트림"
tags: ["java", "hashmap", "자료구조", "해시테이블", "jcf"]
updated: 2026-12-20
---

# HashMap 내부 구조

## 핵심 정의
`orders.get(id)`가 주문 한 건을 찾는 과정은 두 단계다. 키의 해시로 배열 안의 버킷(bucket)을 고르고, 그 버킷에서 동등한 키인지 확인해 값을 꺼낸다. 서로 다른 주문 ID가 같은 버킷에 들어가도 값을 구분할 수 있다.

해시가 고르게 분산되고 키 비교가 상수 비용이면 조회는 평균 O(1)이다. 삽입할 때는 가끔 [[#리사이징|내부 배열을 확장]]하지만 연속 삽입 전체에 비용을 나누면 기대 상각 O(1)이다.

`HashMap`은 순서를 보장하지 않는다. `null` 키를 하나 허용하고, 값도 `null`일 수 있어 [[#computeIfAbsent는 실패와 부재를 자동 캐싱하지 않는다|키가 없을 때와 구분]]해야 한다. 여러 스레드가 같은 키를 갱신한다면 [[ConcurrentHashMap#핵심 정의|두 요청이 함께 횟수를 늘리는 경우]]를 본다.

## 동작 원리 / 구조

### 저장 구조
OpenJDK 25의 `HashMap`에서 테이블 용량을 16으로 두고 두 주문 키가 들어갈 자리를 계산해 보자. 두 키의 원래 해시는 마지막 네 비트가 `0001`로 같다.

```text
원래 해시    스프레딩 값   버킷
0x00000001   0x00000001    1
0x00010001   0x00010000    0
```

`HashMap`은 내부적으로 `Node<K,V>[] table` 배열을 가지며, 각 배열 인덱스가 하나의 버킷이다.

1. 키가 `null`이면 저장할 해시는 0이다. 그 밖에는 `key.hashCode()`를 얻는다.
2. 해시 스프레딩(hash spreading)으로 `hash`를 계산한다.
3. 버킷 위치는 `(table.length - 1) & hash`다.

OpenJDK 8에서 도입되어 OpenJDK 25에서도 사용하는 해시 스프레딩 함수다. 기본 JShell에 아래 메서드를 선언한다.

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

위 두 해시를 그대로 재현하려면 `Integer` 키를 쓴다. `Integer.hashCode()`는 저장한 정숫값을 그대로 돌려준다. 같은 JShell에서 용량 16의 마스크 `15`를 적용한다.

```java
System.out.println(15 & hash(0x00000001)); // 1
System.out.println(15 & hash(0x00010001)); // 0
```

두 번째 해시는 `0x00010001 ^ 1`로 하위 비트가 바뀐다. 높은 위치의 비트 차이도 작은 테이블의 버킷 선택에 반영된다.

### 충돌 처리

같은 버킷에 배정된 키는 처음에는 연결 리스트로 이어 둔다. 이 방식을 체이닝(separate chaining)이라고 한다. OpenJDK 8부터 조건을 충족한 버킷을 레드-블랙 트리로 바꾼다. 해시나 키 비교로 한쪽만 탐색할 수 있으면 버킷의 키 `k`개 중 O(log k)개를 비교한다. 해시도 같고 키 비교로 방향도 정할 수 없으면 양쪽을 확인해야 해 최악 O(k)다.

OpenJDK 25의 `put()`이 연결 리스트 버킷을 바꾸는 과정이다. `TREEIFY_THRESHOLD=8`과 `MIN_TREEIFY_CAPACITY=64`를 사용한다. 이번 삽입으로 전체 매핑 수가 로드 팩터에 따른 확장 기준을 넘지는 않는다고 하자. 첫 행에서만 동등한 키가 있고, 나머지 세 행은 모두 새 키를 넣는다.

| 삽입 전 | `put()` 처리 | 결과 |
|---|---|---|
| 동등한 키 있음 | 값 교체 | 매핑 수 유지 |
| 키 7개 | 새 키로 8번째 노드 추가 | 리스트 유지 |
| 키 8개, 용량 32 | 9번째 추가 후 트리화 요청 | 용량 64로 확장, 리스트 유지 |
| 키 8개, 용량 64 | 9번째 추가 후 트리화 요청 | 해당 버킷을 트리로 변환 |

마지막 행처럼 **처음부터 용량을 64로 지정한** `HashMap`에 키 9개를 넣으면 버킷이 트리가 된다. 이때도 `TreeMap`과 키를 구별하는 기준이 같을까? ID가 0~8인 키에 각 ID를 값으로 넣었다. `hashCode()`와 `compareTo()`는 항상 0을 반환하고 `equals()`만 ID를 비교하도록 했다. 두 맵에서 새로 만든 ID 4의 키를 조회했다.

| 저장한 곳 | 매핑 수 | 조회 결과 |
|---|---:|---:|
| 트리화된 `HashMap` 버킷 | 9 | 4 |
| 자연 순서의 `TreeMap` | 1 | 8 |

JBR 25와 Oracle JDK 27에서 `HashMap`은 ID를 구분했다. `TreeMap`은 비교 결과가 0인 키를 같은 키로 처리해 마지막에 쓴 값 8만 남겼다. [[자료구조 선택 기준#같은 키의 기준부터 확인하기|두 금액을 두 맵에서 조회하는 예]]에서도 같은 차이가 나타난다.

`compute` 등은 같은 구현에서도 트리화를 요청하는 시점이 다를 수 있다. 리사이징에서 트리 버킷이 나뉘면 각 그룹의 노드 수가 `UNTREEIFY_THRESHOLD=6` 이하일 때 리스트로 되돌린다. 일반 삭제는 트리 모양도 검사한다. 이 기준은 OpenJDK 구현에 속한다.

### 리사이징
OpenJDK 25의 기본 생성자는 첫 삽입까지 테이블 할당을 미룬다. 기본 용량(capacity) 16과 로드 팩터(load factor) 0.75를 곱하면 확장 기준은 12다. [[#충돌 처리|한 버킷의 충돌 때문에 먼저 확장]]하지 않았다면 일반 `put()`으로 13번째 새 키를 넣을 때 32칸으로 늘어난다.

주문 ID `1`, `17`, 이어서 `2`부터 `11`까지 `Integer` 키로 넣으면 12개다. `1`과 `17`은 하위 4비트가 같아 버킷 1에 함께 있다. 여기서 ID `12`를 추가하면 두 키가 갈라진다.

기존 버킷은 `hash & 15`, 새 버킷은 `hash & 31`이다. `HashMap`은 노드에 저장한 해시에서 마스크에 추가된 비트의 값(`hash & 16`)만 검사한다.

| 저장된 해시 | 기존 버킷 | 추가 비트 값 | 새 버킷 |
|---:|---:|---:|---:|
| 1 | 1 | 0 | 1 |
| 17 | 1 | 16 | 17 |

따라서 ID `1`은 그대로 남고 `17`은 16칸 이동한다. Java 8 이후 OpenJDK에서 용량을 두 배로 늘릴 때는 키의 `hashCode()`를 다시 호출하지 않고 각 버킷을 두 그룹으로 나눈다.

## 실무 관점
- 서로 다른 키 13개를 넣을 때는 [[컬렉션 초기 용량과 로드 팩터#Q. 13건에 `new HashMap<>(13)`을 쓰면 확장이 없는가?|생성자와 팩토리에 넘기는 13의 의미]]부터 구분한다. Java 19부터 `HashMap.newHashMap(13)`은 예상 매핑 수에 맞춰 크기를 잡는다. 해시 충돌 때문에 생기는 확장은 따로 본다.
- 커스텀 키의 `equals()`와 `hashCode()`는 같은 기준을 따르게 한다. 상속한 구현을 그대로 쓰거나 `hashCode()`만 바꿔도 이 계약을 지키면 된다. 값 기반 동등성과 참조 기반 해시를 잘못 조합하면 [[equals와 hashCode#Q. 동등한 키가 같은 버킷에 있어도 조회에 실패할 수 있는가?|동등한 키가 같은 버킷에 있어도 조회에 실패할 수 있다]].
- 저장에 쓴 객체로도 조회가 안 되면 [[equals와 hashCode#맵에 저장한 키의 좌표를 바꾸면|저장한 뒤 좌표를 바꾼 경우]]처럼 키의 해시값이 달라졌는지 본다. 동등성과 해시 계산에는 보관 중 바뀌지 않는 값을 쓴다.
- 조회가 느려졌다면 전체 매핑 수와 특정 버킷에 몰린 키 수를 구분한다. 트리로 바뀐 버킷도 해시와 키의 비교 결과로 탐색 방향을 정할 수 없으면 키 수에 비례해 비교가 늘어난다.
- 삽입 순서가 필요하면 기본 `LinkedHashMap`, 키 정렬이 필요하면 `TreeMap`을 쓴다. `HashMap`의 순회 순서에 의존하는 코드는 버전이나 리사이징 시점에 따라 깨질 수 있다.
- 여러 스레드가 동시에 `HashMap`에 항목을 추가하거나 삭제하려면 외부 동기화가 필요하다. [[컬렉션 동기화#Q. ConcurrentHashMap과 동기화한 HashMap은 어떻게 고르는가?|키 하나의 갱신과 여러 키 사이의 이동]]에 필요한 동기화 범위를 비교한다.

### computeIfAbsent는 실패와 부재를 자동 캐싱하지 않는다

`computeIfAbsent`는 키가 없거나 값이 null일 때 계산 함수(mapping function)를 호출한다. 함수가 null을 반환하거나 예외를 던지면 계산 결과를 저장하지 않으므로 다음 호출에서 다시 계산할 수 있다. 조회 결과가 없다는 사실도 캐싱해야 한다면 `Optional.empty()` 같은 null이 아닌 표현과 만료·무효화 정책을 별도로 둔다. 조회 실패를 정상적인 부재로 바꿔 저장하면 복구 뒤에도 실패를 숨길 수 있다.

`{"K": null}`에서 `"K"`와 없는 키 `"Z"`에 각각 `computeIfAbsent(key, k -> null)`을 호출했다. 두 호출 모두 계산 함수를 실행하고 `null`을 반환했지만, 이후 상태는 다르다.

- `"K"`는 기존 매핑이 남아 `containsKey("K")`가 `true`이고 `getOrDefault("K", 9)`는 `null`이다.
- `"Z"`는 새 매핑이 생기지 않아 `containsKey("Z")`가 `false`이고 `getOrDefault("Z", 9)`는 `9`다.

`getOrDefault`는 키가 없어야 기본값을 쓴다. `computeIfAbsent`는 값이 `null`이어도 다시 계산하므로, 이어서 `computeIfAbsent("K", k -> 9)`를 호출하면 `"K"`에 `9`를 저장한다.

#### 기존 키를 읽었는데 같은 키가 두 번 나온다면

OpenJDK 25·27의 `computeIfAbsent()`는 기존 키를 찾기 **전에** 현재 크기가 임계값을 넘었는지 검사한다. JBR 25와 Oracle JDK 27에서 다음 순서로 반복자를 만들었다.

1. 기본 `HashMap<Integer, Integer>`에 키 1부터 12까지 `put(k, k)`로 넣는다.
2. `computeIfAbsent(16, k -> k)`를 호출한다. 매핑은 13개가 되고 버킷은 아직 16개다.
3. `keySet().iterator()`를 만든다. 이때 반복자는 버킷 0의 키 16을 첫 원소로 잡아 둔다.

첫 `next()` 직전에 기존 키 1을 조회하는 방법만 바꿨다. 두 경우 모두 반환값은 1이고 매핑은 13개 그대로다.

- `get(1)` 뒤에는 13개를 순회했다. 키 16은 처음에 한 번만 나왔다.
- `computeIfAbsent(1, k -> k)` 뒤에는 14개가 나왔다. 버킷이 32개로 늘면서 키 16이 버킷 16으로 이동했다. 반복자는 미리 잡아 둔 키 16을 먼저 반환하고 새 테이블에서 같은 키를 한 번 더 만났다.

이 결과는 해당 구현의 관찰값이다. 순회 중 기존 값을 읽기만 한다면 `get()`을 사용한다.

계산 함수 안에서는 같은 맵을 수정하지 않는다. OpenJDK 25는 콜백 실행 뒤 변경 횟수를 확인하므로, 콜백에서 다른 키에 수행한 `put()`이 남은 채 `ConcurrentModificationException`이 발생할 수 있다. 변경을 항상 감지하거나 콜백의 부수 효과까지 되돌려 주는 기능은 없다.

## 심화 Q&A

### Q. 리사이징할 때 키의 hashCode를 다시 호출해야 하는가?
OpenJDK 25는 노드에 저장한 hash를 사용한다. 용량을 두 배로 늘릴 때 `hash & oldCapacity` 비트가 0이면 기존 인덱스, 아니면 기존 인덱스+oldCapacity에 둔다. 연결 리스트는 low/high 그룹 안의 순서를 유지해 옮긴다. 가변 키의 hashCode가 변했다고 리사이징이 이를 재계산해 고쳐주는 것은 아니다.

### Q. `hashCode()`가 동일해도 `equals()`가 다르면 어떻게 되는가?
두 키는 같은 버킷에 서로 다른 항목으로 저장된다. 해시로 버킷에 도달한 뒤 그 안에서 키의 동등성을 확인하므로 각 키가 자기 값을 찾을 수 있다. 충돌이 쌓이면 한 버킷에서 확인할 후보가 늘어나고, 앞에서 설명한 조건에 따라 연결 리스트가 트리로 바뀔 수 있다.

### Q. 길이가 짧은 버킷도 트리로 바꾸면 안 될까?
짧은 버킷에서는 비교 횟수가 적어 더 큰 트리 노드의 공간 비용을 감수할 이점이 작다. OpenJDK 25는 `TREEIFY_THRESHOLD`를 8로 둔다. 앞의 `put()` 예에서 노드 8개가 있는 버킷에 새 키를 추가할 때 트리화를 요청한다.

소스 주석은 해시가 잘 분산되면 버킷 길이가 평균 약 0.5인 포아송 분포에 가깝다고 보고 긴 버킷이 드문 이유를 설명한다. 실제 분포는 해시와 테이블 용량, 삽입 이력에 따라 달라진다.

### Q. `capacity`가 2의 거듭제곱이어야 하는 이유는?
용량이 2의 거듭제곱이면 `hash & (capacity - 1)`로 버킷을 고를 수 있다. 용량을 두 배로 늘리면 한 비트만 추가로 확인해 이동 여부를 정한다.

해시가 `-3`이고 용량이 `16`이면 `-3 & 15`는 `13`이다. `-3 % 16`은 `-3`이지만 `Math.floorMod(-3, 16)`은 마스크를 쓴 결과와 같다.

### Q. `put()`으로 기존 키의 값만 바꾸면 반복자가 실패하는가?
OpenJDK 25에서 `HashMap.putVal()`의 값 교체 경로는 `modCount`를 그대로 유지해 반복자가 계속 진행한다. 새 키를 삽입하거나 기존 키를 삭제하면 카운터가 바뀌어 보통 다음 `next()`에서 검출된다. 빈 맵에서 `clear()`를 호출해도 카운터가 증가한다.

변경을 항상 검출할 수는 없다. 다른 스레드에서도 같은 맵을 사용한다면 [[컬렉션 동기화#맵의 키와 값을 순회할 때|래퍼로 감싼 맵을 순회할 때 잠금을 유지하는 범위]]를 확인한다.

접근 순서의 `LinkedHashMap`에서는 값을 읽는 호출도 순회 순서를 바꿀 수 있다. 키와 값이 각각 `1 → 1`, `2 → 2`인 매핑을 차례로 넣고 `keySet().iterator()`를 만든 뒤 `get(1)`을 호출했다. JBR 25와 Oracle JDK 27에서 두 생성 모드 모두 조회값은 `1`이었고 매핑은 두 개였다.

| 모드 | 조회 뒤 키 순서 | 반복자의 `next()` |
|---|---|---|
| 기본 삽입 순서 | `1, 2` | `1` |
| 접근 순서 (`accessOrder=true`) | `2, 1` | 예외 |

둘째 행에서는 조회가 키 `1`을 맨 뒤로 옮겼고, 이 구조 변경을 기존 반복자가 `ConcurrentModificationException`으로 알렸다. 순회를 시작할 때의 키 순서대로 값도 읽으려면 `entrySet()`으로 항목을 받고 `getValue()`로 값을 꺼낸다.

### Q. 로드 팩터를 0.75보다 낮추면 어떤 트레이드오프가 생기는가?
해시가 고르게 퍼진다면 더 일찍 확장해 버킷당 평균 키 수를 줄일 수 있다. 대신 버킷 배열이 더 커져 메모리를 쓰고 전체 순회에서 살펴볼 빈 버킷도 늘 수 있다.

OpenJDK 25.0.2·27.0.1.1에서 초기 용량 16인 맵 두 개에 서로 다른 키 6개를 `put()`했다. 해시는 모두 1이다. 로드 팩터가 0.75인 맵은 16칸, 0.25인 맵은 32칸이지만 두 맵 모두 한 버킷에 여섯 키가 몰렸다. 해시가 같은 일곱 번째 키를 조회하면 두 맵 모두 `equals()`를 6번 호출하고 `null`을 반환했다.

### Q. `HashMap`의 키를 대부분 지우면 순회도 빨라질까?
원소가 조금 남아 있다면 빈 버킷을 훑는 비용도 남는다. Java SE 25의 전체 순회 비용은 `size + capacity`에 비례하고 OpenJDK 25의 `remove()`나 `clear()`는 테이블을 자동으로 줄이지 않는다.

큰 맵을 비운 뒤 적은 키만 담아 계속 쓴다면 새 맵으로 옮길 때의 복사 비용과 이후 순회·메모리 절감 효과를 비교한다. 옮기는 동안에는 동시 접근도 통제한다.

## 관련 개념
- [ConcurrentHashMap](ConcurrentHashMap.md)
- [컬렉션 동기화](컬렉션%20동기화.md)
- [컬렉션 초기 용량과 로드 팩터](../성능%20최적화/컬렉션%20초기%20용량과%20로드%20팩터.md) — 키 13개를 넣을 때 생성자와 `newHashMap(13)`이 각각 몇 칸으로 시작하는지 비교한다.

## 참고 자료

- [HashMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html) — Java SE 25 용량·로드 팩터·동시성·fail-fast와 computeIfAbsent의 null·예외.
- [Java SE 25 Object.equals·hashCode](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#hashCode()) — 동등한 객체에 대한 동일 해시·호출 간 일관성 계약.
- [Java SE 25 Integer.hashCode](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#hashCode()) — 정수 키의 원래 해시값.
- [Java SE 25 Map](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html) — getOrDefault의 키 부재 조건, 계산 결과 저장과 동시성 계약의 구현별 구분.
- [OpenJDK 25 HashMap 소스](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/HashMap.java) — `putVal`·`resize`·`treeifyBin`·`TreeNode`의 탐색과 삭제, `clear()` 후의 테이블 유지.
- [OpenJDK 25 computeIfAbsent](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/HashMap.java#L1196-L1231) · [HashIterator.nextNode](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/HashMap.java#L1602-L1614) — 키 조회 전 확장과 `modCount` 검사, 다음 버킷을 찾을 때 읽는 테이블.
- [OpenJDK 27 computeIfAbsent](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/HashMap.java#L1221-L1256) · [HashIterator.nextNode](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/HashMap.java#L1627-L1639) — 같은 키를 두 번 읽는 예제에서 확장 시점과 반복자의 인덱스 이동을 비교할 경로.
- [Java SE 25 LinkedHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html) — 삽입·접근 순서, 구조 변경으로 취급하는 접근, 컬렉션 뷰의 반복자.
