# 공지 피드 조회

> 사용자의 전공과 태그를 기반으로 공지 목록을 페이지네이션으로 조회합니다.
> 

**`GET /api/notices`**

- 인증 필요: O

### 요청 쿼리 파라미터

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| category | String | N | - | 학사, 장학, 취창업, 일반 |
| tags | String | N | - | 태그명 필터 (쉼표 구분, 예: `장학금,취업`) |
| page | int | N | 0 | 페이지 번호 (0부터 시작) |
| size | int | N | 20 | 페이지당 항목 수 |

### 응답 (200 OK)

```json
{
  "content": [
    {
      "noticeId": "1001",
      "category": "장학",
      "title": "[장학] 2024년 2학기 교내 장학금 신청 안내",
      "department": "학생처",
      "publishedAt": "2024-08-01",
      "aiSummary": "[\"교내 장학금 신청 기간은 5/10~5/20입니다\", \"성적 3.0 이상 대상\", \"학생처 방문 접수\"]",
      "aiSummaryStatus": "SUCCESS",
      "url": "https://university.ac.kr/notice/1001",
      "dDay": 7,
      "viewCount": 342,
      "isBookmarked": false,
      "tags": ["장학금"],
      "deadlineAt": "2024-08-08"
    }
  ],
  "page": 0,
  "size": 20,
  "hasNext": true
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| content | List | 공지 목록 (하위 필드는 위 JSON 참고) |
| page | int | 현재 페이지 번호 |
| size | int | 요청 페이지 크기 |
| hasNext | boolean | 다음 페이지 존재 여부 |

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 401 | - | - | JWT 토큰 없음 또는 만료 |
| 404 | `USER_NOT_FOUND` | 존재하지 않는 사용자입니다 | 토큰의 사용자가 DB에 없음 |