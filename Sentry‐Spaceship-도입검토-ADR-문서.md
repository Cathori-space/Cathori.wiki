# 운영 모니터링 및 클라우드 인프라 도구 도입 검토 보고서

> **프로젝트:** Cathori (가톨릭대 공지 알림 서비스)
>
> **작성자:** 이정훈
>
> **버전:** v1.0
>
> **작성일:** 2026-03-30
>
> **상태:** 🟢 검토 완료

---

## 1. 개요 (Background)

### 현황

Cathori는 가톨릭대학교 공지사항을 수집·분류하여 React Native 앱(Android/iOS)으로 실시간 푸시 알림을 제공하는 서비스다. 현재 기술 스택은 다음과 같다.

- **WAS:** Spring Boot + Spring Batch(미정)
- **크롤러:** Jsoup (HTML 파싱) + Selenium(미정)
- **DB:** PostgreSQL (공지 저장) + Redis(미정)
- **알림:** FCM (Android/iOS/Web Push) or Expo push
- **클라이언트:** React Native (Android/iOS PWA 대응)

### 문제 인식

서비스를 안정적으로 운영하기 위해 아래와 같은 실무적 문제가 예상된다.

1. **크롤러 침묵 실패:** 학교 서버 점검, HTML 구조 변경 시 Selenium/Jsoup이 조용히 실패하더라도 사용자 신고 전까지 인지 불가
2. **분산 환경 디버깅 비용:** React Native(프론트) ↔ Spring Boot API ↔ PostgreSQL 간 에러 발생 시, 각 서버 로그를 개별 대조해야 하는 비효율
3. **인프라 초기 셋업 비용:** 현재 AWS를 사용하지 못 해서 새로운 클라우드 환경 대비를 해야되고 학습 곡선 없이 빠르게 WAS·DB 서버를 분리 운영할 수 있는 환경 필요
4. **예산 제약:** 지원금을 활용하되, 지원 종료 후 무료 전환 전략 필요

### 목표

- 개발 기간(2026.04 ~ 2026.06) 동안 **에러 인지 시간 최소화 및 크롤러 안정성 확보**
- 서버 인프라를 **WAS / DB 역할 분리**하여 독립적 스케일링 가능한 구조 확보
- 지원금 종료 후 **무료 플랜 또는 자체 구현으로 비용 없이 전환** 가능한 설계

---

## 2. 후보군 (Candidates)

### 2-1. 에러 모니터링

1. **Sentry Team ($29/mo):** 에러 트래킹·APM·Crons 통합 플랫폼. Spring Boot, React Native SDK 공식 지원. 선불 월 구독, 즉시 해지 가능.
2. **Logback + ELK Stack (자체 구축):** 오픈소스 기반 로그 수집. 무료이나 별도 서버 구축 및 운영 비용 발생.
3. **Grafana + Loki (자체 구축):** 로그 시각화에 강점. 역시 무료이나 초기 설정 복잡도 높음.

### 2-2. 클라우드 서버

1. **Spaceship Starlight VM Prepaid:** 선불 월정액 VM 호스팅. PAYG/Prepaid 선택 가능. 결제 전 활성화, 월간/분기/연간 주기 선택.
2. **AWS EC2 (프리티어):** 12개월 무료이나 이미 팀 내 한명 빼고 전부 사용 이력 존재. 프리티어 만료 후 후불 과금 구조.
3. **Oracle Cloud Free Tier:** 무료이나 가용성 불안정, 공식 지원 약함.

---

## 3. 상세 비교 (Comparison)

### 3-1. 에러 모니터링 비교

| 항목 | Sentry Team  | Logback + ELK | Grafana + Loki |
| :--- | :--- | :--- | :--- |
| **에러 그룹화** | 자동 Fingerprinting | 수동 분석 필요 | 수동 분석 필요 |
| **분산 추적** | Distributed Tracing | 별도 구성 필요 | 별도 구성 필요 |
| **크론 모니터링** | Sentry Crons 내장 | 미지원 | 미지원 |
| **릴리즈 추적** | GitHub Actions 연동 | 미지원 | 미지원 |
| **Slack/Discord 알림** | 즉시 연동 가능 | 별도 구성 필요 | 별도 구성 필요 |
| **초기 셋업 비용** | 낮음 (SDK 의존성 추가) | 높음 (서버 구축 필요) | 높음 (서버 구축 필요) |
| **월 비용** | $29 (지원금 활용) | 서버 비용 발생 | 서버 비용 발생 |
| **지원금 후 전환** | 무료 플랜 또는 자체 구축 | — | — |

### 3-2. 클라우드 서버 비교

| 항목 | Spaceship Prepaid (추천) | AWS EC2 | Oracle Cloud |
| :--- | :--- | :--- | :--- |
| **결제 구조** | 선불 월정액 확정 | 후불 사용량 과금 | 무료(불안정) |
| **지원금 요건 충족** | 선불 월 구독 공식 지원 | 후불 구조로 불가 | 무료라 해당 없음 |
| **서버 분리 용이성** | VM 단위 독립 구성 가능 | 가능 | 제한적 |
| **인보이스 발급** | PDF 즉시 다운로드 | 가능 | 해당 없음 |
| **해지 용이성** | 자동갱신 OFF 설정 | 복잡한 리소스 삭제 필요 | — |
| **월 비용 (WAS+DB)** | $19.81 (두 서버 합산) | 프리티어 만료 후 변동 | $0 (불안정) |

---

## 4. 최종 결정 및 근거 (Decision & Rationale)

### 선정 결과

