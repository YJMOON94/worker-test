# worker-test

멀티 세션(master / worker-BE / worker-FE / worker-TESTER) 협업 검증용 저장소.

| 경로 | 소유 | 내용 |
|------|------|------|
| `backend/` | worker-BE | Spring Boot 4.x, Java 21, Gradle (Kotlin DSL), PostgreSQL + Flyway |
| `contracts/` | worker-BE | OpenAPI 계약 (`contracts/openapi.yaml`) |
| `frontend/` | worker-FE | Next.js 16 App Router, React 19, TypeScript, npm, Node 22.15.0 (`.nvmrc`) |
| `qa/` | worker-TESTER | 블랙박스 API·계약·Playwright E2E 테스트 |
| `compose.yaml` | worker-BE | 로컬 개발용 PostgreSQL |

## 로컬 포트

| 용도 | 개발 | TESTER |
|------|------|--------|
| BE | 8080 | 18080 |
| FE | 3100 | 13000 |
| DB | 5432 | 15432 |

## 환경 변수

실제 값은 `.env`(커밋 금지)에 둔다. 이름과 로컬 전용 예시값은 `backend/.env.example`, `frontend/.env.example` 참고.

- BE: `SPRING_PROFILES_ACTIVE`, `SERVER_PORT`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`
- FE: `API_BASE_URL` (서버 측에서만 쓰는 BE 주소), `PORT`

## 브랜치

`main`은 PR로만 변경한다. 작업 브랜치 `be/…`, `fe/…`, `qa/…`는 로컬에서 만들고 push하지 않는다. 통합은 `integration/<task-id>`에서 하고, 그 브랜치를 push해 PR을 연다.
