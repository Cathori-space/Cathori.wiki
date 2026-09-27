## 1. 왜 Prometheus가 필요할까?

Actuator의 `/actuator/metrics`를 사용하면 Cathori의 요청 횟수나 응답시간을 직접 확인할 수 있다. 소규모 서비스에서 특정 지표가 기록되는지 점검할 때는 이것만으로도 유용하다.

하지만 오전 10시 알림 발송 이후 앱이 느려졌다면, 지금 보이는 누적값만으로는 **당시 몇 분 동안 요청이 얼마나 몰렸고 응답시간이 어떻게 변했는지** 알기 어렵다. 미리 값을 기록해 두지 않았다면 문제가 지나간 뒤에는 그 시간대의 상태를 다시 살펴볼 수도 없다. Actuator의 `metrics` 엔드포인트는 이런 진단용 조회 수단이지, 과거 지표를 저장하는 곳은 아니다.

Prometheus는 애플리케이션의 지표를 주기적으로 수집하고 **수집 시각과 함께 저장**한다. 덕분에 알림 발송 전후의 요청량과 응답시간을 나중에 비교할 수 있다. Cathori에서 Prometheus를 도입한 이유도 그 변화가 언제, 얼마나 발생했는지 확인하기 위해서다.

---

## 2. Prometheus는 무엇을 할까?

Prometheus는 애플리케이션의 지표를 **주기적으로 가져와 저장하는 서버**다. Cathori 백엔드가 지표를 Prometheus에 보내는 방식이 아니라, Prometheus가 정해진 간격마다 백엔드의 `/actuator/prometheus`에 접속해 지표를 가져온다. 이 방식을 *스크레이핑(scraping)*이라고 한다.

앞 페이지의 `/actuator/metrics`는 사람이 특정 지표를 진단할 때 조회하는 엔드포인트였다. `/actuator/prometheus`는 Prometheus가 수집할 수 있는 형식으로 지표를 제공한다. Spring Boot와 Micrometer가 지표를 계측하고, Prometheus가 이를 수집해 시각별 값으로 저장하는 구조다.

Cathori에서는 Prometheus가 **15초마다** 백엔드의 지표를 수집하도록 설정했다. 따라서 알림 발송 이후 요청량이 급증했다면, 나중에 그 시간대의 수집값을 조회해 변화를 살펴볼 수 있다.

`[이미지 - Cathori 백엔드의 /actuator/prometheus에서 Prometheus가 15초마다 지표를 가져와 저장하는 흐름]`

---

## 3. 지표는 어디에서 어떻게 수집할까?

Prometheus가 지표를 수집하려면 **어느 주소에, 얼마나 자주 접속할지** 정해야 한다. Cathori 백엔드는 관리 포트 `9091`의 `/actuator/prometheus`에서 지표를 제공하고, Prometheus는 그 주소를 수집 대상으로 등록한다. 이 엔드포인트를 사용하려면 Spring Boot에 Prometheus용 Micrometer Registry가 있어야 하고, Actuator 설정에서 `prometheus` 엔드포인트를 노출해야 한다.

Cathori의 Docker 네트워크를 기준으로 한 수집 설정은 다음과 같은 형태다.

```yaml
#prometeus/prometeus.prod.yml

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: cathori-backend
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["backend:9091"]
```

- **`scrape_interval`**: 지표를 가져오는 간격. 여기서는 15초마다 수집한다.
- **`job_name`**: 수집 대상을 구분할 이름
- **`metrics_path`**: 지표가 제공되는 경로
- **`targets`**: Prometheus가 접속할 대상. `backend`는 Docker 네트워크에서 사용하는 백엔드 서비스 이름이다.

즉 Prometheus는 `backend:9091/actuator/prometheus`에 15초마다 접속하고, 가져온 지표를 **수집 시각과 함께** 저장한다. Cathori에서는 저장 기간을 15일로 설정하고 Docker 볼륨에 데이터를 보관했다. 수집 주소와 주기는 설정 파일에서, 저장 기간은 Prometheus 실행 옵션에서 지정한다.

---

## 4. 수집된 지표를 어떻게 확인할까?

Prometheus를 실행한 뒤에는 먼저 **백엔드에서 지표를 정상적으로 가져오는지** 확인한다. Cathori 운영 환경에서는 Prometheus 화면을 외부에 공개하지 않았으므로, SSH 포워딩으로 접속한 뒤 로컬 브라우저에서 `http://localhost:9090`을 연다.

