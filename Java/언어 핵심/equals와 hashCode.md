---
category: "Java/언어 핵심"
tags: ["java", "equals", "hashcode", "객체지향", "컬렉션"]
updated: 2026-12-20
---

# equals와 hashCode

## 핵심 정의
`equals()`는 두 객체가 동등한지 판단한다. `HashMap`은 `hashCode()`로 [[#Q. 동등한 키가 같은 버킷에 있어도 조회에 실패할 수 있는가?|후보를 좁힌 뒤]] 키의 동등성을 확인한다.

## 동작 원리 / 구조
`p`와 `q`를 각각 `new Point(2, 3)`으로 만들면 참조 동일성 비교인 `p == q`는 `false`다. 아래 `Point` 구현은 좌표 `x`, `y`의 값 동등성(logical equality)을 정의하므로 `p.equals(q)`는 `true`이고 두 해시값도 같다. `map.put(p, "좌표")`로 `p`를 먼저 `HashMap`에 저장한다.

| 이어서 호출 | 반환값 | `map.get(p)` |
|---|---|---|
| `map.get(q)` | `"좌표"` | `"좌표"` |
| `map.put(q, "갱신")` | `"좌표"` | `"갱신"` |
| `map.get(new Point(2, 4))` | `null` | `"갱신"` |

두 번째 호출은 `q.equals(p)`가 참이므로 같은 키의 값을 바꾼다. `put()`이 반환하는 값은 **교체 전의 값**이다. 세 호출 내내 맵 크기는 1이고 좌표 `(2, 4)`에 해당하는 키는 없다.

`Object`는 두 메서드의 기본 구현을 제공한다. `Object.equals()`의 기본 기준은 참조 동일성(reference equality)이다. 기본 해시값은 서로 다른 객체끼리 겹칠 수 있고, 해시값과 메모리 주소의 관계는 구현에 달려 있다.

값 동등성으로 `equals()`를 재정의(override)하면 상속한 `hashCode()`가 계약을 지키는지 확인한다. 참조 동일성을 쓰면 두 기본 구현을 상속할 수 있다. `hashCode()`만 재정의하는 경우에도 일관성과 동등성 계약을 지킨다.

- **equals 계약**: 반사성(reflexive), 대칭성(symmetric), 추이성(transitive), 일관성(consistent), `null`과 비교 시 `false`.
- **hashCode 계약**: `equals()`가 `true`인 두 객체는 반드시 같은 `hashCode()`를 반환해야 한다(역은 성립하지 않아도 됨, 즉 해시 충돌은 허용).

Java 16 이상 JShell에서 아래 `Point`를 선언한다. `equals(Object)` 안에서 `instanceof` 타입 패턴으로 `Point`인지 검사한다.

```java
import java.util.Objects;

public final class Point {
    private final int x, y;

    public Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}
```

OpenJDK의 `HashMap`은 해시로 버킷을 고르고 엔트리의 해시를 확인한 뒤, 같은 참조이거나 `equals()`가 참인 키를 찾는다. 동등한 키가 서로 다른 해시를 반환하면 같은 버킷 번호로 우연히 모이더라도 일치하는 엔트리를 찾지 못할 수 있다.

우선 위 `Point`로 다음 세 호출을 비교한다. 이번 실험에서는 `p`만 저장하고 `q`로 값을 갱신하지 않는다. `equals(Object)`를 재정의한 이 버전의 출력은 차례로 `true`, `true`, `좌표`다.

```java
var p = new Point(2, 3);
var q = new Point(2, 3);
var map = new HashMap<Point, String>();
map.put(p, "좌표");
System.out.println(p.equals(q));
System.out.println(p.equals((Object) q));
System.out.println(map.get(q));
```

이번에는 `Point` 클래스에서 `@Override`를 포함한 `equals(Object)` 전체를 아래 메서드로 바꾼다. `hashCode()`는 그대로 둔다. 바꾼 클래스를 다시 선언하고 위 코드를 `p`와 `q` 생성부터 다시 실행한다.

```java
public boolean equals(Point p) {
    return p != null && x == p.x && y == p.y;
}
```

첫 실행은 `equals(Object)`를 재정의했고 두 번째는 `equals(Point)`를 오버로드했다. 컴파일러는 오버로드를 고를 때 인자 표현식의 타입을 본다.

<details>
<summary>같은 <code>q</code>를 넘긴 세 호출 중 두 번째 실행에서 결과가 바뀌는 것은?</summary>
<p><code>p.equals(q)</code>만 여전히 <code>true</code>다. <code>p.equals((Object) q)</code>는 <code>false</code>, <code>map.get(q)</code>는 <code>null</code>이 된다.</p>
<p>뒤의 두 호출은 상속한 <code>Object.equals(Object)</code>로 참조를 비교한다. 좌표가 같아도 <code>p</code>와 <code>q</code>는 서로 다른 객체다.</p>
</details>

`equals(Point)`에 `@Override`를 붙이면 컴파일 오류로 이 실수를 발견할 수 있다.

## 실무 관점
- `new Point(2, 3)`으로 만든 `p`와 `q`에 대해 `p.equals(q)`와 `q.equals(p)`를 모두 확인한다. 두 결과가 참이면 해시값도 같아야 한다. `p`로 저장한 항목이 `q`로 조회되는지까지 검사한다.
- IDE가 두 메서드를 생성했더라도 비교할 필드는 직접 고른다. 하위 클래스에서만 필드를 더 비교하면 [[#Q. `instanceof`와 `getClass()` 중 어느 쪽으로 비교할까?|비교 방향에 따라 결과가 달라질 수 있다]]. 두 타입을 따로 두고 한쪽을 다른 쪽의 필드로 담는 방법도 있다.
- **JPA 엔티티**는 [[#Q. JPA 엔티티의 모든 필드를 동등성 비교에 쓰면 어떤 문제가 생기는가?|저장 전 식별자가 없는 경우]]와 프록시를 통해 읽은 경우를 나눠 본다. Hibernate 7.1은 프록시를 고려해 `instanceof`와 접근자를 쓰도록 안내한다.

### 맵에 저장한 키의 좌표를 바꾸면

[[#동작 원리 / 구조|처음의 Point 클래스]]로 돌아가 `equals(Object)`와 `hashCode()`를 유지한다. `y`만 가변으로 바꾸려면 `private final int x, y;` 한 줄을 아래 세 줄로 교체하고 클래스를 다시 선언한다.

```java
private final int x;
private int y;
void setY(int value) { y = value; }
```

두 실험 모두 새 `HashMap`에 `p = new Point(2, 3)`을 키로, `"좌표"`를 값으로 저장한다. `p.setY(4)`를 호출하는 시점만 바꿨다. JDK 25·27에서 맵 크기는 두 경우 모두 1이었다.

| `y`를 바꾼 때 | 순회에서 본 키 | `map.get(p)` |
|---|---|---|
| 맵에 둔 채 수정 | `(2, 4)` | `null` |
| 제거한 뒤 수정하고 재삽입 | `(2, 4)` | `"좌표"` |

첫 경우에는 엔트리가 저장 당시의 해시를 보유하고 조회는 수정된 `p`의 해시를 사용한다. `Map`은 저장 중 동등성에 영향을 주는 변경의 동작을 규정하지 않는다. 키로 쓰는 좌표는 불변으로 두거나 기존 키를 제거한 다음 수정하고 다시 넣는다.

재삽입 뒤 `map.get(p)`는 되는데 `map.get(new Point(2, 4))`만 `null`이면 비교 메서드도 확인한다. 앞서 실험한 `equals(Point)`만 남겨 뒀다면 새 점을 원래 점과 다른 키로 본다.

## 심화 Q&A

### Q. 동등한 키가 같은 버킷에 있어도 조회에 실패할 수 있는가?
아래 `HashMap`은 같은 버킷 안에서도 해시가 다르면 `equals()`를 호출하지 않는다. 값 기준으로 `equals()`만 재정의하고 `Object.hashCode()`를 물려받으면 동등한 키가 다른 해시를 반환해 계약을 어길 수 있다.

JBR 25와 Oracle JDK 27에서 서로 동등한 세 키의 해시를 일부러 `1`, `17`, `1`로 지정했다. 16칸 `HashMap`에서 세 키 모두 버킷 1을 가리킨다. 첫 키로 `"좌표"`를 저장하고 나머지 두 키로 조회했다.

- 두 번째 키의 해시 `17`은 저장된 `1`과 달랐다. 맵은 `equals()`를 호출하지 않고 `null`을 반환했다.
- 세 번째 키는 해시가 같았다. 맵은 `equals()`를 한 번 호출하고 `"좌표"`를 반환했다.

### Q. `instanceof`와 `getClass()` 중 어느 쪽으로 비교할까?
런타임 클래스까지 같아야 한다면 `null` 검사 후 `getClass()`를 비교한다. 프록시처럼 하위 타입까지 받아들이려면 `instanceof`를 쓸 수 있다.

하위 타입까지 허용했다면 `a.equals(b)`와 `b.equals(a)`를 모두 확인한다. 상위 클래스는 하위 인스턴스를 받아들이는데 하위 클래스만 추가 필드나 특정 타입을 요구하면 대칭성이 깨진다. 상속이 필요 없는 값 객체는 `final` 클래스로 이 문제를 피할 수 있다.

### Q. 해시가 992인 두 좌표는 같은 키인가?
해시가 992로 같아도 `(0, 31)`과 `(1, 0)`은 서로 다른 키다. 위 `Point`의 `Objects.hash(x, y)`가 같은 값을 반환해도 좌표를 비교하는 `equals()`는 거짓이다. 맵에 차례로 넣으면 크기는 2이고 각 값도 따로 조회된다.

충돌이 한 버킷에 몰리면 후보를 확인하는 비용이 커진다. [[HashMap 내부 구조#충돌 처리|OpenJDK의 트리 버킷]]에서도 해시가 같고 키 간 순서를 정할 수 없으면 여러 가지를 탐색할 수 있다.

### Q. JPA 엔티티의 모든 필드를 동등성 비교에 쓰면 어떤 문제가 생기는가?
아직 식별자가 `null`인 두 신규 엔티티가 나머지 필드까지 같으면 서로 다른 대상을 하나로 취급할 수 있다. `HashSet`에 넣은 뒤 변경 가능한 필드 때문에 해시가 달라지면 같은 엔티티를 다시 찾지 못할 수도 있다.

엔티티의 생명주기 동안 바뀌지 않는 비즈니스 키나 생성할 때 부여한 UUID처럼 안정적인 기준을 선택한다.

### Q. `Objects.hash(x, y)`는 직접 계산할 때보다 무엇을 더 만드는가?
두 `int`를 넘기는 `Objects.hash(x, y)`에서는 호출하는 쪽이 값을 박싱해 배열로 전달한다. JDK 25·27의 `javap -c`에서 `anewarray` 한 번과 `Integer.valueOf` 두 번을 볼 수 있다. 기존 `Object[]`를 쓰는 `Objects.hash(values)`는 그 배열에 `Arrays.hashCode()`를 적용한다.

두 좌표에서는 `31 * (31 + x) + y`도 같은 결과를 낸다. `(0, 31)`의 해시는 어느 쪽이든 `992`다. 직접 계산하면 가변 인자 배열과 박싱이 필요 없지만 JIT도 일부 호출에서 할당을 제거할 수 있다. 해시 계산이 병목일 때 두 방법을 측정해 비교한다.

### Q. `record` 키에 배열을 넣으면 내용도 비교할까?
기본 `equals()`는 배열 참조를 비교한다. `record Key(int[] ids)`에 각각 새 배열 `[1, 2]`를 넘겨 만든 두 키는 동등하지 않다. 내용으로 비교하려면 `equals()`와 `hashCode()`를 함께 정의한다. [[Record#Q. 자동 equals는 컴포넌트 접근자의 반환값을 비교하는가?|배열을 방어적으로 복사한 레코드]]에서 복사와 동등성을 구분해 볼 수 있다.

### Q. BigDecimal을 키로 쓰면 HashSet과 TreeSet의 중복 판단이 같은가?
`1.0`과 `1.00`을 넣으면 자연 순서를 쓰는 `TreeSet`에는 하나, `HashSet`에는 둘이 남는다. `BigDecimal`의 자연 순서는 두 값을 같은 수로 보지만 `equals()`는 소수 자릿수를 나타내는 `scale`도 비교한다.

이번에는 **각 집합에 하나씩만** 넣었다. `tree`에는 `new BigDecimal("1.0")`, `hash`에는 `new BigDecimal("1.00")`이 있다. JBR 25와 Oracle JDK 27에서 방향을 바꿔 비교했다.

| 호출 | 왼쪽 집합이 찾는 항목 | 결과 |
|---|---|---|
| `tree.equals(hash)` | 자연 순서로 `1.00` 검색 | `true` |
| `hash.equals(tree)` | 해시와 동등성으로 `1.0` 검색 | `false` |

순서와 `equals()`가 어긋나면 집합 비교의 대칭성도 깨질 수 있다. 금액에서 소수 자릿수 차이를 구분할지 먼저 정하고, 키의 정규화와 비교 기준을 맞춘다.

### Q. Objects.hash(x)는 Objects.hashCode(x)와 같은가?
`Integer x = 42;`이면 `Objects.hashCode(x)`는 42, `Objects.hash(x)`는 73이다. 전자는 값의 `hashCode()`를 호출하거나 `null`이면 0을 돌려준다. 후자는 가변인자를 배열로 묶어 해시를 계산하므로 한 값에도 `31 + 42`가 적용된다.

`x`의 선언 타입이 `Object[]`라면 `Objects.hash(x)`는 그 배열의 원소들을 인자로 받는다. 배열 내용으로 동등성을 정의할 때는 `Arrays.hashCode()`, 중첩 배열을 깊게 비교한다면 `Arrays.deepHashCode()`로 기준을 맞춘다.

## 관련 개념
- [불변 객체](불변%20객체.md)
- [Record](Record.md)
- [String과 String Pool](String과%20String%20Pool.md)

## 참고 자료

- [Java SE 25 Object](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html) — `equals`의 동등성, 동등한 객체의 동일 해시, 동일 객체의 호출 간 일관성 계약.
- [Java SE 25 JLS §8.4.9](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.9) — 인자의 컴파일 타임 타입에 따른 오버로드 선택.
- [OpenJDK 25 HashMap.getNode](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/HashMap.java#L574-L590) — 엔트리 해시, 참조 동일성, `equals` 비교 순서.
- [Java SE 25 Map](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html) — 맵에 저장된 키의 동등성이 바뀌는 경우의 계약 범위.
- [Java SE 25 Objects](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html) — 가변 인자 hash·단일 객체 hashCode·equals의 구분.
- [Hibernate ORM 7.1 Introduction](https://docs.hibernate.org/orm/7.1/introduction/html_single/) — 3.24 equals/hashCode·프록시와 비즈니스 키.
- [Java SE 25 TreeSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html) — 비교 순서와 `equals`의 불일치가 집합 계약에 미치는 영향.
- [Java SE 25 BigDecimal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html) — 자연 순서와 equals의 불일치.
- [Java SE 25 Arrays](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html) — 배열 동등성과 대응 해시 계약.
- [Java SE 25 HashMap.put](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html#put(K,V)) — 동등한 키로 값을 교체할 때 이전 값 반환.
