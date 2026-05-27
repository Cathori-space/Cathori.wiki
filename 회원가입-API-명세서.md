# 회원가입

> 이메일 인증 완료 후 회원가입을 진행합니다.
> 

**`POST /api/auth/register`**

- 인증 필요: X (공개, 단 이메일 인증 선행 필요)

### 요청

```json
{
  "email": "example@university.ac.kr",
  "password": "password123",
  "major1": "컴퓨터공학과",
  "major2": "수학과",
  "grade": 2,
  "status": "재학"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| email | String | Y | 이메일 인증이 완료된 이메일 |
| password | String | Y | 비밀번호 |
| major1 | String | Y | 주전공 |
| major2 | String | N | 복수/부전공 (없으면 null) |
| grade | int | Y | 학년 (1~4) |
| status | String | Y | 재학 상태 (재학 / 휴학) |

### 응답 (201 Created)

```json
{
  "userId": 1,
  "email": "example@catholic.ac.kr"
}
```

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 400 | `INVALID_INPUT` | - | 유효성 검사 실패 (빈 값, grade 범위 오류 등) |
| 400 | `USER_INVALID_MAJOR` | 존재하지 않는 학과입니다 | major1이 없는 학과명 |
| 403 | `USER_NOT_VERIFIED` | 이메일 인증이 완료되지 않았습니다 | 이메일 미인증 상태 |
| 409 | `USER_EMAIL_DUPLICATE` | 이미 사용중인 이메일입니다 | 중복 이메일 |