화면의 **Targets**에서 `cathori-backend` 수집 대상이 `UP`인지 확인한다. `UP`은 Prometheus가 해당 대상의 지표 수집에 성공했다는 뜻이다. 앱의 모든 기능이 정상이라는 뜻까지 포함하지는 않는다.

그다음 쿼리 화면에서 지표 이름을 입력해 저장된 값을 조회할 수 있다. 예를 들어 다음 쿼리는 수집 대상의 상태를 숫자로 보여준다.

```
up{job="cathori-backend"}
```

결과가 `1`이면 수집 성공, `0`이면 수집 실패다. API 요청 지표인 `http_server_requests_seconds_count`를 입력하면 경로와 응답 상태 등의 라벨로 구분된 누적 요청 횟수도 볼 수 있다. 이 누적값을 **특정 시간 동안의 요청량**으로 바꾸어 읽는 방법은 다음 절에서 살펴본다.

---

## 5. 시간에 따른 요청량과 응답시간을 어떻게 계산할까?

Cathori에서 사용하는 `http_server_requests_seconds_count`는 **요청 횟수의 누적값**이다. 이 값이 1,000이라고 해서 지금 초당 1,000건이 들어온다는 뜻은 아니다. Prometheus에 저장된 여러 시점의 누적값을 비교해야 요청 속도를 알 수 있다.

다음 쿼리는 **최근 1분간의 초당 평균 요청 수(RPS)**를 API 경로별로 계산한다.

```
sum by (uri) (
  rate(http_server_requests_seconds_count{job="cathori-backend"}[1m])
)
```

`rate()`가 각 지표의 누적값이 초당 얼마나 증가했는지 계산하고, `sum by (uri)`가 응답 상태 등으로 나뉜 값을 같은 API 경로끼리 합친다. 그래프에서 알림 발송 전후의 경로별 요청량을 비교할 수 있다.

[이미지 - 시간이 흐르며 증가하는 누적 요청 횟수와, 그 값으로 계산한 초당 요청 수를 나란히 비교한 그래프]

**평균 응답시간**도 같은 방식으로 계산한다. `_sum`은 누적 처리 시간, `_count`는 누적 요청 횟수이므로, 같은 1분 구간에서 증가한 처리 시간을 증가한 요청 횟수로 나눈다.

```
1000 *
(
  sum by (uri) (
    rate(http_server_requests_seconds_sum{job="cathori-backend"}[1m])
  )
  /
  sum by (uri) (
    rate(http_server_requests_seconds_count{job="cathori-backend"}[1m])
  )
)
```

결과에 `1000`을 곱한 것은 초 단위를 **밀리초(ms)**로 바꾸기 위해서다. 다만 `[1m]` 결과는 1분 구간의 평균이다. Cathori처럼 15초마다 지표를 수집하는 설정으로는 **5초 동안의 정확한 최대 요청 속도**까지 복원할 수는 없다.

---

## 6. Prometheus만 사용할 때의 한계는 무엇일까?

Prometheus 화면에서도 쿼리 결과를 표나 그래프로 볼 수 있다. Cathori에서 “공지 상세 API의 최근 요청량이 얼마인가?”처럼 **지표 하나를 직접 조사할 때**는 이 화면으로 충분하다.

하지만 운영 중에는 API 요청량뿐 아니라 응답시간, 오류율, JVM 메모리, DB 커넥션 상태를 **한 화면에서 함께 확인**하고 싶다. Prometheus 화면에서 매번 쿼리를 입력해 각각 살펴보는 방식은 지표가 늘어날수록 번거롭다. 여러 지표를 대시보드로 배치하고 시간 범위를 바꿔 가며 보기 위해 Grafana를 연결한다.

수집 간격과 저장 기간에도 한계가 있다. Cathori 설정에서는 15초마다 수집하고 15일 동안 보관하므로, 그보다 짧은 순간의 정확한 변화나 보관 기간이 지난 기록은 확인할 수 없다. **Prometheus는 지표를 수집·저장하고 조회하는 역할**, Grafana는 저장된 지표를 운영자가 보기 쉬운 화면으로 구성하는 역할을 맡는다.

---

## 7. 참고자료

- [Spring Boot — Prometheus 엔드포인트](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Prometheus — 개요와 수집 구조](https://prometheus.io/docs/introduction/overview/)
- [Prometheus — 수집 대상과 주기 설정](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Prometheus — 시계열 데이터 구조](https://prometheus.io/docs/concepts/data_model/)
- [Prometheus — 지표 조회와 라벨 선택](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus — `rate()` 등 쿼리 함수](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Prometheus — 저장 방식과 보관 기간](https://prometheus.io/docs/prometheus/latest/storage/)