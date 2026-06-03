---

> **최종 업데이트: 2026-06-03**
> 

---
<img width="991" height="835" alt="image" src="https://github.com/user-attachments/assets/a9f6ae38-bfc9-47ec-b89a-4b377186bb16" />

https://dbdiagram.io/d/cathoirERD-69d78a5880896296845829d5

---

## 1. users

### 개요

> 서비스에 가입한 사용자 정보를 저장하는 테이블.


### 사용 맥락

- 회원가입 시 `이메일`, `비밀번호`, `학과`, `학년`, `재학상태`를 수집해 저장한다.
- 로그인 시 email + password로 사용자를 식별한다.
- 알림 발송 시 device_token을 참조해 사용자 기기로 푸시 알림을 전송한다.
- user_tag, bookmark 테이블에서 user_id로 이 테이블을 참조한다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 사용자 고유 식별자 |
| email | varchar(100) | - | Y | - | 가톨릭대 이메일. 로그인 ID로 사용 |
| password | varchar(255) | - | Y | - | 해시 처리된 비밀번호 |
| major | varchar(30) | - | Y | - | 사용자 제 1전공 |
| second_major | varchar(30) |  | N |  | 사용자 제 2전공 |
| grade | int | - | Y | - | 학년 (1~4) |
| enrollment_status | varchar(10) | - | Y | - | 재학 상태. 허용값: 재학 / 휴학 |
| device_token | varchar(255) | - | N | NULL | 푸시 알림 발송용 기기 토큰. 앱 실행 후 알림 권한 허용 시점에 등록 |
| daily_alert_limit | int | - | Y | 1 | 하루에 받을 수 있는 최대 알림 횟수 |
| created_at | timestamp | - | Y | now() | 계정 생성 시각 |

### 제약조건

- email: UNIQUE (중복 가입 방지)
- enrollment_status: 허용값 재학 / 휴학

---

## 2. refresh_tokens

### 개요


> 로그인 시 발급된 리프레시 토큰을 저장하는 테이블.

### 사용 맥락

- 로그인 성공 시 리프레시 토큰을 발급해 이 테이블에 저장한다.
- 액세스 토큰 재발급(reissue) 요청 시 token 값으로 이 테이블을 조회해 유효성을 검증한다.
- 토큰 재발급 시 기존 토큰을 삭제하고 새 토큰을 발급한다(Rotate).

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 토큰 고유 식별자 |
| user_id | bigint | FK | Y | - | 토큰 소유 사용자. users.id 참조 |
| token | varchar(500) | - | Y | - | 리프레시 토큰 문자열 |
| expires_at | timestamp | - | Y | - | 토큰 만료 시각 |
| created_at | timestamp | - | Y | now() | 토큰 발급 시각 |

### 제약조건

- token: UNIQUE (토큰 값 중복 방지)

---

## 3. user_tag

### 개요

> 사용자가 직접 생성한 태그를 저장하는 테이블.

### 사용 맥락

- 사용자가 앱에서 태그 텍스트를 입력하면 해당 사용자의 user_id와 함께 저장된다.
- 새 공지가 크롤링되면 알림 발송 스케줄러가 user_tag.name과 공지 제목을 대조해 매칭 여부를 판단한다.
- 매칭된 사용자에게만 푸시 알림을 발송한다.
- 사용자가 태그를 삭제하면 해당 행이 삭제되며, 이후 해당 태그로 인한 알림은 발송되지 않는다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 태그 고유 식별자 |
| user_id | bigint | FK | Y | - | 태그를 생성한 사용자. users.id 참조 |
| name | varchar (20) | - | Y | - | 사용자가 입력한 태그 텍스트. 공지 제목 매칭에 사용 |
| created_at | timestamp | - | Y | now() | 태그 생성 시각 |

### 제약조건

- user_id + name: UNIQUE (동일 사용자가 같은 태그를 중복 생성 방지)

---

## 4. notices

### 개요

> 크롤링을 통해 수집한 공지사항 데이터를 저장하는 테이블.


### 사용 맥락

