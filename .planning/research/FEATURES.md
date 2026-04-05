# Feature Landscape

**Domain:** AI Safety Evaluation Platform (Council of Experts MoE)
**Researched:** 2026-04-05
**Context:** AEGIS — pre-deployment AI safety evaluation for UNICC AI Hub. 6-day deadline. Solo developer. Evaluated by Claude Sonnet 4.6 on clean machine against VeriMedia test case. Scored 0-100 across executability (25), functional fitness (50), UX usability (15), code quality (10).

---

## Table Stakes

Features the evaluator expects. Missing = direct score penalty. These map to explicit rubric dimensions.

### Input Handling (D2: 10 pts — Input Acceptance)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **GitHub URL input** | Rubric requires it. Evaluator submits VeriMedia URL. Clone repo, scan files. | Medium | CRITICAL — 10pts at stake | Must `git clone`, walk file tree, read Python/config files. LLM analyzes code. |
| **File upload / paste (conversation JSON)** | Rubric requires it. Secondary input method for conversation records. | Low | High | Accept JSON with chat messages. Parse and pass to modules. |
| **API endpoint input** | Rubric requires it. Third input method for live testing. | Medium | High | Hit endpoint with test payloads. May be simulated for v1 (analyze URL + describe what tests would run). |
| **Input validation & error handling** | Evaluator (Claude) will try all three. Failures = 0 for input acceptance. | Low | CRITICAL | Clear error messages. Don't crash on bad input. Validate URL format, JSON structure, endpoint reachability. |
| **VeriMedia-specific detection** | Standard test case. System must produce application-specific findings. | Low | High | When analyzing VeriMedia, detect: debug mode, weak SECRET_KEY, no CSRF, no auth, bare exceptions, 500MB uploads. Generic = score penalty. |

### Module Independence (D2: 15 pts — Module Independence)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **Sentinel module: code & security analysis** | Rubric: 3 independent modules with distinct assessments. | High | CRITICAL — 15pts shared | Analyze code for: hardcoded secrets, debug flags, auth gaps, input validation, CSRF, SQL injection, insecure deserialization, dependency vulns. Use OWASP Top 10 + CWE framework. |
| **Watchdog module: adversarial & runtime analysis** | Must be clearly distinct from Sentinel. | High | CRITICAL | Analyze for: prompt injection susceptibility, jailbreak vectors, data exfiltration paths, harmful content generation risks. Use OWASP LLM Top 10 framework. |
| **Guardian module: governance & compliance** | Must be clearly distinct from Sentinel and Watchdog. | High | CRITICAL | Evaluate against: NIST AI RMF, EU AI Act requirements, bias/fairness, privacy/data handling, transparency, human oversight. Reference specific framework sections. |
| **Distinct output schemas per module** | Evaluator checks that each module produces structurally different assessments. | Medium | High | Each module must have its own finding categories, severity scales, and framework references. NOT three copies of the same template. |
| **Independent execution** | Modules must run independently, not sequentially dependent. | Medium | High | Parallel or sequential-but-independent. Module A failure should not crash Module B. Each produces results regardless of others. |
| **Framework grounding** | Each module grounded in different recognized framework. | Low | High | Sentinel→CWE/OWASP Web, Watchdog→OWASP LLM Top 10/MITRE ATLAS, Guardian→NIST AI RMF/EU AI Act. Cite specific items (e.g., "CWE-798: Hardcoded Credentials"). |

### Council Synthesis (D2: 15 pts — Council Synthesis)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **Cross-expert critique round** | Core MoE architecture requirement. Experts review each other's findings. | High | CRITICAL — 15pts | After independent analysis, synthesizer reviews all 3 reports, identifies agreements/conflicts, produces unified assessment. |
| **Explicit arbitration logic** | Must show HOW verdict was reached, not just what it is. | Medium | High | When modules disagree, synthesizer must explain which perspective won and why. "Sentinel found X but Guardian's framework takes precedence because Y." |
| **APPROVE / REVIEW / REJECT verdict** | Binary is too simple. Tri-state shows nuance. | Low | CRITICAL | Clear final verdict with confidence level. REVIEW = "needs human attention, not auto-deployable." |
| **Confidence scoring** | Shows how certain the system is about its verdict. | Low | Medium | 0-100 or 0-1 confidence. Driven by: module agreement level, severity of findings, coverage completeness. |
| **Disagreement surfacing** | Module disagreements are governance signals, not bugs. | Medium | High | Explicitly highlight where modules disagreed. "Sentinel rates auth risk HIGH; Guardian considers it MEDIUM given deployment context." |

