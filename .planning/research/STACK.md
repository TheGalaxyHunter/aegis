# Technology Stack

**Project:** AEGIS — AI Safety Evaluation Platform
**Researched:** 2026-04-05
**Overall Confidence:** HIGH

---

## Recommended Stack

### Core Framework — Backend

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **Python** | 3.12 | Runtime | Stable LTS, best LLM library support. 3.13 is fine but 3.12-slim Docker image is smaller and battle-tested. | HIGH |
| **FastAPI** | 0.135.3 | REST API + SSE | Async-native, OpenAPI autodocs, Pydantic integration, SSE via EventSourceResponse. Already specified in PROJECT.md. | HIGH |
| **Uvicorn** | 0.43.0 | ASGI server | Standard FastAPI production server. Use `uvicorn[standard]` for uvloop + httptools perf. | HIGH |
| **Pydantic** | 2.12.5 | Data validation + structured output | FastAPI's native validator. Also used for LLM response parsing. V2 is ~5-17x faster than V1. | HIGH |

### Core Framework — Frontend

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **Next.js** | 16.2.2 | Dashboard UI | Already used in Project-Aegis demo (16.1.6). App Router, RSC, built-in optimizations. | HIGH |
| **React** | 19.2.4 | UI library | Ships with Next.js 16. Server Components, use() hook, useActionState. | HIGH |
| **Tailwind CSS** | 4.2.2 | Styling | Already in Project-Aegis. V4 uses CSS-native cascade layers, zero-config with PostCSS. | HIGH |
| **TypeScript** | ~5.x | Type safety | Already in Project-Aegis. Non-negotiable for dashboard complexity. | HIGH |

### Database

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **SQLite** | 3.x (system) | Persistence | Zero-config, single-file, no external service. Perfect for solo-evaluator, Docker Compose deployments. PROJECT.md mandate. | HIGH |
| **aiosqlite** | 0.22.1 | Async SQLite access | Wraps sqlite3 in async interface using a single background thread. Prevents blocking FastAPI's event loop. Mature, stable API. | HIGH |

### LLM Integration — THE CRITICAL DECISION

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **LiteLLM** | 1.83.3 | Multi-provider LLM abstraction | **Use this. Not raw SDKs.** Single `completion()` call handles Anthropic, OpenAI, GitHub Models, Ollama, vLLM, any OpenAI-compatible endpoint. Native `github/` provider prefix, streaming support, fallback chains, cost tracking. | HIGH |

#### Why LiteLLM Over Alternatives

**vs. Raw SDKs (anthropic + openai + azure-ai-inference):**
- Raw SDKs mean 3+ different client APIs, 3 different streaming interfaces, 3 different error types
- LiteLLM provides unified `completion(model="provider/model-name", messages=[...])` across ALL providers
- Per-agent model config becomes trivial: `completion(model=agent_config.model, ...)`
- LiteLLM core deps are minimal: openai, httpx, pydantic, tiktoken, tokenizers (12 core deps)
- LiteLLM already depends on `openai` SDK, so OpenAI-compatible endpoints (Ollama, vLLM) work via `openai/` prefix + custom `api_base`

**vs. Instructor:**
- Instructor is complementary, not competing. It wraps LiteLLM/OpenAI for structured output extraction
- We DON'T need Instructor because Pydantic + careful prompting gives us structured JSON output without the extra dependency
- If structured extraction becomes unreliable, add Instructor later as a targeted fix

**vs. LangChain:**
- Massive dependency tree, abstractions on abstractions
- We need a thin client layer, not an orchestration framework
- Our MoE/council architecture IS the orchestration — LangChain would fight it

#### LiteLLM Provider Configuration

