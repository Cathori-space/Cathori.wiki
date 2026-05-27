### 2-2. 공지 검색

> 키워드로 공지를 검색합니다.
> 

**`GET /api/notices/search`**

- 인증 필요: O

### 요청 쿼리 파라미터

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| q | String | Y | - | 검색 키워드 (1~100자, SQL 인젝션 문자 불가) |
| page | int | N | 0 | 페이지 번호 |
| size | int | N | 10 | 페이지당 항목 수 |

> 허용되지 않는 문자: `;` `'` `"` `\` `=` `<` `>`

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
      "dDay": 7,
      "deadlineAt": "2024-08-08"
    }
  ],
  "page": 0,
  "size": 10,
  "hasNext": false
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
| 400 | `INVALID_INPUT` | - | q가 비어있거나, 100자 초과, 허용되지 않는 문자 포함 |
| 401 | - | - | JWT 토큰 없음 또는 만료 |
| 404 | `USER_NOT_FOUND` | 존재하지 않는 사용자입니다 | 토큰의 사용자가 DB에 없음 |