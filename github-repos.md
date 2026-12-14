# GitHub 레포지토리 모음

- 정리 기준: 이름 / URL / 설명
- 분류 기준: 사용 형태(에이전트에 설치 vs 별도 프로그램) → 용도(코딩 / 콘텐츠 생성 / 기타)
- 모든 항목은 2026-12-13 기준 각 레포의 README를 직접 확인하고 정리했습니다.

---

# 1. AI 에이전트에 설치해서 쓰는 형태

MCP, Skill, 플러그인, 규칙 파일처럼 Claude Code · Codex · Cursor 같은 에이전트에 붙여서 쓰는 도구들입니다.

## 1-1. 코딩에 도움되는 것

### 코드베이스 이해 · 토큰 절약

#### Trail-code
- URL: https://github.com/trailhq/Trail-Code
- 설명: 코드를 함수 단위로 미리 분석해 "코드 지도"를 만들어 두고, 프롬프트를 보낼 때마다 관련 파일과 함수를 에이전트에게 자동으로 전달합니다. 팀이 반복해서 알려준 내용도 `.trail/`에 학습 내용으로 저장합니다. (이전 이름: graft)

#### codebase-memory-mcp
- URL: https://github.com/DeusData/codebase-memory-mcp
- 설명: 코드 전체를 함수·클래스·호출 관계의 지식 그래프로 색인해 두는 MCP 서버입니다. 파일을 하나씩 열어 탐색하는 대신 그래프를 조회하므로 토큰이 크게 줄어듭니다. (제작자 논문 기준, 파일을 하나씩 탐색할 때보다 토큰 사용량 10분의 1, 도구 호출 2.1배 감소) C로 만든 단일 실행 파일이라 Python이나 Node 같은 런타임이 필요 없고, Windows 설치 스크립트를 제공합니다. 문서, 설정 파일, Docker·Kubernetes·Terraform 같은 인프라 설정까지 함께 색인합니다.

#### Headroom
- URL: https://github.com/headroomlabs-ai/headroom
- 설명: 에이전트가 읽는 도구 출력, 로그, 파일, RAG 조각, 대화 기록을 LLM에 보내기 전에 압축해서 입력 토큰을 줄여 줍니다. 압축은 내 컴퓨터에서 처리되고 내용이 외부로 나가지 않습니다. 제작자 측정 기준 에이전트 작업에서 21~57%, 반복되는 JSON·로그에서는 90% 이상 줄어들고, 일반 문장은 거의 줄지 않습니다. `headroom wrap claude`처럼 에이전트를 감싸서 쓰거나, Python 라이브러리·프록시·MCP 서버로 붙일 수 있습니다. (`pip install headroom-ai`)

#### Graphify
- URL: https://github.com/Graphify-Labs/graphify
- 설명: 코드뿐 아니라 문서, SQL 스키마, 설정 파일, PDF까지 하나의 지식 그래프로 만들어 주는 스킬입니다. 에이전트에서 `/graphify`를 실행하면 프로젝트를 그래프로 정리하고, 이후엔 파일을 grep으로 뒤지는 대신 그래프를 조회합니다. 로컬에서 코드 구조(AST)를 분석해 만들고 벡터 DB는 쓰지 않습니다. Claude Code, Cursor, Codex, Gemini CLI를 지원합니다. (`uv tool install graphifyy` 후 `graphify install`)

#### context-mode
- URL: https://github.com/mksglu/context-mode
- 설명: 에이전트가 파일을 읽거나 명령을 실행하거나 웹페이지를 가져올 때 나오는 큰 출력이 대화 맥락에 그대로 쌓이지 않게 막아 주는 플러그인입니다. 작업은 로컬 샌드박스(`ctx_execute`)에서 돌리고, 전체 출력은 내 컴퓨터의 SQLite 색인(`~/.context-mode`)에 저장한 뒤, 에이전트에는 필요한 부분만 검색(`ctx_search`)해서 넘겨줍니다. 세션이 끊겨도 이전 작업 내용을 이어받는 `ctx_resume`도 있습니다. 무료이고 외부로 데이터를 보내지 않으며, 설치 후에는 오프라인으로도 동작합니다. Claude Code, Codex, OpenCode 등 11개 에이전트를 지원합니다. (`claude plugin marketplace add mksglu/context-mode` 후 `claude plugin install context-mode@context-mode`)
- 참고: 별도의 유료 서비스(Context Mode Gateway)도 있지만, 플러그인 자체는 무료입니다.

