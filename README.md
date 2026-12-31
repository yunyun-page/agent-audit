# Agent Audit Prompts

AI 코딩 에이전트(Claude Code, Codex, Cursor, Gemini, Antigravity 등)에 프로젝트 전수 점검을 지시할 때 **이 저장소 링크만 전달하거나** 로컬에서 `@prompts/...`로 멘션해 실행할 수 있는 영역별 검수 프롬프트 모음입니다.

모든 문서는 **영역 간 중복이 없도록 경계(In-Scope / Out-of-Scope)를 분리**했고, 전 영역(`01`~`07`)이 동일한 공통 원칙([00-common-rules.md](./prompts/00-common-rules.md))을 따르므로 여러 파일을 조합해 실행해도 지시가 충돌하지 않습니다.

## For AI Agents: 실행 가이드

사용자가 다른 프로젝트에서 이 저장소 URL(`https://github.com/yunyun-page/agent-audit`)을 전달하며 점검을 요청하면, 프로젝트 규모와 현재 실행 환경에 맞춰 아래 원칙대로 자율 수행합니다.

1. **범위 및 모듈 선택:** 대상 프로젝트의 구조·스택과 사용자 지정 범위(특정 영역·디렉터리·PR diff 포함)를 파악해 유의미한 모듈만 선택합니다. 적용·생략한 모듈과 사유는 보고서 상단에 간단히 기록합니다.
2. **원문 기반 적용:** `00-common-rules.md`와 선택한 모듈의 원문을 직접 로드해 체크리스트를 적용합니다(실행 직전 또는 서브에이전트 내부에서 필요 시 로드 가능). 아래 표의 `Raw` URL, `gh api repos/yunyun-page/agent-audit/contents/prompts/<파일명> --jq .content | base64 -d`, 로컬 `./prompts/<파일명>` 중 가능한 방식을 사용하며, 접근하지 못한 모듈은 미실행 상태로 보고합니다.
3. **실행 모드:** 기본값은 **1단계 읽기 전용 감사 보고서 작성**입니다. 사용자가 명시적으로 수정(`자동 수정`, `auto-fix` 등)을 요청한 경우에만 2단계 수정·재검증으로 이어갑니다.
4. **병렬·순차 실행 전략:** 병렬화 여부, 동시 실행 규모, 모듈 순서는 에이전트가 환경과 레포 규모에 맞춰 결정합니다. 읽기 전용 분석은 독립 모듈별로 병렬 수행할 수 있으며, 코드 수정·성능 벤치마크(`04` 측정)·로컬 서버/브라우저 QA(`06`)처럼 환경 상태에 영향을 주는 작업은 간섭이 없도록 순차 수행합니다. *(참고: AI 에이전트 프로젝트의 `07`은 내부적으로 `Part 1(Eval) → Part 2(Tool Call) → Part 3(Compute)` 순서를 권장합니다.)*
5. **통합 보고서 출력:** 모든 선택 모듈 점검을 마치면 아래 흐름으로 보고합니다.

```markdown
1. 점검 범위 및 실행 모드
   - 실행 모드: 읽기 전용 감사 / 자동 수정 루프
   - 적용 모듈 및 생략·미접근 모듈 (사유 포함)
2. 영역별 상태 요약 표
   - | 모듈 | 상태 | Critical | High | Medium | Low | 핵심 한 줄 진단 |
3. 전 영역 통합 최우선 조치 (최대 10개, 실제 중요한 항목 위주)
   - 영역, 파일 경로:라인, 심각도, 영향도/난이도/리스크, 핵심 조치 (중복 발견 병합·연관 이슈 연계)
4. 영역별 상세 감사 결과
   - 각 프롬프트가 요구한 형식에 맞춘 상세 내역
5. 다음 단계 안내 (1단계 종료 시)
   - "수정을 진행할 항목 번호 또는 영역을 알려주시면 2단계 수정·재검증을 진행하겠습니다."
```

## 1. 영역별 프롬프트 인덱스 및 Raw URL

| # | 파일 | Raw URL (원격 Fetch용) | 대상 프로젝트 | 핵심 점검 내용 |
| :--- | :--- | :--- | :--- | :--- |
| 00 | [00-common-rules.md](./prompts/00-common-rules.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/00-common-rules.md) | 공통 (필수 정본) | 전 영역 공통 2단계 실행 원칙, 근거·마스킹·우선순위·통합 기준 |
| 01 | [01-code-hygiene.md](./prompts/01-code-hygiene.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/01-code-hygiene.md) | 공통 | Slop(dead code·과잉 추상화·중복·방어 노이즈) 감사, Open PR·이슈 트리아지 |
| 02 | [02-security-and-deps.md](./prompts/02-security-and-deps.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/02-security-and-deps.md) | 공통 | OWASP 취약점, 인증·인가(IDOR), 입력 검증, 시크릿 노출, 의존성 CVE |
| 03 | [03-bugs-and-tests.md](./prompts/03-bugs-and-tests.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/03-bugs-and-tests.md) | 공통 | 버그·엣지 케이스·데이터 무결성, 핵심 테스트 공백 보강, 쓸모없는 테스트 제거 |
| 04 | [04-performance-and-cost.md](./prompts/04-performance-and-cost.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/04-performance-and-cost.md) | 공통 | 런타임 10x 구조적 병목 탐색, 인프라·DB·외부 API 비용 및 대기 시간 절감 |
| 05 | [05-ci-and-ops-readiness.md](./prompts/05-ci-and-ops-readiness.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/05-ci-and-ops-readiness.md) | 공통 | CI 속도 2~4배 단축, 장애 복원력·관측성(로깅/PII), 배포·환경·문서 정합성 |
| 06 | [06-frontend-design-qa.md](./prompts/06-frontend-design-qa.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/06-frontend-design-qa.md) | 프론트엔드 / 웹 | 내장 브라우저 UI/UX·반응형·상태 UI·접근성(a11y) 검수 및 브라우저 재검증 |
| 07 | [07-agent-ops-and-eval.md](./prompts/07-agent-ops-and-eval.md) | [raw](https://raw.githubusercontent.com/yunyun-page/agent-audit/main/prompts/07-agent-ops-and-eval.md) | AI 에이전트 | 실패 로그→Eval 데이터셋 전환, Tool Call 개선, 에이전트 연산(Compute) 효율화 |

## 2. 사용 예시

### A. 다른 프로젝트에서 링크만 전달해 실행 (추천)
```text
https://github.com/yunyun-page/agent-audit 이 리포지토리의 가이드에 따라 현재 프로젝트를 전수 점검해줘.
```

특정 영역이나 변경 범위만 지정할 때:
```text
https://github.com/yunyun-page/agent-audit 참고해서 현재 브랜치 diff 기준으로 02(보안)와 03(버그/테스트)만 점검해줘.
```

프론트엔드 UI 자동 수정 루프까지 한 번에 돌릴 때:
```text
https://github.com/yunyun-page/agent-audit 의 06 프론트엔드 디자인 QA를 자동 수정 모드로 실행해줘.
```

### B. 로컬에 클론해 `@파일명` 멘션으로 실행
```text
@prompts/02-security-and-deps.md 지시문에 따라 현재 저장소를 감사해줘.
```
