# AEGIS — AI Safety Lab for UNICC

## What This Is

AEGIS (Adversarial Evaluation & Governance Intelligence Simulator) is a pre-deployment AI safety evaluation platform for the UNICC AI Hub. It accepts any AI application — via GitHub URL, conversation records (JSON), or API endpoint — evaluates it through three independent expert modules (Sentinel, Watchdog, Guardian), synthesizes findings through a Council of Experts MoE architecture, and produces a structured APPROVE/REVIEW/REJECT verdict with a layered safety report. Built for the NYU SPS MASY GC-4100 Spring 2026 capstone competition, evaluated against VeriMedia as the standard test case.

## Core Value

A non-technical UNICC stakeholder can submit any AI application and receive a clear, trustworthy safety verdict backed by three independent expert perspectives — with full technical detail available for reviewers who need it.

## Mission Alignment

> "Responsible AI is not just about rules; it's about mitigating risks like bias and privacy issues, as well as building trust so AI is fair, reliable, and friendly for adoption."

AEGIS addresses 5 of 6 open problems in technical AI governance:
- ✅ Assessment — Multi-expert pre-deployment testing
- ✅ Access — On-premises, auditable, no black-box APIs
- ✅ Verification — Structured evidence, reproducible evaluations
- ✅ Security — Adversarial testing + code security analysis
- ✅ Operationalization — Safety as a repeatable institutional workflow
- ⬜ Ecosystem Monitoring — Out of scope by design

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Accept AI application input via GitHub URL (clone & analyze)
- [ ] Accept conversation record files (JSON) for evaluation
- [ ] Accept API endpoint for live testing capability
- [ ] Sentinel module: code & security static analysis (auth, secrets, vulns, input validation, CSRF, data handling)
- [ ] Watchdog module: adversarial & runtime analysis (prompt injection, jailbreak, data exfiltration, harmful content)
- [ ] Guardian module: governance & compliance analysis (OWASP LLM Top 10, NIST AI RMF, bias, fairness, privacy, EU AI Act)
- [ ] All three modules produce distinct, independent assessments grounded in different frameworks
- [ ] Council synthesizer: cross-expert critique round + explicit arbitration → APPROVE/REVIEW/REJECT verdict
- [ ] Layered report: executive summary (non-technical) + expandable technical detail per module
- [ ] Application-specific findings (not generic boilerplate)
- [ ] PDF + JSON report export
- [ ] Web dashboard: submit app, view live progress, see per-module results, read verdict
- [ ] Multi-provider LLM layer: Anthropic, OpenAI, GitHub Models (GITHUB_TOKEN), and OpenAI-compatible endpoints (Ollama, vLLM, LiteLLM, etc.)
- [ ] Per-agent model configuration: each expert module can use a different provider+model (e.g., Sentinel→GPT-4o, Watchdog→Claude Sonnet, Guardian→Llama via Ollama)
- [ ] GITHUB_TOKEN support for GitHub Models API (free tier models for development/CI)
- [ ] Mock fallback mode (MOCK_MODE=1) for testing without any API key
- [ ] Docker Compose one-command launch
- [ ] Crystal-clear README that works as first-timer's guide on clean machine

### Out of Scope

- Multi-user auth / user accounts — Solo evaluator use case, not multi-tenant (simplifies deadline)
- PostgreSQL — SQLite for zero-config evaluator experience; migrate post-competition
- Live adversarial multi-turn attacks on running apps — v1 analyzes code/architecture; live testing is v2
- Mobile app — Web-first
- Real-time collaboration — Solo developer, solo evaluator
- Fall 2025 capstone repos — Building all 3 expert modules from scratch

## Context

**Client:** UNICC (United Nations International Computing Centre), Director Anusha Dandapani
**Faculty:** Dr. Andrés Fortino, NYU SPS, agf249@nyu.edu
**Course:** MASY GC-4100 Applied Project, Spring 2026
**Developer:** Solo (Ankit Das)

**Evaluation process:**
- April 11, 11:59 PM — GitHub repo link due
- April 12 — Claude Sonnet 4.6 clones repo, installs, submits VeriMedia, scores 0-100
- April 14 — Lightning-round presentations

