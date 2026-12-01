---
category: "Java/언어 심화"
tags: ["java", "comparable", "comparator", "정렬", "컬렉션"]
updated: 2026-12-01
---

# Comparable과 Comparator

## 핵심 정의
정렬할 때 기본 순서를 타입 자체에 담으려면 `Comparable<T>`의 `compareTo()`를 구현한다. 이 기준을 자연 순서(natural ordering)라고 한다.

같은 값도 사용 위치에 따라 다른 순서가 필요하다. `Comparator<T>`의 `compare(a, b)`에 별도 기준을 담으면, 같은 타입의 목록을 화면에 따라 이름순이나 점수순으로 정렬할 수 있다.

## 동작 원리 / 구조
```java
public class Employee implements Comparable<Employee> {
    private final String name;
    private final int salary;
    private final String department;
    private final String middleName;

    public Employee(String name, int salary, String department, String middleName) {
        this.name = name;
        this.salary = salary;
        this.department = department;
        this.middleName = middleName;
    }
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public int getSalary() { return salary; }
    public String getMiddleName() { return middleName; }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary); // 연봉 오름차순이 자연 순서
    }
}
```

`Collections.sort()`, `Arrays.sort()`, `TreeMap`/`TreeSet`은 별도 `Comparator`가 없으면 `Comparable.compareTo()`를 기본 정렬 기준으로 사용한다.

`Comparator`는 정적/기본 메서드 조합으로 복잡한 다중 조건 정렬을 선언적으로 구성할 수 있다(Java 8 `Comparator` 인터페이스 개편).

```java
Comparator<Employee> byDeptThenSalaryDesc =
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(Comparator.comparingInt(Employee::getSalary).reversed());

var employees = new ArrayList<>(List.of(
        new Employee("수진", 5000, "영업", null),
        new Employee("지수", 4000, "개발", null),
        new Employee("민수", 5000, "개발", null)));
employees.sort(byDeptThenSalaryDesc);
System.out.println(employees.stream().map(Employee::getName).toList());
// [민수, 지수, 수진]
```

자연 순서는 연봉만 비교하고, `byDeptThenSalaryDesc`는 부서 이름을 먼저 비교한 뒤 같은 부서에서만 연봉을 내림차순으로 비교한다. `List.sort`는 두 직원의 비교 결과가 `0`이어도 둘 다 남긴다. `TreeSet`은 그 비교 결과를 중복 판단에도 사용한다.

`compareTo`/`compare`는 계약에 따라 음수/0/양수를 반환하며, 절대적인 크기가 아니라 부호(sign)만 의미를 가진다. `a.compareTo(b) < 0`은 "a가 b보다 앞선다"는 뜻이다. 부호의 반대칭성, 추이성, `compare(a,b)==0`일 때 제3의 값과 비교한 부호가 같다는 조건도 지켜야 한다.

### 비교 결과가 0인 직원을 목록과 집합에 넣기

위 직원 가운데 수진과 민수만, 수진을 먼저 넣는다고 하자. 두 사람의 연봉은 모두 5000이다. 연봉만 비교하는 위 `compareTo`를 쓰면 다음 결과가 나온다.

| 같은 두 직원을 넣은 위치 | 비교 결과가 0일 때 | 남는 직원 수 |
|---|---|---:|
| `List`에 추가한 뒤 자연 순서로 정렬 | 두 직원의 기존 순서를 유지 | 2 |
| 자연 순서의 `TreeSet`에 차례로 추가 | 두 번째 `add`가 `false` 반환 | 1 |

같은 연봉의 직원들을 집합에서도 구분해야 한다면 비교의 마지막 기준에 고유한 직원 ID를 둔다.

