# 공지 상세 조회

> 특정 공지의 상세 정보를 조회합니다. 조회 시 viewCount가 1 증가합니다.
> 

**`GET /api/notices/{noticeId}`**

- 인증 필요: O

### 경로 파라미터

| 파라미터 | 타입 | 설명 |
| --- | --- | --- |
| noticeId | Long | 공지 ID |

### 응답 (200 OK)

```json
{
  "noticeId": "1001",
  "category": "장학",
  "title": "[장학] 2024년 2학기 교내 장학금 신청 안내",
  "department": "학생처",
  "publishedAt": "2024-08-01",
  "aiSummary": "[\"교내 장학금 신청 기간은 5/10~5/20입니다\", \"성적 3.0 이상 대상\", \"학생처 방문 접수\"]",
  "aiSummaryStatus": "SUCCESS",
  "url": "https://university.ac.kr/notice/1001",
  "isBookmarked": true,
  "dDay": 7,
  "viewCount": 343,
  "tags": ["장학금"],
  "deadlineAt": "2024-08-08"
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| noticeId | String | 공지 ID |
| category | String | 공지 카테고리 (학과 공지인 경우 null) |
| title | String | 공지 제목 |
| department | String | 발행 부서 |
| publishedAt | LocalDate | 게시일 |
| aiSummary | String | AI 요약 bullet 목록을 직렬화한 JSON 배열 문자열 (예: `["내용1","내용2"]`, aiSummaryStatus가 SUCCESS일 때만 값 존재, 나머지는 null) |
| aiSummaryStatus | String | AI 요약 상태 (`PENDING` / `SUCCESS` / `FAILED`) |
| url | String | 원문 URL |
| isBookmarked | boolean | 북마크 여부 |
| dDay | Integer | D-Day (null=마감없음) |
| viewCount | Long | 조회수 (이 요청으로 1 증가된 값) |
| tags | List<String> | 사용자의 태그 중 공지 제목과 매칭된 태그명 |
| deadlineAt | String | 마감일 (`yyyy-MM-dd`, 없으면 null) |

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 401 | - | - | JWT 토큰 없음 또는 만료 |
| 404 | `NOTICE_NOT_FOUND` | 존재하지 않는 공지입니다 | 해당 ID의 공지 없음 |