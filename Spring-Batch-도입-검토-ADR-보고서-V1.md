# Spring Batch 도입 검토 보고서
 
> **프로젝트:** Cathori (카토리) — 가톨릭대학교 맞춤형 공지 알림 서비스
>
> **작성자:** 이기백
>
> **버전:** v1.0
>
> **작성일:** 2026-03-26
>
> **상태:** 🔴 미도입 (검토 후 최종 도입되지 않음)
 
---
 
## 1. 개요 (Background)
 
본 문서는 Cathori 크롤러의 배치 작업 관리를 위해 Spring Batch 도입을 검토한다.
 
* **현황:** Cathori의 크롤러는 다음과 같은 작업을 주기적으로 수행해야 한다.
  1. 가톨릭대 공지 사이트에 HTTP 요청
  2. HTML 파싱으로 공지 데이터 추출
  3. articleNo 기준 중복 체크
  4. 새 공지만 DB 저장
  5. 사용자의 분류·키워드 조건과 매칭
  6. FCM 알림 발송
 
  이 작업은 사용자 요청으로 트리거되는 것이 아니라, 서버가 정해진 주기마다 자동으로 실행하는 **배치성 작업**이다. 그리고 이 6단계는 독립적인 작업이 아니라, 앞 단계의 결과가 다음 단계의 입력이 되는 하나의 연속된 **작업 흐름(Job)** 이다.
 
* **문제:** 이 작업 흐름을 `@Scheduled` + 서비스 로직만으로 직접 구현할 경우, 다음을 전부 직접 만들어야 한다.
  * 작업이 언제 실행됐고, 성공/실패했는지 **실행 이력 관리**
  * 3단계(중복 체크)에서 실패했을 때, 1단계(HTTP 요청)부터 다시 시작하지 않고 **실패 지점부터 재시도**
  * 단계별로 트랜잭션 경계를 나눠서, 한 단계 실패가 전체 작업을 롤백시키지 않도록 하는 **트랜잭션 관리**
  * 이런 기능들을 프레임워크 없이 직접 구현하면 크롤링 본연의 비즈니스 로직보다 인프라성 코드가 더 커질 수 있다.
 
* **목표:** 크롤링 작업 흐름을 안정적으로 관리할 수 있는 배치 프레임워크를 선정한다. 단, 3인 팀이 한 학기 안에 구현·운영 가능한 수준의 복잡도여야 한다.
 
---
 
## 2. 후보군 (Candidates)
 
리서치 대상이 된 주요 후보들을 간략히 소개한다.
 
> **사전 참고:** Quartz와 Spring Batch는 경쟁 관계가 아니라 보완 관계다.
> * **Quartz** = 스케줄러. "이 작업을 **언제**, 얼마나 자주 실행할 것인가"를 제어하는 도구. 작업 내부에서 무슨 일이 일어나는지는 관여하지 않는다.
> * **Spring Batch** = 작업 실행 프레임워크. "이 작업이 **어떤 단계**로 구성되고, 각 단계에서 데이터를 어떻게 읽고/처리하고/쓰고, 실패하면 어떻게 복구하는가"를 관리하는 도구. 단, 내장 스케줄러가 없어서 "언제 실행할지"는 `@Scheduled`나 Quartz 같은 외부 트리거에 위임해야 한다.
>
> 즉 둘 다 도입할 수도 있고, 하나만 쓸 수도 있다. Cathori 규모에서 어떤 조합이 적절한지가 이 보고서의 판단 포인트다.
 
1. **Option A — `@Scheduled` 직접 구현:**
   Spring Boot에 내장된 `@Scheduled` 어노테이션으로 주기 실행을 걸고, 작업 흐름 관리(이력, 재시도, 트랜잭션)는 서비스 코드로 직접 구현하는 방식.
 
2. **Option B — Quartz Scheduler:**
   Java 생태계의 범용 작업 스케줄링 라이브러리. "언제 실행할 것인가"(트리거)를 정교하게 제어하는 데 특화되어 있다. 클러스터링(여러 서버에서 중복 실행 방지), 작업 영속화, 미실행 감지(misfire handling) 기능이 내장되어 있다.
 
