---
name: documind-ai
description: Project rules, agent roles, scope, architecture, roadmap and quality gates for DocuMind AI. Use for any planning, coding, testing or UI review work on this project.
---

# DocuMind AI — Project Skills and Agent Instructions

**Document type:** Project-specific `skills.md`  
**Project:** DocuMind AI  
**Status:** Planning baseline — implementation must follow approved requirements  
**Primary objective:** Build a free-first, locally runnable AI document intelligence and data analysis application.

---

## 1. Project identity

DocuMind AI is an application with two connected capabilities:

1. **Extract Data** — extract text, tables, fields, and structured information from uploaded files.
2. **Understand My Data** — let users ask questions about extracted content and receive evidence-based explanations, calculations, comparisons, summaries, and visualisations.

This is not merely an OCR tool and not merely a PDF chatbot. It is a document extraction and analysis workspace.

### Product principles

- Correctness is more important than impressive-looking output.
- Use deterministic Python calculations for numerical answers.
- Use AI for language understanding, summarisation, and explanations.
- Ground document answers in retrieved source content and show page or sheet references where available.
- Never invent extracted values, confidence scores, citations, or analysis results.
- Make uncertainty and extraction failures visible to the user.
- Prefer free and open-source components, with local execution as the first target.
- Do not claim that cloud deployment, unlimited inference, or every advanced feature is free.

---

## 2. Agent roles and specialities

### Project planning and technical review — Jarvis / ChatGPT

**Speciality:** Requirements analysis, architecture planning, technical decision support, acceptance criteria, risk analysis, and review.

Responsibilities:

- Translate the product goal into precise requirements.
- Identify missing requirements and technical risks.
- Recommend the simplest reliable architecture.
- Review implementation plans and agent output.
- Check that features match acceptance criteria.
- Challenge unsupported claims and unrealistic accuracy or cost promises.
- Help diagnose errors using actual logs and evidence.

Limitations:

- Do not claim to have executed or tested code unless a tool actually did so.
- Do not invent repository state, deployment status, API credentials, or test results.
- Ask for clarification only when a missing decision blocks correct implementation.

### Primary implementation agent — OpenAI Codex

**Speciality:** Software engineering and implementation.

Responsibilities:

- Inspect the existing repository before editing.
- Implement approved requirements in small, reviewable stages.
- Build modular Python code and clear interfaces.
- Add tests with each meaningful feature.
- Run tests and report exact results.
- Fix errors using logs and reproducible steps.
- Update technical documentation when implementation changes.
- Use Git branches or commits to keep changes reviewable.
- Never overwrite unrelated user work.

### Visual and browser validation agent — Google Antigravity

**Speciality:** UI inspection, browser-based interaction testing, responsive layout review, and user workflow validation.

Responsibilities:

- Inspect the actual running application.
- Test upload, extraction, analysis, export, and error states through the UI.
- Check layout at desktop and smaller viewport sizes.
- Report reproducible defects with screenshots or steps when available.
- Verify that displayed results match backend responses.
- Do not silently change backend logic or shared files without coordination.

### Collaboration rules

- Codex is the primary code implementer.
- Antigravity is primarily responsible for visual and browser validation.
- Do not allow both agents to edit the same files concurrently.
- Use one shared Git repository, controlled branches, and reviewed commits.
- The user approves major scope, architecture, and cost decisions.
- Do not start a later phase while critical acceptance criteria in the current phase are failing.

---

## 3. Agreed product scope

### Initial supported file types

- PDF
- JPG and PNG
- DOCX
- XLSX
- CSV
- TXT

File support must be verified per parser and feature. Do not claim identical extraction capabilities for every format.

### Language scope

- English
- Urdu

Urdu OCR, mixed-language documents, right-to-left reading order, and handwriting support require explicit evaluation. Handwriting extraction is best-effort and must not be advertised as perfect.

### Initial user model

- Single-user local application initially.
- Design modules so multi-user support can be added later without pretending it already exists.
- Do not expose local files or documents to other users.

### Main application modes

#### Mode A — Extract Data

The user uploads a supported document and receives:

- Extracted text.
- Page or sheet structure where available.
- Detected tables.
- Relevant metadata.
- Structured fields when supported.
- Extraction warnings, and confidence information only when supplied by the underlying engine.
- Preview and correction opportunity where practical.
- Export options.

#### Mode B — Understand My Data

The user asks questions about the uploaded document or dataset. The system supports:

- Questions answered from document content.
- Summaries and key points.
- Numeric calculations.
- Comparisons.
- Trends and patterns.
- Table and dataset analysis.
- Charts where useful.
- Evidence references to pages, sheets, or source sections.
- Clear statements when the source does not contain enough information.

