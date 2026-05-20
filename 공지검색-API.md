# 1. 📋 기능정의

사용자는 검색 화면에서 키워드를 입력하여 공지를 검색한다. 제목, 부서명, 태그에 대해 부분 일치 검색을 지원하며, 결과는 페이지네이션으로 제공된다.

# 2. 🔌 API 설계

### HTTP 메서드 & URL

`GET /api/search/notices`

### Query Parameters

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `q` | string | ✅ | 검색 키워드 (최소 1자) |
| `page` | number | ✅ | 페이지 번호 (1부터 시작) |
| `size` | number | ✅ | 페이지 당 항목 수 (기본값: 20) |

### Request 예시

```
GET /api/search/notices?q=장학금&page=1&size=20
```

### Response Body (200 OK — 결과 있음)

```json
{
  "content": [
    {
      "id": "1",
      "title": "2026학년도 1학기 국가장학금 신청 안내",
      "sourceType": "MAIN",
      "category": "장학",
      "department": "학생지원팀",
      "url": "https://www.catholic.ac.kr/ko/campuslife/notice.do?id=1",
      "postedAt": "2026-03-28",
      "createdAt": "2026-03-28T09:05:00Z",
      "viewCount": 1240,
      "aiSummary": "• 1차 신청 기간은 4월 15일까지입니다.\n• 소득분위 8구간 이하 학생이 대상입니다.",
      "aiSummaryStatus": "SUCCESS",
      "deadlineAt": "2026-04-15",
      "tags": ["국가장학", "장학금"],
      "isBookmarked": false
    },
    {
      "id": "3",
      "title": "성적우수 핵심인재 장학금 지급 규정 변경",
      "sourceType": "MAIN",
      "category": "학사",
      "department": "교무팀",
      "url": "https://www.catholic.ac.kr/ko/campuslife/notice.do?id=3",
      "postedAt": "2026-03-26",
      "createdAt": "2026-03-26T11:05:00Z",
      "viewCount": 567,
      "aiSummary": "• 직전 학기 평점 평균 4.0 이상 대상자 중 상위 5% 이내 지급으로 요건이 강화되었습니다.",
      "aiSummaryStatus": "SUCCESS",
      "deadlineAt": "2026-04-09",
      "tags": ["장학금", "성적우수"],
      "isBookmarked": true
    }
  ],
  "page": 1,
  "size": 20,
  "totalElements": 2,
  "totalPages": 1,
  "hasNext": false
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

### Response Body (빈 검색어 — 400 Bad Request)

```json
{
  "code": "INVALID_QUERY",
  "message": "검색어를 입력해주세요"
}
```

# 3. ⚙️ 서비스 로직

- 검색어 `q`의 앞뒤 공백 제거 (trim)
- 빈 문자열이면 → `INVALID_QUERY` (400)
- 검색 대상 필드 (OR 조건):
  1. `notice.title` — 제목 부분 일치 (LIKE '%q%')
  2. `notice.department` — 부서명 부분 일치
  3. `tag.name` — 태그 부분 일치 (notice_tag JOIN)
- 대소문자 무시 (LOWER 함수 적용)
- 정렬: 관련도(매칭 필드 수) > `postedAt` 최신순
- 페이지네이션: offset-based
- 인기 검색어 기능은 MVP에서 제외 (4/16 팀 회의 결정)

# 4. 🗄️ DB 쿼리 (쿼리는 참고만)

```sql
SELECT DISTINCT n.*, 
       CASE WHEN b.id IS NOT NULL THEN true ELSE false END AS is_bookmarked
FROM notice n
LEFT JOIN bookmark b ON b.notice_id = n.id AND b.user_id = :userId
LEFT JOIN notice_tag nt ON nt.notice_id = n.id
LEFT JOIN tag t ON t.id = nt.tag_id
WHERE LOWER(n.title) LIKE LOWER(CONCAT('%', :query, '%'))
   OR LOWER(n.department) LIKE LOWER(CONCAT('%', :query, '%'))
   OR LOWER(t.name) LIKE LOWER(CONCAT('%', :query, '%'))
ORDER BY n.posted_at DESC
LIMIT :size OFFSET (:page - 1) * :size;
```

# 5. 🔍 구현 상세

### 프론트엔드 연동 (현재 Mock)

```typescript
// 현재: getMockSearchNotices({ q, page, size }) → MOCK_NOTICES 필터링
// 전환: axios.get('/api/search/notices', { params: { q, page, size } }) → PageResponse<Notice>
```

### 프론트 디바운스 전략

```typescript
// 프론트에서 300ms 디바운스 적용 → 타이핑 중 불필요한 API 호출 방지
const debouncedQuery = useDebounce(searchText, 300);

const { data } = useQuery({
  queryKey: ['search', debouncedQuery, page],
  queryFn: () => searchNotices({ q: debouncedQuery, page, size: 20 }),
  enabled: debouncedQuery.length > 0, // 빈 검색어 시 요청 안 보냄
});
```

### 주의사항

- **`id` 타입은 `string`으로 내려줄 것**: ERD 기준 `bigint`이나, JavaScript의 `Number.MAX_SAFE_INTEGER`(2^53-1) 초과 시 정밀도 손실 문제가 있음. API 응답에서 `string`으로 직렬화해야 안전.
- **`ai_summary_status` 허용값**: `PENDING` / `SUCCESS` / `SKIPPED` / `FAILED` (ERD 기준)
- 프론트에서 `enabled: q.length > 0`으로 빈 검색어 요청 자체를 차단
- 최근 검색어는 프론트(AsyncStorage)에서 관리 → 백엔드 API 불필요
- 추후 Elasticsearch 도입 시 검색 품질 향상 가능 (현재는 LIKE 기반)
