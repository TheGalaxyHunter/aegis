# AGENTS.md — AI Agent Instructions for AEGIS

## Code Review Graph

A knowledge graph (222 nodes, 1258 edges) is available for this codebase. **Always query the graph before scanning files manually.**

### For MCP-enabled sessions (interactive Claude Code):
- Use `semantic_search_nodes_tool`, `query_graph_tool`, `get_impact_radius_tool`, `get_review_context_tool`, `detect_changes_tool`

### For all agents (including sub-agents via bash):
Use `./scripts/graph-query.sh` to query the graph directly:

```bash
cd /Users/ankitdas/Documents/Research_Repos/SD_UNICC/aegis

./scripts/graph-query.sh overview              # Codebase summary (nodes, edges, languages)
./scripts/graph-query.sh functions evaluate.ts  # List functions in a file
./scripts/graph-query.sh classes               # List all classes
./scripts/graph-query.sh callers <func_name>   # Who calls this function?
./scripts/graph-query.sh callees <func_name>   # What does this function call?
./scripts/graph-query.sh imports <file>        # What does this file import?
./scripts/graph-query.sh importers <file>      # What files import this?
./scripts/graph-query.sh file <file_substr>    # All nodes in a file
./scripts/graph-query.sh search <keyword>      # Full-text search by name
./scripts/graph-query.sh risk                  # Risk-scored change analysis
```

**Before writing code:** Always run `./scripts/graph-query.sh file <target>` and `./scripts/graph-query.sh callers <function>` to understand what you're touching and what depends on it.

**After writing code:** Run `uvx code-review-graph update` to keep the graph fresh.

## Agent Dispatch Preferences

| Task Type | Skill / Agent | Model |
|-----------|--------------|-------|
| **Frontend** (UI, pages, components, styling) | `frontend-design` skill | `gpt-5.4` — always |
| **Backend / Infra** (API, LLM, Docker, DB) | `general-purpose` agent | Sonnet (default) |
| **Orchestrator thread** | Main conversation | Dispatches agents — never codes directly |

> **Rule:** Any frontend task — new pages, component updates, CSS, layouts — MUST use the `frontend-design` skill with `model: "gpt-5.4"`. No exceptions.

## Project Architecture

AEGIS is a TypeScript monorepo (pnpm workspaces):

```
aegis/
├── packages/shared/       # Shared types + constants (@aegis/shared)
├── apps/api/              # Hono + Node.js backend
│   └── src/
│       ├── llm/           # Multi-provider LLM abstraction
│       ├── intake/        # App intake (clone, analyze)
│       ├── experts/       # 3 expert modules
│       │   ├── sentinel/  # Code & security (CWE/OWASP)
│       │   ├── watchdog/  # LLM safety (OWASP LLM Top 10)
│       │   └── guardian/  # Governance (NIST AI RMF)
│       ├── council/       # MoE synthesis + verdict
│       ├── reports/       # JSON + HTML report generation
│       ├── db/            # Drizzle + SQLite
│       └── routes/        # Hono API routes
├── apps/web/              # Next.js 16 dashboard
└── docker-compose.yml     # One-command deployment
```

## Conventions

- **TypeScript everywhere** — shared types in `@aegis/shared`
- **LLM calls** go through `apps/api/src/llm/registry.ts` — never call SDKs directly
- **LLM provider priority**: anthropic → copilot → openai → github → custom → mock. The Copilot provider (`copilot.ts`) exchanges a GitHub OAuth token for a short-lived Copilot token and calls `api.githubcopilot.com/chat/completions`, giving access to premium models like `copilot/gpt-5.4` and `copilot/claude-sonnet-4.5`.
- **Expert modules** implement `ExpertModule` interface from `experts/base.ts`
- **Verdict logic**: algorithmic verdict always computed first (no LLM needed), LLM enhances narrative only
- **Env vars for config** — never hardcode API keys or model names
- **Per-agent models**: `SENTINEL_MODEL`, `WATCHDOG_MODEL`, `GUARDIAN_MODEL`, `SYNTHESIZER_MODEL`

<!-- code-review-graph MCP tools -->
## MCP Tools: code-review-graph

**IMPORTANT: This project has a knowledge graph. ALWAYS use the
code-review-graph MCP tools BEFORE using Grep/Glob/Read to explore
the codebase.** The graph is faster, cheaper (fewer tokens), and gives
you structural context (callers, dependents, test coverage) that file
scanning cannot.

### When to use graph tools FIRST

- **Exploring code**: `semantic_search_nodes` or `query_graph` instead of Grep
- **Understanding impact**: `get_impact_radius` instead of manually tracing imports
- **Code review**: `detect_changes` + `get_review_context` instead of reading entire files
- **Finding relationships**: `query_graph` with callers_of/callees_of/imports_of/tests_for
- **Architecture questions**: `get_architecture_overview` + `list_communities`

Fall back to Grep/Glob/Read **only** when the graph doesn't cover what you need.

### Key Tools

| Tool | Use when |
|------|----------|
| `detect_changes` | Reviewing code changes — gives risk-scored analysis |
| `get_review_context` | Need source snippets for review — token-efficient |
| `get_impact_radius` | Understanding blast radius of a change |
| `get_affected_flows` | Finding which execution paths are impacted |
| `query_graph` | Tracing callers, callees, imports, tests, dependencies |
| `semantic_search_nodes` | Finding functions/classes by name or keyword |
| `get_architecture_overview` | Understanding high-level codebase structure |
| `refactor_tool` | Planning renames, finding dead code |

### Workflow

1. The graph auto-updates on file changes (via hooks).
2. Use `detect_changes` for code review.
3. Use `get_affected_flows` to understand impact.
4. Use `query_graph` pattern="tests_for" to check coverage.
