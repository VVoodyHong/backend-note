---
category: "Java/언어 핵심"
tags: ["java", "equals", "hashcode", "객체지향", "컬렉션"]
updated: 2026-12-01
---

# equals와 hashCode

## 핵심 정의
`HashMap`에서 키를 찾을 때는 먼저 `hashCode()`로 살펴볼 위치를 정하고, 그 위치의 키를 `equals()`로 비교한다. 따라서 `equals()`로 동등하다고 판단하는 객체는 같은 해시값을 내야 한다.

두 메서드는 `Object`에 정의되어 있다. `Object.equals()`의 기본은 참조 동일성(reference equality, `==`)이고, 값으로 비교하는 것은 논리적 동등성(logical equality)이다. 기본 `hashCode()`는 내용 기반 비교를 제공하지 않으며 서로 다른 객체에 다른 값이나 메모리 주소를 보장하지 않는다.

값 동등성으로 `equals()`를 재정의(override)하면 상속한 `hashCode()`가 그 기준을 지키는지 확인한다. 참조 동일성을 쓰려면 두 메서드를 상속해도 된다. `hashCode()`만 재정의해도 일관성과 동등성 계약을 지키면 허용된다.

## 동작 원리 / 구조
`Object` 명세는 `equals`-`hashCode` 계약(contract)을 정의한다.

- **equals 계약**: 반사성(reflexive), 대칭성(symmetric), 추이성(transitive), 일관성(consistent), `null`과 비교 시 `false`.
- **hashCode 계약**: `equals()`가 `true`인 두 객체는 반드시 같은 `hashCode()`를 반환해야 한다(역은 성립하지 않아도 됨, 즉 해시 충돌은 허용).

