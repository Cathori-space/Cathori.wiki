# 알림 이력 조회 API 명세
> 작성일: 2026-06-03
---
### 알림 이력 조회
> 로그인된 사용자의 알림 수신 이력을 최신순으로 조회합니다. 커서 기반 무한스크롤 방식입니다.

**`GET /api/notifications`**
- 인증 필요: O

### 쿼리 파라미터
| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| cursor | Long | N | null | 마지막으로 받은 alert_history.id. null이면 첫 페이지 |
| size | int | N | 20 | 한 번에 조회할 개수 |

### 응답 (200 OK)
```json
{
  "alerts": [
    {
      "alertHistoryId": 77,
      "noticeId": 1042,
      "title": "2026학년도 1학기 국가장학금 신청 안내",
      "matchedTag": "국가장학",
      "deadlineAt": "2026-06-10",
      "isRead": false,
      "createdAt": "2026-06-03T10:52:00"
    }
  ],
  "nextCursor": 38,
  "hasNext": true
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| alerts | List | 알림 카드 목록 |
| nextCursor | Long | 다음 페이지 커서. 다음 페이지 없으면 null |
| hasNext | boolean | 다음 페이지 존재 여부 |

**alerts 각 항목:**
| 필드 | 타입 | 설명 |
|------|------|------|
| alertHistoryId | Long | 알림 이력 ID. 읽음 처리 요청 시 사용 |
| noticeId | Long | 공지 ID. 탭 시 공지 상세로 이동 |
| title | String | 공지 제목 |
| matchedTag | String | 발송 시점 매칭된 태그명 |
| deadlineAt | String | 마감일 YYYY-MM-DD. 없으면 null |
| isRead | boolean | 읽음 여부 |
| createdAt | String | 알림 수신 시각 ISO 8601 |

### 예외 응답
| HTTP Status | Code | Message | 원인 |
|-------------|------|---------|------|
| 401 | - | - | JWT 토큰 없음 또는 만료 |