# Research Summary: AEGIS AI Safety Evaluation Platform

**Domain:** AI Safety Evaluation / Pre-deployment Testing
**Researched:** 2026-04-05
**Overall confidence:** HIGH

## Executive Summary

AEGIS is a pre-deployment AI safety evaluation platform that accepts AI applications (via GitHub URL, conversation JSON, or API endpoint), runs three independent LLM-powered expert modules (Sentinel, Watchdog, Guardian) in parallel, synthesizes findings via a Council of Experts MoE architecture, and produces APPROVE/REVIEW/REJECT verdicts with layered safety reports.

The technology stack is straightforward and well-established: FastAPI backend with LiteLLM for multi-provider LLM abstraction, SQLite via aiosqlite for persistence, fpdf2 for PDF reports, sse-starlette for live progress streaming, and Next.js 16 with Tailwind CSS 4 for the dashboard frontend. All components are Docker-composable with zero external service dependencies beyond LLM API keys.

The critical technical decision is **LiteLLM as the multi-provider LLM abstraction layer**. It natively supports Anthropic, OpenAI, GitHub Models (via `github/` prefix and `GITHUB_API_KEY`), and any OpenAI-compatible endpoint (Ollama, vLLM, LiteLLM proxy). This eliminates the need for raw SDK management across 3+ providers and provides a unified streaming interface. The GitHub Models integration is confirmed: LiteLLM uses `https://models.inference.ai.azure.com` as the API base and accepts the user's `GITHUB_TOKEN` as the API key.

The main risk is the 6-day timeline. The stack avoids heavy dependencies (no WeasyPrint system libs, no PostgreSQL, no Redis, no Celery) to keep Docker builds fast and debugging simple. Every choice optimizes for "works on first `docker compose up`" which directly addresses the D1 Executability scoring dimension (25 pts).

## Key Findings

**Stack:** LiteLLM + FastAPI + aiosqlite + fpdf2 + sse-starlette + Next.js 16
**Architecture:** Modular monolith with async parallel module execution, SSE progress streaming, SQLite persistence
**Critical pitfall:** LiteLLM `GITHUB_API_KEY` env var name doesn't match typical `GITHUB_TOKEN` — must map explicitly in startup code or `.env`

## Implications for Roadmap

Based on research, suggested phase structure:

1. **Foundation & LLM Abstraction Layer** - Build the multi-provider LLM client, env var detection, mock mode, and basic FastAPI skeleton
   - Addresses: Multi-provider support, mock fallback, Docker base setup
   - Avoids: Building modules before the LLM layer they depend on is solid

2. **Expert Modules (Sentinel → Watchdog → Guardian)** - Implement each module's analysis pipeline using LiteLLM
   - Addresses: Module independence, per-agent model config, application-specific findings
   - Avoids: Trying to build all three in parallel (solo developer — serial is safer)

3. **Council Synthesis & Verdict** - Cross-expert arbitration, structured verdict output
   - Addresses: Council synthesis, APPROVE/REVIEW/REJECT verdicts, disagreement handling
   - Avoids: Building synthesis before modules produce reliable outputs

4. **Dashboard & SSE Integration** - Next.js frontend consuming SSE events from backend
   - Addresses: Web dashboard, live progress, per-module result display
   - Avoids: Frontend work before API contracts are stable

5. **Report Generation & Polish** - PDF + JSON export, README finalization, Docker Compose hardening
   - Addresses: PDF/JSON export, evaluator experience, D1 executability
   - Avoids: Premature polish before core functionality works

**Phase ordering rationale:**
- LLM layer MUST come first — every module depends on it
- Modules before synthesis — synthesis has no inputs without modules
- Backend before frontend — API contracts must exist before UI consumes them
- Reports last — they're output formatting on top of working analysis

**Research flags for phases:**
- Phase 1: Likely needs testing with actual API keys across providers
- Phase 2: Prompt engineering is the real work — research on each module's evaluation framework needed
- Phase 3: Council arbitration logic needs careful design (not a standard pattern)
- Phase 4: Standard patterns, unlikely to need research
- Phase 5: fpdf2 report layout may need iteration

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All versions verified via PyPI/npm. LiteLLM GitHub provider confirmed in source code. |
| Features | HIGH | Well-defined in PROJECT.md. VeriMedia test case provides concrete validation target. |
| Architecture | HIGH | FastAPI async + SQLite + SSE is a proven pattern. MoE/Council is custom but conceptually clear. |
| Pitfalls | MEDIUM | Docker + LLM API integration has subtle failure modes. Timeline risk is the biggest concern. |

## Gaps to Address

- Exact prompt templates for each expert module (Sentinel, Watchdog, Guardian) — needs domain-specific research
- Council arbitration algorithm — no standard pattern; needs design phase
- GitHub Models rate limits and model availability for free tier — may constrain development testing
- Next.js 16 standalone output configuration for Docker — standard but needs verification during implementation
