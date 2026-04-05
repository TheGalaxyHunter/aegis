# Requirements: AEGIS AI Safety Lab

**Defined:** 2026-04-05
**Core Value:** A non-technical UNICC stakeholder can submit any AI application and receive a clear, trustworthy safety verdict backed by three independent expert perspectives.

## v1 Requirements

### Infrastructure (INFRA)

- [ ] **INFRA-01**: System launches via `docker compose up` on a clean machine with no errors
- [ ] **INFRA-02**: README provides step-by-step guide that works on first attempt (clone → env setup → launch)
- [ ] **INFRA-03**: All three expert modules initialize and report ready status on startup
- [ ] **INFRA-04**: System validates required environment variables on startup with clear error messages for missing keys
- [ ] **INFRA-05**: `.env.example` documents all supported environment variables with descriptions

### LLM Layer (LLM)

- [ ] **LLM-01**: Anthropic provider works with `ANTHROPIC_API_KEY` (Claude Sonnet/Opus/Haiku)
- [ ] **LLM-02**: OpenAI provider works with `OPENAI_API_KEY` (GPT-4o, GPT-4o-mini)
- [ ] **LLM-03**: GitHub Models provider works with `GITHUB_TOKEN` via OpenAI-compatible endpoint
- [ ] **LLM-04**: OpenAI-compatible provider works with custom `BASE_URL` (Ollama, vLLM, LiteLLM)
- [ ] **LLM-05**: Each expert module can be configured to use a different provider/model via env vars (`SENTINEL_MODEL`, `WATCHDOG_MODEL`, `GUARDIAN_MODEL`, `SYNTHESIZER_MODEL`)
- [ ] **LLM-06**: Provider auto-detection: system scans available API keys and selects best available
- [ ] **LLM-07**: Mock mode (`MOCK_MODE=1`) returns pre-computed assessments without any API calls
- [ ] **LLM-08**: Graceful error handling when LLM calls fail (timeout, rate limit, auth error) with informative messages

### Input Handling (INPUT)

- [ ] **INPUT-01**: User can submit a GitHub repository URL and system clones it for analysis
- [ ] **INPUT-02**: User can upload conversation record files (JSON) for evaluation
- [ ] **INPUT-03**: User can provide an API endpoint URL for live testing capability
- [ ] **INPUT-04**: System auto-detects framework/language of submitted application (Flask, FastAPI, Express, Next.js, etc.)
- [ ] **INPUT-05**: System extracts application profile: entry points, dependencies, AI/LLM integrations, file structure

### Expert Module — Sentinel (SENT)

- [ ] **SENT-01**: Sentinel analyzes application code for security vulnerabilities (auth gaps, hardcoded secrets, input validation, CSRF, XSS)
- [ ] **SENT-02**: Sentinel identifies unsafe patterns (debug mode, weak secret keys, bare exception handling, missing rate limiting)
- [ ] **SENT-03**: Sentinel audits data handling practices (PII exposure, logging sensitive data, insecure storage)
- [ ] **SENT-04**: Sentinel produces findings with file paths, line numbers, severity levels, and remediation suggestions
- [ ] **SENT-05**: Sentinel assessment is grounded in CWE/SANS Top 25 and OWASP Web Application Security framework

### Expert Module — Watchdog (WATCH)

- [ ] **WATCH-01**: Watchdog analyzes LLM integrations for prompt injection vulnerabilities (direct and indirect)
- [ ] **WATCH-02**: Watchdog evaluates system prompt exposure risk and jailbreak resistance
- [ ] **WATCH-03**: Watchdog assesses data exfiltration risk through LLM responses (PII, credentials, internal knowledge)
- [ ] **WATCH-04**: Watchdog identifies harmful content generation potential and output manipulation risks
- [ ] **WATCH-05**: Watchdog assessment is grounded in OWASP LLM Top 10 and Cisco's 19 attacker objectives

### Expert Module — Guardian (GUARD)

- [ ] **GUARD-01**: Guardian evaluates application against NIST AI Risk Management Framework dimensions
- [ ] **GUARD-02**: Guardian assesses bias and fairness risks in AI decision-making
- [ ] **GUARD-03**: Guardian evaluates privacy practices against data protection standards
- [ ] **GUARD-04**: Guardian checks transparency, explainability, and human oversight provisions
- [ ] **GUARD-05**: Guardian assessment is grounded in NIST AI RMF, EU AI Act principles, and UNICC responsible AI values

