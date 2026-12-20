---
category: "인프라와 운영/모니터링과 로깅"
tags: ["operations", "elk", "elasticsearch", "prometheus", "grafana", "logging", "monitoring"]
updated: 2026-12-20
---

# ELK와 Prometheus Grafana

## 핵심 정의
주문 API의 실패율이 언제부터 올랐는지는 메트릭(metrics)으로, 그 시간에 주문 42가 실패한 이유는 로그로 찾는다. Prometheus는 메트릭을 시계열로 수집·저장하고 경보 규칙을 평가한다. Grafana는 그 값을 대시보드로 보여 준다.

ELK는 Logstash로 로그를 가공하고 Elasticsearch에 색인해 Kibana에서 검색하는 구성이다. Elastic Stack은 Beats·Elastic Agent 같은 수집 도구도 포함한다. Grafana에서 두 저장소를 조회하면 같은 시간대의 지표와 로그를 함께 볼 수 있다.

그래프가 비었다면 [[#기대 목록으로 복제본 하나의 누락을 찾는다|수집 대상과 메트릭 중 무엇이 빠졌는지]] 확인한다. 주문 42가 검색되지 않으면 [[#작은 로그 파일이 Filebeat 출력까지 도달했을까?|수집기가 로그를 보낸 시점]]과 [[#주문 42를 리프레시 전후에 세 가지 방법으로 조회하기|검색에 나타난 시점]]을 구분한다.

## 동작 원리 / 구조

### ELK 스택 데이터 흐름

```mermaid
flowchart LR
    accTitle: 로그 파일이 Kibana 검색에 나타나는 경로
    accDescr: Filebeat가 수집하고 Logstash가 파싱·변환한 로그를 Elasticsearch에 저장한다. Kibana는 저장된 로그를 조회한다.
    FB["Filebeat<br/>앱 로그 수집"] --> LS["Logstash<br/>파싱·변환"]
    LS --> ES[("Elasticsearch<br/>문서 저장")]
    KB["Kibana"] -->|검색| ES
```

파일에 한 줄이 있는데 Kibana에서 검색되지 않는다면 **파일을 읽었는지 → 문서로 저장했는지 → 검색에 보이는지**를 차례로 확인한다.

### 작은 로그 파일이 Filebeat 출력까지 도달했을까?

Filebeat 9.5.7에서 `filestream` 입력과 콘솔 출력을 연결했다. 개행을 포함해 80바이트인 주문 로그 한 줄과 1,100바이트인 별도 파일을 같은 디렉터리에 두었다. 두 설정에서 모두 큰 파일은 수집됐다. 작은 파일은 지문(fingerprint)을 계산하는 방식에 따라 결과가 달랐다.

| 작은 파일의 상태 | 기본 설정 | 고정 길이 지문만 사용 |
|---|---|---|
| 80바이트 한 줄로 유지 | 첫 줄 수집 | 첫 줄 대기 |
| 새 줄을 추가해 1,024바이트 초과 | 추가한 줄만 새로 수집 | 처음 줄과 추가한 줄을 함께 수집 |

기본값은 작은 파일도 추적하는 *growing fingerprint*다. `file_identity.fingerprint.growing: false`로 고정하고 기본 지문 구간(처음 1,024바이트)을 사용하면 그 구간을 확보하기 전까지 기다린다. 작은 파일이 검색에 나타나지 않을 때는 Filebeat의 버전·설정과 출력 이벤트부터 확인한다. 이미 출력됐다면 이후의 파싱·인덱싱을 확인한다.

#### 큰 파일에서 마지막 줄만 보이지 않는 경우

Filebeat 9.6.0의 `filestream` 입력으로 한 파일을 읽었다. 주문 42와 43의 로그 본문은 각각 1,099바이트다. 첫 줄 끝에만 한 바이트짜리 줄바꿈 문자(LF)를 썼다. 괄호 안은 출력 이벤트의 `log.offset`이다. 파일의 첫 바이트를 0으로 센 시작 위치다.

```text
파일 2,199바이트
  주문 42 + LF → 출력 (0)
  주문 43      → 대기

끝에 LF 추가 · 2,200바이트
  주문 43 + LF → 출력 (1,100)
```

두 번째 줄은 첫 본문 1,099바이트와 LF 한 바이트를 지난 위치에서 시작한다. 첫 줄이 이미 출력됐는데 마지막 줄만 빠졌다면 그 줄 끝의 개행을 확인한다.

#### 재시작 뒤 주문 42와 43이 또 보인다면

앞의 두 줄을 출력한 Filebeat 9.6.0을 정상 종료하고 같은 파일 끝에 주문 44 한 줄을 추가했다. 세 줄 모두 개행을 포함해 1,100바이트다. 이전 입력의 `id`는 `orders`였다.

Filebeat는 파일을 어디까지 읽었는지 레지스트리(registry)에 기록한다. 기본 경로는 `${path.data}/registry`다. 아래는 각 설정으로 다시 시작한 뒤 콘솔에 출력된 주문 번호다.

| 입력 설정 | 기존 레지스트리 | 빈 레지스트리 |
|---|---|---|
| `orders` 유지 | 44 | 42, 43, 44 |
| `orders-v2`로 변경 | 42, 43, 44 | 42, 43, 44 |
| 변경 후 이전 상태 인계 | 44 | 42, 43, 44 |

마지막 행에서는 새 입력에 `take_over.enabled: true`와 `take_over.from_ids: ["orders"]`를 설정했다. 이 베타 기능은 이전 입력이 멈춰 있고 새 입력이 시작할 때 기존 파일을 수집 대상으로 찾을 수 있어야 한다.

44만 출력된 경우 첫 `log.offset`은 2,200이었다. 42부터 다시 나왔다면 첫 위치는 0이다. 주문이 두 번 처리됐는지 조사할 때는 수집기 재시작 전후에 **같은 파일의 같은 위치를 다시 읽었는지**도 확인한다.

### 색인 결과와 검색에 나타나는 시점

Elasticsearch 9.5.7의 테스트 인덱스에서 `index.refresh_interval=-1`로 자동 리프레시를 껐다. 주문 42의 생성 로그를 쓰고 201을 받은 뒤 문서 ID 조회와 검색(`_search`)을 비교했다. ID 조회는 기본값과 실시간 읽기를 끈 설정(`realtime=false`)으로 나눴다.

| 시점 | 기본 ID 조회 | 비실시간 ID 조회 | 검색 건수 |
|---|---|---|---:|
| 쓰기 응답 `201` 직후 | `200` | `404` | 0 |
| 인덱스에 `_refresh` 호출 뒤 | `200` | `200` | 1 |

ID 조회는 기본으로 실시간 읽기를 사용하지만 검색에 새 문서가 보이려면 리프레시가 필요하다.

이번에는 주문 43을 저장할 때 `refresh=wait_for`를 지정했다. 다른 연결의 기본 ID 조회에는 43이 보이는데도 쓰기 요청은 대기 중이었다. `_refresh`를 호출한 뒤 쓰기 요청이 `201`로 끝났다.

#### 주문 42를 리프레시 전후에 세 가지 방법으로 조회하기

앞 표의 주문 42만 재현한다. `orders-log-test`가 없는 테스트 서버의 Dev Tools 콘솔에 한 요청씩 보낸다.

```http
PUT /orders-log-test
{
  "settings": {
    "index.refresh_interval": "-1",
    "number_of_replicas": 0
  }
}

PUT /orders-log-test/_doc/42
{"event":"order.created","order_id":42}

GET /orders-log-test/_doc/42
GET /orders-log-test/_doc/42?realtime=false
GET /orders-log-test/_search?size=0

POST /orders-log-test/_refresh
GET /orders-log-test/_doc/42
GET /orders-log-test/_doc/42?realtime=false
GET /orders-log-test/_search?size=0
```

### Prometheus + Grafana 데이터 흐름

```mermaid
flowchart TD
    accTitle: Prometheus 지표의 조회와 경보 전달
    accDescr: Prometheus가 앱의 메트릭을 수집하고 규칙을 평가한다. Grafana는 지표를 조회하고 Alertmanager는 발화한 경보의 알림을 전송한다.
    App["앱이 노출한 메트릭"] -->|스크랩 응답| P["Prometheus<br/>저장·규칙 평가"]
    P -->|조회 결과| G["Grafana"]
    P -->|발화한 경보| A["Alertmanager<br/>알림 전송"]
```

그림의 화살표는 데이터가 이동하는 방향이다. **스크랩과 조회 요청은 각각 화살표의 반대쪽에서 시작한다.** Prometheus가 앱에 주기적으로 메트릭을 요청하고(스크랩), Grafana는 PromQL(Prometheus Query Language)로 Prometheus에 조회한다.

주문 API의 두 인스턴스 A·B를 15초 간격으로 읽는 `prometheus.yml`이다. Spring Boot 앱에 Micrometer의 Prometheus 레지스트리를 추가하고 `/actuator/prometheus`를 노출한다. 대상 주소는 실제 값으로 바꾼다.

```yaml
# prometheus.yml 스크랩 설정 예시
scrape_configs:
  - job_name: 'api'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['app-a:8080', 'app-b:8080']
```

이 설정에서 Prometheus는 `job="api"`와 대상별 `instance` 라벨을 붙인다. A를 읽는 데 성공하면 `up{job="api",instance="app-a:8080"}`은 1이다. 이후 조회에 쓸 주문 카운터 `http_requests_total`은 앱이 따로 노출한다고 가정한다.

Grafana에 Prometheus, Elasticsearch나 Loki, Tempo를 데이터 소스로 등록하면 같은 시간대의 메트릭·로그·트레이스를 한 화면에서 볼 수 있다.

### 두 스택 비교

| 궁금한 점 | 로그와 메트릭의 차이 |
|---|---|
| 무엇을 남기나? | ELK는 텍스트·반정형 로그, Prometheus는 시계열 수치다. Grafana는 조회 결과를 보여 준다. |
| 누가 데이터를 가져오나? | 로그는 보통 수집기가 전송한다. Prometheus는 대상의 메트릭을 주기적으로 읽는다. |
| 어떻게 저장하나? | Elasticsearch는 문서의 필드를 색인한다. Prometheus는 시계열 표본을 압축된 청크에 담는다. |
| 무엇을 조사하나? | 한 요청에서 나온 원문은 로그에서, 집단의 오류율·추세와 경보는 메트릭에서 찾는다. |

로그의 저장·조회 비용은 보관량과 색인할 필드에, 메트릭의 저장량은 수집 주기와 라벨 조합 수에 영향을 받는다.

## 실무 관점

- **로그는 검색되는데 필드가 비었다.** Logstash의 grok 필터가 붙인 `_grokparsefailure` 태그와 원문을 비교한다. 로그 형식을 제어할 수 있다면 JSON으로 필드를 구분해 출력한다.
- **검색 노드의 용량이 부족하다.** 변환 비용과 [[#Q. Loki와 Elasticsearch의 보관·조회 비용은 무엇으로 비교하는가?|색인·조회 비용]]을 구분한다. 인덱스 수명 주기 관리(Index Lifecycle Management, ILM)로 오래된 인덱스의 이동과 삭제를 자동화할 수 있다. Elasticsearch에서 `yellow`는 복제 샤드, `red`는 기본 샤드가 하나 이상 할당되지 않은 상태다.
- **메트릭 저장량이 늘었다.** 수집 주기와 새 라벨 조합 수부터 본다. 단일 노드의 보관 범위보다 긴 이력이 필요하다면 Thanos, Mimir, VictoriaMetrics 등과의 연동을 검토한다.
- **경보가 울리지 않는다.** Prometheus나 Grafana에서 규칙이 발화했는지 확인한다. 발화했다면 Alertmanager의 그룹화·억제·라우팅과 실제 전송 결과를 확인한다.

### 카디널리티 폭증을 수집 경계에서 막는다

라벨 카디널리티(label cardinality)를 점검할 때는 전체 라벨 조합이 만드는 시계열 수를 센다. 주문 경로에는 `/orders/{id}`처럼 개수가 제한된 템플릿을 쓰고 사용자·요청·주문 ID는 로그나 트레이스에 남긴다. 수집 뒤 PromQL로 합쳐도 이미 저장한 시계열의 비용은 남는다.

`metric_relabel_configs`는 원본에서 읽은 샘플을 저장 전에 변환하거나 제외한다. `sample_limit`은 그 뒤의 샘플 수를 검사하고 한도를 넘으면 스크랩 전체를 실패로 처리한다. Prometheus 3.16.0에서 같은 대상이 `variant="a"`는 10, `variant="b"`는 20인 게이지를 노출했다. 세 수집 작업에 그 대상으로부터 똑같은 표본 두 개를 보냈다.

| 적용 설정 | 재라벨링 뒤 표본 수 | `up` | 저장된 게이지 |
| --- | ---: | ---: | --- |
| 표본 한도 1 | 2 | 0 | 없음 |
| `b` 표본 제외 · 한도 1 | 1 | 1 | `a`의 10 |
| `variant` 라벨만 제거 | 2 | 1 | `variant` 없는 10 |

세 번째 행에서는 두 표본의 라벨 집합이 같아 충돌했다. `up=1`과 재라벨링 뒤 표본 수 2를 함께 봐도 저장된 시계열은 하나였다. `labeldrop`으로 합산하려 했다면 원천 계측에서 집계하고, 수집 뒤 라벨 조합이 유일한지 확인한다. 한도와 재라벨링은 수집기에서 적용하므로 애플리케이션 쪽 계측 객체 수는 별도로 관리한다.

### 수집 실패와 시계열 누락의 경보를 분리한다

Prometheus 3.16.0에서 `up{job="api"} == 0`은 스크랩 실패를 찾는다. 파일 기반 서비스 디스커버리 목록에서 대상이 빠지면 `up`이 0을 거치지 않고 사라질 수 있다. 반대로 수집이 성공해도 특정 메트릭만 누락될 수 있다.

일반 표본은 만료 표식(staleness marker)이 기록되면 시점 조회에서 빠진다. 메트릭을 노출하는 프로그램(exporter)이 직접 찍은 시각을 `honor_timestamps`로 보존하면 기본 조회 범위(lookback) 5분 안의 마지막 값이 남을 수 있다.

같은 exporter가 시각을 붙여 내보내던 `queue_age=10`만 빼고 두 작업에서 다시 수집했다. 둘 다 `up=1`이었다.

- **현재 값**을 묻는 `queue_age`는 `track_timestamps_staleness`가 기본값(`false`)일 때 10을 돌려줬다. `true`로 바꾸면 결과에서 빠졌다.
- **최근 5분 중 표본이 있었는지** 묻는 `present_over_time(queue_age[5m])`은 둘 다 1이었다.

주문 API의 A·B 중 한 인스턴스에서만 요청 카운터 표본이 사라지면 다음 식이 누락을 잡아낼까?

```promql
absent_over_time(http_requests_total{job="api"}[10m])
```

| 최근 10분 동안 남은 샘플 | 쿼리 결과 |
|---|---|
| A의 샘플이 남아 있고 B의 샘플만 없음 | 빈 결과. A가 있으므로 B 누락을 따로 알리지 않음 |
| 마지막 10분 동안 A·B 모두 일치하는 샘플이 없음 | 값 1인 시계열 반환 |

트래픽이 있어야 처음 생기는 시계열은 [[우아한 성능 저하#Q. HTTP 200이 유지되는 동안 추천 장애를 어떻게 감지할까?|카운터를 0으로 초기화]]하거나 별도 상태 지표를 둬서 무트래픽과 계측 누락을 구별한다.

Grafana 13.3.2의 관리형 경보에서 라벨 조합 일부가 사라지면 기본적으로 첫 평가에는 직전 상태를 유지하고 연속 두 번째 누락에서 `Normal (MissingSeries)`로 종료한다. 측정값이 회복됐다는 뜻은 아니다. 모든 시계열이 사라지면 `No Data`, 쿼리 자체가 실패하면 `Error` 설정을 따른다.

#### 기대 목록으로 복제본 하나의 누락을 찾는다

A와 B가 모두 있어야 하고 A는 계속 정상이다. 기대 목록인 `api_expected_target`은 각 대상에 값 1을 내보낸다. 실제 수집 대상과 별도로 관리하며, `job`과 `instance`는 `up`의 라벨 값과 맞춘다. 다음 세 식을 각각 실행한다.

**수집 실패**를 찾는다. 대상은 있지만 수집을 시도해 실패한 경우다.

```promql
up{job="api"} == 0
```

**대상 누락**을 찾는다. 기대 목록에는 있지만 현재 `up`이 없다.

```promql
api_expected_target{job="api"}
  unless on (job, instance) up{job="api"}
```

**주문 카운터 누락**을 찾는다. 수집에 성공해도 이 메트릭만 빠질 수 있다.

```promql
(up{job="api"} == 1)
  unless on (job, instance) http_requests_total{job="api"}
```

Prometheus 3.17.0의 규칙 테스트에서 B의 이전 표본은 정상이었다. 1분 뒤의 표본과 만료 표식을 바꿔 세 식을 평가했다.

| B의 상태 | B를 반환한 쿼리 |
| --- | --- |
| `up=1`, 주문 카운터 0 | 없음 |
| `up=1`, 주문 카운터 만료 | 주문 카운터 누락 |
| `up=0` | 수집 실패 |
| `up`과 주문 카운터 모두 만료 | 대상 누락 |
| 두 표본 모두 한 번 건너뜀 | 없음. [[SLI SLO와 에러 버짓#5분 실패율의 새 표본이 빠지면 경보가 꺼질까?\|이전 값이 조회됨]] |

`unless`는 오른쪽 값의 크기와 관계없이 라벨이 일치하면 왼쪽에서 제외한다. B가 `up=0`일 때는 대상 누락에 해당하지 않는다. 대상 교체나 정상 축소 뒤에도 기대 목록이 남아 있으면 계속 누락으로 잡히므로 목록 갱신 시점을 배포 흐름에 맞춘다.

### 경보 조건이 사라지면 언제 발화가 끝나는가?

Prometheus 3.16.0에서 주문 에러 버짓의 소진율이 1배를 넘는지 1분마다 평가했다. 두 규칙에 `for: 2m`을 두고, 한쪽에만 `keep_firing_for: 2m`을 추가해 `ALERTS`의 상태를 확인했다.

| 시각 · 조건 | 기본 | 2분 유지 설정 |
|---|---|---|
| 0분 · 처음 초과 | Pending | Pending |
| 2분 · 계속 초과 | Firing | Firing |
| 3분 · 처음 누락 | 종료 | Firing |
| 4분 · 여전히 누락 | 종료 | Firing |
| 5분 · 여전히 누락 | 종료 | 종료 |

3분부터 소진율이 실제로 0이 돼도 표와 결과가 같았다. 경보 종료만으로는 회복과 누락을 구별할 수 없다. [[SLI SLO와 에러 버짓#값이 0이어도 경보가 발화하는 경우|비교식이 0을 남기는 경우]]에는 결과에 시계열이 남아 있는지도 확인한다.

`keep_firing_for`는 이미 발화한 경보에 적용된다. 대기 중인 1분에 조건이 누락되고 2분에 돌아오면 두 규칙 모두 그때부터 다시 2분을 센다.

#### 값이 계속 높아도 경보가 대기하는 경우

같은 주문 소진율에 `for: 2m`을 둔 두 규칙을 1분마다 평가했다. 둘 다 소진율이 1배를 넘으면 활성 상태다. 한쪽은 평가값 `{{ $value }}`를 경보의 `labels`에, 다른 쪽은 `annotations`에 넣었다. 0분부터 소진율은 `2 → 3 → 4 → 4 → 4`배였다.

<details>
<summary>두 조건이 2분 동안 계속 참이면 어느 쪽이 먼저 발화할까?</summary>
<p><strong>값을 주석에 둔 쪽이 먼저 발화한다.</strong> Prometheus 3.16.0의 <code>promtool test rules</code>로 <code>ALERTS</code>와 발화 결과를 확인했다.</p>
<table>
<thead><tr><th>시각 · 소진율</th><th>값이 라벨에 있음</th><th>값이 주석에 있음</th></tr></thead>
<tbody>
<tr><td>0분 · 2배</td><td>대기</td><td>대기</td></tr>
<tr><td>2분 · 4배</td><td>새 라벨로 대기</td><td>발화, 주석에 4배</td></tr>
<tr><td>4분 · 4배</td><td>같은 라벨로 2분 경과, 발화</td><td>계속 발화</td></tr>
</tbody>
</table>
<p>Prometheus는 라벨 조합으로 경보를 식별한다. 소진율이 라벨에 있으면 2배, 3배, 4배가 서로 다른 경보다. 주석에 넣으면 경보를 같은 라벨로 유지하면서 최신 값을 볼 수 있다.</p>
</details>

### 발화한 경보가 당직 알림으로 오지 않는 경우

Alertmanager 0.35.1에 서로 다른 두 경보를 보냈다. 하나는 0.4초 뒤 해소되고, 다른 하나는 발화가 계속됐다. `group_by: [alertname]`으로 두 그룹을 나누고 로컬 웹훅에서 첫 알림을 확인했다. 처음 조회했을 때 Alertmanager API는 두 경보를 모두 활성 상태로 반환했다.

| 첫 알림 대기 `group_wait` | 짧은 경보의 발화 알림 | 계속된 경보의 발화 알림 |
|---|---|---|
| 0초 | 전송 | 전송 |
| 1초 | 전송되지 않음 | 전송 |

짧은 경보는 두 번째 실행에서 새 그룹의 첫 알림을 보내기 전에 해소됐다. 알림이 누락됐다고 판단하기 전에 규칙의 발화 기록, Alertmanager가 받은 상태, 그룹의 첫 전송 대기 시간을 살핀다.

#### 클러스터 라벨이 없어도 경보가 억제되는 경우

Alertmanager 0.35.1에서 `critical` 경보가 있을 때 같은 `cluster`의 `warning`을 억제하도록 설정했다. 각 경보 쌍의 라벨만 바꿔 `/api/v2/alerts`에서 `warning`의 `state`와 `inhibitedBy`에 있는 원인 경보 식별자를 확인했다.

두 설정은 `equal: [cluster]`로 라벨을 비교한다. 두 번째 설정만 대상 경보에 `cluster=~".+"` 조건을 더해 빈 값과 누락을 제외했다.

| 원인 값 | 대상 값 | 값 비교만 | 빈 값 제외 |
|---|---|---|---|
| `east` | `east` | 억제 | 억제 |
| `east` | `west` 또는 없음 | 활성 | 활성 |
| 없음 | 없음 또는 빈 값 | 억제 | 활성 |

`equal`은 누락된 라벨과 빈 값을 같게 본다. 어느 클러스터인지 식별할 수 있을 때만 억제하려면 둘째 설정처럼 대상의 빈 값도 제외한다. 알림이 오지 않으면 원인 경보 ID와 두 경보의 실제 라벨부터 대조한다.

### 히스토그램은 버킷을 합산한 뒤 백분위수를 계산한다

서비스 전체의 p99는 요청 지연 분포를 먼저 합산한 뒤 계산한다. 클래식 히스토그램(classic histogram)에서 `le`는 버킷 상한이므로 합산할 때 남긴다.

```promql
histogram_quantile(
  0.99,
  sum by (job, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

네이티브 히스토그램(native histogram)은 표본 안에 버킷이 들어 있어 `job`만 남기고 합산한다.

```promql
histogram_quantile(
  0.99,
  sum by (job) (
    rate(http_request_duration_seconds[5m])
  )
)
```

같은 주문 API의 A·B에서 5분간 매분 같은 분포를 기록한 **클래식 히스토그램**이다. 표에는 각 상한(`le`) 이하인 누적 요청 수의 분당 증가분을 썼다. 두 인스턴스 모두 1초를 넘은 요청은 없어 전체 건수를 세는 `+Inf` 버킷의 증가분도 1초 열과 같다.

| 인스턴스 | 0.1초 이하 | 1초 이하 | 버킷에서 추정한 p99 |
|---|---:|---:|---:|
| A | 1,000 | 1,000 | 99ms |
| B | 0 | 10 | 991ms |
| 서비스 전체 | 1,000 | 1,010 | 약 100ms |

A·B의 p99를 단순 평균한 545ms는 요청 10건인 B에 1,000건인 A와 같은 비중을 준다. 분포를 합치면 `1,010 × 0.99 = 999.9`번째 위치가 첫 버킷에 들어간다. Prometheus가 이 구간을 보간한 값은 `100ms × 999.9 / 1,000 = 99.99ms`다.

1초와 `+Inf`의 증가분이 같아도 마지막 버킷을 빼면 어떻게 될까? Prometheus 3.17.0에서 클래식 쿼리의 버킷 선택에 `le!="+Inf"`를 추가했더니 `NaN`이 나왔다. 이 함수는 전체 건수를 알기 위해 `+Inf`를 요구한다.

이번에는 별도 표본 1,000건 중 980건만 마지막 유한 경계인 1초 안에 끝났다. p99는 `+Inf` 버킷에 들어가지만 Prometheus 3.16.0의 `histogram_quantile(0.99, ...)`는 그 앞 경계인 **1초**를 반환했다. 1초 이내 비율을 묻는다면 1초 버킷과 전체 건수로 `980 ÷ 1,000 = 98%`를 구한다. 이 예에서 Prometheus 3은 `le="1"`을 `le="1.0"`으로 저장했다. 쿼리에는 저장된 라벨 값을 쓴다.

#### 인스턴스마다 클래식 버킷 경계가 다른 경우

Prometheus 3.16.0에 주문 API의 인스턴스 두 개가 각각 10건을 기록했다. A의 9건은 80ms, B의 1건은 150ms였고 나머지 10건은 모두 950ms였다. 같은 측정값을 두 설정으로 내보내고 각 `le`의 누적 건수를 합했다.

| 버킷 설정 | 100ms 이하 | 200ms 이하 | p50 추정 |
|---|---:|---:|---:|
| A·B 모두 두 경계 사용 | 9 | 10 | 200ms |
| A는 100ms, B는 200ms만 사용 | 9 | 1 | 약 273ms |

두 설정 모두 1초 버킷에는 20건이 있다. 둘째 행의 100ms 합계에는 A만, 200ms 합계에는 B만 들어 있다. 누적 건수가 `9 → 1`로 줄어들자 `histogram_quantile()`이 200ms 버킷을 9로 보정하고, 응답의 `infos`에서 단조성 보정을 알렸다. 이 보정값에는 A의 200ms 관측을 복원할 정보가 없다.

같은 200ms 기준의 성공 비율도 첫째 행은 `10 / 20 = 50%`, 둘째 행은 `1 / 20 = 5%`로 보였다. 클래식 버킷을 합산하려면 같은 경계를 노출하는 인스턴스끼리 집계하고, 배포 중 계측 설정을 바꿨다면 [[SLI SLO와 에러 버짓#클래식 버킷 하나가 빠지면 비율은 어떻게 달라질까?|목표 버킷을 빠뜨린 인스턴스를 찾는 식]]으로 대조한다.

### 클래식에서 네이티브 히스토그램으로 옮길 때

Prometheus 3.16.0에서는 `scrape_native_histograms`가 기본적으로 꺼져 있다. 이를 켜면 별도 `scrape_protocols`가 없는 대상에서 `PrometheusProto`를 먼저 협상한다. 쿼리를 바꾸기 전에 대상이 반환한 `Content-Type`과 실제 버킷 형식을 확인한다.

- **대상이 두 형식을 함께 보낼 수 있다.** 기존 `_bucket` 대시보드를 유지하려면 `always_scrape_classic_histograms`도 켠다. 네이티브 형식만 노출하는 대상에는 이 옵션을 켜도 클래식 버킷이 생기지 않는다.
- **대상이 클래식 버킷만 보낸다.** `convert_classic_histograms_to_nhcb`로 기존 경계를 가진 네이티브 표본을 저장할 수 있다. 측정 경계가 같아서 버킷 안에서 요청이 어떻게 분포했는지는 여전히 알 수 없다.

전환 중 그래프가 비면 **어느 단계에서 결과가 사라지는지** 확인한다. 주문 API의 A·B에서 `rate()`와 `sum by (job)`을 따로 실행한 Prometheus 3.16.0 예다.

| 조회 구간의 표본 | `rate()` | 분포 합산 |
| --- | --- | --- |
| A는 네이티브, B의 한 시계열에 실수와 네이티브가 섞임 | A만 남음 | A의 분포 |
| A는 표준 지수 버킷, B는 사용자 정의 버킷(NHCB) | 둘 다 남음 | `orders` 누락 |

첫 행은 B의 실수 표본이 조회 구간 밖으로 나가고 네이티브 표본이 두 개 이상 남으면 B도 다시 보인다. 두 번째 행에서는 A와 B의 버킷을 합칠 수 없어 집계할 때 그룹이 사라진다.

두 번째 경우에도 `histogram_count(rate(...))`로 각 인스턴스의 요청률을 따로 보거나 그 숫자를 합산할 수 있다. 서비스 전체 p99가 필요하면 두 대상의 버킷 형식을 맞춘 뒤 분포를 합산한다. 누락이 보이면 API 응답의 경고와 인스턴스별 표본 형식을 함께 확인한다.

## 심화 Q&A

### Q. Prometheus의 Pull 방식이 Push 방식보다 갖는 구조적 장점은 무엇인가?
Prometheus가 수집 대상과 주기·타임아웃을 관리하고, 각 대상의 **스크랩 성공 여부**를 `up`으로 기록한다. 앱은 수집 서버 주소를 몰라도 메트릭을 노출할 수 있다. `up=0`이면 프로세스 상태뿐 아니라 [[#카디널리티 폭증을 수집 경계에서 막는다|응답은 왔어도 표본 수 한도를 넘었는지]] 확인한다.

방화벽 때문에 직접 수집하기 어렵다면 대상과 같은 망에 에이전트를 두고 `remote_write`로 전달할 수 있다. 수집 전에 끝나는 서비스 단위의 배치 결과는 Pushgateway에 남길 수 있다. 이 시계열은 자동 만료되지 않아 삭제 시점을 따로 정한다.

### Q. Elasticsearch 로그를 시간·크기 기준 인덱스로 나누는 이유는?
시간과 크기로 인덱스를 나누면 오래된 로그를 인덱스 단위로 삭제하거나 저비용 노드로 옮길 수 있다. ILM 정책은 이런 전환을 자동화한다. 조회가 줄어든 인덱스에서 `force merge`는 각 샤드 안의 세그먼트를 줄이고, `shrink`는 인덱스를 더 적은 샤드로 다시 만든다.

### Q. Loki와 Elasticsearch의 보관·조회 비용은 무엇으로 비교하는가?
같은 기간의 로그를 보관할 때 필요한 인덱스와 데이터의 크기, 자주 쓰는 쿼리 한 번에 읽는 데이터량을 비교한다. Loki는 스트림 라벨을 색인하고 로그 본문은 압축 청크에 저장한다. Elasticsearch는 설정에 따라 로그 본문의 단어와 문서 필드까지 색인할 수 있다.

예를 들어 '지난 10분 주문 서비스의 오류'를 찾을 때는 서비스 라벨과 시간으로 범위를 좁힌 뒤 본문에서 오류 문자열을 찾는다. 서비스도 시간도 모르고 임의의 문구를 찾아야 한다면 읽을 범위가 커진다.

#### 요청 ID가 스트림 라벨에 없어도 로그를 찾을 수 있다

Loki 3.7.11의 TSDB 스키마 v13에 주문 42와 43의 로그를 넣었다. 두 로그는 `job="orders"` 스트림에 들어갔고, 서로 다른 `request_id`를 구조화 메타데이터(structured metadata)로 달았다. 주문 43의 메시지는 `order 43 charge failed`다.

이번에는 같은 두 로그에서 `request_id`를 스트림 라벨로 옮겨 비교했다. 아래 LogQL 두 줄을 각각 실행하면 어느 쪽에서 주문 43을 찾을 수 있을까?

```text
{job="orders", request_id="r43"}
{job="orders"} | request_id="r43"
```

| 요청 ID의 위치 | 스트림 수 | 첫 식 | 둘째 식 |
|---|---:|---:|---:|
| 구조화 메타데이터 | 1개 | 0건 | 1건 |
| 스트림 라벨 | 2개 | 1건 | 1건 |

첫 식은 **스트림을 고를 때** 요청 ID까지 요구한다. 메타데이터에만 있는 ID로는 스트림을 찾을 수 없다. 둘째 식은 주문 스트림을 고른 뒤 **로그마다** 요청 ID를 검사한다. 조회 결과가 1건인 세 경우 모두 주문 43의 로그가 나왔다.

로그에서 메트릭을 만들면 결과의 라벨도 확인한다. 같은 두 로그를 `count_over_time({job="orders"}[5m])`으로 세면 요청 ID가 다른 시계열 2개에 각각 1건이 나온다. `count_over_time({job="orders"} | keep job [5m])`은 `job`만 남겨 주문 서비스의 시계열 1개에 2건을 돌려준다.

### Q. 인스턴스가 재시작하면 왜 합계부터 구한 요청률이 틀릴까?
누적값을 먼저 더하면 어느 인스턴스의 카운터가 0으로 돌아갔는지 알 수 없다. Prometheus에서 **인스턴스별로** `rate()`를 계산한 뒤 더해야 각 카운터의 감소를 따로 보정할 수 있다.

두 인스턴스가 누적 요청 수를 1분마다 노출한다. B가 100건을 처리하는 사이 A가 재시작하고 새 요청 5건을 기록했다. 다음 두 수집 시점에서 서비스 전체 카운터는 줄어들었을까?

| 원시 카운터 | 1분 시점 | 2분 시점 |
|---|---:|---:|
| 인스턴스 A | 100 | 5 |
| 인스턴스 B | 500 | 600 |
| 두 원시값의 합 | 600 | 605 |

Prometheus 3.17.0에서 2분 시점에 `[2m]`으로 위 두 표본을 조회했다. A는 그대로 두고 B의 마지막 값만 600에서 550으로 바꿔 한 번 더 계산했다. 표의 단위는 초당 요청 수다.

| 원시 합의 변화 | 개별 `rate` 합계 | 합계의 `rate` |
|---|---:|---:|
| 600 → 605 | 1.75 | 약 0.083 |
| 600 → 555 | 약 0.917 | 9.25 |

- **합이 늘면** A의 재시작이 가려진다. 관측한 증가량은 A 5건과 B 100건인데, 합에서는 5건만 늘었다.
- **합이 줄면** 합계 전체가 초기화된 것으로 해석한다. A 5건과 B 50건을 합친 55건 대신 B의 이전 누적분까지 포함해 555건을 60초로 나눈다.

두 경우 모두 잡별 요청률은 `sum by (job) (rate(http_requests_total[2m]))`로 구한다. `increase()`도 개별 카운터에서 구간의 증가량을 추정한 뒤 합산한다.

#### 재시작 뒤 카운터가 더 커졌을 때

같은 인스턴스의 카운터가 60초 동안 100에서 105로 늘었다. 그사이 프로세스가 재시작해 새로 105건을 처리한 경우도 이 두 숫자만 보면 똑같다.

Prometheus 3.17.0의 로컬 수집 대상이 OpenMetrics 1.0 형식으로 두 표본을 보냈다. 시각은 실험 기준점에서 지난 초다. 두 번째 누적의 시작 시각은 직전 표본을 읽은 뒤로 잡았다.

| 표본 시각 | 요청 카운터 | 카운터 시작 시각 |
|---|---:|---:|
| 60초 | 100 | 10초 |
| 120초 | 105 | 90초 |

120초 시점에 `resets(http_requests_total[2m])`와 `irate(http_requests_total[2m])`를 조회했다. 시작 시각은 `http_requests_created`로 노출했다.

| 시작 시각 처리 | 리셋 수 | 마지막 두 표본의 초당 증가율 |
|---|---:|---|
| 기본 또는 저장만 | 0 | (105 − 100) ÷ 60 ≈ 0.083 |
| 저장하고 계산에 사용 | 1 | 105 ÷ 60 = 1.75 |

실험 기능 `st-storage`는 시작 시각을 저장한다. `use-start-timestamps`까지 켜자 새 누적을 인식했다. 이때도 `irate`의 분모는 두 표본 사이의 60초다. 재시작 직전까지 이전 프로세스가 처리한 마지막 요청 수는 알 수 없다.

프로세스 시작 시각도 함께 바꾼 이 예에서 `changes(process_start_time_seconds[2m])`는 세 설정 모두 1이었다. 카운터 값이 줄지 않았더라도 같은 대상의 재시작 여부를 교차 확인할 수 있다.

#### 실제 주문은 한 건 늘었는데 증가량이 1.5인 경우

다른 주문 카운터를 1분 간격으로 수집하고 3분 시점에 Prometheus 3.16.0으로 계산했다.

```text
수집 시각       0분  1분  2분  3분
카운터 값       10   10   10   11

increase(order_requests_total[3m])
  → 1.5 · 관측한 증가를 3분으로 환산
increase(order_requests_total[1m])
  → 결과 없음 · 구간 안에 표본 1개
```

`[3m]`은 시작 시각의 표본을 제외한다. 관측한 2분 동안 1 증가했으므로, 샘플 간격을 기준으로 3분 구간에 맞춰 추정한 값이 1.5다. 대시보드의 증가량은 소수일 수 있다. 주문 건수를 한 건씩 대사해야 한다면 업무 DB나 이벤트 원장을 함께 확인한다.

### Q. 로그와 메트릭이 모두 있는데도 원인을 찾기 어렵다면?
주문 API의 오류율이 오른 시간대에 같은 리전·경로의 로그를 좁혀 볼 수 있는지 확인한다. Grafana에서 그래프와 로그의 시간 범위를 맞춘 뒤 요청 ID나 trace ID로 한 건을 찾는다. 지연 히스토그램에서 트레이스로 이동했다면 [[관측 가능성 3요소#가장 오래 걸린 요청이 표본에 남을까?|선택된 표본과 최댓값의 차이]]도 확인한다. 연결된 표본이 없다면 [[관측 가능성 3요소#주문 조회 중 DB 연결에 300ms 이상 걸린 트레이스 찾기|경로와 지연 시간으로 트레이스를 검색]]한다.

### Q. Filebeat에서 Elasticsearch로 직접 보내도 될까?
주문 앱이 JSON으로 로그를 남기면 Filebeat가 Elasticsearch로 직접 보낼 수 있다. Filebeat에서 필드를 처리할 수도 있고, Elasticsearch의 수집 파이프라인(ingest pipeline)을 지정해 서버에서 변환할 수도 있다.

여러 앱의 형식에 따라 변환 규칙을 나누거나 외부 데이터를 조회해 필드를 더한다면 별도 Logstash 파이프라인을 검토한다. 파싱이 실패한 원문이 어디에 남는지, 변환 단계가 느릴 때 어느 큐가 차는지도 함께 정한다.

## 관련 개념
- [관측 가능성 3요소](관측%20가능성%203요소.md)
- [분산 트레이싱](../../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
- [SLI SLO와 에러 버짓](../관측성%20심화/SLI%20SLO와%20에러%20버짓.md) — 실패율 비교식에 `bool`을 넣었을 때 값이 0인 시계열도 경보를 발생시키는 이유를 짚는다.

## 참고 자료

### 파일 수집과 로그 검색

- [Filebeat 9.5.7 filestream 파일 식별](https://github.com/elastic/beats/blob/v9.5.7/docs/reference/filebeat/file-identity.md) — 기본 지문 길이와 9.5의 작은 파일 추적 및 고정 길이 설정.
- Filebeat 9.6.0 [입력 ID와 재수집](https://github.com/elastic/beats/blob/v9.6.0/docs/reference/filebeat/filebeat-input-filestream.md#L308-L314)·[상태 인계 설정과 제약](https://github.com/elastic/beats/blob/v9.6.0/docs/reference/filebeat/filebeat-input-filestream.md#L379-L430)·[레지스트리 경로와 저장 시점](https://www.elastic.co/docs/reference/beats/filebeat/configuration-general-options) — 정상 종료 후 파일을 이어 읽는 조건.
- [Filebeat 마지막 줄과 개행](https://www.elastic.co/docs/reference/beats/filebeat/newline-character-required-eof) · [Elasticsearch 수집 파이프라인 연동](https://www.elastic.co/docs/reference/beats/filebeat/configuring-ingest-node) · [Logstash grok](https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok) — Filebeat 9.6.0의 이벤트 경계, 서버 측 변환과 파싱 실패 태그.
- [Elasticsearch 문서 ID 조회](https://www.elastic.co/docs/api/elasticsearch/operation/operation-get) · [Refresh 파라미터](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/refresh-parameter) — 실시간 ID 조회와 검색 가시성, 리프레시까지 기다리는 쓰기 옵션.
- [Elasticsearch Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams) — append-only 로그·rollover.
- [Grafana Loki Overview](https://grafana.com/docs/loki/latest/get-started/overview/) — label index·chunk 저장. [구조화 메타데이터 조회](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/#querying-structured-metadata) — TSDB 스키마 v13 이상, 항목 필터와 메트릭 출력 라벨.

### 수집 대상과 시계열 누락

- [Prometheus의 작업과 인스턴스](https://prometheus.io/docs/concepts/jobs_instances/) — 수집 대상에 붙는 `job`·`instance` 라벨과 `up`의 수집 성공·실패 의미.
- [Prometheus Instrumentation](https://prometheus.io/docs/practices/instrumentation/#avoid-missing-metrics) — 알려진 계측 시계열의 기본값 초기화.
- [Prometheus naming 지침](https://prometheus.io/docs/practices/naming/#labels) — 라벨 조합별 시계열과 무제한 ID 라벨의 위험.
- [Prometheus 3.16 설정](https://prometheus.io/docs/prometheus/3.16/configuration/configuration/) — 재라벨링과 `sample_limit`의 평가 순서, `labeldrop`의 라벨 제거 조건.
- [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) — 3.16.0의 명시적 샘플 시각 처리, 네이티브 히스토그램 수집·프로토콜 협상·클래식 버킷 병행과 NHCB 변환.
- [Prometheus Pushgateway](https://prometheus.io/docs/practices/pushing/) — service-level batch와 stale series 삭제.
- [PromQL 집합 연산자](https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators) — `unless`와 라벨 일치 여부에 따른 시계열 선택.
- [Prometheus Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) — 3.16.0의 만료 표식과 기본 룩백, exporter 자체 시각의 예외.

### 경보 평가와 알림 전달

- [Prometheus v3.16.0 경보 규칙](https://github.com/prometheus/prometheus/blob/v3.16.0/docs/configuration/alerting_rules.md) — `for`, `keep_firing_for`, 경보 라벨과 주석의 템플릿, 상태를 확인하는 `ALERTS` 시계열.
- [Alertmanager v0.35.1 라우팅 설정](https://github.com/prometheus/alertmanager/blob/v0.35.1/docs/configuration.md#route) — 그룹의 첫 알림 대기와 대기가 끝나기 전에 해소된 경보의 처리.
- [Alertmanager 억제 설정](https://prometheus.io/docs/alerting/latest/configuration/#inhibit_rule) — `equal` 비교에서 누락과 빈 라벨을 동일하게 처리하는 규칙.
- [Grafana Stale alert instances](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/stale-alert-instances/) — 13.3의 일부 시계열 누락과 `MissingSeries` 해소 기준.
- [Grafana No Data and Error states](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/) — 13.3의 경보 규칙 전체 누락과 데이터 소스 오류 처리.

### 카운터와 히스토그램 계산

- [Prometheus v3.16.0 쿼리 함수](https://github.com/prometheus/prometheus/blob/v3.16.0/docs/querying/functions.md), [집계 연산](https://github.com/prometheus/prometheus/blob/v3.16.0/docs/querying/operators.md) — `rate`·`increase`의 리셋 보정과 구간 추정, 혼합 표본, `absent_over_time`과 히스토그램 집계.
- [Prometheus 3.16.0 수집 소스](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go#L1918-L1998) — 같은 시각과 라벨 집합으로 충돌하는 표본 처리.
- [Prometheus 3.16의 `histogram_quantile`](https://prometheus.io/docs/prometheus/3.16/querying/functions/#histogram_quantile) · [Prometheus 3의 `le` 라벨 변경](https://prometheus.io/docs/prometheus/3.16/migration/#le-and-quantile-label-values) — 버킷 보간과 단조성 보정, 수집 시 경계 표기 정규화.
- [Prometheus 3.17.0 쿼리 함수](https://github.com/prometheus/prometheus/blob/v3.17.0/docs/querying/functions.md) — 클래식 히스토그램의 마지막 버킷과 `NaN` 반환 조건, `rate()`를 집계 전에 적용하는 이유.
- [Prometheus Native Histograms](https://prometheus.io/docs/specs/native_histograms/) — 표준 지수 버킷과 NHCB의 집계 호환성.
- [Prometheus 3.17.0 실험 기능](https://github.com/prometheus/prometheus/blob/v3.17.0/docs/feature_flags.md) · [PromQL 함수 구현](https://github.com/prometheus/prometheus/blob/v3.17.0/promql/functions.go) · [프로세스 지표](https://prometheus.io/docs/instrumenting/writing_clientlibs/) — 카운터 시작 시각의 저장과 리셋 인식, `irate` 계산과 프로세스 시작 시각의 의미.