```java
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

위 `Point` 구현에서 `p`와 `q`를 각각 `new Point(2, 3)`으로 생성하고 `map.put(p, "좌표")`를 호출한다고 하자.

| 이어서 실행한 연산 | 맵에서 확인하는 것 | 결과 |
|---|---|---|
| `map.get(q)` | 같은 해시와 `q.equals(p)` | `"좌표"` 반환, 크기 1 |
| `map.put(q, "갱신")` | 이미 동등한 키가 있음 | 기존 값을 `"갱신"`으로 교체, 크기 1 |
| `map.get(new Point(2, 4))` | 좌표가 같은 키를 찾지 못함 | `null` 반환, 크기 1 |

동등한 새 객체로도 저장된 값을 찾는다. 해시가 같은 서로 다른 키는 동등성 검사에서 구별한다.

## 실무 관점
- IDE 자동 생성이나 `Objects.equals()` / `Objects.hash()`를 활용해 실수를 줄인다. 직접 구현 시 `null` 체크와 타입 체크(`instanceof`) 순서를 놓치기 쉽다.
- 가변 필드를 `HashMap`/`HashSet`의 키로 사용하는 객체에서 equals/hashCode 대상 필드로 넣으면, 저장 후 필드 값이 바뀌었을 때 해당 원소를 다시 찾을 수 없는 문제가 발생한다. 키로 쓰이는 객체는 불변으로 설계하는 것이 안전하다.
- JPA 엔티티(entity)의 equals/hashCode 구현은 특히 까다롭다. 프록시(proxy) 객체 비교, 식별자(id)가 아직 없는 신규 엔티티(transient) 비교 문제 때문에 ORM의 프록시 동작에 맞는 타입 검사·접근자를 사용하고 안정적인 비즈니스 키(business key) 등으로 동등성 기준을 정한다. Hibernate 7.1은 프록시를 고려해 instanceof 및 접근자 사용을 안내하므로 단순 getClass 비교로 치환하지 않는다. 모든 필드를 넣거나 IDE가 생성한 기본 코드를 그대로 쓰면 컬렉션에서 예기치 않은 동작이 나온다.
- `equals()`를 재정의하면서 `hashCode()`를 빼먹는 실수는 흔한 버그 패턴이다. 정적 분석 도구(lint)나 IDE 경고로 걸러진다.
- 상속 구조에서 하위 클래스가 필드를 추가하며 `equals()`를 재정의하면 대칭성이나 추이성이 깨지기 쉽다. `getClass()` 비교 대신 `instanceof`를 쓰면 상위-하위 클래스 간 비교에서 계약 위반이 생길 수 있으므로, 상속보다는 컴포지션(composition)으로 값 객체를 설계하는 편이 안전하다.

## 심화 Q&A

### Q. `equals()`만 재정의하고 `hashCode()`를 재정의하지 않으면 실제로 어떤 문제가 생기는가?
논리적으로 동등한 두 객체가 서로 다른 hashCode()를 반환할 수 있어 `HashMap`/`HashSet`에서 다른 버킷에 저장된다. `set.contains(equal객체)`가 `false`를 반환하거나, `map.get(equal키)`가 `null`을 반환하는 등 컬렉션 조회가 실패한다. 컴파일 오류가 아니라 런타임 로직 오류이므로 발견이 늦어질 수 있다.

### Q. `instanceof` 비교와 `getClass()` 비교 중 어떤 것을 써야 하는가?
값이 같아도 런타임 클래스가 다르면 별개의 값으로 취급할 때는 `null` 검사 후 `getClass()`를 비교한다. 프록시처럼 하위 타입까지 비교해야 하면 `instanceof`를 쓸 수 있다. 이 경우 상위 클래스가 하위 인스턴스를 받아들이고 하위 클래스가 추가 필드나 타입 제한을 요구하면 두 방향의 `equals()` 결과가 달라진다. 상속이 필요 없는 값 객체를 `final` 클래스로 만들면 이 경계가 단순해진다.

### Q. `equals()`가 `true`이면 `hashCode()`가 반드시 같아야 하지만, 역은 성립하지 않아도 되는 이유는?
위 `Point`의 `Objects.hash(x, y)`에서 `(0, 31)`과 `(1, 0)`은 모두 992를 반환한다. 그래도 두 좌표의 `equals()`는 거짓이므로 맵에 차례로 넣으면 크기는 2이고 각 값도 따로 조회된다. 해시는 비교할 후보를 좁히고, 후보가 실제로 같은 키인지는 동등성 비교가 가린다.

충돌이 한 버킷에 몰리면 후보를 확인하는 비용이 커진다. [[HashMap 내부 구조#충돌 처리|OpenJDK의 트리 버킷]]에서도 해시가 같고 키 간 순서를 정할 수 없으면 여러 가지를 탐색할 수 있다.

### Q. JPA 엔티티에서 필드 전체 기반 equals/hashCode를 쓰면 왜 위험한가?
지연 로딩(lazy loading) 프록시와 비교할 때 프록시 클래스와 실제 엔티티 클래스가 달라 `getClass()` 비교가 깨지고, 아직 영속화되지 않아 식별자가 `null`인 두 신규 엔티티가 필드 값이 같다는 이유로 동등하다고 판단될 수 있다. 또한 엔티티를 `Set`에 넣은 뒤 변경 가능한 필드 값이 바뀌면 해시 버킷 불일치로 해당 엔티티를 찾지 못하게 된다. 그래서 비즈니스 키나 UUID 같은 불변 식별자 기반 구현이 권장된다.

### Q. `Objects.hash(a, b, c)`와 직접 `31 * result + field` 방식의 차이와 트레이드오프는?
`Objects.hash()`는 내부적으로 배열을 생성하고 `Arrays.hashCode()`를 호출하므로 가독성은 좋지만 가변 인자 배열·박싱이 필요할 수 있어(JIT 할당 제거 가능), 미세한 오버헤드가 있다. 직접 `31`을 곱하며 누적하는 방식은 할당이 없어 성능에 민감한 코드(예: 대량의 캐시 키 생성)에서 유리하다. 일반적인 도메인 객체에는 `Objects.hash()`로 충분하다.

### Q. `record`가 자동 생성하는 equals/hashCode와 직접 작성한 구현의 차이는?
자동 생성된 `equals()`는 같은 record 타입의 컴포넌트 필드들을 비교하고, `hashCode()`도 그 필드들을 사용한다. 예를 들어 `record Key(int[] ids)`를 두 번 만들어 각각 새 배열 `[1, 2]`를 넘기면 두 키의 기본 `equals()`는 `false`다. 배열은 기본적으로 참조를 비교한다. [[Record#Q. 자동 equals는 컴포넌트 접근자의 반환값을 비교하는가?|배열을 방어적으로 복사한 record]]에서 입력을 보호하는 일과 값 동등성을 정의하는 일이 어떻게 다른지 확인할 수 있다.

### Q. BigDecimal을 키로 쓰면 HashSet과 TreeSet의 중복 판단이 같은가?
A. `new BigDecimal("1.0")`과 `new BigDecimal("1.00")`는 compareTo로는 같지만 equals는 scale도 보므로 다르다. 따라서 `HashSet`에는 둘 다 남고 자연 순서의 `TreeSet`에는 하나만 남는다. `1.0`만 든 `TreeSet`과 `1.00`만 든 `HashSet`을 비교하면 `tree.equals(hash)`는 `true`, `hash.equals(tree)`는 `false`가 될 수 있다. 비교 순서와 `equals`가 어긋나면 집합의 대칭성에도 영향을 준다. 금액·측정값의 scale을 업무상 구분할지 먼저 정한 뒤 키 정규화와 동등성 기준을 일치시킨다. 자료구조 교체만으로 중복 제거 결과가 바뀔 수 있다.

### Q. Objects.hash(x)는 Objects.hashCode(x)와 같은가?
A. 한 값의 해시를 그대로 위임하려면 `Objects.hashCode(x)`를 쓴다. `x`가 `null`이면 0이다. `Objects.hash(...)`는 가변 인자로 받은 값들을 배열 해시로 합성한다. `x`의 타입이 `Object[]`라면 `Objects.hash(x)`는 그 배열의 원소들을 인자로 받는다. 배열 내용으로 equals를 구현했다면 hashCode도 `Arrays.hashCode`·중첩 배열은 `Arrays.deepHashCode` 등 같은 비교 기준을 사용한다.

## 관련 개념
- [불변 객체](불변%20객체.md)
- [Record](Record.md)
- [String과 String Pool](String과%20String%20Pool.md)

## 참고 자료

- [Java SE 25 Object](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html) — `equals`의 동등성, 동등한 객체의 동일 해시, 동일 객체의 호출 간 일관성 계약.
- [OpenJDK 25 HashMap.getNode](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/java/util/HashMap.java#L574-L590) — 엔트리 해시, 참조 동일성, `equals` 비교 순서.
- [Java SE 25 Objects](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html) — 가변 인자 hash·단일 객체 hashCode·equals의 구분.
- [Hibernate ORM 7.1 Introduction](https://docs.hibernate.org/orm/7.1/introduction/html_single/) — 3.24 equals/hashCode·프록시와 비즈니스 키.
- [Java SE 25 TreeSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html) — 비교 순서와 `equals`의 불일치가 집합 계약에 미치는 영향.
- [Java SE 25 BigDecimal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html) — 자연 순서와 equals의 불일치.
- [Java SE 25 Arrays](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html) — 배열 동등성과 대응 해시 계약.
