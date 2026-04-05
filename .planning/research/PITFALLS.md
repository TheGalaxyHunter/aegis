# Domain Pitfalls

**Domain:** AI Safety Evaluation Platform (Multi-provider LLM, Docker Compose deployment)
**Researched:** 2026-04-05
**Focus:** Stack-related pitfalls

## Critical Pitfalls

Mistakes that cause rewrites, broken Docker builds, or evaluation failures.

### Pitfall 1: GITHUB_TOKEN ≠ GITHUB_API_KEY env var name mismatch
**What goes wrong:** LiteLLM's GitHub Models provider reads `GITHUB_API_KEY`, not `GITHUB_TOKEN`. Users with GitHub tokens set as `GITHUB_TOKEN` (the standard GitHub CLI/Actions convention) will get silent failures — LiteLLM won't find the key and won't error clearly.
**Why it happens:** LiteLLM chose a different env var name than GitHub's standard convention.
**Consequences:** GitHub Models integration appears broken. User thinks AEGIS doesn't support it.
**Prevention:** In app startup code, explicitly map: `if os.getenv("GITHUB_TOKEN") and not os.getenv("GITHUB_API_KEY"): os.environ["GITHUB_API_KEY"] = os.environ["GITHUB_TOKEN"]`. Document this clearly in README.
**Detection:** Test with only `GITHUB_TOKEN` set. Verify `github/gpt-4o` calls succeed.

### Pitfall 2: SQLite concurrent write locking in async context
**What goes wrong:** SQLite allows only one writer at a time. With three expert modules running in parallel (via `asyncio.gather`), concurrent writes to the same database cause `sqlite3.OperationalError: database is locked`.
**Why it happens:** aiosqlite uses a single background thread per connection, but if multiple coroutines try to write simultaneously through different connection objects, SQLite's file-level lock blocks.
**Consequences:** Module results fail to save. Evaluation appears incomplete or crashes.
**Prevention:** Use a single `aiosqlite` connection instance (singleton pattern) for the application lifetime. Alternatively, use WAL mode (`PRAGMA journal_mode=WAL`) which allows concurrent readers with one writer — and serialize writes through an asyncio.Lock.
**Detection:** Run all three modules in parallel with `asyncio.gather()` and verify all results persist.

### Pitfall 3: Docker Compose environment variable precedence confusion
**What goes wrong:** `.env` file vars, `environment:` block vars, and `env_file:` directive interact in unexpected ways. API keys may not reach the backend container.
**Why it happens:** Docker Compose has a specific precedence: `environment:` > `env_file:` > shell env. If the `.env` file is at the repo root but `env_file:` points elsewhere, keys are lost.
**Consequences:** Backend starts with no API keys → no LLM calls → useless evaluations. Evaluator thinks the system is broken.
**Prevention:** Single `.env` file at repo root. Use `env_file: .env` in docker-compose.yml for the backend service. Test by running `docker compose config` to verify env var resolution. Add startup health check that logs which providers are available.
**Detection:** `docker compose config | grep API_KEY` should show the keys (redacted in logs).

### Pitfall 4: LiteLLM import time and Docker image size
**What goes wrong:** LiteLLM v1.83.3 pulls in openai, httpx, tiktoken, tokenizers, aiohttp, and their transitive deps. Docker image balloons to 1.5GB+ if not careful. First import takes 2-3 seconds due to tokenizer loading.
**Why it happens:** LiteLLM bundles support for 100+ providers. Tokenizers and tiktoken include compiled extensions and vocabulary files.
**Consequences:** Slow Docker builds, slow container startup, large image to push/pull.
**Prevention:** Multi-stage Docker build (deps stage + runtime stage). Pin all versions in requirements.txt. Accept the import time tradeoff — it's a one-time cost per container start. Consider `litellm` without extras (no `[proxy]`, no `[extra-proxy]`).
**Detection:** Check `docker images` output for size. Time the first LLM call.

### Pitfall 5: fpdf2 Unicode font rendering without font files
**What goes wrong:** fpdf2 defaults to Helvetica/Times/Courier (built-in PDF fonts). These don't support Unicode beyond Latin-1. If module outputs contain Unicode characters (arrows, checkmarks, non-Latin text), the PDF either crashes or renders squares.
**Why it happens:** PDF built-in fonts are limited. TrueType font embedding requires explicit setup.
**Consequences:** Reports render with missing characters or crash during generation.
**Prevention:** Bundle a Unicode-capable TTF font (e.g., DejaVu Sans) in the Docker image and register it with fpdf2: `pdf.add_font('DejaVu', '', '/path/to/DejaVuSans.ttf', uni=True)`. Or sanitize LLM outputs to ASCII-safe characters before PDF rendering.
**Detection:** Generate a test PDF with Unicode content (✅, ❌, →, —). Verify rendering.

