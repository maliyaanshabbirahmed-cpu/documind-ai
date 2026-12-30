# DocuMind AI — Phase 0 Inspection Report

**Date:** 2026-12-30  
**Status:** Phase 0 complete (read-only inspection). Application implementation has not started; awaiting owner approval for Phase 1.

---

## 1. Project Understanding

DocuMind AI is a **free-first, locally runnable** Python + Streamlit application with a real backend connected to SQLite, SQLite FTS5, Pandas/NumPy, Plotly, Tesseract OCR, and local Ollama (`qwen3.5:2b`).

- **Mode A — Extract Data:** Accept 8 extensions (`.pdf`, `.jpg`, `.jpeg`, `.png`, `.docx`, `.xlsx`, `.csv`, `.txt`), extract text/headings/paragraphs/tables/metadata/rule-based fields with page/sheet/line references, support corrections stored separately from original extractions, show warnings/errors, and export to TXT, CSV, XLSX, and JSON.
- **Mode B — Understand My Data:** Route questions deterministically—numerical questions to Pandas/NumPy, document questions to SQLite FTS5 + Ollama grounding, summaries to chunked full-document or explicitly scoped summarization, charts to Pandas + Plotly, and unanswerable questions to explicit "not in the document" refusals.

## 2. Repository Inspection & Specification Conflicts

- No existing `documind-ai` repository was found locally prior to creating this repository.
- Found an older DocuMind AI planning file (`skills (1).md`, archived at `docs/reference/legacy-skills.md`).
- An unrelated `Skills.md` (`psx-stock-dashboard`) was also found in `Downloads` and intentionally **excluded** from this repository.

### Conflicts Resolved (`docs/DOCUMIND_MASTER.md` wins)

| Area | Older `legacy-skills.md` | Authoritative `DOCUMIND_MASTER.md` | Resolution |
|---|---|---|---|
| Document parsing | Recommends Docling | PyMuPDF, `python-docx`, Pandas, `openpyxl` | Use Master stack |
| OCR engine | Recommends PaddleOCR | Tesseract + `pytesseract` (`eng`, `urd`) | Use Tesseract |
| Search / retrieval | Chroma or Qdrant + Sentence Transformers (`documind/rag/`) | SQLite FTS5 (`documind/search/`) | Use SQLite FTS5 |
| Pages & layout | 3 pages, parsers under `ingestion/`, `pdf_report.py` in MVP | 4 pages (`1_Extract_Data`..`4_Settings`), one engine per format in `extraction/`, PDF report **LATER** | Use Master layout |
| Backend framework | FastAPI "if separation is justified" | No FastAPI, LangChain, or LangGraph without documented need | Plain Python modules |
| Roadmap | Phases 0–11 | Phases 0–10 | Follow Master roadmap |
| File extensions | Lists 7 labels (omits explicit `jpeg`) | Explicit 8 extensions (`.pdf`, `.jpg`, `.jpeg`, `.png`, `.docx`, `.xlsx`, `.csv`, `.txt`) | Support all 8 |
| Agent roles | Splits Codex (coding) and Antigravity (UI/browser QA) | Single senior engineer/architect role | Confirm if multiple agents will share the repo |

## 3. Hardware Compatibility

| Component | Observed Value | Assessment |
|---|---|---|
| OS | Microsoft Windows 10 Pro, 64-bit (`10.0.19045`, Build `19045`) | Matches target |
| CPU | Intel Core i5-6440HQ @ 2.60 GHz (4 cores / 4 threads) | Adequate for parsing & Pandas; slow for local LLM and OCR |
| GPU | Intel HD Graphics 530 (integrated, shared memory, driver `31.0.101.2111`) | **CPU-only** inference (no discrete GPU/CUDA) |
| Physical RAM | `7.66 GB` usable total; `0.79 GB` free at inspection time | **Major constraint** — close heavy apps during OCR/LLM runs |
| Virtual memory | `16.44 GB` total; `5.28 GB` free | Relying on swap will severely slow Ollama/OCR |
| Disk (`C:`) | `237.91 GB` total; `120.17 GB` free | Meets `> 100 GB` free target |

