### 디바이스 토큰 등록/갱신

> 로그인된 사용자의 FCM 디바이스 토큰을 저장합니다. 앱 실행 후 알림 권한 허용 시점에 호출합니다.
>

**`PUT /api/users/device-token`**

- 인증 필요: O

### 요청 바디

```json
{
  "deviceToken": "fcm_device_token_string"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| deviceToken | String | Y | FCM에서 발급된 기기 고유 토큰 |

### 응답 (204 No Content)

응답 바디 없음

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 400 | `INVALID_INPUT` | - | deviceToken이 비어있음 |
| 401 | - | - | JWT 토큰 없음 또는 만료 |
| 404 | `USER_NOT_FOUND` | 존재하지 않는 사용자입니다 | 토큰의 사용자가 DB에 없음 |
