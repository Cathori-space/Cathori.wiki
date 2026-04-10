<html>
<body>
<!--StartFragment--><hr>

# <h1>Cathori ERD 명세서

<br>

<blockquote>
<p><strong>작성일: 2026-04-09</strong></p>
</blockquote>
<hr>
<img width="1182" height="849" alt="image" src="https://github.com/user-attachments/assets/f863d8b1-54e5-47b6-8bc6-a57995ba4f2d" />
<h2>1. users</h2>
<h3>개요</h3>

> 💡서비스에 가입한 사용자 정보를 저장하는 테이블.</p>

<h3>사용 맥락</h3>
<ul>
<li>회원가입 시 <code>이메일</code>, <code>비밀번호</code>, <code>학과</code>, <code>학년</code>, <code>재학상태</code>를 수집해 저장한다.</li>
<li>로그인 시 email + password로 사용자를 식별한다.</li>
<li>알림 발송 시 device_token을 참조해 사용자 기기로 푸시 알림을 전송한다.</li>
<li>user_tag, alert_history 테이블에서 user_id로 이 테이블을 참조한다.</li>
</ul>
<h3>컬럼 명세</h3>

컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명
-- | -- | -- | -- | -- | --
id | bigint | PK | Y | - | 사용자 고유 식별자
email | varchar(100) | - | Y | - | 가톨릭대 이메일. 로그인 ID로 사용
password | varchar(255) | - | Y | - | 해시 처리된 비밀번호
department | varchar(30) | - | Y | - | 사용자 학과
grade | int | - | Y | - | 학년 (1~4)
enrollment_status | varchar(10) | - | Y | - | 재학 상태. 허용값: 재학 / 휴학
device_token | varchar(255) | - | N | NULL | 푸시 알림 발송용 기기 토큰. 앱 실행 후 알림 권한 허용 시점에 등록
created_at | timestamp | - | Y | now() | 계정 생성 시각


<h3>제약조건</h3>
<ul>
<li>user_id + notice_id: UNIQUE (동일 사용자에게 동일 공지 중복 발송 방지)</li>
<li>status: 허용값 SUCCESS / FAILED</li>
</ul>
<!-- notionvc: f82a873f-34f2-4a80-98d7-504b07b7d3c7 --><!--EndFragment-->
</body>
</html>---

> **작성일: 2026-04-09**
> 

---

![image.png](attachment:0cfc1269-af06-475b-bc78-6ea0c761b63c:image.png)

## 1. users

### 개요


> 💡서비스에 가입한 사용자 정보를 저장하는 테이블.



### 사용 맥락

- 회원가입 시 `이메일`, `비밀번호`, `학과`, `학년`, `재학상태`를 수집해 저장한다.
- 로그인 시 email + password로 사용자를 식별한다.
- 알림 발송 시 device_token을 참조해 사용자 기기로 푸시 알림을 전송한다.
- user_tag, alert_history 테이블에서 user_id로 이 테이블을 참조한다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 사용자 고유 식별자 |
| email | varchar(100) | - | Y | - | 가톨릭대 이메일. 로그인 ID로 사용 |
| password | varchar(255) | - | Y | - | 해시 처리된 비밀번호 |
| department | varchar(30) | - | Y | - | 사용자 학과 |
| grade | int | - | Y | - | 학년 (1~4) |
| enrollment_status | varchar(10) | - | Y | - | 재학 상태. 허용값: 재학 / 휴학 |
| device_token | varchar(255) | - | N | NULL | 푸시 알림 발송용 기기 토큰. 앱 실행 후 알림 권한 허용 시점에 등록 |
| created_at | timestamp | - | Y | now() | 계정 생성 시각 |

### 제약조건

- email: UNIQUE (중복 가입 방지)
- enrollment_status: 허용값 재학 / 휴학

---

## 2. user_tag

### 개요

> 💡사용자가 직접 생성한 태그를 저장하는 테이블.


### 사용 맥락

- 사용자가 앱에서 태그 텍스트를 입력하면 해당 사용자의 user_id와 함께 저장된다.
- 새 공지가 크롤링되면 알림 발송 스케줄러가 user_tag.name과 공지 제목을 대조해 매칭 여부를 판단한다.
- 매칭된 사용자에게만 푸시 알림을 발송한다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 태그 고유 식별자 |
| user_id | bigint | FK | Y | - | 태그를 생성한 사용자. [[users.id](http://users.id/)](http://users.id/) 참조 |
| name | varchar (20) | - | Y | - | 사용자가 입력한 태그 텍스트. 공지 제목 매칭에 사용 |
| created_at | timestamp | - | Y | now() | 태그 생성 시각 |

### 제약조건

- user_id + name: UNIQUE (동일 사용자가 같은 태그를 중복 생성 방지)

---

## 3. notice

### 개요


> 💡 크롤링을 통해 수집한 공지사항 데이터를 저장하는 테이블.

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
| title | varchar(50) | - | Y | - | 공지 제목. 태그 매칭 대상 |
| ai_summary | text |  | Y |  | AI 요약 결과물 |
| department | varchar(30) | - | Y | - | 공지를 등록한 부서명 |
| posted_at | timestamp | - | Y | - | 공지 원문 등록일 |
| url | varchar(500) | - | Y | - | 공지 원문 링크. href 전체를 저장 |
| created_at | timestamp | - | Y | now() | DB 저장 시각 |

### 제약조건

- source_type + source_id + article_no: UNIQUE (사이트 간 article_no 충돌 방지)
- source_type: 허용값 MAIN / DEPARTMENT
- category: 허용값 일반 / 학사 / 장학 / 취창업

---

## 4. alert_history

### 개요


> 💡사용자에게 발송된 알림 이력을 저장하는 테이블.


### 사용 맥락

- 알림 발송 스케줄러가 사용자에게 푸시 알림을 발송할 때마다 이 테이블에 행이 추가된다.
- 발송 성공/실패 여부를 status로 기록해 재시도 로직의 기준으로 활용한다.
- 사용자가 앱에서 사용자 태그를 클릭했을 때 보여주는 공지 리스트는 이 테이블을 기반으로 조회한다.
- 동일한 사용자에게 동일한 공지가 중복 발송되는 것을 방지하는 기준으로 활용한다.

### 컬럼 명세

| 컬럼명 | 타입 | PK/FK | NOT NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| id | bigint | PK | Y | - | 알림 이력 고유 식별자 |
| user_id | bigint | FK | Y | - | 알림을 수신한 사용자. [[users.id](http://users.id/)](http://users.id/) 참조 |
| notice_id | bigint | FK | Y | - | 발송된 공지. [[notice.id](http://notice.id/)](http://notice.id/) 참조 |
| status | varchar(20) | - | Y | - | 발송 결과. 허용값: SUCCESS / FAILED |
| created_at | timestamp | - | Y | now() | 알림 발송 시각 |

### 제약조건

- user_id + notice_id: UNIQUE (동일 사용자에게 동일 공지 중복 발송 방지)
- status: 허용값 SUCCESS / FAILED