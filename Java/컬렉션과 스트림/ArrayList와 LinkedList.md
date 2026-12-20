---
category: "Java/컬렉션과 스트림"
tags: ["java", "arraylist", "linkedlist", "자료구조", "jcf"]
updated: 2026-12-20
---

# ArrayList와 LinkedList

## 핵심 정의
`ArrayList`와 `LinkedList`는 모두 원소의 순서를 유지하는 `List`다. `get(i)`를 호출하면 `ArrayList`는 내부 배열의 인덱스로 바로 접근하고, `LinkedList`는 앞이나 뒤에서 시작해 노드의 참조를 따라간다.

`ArrayList`는 공간이 모자라면 [[#Q. `ArrayList`가 항상 1.5배씩 커지는가?|내부 배열을 늘린다]]. `LinkedList`는 원소마다 앞뒤 노드를 가리키는 참조를 저장한다. 인덱스 조회 비용, 삽입·삭제 비용, 메모리 사용량은 이 저장 방식에서 달라진다.

## 동작 원리 / 구조

같은 네 원소 `[A, B, C, D]`에서 `get(2)`를 호출한다. 배열은 2번 칸에서 C 참조를 읽는다. 이 크기의 OpenJDK `LinkedList`는 가까운 끝인 D를 찾아 그 앞 노드 C로 한 번 이동한다.

```mermaid
flowchart TD
    accTitle: 두 목록에서 같은 인덱스의 C를 찾는 경로
    accDescr: ArrayList는 인덱스 2에 저장한 C의 참조를 읽는다. 네 노드가 있는 OpenJDK LinkedList는 마지막 노드 D에서 이전 링크를 한 번 따라 C에 도달한다.
    Q["get(2)"] --> A["ArrayList<br/>2번 칸"]
    A --> C1["C 참조 반환"]
    Q --> T["LinkedList<br/>끝 노드 D"]
    T -->|prev| C2["C 참조 반환"]
```

### ArrayList
OpenJDK 25의 `ArrayList`는 원소 참조를 `Object[] elementData`에 저장한다. 배열이 차면 더 큰 배열을 할당해 기존 참조를 복사한다. 첫 추가 때 몇 칸이 생기고 그 뒤 얼마나 늘어나는지는 [[컬렉션 초기 용량과 로드 팩터#ArrayList의 용량 확장|초기 용량 예제]]에서 비교한다.

- `get(index)`: 배열 인덱스 접근이므로 O(1)
- `add(element)` (끝에 추가): 개별 호출은 여유 용량이 있으면 O(1), 확장 시 O(n). 연속 삽입 전체의 분할 상환(amortized) 비용은 호출당 O(1)
- `add(index, element)` / `remove(index)`: 뒤의 요소들을 한 칸씩 밀거나 당겨야 하므로 O(n)

### LinkedList
`Node<E>` 객체들이 `prev`, `item`, `next` 3개 필드로 서로 연결된 이중 연결 리스트다. `first`, `last` 참조를 유지해 양 끝 삽입/삭제는 빠르다.

- `get(index)`: 처음이나 끝에서부터 순차 탐색해야 하므로 O(n) (내부적으로 index가 중간 지점보다 작은지 큰지 판단해 앞/뒤 중 가까운 쪽에서 탐색)
- `addFirst()` / `addLast()` / `removeFirst()` / `removeLast()`: O(1)
- 중간 삽입·삭제는 인덱스로 위치를 찾는 데 최악 O(n)이 든다. `ListIterator`가 이미 편집할 위치에 있다면 연결을 바꾸는 작업은 O(1)이다.

### Deque로서의 LinkedList
`LinkedList`는 양 끝에서 원소를 넣고 뺄 수 있는 `Deque`도 구현한다. 이 용도로 쓰면서 `null`을 넣을 필요가 없다면 `ArrayDeque`도 후보가 된다. 배열에 참조를 담으므로 원소마다 연결을 저장할 노드를 만들지 않는다.

## 실무 관점
**인덱스로 전체 순회할 때**

OpenJDK 25의 `LinkedList`에서 원소 8개를 `get(0)`부터 `get(7)`까지 읽으면 매번 가까운 끝에서 다시 출발해 링크를 총 12번 따라간다. [[배열과 연결 리스트#반복문 하나로 읽었는데 왜 O(n²)일까?|원소 수에 따른 이동 횟수]]가 O(n²)까지 커지는 이유다.

향상된 `for` 문은 반복자가 직전에 읽은 노드의 다음부터 이어 가므로 한 바퀴에 O(n)이 든다. `ArrayList`에서는 인덱스로 읽어도 전체 순회가 O(n)이다.

**중간에서 연속 편집할 때**

처음의 `[A, B, C, D]`에서 C 앞에 X, Y 순서로 넣으려 한다. **두 번 모두 2번 자리에 넣으면 어떤 순서가 될까?** JBR 25.0.3에서 `ArrayList`와 `LinkedList` 모두 각 행을 원래 네 원소로 시작했다.

| X 다음에 Y를 넣는 방법 | 최종 목록 |
|---|---|
| `add(2, "X")` 뒤 `add(2, "Y")` | A B **Y X** C D |
| `add(2, "X")` 뒤 `add(3, "Y")` | A B **X Y** C D |
| `listIterator(2)` 하나로 `add("X")` 뒤 `add("Y")` | A B **X Y** C D |

첫 삽입 뒤 2번 자리는 X가 차지한다. 같은 인덱스에 넣으면 Y가 X 앞으로 간다. [[Iterator와 Iterable#ListIterator의 커서와 삽입 위치|반복자의 커서]]는 삽입할 때마다 C와 함께 밀려서 `nextIndex()`가 2 → 3 → 4로 변한다. 두 번 넣은 뒤 `next()`로 읽는 값은 C다.

`LinkedList`는 같은 반복자로 두 번째 삽입을 하면 C를 다시 찾지 않는다. `ArrayList`는 반복자로 넣어도 매번 [[배열과 연결 리스트#동작 원리 / 구조|C와 D의 참조를 한 칸씩 옮긴다]].

**양 끝에서 편집할 때**

- `LinkedList`에 `null`과 `"A"`를 차례로 넣고 `poll()`을 호출하면 `null`이 나오고 `"A"`가 남는다. `poll()`이 `null`인 순간 멈추는 루프라면 `"A"`를 처리하지 못한다. `ArrayDeque`는 `offer(null)`부터 `NullPointerException`을 던져, `poll()`의 `null`을 빈 큐의 신호로 쓸 수 있다.
- 빈 `ArrayList`에 A, B, C, D를 차례로 **맨 앞에** 넣는다. `new ArrayList<>(4)`로 확장 복사를 피해도 기존 참조를 `0 + 1 + 2 + 3 = 6`번 옮겨야 한다. n개를 이렇게 넣으면 이동 횟수는 O(n²)이다.
- 필요한 결과가 `[D, C, B, A]`라면 `ArrayDeque`의 `addFirst()`로도 같은 순서를 만든다. `ArrayList`가 필요하면 끝에 차례로 넣고 한 번만 뒤집을 수 있다.

## 심화 Q&A

### Q. `ArrayList`가 항상 1.5배씩 커지는가?
OpenJDK 25는 기존 용량의 절반을 선호 증가량으로 쓰지만 API는 고정 배율을 보장하지 않는다. 한 번에 크게 늘리면 복사 횟수가 줄고 남는 배열 공간이 늘어난다. [[컬렉션 초기 용량과 로드 팩터#Q. `ArrayList`가 100칸에서 150칸으로 커질 때 필요한 공간은?|100칸 배열을 확장할 때 두 배열이 겹치는 크기]]도 비교한다.

### Q. `LinkedList`에서 "삭제가 O(1)"이라는 말이 왜 틀리기 쉬운가?
OpenJDK 25 `LinkedList`에서 O(1)은 **위치를 이미 아는 노드의 연결을 끊는 비용**이다. `remove(int index)`나 `remove(Object)`는 노드를 찾는 과정까지 합치면 최악 O(n)이다. `ListIterator`가 `next()`나 `previous()`로 원소를 돌려준 직후라면 `remove()`는 해당 노드를 다시 찾지 않는다.

### Q. 두 목록을 순회하다 수정하면 항상 예외가 나는가?
두 목록 모두 예외가 항상 발생하는 것은 아니다. 반복자가 `modCount` 차이를 감지하면 `ConcurrentModificationException`을 던진다. 단일 스레드에서도 `for` 문으로 순회하다 목록의 `remove()`를 직접 부르면 발생할 수 있다.

#### 원소 수가 같아도 반복자가 멈추는 경우

매번 `ArrayList`에 용량 10을 지정하고 원소 `10`을 넣은 뒤 반복자를 만들었다. 목록에 한 번만 추가 조작을 하고 기존 반복자의 `next()`를 호출했다. JBR 25와 Oracle JDK 27에서 결과가 같았다.

| 반복자를 만든 뒤 호출 | 원소 수 | 기존 반복자의 `next()` |
|---|---:|---|
| `set(0, 99)` | 1 | `99` |
| `ensureCapacity(10)` | 1 | `10` |
| `ensureCapacity(20)` | 1 | 예외 |

기존 배열이 충분하면 용량을 그대로 유지한다. 배열을 실제로 확장한 세 번째 경우는 원소 수와 값이 같아도 구조 변경이었다. 기존 반복자의 `next()`는 `ConcurrentModificationException`을 던졌다. `set()`은 해당 위치의 값만 교체한다.

### Q. 같은 수를 이진 탐색해도 목록에 따라 이동 비용이 다른 이유는?
`ArrayList`는 인덱스로 중간값에 접근한다. 큰 `LinkedList`의 이진 탐색에서는 다음 중간값까지 노드를 따라간다.

먼저 검색할 목록을 정렬한다. Java 8 이상에서 `Collections.sort()`는 `List.sort()`에 위임한다. OpenJDK 25의 `ArrayList`는 내부 배열을 직접 정렬하고, `LinkedList`가 상속한 기본 `List.sort()`는 배열에 복사해 정렬한 뒤 반복자로 값을 반영한다.

`Collections.binarySearch()`에서 `RandomAccess` 목록과 큰 순차 목록 모두 비교 횟수는 `O(log n)`이다. 큰 순차 목록에서는 반복자의 링크 이동만 `O(n)`이 걸린다. 작은 순차 목록은 구현에 따라 인덱스 경로를 쓸 수 있다.

오름차순 0부터 8,191까지 담은 두 목록에서 마지막 값 8,191을 검색해 보면 차이가 드러난다. OpenJDK 25.0.2·27.0.1.1에서 비교 함수는 양쪽 모두 14번 호출됐다. `ArrayList`는 `get()` 14번으로 중간값에 접근했고, `LinkedList` 반복자는 `next()`를 총 8,192번 호출했다.

반환 인덱스는 두 구조에 같은 계약이 적용된다. 오름차순 `[1, 2, 2, 2, 5]`에서 `2`를 찾으면 인덱스 `1`·`2`·`3` 중 하나를 반환하며 첫 일치를 보장하지 않는다. `4`를 찾으면 삽입할 위치가 `4`이므로 `-(4 + 1)`, 즉 `-5`를 반환한다. 목록을 정렬할 때와 검색할 때 같은 비교 순서를 써야 한다.

### Q. 여러 스레드가 `ArrayList`를 수정한다면?
`Collections.synchronizedList()`로 감싸고 모든 스레드가 같은 래퍼를 사용한다. [[컬렉션 동기화#Q. 동기화 리스트도 순회 중에 예외가 날 수 있는가?|순회 전체를 보호할 때]]는 래퍼의 락을 직접 잡는다. 쓰기가 드물고 순회 중의 변경을 볼 필요가 없다면 `CopyOnWriteArrayList`도 검토한다.

### Q. 정수 목록에서 `remove(1)`은 값 1을 지우는가?
`int`를 넘기면 인덱스 1, `Integer`를 넘기면 처음으로 일치하는 값 1을 지운다. JBR 25와 Oracle JDK 27에서 매번 `new ArrayList<>(List.of(1, 7, 1))`로 시작했다.

- `remove(1)`은 인덱스 1의 값 `7`을 반환하고 `[1, 1]`을 남겼다.
- `remove(Integer.valueOf(1))`은 삭제 성공을 뜻하는 `true`를 반환하고 `[7, 1]`을 남겼다.

### Q. ArrayList.subList로 작은 구간만 보관하면 원본의 큰 배열은 회수되는가?
OpenJDK 25의 `SubList`는 원본 리스트를 참조한다. 작은 구간만 보관해도 원본의 큰 배열이 살아 있을 수 있다. 목록의 구조를 독립적으로 보관하려면 `new ArrayList<>(list.subList(from, to))`로 원소 참조를 복사한다.

`StringBuilder` 네 개를 `[A, B, C, D]` 순서로 담고 `subList(1, 3)` 뷰와 그 복사본을 만들었다. `set(1, new StringBuilder("X"))`로 원본의 두 번째 참조만 교체했다. 이어서 인덱스 2의 `C` 객체에 `!`를 붙였다. 목록의 길이는 계속 4다.

```text
원본의 변경    뷰       복사본
1번 교체     [X, C]    [B, C]
2번 수정     [X, C!]   [B, C!]
```

두 목록에서 `C!`가 보이는 이유는 같은 원소 객체를 함께 참조하기 때문이다. 날짜처럼 원소가 불변이고 목록도 수정할 수 없게 반환하려면 [[불변 객체#입력 목록을 복사한 일정표|일정표의 복사 예제]]를 본다. 원본에 뷰를 거치지 않고 삽입·삭제 같은 구조 변경을 하면 이후 뷰의 동작은 정의되지 않는다.

Java 21+의 `List.reversed()`도 역순 뷰를 반환한다. 수정 가능한 뷰의 변경은 원본에 전파된다. 원본 변경의 전파는 구현에 따라 다르며 OpenJDK 25·27의 `ArrayList`에서는 역순 뷰에서도 보인다.

`[A, B, C, D]`를 담은 새 `ArrayList` 두 개에서 역순 뷰를 얻었다. 문자열 내용을 비교하는 `byText`로 한 뷰는 `sort(byText)`를, 다른 뷰는 스트림에서 `sorted(byText).toList()`를 실행했다. JBR 25와 Oracle JDK 27에서 정렬한 뷰와 수집한 목록 모두 `[A, B, C, D]`였다.

| 역순 뷰의 정렬 방식 | 처리 뒤 원본 목록 |
|---|---|
| 뷰에서 `sort(byText)` | `[D, C, B, A]` |
| 스트림에서 정렬 후 수집 | `[A, B, C, D]` |

뷰에서 정렬한 첫 원소 `A`는 원본의 마지막 자리에 놓인다. 스트림으로 수집한 경우 역순 뷰의 순회 순서는 `[D, C, B, A]`였다.

### Q. clear를 호출하면 ArrayList의 메모리가 최초 크기로 돌아가는가?
OpenJDK 25의 `clear()`는 원소 참조를 `null`로 지우고 `size`를 0으로 바꾼다. 내부 배열은 남아 다음 배치에 재사용할 수 있다. 일시적으로 커졌다면 배치가 끝날 때 `trimToSize()`나 새 목록으로 교체하는 방법을 검토한다. 복사·재할당 비용이 있어 매번 수정할 때 적용하지는 않는다.

### Q. `removeIf`의 조건식에서 예외가 나면 앞서 검사한 원소는 지워지는가?
OpenJDK 25에서 `ArrayList`는 조건 검사를 모두 마쳐야 기록해 둔 위치의 원소를 빼고 배열을 압축한다. `LinkedList`가 쓰는 `Collection.removeIf` 기본 구현은 조건에 맞는 즉시 그 원소를 제거한다.

기본 JShell에서 두 목록에 같은 조건을 적용한다. 값 `1`을 지우기로 한 뒤 값 `2`에서 검사가 실패하면 어느 목록에 `1`이 남을까?

```java
var values = List.of(1, 2, 3);
for (var list : List.of(new ArrayList<>(values), new LinkedList<>(values))) {
    try {
        list.removeIf(n -> {
            if (n == 2) throw new IllegalArgumentException("검사 실패");
            return n == 1;
        });
    } catch (IllegalArgumentException e) {
        System.out.println(list);
    }
}
// ArrayList:  [1, 2, 3]
// LinkedList: [2, 3]
```

이 조건식은 리스트를 직접 바꾸지 않는다. 검사에 실패했을 때 원본을 유지해야 하는 코드라면 전체 검사를 마쳐 새 결과를 만든 뒤에 적용한다.

## 관련 개념
- [Stream API](Stream%20API.md)
- [컬렉션 동기화](컬렉션%20동기화.md)
- [컬렉션 초기 용량과 로드 팩터](../성능%20최적화/컬렉션%20초기%20용량과%20로드%20팩터.md) — 꽉 찬 `ArrayList`에 원소 하나를 더 넣을 때 기존 배열과 새 배열이 함께 필요한 순간을 살핀다.

## 참고 자료

- [ArrayList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html) — Java SE 25에서 끝에 추가할 때의 분할 상환 비용, `subList()` 뷰, 인덱스·값 삭제와 구조 변경 시 반복자의 fail-fast 동작.
- [OpenJDK 25 ArrayList.grow](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/ArrayList.java#L232-L246) · [SubList](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/ArrayList.java#L1195-L1214) · [removeIf](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/ArrayList.java#L1750-L1789) · [sort](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/ArrayList.java#L1809-L1826) — 배열 용량의 지연 할당과 확장, 원본을 참조하는 뷰, 삭제 조건을 모두 평가한 뒤의 압축과 정렬 구현.
- [LinkedList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html) · [ListIterator.add](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListIterator.html#add(E)) — Java SE 25의 양방향 탐색, Deque와 삽입 뒤 커서 위치.
- [OpenJDK 25 LinkedList.node](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/LinkedList.java#L578-L591) · [ListItr.add](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/LinkedList.java#L954-L966) — 인덱스에 따라 탐색을 시작하는 쪽과 반복자가 이미 찾은 위치에 노드를 연결하는 과정.
- [ArrayDeque API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html) — Java SE 25 배열 기반 Deque의 구조와 `null` 제한.
- [Collections API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html) — Java SE 25 sort 위임·binarySearch 비용.
- [List API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html) — Java SE 25 기본 sort 구현과 `reversed()` 뷰의 변경 전파 계약.
- [Java SE 25 Stream.sorted](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html#sorted(java.util.Comparator)) — 비교 순서로 원소를 내보내는 중간 연산.
- [Java SE 25 Collection.removeIf](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate)) — 반복자로 검사와 삭제를 수행하는 기본 구현.
