# 1인 바이브 코딩 세팅 (새 PC 기준, Python·Rust 프로젝트 공존)

아무것도 설치되지 않은 Windows PC에서, Python 프로젝트와 Rust 프로젝트를 함께 진행하는 1인 개발자용 바이브 코딩 환경을 처음부터 구성하는 순서입니다. 도구는 [github-repos.md](github-repos.md)에서 골랐습니다.

- **원칙 1. 역할마다 도구는 하나씩만 씁니다.** 같은 역할을 하는 도구를 둘 이상 깔면 명령과 훅이 겹치고, 에이전트가 어느 지시를 따를지 헷갈립니다.
- **원칙 2. 도구는 전역에 한 번만 설치하고, 프로젝트별로는 "그 프로젝트의 정보"만 둡니다.** 플러그인, 스킬, MCP는 모두 전역입니다. 프로젝트마다 다른 것은 CLAUDE.md, 언어 도구 설정, 코드 색인 같은 데이터뿐입니다.
- **원칙 3. 프롬프트만 있는 레포는 설치하지 않고 CLAUDE.md에 합쳤습니다.** karpathy 원칙, Ponytail, Verification Before Completion을 합친 결과가 [CLAUDE.global.example.md](CLAUDE.global.example.md)입니다.
- 명령은 별도 표시가 없으면 **Git Bash** 기준입니다. `/`로 시작하는 명령은 Claude Code 대화창에서 입력합니다.
- 각 도구의 README는 2026-12-14에 확인했습니다.

---

## 구성 한눈에 보기

| 역할 | 전역 (PC에 한 번) | Python 프로젝트 | Rust 프로젝트 |
|---|---|---|---|
| 지시문 | `~/.claude/CLAUDE.md` ← [CLAUDE.global.example.md](CLAUDE.global.example.md) | `CLAUDE.md` ← [vibe-python-indie/CLAUDE.md](vibe-python-indie/CLAUDE.md) | `CLAUDE.md` ← [vibe-rust-indie/CLAUDE.md](vibe-rust-indie/CLAUDE.md) |
| 언어 도구 | uv, rustup | ruff, pytest (`uv add --dev`) | rustfmt, clippy, cargo-audit |
| 답변 스타일 | Attention Span | | |
| 토큰 절약 | context-mode | | |
| 리뷰 | Codex plugin, gstack | (선택) 리뷰 게이트 켜기 | (선택) 리뷰 게이트 켜기 |
| 코드 지도 | codebase-memory-mcp | 색인 (자동) | 색인 (자동) |
| 보안 | Security Audit Skill | | `cargo audit` |
| 웹 화면 (있을 때만) | unslop 도구, Anti Slop 설치 스킬 | impeccable, `DESIGN.md` | impeccable (Tauri 등 JS 프론트일 때) |

---

# A. 전역 설정 (PC에 한 번)

## A-0. 사전 준비 (PowerShell)

### 공통

