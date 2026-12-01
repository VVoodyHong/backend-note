---
category: "인프라와 운영/모니터링과 로깅"
tags: ["operations", "elk", "elasticsearch", "prometheus", "grafana", "logging"]
updated: 2026-12-01
---

# ELK와 Prometheus Grafana

## 핵심 정의
장애 당시 어떤 이벤트가 발생했는지 찾을 때는 로그를, 시간대별 오류율이나 지연이 어떻게 변했는지 볼 때는 메트릭(metrics)을 사용한다. ELK 스택은 Logstash로 로그를 가공하고 Elasticsearch에 저장해 Kibana에서 검색·시각화하는 구성이다. Elastic Stack은 여기에 Beats·Elastic Agent 같은 수집 구성 요소까지 포함한다. Prometheus는 메트릭을 시계열로 수집·저장하고 Grafana는 그 값을 대시보드로 보여준다.

ELK는 로그 전문 검색(full-text search)에 쓰고, Prometheus는 수집한 숫자 시계열을 바탕으로 임계치 알림(alerting)을 설정할 때 쓴다. Grafana가 Prometheus와 Elasticsearch를 각각 조회하면 같은 시간대의 지표와 로그를 함께 볼 수 있다.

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

**Filebeat**가 파일에서 읽은 이벤트를 전송한다. **Logstash**를 두었다면 입력을 파싱하고 필드를 변환해 Elasticsearch로 보낸다. **Elasticsearch**는 검색할 문서를 인덱싱하고, **Kibana**는 저장된 문서를 조회한다. 파일에 한 줄이 있다는 사실만으로 마지막 단계의 검색 결과를 알 수는 없다.

### 작은 로그 파일이 Filebeat 출력까지 도달했을까?

Filebeat 9.5.7에서 `filestream` 입력과 콘솔 출력을 연결했다. 개행을 포함해 80바이트인 주문 로그 한 줄과 1,100바이트인 별도 파일을 같은 디렉터리에 두었다. 두 설정에서 모두 큰 파일은 수집됐다. 작은 파일은 지문(fingerprint)을 계산하는 방식에 따라 결과가 달랐다.

| 작은 파일의 상태 | 기본 설정 | 고정 길이 지문만 사용 |
|---|---|---|
| 80바이트 한 줄로 유지 | 첫 줄 수집 | 첫 줄 대기 |
| 새 줄을 추가해 1,024바이트 초과 | 추가한 줄만 새로 수집 | 처음 줄과 추가한 줄을 함께 수집 |

기본값은 작은 파일도 추적하는 *growing fingerprint*다. `file_identity.fingerprint.growing: false`로 고정하고 기본 지문 구간(처음 1,024바이트)을 사용하면 그 구간을 확보하기 전까지 기다린다. 작은 파일이 검색에 나타나지 않을 때는 Filebeat의 버전·설정과 출력 이벤트부터 확인한다. 이미 출력됐다면 이후의 파싱·인덱싱을 확인한다.

### Prometheus + Grafana 데이터 흐름

```mermaid
flowchart TD
    accTitle: Prometheus 지표의 조회와 경보 전달
    accDescr: Prometheus가 앱의 메트릭을 수집하고 규칙을 평가한다. Grafana는 지표를 조회하고 Alertmanager는 발화한 경보의 알림을 전송한다.
    App["앱이 노출한 메트릭"] -->|스크랩 응답| P["Prometheus<br/>저장·규칙 평가"]
    P -->|조회 결과| G["Grafana"]
    P -->|발화한 경보| A["Alertmanager<br/>알림 전송"]
```

화살표는 메트릭·조회 결과·발화한 경보가 이동하는 방향이다. Prometheus가 앱에 스크랩(scrape) 요청을 보내고 Grafana가 Prometheus에 PromQL 조회를 보낸다. Spring Boot의 경우 Micrometer가 노출하는 `/actuator/prometheus`를 스크랩할 수 있다. 서비스 수준의 단명 배치 결과에는 Pushgateway를 쓸 수 있다. Pushgateway에 남은 시계열은 자동 만료되지 않으므로 삭제 수명주기를 관리한다.