## 실무 관점
- 도메인 객체가 명확한 하나의 기본 정렬 기준(예: 날짜, ID)을 가진다면 `Comparable`을 구현해 `TreeSet`/`TreeMap`, `Collections.sort(list)`에서 별도 인자 없이 정렬되게 한다. 상황마다 다른 기준으로 정렬해야 한다면(관리자 화면에서는 이름순, 리포트에서는 매출순) `Comparator`를 그때그때 생성해서 넘긴다.
- `compareTo`의 결과와 `equals()`의 결과는 반드시 일관되어야 한다는 강제 규칙은 없지만, "일관성 있게 만드는 것을 강력히 권장"한다(`compareTo`가 0이면 `equals`도 `true`). 이 일관성이 깨지면 `TreeSet`/`TreeMap`은 `equals()`가 아니라 `compareTo() == 0`을 기준으로 중복을 판단하므로, `equals()`로는 다른 객체인데 `TreeSet`에 넣으면 하나만 남는 혼란스러운 상황이 생긴다.
- `int` 연봉을 `Comparator.comparing`으로 비교하면 참조형 키로 박싱한다. `comparingInt`는 기본형 키를 직접 비교한다. `long`과 `double`에도 각각 `comparingLong`, `comparingDouble`이 있다. 이미 저장된 `Integer`를 반환하는 getter는 그 참조를 쓴다. 캐시와 JIT가 실제 할당량을 바꿀 수 있으므로 성능 차이는 측정한다.
- 뺄셈으로 `compare`를 구현하는 `(a, b) -> a.getValue() - b.getValue()` 패턴은 오버플로(overflow) 위험이 있다. `int` 범위 경계 근처 값에서 부호가 뒤집혀 정렬이 깨질 수 있으므로 `Integer.compare()`나 `Long.compare()`를 쓰는 것이 안전하다.

## 심화 Q&A

### Q. compareTo()가 equals()와 일관되지 않을 때 TreeSet에서 어떤 문제가 나타나는가?
`TreeSet`은 원소의 중복 여부를 `equals()`가 아니라 `compareTo() == 0`으로 판단한다. 예를 들어 이름이 다르지만 우연히 같은 정렬 키(예: 생일)를 가진 두 객체를 `TreeSet`에 넣으면, `equals()`로는 서로 다른 객체임에도 `compareTo()`가 0을 반환해 두 번째 삽입이 무시된다. `List` 기반 코드에서는 정상 동작하다가 `TreeSet`/`TreeMap`으로 자료구조를 바꾸는 순간 이런 데이터 유실이 드러나는 경우가 실무에서 흔하다.

### Q. Comparator.comparing()으로 만든 정렬 기준이 null 값을 만나면 어떻게 처리해야 하는가?
같은 직원 목록에서 중간 이름이 비어 있는 사람을 맨 뒤에 두려면 이름을 비교하는 단계에 `nullsLast`를 적용한다.

```java
Comparator<String> byName = Comparator.nullsLast(Comparator.naturalOrder());
var byMiddleName = Comparator.comparing(Employee::getMiddleName, byName);
```

이름이 `null`이면 `byName`이 뒤로 보낸다. 키 추출 결과를 자연 순서 비교기에 바로 넘기면 `NullPointerException`이 발생한다.

`Employee` 객체 자체도 `null`이면 완성한 `Comparator<Employee>`를 `Comparator.nullsLast(...)`로 한 번 더 감싼다.

### Q. thenComparing()을 여러 번 연결할 때 순서가 결과에 어떤 영향을 주는가?
`thenComparing()`은 앞 기준이 동률일 때만 적용된다. `(B,5), (A,4), (A,8)`에서 부서는 오름차순, 같은 부서의 연봉만 내림차순으로 정렬하면 `A8 → A4 → B5`다. 부서와 연봉을 모두 오름차순으로 묶은 뒤 마지막에 `reversed()`를 호출하면 부서까지 뒤집혀 `B5 → A8 → A4`가 된다.

