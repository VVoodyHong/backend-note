---
category: "Java/언어 심화"
tags: ["java", "iterator", "iterable", "컬렉션", "디자인패턴"]
updated: 2026-12-20
---

# Iterator와 Iterable

## 핵심 정의
`Iterable<T>`은 향상된 `for`문으로 순회할 수 있는 객체다. `iterator()`가 반환하는 `Iterator<T>`는 다음에 읽을 위치를 기억하는 커서(cursor)다.

반복자는 `hasNext()`로 다음 원소가 있는지 확인하고 `next()`로 그 값을 가져온다. 지원하는 구현에서는 `remove()`로 [[#Q. Iterator.remove는 next와 어떤 순서로 호출해야 하는가?|직전에 가져온 원소를 제거]]할 수 있다.

## 동작 원리 / 구조

Java 10 이상 JShell에서 아래 목록을 만든 뒤, 같은 세션에서 다음 반복자 예제까지 실행한다.

```java
var list = List.of("A", "B");
for (String s : list) {
    System.out.println(s);
}
```
`list`가 `Iterable`일 때 위 for-each 문은 다음과 같은 순회로 변환된다. 배열에 대한 향상된 for문은 인덱스 기반 순회로 변환된다.

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

두 코드 모두 `A`, `B`를 차례로 한 줄씩 출력한다. `hasNext()`는 다음 원소가 있는지 묻고, `next()`가 현재 위치의 원소를 반환하며 커서를 앞으로 옮긴다. 여기서 다시 `list.iterator()`를 호출하면 `A`부터 읽을 새 커서를 얻는다.

순회 중 원소를 추가하거나 삭제하면 `ConcurrentModificationException`이 발생할 수 있다. OpenJDK 25의 `ArrayList` 반복자는 `next()`나 유효한 `remove()`를 실행할 때 자신이 기록한 수정 횟수와 리스트의 `modCount`를 비교한다.

이번에는 새 JShell 세션에서 수정 가능한 목록을 사용한다. `list.remove(s)`가 반복자를 거치지 않은 채 목록을 바꾼다. 처음에는 `"a"`를 지우고, 두 번째 실행에서는 조건만 `s.equals("b")`로 바꾼다.

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("a")) list.remove(s);
}
```

OpenJDK 25·27의 `ArrayList`에서 삭제할 문자만 바꾸고 각각 새 목록으로 시작했다. `hasNext()`는 커서와 크기가 다른지만 확인한다.

```text
a 삭제 → [b, c]
  커서 1 ≠ 크기 2
  next()에서 수정 감지 → 예외

b 삭제 → [a, c]
  커서 2 = 크기 2
  hasNext()가 false → c 누락
```

두 번째 실행도 원소를 빠뜨렸다. 빠른 실패(fail-fast) 검사는 최선 노력(best effort)으로만 제공하므로 예외 여부로 순회의 정확성을 판단할 수 없다.

제거를 지원하는 반복자라면 `Iterator.remove()`로 삭제한다. `b`를 지운 뒤 커서도 1로 돌아가므로 다음 `next()`가 `c`를 읽는다. 아래 코드는 `[a, c]`를 출력한다.

```java
var values = new ArrayList<>(List.of("a", "b", "c"));
Iterator<String> it = values.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove(); // 커서와 기대 수정 횟수도 갱신
}
System.out.println(values);
```

`Iterable.iterator()`가 순회할 커서를 건넨다. `Iterable` 구현에 따라 기존 커서를 다시 건넬 수도 있다. `ListIterator`는 `Iterator`를 확장해 뒤로 이동하거나 목록을 편집할 수 있다.

```mermaid
---
config:
  class:
    rankSpacing: 20
