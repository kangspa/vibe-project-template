# INIT: vibe-content

글, 이미지, 다이어그램, 음성, 영상을 바이브로 만드는 1인 콘텐츠 제작 템플릿입니다. 영상 제작과 콘텐츠 제작은 "기획 → 글·대본 → 에셋 → 영상" 흐름을 같이 쓰기 때문에 하나로 합쳤습니다.

- **전제:** [vibe-setting.md](../vibe-setting.md)의 A장(전역 설정)을 마친 PC
- **빠른 방법:** 2번까지 직접 한 뒤 Claude Code를 열고 "INIT.md대로 초기 설정해줘"라고 요청해도 됩니다.

## 도구 구성

| 역할 | 도구 | 설치 범위 |
|---|---|---|
| 영상 제작·편집 | [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML로 장면을 만들고 MP4로 렌더링, Apache 2.0) | 이 프로젝트 |
| 글 다듬기 | [humanizer](https://github.com/blader/humanizer) (AI 티 나는 표현 26가지 패턴 제거) | 이 프로젝트 |
| 다이어그램 | [diagram-design](https://github.com/cathrynlavery/diagram-design) (선택) | 이 프로젝트 |
| 음성 생성·받아쓰기 | [VoiceStudio](https://github.com/debpalash/VoiceStudio) (내 PC에서 돌아가는 음성 엔진, MCP로 Claude와 연결) | 앱은 PC 전체, 연결은 이 프로젝트 |
| 영상 처리 | FFmpeg | PC 전체 |
| 이미지 생성 | ComfyUI (선택, 7번) | PC 전체 |

플러그인을 **이 프로젝트 범위로만** 설치하는 이유는, 영상·글쓰기 스킬이 코딩 프로젝트에서까지 불려 오지 않게 하기 위해서입니다.

## 들어 있는 파일

| 파일·폴더 | 역할 |
|---|---|
| `CLAUDE.md` | 제작 흐름, 사실·저작권 규칙, 비용 승인 규칙, 완료 확인 방법 |
| `BRAND.md` | 대상, 말투, 색상·글꼴, 채널별 형식. **채워야 함** |
| `briefs/_template.md` | 콘텐츠 한 편의 기획서 양식 |
| `assets/SOURCES.md` | 사용한 에셋의 출처·라이선스 기록 |
| `writing/`, `videos/` | 글·대본, HyperFrames 영상 프로젝트 |
| `assets/audio/` | VoiceStudio로 만든 내레이션 |
| `.claude/settings.json` | 미리보기·렌더·영상 확인 명령과 VoiceStudio 음성 생성·받아쓰기를 매번 승인하지 않도록 허용 |

## 1. 사전 준비 (PC에 한 번)

### 1-1. FFmpeg

HyperFrames 렌더링에 필요합니다(Node.js 22.19 이상도 필요하지만, 전역 설정에서 24.15 이상을 설치했습니다). **PowerShell**에서 설치합니다.

```powershell
winget install --id Gyan.FFmpeg -e
```

터미널을 새로 열고 `ffmpeg -version`으로 확인합니다.

### 1-2. VoiceStudio

내레이션 생성, 받아쓰기(자막용), 더빙을 내 PC에서 처리하는 음성 엔진입니다. 외부 서비스로 음성을 보내지 않고 비용도 들지 않습니다. 646개 언어를 지원하지만, 한국어 품질은 엔진마다 다르니 첫 테스트에서 직접 들어 보세요.

1. [최신 릴리스](https://github.com/debpalash/VoiceStudio/releases/latest)에서 Windows 설치 파일을 받아 설치합니다. NVIDIA GPU가 있으면 빠르고, 없으면 CPU로도 돌아가지만 느립니다.
2. **음성 파일이 대화에 통째로 들어오지 않게 설정합니다.** 기본 설정에서는 생성한 음성(WAV)이 base64 텍스트로 대화에 들어와 토큰을 크게 씁니다. 아래 환경 변수를 설정하면 파일로 저장하고 경로만 알려 줍니다. **PowerShell**에서 실행합니다.

   ```powershell
   setx OMNIVOICE_MCP_OUTPUT_MODE files
   setx OMNIVOICE_MCP_BASE_PATH "$env:USERPROFILE\content"
   ```

   `OMNIVOICE_MCP_BASE_PATH`는 VoiceStudio가 파일을 읽고 쓸 수 있는 유일한 폴더입니다. 콘텐츠 프로젝트들을 모아 두는 상위 폴더로 지정합니다(이 안내에서는 `~/content`).
3. VoiceStudio를 다시 시작합니다.

> README는 이 두 값을 "VoiceStudio 백엔드의 환경 변수"로 설정하라고만 안내합니다. 데스크톱 앱이 사용자 환경 변수를 그대로 읽는지는 직접 확인하지 못했습니다. 5번 테스트에서 음성이 파일 경로로 돌아오지 않고 긴 텍스트로 들어오면, 앱의 **Settings**에서 같은 항목을 찾아 설정하세요.

> **라이선스:** VoiceStudio는 AGPL-3.0입니다. 앱으로 음성을 만들어 콘텐츠에 쓰는 것은 문제없지만, VoiceStudio 코드를 고쳐 서비스로 배포하면 소스 공개 의무가 생깁니다.

## 2. 복사하고 이름 바꾸기

```bash
cp -r vibe-content ~/content/my-channel
cd ~/content/my-channel
git init
```

> 원본 영상처럼 큰 파일은 git에 넣지 않는 편이 좋습니다. 렌더 결과(`out/`)는 이미 `.gitignore`에 들어 있습니다. 원본 영상이 많다면 `assets/footage/`도 `.gitignore`에 추가하고 따로 백업하세요.

## 3. 프로젝트용 플러그인 설치

```bash
claude plugin marketplace add heygen-com/hyperframes --scope project
claude plugin install hyperframes@hyperframes --scope project
claude plugin marketplace add blader/humanizer --scope project
claude plugin install humanizer@humanizer --scope project

# 선택: 다이어그램이 필요하면
claude plugin marketplace add cathrynlavery/diagram-design --scope project
claude plugin install diagram-design@diagram-design --scope project
```

실행한 뒤 `.claude/settings.json`에 `enabledPlugins`가 추가되었는지 확인합니다. Claude Code를 다시 열면 `/hyperframes`, `/humanizer`가 명령 목록에 보입니다.

이어서 VoiceStudio를 이 프로젝트에 MCP로 연결합니다. VoiceStudio 앱이 켜져 있어야 합니다.

```bash
claude mcp add --transport http --scope project voicestudio http://localhost:3900/mcp/ --header "X-OmniVoice-Client-Id: claude-code"
```

프로젝트 루트에 `.mcp.json`이 생깁니다. Claude Code를 다시 열고 `/mcp`에서 `voicestudio`가 연결되어 있는지 확인합니다. VoiceStudio 앱의 **Integrations → Claude Code**에서 같은 설정을 `.mcp.json`으로 내보낼 수도 있습니다.

> 끝의 `/`까지 그대로 적습니다(`/mcp/`). 포트를 바꿨다면 `3900` 대신 그 포트를 씁니다.

## 4. BRAND.md 채우기

Claude Code에서 "BRAND.md 채우게 나한테 질문해줘"라고 요청하면 하나씩 물어보며 채워 줍니다. `CLAUDE.md`의 About 섹션도 함께 채웁니다.

## 5. 첫 작업으로 확인하기

먼저 음성만 따로 확인합니다.

```
"VoiceStudio로 '안녕하세요, 테스트입니다'를 한국어로 읽어줘"
```

답변에 긴 base64 텍스트가 아니라 **파일 경로**가 나오고, 그 파일이 `assets/audio/`로 옮겨지면 성공입니다. 들어 보고 마음에 드는 목소리를 `BRAND.md`의 "목소리" 항목에 적습니다.

이어서 전체 흐름을 확인합니다.

```
"briefs 템플릿으로 15초짜리 채널 인트로 영상 기획서 만들어줘 (내레이션 포함)"
→ 기획서 확인
→ "이 기획서대로 대본 쓰고 내레이션 만들어서 영상까지 만들어줘"
→ 미리보기 확인 후 "렌더링해줘"
```

`out/`에 내레이션과 자막이 들어간 MP4가 생기고, 답변에 `ffprobe`로 확인한 길이와 해상도가 나오면 성공입니다.

## 6. 첫 커밋

```bash
git add -A
git commit -m "chore: initialize content project from vibe-content"
```

## 7. (선택) 함께 쓰면 좋은 도구

| 도구 | 언제 | 주의 |
|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 이미지·영상 소스를 내 PC에서 생성할 때 | 성능 좋은 GPU가 필요 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 리서치부터 대본, 생성, 편집까지 에이전트에게 통째로 맡길 때 | 이 프로젝트에 붙이는 도구가 아니라 **별도 폴더에 받아서** 그 안에서 작업. Python 3.10 이상, 유료 생성 API 사용(단계마다 비용 승인), 내부에서 Remotion 사용 |
| [Remotion](https://github.com/remotion-dev/remotion) | HyperFrames **대신** 쓸 때. React에 익숙하거나, 데이터로 같은 형식의 영상을 대량으로 찍어 낼 때 | HyperFrames와 역할이 같으니 하나만 씀. 개인·직원 3명 이하 회사·비영리는 무료(상업적 사용 포함), 그 외는 회사용 라이선스 필요. HyperFrames에는 Remotion 프로젝트를 옮겨 오는 `/remotion-to-hyperframes`가 있음 |
| [pixelfx](https://github.com/patch-gg/pixelfx) | 픽셀 아트·레트로 게임 느낌의 콘텐츠를 만들 때 | 일반 콘텐츠용이 아니라 게임용 이펙트 모음(244개, MIT). 스프라이트 시트로 내보내 `assets/`에 넣고 영상에 겹쳐 씀. `assets/SOURCES.md`에 기록 |

## 완료 확인

- [ ] `ffmpeg -version` 동작
- [ ] `/hyperframes`, `/humanizer`가 Claude Code 명령 목록에 보임
- [ ] `/mcp`에서 `voicestudio`가 연결됨, 음성 생성 결과가 파일 경로로 돌아옴
- [ ] `BRAND.md`, `CLAUDE.md`에 `<...>`가 남아 있지 않음
- [ ] 5번의 테스트 영상이 `out/`에 렌더링됨

모두 확인했으면 이 `INIT.md`는 지워도 됩니다.
