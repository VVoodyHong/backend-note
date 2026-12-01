---
category: "Spring/웹 심화"
tags: ["spring", "spring-webflux", "reactive-streams", "project-reactor", "netty"]
aliases: ["WebFlux", "스프링 웹플럭스"]
updated: 2026-12-01
---

# Spring WebFlux와 리액티브 스트림

## 핵심 정의
Spring WebFlux는 Spring Framework 5에 도입된 리액티브 웹 프레임워크다. 네트워크 I/O를 기다리는 동안 같은 스레드로 다른 요청을 처리하도록 논블로킹(non-blocking) 방식으로 설계됐다. 핸들러의 결과는 Project Reactor의 `Mono`나 `Flux`로 표현한다.

리액티브 스트림(Reactive Streams)은 발행자(Publisher)와 구독자(Subscriber) 사이에서 데이터를 주고받는 규칙을 정의한다. 구독자가 처리할 수 있는 양을 알려 주는 것이 배압(backpressure)이다. Java 9부터는 `java.util.concurrent.Flow`에도 이 계약을 반영했다.

Spring Boot WebFlux의 기본 서버는 Reactor Netty다. Framework 7·Boot 4에서 지원하는 Tomcat과 Jetty에서는 Servlet 비동기 I/O를 사용한다. 지원 서버를 선택할 때에는 해당 버전의 서버 목록을 확인한다.

## 동작 원리 / 구조

그림은 Reactor Netty에서 리액티브 요청을 처리하는 예다. 사용하는 서버나 스케줄러에 따라 실제 실행 스레드는 달라질 수 있다.

```mermaid
flowchart TD
    accTitle: Reactor Netty에서 응답 Publisher를 구독한 뒤 일어나는 일
    accDescr: 핸들러가 Mono나 Flux를 반환하면 서버가 응답을 쓰기 위해 구독한다. 비차단 I/O의 결과 신호가 도착할 때 응답을 쓴다. 그 사이 이벤트 루프는 다른 연결을 처리할 수 있다.
    R["클라이언트 요청"] --> E["Netty 이벤트 루프"]
    E --> H["핸들러 선택·실행"]
    H --> P["응답 Mono 또는 Flux 반환"]
    P --> S["응답 작성을 위해 구독"]
    S --> I["비차단 I/O 요청"]
    I -->|결과 신호| W["연산을 거쳐 응답 쓰기"]
    I -.->|기다리는 사이| O["이벤트 루프가<br/>다른 연결 처리"]
```

| 구분 | Spring MVC (서블릿 스택) | Spring WebFlux (리액티브 스택) |
|---|---|---|
| 스레드 모델 | 동기 요청은 실행 스레드를 점유한다. Servlet 비동기도 지원한다. | Reactor Netty에서는 이벤트 루프가 논블로킹 I/O를 처리한다. |
| 기본 서버(Boot) | Tomcat | Netty |
| 프로그래밍 모델 | 애노테이션 컨트롤러 또는 WebMvc.fn | 애노테이션 컨트롤러 또는 WebFlux.fn |
| 데이터 접근 | JDBC·JPA 등 블로킹 접근에 적합 | 논블로킹 드라이버 권장; 불가피한 블로킹 호출은 별도 실행기에 격리 |
| 동시성 확보 방식 | 플랫폼 스레드 풀 또는 가상 스레드; 하위 자원 한도는 별도 | 논블로킹 I/O + 백프레셔 |
| 디버깅 난이도 | 스택트레이스가 직관적 | 콜백 체인으로 스택트레이스 추적이 어려움 |

함수형 라우팅에서 두 스택은 각각의 `RouterFunction` 타입을 사용한다. 예를 들어 Framework 7.0.9·7.1.0의 Servlet MVC에서 `RouterFunction<ServerResponse>` 빈으로 `GET /orders/1`을 처리할 수 있다. 함수형 라우팅을 선택하는 것과 리액티브 스택으로 실행하는 것은 별개다.

Reactive Streams의 네 인터페이스는 다음과 같다.

```java
public interface Publisher<T> {
    void subscribe(Subscriber<? super T> s);
}
public interface Subscriber<T> {
    void onSubscribe(Subscription s);
    void onNext(T t);
    void onError(Throwable t);
    void onComplete();
}
public interface Subscription {
    void request(long n);   // 배압: 구독자가 처리 가능한 만큼만 요청
    void cancel();
}
public interface Processor<T, R> extends Subscriber<T>, Publisher<R> {}
```

### 구독자가 요청하는 요소 수

