<html>
<body>
<!--StartFragment--><html><head></head><body><h1>대학교 공지사항 알림 시스템 - Docker 로컬 환경 구축 가이드</h1>
<h2>📋 목차</h2>
<ol>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">시스템 아키텍처</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EC%82%AC%EC%A0%84-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD">사전 요구사항</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B5%AC%EC%A1%B0">프로젝트 구조</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#docker-%EC%84%A4%EC%A0%95">Docker 설정</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95">환경 변수 설정</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EB%B9%8C%EB%93%9C-%EB%B0%8F-%EC%8B%A4%ED%96%89">빌드 및 실행</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%A0%91%EC%86%8D-%EC%A0%95%EB%B3%B4">서비스 접속 정보</a></li>
<li><a href="https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85">트러블슈팅</a></li>
</ol>
<hr>
<h2>🏗️ 시스템 아키텍처</h2>
<p>본 시스템은 다음 컴포넌트로 구성됩니다:</p>
<pre><code>┌─────────────────┐
│  Mobile App     │ ← 푸시 알림 수신
│  (React Native) │
└────────┬────────┘
         │
    ┌────▼─────┐
    │  Nginx   │ ← 리버스 프록시
    └────┬─────┘
         │
    ┌────▼─────────────┐
    │  Backend API     │ ← Spring Boot / Node.js
    │  (REST API)      │
    └────┬─────────────┘
         │
    ┌────▼─────────────┐
    │  Crawler Service │ ← 주기적 크롤링
    │  (Python/Node)   │
    └────┬─────────────┘
         │
┌────────┴────────────┐
│                     │
▼                     ▼
┌──────────┐    ┌──────────┐
│PostgreSQL│    │  Redis   │
│   (DB)   │    │ (Cache)  │
└──────────┘    └──────────┘
</code></pre>
<hr>
<h2>📦 사전 요구사항</h2>
<h3>필수 소프트웨어</h3>
<ul>
<li><strong>Docker</strong>: 20.10 이상</li>
<li><strong>Docker Compose</strong>: 2.0 이상</li>
<li><strong>Git</strong>: 2.30 이상</li>
</ul>
<h3>설치 확인</h3>
<pre><code class="language-bash"># Docker 버전 확인
docker --version

# Docker Compose 버전 확인
docker-compose --version

# Docker 실행 상태 확인
docker info
</code></pre>
<hr>
<h2>📁 프로젝트 구조</h2>
<pre><code>university-notice-system/
├── docker-compose.yml           # Docker Compose 메인 설정
├── .env                         # 환경 변수 설정
├── .env.example                 # 환경 변수 예시 파일
│
├── backend/                     # 백엔드 API 서버
│   ├── Dockerfile
│   ├── src/
│   ├── package.json
│   └── ...
│
├── crawler/                     # 크롤링 서비스
│   ├── Dockerfile
│   ├── src/
│   ├── requirements.txt
│   └── ...
│
├── mobile/                      # 모바일 앱 (선택사항)
│   ├── Dockerfile
│   └── ...
│
├── nginx/                       # Nginx 설정
│   ├── Dockerfile
│   └── nginx.conf
│
├── database/                    # DB 초기화 스크립트
│   └── init.sql
│
└── docs/                        # 문서
    └── DOCKER_SETUP.md