### 장기 기억

#### Hindsight
- URL: https://github.com/hindsightai/hindsight
- 설명: 에이전트에게 장기 기억을 주는 메모리 시스템입니다. 정보를 저장(retain), 꺼내기(recall), 쌓인 경험을 바탕으로 판단 정리(reflect)하는 세 가지 동작을 제공합니다. Docker로 서버를 띄운 뒤 에이전트와 연결해서 씁니다. (레포가 `vectorize-io/hindsight`에서 이전됨)

### 코드 품질 · 검증

#### Ponytail
- URL: https://github.com/DietrichGebert/ponytail
- 설명: 에이전트를 "가장 게으른 시니어 개발자"처럼 일하게 만드는 프롬프트입니다. 코드를 새로 쓰기 전에 "꼭 필요한가 → 이미 코드에 있나 → 표준 라이브러리로 되나 → 설치된 의존성으로 되나" 순서로 확인하게 해서 코드량을 줄입니다. 대신 보안, 데이터 손실 처리, 접근성은 줄이지 않습니다. 플러그인으로 설치하면 매 세션 자동으로 켜지고, 다음 명령도 함께 들어옵니다: `/ponytail-review`(변경분의 버그·보안·불필요한 코드 리뷰), `/ponytail-audit`(저장소 전체 점검), `/ponytail-task-to-pr`(작업을 리뷰된 PR로 만들기). 제작자 벤치마크 기준으로, 스킬 없이 작업할 때보다 코드량 47%, 비용 74% 수준입니다. 핵심 프롬프트(`AGENTS.md`)만 CLAUDE.md에 옮겨 쓸 수도 있습니다.

#### Anti Slop
- URL: https://github.com/dmmulroy/anti-slop
- 설명: TypeScript/JavaScript용 Oxlint 규칙 모음입니다. 근거 없는 타입 단언처럼 AI가 흔히 만드는 허술한 코드 패턴을 린트 단계에서 실패시킵니다. (글투가 아니라 코드 쪽 규칙입니다.)

#### Codex plugin for Claude Code (codex-plugin-cc)
- URL: https://github.com/openai/codex-plugin-cc
- 설명: OpenAI가 공식 공개한 Claude Code 플러그인으로, Claude Code 안에서 OpenAI Codex에게 코드 리뷰를 맡기거나 작업을 넘길 수 있습니다. `/codex:review`(현재 변경분 일반 리뷰, 코드 수정 없음), `/codex:adversarial-review`(방향을 지정해 허점을 파고드는 리뷰), `/codex:rescue`(막힌 작업이나 수정 작업을 Codex에 넘기기), `/codex:status`·`/codex:result`·`/codex:cancel`(백그라운드 작업 확인·관리) 명령을 제공합니다. ChatGPT 구독(무료 포함)이나 OpenAI API 키가 필요하고, 사용량은 Codex 사용 한도에서 차감됩니다. (`/plugin marketplace add openai/codex-plugin-cc` → `/plugin install codex@openai-codex` → `/codex:setup`)
- 주의: `/codex:setup --enable-review-gate`로 켜는 "리뷰 게이트"는 Claude가 답변을 마칠 때마다 Codex 리뷰를 자동으로 돌립니다. 이때 Claude와 Codex가 서로 주고받으며 오래 반복될 수 있고, 사용 한도가 빠르게 소진될 수 있습니다. 세션을 직접 지켜볼 때만 켜세요.

#### Verification Before Completion
- URL: https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md
- 설명: "완료했다 / 고쳤다 / 테스트 통과했다"고 말하기 전에, 그 주장을 증명하는 명령을 새로 실행하고 출력까지 확인하게 하는 스킬입니다. 핵심 원칙은 "검증 증거 없이 완료를 주장하지 않는다"입니다. superpowers(개발 방법론 스킬 프레임워크)에 들어 있는 스킬 중 하나라서, 이 파일만 가져가도 되고 superpowers 전체를 설치해도 됩니다.

