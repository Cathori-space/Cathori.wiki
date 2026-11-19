# PostgreSQL 기반 메시지 큐 (PGMQ) ADR 보고서

> **프로젝트:** Cathori (카토리) — 가톨릭대학교 맞춤형 공지 알림 서비스
> 
> **작성자:** 이정훈
> 
> **버전:** v1.0
> 
> **작성일:** 2025-03-24
> 
> **상태:** 🔴 미도입 (검토 후 최종 도입되지 않음)

## 1. 개요 (Background)

Cathori는 가톨릭대학교 공지사항을 크롤링하여 학생 맞춤형 키워드 알림을 제공하는 서비스이다. 크롤러가 새 공지를 감지하면, 해당 공지와 매칭되는 키워드를 구독 중인 사용자들에게 FCM/Web Push 알림을 발송해야 한다.

**핵심 요구사항은 다음과 같다:**

- **현황:** 크롤러가 새 공지를 감지 → DB에 공지 저장 → 매칭 사용자에게 알림 발송이라는 흐름에서, 메시지큐 시스템이 도입되어야 한다.
- **제약 조건:** 팀 인원 4명, Spring Boot + PostgreSQL 단일 서버 환경, 별도 인프라 최소화 필요.
- **목표:** 추가 인프라 부담 없이 안정적인 메시지 큐를 도입하여 공지-알림 파이프라인의 신뢰성을 확보하고, 알림 발송 실패 시 재시도를 지원하는 구조를 갖춘다.

## 2. 후보군 (Candidates)

1. **Option A — PGMQ (PostgreSQL Message Queue):** PostgreSQL 확장으로 DB 안에 경량 메시지 큐를 구현. 기존 Postgres에 확장만 설치하면 되고, DB 트랜잭션과 큐 발행을 원자적으로 묶을 수 있다.
    
2. **Option B — Redis Queue (Redis Streams / List):** 별도 Redis 인스턴스를 두고, Redis Streams(또는 List LPUSH/BRPOP)로 메시지 큐를 구현. Spring Data Redis 또는 Rqueue 라이브러리로 Spring Boot와 통합.
    
3. **Option C — Spring Boot 내장 큐 (In-Memory):** `java.util.concurrent.BlockingQueue`, Spring Events (`ApplicationEventPublisher` + `@EventListener`), 또는 `@Async`를 활용해 JVM 내부에서 큐를 구현. 별도 인프라 불필요.
    

---

## 3. 상세 비교 (Comparison)

|항목|Option A: PGMQ (추천)|Option B: Redis Queue|Option C: Spring 내장 큐|
|:--|:--|:--|:--|
|**추가 인프라**|불필요 (기존 PostgreSQL)|Redis 서버 별도 필요|불필요|
|**DB와 트랜잭션 원자성**|⭐⭐⭐⭐⭐ (같은 트랜잭션)|⭐⭐ (이중 쓰기 문제 발생)|⭐⭐⭐ (동기 이벤트만 가능)|
|**메시지 영속성**|⭐⭐⭐⭐⭐ (ACID 보장)|⭐⭐⭐ (AOF/RDB, 유실 가능)|⭐ (JVM 재시작 시 전부 유실)|
|**재시도/DLQ**|내장 (visibility timeout + read_ct + archive)|라이브러리 의존 (Rqueue 등)|직접 구현 필요|
|**운영 복잡도**|⭐⭐⭐⭐⭐ (Postgres 운영에 포함)|⭐⭐ (Redis 클러스터 별도 운영)|⭐⭐⭐⭐⭐ (운영 부담 없음)|
|**처리량**|중간 (초당 수천~30,000건)|높음 (서브밀리초 지연)|매우 높음 (인프로세스)|
|**수평 확장**|가능 (PostgreSQL 공유)|가능 (Redis 공유)|불가 (JVM 인스턴스별 격리)|
|**비용**|무료 (기존 DB 활용)|월 $15+ (최소 ElastiCache)|무료|
|**팀 학습 비용**|낮음 (SQL 함수 호출)|중간 (Redis 운영 + 라이브러리)|낮음|

### 주요 차이점

- **PGMQ vs Redis:** 
	- 가장 큰 차이는 트랜잭션 원자성이다!
	- PGMQ는 공지 저장과 알림 큐 발행을 하나의 PostgreSQL 트랜잭션으로 묶을 수 있어 이중 쓰기 문제가 원천적으로 발생하지 않는다. 
	- Redis는 별도 시스템이므로 "공지는 저장됐는데 Redis 발행 실패" 또는 그 반대 상황이 가능하다. 또한 Redis는 별도 서버 비용과 운영 부담이 발생한다.
    
- **PGMQ vs Spring 내장 큐:** 
	- Spring 내장 큐는 구현이 가장 간단하지만, JVM이 재시작되면 큐에 있던 모든 메시지가 사라진다. 
	- 알림 서비스에서 이는 치명적이다. 배포할 때마다, 또는 예기치 못한 장애 시 대기 중이던 알림이 전부 유실된다. 
	- PGMQ는 PostgreSQL에 영속 저장되므로 서버가 재시작되어도 미처리 메시지가 보존된다.
    