| 프로그램 | 필요한 이유 | 버전 조건 |
|---|---|---|
| Git for Windows | Claude Code, context-mode의 셸 도구가 Git Bash에서 실행됨 | |
| Node.js | context-mode, Codex CLI, impeccable, gstack(Windows) | **24.15.0 이상** (context-mode 요구) |
| uv | Python 프로젝트 관리, Python 기반 도구(unslop) 실행 | |
| Bun | gstack | **1.4.2 이상** |
| Claude Code | 본체 | |
| Codex CLI | Codex 리뷰 | |

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id astral-sh.uv -e
winget install --id Oven-sh.Bun -e
winget install --id Anthropic.ClaudeCode -e
```

### Python 프로젝트용

**시스템에 Python을 따로 설치하지 않습니다.** uv가 필요한 버전의 Python을 직접 받아서 관리합니다. 그래서 프로젝트마다 Python 버전이 달라도 서로 부딪치지 않습니다.

```bash
uv python install 3.13      # 자주 쓸 버전을 미리 받아 둠 (안 해도 프로젝트에서 필요할 때 자동으로 받음)
```

### Rust 프로젝트용

Windows에서 Rust를 빌드하려면 Visual Studio Build Tools의 C++ 도구가 필요합니다.

```powershell
winget install --id Microsoft.VisualStudio.BuildTools -e --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
winget install --id Rustlang.Rustup -e
```

**터미널을 새로 연 뒤** 나머지를 설치하고 로그인합니다.

```bash
rustup default stable                 # rustfmt, clippy가 기본으로 함께 설치됨
cargo install cargo-audit --locked    # 의존 crate의 알려진 취약점 점검 도구
npm install -g @openai/codex
claude          # 처음 실행하면 로그인 안내가 나옴
codex login     # ChatGPT 계정(무료 포함) 또는 OpenAI API 키
```

설치를 확인합니다.

```bash
git --version && node --version && uv --version && bun --version && cargo --version && cargo clippy --version && claude --version && codex --version
```

---

## A-1. 전역 CLAUDE.md

```bash
cp CLAUDE.global.example.md ~/.claude/CLAUDE.md
```

언어와 관계없는 규칙만 담겨 있습니다. Python·Rust 규칙은 각 프로젝트의 CLAUDE.md에 둡니다(B장).

| 섹션 | 내용 | 가져온 곳 |
|---|---|---|
| Language | 한국어로 물으면 한국어로 답하기 | 기존 전역 설정 |
| Project rules | 프로젝트 CLAUDE.md가 프로젝트 규칙에서는 우선 | 이 세팅용 |
| 1. Before coding | 코드를 먼저 읽고 수정 범위 파악, 가정은 말로 밝히기, 모호하면 묻기 | karpathy 1번 + Ponytail |
| 2. The smallest complete change | 필요한가 → 이미 있나 → 표준 라이브러리 → 설치된 의존성 → 최소 코드 순서로 판단 | Ponytail + karpathy 2번 |
| 3. Surgical edits | 요청과 관계없는 곳은 건드리지 않기 | karpathy 3번 + Ponytail |
| 4. Verify before claiming done | 프로젝트 CLAUDE.md의 검사 명령을 실제로 돌린 뒤에만 "완료" | karpathy 4번 + Verification + Ponytail |
| 5. Tools | gstack, Codex, 코드 지도, 디자인, 보안 도구 사용 규칙 | 이 세팅용 |

### 합치면서 정리한 충돌

- **물어볼지, 일단 만들지:** karpathy는 "모호하면 멈추고 질문", Ponytail은 "모호한 요청은 가장 작은 버전으로 만들기"라고 합니다. **해석에 따라 결과가 달라지면 질문하고, 범위만 모호하면 가장 작게 만든 뒤 뺀 것을 알리도록** 나눴습니다.
- **삭제 범위:** Ponytail은 "추가보다 삭제", karpathy는 "원래 있던 죽은 코드는 지우지 말고 알리기"라고 합니다. **내 변경 때문에 안 쓰이게 된 코드만 지우고, 원래 있던 죽은 코드는 알리기만** 하도록 정리했습니다.
- **테스트:** **사소하지 않은 로직(분기, 반복, 파서, 돈, 보안)에만 작은 테스트를 하나 붙이도록** 맞췄습니다.

### 플러그인 대신 CLAUDE.md에 넣은 이유

- **Ponytail:** 핵심은 프롬프트 하나(`AGENTS.md`)입니다. 플러그인으로 설치하면 `/ponytail-review`, `/ponytail-task-to-pr`가 gstack의 `/review`, `/gstack-ship`과 겹칩니다. CLAUDE.md에 넣으면 원칙만 가져오고 겹치는 명령은 생기지 않습니다.
- **Verification Before Completion:** 스킬은 Claude가 필요하다고 판단할 때만 불러옵니다. CLAUDE.md에 넣으면 항상 적용됩니다.

---

## A-2. Attention-kind 출력 스타일

결론부터, 짧게, 훑어보기 쉽게 답하게 만드는 출력 스타일입니다.

```bash
claude plugin marketplace add alexgreensh/attention-span
claude plugin install attention-span@attention-span
mkdir -p ~/.claude/output-styles && curl -o ~/.claude/output-styles/attention-kind.md https://raw.githubusercontent.com/alexgreensh/attention-span/main/output-styles/attention-kind.md
```

`~/.claude/settings.json`에 `{ "outputStyle": "Attention-kind" }`를 넣습니다. Attention-kind 스타일은 영어로 쓰여 있습니다. 전역 CLAUDE.md의 Language 규칙이 없으면 한국어로 물어도 영어로 답할 수 있습니다.

---

## A-3. context-mode

큰 출력(파일, 로그, 웹페이지)을 대화 맥락 밖에 보관하고, 에이전트에는 필요한 부분만 넘겨주는 플러그인입니다.

```bash
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