---
classDiagram
    accTitle: Iterable이 건네는 커서와 ListIterator의 확장
    accDescr: Iterable.iterator는 Iterator를 반환한다. Iterator의 next는 앞으로 진행한다. ListIterator는 Iterator를 확장해 previous로 뒤로 이동하고 add로 목록에 삽입할 수 있다.
    class Iterable~T~ {
        +iterator() Iterator~T~
    }
    class Iterator~T~ {
        +next() T
    }
    class ListIterator~T~ {
        +previous() T
        +add(T)
    }
    Iterable ..> Iterator : 반복자 반환
    Iterator <|-- ListIterator
```

Java 8부터 `Iterable.forEach(Consumer)`와 `Iterator.forEachRemaining(Consumer)`에도 람다를 넘겨 순회할 수 있다.

### ListIterator의 커서와 삽입 위치

`ListIterator`의 커서는 원소 사이에 있다. `set()`과 `remove()`는 가장 최근 `next()` 또는 `previous()`가 반환한 원소를 바꾸고, `add()`는 커서 자리에 삽입한다. 수정 가능한 `[A, B]`에서 `listIterator(1)`로 시작한 예다.

| 호출 | 반환 또는 변화 | 호출 뒤 커서 |
|---|---|---|
| `next()` | `B` 반환 | `A, B ^` |
| `set("b")` | 직전에 반환된 `B`를 `b`로 교체 | `A, b ^` |
| `add("C")` | 끝에 `C` 삽입 | `A, b, C ^` |
| `previous()` | 바로 앞의 `C` 반환 | `A, b ^ C` |

`add("C")` 직후에는 커서 왼쪽에 `C`가 있어도 `set("c")`와 `remove()` 모두 `IllegalStateException`을 던진다. 삽입한 뒤에는 `next()`나 `previous()`로 수정 대상을 다시 골라야 한다. 표의 마지막 호출처럼 `previous()`로 `C`를 받은 뒤 `set("c")`를 하면 `[A, b, c]`가 된다.

## 실무 관점
- 트리가 `Iterable<Node>`을 구현해 `iterator()`를 제공하면 `for (Node n : tree)`로 순회할 수 있다. 같은 트리를 순차 스트림으로 읽으려면 `tree.spliterator()`를 얻어 `StreamSupport.stream`의 첫 인자로 넘기고 둘째 인자에 `false`를 준다.
- 리스트를 순회하며 조건에 맞는 원소를 지우려면 제거를 지원하는 `Iterator.remove()`나 컬렉션의 `removeIf()`를 쓴다. `Collection`의 기본 `removeIf()`는 반복자로 하나씩 지우므로 조건 검사 중 예외가 나면 앞선 삭제가 남을 수 있다. [[ArrayList와 LinkedList#Q. `removeIf`의 조건식에서 예외가 나면 앞서 검사한 원소는 지워지는가?|같은 조건에서 ArrayList와 LinkedList에 각각 남은 값]]을 비교한다. 검사에 모두 성공한 뒤에만 결과를 반영해야 한다면 먼저 별도 목록에 새 결과를 만든다.
- 다른 스레드가 `ArrayList`를 수정해도 `ConcurrentModificationException`이 항상 발생하지는 않는다. 여러 스레드가 함께 읽고 쓴다면 순회 중 어떤 변경을 볼지 먼저 정한다.
  - [[컬렉션 동기화#Q. 반복자를 만든 뒤 C를 추가하면 첫 `next()` 전이라도 보이는가?|CopyOnWriteArrayList의 반복자]]는 처음의 배열을 유지한다. 원소 자체는 나중에 바뀔 수 있다.
  - `ConcurrentHashMap`의 반복자는 약한 일관성(weak consistency)을 제공한다. [[ConcurrentHashMap#Q. ConcurrentHashMap과 동기화 래퍼의 반복자는 어떻게 다른가?|순회 도중 추가한 항목도 보일 수 있다]].
- `Iterator.remove()`는 선택적 연산(optional operation)이라 `List.of()`로 만든 불변 리스트나 배열 기반 뷰(`Arrays.asList()`)에서 호출하면 `UnsupportedOperationException`이 발생한다.

## 심화 Q&A

### Q. 반복자 예외로 동시 수정을 막을 수 있을까?
`ConcurrentModificationException`이 발생했을 때는 수정이 이미 끝났을 수 있다. OpenJDK 25의 `ArrayList` 반복자가 `modCount`의 차이를 검사하기 전에 순회가 끝나면 예외도 없다. 동시 변경은 별도로 제어한다.

### Q. 순회 중 `iterator.remove()`는 어떤 정보까지 갱신하는가?
OpenJDK 25의 `ArrayList` 반복자는 직전에 반환한 원소를 지우고 커서와 기대 수정 횟수도 갱신한다. 리스트의 `remove()`를 직접 호출하면 리스트의 `modCount`만 증가해 반복자의 다음 `next()`에서 차이를 발견한다.

### Q. `Iterable`과 `Iterator`의 역할은?
`Iterable`은 반복자를 제공하고 `Iterator`는 그 순회에서 다음에 읽을 위치를 관리한다. 앞의 `List.of("A", "B")`에서 얻은 두 반복자는 서로 독립적이다. `first.next()`로 `A`, `B`를 모두 읽은 뒤에도 `second.next()`는 `A`를 반환한다.

### Q. 같은 `Iterable`로 다시 for-each를 시작하면 항상 첫 원소부터 읽는가?
`Iterable`은 호출마다 새 반복자를 만들도록 요구하지 않는다. `var cursor = List.of("A", "B").iterator();` 뒤에 `Iterable<String> once = () -> cursor;`로 같은 반복자를 돌려주는 경우를 보자.

첫 for-each가 `A`를 읽고 `break`하면 두 번째 for-each는 `B`부터 읽는다. 이런 소스를 공개할 때는 재순회 가능 여부를 호출자에게 알려 준다.

### Q. `ListIterator`는 왜 뒤로 갈 수 있을까?
`ListIterator`는 원소 사이의 위치를 유지하므로 역방향 탐색과 다음·이전 인덱스 조회를 지원한다. `Set`이나 `Queue`에도 순회 순서는 있을 수 있지만 `List`처럼 인덱스로 원소 위치를 다루는 계약은 없다.

### Q. `Iterable`에서 스트림을 만들려면?
`StreamSupport.stream()`에 `spliterator()`로 얻은 분할자와 순차 실행을 뜻하는 `false`를 넘긴다. 아래 람다는 `iterator()`만 구현하므로 Java 8부터 제공되는 `Iterable.spliterator()` 기본 구현이 호출 시점에 반복자를 얻는다.

```java
Iterable<String> names =
    () -> java.util.Arrays.asList("A", "B").iterator();