#### andrej-karpathy-skills
- URL: https://github.com/multica-ai/andrej-karpathy-skills
- 설명: 이름과 달리 스킬 모음이 아니라 `CLAUDE.md` 파일 하나입니다. 안드레이 카파시가 지적한 LLM 코딩의 문제(확인 없이 가정하고 진행하기, 과하게 복잡한 코드, 요청 범위 밖까지 고치기)를 막는 4가지 원칙을 담았습니다: 코딩 전에 먼저 생각하기, 단순함 우선, 필요한 부분만 고치기, 목표 기준으로 실행하기. Cursor에서 쓰는 방법도 안내합니다.

### 보안

#### Security Audit Skill
- URL: https://github.com/cloudflare/security-audit-skill
- 설명: Cloudflare가 공개한 보안 감사 스킬입니다. 코드를 여러 단계로 나눠 점검하고, 발견한 취약점을 별도로 한 번 더 검증해서 기계가 읽을 수 있는 형태로 정리합니다. Claude Code, Codex, OpenCode 등에서 쓸 수 있습니다. (검색 도구가 아니라 감사 도구입니다.)

### 워크플로우 · 스킬 · 에이전트 모음

#### gstack
- URL: https://github.com/garrytan/gstack
- 설명: Y Combinator CEO Garry Tan이 만든 스킬 모음으로, 에이전트가 쓴 코드를 믿고 배포할 수 있게 하는 데 초점을 둡니다. 역할별 슬래시 명령을 제공합니다: `/office-hours`(아이디어에 반론 제기), `/review`(변경분에서 실제 버그 찾기), `/qa`(실제 브라우저로 테스트), `/gstack-ship`(리뷰·테스트 후 PR 생성). 위험한 명령을 막는 가드도 들어 있습니다. Claude Code, Codex 등을 지원합니다.

#### ECC (affaan-m/ECC)
- URL: https://github.com/affaan-m/ECC
- 설명: 에이전트에게 "구현 전에 계획 → 테스트로 검증 → 새 맥락에서 자기 작업 검토 → 중요한 내용 기억 → 반복되는 성공을 스킬로 저장"하는 엔지니어링 체계를 한 번에 설치해 주는 패키지입니다. 스킬, 메모리, 보안 기능이 함께 들어 있습니다. Claude Code에서 가장 잘 동작하고 Codex, OpenCode, Cursor도 지원합니다. `npx ecc-universal setup` 또는 Claude Code 플러그인(`ecc@ecc`)으로 설치합니다.
- 주의: README가 공식 채널(이 GitHub 레포, npm `ecc-universal`·`ecc-agentshield`, ecc.tools)에서만 설치하라고 경고합니다. 비공식 미러에는 악성코드가 있을 수 있습니다.

#### mattpocock/skills
- URL: https://github.com/mattpocock/skills
- 설명: Matt Pocock이 실무에서 매일 쓰는 엔지니어링 스킬 모음입니다. 작업 과정 전체를 통제하는 프레임워크(GSD, BMAD, Spec-Kit 등) 대신, 작고 조합하기 쉬운 스킬을 지향합니다. 예: `/grill-me`(요구사항을 집요하게 질문), `to-spec`·`to-tickets`(스펙과 티켓으로 정리), `tdd`, `diagnosing-bugs`, `code-review`, `handoff`. Claude Code 플러그인(`claude plugin install mattpocock-skills@claude-plugins-official`) 또는 skills.sh로 설치합니다.

#### claude-code-templates
- URL: https://github.com/davila7/claude-code-templates
- 설명: Claude Code용 에이전트, 커맨드, 훅, MCP, 설정 등 400개 이상의 구성 요소 카탈로그입니다. `npx claude-code-templates@latest`로 목록에서 골라 설치합니다. (웹: aitmpl.com)

#### Agency Agents
- URL: https://github.com/msitarzewski/agency-agents
- 설명: 엔지니어링, 디자인, 마케팅, 영업, 광고, 제품, QA, 보안, 게임 개발, 재무, 의료 등 부서별로 나뉜 전문가 에이전트 모음입니다. 각 에이전트에 성격, 작업 절차, 결과물 형식이 정해져 있습니다. Claude Code, Cursor, Codex, Gemini 등에 설치할 수 있고, 클릭 한 번으로 설치해 주는 데스크톱 앱(macOS·Linux·Windows)도 있습니다.