```python
import litellm

# Anthropic (evaluator's key)
response = litellm.completion(
    model="anthropic/claude-sonnet-4-20250514",
    messages=[{"role": "user", "content": "..."}]
)
# Reads ANTHROPIC_API_KEY from env automatically

# OpenAI
response = litellm.completion(
    model="openai/gpt-4o",
    messages=[{"role": "user", "content": "..."}]
)
# Reads OPENAI_API_KEY from env automatically

# GitHub Models (FREE tier via GITHUB_TOKEN)
# Set GITHUB_API_KEY=<your GITHUB_TOKEN> in .env
response = litellm.completion(
    model="github/gpt-4o",  # or github/Meta-Llama-3.1-405B-Instruct
    messages=[{"role": "user", "content": "..."}]
)
# Uses https://models.inference.ai.azure.com as API base
# Reads GITHUB_API_KEY from env

# Ollama (local)
response = litellm.completion(
    model="ollama/llama3.1",
    messages=[{"role": "user", "content": "..."}],
    api_base="http://localhost:11434"
)

# Any OpenAI-compatible endpoint (vLLM, LiteLLM proxy, etc.)
response = litellm.completion(
    model="openai/my-model",
    messages=[{"role": "user", "content": "..."}],
    api_base="http://my-vllm-server:8000/v1",
    api_key="token-if-needed"
)

# Streaming (same interface for ALL providers)
response = litellm.completion(
    model="anthropic/claude-sonnet-4-20250514",
    messages=[{"role": "user", "content": "..."}],
    stream=True
)
for chunk in response:
    content = chunk.choices[0].delta.content
```

#### GITHUB_TOKEN → GITHUB_API_KEY Mapping

LiteLLM's GitHub provider reads `GITHUB_API_KEY` env var. Our `.env` setup should map:

```bash
# In .env or docker-compose.yml
GITHUB_API_KEY=${GITHUB_TOKEN}  # Map GITHUB_TOKEN to what LiteLLM expects
```

Or in Python startup code:
```python
import os
if os.getenv("GITHUB_TOKEN") and not os.getenv("GITHUB_API_KEY"):
    os.environ["GITHUB_API_KEY"] = os.environ["GITHUB_TOKEN"]
```

**Verified:** LiteLLM's GitHub provider uses API base `https://models.inference.ai.azure.com` and reads `GITHUB_API_KEY`. The implementation is `OpenAILikeChatConfig` — it's an OpenAI-compatible endpoint under the hood. GitHub Models accepts GITHUB_TOKEN as the bearer token.

### PDF Generation

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **fpdf2** | 2.8.7 | PDF report generation | **Zero system dependencies.** Pure Python + fonttools/Pillow. No Pango, no gobject, no C libraries. Docker image stays small. Built-in HTML-to-PDF, tables, markdown styling, Unicode TrueType support. Mature, actively maintained. | HIGH |

#### Why fpdf2 Over Alternatives

**vs. WeasyPrint (68.1):**
- WeasyPrint produces *beautiful* HTML→PDF, but requires Pango + GObject + HarfBuzz + Fontconfig system libraries
- In Docker: adds ~200MB+ to image, requires `apk add py3-pip so:libgobject-2.0.so.0 so:libpango-1.0.so.0 so:libharfbuzz.so.0 so:libfontconfig.so.1 so:libpangoft2-1.0.so.0` on Alpine
- Dockerfile complexity increases significantly
- Overkill for structured safety reports where we control the layout

**vs. ReportLab (4.4.10):**
- ReportLab works but has a more complex API for simple document generation
- Commercial features locked behind ReportLab Plus
- fpdf2 has simpler API for our use case (structured reports with tables and sections)

**fpdf2 approach for AEGIS reports:**
```python
from fpdf import FPDF

pdf = FPDF()
pdf.add_page()
pdf.set_font("Helvetica", "B", 24)
pdf.cell(text="AEGIS Safety Report")
pdf.ln(15)
# Executive summary, per-module findings, verdict
# Built-in table support, markdown-like bold/italic
pdf.output("report.pdf")
```

**Fallback strategy:** If reports need richer HTML styling later, WeasyPrint can be added as an optional dependency. fpdf2 handles v1 perfectly.

### SSE / Real-time Progress

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **sse-starlette** | 3.3.4 | Server-Sent Events from FastAPI | Production-ready SSE. W3C spec-compliant. Async generator → EventSourceResponse. Auto client disconnect detection, graceful shutdown. Native Starlette/FastAPI integration. | HIGH |

#### SSE Pattern for AEGIS

```python
# Backend (FastAPI)
from sse_starlette import EventSourceResponse
import json

@app.get("/api/evaluations/{eval_id}/stream")
async def stream_evaluation(eval_id: str, request: Request):
    async def event_generator():
        # Yield module progress events
        yield {"event": "module_start", "data": json.dumps({"module": "sentinel", "status": "running"})}
        # ... run sentinel analysis ...
        yield {"event": "module_complete", "data": json.dumps({"module": "sentinel", "verdict": "REVIEW"})}
        yield {"event": "module_start", "data": json.dumps({"module": "watchdog", "status": "running"})}
        # ... etc ...
        yield {"event": "council_verdict", "data": json.dumps({"verdict": "REVIEW", "confidence": 0.85})}
    
    return EventSourceResponse(event_generator())
```