## Moderate Pitfalls

### Pitfall 1: SSE connection drops behind reverse proxy
**What goes wrong:** If a reverse proxy (nginx, Cloudflare) sits between the frontend and backend, SSE connections may be buffered or timed out, causing the frontend to miss events or disconnect.
**Prevention:** For Docker Compose (direct connection), this isn't an issue. If adding nginx later, set `proxy_buffering off` and `proxy_read_timeout` to a high value. sse-starlette handles reconnection hints via `retry:` field.

### Pitfall 2: Next.js standalone output missing static files
**What goes wrong:** `output: 'standalone'` in next.config creates a minimal server, but `.next/static` and `public/` directories must be copied manually into the Docker image. Missing them = no CSS, no images, no client-side JS.
**Prevention:** Dockerfile must explicitly `COPY --from=builder /app/.next/static ./.next/static` and `COPY --from=builder /app/public ./public`.

### Pitfall 3: LiteLLM streaming format differences across providers
**What goes wrong:** While LiteLLM normalizes the API, streaming chunk content can be `None` for the first/last chunks (Anthropic behavior) or have different `finish_reason` values. Code that does `chunk.choices[0].delta.content` without null-checking crashes.
**Prevention:** Always guard: `content = chunk.choices[0].delta.content or ""`. Don't assume first chunk has content.

### Pitfall 4: asyncio.gather() exception propagation
**What goes wrong:** Running three expert modules with `asyncio.gather(sentinel(), watchdog(), guardian())` — if one module raises an exception, by default `gather()` cancels the others and raises immediately.
**Prevention:** Use `asyncio.gather(..., return_exceptions=True)` to let all modules complete independently. Handle per-module errors in the council synthesis step.

### Pitfall 5: GitPython hanging on large repos or auth prompts
**What goes wrong:** `Repo.clone_from()` can hang indefinitely if the repo requires authentication (SSH key, token) or is very large.
**Prevention:** Set `depth=1` for shallow clone. Set `GIT_TERMINAL_PROMPT=0` env var to prevent auth prompts. Use `timeout` parameter or wrap in `asyncio.wait_for()`. Limit clone size by checking repo metadata first.

## Minor Pitfalls

### Pitfall 1: Pydantic V2 model_dump() vs dict()
**What goes wrong:** Pydantic V2 deprecates `.dict()` in favor of `.model_dump()`. Code that uses `.dict()` shows deprecation warnings.
**Prevention:** Use `.model_dump()` and `.model_validate()` consistently.

### Pitfall 2: FastAPI lifespan events vs on_event deprecation
**What goes wrong:** `@app.on_event("startup")` is deprecated in FastAPI. New pattern uses lifespan context manager.
**Prevention:** Use `@asynccontextmanager async def lifespan(app): ...` and pass to `FastAPI(lifespan=lifespan)`.

### Pitfall 3: CORS configuration for local development
**What goes wrong:** Frontend at localhost:3000 calling backend at localhost:8000 gets CORS blocked.
**Prevention:** Add CORS middleware in FastAPI: `app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000"], ...)`. In production (Docker Compose), Next.js can proxy API calls.

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| LLM Abstraction Layer | GITHUB_TOKEN env var naming | Map in startup code + document |
| Expert Module Execution | asyncio.gather exception propagation | Use return_exceptions=True |
| SQLite Persistence | Concurrent write locking | WAL mode + singleton connection |
| Council Synthesis | LLM streaming null content chunks | Guard all delta.content access |
| Dashboard SSE | EventSource reconnection on error | Implement error handler + manual retry in frontend |
| PDF Report | Unicode rendering | Bundle DejaVu Sans TTF or sanitize output |
| Docker Compose | Env var precedence | Single .env + startup health check logging |
| GitHub Clone | Hanging on large/private repos | Shallow clone + timeout + GIT_TERMINAL_PROMPT=0 |

## Sources

- LiteLLM GitHub provider source code: `litellm/litellm_core_utils/get_llm_provider_logic.py`
- aiosqlite documentation: https://aiosqlite.omnilib.dev
- sse-starlette README: https://github.com/sysid/sse-starlette
- fpdf2 Unicode documentation: https://py-pdf.github.io/fpdf2/Unicode.html
- FastAPI lifespan events: https://fastapi.tiangolo.com/advanced/events/
- SQLite WAL mode: https://www.sqlite.org/wal.html