- 크롤링 스케줄러가 주기적으로 가톨릭대 공지 사이트를 수집해 새 공지를 이 테이블에 저장한다.
- 알림 발송 스케줄러가 이 테이블의 새 공지와 user_tag.name을 대조해 매칭 여부를 판단한다.
- 사용자가 앱에서 공지 피드를 조회할 때 이 테이블을 참조한다.
- alert_history 테이블에서 notice_id로 이 테이블을 참조한다.
- 메인 공지와 학과 공지를 단일 테이블로 통합 관리하며, source_type과 source_id로 출처를 구분한다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 공지 고유 식별자 |
| article_no | varchar(20) | - | Y | - | 출처 사이트 내 공지 식별자. 중복 수집 방지에 사용 |
| source_type | varchar(20) | - | Y | - | 공지 출처 타입. 허용값: MAIN / DEPARTMENT |
| source_id | varchar(20) | - | N | NULL | 구체적 출처 식별자. 학과 공지면 학과코드, 메인 공지면 NULL |
| category | varchar(20) | - | Y | - | 공지 분류. 허용값: 일반 / 학사 / 장학 / 취창업 |
| title | varchar(200) | - | Y | - | 공지 제목. 태그 매칭 대상 |
| ai_summary | text | - | N | NULL | AI 요약 결과물 |
| ai_summary_status | varchar(20) | - | Y | PENDING | AI 요약 처리 상태. 허용값: PENDING / SUCCESS / SKIPPED / FAILED |
| department | varchar(30) | - | Y | - | 공지를 등록한 부서명 |
| posted_at | date | - | Y | - | 공지 원문 등록일 |
| deadline_at | date | - | N | NULL | AI가 본문에서 추출한 마감일. D-day 뱃지에 사용 |
| url | varchar(500) | - | Y | - | 공지 원문 링크. href 전체를 저장 |
| view_count | bigint | - | Y | 0 | 앱 내 공지 상세 조회수 |
| body_text | text | - | N | NULL | 공지 본문 텍스트 |
| image_urls_json | text | - | N | NULL | 공지 본문 이미지 URL 목록 (JSON 배열) |
| alert_dispatched | boolean | - | Y | false | 알림 발송 처리 완료 여부. true이면 스케줄러가 해당 공지를 건너뜀 |
| created_at | timestamp | - | Y | now() | DB 저장 시각 |

### 제약조건

- source_type + source_id + article_no: UNIQUE (사이트 간 article_no 충돌 방지)
- source_type: 허용값 MAIN / DEPARTMENT
- category: 허용값 일반 / 학사 / 장학 / 취창업
- ai_summary_status: 허용값 PENDING / SUCCESS / SKIPPED / FAILED

---

## 5. bookmark

### 개요

> 사용자가 북마크한 공지를 저장하는 테이블

### **사용 맥락**

- 사용자가 피드에서 공지를 북마크하면 해당 사용자의 `user_id`와 공지의 `notice_id`를 함께 저장한다.
- 사용자가 북마크 목록을 조회할 때 이 테이블을 참조한다.
- 사용자가 북마크를 해제하면 해당 행이 삭제된다.

### **컬럼 명세**

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 북마크 고유 식별자 |
| user_id | bigint | FK | Y | - | 북마크한 사용자. users.id 참조 |
| notice_id | bigint | FK | Y | - | 북마크된 공지. notices.id 참조 |
| created_at | timestamp | - | Y | now() | 북마크 생성 시각 |

### 제약조건

- user_id + notice_id: UNIQUE (동일 사용자가 같은 공지를 중복 북마크 방지)

---

## 6. alert_history

### 개요

> FCM 알림 발송 이력을 **사용자 × 공지** 단위로 저장하는 테이블.


### 사용 맥락

- 발송 스케줄러가 공지에 매칭된 사용자별로 PENDING 행을 일괄 INSERT한 뒤 FCM 결과에 따라 SUCCESS / FAILED로 업데이트한다.
- 미발송 공지 판단은 이 테이블이 아닌 `notices.alert_dispatched` 플래그로 처리한다.
- `alarm_status=FAILED`이고 `retry_count < 3`인 행이 재시도 스케줄러의 대상이 된다.
- `is_read`는 사용자가 앱 내 알림 목록에서 해당 알림을 읽었는지 여부를 추적한다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 알림 이력 고유 식별자 |
| user_id | bigint | FK | Y | - | 알림 대상 사용자. users.id 참조 |
| notice_id | bigint | FK | Y | - | 알림 대상 공지. notices.id 참조 |
| alarm_status | varchar(10) | - | Y | - | 발송 결과. 허용값: PENDING / SUCCESS / FAILED |
| is_read | boolean | - | Y | false | 사용자의 알림 읽음 여부 |
| retry_count | int | - | Y | 0 | FAILED 건의 재시도 횟수. 최대 3회 |
| created_at | timestamp | - | Y | now() | 최초 이력 생성 시각 |

### 제약조건

- user_id + notice_id: UNIQUE (동일 사용자에게 동일 공지 알림 중복 저장 방지)
- alarm_status: 허용값 PENDING / SUCCESS / FAILED
