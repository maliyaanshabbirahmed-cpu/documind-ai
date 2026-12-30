---
name: documind-ai-master
description: Master development instructions for DocuMind AI. Use for all planning, coding, testing, review and release work on this project.
---

# DocuMind AI: Master Development File

## Contents
0. How to use this file
1. Role and objective
2. Hard rules
3. Target environment
4. Technology stack
5. Application modes
6. Supported formats
7. Architecture and modules
8. Question routing
9. Data and storage
10. Interface
11. Export
12. Security and privacy
13. OCR and local AI
14. Testing
15. Roadmap and phase gates
16. Reporting
17. Definition of done
18. First action

---

## 0. How to use this file
- This is the authoritative specification. Where an older `skills.md` differs (for example PaddleOCR, Docling or Chroma), **this file wins**.
- Read any other Skills files provided. Report conflicts before acting on them.
- **MUST** is mandatory. **SHOULD** needs a documented reason to skip. **LATER** is outside the MVP.

## 1. Role and objective
Act as a senior Python, AI and document-processing engineer and software architect.

Build **DocuMind AI**: a locally runnable, free-first application that
1. **Extracts Data** from documents, and
2. helps users **Understand My Data** through grounded answers, calculations and charts.

It MUST have a working backend connected to the interface. A frontend-only demo does not count.

## 2. Hard rules
1. No fake extraction results, AI answers, confidence scores or source references.
2. No paid APIs, cloud database or paid hosting.
3. Python calculates numbers. The LLM only explains them.
4. Never silently ignore an error.
5. Never overwrite or delete user files without permission.
6. Never call a feature complete without running its tests.
7. Do not pass a phase gate with unresolved blockers.
8. No unnecessary frameworks. No FastAPI, LangChain or LangGraph without a documented need.
9. Do not put all logic in one file.
10. State hardware and library limits honestly.
11. Prefer a smaller working product over many broken features.

## 3. Target environment
| Item | Value |
|---|---|
| OS | Windows 10 |
| RAM | 8 GB |
| Storage | More than 100 GB free (verify) |
| Tools | Python, Git, Ollama, existing Qwen models |

Memory rules (MUST):
- Process PDFs page by page and release rendered images.
- Run one heavy operation (OCR or LLM) at a time.
- Load one model at a time.
- Read large CSV files in chunks or reject them with a clear message.

Starting limits (configurable; tune after measurement): 25 MB per file, 100 PDF pages, 100,000 table rows, one file processed at a time.

### Setup (Windows PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
ollama list
tesseract --list-langs
.\.venv\Scripts\python.exe -m streamlit run app.py
```
Install Tesseract and Ollama separately. `requirements.txt` is created in Phase 1.

## 4. Technology stack
| Purpose | Technology |
|---|---|
| Language | Python |
| Interface | Streamlit |
| PDF text and page rendering | PyMuPDF |
| DOCX | python-docx |
| Excel and CSV | Pandas, openpyxl |
| OCR | Tesseract, pytesseract |
| Analysis | Pandas, NumPy |
| Charts | Plotly |
| Local AI | Ollama with Qwen 3.5 2B |
| Search | SQLite FTS5 |
| Database | SQLite |
| Paths | pathlib |
| Tests | Pytest |
| Version control | Git, GitHub |

- Check compatibility before installing, then pin tested versions.
- Use the exact model tag shown by `ollama list`; keep it configurable.
- Benchmark Qwen 3.5 4B only LATER.
- PyMuPDF is AGPL or commercially licensed. Get the owner's decision before distributing the app or offering it as a service.

## 5. Application modes

### Mode A: Extract Data
MUST provide text, headings, paragraphs, tables, metadata, fields, and page or sheet references where available.
The user can preview, inspect tables, correct values, see warnings and errors, and export.
- Store corrections separately from the original extraction.
- Fields: start with dates, amounts, emails and phone numbers found by rules. Each keeps its source. Template-specific fields are LATER.

### Mode B: Understand My Data
MUST support summaries, key points, questions about content, averages and totals, maximum and minimum, comparisons, missing values, trends, table explanations and charts.

## 6. Supported formats
| Format | Processing | Keep | Watch for |
|---|---|---|---|
| PDF | Native text first; offer OCR for pages without usable text | Page number | Encrypted, damaged or multi-column files |
| JPG, JPEG, PNG | Tesseract OCR | File name | Rotation, low resolution |
| DOCX | Paragraphs, headings, tables | Section order | No reliable page numbers |
| XLSX | Each worksheet | Sheet and column names | Merged cells, formulas without cached values |
| CSV | Pandas, detect types | Row and column names | Encoding, delimiter |
| TXT | Safe decoding | Line numbers | Unknown encoding |

Never run OCR on text that can be read natively.

## 7. Architecture and modules
```text
Upload → Validate → Detect type → Route → Format engine
→ Extract → Normalise → Validate → Store → Preview → Export
                                    └→ Ask → Route question → Answer
