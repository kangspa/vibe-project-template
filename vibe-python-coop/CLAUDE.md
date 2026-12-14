# <프로젝트 이름>

<!--
Team project instructions. This file is committed and shared by everyone on the team.
It is self-contained on purpose: teammates' personal ~/.claude/CLAUDE.md files differ, so the coding
principles the team relies on are repeated here. Personal preferences go in your own
~/.claude/CLAUDE.md or .claude/settings.local.json, never in this file.
Coding principles merged from (MIT): andrej-karpathy-skills, ponytail, superpowers/verification-before-completion.
-->

## About

- What it is: <one line>
- Entry points: <e.g. `src/<package>/main.py`>
- Owners: <who to ask about which area, e.g. "API: @alice, data pipeline: @bob">
- Not in scope: <things the agent should not build or touch>

## Team workflow

- Never commit to `main` directly. Work on a branch named `<type>/<short-description>` (e.g. `feat/export-csv`) and open a pull request.
- Commit messages use Conventional Commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`.
- Never rewrite shared history: no force-push to `main` or to a branch someone else is working on.
- Fill in `.github/pull_request_template.md` in the PR description, including the exact check commands you ran and their result.
- Stay inside the task. If a teammate's code nearby looks wrong, mention it in the reply or PR; do not change it in the same PR.

## Decisions

- Before changing an area, read the related records in `docs/decisions/`. Do not reverse a recorded decision without asking the user first.
- When a change makes an architectural choice (a new runtime dependency, a new module boundary, a data model or public API change), write a decision record from `docs/decisions/0000-template.md` and link it in the PR.

## Environment

- The project is managed with uv. The Python version is pinned in `.python-version`; do not change it unless asked.
- Run every command through uv: `uv run <command>`. Never use `pip install` or the system Python.
- Add dependencies with `uv add <package>` (dev tools: `uv add --dev <package>`). Never edit `uv.lock` by hand. A new runtime dependency needs a one-line reason in the PR.
- Secrets never go in code or commits. Read them from environment variables; document new ones in `.env.example`.

## Coding principles

### Before coding
- Read the task and the code it touches. List every place the change must reach: callers, tests, fixtures, config, exports. Check what it could break for users or teammates.
- State assumptions explicitly. If the request has several readings that lead to different results, stop and ask. If it is only vague about scope, build the smallest version that does the core job and name what you left out.

### The smallest complete change
- Take the first option that fully works: does it need to exist → already in this codebase → standard library → an installed dependency → the minimum new code.
- No abstractions for single-use code, no config or "for later" code nobody asked for, no error handling for impossible scenarios.
- Be lazy about the solution, never about the change: finish the callers, tests and fixtures your change breaks.
- Never cut: validation at trust boundaries, error handling that prevents data loss, security, accessibility, anything the user asked for.

### Surgical edits
- Every changed line should trace to the request. Do not reformat or refactor code you were not asked to touch. Match the existing style.
- Remove only what your change made unused. Pre-existing dead code: mention it, do not delete it.
- Bug fix: find every caller of the function first, then fix the root cause once in the shared code.

### Python
- Follow the existing layout (<e.g. `src/<package>/`, tests in `tests/`>).
- Type hints on public functions and on anything crossing a module boundary.
- Validate input where it enters the app, not deep inside. Do not catch broad `Exception` just to keep going.
- Tests use pytest in `tests/`, mirroring the module they test. New non-trivial logic leaves at least one test.

## Checks before claiming done

No completion claims without fresh evidence. Run all of these in this turn and quote the result:

```bash
uv run ruff format --check .
uv run ruff check .
uv run pytest
```

- If a type checker is configured in `pyproject.toml` (<mypy / pyright / none>), run it too.
- CI runs the same checks on every pull request; a PR with failing checks will not be merged.
- If something fails, report the real status with the output. Do not silence lint rules with `# noqa` unless you add a one-line reason.
- After a code change, end with one line: what you skipped or did not verify, and any risk a reviewer must know.