3. **Option C — Spring Batch:**
   "실행할 작업 자체"를 관리하는 배치 프레임워크. Job → Step → chunk(Reader/Processor/Writer) 구조로 작업 흐름을 정의하고, 메타데이터 테이블(JobRepository)을 통해 실행 이력·재시작·트랜잭션을 프레임워크 레벨에서 관리한다.
 
---
 
## 3. 상세 비교 (Comparison)
 
각 후보의 장단점을 한눈에 파악할 수 있도록 비교한다.
 
| 항목 | Option A: `@Scheduled` 직접 구현 | Option B: Quartz | Option C: Spring Batch |
| :--- | :--- | :--- | :--- |
| **작업 흐름 관리** | 없음. 메서드 하나에 전체 로직을 넣거나, 서비스 호출 체인을 직접 설계해야 함 | 없음. Job 내부 로직은 개발자가 직접 작성 | Job → Step → chunk 구조로 단계별 분리 가능 |
| **실행 이력 관리** | 없음. 직접 로그 테이블 설계 필요 | `QRTZ_*` 테이블에 트리거 실행 이력 저장. 단, 작업 내부에서 몇 건 처리했고 어디서 실패했는지는 저장하지 않음 | `BATCH_*` 메타데이터 테이블(6개)에 Job/Step 실행 상태, 처리 건수, 실패 지점, 시작/종료 시간 등을 자동 기록 |
| **실패 복구/재시작** | 없음. 실패 시 처음부터 다시 실행 | 미실행 감지(misfire handling) 있음. 단, 작업 내부 실패 지점은 모름. 작업 자체를 다시 실행시키는 것만 가능 | chunk 단위 재시작 가능. 메타데이터에 마지막 성공 chunk가 기록되어 있어서, 실패한 Job을 다시 실행하면 이미 커밋된 chunk는 건너뛰고 실패 지점부터 재개 |
| **트랜잭션 관리** | 직접 `@Transactional` 경계 설계 필요 | 관여하지 않음 | chunk 단위로 자동 트랜잭션 관리. chunk 내 실패 시 해당 chunk만 롤백, 이전 chunk는 커밋 유지 |
| **스케줄링** | `@Scheduled(cron = "...")` 내장 | cron, 캘린더, 커스텀 트리거 등 정교한 스케줄링. 클러스터링 지원 | 내장 스케줄러 없음. `@Scheduled`나 Quartz로 Job을 실행시켜야 함 |
| **러닝 커브** | 거의 없음 | 중간. Trigger/JobDetail/Scheduler 개념 학습 + `QRTZ_*` 테이블 10여 개 생성 필요 | 중간\~높음. Job/Step/ItemReader/ItemProcessor/ItemWriter/JobRepository 개념 학습 + `BATCH_*` 테이블 6개 생성 필요 |
| **Spring Boot 통합** | 기본 내장 | `spring-boot-starter-quartz` 제공 | `spring-boot-starter-batch` 제공. 이미 `build.gradle.kts`에 추가되어 있음 |
 
### 🔍 주요 차이점
 
* **Option A (`@Scheduled`)는 개요에서 제기한 3가지 문제(이력 관리, 실패 복구, 트랜잭션 관리)를 하나도 해결하지 않는다.** 주기 실행만 제공하고, 나머지는 전부 직접 구현해야 한다.
* **Option B (Quartz)는 "언제 실행할지"에 대한 답은 주지만, "실행 중 무슨 일이 일어나는지"에 대한 답은 주지 않는다.** Quartz의 핵심 가치인 정교한 스케줄링과 클러스터링은 Cathori(단일 EC2, 단순 cron 주기)에서 필요하지 않다.
* **Option C (Spring Batch)는 3가지 문제를 프레임워크 레벨에서 해결한다.** 다만 내장 스케줄러가 없어서 "언제 실행할지"는 `@Scheduled`와 조합해야 한다. 이건 `@Scheduled`가 이미 할 수 있는 일이므로 추가 비용이 아니다.
 
---
 
## 4. 최종 결정 및 근거 (Decision & Rationale)
 
### 🏆 선정 결과: **Option C — Spring Batch** (스케줄링은 `@Scheduled`와 조합)
 
