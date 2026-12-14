# INIT: vibe-python-indie

1인 개발용 Python 프로젝트 템플릿입니다. 이 폴더를 복사하고 폴더 이름을 바꾼 뒤, 아래 순서대로 진행하면 초기 설정이 끝납니다.

- **전제:** [vibe-setting.md](../vibe-setting.md)의 A장(전역 설정)을 마친 PC
- **빠른 방법:** 2번까지 직접 한 뒤 Claude Code를 열고 "INIT.md대로 초기 설정해줘"라고 요청해도 됩니다. 4번(CLAUDE.md 채우기)에서는 Claude가 프로젝트 내용을 물어봅니다.

## 들어 있는 파일

| 파일 | 역할 |
|---|---|
| `CLAUDE.md` | 프로젝트 지시문 (소개, uv 사용 규칙, 코드 규칙, 검사 명령). `<...>` 부분을 채워야 함 |
| `ruff.toml` | 포맷·린트 규칙 |
| `.claude/settings.json` | 검사 명령(`pytest`, `ruff`)을 매번 승인하지 않도록 허용 |
| `.gitignore` | Python 기본 제외 항목 |
| `tests/test_smoke.py` | 테스트가 하나도 없을 때 pytest가 실패하지 않게 하는 임시 테스트. 진짜 테스트가 생기면 삭제 |

## 1. 복사하고 이름 바꾸기

폴더 이름이 그대로 패키지 이름이 됩니다(`my-app` → 패키지 `my_app`). 영문 소문자와 하이픈만 쓰세요.

```bash
cp -r vibe-python-indie ~/projects/my-app
cd ~/projects/my-app
```

## 2. 프로젝트 만들기

`git init`을 먼저 해야 합니다. 그래야 uv가 템플릿의 `.gitignore`를 건드리지 않습니다.

```bash
git init
uv init --package --python 3.13     # pyproject.toml, src/my_app/, .python-version, README.md 생성
uv add --dev ruff pytest
```

Python 버전을 바꾸고 싶다면 `--python` 값만 바꾸면 됩니다. PC에 그 버전이 없으면 uv가 자동으로 받습니다.

## 3. 동작 확인

```bash
uv run ruff format --check .
uv run ruff check .
uv run pytest
```

세 명령이 모두 통과하면 됩니다.

## 4. CLAUDE.md 채우기

`CLAUDE.md`의 `<...>` 부분을 채웁니다.

- **About:** 무엇을 만드는 프로젝트인지, 진입점, 하지 말아야 할 것
- **Code:** 폴더 구조 (`uv init --package`를 썼다면 `src/my_app/`, 테스트는 `tests/`)
- **Checks:** 타입 검사기를 쓸지 정합니다. 쓴다면 `uv add --dev mypy`(또는 pyright)로 추가하고 `<mypy / pyright / none>` 자리를 고칩니다.

## 5. 첫 커밋

```bash
git add -A
git commit -m "chore: initialize project from vibe-python-indie"
```

## 6. (선택) 추가 설정

- **리뷰 게이트:** 중요한 프로젝트라면 Claude Code에서 `/codex:setup --enable-review-gate`를 실행합니다. 매 턴 Codex가 리뷰하므로 사용 한도가 빨리 줄어듭니다.
- **웹 화면이 있다면:** 프론트엔드는 [vibe-frontend](../vibe-frontend/INIT.md) 템플릿으로 따로 만들거나, [vibe-setting.md](../vibe-setting.md) B-3을 따릅니다.
- **코드 색인:** 전역에서 `auto_index`를 켰다면 자동입니다. 아니라면 Claude에게 "이 프로젝트 색인해줘"라고 요청합니다.

## 완료 확인

- [ ] `uv run ruff check .`, `uv run pytest` 통과
- [ ] `CLAUDE.md`에 `<...>`가 남아 있지 않음
- [ ] Claude Code에서 작은 기능을 시켜 보면, 답변 끝에 ruff·pytest 실행 결과가 함께 나옴

모두 확인했으면 이 `INIT.md`는 지워도 됩니다.