java.util.Spliterator<String> cursor = names.spliterator();
long count = java.util.stream.StreamSupport.stream(cursor, false).count();
System.out.println(count); // 2
```

`count()`를 호출하기 전에 `cursor.getExactSizeIfKnown()`으로 정확한 크기를 조회해 보자. JBR 25와 Oracle JDK 27에서 `names`를 만드는 방법만 바꿨다.

- 위 람다의 기본 분할자는 정확한 크기(`SIZED`)도 순회 순서(`ORDERED`)도 보장하지 않는다. 크기 조회는 `-1`을 돌려주고 `count()`는 원소를 읽어 두 개를 센다.
- `Iterable<String> names = java.util.Arrays.asList("A", "B");`로 목록을 직접 대입하면 목록의 분할자가 정확한 크기와 순회 순서를 모두 보장한다. 크기 조회에서 이미 `2`를 얻는다.

`ArrayList.spliterator()`가 반환한 분할자는 처음 순회하거나 분할할 때, 또는 `estimateSize()`로 크기를 처음 조회할 때 범위를 고정한다. JBR 25와 Oracle JDK 27에서 매번 새 `ArrayList`의 `[A, B]`로 시작했다. 분할자를 만든 뒤 `C`를 추가하고 `forEachRemaining()`으로 별도 목록에 원소를 기록했다.

| `C`를 추가하기 전에 한 일 | 기록된 원소 | 순회 결과 |
|---|---|---|
| 분할자만 생성 | `[A, B, C]` | 정상 반환 |
| `estimateSize()`로 `2` 확인 | `[A, B]` | 예외 발생 |

두 번째 경우에는 크기를 조회할 때 범위를 먼저 고정했다. `forEachRemaining()`은 `A`와 `B`를 콜백에 넘긴 뒤 변경을 감지해 `ConcurrentModificationException`을 던졌다. 예외가 나도 기록된 `A`, `B`와 원본에 추가한 `C`는 남았다.

### Q. Iterator.remove는 next와 어떤 순서로 호출해야 하는가?
삭제를 지원해도 `next()`가 반환한 원소 하나에는 `remove()`를 한 번만 쓸 수 있다. 첫 `next()` 전이나 연속 두 번째 `remove()`에서 `IllegalStateException`이 발생한다.

`forEachRemaining()`의 콜백에서 삭제하거나 호출이 끝난 뒤 `remove()`를 쓰는 결과는 일반 `Iterator` 계약으로 보장되지 않는다. 콜백 예외 뒤 같은 반복자를 계속 쓰는 경우도 마찬가지다. 삭제가 필요하면 `next()`와 `remove()`를 직접 호출하는 루프를 쓴다.

### Q. Iterable이면 향상된 for문이 자원도 자동으로 닫는가?
향상된 `for`는 반복자를 얻어 순회할 뿐 `close()`까지 호출하지 않는다. 파일이나 DB 커서는 `try-with-resources`에서 관리해 `break`나 예외로 벗어나도 닫히게 한다.

## 관련 개념
- [컬렉션 동기화](../컬렉션과%20스트림/컬렉션%20동기화.md)
- [ConcurrentHashMap](../컬렉션과%20스트림/ConcurrentHashMap.md)
- [Stream API](../컬렉션과%20스트림/Stream%20API.md)
- [ArrayList와 LinkedList](../컬렉션과%20스트림/ArrayList와%20LinkedList.md)

## 참고 자료

- [Iterable API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Iterable.html) — Java SE 25 iterator·spliterator 기본 계약.
- [JLS 25 §14.14.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2) — Iterable·배열의 향상된 for 변환과 자원 종료의 구분.
- [Iterator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html) — Java SE 25 선택적 remove와 forEachRemaining 중 변경의 미정의 경계.
- [Java SE 25 ListIterator](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListIterator.html) — 커서의 위치와 마지막으로 반환한 원소를 수정하는 계약.
- [ArrayList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html) — Java SE 25 fail-fast의 최선 노력 성격과 지연 바인딩 spliterator.
- [OpenJDK 25 ArrayList.Itr](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/ArrayList.java#L1035-L1095)와 [OpenJDK 27 구현](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/ArrayList.java#L1043-L1103) — 커서와 크기를 비교하는 `hasNext()`, `next()`의 수정 감지와 `remove()`의 커서 조정.
- [Java SE 25 Collection.removeIf](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate)) — 조건 검사 예외 전파 및 기본 구현의 원소별 삭제.
- [CopyOnWriteArrayList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html) — Java SE 25에서 반복자 생성 전후의 변경과 `remove()` 지원 여부.
- [Java SE 25 Spliterator](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Spliterator.html#binding) — `SIZED`·`ORDERED`와 크기 조회 시 지연 바인딩과 일괄 순회 후 변경 검사.
- [OpenJDK 25 ArrayListSpliterator](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/ArrayList.java#L1671-L1727)와 [OpenJDK 27 구현](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/ArrayList.java#L1679-L1735) — 최초 크기 조회에서 경계를 잡고 전체 콜백 실행 뒤 수정 횟수를 비교하는 경로.
