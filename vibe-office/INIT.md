# INIT: vibe-office

일반 사무 업무용 템플릿입니다. 보고서, 회의록, 이메일, 엑셀, 발표 자료, PDF 작업과 예산·지출 정리나 재무 분석 같은 금융 업무 보조를 Claude Code에서 진행할 수 있게 구성했습니다.

- **전제:** [vibe-setting.md](../vibe-setting.md)의 A장(전역 설정)을 마친 PC
- **빠른 방법:** 2번까지 직접 한 뒤 Claude Code를 열고 "INIT.md대로 초기 설정해줘"라고 요청해도 됩니다.

> **먼저 확인할 것:** Claude가 읽는 문서 내용은 대화의 일부로 Anthropic에 전송됩니다. 회사 문서를 다룬다면 회사의 보안·AI 사용 규정을 먼저 확인하세요. 이 폴더는 원격 저장소(GitHub 등)에 올리지 않는 것을 기본으로 합니다.

## 도구 구성

| 역할 | 도구 | 설치 범위 |
|---|---|---|
| Word·Excel·PowerPoint·PDF 만들기·고치기 | Anthropic 공식 [document-skills](https://github.com/anthropics/skills) (docx, xlsx, pptx, pdf) | 이 프로젝트 |
| 재무 분석 | Anthropic 공식 [financial-analysis](https://github.com/anthropics/financial-services) (비교 기업 분석, DCF, 3대 재무제표 모델, 엑셀 점검, 발표 자료 점검) | 이 프로젝트 |
| 문서 스킬이 쓰는 프로그램 | LibreOffice(수식 재계산·변환·미리보기), Pandoc, Poppler(PDF → 이미지) | PC 전체 |
| 문서 스킬이 쓰는 패키지 | Python(openpyxl, pandas 등), Node(docx, pptxgenjs) | 이 폴더 안 |
| 법령·판례 근거 확인 | [korean-law-mcp](https://github.com/chrisryugj/korean-law-mcp) (법제처 Open API 기반. 법령 조문, 판례, 행정규칙, 별표·서식, 벌칙·과태료 조회와 인용 검증) | 이 프로젝트 |
| 글 다듬기·다이어그램 | humanizer, diagram-design (선택) | 이 프로젝트 |

## 들어 있는 파일

| 파일·폴더 | 역할 |
|---|---|
| `CLAUDE.md` | 폴더 사용 규칙, 문서 작성 방식, 숫자·금융 규칙, 개인정보 규칙, 완료 확인 방법 |
| `STYLE.md` | 문체, 숫자·날짜 표기, 파일 이름 규칙, 이메일 인사말. **채워야 함** |
| `templates/` | 보고서·회의록·이메일 뼈대. 회사 양식(`.docx` 등)도 여기에 넣음 |
| `inbox/` | 받은 파일 (에이전트가 수정하지 않음) |
| `work/` | 작업 중인 초안과 계산 |
| `.claude/settings.json` | 파일 읽기(`markitdown`)와 git 조회 명령을 매번 승인하지 않도록 허용 |

`out/`(최종 결과물)은 처음 파일을 만들 때 생깁니다. `inbox/`와 `out/`은 기밀 문서가 많아서 `.gitignore`에 들어 있습니다.

## 1. 사전 준비 (PC에 한 번)

**PowerShell**에서 설치합니다.

```powershell
winget install --id TheDocumentFoundation.LibreOffice -e
winget install --id JohnMacFarlane.Pandoc -e
winget install --id oschwartz10612.Poppler -e
```

터미널을 새로 열고 확인합니다. `soffice`가 없다고 나오면 LibreOffice 설치 폴더의 `program`(보통 `C:\Program Files\LibreOffice\program`)을 PATH에 추가합니다. `pdftoppm`도 같은 방식으로 Poppler의 `bin` 폴더를 추가합니다.

```bash
soffice --version && pandoc --version && pdftoppm -v
```

## 2. 복사하고 이름 바꾸기

```bash
cp -r vibe-office ~/office/my-office
cd ~/office/my-office
git init      # 로컬 기록용. 원격 저장소에는 올리지 않음
```

## 3. 문서 스킬용 패키지 설치 (이 폴더 안)

문서 스킬은 Python과 Node 스크립트로 파일을 만듭니다. 패키지를 PC 전체가 아니라 이 폴더 안에만 설치합니다.

```bash
uv init --bare --python 3.13
uv add openpyxl pandas "markitdown[docx,pptx,xlsx,pdf]" pypdf pdfplumber python-pptx pillow defusedxml lxml
npm init -y
npm install docx pptxgenjs
```

확인:

```bash
uv run python -c "import openpyxl, pandas, pypdf, pdfplumber, pptx; print('python ok')"
node -e "require('docx'); require('pptxgenjs'); console.log('node ok')"
```

## 4. 프로젝트용 플러그인 설치

```bash
# 문서 스킬 (docx, xlsx, pptx, pdf)
claude plugin marketplace add anthropics/skills --scope project
claude plugin install document-skills@anthropic-agent-skills --scope project

# 재무 분석 핵심 스킬
claude plugin marketplace add anthropics/financial-services --scope project
claude plugin install financial-analysis@claude-for-financial-services --scope project

# 법령·판례 근거 확인 (키 없이 공개 서버 사용)
claude plugin marketplace add chrisryugj/korean-law-mcp --scope project
claude plugin install korean-law@korean-law-marketplace --scope project

# 선택: 글 다듬기, 다이어그램
claude plugin marketplace add blader/humanizer --scope project
claude plugin install humanizer@humanizer --scope project
claude plugin marketplace add cathrynlavery/diagram-design --scope project
claude plugin install diagram-design@diagram-design --scope project
```

실행한 뒤 `.claude/settings.json`에 `enabledPlugins`가 추가되었는지 확인합니다.

- **같은 스킬이 이미 있다면 문서 스킬 설치는 건너뜁니다.** claude.ai 계정 설정에 따라 Claude Code에 docx·xlsx·pptx·pdf 스킬이 이미 들어 있을 수 있습니다. `/skills`로 확인하고, 있다면 document-skills를 깔지 않아야 같은 스킬이 두 번 뜨지 않습니다.
- **financial-analysis의 데이터 연결(MCP)은 구독이 있어야 동작합니다.** FactSet, S&P Global, Morningstar 같은 금융 데이터 서비스 11곳이 들어 있고, 각 서비스의 구독이나 API 키가 필요합니다. 구독이 없다면 연결되지 않은 채로 남고, 분석 스킬(DCF, 비교 기업, 엑셀 점검 등)은 내가 넣은 자료로 그대로 쓸 수 있습니다. 쓰지 않는 연결은 `/mcp`에서 꺼 둡니다.
- **korean-law는 이미 있으면 건너뜁니다.** claude.ai 웹의 커넥터에 korean-law(같은 프로젝트)를 추가해 두었다면 Claude Code에도 그대로 들어옵니다. `/mcp`에 `claude.ai korean law`가 보이면 플러그인을 깔지 않아야 같은 도구가 두 벌 생기지 않습니다.
- **korean-law 플러그인은 제3자 공개 서버(`https://mcp.gomdori.app/law`)를 거칩니다.** 법령 검색어가 이 서버로 전송되므로, `CLAUDE.md`에 "검색어에는 법령명과 법률 용어만 넣는다"는 규칙을 넣어 두었습니다. 키 없이 쓰면 공용 한도(분당·하루)를 함께 나눠 씁니다. 한도에 자주 걸리거나 공개 서버를 거치지 않으려면 [법제처 Open API](https://open.law.go.kr)에서 인증키(OC, 무료)를 받고, 플러그인 대신 이 폴더에서 `npx --ignore-scripts --omit=optional korean-law-mcp setup`을 실행합니다(Node.js 20.19 이상). 설치 마법사가 `.mcp.json`에 키 대신 `${LAW_OC}` 참조를 넣으니, 키는 `setx LAW_OC 발급받은키`로 환경 변수에 저장하고 터미널을 다시 엽니다.
- **korean-law 도구는 조회만 합니다.** 처음 쓸 때 승인을 물으면 "다시 묻지 않기"를 골라도 됩니다.
- **humanizer는 영어 글의 AI 패턴을 기준으로 만들어졌습니다.** 한국어 문서에서는 효과가 덜할 수 있으니, 써 보고 맞지 않으면 빼도 됩니다.

## 5. STYLE.md, CLAUDE.md 채우기

Claude Code에서 "STYLE.md 채우게 나한테 질문해줘"라고 요청하면 하나씩 물어보며 채워 줍니다. `CLAUDE.md`의 About 섹션도 함께 채웁니다. 회사 양식 파일이 있다면 `templates/`에 넣습니다.

## 6. 첫 작업으로 확인하기

```
"work 폴더에 1~3월 지출 예시 표를 xlsx로 만들어줘. 항목별 합계와 월 합계는 수식으로, 검증 행도 넣어줘"
→ 답변에 재계산 결과(수식 오류 0개, 검증 행 0)가 나오는지 확인
→ "이 표로 1쪽짜리 지출 보고서를 docx로 만들어줘"
→ out/에 STYLE.md 규칙대로 이름 붙은 파일이 생기는지 확인

"근로기준법에서 연차유급휴가 조항 찾아서 조문 번호와 원문으로 알려줘"
→ 답변에 법령명, 조문 번호(제60조), 원문 인용과 기준일이 나오는지 확인
```

## 7. (선택) 업무별로 더 쓸 수 있는 것

| 도구 | 언제 |
|---|---|
| financial-services의 업종별 플러그인 (`investment-banking`, `equity-research`, `private-equity`, `fund-admin`, `operations`) | 투자은행, 주식 리서치, 사모펀드, 펀드 회계, KYC 업무를 할 때. 일반 사무에는 필요 없음 |
| 파이썬 실행 승인 줄이기 | 문서 스킬은 Python 스크립트를 자주 실행해서 매번 승인을 묻습니다. 번거로우면 `.claude/settings.local.json`의 `permissions.allow`에 `"Bash(uv run python:*)"`를 추가합니다. 이 파일은 커밋되지 않는 개인 설정입니다 |

## 완료 확인

- [ ] `soffice --version`, `pandoc --version`, `pdftoppm -v` 동작
- [ ] 3번의 `python ok`, `node ok` 출력
- [ ] `/skills`에 docx·xlsx·pptx·pdf가 한 번씩만 보임
- [ ] `/mcp`에 korean-law가 한 번만 보임 (플러그인 또는 claude.ai 커넥터 중 하나)
- [ ] `STYLE.md`, `CLAUDE.md`에 `<...>`가 남아 있지 않음
- [ ] 6번 테스트에서 엑셀 재계산 결과와 보고서 파일이 정상으로 나옴

모두 확인했으면 이 `INIT.md`는 지워도 됩니다.
