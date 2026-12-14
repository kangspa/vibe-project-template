# INIT: vibe-python-coop

여러 사람이 함께 만드는 Python 프로젝트 템플릿입니다. 1인용([vibe-python-indie](../vibe-python-indie/INIT.md))과 다른 점은, **팀원마다 개인 설정이 달라도 같은 기준으로 일하도록 규칙과 설정을 저장소 안에 넣어 둔다**는 것입니다.

| 1인용과 다른 점 | 파일 |
|---|---|
| 코딩 원칙까지 포함한 팀 공용 지시문 (개인 전역 설정에 의존하지 않음) | `CLAUDE.md` |
| 팀원이 프로젝트를 열면 같은 플러그인을 설치하도록 안내 | `.claude/settings.json` |
| 커밋 전 자동 검사 | `.pre-commit-config.yaml` |
| PR마다 자동 검사 | `.github/workflows/ci.yml` |
| PR 작성 양식 (검증 결과, AI 사용 확인 포함) | `.github/pull_request_template.md` |
| 되돌리기 어려운 결정 기록 | `docs/decisions/` |
| 팀원용 개발 환경·작업 규칙 안내 | `CONTRIBUTING.md` |

INIT은 두 부분입니다. **A는 저장소를 처음 만드는 사람이 한 번**, **B는 합류하는 팀원이 각자** 진행합니다.

---

## A. 저장소를 처음 만드는 사람 (한 번만)

전제: [vibe-setting.md](../vibe-setting.md)의 A장(전역 설정)을 마친 PC, GitHub CLI(`gh`) 로그인.

### A-1. 복사하고 이름 바꾸기

```bash
cp -r vibe-python-coop ~/projects/team-app
cd ~/projects/team-app
```

### A-2. 프로젝트 만들기

```bash
git init
uv init --package --python 3.13
uv add --dev ruff pytest pre-commit
uv run pre-commit install
```

> `.pre-commit-config.yaml`의 ruff 버전(`rev`)은 `uv add`로 설치된 ruff 버전과 맞춰 두세요(템플릿 작성 시점 기준 둘 다 `v0.17.7`). 다르면 로컬 검사와 커밋 검사 결과가 달라질 수 있습니다.

### A-3. 팀 공용 플러그인 등록

`--scope project`로 설치하면 `.claude/settings.json`에 기록되고, 이 파일을 커밋하면 팀원이 프로젝트를 열 때 같은 플러그인을 설치하라는 안내를 받습니다.

```bash
claude plugin marketplace add mksglu/context-mode --scope project
claude plugin install context-mode@context-mode --scope project
```

실행한 뒤 `.claude/settings.json`을 열어서, 원래 있던 `permissions`와 함께 `enabledPlugins`, `extraKnownMarketplaces`가 들어갔는지 확인합니다.

> **gstack, Codex, Attention Span은 팀 공용으로 등록하지 않습니다.** gstack은 플러그인이 아니라서 프로젝트 범위로 설치할 수 없고, Codex는 팀원마다 ChatGPT 계정이 필요하며, 답변 스타일은 개인 취향이기 때문입니다. 각자 원하면 개인 전역 설정으로 씁니다.

### A-4. 내용 채우기

- `CLAUDE.md`의 `<...>`: 프로젝트 소개, 진입점, 담당자, 하지 말아야 할 것, 타입 검사기 여부
- `CONTRIBUTING.md`의 `<저장소 URL>`, `<프로젝트 폴더>`
- 환경 변수가 필요하다면 `.env.example`을 만들어 변수 이름만 적습니다.

### A-5. 동작 확인

```bash
uv run ruff format --check .
uv run ruff check .
uv run pytest
uv run pre-commit run --all-files
```

### A-6. GitHub에 올리기

```bash
git add -A
git commit -m "chore: initialize project from vibe-python-coop"
gh repo create <조직 또는 계정>/<저장소 이름> --private --source . --push
```

### A-7. `main` 브랜치 보호 (GitHub 웹)

저장소 **Settings → Rules → Rulesets**에서 `main`에 규칙을 추가합니다.

- Pull request 필수, 승인 1명 이상
- 상태 검사 필수: `check` (`ci.yml`의 작업 이름. 첫 PR에서 CI가 한 번 돌아야 목록에 나타납니다)
- 강제 push 차단

이 설정이 있어야 "main에 직접 커밋 금지" 규칙이 CLAUDE.md의 약속에 그치지 않고 실제로 지켜집니다.

### A-8. (선택) Trail-code 도입 검토

팀 단위로 "왜 이렇게 했는지"를 공유하고 싶다면 [Trail-code](https://github.com/trailhq/Trail-Code)를 검토할 만합니다. 팀원이 내린 결정을 학습 내용으로 저장해 다음 세션에 불러오고, 그 결정을 되돌리는 변경이나 다른 팀원 브랜치와의 충돌을 PR 전에 알려 줍니다. 다만 도입 전에 확인할 점이 있습니다.

- **코드 지도 중복:** codebase-memory-mcp와 역할이 겹칩니다. 도입한다면 팀 전체가 Trail-code로 통일하는 편이 낫습니다.
- **훅 부담:** 훅 5개(프롬프트를 보낼 때마다 실행되는 훅 포함)를 전역 설정에 등록합니다.
- **사용량 소모:** `trail init`이 지난 대화 기록과 최근 PR 리뷰를 Claude로 읽어서 사용량을 씁니다.
- **텔레메트리:** 익명 사용 통계가 기본으로 켜져 있습니다(`trail telemetry disable`로 끔).

도입하지 않아도 `docs/decisions/`와 CLAUDE.md만으로 같은 목적을 수동으로 달성할 수 있습니다.

---

## B. 합류하는 팀원 (각자)

[CONTRIBUTING.md](CONTRIBUTING.md)의 "개발 환경"을 따릅니다. 요약하면 다음과 같습니다.

```bash
git clone <저장소 URL> && cd <프로젝트 폴더>
uv sync
uv run pre-commit install
```

1. Claude Code로 프로젝트를 열고 폴더를 신뢰하면, context-mode 플러그인 설치 안내가 나옵니다. 설치합니다.
2. 개인 전역 설정([vibe-setting.md](../vibe-setting.md) A장)은 선택입니다. 개인 `~/.claude/CLAUDE.md`가 있어도, 프로젝트 규칙에서는 이 저장소의 `CLAUDE.md`가 우선합니다.
3. 작은 변경으로 브랜치 → 커밋 → PR을 한 번 해 보고 CI가 도는지 확인합니다.

## 완료 확인

- [ ] `uv run pre-commit run --all-files` 통과
- [ ] GitHub에 첫 PR을 올리면 CI(`check`)가 돌고 통과
- [ ] `main`에 직접 push하면 거부됨
- [ ] 팀원 한 명이 B를 따라 했을 때 context-mode 설치 안내가 나옴

모두 확인했으면 이 `INIT.md`는 지워도 됩니다. 팀원용 안내는 `CONTRIBUTING.md`에 남아 있습니다.