Claude Code를 다시 시작한 뒤 `/context-mode:ctx-doctor`를 실행합니다. 모든 항목이 `[x]`이면 정상입니다. 색인 데이터는 `~/.context-mode`에 저장되고 외부로 나가지 않습니다.

---

## A-4. Codex plugin과 리뷰어 설정

### 설치

```bash
claude plugin marketplace add openai/codex-plugin-cc
claude plugin install codex@openai-codex
```

Claude Code에서 `/codex:setup`을 실행해 Codex를 쓸 수 있고 로그인되어 있는지 확인합니다.

### 리뷰어 규칙: `~/.codex/AGENTS.md`

Codex가 리뷰할 때 따르는 규칙입니다. 맨 앞 문장 때문에, 아래에 붙일 attention-span 블록보다 이 규칙이 우선합니다. Codex도 프로젝트의 `CLAUDE.md`를 읽도록 되어 있어서, Python·Rust 프로젝트 규칙이 Codex 리뷰에도 그대로 적용됩니다.

```markdown
# Global instructions for Codex

These sections take precedence over the attention-span block at the end of this file wherever they conflict.

## Language

- Reply in the language of the user's latest message. If the user writes in Korean, reply in Korean, even when these instructions, the code, tool output, or earlier turns are in English. Switch only when the user switches or explicitly asks for another language.
- Keep code, identifiers, commands, file paths, and quoted error messages exactly as they are; do not translate them.
- Code comments, docstrings, commit messages, and project docs follow the language the project already uses for them, not the chat language.

## Consistency with Claude Code

Claude Code also works on these repositories, and your changes must read as if one person wrote both.

- Before editing, read the project's instruction files: `AGENTS.md`, and also `CLAUDE.md` if present (its conventions apply to you too).
- Match the surrounding code: naming, comment density, error handling, idioms, and test style. Do not reformat or restructure code you were not asked to touch.
- Keep diffs minimal. Never revert or overwrite changes you did not make; another agent may be editing the same tree.
- Run the project's existing checks (tests, linters, type checks) on what you changed before reporting done, and report failures as they are.

## Code reviews and output read by another agent

This applies when you review code, or when your output goes to another agent rather than a person (for example `codex exec`, `codex review`, or a Claude Code review loop).

- Completeness beats brevity. List every finding you can support. Do not hold findings back, do not offer to share "more if wanted", and do not summarize several defects into one.
- For each finding give: severity (high/medium/low), `file:line`, a one-sentence defect statement, and a concrete input or scenario that triggers it.
- Report only real defects (wrong results, crashes on plausible input, security issues, broken contracts). Skip style nits unless asked. If nothing survives, say so plainly.
- Use plain Markdown lists; the arrow and bold formatting rules below are optional here.
```

이어서 attention-span 블록을 시작·끝 표시와 함께 붙입니다.

```bash
curl -sfL https://raw.githubusercontent.com/alexgreensh/attention-span/main/output-styles/attention-kind.md -o /tmp/attention-span.md && { printf '\n<!-- attention-span:start -->\n'; sed '1,/<!-- body-start -->/d' /tmp/attention-span.md; printf '<!-- attention-span:end -->\n'; } >> ~/.codex/AGENTS.md
```

> **"Code reviews..." 섹션이 필요한 이유:** attention-span 스타일은 "짧게 말하고 나머지는 나중에"를 지시합니다. 그런데 리뷰 결과는 사람이 아니라 Claude가 읽기 때문에, 지적 사항을 빠짐없이 내놓도록 이 섹션이 그 지시를 덮어씁니다.

### 모델: `~/.codex/config.toml`