</code></pre>
<hr>
<h2>🐳 Docker 설정</h2>
<h3>1. docker-compose.yml</h3>
<pre><code class="language-yaml">version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: notice_postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME:-notice_db}
      POSTGRES_USER: ${DB_USER:-notice_user}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-notice_password}
      TZ: Asia/Seoul
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - notice_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-notice_user}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: notice_redis
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD:-redis_password}
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - notice_network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Backend API Server
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: notice_backend
    restart: unless-stopped
    environment:
      NODE_ENV: development
      PORT: 3000
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-notice_db}
      DB_USER: ${DB_USER:-notice_user}
      DB_PASSWORD: ${DB_PASSWORD:-notice_password}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD:-redis_password}
      JWT_SECRET: ${JWT_SECRET:-your_jwt_secret_key}
      FCM_SERVER_KEY: ${FCM_SERVER_KEY}
    ports:
      - "3000:3000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./backend:/app
      - /app/node_modules
    networks:
      - notice_network

  # Crawler Service
  crawler:
    build:
      context: ./crawler
      dockerfile: Dockerfile
    container_name: notice_crawler
    restart: unless-stopped
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-notice_db}
      DB_USER: ${DB_USER:-notice_user}
      DB_PASSWORD: ${DB_PASSWORD:-notice_password}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD:-redis_password}
      CRAWL_INTERVAL: ${CRAWL_INTERVAL:-300}  # 5분
      TARGET_URL: ${TARGET_URL:-https://www.university.ac.kr/notice}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      backend:
        condition: service_started
    volumes:
      - ./crawler:/app
      - crawler_logs:/app/logs
    networks:
      - notice_network

  # Nginx Reverse Proxy
  nginx:
    build:
      context: ./nginx
      dockerfile: Dockerfile
    container_name: notice_nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - backend
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    networks:
      - notice_network

volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local
  crawler_logs:
    driver: local

networks:
  notice_network:
    driver: bridge
</code></pre>
<h3>2. Backend Dockerfile</h3>
<pre><code class="language-dockerfile"># backend/Dockerfile
FROM node:18-alpine

# 작업 디렉토리 설정
WORKDIR /app

# 패키지 파일 복사
COPY package*.json ./

# 의존성 설치
RUN npm ci --only=production

# 소스 코드 복사
COPY . .

# 포트 노출
EXPOSE 3000

# 애플리케이션 실행
CMD ["npm", "start"]
</code></pre>
<h3>3. Crawler Dockerfile</h3>
<pre><code class="language-dockerfile"># crawler/Dockerfile
FROM python:3.11-slim

# 작업 디렉토리 설정
WORKDIR /app

# 시스템 패키지 업데이트 및 필요한 패키지 설치
RUN apt-get update &amp;&amp; apt-get install -y \
    gcc \
    &amp;&amp; rm -rf /var/lib/apt/lists/*

# Python 의존성 파일 복사
COPY requirements.txt .

# Python 패키지 설치
RUN pip install --no-cache-dir -r requirements.txt

# 소스 코드 복사
COPY . .

# 로그 디렉토리 생성
RUN mkdir -p /app/logs

# 크롤러 실행
CMD ["python", "src/main.py"]
</code></pre>
<h3>4. Nginx Dockerfile</h3>
<pre><code class="language-dockerfile"># nginx/Dockerfile
FROM nginx:alpine

# Nginx 설정 파일 복사
COPY nginx.conf /etc/nginx/nginx.conf

# 포트 노출
EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
</code></pre>
<h3>5. Nginx 설정 파일</h3>
<pre><code class="language-nginx"># nginx/nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream backend {
        server backend:3000;
    }

    server {
        listen 80;
        server_name localhost;

        client_max_body_size 10M;

        location /api {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
        }

        location /health {
            proxy_pass http://backend/health;
        }
    }
}
</code></pre>
<hr>
<h2>🔐 환경 변수 설정</h2>
<h3>.env.example 파일 생성</h3>
<pre><code class="language-bash"># .env.example

# Database Configuration
DB_NAME=notice_db
DB_USER=notice_user
DB_PASSWORD=your_secure_password_here

# Redis Configuration
REDIS_PASSWORD=your_redis_password_here

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# FCM (Firebase Cloud Messaging) Configuration
FCM_SERVER_KEY=your_fcm_server_key_here

# Crawler Configuration
CRAWL_INTERVAL=300  # 5분 (초 단위)
TARGET_URL=https://www.university.ac.kr/notice

# Application Configuration
NODE_ENV=development
LOG_LEVEL=info
</code></pre>
<h3>.env 파일 생성</h3>
<pre><code class="language-bash"># .env.example 파일을 복사하여 .env 파일 생성
cp .env.example .env

# .env 파일을 편집하여 실제 값으로 변경
nano .env  # 또는 vi, vim 등 선호하는 에디터 사용
</code></pre>
<hr>
<h2>🚀 빌드 및 실행</h2>
<h3>1. 초기 설정</h3>
<pre><code class="language-bash"># 프로젝트 클론
git clone https://github.com/your-repo/university-notice-system.git
cd university-notice-system

# 환경 변수 파일 생성
cp .env.example .env

# .env 파일 수정 (실제 값 입력)
nano .env
</code></pre>
<h3>2. Docker 이미지 빌드</h3>
<pre><code class="language-bash"># 모든 서비스 빌드
docker-compose build

# 특정 서비스만 빌드
docker-compose build backend
docker-compose build crawler
</code></pre>
<h3>3. 컨테이너 실행</h3>
<pre><code class="language-bash"># 모든 서비스 시작 (백그라운드)
docker-compose up -d

# 모든 서비스 시작 (로그 출력)
docker-compose up

# 특정 서비스만 시작
docker-compose up -d postgres redis
</code></pre>
<h3>4. 서비스 상태 확인</h3>
<pre><code class="language-bash"># 실행 중인 컨테이너 확인
docker-compose ps

# 로그 확인
docker-compose logs -f

# 특정 서비스 로그 확인
docker-compose logs -f backend
docker-compose logs -f crawler
</code></pre>
<h3>5. 데이터베이스 초기화</h3>
<pre><code class="language-bash"># PostgreSQL 컨테이너 접속
docker-compose exec postgres psql -U notice_user -d notice_db

# 또는 초기화 스크립트 직접 실행
docker-compose exec postgres psql -U notice_user -d notice_db -f /docker-entrypoint-initdb.d/init.sql
</code></pre>
<hr>
<h2>🌐 서비스 접속 정보</h2>

서비스 | 접속 URL | 포트 | 설명
-- | -- | -- | --
Backend API | http://localhost:3000 | 3000 | REST API 서버
Nginx | http://localhost | 80 | 리버스 프록시
PostgreSQL | localhost:5432 | 5432 | 데이터베이스
Redis | localhost:6379 | 6379 | 캐시 서버


<h3>API 엔드포인트 예시</h3>
<pre><code class="language-bash"># Health Check
curl http://localhost/api/health

# 회원가입
curl -X POST http://localhost/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123","name":"홍길동"}'

# 로그인
curl -X POST http://localhost/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'

# 공지사항 조회
curl http://localhost/api/notices

# 키워드 등록
curl -X POST http://localhost/api/keywords \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"keyword":"장학금"}'
</code></pre>
<hr>
<h2>🛠️ 관리 명령어</h2>
<h3>컨테이너 관리</h3>
<pre><code class="language-bash"># 모든 서비스 중지
docker-compose stop

# 모든 서비스 재시작
docker-compose restart

# 특정 서비스 재시작
docker-compose restart backend

# 컨테이너 삭제 (볼륨 유지)
docker-compose down

# 컨테이너 및 볼륨 모두 삭제
docker-compose down -v
</code></pre>
<h3>로그 관리</h3>
<pre><code class="language-bash"># 실시간 로그 확인 (모든 서비스)
docker-compose logs -f

# 최근 100줄만 확인
docker-compose logs --tail=100

# 특정 시간 이후 로그 확인
docker-compose logs --since 30m
</code></pre>
<h3>데이터베이스 관리</h3>
<pre><code class="language-bash"># PostgreSQL 백업
docker-compose exec postgres pg_dump -U notice_user notice_db &gt; backup.sql

# PostgreSQL 복원
docker-compose exec -T postgres psql -U notice_user notice_db &lt; backup.sql

# Redis 데이터 확인
docker-compose exec redis redis-cli -a redis_password
</code></pre>
<h3>컨테이너 내부 접속</h3>
<pre><code class="language-bash"># Backend 컨테이너 접속
docker-compose exec backend sh

# Crawler 컨테이너 접속
docker-compose exec crawler sh

# PostgreSQL 컨테이너 접속
docker-compose exec postgres bash
</code></pre>
<hr>
<h2>🔧 트러블슈팅</h2>
<h3>1. 포트 충돌 문제</h3>
<p><strong>증상</strong>: <code>port is already allocated</code> 에러 발생</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># 사용 중인 포트 확인 (예: 5432)
lsof -i :5432

# 해당 프로세스 종료 또는 docker-compose.yml에서 포트 변경
# postgres:
#   ports:
#     - "5433:5432"  # 호스트 포트 변경
</code></pre>
<h3>2. 볼륨 권한 문제</h3>
<p><strong>증상</strong>: Permission denied 에러</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># 볼륨 디렉토리 권한 수정
sudo chown -R $USER:$USER ./backend
sudo chown -R $USER:$USER ./crawler

# 또는 Docker 컨테이너 내에서 사용자 ID 맞추기 (Dockerfile 수정)
# USER node (Node.js의 경우)
</code></pre>
<h3>3. 네트워크 연결 문제</h3>
<p><strong>증상</strong>: 서비스 간 통신 불가</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># 네트워크 확인
docker network ls
docker network inspect university-notice-system_notice_network

# 네트워크 재생성
docker-compose down
docker network prune
docker-compose up -d
</code></pre>
<h3>4. 이미지 빌드 실패</h3>
<p><strong>증상</strong>: Docker 이미지 빌드 중 에러</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># 빌드 캐시 없이 재빌드
docker-compose build --no-cache

# 이전 이미지 삭제 후 재빌드
docker-compose down --rmi all
docker-compose build
</code></pre>
<h3>5. 데이터베이스 연결 실패</h3>
<p><strong>증상</strong>: <code>ECONNREFUSED</code> 또는 연결 타임아웃</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># PostgreSQL 상태 확인
docker-compose ps postgres

# 헬스체크 확인
docker inspect notice_postgres | grep Health

# PostgreSQL 로그 확인
docker-compose logs postgres

# 데이터베이스 연결 테스트
docker-compose exec postgres pg_isready -U notice_user
</code></pre>
<h3>6. 크롤러 동작 안 함</h3>
<p><strong>증상</strong>: 공지사항이 수집되지 않음</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># 크롤러 로그 확인
docker-compose logs -f crawler

# 크롤러 수동 실행
docker-compose exec crawler python src/main.py

# 환경 변수 확인
docker-compose exec crawler env | grep CRAWL
</code></pre>
<hr>
<h2>📊 모니터링</h2>
<h3>Docker Stats</h3>
<pre><code class="language-bash"># 리소스 사용량 확인
docker stats

# 특정 컨테이너만 확인
docker stats notice_backend notice_crawler
</code></pre>
<h3>로그 모니터링</h3>
<pre><code class="language-bash"># 모든 서비스 로그 실시간 확인
docker-compose logs -f --tail=50

# 에러만 필터링
docker-compose logs | grep -i error
</code></pre>
<hr>
<h2>🔄 개발 워크플로우</h2>
<h3>1. 코드 변경 후 재시작</h3>
<pre><code class="language-bash"># 변경사항 반영 (백엔드)
docker-compose restart backend

# 재빌드가 필요한 경우
docker-compose up -d --build backend
</code></pre>
<h3>2. 의존성 추가 시</h3>
<pre><code class="language-bash"># 컨테이너 중지
docker-compose stop backend

# 이미지 재빌드
docker-compose build backend

# 컨테이너 재시작
docker-compose up -d backend
</code></pre>
<h3>3. 데이터베이스 마이그레이션</h3>
<pre><code class="language-bash"># 마이그레이션 실행 (예시)
docker-compose exec backend npm run migrate

# 또는 직접 SQL 실행
docker-compose exec postgres psql -U notice_user -d notice_db -f /path/to/migration.sql
</code></pre>
<hr>
<h2>🔒 보안 고려사항</h2>
<ol>
<li>
<p><strong>환경 변수 보안</strong></p>
<ul>
<li><code>.env</code> 파일은 절대 Git에 커밋하지 않기</li>
<li><code>.gitignore</code>에 <code>.env</code> 추가 확인</li>
</ul>
</li>
<li>
<p><strong>비밀번호 변경</strong></p>
<ul>
<li>프로덕션 환경에서는 반드시 강력한 비밀번호 사용</li>
<li>정기적으로 비밀번호 변경</li>
</ul>
</li>
<li>
<p><strong>포트 노출 최소화</strong></p>
<ul>
<li>필요한 포트만 외부에 노출</li>
<li>프로덕션에서는 PostgreSQL, Redis 포트 비공개</li>
</ul>
</li>
<li>
<p><strong>네트워크 격리</strong></p>
<ul>
<li>서비스별 네트워크 분리 고려</li>
<li>불필요한 서비스 간 통신 차단</li>
</ul>
</li>
</ol>
<hr>
<h2>📝 추가 리소스</h2>
<ul>
<li><a href="https://docs.docker.com/">Docker 공식 문서</a></li>
<li><a href="https://docs.docker.com/compose/">Docker Compose 문서</a></li>
<li><a href="https://hub.docker.com/_/postgres">PostgreSQL Docker Hub</a></li>
<li><a href="https://hub.docker.com/_/redis">Redis Docker Hub</a></li>
</ul>
<hr>
<h2>📞 지원</h2>
<p>문제가 발생하거나 질문이 있으시면 다음으로 연락주세요:</p>
<ul>
<li>이메일: support@university-notice.com</li>
<li>이슈 트래커: https://github.com/your-repo/university-notice-system/issues</li>
</ul>
<hr>
<p><strong>최종 업데이트</strong>: 2024-04-15
<strong>문서 버전</strong>: 1.0.0</p></body></html><!--EndFragment-->
</body>
</html># 대학교 공지사항 알림 시스템 - Docker 로컬 환경 구축 가이드

## 📋 목차
1. [[시스템 아키텍처](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](#시스템-아키텍처)
2. [[사전 요구사항](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EC%82%AC%EC%A0%84-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD)](#사전-요구사항)
3. [[프로젝트 구조](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B5%AC%EC%A1%B0)](#프로젝트-구조)
4. [[Docker 설정](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#docker-%EC%84%A4%EC%A0%95)](#docker-설정)
5. [[환경 변수 설정](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95)](#환경-변수-설정)
6. [[빌드 및 실행](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EB%B9%8C%EB%93%9C-%EB%B0%8F-%EC%8B%A4%ED%96%89)](#빌드-및-실행)
7. [[서비스 접속 정보](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%A0%91%EC%86%8D-%EC%A0%95%EB%B3%B4)](#서비스-접속-정보)
8. [[트러블슈팅](https://claude.ai/chat/c17063d2-1afe-4b53-a4d3-5573d8a1e3c3#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](#트러블슈팅)

---

## 🏗️ 시스템 아키텍처

본 시스템은 다음 컴포넌트로 구성됩니다:

```
┌─────────────────┐
│  Mobile App     │ ← 푸시 알림 수신
│  (React Native) │
└────────┬────────┘
         │
    ┌────▼─────┐
    │  Nginx   │ ← 리버스 프록시
    └────┬─────┘
         │
    ┌────▼─────────────┐
    │  Backend API     │ ← Spring Boot / Node.js
    │  (REST API)      │
    └────┬─────────────┘
         │
    ┌────▼─────────────┐
    │  Crawler Service │ ← 주기적 크롤링
    │  (Python/Node)   │
    └────┬─────────────┘
         │
┌────────┴────────────┐
│                     │
▼                     ▼
┌──────────┐    ┌──────────┐
│PostgreSQL│    │  Redis   │
│   (DB)   │    │ (Cache)  │
└──────────┘    └──────────┘
```

---

## 📦 사전 요구사항

### 필수 소프트웨어
- **Docker**: 20.10 이상
- **Docker Compose**: 2.0 이상
- **Git**: 2.30 이상

### 설치 확인
```bash
# Docker 버전 확인
docker --version

# Docker Compose 버전 확인
docker-compose --version

# Docker 실행 상태 확인
docker info
```

---

## 📁 프로젝트 구조

```
university-notice-system/
├── docker-compose.yml           # Docker Compose 메인 설정
├── .env                         # 환경 변수 설정
├── .env.example                 # 환경 변수 예시 파일
│
├── backend/                     # 백엔드 API 서버
│   ├── Dockerfile
│   ├── src/
│   ├── package.json
│   └── ...
│
├── crawler/                     # 크롤링 서비스
│   ├── Dockerfile
│   ├── src/
│   ├── requirements.txt
│   └── ...
│
├── mobile/                      # 모바일 앱 (선택사항)
│   ├── Dockerfile
│   └── ...
│
├── nginx/                       # Nginx 설정
│   ├── Dockerfile
│   └── nginx.conf
│
├── database/                    # DB 초기화 스크립트
│   └── init.sql
│
└── docs/                        # 문서
    └── DOCKER_SETUP.md
```

---

## 🐳 Docker 설정

### 1. docker-compose.yml

```yaml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: notice_postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME:-notice_db}
      POSTGRES_USER: ${DB_USER:-notice_user}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-notice_password}
      TZ: Asia/Seoul
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - notice_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-notice_user}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: notice_redis
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD:-redis_password}
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - notice_network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Backend API Server
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: notice_backend
    restart: unless-stopped
    environment:
      NODE_ENV: development
      PORT: 3000
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-notice_db}
      DB_USER: ${DB_USER:-notice_user}
      DB_PASSWORD: ${DB_PASSWORD:-notice_password}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD:-redis_password}
      JWT_SECRET: ${JWT_SECRET:-your_jwt_secret_key}
      FCM_SERVER_KEY: ${FCM_SERVER_KEY}
    ports:
      - "3000:3000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./backend:/app
      - /app/node_modules
    networks:
      - notice_network

  # Crawler Service
  crawler:
    build:
      context: ./crawler
      dockerfile: Dockerfile
    container_name: notice_crawler
    restart: unless-stopped
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-notice_db}
      DB_USER: ${DB_USER:-notice_user}
      DB_PASSWORD: ${DB_PASSWORD:-notice_password}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD:-redis_password}
      CRAWL_INTERVAL: ${CRAWL_INTERVAL:-300}  # 5분
      TARGET_URL: ${TARGET_URL:-https://www.university.ac.kr/notice}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      backend:
        condition: service_started
    volumes:
      - ./crawler:/app
      - crawler_logs:/app/logs
    networks:
      - notice_network

  # Nginx Reverse Proxy
  nginx:
    build:
      context: ./nginx
      dockerfile: Dockerfile
    container_name: notice_nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - backend
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    networks:
      - notice_network

volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local
  crawler_logs:
    driver: local

networks:
  notice_network:
    driver: bridge
```

### 2. Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM node:18-alpine

# 작업 디렉토리 설정
WORKDIR /app

# 패키지 파일 복사
COPY package*.json ./

# 의존성 설치
RUN npm ci --only=production

# 소스 코드 복사
COPY . .

# 포트 노출
EXPOSE 3000

# 애플리케이션 실행
CMD ["npm", "start"]
```

### 3. Crawler Dockerfile

```dockerfile
# crawler/Dockerfile
FROM python:3.11-slim

# 작업 디렉토리 설정
WORKDIR /app

# 시스템 패키지 업데이트 및 필요한 패키지 설치
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Python 의존성 파일 복사
COPY requirements.txt .

# Python 패키지 설치
RUN pip install --no-cache-dir -r requirements.txt

# 소스 코드 복사
COPY . .

# 로그 디렉토리 생성
RUN mkdir -p /app/logs

# 크롤러 실행
CMD ["python", "src/main.py"]
```

### 4. Nginx Dockerfile

```dockerfile
# nginx/Dockerfile
FROM nginx:alpine

# Nginx 설정 파일 복사
COPY nginx.conf /etc/nginx/nginx.conf

# 포트 노출
EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
```

### 5. Nginx 설정 파일

```nginx
# nginx/nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream backend {
        server backend:3000;
    }

    server {
        listen 80;
        server_name localhost;

        client_max_body_size 10M;

        location /api {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
        }

        location /health {
            proxy_pass http://backend/health;
        }
    }
}
```

---

## 🔐 환경 변수 설정

### .env.example 파일 생성

```bash
# .env.example

# Database Configuration
DB_NAME=notice_db
DB_USER=notice_user
DB_PASSWORD=your_secure_password_here

# Redis Configuration
REDIS_PASSWORD=your_redis_password_here

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# FCM (Firebase Cloud Messaging) Configuration
FCM_SERVER_KEY=your_fcm_server_key_here

# Crawler Configuration
CRAWL_INTERVAL=300  # 5분 (초 단위)
TARGET_URL=https://www.university.ac.kr/notice

# Application Configuration
NODE_ENV=development
LOG_LEVEL=info
```

### .env 파일 생성

```bash
# .env.example 파일을 복사하여 .env 파일 생성
cp .env.example .env

# .env 파일을 편집하여 실제 값으로 변경
nano .env  # 또는 vi, vim 등 선호하는 에디터 사용
```

---

## 🚀 빌드 및 실행

### 1. 초기 설정

```bash
# 프로젝트 클론
git clone https://github.com/your-repo/university-notice-system.git
cd university-notice-system

# 환경 변수 파일 생성
cp .env.example .env

# .env 파일 수정 (실제 값 입력)
nano .env
```

### 2. Docker 이미지 빌드

```bash
# 모든 서비스 빌드
docker-compose build

# 특정 서비스만 빌드
docker-compose build backend
docker-compose build crawler
```

### 3. 컨테이너 실행

```bash
# 모든 서비스 시작 (백그라운드)
docker-compose up -d

# 모든 서비스 시작 (로그 출력)
docker-compose up

# 특정 서비스만 시작
docker-compose up -d postgres redis
```

### 4. 서비스 상태 확인

```bash
# 실행 중인 컨테이너 확인
docker-compose ps

# 로그 확인
docker-compose logs -f

# 특정 서비스 로그 확인
docker-compose logs -f backend
docker-compose logs -f crawler
```

### 5. 데이터베이스 초기화

```bash
# PostgreSQL 컨테이너 접속
docker-compose exec postgres psql -U notice_user -d notice_db

# 또는 초기화 스크립트 직접 실행
docker-compose exec postgres psql -U notice_user -d notice_db -f /docker-entrypoint-initdb.d/init.sql
```

---

## 🌐 서비스 접속 정보

| 서비스 | 접속 URL | 포트 | 설명 |
|--------|---------|------|------|
| Backend API | http://localhost:3000 | 3000 | REST API 서버 |
| Nginx | http://localhost | 80 | 리버스 프록시 |
| PostgreSQL | localhost:5432 | 5432 | 데이터베이스 |
| Redis | localhost:6379 | 6379 | 캐시 서버 |

### API 엔드포인트 예시

```bash
# Health Check
curl http://localhost/api/health

# 회원가입
curl -X POST http://localhost/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123","name":"홍길동"}'

# 로그인
curl -X POST http://localhost/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'

# 공지사항 조회
curl http://localhost/api/notices

# 키워드 등록
curl -X POST http://localhost/api/keywords \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"keyword":"장학금"}'
```

---

## 🛠️ 관리 명령어

### 컨테이너 관리

```bash
# 모든 서비스 중지
docker-compose stop

# 모든 서비스 재시작
docker-compose restart

# 특정 서비스 재시작
docker-compose restart backend

# 컨테이너 삭제 (볼륨 유지)
docker-compose down

# 컨테이너 및 볼륨 모두 삭제
docker-compose down -v
```

### 로그 관리

```bash
# 실시간 로그 확인 (모든 서비스)
docker-compose logs -f

# 최근 100줄만 확인
docker-compose logs --tail=100

# 특정 시간 이후 로그 확인
docker-compose logs --since 30m
```

### 데이터베이스 관리

```bash
# PostgreSQL 백업
docker-compose exec postgres pg_dump -U notice_user notice_db > backup.sql

# PostgreSQL 복원
docker-compose exec -T postgres psql -U notice_user notice_db < backup.sql

# Redis 데이터 확인
docker-compose exec redis redis-cli -a redis_password
```

### 컨테이너 내부 접속

```bash
# Backend 컨테이너 접속
docker-compose exec backend sh

# Crawler 컨테이너 접속
docker-compose exec crawler sh

# PostgreSQL 컨테이너 접속
docker-compose exec postgres bash
```

---

## 🔧 트러블슈팅

### 1. 포트 충돌 문제

**증상**: `port is already allocated` 에러 발생

**해결방법**:
```bash
# 사용 중인 포트 확인 (예: 5432)
lsof -i :5432

# 해당 프로세스 종료 또는 docker-compose.yml에서 포트 변경
# postgres:
#   ports:
#     - "5433:5432"  # 호스트 포트 변경
```

### 2. 볼륨 권한 문제

**증상**: Permission denied 에러

**해결방법**:
```bash
# 볼륨 디렉토리 권한 수정
sudo chown -R $USER:$USER ./backend
sudo chown -R $USER:$USER ./crawler

# 또는 Docker 컨테이너 내에서 사용자 ID 맞추기 (Dockerfile 수정)
# USER node (Node.js의 경우)
```

### 3. 네트워크 연결 문제

**증상**: 서비스 간 통신 불가

**해결방법**:
```bash
# 네트워크 확인
docker network ls
docker network inspect university-notice-system_notice_network

# 네트워크 재생성
docker-compose down
docker network prune
docker-compose up -d
```

### 4. 이미지 빌드 실패

**증상**: Docker 이미지 빌드 중 에러

**해결방법**:
```bash
# 빌드 캐시 없이 재빌드
docker-compose build --no-cache

# 이전 이미지 삭제 후 재빌드
docker-compose down --rmi all
docker-compose build
```

### 5. 데이터베이스 연결 실패

**증상**: `ECONNREFUSED` 또는 연결 타임아웃

**해결방법**:
```bash
# PostgreSQL 상태 확인
docker-compose ps postgres

# 헬스체크 확인
docker inspect notice_postgres | grep Health

# PostgreSQL 로그 확인
docker-compose logs postgres

# 데이터베이스 연결 테스트
docker-compose exec postgres pg_isready -U notice_user
```

### 6. 크롤러 동작 안 함

**증상**: 공지사항이 수집되지 않음

**해결방법**:
```bash
# 크롤러 로그 확인
docker-compose logs -f crawler

# 크롤러 수동 실행
docker-compose exec crawler python src/main.py

# 환경 변수 확인
docker-compose exec crawler env | grep CRAWL
```

---

## 📊 모니터링

### Docker Stats

```bash
# 리소스 사용량 확인
docker stats

# 특정 컨테이너만 확인
docker stats notice_backend notice_crawler
```

### 로그 모니터링

```bash
# 모든 서비스 로그 실시간 확인
docker-compose logs -f --tail=50

# 에러만 필터링
docker-compose logs | grep -i error
```

---

## 🔄 개발 워크플로우

### 1. 코드 변경 후 재시작

```bash
# 변경사항 반영 (백엔드)
docker-compose restart backend

# 재빌드가 필요한 경우
docker-compose up -d --build backend
```

### 2. 의존성 추가 시

```bash
# 컨테이너 중지
docker-compose stop backend

# 이미지 재빌드
docker-compose build backend

# 컨테이너 재시작
docker-compose up -d backend
```

### 3. 데이터베이스 마이그레이션

```bash
# 마이그레이션 실행 (예시)
docker-compose exec backend npm run migrate

# 또는 직접 SQL 실행
docker-compose exec postgres psql -U notice_user -d notice_db -f /path/to/migration.sql
```

---

## 🔒 보안 고려사항

1. **환경 변수 보안**
   - `.env` 파일은 절대 Git에 커밋하지 않기
   - `.gitignore`에 `.env` 추가 확인

2. **비밀번호 변경**
   - 프로덕션 환경에서는 반드시 강력한 비밀번호 사용
   - 정기적으로 비밀번호 변경

3. **포트 노출 최소화**
   - 필요한 포트만 외부에 노출
   - 프로덕션에서는 PostgreSQL, Redis 포트 비공개

4. **네트워크 격리**
   - 서비스별 네트워크 분리 고려
   - 불필요한 서비스 간 통신 차단

---
1. 이 시스템이 뭐 하는 구조인지 (핵심 개념)

이건 여러 프로그램을 각각 따로 실행하지 않고, Docker로 한 번에 묶어서 실행하는 구조다.

구성 요소를 현실적으로 보면:

Backend → API 서버 (요청 처리)
Crawler → 공지 긁어오는 봇
PostgreSQL → 데이터 저장
Redis → 캐시 / 빠른 처리
Nginx → 입구 (프록시 역할)

👉 핵심 흐름은 이거 하나로 끝난다:

사용자 → Nginx → Backend → DB/Redis
                      ↑
                   Crawler (데이터 넣어줌)
2. Docker가 왜 필요한지

원래라면 이렇게 해야 됨:

Node 설치
Python 설치
PostgreSQL 설치
Redis 설치
각각 환경 맞추기

👉 문제:
버전 충돌 + 환경 설정 지옥

그래서 Docker는:

“각 서비스를 컨테이너라는 격리된 환경에서 실행”

즉,

Backend → Node 들어있는 컨테이너
Crawler → Python 들어있는 컨테이너
DB → PostgreSQL 컨테이너

👉 한 줄 요약
“환경까지 포함해서 실행 파일처럼 돌리는 것”

3. docker-compose.yml 이게 제일 중요

이 파일은 그냥:

“서비스들을 어떻게 묶어서 실행할지 설명서”

예: postgres 부분
postgres:
  image: postgres:15-alpine

👉 의미:

postgres라는 DB를 컨테이너로 띄움
ports:
  - "5432:5432"

👉 의미:

내 컴퓨터(왼쪽) ↔ 컨테이너(오른쪽) 연결
environment:
  POSTGRES_DB: notice_db

👉 의미:

DB 이름 설정
volumes:
  - postgres_data:/var/lib/postgresql/data

👉 중요:

데이터 저장 위치 (컨테이너 꺼져도 데이터 유지)
핵심 개념 3개만 기억해라
image → 어떤 프로그램 쓸지
ports → 외부 연결
volumes → 데이터 저장
4. 서비스 간 연결 구조 (중요)

이 부분이 헷갈리는 포인트다.

DB_HOST: postgres

👉 이게 핵심이다.

backend가 DB 접속할 때
localhost가 아니라 서비스 이름(postgres) 씀

왜?

👉 Docker 내부에서는 컨테이너끼리 이름으로 통신함

5. Dockerfile 역할

이건 “이미지 만드는 방법”이다.

backend 예시
FROM node:18-alpine

👉 Node 깔린 환경 가져옴

COPY package*.json ./
RUN npm ci

👉 라이브러리 설치

CMD ["npm", "start"]

👉 실행 명령

👉 한 줄 요약
Dockerfile = “이 컨테이너 안에서 뭐 실행할지”

6. 실행 흐름 (진짜 중요)

이거 이해하면 끝이다.

1단계
docker-compose build

👉 Dockerfile 기반으로 이미지 생성

2단계
docker-compose up -d

👉 컨테이너 실행

내부에서 실제로 일어나는 일
postgres 켜짐
redis 켜짐
backend 켜짐 (DB 연결)
crawler 켜짐
nginx 켜짐

👉 전부 자동 연결됨

7. depends_on 이거 왜 쓰냐
depends_on:
  postgres:
    condition: service_healthy

👉 의미:

postgres 준비되기 전까지 backend 실행 안 함

👉 안 쓰면 생기는 문제:

backend 먼저 켜짐 → DB 없음 → 터짐
8. 볼륨(volume) 진짜 중요
- postgres_data:/var/lib/postgresql/data

👉 의미:

DB 데이터 저장 위치

👉 없으면?

컨테이너 껐다 켜면 데이터 날아감
9. nginx 역할 (쉽게 설명)

nginx는 그냥:

“입구 역할 (트래픽 분배기)”

location /api {
  proxy_pass http://backend;
}

👉 의미:

/api 요청 오면 backend로 넘김
10. 전체 흐름 한 번에 정리
docker-compose up
모든 서비스 자동 실행
사용자 요청 들어옴
nginx가 backend로 전달
backend가 DB/Redis 사용
crawler가 데이터 계속 업데이트
11. 초보가 제일 많이 막히는 포인트
1. DB 연결 안됨

→ DB_HOST를 localhost로 써서 생김
👉 반드시 postgres 써야 함

2. 포트 충돌

→ 이미 실행 중인 DB 있음

3. 코드 수정 반영 안됨

→ volume 설정 확인

4. 컨테이너 안에서 로그 확인 안함

👉 이거 무조건 해야 됨:

docker-compose logs -f backend
12. 핵심 요약
Docker = 환경 포함 실행
docker-compose = 여러 컨테이너 묶기
Dockerfile = 컨테이너 만드는 법
volume = 데이터 저장
network = 컨테이너끼리 연결
service 이름 = 내부 DNS