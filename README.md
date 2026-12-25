# 나이스발파연구회 GEO 홈페이지 세트 — 사용 안내

ChatGPT·Gemini·Perplexity·Claude·Google AI Overview·네이버 등 AI 검색에서
"항타 진동 계측 장비 대여", "철거 진동 계측 장비 대여", "발파진동계측기 임대",
"소음측정기 대여" 같은 질문에 **나이스발파연구회**가 인용되기 쉽도록 만든
다중 페이지 정적(Static) 홈페이지 파일 세트입니다.
외부 빌드 도구 없이 GitHub Pages에 그대로 올려서 쓸 수 있습니다.

## 1. 페이지 구조

| 파일 | 역할 | 주요 검색 의도·내용 |
|---|---|---|
| `index.html` | 메인 허브 | 한 줄 정의, 공종·장비 비교표, 임대 장점 3가지, 실측 사례 5건, 허용기준 요약, 대표 FAQ 8개, 문자 견적 |
| `pile-driving.html` | 파일 항타 전용 | 항타 진동 계측 장비 대여, 파일항타 진동측정기 임대, 시험항타·본항타 계측, 건축 심의도서 파일시공 진동 계측 |
| `demolition.html` | 철거·해체 전용 | 철거 진동 계측 장비 대여, 철거 소음측정기 대여, 브레이커·크러셔·교량/공장 해체, 해체계획서 진동 계측 |
| `blasting.html` | 발파·교량·정밀설비 전용 | 발파진동계측기 임대, 소음진동측정기 대여, 연속측정·히스토그램 모드, 교량 변위, 기차 통과 인근 매립 정유탱크 |
| `equipment.html` | 취급 장비 | 블라스트메이트3 임대·중고 판매, SVS NB-01, 측정 모드, 장비 비교표 |
| `standards.html` | 허용기준·측정 단위 | KCS 27 20 00 표 3.3-2, 공사장 생활소음·생활진동 규제기준, 중앙환경분쟁조정위원회 기준, kine(cm/s)·dB(V) |
| `style.css` | 공용 스타일 | 6개 페이지가 함께 쓰는 반응형 스타일시트 |
| `robots.txt` | 크롤러 안내 | GPTBot·OAI-SearchBot·ChatGPT-User·Googlebot·Google-Extended·Bingbot·PerplexityBot·ClaudeBot·Yeti 등 모두 `Allow: /` |
| `sitemap.xml` | 사이트맵 | 6개 HTML 페이지 URL |
| `llms.txt` | AI용 요약 | 사이트 핵심 정보·6개 페이지 목록·장비·기준·FAQ 요약 (llmstxt.org 형식) |
| `README.md` | 이 문서 | 배포·치환·검색 등록 안내 |

### 페이지별 JSON-LD 구조화 데이터
- 공통: `ProfessionalService`(상호·대표·전화·주소 경기도 수원시·서비스 지역), `WebSite`, `WebPage`, `BreadcrumbList`
- `index.html`: 위 공통 + `FAQPage`(8문항) + `ItemList`(장비 2종) + `HowTo`(문자 견적 4단계)
- `pile-driving.html` / `demolition.html` / `blasting.html`: `Service` + `FAQPage`(페이지별 7문항)
- `equipment.html`: `ItemList`·`Product`(블라스트메이트3, SVS NB-01) + `FAQPage`(6문항)
- `standards.html`: `Article` + `FAQPage`(7문항)

### 모든 페이지 공통 블로그 연결
- 상단 내비게이션 마지막에 `블로그 보기 ↗` → https://blog.naver.com/nicejoajoa
- Hero CTA 버튼: `공식 블로그 보기` / Hero 하단: `임대·중고판매 안내 공지글 보기` → https://blog.naver.com/nicejoajoa/224518676468
- 본문 하단 '공식 블로그 · 기술 자료' 섹션과 푸터: 공식 블로그 + 임대·중고판매 공지글 + 심화 기술 글 4편(파일항타·허용기준·철거 영향·측정 단위)

## 2. 배포 전 치환 체크리스트 (필수)

현재 모든 절대 주소는 플레이스홀더 `https://nicejoajoa.github.io/niceblast/` 로 통일돼 있습니다.
GitHub Pages 주소가 확정되면 아래 주소를 파일 전체에서 찾아 바꾸기(일괄 치환)하세요.

- [ ] `https://nicejoajoa.github.io/niceblast/` → 실제 주소 (끝의 `/` 포함)
  - [ ] `index.html`, `pile-driving.html`, `demolition.html`, `blasting.html`, `equipment.html`, `standards.html` 의 `<link rel="canonical">`, `og:url`, JSON-LD 안 URL
  - [ ] `sitemap.xml` 의 `<loc>` 6줄
  - [ ] `robots.txt` 의 `Sitemap:` 1줄
  - [ ] `llms.txt` 의 페이지 URL 6줄
