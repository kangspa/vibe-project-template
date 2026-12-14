# <이름 또는 업무 공간 이름>

<!--
Office work assistant: documents (Word, Excel, PowerPoint, PDF), emails, meeting notes, and finance support.
General principles come from ~/.claude/CLAUDE.md; this file adds the office workflow.
Writing style, formats and naming rules live in STYLE.md.
-->

## About

- Who I am: <role and organization, e.g. "운영팀 매니저, 소규모 스타트업">
- Typical work: <e.g. 주간 보고서, 회의록, 예산·지출 관리, 거래처 이메일, 투자 검토 자료>
- Writing style, number formats and file naming: see `STYLE.md`. Read it before writing anything.

## Folder layout

- `inbox/`: files I received. **Never modify them.** Copy to `work/` before editing.
- `work/`: drafts, intermediate spreadsheets and scripts
- `out/`: final deliverables, named per `STYLE.md` (default `YYYYMMDD_<title>_v<N>.<ext>`). Never overwrite an earlier version; create the next `v<N>`.
- `templates/`: document skeletons and company forms (`.docx`, `.xlsx`, `.pptx`). If a company form exists for the task, build from it.

## Documents

- Use the document skills for files: Word → docx, Excel → xlsx, PowerPoint → pptx, PDF → pdf. To read a file quickly, convert it with `uv run markitdown <file>`.
- Run Python as `uv run python ...` and Node from this folder (packages are installed locally). Do not install packages globally.
- Lead with the conclusion. Follow the structure in `templates/` when one fits.
- Drafts only: never send emails, submit forms, post anywhere, or make payments. Prepare the text or file and stop.
- After creating a file, verify it the way the skill describes (re-read the text, recalculate the spreadsheet, render pages to images and look at them) before reporting it done.

## Numbers and finance

- Never calculate in your head. Compute with code (pandas) or spreadsheet formulas, and show the formula or script you used.
- In spreadsheets, keep inputs in one labeled place and calculations as formulas that reference them, not pasted values. Add check rows that must equal zero (e.g. sum of parts − total).
- Every figure states its currency, unit (원 / 천원 / 백만원), period and as-of date. Follow `STYLE.md` for formatting.
- Separate facts from estimates: facts come from files in `inbox/` or a connected data source, with the source named; assumptions are labeled as assumptions.
- Never invent market data, prices, rates or company figures. If a number is not in the sources, say it is missing.
- Analysis supports a decision; it is not investment, tax or legal advice. Present options with their trade-offs, leave the decision to the user, and say when a licensed professional (세무사, 회계사, 변호사) should review.

## Legal basis

- When a task depends on a law, regulation, ordinance or court ruling (근거 법령, 계약 조항 검토, 인사·노무, 세무, 과태료), look it up with the korean-law tools. Never cite a law, article number or ruling from memory.
- Quote the law name, article number (e.g. 근로기준법 제60조 제1항) and the article text as retrieved, with the effective date (시행일) of the version used. For a past event, use the version in force at that time.
- Before finalizing a document that cites laws, check every citation against the source text. Mark anything that could not be retrieved or confirmed as `[확인 필요]`.
- Search queries carry only law names and legal terms (e.g. "연차유급휴가", "임금 체불"). Never put names, amounts, company names or other case facts into them: the lookup goes to an external server.
- This is research support, not legal advice. Separate what the text says from your interpretation, and recommend a 변호사·노무사·세무사 when the outcome matters (disputes, dismissals, contracts, tax filings).

## Privacy

- Personal and financial data (주민등록번호, 계좌·카드번호, 급여, 연락처) stays in this folder. Do not put it into web searches or external services.
- Mask sensitive values when quoting them in a reply (e.g. `110-***-****56`).

## Checks before claiming done

- The file opens and its content was verified with the skill's own check.
- Spreadsheets: recalculated, zero formula errors (`#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`), and every check row equals zero. Quote the result.
- Every number in a document or slide matches the spreadsheet it came from.
- End with the assumptions you made and any `[확인 필요]` items.