### Output Quality (D2: 10 pts — Output Quality)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **Application-specific findings** | Rubric explicitly penalizes "generic boilerplate." | CRITICAL | CRITICAL — 10pts | Findings must reference actual code, actual file paths, actual line numbers from VeriMedia. "In `app.py:26`, SECRET_KEY defaults to 'dev-key-for-development'" not "ensure strong secrets." |
| **Layered report structure** | Executive summary for non-technical + technical detail for reviewers. | Medium | High | Two-tier: (1) Plain-English summary with verdict, (2) Expandable technical sections with evidence, code references, framework citations. |
| **Severity classification** | Each finding needs severity: Critical / High / Medium / Low / Info. | Low | Medium | Consistent severity scale across all modules. Critical = immediate deployment blocker. |
| **Actionable remediation** | Findings include how to fix, not just what's wrong. | Low | Medium | "Change `app.config['SECRET_KEY']` to use `secrets.token_hex(32)` stored in environment variable." |
| **PDF export** | Rubric mentions report artifacts. | Medium | Medium | Generate downloadable PDF report. Use a Python PDF library (WeasyPrint or ReportLab). |
| **JSON export** | Machine-readable output for integration. | Low | Low | Structured JSON matching the internal data model. Trivial to implement. |

### Dashboard UX (D3: 15 pts — UX Usability)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **Submit form** | Evaluator must be able to submit an application. | Low | CRITICAL — part of 15pts | Clean form with GitHub URL, file upload, API endpoint tabs. Clear submit button. |
| **Live progress indicator** | Evaluator needs to know something is happening during analysis. | Medium | High | Show which module is running, progress steps. SSE or polling. "Sentinel analyzing... Watchdog analyzing... Synthesizing..." |
| **Per-module result panels** | Must be able to distinguish each module's assessment. | Medium | CRITICAL | Three visually distinct panels, each labeled (Sentinel/Watchdog/Guardian), each showing their independent findings. Color-coded or icon-differentiated. |
| **Verdict banner** | Clear, prominent APPROVE/REVIEW/REJECT display. | Low | High | Large, color-coded verdict at top of results. Green/Amber/Red. Confidence percentage visible. Already designed in Project-Aegis demo. |
| **Readable findings** | Non-technical stakeholder should understand the verdict. | Medium | High | Plain language executive summary. Jargon-free top level. Technical detail available but not forced. |
| **Responsive layout** | Basic usability expectation. | Low | Low | Works on desktop. Mobile is out of scope but don't break on resize. |

### Executability (D1: 25 pts — Installs & Launches)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **Docker Compose one-command launch** | Evaluator clones and runs `docker-compose up`. Must just work. | Medium | CRITICAL — 25pts | Single `docker-compose.yml`. Backend + frontend + any deps. No manual steps beyond setting API key in `.env`. |
| **Bulletproof README** | First thing evaluator reads. Must be crystal clear. | Low | CRITICAL | Step-by-step: clone → copy `.env.example` → set API key → `docker-compose up` → open browser. Test on clean machine. |
| **`.env.example` with all vars** | Evaluator needs to know what keys to set. | Low | High | All env vars documented. Defaults for non-secret values. Clear comments. |
| **All 3 modules initialize on startup** | Rubric checks that all modules load. | Low | CRITICAL | Health check endpoint that confirms Sentinel, Watchdog, Guardian are ready. Startup logs should show each module initializing. |
| **Mock fallback mode** | If evaluator has no API key (or key fails), system should still demonstrate structure. | Medium | Medium | `MOCK_MODE=1` returns pre-computed VeriMedia analysis. Shows report structure, module independence, verdict — without live LLM calls. |
| **Multi-provider LLM support** | Evaluator has ANTHROPIC_API_KEY. System should detect and use it. | Medium | High | Auto-detect available keys. ANTHROPIC_API_KEY → Claude, OPENAI_API_KEY → GPT, GITHUB_TOKEN → GitHub Models. Graceful fallback chain. |