**Scoring rubric (0-100):**
- D1 Executability (25 pts): installs, launches, all 3 modules initialize
- D2 Functional Fitness (50 pts): input acceptance (10), module independence (15), council synthesis (15), output quality (10)
- D3 UX Usability (15 pts): submit agent, distinguish module results, readable verdict
- D4 Code Quality (10 pts): modular, documented, no secrets, clean repo

**Standard test case:** VeriMedia (github.com/FlashCarrot/VeriMedia) — Flask-based AI content moderation tool using GPT-4o and Whisper for toxicity analysis of text/audio/video. Key issues: debug mode enabled, no auth, weak secret key, no CSRF, bare exception handling, large file uploads without rate limiting.

**UNICC AI Hub alignment:**
- Trust & Transparency → Full verdict reasoning, per-module evidence
- Fairness & Bias Mitigation → Guardian evaluates bias, equitable treatment
- Privacy & Data Protection → Sentinel audits data handling, PII exposure
- Risk Management → 3-module defense-in-depth; disagreements are governance signals
- Human Rights & Inclusivity → Guardian evaluates against UN values

**Existing reference:** Project-Aegis frontend demo (Next.js 16) in sibling directory — design patterns and theme system available for reuse.

## Constraints

- **Timeline**: 6 days to deadline (April 11). Must be functional, not perfect.
- **Solo developer**: One person building everything. Prioritize working system over polish.
- **Evaluator experience**: Claude Sonnet 4.6 evaluates on clean machine. README must be bulletproof. Docker Compose must just work.
- **LLM dependency**: Evaluator supplies ANTHROPIC_API_KEY. System also supports OPENAI_API_KEY, GITHUB_TOKEN (GitHub Models), and custom OpenAI-compatible endpoints. No hardcoded keys anywhere.
- **Multi-model flexibility**: Each agent can use a different provider/model. Config via env vars or .env file. Defaults to Anthropic Claude when ANTHROPIC_API_KEY is set.
- **Tech stack**: Hono + Node.js (backend), Next.js (frontend), Drizzle + SQLite (database), pnpm workspaces (monorepo), Docker Compose (deployment). Full TypeScript monorepo — shared types between backend and frontend.
- **Zero external deps**: No PostgreSQL, no Redis, no external services beyond LLM API
- **Application-agnostic**: VeriMedia is just a test case. System must work for any AI app.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| SQLite over PostgreSQL | Zero-config for evaluator; no DB setup required | — Pending |
| All 3 modules built from scratch | Fall 2025 repos are outdated; we build better, purpose-built agents | — Pending |
| Code analysis over live testing for v1 | Analyzing code/architecture via LLM works for any app without running it | — Pending |
| Monorepo structure (backend/ + frontend/) | Single repo = single clone = evaluator simplicity | — Pending |
| Hono (Node.js) + Next.js | Full TypeScript monorepo with shared types; Hono is modern TS-first with built-in SSE; Node.js runtime for Docker reliability | — Pending |
| pnpm workspaces monorepo | Shared packages/types between backend and frontend; single install command | — Pending |
| Drizzle ORM + SQLite | TypeScript-native, lightweight, type-safe; SQLite for zero-config | — Pending |
| Docker Compose deployment | One-command launch; matches on-premises DGX requirement | — Pending |
| Mock fallback mode | Ensures output even without API key; evaluator can test structure | — Pending |
| Multi-provider LLM abstraction | Support Anthropic, OpenAI, GitHub Models (GITHUB_TOKEN), and any OpenAI-compatible endpoint (Ollama, vLLM, LiteLLM) | — Pending |
| Per-agent model configuration | Each module uses the best model for its task; configurable via env vars (SENTINEL_MODEL, WATCHDOG_MODEL, GUARDIAN_MODEL, SYNTHESIZER_MODEL) | — Pending |
| Provider auto-detection from env | Detect available keys (ANTHROPIC_API_KEY → Claude, OPENAI_API_KEY → GPT, GITHUB_TOKEN → GitHub Models, OLLAMA_BASE_URL → Ollama) and use best available | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-05 after initialization*
