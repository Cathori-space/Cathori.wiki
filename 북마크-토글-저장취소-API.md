# 북마크 토글

> 공지 북마크를 추가하거나 제거합니다. 이미 북마크된 상태면 제거, 아니면 추가합니다.
> 

**`POST /api/notices/{noticeId}/bookmark`**

- 인증 필요: O

### 경로 파라미터

| 파라미터 | 타입 | 설명 |
| --- | --- | --- |
| noticeId | Long | 공지 ID |

### 응답 (200 OK)

```json
{
  "noticeId": "1001",
  "isBookmarked": true
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| noticeId | String| 공지 ID |
| isBookmarked | boolean | 북마크 추가 여부 (true=추가됨, false=제거됨) |

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 401 | - | - | JWT 토큰 없음 또는 만료 |
| 404 | `NOTICE_NOT_FOUND` | 존재하지 않는 공지입니다 | 해당 ID의 공지 없음 |