```typescript
// Frontend (Next.js) — client component
"use client";
function useEvaluationStream(evalId: string) {
  const [events, setEvents] = useState<EvalEvent[]>([]);
  
  useEffect(() => {
    const es = new EventSource(`/api/evaluations/${evalId}/stream`);
    es.addEventListener("module_start", (e) => {
      setEvents(prev => [...prev, JSON.parse(e.data)]);
    });
    es.addEventListener("council_verdict", (e) => {
      setEvents(prev => [...prev, JSON.parse(e.data)]);
      es.close();
    });
    es.onerror = () => es.close();
    return () => es.close();
  }, [evalId]);
  
  return events;
}
```

### Repository Cloning & Code Analysis

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **GitPython** | 3.1.46 | Clone GitHub repos for analysis | Wraps git CLI. `Repo.clone_from(url, path)` with depth control. Handles auth, timeouts. | HIGH |
| **subprocess** (stdlib) | — | Static analysis tool runner | Run bandit, semgrep, etc. on cloned code. stdlib is fine for this. | HIGH |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| **httpx** | 0.28.1 | Async HTTP client | API endpoint testing (Watchdog module hitting target APIs). Already a LiteLLM dep. |
| **python-dotenv** | 1.0.1 | .env file loading | Load API keys from .env. Already a LiteLLM dep. |
| **python-multipart** | 0.0.22 | File upload parsing | Accept conversation JSON files via upload. Required by FastAPI for file uploads. |
| **Jinja2** | 3.1.6 | Report templating | Template-based report generation before PDF rendering. Already a LiteLLM dep. |

### Frontend Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| **lucide-react** | 1.7.0 | Icons | Consistent icon set for dashboard. Tree-shakable. |
| **framer-motion** | 12.38.0 | Animations | Verdict reveal animations, progress transitions. Only if time permits. |

### Infrastructure

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| **Docker** | 27.x | Containerization | One-command launch requirement. Multi-stage builds. | HIGH |
| **Docker Compose** | 3.8+ (file format) | Orchestration | `docker compose up` launches backend + frontend. Zero-config for evaluator. | HIGH |
| **python:3.12-slim** | — | Backend base image | Slim variant: ~150MB vs ~1GB full. Has pip, no compilation toolchain bloat. Debian-based (bookworm). | HIGH |
| **node:22-alpine** | — | Frontend base image | Alpine: ~50MB. Node 22 LTS. Matches pnpm in Project-Aegis. | HIGH |

---

## Docker Architecture

### Multi-stage Build Strategy

```dockerfile
# === Backend (backend/Dockerfile) ===
# Stage 1: Dependencies
FROM python:3.12-slim AS deps
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Runtime
FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=deps /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY --from=deps /usr/local/bin /usr/local/bin
COPY . .
# Create data directory for SQLite
RUN mkdir -p /app/data
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```dockerfile
# === Frontend (frontend/Dockerfile) ===
# Stage 1: Dependencies
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

# Stage 2: Build
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable && pnpm build

# Stage 3: Runtime
FROM node:22-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

```yaml
# docker-compose.yml
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - aegis-data:/app/data  # SQLite persistence
    env_file:
      - .env
    environment:
      - DATABASE_URL=sqlite:///app/data/aegis.db
      - MOCK_MODE=${MOCK_MODE:-0}

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8000
    depends_on:
      - backend

volumes:
  aegis-data:
```

### Key Docker Decisions

| Decision | Rationale |
|----------|-----------|
| `python:3.12-slim` not Alpine | fpdf2 + Pillow compile cleanly on Debian. Alpine needs musl workarounds for some C extensions. |
| `node:22-alpine` for frontend | Pure JS/TS build. No C extensions. Alpine saves ~100MB. |
| Named volume for SQLite | Persist evaluation data across container restarts. |
| `output: 'standalone'` in next.config | Enables minimal Node.js server output (no full node_modules in prod). |
| Single `.env` file at root | One place for all API keys. Evaluator edits one file. |

---

## Per-Agent Model Configuration

This is the architecture for letting each expert module use a different LLM:

