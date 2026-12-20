---
category: "Spring/인프라 연동"
tags: ["spring", "spring-cloud", "config-server", "서비스-디스커버리", "eureka", "kubernetes"]
aliases: ["Service Discovery"]
updated: 2026-12-20
---

# Spring Cloud Config와 서비스 디스커버리

## 핵심 정의
Spring Cloud Config는 여러 서비스가 사용할 환경 설정을 Git·Vault 등의 백엔드에서 읽어 Config Server로 제공한다. Git을 쓰면 설정 변경 이력을 남길 수 있다. 실행 중 변경을 적용할 수 있는 범위는 refresh를 지원하도록 구성한 설정과 빈에 따른다.

서비스 디스커버리(service discovery)는 `inventory` 같은 서비스 이름으로 현재 요청을 받을 인스턴스를 찾는다. 주문 서비스가 [[#두 경로가 모두 200인데 한도 10이 남은 이유|재고 조회 한도를 10으로 읽었는지 20으로 읽었는지]]는 Config Server의 응답과 설정 적용 순서로 확인한다. [[#후보가 두 개면 재고 요청도 두 번 보낼까?|재고 API 후보 중 어디에 요청을 보냈는지]]는 인스턴스를 고르는 단계에서 확인한다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 설정을 제공하는 서버와 재고 인스턴스를 찾는 레지스트리
    accDescr: 주문 서비스는 Config Server에서 설정을 받는다. 재고 호출 시 레지스트리에서 후보 주소를 받은 뒤 선택한 재고 서비스에 직접 업무 요청을 보낸다.
    G["설정 저장소"] --> C["Config Server"]
    C -->|설정| A["주문 서비스"]
    A -->|인스턴스 조회| R["레지스트리"]
    R -->|후보 주소| A
    A -->|선택한 주소| B["재고 서비스"]
```

주문 서비스가 시작할 때는 Config Server에서 설정을 읽는다. 이후 재고 API를 호출할 때는 레지스트리에서 얻은 후보 중 한 인스턴스를 선택한다. 설정 갱신은 별도의 경로다. Spring Cloud Bus를 쓰는 구성에서는 Kafka 또는 RabbitMQ로 여러 인스턴스에 갱신 이벤트를 전파한다.

### Config Server에서 가져오는 설정
- Config Data 클라이언트는 `spring.config.import`로 Config Server를 지정한다. 서버의 `/{application}/{profile}` 경로에 필요하면 `/{label}`을 덧붙여 설정을 읽는다. 아래 예제처럼 `optional:`을 생략하면 서버 접속 실패가 기동 실패로 이어진다. 별도 `bootstrap.yml`은 필요 없다.

  ```properties
  spring.config.import=configserver:http://config:8888
  ```
- 설정 변경은 자동으로 모든 빈에 즉시 적용되지 않는다. 노출·인증한 `POST /actuator/refresh` 또는 Spring Cloud Bus의 `/actuator/busrefresh`로 갱신을 요청한다. Bus 전파도 모든 인스턴스에 같은 순간 원자적으로 적용되는 배포는 아니다.
- `@RefreshScope`의 갱신은 프록시가 가리키던 대상 빈을 스코프 캐시에서 비운다. 다음 메서드 호출 때 새 설정으로 대상을 만든다.

#### 앱은 `prod`인데 서버에 `live`를 요청한다면
Boot 4.2.1과 Config Client 5.1.0에서 `spring.application.name=orders`, `spring.profiles.active=prod`를 고정했다. 로컬 Config Server가 `inventory.limit`을 `default`에서는 10, `prod`에서는 20, `live`에서는 30으로 반환하게 했다. 첫 실행에서 서버는 `/orders/default`, `/orders/prod` 순으로 요청을 받았다.

아래는 `spring.cloud.config` 아래의 설정을 바꿨을 때 서버가 받은 `/{name}/{profile}`의 두 부분과 앱에 적용된 한도다.

| 추가 설정 | 이름 | 요청한 프로파일 | 한도 |
|---|---|---|---:|
| 없음 | orders | default → prod | 20 |
| name=billing | billing | default → prod | 20 |
| profile=live | orders | live | 30 |

세 경우 모두 앱 이름은 `orders`, 활성 프로파일은 `prod`였다. 마지막 행에서는 `spring.cloud.config.profile=live`가 원격 조회 대상을 지정해 서버에 `/orders/live` 요청 한 건만 도착했다.

### 서비스 이름으로 인스턴스 찾기
Spring Cloud의 `DiscoveryClient`는 이름에 대응하는 인스턴스 목록을 조회한다. 이 목록을 받아 실제 요청 대상을 고르는 일은 로드 밸런서가 맡는다.

#### 후보가 두 개면 재고 요청도 두 번 보낼까?

Boot 4.2.1에서 `spring-boot-starter-restclient`와 Spring Cloud LoadBalancer 5.1.0을 사용했다. 레지스트리 대신 `SimpleDiscoveryClient`의 설정에 로컬 재고 서버 A와 B를 `inventory`로 등록했다. 설정 클래스에 다음 빌더 빈을 두고, 주입받은 빌더의 `build()`로 만든 클라이언트 하나를 재사용했다.

```java
@Bean
@LoadBalanced
@Scope("prototype")
RestClient.Builder inventoryBuilder(RestClientBuilderConfigurer configurer) {
    return configurer.configure(RestClient.builder());
}
```

`getInstances("inventory")`로 후보 두 개를 얻었을 때 두 서버가 받은 업무 요청은 0건이다. 이어서 `GET http://inventory/items/7?region=KR`을 네 번 보냈다.

```text
호출 1 → A  /items/7?region=KR
호출 2 → B  /items/7?region=KR
호출 3 → A  /items/7?region=KR
호출 4 → B  /items/7?region=KR
```

기본 라운드 로빈(round robin)은 고정된 목록에서 순서대로 한 곳씩 고른다. 첫 대상은 B일 수도 있다. 서비스 이름만 미등록 이름으로 바꾸니 `IllegalStateException`이 발생했고 어느 서버에도 추가 요청이 도착하지 않았다.

#### 인스턴스를 고르는 위치

같은 재고 API 호출에서도 후보 주소를 제공하는 곳과 실제 요청을 보내는 곳은 다를 수 있다.

| 선택 주체 | 후보 주소 출처 | 요청 전달 |
|---|---|---|
| 앱 라이브러리 | Eureka·Consul | 앱 → 재고 인스턴스 |
| ClusterIP 데이터 경로 | EndpointSlice | 준비된 Pod로 전달 |
| 메시 프록시 | 메시 제어부 | 프록시 → 재고 인스턴스 |

## 실무 관점
### 설정을 바꾼 뒤 앱을 다시 시작해도 될까?

- **새 Pod로 교체해도 된다면** Kubernetes의 ConfigMap·Secret과 배포 설정을 함께 관리할 수 있다. 환경변수로 읽는 값은 [[Kubernetes ConfigMap과 Secret#설정값을 바꾸면 Deployment의 Pod 템플릿도 바뀔까?|새 Pod가 만들어지는 조건]]을 확인한다. Reloader는 변경을 감지해 재시작을 유도하는 별도 컨트롤러다. GitOps로도 설정 이력을 관리할 수 있다.
- **실행 중에 바꿔야 한다면** 변경된 키가 [[#재바인딩 도중에는 어느 한도가 보일까?|기존 객체의 필드]]에 들어가는지, [[#재고 클라이언트는 어느 주소를 다시 읽는가?|다음 호출에서 새 객체]]를 만드는지 구분한다. Spring Cloud Bus로 한 번에 알리면 여러 인스턴스가 같은 시간에 Config Server로 몰릴 수 있다.
- **재시작한 인스턴스만 한도가 다르다면** 먼저 설정 소스별 응답을 확인한다. 실행 중인 앱의 메모리에 남은 값을 새 프로세스가 그대로 받을 수는 없다. Config Server를 여러 대 두거나 재시도할 때도 원격 설정이 끝내 없으면 기동을 막을지, 로컬 값으로 운영할지 정한다.

#### 재시도를 껐는데 `default`를 두 번 조회한 이유

Boot 4.2.1과 Config Client 5.1.0에서 주문 앱을 매번 새로 시작했다. `application.properties`의 값은 5다. 원격 `/orders/default`가 성공하면 10, `/orders/prod`가 성공하면 20을 서로 다른 이름의 설정 소스로 반환한다.

```properties
spring.application.name=orders
spring.profiles.active=prod
spring.config.import=optional:configserver:http://config:8888
spring.cloud.config.fail-fast=false
spring.cloud.config.retry.enabled=false
inventory.limit=5
```

`config:8888`은 응답 순서를 제어한 로컬 서버의 예시 주소다. 표의 왼쪽 세 열은 서버에 요청이 도착한 순서다. 마지막 열은 기동한 앱이 `@Value("${inventory.limit}")`로 읽은 값이다.

| 첫 `default` | `prod` | 두 번째 `default` | 한도 |
|---|---|---|---:|
| 200 | 200 | 요청 없음 | 20 |
| 200 | 503 | 요청 없음 | 10 |
| 503 | 200 | 200 | 20 |
| 503 | 503 | 200 | 10 |
| 503 | 503 | 503 | 5 |

첫 단계에서 선택적 조회가 실패하면 Config Client는 `null`을 반환하고 Boot는 그 리소스를 읽기 완료로 표시하지 않는다. 활성 프로파일을 적용하는 단계에서 Boot는 `prod`를 먼저 시도한 뒤 아직 읽지 못한 `default`도 조회한다. 셋째 행에서 **마지막 응답은 10이지만 적용한 값은 20**이다.

마지막 행에서 로컬 값 5까지 빼면 빈을 만들 때 `inventory.limit`을 해석하지 못한다. 반대로 5를 유지하고 `optional:`을 빼거나 `fail-fast=true`로 바꾸면 원격 설정을 가져오는 단계에서 `ConfigClientFailFastException`으로 기동이 실패한다. [[#요청이 여러 번 보이면 전부 재시도일까?|같은 경로를 연속으로 재시도한 기록]]과 요청 순서를 비교한다.


### 재바인딩 도중에는 어느 한도가 보일까?

기본 생성자와 setter가 있는 일반 `@ConfigurationProperties` 빈에서 재고 조회 한도와 집계 시간(초)을 함께 바꿨다. 표의 `10 / 60`은 60초에 10건이라는 뜻이다. 클래스 기본값은 `5 / 30`이다.

`ConfigurationPropertiesRebinder.rebind("rules")`를 호출하고 setter가 필드 하나를 바꿀 때마다 다른 스레드가 기존 빈의 두 값을 함께 읽었다. 시작은 `10 / 60`, 목표는 `20 / 120`이다. 연속으로 같은 값이 보인 경우는 한 번만 적었다.

| Cloud Context | 읽은 순서 |
|---|---|
| 5.0.3 | `5 / 60` → `5 / 30` → `20 / 30` → `20 / 120` |
| 5.1.0 | `20 / 60` → `20 / 120` |

Boot 4.1.1과 조합한 5.0.3은 기존 빈을 클래스 기본값으로 초기화한 뒤 새 값을 넣었다. Boot 4.2.1과 조합한 5.1.0은 별도 객체에 먼저 바인딩하고 기존 빈으로 옮겼다. 후자에서도 잠시 **60초에 20건**으로 보였다. 함께 지켜야 할 두 값이라면 요청이 쓸 설정 묶음을 한 번에 교체하도록 설계한다.

이어서 한도 키만 지웠다. 다른 설정 소스에 같은 키가 없어서 두 버전 모두 `5 / 120`이 됐다. 처음의 `10 / 60`을 복구하려면 두 설정을 담은 이전 버전을 다시 적용해야 한다.

## 심화 Q&A

### Q. Config Server에 연결하지 못해도 앱이 시작될까?
필수 Config Data import를 읽지 못하면 기동이 실패한다. `optional:configserver:`와 `fail-fast=false`를 사용하면 원격 설정 없이 진행할 수 있다. 이때 필요한 값이 없으면 이후 바인딩 검증이나 빈 생성에서 실패할 수 있다.

Config 5.0의 기동 재시도에는 Spring Retry와 AOP가 필요했다. 5.1에서는 Framework 재시도를 사용한다. `spring.cloud.config.fail-fast=true`와 `spring.cloud.config.retry.enabled=true`를 함께 지정한다.

#### 요청이 여러 번 보이면 전부 재시도일까?

앞의 [[#Config Server에서 가져오는 설정|orders 앱과 prod 프로파일]]을 그대로 썼다. Boot 4.2.1과 Config Client 5.1.0에서 필수 import 하나에 위 재시도 설정을 켰다.

로컬 HTTP 서버는 `/orders/default`에 한도 10, `/orders/prod`에 한도 20을 서로 다른 이름의 설정 소스로 반환한다. `default`가 성공 응답을 주기 전에 503을 몇 번 보내는지만 바꿨다.

| `default` 응답 순서 | `prod` 응답 | 기동 결과 |
|---|---|---|
| 첫 요청에 200 | 200 | 한도 20 |
| 503 두 번 뒤 200 | 200 | 한도 20 |
| 503 여섯 번 | 200 | 기동 실패 |

첫 행에서는 프로파일을 확인하는 두 단계가 각각 한 번씩 실행됐다. 둘째 행의 총 네 요청 중 재시도는 `default`의 두 번뿐이다. 기본 `max-attempts=6`은 **첫 시도를 포함해 한 경로에서 최대 여섯 번**까지 시도한다는 뜻이다.

마지막 행에서 `prod`의 200만 보면 실패 원인을 놓친다. 이 버전의 재시도 경로는 `default` 조회를 소진하면 `ConfigClientFailFastException`을 부트스트랩 컨텍스트가 닫힐 때 던지도록 등록한다. 뒤의 프로파일을 조회할 수 있어도 먼저 기록된 실패는 남는다.

#### 두 경로가 모두 200인데 한도 10이 남은 이유

첫 행처럼 두 응답을 모두 받았다. 로컬 서버가 각 응답에 넣은 `propertySources[0].name`만 바꾸고 `inventory.limit`은 그대로 10과 20을 보냈다.

| 설정 소스 이름 | 환경에 남은 소스 | 최종 한도 |
|---|---|---:|
| `settings/default`, `settings/prod` | 두 개 | 20 |
| 둘 다 `settings` | 한 개 | 10 |

Config Client는 받은 이름 앞에 `configserver:`를 붙인다. Boot가 설정 소스를 추가할 때 같은 이름이 있으면 기존 항목을 제거하고 넣는다. 둘째 실행에서는 `configserver:settings`에 기본값 10만 남았다. Config Server를 모의할 때도 서로 다른 파일의 이름을 구별해야 프로파일별 우선순위를 확인할 수 있다.

### Q. `@RefreshScope`를 갱신하면 진행 중인 요청의 한도도 바뀔까?
이미 복사한 한도는 그대로다. `@RefreshScope` 프록시는 갱신 후 첫 호출에서 새 대상을 만든다. Spring Cloud Context 5.0.3·5.1.0에서 대상 빈의 생성자가 재고 조회 한도 값을 읽어 보관하는 예를 보자.

| 같은 인스턴스에서 진행한 순서 | 프록시로 읽은 한도 | 첫 요청이 이미 복사한 값 |
|---|---:|---:|
| 처음 생성, 설정값 10 | 10 | 10 |
| Environment의 값만 20으로 변경 | 10 | 10 |
| 해당 빈의 스코프 캐시를 비우고 다음 호출 | 20 | 10 |

생성자 바인딩을 쓰는 `@ConfigurationProperties` 레코드, 기본 갱신 제외 대상인 `HikariDataSource`, AOT·네이티브 환경에는 별도 제약이 있다. [[#재바인딩 도중에는 어느 한도가 보일까?|일반 빈의 재바인딩]]은 기존 객체를 변경하므로 위 프록시의 대상 교체와 동작이 다르다.

#### 재고 클라이언트는 어느 주소를 다시 읽는가?

[[HTTP Service Client와 선언형 호출|InventoryApi]]를 담은 두 컨텍스트를 Spring Cloud Context 5.1.0에서 확인했다. 각 컨텍스트에서 클라이언트를 처음 쓸 때 주소는 서버 A였다. 실행 중 Environment의 주소를 서버 B로 바꾸고, refresh scope를 비운 뒤에도 같은 주입 참조로 `find(1L)`을 호출했다.

| `@RefreshScope` 선언 위치 | 설정 변경 직후 | scope 갱신 뒤 |
|---|---|---|
| `@Configuration` 클래스에만 | 서버 A | 서버 A |
| 클라이언트를 만드는 `@Bean` 메서드 | 서버 A | 서버 B |

클래스에 붙인 선언은 그 설정 클래스의 범위를 정한다. 각 `@Bean`은 자기 범위를 사용한다. 둘째 구성은 `proxyMode = ScopedProxyMode.INTERFACES`로 클라이언트의 인터페이스 프록시를 주입했다. 이 프록시는 그대로 있고, 다음 호출에서 새 주소를 읽어 만든 클라이언트에 위임했다.

### Q. Kubernetes에서 재고 인스턴스를 찾으려면 Eureka가 필요할까?
클러스터 안에서 일반적인 ClusterIP Service로 요청을 보내면 Eureka 없이도 된다. DNS가 Service 이름을 ClusterIP로 해석하고 kube-proxy나 CNI 데이터 경로가 [[Kubernetes 핵심 오브젝트#Service는 고정 포트를 각 Pod의 포트로 연결한다|Pod의 포트로 연결]]한다. VM까지 함께 찾거나 애플리케이션이 직접 메타데이터를 보고 대상을 고른다면 별도 `DiscoveryClient`가 필요한지 검토한다.

### Q. 서비스 메시를 쓰면 누가 재고 인스턴스를 고를까?
Istio 사이드카 구성에서는 프록시가 제어부에서 받은 후보와 정책에 따라 대상을 고른다. [[#후보가 두 개면 재고 요청도 두 번 보낼까?|앱 내부에서 직접 선택한 예]]와 달리 앱은 보통 기존 서비스 주소로 호출한다. 언어마다 탐색·보안 정책을 구현하는 부담은 줄고 프록시와 제어부를 운영할 비용이 생긴다. [[서비스 메시#사이드카 모드 vs 앰비언트 메시|프록시를 어디에 배치하는지]]도 확인한다.

### Q. Eureka에서 등록을 지웠는데 왜 요청이 올까?
다른 클라이언트가 아직 이전 목록을 쓸 수 있다. 서버에서 A의 등록을 지워도 주문 서비스가 목록을 다시 받기 전에는 A를 고를 수 있다. Eureka 클라이언트의 기본 목록 조회 간격은 30초다.

등록을 지우지 못하고 A가 중단된 경우에는 서버가 임대(lease) 만료도 감지해야 한다. 기본 갱신 신호(heartbeat) 간격은 30초, 만료 기간은 90초다. 갱신 신호가 임계치보다 적게 도착하면 서버의 자기 보호 모드(self-preservation mode)가 대량 제거를 막을 수 있다. 서버의 만료 검사와 클라이언트의 목록 갱신도 남아 있어 90초를 전체 전파 시간으로 쓸 수 없다.

종료 시 신규 요청 유입을 막고 등록 해제나 상태 변경을 알린다. 변경을 전파하고 진행 중인 요청을 마칠 시간을 둔다.

### Q. `prod` 설정의 이전 버전을 읽으려면 어떤 값을 바꿀까?
Git 백엔드에서는 `profile`을 그대로 두고 `label`에 원하는 커밋 ID나 태그를 지정할 수 있다. 예를 들어 `/orders/prod/v2`에서 `/orders/prod/v1`로 바꾸면 같은 운영 프로파일을 두 Git 태그에서 읽는다. `/orders/live/v2`로 바꾸면 같은 버전에서 다른 프로파일을 요청한 셈이다.

비밀은 평문 Git 저장을 피하고 Vault 등 비밀 저장소 또는 `{cipher}` 암호화를 사용한다. 복호화 키는 저장소와 분리하고 Config API, refresh/암호화 엔드포인트의 인증·권한도 별도로 제한한다.

## 관련 개념
- [외부 설정과 ConfigurationProperties](../설정과%20확장/외부%20설정과%20ConfigurationProperties.md) — 설정 소스 두 곳에서 같은 목록을 지정하면 어떤 항목이 최종 설정에 들어오는지 살펴본다.
- [Actuator와 헬스체크](../Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)
- [Kubernetes 핵심 오브젝트](../../인프라와%20운영/오케스트레이션/Kubernetes%20핵심%20오브젝트.md) — 클라이언트가 인스턴스를 고르는 경로와 Kubernetes Service 주소로 연결하는 경로를 비교한다.
- [오토스케일링](../../인프라와%20운영/오케스트레이션/오토스케일링.md)

## 참고 자료

Spring Cloud 2025.1·2026.0과 Boot 4.x의 호환 조합에서 Config 5.0·5.1, Commons 5.1.0과 Netflix 5.0.x를 다룬다. 재바인딩은 Cloud Context 5.0.3·5.1.0에서 비교했다.

### 호환 버전과 설정 가져오기

Spring Cloud 2026.0.0(Paddington)은 Boot 4.2.0 기반이며 Config 5.1.0을 포함한다. 2025.1(Oakwood)은 Config 5.0.x와 Boot 4.0.x 조합이고 2025.1.2부터 Boot 4.1.x도 지원한다. Boot를 올릴 때는 버전 조합을 관리하는 Cloud BOM과 각 프로젝트의 지원 범위를 함께 확인한다.

- [Spring Cloud 프로젝트](https://spring.io/projects/spring-cloud/) — Oakwood의 Boot 4.0·4.1 호환 범위.
- [Spring Cloud 2026.0.0 릴리스](https://spring.io/blog/2026/11/20/spring-cloud-2026-0-0-has-been-released/) — Boot 4.2.0 기반과 Config 5.1.0 구성.
- [Config Server의 Git 백엔드](https://docs.spring.io/spring-cloud-config/reference/server/environment-repository/git-backend.html) — 설정 경로의 label과 Git 버전의 대응.
- Boot 4.2.1 [ConfigDataEnvironment](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/core/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataEnvironment.java) · Framework 7.1.1 [MutablePropertySources](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/core/env/MutablePropertySources.java) — Config Data를 환경에 추가하는 순서와 같은 이름의 소스 처리.
- Boot 4.2.1의 [리소스 후보 구성](https://github.com/spring-projects/spring-boot/blob/v4.2.1/core/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataLocationResolvers.java#L90-L121)과 [조회 순서](https://github.com/spring-projects/spring-boot/blob/v4.2.1/core/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataImporter.java#L104-L130) — 프로파일별 후보 추가, 역순 조회와 중복을 건너뛰는 조건.
- [Config Client 5.1.0의 리소스 선택](https://github.com/spring-cloud/spring-cloud-config/blob/v5.1.0/spring-cloud-config-client/src/main/java/org/springframework/cloud/config/client/ConfigServerConfigDataLocationResolver.java#L230-L276) — 기본 단계와 프로파일 적용 단계에서 조회할 리소스 생성.
- [ConfigServerConfigDataResource 5.1.0 소스](https://raw.githubusercontent.com/spring-cloud/spring-cloud-config/v5.1.0/spring-cloud-config-client/src/main/java/org/springframework/cloud/config/client/ConfigServerConfigDataResource.java) — 원격 설정을 조회할 프로파일과 같은 리소스인지 판정하는 기준.
- [Config Client 5.1](https://docs.spring.io/spring-cloud-config/reference/client.html) — Config Data import·기동 실패 조건·재시도 설정과 횟수.

### 연결 실패와 재시도

- [Config Client 5.0](https://docs.spring.io/spring-cloud-config/reference/5.0/client.html) — Spring Retry·AOP 의존성 기반 재시도.
- [ConfigServerConfigDataLoader 5.1.0](https://raw.githubusercontent.com/spring-cloud/spring-cloud-config/v5.1.0/spring-cloud-config-client/src/main/java/org/springframework/cloud/config/client/ConfigServerConfigDataLoader.java) — 필수 import와 fail-fast 처리, 재시도 실패 시 부트스트랩 종료 콜백 등록.
- [RetryTemplateFactory 5.1.0](https://raw.githubusercontent.com/spring-cloud/spring-cloud-config/v5.1.0/spring-cloud-config-client/src/main/java/org/springframework/cloud/config/client/RetryTemplateFactory.java) — 최초 시도를 뺀 재시도 횟수 계산.

### 서비스 탐색과 대상 선택

- [Eureka Client](https://docs.spring.io/spring-cloud-netflix/reference/spring-cloud-netflix.html) — Eureka 등록·heartbeat·캐시·자기 보호.
- [Eureka config properties](https://docs.spring.io/spring-cloud-netflix/reference/configprops.html) — heartbeat·lease·fetch 기본값.
- [Cloud Commons](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/common-abstractions.html) — `SimpleDiscoveryClient`의 고정 목록과 `@LoadBalanced` 빌더 구성.
- [RoundRobinLoadBalancer 5.1.0](https://github.com/spring-cloud/spring-cloud-commons/blob/v5.1.0/spring-cloud-loadbalancer/src/main/java/org/springframework/cloud/loadbalancer/core/RoundRobinLoadBalancer.java) · [BlockingLoadBalancerClient](https://github.com/spring-cloud/spring-cloud-commons/blob/v5.1.0/spring-cloud-loadbalancer/src/main/java/org/springframework/cloud/loadbalancer/blocking/client/BlockingLoadBalancerClient.java) — 시작 위치와 다음 인스턴스 선택, 후보가 없을 때의 예외.
- [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/) — Service·EndpointSlice·DNS의 역할.
- [Istio Architecture](https://istio.io/latest/docs/ops/deployment/architecture/) · [Ambient mode](https://istio.io/latest/docs/ambient/overview/) — 메시 제어부와 데이터 경로, 사이드카 없는 구성.

### 설정 변경과 재바인딩

- [Refresh Scope](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/application-context-services.html) — Environment Changes·Refresh Scope의 차이, 프록시 재생성과 재바인딩 제한.
- [ConfigurationPropertiesRebinder 5.0.3](https://raw.githubusercontent.com/spring-cloud/spring-cloud-commons/v5.0.3/spring-cloud-context/src/main/java/org/springframework/cloud/context/properties/ConfigurationPropertiesRebinder.java) · [5.1.0](https://github.com/spring-cloud/spring-cloud-commons/blob/v5.1.0/spring-cloud-context/src/main/java/org/springframework/cloud/context/properties/ConfigurationPropertiesRebinder.java) — 기본값 초기화와 새 인스턴스에 바인딩한 뒤 값 복사, 동시 읽기 한계.
