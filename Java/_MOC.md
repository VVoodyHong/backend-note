# Java

Java 언어 자체와 JVM 내부 동작, 동시성, 컬렉션/스트림, 예외·IO를 다루는 노트 모음.

## 추천 읽기 순서

- **넣어 둔 키를 왜 찾지 못할까?** [equals와 hashCode](언어%20핵심/equals와%20hashCode.md)에서 키 비교 규칙을 확인하고, [불변 객체](언어%20핵심/불변%20객체.md)와 [HashMap 내부 구조](컬렉션과%20스트림/HashMap%20내부%20구조.md)에서 같은 키로 다시 조회할 수 있는 조건을 살핀다. 여러 스레드가 같은 맵을 갱신하면 [ConcurrentHashMap](컬렉션과%20스트림/ConcurrentHashMap.md)으로 이어진다.
- **목록을 읽는 도중 다른 스레드가 값을 추가한다면?** [Iterator와 Iterable](언어%20심화/Iterator와%20Iterable.md)에서 반복자가 보관하는 위치를 읽고, [[컬렉션 동기화#공유하는 작업에 따라 컬렉션 고르기|잠금과 스냅샷]] 중 필요한 방식을 고른다. 목적이 병렬로 결과를 모으는 것이라면 [[Stream API#Collector와 reduce|분할별 수집과 결합]]으로 간다.
- **메모리가 늘거나 요청이 멈췄다면?** [[런타임 데이터 영역#힙 사용량과 프로세스 사용량을 구분하는 지표|힙과 프로세스 사용량]]을 구분하고, [[힙덤프와 스레드덤프 분석#힙덤프 분석 개념|객체를 붙잡은 참조]]나 [[힙덤프와 스레드덤프 분석#스레드 상태와 데드락 패턴|대기 중인 스레드]]를 찾는다. 특정 시간대의 실행을 추적하려면 [JFR과 프로파일링](테스트와%20진단/JFR과%20프로파일링.md), GC 정지가 원인이면 [가비지 컬렉션 알고리즘](JVM과%20메모리%20관리/가비지%20컬렉션%20알고리즘.md) → [GC 튜닝](JVM과%20메모리%20관리/GC%20튜닝.md)을 읽는다.
- **다른 스레드가 바뀐 값을 읽을 수 있을까?** [스레드 생명주기와 상태](동시성과%20멀티스레딩/스레드%20생명주기와%20상태.md) → [Java Memory Model과 happens-before](동시성과%20멀티스레딩/Java%20Memory%20Model과%20happens-before.md) → [volatile과 가시성](동시성과%20멀티스레딩/volatile과%20가시성.md). 여러 스레드가 값을 읽고 갱신하는 구간은 [synchronized와 Lock](동시성과%20멀티스레딩/synchronized와%20Lock.md)에서 살핀다.
- **요청 작업을 어디서 실행하고 언제 끝낼까?** [ExecutorService와 스레드 풀](동시성과%20멀티스레딩/ExecutorService와%20스레드%20풀.md)에서 실행과 종료를 익힌 뒤, 대기 중단은 [인터럽트와 작업 취소](동시성과%20멀티스레딩/인터럽트와%20작업%20취소.md), 비동기 결과 조합은 [CompletableFuture](동시성과%20멀티스레딩/CompletableFuture.md), 동시 요청이 많을 때의 실행 모델은 [가상 스레드](동시성과%20멀티스레딩/가상%20스레드.md)를 읽는다. 같은 호출 범위의 하위 메서드가 요청 ID를 읽는 방법은 [[ScopedValue#중첩과 전파|요청 문맥의 범위]]에서 확인한다.
- **저장해 둔 객체를 다음 버전에서도 읽을 수 있을까?** [Record](언어%20핵심/Record.md)에서 생성자에 둔 값 검증을 확인한 뒤, [[직렬화와 Serializable#레코드와 직렬화|이름만 저장한 회원의 등급 복원]]에서 새 필드·UID·정규 생성자가 복원 결과를 어떻게 바꾸는지 본다.

## 언어 핵심

- [제네릭](언어%20핵심/제네릭.md)
- [equals와 hashCode](언어%20핵심/equals와%20hashCode.md)
- [String과 String Pool](언어%20핵심/String과%20String%20Pool.md)
- [불변 객체](언어%20핵심/불변%20객체.md)
- [Optional](언어%20핵심/Optional.md)
- [애노테이션과 리플렉션](언어%20핵심/애노테이션과%20리플렉션.md)
- [Record](언어%20핵심/Record.md)
- [함수형 인터페이스와 람다](언어%20핵심/함수형%20인터페이스와%20람다.md)

## JVM과 메모리 관리
JVM 구조, 런타임 데이터 영역, GC 알고리즘/튜닝, JIT 컴파일러, 메모리 누수를 다룬다.
- [JVM 구조와 클래스 로더](JVM과%20메모리%20관리/JVM%20구조와%20클래스%20로더.md)
- [런타임 데이터 영역](JVM과%20메모리%20관리/런타임%20데이터%20영역.md)
- [가비지 컬렉션 알고리즘](JVM과%20메모리%20관리/가비지%20컬렉션%20알고리즘.md)
- [GC 튜닝](JVM과%20메모리%20관리/GC%20튜닝.md)
- [JIT 컴파일러](JVM과%20메모리%20관리/JIT%20컴파일러.md)
- [메모리 누수](JVM과%20메모리%20관리/메모리%20누수.md)

## 동시성과 멀티스레딩
스레드 생명주기와 메모리 모델, 락과 동기화 도구, 실행기와 비동기 작업, 가상 스레드를 다룬다.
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

## 컬렉션과 스트림

- [HashMap 내부 구조](컬렉션과%20스트림/HashMap%20내부%20구조.md)
- [ConcurrentHashMap](컬렉션과%20스트림/ConcurrentHashMap.md)
- [ArrayList와 LinkedList](컬렉션과%20스트림/ArrayList와%20LinkedList.md)
- [Stream API](컬렉션과%20스트림/Stream%20API.md)
- [컬렉션 동기화](컬렉션과%20스트림/컬렉션%20동기화.md)

## 예외 처리와 IO

- [Checked와 Unchecked 예외](예외%20처리와%20IO/Checked와%20Unchecked%20예외.md)
- [try-with-resources](예외%20처리와%20IO/try-with-resources.md)
- [Java NIO](예외%20처리와%20IO/Java%20NIO.md)

## 언어 심화

- [Sealed Interface와 Pattern Matching](언어%20심화/Sealed%20Interface와%20Pattern%20Matching.md)
- [Switch Expression](언어%20심화/Switch%20Expression.md)
- [Text Block](언어%20심화/Text%20Block.md)
- [Enum 활용법](언어%20심화/Enum%20활용법.md)
- [가변인자와 오토박싱](언어%20심화/가변인자와%20오토박싱.md)
- [Object 클래스와 메서드 오버라이드](언어%20심화/Object%20클래스와%20메서드%20오버라이드.md)
- [Comparable과 Comparator](언어%20심화/Comparable과%20Comparator.md)
- [Iterator와 Iterable](언어%20심화/Iterator와%20Iterable.md)
- [내부 클래스 종류](언어%20심화/내부%20클래스%20종류.md)

## JVM 심화

- [클래스 파일 구조와 바이트코드](JVM%20심화/클래스%20파일%20구조와%20바이트코드.md)
- [직렬화와 Serializable](JVM%20심화/직렬화와%20Serializable.md)

## 테스트와 진단

- [JUnit5 심화와 테스트 전략](테스트와%20진단/JUnit5%20심화와%20테스트%20전략.md)
- [Mockito 활용법](테스트와%20진단/Mockito%20활용법.md)
- [JFR과 프로파일링](테스트와%20진단/JFR과%20프로파일링.md)
- [힙덤프와 스레드덤프 분석](테스트와%20진단/힙덤프와%20스레드덤프%20분석.md)

## 성능 최적화

- [Escape Analysis와 스칼라 치환](성능%20최적화/Escape%20Analysis와%20스칼라%20치환.md)
- [String 연산과 StringBuilder 최적화](성능%20최적화/String%20연산과%20StringBuilder%20최적화.md)
- [컬렉션 초기 용량과 로드 팩터](성능%20최적화/컬렉션%20초기%20용량과%20로드%20팩터.md)

## 다른 분야 연결

- 운영체제와 메모리: [프로세스와 스레드](../컴퓨터%20과학/운영체제/프로세스와%20스레드.md), [캐시 지역성](../컴퓨터%20과학/메모리%20관리%20운영체제/캐시%20지역성.md)
- Spring의 실행과 자원 관리: [Bean 생명주기](../Spring/IoC와%20DI/Bean%20생명주기.md), [프록시 기반 AOP 동작 원리](../Spring/AOP/프록시%20기반%20AOP%20동작%20원리.md), [Transactional 동작 원리](../Spring/데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md), [Spring Event와 비동기 처리](../Spring/인프라%20연동/Spring%20Event와%20비동기%20처리.md)
- I/O와 웹 처리: [소켓 프로그래밍 기초](../컴퓨터%20과학/네트워크%20프로그래밍%20기초/소켓%20프로그래밍%20기초.md), [Spring WebFlux와 리액티브 스트림](../Spring/웹%20심화/Spring%20WebFlux와%20리액티브%20스트림.md), [WebClient와 RestTemplate](../Spring/웹%20심화/WebClient와%20RestTemplate.md)