```yaml
# prometheus.yml 스크랩 설정 예시
scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['app-host:8080']
```

Grafana는 Prometheus를 데이터 소스로 등록하고 PromQL(Prometheus Query Language)로 쿼리해 그래프를 그린다. 동일한 Grafana 인스턴스에 Elasticsearch, Loki, Tempo 등을 데이터 소스로 함께 등록하면 메트릭·로그·트레이스를 한 화면에서 볼 수 있다.

### 두 스택 비교

| 궁금한 점 | 로그와 메트릭의 차이 |
|---|---|
| 무엇을 남기나? | ELK는 텍스트·반정형 로그, Prometheus는 시계열 수치다. Grafana는 조회 결과를 보여 준다. |
| 누가 데이터를 가져오나? | 로그는 보통 수집기가 전송한다. Prometheus는 대상의 메트릭을 주기적으로 읽는다. |
| 어떻게 저장하나? | Elasticsearch는 문서의 필드를 색인한다. Prometheus는 시계열 표본을 압축된 청크에 담는다. |
| 무엇을 조사하나? | 한 요청에서 나온 원문은 로그에서, 집단의 오류율·추세와 경보는 메트릭에서 찾는다. |

로그를 대량 보관하고 여러 필드를 색인하면 저장·집계 비용이 커진다. 메트릭에 요청마다 다른 값의 라벨을 붙이면 시계열 수가 급증한다. 로그 도구의 다른 예로 OpenSearch와 Grafana Loki가 있고, 메트릭 저장·조회에는 VictoriaMetrics나 Datadog 등도 쓰인다.

설정의 15s는 예시이며 Spring Boot는 prometheus registry 의존성과 actuator endpoint 노출 설정이 필요하다. Elasticsearch force merge는 인덱스 안의 segment 수를 줄이며 shard 수를 줄이는 shrink와 다르다. Loki의 비용·검색 성능 우위는 데이터량·라벨 선택·쿼리 패턴에 따라 달라진다.

## 실무 관점
- 로그 전량을 Elasticsearch에 넣으면 저장 비용과 인덱싱 부하가 빠르게 커진다. 보존 기간(retention) 정책을 인덱스 라이프사이클 관리(ILM, Index Lifecycle Management)로 자동화해 오래된 인덱스를 warm/cold/삭제 단계로 이동시키는 것이 표준적인 운영 방식이다.
- Logstash의 grok 필터는 정규식 기반이라 파싱 실패(_grokparsefailure) 태그가 누적되기 쉽다. 가능하면 애플리케이션에서 JSON 등 구조화 로그를 직접 출력해 Logstash/Filebeat의 파싱 부담을 줄이는 편이 안정적이다.
- Elasticsearch/Logstash 조합은 리소스 사용량(특히 JVM 힙)이 크므로, 로그 볼륨이 매우 크거나 비용에 민감한 환경에서는 Logstash 대신 Fluent Bit, Elasticsearch 대신 OpenSearch나 Grafana Loki(라벨 기반 색인이라 저장 비용이 낮음)로 대체하는 경우가 늘고 있다.
- Prometheus는 기본적으로 단일 노드 로컬 저장이라 장기 보관과 고가용성(HA)에 한계가 있다. 장기 보관이 필요하면 Thanos, Mimir, VictoriaMetrics 같은 원격 저장소(remote storage)를 연동한다.
- 규칙 평가는 Grafana Alerting 또는 Prometheus가 수행하고 Alertmanager는 알림 중복 제거·그룹화·라우팅을 담당한다. 두 경로를 함께 운영하면, 알림 규칙과 라우팅(silencing, grouping, inhibition)을 이원화하면 관리 포인트가 늘어나므로 팀 내에서 하나로 통일하는 것이 유지보수에 유리하다.
- **수집기와 검색 노드의 장애 단서** — Prometheus 메모리가 고갈되면 라벨 카디널리티를 확인한다. Elasticsearch에서 `yellow`는 replica, `red`는 primary 샤드 미할당을 뜻한다. 용량, 노드 장애, 할당 정책을 대조한다.

