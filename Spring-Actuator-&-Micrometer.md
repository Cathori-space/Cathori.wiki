## 1. 왜 애플리케이션 지표를 확인해야 할까?

서비스를 처음 운영할 때는 서버 로그만으로도 많은 문제를 확인할 수 있다. Cathori처럼 소규모 팀이 운영하는 서비스라면, 요청이 실패했을 때 로그에서 예외와 발생 지점을 찾는 방식이 우선 실용적이다.

하지만 로그를 읽는 것만으로는 서비스의 **전체 상태**를 파악하기 어렵다. 예를 들어 오전 10시에 공지 알림을 발송한 뒤 사용자가 몰렸다면, 오류가 없었다는 사실만으로 충분할까? 요청이 얼마나 들어왔는지, 응답시간이 길어졌는지, DB 커넥션이 부족해지지는 않았는지도 확인하고 싶다.

이런 상태를 숫자로 요약한 것이 *지표(metric)*다. 로그는 개별 상황의 원인을 찾는 데, 지표는 요청 횟수·처리 시간·자원 사용량 등을 파악하는 데 도움을 준다. Cathori에서는 API 요청량과 응답시간, JVM과 DB 커넥션 상태를 확인하기 위해 지표를 도입했다.

---

## 2. Micrometer와 Spring Actuator는 각각 무엇을 할까?

**Micrometer**는 요청 횟수나 처리 시간처럼 애플리케이션의 동작을 지표로 계측하는 도구다. 계측된 값은 `MeterRegistry`에서 관리한다.

**Spring Actuator**는 운영 중인 Spring Boot 애플리케이션의 상태를 확인할 수 있게 해준다. Spring Boot는 Actuator를 통해 Micrometer 연동과 여러 기본 지표의 계측을 자동으로 설정하고, `/actuator/metrics` 엔드포인트로 지표를 조회할 수 있게 한다.

따라서 Prometheus를 연결하지 않아도 애플리케이션 안에서 지표를 기록하고, Actuator로 집계값을 확인할 수 있다.

---

## 3. 지표는 어떻게 만들어지고 집계될까?

Cathori의 공지 상세 API에 요청이 들어왔다고 가정해 보자. 요청 처리가 끝나면 Spring Boot는 `http.server.requests` 지표에 처리 횟수와 걸린 시간을 기록한다. 이때 `uri`(API 경로 패턴), `method`(HTTP 메서드), `status`(응답 상태) 같은 태그로 요청을 구분할 수 있다. 예를 들어 서로 다른 공지의 상세 조회도 같은 `/notices/{id}` 경로 패턴에 해당하면 함께 집계된다.

어떤 값을 기록할지는 지표의 종류에 따라 다르다.

- **Counter**: 어떤 일이 발생한 횟수
- **Timer**: 작업 횟수와 처리 시간
- **Gauge**: 조회 시점의 값

Spring Boot는 API 요청, JVM, DB 커넥션 등에 관한 지표를 자동으로 제공한다. 반면 ‘공지 수집 실패 횟수’처럼 Cathori의 기능에 필요한 값은 Micrometer로 **직접 지표를 정의할 수 있다.** 이는 추가할 수 있는 지표의 예시이며, 현재 Cathori에 구현됐다는 뜻은 아니다.

---

## 4. 두 도구만으로 지표를 어떻게 확인할까?

Prometheus 없이 지표를 확인하려면 Actuator의 `metrics` 엔드포인트를 HTTP로 노출해야 한다. Spring Boot 4에서는 기본적으로 이 엔드포인트가 노출되지 않는다. 아래는 **관리 포트가 9091인 로컬 환경**의 설정 예시다.

```yaml
management:
  server:
    port: 9091
  endpoints:
    web:
      exposure:
        include: health,metrics
```

먼저 지표 이름 목록을 조회한다.

```bash
curl http://localhost:9091/actuator/metrics
```

