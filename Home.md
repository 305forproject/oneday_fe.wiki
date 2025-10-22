# 🏠 Home

## 프로젝트 개요

**oneday_fe**는 Vite와 React를 기반으로 한 프론트엔드 사이드 프로젝트입니다. Docker를 활용한 컨테이너화된 개발 환경을 제공하며, Nginx를 통해 프로덕션 배포를 지원합니다.

---

## 📋 목차

- 기술 스택
- 프로젝트 구조
- 시작하기
- Docker 배포
- 환경 설정
- 트러블슈팅

---

## 🛠 기술 스택

### Core
- **React 19.1** - UI 라이브러리
- **Vite 7** (Rolldown) - 빌드 도구 및 개발 서버
- **React Router 7** - 클라이언트 사이드 라우팅
- **Axios 1.12** - HTTP 클라이언트

### DevOps
- **Docker** - 컨테이너화
- **Nginx** - 웹 서버 및 리버스 프록시
- **Docker Compose** - 멀티 컨테이너 관리

### Development Tools
- **ESLint 9** - 코드 품질 관리
- **Tailwind CSS 4** - 유틸리티 기반 CSS 프레임워크
- **VS Code** - 개발 환경
---

## 📁 프로젝트 구조

```
oneday_fe/
├── src/                    # 소스 코드
│   ├── assets/            # 정적 리소스 (이미지, 폰트 등)
│   ├── components/        # 재사용 가능한 컴포넌트
│   ├── pages/             # 페이지 컴포넌트
│   ├── hooks/             # 커스텀 훅
│   ├── utils/             # 유틸리티 함수
│   ├── services/          # API 호출 로직
│   ├── App.jsx            # 루트 컴포넌트
│   └── main.jsx           # 진입점
├── public/                 # 정적 파일
├── Dockerfile             # Docker 이미지 빌드 설정
├── docker-compose.yml     # Docker Compose 설정
├── nginx.conf             # Nginx 웹 서버 설정
├── .dockerignore          # Docker 빌드 제외 파일
├── .gitignore             # Git 버전 관리 제외 파일
├── package.json           # 프로젝트 의존성
├── vite.config.js         # Vite 설정
└── README.md              # 프로젝트 문서
```

---

## 🚀 시작하기

### 사전 요구사항

- **Node.js**: 23.9.0 이상
- **npm**: 최신 버전
- **Docker**: (선택) 컨테이너 실행 시 필요
- **Docker Compose**: (선택) 멀티 컨테이너 관리 시 필요

### 로컬 개발 환경 설정

```bash
# 저장소 클론
git clone https://github.com/305forproject/oneday_fe.git
cd oneday_fe

# 의존성 설치
npm install

# 개발 서버 실행
npm run dev
```

개발 서버가 http://localhost:5173 에서 실행됩니다.

### 사용 가능한 명령어

```bash
npm run dev          # 개발 서버 실행
npm run build        # 프로덕션 빌드
npm run preview      # 빌드 결과 미리보기
npm run lint         # ESLint 실행
```

---

## 🐳 Docker 배포

### Docker 빌드 및 실행

```bash
# 이미지 빌드 및 컨테이너 실행
docker-compose up --build

# 백그라운드 실행
docker-compose up -d

# 로그 확인
docker-compose logs -f

# 중지
docker-compose down
```

애플리케이션이 http://localhost:5173 에서 실행됩니다.

### Docker 아키텍처

#### Multi-stage Build
1. **빌드 스테이지**: Node.js 이미지로 의존성 설치 및 빌드
2. **실행 스테이지**: Nginx Alpine 이미지로 정적 파일 서빙

**장점:**
- 최종 이미지 크기 최소화 (~30MB)
- 보안 향상 (빌드 도구 제외)
- 빠른 배포

#### Nginx 설정

**주요 기능:**
- React Router SPA 지원 (모든 경로를 index.html로 폴백)
- Gzip 압축 (전송 속도 향상)
- 정적 파일 캐싱 (브라우저 캐시 1년)
- 보안 헤더 설정

**백엔드 연동 (필요 시):**
- `nginx.conf`의 `location /api` 블록 주석 해제
- 프록시를 통한 CORS 문제 해결

---

## ⚙️ 환경 설정

### 환경 변수

프로젝트 루트에 `.env` 파일을 생성하세요.

```bash
# API 베이스 URL
VITE_API_BASE_URL=/api

# 기타 환경 변수
VITE_APP_TITLE=OneDay
```

**주의:** Vite에서는 환경 변수에 `VITE_` 접두사가 필요합니다.

### VS Code 추천 확장

- **ESLint** - 코드 품질 관리
- **Prettier** - 코드 포맷팅
- **ES7+ React/Redux/React-Native snippets** - React 스니펫

---

## 🔧 트러블슈팅

### 포트 충돌

**문제:** "Port 5173 is already in use"

**해결:**
```bash
# 프로세스 찾기
lsof -i :5173

# 프로세스 종료
kill -9 <PID>
```

### Docker 빌드 실패

**문제:** "npm install" 실패

**해결:**
```bash
# Docker 캐시 삭제 후 재빌드
docker-compose build --no-cache
```

### React Router 404 에러

**문제:** 새로고침 시 404 에러

**해결:** `nginx.conf`의 `try_files` 설정 확인
```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

### 백엔드 연결 실패

**문제:** API 호출 시 연결 실패

**해결:**
1. `nginx.conf`에서 `/api` 프록시 설정 주석 해제
2. Docker 환경에서 호스트 머신 접근:
   ```nginx
   # Mac/Windows
   proxy_pass http://host.docker.internal:8080;
   
   # Linux - docker-compose.yml에 추가 필요
   # extra_hosts:
   #   - "host.docker.internal:host-gateway"
   ```
3. 컨테이너 재시작: `docker-compose restart`

---

**마지막 업데이트:** 2025년 10월 23일