```toml
model = "gpt-6.1-sol"
model_reasoning_effort = "medium"
```

리뷰 게이트는 저장소마다 따로 켭니다(B-0).

---

## A-5. gstack

기획 → 리뷰 → QA → PR까지의 작업 흐름을 맡습니다. 언어와 관계없이 쓰고, `/qa`는 웹사이트뿐 아니라 API와 CLI 테스트도 지원합니다.

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

| 명령 | 하는 일 |
|---|---|
| `/office-hours` | 아이디어에 반론을 제기하고 설계 문서를 씀 (YC식, 질문이 많음) |
| `/autoplan` | 구현 계획을 CEO·디자인·엔지니어링 관점에서 검토 |
| `/review` | 변경분에서 실제로 문제가 되는 버그 찾기 |
| `/qa` | 실제로 실행해 테스트하고 찾은 버그 고치기 |
| `/gstack-ship` | 기준 브랜치 병합, 테스트, 리뷰, `VERSION`·`CHANGELOG` 갱신, push, PR 생성 |
| `/careful`, `/freeze` | 위험한 명령 경고, 수정 범위 잠그기 |

- **명령어를 외우지 않아도 됩니다.** "리뷰해줘"처럼 말로 요청하면 Claude가 알맞은 스킬을 고릅니다. 스킬 설명의 예시 문구가 영어라 한국어 요청은 놓칠 수 있어서, 전역 CLAUDE.md 5장에 한국어 요청과 스킬을 짝지어 두었습니다.
- **PR은 `/ship`이 아니라 `/gstack-ship`입니다.** `/ship`은 Claude Code에 기본으로 있는 별도 명령입니다.
- **개인 프로젝트에서는 가볍게 씁니다.** 작은 작업은 말로 시키고, 마무리할 때 `/review`와 `/qa`만 맡겨도 충분합니다.
- **설치 시 전역 설정이 바뀝니다.** `./setup`이 `~/.claude/settings.json`에 훅 2개(위험 명령 가드, 세션 정리)를 추가합니다.

---

## A-6. codebase-memory-mcp (코드 지도)

코드를 함수·타입·호출 관계의 그래프로 색인해 두고, 에이전트가 파일을 하나씩 뒤지는 대신 그래프를 조회하게 합니다.

**Graphify 대신 이 도구를 고른 이유:**
- **런타임 불필요:** C로 만든 실행 파일 하나라 Python도 Node도 필요 없습니다.
- **두 언어 모두 깊게 분석:** Python과 Rust의 타입을 분석해서 연결합니다. Rust는 trait 메서드, `impl` 블록, derive 매크로까지 연결합니다.
- **자동 갱신:** 파일이 바뀌면 백그라운드에서 다시 색인하므로 git 훅이 따로 필요 없습니다.

**PowerShell**에서 설치합니다.

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.ps1 -OutFile install.ps1
notepad install.ps1          # (권장) 스크립트 내용 확인
Unblock-File .\install.ps1
.\install.ps1                # 실행 정책 오류가 나면: PowerShell -ExecutionPolicy Bypass -File .\install.ps1
```

설치 스크립트가 Claude Code를 자동으로 찾아 MCP 설정, 사용 지침, 스킬, 훅을 전역에 등록합니다. 이어서 새 프로젝트를 열면 자동으로 색인하도록 설정합니다(기본값은 꺼져 있음).

```bash
codebase-memory-mcp config set auto_index true
```

- 훅은 맥락만 덧붙이고 도구 실행을 막지 않습니다. 그래서 context-mode 훅과 함께 써도 작업이 막히지 않습니다.
- Microsoft Defender가 실행 파일을 `Trojan:Script/Wacatac.B!ml`로 잡을 수 있습니다. README에 따르면 알려진 오탐입니다. 직접 확인하는 방법은 README의 SECURITY 문서에 있습니다.
- 그래프를 눈으로 보고 싶다면 `codebase-memory-mcp daemon start --open --port=9749`로 CBM Lens(베타)를 엽니다.

> **Graphify를 쓰고 싶다면:** `uv tool install --python 3.13 graphifyy` → `graphify install`로 설치합니다. 시스템 Python 없이 uv가 3.13을 받아서 씁니다. 두 도구는 같은 역할이므로 하나만 씁니다. Graphify를 쓸 때는 전역 CLAUDE.md의 "Code map" 섹션을 Graphify 명령(`graphify query`, `graphify path`)으로 바꾸세요.

---

## A-7. Security Audit Skill

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
mkdir -p ~/.claude/skills
cp -rL ~/src/security-audit-skill/skills/security-audit ~/.claude/skills/security-audit
```

