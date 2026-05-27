# 로그인

> 이메일/비밀번호로 로그인하고 JWT 토큰을 발급받습니다.
> 

**`POST /api/auth/login`**

- 인증 필요: X (공개)

### 요청

```json
{
  "email": "example@catholic.ac.kr",
  "password": "password123"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| email | String | Y | 가입된 이메일 |
| password | String | Y | 비밀번호 |

### 응답 (200 OK)

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
  "userId": 1,
  "email": "example@ucatholic.ac.kr",
  "major": "컴퓨터공학과",
  "secondMajor": "경영학과",
  "grade": 2,
  "enrollmentStatus": "재학",
  "tags": [
    { "tagId": 1, "tagName": "장학금" },
    { "tagId": 2, "tagName": "취업" }
  ]
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| accessToken | String | API 요청에 사용할 JWT (1시간) |
| refreshToken | String | 토큰 갱신용 JWT (30일) |
| userId | Long | 사용자 ID |
| email | String | 이메일 |
| major | String | 주전공 |
| secondMajor | String | 복수/부전공 (없으면 null) |
| grade | int | 학년 |
| enrollmentStatus | String | 재학 상태 |
| tags | List | 사용자가 만든 소분류 태그 목록 (하위 필드는 위 JSON 참고) |

### 예외 응답

| HTTP Status | Code | Message | 원인 |
| --- | --- | --- | --- |
| 400 | `INVALID_INPUT` | - | email·password 빈 값 또는 이메일 형식 오류 |
| 401 | `USER_INVALID_PASSWORD` | 비밀번호가 올바르지 않습니다 | 비밀번호 불일치 |
| 404 | `USER_NOT_FOUND` | 존재하지 않는 사용자입니다 | 미가입 이메일 |