### 카디널리티 폭증을 수집 경계에서 막는다

라벨 카디널리티(label cardinality)는 개별 라벨 값의 개수만이 아니라 전체 라벨 조합이 만드는 시계열 수로 평가한다. 사용자·요청·주문 ID나 원본 URL을 메트릭 라벨에 넣지 않고 `/orders/{id}` 같은 제한된 경로 템플릿을 사용한다. 상세 식별자는 로그·트레이스로 연결한다. 수집 뒤 PromQL로 합쳐도 이미 만든 시계열의 저장 비용을 없애지는 못한다.

Prometheus 3.5.0 설정 계약에서 `metric_relabel_configs`는 저장 직전 샘플을 제외할 수 있으며 자동 생성되는 `up`에는 적용하지 않는다. `sample_limit`은 relabel 이후 한 scrape의 샘플 수 제한이고 초과분만 버리는 대신 **해당 scrape 전체를 실패**로 처리한다. 따라서 급증 방어와 동시에 수집 누락을 감시해야 한다. 이 제한은 애플리케이션 내부에서 이미 생성한 계측 객체의 메모리를 회수해 주지도 않는다.

높은 카디널리티 라벨만 `labeldrop`하면 해결된다고 가정하지 않는다. 서로 다른 시계열이 같은 라벨 집합으로 충돌할 수 있으며 이 처리는 합산 연산이 아니다. 원천 계측에서 집계 단위를 고치거나 불필요한 메트릭 전체를 제외하고, 라벨 제거 후에도 시계열 식별이 유일한지 확인한다. Prometheus 3.5.0의 단순 gauge 시험에서는 식별 라벨 제거 뒤 값 하나만 남아도 `up=1`이었다. 수집 성공 지표만으로 모든 샘플의 보존이나 올바른 집계를 보증하지 않는다.

### 수집 실패와 시계열 누락의 경보를 분리한다

Prometheus 3.16.0에서 `up{job="api"} == 0`은 수집 실패를 잡는다. 파일 기반 서비스 디스커버리에서 정상 대상이 제거되면 `up`은 `0`을 거치지 않고 현재 쿼리에서 사라질 수 있다. 수집이 성공해 `up=1`이어도 이전에 있던 업무 메트릭만 누락될 수 있다. 대상과 업무 메트릭의 존재 여부를 각각 확인한다.

일반 샘플은 누락이나 수집 실패로 만료 표식(staleness marker)이 기록되면 즉시 벡터에서 빠진다. 구간 함수는 조회 범위에 남아 있는 이전 샘플을 계속 사용할 수 있다. exporter가 직접 찍은 시각을 `honor_timestamps`로 보존하면, 기본 `track_timestamps_staleness: false`에서는 마지막 값이 룩백(lookback) 범위 안에 있는 동안 즉시 벡터에 남을 수 있다. 기본 룩백은 5분이다. 시각을 보존하면서 누락을 즉시 반영해야 하면 대상 수집 설정에서 `track_timestamps_staleness: true`를 검토한다.

주문 API의 복제본 A·B가 모두 `job="api"` 라벨로 요청 카운터를 노출한다. 한 인스턴스의 샘플만 사라졌을 때 이 쿼리가 경보 조건을 만족할까?

```promql
absent_over_time(http_requests_total{job="api"}[10m])
```

| 최근 10분 동안 남은 샘플 | 쿼리 결과 |
|---|---|
| A의 샘플이 남아 있고 B의 샘플만 없음 | 빈 결과. A가 있으므로 B 누락을 따로 알리지 않음 |
| 마지막 10분 동안 A·B 모두 일치하는 샘플이 없음 | 값 1인 시계열 반환 |

복제본 하나의 누락을 찾으려면 기대하는 대상 목록과 실제 대상을 대조한다. 트래픽이 있어야 처음 생기는 계열은 초기화된 카운터나 별도 상태 지표로 무트래픽과 계측 누락을 구별한다.

