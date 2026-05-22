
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
    "title": "2026-1학기 국가장학금 신청 안내"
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