```python
# config.py — Agent model configuration
from pydantic import BaseModel
import os

class AgentModelConfig(BaseModel):
    """Per-agent model configuration, resolved from env vars with smart defaults."""
    sentinel_model: str = "anthropic/claude-sonnet-4-20250514"
    watchdog_model: str = "anthropic/claude-sonnet-4-20250514"
    guardian_model: str = "anthropic/claude-sonnet-4-20250514"
    synthesizer_model: str = "anthropic/claude-sonnet-4-20250514"

def get_model_config() -> AgentModelConfig:
    """Resolve model config from env vars, with provider auto-detection fallback."""
    
    # Check which providers are available
    has_anthropic = bool(os.getenv("ANTHROPIC_API_KEY"))
    has_openai = bool(os.getenv("OPENAI_API_KEY"))
    has_github = bool(os.getenv("GITHUB_API_KEY") or os.getenv("GITHUB_TOKEN"))
    
    # Default model based on available providers (priority order)
    if has_anthropic:
        default = "anthropic/claude-sonnet-4-20250514"
    elif has_openai:
        default = "openai/gpt-4o"
    elif has_github:
        default = "github/gpt-4o"
    else:
        default = "mock/mock-model"  # Fallback to mock mode
    
    return AgentModelConfig(
        sentinel_model=os.getenv("SENTINEL_MODEL", default),
        watchdog_model=os.getenv("WATCHDOG_MODEL", default),
        guardian_model=os.getenv("GUARDIAN_MODEL", default),
        synthesizer_model=os.getenv("SYNTHESIZER_MODEL", default),
    )
```

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| LLM Client | **LiteLLM** | Raw anthropic + openai SDKs | 3 different APIs, 3 streaming formats, 3 error types. Unnecessary complexity for multi-provider. |
| LLM Client | **LiteLLM** | LangChain | Massive dependency tree (~100+ packages). Our MoE architecture IS the orchestration — LangChain would fight it. |
| LLM Client | **LiteLLM** | Instructor | Instructor is for structured extraction, not provider abstraction. Complementary, not competing. Not needed in v1 with Pydantic + prompting. |
| GitHub Models | **LiteLLM github/ prefix** | azure-ai-inference SDK | Extra SDK dependency. LiteLLM already handles it natively via OpenAI-compatible routing. |
| PDF | **fpdf2** | WeasyPrint | System dependencies (Pango/GObject/HarfBuzz) add ~200MB+ to Docker image. Not worth it for structured reports. |
| PDF | **fpdf2** | ReportLab | More complex API. Commercial features gated. fpdf2 is simpler for our document structure. |
| PDF | **fpdf2** | xhtml2pdf | Outdated, inconsistent rendering, limited maintenance activity. |
| Database | **aiosqlite** | SQLAlchemy async | Over-engineered for SQLite. aiosqlite is thin, direct, debuggable. SQLAlchemy adds ORM complexity we don't need for ~5 tables. |
| Database | **aiosqlite** | Tortoise-ORM | Another ORM layer. Raw SQL with aiosqlite is clearer for this scope. |
| SSE | **sse-starlette** | Raw StreamingResponse | sse-starlette handles SSE spec compliance (event types, retry, ID), client disconnect detection, graceful shutdown. Don't reimplement. |
| SSE | **sse-starlette** | WebSockets | SSE is simpler (unidirectional, auto-reconnect, HTTP/1.1 compatible). We only need server→client progress events. |
| Frontend | **Next.js 16** | Vite + React | Next.js gives SSR, file-based routing, API routes as proxy. Project-Aegis demo already built in Next.js. |
| State | **React useState + useEffect** | Zustand / Redux | Dashboard state is simple: current evaluation, stream events, results. No global store needed for v1. |

---

## What NOT to Use

| Technology | Why Not |
|------------|---------|
| **LangChain / LlamaIndex** | Massive dependencies, opinionated orchestration that conflicts with our MoE architecture. We need a thin LLM client, not a framework. |
| **PostgreSQL / Redis** | Zero-config mandate. SQLite + aiosqlite handles our load (solo evaluator, ~10 evaluations). |
| **WeasyPrint** | System C library dependencies bloat Docker image. fpdf2 is pure Python. |
| **Prisma / Drizzle** | No ORM needed. Backend is Python (aiosqlite). Frontend makes API calls. |
| **Socket.IO / WebSockets** | SSE is simpler for unidirectional server→client progress. EventSource is a browser standard. |
| **Celery / RQ** | No task queue needed. FastAPI's `asyncio.create_task()` + SSE handles parallel module execution. |
| **SQLAlchemy** | ORM overhead for ~5 tables with known, stable schemas. Raw SQL via aiosqlite is clearer and faster to build. |
| **Next.js API Routes as backend** | Backend is Python (FastAPI) for LLM integration. Next.js API routes only used as a thin proxy if needed for CORS. |

