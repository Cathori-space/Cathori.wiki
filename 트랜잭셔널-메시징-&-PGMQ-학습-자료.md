# 트랜잭셔널 메시징 & PGMQ

> **작성자:** 이정훈
> 
> **작성일:** 2025-03-25

트랜잭셔널 메시징은 "DB 변경 + 메시지 발행"을 하나의 트랜잭션 안에서 처리해 데이터 일관성을 보장하는 패턴이다. 

마이크로서비스나 이벤트 기반 아키텍처에서 DB에 데이터를 저장하면서 동시에 외부 메시지 큐(Kafka, SQS 등)에 이벤트를 발행해야 할 때, 두 시스템 간의 원자성을 보장할 수 없는 **이중 쓰기(Dual-Write) 문제**가 발생한다. 

트랜잭셔널 아웃박스 패턴, 트랜잭션 로그 테일링, 그리고 PGMQ 같은 DB 내장 큐가 이 문제의 대표적인 해결 방식이다.

## 핵심 개념

- **문제 (이중 쓰기 / Dual-Write Problem):** 
	- DB와 메시지 큐는 서로 다른 시스템이라 하나의 트랜잭션으로 묶을 수 없다. 
	- DB를 먼저 커밋하고 MQ에 발행하면 MQ 전송 실패 시 이벤트가 유실되고, MQ를 먼저 발행하고 DB를 커밋하면 DB 롤백 시 "존재하지 않는 데이터에 대한 이벤트"가 나가버린다. 
	- 어느 순서로 하든 불일치가 발생할 수 있으며, 2PC(Two-Phase Commit)는 대부분의 MQ가 XA 프로토콜을 지원하지 않아 실질적으로 사용이 어렵다.
    
- **해결:**
    
    - **트랜잭셔널 아웃박스 패턴:** DB 트랜잭션 안에서 비즈니스 데이터와 함께 `outbox` 테이블에 이벤트를 INSERT하고, 별도 릴레이 프로세스가 이를 읽어 MQ로 전송한다.
    - **트랜잭션 로그 테일링:** outbox에 쓰는 것까지는 동일하되, 폴링 대신 DB의 WAL/binlog를 CDC 도구(Debezium 등)로 읽어 MQ로 스트리밍한다.
    - **PGMQ (PostgreSQL Message Queue):** PostgreSQL 확장으로, DB 트랜잭션 안에서 `pgmq.send()`를 호출해 메시지를 큐에 넣는다. 커밋되면 데이터+메시지가 함께 확정, 롤백되면 둘 다 취소. 별도 MQ 인프라 없이 Postgres 하나로 해결한다.
- **특성:**
    
    - **원자성:** DB 커밋 여부와 이벤트 존재가 1:1로 맞아떨어진다. 롤백되면 메시지도 사라진다.
    - **비동기 유지:** 트랜잭션에 묶이는 건 "이벤트를 기록하는 순간"까지뿐이고, 실제 알림 발송·외부 시스템 동기화 등은 컨슈머가 비동기로 처리한다.
    - **단일 진실(Single Source of Truth):** "DB 상태가 이렇게 변했다"는 사실과 "그걸 알리는 이벤트" 사이에 불일치가 생기지 않는다.

### 이중 쓰기 문제 (Dual-Write Problem)

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant DB as Database
    participant MQ as 외부 MQ (Kafka 등)

    App->>DB: 1. INSERT 공지 (트랜잭션)
    DB-->>App: OK (커밋 완료)
    App->>MQ: 2. 알림 이벤트 발행
    MQ--xApp: ❌ 네트워크 장애 / 브로커 다운

    Note over DB,MQ: DB에는 공지가 있지만<br/>알림 이벤트는 유실됨!