Grafana 13.3.2의 Grafana 관리형 경보에서 일부 라벨 조합만 사라지면 기본적으로 첫 누락 평가에 직전 상태를 유지하고, 두 번째 연속 누락에서 해당 인스턴스를 `Normal (MissingSeries)`로 종료한다. `MissingSeries`의 해소는 측정값 회복과 구분한다. 모든 시계열이 사라진 경우에는 규칙의 `No Data` 설정이, 쿼리 자체가 실패한 경우에는 `Error` 설정이 적용된다. 개별 대상의 누락을 경보 조건으로 삼으려면 기대하는 라벨 집합을 별도로 정의한다.

### 히스토그램은 버킷을 합산한 뒤 백분위수를 계산한다

서비스 전체의 p99가 필요하면 인스턴스별 p99를 평균 내는 대신 요청 지연 분포를 먼저 합산한다. 클래식 히스토그램(classic histogram)은 `le`가 버킷 상한을 나타내므로 합산할 때 남겨야 한다. 네이티브 히스토그램(native histogram)은 샘플 자체에 버킷이 들어 있어 집계에 `le`가 필요 없다.

```promql
histogram_quantile(0.99, sum by (job, le) (rate(http_request_duration_seconds_bucket[5m])))
histogram_quantile(0.99, sum by (job) (rate(http_request_duration_seconds[5m])))
```

같은 주문 API의 인스턴스 A·B가 5분 동안 매분 같은 분포를 기록했다고 하자. `le` 열의 수는 그 상한 **이하**에 들어온 누적 요청 수의 분당 증가분이다. 두 인스턴스에서 1초를 넘은 요청은 없다.

| 인스턴스 | 0.1초 이하 | 1초 이하 | 버킷에서 추정한 p99 |
|---|---:|---:|---:|
| A | 1,000 | 1,000 | 99ms |
| B | 0 | 10 | 991ms |
| 서비스 전체 | 1,000 | 1,010 | 약 100ms |

A·B의 p99를 단순 평균하면 545ms다. 그 계산은 요청 10건인 B에 1,000건인 A와 같은 비중을 준다. 실제 합산 쿼리에서는 전체 요청의 99%가 이미 첫 버킷 안에 들어간다. 표의 p99는 Prometheus가 버킷 경계 사이를 보간한 값이다.

### 클래식에서 네이티브 히스토그램으로 옮길 때

Prometheus 3.16.0에서는 `scrape_native_histograms`가 기본적으로 꺼져 있다. 이를 켜면 별도 `scrape_protocols`가 없는 대상에서 `PrometheusProto`를 먼저 협상한다. 쿼리를 바꾸기 전에 대상이 반환한 `Content-Type`과 실제 버킷 형식을 확인한다.

- **대상이 두 형식을 함께 보낼 수 있다.** 기존 `_bucket` 대시보드를 유지하려면 `always_scrape_classic_histograms`도 켠다. 네이티브 형식만 노출하는 대상에는 이 옵션을 켜도 클래식 버킷이 생기지 않는다.
- **대상이 클래식 버킷만 보낸다.** `convert_classic_histograms_to_nhcb`로 기존 경계를 가진 네이티브 표본을 저장할 수 있다. 측정 경계가 같아서 버킷 안에서 요청이 어떻게 분포했는지는 여전히 알 수 없다.

전환 직후 쿼리 결과에서 인스턴스가 사라졌다면 경고를 본다. 한 조회 구간에서 같은 시계열에 실수(float)와 네이티브 히스토그램 표본이 섞이면 `rate()`가 그 시계열을 제외한다. 사용자 정의 버킷(NHCB)과 표준 지수 버킷을 같은 `sum` 그룹에서 합칠 때도 그룹이 제외될 수 있다.

## 심화 Q&A

### Q. Prometheus의 Pull 방식이 Push 방식보다 갖는 구조적 장점은 무엇인가?
Pull 방식은 Prometheus 서버가 스크랩 대상 목록(서비스 디스커버리 포함)을 직접 관리하므로 대상이 살아있는지 여부(up 메트릭)를 자연스럽게 판단할 수 있고, 수집 주기·타임아웃을 중앙에서 통제할 수 있다. 또한 애플리케이션은 메트릭을 엔드포인트에 노출만 하면 되므로 수집 서버 주소를 알 필요가 없어 결합도가 낮다. 방화벽 문제에는 네트워크 배치·에이전트 remote write 등을 검토한다. Pushgateway는 일반적인 모든 대상의 Push 대체 수단이 아니다.

