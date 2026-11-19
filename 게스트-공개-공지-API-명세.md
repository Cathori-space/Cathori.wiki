# 게스트 공개 공지 API 명세

로그인 없이 학교 공통 공지를 조회하는 API입니다. 이 문서는 공개 범위와 관련 코드의 위치를 안내합니다. 상세 필드 설명·예시는 Swagger와 공개 DTO의 `@Schema`, 접근 정책의 기대 결과는 통합 테스트를 기준으로 확인합니다.

## API 경로

| 메서드 | 경로 | 용도 |
| --- | --- | --- |
| GET | `/api/public/notices` | 학교 공통 공지 피드 |
| GET | `/api/public/notices/search` | 학교 공통 공지 제목 검색 |
| GET | `/api/public/notices/{noticeId}` | 학교 공통 공지 상세 |

## 공개 범위

- 인증 헤더 유무와 관계없이 `MAIN` 공지만 반환합니다. 추가 쿼리 파라미터로 학과·개인 공지까지 범위를 확장할 수 없습니다.
- 북마크 여부·관심 태그·사용자 정보 등 회원별 데이터는 응답에 포함하지 않습니다.
- 공개 조회는 조회수 증가나 AI 요약 생성을 실행하지 않습니다. 저장된 요약은 성공 상태일 때만 반환합니다.
- 상세 조회 대상이 존재하지만 `MAIN`이 아니면 403, 존재하지 않으면 404를 반환합니다. 잘못된 입력은 400으로 처리합니다.
- 공개 경로는 GET만 허용합니다. 기존 `/api/notices/**` 회원 API는 계속 인증이 필요합니다.

## 상세 명세와 검증 위치

| 확인할 내용 | 기준 |
| --- | --- |
| 요청 파라미터·응답 스키마 | 실행 중인 서버의 `/swagger-ui.html`, OpenAPI JSON `/v3/api-docs` |
| 공개 응답 필드 설명·예시 | [공개 DTO](https://github.com/Cathori-space/Cathori/tree/feat/guest-public-notice-http-213/backend/src/main/java/org/cathori/backend/notice/api/dto)의 `PublicNotice*` 레코드 |
| 입력값과 오류 처리 | [PublicNoticeController](https://github.com/Cathori-space/Cathori/blob/feat/guest-public-notice-http-213/backend/src/main/java/org/cathori/backend/notice/api/PublicNoticeController.java), [PublicNoticeExceptionHandler](https://github.com/Cathori-space/Cathori/blob/feat/guest-public-notice-http-213/backend/src/main/java/org/cathori/backend/notice/api/PublicNoticeExceptionHandler.java) |
| 접근 정책과 회원 API 회귀 | [PublicNoticeIntegrationTest](https://github.com/Cathori-space/Cathori/blob/feat/guest-public-notice-http-213/backend/src/test/java/org/cathori/backend/notice/api/PublicNoticeIntegrationTest.java) |

구현·리뷰 기준은 [PR #242](https://github.com/Cathori-space/Cathori/pull/242)입니다. PR 반영 상태와 운영 배포 상태는 별도로 확인합니다.

관련 설계: [[S3-Cathori 게스트 모드 ADR 보고서 v1.0]]
