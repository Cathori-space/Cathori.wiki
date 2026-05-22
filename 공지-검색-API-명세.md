## 4. 공지 검색

### HTTP 메서드 & URL

```
GET /api/notices/search?q=국가장학&page=0&size=10
```

- **Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| q | String | 필수 | 검색 키워드 |
| page | int | 선택 | 기본값 0 |
| size | int | 선택 | 기본값 10 |

### Request Body

없음

### Response Body (200 OK)

```json
{
  "content": [
    {
      "noticeId": 1,
      "category": "장학",
      "title": "2026학년도 1학기 국가장학금 신청 안내",
      "department": "학생지원팀",
      "publishedAt": "2026-03-28",
      "dDay": 3
    }
  ],
  "page": 0,
  "size": 10,
  "hasNext": true
}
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