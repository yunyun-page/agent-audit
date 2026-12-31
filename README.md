# Agent Audit Prompts

AI 코딩 에이전트(Claude Code, Codex, Cursor, Gemini, Antigravity 등)에 프로젝트 전수 점검을 지시할 때 **이 저장소 링크만 던지거나** 로컬에서 `@prompts/...`로 멘션해 실행할 수 있는 영역별 검수 프롬프트 모음입니다.

모든 문서는 **영역 간 중복이 없도록 경계(In-Scope / Out-of-Scope)를 분리**했고, 전 영역(`01`~`07`)에 **권장 실행 순서대로 번호를 부여**하며 **동일한 표준 2단계 실행 원칙**([00-common-rules.md](./prompts/00-common-rules.md))을 따르므로 여러 파일을 조합해 실행해도 지시가 충돌하지 않습니다.

---

## For AI Agents: 원격 링크 실행 프로토콜

> 사용자가 다른 프로젝트에서 이 저장소 URL(`https://github.com/yunyun-page/agent-audit`)만 전달하며 점검을 요청한 경우, **반드시 아래 Step 0 → Step 4 순서대로 실행**하세요.
>
> **중요:** 이 README의 요약 표만 보고 자체 기억으로 점검하지 마세요. 반드시 `00-common-rules.md`와 선택된 영역 프롬프트의 **원문을 직접 읽은 뒤** 체크리스트를 빠짐없이 적용해야 합니다.

### Step 0. 대상 프로젝트 스캔 및 적용 모듈 자동 판별
먼저 현재 작업 중인 대상 프로젝트의 루트 파일, 의존성(`package.json`, `pyproject.toml`, `go.mod` 등), CI 설정, 프론트엔드 여부, AI/LLM 관련 코드 유무를 스캔해 아래 기준으로 실행 모듈을 확정합니다. (사용자가 특정 영역만 지정한 경우 해당 모듈만 선택합니다.)

| 모듈 | 기본 포함 조건 | 생략 / 축소 조건 |
| :--- | :--- | :--- |
| `01` 보안·의존성 | 항상 포함 | — |
| `02` 버그·테스트 | 항상 포함 | — |
| `03` 코드 위생 | 항상 포함 | Git 원격/PR 조회 불가 시 Part 2(PR/이슈 트리아지)는 생략하고 사유 명시 |
| `04` CI·운영 준비도 | 항상 포함 | CI 설정(`.github/workflows` 등) 없으면 Part 1 생략 후 Part 2·3 수행 |
| `05` 성능·비용 | 항상 포함 | 순수 문서/정적 설정 전용 저장소 등 런타임이 없는 경우 생략 |
| `06` 프론트엔드 QA | 웹 UI/프론트엔드 코드가 존재하고 로컬 서버 + 내장 브라우저 실행 가능 시 포함 | 백엔드/CLI 전용이거나 브라우저 도구 미지원 시 생략하고 사유 명시 |
| `07` AI 에이전트 운영 | LLM 호출, 에이전트 루프, Tool-Use, 프롬프트/트레이스 로그가 있는 프로젝트만 포함 | 일반 웹/백엔드 프로젝트는 생략 |