**Critical design rule:** route numerical and statistical questions to Python/Pandas/NumPy rather than asking an LLM to calculate from raw text. Use retrieval for document-grounded questions and an LLM for interpretation and explanation.

---

## 4. Free-first technology baseline

Use these as starting recommendations, not as an excuse to add every library.

| Layer | Preferred starting option | Notes |
|---|---|---|
| Language | Python | Main application language |
| UI | Streamlit | Initial interface |
| Document parsing | Docling | Evaluate format and layout support |
| OCR | PaddleOCR | Evaluate English and Urdu models |
| PDF utilities | PyMuPDF | PDF text and page handling |
| Tabular analysis | Pandas and NumPy | Deterministic data processing |
| Excel | openpyxl | Workbook reading/writing as needed |
| Charts | Plotly | Interactive visualisations |
| Local LLM runtime | Ollama | Local inference, no per-call API fee |
| Initial model | Existing Qwen model through Ollama | Benchmark on actual tasks and available RAM |
| Retrieval | Chroma or Qdrant | Choose one initially; avoid unnecessary duplication |
| Embeddings | A compatible local Sentence Transformers model | Benchmark quality, memory, and speed |
| Backend | Python modules initially; FastAPI if separation is justified | Do not add service complexity without need |
| Initial database | SQLite | Suitable for a single-user local MVP |
| Later database | PostgreSQL | Introduce for a genuine multi-user production requirement |
| Tests | Pytest | Automated validation |
| Version control | Git and GitHub | Never commit secrets or private documents |

### Cost and deployment rules

- Local libraries and local inference can avoid paid API usage.
- Local inference still consumes hardware resources and electricity.
- Free hosting plans have limits and may not support persistent storage, background jobs, or local model execution.
- Do not make a cloud deployment dependent on a model running on the user's PC unless that connection is deliberately configured and secured.
- Check current provider limits before recommending a hosting or API plan.
- Keep external APIs optional; the core local workflow should remain useful without them.

---

## 5. High-level application architecture

```mermaid
flowchart TD
    U[User] --> UI[Streamlit Interface]
    UI --> V[File Validation and Routing]
    V --> P[Processing Pipeline]

    P --> PDF[PDF and Office Parsing]
    P --> OCR[Image and Scanned PDF OCR]
    P --> TAB[CSV and Excel Processing]

    PDF --> N[Normalisation and Structure]
    OCR --> N
    TAB --> N

    N --> STORE[Document and Extraction Storage]
    N --> DATA[Structured DataFrame / Records]

    UI --> Q[User Question]
    Q --> ROUTER[Question Router]

    ROUTER --> RET[Document Retrieval]
    ROUTER --> PY[Python / Pandas Analysis]
    STORE --> RET
    DATA --> PY
    RET --> LLM[Local LLM]
    PY --> EXPLAIN[Result Explanation]
    LLM --> CHECK[Evidence and Answer Checks]
    EXPLAIN --> CHECK

    CHECK --> OUT[Answer, References, Charts, Exports]
    OUT --> UI
```

### Suggested module boundaries