README 지침대로 링크가 아니라 **복사**합니다. 감사 도중 스킬 파일이 바뀌면 두 버전이 섞일 수 있기 때문입니다. 언어와 관계없이 "보안 점검해줘"로 씁니다.

---

## A-8. 웹 화면용 도구 (화면이 있는 프로젝트를 할 때만)

### unslop (도구 폴더에 한 번만)

```bash
mkdir -p ~/tools && cd ~/tools
git clone https://github.com/mshumer/unslop.git && cd unslop
uv venv --python 3.13 .venv && source .venv/Scripts/activate
uv pip install playwright && playwright install chromium
```

### Anti Slop 설치 스킬 (JS/TS 프론트엔드용)

공식 npm 패키지 없이 규칙 파일을 프로젝트에 복사해서 쓰는 방식입니다. 설치 스킬만 전역으로 받아 둡니다.

```bash
npx skills add dmmulroy/anti-slop --skill install-anti-slop
```

---

## A-9. `~/.claude/settings.json` 최종 형태

플러그인을 설치하면 `enabledPlugins`와 `extraKnownMarketplaces`는 자동으로 채워집니다. gstack, context-mode, codebase-memory-mcp가 추가하는 훅도 자동으로 들어갑니다. 직접 넣을 값은 `outputStyle` 정도입니다.

```json
{
  "enabledPlugins": {
    "context-mode@context-mode": true,
    "attention-span@attention-span": true,
    "codex@openai-codex": true
  },
  "outputStyle": "Attention-kind"
}
```

## A-10. 전역 확인 체크리스트

- [ ] 한국어로 물으면 한국어로, 결론부터 답한다 → 전역 CLAUDE.md와 Attention-kind가 적용됨
- [ ] `/context-mode:ctx-doctor` 결과가 모두 `[x]`
- [ ] `/codex:setup`에서 Codex가 사용 가능하고 로그인되어 있다고 나온다
- [ ] `/review`, `/qa`, `/gstack-ship`이 슬래시 명령 목록에 보인다
- [ ] `/mcp`에 codebase-memory-mcp가 연결되어 있다

---

# B. 프로젝트별 설정

전역 설정(A장)은 PC마다 한 번만 하고, 아래 단계는 프로젝트를 새로 만들 때마다 진행합니다. **새로 설치하는 도구는 없고, 프로젝트의 정보와 언어 도구 설정만 만듭니다.**

> **템플릿으로 시작하면 더 빠릅니다.** 아래 폴더를 복사하고 이름만 바꾼 뒤, 안에 있는 `INIT.md`를 따라 하면 이 장의 내용이 끝납니다. Claude Code에서 "INIT.md대로 초기 설정해줘"라고 요청해도 됩니다.
>
> | 템플릿 | 용도 |
> |---|---|
> | [vibe-python-indie](vibe-python-indie/INIT.md) | 1인 Python 프로젝트 (B-0, B-1) |
> | [vibe-rust-indie](vibe-rust-indie/INIT.md) | 1인 Rust 프로젝트 (B-0, B-2) |
> | [vibe-python-coop](vibe-python-coop/INIT.md) | 여러 명이 협업하는 Python 프로젝트 (팀 공용 CLAUDE.md, CI, pre-commit, PR 양식, 결정 기록) |
> | [vibe-frontend](vibe-frontend/INIT.md) | 프론트엔드 디자인·개발 (B-3을 Vite + React + TS 기준으로 구성) |
> | [vibe-content](vibe-content/INIT.md) | 글·음성·영상 콘텐츠 제작 (HyperFrames, VoiceStudio, humanizer) |
> | [vibe-office](vibe-office/INIT.md) | 사무 업무: 문서·엑셀·발표 자료·PDF 작성, 금융 업무 보조, 법령 근거 확인 (Anthropic document-skills, financial-analysis, korean-law-mcp) |