### Step 1. 필수 프롬프트 원문 로드
`00-common-rules.md`와 Step 0에서 선택한 모듈의 **원문 전체**를 아래 방법 중 현재 환경에서 가능한 방식으로 읽어 들입니다.
- **웹 Fetch / `curl` (기본):** 아래 [영역별 프롬프트 및 Raw URL 표](#1-영역별-프롬프트-인덱스-및-raw-url)의 `Raw` URL을 직접 가져옵니다.
- **GitHub CLI 대안 (비공개 전환 시에도 동작):** `gh api repos/yunyun-page/agent-audit/contents/prompts/<파일명> --jq .content | base64 -d`
- **로컬 저장소 환경:** 로컬 `./prompts/<파일명>` 파일을 직접 읽습니다.

### Step 2. 실행 모드 결정
- 사용자 요청에 `자동 수정`, `바로 고쳐줘`, `auto-fix` 같은 명시적 수정 지시가 없으면 **`1단계 Read-Only 감사` (기본값)**로 실행합니다. (코드·설정·PR/이슈 변경 금지)
- 명시적 수정 지시가 있으면 **`2단계 수정 및 재검증 루프`**까지 수행합니다. 단, 공개 API 파괴, 파괴적 DB 마이그레이션, PR/이슈 외부 액션, 디자인 방향성 결정은 여전히 보류하고 확인을 받습니다.

### Step 3. 영역별 감사 실행 전략 (얕은 스캔 방지)
선택된 모듈이 3개 이상인 전수 점검에서는 한 번에 대충 훑지 말고 실행 모드에 맞춰 아래 방식으로 수행합니다.
- **1단계 Read-Only 감사 (서브에이전트 지원 시):** 코드 수정이 없으므로 정적·로그 감사 영역(`01`~`05`, `07`)은 영역별 독립 서브에이전트로 병렬 실행해 깊이를 확보하고, 로컬 서버·내장 브라우저 조작이 필요한 `06`은 단독 실행합니다.
- **1단계 Read-Only 감사 (단일 에이전트) 및 2단계 자동 수정 루프:** 파일 수정 충돌을 막고 안전망(보안·테스트·CI·Eval)을 먼저 확보하기 위해, 번호 순(`01` → `02` → `03` → `04` → `05` → `06` → `07`) 중 Step 0에서 선택된 모듈만 한 영역씩 순차적으로 완료하며 누적합니다. (`06`은 코드 정리 이후 실행, `07`은 내부 `Part 1 → Part 2 → Part 3` 순차 실행)

### Step 4. 통합 전수 점검 보고서 출력
모든 선택 모듈 점검을 마치면 아래 통합 형식으로 최종 보고합니다.

```markdown
1. 점검 범위 및 실행 모드
   - 실행 모드: Read-Only 감사 / 자동 수정 루프
   - 적용 모듈 및 제외 모듈 (제외 사유 포함)
2. 영역별 상태 요약 표
   - | 모듈 | 상태 | Critical | High | Medium | Low | 핵심 한 줄 진단 |
3. 전 영역 통합 최우선 조치 Top 10
   - (영역, 파일 경로:라인, 심각도, 영향도/난이도/리스크, 핵심 조치 — 영역 간 중복 발견은 하나로 병합)
4. 영역별 상세 감사 결과
   - 각 프롬프트 파일이 요구한 출력 형식에 맞춘 상세 내역
5. 다음 단계 안내 (1단계 Read-Only 종료 시)
   - "수정을 진행할 항목 번호 또는 영역을 알려주시면 2단계 수정·재검증을 진행하겠습니다."
```

---

## 1. 영역별 프롬프트 인덱스 및 Raw URL

> `01`~`07` 번호는 권장 실행 순서(리스크 차단 → 코드 정리 → 운영·성능 안정화 → 화면 QA → AI 에이전트)와 일치합니다.

| # | 파일 | Raw URL (원격 Fetch용) | 대상 프로젝트 | 핵심 점검 내용 |
| :--- | :--- | :--- | :--- | :--- |
| 00 | [00-common-rules.md](./prompts/00-common-rules.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/00-common-rules.md) | 공통 (필수 정본) | 전 영역 공통 2단계 실행 프로토콜, 근거·마스킹·우선순위·통합 원칙 |
| 01 | [01-security-and-deps.md](./prompts/01-security-and-deps.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/01-security-and-deps.md) | 공통 | OWASP 취약점, 인증·인가(IDOR), 입력 검증, 시크릿 노출, 의존성 CVE |
| 02 | [02-bugs-and-tests.md](./prompts/02-bugs-and-tests.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/02-bugs-and-tests.md) | 공통 | 버그·엣지 케이스·데이터 무결성, 핵심 테스트 공백 보강, 쓸모없는 테스트 제거 |
| 03 | [03-code-hygiene.md](./prompts/03-code-hygiene.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/03-code-hygiene.md) | 공통 | Slop(dead code·과잉 추상화·중복·방어 노이즈) 감사, Open PR·이슈 트리아지 |
| 04 | [04-ci-and-ops-readiness.md](./prompts/04-ci-and-ops-readiness.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/04-ci-and-ops-readiness.md) | 공통 | CI 속도 2~4배 단축, 장애 복원력·관측성(로깅/PII), 배포·환경·문서 정합성 |
| 05 | [05-performance-and-cost.md](./prompts/05-performance-and-cost.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/05-performance-and-cost.md) | 공통 | 런타임 10x 구조적 병목 탐색, 인프라·DB·외부 API 비용 및 대기 시간 절감 |
| 06 | [06-frontend-design-qa.md](./prompts/06-frontend-design-qa.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/06-frontend-design-qa.md) | 프론트엔드 / 웹 | 내장 브라우저 UI/UX·반응형·상태 UI·접근성(a11y) 검수 및 브라우저 재검증 |
| 07 | [07-agent-ops-and-eval.md](./prompts/07-agent-ops-and-eval.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/07-agent-ops-and-eval.md) | AI 에이전트 | 실패 로그→Eval 데이터셋 전환, Tool Call 개선, 에이전트 연산(Compute) 효율화 |

---

## 2. 프로젝트 유형별 권장 실행 순서

모든 프로젝트는 기본 번호 순(`01` → `02` → `03` → `04` → `05` → `06` → `07`)에서 Step 0 기준에 따라 해당 없는 모듈만 제외해 실행합니다.

- **풀스택 웹 프로젝트:** `01` → `02` → `03` → `04` → `05` → `06` *(`07` 생략, 코드 정리 후 화면 QA 진행)*
- **백엔드 / API / CLI 프로젝트:** `01` → `02` → `03` → `04` → `05` *(`06`, `07` 생략)*
- **프론트엔드 전용 프로젝트:** `01` → `02` → `03` → `04` → `05` → `06` *(`07` 생략; `01`·`04`·`05`는 클라이언트 보안·빌드/환경·번들/렌더링 병목 중심)*
- **AI 에이전트 / LLM 앱:** 해당 앱 유형(풀스택/백엔드)의 기본 순서 완료 후 `07` 추가 — 내부 순서 **Part 1(Eval 안전망)** → **Part 2(Tool Call)** → **Part 3(Compute 효율화)**

---

## 3. 사용 예시

### A. 다른 프로젝트에서 링크만 던져 실행 (추천)
```text
https://github.com/yunyun-page/agent-audit 이 리포지토리의 README 실행 프로토콜에 따라 현재 프로젝트를 전수 점검해줘.
```

특정 영역만 지정할 때:
```text
https://github.com/yunyun-page/agent-audit 참고해서 01(보안)과 02(버그/테스트)만 점검해줘.
```

프론트엔드 UI 자동 수정 루프까지 한 번에 돌릴 때:
```text
https://github.com/yunyun-page/agent-audit 의 06 프론트엔드 디자인 QA를 자동 수정 모드로 실행해줘.
```

### B. 로컬에 클론해 `@파일명` 멘션으로 실행
```text
@prompts/01-security-and-deps.md 지시문에 따라 현재 저장소를 감사해줘.
```