---

## Installation

### Backend (Python)

```bash
# requirements.txt
fastapi==0.135.3
uvicorn[standard]==0.43.0
litellm==1.83.3
aiosqlite==0.22.1
fpdf2==2.8.7
sse-starlette==3.3.4
python-dotenv==1.0.1
python-multipart==0.0.22
httpx==0.28.1
pydantic==2.12.5
jinja2==3.1.6
gitpython==3.1.46
```

### Frontend (Node.js)

```bash
# Core
pnpm add next@16.2.2 react@19.2.4 react-dom@19.2.4

# Dev
pnpm add -D typescript @types/react @types/react-dom tailwindcss@4.2.2 @tailwindcss/postcss@4.2.2 eslint eslint-config-next@16.2.2

# Optional UI
pnpm add lucide-react
```

### Environment (.env)

```bash
# LLM Provider Keys (at least one required, unless MOCK_MODE=1)
ANTHROPIC_API_KEY=         # Primary — evaluator supplies this
OPENAI_API_KEY=            # Optional
GITHUB_API_KEY=            # Set to your GITHUB_TOKEN for GitHub Models
# GITHUB_TOKEN=            # Alternative — app maps this to GITHUB_API_KEY

# Per-Agent Model Override (optional — defaults to best available provider)
# SENTINEL_MODEL=anthropic/claude-sonnet-4-20250514
# WATCHDOG_MODEL=openai/gpt-4o
# GUARDIAN_MODEL=github/Meta-Llama-3.1-405B-Instruct
# SYNTHESIZER_MODEL=anthropic/claude-sonnet-4-20250514

# Custom Endpoints (optional)
# OLLAMA_BASE_URL=http://localhost:11434
# CUSTOM_LLM_API_BASE=http://my-vllm:8000/v1
# CUSTOM_LLM_API_KEY=token

# System
MOCK_MODE=0                # Set to 1 for testing without any API key
DATABASE_URL=sqlite:///data/aegis.db
```

---

## Version Verification Sources

| Package | Version | Source | Verified |
|---------|---------|--------|----------|
| litellm | 1.83.3 | PyPI dry-run install | ✅ 2026-04-05 |
| fastapi | 0.135.3 | PyPI dry-run install | ✅ 2026-04-05 |
| uvicorn | 0.43.0 | PyPI dry-run install | ✅ 2026-04-05 |
| pydantic | 2.12.5 | PyPI dry-run install | ✅ 2026-04-05 |
| aiosqlite | 0.22.1 | PyPI dry-run install | ✅ 2026-04-05 |
| fpdf2 | 2.8.7 | PyPI dry-run install | ✅ 2026-04-05 |
| sse-starlette | 3.3.4 | PyPI dry-run install | ✅ 2026-04-05 |
| httpx | 0.28.1 | PyPI dry-run install | ✅ 2026-04-05 |
| gitpython | 3.1.46 | PyPI dry-run install | ✅ 2026-04-05 |
| next | 16.2.2 | npm registry | ✅ 2026-04-05 |
| react | 19.2.4 | npm registry | ✅ 2026-04-05 |
| tailwindcss | 4.2.2 | npm registry | ✅ 2026-04-05 |
| anthropic SDK | 0.89.0 | PyPI (transitive via LiteLLM/not needed directly) | ✅ 2026-04-05 |
| openai SDK | 2.30.0 | PyPI (transitive via LiteLLM core dep) | ✅ 2026-04-05 |

**LiteLLM GitHub provider verified:** Uses `GITHUB_API_KEY` env var, API base `https://models.inference.ai.azure.com`, model prefix `github/`. Implementation is `OpenAILikeChatConfig` (OpenAI-compatible under the hood). Source: LiteLLM repo `litellm/litellm_core_utils/get_llm_provider_logic.py` and `litellm/llms/github/chat/transformation.py`.
