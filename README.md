# Agent Audit Prompts

AI 코딩 에이전트(Claude Code, Codex, Cursor, Gemini 등)에 프로젝트 전수 점검을 지시할 때 영역별로 바로 `@파일명` 멘션하거나 복사해 실행할 수 있는 검수 프롬프트 모음입니다.

모든 문서는 **영역 간 중복이 없도록 경계(In-Scope / Out-of-Scope)를 분리**했고, 전 영역(`01`~`07`)이 **동일한 표준 2단계 실행 원칙**([00-common-rules.md](./prompts/00-common-rules.md))을 따르므로 여러 파일을 조합해 실행해도 지시가 충돌하지 않습니다.

---

## 1. 영역별 프롬프트 인덱스

| # | 파일 | 대상 프로젝트 | 핵심 점검 내용 |
| :--- | :--- | :--- | :--- |
| 00 | [00-common-rules.md](./prompts/00-common-rules.md) | 공통 (정본) | 전 영역 공통 2단계 실행 프로토콜, 근거·마스킹·우선순위 원칙 |
| 01 | [01-code-hygiene.md](./prompts/01-code-hygiene.md) | 공통 | Slop(dead code·과잉 추상화·중복·방어 노이즈) 감사, Open PR·이슈 트리아지 |
| 02 | [02-security-and-deps.md](./prompts/02-security-and-deps.md) | 공통 | OWASP 취약점, 인증·인가(IDOR), 입력 검증, 시크릿 노출, 의존성 CVE |
| 03 | [03-bugs-and-tests.md](./prompts/03-bugs-and-tests.md) | 공통 | 버그·엣지 케이스·데이터 무결성, 핵심 테스트 공백 보강, 쓸모없는 테스트 제거 |
| 04 | [04-performance-and-cost.md](./prompts/04-performance-and-cost.md) | 공통 | 런타임 10x 구조적 병목 탐색, 인프라·DB·외부 API 비용 및 대기 시간 절감 |
| 05 | [05-ci-and-ops-readiness.md](./prompts/05-ci-and-ops-readiness.md) | 공통 | CI 속도 2~4배 단축, 장애 복원력·관측성(로깅/PII), 배포·환경·문서 정합성 |
| 06 | [06-frontend-design-qa.md](./prompts/06-frontend-design-qa.md) | 프론트엔드 / 웹 | 내장 브라우저 UI/UX·반응형·상태 UI·접근성(a11y) 검수 및 브라우저 재검증 |
| 07 | [07-agent-ops-and-eval.md](./prompts/07-agent-ops-and-eval.md) | AI 에이전트 | 실패 로그→Eval 데이터셋 전환, Tool Call 개선, 에이전트 연산(Compute) 효율화 |

---

## 2. 통일된 실행 원칙 (요약)

상세 정본은 [00-common-rules.md](./prompts/00-common-rules.md)를 따릅니다.

1. **1단계 — 읽기 전용 감사 (기본값):** 승인 또는 `자동 수정 모드` 지시 전에는 코드·설정·PR/이슈를 변경하지 않고 보고서만 작성합니다.
2. **2단계 — 수정 및 재검증 루프:** 승인된 항목(또는 자동 수정 지시 시 `상/중` 항목)만 작은 단위로 수정하고, 테스트·벤치마크·내장 브라우저 새로고침·Eval로 재검증합니다.
3. **근거·보호·우선순위:** `파일 경로:라인` 등 객관적 근거 필수(추론은 `[추정]`), 시크릿·PII 마스킹, `영향도 / 난이도 / 리스크` 기준 정렬.

---

## 3. 프로젝트 유형별 권장 실행 순서

### 풀스택 웹 프로젝트 (전수 점검)
1. **리스크 차단 및 기반 정리**: `02 보안·의존성` → `03 버그·테스트 공백` → `01 코드 위생·PR 정리`
2. **속도·비용·운영 안정화**: `05 CI·운영 준비도` → `04 성능·비용 최적화`
3. **사용자 화면 마감**: `06 프론트엔드 디자인·UX QA` (코드 정리 완료 후 실행해야 재작업 최소화)

### 백엔드 / API / CLI 프로젝트
- `02` → `03` → `01` → `05` → `04` (`06`, `07` 생략)

### 프론트엔드 전용 프로젝트
- `01` → `02`(클라이언트 XSS/시크릿/의존성) → `03` → `05`(CI/빌드·환경) → `06`

### AI 에이전트 / LLM 앱 추가 사이클
- 위 점검 완료 후 `07` 내부 순서대로 실행: **실패→Eval 전환(안전망)** → **Tool Call 개선** → **Compute 효율화(Eval로 품질 검증)**

---

## 4. 사용 방법

**기본 감사 (1단계 Read-Only 보고서):**
```text
@prompts/02-security-and-deps.md 지시문에 따라 현재 저장소를 감사해줘.
```

**자동 수정까지 한 번에 진행 (2단계 루프 즉시 허용):**
```text
@prompts/06-frontend-design-qa.md 지시문을 자동 수정 모드로 실행해줘.
```

**특정 파트만 선택 실행:**
```text
@prompts/03-bugs-and-tests.md 중 Part 1(버그·데이터 무결성)과 Part 2(테스트 공백)만 우선 수행해줘.
```
