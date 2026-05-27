# 이메일 인증번호 발송

> 회원가입 전 이메일 인증 코드를 발송합니다.
> 

**`POST /api/auth/email/send`**

- 인증 필요: X (공개)

### 요청

```json
{
  "email": "example@catholic.ac.kr"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| email | String | Y | 유효한 이메일 형식 |

### 응답 (200 OK)

```json
{
  "email": "example@catholic.ac.kr"
}
```

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 400 | `INVALID_INPUT` | - | email 빈 값 또는 이메일 형식 오류 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류가 발생했습니다 | SMTP 발송 실패 |

---

# 이메일 인증번호 검증

> 발송된 인증 코드를 검증합니다.
> 

**`POST /api/auth/email/verify`**

- 인증 필요: X (공개)

### 요청

```json
{
  "email": "example@catholic.ac.kr",
  "code": "123456"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| email | String | Y | 인증 코드를 수신한 이메일 |
| code | String | Y | 이메일로 수신한 인증 코드 |

### 응답 (200 OK)

```json
{
  "email": "example@catholic.ac.kr"
}
```

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 400 | `INVALID_INPUT` | - | email·code 빈 값 또는 이메일 형식 오류 |
| 400 | `USER_VERIFY_CODE_EXPIRED` | 인증번호가 만료되었습니다 | 미발송 이메일이거나 3분 초과 |
| 400 | `USER_INVALID_VERIFY_CODE` | 인증번호가 올바르지 않습니다 | 코드 불일치 |