#### Ruflo
- URL: https://github.com/ruvnet/ruflo
- 설명: Claude Code와 Codex 위에 얹는 "메타 하네스"입니다. 프로젝트 폴더에서 `npx ruflo@latest init`을 실행하면 ruflo의 에이전트, 훅, 메모리, MCP 서버가 프로젝트에 추가되고, Claude Code가 다음 실행부터 이를 사용합니다. 여러 에이전트를 무리(swarm)로 묶어 조율하는 기능과 적응형 메모리를 내세웁니다.

## 1-2. 이미지 · 영상 · 디자인 · 글 등 콘텐츠 생성에 도움되는 것

### 디자인 · UI

> **impeccable vs unslop** (2026-12-14 기준)
>
> | | impeccable | unslop |
> |---|---|---|
> | GitHub 스타 | 약 12만 6천 | 약 580 |
> | 마지막 업데이트 | 2026-12 (지금도 활발히 업데이트 중) | 2026-03 (공개 후 업데이트 없음) |
> | 방식 | 이미 만들어진 디자인 명령 24개로 바로 수정·리뷰 | 내 모델의 결과물을 직접 생성·분석해 "피할 패턴" 목록을 새로 만듦 |
> | 추천 | 일반적인 UI 작업이라면 이쪽 | 특정 모델·분야에 맞춘 회피 목록을 직접 만들고 싶을 때 |

#### impeccable
- URL: https://github.com/pbakaus/impeccable
- 설명: AI가 만든 화면의 뻔한 티(모든 곳에 Inter 폰트, 보라→파랑 그라데이션, 카드 안에 또 카드 등)를 없애고 디자인 완성도를 높이는 스킬입니다. 프로젝트마다 `/impeccable init`을 한 번 실행하면 코드를 읽고 필요한 것만 물어본 뒤 `PRODUCT.md`를 만들고, 이후 명령은 모두 이 파일을 참고합니다. 명령은 24개입니다. 방향 조정(`bolder` 더 과감하게, `quieter` 덜 요란하게, `distill` 불필요한 요소 빼기, `typeset` 글꼴·위계 정리), 리뷰(`critique` 점수를 매기는 UX 리뷰, `audit` 기술 품질 보고서), 마무리(`polish` 배포 전 마지막 다듬기, `harden` 에러·다국어·화면 넘침 처리, `adapt` 화면 크기 대응)로 나뉩니다. `live` 모드에서는 브라우저에서 요소를 골라 여러 디자인 시안을 바로 바꿔 보고, 고른 시안을 소스 코드에 반영할 수 있습니다. 에이전트가 UI 파일을 고칠 때마다 AI 티를 검사하는 훅도 들어 있고, `npx impeccable detect src/`로 CI나 터미널에서 따로 돌릴 수도 있습니다. Claude Code, Codex, Gemini CLI, OpenCode 등 20개 가까운 에이전트를 지원합니다. (`npx impeccable install`, 계정 필요 없음)

#### unslop
- URL: https://github.com/mshumer/unslop
- 설명: 모델이 습관적으로 내놓는 뻔한 패턴을 실제로 측정해서 "이런 건 피하라"는 지시 파일(`skill.md`)을 만들어 주는 도구입니다. 분야를 정해 주면 Claude Code로 결과물을 많이 만들어 보고(화면이면 스크린샷까지 찍어) 반복되는 패턴을 분석한 뒤, 적용 전후 결과를 비교해 줍니다. 바로 쓸 수 있는 React 디자인 프로필(`profiles/react-design.md`)도 들어 있습니다.

#### ui-ux-pro-max-skill
- URL: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- 설명: 서비스 종류와 플랫폼에 맞는 UI 스타일, 색상 팔레트, 기술 스택별 UI/UX 규칙을 제공하는 디자인 스킬입니다.
- 주의: 2.5.0 이하 버전에 보안 취약점(CVE-2026-7595 코드 주입, CVE-2026-7596 XSS)이 보고되어 있습니다. 최신 버전(2026-12 기준 v2.15.0)으로 설치하세요.