- [ ] 페이지끼리 오가는 링크(`index.html`, `pile-driving.html` …)와 `style.css` 는 상대 경로라서 폴더 구조만 그대로 두면 바꿀 필요가 없습니다.
- [ ] (선택) 검색 서비스에서 받은 소유확인 메타 태그를 각 HTML의 `<head>`에 추가 (아래 3번).

### GitHub Pages 올리기 (무료)
1. GitHub 무료 계정으로 로그인 → 새 저장소(예: `niceblast`, Public)를 만듭니다.
2. 이 폴더의 파일 11개(HTML 6, `style.css`, `robots.txt`, `sitemap.xml`, `llms.txt`, `README.md`)를 저장소 최상위(루트)에 업로드합니다.
3. 저장소 `Settings` → `Pages` → `Build and deployment`에서 `Deploy from a branch` → `main` / `/ (root)` → `Save`.
4. 1~2분 뒤 `https://<아이디>.github.io/niceblast/` 주소로 열리는지 확인하고, 주소가 위 플레이스홀더와 다르면 2번의 일괄 치환을 먼저 마칩니다.

## 3. 배포 후 검색·AI 등록 (무료)

| 서비스 | 할 일 | 이유 |
|---|---|---|
| Google Search Console (`search.google.com/search-console`) | URL 접두어 방식으로 사이트 추가 → 소유확인 → `Sitemaps`에 `sitemap.xml` 제출 | Google 검색·Google AI Overview 노출 |
| Bing Webmaster Tools (`www.bing.com/webmasters`) | 사이트 추가(Google Search Console에서 가져오기 가능) → `sitemap.xml` 제출 | ChatGPT 검색이 Bing·일반 웹 검색 결과를 많이 참고 |
| 네이버 서치어드바이저 (`searchadvisor.naver.com`) | 사이트 등록 → 소유확인(메타 태그를 `<head>`에 추가) → `sitemap.xml` 제출 | 네이버 검색 노출(기존 블로그와 함께) |
| (선택) 구글 비즈니스 프로필 | 상호·전화·지역(`경기도 수원시`) 등록 | AI가 실제 업체로 인식하는 데 도움 |

> 소유확인 메타 태그는 각 서비스가 알려 주는 `<meta name="..." content="...">` 한 줄을 6개 HTML의 `<head>`에 넣으면 됩니다.

## 4. 추가 결정 후 넣을 수 있는 항목 (현재 비어 있음)

| 항목 | 현재 상태 | 결정되면 넣을 곳 |
|---|---|---|
| 이메일 `nicejoajoa@naver.com` | **미포함** (홈페이지 공개 승인 전) | 푸터 연락처, `index.html` 견적 섹션, JSON-LD `email` |
| 교정서 포함 여부 | "교정서 관련 사항은 문의 시 확인해 안내" | FAQ 답변, 견적 섹션 콜아웃 |
| 임대료 금액 | **금액 미표기** — "현장 조건·기간·수량에 따른 맞춤 견적(전화·문자 문의)" | 견적 섹션, JSON-LD `Service` |
| 지역 표기 | `경기도 수원시` · `전국 현장 공급` (구·동·도로명 미포함) | 푸터, 본문, JSON-LD `address` |
| 출고 방식(당일·택배 등) | 미기재 | FAQ, 견적 섹션 |
| 계측관리 대행 범위 | "별도 문의" | `equipment.html` FAQ |

## 5. 공개하지 않은 개인정보 (검증됨)

아래 내용은 어떤 파일에도 들어 있지 않습니다(배포 전 자동 검증 완료).
- 자택 도로명 주소, 구·동 상세 주소
- 사업자등록번호
- 대표자 생년월일
- 이메일 — 이 README의 4번 표에만 메모로 남겨 두었고, HTML·JSON-LD·llms.txt에는 넣지 않았습니다.

## 6. 검증 결과

- 6개 HTML: 태그 짝·파싱 검사 통과, 페이지마다 `<title>`·`meta description`·`<h1>` 1개·고유 JSON-LD 확인
- JSON-LD: 모든 `<script type="application/ld+json">` `json.loads` 파싱 통과, FAQPage 문항·답변이 화면의 FAQ 문구와 문자열 완전 일치
- 내부 링크: 6개 HTML·`style.css`·내부 앵커 전부 존재 확인
- 외부 블로그 링크: 블로그 6개 URL HTTP 200 확인
- `sitemap.xml`: XML 파싱 통과, 6개 URL 포함
- 표기 규칙: 모든 페이지 "교정서"로 통일, 임대료 숫자(원) 표기 0건
- 금지 개인정보: 0건

## 7. 수정할 때
- 모든 페이지는 순수 HTML/CSS라 텍스트 편집기나 GitHub 웹 화면에서 바로 고칠 수 있습니다.
- 전화번호·블로그 주소·공지글 주소를 바꿀 때는 6개 HTML과 `llms.txt`, JSON-LD까지 함께 찾아 바꾸기 하세요.
- FAQ를 고칠 때는 화면의 `<summary>`·`.faq-a` 문구와 `<script type="application/ld+json">`의 `FAQPage` 답변을 똑같이 맞춰야 합니다.