아래는 중간 연산자 없이 직접 구독하는 경우다. 수요 `request(n)`은 구독자가 발행자 쪽으로 보내고, 데이터는 반대로 흐른다.

```text
구독자 → 발행자  request(2)
발행자 → 구독자  onNext(A), onNext(B)
추가 데이터 C   다음 request(...)를 기다림
```

`request(2)`의 단위는 요소다. A와 B가 각각 1 KiB여도 수요 두 개를 충족한다. HTTP/2에서 수신자가 허용하는 `DATA` 바이트 수는 별도의 전송 제한이다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교#멀티플렉싱과 흐름 제어의 경계|스트림과 연결의 윈도우]]

Mono는 최대 한 요소, Flux는 여러 요소를 표현하며 동기적으로 신호를 전달할 수도 있다. 대부분의 작업은 구독 후 실행되지만 모든 Publisher가 cold인 것은 아니다. Mono.just(expensiveCall())의 인자는 조립 전에 Java가 평가한다. 구독마다 지연 실행하려면 defer/fromCallable 등으로 작업 자체를 감싼다.

```java
@GetMapping("/users/{id}")
public Mono<UserResponse> getUser(@PathVariable Long id) {
    return userRepository.findById(id)
        .flatMap(user -> enrichmentService.enrich(user))
        .map(UserResponse::from)
        .switchIfEmpty(Mono.error(new UserNotFoundException(id)));
}
```

## 실무 관점
- **선택 기준**: 스트리밍·다중 비동기 호출·배압 조합이 필요한지, 기존 JDBC/JPA와 팀의 운영 경험을 함께 본다. MVC와 가상 스레드도 대안이며 특정 서비스 유형에 하나가 업계의 정답이라고 단정하지 않는다. 대표 부하에서 지연·처리량·자원 사용량을 비교한다.
- **블로킹 호출 격리** — 이벤트 루프에서 JDBC나 동기 HTTP를 호출해야 한다면 실제 호출을 지연시킨 뒤 별도 실행기에 맡긴다. 아래처럼 작성하면 구독할 때 `blockingCall()`이 실행된다. `Mono.just(blockingCall())`는 그 전에 이미 호출해 버린다. 별도 풀의 동시성·대기열·제한 시간도 정한다.

  ```java
  Mono.fromCallable(() -> blockingCall())
      .subscribeOn(Schedulers.boundedElastic());
  ```