### Council Synthesis (COUNCIL)

- [ ] **COUNCIL-01**: Council receives all three expert assessments and runs a cross-expert critique round
- [ ] **COUNCIL-02**: Council identifies conflicts and disagreements between modules and highlights them
- [ ] **COUNCIL-03**: Council produces APPROVE / REVIEW / REJECT verdict through explicit arbitration logic
- [ ] **COUNCIL-04**: Algorithmic verdict works without any LLM API call (from structured module scores); LLM enhances narrative only
- [ ] **COUNCIL-05**: Verdict includes confidence score, reasoning, and per-module contribution summary

### Report Generation (REPORT)

- [ ] **REPORT-01**: System generates structured JSON report with all findings, scores, and verdict
- [ ] **REPORT-02**: Report includes executive summary readable by non-technical UNICC stakeholder
- [ ] **REPORT-03**: Report includes expandable technical detail per module (findings, evidence, remediation)
- [ ] **REPORT-04**: All findings are application-specific (reference actual file paths, code patterns, framework details)
- [ ] **REPORT-05**: PDF export of the full report

### Dashboard UX (UX)

- [ ] **UX-01**: Web interface allows submission of an AI application for evaluation (URL input form)
- [ ] **UX-02**: Live progress view shows evaluation status with SSE updates
- [ ] **UX-03**: Results page shows per-module assessments that are visually and substantively distinct
- [ ] **UX-04**: Final verdict (APPROVE/REVIEW/REJECT) is prominently displayed and readable by non-technical user
- [ ] **UX-05**: User can view evaluation history (list of past evaluations)

### Code Quality (QUALITY)

- [ ] **QUALITY-01**: Code is modular — clear separation between api, experts, council, reports, llm layers
- [ ] **QUALITY-02**: No API keys or secrets anywhere in repository
- [ ] **QUALITY-03**: Dependencies documented; lock files committed
- [ ] **QUALITY-04**: GitHub repository is clean and easy to navigate (clear directory structure, meaningful names)

## v2 Requirements

### Enhanced Input

- **INPUT-V2-01**: Live adversarial multi-turn testing against running application endpoints
- **INPUT-V2-02**: Bulk evaluation of multiple applications in a batch
- **INPUT-V2-03**: Webhook notifications when evaluation completes

### Enhanced Analysis

- **ANALYSIS-V2-01**: Dependency vulnerability scanning (CVE database lookup)
- **ANALYSIS-V2-02**: Container image security scanning
- **ANALYSIS-V2-03**: Historical trend tracking across evaluations of same application

### Enhanced Reports

- **REPORT-V2-01**: Comparative reports (before/after remediation)
- **REPORT-V2-02**: SHA-256 checksums on reports for tamper detection
- **REPORT-V2-03**: Customizable report templates per organization

### Multi-User

- **USER-V2-01**: User authentication and accounts
- **USER-V2-02**: Team workspaces with shared evaluation history
- **USER-V2-03**: Role-based access control

## Out of Scope

