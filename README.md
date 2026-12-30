# 🕵️ Detective Case - Backend

> 용의자의 진술과 현장 증거를 대조해 사건의 진실을 밝혀내는 웹 기반 추리 게임의 백엔드 API 서버입니다.

## 📌 프로젝트 소개

**Detective Case**는 플레이어가 탐정이 되어 사건을 조사하고 해결하는 웹 기반 추리 게임입니다.

플레이어는 사건 브리핑을 확인하고 용의자를 심문하며, 증거 노트와 힌트를 활용해 사건의 진실을 추리합니다. 이후 범인과 결정적 증거, 사건에 대한 추리 내용을 제출하여 정답을 판정받습니다.

현재 CASE 01 - 식탁 위의 거짓말을 플레이할 수 있으며, 백엔드 서버에서 플레이어 정보와 게임 진행 상태, 사건 데이터를 관리합니다.

본 저장소는 게임 서비스의 백엔드 API 서버를 담당합니다.

---

## 🛠 기술 스택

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

---

## ⚙️ 주요 기능

### 👤 플레이어 및 게임 세션
- UUID 기반 익명 플레이어 생성
- CASE 목록 및 해금 상태 조회
- 사건별 게임 세션 생성
- 게임 진행 상태 관리

### 📖 사건 정보
- 사건 브리핑 및 현장 이미지 조회
- 용의자 목록 및 최초 진술 조회
- 용의자 심문을 위한 질문 및 답변 조회
- 사건 증거 노트 조회

### 💡 힌트
- 단계별 힌트 제공
- 힌트 사용 이력 조회

### 🔎 최종 답안 및 결과 판정
- 범인 및 결정적 증거 제출
- 플레이어의 추리 내용 제출
- 제출한 답안의 정답 여부 판정
- 오답 및 힌트 사용에 따른 점수 차감
- 사건 해결 결과에 따른 등급 산정

### 🗄 데이터베이스 관리
- Flyway를 활용한 데이터베이스 스키마 버전 관리
- SQL 마이그레이션을 통한 초기 CASE 데이터 등록

---

## 🔄 게임 진행 흐름

    새 게임 시작
      → CASE 선택
      → 사건 브리핑 확인
      → 사건 현장 조사
          ├─ 용의자 심문
          ├─ 증거 노트 확인
          ├─ 힌트 사용
          └─ 최종 답안 제출
      → 정답 판정
      → 사건 해결 결과 및 등급 확인

---

## 🏗 아키텍처

    Frontend (Vite + Vanilla JavaScript)
                  │
                  │ REST API
                  ▼
            Spring Boot
                  │
          ┌───────┼────────┐
          │       │        │
      Controller Service  Mapper
                           │
                        MyBatis
                           │
                           ▼
                         MySQL

           Flyway
              │
              └─ DB 스키마 및 초기 데이터 관리

---

## 📡 API 구성

| 영역 | 주요 기능 |
| --- | --- |
| Player | 익명 플레이어 생성 |
| Case | CASE 목록 및 해금·해결 상태 조회 |
| Game Session | 사건별 게임 세션 생성 및 진행 상태 조회 |
| Briefing / Scene | 사건 브리핑 및 현장 정보 조회 |
| Suspect / Interrogation | 용의자 정보, 최초 진술, 질문 및 답변 조회 |
| Evidence | 사건 증거 목록 조회 |
| Hint | 힌트 사용 및 사용 이력 조회 |
| Solution | 최종 답안 제출, 정답 판정, 점수 및 등급 반환 |

서버 실행 후 Swagger UI에서 API 명세를 확인하고 테스트할 수 있습니다.

    http://localhost:8080/swagger-ui.html

---

## 🤖 개발 방식

본 프로젝트는 **AI 코딩 도구인 Codex를 활용한 바이브 코딩 방식**으로 진행했습니다.

게임의 전체적인 구성과 규칙, 화면 흐름 및 필요한 기능을 직접 기획하고 정리한 뒤, 이를 바탕으로 AI 도구와 협업하여 백엔드와 프론트엔드를 구현했습니다.

개발 과정에서는 다음 사항에 집중했습니다.

- 게임 진행 규칙과 필요한 기능을 정리하고 구현 방향 설정
- AI가 생성한 코드와 제안한 구현 방식 검토
- 백엔드 API 및 데이터베이스 구조 확인
- 실제 실행 결과를 확인하고 의도와 다른 동작이나 오류 수정
- 프론트엔드와 백엔드 간 API 연동 및 기능 테스트

AI가 생성한 코드를 그대로 사용하는 데 그치지 않고, 기획한 기능이 실제로 동작하는지 확인하고 필요한 부분을 수정하는 과정을 반복했습니다.

---

## 🚀 로컬 실행 방법

### 1. 저장소 복제

    git clone https://github.com/djwls0823/detective-case.git
    cd detective-case

### 2. MySQL 데이터베이스 생성

    CREATE DATABASE detective_case
      CHARACTER SET utf8mb4
      COLLATE utf8mb4_unicode_ci;

### 3. 로컬 설정 파일 작성

`src/main/resources/application-local.yml` 파일을 생성하고 본인의 MySQL 접속 정보에 맞게 작성합니다.

    spring:
      datasource:
        url: jdbc:mysql://localhost:3306/detective_case?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
        username: root
        password: 본인의_비밀번호
        driver-class-name: com.mysql.cj.jdbc.Driver

> `application-local.yml`에는 데이터베이스 비밀번호가 포함되므로 Git에 올리지 않습니다.

### 4. 애플리케이션 실행

Windows PowerShell 기준:

    .\gradlew.bat bootRun

애플리케이션 실행 시 Flyway가 `src/main/resources/db/migration`에 있는 SQL 파일을 순서대로 적용하여 데이터베이스 스키마와 초기 CASE 데이터를 등록합니다.

---

## 📂 프로젝트 구조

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

---

## 📈 진행 현황

- [x] CASE 01 초기 데이터 및 게임 규칙 설계
- [x] 익명 플레이어 및 CASE 관련 API
- [x] 게임 세션 생성 및 진행 상태 관리
- [x] 브리핑 및 현장 정보 조회 API
- [x] 용의자 심문 및 증거 조회 API
- [x] 힌트 및 사용 이력 관리 API
- [x] 최종 답안 판정 및 점수·등급 처리
- [x] Swagger 기반 API 테스트
- [ ] CASE 02 시나리오 제작
- [ ] 배포 및 운영 환경 구성

---

## 🔗 관련 저장소

- **Backend**: https://github.com/djwls0823/detective-case
- **Frontend**: https://github.com/djwls0823/detective-case-frontend

---

새로운 사건을 추가하더라도 기존 게임 진행 구조와 API를 재사용할 수 있도록 설계했습니다.
