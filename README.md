# Detective Case

> 용의자의 진술과 현장 증거를 대조해 사건의 진실을 밝혀내는 웹 기반 추리 게임의 백엔드 API 서버입니다.

## 프로젝트 소개

**Detective Case**는 플레이어가 익명 탐정으로 사건을 조사하는 추리 게임입니다.

사건 브리핑을 확인한 뒤 용의자를 심문하고, 증거 노트와 힌트를 활용해 범인·결정적 증거·사건의 진실을 제출합니다.

현재는 **CASE 01 — 식탁 위의 거짓말**을 플레이할 수 있으며, 사건 데이터와 게임 진행 상태를 서버에서 관리합니다.

## 개발 방식

이 프로젝트는 **AI 코딩 도구(Codex)를 활용한 바이브 코딩 방식**으로 구현했습니다.

기획한 게임 규칙과 화면 흐름을 바탕으로 구현 방향을 설계하고, AI가 제안한 코드를 직접 검토·수정하며 개발했습니다.  
단순 코드 생성에 그치지 않고 API 구조, 데이터베이스 설계, 게임 진행 규칙, 화면 상태 관리, 오류 원인을 이해하고 조정하는 과정에 집중했습니다.

## 주요 기능

- 익명 플레이어(UUID) 생성
- CASE 목록 및 해금 상태 조회
- 사건별 게임 세션 생성 및 진행 상태 관리
- 사건 브리핑 · 현장 이미지 조회
- 용의자 목록, 최초 진술, 선택형 질문 및 답변 조회
- 증거 노트 조회
- 힌트 사용 및 사용 이력 조회
- 범인 · 증거 · 추리 내용 기반의 최종 답안 판정
- 오답 및 힌트 사용에 따른 점수 차감, 사건 해결 시 등급 산정
- Flyway를 통한 스키마 및 초기 CASE 데이터 버전 관리

## 게임 흐름

```text
새 게임 시작
  → CASE 선택
  → 사건 브리핑
  → 사건 현장
      ├─ 용의자 심문
      ├─ 증거 노트
      ├─ 힌트
      └─ 최종 답안 제출
  → 사건 해결 결과
```

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Java 17 (Azul) |
| Framework | Spring Boot 4.1.2, Spring MVC |
| Persistence | MyBatis 4.0.0 |
| Database | MySQL |
| Migration | Flyway |
| API Documentation | Springdoc OpenAPI (Swagger UI) |
| Build Tool | Gradle |
| Utility | Lombok |

## 아키텍처

```text
Frontend (Vite + Vanilla JavaScript)
              │ REST API
              ▼
Spring Boot
  ├─ Controller
  ├─ Service
  ├─ MyBatis Mapper
  └─ Flyway Migration
              │
              ▼
            MySQL
```

## API 구성

| 영역 | 기능 |
| --- | --- |
| Player | 익명 플레이어 생성 |
| Case | CASE 목록 및 해금·해결 상태 조회 |
| Game Session | 사건별 게임 세션 생성 및 진행 상태 조회 |
| Briefing / Scene | 사건 브리핑과 현장 이미지 조회 |
| Suspect / Interrogation | 용의자 목록, 최초 진술, 질문·답변 조회 |
| Evidence | 증거 목록 조회 |
| Hint | 다음 힌트 사용 및 사용한 힌트 이력 조회 |
| Solution | 최종 답안 제출, 정답 판정, 점수·등급 반환 |

서버 실행 후 Swagger UI에서 전체 API 명세와 테스트를 확인할 수 있습니다.

```text
http://localhost:8080/swagger-ui.html
```

## 로컬 실행 방법

### 1. 저장소 복제

```bash
git clone https://github.com/djwls0823/detective-case.git
cd detective-case
```

### 2. MySQL 데이터베이스 생성

```sql
CREATE DATABASE detective_case
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 3. 로컬 설정 파일 작성

`src/main/resources/application-local.yml` 파일을 만들고, 본인의 MySQL 정보에 맞춰 작성합니다.

```yml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/detective_case?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
    username: root
    password: 본인의_비밀번호
    driver-class-name: com.mysql.cj.jdbc.Driver
```

> `application-local.yml`은 비밀번호가 포함되므로 Git에 올리지 않습니다.

### 4. 애플리케이션 실행

Windows PowerShell 기준:

```powershell
.\gradlew.bat bootRun
```

실행 시 Flyway가 `src/main/resources/db/migration`의 SQL을 순서대로 적용하고, CASE 01 초기 데이터도 함께 등록합니다.

## 프로젝트 구조

```text
src/main
├─ java/com/detectivecase
│  ├─ common          # 공통 응답 객체
│  ├─ player          # 익명 플레이어
│  ├─ casefile        # CASE 선택 및 해금
│  ├─ session         # 게임 세션
│  ├─ briefing        # 사건 브리핑
│  ├─ scene           # 사건 현장
│  ├─ suspect         # 용의자 정보
│  ├─ interrogation   # 질문 및 진술
│  ├─ evidence        # 증거 노트
│  ├─ hint            # 힌트
│  └─ solution        # 최종 답안 판정
└─ resources
   ├─ db/migration    # Flyway SQL
   └─ mapper          # MyBatis XML Mapper
```

## 진행 현황

- [x] CASE 01 초기 데이터 및 게임 규칙 설계
- [x] 익명 플레이어 · CASE · 게임 세션 API
- [x] 브리핑 · 현장 · 용의자 심문 · 증거 API
- [x] 힌트 · 최종 답안 판정 · 점수 및 등급 API
- [x] Swagger 기반 API 테스트
- [ ] CASE 02 시나리오 제작
- [ ] 배포 및 운영 환경 구성

## 관련 저장소

- Frontend: `detective-case-frontend`
  - Vite와 Vanilla JavaScript로 구현한 게임 화면입니다.

---

이 프로젝트는 게임 진행 규칙과 콘텐츠 데이터를 분리해, 새로운 CASE를 추가할 때 공통 API 구조를 그대로 재사용할 수 있도록 설계했습니다.
