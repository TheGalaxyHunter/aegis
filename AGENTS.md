# AGENTS.md — AI Agent Instructions for AEGIS

## Code Review Graph

A knowledge graph is available for this codebase via the `code-review-graph` MCP tools.

**Always prefer graph tools over manual file scanning:**

- Use `semantic_search_nodes_tool` to find classes, functions, or types by name or keyword.
- Use `query_graph_tool` with patterns like `callers_of`, `callees_of`, `imports_of`, `importers_of`, `children_of`, `tests_for`, `inheritors_of`, or `file_summary` to explore relationships.
- Use `get_impact_radius_tool` to understand the blast radius of changes.
- Use `get_review_context_tool` for token-efficient review context.
- Use `detect_changes_tool` for risk-scored change impact before committing.
- Use `list_graph_stats_tool` to check graph health.
- Fall back to Grep/Glob/Read only when the graph does not cover what you need.

**Keep the graph updated:**
```bash
code-review-graph update    # After making changes
code-review-graph status    # Check graph health
```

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