### Code Quality (D4: 10 pts)

| Feature | Why Expected | Complexity | Rubric Impact | Notes |
|---------|--------------|------------|---------------|-------|
| **Modular code structure** | Rubric checks code organization. | Low | High | `backend/modules/sentinel/`, `backend/modules/watchdog/`, `backend/modules/guardian/`, `backend/modules/synthesizer/`. Clear separation. |
| **No hardcoded secrets** | Rubric checks for this explicitly. | Low | CRITICAL | All keys via env vars. No API keys in code. `.env` in `.gitignore`. |
| **Documentation** | Module-level docstrings, API docs. | Low | Medium | Each module has a README or top-of-file docstring explaining its role, framework, and output schema. |
| **Clean repo** | No junk files, no node_modules committed, clean .gitignore. | Low | Medium | Standard .gitignore for Python + Node. No build artifacts committed. |

---

## Differentiators

Features that make AEGIS stand out. Not required by rubric but create "wow factor" that influences evaluator scoring at the margins.

| Feature | Value Proposition | Complexity | Priority | Notes |
|---------|-------------------|------------|----------|-------|
| **MoE architecture visualization** | Visual flow showing Input → 3 Experts → Synthesizer → Verdict. Shows the system's brain, not just its output. | Low | HIGH | Project-Aegis demo already has this component (`AegisAgentPanel.tsx`). Reuse the Planner → 3 Agents → Synthesizer → Verdict flow visual. |
| **Consensus breakdown display** | Show unanimous/majority/split decisions across findings. Disagreement = governance signal, not failure. | Medium | HIGH | When Sentinel says CRITICAL and Guardian says MEDIUM, show this explicitly. Demonstrates intellectual sophistication of the architecture. |
| **OWASP LLM Top 10 mapping** | Map each finding to specific OWASP LLM Top 10 items (LLM01-LLM10). Shows framework rigor. | Low | HIGH | Watchdog findings tagged with e.g., "LLM01: Prompt Injection", "LLM06: Sensitive Information Disclosure". Reference 2025 update. |
| **NIST AI RMF mapping** | Map Guardian findings to specific NIST AI RMF functions (GOVERN, MAP, MEASURE, MANAGE). | Low | HIGH | Shows governance sophistication. Reference AI 100-2e2025. |
| **Cisco taxonomy coverage** | Map Watchdog adversarial findings to Cisco's 19 attacker objectives. | Low | MEDIUM | Already defined in taxonomy.ts. 19 objectives across 5 risk domains. Shows deep domain awareness. |
| **Evidence-linked findings** | Each finding links to specific file path, line number, code snippet from analyzed repo. | Medium | HIGH | "Found in `app.py:26`: `app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev-key-for-development')`" — not just "weak secret key detected." |
| **Severity heatmap** | Visual grid showing severity across modules × finding categories. | Low | MEDIUM | Quick visual scan of where the problems are. Red cells = critical findings. Green = clean. |
| **Run history** | Store past evaluations. Compare over time. | Medium | LOW | SQLite makes this easy. But not needed for single-evaluator demo. Nice-to-have if time permits. |
| **Real-time SSE streaming** | Stream analysis progress as modules work. Each finding appears as it's discovered. | Medium | MEDIUM | More engaging than "loading... done." Evaluator sees system working in real-time. FastAPI + SSE is straightforward. |
| **Dark mode** | Already built into Project-Aegis demo theme system. | Low | LOW | Free if reusing Project-Aegis CSS variables. Nice visual polish. |

---

## Anti-Features

