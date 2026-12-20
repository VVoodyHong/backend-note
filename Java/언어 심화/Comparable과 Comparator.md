---
category: "Java/언어 심화"
tags: ["java", "comparable", "comparator", "정렬", "컬렉션"]
updated: 2026-12-20
---

# Comparable과 Comparator

## 핵심 정의
정렬할 때 기본 순서를 타입 자체에 담으려면 `Comparable<T>`의 `compareTo()`를 구현한다. 이 기준을 자연 순서(natural ordering)라고 한다.

같은 값도 사용 위치에 따라 다른 순서가 필요하다. `Comparator<T>`의 `compare(a, b)`에 별도 기준을 담으면, 같은 타입의 목록을 화면에 따라 이름순이나 점수순으로 정렬할 수 있다.

## 동작 원리 / 구조

직원 세 명을 연봉 오름차순으로 정렬할 수 있도록 `Employee.java`에 자연 순서를 정의한다. 아래 `compareTo()`는 `salary`만 비교한다. [[#비교 결과가 0인 직원을 목록과 집합에 넣기|연봉이 같은 수진과 민수]]가 정렬된 목록과 `TreeSet`에 각각 몇 명 남을지 생각해 보자.

```java
public class Employee implements Comparable<Employee> {
    private final String name;
    private final int salary;
    private final String department;
    private final String middleName;

    public Employee(String name, int salary,
                    String department, String middleName) {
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
        return Integer.compare(this.salary, other.salary);
    }
}
```

`Collections.sort()`, `Arrays.sort()`, `TreeMap`/`TreeSet`은 별도 `Comparator`가 없으면 `Comparable.compareTo()`를 기본 정렬 기준으로 사용한다.

`Comparator`는 정적/기본 메서드 조합으로 복잡한 다중 조건 정렬을 선언적으로 구성할 수 있다(Java 8 `Comparator` 인터페이스 개편).

화면에서는 개발 부서를 영업 부서보다 먼저 보여 주고, [[#Q. `reversed()`는 부서 순서까지 뒤집을까?|같은 부서에서만 연봉이 높은 직원을 먼저]] 보여 준다. 아래 코드를 `java.util.*`를 가져온 별도 클래스의 `main()`에 넣는다. Java 16 이상에서 실행하면 개발의 민수·지수, 영업의 수진 순으로 나온다.

```java
Comparator<Employee> bySalaryDesc =
    Comparator.comparingInt(Employee::getSalary).reversed();
Comparator<Employee> byDeptThenSalaryDesc =
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(bySalaryDesc);

var employees = new ArrayList<>(List.of(
        new Employee("수진", 5000, "영업", null),
        new Employee("지수", 4000, "개발", null),
        new Employee("민수", 5000, "개발", null)));
employees.sort(byDeptThenSalaryDesc);
System.out.println(employees.stream().map(Employee::getName).toList());
// [민수, 지수, 수진]
```

`byDeptThenSalaryDesc`는 부서 이름을 먼저 비교한 뒤 같은 부서에서만 연봉을 내림차순으로 비교한다. 이 정렬을 해도 `Employee`의 자연 순서는 연봉 오름차순 그대로다.

`compareTo`/`compare`는 계약에 따라 음수/0/양수를 반환하며, 절대적인 크기가 아니라 부호(sign)만 의미를 가진다. `a.compareTo(b) < 0`은 "a가 b보다 앞선다"는 뜻이다. 부호의 반대칭성, 추이성, `compare(a,b)==0`일 때 제3의 값과 비교한 부호가 같다는 조건도 지켜야 한다.

### 비교 결과가 0인 직원을 목록과 집합에 넣기

연봉이 5000인 수진과 민수를 **수진부터** 넣는다. `Employee.compareTo()`가 연봉만 비교하므로 두 사람의 비교 결과는 0이다. 목록을 정렬할 때와 `TreeSet`에 추가할 때 이 동률은 어떻게 처리될까?

| 같은 두 직원을 넣은 위치 | 비교 결과가 0일 때 | 남는 직원 수 |
|---|---|---:|
| `List`에 추가한 뒤 자연 순서로 정렬 | 두 직원의 기존 순서를 유지 | 2 |
| 자연 순서의 `TreeSet`에 차례로 추가 | 두 번째 `add`가 `false` 반환 | 1 |

앞의 세 명을 정렬한 `employees`에서는 민수가 수진보다 먼저 나온다. Oracle JDK 25·27에서 이 목록을 두 집합에 넣어 봤다.

- `new TreeSet<>(employees)`는 목록을 정렬한 비교기를 전달받지 않는다. 연봉 5000 중 민수만 남고 연봉 순으로 **지수·민수**가 나온다.
- `var team = new TreeSet<>(byDeptThenSalaryDesc);`로 만든 뒤 `team.addAll(employees);`를 호출하면 부서가 다른 두 직원이 모두 남아 **민수·지수·수진** 순이다.

부서와 연봉까지 같은 사람도 구분해야 한다면 마지막 비교 기준에 고유한 직원 ID를 둔다.

## 실무 관점
- 직원의 기본 순서가 연봉순이라면 `Comparable`에 둔다. 부서별로 묶어 연봉 내림차순으로 보여 주려면 `Comparator`를 넘긴다. 그 기준을 집합에도 적용하려면 목록을 정렬할 때 쓴 비교기를 `TreeSet` 생성자에도 전달한다.
- `null`이 아닌 두 직원에 대해 `compare(a, b) == 0`과 `a.equals(b)`의 결과가 같은지 검사한다. 자연 순서의 `compareTo`에도 같은 기준을 적용한다. 둘이 어긋나면 [[#Q. `TreeSet`에서 민수를 지웠는데 수진이 사라지는 이유는?|민수를 지정해 수진을 지우는 결과]]도 가능하다. `TreeMap`도 비교 결과가 0이면 같은 키로 본다.
- `int` 연봉을 `Comparator.comparing`으로 비교하면 참조형 키로 박싱한다. `comparingInt`는 기본형 키를 직접 비교한다. `long`과 `double`에도 각각 `comparingLong`, `comparingDouble`이 있다. 이미 저장된 `Integer`를 반환하는 getter는 그 참조를 쓴다. 캐시와 JIT가 실제 할당량을 바꿀 수 있으므로 성능 차이는 측정한다.
- `int`나 `long` 값은 차이를 반환하지 말고 `Integer.compare()`나 `Long.compare()`로 비교한다. [[#Q. 뺄셈 기반 compare 구현이 위험한 구체적인 사례는?|최솟값과 0을 양방향으로 뺀 결과]]를 보면 두 방향 모두 음수가 될 수 있다.

## 심화 Q&A

### Q. `TreeSet`에서 민수를 지웠는데 수진이 사라지는 이유는?
연봉순 `TreeSet`은 비교 결과가 `0`인 두 직원을 삽입·조회·삭제 모두에서 같은 원소로 본다. 수진이 먼저 들어 있어 `add(민수)`는 `false`여도 `contains(민수)`는 `true`다. `remove(민수)`로 수진이 빠지면 집합이 빈다.

직원별 갱신이 필요하면 ID로 직원을 관리하고 화면에 보여 줄 목록을 연봉순으로 정렬할 수 있다.

반대 방향도 확인해야 한다. 직원 ID로만 `equals()`와 `hashCode()`를 구현한 별도 타입에서 ID 17의 연봉 5000과 5100을 각각 저장한다고 하자. `HashSet`에는 한 항목이 남고, 연봉을 먼저 비교하는 `TreeSet`에는 두 항목이 남는다. 마지막 비교 기준에 ID를 넣어도 이미 연봉에서 순서가 갈렸으므로 같은 결과다.

### Q. 중간 이름이 `null`인 직원을 맨 뒤에 두려면?
중간 이름 비교기에 `nullsLast`를 적용한다. 앞에서 `Employee.java`와 함께 실행한 `main()` 끝에 아래 코드를 붙인다. 민수의 중간 이름은 `"담"`이고 수진은 `null`이어서 수진이 맨 뒤로 간다.

```java
Comparator<String> byName =
    Comparator.nullsLast(Comparator.naturalOrder());
var byMiddleName = Comparator.comparing(Employee::getMiddleName, byName);
var names = new ArrayList<>(List.of(
        new Employee("수진", 5000, "영업", null),
        new Employee("민수", 5000, "개발", "담")));
names.sort(byMiddleName);
System.out.println(names.stream().map(Employee::getName).toList());
// [민수, 수진]
```

`Employee::getMiddleName`이 돌려준 키가 `null`이면 `byName`이 해당 직원을 뒤로 보낸다. 그런 키를 자연 순서 비교기에 바로 넘기면 `NullPointerException`이 발생한다.

`Employee` 객체 자체도 `null`이면 완성한 `Comparator<Employee>`를 `Comparator.nullsLast(...)`로 한 번 더 감싼다.

### Q. `reversed()`는 부서 순서까지 뒤집을까?
`thenComparingInt()`로 부서와 연봉을 묶은 뒤 `reversed()`를 호출하면 두 기준이 모두 뒤집힌다. 연봉 비교기만 뒤집으면 부서 순서는 유지된다. 개발 부서의 민수·지수와 영업 부서의 수진을 다시 정렬해 보자.

| `reversed()`로 뒤집은 범위 | 정렬 결과 |
|---|---|
| 연봉 비교기만 | 민수 → 지수 → 수진 |
| 부서와 연봉을 모두 오름차순으로 묶은 비교기 | 수진 → 민수 → 지수 |

둘째 행은 `Comparator.comparing(Employee::getDepartment).thenComparingInt(Employee::getSalary).reversed()`로 만든다.

[[정렬 알고리즘 비교#간단 예시 코드 (Comparator 활용)|직원 네 명을 두 번 정렬한 예]]에서는 마지막에 적용한 기준이 우선한다.

### Q. 뺄셈 기반 compare 구현이 위험한 구체적인 사례는?
`int` 뺄셈이 오버플로하면 인자 순서를 뒤집어도 결과가 음수일 수 있다. `a = Integer.MIN_VALUE`, `b = 0`일 때 `0 - a`의 수학적 결과는 2,147,483,648이다.

| 인자 순서 | 뺄셈 결과 | 직접 비교 |
|---|---:|---:|
| `a, b` | `-2147483648` | `-1` |
| `b, a` | `-2147483648` | `1` |

직접 비교 열은 각각 `Integer.compare(a, b)`와 `Integer.compare(b, a)`의 반환값이다.

인자 순서를 뒤집으면 `Integer.compare`처럼 부호도 반대로 바뀌어야 한다. 뺄셈은 어느 쪽을 앞에 놓아도 더 작다고 나와 이 계약을 어긴다.

정렬 구현은 이 계약 위반을 발견하면 `IllegalArgumentException`을 던질 수 있다. 하지만 이 비교기로 `[a, b]`를 정렬한 JBR 25와 Oracle JDK 27에서는 예외 없이 `[b, a]`가 됐다. 정수 비교에는 `Integer.compare`나 `Long.compare`를 쓴다.

### Q. 상속한 자연 순서에 필드를 더해도 될까?
상위 타입과 비교할 때 동률인 두 객체는 제3의 객체와 비교해도 결과의 부호가 같아야 한다. ID만 비교하는 상위 타입의 객체 A와, 같은 ID에 각각 순번 1·2를 가진 하위 타입의 객체 B·C를 생각해 보자. 하위 타입끼리만 순번을 추가로 비교하면 다음처럼 어긋난다.

```text
A와 B → 0  (동률)
A와 C → 0  (동률)
B와 C → -1 (B가 먼저)
```

A와 B가 동률인데 C를 상대로 한 결과가 다르다. 새 필드가 필요한 정렬에는 별도 `Comparator`를 쓰거나, 기존 값을 필드로 담는 별도 타입을 만든다.

### Q. `HashMap`보다 `TreeMap`이 적합한 조회는?
`firstKey()`나 `ceilingKey()`처럼 키의 정렬 순서가 필요하면 `TreeMap`이 적합하다. 해시가 고르게 분산되고 일치하는 키의 값만 찾는다면 `HashMap`은 평균 `O(1)`로 조회한다.

`TreeMap`과 `TreeSet`은 삽입·조회·삭제에 `O(log n)`번의 비교가 필요할 수 있다. 첫 기준에서 자주 동률이 나오면 다음 비교기까지 실행하므로 각 비교의 비용도 확인한다.

### Q. `nullsLast` 뒤에 `reversed()`를 붙이면 `null`의 위치는?
`nullsLast`가 붙은 오름차순 비교기 전체에 `reversed()`를 적용하면 `1, 2, null`은 `null, 2, 1` 순서가 된다. 숫자만 뒤집으려면 값 비교기에 먼저 `reverseOrder()`를 적용한 뒤 바깥을 `nullsLast`로 감싼다. 같은 세 값이 `2, 1, null`로 정렬된다.

### Q. TreeSet에 넣은 객체의 정렬 필드를 변경하면 자동으로 재배치되는가?
정렬 키를 바꿔도 원소의 위치는 자동으로 바뀌지 않는다. 앞의 `Employee.salary`는 `final`이므로 이번에는 연봉을 수정할 수 있는 별도 타입을 썼다. 연봉 오름차순으로 비교하는 집합에 A 5000, B 6000, C 7000을 차례로 넣고 A를 8000으로 바꿨다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 다음처럼 달랐다.

| A의 연봉을 바꾼 방식 | 순회 순서 | `contains(A)` |
|---|---|---|
| 집합에 둔 상태에서 수정 | A 8000 → B 6000 → C 7000 | `false` |
| 제거한 뒤 수정하고 삽입 | B 6000 → C 7000 → A 8000 | `true` |

첫 행에서 A는 기존 노드에 남았는데 조회는 새 연봉의 순서를 따라갔다. 정렬 키를 불변으로 두거나 수정하기 전에 제거한다. 비교기가 외부의 가변 설정을 읽어 순서가 바뀌어도 기존 트리와 새 비교 결과가 어긋날 수 있다.

## 관련 개념
- [equals와 hashCode](../언어%20핵심/equals와%20hashCode.md)
- [HashMap 내부 구조](../컬렉션과%20스트림/HashMap%20내부%20구조.md)
- [Stream API](../컬렉션과%20스트림/Stream%20API.md)

## 참고 자료

- [Comparable API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html) — Java SE 25 비교 계약과 equals 일관성.
- [Comparator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html) — Java SE 25 조합·null 처리·기본형 특화 비교와 역순 적용 범위.
- [Arrays API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html) — Java SE 25 sort의 선택적 계약 위반 검출.
- [Java SE 25 List.sort](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#sort(java.util.Comparator)) — 비교 결과가 0인 직원 두 명이 정렬 전 순서를 유지하는 근거.
- [TreeMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html) — Java SE 25 정렬과 로그 시간 계약.
- [Java SE 25 TreeSet](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html) — 비교 기반 순서·중복·검색.
- [JLS 25 §5.1.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.7) — 박싱 변환과 할당 여부의 구분.
- [JLS 25 §15.18.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18.2) — 정수 뺄셈과 오버플로 시 결과.