```

### 해결 1 — 트랜잭셔널 아웃박스 패턴

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant DB as Database
    participant Outbox as Outbox 테이블
    participant Relay as Message Relay
    participant MQ as 외부 MQ

    App->>DB: 1. BEGIN 트랜잭션
    App->>DB: 2. INSERT 공지
    App->>Outbox: 3. INSERT 이벤트 (같은 트랜잭션)
    App->>DB: 4. COMMIT ✅ (공지 + 이벤트 함께 확정)

    loop 주기적 폴링
        Relay->>Outbox: 5. SELECT 미전송 이벤트
        Relay->>MQ: 6. Publish
        Relay->>Outbox: 7. 삭제/플래그 업데이트
    end
```

### 해결 2 — PGMQ (PostgreSQL 내장 큐)

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant PG as PostgreSQL
    participant PGMQ as PGMQ 큐 (PG 내부)
    participant Worker as 알림 발송 워커

    App->>PG: 1. BEGIN 트랜잭션
    App->>PG: 2. INSERT 공지
    App->>PGMQ: 3. pgmq.send() (같은 트랜잭션)
    App->>PG: 4. COMMIT ✅ (공지 + 큐 메시지 함께 확정)

    Note over PG,PGMQ: 외부 MQ 불필요!<br/>Postgres 하나로 해결

    Worker->>PGMQ: 5. pgmq.read() (SKIP LOCKED)
    Worker->>Worker: 6. FCM/Web Push 발송
    Worker->>PGMQ: 7. pgmq.delete() 또는 archive()

    Note over Worker,PGMQ: 실패 시 VT 만료 후<br/>자동 재시도
```

## 동작 방식

### 1) 트랜잭셔널 아웃박스 패턴

1. 서비스가 트랜잭션을 시작한다.
2. 비즈니스 데이터를 변경한다 (예: `notices` 테이블에 INSERT).
3. **같은 트랜잭션 안에서** `outbox` 테이블에 이벤트를 INSERT한다.
4. 트랜잭션 COMMIT → 비즈니스 데이터 + outbox 이벤트가 함께 확정.
5. 별도 **Message Relay** 워커가 주기적으로 outbox에서 미전송 레코드를 SELECT → 외부 MQ(Kafka 등)로 publish → 성공 시 삭제/플래그 업데이트.

```java
// Spring Boot 예시 — @Transactional 안에서 outbox에 함께 저장
@Transactional
public void createNotice(NoticeRequest req) {
    Notice notice = noticeRepository.save(new Notice(req.getTitle(), req.getContent()));
    
    OutboxEvent event = OutboxEvent.builder()
        .aggregateType("Notice")
        .aggregateId(notice.getId().toString())
        .eventType("NOTICE_CREATED")
        .payload(objectMapper.writeValueAsString(notice))
        .build();
    outboxRepository.save(event);
}
```

### 2) 트랜잭션 로그 테일링 (CDC)

1. 애플리케이션은 아웃박스 패턴과 동일하게 outbox에 INSERT한다.
2. Debezium 같은 CDC 도구가 PostgreSQL의 WAL(Write-Ahead Log)을 논리적 복제 슬롯으로 구독한다.
3. outbox 테이블의 INSERT 이벤트만 필터링해서 Kafka 토픽으로 전송한다.
4. outbox 레코드는 INSERT와 동시에 DELETE해도 된다 — CDC는 로그에서 읽기 때문에 테이블에 데이터가 남아있을 필요가 없다.

### 3) PGMQ (PostgreSQL 내장 큐)

1. 트랜잭션 안에서 비즈니스 데이터 변경 + `pgmq.send('queue', payload)` 호출.
2. COMMIT → 데이터 + 큐 메시지 함께 확정. ROLLBACK → 둘 다 취소.
3. 컨슈머가 `pgmq.read('queue', vt, batch_size)`로 메시지를 가져온다. 이때 해당 행에 `FOR UPDATE SKIP LOCKED`가 걸려 다른 컨슈머는 건너뛴다.
4. 처리 성공 시 `pgmq.delete()` 또는 `pgmq.archive()`로 완료 처리. 실패 시 visibility timeout이 만료되면 자동으로 다시 읽을 수 있게 된다.

```sql
-- PGMQ 사용 예시: 공지 저장 + 알림 큐 발행을 한 트랜잭션으로
BEGIN;
  INSERT INTO notices (id, title, content, created_at)
    VALUES (gen_random_uuid(), '장학금 신청 안내', '...', now());
  
  SELECT pgmq.send('notification_queue',
    '{"notice_id": "...", "type": "NEW_NOTICE", "title": "장학금 신청 안내"}'::jsonb
  );
