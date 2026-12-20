<div align="center">

<img src="https://github.com/jijunwon.png" alt="지준원" width="120" height="120" />

# 지준원

**Java · Spring Boot 백엔드**

만 24세 (2002.07.18) · 상명대학교 휴먼AI공학전공

[![Email](https://img.shields.io/badge/Email-jijunwon02%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jijunwon02@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-jijunwon-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jijunwon)
[![Tetris](https://img.shields.io/badge/Live-Tetris-0A66C2?style=flat-square&logo=googlechrome&logoColor=white)](https://jijunwon-tetris.duckdns.org/)

> 기능이 동작하는 것과 안정적이게 동작하는 것은 다르다고 생각합니다.

</div>

Java와 Spring Boot로 API를 설계하고, 인증·배포·트래픽 제어까지 직접 다뤄 본 개발자입니다.  
핵심 API는 직접 작성하고, AI가 만든 결과는 테스트·측정·백업으로 확인한 뒤에만 반영합니다.

---

## Tech Stack

**Backend**  
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)

**Frontend**  
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Database**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Infra · Tools**  
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

| 구분 | 스택 |
|---|---|
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA, Node.js, TypeScript, Fastify |
| Frontend | React, Vite |
| Database | MySQL, SQLite, PostgreSQL |
| Infra | AWS EC2 (Ubuntu), Nginx, Let's Encrypt, CloudWatch, GitHub Actions |
| Test / Tools | k6, Caffeine, Docker Compose, Cursor |

---

## What I Do

| 영역 | 실제로 해본 일 |
|---|---|
| **API · 인증** | REST API 설계, Spring Security 세션 인증, BCrypt 비밀번호 저장, 상황별 상태 코드(201/400/401/409) 구분 |
| **성능 · 안정성** | k6로 기준 수치 측정, Caffeine 캐시로 랭킹 조회 p95 30.6ms → 8.2ms, Nginx IP 단위 Rate Limit |
| **인프라 · 배포** | EC2 + Nginx HTTPS, GitHub Actions 자동 배포, 배포 중에만 SSH 개방, 직전 버전 백업, CloudWatch 경보 |
| **데이터** | MySQL / SQLite 연동, 운영 DB 백업 후 정리, 대화 삭제 시 여러 테이블을 하나의 트랜잭션으로 처리 |
| **프론트엔드** | 단일 HTML을 React로 전환, 컴포넌트·채팅 로직·API 계층 분리, 라이트/다크 테마 |
| **검증** | 동시 요청·권한·운영 데이터처럼 되돌리기 어려운 변경은 테스트와 로컬 실행 후 반영 |

---

## Projects

| 프로젝트 | 역할 | 핵심 | 기간 |
|---|---|---|---|
| [테트리스 웹 서비스](https://github.com/jijunwon/Tetris) | 개인 · 전체 | 인증·랭킹 API, 캐시, Rate Limit, CI/CD | 2026.11.04 ~ 11.25 |
| [AI 상담 에이전트 소곤소곤](https://github.com/jijunwon/Counseling) | 5인 · 프론트, API 일부 | React 전환, 대화 삭제 API, 응답 안전성 검증 | 2025.12 ~ 2026.11 |
| [타임세일 쇼핑몰 API](https://github.com/jijunwon/timesale-api) | 개인 · 전체 | 재고·동시 주문을 다루는 REST API | 2026.12 ~ 진행 중 |

<br />

### 01. 테트리스 웹 서비스

개인 프로젝트 · [GitHub](https://github.com/jijunwon/Tetris) · [Live](https://jijunwon-tetris.duckdns.org/)

회원가입·로그인·점수 저장·랭킹 조회 REST API를 직접 구현하고, EC2 배포와 GitHub Actions 자동 배포, 요청 제한, 캐시 적용까지 혼자 진행했습니다.

```
Browser → Nginx(:443) → Spring Boot(:8080) → MySQL(:3306)
```

- Spring Security 세션 인증, BCrypt, JPA (로컬 H2 / 운영 MySQL)
- React 빌드를 JAR에 포함해 배포 산출물을 하나로 유지
- 랭킹 조회는 `@Cacheable`, 점수 저장 시 `@CacheEvict`로 정합성 유지
- 로그인·회원가입 분당 5회, 점수 저장 분당 20회, 초과 시 429

| 지표 | 캐시 적용 전 | 캐시 적용 후 | 변화 |
|---|---|---|---|
| 처리량 | 393 req/s | 472 req/s | +20% |
| p95 응답 시간 | 30.6 ms | 8.2 ms | -73% |
| 오류율 | 0% | 0% | - |

> k6, 로컬 H2, 50 VU, 30초. 운영 환경(EC2, MySQL, Nginx) 측정은 아직입니다.

<p align="center">
  <img src="./docs/images/TetrisDemo.gif" alt="테트리스 플레이" width="32%" />
  <img src="./docs/images/Thema.gif" alt="테트리스 테마" width="32%" />
  <img src="./docs/images/SignIn.gif" alt="회원가입과 로그인" width="32%" />
</p>

<br />

### 02. AI 상담 에이전트 소곤소곤

5인 팀 · 프론트엔드, 대화 관리 API 일부 · [GitHub](https://github.com/jijunwon/Counseling)

사용자의 과거 대화를 검색해 현재 상황과 연결하고, 상담 자료를 근거로 응답하는 AI 상담 서비스입니다.

- HTML 화면을 React로 옮기고, 450줄 규모 코드를 컴포넌트·`useChat`·API 계층으로 분리
- 라이트/다크 테마를 첫 렌더 전에 복원해 깜빡임 방지
- 대화 이름 변경·삭제 API: 본인 소유만 처리, 생성 중 삭제는 409, 실패 시 전체 롤백
- 테스트 7개로 권한·연결 데이터 삭제·동시 처리·롤백을 확인 · [PR #46](https://github.com/gjm5032/CounselingProject/pull/46)

<p align="center">
  <img src="./docs/images/CounselingFirstTab.png" alt="상담 첫 화면" width="42%" />
  <img src="./docs/images/CounselingTalk.png" alt="상담 대화 화면" width="42%" />
</p>

<br />

### 03. 타임세일 쇼핑몰 API

개인 프로젝트 · 진행 중 · [GitHub](https://github.com/jijunwon/timesale-api)

한정 수량·한정 시간 특가에서 재고와 동시 주문을 안전하게 처리하는 REST API를 만들고 있습니다.  
현재는 기반 설정을 마치고 상품 CRUD를 진행 중이며, 아직 배포하지 않았습니다.

`Java 17` · `Spring Boot 4` · `PostgreSQL` · `Docker Compose` · `WSL`

---

## How I Work

- 회원가입·로그인·점수 저장·랭킹처럼 서비스의 뼈대가 되는 API는 직접 작성합니다.
- Cursor는 연동, 배포, 설정 작업에 활용하고, AI가 참여한 커밋에는 `Co-authored-by: Cursor`를 남깁니다.
- 운영 DB 정리 SQL은 로컬에서 먼저 실행하고, 백업한 뒤에 반영했습니다.
- 타임세일 프로젝트에서는 코드를 직접 작성하고, AI는 안내와 리뷰만 하도록 규칙을 정해 두었습니다.

---

<div align="center">

📫 [jijunwon02@gmail.com](mailto:jijunwon02@gmail.com)

</div>