목록에서 `http.server.requests`를 찾았다면 다음처럼 조회한다.

```bash
curl http://localhost:9091/actuator/metrics/http.server.requests
```

응답 JSON에는 `measurements`의 집계값과 `availableTags`의 태그 목록이 나온다. API를 몇 번 호출한 뒤 다시 조회하면 값이 어떻게 바뀌었는지 확인할 수 있다. 다만 `metrics`를 노출해도 보안 설정에 따라 조회 시 인증이 필요할 수 있다.

---

## 5. 집계값을 읽을 때 주의할 점은 무엇일까?

`http.server.requests`의 `COUNT`는 요청 횟수, `TOTAL_TIME`은 처리 시간을 모두 더한 값이다. 예를 들어 **같은 태그 범위**에서 `COUNT`가 10이고 `TOTAL_TIME`이 1.5초라면 평균 처리 시간은 `1.5 ÷ 10 = 0.15초`다. 시간 단위는 응답의 `baseUnit`을 확인해야 한다. `COUNT = 10`은 **초당 10건이 아니라 누적 10건**을 뜻한다.

태그 없이 조회하면 여러 API의 값이 합쳐져 보인다. 어떤 API에 요청이 많고 어떤 API가 느린지 비교하려면, 응답의 `availableTags`에서 실제 `uri` 값을 확인한 뒤 경로별로 조회해야 한다. 각 경로의 `COUNT`로 요청량을 비교하고, 같은 경로의 `TOTAL_TIME ÷ COUNT`로 평균 처리 시간을 비교할 수 있다. `method`나 `status` 태그를 함께 지정하면 범위를 더 좁힐 수 있다.

다만 이 값은 **같은 태그를 가진 요청을 묶은 결과**다. 개별 요청 한 건이 왜 느렸는지는 이 지표만으로 알 수 없다.

---

## 6. 두 도구만 사용할 때의 한계는 무엇일까?

Cathori에서 지표를 직접 조회해 보니, 값이 기록되는 것은 확인할 수 있었지만 운영 상태를 살펴보는 화면으로 쓰기에는 불편했다.

첫째, **사람이 읽기 어렵다.** 지표가 JSON으로 제공되고 이름과 태그도 많다. 여러 API의 요청량이나 응답시간을 비교하려면 각각 조회하고 값을 읽어야 한다.

둘째, **과거의 변화를 확인하기 어렵다.** 오전 10시 알림 발송 전후에 초당 요청량과 응답시간이 어떻게 달라졌는지 보려면, 지표를 주기적으로 수집해 시간과 함께 저장해야 한다. 외부 저장소 없이 메모리 레지스트리만 사용한다면 애플리케이션 재시작 후 이전 집계값도 남지 않는다. Spring Boot 공식 문서도 `/actuator/metrics`를 진단용 조회 수단으로 설명하며, 운영 환경의 지표 저장소로 사용하지 말라고 안내한다.

이후에는 **Prometheus로 지표를 수집·저장**하고, **Grafana로 시간에 따른 변화를 시각화**한다. 다만 두 도구를 추가해도 집계 지표가 개별 요청의 상세 기록으로 바뀌는 것은 아니다. 개별 요청의 원인을 조사할 때는 로그도 함께 살펴봐야 한다.

---

## 7. 공식문서

- [Spring Boot 4 — Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Spring Boot 4 — Actuator Endpoints와 노출 설정](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot 4 — Metrics 엔드포인트 응답 형식](https://docs.spring.io/spring-boot/api/rest/actuator/metrics.html)
- [Micrometer — Meter 종류](https://docs.micrometer.io/micrometer/reference/concepts/meters.html)
- [Micrometer — Timer](https://docs.micrometer.io/micrometer/reference/concepts/timers.html)
- [Spring Framework — HTTP 요청 지표의 태그](https://docs.spring.io/spring-framework/reference/integration/observability.html)