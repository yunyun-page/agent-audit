# 09. 테크니컬 SEO · 검색 및 AI 노출 최적화 감사 (Technical SEO & Discoverability)

> **공통 실행 원칙:** [00-common-rules.md](./00-common-rules.md) 적용 (기본 1단계 Read-Only 감사 → 승인 또는 자동 수정 지시 시 2단계 수정·재검증 루프)
>
> **대상 프로젝트:** 랜딩 페이지, 블로그, 문서 사이트, 커머스, 마케팅/포털 등 **검색·공유 노출이 필요한 공개 웹 프로젝트 전용** (로그인 필수 대시보드·사내 어드민·백엔드·CLI는 생략)
>
> **담당 범위 (In-Scope):** 크롤링·인덱싱(`robots.txt`, `sitemap.xml`, `noindex`, HTTP 상태·리다이렉트, SSR/SSG 초기 HTML 노출), 라우트별 메타데이터·`canonical`·`hreflang`, Open Graph/Twitter Card·JSON-LD 구조화 데이터, 헤딩·내부 링크 위생, 검색 관련 Core Web Vitals 신호, `llms.txt` 및 AI 크롤러 정책 정합성
>
> **제외 범위 (Out-of-Scope):** 보안 헤더·XSS(`01`), 런타임·번들 10x 성능 최적화(`06`), 다국어 번역 문자열·포맷(`07`), 시각적 UI/UX 디자인·인터랙션 QA(`08`)

---

## 실행 원칙 요약 (`00-common-rules.md` 준수)
1. **1단계 Read-Only (기본값):** 승인 또는 `자동 수정 모드` 지시 전에는 메타 설정·라우트·`robots.txt`·사이트맵·마크업을 수정하지 않는다.
2. **2단계 수정·재검증:** 승인 시 작은 단위로 수정하고, 빌드 출력/SSR 응답 HTML·`robots.txt`·`sitemap.xml`·JSON-LD 구문을 직접 확인해 재검증한다. (마케팅 카피·브랜드 키워드 전략 변경은 보류 목록에 남긴다.)
3. **근거·보호·우선순위:** `파일 경로:라인`·실제 라우트/HTML 근거 제시(추론은 `[추정]`), 민감정보 마스킹, `영향도 / 난이도 / 리스크` 순 정렬.

---

## Part 1. 크롤링 · 인덱싱 · 렌더링 가시성 감사 (Crawlability & Indexing)

```markdown
공개 웹 라우트, 정적/동적 메타 설정, 서버 응답 구성을 분석하여 검색 엔진과 공유 봇이 페이지를 정상적으로 수집·색인할 수 있는지 감사하라.

[점검 영역]
1. 크롤링 제어 파일 (`robots.txt` / `sitemap.xml`):
   - `robots.txt` 유무, 문법 오류, 스테이징용 `Disallow: /`가 프로덕션에 잔존하거나 필수 정적 리소스(CSS/JS/이미지)를 차단하는지 확인
   - `sitemap.xml` 존재 여부, 동적 공개 페이지(게시글/상품/문서) 자동 반영 여부, `robots.txt` 내 `Sitemap:` 선언, 404/리다이렉트/비공개 URL 혼입 여부
2. 인덱싱 제어 및 HTTP 상태 코드:
   - 공개되어야 할 페이지에 `noindex`/`nofollow` 메타나 `X-Robots-Tag` 헤더가 잘못 적용된 경우
   - 반대로 검색 결과·장바구니·로그인·관리자·프리뷰 URL이 색인 차단 없이 노출되어 크롤 버짓을 낭비하는 구조
   - 없는 페이지가 `404`/`410` 대신 `200 OK`를 반환하는 Soft 404, 영구 이동에 `302` 남용 또는 다중 리다이렉트 체인
3. 초기 HTML 렌더링 가시성(SSR / SSG vs CSR):
   - 핵심 공개 페이지(랜딩, 상세, 블로그/문서)가 순수 CSR로 동작해 초기 HTML에 본문·제목·메타 태그가 비어 있는지 확인
   - 동적 라우트의 메타데이터가 클라이언트 `useEffect`에서만 변경되어 소셜 공유 크롤러(카카오톡·Slack·X·Discord 등)에 반영되지 않는 문제

[제약 사항]
- 내부 전용/인증 필요 라우트는 SEO 대상에서 제외하고 오히려 `noindex`/차단 적정성 관점으로만 점검한다.

[출력 형식]
1. 크롤링·인덱싱 진단 요약 표 (항목, 현재 상태, 심각도, 검색 노출 영향)
2. 치명적 색인 차단·누락 이슈 상세 목록 (`파일 경로:라인` 또는 라우트, 원인, 권장 수정안)
3. `robots.txt` / `sitemap.xml` 개선 초안 (누락 또는 결함 시)
```

