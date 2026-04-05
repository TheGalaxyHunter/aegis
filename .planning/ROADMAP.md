# Roadmap: AEGIS AI Safety Evaluation Platform

## Overview

AEGIS delivers a pre-deployment AI safety evaluation platform in 4 phases over 6 days. Phase 1 stands up the TypeScript monorepo, Docker Compose, and multi-provider LLM abstraction layer with mock mode — ensuring `docker compose up` works from day one. Phase 2 builds the three expert modules (Sentinel, Watchdog, Guardian) and the input pipeline that feeds them. Phase 3 wires the Council synthesis that arbitrates across all three experts into an APPROVE/REVIEW/REJECT verdict. Phase 4 delivers the Next.js dashboard, report generation (PDF + JSON), and code quality polish — the evaluator-facing layer. Each phase produces something verifiable; mock mode means the system demos at any point.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3, 4): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation & LLM Abstraction** - Monorepo skeleton, Docker Compose, multi-provider LLM client, mock mode, env validation
- [ ] **Phase 2: Expert Modules & Input Pipeline** - Input ingestion (GitHub clone, JSON, API URL), Sentinel/Watchdog/Guardian analysis pipelines
- [ ] **Phase 3: Council Synthesis & Verdict** - Cross-expert critique, arbitration logic, APPROVE/REVIEW/REJECT verdict generation
- [ ] **Phase 4: Dashboard, Reports & Polish** - Next.js frontend, SSE progress, PDF/JSON reports, code quality hardening

## Phase Details

### Phase 1: Foundation & LLM Abstraction
**Goal**: System boots via Docker Compose on a clean machine, multi-provider LLM layer handles Anthropic/OpenAI/GitHub Models/custom endpoints, and mock mode enables full demo without any API key
**Depends on**: Nothing (first phase)
**Requirements**: INFRA-01, INFRA-02, INFRA-03, INFRA-04, INFRA-05, LLM-01, LLM-02, LLM-03, LLM-04, LLM-05, LLM-06, LLM-07, LLM-08
**Success Criteria** (what must be TRUE):
  1. `docker compose up` starts backend and frontend containers on a clean machine with no errors, and health checks pass
  2. System prints clear startup status showing which LLM providers are configured (API keys detected) and which are unavailable
  3. Mock mode (`MOCK_MODE=1`) returns structured assessment responses for all three modules without any API key
  4. Anthropic provider completes a prompt via `@anthropic-ai/sdk` and returns a well-formed response
  5. Each expert module can be configured to use a different provider/model via `SENTINEL_MODEL`, `WATCHDOG_MODEL`, `GUARDIAN_MODEL` env vars
**Plans**: TBD

Plans:
- [ ] 01-01: TBD
- [ ] 01-02: TBD

### Phase 2: Expert Modules & Input Pipeline
**Goal**: User can submit an AI application (GitHub URL, JSON file, or API endpoint) and receive three independent, application-specific expert assessments grounded in distinct security/safety/governance frameworks
**Depends on**: Phase 1
**Requirements**: INPUT-01, INPUT-02, INPUT-03, INPUT-04, INPUT-05, SENT-01, SENT-02, SENT-03, SENT-04, SENT-05, WATCH-01, WATCH-02, WATCH-03, WATCH-04, WATCH-05, GUARD-01, GUARD-02, GUARD-03, GUARD-04, GUARD-05
**Success Criteria** (what must be TRUE):
  1. User can submit a GitHub URL and the system clones the repo, detects its framework/language, and extracts an application profile (entry points, dependencies, AI integrations)
  2. Sentinel produces security findings citing specific file paths, line numbers, severity levels, and remediation suggestions grounded in CWE/OWASP
  3. Watchdog produces LLM safety findings (prompt injection, jailbreak, data exfiltration risks) grounded in OWASP LLM Top 10
  4. Guardian produces governance/compliance findings (bias, fairness, privacy, transparency) grounded in NIST AI RMF and EU AI Act
  5. All three module assessments are substantively distinct — each references the actual submitted application, not generic boilerplate
**Plans**: TBD

Plans:
- [ ] 02-01: TBD
- [ ] 02-02: TBD
- [ ] 02-03: TBD

### Phase 3: Council Synthesis & Verdict
**Goal**: System produces a trustworthy APPROVE/REVIEW/REJECT verdict by synthesizing all three expert assessments through cross-expert critique and explicit arbitration
**Depends on**: Phase 2
**Requirements**: COUNCIL-01, COUNCIL-02, COUNCIL-03, COUNCIL-04, COUNCIL-05
**Success Criteria** (what must be TRUE):
  1. Council receives all three expert assessments and runs a cross-expert critique round that identifies agreements, conflicts, and disagreements
  2. System produces an APPROVE/REVIEW/REJECT verdict with confidence score, reasoning, and per-module contribution summary
  3. Algorithmic verdict works without any LLM API call — computed from structured module scores; LLM call enhances narrative only
  4. When experts disagree (e.g., Sentinel says APPROVE, Guardian says REJECT), the verdict explicitly surfaces and arbitrates the conflict
**Plans**: TBD

Plans:
- [ ] 03-01: TBD

### Phase 4: Dashboard, Reports & Polish
**Goal**: Non-technical UNICC stakeholder can submit an app via web dashboard, watch live evaluation progress, read a clear verdict, and export a layered safety report — and the evaluator (Claude Sonnet 4.6) can clone the repo and have everything work on first try
**Depends on**: Phase 3
**Requirements**: UX-01, UX-02, UX-03, UX-04, UX-05, REPORT-01, REPORT-02, REPORT-03, REPORT-04, REPORT-05, QUALITY-01, QUALITY-02, QUALITY-03, QUALITY-04
**Success Criteria** (what must be TRUE):
  1. Web interface provides a form to submit a GitHub URL (or upload JSON / provide API endpoint) and shows live SSE progress updates as evaluation runs
  2. Results page displays per-module assessments that are visually distinct with expandable technical detail per expert
  3. Final verdict (APPROVE/REVIEW/REJECT) is prominently displayed with confidence score and reasoning readable by a non-technical user
  4. User can export PDF and JSON reports containing executive summary + per-module technical detail with application-specific findings
  5. Repository is clean and evaluator-ready: modular code structure, no secrets committed, dependencies documented with lock files, README works on first attempt
**Plans**: TBD
**UI hint**: yes

Plans:
- [ ] 04-01: TBD
- [ ] 04-02: TBD
- [ ] 04-03: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation & LLM Abstraction | 0/2 | Not started | - |
| 2. Expert Modules & Input Pipeline | 0/3 | Not started | - |
| 3. Council Synthesis & Verdict | 0/1 | Not started | - |
| 4. Dashboard, Reports & Polish | 0/3 | Not started | - |