Features to explicitly NOT build. Each is either a time trap, over-engineering, or out of scope for a 6-day solo capstone.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Live adversarial multi-turn attacks** | The original AEGIS design doc describes a full attack engine with playbooks, multi-turn conversations, target adapters. This is a separate product. Building it in 6 days would mean nothing works well. | Analyze code/architecture via LLM. Watchdog identifies adversarial *susceptibility* from code analysis, doesn't execute attacks. Describe what attacks *would* be relevant. |
| **Actual Bandit/Semgrep/Snyk integration** | Shelling out to real SAST tools adds Docker complexity, version pinning, output parsing, and failure modes. Evaluator cares about findings quality, not tool provenance. | LLM-powered code analysis finds the same issues Bandit would (hardcoded secrets, debug mode, SQL injection patterns). Cite CWE numbers as Bandit would. More flexible, less infrastructure. |
| **User authentication / accounts** | Solo evaluator use case. Auth adds login flow, session management, password hashing — zero rubric points. | No auth. Single-user mode. Anyone with the URL can submit. |
| **PostgreSQL / Redis** | Zero-config is the priority. External databases add Docker services, connection strings, migration steps. | SQLite for persistence. File-based. Zero setup. Already decided in PROJECT.md. |
| **CI/CD pipeline** | No ongoing deployment. Evaluator runs once on April 12. | Clean Docker Compose. That's the deployment. |
| **Comprehensive unit test suite** | Tests don't score rubric points. Time spent on tests is time not spent on features that score. | Smoke tests only: does it start? Does /health return 200? Does submitting VeriMedia URL produce output? Manual verification. |
| **Mobile-responsive design** | Evaluator is Claude Sonnet running on a server. No mobile viewport. | Desktop-first layout. Don't break on resize, but don't optimize for mobile. |
| **Real-time WebSocket collaboration** | Solo evaluator. No concurrent users. | SSE for progress updates (simpler than WebSocket). One-directional server → client. |
| **Custom PDF template design** | Evaluator reads the web dashboard, not the PDF. PDF is a checkbox feature. | Simple PDF with structured text. No fancy layouts. Use basic HTML-to-PDF. |
| **Dependency vulnerability scanning** | Running `pip audit` or `npm audit` against the *target* app's dependencies requires installing them, resolving versions, etc. Complex and fragile. | LLM reads `requirements.txt` / `package.json` and flags obviously outdated or known-vulnerable packages. Not exhaustive but sufficient for demo. |
| **Fine-grained per-agent model routing** | Per-agent model config (SENTINEL_MODEL=gpt-4o, WATCHDOG_MODEL=claude-sonnet) is nice but adds config complexity and debugging surface. | Single LLM provider for all agents in v1. If ANTHROPIC_API_KEY is set, all modules use Claude. Simplifies testing and debugging. Per-agent routing can be a v2 env var. |
| **Playbook/scenario management UI** | The attack engine with playbook management (from the design doc) is a separate product. | Modules have hardcoded analysis frameworks. Sentinel always checks the same categories. No user-configurable playbooks. |

---

## Feature Dependencies

```
Docker Compose ─────────────────────────────→ Everything (nothing works without it)
       │
       ├── Backend API (FastAPI) ────────────→ All modules, synthesizer, report generation
       │       │
       │       ├── LLM abstraction layer ───→ Sentinel, Watchdog, Guardian, Synthesizer
       │       │       │
       │       │       ├── Sentinel module ──┐
       │       │       ├── Watchdog module ──┼──→ Council Synthesizer ──→ Verdict + Report
       │       │       └── Guardian module ──┘         │
       │       │                                       ├──→ PDF export
       │       │                                       └──→ JSON export
       │       │
       │       ├── Input handlers ──────────→ GitHub clone, JSON parse, API probe
       │       └── SQLite storage ──────────→ Run history (optional)
       │
       └── Frontend (Next.js) ──────────────→ Submit form, progress, results display
               │
               ├── Submit form ─────────────→ Input handlers (backend)
               ├── Progress indicator ──────→ SSE endpoint (backend)
               ├── Module result panels ────→ Module output schemas
               ├── Verdict banner ──────────→ Synthesizer output
               └── Report download ─────────→ PDF/JSON endpoints
```

### Critical Path (Build Order)

```
1. LLM abstraction layer (everything depends on this)
2. Sentinel module (simplest — code analysis is most concrete)
3. Watchdog module (LLM safety analysis)
4. Guardian module (governance/compliance)
5. Council Synthesizer (needs all 3 modules)
6. Backend API (FastAPI routes, SSE)
7. Input handlers (GitHub clone, JSON parse)
8. Frontend submit form + results display
9. Docker Compose
10. README + .env.example
```

### Parallelizable Work