선정된 핵심 이유는 다음과 같다:
 
1. **작업 흐름 관리가 핵심 요구사항이다.** Cathori 크롤러의 문제는 "언제 실행할지"가 아니라 "실행 중 여러 단계를 어떻게 안정적으로 관리할지"다. Spring Batch의 Job → Step → chunk 구조가 이 요구에 정확히 맞는다.
2. **실패 복구를 프레임워크가 지원한다.** JobRepository가 메타데이터 테이블에 실행 상태를 자동 기록하기 때문에, 크롤링 중간에 실패해도 이미 처리된 데이터는 보존되고 실패 지점부터 재시작할 수 있다.
3. **이미 의존성이 추가되어 있다.** 프로젝트 초기 세팅 시 `spring-boot-starter-batch`가 `build.gradle.kts`에 포함되어 있어 추가 의존성 없이 바로 사용 가능하다.
4. **Spring 생태계 내에서 자연스럽게 통합된다.** JPA, `@Transactional`, Spring의 DI 컨테이너와 별도 어댑터 없이 바로 연동된다.
5. **스케줄링은 `@Scheduled`로 충분하다.** Cathori는 단일 서버 운영이고, 크롤링 주기는 단순한 cron 표현식이면 된다. `@Scheduled`에서 `JobLauncher.run()`을 호출하는 것만으로 Spring Batch Job을 주기 실행할 수 있다.
 
> **Trade-off:** Spring Batch는 `BATCH_*` 메타데이터 테이블 6개를 DB에 생성해야 한다. 또한 Job/Step/ItemReader/ItemProcessor/ItemWriter라는 프레임워크 고유 개념을 팀원 전원이 학습해야 하는 러닝 커브가 있다. 하지만 이 개념들은 Cathori 크롤러의 실제 작업 흐름(읽기→처리→쓰기)과 1:1로 대응되기 때문에, 추상적인 학습이 아니라 실제 구현과 동시에 익힐 수 있다.
 
> **주의:** Spring Batch의 "실패 지점부터 재시작" 기능은 자동으로 되는 게 아니다. Job 설계 시 Step을 어떻게 나누고, chunk 크기를 어떻게 설정하느냐에 따라 재시작 가능 범위가 달라진다. 이건 ERD 확정 후 크롤러 모듈 설계 시 구체적으로 결정해야 할 사항이다.
 
> **향후 참고:** Quartz를 "불필요하다"고 판단한 것은 현재 Cathori의 규모기준이다. 서버를 여러 대로 늘리거나 크롤링 주기를 동적으로 변경해야 하는 요구가 생기면, `@Scheduled`를 Quartz로 교체하고 Spring Batch + Quartz 조합으로 전환하는 것이 적절하다. 하지만 MVP 단계에서는 굳이같다
 
---
 
## 5. 도입 계획 (Action Plan)
 
* [ ] 팀 내 Spring Batch 핵심 개념 공유 (Job / Step / chunk / JobRepository)
* [ ] `BATCH_*` 메타데이터 테이블 생성 방식 결정 (`spring.batch.jdbc.initialize-schema` 설정)
* [ ] 크롤링 Job 설계: Step 분리 기준, chunk 크기 결정 (ERD 확정 후)
* [ ] 프로토타입: 단일 카테고리 크롤링 → DB 저장까지 Spring Batch Job으로 구현
 
---
 
## 6. 참고 자료 (References)
 
* [Spring Batch 공식 문서 — Chunk-oriented Processing](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing.html)
* [Spring Batch 공식 문서 — JobRepository 설정](https://docs.spring.io/spring-batch/reference/job/configuring-repository.html)
* [Spring Batch 공식 FAQ — Spring Batch vs Quartz](https://docs.spring.io/spring-batch/reference/faq.html)
* [Baeldung — Spring Batch: Tasklets vs Chunks](https://www.baeldung.com/spring-batch-tasklet-chunk)
* [Spring Batch 공식 문서 — Batch Processing and Transactions](https://docs.spring.io/spring-batch/reference/transaction-appendix.html)
* [Spring Batch 공식문서 — 기본 용어관련](https://docs.spring.io/spring-batch/reference/domain.html)