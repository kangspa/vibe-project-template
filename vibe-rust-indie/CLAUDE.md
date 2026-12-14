# <프로젝트 이름>

<!--
Copy this file to <rust project>/CLAUDE.md and fill in the <...> parts.
General rules (coding principles, tools) come from ~/.claude/CLAUDE.md; this file only adds what is specific to this project.
-->

## About

- What it is: <one line, e.g. "CLI that syncs local notes to S3">
- Crate type: <binary / library / workspace with crates: ...>
- Not in scope: <things the agent should not build or touch>

## Environment

- If `rust-toolchain.toml` exists, it pins the toolchain; do not change it unless asked.
- Add dependencies with `cargo add <crate>`. Before adding a crate, check `std` and the crates already in `Cargo.toml`. Never add a crate for a few lines.
- Do not enable extra crate features unless the task needs them.

## Code

- Errors: return `Result` and use `?`. No `unwrap()` or `expect()` outside tests, examples and cases that truly cannot fail (then leave a one-line reason). Use the error crates the project already uses (<e.g. thiserror for library errors, anyhow in the binary>).
- No `unsafe` unless asked. If it is needed, add a `// SAFETY:` comment explaining why it is sound.
- Do not clone just to quiet the borrow checker when borrowing works. If a clone is the simplest correct fix, say so in the reply.
- Keep public APIs small: `pub` only what other modules or crates need.
- Unit tests go in a `#[cfg(test)] mod tests` block in the same file; integration tests go in `tests/`.
- Do not silence clippy with `#[allow(...)]` unless you add a one-line reason.

## Checks before claiming done

Run all of these and quote the result:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

- In a workspace, add `--workspace` to the clippy and test commands.
- If formatting fails, run `cargo fmt --all` and re-check.
- Before a release, also run `cargo audit` and report any advisories.