---

## Part 2. 메타데이터 · 구조화 데이터 · 콘텐츠 링크 · AI 검색 대응 (Metadata, Schema & AI Discovery)

```markdown
공개 페이지의 메타데이터, 소셜 공유 카드, 구조화 데이터, 마크업 링크 구조, AI 검색 대응 상태를 감사하라.

[점검 영역]
1. 페이지별 메타 및 URL 정규화:
   - 라우트별 고유 `<title>`(중복·누락·과도한 길이) 및 `<meta name="description">` 설정 여부
   - `link rel="canonical"` 설정 누락 또는 상대 경로 오기재, 트레일링 슬래시·쿼리 파라미터(`?utm_*`, `?page=`)·`www`/HTTP 중복 URL 정규화
   - `<html lang="...">` 속성 누락 및 다국어 사이트의 `hreflang`(상호 참조·`x-default`) 정합성
2. 소셜 공유 카드 (Open Graph & Twitter Card):
   - `og:title`, `og:description`, `og:image`(절대 URL·실제 접근 가능·권장 비율 1200×630), `og:url`, `og:type`, `twitter:card` 설정 여부
   - 동적 상세 페이지(게시글/상품)가 개별 정보 대신 사이트 공통 OG 메타를 그대로 노출하는 문제
3. 구조화 데이터 (JSON-LD / Schema.org):
   - 서비스 유형에 맞는 스키마(`Organization`, `WebSite`, `Article`, `Product`, `FAQPage`, `BreadcrumbList` 등) 적용 여부
   - JSON-LD 문법 오류, 필수 필드 누락, 실제 화면 내용과 불일치하는 데이터
4. 마크업 구조 · 내부 링크 · 검색 CWV 신호:
   - 페이지당 단일 `<h1>` 원칙 및 헤딩 계층(`h1` → `h2` → `h3`) 건너뛰기/오남용(스타일 목적 헤딩 사용)
   - 크롤 가능한 `<a href>` 대신 `<div onClick>`/`<button>`으로 주요 페이지 이동을 구현해 크롤러가 링크를 따라가지 못하는 구조, 깨진 내부 링크(404)
   - LCP 히어로 이미지에 `loading="lazy"` 오적용, 이미지 `width`/`height`(CLS 유발) 및 의미 있는 `alt` 누락
5. AI 검색 및 에이전트 접근성 (해당 시):
   - 공개 문서·SaaS·콘텐츠 사이트의 `llms.txt`(또는 마크다운/구조화 요약 엔드포인트) 유무 및 최신성
   - `robots.txt` 내 AI 크롤러(`GPTBot`, `ClaudeBot`, `PerplexityBot`, `OAI-SearchBot` 등) 허용/차단 정책이 서비스 전략과 의도대로 일치하는지 확인

[출력 형식]
1. 공개 라우트별 SEO 메타·OG·JSON-LD 커버리지 요약 표
2. 최우선 개선 Top 15 (`파일 경로:라인`, 문제 유형, 검색/공유 영향, 구체적 수정안)
3. 즉시 적용 가능한 메타데이터 템플릿 및 JSON-LD 초안
```
