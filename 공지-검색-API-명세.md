
### HTTP 메서드 & URL

```
GET /api/notices/search?q=국가장학
```

- **Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| q | String | 필수 | 검색 키워드 |

### Request Body

없음

### Response Body (200 OK)

```json
[
  {
    "noticeId": 1,
    "category": "장학",
    "title": "2026학년도 1학기 국가장학금 신청 안내",
    "department": "학생지원팀",
    "publishedAt": "2026-03-28",
    "dDay": 3
  },
  {
    "noticeId": 2,
    "category": "학사",
    "title": "성적우수 핵심인재 장학금 지급 규정 변경",
    "department": "교무팀",
    "publishedAt": "2026-03-26",
    "dDay": null
  },
  {
    "noticeId": 3,
    "category": "일반",
    "title": "2026-1학기 장애학생 대상 특별장학금 신청 안내",
    "department": "학생지원팀",
    "publishedAt": "2026-03-23",
    "dDay": null
  }
]
```

### Response Body (q가 공백인 경우)

```json
{
  "code": "INVALID_INPUT",
  "message": "검색어를 입력해주세요"
}
```

### Response Body (인증 만료)

```json
{
  "code": "AUTH_TOKEN_EXPIRED",
  "message": "인증이 만료되었습니다"
}
```