## 4. Python and Package Compatibility

- **Git:** `2.55.0.windows.3`. Global `user.name` was placeholder `"Your Name"`; `core.autocrlf` was unset.
- **Package manager:** `winget` available (`choco` and `scoop` not found).
- **Python runtimes:**
  - **Python 3.12.10** (64-bit, `pip 25.0.1`, `sqlite3 3.49.1`, **FTS5 OK**, `venv` OK) — **clean** global site-packages (`pip` only). **Recommended for `.venv`.**
  - **Python 3.14.6** (64-bit, default launcher `*`, `pip 26.2.1`, `sqlite3 3.50.4`, **FTS5 OK**, `venv` OK) — global site-packages contains ~130 packages including `torch`, `ultralytics`, `opencv-python`, `gradio`, `fastapi`.

## 5. Ollama and Model Availability

- **Ollama CLI:** `0.40.21` (running; `http://localhost:11434/api/tags` reachable; no model currently loaded).
- **`OLLAMA_MODELS`:** Unset (default `%USERPROFILE%\.ollama\models`).

| Model Tag | Size (Disk / API) | Params | Quant | Context Max | Projector | Capabilities | Role |
|---|---|---|---|---|---|---|---|
| `qwen3.5:2b` | `2.7 GB` / `2.5 GiB` | `1.9B` | `Q8_0` | `262144` | `clip` (`331.42M`) | completion, vision, tools, **thinking (default `true`)** | **Default local model** (Apache 2.0) |
| `qwen3.5:4b` | `3.3 GB` / `3.1 GiB` | `4.2B` | `Q4_K_M` | `262144` | `clip` (`333.51M`) | completion, vision, tools, **thinking (default `true`)** | **LATER** benchmark only (Apache 2.0) |
| `glm-5.3-flash:cloud` | Cloud (`-`) | `321B` | `FP8` | — | — | Cloud-hosted | **Blocked** (violates local-first / Hard Rule 2) |

Key `qwen3.5:2b` findings:
- `Q8_0` makes it `2.7 GB` on disk (nearly as large as `qwen3.5:4b` `Q4_K_M` at `3.3 GB`), plus a `331.42M` `clip` vision projector.
- `thinking` defaults to `true`; pass `think: false` (configurable) and cap `num_predict` to keep CPU inference practical.
- Max context is `262144`; explicitly pass bounded `num_ctx` (e.g., `2048`–`4096`) on every request.

## 6. OCR Availability

- **Tesseract:** **NOT installed** (not in `PATH` or standard Windows directories).
- **`TESSDATA_PREFIX`:** Unset.
- **Languages (`eng`, `urd`):** Neither is installed.
- **Free install steps (before Phase 3 OCR tests):**
  1. Install via `winget install --id UB-Mannheim.TesseractOCR` (or UB Mannheim Windows installer).
  2. Add `C:\Program Files\Tesseract-OCR` to `PATH` (or set `TESSERACT_CMD` in `.env` / Settings).
  3. Verify `eng` with `tesseract --list-langs`.
  4. Download `urd.traineddata` from `tesseract-ocr/tessdata_fast` (or `tessdata_best`) into `tessdata` and re-verify with `tesseract --list-langs`.
- **Honest limit:** Tesseract struggles with Urdu Nastaliq ligatures, skewed/low-DPI scans, and handwriting. Accuracy must be measured on real samples.

## 7. Recommended Candidate Dependency Versions (Not Yet Installed)

Verified against PyPI metadata (`requires_python`, Windows x64 `cp312`/`cp314` wheels, transitive dependencies, licenses). Final exact pins will be locked after `.venv` install and testing in Phase 1.

