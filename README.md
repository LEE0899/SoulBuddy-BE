# Soul Buddy - AI 심리상담 챗봇 (Backend)

> 2026.03 - 2026.06 · 강원대학교 캡스톤 디자인 · 팀원 5명 · **백엔드 및 DB 담당**
> 원본 레포: [Soul-Buddy/Soul-Buddy-BE](https://github.com/Soul-Buddy/Soul-Buddy-BE) · 프론트엔드: [Soul-Buddy/Soul-Buddy-FE](https://github.com/Soul-Buddy/Soul-Buddy-FE)

**"당신 주머니 속의 상담소"**
우울감을 느껴도 대부분 혼자 참고 넘어가는 사람들을 위해, 언제든 대화할 수 있는 AI 상담과 전문 상담센터 연계를 하나로 묶은 서비스입니다.
사용자의 발화에서 감정 · 위험도 · 상담 개입 유형을 분석해 응답하고, 위험 신호가 누적되면 상담센터로 안내합니다.

📄 [발표자료](docs/presentation.pdf) · 🗂️ [DB 스키마 명세](docs/db-schema.pdf)

---

## 서비스 흐름

![앱 흐름도](docs/app-flow.png)

Entry(로그인 · 약관 · 온보딩) → Main(대화 선택 · 감정 체크 · 채팅 · 요약) → Archive(기록 보기) / Safety(위기 감지 · 상담센터 안내)

---

## 내 담당: 백엔드 및 DB

### 구현

| 영역 | 한 일 |
|---|---|
| 상담 세션 API | 세션 생성 · 목록 · 종료 · 삭제 · 상담 전 감정 기록 API 구현. 세션 삭제는 `deleted_at` 기반 **Soft Delete**로 처리해 상담 기록 보존 |
| 대화 이력 조회 | 대화 이력 · 세션 목록 조회에 **페이지네이션**(`Pageable`) 적용 |
| 감정 로그 · 대시보드 | 감정 로그 적재, JPQL `GROUP BY` 집계로 감정 통계와 상담 요약 카드를 묶은 대시보드 API 구현 |

### 통합 · 정비

| 영역 | 한 일 |
|---|---|
| 코드 통합 | 팀원별 기능 브랜치(안전 이벤트 · 상담센터 · API 수정) PR 병합 및 패키지 구조 정리 |
| 버그 수정 | 통합 후 상담센터 API 버그 수정 |
| API 문서화 | 전체 컨트롤러에 Swagger `@Operation` · `@Parameter` 설명 추가 |
| 보안 | `.env` 파일을 Git 추적에서 제외해 환경 변수 노출 방지 |

---

## DB 설계

MySQL 8 · 테이블 11개 (인증/사용자 · 채팅 · 아카이브 · 세이프티 · RAG)

![ERD](docs/erd.png)

**주요 설계 포인트**
- **Soft Delete:** 상담 기록은 지우지 않고 `chat_sessions.deleted_at`으로 숨김 처리, 조회 시 `deleted_at IS NULL` 조건 사용
- **설정 테이블 분리:** 자주 바뀌는 토글은 `user_settings`로 분리해 `profiles`의 잦은 UPDATE를 피함
- **감정 이벤트 로그:** `emotion_logs.source`(PRE_CHAT · MESSAGE · SUMMARY)로 감정 발생 출처를 구분해 대시보드 통계에 활용
- **참조 무결성:** 메시지 · 요약이 삭제돼도 로그는 남도록 `ON DELETE SET NULL` 적용
- **운영 데이터의 DB화:** 상담센터 정보를 `counseling_centers` 테이블로 관리해 앱 재배포 없이 번호 수정 가능

테이블별 컬럼 명세와 화면별 DB 조작은 [DB 스키마 명세](docs/db-schema.pdf)에 정리되어 있습니다.

---

## 기술 스택

- **Language / Framework:** Java 17, Spring Boot 3.2
- **DB / ORM:** MySQL 8, Spring Data JPA
- **Auth:** Spring Security, Google OAuth 2.0, JWT
- **AI 연동:** Naver HyperCLOVA X (팀원 담당)
- **Docs:** Swagger (springdoc-openapi)
- **Infra:** Docker, GitHub Actions (CI/CD), AWS EC2

---

## 주요 API (담당 영역)

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/sessions` | 세션 목록 조회 (페이지네이션) |
| POST | `/api/sessions` | 세션 생성 |
| DELETE | `/api/sessions/{sessionId}` | 세션 삭제 (Soft Delete) |
| PATCH | `/api/sessions/{sessionId}/end` | 세션 종료 |
| PATCH | `/api/sessions/{sessionId}/pre-chat-emotion` | 상담 전 감정 기록 |
| GET | `/api/chat/history/{sessionId}` | 대화 이력 조회 |
| GET | `/api/dashboard/me` | 내 감정 통계 · 상담 요약 대시보드 |

전체 명세는 서버 실행 후 `/swagger-ui.html`에서 확인할 수 있습니다.

---

## 프로젝트 구조

```
src/main/java/com/soulbuddy
├── domain/
│   ├── chat/        # 상담 세션 · 대화          ← 담당
│   ├── emotion/     # 감정 로그                 ← 담당
│   ├── dashboard/   # 대시보드                  ← 담당
│   ├── counseling/  # 상담센터 안내             (통합 후 버그 수정)
│   ├── safety/      # 위험 이벤트               (통합 · 구조 정리)
│   ├── summary/     # 상담 요약
│   └── user/ auth/  # 회원 · 인증
├── ai/              # LLM 연동 (프롬프트 · 분류 · 응답 파싱)
└── global/          # 설정 · 인증 · 예외 처리 · 공통 응답
```

---

## 실행 방법

```bash
# 1. 환경 변수 설정 (.env 또는 시스템 환경 변수)
#    DB_URL, DB_USERNAME, DB_PASSWORD, JWT_SECRET,
#    GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, CLOVA_API_KEY 등

# 2. 빌드 및 실행
./gradlew bootRun
```