| 역할 | 선정 도구 | 플랜 | 월 비용 |
| :--- | :--- | :--- | :--- |
| **에러·성능 모니터링** | Sentry | Team ($29/mo, 월간 선불) | $29.00 |
| **WAS 서버** | Spaceship Starlight VM | CPU-optimized 2 (Prepaid) | $15.89 |
| **DB 서버** | Spaceship Starlight VM | Standard 2 (Prepaid) | $11.90 |
| **합계** | | | **$56.79 / 월 (환율 1500원 기준 약 85,639원)** |

### 선정 핵심 근거

1. **지원금 요건 완전 충족**
   - Sentry: 선불 월 구독, 즉시 해지 가능, 인보이스 PDF 자동 발급
   - Spaceship Prepaid: "결제는 제품 활성화 전에 완료" 공식 문서 확인, 선불 월정액 명시

2. **크롤러 안정성 확보**
   - Sentry Crons의 `@SentryCheckIn`을 통해 학교별 크롤링 배치의 하트비트를 체크하여 **침묵 실패를 즉시 탐지**
   - `Sentry.configureScope`로 크롤링 대상 URL·학교명을 태그로 추가하여 **어느 학교 사이트가 변경됐는지 대시보드에서 즉시 필터링** 가능

3. **개발 생산성**
   - 에러 발생 시 소스코드 라인, 해당 시점의 로컬 변수 스냅샷, Breadcrumbs가 한 화면에 제공되어 **디버깅 시간 대폭 단축**
   - WAS / DB 서버 역할 분리로 배치 크롤링 실행 시 API 응답속도에 영향 없는 구조 확보

4. **지원금 예산 효율**
   - 지원금 한도 200,000원 대비 월 $48.81 (약 68,000원) 집행으로 **여유 예산 약 130,000원** 확보
   - 나머지 예산으로 Postman, Figma 확장팩 등 추가 개발 도구 도입 가능

> **Trade-off:**
> - Spaceship은 국내 업체 대비 원화 인보이스가 아닌 USD 인보이스 발급. 법인카드 해외결제 사용 필요.
> - Sentry On-demand 예산을 반드시 $0으로 설정해야 후불 초과 청구 방지 가능.

---

## 5. 지원금 종료 후 전환 전략 (Exit Plan)

지원금은 2026.05.15 이전 결제분에 한하여 집행된다. 이후 서비스를 지속하기 위한 전환 계획은 다음과 같다.

### Sentry → 무료 전환

| 항목 | Team 플랜 | Developer 플랜 (무료 전환 후) | 대응 방안 |
| :--- | :--- | :--- | :--- |
| 에러 이벤트 | 50K건/월 | 5K건/월 | 실사용자 규모상 5K 이내 예상, `tracesSampleRate` 조정으로 절약 가능 |
| 팀원 수 | 무제한 | 1인 | 개발 완료 후 운영자 1인 체제로 전환 |
| 데이터 보관 | 90일 | 30일 | 주요 에러는 별도 Logback 파일로 백업 |
| Slack 알림 | ✅ | ❌ | 자체 Spring Boot 예외 핸들러 + Slack Webhook 직접 구현으로 대체 |

무료 플랜으로도 운영이 어렵다고 판단될 경우, **Grafana + Loki** 자체 구축으로 마이그레이션하되 이는 서비스 안정화 이후 개발 과제로 분리한다.

### Spaceship → 스케일 다운 또는 무료 전환

- 학기 종료 후 사용자 트래픽 감소 시 **Standard 1($4.90) 단일 서버로 WAS+DB 통합** 운영으로 전환
- 또는 **Oracle Cloud Always Free**(ARM 4코어/24GB)로 완전 무료 마이그레이션
- DB 데이터는 PostgreSQL `pg_dump`로 백업 후 신규 서버에 복원

---

## 6. 도입 계획 (Action Plan)

- [ ] 지원기관에 "해외 선불 클라우드 서버(Spaceship Prepaid) 구독비 집행 가능 여부" 사전 문의 확인
- [ ] Spaceship 계정 생성 후 Prepaid 결제 UI 스크린샷 사전 확보
- [ ] Sentry On-demand 예산 $0 설정 확인 후 Team 플랜 결제
- [ ] 결제 직후 Sentry 자동갱신 OFF, Spaceship 자동갱신 OFF 설정
- [ ] 결제 수단 변경 완료 (지원금 요건)
- [ ] Sentry 인보이스 PDF, Spaceship 인보이스 PDF 저장
- [ ] Spring Boot에 `sentry-spring-boot-starter` 의존성 추가 및 Crons 설정
- [ ] Spaceship WAS 서버에 Spring Boot + Docker 배포
- [ ] Spaceship DB 서버에 PostgreSQL + Redis Docker Compose 구성
- [ ] 2026.06 서비스 발표 이후 무료 플랜 전환 또는 Exit Plan 실행

---

## 7. 참고 자료 (References)

- [Sentry for Spring Boot Integration Guide](https://docs.sentry.io/platforms/java/guides/spring-boot/)
- [Sentry Crons - Monitoring Scheduled Tasks](https://docs.sentry.io/product/crons/)
- [Spaceship Starlight VM Prepaid Billing 공식 문서](https://www.spaceship.com/knowledgebase/starlight-vm-prepaid-billing/)
- [Spaceship Starlight VM Billing Models: PAYG vs Prepaid](https://www.spaceship.com/knowledgebase/starlight-vm-billing-models/)
- [Sentry Plans and Pricing](https://sentry.io/pricing/)