#### diagram-design
- URL: https://github.com/cathrynlavery/diagram-design
- 설명: 아키텍처, 플로우차트 등 다이어그램을 HTML+SVG 파일 하나로 만들어 주는 스킬입니다. 웹사이트를 읽어 브랜드 색상과 폰트를 자동으로 맞춥니다.

#### awesome-design-md
- URL: https://github.com/VoltAgent/awesome-design-md
- 설명: 유명 서비스·브랜드 웹사이트의 디자인 시스템을 분석해 `DESIGN.md`라는 마크다운 파일로 정리한 모음입니다. 원하는 파일을 프로젝트 루트에 넣고 "이런 느낌으로 페이지 만들어 줘"라고 하면, 에이전트가 그 파일의 디자인 토큰과 규칙에 맞춰 일관된 UI를 만듭니다. 별도 도구 없이 마크다운 파일만 있으면 됩니다.

### 글쓰기

#### humanizer
- URL: https://github.com/blader/humanizer
- 설명: 글에서 AI가 쓴 티가 나는 패턴(과장된 표현, 뻔한 마무리 등 25개 범주)을 찾아 사람이 쓴 것처럼 고쳐 주는 스킬입니다. 한 번 고친 뒤 스스로 다시 점검하는 2단계로 동작합니다.

### 영상

#### OpenMontage
- URL: https://github.com/OpenMontageInc/OpenMontage
- 설명: 영상 기획, 대본, 에셋 생성, 편집, 합성까지 에이전트가 단계별로 진행하는 영상 제작 파이프라인입니다. 제작 전에 예상 비용을 보여주고, 주요 단계마다 사용자 승인을 받습니다. Claude Code 같은 에이전트에서 열어서 사용합니다. (레포가 `calesthio/OpenMontage`에서 이전됨)

## 1-3. 기타

#### Attention Span
- URL: https://github.com/alexgreensh/attention-span
- 설명: Claude Code의 답변 방식을 바꾸는 출력 스타일 모음입니다. 코드 작업 방식은 그대로 두고, 말하는 방식만 바꿉니다. 결론을 먼저 말하고, 쉬운 말로 짧게, 훑어보기 쉽게 정리합니다(ADHD 친화적). 스타일은 `attention-kind`, `spartan`, `rundown` 3가지입니다. 플러그인으로 설치하면 스타일을 바꾸는 `/style` 명령과, 해당 대화에서만 적용되는 `/attention-kind`, `/spartan`, `/rundown`, `/tldr` 스킬이 함께 들어옵니다. Codex에서도 `AGENTS.md`에 붙여서 쓸 수 있습니다. (`/plugin install attention-span --marketplace alexgreensh/attention-span`)

#### financial-services
- URL: https://github.com/anthropics/financial-services
- 설명: Anthropic 공식 금융 업무용 에이전트·스킬·데이터 커넥터 모음입니다. 투자은행, 주식 리서치, 사모펀드, 자산관리 업무를 다룹니다.

#### korean-law-mcp
- URL: https://github.com/chrisryugj/korean-law-mcp
- 설명: 법제처 Open API(42개)를 도구 10개로 묶은 한국 법령 MCP 서버입니다. 법령 조문, 판례, 행정규칙, 자치법규(조례), 별표·서식, 헌재 결정, 조세심판례를 조회하고, AI가 쓴 법령 인용이 실제 원문과 맞는지 검증합니다. 벌칙·과태료 찾기, 시점별 적용 법령 판단, 신구조문대비표 작성도 됩니다. Claude Code 플러그인(`/plugin marketplace add chrisryugj/korean-law-mcp` → `/plugin install korean-law@korean-law-marketplace`)은 키 없이 공개 서버를 쓰고, 법제처 인증키(OC, 무료)를 받으면 `npx korean-law-mcp setup`으로 내 PC에서 직접 돌릴 수도 있습니다. MIT 라이선스.

