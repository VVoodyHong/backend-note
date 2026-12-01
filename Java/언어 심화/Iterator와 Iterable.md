---
category: "Java/언어 심화"
tags: ["java", "iterator", "iterable", "컬렉션", "디자인패턴"]
updated: 2026-12-01
---

# Iterator와 Iterable

## 핵심 정의
`Iterable<T>`은 객체가 향상된 for문(for-each) 아래에서 순회할 수 있다는 계약이다. `iterator()`가 반환하는 `Iterator<T>`가 실제 순회 위치를 기억하는 커서(cursor)다.

반복자는 `hasNext()`로 다음 원소가 있는지 확인하고 `next()`로 그 값을 가져온다. 지원하는 구현에서는 `remove()`로 직전에 가져온 원소를 제거할 수 있다.

## 동작 원리 / 구조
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

순회 중 컬렉션의 구조를 변경(원소 추가/삭제)하면 `ConcurrentModificationException`이 발생할 수 있다. OpenJDK 25의 `ArrayList` 반복자는 `next()`나 유효한 `remove()` 경로에서 리스트의 `modCount`를 자신이 마지막으로 기록한 값과 비교하는 방식으로 이를 감지한다.

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("a")) list.remove(s); // ArrayList에서는 이어지는 next()에서 CME
}
```

fail-fast 검출은 최선 노력(best effort)이다. 위에서 `"b"`를 제거하면 OpenJDK 25 `ArrayList`에서는 커서와 새 크기가 같아져 예외 없이 순회가 끝날 수도 있다. 예외 발생 자체를 정확성 조건으로 사용하지 않는다.

제거를 지원하는 반복자라면 `Iterator.remove()`로 순회 중 원소를 제거한다. 새 목록으로 시작해 `"b"`를 지우면 `[a, c]`가 남는다.

```java
var values = new ArrayList<>(List.of("a", "b", "c"));
Iterator<String> it = values.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove(); // 커서와 기대 수정 횟수도 갱신
}
System.out.println(values);
```

### ListIterator의 커서와 삽입 위치

`ListIterator`의 커서는 원소 사이에 있다. `set()`과 `remove()`는 가장 최근 `next()` 또는 `previous()`가 반환한 원소를 바꾸고, `add()`는 커서 자리에 삽입한다. 수정 가능한 `[A, B]`에서 `listIterator(1)`로 시작한 예다.

| 호출 | 반환 또는 변화 | 호출 뒤 커서 |
|---|---|---|
| `next()` | `B` 반환 | `A, B ^` |
| `set("b")` | 직전에 반환된 `B`를 `b`로 교체 | `A, b ^` |
| `add("C")` | 끝에 `C` 삽입 | `A, b, C ^` |
| `previous()` | 바로 앞의 `C` 반환 | `A, b ^ C` |

`Iterable.iterator()`가 순회할 커서를 건네고, `ListIterator`는 그 커서에 뒤로 이동하고 편집하는 기능을 더한다. `Iterable` 구현에 따라 기존 커서를 다시 건넬 수도 있다.

```mermaid
classDiagram
    accTitle: Iterable이 건네는 커서와 ListIterator의 확장
    accDescr: Iterable.iterator는 Iterator를 반환한다. Iterator는 다음 원소를 확인하고 전진한다. 이를 확장한 ListIterator는 뒤로 이동하거나 현재 위치에서 목록을 편집할 수 있다.
    class Iterable~T~ {
        <<interface>>
        +iterator() Iterator~T~
    }
    class Iterator~T~ {
        <<interface>>
        +hasNext() boolean
        +next() T
        +remove()
    }
    class ListIterator~T~ {
        <<interface>>
        +hasPrevious() boolean
        +previous() T
        +set(T)
        +add(T)
    }
    Iterable ..> Iterator : 반복자 반환
    Iterator <|-- ListIterator