- **Redis vs Spring 내장 큐:** 
	- Redis는 영속성과 수평 확장에서 내장 큐보다 우위지만, Cathori 규모에서 Redis 도입은 MVP 출시 및 학교만을 타겟으로 한 인원을 고려했을 때, 과잉이라고도 생각이 든다.
	- 학교 공지 크롤링은 하루 수십~수백 건 수준이므로 Redis의 고성능이 필요하지 않다.
    

---

## 4. 최종 결정 및 근거 (Decision & Rationale)

### 선정 결과: **Option A — PGMQ (PostgreSQL Message Queue)**

선정된 핵심 이유는 다음과 같이 정리했다.

1. **제로 추가 인프라:** 이미 사용 중인 PostgreSQL에 확장만 설치하면 된다. 이것이 제일 핵심 이유였다. 4인 팀이 Redis/Kafka 클러스터를 별도로 운영·모니터링할 여력이 없다. 
	
2. **트랜잭션 원자성:** 공지 저장과 알림 큐 발행을 하나의 DB 트랜잭션으로 묶어, 이중 쓰기 문제를 근본적으로 해결한다. 공지 알림 서비스에서 "공지는 있는데 알림이 안 간" 상황은 서비스의 존재 이유를 훼손한다.
    
3. **메시지 영속성 + 재시도:** PGMQ의 visibility timeout 메커니즘으로, 알림 발송 실패 시 일정 시간 후 자동으로 메시지가 다시 보이게 되어 재시도가 가능하다. `read_ct`(읽힌 횟수)로 재시도 횟수를 추적하고, 임계값 초과 시 `archive()`로 데드레터 처리할 수 있다.
    
4. **검증된 사례:** 소~중규모 프로젝트에서 PostgreSQL을 큐로 사용하는 것은 업계에서 충분히 검증되었다. 관련 포스팅 자료들도 많이 존재한다.
    
    - **37signals(Basecamp/HEY):** Solid Queue(PostgreSQL 기반 큐)로 하루 **2,000만 건의 작업**을 처리하며, Rails 8의 기본 백그라운드 작업 백엔드로 채택되었다.
    - **Dagster Labs:** Kafka 대신 PostgreSQL을 이벤트 로깅 시스템으로 선택했고, 오히려 Redis를 도입했다가 장애가 발생해 다시 PostgreSQL로 회귀를 계획했다.
    - **Supabase:** PGMQ를 플랫폼의 공식 큐 기능("Supabase Queues")으로 채택했다.
    - **Tembo:** PGMQ 개발사로, 벤치마크에서 16 vCPU 인스턴스 기준 **초당 30,000건 이상** 처리를 확인했다.

> **Trade-off:** PGMQ는 큐 I/O가 PostgreSQL 노드에 집중되므로, 향후 알림 대상이 수만 명 규모로 급증하면 DB 부하가 늘어날 수 있다. 그때 가서 Kafka/Redis 도입을 검토하면 된다. 
> 
> 현재 가톨릭대 재학생 규모(약 10,000명)와 일 공지량(수십 건)에서는 PGMQ로 충분하고도 남는다고 판단했다.

---

## 5. 도입 계획 (AI 초안)

- [ ] PostgreSQL에 PGMQ 확장 설치 및 큐 생성 (`pgmq.create('notification_queue')`)
- [ ] Spring Boot에서 PGMQ 연동 — JdbcTemplate 또는 pgmq-kotlin-jvm 클라이언트 사용
- [ ] 크롤러 → 공지 저장 + 큐 발행을 `@Transactional`로 묶는 서비스 레이어 구현
- [ ] 알림 발송 워커(컨슈머) 구현 — `pgmq.read()` → FCM/Web Push 발송 → `pgmq.delete()`
- [ ] 재시도/데드레터 로직 구현 — `read_ct` 임계값 초과 시 `pgmq.archive()`
- [ ] 팀 내 공유 세션 진행 — PGMQ 개념 + Spring Boot 연동 방법

## 6. 참고 자료 (References)
- 요즘IT — "트랜잭셔널 메시징에도, 그냥 PostgreSQL 쓰세요": https://yozm.wishket.com/magazine/detail/2833/ **(핵심 참고 자료)**
- Dagster Labs — Kafka 대신 Postgres를 선택한 이유: https://dagster.io/blog/skip-kafka-use-postgres-message-queue **(핵심 참고 자료)**
- Ethan McCue — "Just Use Postgres": https://mccue.dev/pages/8-16-24-just-use-postgres **(핵심 참고 자료)**
- 37signals — Solid Queue 소개 (PostgreSQL 기반 큐로 2,000만 건/일 처리): https://dev.37signals.com/introducing-solid-queue/
- AWS Prescriptive Guidance — 트랜잭션 아웃박스 패턴: https://docs.aws.amazon.com/ko_kr/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html
- microservices.io — Transactional Outbox Pattern: https://microservices.io/patterns/data/transactional-outbox.html
- JVM Advent — Using Postgres as a Message Queue (Spring Boot): https://www.javaadvent.com/2022/12/using-postgres-as-a-message-queue.html
- Inferable — The Unreasonable Effectiveness of SKIP LOCKED: https://www.inferable.ai/blog/posts/postgres-skip-locked
- TopicPartition — Postgres Queue Benchmarks (20K msg/s 확인): https://topicpartition.io/blog/postgres-pubsub-queue-benchmarks