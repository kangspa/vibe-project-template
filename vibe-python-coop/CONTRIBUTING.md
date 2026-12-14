# 기여 가이드

이 프로젝트에 참여하는 팀원을 위한 안내입니다. 처음 합류했다면 "개발 환경"부터 진행하세요.

## 개발 환경

필요한 것: Git, [uv](https://docs.astral.sh/uv/). Python은 따로 설치하지 않아도 됩니다. uv가 `.python-version`에 적힌 버전을 자동으로 받습니다.

```bash
git clone <저장소 URL>
cd <프로젝트 폴더>
uv sync                        # 의존성 설치 (Python 포함)
uv run pre-commit install      # 커밋할 때 ruff 자동 검사
```

확인:

```bash
uv run ruff check . && uv run pytest
```

## AI 도구 (Claude Code)

- 이 프로젝트의 `CLAUDE.md`는 팀 공용 지시문입니다. 팀 규칙, 코딩 원칙, 검사 명령이 모두 들어 있으므로 개인 설정이 없어도 같은 기준으로 동작합니다.
- 프로젝트 폴더를 Claude Code로 처음 열면, 프로젝트에 등록된 플러그인(context-mode)을 설치할지 묻습니다. 설치를 권장합니다.
- 개인 취향(답변 스타일, 개인 플러그인, 추가 권한)은 `~/.claude/CLAUDE.md`나 `.claude/settings.local.json`에 둡니다. 이 두 파일은 커밋하지 않습니다.
- AI가 작성한 코드도 사람이 작성한 코드와 같은 기준으로 리뷰합니다. PR을 올린 사람은 그 코드를 모두 읽고 설명할 수 있어야 합니다.

## 작업 흐름

1. `main`에서 최신 상태를 받은 뒤 브랜치를 만듭니다. 이름은 `<종류>/<짧은 설명>` 형식입니다. 예: `feat/export-csv`, `fix/login-timeout`
2. 커밋 메시지는 Conventional Commits를 따릅니다: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`
3. PR을 열고 템플릿을 채웁니다. 실행한 검사 명령과 결과를 반드시 적습니다.
4. CI가 통과하고 리뷰어 1명 이상이 승인하면 병합합니다.

- `main`에 직접 커밋하거나 강제 push(`--force`)하지 않습니다.
- 다른 사람이 작업 중인 브랜치의 기록을 바꾸지 않습니다.

## 결정 기록

새 의존성 추가, 모듈 구조 변경, 데이터 모델·공개 API 변경처럼 되돌리기 어려운 결정은 `docs/decisions/`에 기록합니다. 작성법은 [docs/decisions/README.md](docs/decisions/README.md)를 참고하세요.

## 의존성

- 추가: `uv add <패키지>` (개발 도구는 `uv add --dev <패키지>`)
- `uv.lock`은 직접 수정하지 않고, 변경된 lock 파일은 함께 커밋합니다.
- 새 런타임 의존성을 추가할 때는 PR에 이유를 한 줄 적습니다.

## 비밀 정보

API 키, 비밀번호는 코드나 커밋에 넣지 않습니다. 환경 변수로 읽고, 새 변수가 생기면 `.env.example`에 이름만 추가합니다.