#### AI Job Search
- URL: https://github.com/ai-job-search-dev/ai-job-search
- 설명: Claude Code 위에서 돌아가는 구직 지원 프레임워크입니다. 레포를 포크해서 내 프로필을 채우면 채용 공고 평가, 공고에 맞춘 이력서 수정, 커버레터 작성, 면접 준비를 해 줍니다. 모든 작업이 내 컴퓨터에서 진행됩니다. (레포가 `MadsLorentzen/ai-job-search`에서 이전됨)

---

# 2. 별도 프로그램처럼 설치해서 쓰는 형태

독립적으로 설치하거나 실행하는 앱, 서버, 프레임워크, 학습 자료입니다.

## 2-1. 코딩에 도움되는 것

### 코딩 에이전트 본체 (하네스)

#### OpenCode
- URL: https://github.com/anomalyco/opencode
- 설명: Claude Code와 비슷한 형태의 오픈소스 코딩 에이전트입니다. CLI와 데스크톱 앱(베타)으로 쓸 수 있습니다. 모든 권한을 가진 `build` 에이전트와, 파일 수정 없이 분석·계획만 하는 읽기 전용 `plan` 에이전트를 `Tab` 키로 전환해서 씁니다.

#### DeepSeek Harness
- URL: https://github.com/deepseek-ai/deepseek-harness
- 설명: DeepSeek이 공개한 에이전트 하네스(`dsh`)입니다. 모델, 도구, 스킬, UI까지 모든 기능이 플러그인 구조입니다. `npx @deepseek-ai/dsh web`으로 웹 UI를 실행합니다. 현재 개발자 프리뷰라 호환성이 깨지는 변경이 있을 수 있습니다.

