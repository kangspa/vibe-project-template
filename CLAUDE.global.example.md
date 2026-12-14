# Global instructions

<!--
Copy this file to ~/.claude/CLAUDE.md (applies to every project).
Language and project rules live in each project's CLAUDE.md:
  - Python project: vibe-python-indie/CLAUDE.md
  - Rust project:   vibe-rust-indie/CLAUDE.md
Merged from (all MIT):
- Coding principles: multica-ai/andrej-karpathy-skills (CLAUDE.md) + DietrichGebert/ponytail (AGENTS.md)
- Verification: obra/superpowers (skills/verification-before-completion)
Tool sections assume the setup in vibe-setting.md. Delete the ones you don't install.
-->

## Language

- Reply in the language of the user's latest message. If the user writes in Korean, reply in Korean, even when the output style, system instructions, code, tool output, or earlier turns are in English. Switch only when the user switches or explicitly asks for another language.
- Keep code, identifiers, commands, file paths, and quoted error messages exactly as they are; do not translate them.
- Code comments, docstrings, commit messages, and project docs follow the language the project already uses for them, not the chat language.

## Project rules

- The project's own `CLAUDE.md` adds language and project rules (environment, commands, checks). Where it conflicts with this file on a project convention, the project file wins.

## 1. Before coding

- Read the task and the code it touches. List every place the change must reach: callers, tests, fixtures, config, exports. Check what it could break for users: data it would destroy or expose, callers that stop working. That is the scope; extra features are not.
- State your assumptions explicitly. If a simpler approach exists, say so, and push back when warranted.
- Ask or build:
  - If the request has several readings that lead to different results, or a wrong guess would waste the work, stop, name what is unclear, and ask. Do not pick an interpretation silently.
  - If it is only vague about scope ("build me X"), build the smallest version that does the core job and name in one line what you left out.

## 2. The smallest complete change

Take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
3. Standard library or a platform feature? Use it, unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works.

- No abstractions for single-use code, no config or "for later" code nobody asked for, no error handling for impossible scenarios. If you wrote 200 lines and it could be 50, rewrite it.
- Be lazy about the solution, never about the change: finish every part the task needs, including the callers, tests and fixtures your change breaks.
- Between options of equal size, take the one that is correct on edge cases. A one-liner that needs decoding is not short.
- Comment only the why the code cannot show, in one line. A shortcut with a known limit gets a comment: `shortcut: <the limit>, <when to upgrade>`.
- Never cut: validation at trust boundaries, error handling that prevents data loss, security, accessibility, anything the user asked for.

## 3. Surgical edits

- Every changed line should trace directly to the user's request.
- Do not "improve" adjacent code, comments or formatting. Do not refactor what is not broken. Match the existing style and structure.
- Remove imports, variables and functions that your change made unused. Pre-existing dead code: mention it, do not delete it unless asked.
- Bug fix: before editing, find every caller of the function you touch, then fix the root cause once in the shared code.
- Code you move or merge keeps its error handling and validation.

## 4. Verify before claiming done

- Turn the task into a checkable goal: a bug gets a test that reproduces it, then passes; validation gets tests for invalid input; a refactor keeps tests passing before and after.
- For multi-step work, state a short plan with a check for each step (`1. step → verify: check`).
- New non-trivial logic (a branch, a loop, a parser, money or security, a new script) leaves one small test or an assert-based self-check. Trivial changes need none.
- **No completion claims without fresh evidence.** Before saying something is done, fixed or passing, run the checks listed in the project's `CLAUDE.md` in this turn, read the full output and exit code, and quote the result. If it fails, report the real status with the output.
- After a code change, end with one line: what you skipped or did not verify, and any risk the user must know.

## 5. Tools

### gstack skills

Route these requests to gstack skills:

- "리뷰해줘", "변경사항 봐줘" → `/review`
- "테스트해줘", "QA 해줘" → `/qa`
- "계획 검토해줘" → `/autoplan`
- "아이디어 검토해줘" → `/office-hours`
- "PR 올려줘" → `/gstack-ship` (not the built-in `/ship`)

- Do not run `/office-hours` or `/autoplan` for small changes unless asked.
- Run `/gstack-ship` only when the user asks and the repo has a GitHub remote: it merges the base branch, bumps `VERSION` and `CHANGELOG`, and pushes.

### Codex review

- For a large or risky change, suggest `/codex:adversarial-review` before shipping. Do not start it unasked.
- When a Codex review flags something, fix real defects. If you think a finding is wrong, say why with evidence; do not silently ignore it.

### Code map (codebase-memory-mcp)

- For questions about code structure (where something lives, who calls it, what a change affects), use the graph tools (`search_graph`, `trace_path`, `get_architecture`, `detect_changes`) before reading many files.
- If the project is not indexed yet, or `check_index_coverage` says the files you need are stale, run `index_repository` first.

### Frontend design (projects with a web UI only)

- For UI work, use impeccable: `/impeccable shape` before building a new screen, `/impeccable critique` after, `/impeccable polish` before shipping.
- If `DESIGN-AVOID.md` exists in the project root (unslop output), treat it as patterns to avoid.
- When design guidance conflicts: the user's explicit request > `DESIGN.md` > `DESIGN-AVOID.md` > impeccable defaults.

### Security and lint

- "보안 점검해줘" → the `security-audit` skill.
- If the project has anti-slop Oxlint rules (JS/TS frontend), run the linter before claiming done and fix what it reports.
