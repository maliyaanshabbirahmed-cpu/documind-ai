# DocuMind AI

A free-first, locally runnable Python + Streamlit application that:

1. **Extracts Data** from uploaded documents (`.pdf`, `.jpg`, `.jpeg`, `.png`, `.docx`, `.xlsx`, `.csv`, `.txt`).
2. Helps users **Understand My Data** through grounded answers (SQLite FTS5 + local Ollama), deterministic Python calculations (Pandas/NumPy), and Plotly charts.

> **Current status:** **Phase 0 complete** (inspection & specification baseline). No application code has been written yet. Awaiting owner approval to begin Phase 1.

## Repository Contents

| Path | Description |
|---|---|
| [`docs/DOCUMIND_MASTER.md`](docs/DOCUMIND_MASTER.md) | **Authoritative specification** (wins over any older `skills.md`) |
| [`docs/PHASE_0_REPORT.md`](docs/PHASE_0_REPORT.md) | Hardware, Python, Ollama, OCR, PyPI compatibility, and risk report |
| [`docs/reference/legacy-skills.md`](docs/reference/legacy-skills.md) | Older DocuMind AI `skills.md` archived for reference (**superseded** by `DOCUMIND_MASTER.md`) |
| `.env.example` | Safe local-only configuration template (no secrets) |
| `.gitignore` | Blocks uploaded documents, databases, `.env`, `.venv`, and caches |
| `data/.gitkeep` | Controlled local storage directory placeholder |

## Core Principles

- Python calculates numbers; the local LLM only explains them.
- No paid APIs, cloud databases, or cloud models (`:cloud` tags blocked by default).
- No fake extraction results, confidence scores, or fabricated source references.
- Original files remain untouched; corrections are stored separately.
- Designed for Windows 10 with 8 GB RAM (page-by-page PDF processing, one heavy operation at a time, bounded LLM context).
- Works without Ollama for extraction, search, calculations, charts, and exports.

## Planned Setup (Windows PowerShell — from Phase 1 onwards)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
ollama list
tesseract --list-langs
.\.venv\Scripts\python.exe -m streamlit run app.py
```

*(Note: `requirements.txt` and `app.py` will be added starting in Phases 1–2.)*

## Licensing Notice

Planned PDF engine **PyMuPDF** is dual-licensed under **GNU AGPL-3.0** or a commercial Artifex license. Review and approve licensing terms before distributing this application or offering it as a hosted service.