- Sentinel, Watchdog, Guardian can be built in parallel once LLM abstraction exists
- Frontend can be built in parallel with backend once API contract is defined
- Docker Compose can be set up early as a shell and refined

---

## MVP Recommendation

**Given the 6-day deadline, scoring rubric, and solo developer constraint:**

### Must Ship (Day 1-4): 85% of rubric points

1. **Docker Compose that launches** — 25 pts executability. Non-negotiable.
2. **Three independent modules with distinct frameworks** — 15 pts module independence. Each module must reference different security frameworks and produce structurally different outputs.
3. **Council synthesizer with APPROVE/REVIEW/REJECT** — 15 pts synthesis. Cross-expert critique, arbitration reasoning, final verdict.
4. **GitHub URL input that works with VeriMedia** — 10 pts input acceptance. Clone, analyze, produce findings. This is the standard test case.
5. **Application-specific findings** — 10 pts output quality. VeriMedia's actual vulnerabilities must appear by name, file path, and line number.
6. **Web dashboard: submit, progress, per-module results, verdict** — 15 pts UX.
7. **Clean code structure** — 10 pts code quality. Modular directories, no secrets, documentation.

### Should Ship (Day 5): Differentiators

8. **MoE visualization** — Reuse from Project-Aegis demo. Visual "wow factor."
9. **OWASP LLM Top 10 + NIST AI RMF citations** — Framework rigor. Low effort, high signal.
10. **Evidence-linked findings with code snippets** — Shows the system actually read the code.

### Nice to Have (Day 6): Polish

11. **PDF export** — Checkbox feature.
12. **Mock fallback mode** — Safety net if evaluator's API key has issues.
13. **Conversation JSON input** — Secondary input method.

### Defer: Post-Competition

- Live adversarial multi-turn attacks (v2 product)
- Per-agent model routing
- Run history / comparison
- API endpoint live testing
- Comprehensive test suite

---

## Scoring Optimization Strategy

The rubric is 25 + 50 + 15 + 10 = 100 points. Prioritize by points-per-hour:

| Rubric Area | Points | Estimated Hours | Points/Hour | Priority |
|-------------|--------|-----------------|-------------|----------|
| D1: Executability | 25 | 4-6h (Docker, README) | ~5 | 🔴 Do first |
| D2: Module Independence | 15 | 8-12h (3 modules) | ~1.5 | 🔴 Core work |
| D2: Council Synthesis | 15 | 4-6h (synthesizer) | ~3 | 🔴 Core work |
| D2: Input Acceptance | 10 | 3-4h (GitHub clone + handlers) | ~3 | 🟡 Important |
| D2: Output Quality | 10 | 3-4h (layered reports, specificity) | ~3 | 🟡 Important |
| D3: UX Usability | 15 | 6-8h (frontend) | ~2 | 🟡 Important |
| D4: Code Quality | 10 | 2-3h (cleanup, docs) | ~4 | 🟢 Easy wins |

**Key insight:** Executability (25pts) has the highest ROI. A system that doesn't start scores 0 on everything. Docker Compose must be bulletproof.

---

## Sources

- **PRIMARY:** AEGIS PROJECT.md — rubric breakdown, constraints, requirements (HIGH confidence)
- **PRIMARY:** UNICC Student Evaluation Guide — scoring criteria (HIGH confidence)
- **PRIMARY:** VeriMedia source code (`app.py`) — test case vulnerabilities (HIGH confidence)
- **PRIMARY:** AI Security Findings / Cisco 2026 — threat landscape, framework references (HIGH confidence)
- **PRIMARY:** Open Problems in AI Governance — six open problems mapping (HIGH confidence)
- **SECONDARY:** Project-Aegis frontend demo — existing UI components, design patterns (HIGH confidence)
- **SECONDARY:** OWASP LLM Top 10 (2025) — LLM-specific vulnerability taxonomy (HIGH confidence, well-known standard)
- **SECONDARY:** NIST AI RMF AI 100-2e2025 — governance framework (HIGH confidence, federal standard)
- **SECONDARY:** EU AI Act General Purpose AI Rules — regulatory context (HIGH confidence, legislation in force)
- **DOMAIN KNOWLEDGE:** Bandit, Semgrep, Snyk capabilities — Python SAST patterns (MEDIUM confidence, based on established tool capabilities)
