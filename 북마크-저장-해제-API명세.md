## 1. 북마크 저장/해제

#### HTTP 메서드 & URL

```java
POST /api/notices/{noticeId}/bookmark
```

#### RequestBody

- 없음 (noticeId)

#### Response Body (200 OK — 즐겨찾기 등록 성공)

```json
{
  "noticeId": 20,
  "isBookmarked": true
}
```

#### Response Body (200 OK —  즐겨찾기 해제 성공)

```json
{
  "noticeId": 20,
  "isBookmarked": false
}
```

#### Response Body (존재하지 않는 noticeId)

```json
{
  "code": "NOTICE_NOT_FOUND",
  "message": "존재하지 않는 공지입니다."
}
```

#### Response Body (인증 만료)

```json
{
  "code": "UNAUTHORIZED",
  "message": "인증이 만료되었습니다."
}
```