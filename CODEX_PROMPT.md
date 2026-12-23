# Codex build prompt — Conversion Station v2

**Build here (clean repo):** `github.com/YellowKidokc/CONVERSION_STATION`, branch `OBS-Plugin-Final-Claude` (local clone `D:\GitHub\CONVERSION_STATION`).
**Existing code to harvest from (read, copy what works, do not modify there):** `D:\GitHub\pipeline-workflows\00_CONVERSION_STATION` (engine at `backside/engine/src/theophysics_conversion/`).

## 0. David's baseline — every station works this way, always

**Every conversion type is one station folder, named consistently, all side by side in ONE flat list:**
```
TO_MD__HTML/        TO_MD__PDF/        TO_MD__DOCX/       TO_MD__EPUB/
TO_MD__PPTX/        TO_MD__XLSX/       TO_MD__IMAGE_OCR/  TO_MD__WEB_URL/
TO_MD__AUDIO/       TO_MD__VIDEO/      TO_MD__YOUTUBE/    TO_MD__SUBTITLE/
FROM_MD__HTML/      FROM_MD__DOCX/     FROM_MD__PDF/      FROM_MD__TEXT/
FROM_MD__EPUB/      TO_MD__ANYTHING/   (auto-detect, routes to the right one)
```
No nesting of stations inside stations. Same naming pattern everywhere so it sorts and reads cleanly.

**Inside every station, the same lanes:**
```
INBOX/                 normal queue
INBOX_PRIORITY/        if anything is here, it runs FIRST (then the normal inbox)
INBOX_SERIES/<name>/   a named series; output keeps the series folder name
INBOX_GROUP/<name>/    a batch run together; one group report
OUTBOX/                good results (mirrors SERIES/GROUP subfolders)
REVIEW/                self-check FAIL, with a reason file next to each
PROCESSED/             originals after success
LOGS/                  run logs + run_report.md/json
```

**"Here's this folder — take it from here, export there":** every station also accepts
`RUN.bat "<any source folder>" "<any output folder>"` (and drag-and-drop a folder onto the bat), recursive, keeping the source tree in the output. Same self-check, same report.

**Parallel always:** process files in parallel (worker pool, default = CPU cores, configurable; whisper/GPU jobs default to 1). Priority still runs first. Logs stay per-file and never interleave.

**Pandoc is in:** use it wherever it is the best converter (DOCX, EPUB, HTML↔MD, MD→DOCX/PDF/HTML). `INSTALL.bat` offers `winget install pandoc` with a yes/no; if missing, fall back and say so in the report.

**Self-check on every file** (section 2b): PASS / WARN / FAIL, written next to each output and into the run report. FAIL never counts as done.

---

## Original rework notes (v1, still valid)

**Original repo with the broken engine:** `D:\GitHub\pipeline-workflows\00_CONVERSION_STATION`
**Owner:** David Lowe. **Written by:** Claude (Opus 5.5), 2026-12-22, after reading the engine and a real failed conversion.
**Goal in one line:** every file that goes in comes out as clean Markdown (and HTML when asked), using the best converter for its format, and **if the output is wrong, the station says so loudly** instead of passing it.

You are part of the team. "I don't know" is welcome and better than guessing. If something in this prompt is wrong when you check the files, say so in your report.

---

## 1. What is broken now (verified, not guessed)

The engine is `backside/engine/src/theophysics_conversion/`. Tested on `Anything to Markdown/inbox/eternal-life.html` → `eternal-life.canonical.md`:

| # | Defect | Cause (file:line area) |
|---|---|---|
| D1 | **Page title is lost.** The `<h1>Eternal life</h1>` and subtitle never appear. | `html_adapter.py` `DROP_SELECTORS` deletes every `<header>`, but these pages put the article title inside `<header>`. |
| D2 | **Words glued together:** `## 01The story`, `## TTier 1…`, `WORKING DEFINITIONTODO`, `(auto)ζωὴ αἰώνιος` | html2text joins adjacent inline/block children (`<span class="n">01</span>The story`, `<small>…</small><mark>`) with no separator. |
| D3 | `<dl>` definition lists become indented text that renders as a code block. | html2text default handling of dt/dd. |
| D4 | **No quality check.** The JSON shows `"warnings": []` for this mangled output. Exit code 0, file moved to processed. | Only check is "markdown is empty". |
| D5 | `process-inbox.ps1` default `-Config` is hard-coded to `X:\00_CONVERSION_STATION\…`. Not portable. | `param()` block. |
| D6 | Outputs land loose beside the station (e.g. `Anything to Markdown/*.canonical.md`) rather than in a predictable outbox. | write path logic / ad-hoc runs. |
| D7 | No Markdown→HTML direction at all. | missing. |

Installed on David's PC (Python 3.13): markitdown, html2text, bs4, lxml, markdownify, pymupdf4llm, PyMuPDF, openai-whisper, faster-whisper. **Not installed:** pandoc, trafilatura, docling, readability-lxml, pypandoc.

---

## 2. What to build

### 2a. Best converter per format (with fallback chain)
Each format gets a **primary** and **fallback**; the quality gate (2b) picks the winner when both run.

