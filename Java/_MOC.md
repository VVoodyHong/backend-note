# Java

[전체 목차](../00%20-%20Index.md) · [[#주제별 노트|주제별 목록]] · [[#다른 분야와 연결|이어 읽기]]

Java로 작성한 코드가 어떤 값을 돌려주고, 여러 스레드가 그 값을 언제 공유하며, JVM이 그 과정에서 어떤 자원을 쓰는지 다룬다.

## 추천 읽기 순서

- **넣어 둔 키를 왜 찾지 못할까?** [equals와 hashCode](언어%20핵심/equals와%20hashCode.md)에서 `(2, 3)`인 키 두 개로 값을 넣어 본다. [[equals와 hashCode#맵에 저장한 키의 좌표를 바꾸면|맵에 저장한 채 한 좌표를 바꾼 뒤의 조회]]가 실패할 수 있는 이유를 [HashMap 내부 구조](컬렉션과%20스트림/HashMap%20내부%20구조.md)에서 찾고, 키의 상태를 지키는 방법은 [불변 객체](언어%20핵심/불변%20객체.md)에서 본다.
  - 키를 비교하는 기준에 따라 [[자료구조 선택 기준#같은 키의 기준부터 확인하기|1.0과 1.00을 조회한 결과]]도 달라진다. 저장한 키를 복원했다면 [[직렬화와 Serializable#복원한 레코드로 기존 맵 조회하기|기본형을 담은 레코드와 배열을 담은 레코드]]를 비교한다.
- **순회 도중 다른 스레드가 값을 추가한다면?** [Iterator와 Iterable](언어%20심화/Iterator와%20Iterable.md)에서 반복자가 보관하는 위치를 읽고, [[컬렉션 동기화#공유하는 작업에 따라 컬렉션 고르기|잠금과 스냅샷]] 중 필요한 방식을 고른다.
  - 여러 스레드가 한 맵을 갱신하면 [ConcurrentHashMap](컬렉션과%20스트림/ConcurrentHashMap.md), 나눠 처리한 결과를 마지막에 모으면 [[Stream API#Collector와 reduce|분할별 수집과 결합]]을 본다.
- **조회에 값이 없거나 조회가 실패하면 무엇을 반환할까?** [Optional](언어%20핵심/Optional.md)에서 부재와 대체 조회 시점을 보고, [Checked와 Unchecked 예외](예외%20처리와%20IO/Checked와%20Unchecked%20예외.md)에서 실패를 호출자에게 전달하는 계약을 살핀다. 입력 스트림까지 열었다면 [try-with-resources](예외%20처리와%20IO/try-with-resources.md)에서 닫기 실패와 원래 실패가 어떻게 남는지 본다.
  - 다운로드가 `200` 뒤에 실패하면 [[try-with-resources#같은 지연 응답을 JDK 25와 27에서 읽으면|JDK 버전별 헤더 반환과 본문 시간 초과]]부터 확인한다.
- **힙에 객체가 계속 남는가?** [[런타임 데이터 영역#힙 사용량과 프로세스 사용량을 구분하는 지표|힙과 프로세스 사용량]]을 구분하고 [[힙덤프와 스레드덤프 분석#힙덤프 분석 개념|객체를 붙잡은 참조]]를 찾는다.
  - 요청이 멈췄다면 [[힙덤프와 스레드덤프 분석#스레드 상태와 데드락 패턴|기다리는 스레드]]와 [JFR과 프로파일링](테스트와%20진단/JFR과%20프로파일링.md)의 시간대별 기록을 본다. GC가 의심되면 [[GC 튜닝#GC 로그 확인|정지 구간과 요청 시각]]을 맞춘 뒤 [가비지 컬렉션 알고리즘](JVM과%20메모리%20관리/가비지%20컬렉션%20알고리즘.md)에서 수집 단계를 확인한다.
  - JDK를 바꿨다면 [[가비지 컬렉션 알고리즘#Java 27의 기본 컬렉터 변경|선택된 수집기]]와 [[런타임 데이터 영역#객체 헤더 크기의 버전 의존성|같은 객체의 크기]]를 대조한다.
- **다른 스레드가 바뀐 값을 읽을 수 있을까?** [스레드 생명주기와 상태](동시성과%20멀티스레딩/스레드%20생명주기와%20상태.md) → [Java Memory Model과 happens-before](동시성과%20멀티스레딩/Java%20Memory%20Model과%20happens-before.md) → [volatile과 가시성](동시성과%20멀티스레딩/volatile과%20가시성.md). 여러 스레드가 값을 읽고 갱신하는 구간은 [synchronized와 Lock](동시성과%20멀티스레딩/synchronized와%20Lock.md)에서 살핀다.
- **요청 처리는 언제 끝날까?** [ExecutorService와 스레드 풀](동시성과%20멀티스레딩/ExecutorService와%20스레드%20풀.md)에서 작업을 제출하고, [CompletableFuture](동시성과%20멀티스레딩/CompletableFuture.md)에서 비동기 결과를 연결한다. 이미 시작한 일을 멈추려면 [인터럽트와 작업 취소](동시성과%20멀티스레딩/인터럽트와%20작업%20취소.md)를 읽는다.
  - 시간 초과 뒤에도 다음 요청이 밀리면 [[CompletableFuture#Future의 타임아웃과 공급자 작업 종료|결과와 작업이 끝난 시점]], [[Semaphore와 CountDownLatch와 CyclicBarrier#비동기 작업에서는 실제 자원 사용 수명에 맞춰 반환한다|허가증을 돌려준 시점]], [[BlockingQueue#한 칸 큐에서 B가 들어갈 때|큐에 다음 요청을 넣을 수 있는 시점]]을 구분한다.
  - 실행 모델을 [가상 스레드](동시성과%20멀티스레딩/가상%20스레드.md)로 바꿔도 요청 ID를 어디서 읽는지 확인한다. [[ThreadLocal#중첩 호출에서는 정리보다 이전 문맥 복원이 먼저다|스레드에 저장한 값]]과 [[ScopedValue#중첩 호출에서 보이는 요청 ID|호출 범위에 묶은 값]]을 같은 `R1`, `R2`로 비교한다. 두 예제는 `RequestContext` 구현이 다르므로 각각 새 JShell에서 클래스 선언부터 실행한다.
- **버전이 바뀌면 무엇을 확인할까?** 실행 중 메서드를 찾지 못하면 [[클래스 파일 구조와 바이트코드#배포 호환성은 클래스 버전과 API를 함께 확인한다|클래스 파일 버전과 사용할 수 있는 API]]를 본다. 예전 데이터를 읽지 못하면 [Record](언어%20핵심/Record.md)의 생성자 검증과 [[직렬화와 Serializable#레코드와 직렬화|이름만 저장한 회원의 등급 복원]]을 대조한다.
  - 실험의 `JBR 25`는 [JetBrains Runtime](https://github.com/JetBrains/JetBrainsRuntime) 25를 가리킨다. `Oracle JDK 27`과 비교할 때는 버전과 배포판이 함께 바뀐다는 점을 고려한다.

## 주제별 노트

### 언어 핵심

- [제네릭](언어%20핵심/제네릭.md)
- [equals와 hashCode](언어%20핵심/equals와%20hashCode.md)
- [String과 String Pool](언어%20핵심/String과%20String%20Pool.md)
- [불변 객체](언어%20핵심/불변%20객체.md)
- [Optional](언어%20핵심/Optional.md)
- [애노테이션과 리플렉션](언어%20핵심/애노테이션과%20리플렉션.md)
- [Record](언어%20핵심/Record.md)
- [함수형 인터페이스와 람다](언어%20핵심/함수형%20인터페이스와%20람다.md)

### JVM과 메모리 관리

- [JVM 구조와 클래스 로더](JVM과%20메모리%20관리/JVM%20구조와%20클래스%20로더.md)
- [런타임 데이터 영역](JVM과%20메모리%20관리/런타임%20데이터%20영역.md)
- [가비지 컬렉션 알고리즘](JVM과%20메모리%20관리/가비지%20컬렉션%20알고리즘.md)
- [GC 튜닝](JVM과%20메모리%20관리/GC%20튜닝.md)
- [JIT 컴파일러](JVM과%20메모리%20관리/JIT%20컴파일러.md)
- [메모리 누수](JVM과%20메모리%20관리/메모리%20누수.md)

### 동시성과 멀티스레딩

- [스레드 생명주기와 상태](동시성과%20멀티스레딩/스레드%20생명주기와%20상태.md)
- [Java Memory Model과 happens-before](동시성과%20멀티스레딩/Java%20Memory%20Model과%20happens-before.md)
- [volatile과 가시성](동시성과%20멀티스레딩/volatile과%20가시성.md)
- [synchronized와 Lock](동시성과%20멀티스레딩/synchronized와%20Lock.md)
- [데드락과 경쟁 상태](동시성과%20멀티스레딩/데드락과%20경쟁%20상태.md)
- [Semaphore와 CountDownLatch와 CyclicBarrier](동시성과%20멀티스레딩/Semaphore와%20CountDownLatch와%20CyclicBarrier.md)
- [BlockingQueue](동시성과%20멀티스레딩/BlockingQueue.md)
- [StampedLock과 낙관적 읽기](동시성과%20멀티스레딩/StampedLock과%20낙관적%20읽기.md)
- [ExecutorService와 스레드 풀](동시성과%20멀티스레딩/ExecutorService와%20스레드%20풀.md)
- [Fork-Join 프레임워크](동시성과%20멀티스레딩/Fork-Join%20프레임워크.md)
- [CompletableFuture](동시성과%20멀티스레딩/CompletableFuture.md)
- [ThreadLocal](동시성과%20멀티스레딩/ThreadLocal.md)
- [ScopedValue](동시성과%20멀티스레딩/ScopedValue.md)
- [인터럽트와 작업 취소](동시성과%20멀티스레딩/인터럽트와%20작업%20취소.md)
- [가상 스레드](동시성과%20멀티스레딩/가상%20스레드.md)

### 컬렉션과 스트림

- [HashMap 내부 구조](컬렉션과%20스트림/HashMap%20내부%20구조.md)
- [ConcurrentHashMap](컬렉션과%20스트림/ConcurrentHashMap.md)
- [ArrayList와 LinkedList](컬렉션과%20스트림/ArrayList와%20LinkedList.md)
- [Stream API](컬렉션과%20스트림/Stream%20API.md)
- [컬렉션 동기화](컬렉션과%20스트림/컬렉션%20동기화.md)

### 예외 처리와 IO

- [Checked와 Unchecked 예외](예외%20처리와%20IO/Checked와%20Unchecked%20예외.md)
- [try-with-resources](예외%20처리와%20IO/try-with-resources.md)
- [Java NIO](예외%20처리와%20IO/Java%20NIO.md)

### 언어 심화

- [Sealed Interface와 Pattern Matching](언어%20심화/Sealed%20Interface와%20Pattern%20Matching.md)
- [Switch Expression](언어%20심화/Switch%20Expression.md)
- [Text Block](언어%20심화/Text%20Block.md)
- [Enum 활용법](언어%20심화/Enum%20활용법.md)
- [가변인자와 오토박싱](언어%20심화/가변인자와%20오토박싱.md)
- [Object 클래스와 메서드 오버라이드](언어%20심화/Object%20클래스와%20메서드%20오버라이드.md)
- [Comparable과 Comparator](언어%20심화/Comparable과%20Comparator.md)
- [Iterator와 Iterable](언어%20심화/Iterator와%20Iterable.md)
- [내부 클래스 종류](언어%20심화/내부%20클래스%20종류.md)

### JVM 심화

- [클래스 파일 구조와 바이트코드](JVM%20심화/클래스%20파일%20구조와%20바이트코드.md)
- [직렬화와 Serializable](JVM%20심화/직렬화와%20Serializable.md)

### 테스트와 진단

- [JUnit5 심화와 테스트 전략](테스트와%20진단/JUnit5%20심화와%20테스트%20전략.md)
- [Mockito 활용법](테스트와%20진단/Mockito%20활용법.md)
- [JFR과 프로파일링](테스트와%20진단/JFR과%20프로파일링.md)
- [힙덤프와 스레드덤프 분석](테스트와%20진단/힙덤프와%20스레드덤프%20분석.md)

### 성능 최적화

- [Escape Analysis와 스칼라 치환](성능%20최적화/Escape%20Analysis와%20스칼라%20치환.md)
- [String 연산과 StringBuilder 최적화](성능%20최적화/String%20연산과%20StringBuilder%20최적화.md)
- [컬렉션 초기 용량과 로드 팩터](성능%20최적화/컬렉션%20초기%20용량과%20로드%20팩터.md)

## 다른 분야와 연결

- **두 스레드가 서로 다른 필드를 고치는데도 느려질까?** [프로세스와 스레드](../컴퓨터%20과학/운영체제/프로세스와%20스레드.md)에서 공유하는 메모리를, [캐시 지역성](../컴퓨터%20과학/메모리%20관리%20운영체제/캐시%20지역성.md)에서 같은 캐시 라인에 놓인 두 필드의 갱신 비용을 본다.
- **서비스 객체를 누가 만들고 메서드를 누가 호출할까?** [Bean 생명주기](../Spring/IoC와%20DI/Bean%20생명주기.md) → [프록시 기반 AOP 동작 원리](../Spring/AOP/프록시%20기반%20AOP%20동작%20원리.md) → [Transactional 동작 원리](../Spring/데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md) 순으로 본다. 커밋 뒤 작업은 [Spring Event와 비동기 처리](../Spring/인프라%20연동/Spring%20Event와%20비동기%20처리.md)에서 이어 본다.
- **응답이 올 때까지 어느 스레드가 기다릴까?** [소켓 프로그래밍 기초](../컴퓨터%20과학/네트워크%20프로그래밍%20기초/소켓%20프로그래밍%20기초.md)의 읽기 동작과 [Spring WebFlux와 리액티브 스트림](../Spring/웹%20심화/Spring%20WebFlux와%20리액티브%20스트림.md)의 이벤트 루프를 비교한다. 호출 쪽의 연결 대기는 [WebClient와 RestTemplate](../Spring/웹%20심화/WebClient와%20RestTemplate.md)에서 확인한다.
