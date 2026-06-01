# 알림 리스트 데이터 저장 방식 도입 ADR 보고서

> **프로젝트:** Cathori
> 
> **작성자:** 이정훈
> 
> **버전:** v1.1
> 
> **작성일:** 2026-06-02
> 
> **상태:** 🟢 검토 완료

---

## 1. 개요 (Background)

사용자가 자신에게 온 알림 목록을 앱 내에서 확인할 수 있는 **알림 리스트 화면** 구현을 앞두고, 알림 수신 기록을 어디에 어떻게 저장할지 결정하기 위한 검토 문서다.

- **현황:** 푸시 알림 발송 파이프라인은 완성되어 있으나(`AlertService` → FCM → 기기), 사용자 기기에 도착한 알림의 **수신 이력은 어디에도 저장되지 않는 상태**다. 
	- 기존 `alert_history` 테이블은 "공지별 발송 성공·실패 이력"이지 "사용자별 수신 기록"이 아니다.
- **검토 계기:** 알림 리스트 화면 구현 시 필요한 데이터를 (A) 앱 로컬에 쌓을지, (B) 백엔드에서 관리할지 검토가 필요했음.
- **목표:** MVP 출시 일정을 맞추면서도, 향후 **읽음 처리·기기 간 동기화·신뢰성** 요구에 대응 가능한 저장 방식 선정.

---

## 2. 후보군 (Candidates)

1. **Option A — AsyncStorage (앱 로컬):** 수신 리스너에서 알림을 잡아 RN AsyncStorage에 저장. 서버 불필요. 구현 빠름.
2. **Option B — PostgreSQL notification_log 테이블 (백엔드):** 발송 시점에 서버가 사용자별 수신 기록을 기존 PostgreSQL에 저장. 앱은 API로 조회.

---

## 3. 상세 비교 (Comparison)

|항목|Option A — AsyncStorage|Option B — PostgreSQL (추천)|
|:--|:--|:--|
|**구현 속도**|⭐⭐⭐⭐⭐ (즉시)|⭐⭐⭐ (테이블·API 추가)|
|**데이터 신뢰성**|⭐⭐ (앱 삭제 시 소멸)|⭐⭐⭐⭐⭐|
|**앱 미설치 중 수신 기록**|❌ 불가|✅ 서버가 발송 시점에 기록|
|**기기 간 동기화**|❌|✅|
|**읽음 처리 확장**|❌ 기기 단독|✅|
|**인프라 추가**|없음|없음 (기존 PostgreSQL)|
|**운영 복잡도**|낮음|낮음|
|**조회 성능 부하**|없음|낮음 (단순 인덱스 조회)|

### 🔍 주요 차이점

- **Option A**는 `addNotificationReceivedListener`에서 알림을 잡아 AsyncStorage에 쌓는 방식이다. 구현이 가장 빠르지만 세 가지 근본 문제가 있다.
    
    1. 앱 삭제·재설치 시 기록 전부 소멸.
    2. 앱이 꺼져 있는 동안 온 알림은 리스너가 안 돌아 기록 자체가 불가능하다.
    3. 읽음 처리 기능을 추가하면 기기 간 동기화가 불가능하다.
	    
- **Option B**는 서버가 알림을 발송하는 시점에 `notification_log` 테이블에 사용자별 수신 기록을 함께 저장하는 방식이다. 앱 상태와 무관하게 서버가 기록하므로 신뢰성이 보장된다. 기존 PostgreSQL에 테이블 하나만 추가하면 되므로 인프라 변경이 없다.

> **조회 부하에 대한 우려:** 
> 
> "알림 리스트를 조회할 때마다 서버를 찌르면 부하가 크지 않을까"라는 우려가 있었다. 그러나 `notification_log` 조회는 아래처럼 **단순 인덱스 조회**로 끝난다. 조인도 없고 집계도 없으므로 대규모 트래픽에서도 부하가 미미하다.
>  
> ```sql
> SELECT * FROM notification_log
> WHERE user_id = ?
> ORDER BY created_at DESC
> LIMIT 20;
> ```
> 
> Cathori 규모(가톨릭대 학부생 대상)에서는 연간 최대 수백만 행 수준으로, 인덱스 조회 기준 수 ms 이내 응답이 보장된다. 추후 트래픽이 증가하더라도 Cathori가 이미 운영 중인 **Redis를 캐시 레이어**로 앞단에 추가하면 된다.

