# INIT: vibe-rust-indie

1인 개발용 Rust 프로젝트 템플릿입니다. 이 폴더를 복사하고 폴더 이름을 바꾼 뒤, 아래 순서대로 진행하면 초기 설정이 끝납니다.

- **전제:** [vibe-setting.md](../vibe-setting.md)의 A장(전역 설정)을 마친 PC. Rust용 사전 준비(Build Tools, rustup, cargo-audit)도 포함입니다.
- **빠른 방법:** 2번까지 직접 한 뒤 Claude Code를 열고 "INIT.md대로 초기 설정해줘"라고 요청해도 됩니다.

## 들어 있는 파일

| 파일 | 역할 |
|---|---|
| `CLAUDE.md` | 프로젝트 지시문 (소개, 에러 처리·unsafe 규칙, 검사 명령). `<...>` 부분을 채워야 함 |
| `clippy.toml` | 테스트 코드에서는 `unwrap()`·`expect()` 허용 |
| `.claude/settings.json` | 검사 명령(`cargo fmt`, `clippy`, `test`)을 매번 승인하지 않도록 허용 |
| `.gitignore` | Rust 기본 제외 항목 |

## 1. 복사하고 이름 바꾸기

폴더 이름이 그대로 crate 이름이 됩니다. 영문 소문자와 하이픈만 쓰세요.

```bash
cp -r vibe-rust-indie ~/projects/my-tool
cd ~/projects/my-tool
```

## 2. 프로젝트 만들기

```bash
git init
cargo init                 # 라이브러리라면 cargo init --lib
```

`cargo init`이 `.gitignore` 아래에 주석 몇 줄을 덧붙이는데, 지워도 되고 그냥 둬도 됩니다.

이어서 `Cargo.toml`에 clippy 규칙을 추가합니다. 에러 처리 없이 `unwrap()`·`expect()`를 쓰면 경고가 나고, 검사 명령의 `-D warnings` 때문에 실패로 처리됩니다.

```bash
cat >> Cargo.toml <<'EOF'

[lints.clippy]
unwrap_used = "warn"
expect_used = "warn"
EOF
```

## 3. 동작 확인

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

세 명령이 모두 통과하면 됩니다.

## 4. CLAUDE.md 채우기

`CLAUDE.md`의 `<...>` 부분을 채웁니다.

- **About:** 무엇을 만드는지, crate 종류(바이너리 / 라이브러리 / 워크스페이스), 하지 말아야 할 것
- **Code:** 쓸 에러 처리 crate를 정했다면 적습니다. 예: 라이브러리는 `thiserror`, 바이너리는 `anyhow`. 정하지 않았다면 그 줄의 예시만 지웁니다.

워크스페이스(crate 여러 개)로 만든다면, CLAUDE.md 안내대로 clippy·test 명령에 `--workspace`를 붙입니다.

## 5. (선택) 툴체인 고정

여러 PC에서 같은 Rust 버전을 쓰고 싶다면 `rust-toolchain.toml`을 만듭니다.

```toml
[toolchain]
channel = "1.99"
components = ["rustfmt", "clippy"]
```

## 6. 첫 커밋

```bash
git add -A
git commit -m "chore: initialize project from vibe-rust-indie"
```

## 7. (선택) 추가 설정

- **리뷰 게이트:** 중요한 프로젝트라면 Claude Code에서 `/codex:setup --enable-review-gate`를 실행합니다.
- **화면이 있다면:** Tauri처럼 프론트엔드를 JS로 만든다면, 프론트 쪽은 [vibe-frontend](../vibe-frontend/INIT.md)의 디자인 단계를 따릅니다. Leptos, Dioxus 같은 Rust 웹 프레임워크는 impeccable 실시간 편집(`live`) 모드를 지원하지 않습니다.
- **출시 전:** `cargo audit`으로 의존 crate의 알려진 취약점을 점검합니다.

## 완료 확인

- [ ] `cargo clippy ... -D warnings`, `cargo test` 통과
- [ ] `CLAUDE.md`에 `<...>`가 남아 있지 않음
- [ ] Claude Code에서 작은 기능을 시켜 보면, 답변 끝에 fmt·clippy·test 실행 결과가 함께 나옴

모두 확인했으면 이 `INIT.md`는 지워도 됩니다.