COMMIT;
-- 둘 다 성공하거나 둘 다 취소 — 원자적!
```

## 아웃박스 폴링 vs 로그 테일링 vs PGMQ 차이

|항목|아웃박스 (폴링)|로그 테일링 (CDC)|PGMQ|
|---|---|---|---|
|**릴레이 방식**|워커가 outbox를 주기적 SELECT|CDC가 WAL을 스트리밍|컨슈머가 직접 pgmq.read()|
|**외부 MQ 필요**|필요 (Kafka, SQS 등)|필요 (Kafka 등)|불필요 (Postgres가 곧 큐)|
|**순서 보장**|약함 (동시 폴링 시 순서 꼬임 가능)|강함 (WAL 커밋 순서 그대로)|강함 (msg_id 순서)|
|**DB 부하**|폴링 쿼리로 추가 부하|로그 읽기라 테이블 부하 없음|큐 읽기/쓰기가 DB I/O에 포함|
|**인프라 복잡도**|중간 (outbox + 릴레이 + MQ)|높음 (Debezium + Kafka Connect + MQ)|낮음 (Postgres 확장만 설치)|
|**구현 난이도**|낮음|중~높음|낮음|
|**적합 규모**|소~대규모|중~대규모|소~중규모|

|항목|단순 DB+MQ 연동|트랜잭셔널 메시징 (아웃박스/PGMQ)|
|---|---|---|
|**트랜잭션 범위**|DB와 MQ가 별도 트랜잭션|DB 변경 + 이벤트 기록이 같은 트랜잭션|
|**불일치 가능성**|DB 성공+MQ 실패, DB 실패+MQ 성공 모두 가능|DB 커밋 여부와 이벤트 존재가 1:1|
|**롤백 시 메시지**|이미 나간 MQ 메시지 회수 불가, 보상 트랜잭션 필요|롤백되면 메시지도 안 남음|

## 관련 기술 예시

|범주|기술/도구|용도|
|---|---|---|
|트랜잭셔널 메시징 패턴|Transactional Outbox|DB 트랜잭션 안에 outbox 테이블로 이벤트 저장 → 릴레이가 MQ로 전송|
|〃|Transaction Log Tailing|DB WAL/binlog를 CDC 도구로 읽어 outbox 변경만 MQ로 전송|
|DB 내장 큐|PGMQ|PostgreSQL 확장, AWS SQS 스타일 경량 메시지 큐, ACID 트랜잭션 통합|
|CDC 도구|Debezium|여러 DB의 WAL/binlog 기반 CDC → Kafka Connect로 이벤트 스트리밍|
|외부 MQ|Apache Kafka|대규모 스트림/이벤트 브로커, 파티션+컨슈머 그룹 기반 수평 확장|
|외부 MQ|AWS SQS, RabbitMQ|범용 메시지 큐/브로커, at-least-once 신뢰성 제공|
|Spring 통합|Spring Modulith|Spring 내장 트랜잭셔널 이벤트 퍼블리싱 + 이벤트 재생 지원|

## 추가 의문점 및 답

- Q: **MQ에 보낸 메시지를 "회수"하기 어렵다는 게 정확히 무슨 상황인가?**
    
    - A: 예를 들어, 주문 트랜잭션 도중 예외가 발생해 DB가 롤백됐는데, 그 전에 Kafka에 "주문 완료" 메시지를 이미 보냈다면? MQ 메시지는 이미 컨슈머가 소비해서 알림이 나갔을 수 있고, "그 메시지를 취소"하는 표준적 롤백 메커니즘은 MQ에 존재하지 않는다. 결국 보상 트랜잭션(취소 이벤트)을 별도로 설계해야 한다.
	
- Q: **PGMQ를 쓰면 이 문제가 왜 해결되는가?**
    
    - A: PGMQ는 PostgreSQL 안에 있는 큐이므로, `INSERT INTO notices ...` + `pgmq.send(...)` 를 같은 DB 트랜잭션으로 묶을 수 있다. 롤백되면 두 작업이 함께 취소되므로 "DB는 롤백됐는데 메시지가 나간 상태"가 원천적으로 발생하지 않는다.
	
- Q: **트랜잭션에 묶으면 비동기/배치의 장점이 사라지는 거 아닌가?**
    
    - A: 트랜잭션에 묶이는 건 "이벤트를 기록하는 순간"까지만이다. 실제 알림 발송, 다른 시스템 동기화 등은 여전히 컨슈머가 비동기로 처리한다. "이 이벤트를 확정적으로 남길지"만 동기/원자적이고, 소비는 분리된 워커가 알아서 한다.
	
- Q: **outbox INSERT면 트랜잭션 비용이 하나 더 생기는 거 아닌가?**
    
    - A: "트랜잭션이 하나 더 생기는" 게 아니라, 기존 트랜잭션 안에 INSERT 하나가 추가되는 것이다. 커밋/롤백은 어차피 한 번이고, 쿼리 하나 추가하는 대가로 데이터 일관성을 얻는 트레이드오프다.
	
- Q: **PGMQ는 결국 큐 역할만 하고, 대규모에서는 Kafka가 필요한 거 아닌가?**
    
    - A: 맞다. PGMQ는 소~중규모에서 Redis/Kafka 없이 "DB+큐"를 하나로 가져가게 해주는 도구다. Tembo 벤치마크 기준 초당 30,000건 이상 처리 가능하고, 일반적인 웹 서비스에는 충분하지만, 초대형 스트림 처리(수백 MB/s 이상)에는 전용 Kafka가 더 적합하다.

## 트레이드오프

- **아웃박스 (폴링):**
    
    - 장점: 패턴이 직관적이고, DB만 있으면 구현 가능하며, 어떤 MQ와도 조합 가능
    - 단점: 폴링 주기·락·정리 로직을 직접 설계해야 하고, 폴링 간격만큼 지연 발생
	
- **로그 테일링 (CDC):**
    
    - 장점: 테이블 폴링 없이 WAL 기반으로 모든 변경을 커밋 순서대로 캐치, DB 부하 최소화
    - 단점: Debezium + Kafka Connect 등 CDC 인프라 구성·운영 복잡도 상승
	
- **PGMQ:**
    
    - 장점: 인프라 단순(Postgres 하나), DB 트랜잭션과 자연스럽게 통합, 재시도·데드레터·아카이브를 DB에서 관리
    - 단점: 큐 I/O가 DB 노드에 집중되므로 초대형 규모에서는 병목 가능, 전용 스트림 처리에는 Kafka가 더 적합

### 참고자료

- microservices.io — Transactional Outbox Pattern: https://microservices.io/patterns/data/transactional-outbox.html
- AWS Prescriptive Guidance — 트랜잭션 아웃박스 패턴: https://docs.aws.amazon.com/ko_kr/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html
- Confluent — Understanding the Dual-Write Problem: https://www.confluent.io/blog/dual-write-problem/
- Debezium — Reliable Microservices Data Exchange With the Outbox Pattern: https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/
- Gunnar Morling (Decodable) — Revisiting the Outbox Pattern: https://www.decodable.co/blog/revisiting-the-outbox-pattern
- PGMQ 공식 문서: https://pgmq.github.io/pgmq/latest/
- Tembo — PGMQ Self-Regulating Queue: https://legacy.tembo.io/blog/pgmq-self-regulating-queue/
- 요즘IT — "트랜잭셔널 메시징에도, 그냥 PostgreSQL 쓰세요": https://yozm.wishket.com/magazine/detail/2833/
- Ethan McCue — Just Use Postgres: https://mccue.dev/pages/8-16-24-just-use-postgres