## B-0. 모든 프로젝트 공통

1. **git 저장소 만들기:** `git init`
2. **프로젝트 CLAUDE.md 넣기:** 언어에 맞는 예제(B-1, B-2)를 복사하고 `<...>` 부분을 채웁니다. 이 파일에는 "무엇을 만드는 프로젝트인지"와 "검사 명령"만 적습니다. 코딩 원칙은 전역 CLAUDE.md에 이미 있습니다.
3. **코드 색인:** `auto_index`를 켜 두었다면 프로젝트를 처음 열 때 자동으로 색인됩니다. 꺼져 있다면 Claude에게 "이 프로젝트 색인해줘"라고 요청합니다.
4. **(선택) 리뷰 게이트:** 중요한 저장소라면 Claude Code에서 `/codex:setup --enable-review-gate`를 실행합니다.

> **리뷰 게이트는 중요한 저장소에서만 켜세요.** Claude가 턴을 끝낼 때마다 Codex가 방금 바뀐 코드를 검토하고, `BLOCK`을 주면 Claude는 고칠 때까지 턴을 끝내지 못합니다. Codex는 매 턴 한 번씩 호출되고, 둘이 오래 주고받으면 사용 한도가 빠르게 줄어듭니다. Codex 호출이 실패하거나 15분을 넘겨도 `BLOCK`으로 처리되므로, Codex 로그인이 풀리면 작업이 멈출 수 있습니다. 게이트가 켜진 저장소에서는 gstack `/review`를 마무리 단계에 한 번만 돌려도 충분합니다.

## B-1. Python 프로젝트

```bash
uv init --package my-app && cd my-app    # src 레이아웃 + pyproject.toml + .python-version
uv python pin 3.13                       # 이 프로젝트의 Python 버전 고정
uv add --dev ruff pytest                 # 포맷·린트·테스트 도구
cp <vibe-coding 폴더>/vibe-python-indie/CLAUDE.md ./CLAUDE.md
```

| 파일 | 역할 |
|---|---|
| `.python-version` | 프로젝트의 Python 버전. uv가 이 버전을 자동으로 받아서 씀 |
| `pyproject.toml` | 의존성, ruff·pytest 설정 |
| `uv.lock` | 의존성 버전 고정 (직접 수정하지 않음) |
| `CLAUDE.md` | 프로젝트 소개 + 환경 규칙 + 검사 명령 |

[vibe-python-indie/CLAUDE.md](vibe-python-indie/CLAUDE.md)에 들어 있는 규칙은 다음과 같습니다.
- **명령 실행:** 모든 명령은 `uv run`으로 실행하고, 시스템 Python이나 `pip install`은 쓰지 않습니다.
- **의존성 추가:** `uv add`로만 추가합니다. 추가하기 전에 표준 라이브러리와 이미 설치된 패키지로 되는지 먼저 확인합니다.
- **완료 조건:** "완료"라고 말하기 전에 `ruff format --check`, `ruff check`, `pytest`를 실행합니다. 타입 검사기(mypy, pyright 등)를 쓰기로 했다면 그 프로젝트의 CLAUDE.md에 적어 둡니다.

## B-2. Rust 프로젝트

```bash
cargo new my-tool && cd my-tool          # 라이브러리라면 cargo new --lib
cp <vibe-coding 폴더>/vibe-rust-indie/CLAUDE.md ./CLAUDE.md
```

`Cargo.toml`에 clippy 규칙을 추가합니다. 에러 처리 없이 `unwrap()`·`expect()`를 쓰면 경고가 나고, 검사 명령의 `-D warnings` 때문에 실패로 처리됩니다.

```toml
[lints.clippy]
unwrap_used = "warn"
expect_used = "warn"
```

테스트 코드에서는 `unwrap()`을 허용하도록 프로젝트 루트에 `clippy.toml`을 만듭니다.

```toml
allow-unwrap-in-tests = true
allow-expect-in-tests = true
```

