# <프로젝트 이름>

<!--
Copy this file to <python project>/CLAUDE.md and fill in the <...> parts.
General rules (coding principles, tools) come from ~/.claude/CLAUDE.md; this file only adds what is specific to this project.
-->

## About

- What it is: <one line, e.g. "FastAPI backend for a personal budget app">
- Entry points: <e.g. `src/<package>/main.py`>
- Not in scope: <things the agent should not build or touch>

## Environment

- The project is managed with uv. The Python version is pinned in `.python-version`; do not change it unless asked.
- Run every command through uv: `uv run <command>` (e.g. `uv run pytest`). Never use `pip install` or the system Python.
- Add dependencies with `uv add <package>` (dev tools: `uv add --dev <package>`). Never edit `uv.lock` by hand.
- Before adding a package, check the standard library and the packages already in `pyproject.toml`.

## Code

- Follow the layout already in the repo (<e.g. src layout: `src/<package>/`, tests in `tests/`>).
- Type hints on public functions and on anything crossing a module boundary.
- Prefer the standard library: `pathlib` over `os.path`, `dataclasses` or the project's existing models over ad-hoc dicts.
- Validate input where it enters the app (requests, files, CLI args, environment variables), not deep inside.
- Do not catch broad `Exception` just to keep going; catch what you can handle, and let the rest surface.
- Tests use pytest and live in `tests/`, mirroring the module they test.

## Checks before claiming done

Run all of these and quote the result:

```bash
uv run ruff format --check .
uv run ruff check .
uv run pytest
```

- If a type checker is configured in `pyproject.toml` (<mypy / pyright / none>), run it too.
- If formatting fails, run `uv run ruff format .` and re-check. Do not silence lint rules with `# noqa` unless you add a one-line reason.
