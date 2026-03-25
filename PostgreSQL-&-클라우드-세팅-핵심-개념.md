### 1. PostgreSQL 핵심 개념

**1.  테이블 / 행 / 컬럼**

- **Table**: 데이터 저장 구조
- **Row**: 한 개 데이터
- **Column**: 속성

---

**2. Primary Key (PK)**

- 각 행을 유일하게 식별

```
id SERIALPRIMARYKEY
```

---

**3. Foreign Key (FK)**

- 테이블 간 관계 연결

```
user_idINTREFERENCES users(id)
```

---

**4. Index (인덱스)**

- 검색 속도 개선

```
CREATE INDEX idx_keywordON keywords(keyword);
```

---

**5. Transaction (트랜잭션)**

- 여러 작업을 “하나처럼” 처리

```
BEGIN;
-- 작업
COMMIT;
```

---

**6. 상태 관리 (Queue에서 중요)**

```
pending → processing → done / failed
```

→ PostgreSQL을 Queue처럼 쓰려면 필수 개념

---

- **DML - 데이터 조작**

```sql
-- 공지 저장 (중복이면 무시)
INSERT INTO notices (title, url, posted_at)
VALUES ('장학금 신청 안내', 'https://...', '2025-03-01')
ON CONFLICT (url) DO NOTHING;

-- 키워드로 공지 검색
SELECT * FROM notices
WHERE title ILIKE '%장학금%'   -- 대소문자 무시
ORDER BY posted_at DESC
LIMIT 20;

-- 유저의 키워드 목록 조회
SELECT k.keyword
FROM keywords k
JOIN users u ON k.user_id = u.id
WHERE u.email = 'student@univ.ac.kr';

-- 키워드 삭제
DELETE FROM keywords
WHERE user_id = 1 AND keyword = '등록금';
```

**ON CONFLICT, ILIKE, JOIN, LIMIT / OFFSET**

---

- **알림 매칭 쿼리**

```sql
-- 새 공지와 매칭되는 유저+키워드 한번에 조회
SELECT
  u.id         AS user_id,
  u.fcm_token,
  k.keyword,
  n.title,
  n.url
FROM notices n
JOIN keywords k ON n.title ILIKE '%' || k.keyword || '%'
JOIN users u    ON k.user_id = u.id
WHERE n.created_at > NOW() - INTERVAL '10 minutes';
-- → 이 결과로 FCM 푸시 알림 전송
```

---

- **인덱스 & 성능**

```sql
-- 자주 검색하는 컬럼에 인덱스 추가
CREATE INDEX idx_notices_created  ON notices(created_at DESC);
CREATE INDEX idx_keywords_user_id ON keywords(user_id);

-- 인덱스 사용 여부 확인
EXPLAIN ANALYZE
SELECT * FROM notices ORDER BY created_at DESC LIMIT 20;
```

---

- PSQL 기본 명령어

```sql
-- 접속
psql -U postgres -d mydb

-- 자주 쓰는 메타커맨드
\l          -- 데이터베이스 목록
\dt         -- 테이블 목록
\d notices  -- notices 테이블 구조 보기
\q          -- 종료
```

---

**PostgreSQL 탭** 요약:

- 테이블 설계부터 시작 — `users`, `notices`, `keywords` 3개가 핵심
- **`ON CONFLICT (url) DO NOTHING`** — 공지 중복 저장 방지를 DB 레벨에서 처리
- **`ILIKE '%키워드%' + JOIN`** — 크롤링 후 알림 대상 유저를 뽑는 핵심 쿼리
- **`INTERVAL '10 minutes'`** — 새 공지만 필터링

---

### 2. PostgreSQL 핵심 개념
클라우드 세팅을 위해 알아야 하는 구조

```
사용자(모바일)
   ↓
서버(API)
   ↓
DB(PostgreSQL)
   ↓
크롤러 / Queue Worker
```

👉 클라우드는 이걸 **인터넷 위에 올리는 것**

---

**EC2 - 가상 서버(**크롤러 & 백엔드 실행 환경)

- **인스턴스 타입**: t2.micro (Free Tier) — 학습용으로 충분
- **AMI**: Ubuntu 22.04 LTS 선택 (가장 자료 많음)
- **키 페어**: SSH 접속용 .pem 파일, 절대 분실 금지
- **탄력적 IP**: 고정 IP 할당 (서버 재시작해도 IP 유지)

```sql
# 로컬에서 EC2 SSH 접속
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@<탄력적IP>
```

---

**VPC & 보안 그룹(**네트워크 보안 설정)

- **VPC**: 가상 사설망 — EC2와 RDS를 같은 VPC에 배치
- **Public Subnet**: EC2 배치 (외부 접근 가능)
- **Private Subnet**: RDS 배치 (EC2에서만 접근)
- **보안 그룹**: 방화벽 역할 — 포트별 허용/차단

```sql
-- 보안 그룹 인바운드 규칙 (최소한으로)
SSH (22)    : 내 IP만 허용
HTTP (80)  : 0.0.0.0/0 (전체)
HTTPS (443): 0.0.0.0/0 (전체)
PostgreSQL(5432): EC2 보안그룹 ID만 허용
```

---

**RDS - 관리형 PostgreSQL(**직접 설치 vs 관리형)

- **RDS**: 자동 백업, 패치, 모니터링 — 운영 부담 최소화
- 대안: EC2에 직접 PostgreSQL 설치 (비용 절약, 학습에 더 좋을 수 있음)
- **엔드포인트**: RDS 생성 후 받는 접속 주소 (예:`mydb.xxxxx.rds.amazonaws.com`)
- **파라미터 그룹**: DB 설정값 (시간대 → Asia/Seoul 설정 필수)

```sql
# EC2에서 RDS 접속 확인
psql -h mydb.xxxxx.rds.amazonaws.com \
     -U postgres -d noticedb
```

---

서버 환경 구성 순서

- Ubuntu 패키지 업데이트:`sudo apt update && sudo apt upgrade`
- Python 환경 구성:`python3-pip`,`virtualenv`
- 크롤러 의존성 설치:`requests`,`beautifulsoup4`,`psycopg2-binary`
- 환경변수 관리:`.env`파일로 DB 비밀번호, FCM 키 분리
- 크론탭(crontab)으로 크롤러 5분마다 자동 실행
- Nginx + Gunicorn으로 백엔드 API 서빙

---

FCM 푸시 알림 설정

- Firebase 콘솔에서 프로젝트 생성 → Android/iOS 앱 등록
- 서비스 계정 키 JSON 다운로드 (서버에서 FCM API 호출 시 사용)
- 앱에서 FCM 토큰 발급 → 서버 DB(users.fcm_token)에 저장
- 크롤러가 키워드 매칭 후 해당 유저의 fcm_token으로 알림 전송

---

**클라우드 세팅 탭** 요약:

- **EC2** (Ubuntu t2.micro) → 크롤러 + 백엔드 서버 실행
- **VPC + 보안 그룹** → EC2는 퍼블릭, RDS는 프라이빗 서브넷에 배치, DB 포트(5432)는 외부 차단 필수
- **crontab** → 5분마다 크롤러 자동 실행
- **FCM** → GCP Firebase 프로젝트 필수, fcm_token을 DB에 저장해서 알림 발송