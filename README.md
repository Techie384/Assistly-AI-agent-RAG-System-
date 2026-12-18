# Assistly — Agentic RAG Pipeline Studio

**Assistly** is a Python web application for running a **5-stage Agentic Retrieval-Augmented Generation (RAG) pipeline** behind a **Login Gate** and **dual API Key security** (`X-API-Key` for REST clients + Gemini/OpenAI API keys for live neural synthesis & embeddings).

## Key Features

- **Login Gate → Home Studio Flow**:
  - Starts on `/login` with Sign In and Create Account tabs, PBKDF2-HMAC-SHA256 password verification, signed HTTP-only session cookies, and optional LLM API key entry at login.
  - Redirects authenticated users into `/home` (the Assistly Agentic RAG Workspace).
- **Unique Nocturne Copper & Blueprint Glass UI**:
  - Live 5-node pipeline bar animating through **Planner → Retriever → Critic → Synthesizer → Verifier** with per-stage latency telemetry.
  - Step-by-step **Agent Trace** and **Citations** inspector with relevance scores and groundedness confidence bar.
- **5-Stage Agentic RAG Engine (`app/rag/agentic_pipeline.py`)**:
  1. **Planner Agent**: Decomposes multi-part questions into focused sub-queries.
  2. **Retriever Agent**: Runs hybrid **BM25 + TF-IDF cosine + optional neural embedding** search across uploaded `.txt`, `.md`, `.json`, `.csv`, `.pdf` documents or pasted snippets.
  3. **Critic Agent**: Grades top chunk relevance against `ASSISTLY_RELEVANCE_THRESHOLD` and runs an **adaptive query-rewrite loop** when scores are low.
  4. **Synthesizer Agent**: Generates citation-grounded answers using your **Gemini** or **OpenAI** API key (or falls back cleanly to Assistly's deterministic local reasoner when no external key is set).
  5. **Verifier Agent**: Audits `[1]`, `[2]` citation coverage and computes a groundedness confidence score.
- **Dual API Key Architecture**:
  - **External LLM API Key** (Gemini or OpenAI): Configured via `.env`, at `/login`, or inside the `/home` **API Key Vault** modal.
  - **Assistly Client API Key (`X-API-Key`)**: Every account gets a rotatable `ast_live_...` key for programmatic access to `/api/v1/query` and `/api/v1/documents`.

## Project Files

- `run.py` — Uvicorn launcher
- `requirements.txt` — Python dependencies
- `.env.example` — Environment & API key template
- `app/config.py` — Settings loader
- `app/auth.py` — PBKDF2 auth, signed sessions, and `X-API-Key` validation
- `app/main.py` — FastAPI routes (`/login`, `/register`, `/home`, `/logout`, `/api/v1/*`)
- `app/rag/vector_store.py` — Overlapping chunker & Hybrid BM25/TF-IDF/Dense retriever
- `app/rag/llm_client.py` — Async Gemini & OpenAI REST client + fallback telemetry
- `app/rag/agentic_pipeline.py` — 5-stage Agentic RAG orchestrator
- `app/templates/login.html` & `app/templates/home.html` — Jinja2 templates
- `app/static/css/style.css` — Custom Nocturne Copper & Blueprint Glass styling
- `app/static/js/login.js` & `app/static/js/app.js` — Client interactivity & live pipeline updates
- `tests/test_pipeline.py` — Auth, API key, and RAG pipeline tests

## Quick Start

```powershell
cd C:\Users\HP\.gemini\antigravity\scratch\assistly
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python run.py
```

Then open **http://127.0.0.1:8000** in your browser:
- Demo Login: `admin@assistly.ai` / `assistly2026` (or click **Auto-fill** on the login page)
- Optional: Paste your Gemini (`AIza...`) or OpenAI (`sk-...`) API key on `/login` or in the **API Key Vault** on `/home`.

## Calling the API with `X-API-Key`

```bash
curl -X POST http://127.0.0.1:8000/api/v1/query \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ast_live_assistly_demo_key_2026" \
  -d '{"query": "How does Assistly secure API keys?"}'
```

## Running Tests

```powershell
python -m unittest discover -s tests -v
```