| 파일 | 역할 |
|---|---|
| `Cargo.toml` | 의존성, clippy 규칙 |
| `clippy.toml` | 테스트 코드 예외 |
| `rust-toolchain.toml` | (선택) 툴체인 버전 고정 |
| `CLAUDE.md` | 프로젝트 소개 + 코드 규칙 + 검사 명령 |

[vibe-rust-indie/CLAUDE.md](vibe-rust-indie/CLAUDE.md)에 들어 있는 규칙은 다음과 같습니다.
- **에러 처리:** `Result`와 `?`로 처리합니다.
- **unsafe:** 요청이 없으면 쓰지 않습니다.
- **clone 남용 금지:** 빌림 검사기(borrow checker) 오류를 피하려고 불필요하게 복제하지 않습니다.
- **완료 조건:** "완료"라고 말하기 전에 `cargo fmt`, `cargo clippy -D warnings`, `cargo test`를 실행합니다.
- **출시 전:** `cargo audit`으로 의존 crate의 알려진 취약점을 점검합니다.

> **Anti Slop은 Rust에서 쓰지 않습니다.** TS/JS 전용입니다. 위의 clippy 규칙이 같은 역할(허술한 코드 패턴 차단)을 합니다.

## B-3. 웹 화면이 있는 프로젝트 (Python·Rust 공통)

Python 백엔드와 JS 프론트엔드를 함께 쓰거나, Rust로 Tauri 앱을 만드는 경우처럼 웹 화면이 있을 때만 진행합니다. CLI나 서버만 있는 프로젝트라면 건너뜁니다.

> impeccable의 실시간 편집(`live`) 모드가 지원하는 프레임워크는 Vite, Next, SvelteKit, Astro, Nuxt입니다. Leptos, Dioxus 같은 Rust 웹 프레임워크는 목록에 없습니다.

| | impeccable | unslop |
|---|---|---|
| 잡는 기준 | 널리 알려진 AI 디자인 패턴 (Inter 폰트, 보라 그라데이션, 카드 안의 카드 등) | **지금 쓰는 모델**이 **내 분야**에서 실제로 반복하는 패턴 (직접 측정) |
| 형태 | 명령 24개 + 수정할 때마다 자동 검사하는 훅 | 한 번 돌리면 피할 패턴 목록(`skill.md`)을 만들어 줌 |
| 사용 빈도 | 매일 | 프로젝트 초반에 한 번 (모델을 바꾸면 다시) |