### Q. Elasticsearch 로그를 시간·크기 기준 인덱스로 나누는 이유는?
로그처럼 시간이 지나면 조회 빈도가 급격히 낮아지는 데이터는 오래된 인덱스를 통째로 삭제하거나 저비용 노드로 옮기는 것이 개별 문서를 삭제하는 것보다 훨씬 효율적이다. 또한 인덱스 단위로 샤드 수를 조정할 수 있어 최근 데이터에는 샤드를 더 배분하고 과거 데이터는 병합(force merge)해 세그먼트 수를 줄이는 식의 최적화가 가능하다. ILM 정책이 바로 이 흐름을 자동화한다.

### Q. Grafana Loki가 Elasticsearch 대비 저장 비용이 낮은 이유는 무엇이며, 어떤 트레이드오프가 있는가?
Loki는 로그 원문 전체를 역색인하지 않고 레이블(label)만 색인한 뒤 로그 본문은 압축된 청크(chunk)로 저장한다. 그래서 색인 크기가 Elasticsearch보다 훨씬 작고 저장 비용이 낮다. 대신 레이블에 없는 임의 텍스트로 전문 검색을 하면 관련된 청크를 순차적으로 스캔(grep과 유사)해야 해서 Elasticsearch만큼 유연한 자유 텍스트 검색 성능은 나오지 않는다. 즉 "저장은 싸게, 검색은 레이블 기반으로 좁혀서"라는 설계 철학의 차이다.

### Q. Prometheus에서 counter 타입 메트릭이 재시작 후 0으로 리셋되면 대시보드에 어떤 왜곡이 생기고, 어떻게 대응하는가?
두 인스턴스가 누적 요청 수를 1분마다 노출한다. B가 100건을 처리하는 사이 A가 재시작하고 새 요청 5건을 기록했다. 다음 두 수집 시점에서 서비스 전체 카운터는 줄어들었을까?

| 원시 카운터 | 1분 시점 | 2분 시점 |
|---|---:|---:|
| 인스턴스 A | 100 | 5 |
| 인스턴스 B | 500 | 600 |
| 두 원시값의 합 | 600 | 605 |

합은 5만 늘어 A의 재시작이 보이지 않는다. Prometheus 3.16.0에서 이 간격을 포함하는 2분 범위로 두 쿼리를 비교했다.

- **인스턴스별 `rate()` 후 합산**하면 A의 감소를 리셋으로 해석할 수 있다. 관측한 증가 5와 100을 반영해 초당 **1.75건**이다.
- **원시값의 합을 미리 기록한 뒤 `rate()`**를 적용하면 600 → 605만 보인다. 초당 **약 0.083건**이다.

요청률은 `sum by (job) (rate(http_requests_total[2m]))`처럼 각 카운터의 리셋을 볼 수 있는 단계에서 계산한다. 구간 증가량은 `increase()`로 구한다. 두 함수는 수집 사이에 일어난 요청을 개별적으로 복원할 수 없으며, 조회 구간의 경계에 맞춰 값을 추정한다.

### Q. 로그(ELK)와 메트릭(Prometheus)을 동시에 갖췄는데도 장애 원인 파악이 느리다면 무엇을 점검해야 하는가?
가장 흔한 원인은 두 시스템 간 상관관계 식별자(trace ID, 요청 ID)가 공유되지 않아 "메트릭에서 이상 구간을 확인 → 그 시간대 로그를 텍스트로 다시 검색"하는 수작업이 필요하기 때문이다. Grafana에서 메트릭 그래프의 특정 지점을 클릭하면 해당 시간대의 관련 로그로 바로 이동하는 explore 연동, 또는 애플리케이션 로그에 trace ID를 남기고 Grafana Tempo/Jaeger와 연계하는 구조를 갖추면 조사 시간이 크게 줄어든다.