- **캐시에서 공유되는 신호** — Reactor 3.8.7의 `cache()`는 값·빈 완료·오류를 모두 보관한다. `source.cache().retry(1)`은 원본 호출 없이 같은 오류를 다시 받을 수 있으므로 연산자 순서와 빈 결과·오류의 TTL(Time To Live)을 각각 정한다. 사용자별 `Context`에서 조회하는 Mono를 하나만 캐시하면 첫 사용자의 결과가 다른 사용자에게 이어질 수 있다. 캐시 수명과 키를 인증 범위에 맞추고 테넌트를 바꿔 확인한다.
- **디버깅/운영**: `Hooks.onOperatorDebug()`는 연산자 조립 때 스택을 캡처하므로 비용이 크다. 필요한 지점의 checkpoint 또는 바이트코드 계측으로 비용을 줄이는 `ReactorDebugAgent`를 검토한다. 두 방식을 같은 오버헤드로 간주하지 말고 배포·계측 범위와 실제 부하에서 측정한다.
- **구독의 종료와 DB 커밋** — HTTP 200과 이벤트 하나를 받았어도 응답 Flux를 감싼 트랜잭션은 아직 진행 중일 수 있다. 서버에 취소가 전달된 뒤의 실제 행 수는 [[Transactional 동작 원리#리액티브 반환과 취소|SSE 정상 완료와 취소]]에서 확인한다.
- **배압의 한계**: request(n)은 Publisher가 보내도 되는 요소 수를 제어한다. 무제한 request, unbounded buffer·collectList, 큰 단일 요소, 외부 소스의 속도 제어 불가 때문에 여전히 메모리가 고갈될 수 있다. 네트워크 전체의 동시 요청 수와 큐·버퍼 예산은 별도로 제한한다.
- **팀 러닝 커브**: 명령형 코드에 익숙한 팀이 리액티브 코드베이스로 전환하면 `flatMap`/`zip`/`Mono.zip` 조합, 에러 처리 연산자(`onErrorResume`, `onErrorReturn`) 학습 비용이 상당하다. 도입 전 팀 전체의 러닝 커브를 트레이드오프로 고려해야 한다.

## 심화 Q&A

### Q. WebFlux 환경에서 스레드 수를 늘리면 처리량이 비례해서 늘어나는가?
A. 처리량은 CPU·외부 I/O·큐·연결 한도 중 병목에 좌우된다. 스레드 수를 늘리면 컨텍스트 전환 비용이 증가할 수 있다. 긴 CPU 연산을 적절한 스케줄러로 옮기면 이벤트 루프 응답성을 보호할 수 있지만 CPU 용량 자체가 늘지는 않는다. 연산량·병렬화 가능성·동시성을 측정해 제한한다.
### Q. `Mono.zip()`으로 여러 리액티브 소스를 조합할 때 그중 하나가 에러를 던지면 나머지 소스는 어떻게 되는가?
A. zip은 각 소스가 요소를 하나씩 내야 조합 값을 만든다. 하나가 error면 실패하고 empty면 조합 없이 완료하며 다른 소스를 취소한다. 동기적인 빈 완료라면 일부 소스가 구독되지 않을 수도 있다. 취소는 이미 발생한 외부 부수 효과를 되돌리지 않는다. empty와 부분 실패를 값으로 모델링하거나 업무상 보상 정책을 정한다.
### Q. `Flux`를 구독하지 않고 파이프라인만 조립해 두면 어떤 일이 벌어지는가?
A. 구독하지 않은 cold 작업은 실행되지 않는다. 그러나 just의 인자 평가나 이미 시작된 hot 소스의 부수 효과는 구독 전에도 일어날 수 있다. 컨트롤러가 반환한 Publisher는 WebFlux가 구독하므로 내부에서 별도 subscribe로 작업을 분리하지 말고 반환 체인에 연결한다.
### Q. R2DBC를 도입하면 JPA의 영속성 컨텍스트(1차 캐시, 변경 감지)와 같은 기능을 그대로 쓸 수 있는가?
A. R2DBC는 관계형 DB에 비차단 방식으로 접근하는 사양이다. 주문과 여러 주문 항목을 반환하려면 필요한 SQL과 결과 조립을 설계한다. Spring Data R2DBC의 매핑을 선택해도 JPA의 영속성 컨텍스트·변경 감지·지연 로딩이 생기지는 않는다.

예를 들어 조회한 객체의 수량 필드만 바꾸고 메서드를 끝낸다면, R2DBC에서는 그 값을 저장하는 UPDATE나 저장소 호출을 명시해야 한다. JPA에서 관리 객체의 변경이 SQL로 이어지는 조건은 [[JPA 영속성 컨텍스트]]에서 비교할 수 있다.

## 관련 개념
- [WebClient와 RestTemplate](WebClient와%20RestTemplate.md)
- [내장 WAS](../Spring%20Boot%20내부%20동작/내장%20WAS.md)
- [JPA 영속성 컨텍스트](../데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [DispatcherServlet 요청 처리 흐름](../Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)

## 참고 자료

적용 범위: Spring Framework 7.0 WebFlux, Servlet 함수형 라우팅은 7.0.9·7.1.0, Reactor Core 3.8·3.8.7 및 Reactive Streams.

- [Spring WebFlux 7.0](https://docs.spring.io/spring-framework/reference/7.0/web/webflux.html) — 리액티브 서버 스택.
- [WebMvc.fn — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc-functional.adoc) — Servlet MVC에서 RouterFunction 빈을 사용하는 함수형 요청 처리.
- [WebFlux 7.0 동시성 모델](https://docs.spring.io/spring-framework/reference/7.0/web/webflux/new-framework.html) — 동시성 모델과 블로킹 라이브러리 격리.
- [Boot 4.1 가상 스레드](https://docs.spring.io/spring-boot/4.1/reference/features/spring-application.html#features.spring-application.virtual-threads) — 가상 스레드 사용 조건.
- [Hot and Cold — Reactor Core 3.8.7](https://projectreactor.io/docs/core/3.8.7/reference/advancedFeatures/reactor-hotCold.html) — just·defer와 구독 시점.
- [Mono 3.8.7 API](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Mono.html) — zip의 empty/error 취소, cache·신호별 TTL·retry·deferContextual 계약.
- [WebFlux Multipart](https://docs.spring.io/spring-framework/reference/web/webflux/controller/ann-methods/multipart-forms.html) — 멀티파트 스트림과 버퍼 처리.
- [Reactor debugging — Reactor Core 3.8.7](https://projectreactor.io/docs/core/3.8.7/reference/debugging.html) — Hooks·checkpoint·운영용 agent 차이.