---

## 4. 최종 결정 및 근거 (Decision & Rationale)

### 🏆 선정 결과: **Option B — PostgreSQL notification_log 테이블**

선정된 핵심 이유는 다음과 같다.

1. **신뢰성:** 서버가 발송 시점에 기록하므로 앱 상태(Foreground/Background/Killed)와 무관하게 누락이 없다.
2. **확장성:** 읽음 처리, 알림 유형 필터, 기기 간 동기화 등 후속 기능을 자연스럽게 붙일 수 있다.
3. **인프라 무변경:** 기존 PostgreSQL에 테이블 하나 추가로 끝난다.
4. **조회 부하 없음:** 알림 리스트 쿼리는 단순 인덱스 조회라 서버 부하가 사실상 없다. Option A의 구현 편의성 이점이 유일한 근거였으나, 이 점으로 근본 문제(백그라운드 기록 불가, 재설치 소멸)를 감수하는 것보다 이점이라고 판단했다.

> **Option A 미채택 근거:** 
> - 앱이 Background/Killed 상태일 때`addNotificationReceivedListener`가 실행되지 않아 그 사이에 도착한 알림은 **기록 자체가 불가능하다.** 
> - 기본 알람은 OS가 직접 통제하지만, 기본 설정에서는 알람 발송 후 어플 내에 저장소에 저장되는 트리거 로직까지는 동작되지 않는다.
> - 따라서 구현이 빠른 것 외에 장점이 없어 채택하지 않는다.

### 🗄️ 테이블 설계 (안 예시)

```sql
CREATE TABLE notification_log (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT        NOT NULL REFERENCES users(id),
    notice_id   BIGINT        NOT NULL REFERENCES notices(id),  -- 어떤 공지 알림인지
    is_read     BOOLEAN       NOT NULL DEFAULT FALSE,           -- 읽음 처리용
    created_at  TIMESTAMP     NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_notification_log_user ON notification_log(user_id, created_at DESC);
```

`AlertService.dispatchForNotice()`에서 FCM 발송 성공 후 매칭된 사용자 목록을 `notification_log`에 bulk insert하면 된다. 앱은 `GET /api/notifications` API로 조회하고, `PATCH /api/notifications/{id}/read`로 읽음 처리한다.

구현 UI에 맞춰서 데이터 값을 추가로 넣는다.

---

## 5. 도입 계획 (Action Plan)

- [ ] 백엔드 `notification_log` 테이블 생성 및 인덱스 추가
- [ ] `AlertService.dispatchForNotice()` — FCM 발송 후 수신 대상 사용자 bulk insert
- [ ] `GET /api/notifications`, `PATCH /api/notifications/{id}/read` API 구현
- [ ] RN 알림 리스트 화면 — API 조회 구현
- [ ] 알림 탭 → 해당 공지 상세 이동 (딥링크, `data.noticeId` 활용)

### 🔁 추후 보강 계획

**데이터 보존 기간 관리 (TTL 스케줄러)**

현재는 notification_log를 무기한 보존한다. 추후 "알림은 30일치만 표시" 같은 UX 정책이 생기거나 데이터가 누적되면, Cathori가 이미 사용 중인 `@Scheduled` 패턴으로 정리 스케줄러를 추가한다.

```java
// NotificationCleanupScheduler.java (추후 추가 예정)
@Scheduled(cron = "0 0 3 * * *") // 매일 새벽 3시
public void deleteOldNotifications() {
    notificationLogRepository.deleteOlderThan(LocalDateTime.now().minusDays(30));
}
```

```sql
-- 실행 쿼리
DELETE FROM notification_log
WHERE created_at < NOW() - INTERVAL '30 days';
```

인덱스(`created_at`)가 이미 걸려 있으므로 삭제 쿼리 성능도 문제없다.

**Redis 캐싱 (필요 시)**

트래픽이 증가하면 Cathori가 이미 운영 중인 Redis를 앞단 캐시로 추가한다. 현재 규모에서는 불필요하다.

---

## 6. 참고 자료 (References)

- [Expo — addNotificationReceivedListener](https://docs.expo.dev/versions/latest/sdk/notifications/#addnotificationreceivedlistenerlistener)
- [React Native — AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
- [PostgreSQL — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)