| Package | PyPI Latest | Recommended Candidate | License | Notes |
|---|---|---|---|---|
| `streamlit` | `1.69.0` | `1.59.2` *(or `1.69.0`)* | Apache-2.0 | `1.59.2` is conservative; `1.69.0` adds `starlette`/`uvicorn`/`anyio` and requires `pyarrow!=25.0.0,<27,>=12.0.0` |
| `pymupdf` | `2.3` | **`1.28.2`** | **AGPL-3.0 / Commercial** | `2.3` pulls in `onnxruntime`, `pymupdf-layout`, `pymupdf4llm`, `networkx`, `pyyaml`, `psutil`, `tabulate`. **`1.28.2` has 0 extra deps.** |
| `python-docx` | `1.2.0` | `1.2.0` | MIT | `py3-none-any`; requires `lxml>=3.1.0` (`lxml==6.2.1` has `cp312`/`cp314` wheels) |
| `pandas` | `3.1.2` | **`2.3.3`** *(or `3.0.3`)* | BSD-3-Clause | `2.3.3` avoids Pandas 3.x breaking changes |
| `numpy` | `2.6.0` | `2.4.4` | BSD-3-Clause / MIT | `cp312`/`cp314` wheels; compatible with Pandas 2.3.3 and 3.x |
| `openpyxl` | `3.1.5` | `3.1.5` | MIT | `py3-none-any` |
| `pytesseract` | `0.3.13` | `0.3.13` | Apache-2.0 | `py3-none-any` |
| `pillow` | `13.0.0` | `12.3.0` | MIT-CMU | Avoids Pillow 13.x breaking changes |
| `plotly` | `7.3.0` | **`6.9.0`** | MIT | Avoids Plotly 7.x breaking changes |
| `requests` | `2.34.2` | `2.34.2` | Apache-2.0 | Lightweight HTTP client for local Ollama API |
| `python-dotenv` | `1.2.5` | `1.2.5` | BSD-3-Clause | `.env` configuration loader |
| `pytest` | `9.2.0` | `9.2.0` | MIT | Test runner |

*(Note: `pyarrow` latest `27.0.0` violates `streamlit==1.69.0`'s `<27` bound; `pyarrow==26.0.0` has `cp312`/`cp314` wheels.)*

**Licensing note:** PyMuPDF is dual-licensed AGPL-3.0 or commercial (Artifex). Owner decision required before distributing or hosting DocuMind AI.

## 8. Technical Risks

- **Severe RAM pressure** (`7.66 GB` usable, `0.79 GB` free at inspection time).
- **`pymupdf==2.3` dependency bloat** (`onnxruntime` etc.) — avoided by pinning `1.28.2`.
- **`qwen3.5:2b` `Q8_0` + `clip` projector + default `thinking: true` + `262K` context** — mitigated by `think: false`, bounded `num_ctx`, `num_predict` cap, timeouts.
- **CPU-only inference latency** — Ollama remains optional so extraction, search, stats, charts, and export keep working.
- **Tesseract & `urd` missing; Nastaliq OCR limits** — startup check + real sample evaluation.
- **SQLite FTS5 Urdu tokenization** — test `unicode61` tokenizer on real Urdu samples in Phase 6.
- **Accidental cloud model use (`glm-5.3-flash:cloud`)** — reject `:cloud` tags by default.
- **PyMuPDF AGPL-3.0 licensing** — revisit before distribution/SaaS.
- **Prompt injection & formula injection** — untrusted-data framing; neutralize spreadsheet formula prefixes in CSV/XLSX.
- **Urdu encoding on Windows/Excel** — UTF-8 internally; UTF-8 BOM (`utf-8-sig`) for CSV exports.
- **Major-version churn (`pandas 3.x`, `plotly 7.x`, `pillow 13.x`, `streamlit 1.69.0`)** — conservative pins verified in `.venv`.

## 9. Phase 1 Implementation Plan (Pending Owner Approval)

1. Scaffold directory layout (`app.py`, `pages/`, `components/`, `documind/...`, `tests/`, `docs/`).
2. Author `docs/SRS.md`, `docs/ARCHITECTURE.md`, `docs/DATA_MODEL.md`, `docs/TEST_PLAN.md`, `docs/USER_GUIDE.md`.
3. Create Python 3.12.10 `.venv`, install candidate dependencies, verify imports + `pip check` + SQLite FTS5 smoke test, and write pinned `requirements.txt`.
4. Wait for owner approval before starting Phase 2.