### Q. Logstash 대신 Filebeat만으로 파이프라인을 구성할 수 있는가? 어떤 경우에 Logstash가 필요한가?
Filebeat도 자체 필터(ingest node processor 연계 등)로 간단한 파싱은 가능하지만, 복잡한 grok 파싱, 다중 소스 조건 분기, 외부 조회(lookup) 등 무거운 변환 로직이 필요하면 Logstash의 필터 파이프라인이 유리하다. 단순히 로그를 있는 그대로(혹은 애플리케이션이 이미 JSON으로 구조화해 출력) 전달만 하면 되는 경우에는 Filebeat가 Elasticsearch ingest pipeline과 직접 연동해 Logstash 없이 구성하는 것도 충분히 가능하며, 이는 인프라 구성 요소를 줄여 운영 부담을 낮추는 선택이 된다.

## 관련 개념
- [관측 가능성 3요소](관측%20가능성%203요소.md)
- [분산 트레이싱](../../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
- [SLI SLO와 에러 버짓](../관측성%20심화/SLI%20SLO와%20에러%20버짓.md)

## 참고 자료

- [Prometheus v3.5.0 Query functions](https://github.com/prometheus/prometheus/blob/v3.5.0/docs/querying/functions.md) — `rate`·`increase`의 리셋 보정과 집계 순서, `absent_over_time`의 부재 조건, `histogram_quantile`의 클래식·네이티브 집계와 혼합 샘플 처리.
- [Prometheus Jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/) — 대상별 `up`의 수집 성공·실패 의미.
- [Grafana Stale alert instances](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/stale-alert-instances/) — 13.3의 일부 시계열 누락과 `MissingSeries` 해소 기준.
- [Grafana No Data and Error states](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/) — 13.3의 경보 규칙 전체 누락과 데이터 소스 오류 처리.
- [Prometheus Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) — 3.16.0의 만료 표식과 기본 룩백, exporter 자체 시각의 예외.
- [Prometheus Instrumentation](https://prometheus.io/docs/practices/instrumentation/#avoid-missing-metrics) — 알려진 계측 시계열의 기본값 초기화.
- [Prometheus Pushgateway](https://prometheus.io/docs/practices/pushing/) — service-level batch와 stale series 삭제.
- [Filebeat 9.5.7 filestream 파일 식별](https://github.com/elastic/beats/blob/v9.5.7/docs/reference/filebeat/file-identity.md) — 기본 지문 길이와 9.5의 작은 파일 추적 및 고정 길이 설정.
- [Elasticsearch Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams) — append-only 로그·rollover.
- [Grafana Loki Overview](https://grafana.com/docs/loki/latest/get-started/overview/) — label index·chunk 저장.
- [Prometheus naming 지침](https://prometheus.io/docs/practices/naming/#labels) — 라벨 조합별 시계열과 무제한 ID 라벨의 위험.
- [Prometheus v3.5.0 고정 configuration 문서](https://raw.githubusercontent.com/prometheus/prometheus/v3.5.0/docs/configuration/configuration.md) — Prometheus 3.5.0에서 수집 표본을 재분류하는 `metric_relabel_configs`, 개수를 제한하는 `sample_limit`, 라벨을 제거하는 `labeldrop`의 적용 조건.
- [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) — 3.16.0의 명시적 샘플 시각 처리, 네이티브 히스토그램 수집·프로토콜 협상·클래식 버킷 병행과 NHCB 변환.
- [Prometheus Native Histograms](https://prometheus.io/docs/specs/native_histograms/) — 표준 지수 버킷과 NHCB의 집계 호환성.
- [Prometheus v3.5.0 공식 배포](https://github.com/prometheus/prometheus/releases/tag/v3.5.0) — Prometheus 3.5.0 배포본; 수집 동작의 적용 버전.
- [v3.5.0 scrape 소스](https://raw.githubusercontent.com/prometheus/prometheus/v3.5.0/scrape/scrape.go) — Prometheus 3.5.0의 중복 timestamp 샘플 오류 처리; labeldrop을 합산으로 해석하지 않는 근거.