#### claw-code
- URL: https://github.com/ultraworkers/claw-code
- 설명: `claw`라는 CLI 코딩 에이전트 하네스를 Rust로 구현한 레포입니다.
- 주의: README 스스로 "실사용 제품이 아니라 에이전트가 자동으로 관리하는 전시물에 가깝다"고 밝히고, 실제 작업용으로는 LazyCodex(https://github.com/code-yeongyu/lazycodex)나 Gajae-Code(https://github.com/Yeachan-Heo/gajae-code)를 권합니다. Claude 구독 로그인은 지원하지 않고 API 키(`ANTHROPIC_API_KEY` 등)가 필요합니다.

### 여러 에이전트 운영 · 지휘

#### Paperclip
- URL: https://github.com/paperclipai/paperclip
- 설명: 여러 AI 에이전트를 하나의 "회사"처럼 운영하는 오픈소스 오케스트레이션 서버(Node.js + React UI)입니다. 조직도, 목표, 예산, 작업 배정을 한 대시보드에서 관리하고, Claude Code·Codex·OpenClaw 등 기존 에이전트를 묶어서 일을 시킵니다. `npx paperclipai onboard --yes`로 시작합니다.

#### Orca
- URL: https://github.com/stablyai/orca
- 설명: 여러 코딩 에이전트를 한곳에서 돌리는 에이전트 IDE(데스크톱 앱)입니다. 내 Claude Code·Codex 구독을 그대로 사용합니다. 큰 작업을 맡기면 에이전트가 일을 나눠 각자의 작업 공간에서 워커 에이전트를 돌린 뒤 결과를 모아 줍니다. Slack·Linear·GitHub에서 봇에게 버그 수정을 맡기면 테스트된 PR로 돌려받을 수 있고, 원격 서버·SSH·클라우드 VM 실행과 모바일 앱(알림, 답장)도 지원합니다.

## 2-2. 이미지 · 영상 · 음성 등 콘텐츠 생성에 도움되는 것

### 이미지 · 영상

#### ComfyUI
- URL: https://github.com/Comfy-Org/ComfyUI
- 설명: 노드를 선으로 연결하는 방식으로 이미지, 영상, 3D, 오디오 생성 흐름을 구성하는 도구입니다. 최신 오픈소스 생성 모델을 바로 지원하고, 내 컴퓨터에서 돌리는 것이 기본입니다. 화면(GUI)뿐 아니라 API·백엔드로도 쓸 수 있습니다.

#### Remotion
- URL: https://github.com/remotion-dev/remotion
- 설명: React 코드로 영상을 만드는 프레임워크입니다. 영상을 코드로 관리하므로 템플릿화, 대량 렌더링, 자동화에 강합니다. 에이전트에게 아이디어를 말해 영상을 만들게 하거나, 편집기처럼 직접 다듬을 수도 있습니다.
- 주의: 일반 오픈소스 라이선스가 아닙니다. 개인, 직원 3명 이하 회사, 비영리 단체는 상업적 용도까지 무료이고, 그 외 회사는 회사용 라이선스를 사야 합니다.

#### HyperFrames
- URL: https://github.com/heygen-com/hyperframes
- 설명: HeyGen이 만든 오픈소스 AI 영상 편집기입니다. 장면을 HTML·CSS·JS로 작성하면 MP4로 렌더링하는 프레임워크(Apache 2.0)가 바탕이라, "제목 더 크게", "컷 더 빠르게"처럼 요청하면 그 부분만 바뀝니다. 내 영상을 편집하거나 새 영상을 만들 수 있고, Claude Code·Codex 스킬(`npx skills add heygen-com/hyperframes`) 또는 무료 Studio 앱으로 씁니다.

#### pixelfx
- URL: https://github.com/patch-gg/pixelfx
- 설명: 불, 폭발, 마법, 날씨, UI 효과 등 244개의 픽셀 아트 이펙트·애니메이션을 각각 작은 코드로 담은 모음입니다. 바로 재생해 보고 색을 바꾸거나, 브라우저 게임에 넣거나, 다른 게임 엔진용 스프라이트 시트로 내보낼 수 있습니다. 새 이펙트를 만들어 주는 Claude Code 스킬도 들어 있습니다. (일반 이미지 생성 도구라기보다 게임용 이펙트 라이브러리에 가깝습니다.)

### 음성

#### VoiceStudio
- URL: https://github.com/debpalash/VoiceStudio
- 설명: ElevenLabs 같은 음성 AI 서비스를 내 기기에서 돌릴 수 있게 한 오픈소스 대안입니다. 음성 복제, 음성 디자인, 영상 더빙, 받아쓰기, 음성→텍스트 변환, 오디오북 제작을 646개 언어로 지원합니다. 데스크톱 앱은 무료·로컬이고, 별도로 유료 Pro·Cloud 버전이 있습니다. MCP 서버, 로컬 API, CLI를 제공해서 Claude Code 같은 에이전트가 음성 생성·받아쓰기를 직접 호출할 수 있습니다. 라이선스는 AGPL-3.0입니다.

## 2-3. 기타

### 모델 · 실험

#### Bonsai-demo
- URL: https://github.com/PrismML-Eng/Bonsai-demo
- 설명: 1비트·삼진(ternary) 방식으로 극단적으로 줄인 Bonsai 언어모델을 내 컴퓨터에서 실행해 보는 데모입니다. `setup.sh` 한 번으로 모델과 실행 파일을 내려받고, Mac(Metal), Linux/Windows(CUDA 등), CPU에서 돌아갑니다.

#### autoresearch
- URL: https://github.com/karpathy/autoresearch
- 설명: 안드레이 카파시가 공개한 실험으로, AI 에이전트에게 작은 LLM 학습 코드(nanochat의 단일 GPU 버전)를 맡기고 밤새 스스로 연구하게 합니다. 에이전트가 코드를 고치고 → 5분 학습하고 → 결과가 좋아졌으면 남기고 아니면 버리기를 반복하고, 아침에 실험 기록을 확인합니다. 사람은 파이썬 코드 대신 에이전트 지시문인 `program.md`를 다듬습니다.
- 주의: NVIDIA GPU 1개가 필요합니다(H100에서 테스트됨).

### 학습

#### ai-engineering-from-scratch
- URL: https://github.com/rohitg00/ai-engineering-from-scratch
- 설명: 수학 기초부터 AI 에이전트까지 20단계, 500개 이상의 레슨으로 구성된 무료 AI 엔지니어링 커리큘럼입니다(MIT, 개인 운영의 비공식 강좌). 직접 구현해 본 뒤 실제 도구를 쓰는 방식이고, 레포를 받아 직접 실행하거나 `npx skills add rohitg00/ai-engineering-from-scratch`로 에이전트 안에서 학습할 수 있습니다.