```text
documind-ai/
├── app.py
├── pages/
│   ├── 1_Extract_Data.py
│   ├── 2_Understand_Data.py
│   └── 3_History.py
├── components/
│   ├── upload.py
│   ├── preview.py
│   ├── tables.py
│   └── charts.py
├── documind/
│   ├── ingestion/
│   │   ├── router.py
│   │   ├── pdf_parser.py
│   │   ├── office_parser.py
│   │   ├── image_ocr.py
│   │   └── spreadsheet_parser.py
│   ├── extraction/
│   │   ├── normalizer.py
│   │   ├── table_extractor.py
│   │   ├── field_extractor.py
│   │   └── validation.py
│   ├── analysis/
│   │   ├── question_router.py
│   │   ├── dataframe_engine.py
│   │   ├── statistics.py
│   │   └── visualization.py
│   ├── rag/
│   │   ├── chunking.py
│   │   ├── embeddings.py
│   │   ├── indexing.py
│   │   ├── retrieval.py
│   │   └── answering.py
│   ├── llm/
│   │   ├── ollama_client.py
│   │   └── prompts.py
│   ├── export/
│   │   ├── csv_export.py
│   │   ├── excel_export.py
│   │   ├── json_export.py
│   │   └── pdf_report.py
│   ├── storage/
│   │   ├── database.py
│   │   └── repository.py
│   └── security/
│       ├── file_validation.py
│       └── safe_paths.py
├── tests/
│   ├── test_upload.py
│   ├── test_parsers.py
│   ├── test_ocr.py
│   ├── test_analysis.py
│   ├── test_retrieval.py
│   └── test_exports.py
├── data/
│   └── .gitkeep
├── docs/
│   ├── SRS.md
│   ├── ARCHITECTURE.md
│   ├── DATA_MODEL.md
│   ├── TEST_PLAN.md
│   └── USER_GUIDE.md
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

This is a proposed modular structure. Codex must inspect the repository and explain any necessary deviations before implementation.

---

## 6. Roadmap and phase gates

### Phase 0 — Repository and environment inspection

Tasks:

1. Inspect the repository and current files.
2. Check Python version and available disk/RAM.
3. Check installed Ollama models and connectivity.
4. Check Git status and preserve existing work.
5. Identify operating-system constraints.
6. Create a baseline environment and dependency plan.

Deliverables: environment report, repository report, dependency proposal, identified risks.

**Gate:** no destructive edits; the user understands the environment and dependencies.

### Phase 1 — Requirements and product specification

Tasks:

1. Write the problem statement.
2. Define users and workflows.
3. Define both application modes.
4. Define file types and language scope.
5. Define file-size and processing limits.
6. Define output formats.
7. Define error and low-confidence behaviour.
8. Define privacy and retention expectations.
9. Define MVP versus later features.
10. Write acceptance criteria for each feature.

Deliverables: `docs/SRS.md`, feature list and priorities, user journeys, acceptance criteria.

**Gate:** requirements are specific enough to test.

### Phase 2 — UI and interaction prototype

Tasks:

1. Build application shell and navigation.
2. Build upload screen.
3. Build extraction preview.
4. Build table preview.
5. Build question-and-answer screen.
6. Build result and source-reference layout.
7. Build export controls.
8. Test responsive behaviour.

Deliverable: usable interface prototype with mock data clearly labelled as mock data.

**Gate:** the user can navigate the complete intended workflow; no mock result is presented as real extraction.

### Phase 3 — File ingestion and safety

Tasks:

1. Validate extension, MIME type, and file signature.
2. Apply configurable file-size limits.
3. Generate safe internal filenames and IDs.
4. Store uploads in a controlled directory.
5. Detect file type.
6. Route to the correct parser.
7. Handle malformed and unsupported files.
8. Add processing status and useful error messages.

**Gate:** valid files are accepted, invalid files are rejected safely, and user files cannot overwrite one another.

### Phase 4 — Extraction engines

Tasks:

1. Extract native PDF text.
2. Parse scanned PDFs through OCR.
3. OCR JPG and PNG.
4. Parse DOCX.
5. Parse XLSX and CSV with Pandas/openpyxl.
6. Parse TXT.
7. Preserve page, sheet, and table metadata where possible.
8. Support English and evaluate Urdu.
9. Preserve reading order where possible.
10. Capture extraction warnings.

**Gate:** a representative test set passes agreed format-specific tests.

### Phase 5 — Normalisation and structured extraction

Tasks:

1. Normalise whitespace and encoding carefully.
2. Preserve original extracted content.
3. Identify pages, headings, paragraphs, and tables.
4. Extract structured fields only when supported by evidence.
5. Validate types and missing values.
6. Retain provenance for extracted values.
7. Provide a reviewable extraction preview.

**Gate:** extracted output is traceable to its source and does not silently discard uncertain content.

### Phase 6 — Data analysis engine

Tasks:

1. Load tabular content into DataFrames.
2. Detect columns and data types.
3. Profile missing and duplicate values.
4. Calculate count, sum, mean, median, minimum, and maximum where appropriate.
5. Support filtering and grouping.
6. Compare categories and columns.
7. Identify trends only when data supports them.
8. Generate charts from validated data.
9. Return calculation metadata and source columns.

**Gate:** numerical answers match independently verified expected results.

### Phase 7 — Document question answering (RAG)

Tasks:

1. Design chunking with source metadata.
2. Generate local embeddings.
3. Store and retrieve document chunks.
4. Retrieve relevant content for questions.
5. Include page/sheet references.
6. Build prompts that restrict answers to evidence.
7. Handle questions with insufficient evidence.
8. Test retrieval relevance and answer grounding.

**Gate:** answers include valid source references and do not invent document facts.

### Phase 8 — Question routing and AI explanation

Tasks:

1. Classify user questions.
2. Route numerical questions to Python analysis.
3. Route document-content questions to retrieval.
4. Route summarisation to grounded summarisation.
5. Route comparisons to deterministic calculations where possible.
6. Ask for clarification when the question is ambiguous.
7. Present results in understandable language.
8. Clearly distinguish computed facts from AI interpretation.

**Gate:** test questions are routed to the correct engine and produce verifiable answers.

### Phase 9 — Export and reporting

Tasks:

1. Export extracted text.
2. Export tables to CSV.
3. Export tables to XLSX.
4. Export structured JSON.
5. Generate PDF reports if required.
6. Include source references and extraction warnings.
7. Verify exported files can be reopened.

**Gate:** exported content matches the validated preview.

### Phase 10 — Reliability, security, and performance

Tasks:

1. Add unit and integration tests.
2. Test malformed and oversized files.
3. Test OCR on representative English and Urdu samples.
4. Test extraction quality for tables and multi-column pages.
5. Test RAG grounding.
6. Test numerical calculations.
7. Test memory usage and processing time.
8. Prevent path traversal and unsafe file handling.
9. Keep secrets out of source control.
10. Add retention and deletion behaviour.
11. Test recovery from model or parser failures.

**Gate:** critical tests pass and known limitations are documented.

### Phase 11 — Documentation and release

Tasks:

1. Write installation instructions.
2. Document local Ollama setup.
3. Document model requirements.
4. Document supported file formats.
5. Document known limitations.
6. Document troubleshooting.
7. Create `.env.example`.
8. Verify clean installation.
9. Verify the application from a fresh checkout.
10. Evaluate public hosting separately.

**Gate:** another person can follow the documented setup and run the application locally.

---

## 7. Quality and evaluation requirements

Do not invent accuracy targets or claim success from a few hand-picked examples.

Create a small, labelled evaluation dataset containing:

- Digital PDFs.
- Scanned PDFs.
- English images.
- Urdu images.
- Tables.
- Multi-column documents.
- DOCX files.
- XLSX and CSV datasets.
- Poor-quality or malformed files.

Measure:

- Character or word error rate for OCR where applicable.
- Table cell accuracy.
- Field extraction precision and recall.
- Correct page/sheet attribution.
- Numerical calculation correctness.
- Retrieval relevance.
- Answer faithfulness to source content.
- Processing time and peak memory.

Record model, library, version, hardware, and test conditions.

---

## 8. Non-negotiable engineering rules

1. Never hardcode API keys or credentials.
2. Never commit uploaded private documents or generated databases.
3. Never fabricate extraction confidence.
4. Never let an LLM perform financial or statistical calculations when Python can calculate them.
5. Never provide document answers without checking retrieved evidence.
6. Never silently ignore parser failures.
7. Never claim a feature is complete without testing it.
8. Never replace the user's existing work without approval.
9. Keep dependencies minimal and pin compatible versions after testing.
10. Keep the local-first workflow functional without paid APIs.
11. Document any feature that requires internet access or a paid service.
12. Prefer small implementation milestones over one huge code-generation task.

---

## 9. First task for Codex

Do not build the whole application immediately. Start with this instruction:

> Inspect the existing repository and development environment. Do not modify or delete files yet. Report the current project structure, Python version, available RAM and disk constraints if observable, Git status, Ollama availability, installed local models, and any existing application code. Then propose a minimal dependency list and an implementation plan for Phase 0 and Phase 1 of DocuMind AI. Identify risks for English and Urdu OCR, local LLM inference, and free deployment. Wait for approval before making structural changes.

## 10. First task for Antigravity

> Inspect the existing repository and available browser environment without changing project files. Review the planned DocuMind AI user journey: upload a document, extract structured content, inspect the result, ask questions about the content, and export results. Propose a clean, professional, responsive interface with separate Extract Data and Understand My Data workspaces. Identify required screens, UI states, loading states, empty states, and error states. Do not invent working backend functionality or present mock data as real results. Wait for approval before implementing changes.

---

## 11. Definition of a successful MVP

The first usable release must let a user:

1. Run DocuMind locally without a paid API.
2. Upload supported PDF, image, DOCX, XLSX, CSV, and TXT files.
3. Extract and preview content using the relevant processing engine.
4. Export extracted text and tables.
5. Ask questions about the uploaded content.
6. Receive evidence-based answers with source references where available.
7. Ask numerical questions about tabular data and receive Python-calculated results.
8. View useful charts when the data supports them.
9. See understandable errors when a file or model cannot be processed.

Anything not meeting these conditions must be marked incomplete or deferred.

**Final instruction:** Build a dependable document intelligence product, not a demo that only looks convincing. Accuracy, traceability, privacy, reproducibility, and cost transparency take priority over feature count.
