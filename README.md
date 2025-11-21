<a id="readme-top"></a>

# 같이가계

![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket_STOMP-010101?style=flat-square&logo=socketdotio&logoColor=white)

예산과 수입·지출을 기록하고, 변경 사항이 WebSocket으로 열려 있는 화면에 바로 반영되는 실시간 협업 가계부 웹 서비스입니다.

[**라이브 데모 »**](https://wizlet-budget.vercel.app)

![같이가계 대시보드](docs/images/dashboard.jpg)

## 목차

- [프로젝트 소개](#프로젝트-소개)
  - [기술 스택](#기술-스택)
- [시작하기](#시작하기)
  - [사전 요구사항](#사전-요구사항)
  - [설치](#설치)
- [사용법](#사용법)
- [구조](#구조)
- [배포](#배포)
- [로드맵](#로드맵)
- [팀](#팀)
- [라이선스](#라이선스)

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 프로젝트 소개

월 예산을 정하고 수입·지출을 기록하면 대시보드와 달력, 연간 요약에서 흐름을 확인할 수 있습니다. 거래가 추가·수정·삭제되면 서버가 WebSocket(STOMP)으로 이벤트를 보내고, 접속 중인 화면이 새로고침 없이 갱신됩니다.

- **예산 관리**: 월 예산 설정, 사용 금액·남은 예산과 진행률 표시
- **수입·지출 기록**: 거래 추가·수정·삭제, 날짜별 내역 표
- **달력 뷰·연간 요약**: 월별 달력에서 일자별 내역 확인, 카테고리별 차트와 연간 합계
- **실시간 동기화**: `/topic/transactions` 구독으로 거래 변경 즉시 반영
- **인증**: 회원가입·로그인, JWT를 HttpOnly 쿠키로 주고받는 무상태 인증
- **편의 기능**: CSV 내보내기·가져오기, 다크 모드

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

### 기술 스택

- **Frontend**: React 19, Vite 7, React Router 7, Axios, Recharts, SockJS·STOMP
- **Backend**: Java 17, Spring Boot 3.5 (Web, Data JPA, Security, WebSocket, Validation, Actuator), JJWT, Lombok
- **Database**: MySQL 8 (MySQL Connector/J)
- **Deploy**: Vercel(프론트엔드), Render Docker(백엔드)

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 시작하기

### 사전 요구사항

- Node.js 22
- JDK 17
- MySQL 8 (로컬 또는 클라우드)

### 설치

```bash
git clone https://github.com/sinisack/ogetherBudget_Project.git
cd ogetherBudget_Project

# 프론트엔드 의존성
cd client_front
npm install
```

백엔드는 아래 환경 변수를 읽습니다. 값은 저장소에 두지 않습니다.

| 변수 | 설명 |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://{호스트}:{포트}/{DB 이름}` |
| `SPRING_DATASOURCE_USERNAME` | DB 사용자 |
| `SPRING_DATASOURCE_PASSWORD` | DB 비밀번호 |
| `JWT_SECRET` | JWT 서명 키 (32바이트 이상 임의 문자열) |
| `PORT` | 서버 포트 (기본 8080) |

프론트엔드는 `VITE_API_BASE_URL`로 백엔드 주소를 지정합니다. 개발 모드에서는 `vite.config.js`의 프록시가 API와 WebSocket 요청을 백엔드로 넘기므로 CORS 설정 없이 실행됩니다.

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 사용법

```bash
# 백엔드 (realtime-budget)
cd realtime-budget
./gradlew bootRun

# 프론트엔드 (client_front)
cd client_front
npm run dev
```

브라우저에서 `http://localhost:5173`에 접속해 회원가입 후 로그인합니다.

| 메서드 | 경로 | 설명 |
|---|---|---|
| `POST` | `/api/auth/signup` · `/login` · `/logout` | 회원가입·로그인·로그아웃 |
| `GET` | `/api/auth/me` | 로그인 사용자 확인 |
| `GET` · `POST` | `/api/budget/current` · `/api/budget` | 이번 달 예산 조회·저장 |
| `GET` · `POST` | `/api/transactions` | 거래 목록 조회·추가 |
| `PUT` · `DELETE` | `/api/transactions/{id}` | 거래 수정·삭제 |
| `WS` | `/ws` → `/topic/transactions` | 거래 변경 이벤트 구독 |

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 구조

- `client_front/`: React·Vite 프론트엔드
  - `src/pages/`: 대시보드, 연간 요약, 설정, 로그인·회원가입 화면
  - `src/components/`: 예산 요약, 달력, 차트, 거래 입력·관리, CSV 관리
- `realtime-budget/`: Spring Boot 백엔드
  - `web/`: REST 컨트롤러와 WebSocket 이벤트 발행
  - `service/` · `repo/` · `domain/` · `dto/`: 비즈니스 로직, JPA 저장소, 엔티티, 요청·응답 객체
  - `security/` · `config/`: JWT 인증 필터, Spring Security·CORS·WebSocket 설정
  - `Dockerfile`: 배포용 멀티 스테이지 이미지

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 배포

| 대상 | 플랫폼 | 설정 |
|---|---|---|
| 프론트엔드 | Vercel | Framework `Vite`, Root Directory `client_front`, 환경 변수 `VITE_API_BASE_URL` |
| 백엔드 | Render (Docker) | Root Directory `realtime-budget`, 위 환경 변수 표의 값 등록, Health Check Path `/actuator/health` |

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 로드맵

- [x] 회원가입·로그인 (JWT 쿠키 인증)
- [x] 예산·거래 CRUD와 대시보드
- [x] WebSocket 실시간 동기화
- [x] 달력 뷰, 연간 요약, 카테고리 차트, 다크 모드
- [x] CSV 내보내기·가져오기
- [x] Vercel·Render 배포

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>

## 팀

| 역할 | GitHub |
|---|---|
| 프론트엔드 | [Ketose333](https://github.com/Ketose333) |
| 백엔드 | [sinisack](https://github.com/sinisack) |

## 라이선스

팀 포트폴리오 저장소이며 별도 오픈소스 라이선스는 지정되어 있지 않습니다.

<p align="right">(<a href="#readme-top">맨 위로</a>)</p>
