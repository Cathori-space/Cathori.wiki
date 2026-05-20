# 1. 📋 기능정의

사용자는 메인 피드에서 대분류 카테고리(일반/장학/학사/취창업)와 소분류 태그로 필터링된 공지 목록을 최신순으로 조회한다. 페이지네이션을 지원하여 무한 스크롤 UX를 구현한다.

# 2. 🔌 API 설계

### HTTP 메서드 & URL

`GET /api/notices`

### Query Parameters

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `category` | string | ❌ | 대분류 카테고리 (`일반`, `장학`, `학사`, `취창업`). 미전달 시 전체 카테고리. |
| `tags` | string | ❌ | 소분류 태그 (쉼표 구분, e.g. `국가장학,장학금`). 미전달 시 전체 태그. |
| `page` | number | ✅ | 페이지 번호 (1부터 시작) |
| `size` | number | ✅ | 페이지 당 항목 수 (기본값: 20) |

### Request 예시

```
GET /api/notices?category=장학&tags=국가장학&page=1&size=20
```

### Response Body (200 OK)

```json
{
  "content": [
    {
      "id": "1",
      "title": "2026학년도 1학기 국가장학금 신청 안내",
      "sourceType": "MAIN",
      "category": "장학",
      "department": "학생지원팀",
      "url": "https://www.catholic.ac.kr/ko/campuslife/notice.do",
      "postedAt": "2026-03-28",
      "createdAt": "2026-03-28T09:05:00Z",
      "viewCount": 1240,
      "aiSummary": "• 1차 신청 기간은 4월 15일까지입니다.\n• 소득분위 8구간 이하 학생이 대상입니다.",
      "aiSummaryStatus": "SUCCESS",
      "deadlineAt": "2026-04-15",
      "tags": ["국가장학", "장학금"],
      "isBookmarked": false
    }
  ],
  "page": 1,
  "size": 20,
  "totalElements": 42,
  "totalPages": 3,
  "hasNext": true
}
```

### Response Body (결과 없음 — 200 OK)

```json
{
  "content": [],
  "page": 1,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0,
  "hasNext": false
}
```

# 3. ⚙️ 서비스 로직

- category 파라미터가 존재하면 해당 카테고리 필터링
- tags 파라미터가 존재하면 쉼표 분리 후, 각 태그에 대해 OR 조건 필터링
- category와 tags는 **독립적으로 동작** (대분류의 하위가 소분류가 아님)
- 정렬: `postedAt` 기준 최신순 (DESC)
- 페이지네이션: offset-based (`page`, `size`)
- `isBookmarked`는 현재 로그인 사용자 기준 → 비로그인 시 전부 `false`
- `aiSummary`는 lazy generation — 목록에서는 null일 수 있음 (PENDING 상태)

# 4. 🗄️ DB 쿼리 (쿼리는 참고만)

```sql
SELECT n.*, 
       CASE WHEN b.id IS NOT NULL THEN true ELSE false END AS is_bookmarked
FROM notice n
LEFT JOIN bookmark b ON b.notice_id = n.id AND b.user_id = :userId
WHERE (:category IS NULL OR n.category = :category)
  AND (:tags IS NULL OR EXISTS (
    SELECT 1 FROM notice_tag nt 
    JOIN tag t ON t.id = nt.tag_id 
    WHERE nt.notice_id = n.id AND t.name IN (:tagList)
  ))
ORDER BY n.posted_at DESC
LIMIT :size OFFSET (:page - 1) * :size;
```

# 5. 🔍 구현 상세

### 프론트엔드 연동 (현재 Mock)

```typescript
// 현재: getMockNotices(params) → MOCK_NOTICES 필터링
// 전환: axios.get('/api/notices', { params }) → PageResponse<Notice>
```

### 주의사항

- category / tags 둘 다 미전달 시 → 전체 공지 (학교 + 학과) 최신순 정렬
- tags는 사용자 정의 태그가 포함될 수 있으므로, 특정 대분류에 종속시키지 않음
- **`id` 타입은 `string`으로 내려줄 것**: ERD 기준 `bigint`이나, JavaScript의 `Number.MAX_SAFE_INTEGER`(2^53-1) 초과 시 정밀도 손실 문제가 있음. API 응답에서 `string`으로 직렬화해야 안전.
- **`ai_summary_status` 허용값**: `PENDING` / `SUCCESS` / `SKIPPED` / `FAILED` (ERD 기준)
- `aiSummaryStatus`가 `PENDING` / `SKIPPED` / `FAILED`인 공지도 목록에 노출 (요약만 미표시)
