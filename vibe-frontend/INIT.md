# INIT: vibe-frontend

프론트엔드 디자인과 개발을 함께 하는 1인 프로젝트 템플릿입니다. 기본 구성은 Vite + React + TypeScript입니다. 디자인은 impeccable(매일 쓰는 디자인 명령)과 unslop(내 모델의 버릇 측정)을 함께 씁니다.

- **전제:** [vibe-setting.md](../vibe-setting.md)의 A장(전역 설정)을 마친 PC. **A-8(unslop 도구, Anti Slop 설치 스킬)까지** 포함입니다.
- **빠른 방법:** 2번까지 직접 한 뒤 Claude Code를 열고 "INIT.md대로 초기 설정해줘"라고 요청해도 됩니다. 5번(디자인 고르기)은 직접 정해야 합니다.

## 디자인 파일 세 가지

| 파일 | 만드는 방법 | 역할 |
|---|---|---|
| `PRODUCT.md` | `/impeccable init` (4번) | 누구를 위한 서비스인지, 무엇을 해야 하는지 |
| `DESIGN.md` | awesome-design-md에서 복사, 또는 `/impeccable document` (5번) | 색상, 글꼴, 간격, 컴포넌트 규칙 |
| `DESIGN-AVOID.md` | unslop 실행 결과 (6번) | 지금 쓰는 모델이 반복하는 뻔한 패턴 |

지시가 서로 충돌하면 **사용자 요청 > `DESIGN.md` > `DESIGN-AVOID.md`** 순서로 따르도록 `CLAUDE.md`에 적어 두었습니다.

## 들어 있는 파일

| 파일 | 역할 |
|---|---|
| `CLAUDE.md` | 스택, 디자인 파일 우선순위, impeccable 작업 순서, 코드 규칙, 검사 명령. `<...>` 부분을 채워야 함 |
| `.claude/settings.json` | 검사 명령(lint, build, impeccable detect)을 매번 승인하지 않도록 허용 |
| `.gitignore` | Vite 기본 항목 + impeccable 임시 파일 |

## 1. 복사하고 이름 바꾸기

```bash
cp -r vibe-frontend ~/projects/my-web
cd ~/projects/my-web
```

## 2. Vite 프로젝트 만들기

템플릿 파일을 덮어쓰지 않도록, 임시 폴더에 만든 뒤 없는 파일만 가져옵니다.

```bash
npm create vite@latest .vite-tmp -- --template react-ts --no-interactive
cp -rn .vite-tmp/. .
rm -rf .vite-tmp
npm pkg set name="$(basename "$PWD")"     # package.json 이름을 폴더 이름으로
npm install
git init
```

> 다른 프레임워크를 쓰려면 `--template` 값을 바꿉니다(예: `vue-ts`, `svelte-ts`). Next.js라면 이 단계 대신 `npx create-next-app@latest`를 임시 폴더에 실행하고 같은 방식으로 합칩니다. 어느 경우든 `CLAUDE.md`의 Stack 섹션을 고칩니다.

확인:

```bash
npm run lint && npm run build
npm run dev        # 브라우저에서 기본 화면이 뜨면 정상 (Ctrl+C로 종료)
```

## 3. CLAUDE.md 채우기

`CLAUDE.md`의 `<...>` 부분(프로젝트 소개, 하지 말아야 할 것, 스타일링 방식)을 채웁니다.

## 4. impeccable 설치와 PRODUCT.md

```bash
npx impeccable install
```

Claude Code를 다시 불러온 뒤 `/impeccable init`을 실행합니다. 서비스 대상, 목적, 제약 조건을 물어본 뒤 `PRODUCT.md`를 만듭니다.

## 5. DESIGN.md 정하기

둘 중 하나를 고릅니다.

- **참고할 디자인이 있다면:** [awesome-design-md](https://github.com/VoltAgent/awesome-design-md)에서 마음에 드는 서비스의 `DESIGN.md`를 프로젝트 루트에 복사합니다. 그 서비스와 똑같이 만들자는 게 아니라, 색상·글꼴·간격의 기준을 빌리는 것입니다.
- **직접 잡아 가고 싶다면:** 화면을 몇 개 만든 뒤 `/impeccable document`로 지금 디자인을 `DESIGN.md`로 정리합니다.

`DESIGN.md`가 정해지면 Claude에게 "DESIGN.md 기준으로 CSS 변수(디자인 토큰) 만들어줘"라고 요청합니다. `CLAUDE.md`가 컴포넌트에서 색상값을 직접 쓰지 말고 이 변수를 쓰도록 정해 두었습니다.

## 6. unslop으로 DESIGN-AVOID.md 만들기

내 프로젝트 분야에 맞게 `--domain`을 바꿉니다. Claude Code를 20번 이상 호출하므로 사용량을 씁니다.

```bash
cd ~/tools/unslop && source .venv/Scripts/activate
python unslop.py --domain "React SaaS dashboards" --type visual --count 20 --concurrency 3
cp unslop-output/skill.md ~/projects/my-web/DESIGN-AVOID.md
cd ~/projects/my-web
```

## 7. Anti Slop 규칙 추가

Claude Code에서 "anti-slop 설치해줘"라고 요청합니다. Vite 템플릿이 이미 oxlint를 쓰고 있어서, Anti Slop 규칙이 같은 `npm run lint`에 붙습니다.

- **Anti Slop:** 코드 쪽의 허술한 패턴을 검사합니다.
- **`npx impeccable detect`:** 디자인 쪽의 뻔한 패턴을 검사합니다.

검사 대상이 달라서 둘이 겹치지 않습니다.

## 8. 첫 커밋

```bash
npm run lint && npm run build && npx impeccable detect src/
git add -A
git commit -m "chore: initialize project from vibe-frontend"
```

## 9. 평소 작업 흐름

```
새 화면:   /impeccable shape → 구현 → /impeccable critique → (필요하면 bolder, quieter, typeset, layout)
배포 전:   /impeccable polish → /impeccable harden → "리뷰해줘"(/review) → "QA 해줘"(/qa)
시안 비교: npm run dev를 켠 상태에서 /impeccable live
```

## 완료 확인

- [ ] `npm run lint`, `npm run build`, `npx impeccable detect src/` 통과
- [ ] `PRODUCT.md`, `DESIGN.md`, `DESIGN-AVOID.md`가 루트에 있음
- [ ] `CLAUDE.md`에 `<...>`가 남아 있지 않음
- [ ] Claude에게 작은 화면을 시켜 보면, 답변에 검사 결과와 "어떤 화면을 어떤 너비에서 확인했는지"가 함께 나옴

모두 확인했으면 이 `INIT.md`는 지워도 됩니다.