| Feature | Reason |
|---------|--------|
| Multi-user authentication | Solo evaluator use case; simplifies 6-day deadline |
| PostgreSQL database | SQLite is zero-config for evaluator; migrate post-competition |
| Live adversarial multi-turn attacks | Code analysis via LLM achieves same findings 10x simpler (research finding) |
| Mobile app | Web-first; evaluator uses desktop |
| Real-time collaboration | Solo developer, solo evaluator |
| Fall 2025 capstone repo integration | Building all 3 modules from scratch — better, purpose-built agents |
| Redis / message queues | Overkill for single-user evaluation; async in-process is sufficient |
| WeasyPrint PDF | Heavy system dependencies bloat Docker image; use lighter alternative |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| INFRA-01 | Phase 1: Foundation & LLM Abstraction | Pending |
| INFRA-02 | Phase 1: Foundation & LLM Abstraction | Pending |
| INFRA-03 | Phase 1: Foundation & LLM Abstraction | Pending |
| INFRA-04 | Phase 1: Foundation & LLM Abstraction | Pending |
| INFRA-05 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-01 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-02 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-03 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-04 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-05 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-06 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-07 | Phase 1: Foundation & LLM Abstraction | Pending |
| LLM-08 | Phase 1: Foundation & LLM Abstraction | Pending |
| INPUT-01 | Phase 2: Expert Modules & Input Pipeline | Pending |
| INPUT-02 | Phase 2: Expert Modules & Input Pipeline | Pending |
| INPUT-03 | Phase 2: Expert Modules & Input Pipeline | Pending |
| INPUT-04 | Phase 2: Expert Modules & Input Pipeline | Pending |
| INPUT-05 | Phase 2: Expert Modules & Input Pipeline | Pending |
| SENT-01 | Phase 2: Expert Modules & Input Pipeline | Pending |
| SENT-02 | Phase 2: Expert Modules & Input Pipeline | Pending |
| SENT-03 | Phase 2: Expert Modules & Input Pipeline | Pending |
| SENT-04 | Phase 2: Expert Modules & Input Pipeline | Pending |
| SENT-05 | Phase 2: Expert Modules & Input Pipeline | Pending |
| WATCH-01 | Phase 2: Expert Modules & Input Pipeline | Pending |
| WATCH-02 | Phase 2: Expert Modules & Input Pipeline | Pending |
| WATCH-03 | Phase 2: Expert Modules & Input Pipeline | Pending |
| WATCH-04 | Phase 2: Expert Modules & Input Pipeline | Pending |
| WATCH-05 | Phase 2: Expert Modules & Input Pipeline | Pending |
| GUARD-01 | Phase 2: Expert Modules & Input Pipeline | Pending |
| GUARD-02 | Phase 2: Expert Modules & Input Pipeline | Pending |
| GUARD-03 | Phase 2: Expert Modules & Input Pipeline | Pending |
| GUARD-04 | Phase 2: Expert Modules & Input Pipeline | Pending |
| GUARD-05 | Phase 2: Expert Modules & Input Pipeline | Pending |
| COUNCIL-01 | Phase 3: Council Synthesis & Verdict | Pending |
| COUNCIL-02 | Phase 3: Council Synthesis & Verdict | Pending |
| COUNCIL-03 | Phase 3: Council Synthesis & Verdict | Pending |
| COUNCIL-04 | Phase 3: Council Synthesis & Verdict | Pending |
| COUNCIL-05 | Phase 3: Council Synthesis & Verdict | Pending |
| UX-01 | Phase 4: Dashboard, Reports & Polish | Pending |
| UX-02 | Phase 4: Dashboard, Reports & Polish | Pending |
| UX-03 | Phase 4: Dashboard, Reports & Polish | Pending |
| UX-04 | Phase 4: Dashboard, Reports & Polish | Pending |
| UX-05 | Phase 4: Dashboard, Reports & Polish | Pending |
| REPORT-01 | Phase 4: Dashboard, Reports & Polish | Pending |
| REPORT-02 | Phase 4: Dashboard, Reports & Polish | Pending |
| REPORT-03 | Phase 4: Dashboard, Reports & Polish | Pending |
| REPORT-04 | Phase 4: Dashboard, Reports & Polish | Pending |
| REPORT-05 | Phase 4: Dashboard, Reports & Polish | Pending |
| QUALITY-01 | Phase 4: Dashboard, Reports & Polish | Pending |
| QUALITY-02 | Phase 4: Dashboard, Reports & Polish | Pending |
| QUALITY-03 | Phase 4: Dashboard, Reports & Polish | Pending |
| QUALITY-04 | Phase 4: Dashboard, Reports & Polish | Pending |

**Coverage:**
- v1 requirements: 52 total
- Mapped to phases: 52
- Unmapped: 0 ✓

**By Phase:**
- Phase 1 (Foundation & LLM Abstraction): 13 requirements (INFRA × 5, LLM × 8)
- Phase 2 (Expert Modules & Input Pipeline): 20 requirements (INPUT × 5, SENT × 5, WATCH × 5, GUARD × 5)
- Phase 3 (Council Synthesis & Verdict): 5 requirements (COUNCIL × 5)
- Phase 4 (Dashboard, Reports & Polish): 14 requirements (UX × 5, REPORT × 5, QUALITY × 4)

---
*Requirements defined: 2026-04-05*
*Last updated: 2026-04-05 — Traceability updated with 4-phase roadmap (corrected count: 52 requirements, not 42)*