| Format | Primary | Fallback(s) |
|---|---|---|
| HTML (our own pages) | Custom BeautifulSoup pass + **markdownify** (fix D1–D3) | pandoc (`-f html -t gfm`) if installed; html2text last |
| HTML (web articles) | **trafilatura** (main-content extraction) | readability-lxml → markdownify |
| PDF | **pymupdf4llm** | docling (optional extra) → markitdown |
| DOCX / PPTX / XLSX / EPUB | **pandoc** for DOCX/EPUB; markitdown for PPTX/XLSX | markitdown for all |
| Audio / video | **faster-whisper** (timestamps kept) | openai-whisper |
| Subtitles / transcripts | existing `transcript_adapter.py` (keep, it works) | — |
| Images | markitdown + tesseract OCR if available | warn if OCR unavailable |
| Markdown → HTML (new) | **pandoc** (`-f gfm -t html5 --standalone --mathjax`) with a **dark** template | python-markdown + same template |

Pandoc is optional: detect it; if missing, the station still runs and the report says "pandoc not installed — using fallback."

**HTML fixes required:**
- Drop only site chrome: `nav`, `footer`, `aside`, `script`, `style`, and `header` **only when it has no `h1`/`h2`**. Never drop an `<h1>`.
- Emit the page `<h1>` (or `<title>`) as `# Title` at the top, and keep subtitle/version lines.
- Insert a space or line break between adjacent inline/block children so text never glues (`01 The story`, `WORKING DEFINITION: TODO`). Strip decorative numbering spans (`span.n`) or render them as `01 ·`.
- `<dl>`: render as `**Term:** definition` lines.
- `<mark class="todo">` → keep the word, optionally as `==TODO==`.
- Keep MathJax/LaTeX (`$…$`, `\(...\)`) intact.

### 2b. Quality gate — the station must tell us when it is wrong
After every conversion, run `quality_check.py` and write the verdict into the `.conversion.json`. **Verdict = PASS / WARN / FAIL**, with reasons. Checks:
1. **Glued-word detector:** regex for lowercase/digit immediately followed by uppercase word start inside a line (`\b\d+[A-Z][a-z]`, `[a-z][A-Z]{2,}`), and known joins (`TODOTODO`). Count > threshold → WARN, many → FAIL.
2. **Title present:** source had `h1`/`title` → output must contain it.
3. **Text coverage:** visible words in source (after dropping chrome) vs words in output. Below 85% → WARN, below 60% → FAIL. Report the ratio.
4. **Heading parity:** count of h1–h3 in source vs `#` headings in output.
5. **Broken structure:** stray `|---|` without table, indented blocks that came from `<dl>`, raw HTML tags left over, mojibake (`Ã`, `â€`).
6. **Empty / tiny output** → FAIL.
7. **Round-trip check (HTML only):** MD → HTML → visible text, compare to original visible text; report similarity.

Rules: **FAIL** → file is NOT moved to processed; it goes to `review/` with a one-line reason; exit code 3. **WARN** → converted, moved, but listed in the run report. **Never** report PASS with a mangled file again (D4).

### 2c. Components, one job each (David's standing rule)
Every piece is its **own Python script + its own `.bat` launcher that works alone**, and one **main chain** script/bat runs them in order:
```
01_detect.py / 01_DETECT.bat
02_convert.py / 02_CONVERT.bat            (uses the per-format chain above)
03_quality_check.py / 03_QUALITY.bat      (gate; can be run on any existing .md + source)
04_md_to_html.py / 04_MD_TO_HTML.bat      (new; dark template)
05_report.py / 05_REPORT.bat              (writes run_report.md + run_report.json)
RUN_ALL.bat → run_all.py                  (chains 01–05 over the inbox)
```
- **Portable:** all paths relative to the script's own folder (`Path(__file__).parent`); no `X:\`, no `C:\Users\…`. Config defaults ship inside the repo.
- **GUI-friendly:** David is not command-line friendly. Bat files double-click; each prints a short plain-English summary at the end ("12 converted, 2 WARN, 1 FAIL — see review/").
- Keep the existing engine package; refactor converters into it rather than starting a second engine.

### 2d. Folders
Use the section 0 layout (flat `TO_MD__*` / `FROM_MD__*` stations, each with INBOX / INBOX_PRIORITY / INBOX_SERIES / INBOX_GROUP / OUTBOX / REVIEW / PROCESSED / LOGS). Keep the existing SHA-256 dedupe index. The engine lives once in `engine/`; stations hold only folders + their bat launchers (no copied code per station).

### 2e. Tests
- Add golden tests: put `eternal-life.html` (copy, don't move) and one PDF, one DOCX in `backside/engine/tests/fixtures/` with expected `.md`.
- A test that **fails on the current output** of eternal-life (glued headings, missing title) and passes after your fix.
- `pytest` must pass. Report the numbers.

---

## 3. Do not
- Do **not** move, rename or delete David's original documents. `JUNK_QUARANTINE_2026-09-23/` (37k files) and `TOOLS/` are untouched. Work on copies in fixtures.
- Do not add any network calls or API keys to conversion (local only).
- Do not install system software silently; document `winget install pandoc` (and tesseract) as optional steps in `INSTALL.bat` with a clear message.

## 4. Deliverables
1. Updated engine + the five component scripts/bats + `RUN_ALL.bat`.
2. `INSTALL.bat` updated (pip deps: trafilatura, readability-lxml, markdownify, pymupdf4llm, faster-whisper; optional pandoc/tesseract via winget, with yes/no prompt).
3. `README_STATION.md`: one page, plain English, what to double-click.
4. Report back: what you changed, pytest results, and the before/after of `eternal-life.html` (first 30 lines each), plus the quality verdict for both.
5. Anything in this prompt you found to be wrong.

**Open floor:** anything you want to say about this system or a better design, say it.