1. **(선택) 참고할 디자인 고르기:** [awesome-design-md](https://github.com/VoltAgent/awesome-design-md)에서 마음에 드는 서비스의 `DESIGN.md`를 프로젝트 루트에 복사합니다. impeccable은 `DESIGN.md`를 디자인 기준으로 삼습니다.
2. **impeccable 설치와 초기 설정:** 프로젝트 루트에서 `npx impeccable install`을 실행하고, Claude Code를 다시 불러온 뒤 `/impeccable init`을 실행합니다. 서비스 대상, 목적, 제약 조건을 물어본 뒤 `PRODUCT.md`를 만듭니다.
3. **unslop으로 내 모델의 버릇 측정:**
   ```bash
   cd ~/tools/unslop && source .venv/Scripts/activate
   python unslop.py --domain "React SaaS dashboards" --type visual --count 20 --concurrency 3
   cp unslop-output/skill.md <프로젝트 경로>/DESIGN-AVOID.md
   ```
   전역 CLAUDE.md에 `DESIGN-AVOID.md`를 읽으라는 규칙과, 지시가 충돌할 때의 우선순위(사용자 요청 > `DESIGN.md` > `DESIGN-AVOID.md`)가 이미 들어 있습니다.
4. **(JS/TS 프론트엔드라면) Anti Slop:** 에이전트에게 "anti-slop 설치해줘"라고 요청합니다. `npx impeccable detect src/`도 린트나 CI에 함께 넣어 두면 좋습니다. Anti Slop은 코드를, impeccable detect는 디자인을 검사하므로 겹치지 않습니다.
5. **`.gitignore`:** impeccable README에 나온 항목을 추가합니다. 공유해야 하는 파일(`config.json`, `design.json` 등)은 커밋하고, 임시 파일만 제외합니다.

평소에는 `/impeccable shape`(구상) → 구현 → `/impeccable critique`(리뷰) → `/impeccable polish`(마무리) 순서로 진행합니다.

---

# C. 하루 작업 흐름

```
작은 작업:  말로 요청 → "리뷰해줘"(/review)
큰 기능:    /office-hours → /autoplan → 구현 → /review → /codex:adversarial-review → /qa → /gstack-ship
웹 화면:    위 흐름 중간에 /impeccable shape → 구현 → /impeccable critique
```

다음은 따로 부르지 않아도 항상 적용됩니다.
- **원칙:** 코딩 원칙(전역 CLAUDE.md)
- **검사:** 언어별 검사 명령(프로젝트 CLAUDE.md)
- **자동 동작:** 답변 스타일, context-mode, 코드 색인

---

# 넣지 않은 것과 이유

| 도구 | 빼는 이유 | 나중에 넣을 때 |
|---|---|---|
| Graphify | codebase-memory-mcp와 같은 "코드 지도" 역할입니다 | codebase-memory-mcp를 대신할 때 (A-6 참고) |
| Trail-code | 팀 협업 기능(팀원 결정 공유, 브랜치 충돌 감지)이 중심이라 1인 개발에는 남는 기능이 많습니다. 훅도 5개를 등록합니다 | 팀으로 일하게 될 때 |
| Ponytail 플러그인 | 원칙은 CLAUDE.md에 넣었고, 리뷰·PR 명령은 gstack과 겹칩니다 | 비용 표시줄이나 `/ponytail-audit`이 필요할 때 |
| andrej-karpathy-skills, Verification Before Completion (별도 설치) | 전역 CLAUDE.md에 합쳤습니다 | 넣지 않음 |
| Headroom | context-mode와 같은 일(도구 출력 줄이기)을 해서 출력을 두 번 처리하게 됩니다 | context-mode를 뺄 때만 |
| Hindsight | Docker 서버를 따로 띄워야 합니다. 1인 개발에는 Claude Code 자체 메모리와 context-mode의 `ctx_resume`으로 충분합니다 | 여러 프로젝트에 걸친 기억이 필요할 때 |
| mattpocock/skills, ECC, Ruflo, claude-code-templates, Agency Agents | gstack과 작업 흐름 역할이 겹칩니다 | gstack을 **대신할 때만** (가벼운 쪽을 원하면 mattpocock/skills) |
| ui-ux-pro-max-skill | impeccable과 겹치고, 보안 취약점 이력이 있습니다 | 넣지 않음 |

---

# 주의할 점

- **훅이 여러 개 겹칩니다.** gstack(위험 명령 가드), context-mode(큰 출력 처리), codebase-memory-mcp(그래프 맥락 추가), impeccable(디자인 검사)이 모두 훅을 씁니다. 세팅 직후 이상한 동작이 보이면 하나씩 꺼 보며 원인을 찾으세요.
- **(추정, 확인 필요) gstack 가드가 못 보는 명령이 있을 수 있습니다.** gstack 가드는 Bash/PowerShell 명령만 검사합니다. context-mode는 일부 명령을 자체 샌드박스(`ctx_execute`)에서 실행하기 때문에, 그쪽으로 실행된 명령은 가드를 거치지 않을 가능성이 있습니다. 위험한 작업은 Bash로 직접 실행하라고 요청하는 편이 안전합니다.
- **impeccable 훅은 승인 없이 실행됩니다.** 첫 수정 때 엔진을 내려받고, 텔레메트리가 켜져 있으면 어떤 디자인 방향을 골랐는지 익명으로 기록합니다. 문제가 생기면 `/impeccable doctor`로 점검합니다.
- **unslop은 사용량을 씁니다.** `--count 20`이면 Claude Code를 20번 이상 호출합니다. 프로젝트 초반에 한 번만 돌리세요.
- **Python 버전은 프로젝트마다 uv가 관리합니다.** PC에 다른 버전의 Python이 깔려 있어도, 각 프로젝트는 `.python-version`에 적힌 버전으로 실행됩니다.