```

Java 8에서 `Iterable`에 `forEach(Consumer)` 기본 메서드가, `Iterator`에 `forEachRemaining(Consumer)`가 추가되어 람다 기반 순회도 가능하다.

## 실무 관점
- 트리가 `Iterable<Node>`을 구현해 `iterator()`를 제공하면 `for (Node n : tree)`로 순회할 수 있다. 같은 트리를 순차 스트림으로 읽으려면 `tree.spliterator()`를 얻어 `StreamSupport.stream`의 첫 인자로 넘기고 둘째 인자에 `false`를 준다.
- 순회 중 외부 변경은 다음 반복자 호출 시점에 감지될 수 있다. 리스트에서 조건부 삭제가 필요하면 `Iterator.remove()` 또는 `removeIf()`를 사용한다. `Collection`의 기본 `removeIf()`는 조건에 맞는 원소를 반복자로 그때그때 삭제하므로 뒤쪽 원소의 조건 검사에서 예외가 나면 앞선 삭제는 반영되어 있을 수 있다. 검사에 모두 성공한 뒤에만 결과를 반영해야 한다면 먼저 별도 목록에 새 결과를 만든다.
- 멀티스레드 환경에서 `ArrayList`를 순회하며 다른 스레드가 수정하면 fail-fast 메커니즘도 완벽하지 않아(모든 경합을 감지하지 못함) `ConcurrentModificationException` 대신 예측 불가능한 동작이 나올 수 있다. 동시 접근이 필요하면 생성 시점 배열의 스냅샷을 순회하는 `CopyOnWriteArrayList`나 변경을 일부 반영할 수 있는 약한 일관성(weak consistency)의 `ConcurrentHashMap` 등 용도에 맞는 동시성 컬렉션을 선택한다. 자세한 내용은 [[컬렉션 동기화]], [[ConcurrentHashMap]] 참고.
- `Iterator.remove()`는 선택적 연산(optional operation)이라 `List.of()`로 만든 불변 리스트나 배열 기반 뷰(`Arrays.asList()`)에서 호출하면 `UnsupportedOperationException`이 발생한다.

## 심화 Q&A

### Q. ConcurrentModificationException은 왜 "감지"이지 "방지"가 아닌가?
fail-fast 메커니즘은 `modCount`라는 단순 카운터 비교에 불과하며 락(lock) 같은 동기화 장치가 아니다. 단일 스레드에서 순회 중 컬렉션을 직접 수정하는 실수를 빠르게 알아채게 해주는 안전장치일 뿐, 멀티스레드 환경의 진짜 경쟁 상태(race condition)를 막아주지는 못한다. JDK 문서도 이 예외에 절대적으로 의존해 정확성을 보장하지 말라고 명시한다("fail-fast 동작은 버그를 조기에 발견하기 위한 것으로, 정확성을 보장하지 않는다").

### Q. 순회 중 list.remove(item) 대신 iterator.remove()를 써야 안전한 이유는?
OpenJDK 25의 `ArrayList.remove()`로 요소를 제거하면 리스트의 `modCount`가 증가한다. 해당 반복자에서 다음 `next()`를 호출하면 이 차이를 검사한다. 반복자의 `remove()`로 직전에 반환한 요소를 지우면 커서와 기대 수정 횟수도 같이 갱신해 순회를 이어갈 수 있다. 제거 지원 여부는 반복자마다 확인한다.

### Q. Iterable과 Iterator를 굳이 두 인터페이스로 분리한 설계 의도는?
하나의 컬렉션 객체에 대해 동시에 여러 개의 독립적인 순회가 진행될 수 있어야 하기 때문이다. 표준 컬렉션에서는 실제 순회 위치를 새 `Iterator`에 분리해 중첩 순회를 지원한다. `Iterable` 인터페이스 자체가 구현체의 무상태성이나 매 호출마다 새 반복자 생성을 강제하는 것은 아니며, 일회성 데이터 소스라면 재순회 제약을 문서화해야 한다. 만약 하나의 인터페이스로 합쳐 컬렉션 자체가 현재 위치를 들고 있었다면, 같은 리스트를 중첩 for-each로 두 번 순회하는 것 자체가 불가능했을 것이다.

### Q. 같은 `Iterable`로 다시 for-each를 시작하면 항상 첫 원소부터 읽는가?
표준 `List`에서는 새 순회가 첫 원소에서 시작한다. 반면 `var cursor = List.of("A", "B").iterator();` 뒤에 `Iterable<String> once = () -> cursor;`로 만든 구현은 매번 같은 반복자를 반환한다. 첫 for-each가 `A`를 읽고 `break`하면 두 번째 for-each의 첫 값은 `B`다. 한 번만 읽을 수 있는 소스를 공개할 때는 재순회 가능 여부를 호출자에게 알려 준다.

### Q. ListIterator가 일반 Iterator보다 제공하는 기능이 왜 List에만 한정되는가?
`ListIterator`는 원소 사이의 위치를 유지하므로 역방향 탐색과 다음·이전 인덱스 조회를 지원한다. `Set`이나 `Queue`에도 순회 순서는 있을 수 있지만 `List`처럼 인덱스로 원소 위치를 다루는 계약은 없다.

### Q. Iterable을 구현한 커스텀 클래스를 Stream API와 연결하려면 어떻게 해야 하는가?
`Iterable`에서 순차 스트림을 만들 때는 먼저 `spliterator()`를 얻는다. Java 8의 기본 구현은 이 시점에 반복자를 얻으며 정확한 전체 크기나 순서 특성을 선언하지 않는다. 예를 들어 문자열 목록을 `Iterable`로 받았다면 다음처럼 순차 스트림에 연결한다.

```java
Iterable<String> names = Arrays.asList("A", "B");
var cursor = names.spliterator();
var stream = java.util.stream.StreamSupport.stream(cursor, false);
System.out.println(stream.count()); // 2
```

`ArrayList.spliterator()`는 처음 순회하거나 분할하는 등 사용할 때 범위를 고정할 수 있어, 생성 뒤 최초 사용 전 변경이 결과에 반영될 수 있다. 바인딩 시점과 분할 성능은 각 `Spliterator`의 계약에서 확인한다.

### Q. Iterator.remove는 next와 어떤 순서로 호출해야 하는가?
A. 지원하는 반복자에서도 remove는 직전 next로 반환한 요소에 대해 한 번만 허용된다. next 이전이나 연속 두 번째 remove는 IllegalStateException 대상이다. `forEachRemaining`의 콜백 안에서 remove를 호출하거나 예외가 난 뒤 같은 반복자로 이어 처리하는 동작은 일반 Iterator 계약상 정의되지 않는다. 삭제와 복구가 필요하면 next/remove를 직접 제어하는 루프를 쓴다.

### Q. Iterable이면 향상된 for문이 자원도 자동으로 닫는가?
A. 파일이나 DB 커서를 순회할 때는 자원을 `try-with-resources`에서 관리해 `break`나 예외로 벗어나도 닫히게 한다. 향상된 `for`는 반복자를 얻어 순회할 뿐 `close()`까지 호출하지 않는다.

## 관련 개념
- [컬렉션 동기화](../컬렉션과%20스트림/컬렉션%20동기화.md)
- [ConcurrentHashMap](../컬렉션과%20스트림/ConcurrentHashMap.md)
- [Stream API](../컬렉션과%20스트림/Stream%20API.md)
- [ArrayList와 LinkedList](../컬렉션과%20스트림/ArrayList와%20LinkedList.md)

## 참고 자료

- [Iterable API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Iterable.html) — Java SE 25 iterator·spliterator 기본 계약.
- [Iterator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html) — Java SE 25 선택적 remove와 forEachRemaining 중 변경의 미정의 경계.
- [Java SE 25 ListIterator](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListIterator.html) — 커서의 위치와 마지막으로 반환한 원소를 수정하는 계약.
- [OpenJDK jdk-25+36 ArrayList](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/ArrayList.java) — `Itr`의 커서, `expectedModCount`, `hasNext()` 및 `remove()` 경로.
- [ArrayList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html) — Java SE 25 fail-fast의 최선 노력 성격과 지연 바인딩 spliterator.
- [Java SE 25 Collection.removeIf](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate)) — 조건 검사 예외 전파 및 기본 구현의 원소별 삭제.
- [CopyOnWriteArrayList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html) — Java SE 25 스냅샷 반복자.
- [JLS 25 §14.14.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.14.2) — Iterable·배열의 향상된 for 변환과 자원 종료의 구분.