### Q. 뺄셈 기반 compare 구현이 위험한 구체적인 사례는?
`(a, b) -> a.getValue() - b.getValue()`에서 `a.getValue()`가 `Integer.MIN_VALUE`에 가깝고 `b.getValue()`가 양수라면 뺄셈 결과가 `int` 범위를 넘어 오버플로가 나 부호가 뒤집힌다. 이 경우 실제로는 `a`가 더 작은데 `compare`가 양수를 반환해 정렬 순서가 뒤바뀌거나, 정렬 알고리즘의 비교 일관성 가정이 깨져 `IllegalArgumentException("Comparison method violates its general contract!")` 같은 런타임 예외가 발생할 수 있다(일부 정렬 구현은 발견한 계약 위반에 예외를 던질 수 있지만 모든 위반을 검출하는 검증기는 아니다).

### Q. 자연 순서를 갖는 클래스를 상속으로 확장할 때 Comparable 재정의가 왜 어려운가?
`compareTo()` 결과의 부호는 반대칭성을 지켜야 하는데, 하위 클래스가 새 필드를 추가해 비교 기준에 포함시키면 상위 타입 인스턴스와 하위 타입 인스턴스를 비교할 때 규칙이 어긋나기 쉽다(`equals()`의 상속 문제와 동일한 근본 원인). 이 때문에 값 객체를 상속 확장하며 자연 순서를 바꾸는 대신, 컴포지션(composition)으로 별도 타입을 만들거나 `Comparator`를 상황별로 정의해 쓰는 편이 안전하다.

### Q. TreeMap/TreeSet의 내부 정렬이 성능에 미치는 영향과 HashMap 대비 트레이드오프는?
`TreeMap`/`TreeSet`은 레드-블랙 트리(Red-Black Tree) 기반이라 삽입/조회/삭제가 `O(log n)`이며, `compareTo`/`compare` 호출 비용이 삽입마다 트리 높이만큼 반복된다. `HashMap`/`HashSet`은 평균 `O(1)`로 더 빠르지만 순서를 보장하지 않는다. 정렬된 순회(range query, `firstKey()`, `ceilingKey()` 등)가 필요 없다면 `HashMap`이, 항상 정렬된 상태를 유지해야 하거나 범위 검색이 필요하면 `TreeMap`이 적합하다.

### Q. nullsLast를 쓴 Comparator에 reversed를 붙이면 null은 계속 뒤에 있는가?
`nullsLast`가 붙은 오름차순 비교기 전체에 `reversed()`를 적용하면 `1, 2, null`은 `null, 2, 1` 순서가 된다. 숫자만 뒤집으려면 값 비교기에 먼저 `reverseOrder()`를 적용한 뒤 바깥을 `nullsLast`로 감싼다. 같은 세 값이 `2, 1, null`로 정렬된다.

### Q. TreeSet에 넣은 객체의 정렬 필드를 변경하면 자동으로 재배치되는가?
A. `TreeSet`에 넣은 원소의 정렬 키를 바꿔야 하면 기존 키로 제거한 뒤 새 키로 다시 삽입한다. 키만 바꾸면 트리의 위치는 그대로라 조회·삭제가 실패하거나 순서가 깨질 수 있다. 키를 불변으로 두면 위치가 바뀔 일이 없다. 비교기 자체가 외부의 가변 우선순위 설정을 읽는 경우에도 같은 문제가 생긴다.

## 관련 개념
- [equals와 hashCode](../언어%20핵심/equals와%20hashCode.md)
- [HashMap 내부 구조](../컬렉션과%20스트림/HashMap%20내부%20구조.md)
- [Stream API](../컬렉션과%20스트림/Stream%20API.md)

## 참고 자료

- [Comparable API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html) — Java SE 25 비교 계약과 equals 일관성.
- [Comparator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html) — Java SE 25 조합·null 처리·기본형 특화 비교와 역순 적용 범위.
- [Arrays API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html) — Java SE 25 sort의 선택적 계약 위반 검출.
- [TreeMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html) — Java SE 25 정렬과 로그 시간 계약.
- [Java SE 25 TreeSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html) — 비교 기반 순서·중복·검색.
- [JLS 25 §5.1.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7) — 박싱 변환과 할당 여부의 구분.