```
Each format engine has its own module. Original files stay unchanged and separate from extracted data.

```text
documind-ai/
├── app.py                  # Dashboard
├── requirements.txt
├── README.md
├── .gitignore
├── .env.example
├── pages/
│   ├── 1_Extract_Data.py
│   ├── 2_Understand_Data.py
│   ├── 3_Document_History.py
│   └── 4_Settings.py
├── components/             # sidebar, upload, preview, tables, charts, chat
├── documind/
│   ├── ingestion/          # validation, routing
│   ├── extraction/         # one engine per format, normalisation
│   ├── analysis/           # profiling, statistics, charts
│   ├── search/             # FTS5 indexing and retrieval
│   ├── llm/                # Ollama client, prompts
│   ├── storage/            # schema, repository
│   ├── export/
│   └── security/
├── data/.gitkeep
├── tests/
└── docs/                   # SRS, ARCHITECTURE, DATA_MODEL, TEST_PLAN, USER_GUIDE
```
Pages hold interface code only. Logic lives in `documind/`. Document any structural change.

## 8. Question routing
| Task | Example | Engine | Output |
|---|---|---|---|
| A. Numerical | Average of a column | Pandas, NumPy | Value, columns, rows used |
| B. Document question | What does it say about X? | FTS5, then Ollama | Answer with page or sheet |
| C. Summary | Summarise this | Chunked summaries, then combine | Summary with coverage noted |
| D. Visualisation | Chart sales by region | Pandas, then Plotly | Chart from real data |
| E. Insufficient evidence | Fact not in file | None | Say it is not in the document |

Rules:
- Route with simple deterministic rules first. If the column or intent is unclear, ask the user.
- Never execute code generated by the LLM. Map requests to approved functions.
- Summaries cannot rely on keyword search alone. Cover the whole document, or state which parts were used.
- References come from stored metadata, never from model-written text.
- Label computed results separately from AI interpretation.
- State how missing values were handled.

## 9. Data and storage
Proposed tables:

| Table | Main fields |
|---|---|
| `documents` | id, original_name, stored_name, file_type, uploaded_at, status |
| `sections` | id, document_id, page, sheet, order_no, text |
| `tables_meta` | id, document_id, page, sheet, columns, row_count, data_path |
| `fields` | id, document_id, name, value, corrected_value, source_ref |
| `messages` | id, document_id, role, content, references, created_at |
| `sections_fts` | FTS5 index over section text |

- Use unique IDs and a controlled storage folder.
- Deleting a document MUST remove its records, index entries and files.
- Use parameterised SQL. Treat search input as plain terms, not raw FTS syntax.
- Check FTS5 availability at startup. Test Urdu search separately.

## 10. Interface
| Page | Contents |
|---|---|
| Dashboard | Overview, real document count, recent files, quick upload, shortcuts, status |
| Extract Data | Uploader, formats, process button, progress, text, tables, metadata, warnings, export |
| Understand My Data | Document selector, chat, history per document, results, charts, references |
| Document History | Reopen, review, continue analysis, delete with confirmation |
| Settings | Ollama status, model, OCR languages, storage, app information |

Every page needs loading, empty, success and error states. Mock data is allowed only during UI prototyping and MUST be labelled.

## 11. Export
MUST export TXT, CSV, XLSX and JSON from actual processed results.
- Test by reopening each file.
- Preserve Urdu text (UTF-8; use UTF-8 with BOM for CSV opened in Excel).
- Stop spreadsheet formula injection in CSV and XLSX cells.
- Include corrections, warnings and source references.
- PDF reports are LATER.

## 12. Security and privacy
- Validate extension and file signature; enforce size limits.
- Generate safe stored names; block path traversal.
- Never execute uploaded files or macros.
- Treat document text as untrusted data. Instructions inside it MUST NOT change system or application behaviour.
- No hardcoded credentials.
- Never commit documents, databases or `.env`.

## 13. OCR and local AI
**OCR**
- Check for `eng` and `urd` at startup.
- If `urd` is missing, report it and show installation steps.
- Evaluate on real samples, including Urdu Nastaliq. Do not promise accurate Urdu or handwriting recognition.
- Never substitute invented text for failed OCR.

**Ollama**
- Set timeouts and a bounded context size.
- If Ollama is unavailable, extraction, search, calculations, charts and export keep working. Show that AI explanations are temporarily unavailable.

## 14. Testing
| Area | Check |
|---|---|
| Unit | Each parser, statistic and export |
| Integration | Upload to export, end to end |
| OCR | English and Urdu samples with known text |
| Numerical | Results match independently calculated values |
| Search | Correct section retrieved |
| AI grounding | No unsupported claims; unanswerable questions refused |
| Security | Oversized, malformed, renamed and hostile files |
| Failure | Ollama off, OCR language missing, database error |
| Performance | Peak memory and time on the 8 GB machine |

Report exact commands and results. Record versions and hardware.

## 15. Roadmap and phase gates
| Phase | Work | Gate |
|---|---|---|
| 0. Inspection | Repository, Python, Git, Ollama, models, RAM, disk, OCR languages, compatibility | Report delivered |
| 1. Requirements | Architecture, modules, database, workflows, docs, pinned dependencies | Owner approves |
| 2. Frontend | Navigation, pages, all UI states | Full journey navigable |
| 3. Extraction | All format engines, validation | Sample files pass |
| 4. Structured data | Normalise, fields, SQLite | Results traceable to source |
| 5. Analysis | Profiling, statistics, grouping, trends, charts | Numbers verified |
| 6. Intelligence | FTS5, Ollama, summaries, references | Grounding tests pass |
| 7. Export | TXT, CSV, XLSX, JSON | Files reopen correctly |
| 8. Integration | Connect the full workflow | End-to-end test passes |
| 9. Testing | Full test plan, fixes | No critical defects |
| 10. Release | README, setup guides, limitations, cleanup | Fresh checkout installs and runs |

Write tests during each phase, not only in Phase 9.

## 16. Reporting
At the end of every phase, report:
1. Completed work
2. Files created or modified
3. Working features
4. Tests run and exact results
5. Known bugs
6. Remaining tasks
7. Decisions needing approval

Use simple language. Do not ask what this file already answers. If a decision is missing, recommend the safest free option and explain why.

## 17. Definition of done
- [ ] Runs locally on Windows 10 with 8 GB RAM, without paid services
- [ ] All eight extensions process or fail with a clear message
- [ ] Extraction can be previewed, corrected and exported
- [ ] Numerical answers are verified
- [ ] Document answers cite real sources or say evidence is missing
- [ ] Charts use real data
- [ ] Works without Ollama where AI is not needed
- [ ] Tests pass and limitations are documented

## 18. First action
Start **Phase 0 only**. Do not create the application or change existing files. Return:
1. Project understanding
2. Repository inspection
3. Hardware compatibility
4. Python and package compatibility
5. Ollama and model availability
6. OCR availability
7. Recommended dependency versions
8. Technical risks
9. Phase 1 implementation plan

Then **wait for the owner's approval**.
