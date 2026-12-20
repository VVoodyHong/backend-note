---
category: "캐시/캐시 실전 패턴"
tags: ["cache", "hot-key", "redis", "redis-cluster", "load-balancing"]
aliases: ["핫키"]
updated: 2026-12-20
---

# Hot Key 대응 전략

## 핵심 정의
핫키(hot key)는 요청이 집중되는 캐시 키다. 실시간 랭킹 하나를 모두가 조회하면 Redis Cluster 전체의 평균 CPU에는 여유가 있어도 랭킹 키를 읽는 노드의 CPU나 네트워크가 먼저 포화될 수 있다.

[[#조회 횟수와 전송량이 가리키는 키|키별 접근 빈도]]와 노드별 부하를 함께 본다. 쓰기는 해당 키를 맡은 주 서버(프라이머리)에 모이고 읽기는 클라이언트가 복제본도 사용하는지에 따라 달라진다.

## 동작 원리 / 구조

### 왜 샤딩(sharding)만으로는 해결되지 않는가

[[Redis Cluster#키가 슬롯과 노드로 가는 경로|Redis Cluster]]는 각 키에 해시 슬롯(hash slot) 번호를 매긴다. 여기서는 프라이머리 A·B·C가 각각 슬롯 `0–5460`, `5461–10922`, `10923–16383`을 맡고 읽기도 프라이머리로 보낸다.

```mermaid
flowchart TD
    accTitle: 같은 랭킹 키 초당 300회가 한 노드로 몰리는 경로
    accDescr: 전체 초당 조회 1,000회 중 300회가 hot:ranking으로 향한다. 이 키는 언제나 슬롯 12046을 쓰므로 프라이머리에서 읽는 구성에서는 그 슬롯의 소유자 C가 300회를 모두 처리한다.
    R["전체 1,000회/초 중<br/>300회가 hot:ranking 조회"] --> K["같은 키 → 같은 슬롯 12046"]
    K --> C["슬롯을 담당하는 C에<br/>이 키의 GET 300회/초"]
```

노드를 늘려도 `hot:ranking`의 슬롯은 12046이다. 담당 노드를 C에서 A로 바꾸면 300회가 모두 A로 옮겨 간다. 요청을 나누려면 앱의 로컬 캐시(L1)에서 조회를 끝내거나 다른 사본에서도 읽을 수 있어야 한다.

### 조회 횟수와 전송량이 가리키는 키

`redis-cli`로 측정할 Redis 8.6 이상 노드에 접속한다. 연습용 노드에서는 `rank:small`에 1바이트, `rank:big`에 8 KiB 값을 미리 넣어 둔다. `METRICS 2`는 CPU와 네트워크 두 지표를, `COUNT 3`은 각 지표의 상위 키 세 개를 뜻한다.

```redis
HOTKEYS START METRICS 2 CPU NET COUNT 3 DURATION 60
```

Redis 8.12.2의 단일 노드에서 두 키에만 `GET`을 보냈다. 60초가 지나기 전에 `HOTKEYS STOP`으로 추적을 멈추고 `HOTKEYS GET`의 `by-net-bytes`를 읽었다.

| 키 | `GET` 횟수 | 누적 바이트 |
|---|---:|---:|
| `rank:small` | 15 | 555 |
| `rank:big` | 6 | 49,368 |

**덜 자주 읽은 키가 전송량 1위**다. Redis 통신 규약 RESP2로 `rank:big`을 한 번 읽을 때 요청 27바이트, 응답 8,201바이트가 오갔다. 6번이면 `(27 + 8,201) × 6 = 49,368`바이트다. CPU 시간은 `by-cpu-time-us`에서 따로 본다.

**두 키를 한 번에 읽으면?** 같은 값으로 새 추적을 시작해 `MGET rank:small rank:big`만 한 번 보냈다. 요청 45바이트와 응답 8,212바이트를 합치면 8,257바이트다. Redis는 합계를 키 수로 나눈 몫을 키마다 기록한다. 그래서 **두 키 모두 4,128바이트**로 나왔다. 여러 키를 함께 읽는다면 이 순위만으로 어느 값이 큰지 알기 어렵다.

- **추적 세션**은 노드마다 연다. 추적 중 `HOTKEYS START`를 다시 보내면 오류가 난다. 60초 뒤 자동 종료되면 `HOTKEYS STOP`은 `nil`을 반환한다. 결과는 `HOTKEYS GET`으로 읽을 수 있다.
- **측정 범위**는 `SAMPLE`로 추적 비율을, `SLOTS`로 대상 슬롯을 제한한다. 앱 지표에는 모든 키를 레이블로 붙이기보다 샘플링이나 상위 키 집계를 검토한다.
- **접근 빈도**는 `redis-cli --hotkeys`로 추정할 수 있다. 노드가 [[Redis 메모리와 축출 정책#정책의 대상과 실패 방식|사용 빈도에 따라 키를 내보내는 LFU 정책]]인 `allkeys-lfu` 또는 `volatile-lfu`를 쓰는지 먼저 확인한다.

### 대응 기법

| 같은 키의 읽기를 처리할 곳 | 요청 한 건의 행선지 |
|---|---|
| 앱 메모리 | L1 적중이면 해당 프로세스에서 끝난다. |
| Redis 읽기 복제본 | 원래 키가 속한 샤드의 복제본으로 간다. 다른 샤드는 이 키를 보유하지 않는다. |
| 여러 사본 키 | 앱이 사본 키 하나를 고르고 그 슬롯의 노드로 보낸다. 분산 여부는 실제 슬롯 배치에 달려 있다. |

#### 앱 인스턴스의 로컬 캐시

앱 인스턴스 4개가 각각 같은 랭킹을 초당 수천 번 조회한다. 각 로컬 캐시(L1)에서 적재한 뒤 2초가 지나면 만료되고, 조회해도 수명(TTL)은 늘지 않는다. 인스턴스마다 [[로컬 캐시와 멀티레벨 캐시#Caffeine 기반 L1 구성|동시 미스를 한 번의 적재로 병합]]한다. 값 변경이나 조기 축출이 없으면 Redis에서 인스턴스당 약 2초에 한 번 읽는다. 평균은 `4 ÷ 2 = 2회/초`지만, 만료 시각이 같으면 한순간에 4회가 몰릴 수 있다.

#### 여러 슬롯에 사본 키 쓰기

랭킹을 세 키 `hot:ranking:0`·`hot:ranking:1`·`hot:ranking:2`에 복사한다. 클라이언트는 읽을 때 무작위로 한 키를 고르고, 쓸 때는 세 키를 모두 갱신한다.

Java 서비스의 `RedisTemplate<String, Ranking>`에 `Ranking`용 값 직렬화기를 설정한다. 키에는 `setKeySerializer(StringRedisSerializer.UTF_8)`을 적용해 `redis-cli`에 입력한 키와 바이트를 맞춘다. 세 사본은 차례로 갱신한다.

```java
private static final int COPY_COUNT = 3;

public Ranking getRanking() {
    int copyIndex = ThreadLocalRandom.current().nextInt(COPY_COUNT);
    return redisTemplate.opsForValue().get("hot:ranking:" + copyIndex);
}

public void updateRanking(Ranking ranking) {
    for (int i = 0; i < COPY_COUNT; i++) {
        redisTemplate.opsForValue().set(
            "hot:ranking:" + i, ranking, Duration.ofMinutes(1)
        );
    }
}
```

Redis 8.12.2에서 `CLUSTER KEYSLOT`으로 확인한 사본 0·1·2의 슬롯은 각각 15695, 11630, 7437이다. 앞의 두 슬롯을 C가 맡고 마지막 슬롯을 B가 맡는다. 랭킹 조회 300회/초를 세 키에 똑같은 확률로 보내면 사본당 평균 100회/초다.

| 읽을 키 | C의 GET/초 | B의 GET/초 |
|---|---:|---:|
| 원래 `hot:ranking` | 300 | 0 |
| 사본 0·1·2 | 200 | 100 |

**자바 코드와 CLI에서 담당 노드가 다르면?** Spring Data Redis 4.2.1에서 `hot:ranking:0`을 UTF-8로 직렬화한 13바이트는 슬롯 15695(C)에 배정됐다. 키 직렬화 설정을 빼면 JDK 직렬화로 만든 20바이트가 슬롯 2175(A)에 배정됐다. 자바의 `String` 타입은 같아도 Redis가 받은 키가 다르다.

**일부 사본만 갱신되면?** 0·1번에 이전 랭킹이 있고 2번은 만료됐다. `updateRanking()`이 0번을 갱신한 직후 예외로 중단되면 `getRanking()`이 고른 키에 따라 새 값, 옛값, `null` 중 하나가 나온다. 이 코드는 다른 사본이나 원본으로 재시도하지 않는다.

#### 해당 샤드의 복제본에서 읽기

복제 지연(replication lag)을 허용할 수 있다면 원래 키를 같은 샤드의 복제본(replica)에서 읽어 프라이머리의 부하를 줄인다. 이 샤드 전체가 포화되면 다른 샤드에 여유가 있어도 활용할 수 없다.

#### 클라이언트 사이드 캐싱과 무효화 알림

Redis 6.0+에서는 클라이언트가 `CLIENT TRACKING`을 활성화해 읽은 키의 무효화 알림을 받을 수 있다. RESP3는 같은 연결에서 push 메시지를 받을 수 있다. RESP2는 별도 연결로 알림을 보내도록 `REDIRECT`를 구성한다. 클라이언트가 로컬 캐시에서 값을 찾으면 Redis에 요청하지 않는다.

추적 연결이 끊기면 클라이언트는 보관한 값을 버리거나 다시 동기화한다. 선택한 핫키만 캐시한다면 [[로컬 캐시와 멀티레벨 캐시#OPTIN에서 추적할 읽기를 지정한다|조회와 무효화 추적이 함께 등록되는 조건]]을 확인한다.

### GEO 인덱스와 검색 결과 캐시

`GEOSEARCH chargers:fra`에 넘기는 중심이나 반경을 바꿔도 클러스터가 해싱하는 키는 `chargers:fra` 하나다. 인덱스 읽기를 여러 노드로 보내려면 **어떤 노드에 같은 데이터가 있는지**를 먼저 구분한다.

| 인덱스 배치 | 검색할 곳 | 위치를 갱신하는 쪽 |
|---|---|---|
| 샤드의 읽기 복제본 | 원본 또는 복제본 한 곳 | 원본에 쓰면 Redis가 복제 |
| 앱이 전체 인덱스 복제 | 사본 키 중 한 개 | 앱이 모든 사본에 반영 |
| 앱이 지역별로 분할 | 검색 원과 겹치는 모든 지역 키 | 앱이 해당 지역에 반영 |

읽기 복제본은 연결에 `READONLY`를 설정해 조회하며, 최근의 위치 변경이 아직 도착하지 않았을 수 있다. 앱이 `chargers:fra:0`·`chargers:fra:1`로 복제할 때는 두 키가 실제로 다른 노드에 배치됐는지 확인한다. 지역별 분할이라면 경계 너머의 충전기도 포함하도록 여러 키에서 얻은 결과를 합쳐 거리순으로 정렬한다.

**검색 결과**를 캐싱할 때는 기준이 달라진다. [[Redis 자료구조#GEO 반경 검색에서 후보와 거리 판정|충전기 세 곳 예제]]의 같은 중심에서 반경 1 km 결과는 `[A, B]`, 0.5 km 결과는 `[A]`다. 위치 변경을 얼마나 늦게 반영해도 되는지에 따라 결과를 만료하거나 무효화한다.

- **최종 목록을 재사용**할 때는 인덱스·중심 좌표·반경과 결과를 바꾸는 필터·정렬·개수 제한을 캐시 키에 반영한다.
- **같은 격자의 사용자들이 후보를 공유**한다면 각 사용자의 검색 원을 모두 덮는 후보 목록을 캐싱한다. 응답할 때는 실제 중심과 반경으로 다시 거른다.

## 실무 관점
- 이벤트 전에 노드별 CPU와 네트워크 처리량을 측정한다. 인기 키는 [[캐시 워밍 전략#배치 사전 적재 예시|트래픽이 오기 전에 채운다]].
- **캐시가 적중해도 노드가 포화되는가?** 그렇다면 로컬 캐시나 복제 키로 읽기를 분산한다. 만료 후 원본 조회가 몰리는 스탬피드라면 [[캐시 스탬피드#같은 키의 적재 요청 병합(singleflight)|같은 값의 재적재 요청을 합친다]].
- **일부 사본만 갱신됐다면** 사본별 버전과 실패 기록을 확인한다. 실패한 쓰기를 다시 보낼 때 더 최신 랭킹을 덮지 않도록 버전을 비교한다.
- **슬롯을 옮긴 뒤에도** 노드별 CPU, 송수신 바이트, 슬롯별 처리량을 비교한다. 랭킹 키 하나의 슬롯만 옮기면 초당 300회가 모두 새 노드로 간다. [[#여러 슬롯에 사본 키 쓰기|세 사본을 두 노드에 나눈 예]]에서는 평균 200회와 100회로 갈렸다.

## 심화 Q&A

### Q. 복제 키에 같은 hash tag를 붙여 한 번에 갱신하면 읽기 부하도 분산되는가?
같은 해시 태그를 쓰면 사본을 늘려도 한 프라이머리가 모든 키를 맡는다. Redis Cluster 8.12.2에서 `hot:{ranking}:0`부터 `hot:{ranking}:2`까지는 중괄호 안의 `ranking`만으로 슬롯 7709가 정해져 프라이머리 B가 읽기를 모두 처리했다.

대신 같은 슬롯에 있어 한 명령으로 세 키를 바꿀 수 있다. 앞의 Java 예제처럼 TTL을 1분씩 둔 뒤 `MSET`으로 덮어쓰니 세 키의 `TTL`이 모두 `-1`로 바뀌었다. 새 값에도 1분을 지정하려면 Redis 8.4부터 지원하는 `MSETEX`를 쓸 수 있다.

```redis
MSETEX 3 hot:{ranking}:0 v3 hot:{ranking}:1 v3 hot:{ranking}:2 v3 EX 60
```

이 명령 직후 세 키 모두 TTL이 60초였다. 여러 노드로 나눈 사본에는 이 조합을 쓸 수 없다. 파이프라인으로 보내더라도 사본별 갱신 결과와 실패 복구를 따로 관리한다.

### Q. 랭킹 사본은 앱과 Redis 중 어디에 두는가?
각 앱에 메모리 여유가 있고 랭킹 변경이 늦게 보여도 된다면 L1에 둔다. 앱마다 캐시를 유지하기 어렵거나 여러 서비스가 같은 Redis를 쓴다면 Redis에 사본 키를 두는 방법을 검토한다. 두 방식을 조합하면 L1 미스 때만 Redis의 사본 키를 읽는다.

### Q. 사본 키를 늘리면 읽기 부하가 항상 더 잘 분산되는가?
사본을 더 만들어도 가장 바쁜 노드의 부하가 늘 수 있다. [[#여러 슬롯에 사본 키 쓰기|초당 300회 조회하는 랭킹]]에 `hot:ranking:3`과 `hot:ranking:4`를 차례로 추가했다. 3번은 A의 슬롯 3372, 4번은 C의 슬롯 15819였다. 아래는 사본을 같은 확률로 선택할 때의 기댓값이다.

| 사본 수 | C가 맡는 번호 | C의 GET/초 |
|---|---|---:|
| 3개 | 0·1 | 200 |
| 4개 | 0·1 | 150 |
| 5개 | 0·1·4 | 180 |

다섯 번째 사본이 C에 들어가면서 C의 몫이 절반에서 5분의 3으로 늘었다. 쓰기도 랭킹 한 번에 다섯 건으로 늘어난다. `COPY_COUNT`를 늘리기 전 실제 슬롯 배치와 사본별 갱신 비용을 확인한다.

### Q. L1에서 어떤 키를 지울지 누가 알려 줄까?
앱이 직접 관리하면 TTL이나 Pub-Sub 알림을 기준으로 버릴 키를 정한다. Redis의 [[#클라이언트 사이드 캐싱과 무효화 알림|클라이언트 사이드 캐싱]]에서는 서버가 추적 중인 키의 변경을 통지한다. 라이브러리의 지원 버전과 연결 단절 시 캐시 폐기·재동기화, 늦은 응답의 재적재 방지, 로컬 용량 관리를 확인한다.

### Q. 나중에 로그만 보고 핫키를 찾으면 늦을까?
집계가 끝나기 전에 한 노드에서 타임아웃이 시작될 수 있다. 전체 평균에 가려지지 않도록 노드별 CPU·네트워크를 감시한다. `HOTKEYS`는 추적을 켠 구간의 키만 보여 주므로 과거 요청을 특정하려면 그때 남긴 로그나 지표도 필요하다.

### Q. 배포 직후에도 Redis 한도를 지키려면 L1 적중률이 얼마여야 하는가?
예상 피크가 초당 20,000회이고 Redis 프라이머리 한 대가 목표 지연을 지키며 초당 4,000회 처리한다면 L1 적중률은 최소 80%여야 한다. 응답 크기는 같고 다른 키의 부하와 요청 병합은 없다고 가정한다.

```text
평상시 적중 90% · 미스 10%
  20,000 × 0.1 = 2,000회/초
재배포 적중 70% · 미스 30%
  20,000 × 0.3 = 6,000회/초
```

미스 비율이 `4,000 ÷ 20,000 = 20%` 이하여야 한도를 지킨다. 재배포 때는 초당 2,000회가 초과된다. 실제 한도에서 다른 키가 쓸 처리량을 빼고, 배포나 동시 만료 직후의 낮은 적중률로 부하를 검증한다.

## 관련 개념
- [캐시 스탬피드](../캐시%20전략/캐시%20스탬피드.md)
- [로컬 캐시와 멀티레벨 캐시](../캐시%20전략/로컬%20캐시와%20멀티레벨%20캐시.md)
- [Redis Cluster](../Redis/Redis%20Cluster.md)
- [캐시 워밍 전략](캐시%20워밍%20전략.md)

## 참고 자료

- [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) — 슬롯과 노드 분배, 단일 키의 확장 제약, Hash tags 절의 같은 슬롯 배치와 다중 키 제약.
- [Redis 8.12.2 cluster.h](https://github.com/redis/redis/blob/8.12.2/src/cluster.h#L60-L78) — `keyHashSlot`이 중괄호로 묶인 부분만 해싱하는 조건.
- [RedisTemplate 4.2.1](https://github.com/spring-projects/spring-data-redis/blob/4.2.1/src/main/java/org/springframework/data/redis/core/RedisTemplate.java#L144-L157) · [StringRedisSerializer](https://github.com/spring-projects/spring-data-redis/blob/4.2.1/src/main/java/org/springframework/data/redis/serializer/StringRedisSerializer.java) · [CLUSTER KEYSLOT](https://redis.io/docs/latest/commands/cluster-keyslot/) — 기본 JDK 직렬화와 UTF-8 문자열 키의 슬롯 비교.
- [HOTKEYS START](https://redis.io/docs/latest/commands/hotkeys-start/) · [HOTKEYS GET](https://redis.io/docs/latest/commands/hotkeys-get/) — Redis 8.6+: METRICS·COUNT·SAMPLE 확률·SLOTS 구문.
- Redis 8.12.2의 [명령별 송수신 바이트](https://github.com/redis/redis/blob/8.12.2/src/server.c#L4514-L4522) · [키 수로 나누는 계산](https://github.com/redis/redis/blob/8.12.2/src/hotkeys.c#L117-L124) · [키별 집계](https://github.com/redis/redis/blob/8.12.2/src/hotkeys.c#L149-L162) — 한 명령에 키가 여러 개일 때의 처리.
- [HOTKEYS STOP](https://redis.io/docs/latest/commands/hotkeys-stop/) · [Redis 8.12.2 hotkeys.c](https://github.com/redis/redis/blob/8.12.2/src/hotkeys.c#L471-L500) — 추적 중지 후 남은 결과와 세션이 없는 경우의 `GET` 응답.
- [Scaling Memcache at Facebook](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) — NSDI 원 논문, hot key·클라이언트 부하 및 복제 설계.
- [READONLY](https://redis.io/docs/latest/commands/readonly/) · [GEOSEARCH](https://redis.io/docs/latest/commands/geosearch/) — Redis Cluster 3.0+ 복제본 연결의 읽기·지연 허용 범위, Redis 6.2+ 단일 GEO 키의 검색 조건.
- [MSET](https://redis.io/docs/latest/commands/mset/) · [MSETEX](https://redis.io/docs/latest/commands/msetex/) — 같은 슬롯 사본의 일괄 변경과 Redis 8.4부터 가능한 일괄 TTL 지정.
- [Client-side Caching Reference](https://redis.io/docs/latest/develop/reference/client-side-caching/) — Redis 6.0+ tracking, RESP3 push와 RESP2 redirect, 연결 단절 후 캐시 처리.
