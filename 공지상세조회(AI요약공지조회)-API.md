# 1. 📋 기능정의

사용자는 메인 피드 또는 검색 결과에서 공지 카드를 탭하여 개별 공지의 상세 정보를 조회한다. AI 요약이 아직 생성되지 않은 경우 이 시점에 lazy generation을 트리거한다.

# 2. 🔌 API 설계

### HTTP 메서드 & URL

`GET /api/notices/{id}`

### Path Parameters

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `id` | string | ✅ | 공지 고유 ID |

### Request 예시

```
GET /api/notices/1
```

### Response Body (200 OK)

```json
{
  "id": "1",
  "title": "2026학년도 1학기 국가장학금 신청 안내",
  "sourceType": "MAIN",
  "category": "장학",
  "department": "학생지원팀",
  "url": "https://www.catholic.ac.kr/ko/campuslife/notice.do?id=1",
  "postedAt": "2026-03-28",
  "createdAt": "2026-03-28T09:05:00Z",
  "viewCount": 1241,
  "aiSummary": "• 1차 신청 기간은 4월 15일까지입니다.\n• 소득분위 8구간 이하 학생이 대상입니다.",
  "aiSummaryStatus": "SUCCESS",
  "deadlineAt": "2026-04-15",
  "bodyText": "2026학년도 1학기 국가장학금 신청 안내입니다. 아래 내용을 확인하시기 바랍니다...",
  "imageUrls": ["https://cdn.catholic.ac.kr/images/notice/1_1.jpg"],
  "tags": ["국가장학", "장학금"],
  "isBookmarked": false
}
```

### Response Body (AI 요약 대기/스킵 — 200 OK)

```json
{
  "id": "4",
  "title": "2026-1학기 수강신청 정정 기간 안내",
  "aiSummary": null,
  "aiSummaryStatus": "PENDING",
  "...": "..."
}
```

### Response Body (존재하지 않는 공지 — 404)

```json
{
  "code": "NOTICE_NOT_FOUND",
  "message": "해당 공지를 찾을 수 없습니다"
}
```

# 3. ⚙️ 서비스 로직

- ID로 공지 조회
  - 없으면 → `NOTICE_NOT_FOUND` (404)
- 조회수 증가 (`viewCount++`)
- AI 요약 상태 확인 (ERD 기준 허용값: `PENDING` / `SUCCESS` / `SKIPPED` / `FAILED`):
  - `PENDING` → AI 요약 생성 요청 트리거 (비동기). 응답은 PENDING 상태로 반환 → 프론트에서 로딩 표시
  - `SUCCESS` → aiSummary 텍스트 포함 반환 → 프론트에서 bullet list 렌더링
  - `SKIPPED` → 일시 스킵 (백엔드가 일괄 재시도 예정). aiSummary=null → 프론트에서 FAILED와 동일하게 표시
  - `FAILED` → 최종 실패. aiSummary=null → 프론트에서 실패 안내 표시
- `isBookmarked`는 현재 로그인 사용자 기준 → 비로그인 시 `false`
- 목록 API와 달리 `bodyText`, `imageUrls` 필드 포함

# 4. 🗄️ DB 쿼리 (쿼리는 참고만)

```sql
-- 공지 조회
SELECT n.*, 
       CASE WHEN b.id IS NOT NULL THEN true ELSE false END AS is_bookmarked
FROM notice n
LEFT JOIN bookmark b ON b.notice_id = n.id AND b.user_id = :userId
WHERE n.id = :noticeId;

-- 조회수 증가 (동시성 고려 시 UPDATE ... SET view_count = view_count + 1)
UPDATE notice SET view_count = view_count + 1 WHERE id = :noticeId;
```

# 5. 🔍 구현 상세

### 프론트엔드 연동 (현재 Mock)

```typescript
// 현재: getMockNoticeById(id) → MOCK_NOTICES.find()
// 전환: axios.get(`/api/notices/${id}`) → Notice
```

### AI 요약 lazy generation 흐름

```
클라이언트 GET /api/notices/{id}
  → 백엔드: aiSummaryStatus 확인
  → PENDING → pgmq에 요약 생성 메시지 발행 → 응답: { aiSummaryStatus: "PROCESSING" }
  → 프론트: 로딩 UI 표시, 일정 시간 후 재조회 (TanStack Query refetchInterval)
  → 다음 조회 시 DONE/FAILED 상태 반환
```

### 주의사항

- **`id` 타입은 `string`으로 내려줄 것**: ERD 기준 `bigint`이나, JavaScript의 `Number.MAX_SAFE_INTEGER`(2^53-1) 초과 시 정밀도 손실 문제가 있음. API 응답에서 `string`으로 직렬화해야 프론트에서 안전하게 처리 가능.
- **`ai_summary_status` 허용값**: `PENDING` / `SUCCESS` / `SKIPPED` / `FAILED` (ERD 기준). 프론트 타입도 이 4가지로 맞춰야 함.
- AI 요약은 crawl 시점에 생성하지 않음 (lazy generation + cache 정책)
- 조회수 증가는 같은 사용자의 반복 조회도 카운트 (추후 중복 방지 로직 고려)
- `bodyText`는 크롤링 원문 텍스트 — HTML 태그 제거 후 저장
