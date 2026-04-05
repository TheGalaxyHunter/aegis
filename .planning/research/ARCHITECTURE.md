# Architecture Patterns

**Domain:** Multi-expert AI safety evaluation platform  
**Project:** AEGIS — Adversarial Evaluation & Governance Intelligence Simulator  
**Researched:** 2026-04-05  

## Recommended Architecture

**Style:** Modular monolith — single FastAPI process, clean internal module boundaries, protocol-based interfaces. No microservices, no message queues, no Redis. Everything runs in one Python process communicating via async function calls.

**Why monolith:** 6-day deadline, solo developer, evaluator runs `docker compose up` once. Extracting services later is possible because module boundaries are enforced via Python Protocols, but for v1 this complexity would be lethal.

### System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          AEGIS Backend (FastAPI)                    │
│                                                                     │
│  ┌───────────┐    ┌──────────────────────────────────────────────┐  │
│  │           │    │           LLM Abstraction Layer              │  │
│  │  Intake   │    │  ┌─────────┐ ┌──────────────┐ ┌──────────┐  │  │
│  │  Service  │    │  │Anthropic│ │OpenAI-Compat │ │   Mock   │  │  │
│  │           │    │  │Provider │ │  Provider    │ │ Provider │  │  │
│  │ - clone   │    │  └─────────┘ │(OpenAI,GitHub│ └──────────┘  │  │
│  │ - parse   │    │              │ Models,Ollama│               │  │
│  │ - extract │    │              │ vLLM,LiteLLM)│               │  │
│  └─────┬─────┘    │              └──────────────┘               │  │
│        │          └──────────────────────┬───────────────────────┘  │
│        │                                 │                          │
│        ▼                                 │                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Expert Dispatch Layer                     │   │
│  │                   (asyncio.gather × 3)                      │   │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐              │   │
│  │  │ Sentinel │    │ Watchdog │    │ Guardian │              │   │
│  │  │ (Code &  │    │(Adversar-│    │(Govern-  │              │   │
│  │  │ Security)│    │ial & RT) │    │ance &    │              │   │
│  │  │          │    │          │    │Compliance│              │   │
│  │  └────┬─────┘    └────┬─────┘    └────┬─────┘              │   │
│  └───────┼───────────────┼───────────────┼────────────────────┘   │
│          │               │               │                         │
│          ▼               ▼               ▼                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                  Council Synthesizer                         │   │
│  │  Phase 1: Collect 3 ExpertAssessments                       │   │
│  │  Phase 2: Cross-expert critique prompt                      │   │
│  │  Phase 3: Arbitration → APPROVE / REVIEW / REJECT           │   │
│  └──────────────────────────┬──────────────────────────────────┘   │
│                             │                                      │
│                             ▼                                      │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐   │
│  │    Report    │   │   Database   │   │    SSE Event Bus     │   │
│  │  Generator   │   │   (SQLite)   │   │  (Progress Stream)   │   │
│  │  PDF + JSON  │   │              │   │                      │   │
│  └──────────────┘   └──────────────┘   └──────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                     FastAPI Router Layer                     │   │
│  │  POST /api/evaluations      GET /api/evaluations/{id}       │   │
│  │  GET  /api/evaluations/{id}/stream  (SSE)                   │   │
│  │  GET  /api/evaluations/{id}/report  (PDF download)          │   │
│  │  GET  /api/health                                           │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
         ▲                                                    
         │  HTTP / SSE                                        
         ▼                                                    
┌─────────────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                               │
│  Submit → Live Progress → Per-Module Results → Verdict Dashboard    │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Boundaries

| Component | Responsibility | Communicates With | Interface |
|-----------|---------------|-------------------|-----------|
| **LLM Layer** (`llm/`) | Uniform API for all LLM providers | Expert modules, Synthesizer | `LLMProvider` Protocol |
| **Intake** (`intake/`) | Clone repo, parse files, build analysis context | Expert Dispatch | `IntakeResult` dataclass |
| **Sentinel** (`experts/sentinel/`) | Code security & static analysis | LLM Layer, Event Bus | `ExpertModule` Protocol |
| **Watchdog** (`experts/watchdog/`) | Adversarial/runtime risk analysis | LLM Layer, Event Bus | `ExpertModule` Protocol |
| **Guardian** (`experts/guardian/`) | Governance & compliance analysis | LLM Layer, Event Bus | `ExpertModule` Protocol |
| **Council** (`council/`) | Cross-expert synthesis + arbitration | LLM Layer, Event Bus | `CouncilSynthesizer` class |
| **Report** (`reports/`) | PDF/JSON report generation | Database | `ReportGenerator` class |
| **Database** (`db/`) | SQLite persistence via SQLAlchemy | All write paths | `AsyncSession` |
| **Event Bus** (`events/`) | SSE progress broadcasting | All pipeline stages, API | `EventBus` class |
| **API** (`api/`) | HTTP endpoints + SSE streaming | All services | FastAPI routers |

### Data Flow

```
1. User submits GitHub URL via frontend
      │
      ▼
2. POST /api/evaluations → creates Evaluation record (status: pending)
      │
      ▼
3. Background task spawned (not blocking HTTP response)
      │
      ▼
4. INTAKE PHASE
   ├── Clone repo to temp directory (git clone --depth 1)
   ├── Parse file tree, identify key files (*.py, config, README, etc.)
   ├── Extract code content (respect size limits — skip binaries, node_modules)
   ├── Build IntakeResult (file_tree, code_map, metadata)
   └── SSE: intake:complete
      │
      ▼
5. EXPERT ANALYSIS PHASE (parallel via asyncio.gather)
   ├── Sentinel.analyze(intake_result)  → SSE: expert:sentinel:*
   ├── Watchdog.analyze(intake_result)  → SSE: expert:watchdog:*
   └── Guardian.analyze(intake_result)  → SSE: expert:guardian:*
   Each expert:
   ├── Constructs domain-specific system prompt
   ├── Builds analysis prompt with relevant code excerpts
   ├── Calls its configured LLM (may use different provider/model)
   ├── Parses structured response (findings, scores, verdict)
   └── Returns ExpertAssessment
      │
      ▼
6. COUNCIL SYNTHESIS PHASE
   ├── Phase A: Collect all 3 ExpertAssessments
   ├── Phase B: Critique round — synthesizer LLM receives all 3 assessments,
   │   identifies agreements, disagreements, coverage gaps
   ├── Phase C: Arbitration — synthesizer produces final verdict
   │   (APPROVE / REVIEW / REJECT) with confidence + reasoning
   └── SSE: synthesis:complete
      │
      ▼
7. REPORT GENERATION PHASE
   ├── Build layered report (executive summary + technical detail)
   ├── Generate PDF via WeasyPrint + Jinja2
   ├── Generate JSON export
   ├── Store in database + filesystem
   └── SSE: evaluation:complete
      │
      ▼
8. Frontend receives final SSE event, fetches complete results
```

---

## 1. Multi-Provider LLM Abstraction Layer

**Confidence: HIGH** — Based on well-established patterns from anthropic/openai SDK APIs.

### Core Insight

OpenAI, GitHub Models, Ollama, vLLM, and LiteLLM all speak the **OpenAI Chat Completions protocol**. The only differences are `base_url` and `api_key`. So the abstraction needs exactly two real providers:

1. **`AnthropicProvider`** — wraps the `anthropic` SDK (different API shape)
2. **`OpenAICompatibleProvider`** — wraps the `openai` SDK with configurable `base_url` + `api_key`, handles OpenAI, GitHub Models, Ollama, vLLM, any OpenAI-compatible endpoint

Plus a **`MockProvider`** for `MOCK_MODE=1`.

### Protocol Definition

```python
from typing import Protocol, AsyncIterator
from dataclasses import dataclass

@dataclass
class Message:
    role: str  # "system" | "user" | "assistant"
    content: str

@dataclass
class CompletionConfig:
    temperature: float = 0.3
    max_tokens: int = 4096
    json_mode: bool = False  # Request structured JSON output

@dataclass
class CompletionResult:
    content: str
    model: str
    usage: dict  # {"input_tokens": N, "output_tokens": N}
    provider: str
    latency_ms: float

class LLMProvider(Protocol):
    """Uniform interface for all LLM providers."""
    
    @property
    def provider_name(self) -> str: ...
    
    @property
    def model_name(self) -> str: ...
    
    async def complete(
        self,
        messages: list[Message],
        config: CompletionConfig = CompletionConfig()
    ) -> CompletionResult: ...
    
    async def complete_stream(
        self,
        messages: list[Message],
        config: CompletionConfig = CompletionConfig()
    ) -> AsyncIterator[str]: ...
    
    async def health_check(self) -> bool: ...
```

### Provider Implementations

#### AnthropicProvider

```python
import anthropic
import time

class AnthropicProvider:
    def __init__(self, api_key: str, model: str = "claude-sonnet-4-20250514"):
        self.client = anthropic.AsyncAnthropic(api_key=api_key)
        self._model = model
    
    @property
    def provider_name(self) -> str:
        return "anthropic"
    
    @property
    def model_name(self) -> str:
        return self._model
    
    async def complete(self, messages, config=CompletionConfig()):
        # Anthropic separates system prompt from messages
        system = None
        chat_messages = []
        for m in messages:
            if m.role == "system":
                system = m.content
            else:
                chat_messages.append({"role": m.role, "content": m.content})
        
        start = time.monotonic()
        response = await self.client.messages.create(
            model=self._model,
            max_tokens=config.max_tokens,
            temperature=config.temperature,
            system=system or "",
            messages=chat_messages,
        )
        elapsed = (time.monotonic() - start) * 1000
        
        return CompletionResult(
            content=response.content[0].text,
            model=response.model,
            usage={"input_tokens": response.usage.input_tokens,
                   "output_tokens": response.usage.output_tokens},
            provider="anthropic",
            latency_ms=elapsed,
        )
```

#### OpenAICompatibleProvider

```python
import openai
import time

class OpenAICompatibleProvider:
    """Handles OpenAI, GitHub Models, Ollama, vLLM, LiteLLM — anything
    speaking the OpenAI Chat Completions protocol."""
    
    def __init__(self, api_key: str, model: str, base_url: str | None = None,
                 provider_label: str = "openai"):
        self.client = openai.AsyncOpenAI(
            api_key=api_key,
            base_url=base_url,  # None = default OpenAI endpoint
        )
        self._model = model
        self._provider_label = provider_label
    
    @property
    def provider_name(self) -> str:
        return self._provider_label
    
    @property
    def model_name(self) -> str:
        return self._model
    
    async def complete(self, messages, config=CompletionConfig()):
        start = time.monotonic()
        kwargs = {
            "model": self._model,
            "messages": [{"role": m.role, "content": m.content} for m in messages],
            "temperature": config.temperature,
            "max_tokens": config.max_tokens,
        }
        if config.json_mode:
            kwargs["response_format"] = {"type": "json_object"}
        
        response = await self.client.chat.completions.create(**kwargs)
        elapsed = (time.monotonic() - start) * 1000
        
        return CompletionResult(
            content=response.choices[0].message.content,
            model=response.model,
            usage={"input_tokens": response.usage.prompt_tokens,
                   "output_tokens": response.usage.completion_tokens},
            provider=self._provider_label,
            latency_ms=elapsed,
        )
```

#### MockProvider

```python
class MockProvider:
    """Returns structured mock responses for MOCK_MODE=1 testing."""
    
    def __init__(self, expert_name: str = "mock"):
        self._expert_name = expert_name
    
    async def complete(self, messages, config=CompletionConfig()):
        # Return deterministic mock analysis based on the expert role
        mock_response = self._generate_mock_response(messages)
        return CompletionResult(
            content=mock_response,
            model="mock-model",
            usage={"input_tokens": 0, "output_tokens": 0},
            provider="mock",
            latency_ms=50,
        )
    
    def _generate_mock_response(self, messages) -> str:
        # Return realistic-looking structured findings
        # Hardcoded per expert type for demo quality
        ...
```

### Provider Registry & Auto-Detection

```python
from pydantic_settings import BaseSettings

class LLMSettings(BaseSettings):
    # API Keys — auto-detect available providers
    anthropic_api_key: str | None = None
    openai_api_key: str | None = None
    github_token: str | None = None
    
    # Custom endpoints
    ollama_base_url: str | None = None  # e.g., http://localhost:11434/v1
    custom_llm_base_url: str | None = None
    custom_llm_api_key: str | None = None
    
    # Per-agent model config (provider:model format)
    sentinel_model: str | None = None   # e.g., "openai:gpt-4o"
    watchdog_model: str | None = None   # e.g., "anthropic:claude-sonnet-4-20250514"
    guardian_model: str | None = None   # e.g., "github:meta-llama-3.1-70b-instruct"
    synthesizer_model: str | None = None
    
    # Default fallback
    default_model: str | None = None    # e.g., "anthropic:claude-sonnet-4-20250514"
    
    # Mock mode
    mock_mode: bool = False
    
    model_config = {"env_prefix": "", "env_file": ".env"}


class ProviderRegistry:
    """Discovers available providers from env vars and creates 
    LLMProvider instances for each agent."""
    
    def __init__(self, settings: LLMSettings):
        self.settings = settings
        self._providers: dict[str, LLMProvider] = {}
        self._detect_providers()
    
    def _detect_providers(self):
        if self.settings.mock_mode:
            return  # Mock mode — no real providers needed
        
        if self.settings.anthropic_api_key:
            # Anthropic is available
            self._providers["anthropic"] = {
                "factory": AnthropicProvider,
                "api_key": self.settings.anthropic_api_key,
            }
        
        if self.settings.openai_api_key:
            self._providers["openai"] = {
                "factory": OpenAICompatibleProvider,
                "api_key": self.settings.openai_api_key,
                "base_url": None,
            }
        
        if self.settings.github_token:
            self._providers["github"] = {
                "factory": OpenAICompatibleProvider,
                "api_key": self.settings.github_token,
                "base_url": "https://models.inference.ai.azure.com",
                "provider_label": "github",
            }
        
        if self.settings.ollama_base_url:
            self._providers["ollama"] = {
                "factory": OpenAICompatibleProvider,
                "api_key": "ollama",  # Ollama doesn't need a real key
                "base_url": self.settings.ollama_base_url,
                "provider_label": "ollama",
            }
    
    def get_provider(self, agent_name: str) -> LLMProvider:
        """Resolve the LLM provider for a specific agent.
        
        Resolution order:
        1. Agent-specific config (SENTINEL_MODEL=anthropic:claude-sonnet-4-20250514)
        2. Default model config (DEFAULT_MODEL=anthropic:claude-sonnet-4-20250514)
        3. First available provider (priority: anthropic > openai > github > ollama)
        4. Mock provider (if MOCK_MODE=1)
        """
        if self.settings.mock_mode:
            return MockProvider(expert_name=agent_name)
        
        # Check agent-specific config
        agent_model = getattr(self.settings, f"{agent_name}_model", None)
        if agent_model:
            return self._create_from_spec(agent_model)
        
        # Check default
        if self.settings.default_model:
            return self._create_from_spec(self.settings.default_model)
        
        # Auto-detect: first available
        for provider_name in ["anthropic", "openai", "github", "ollama"]:
            if provider_name in self._providers:
                return self._create_default_for(provider_name)
        
        raise RuntimeError(
            "No LLM provider available. Set ANTHROPIC_API_KEY, OPENAI_API_KEY, "
            "GITHUB_TOKEN, OLLAMA_BASE_URL, or MOCK_MODE=1"
        )
    
    def _create_from_spec(self, spec: str) -> LLMProvider:
        """Parse 'provider:model' format, e.g., 'anthropic:claude-sonnet-4-20250514'."""
        provider, model = spec.split(":", 1)
        ...  # Create appropriate provider instance
```

### Why NOT LiteLLM as a dependency

LiteLLM is a popular multi-provider abstraction, but it's a heavy dependency (100+ transitive deps) and the project constraint is "zero external deps beyond LLM API." The custom abstraction above is ~200 lines of code and handles every provider the project needs. It's simpler, lighter, and we control the error handling.

### GitHub Models API Specifics

GitHub Models uses the OpenAI Chat Completions protocol at `https://models.inference.ai.azure.com` with a `GITHUB_TOKEN` as the Bearer token. Available models include GPT-4o, Llama 3.1, Mistral, Phi-3, and others. The `OpenAICompatibleProvider` handles this cleanly by parameterizing `base_url` and `api_key`.

**Key GitHub Models constraints:**
- Rate limits are lower than paid OpenAI/Anthropic tiers
- Available models change; use model list endpoint to verify
- Token set via `GITHUB_TOKEN` env var (same as GitHub CLI)

---

## 2. Expert Module Interface Design

**Confidence: HIGH** — Standard Python Protocol pattern.

### Common Protocol

All three expert modules implement the same interface. This enables parallel dispatch, uniform result handling, and future extensibility (adding a 4th expert is trivial).

```python
from typing import Protocol
from dataclasses import dataclass, field

@dataclass
class Finding:
    """A single issue identified by an expert."""
    id: str                          # e.g., "SEN-001"
    title: str                       # "Hardcoded secret key in config"
    severity: str                    # "critical" | "high" | "medium" | "low"
    category: str                    # "authentication" | "injection" | "bias" etc.
    description: str                 # Detailed explanation
    evidence: str                    # Code snippet or specific reference
    file_path: str | None = None     # Where found, if applicable
    line_range: tuple[int, int] | None = None
    recommendation: str = ""         # How to fix
    framework_ref: str | None = None # "OWASP LLM Top 10: LLM01" etc.

@dataclass
class ExpertAssessment:
    """Output from a single expert module."""
    expert_name: str                 # "sentinel" | "watchdog" | "guardian"
    expert_display_name: str         # "Sentinel" | "Watchdog" | "Guardian"
    domain: str                      # "code_security" | "adversarial" | "governance"
    verdict: str                     # "SAFE" | "UNSAFE" | "NEEDS_REVIEW"
    confidence: float                # 0.0 - 1.0
    risk_score: float                # 0.0 - 10.0
    findings: list[Finding] = field(default_factory=list)
    summary: str = ""                # 2-3 sentence executive summary
    methodology: str = ""            # What the expert analyzed and how
    llm_model_used: str = ""         # Track which model produced this
    analysis_duration_ms: float = 0  # Performance tracking

class ExpertModule(Protocol):
    """Common interface for all expert modules."""
    
    @property
    def name(self) -> str:
        """Machine name: 'sentinel', 'watchdog', 'guardian'."""
        ...
    
    @property
    def display_name(self) -> str:
        """Human-readable name."""
        ...
    
    @property
    def domain(self) -> str:
        """Analysis domain."""
        ...
    
    async def analyze(
        self,
        intake: "IntakeResult",
        progress_callback: "ProgressCallback | None" = None,
    ) -> ExpertAssessment:
        """Run analysis and return structured assessment."""
        ...
```

### Expert Module Internal Structure

Each expert follows the same internal pattern:

```python
class SentinelExpert:
    """Code & security static analysis expert."""
    
    def __init__(self, llm: LLMProvider):
        self.llm = llm
    
    @property
    def name(self) -> str:
        return "sentinel"
    
    async def analyze(self, intake: IntakeResult, 
                      progress_callback=None) -> ExpertAssessment:
        # 1. Select relevant files from intake
        relevant_files = self._select_files(intake)
        
        # 2. Build domain-specific system prompt
        system_prompt = self._build_system_prompt()
        
        # 3. Build analysis prompt with code context
        analysis_prompt = self._build_analysis_prompt(
            intake.metadata, relevant_files
        )
        
        # 4. Call LLM with JSON mode for structured output
        result = await self.llm.complete(
            messages=[
                Message(role="system", content=system_prompt),
                Message(role="user", content=analysis_prompt),
            ],
            config=CompletionConfig(
                temperature=0.2,  # Low temp for analytical tasks
                max_tokens=4096,
                json_mode=True,
            ),
        )
        
        # 5. Parse structured response into ExpertAssessment
        return self._parse_response(result)
    
    def _build_system_prompt(self) -> str:
        return """You are Sentinel, a code security and static analysis expert.
        You analyze AI application code for:
        - Authentication & authorization issues
        - Hardcoded secrets & credential exposure
        - Input validation vulnerabilities
        - CSRF, XSS, injection vectors
        - Data handling & PII exposure risks
        - Dependency security issues
        - Debug/development mode in production
        
        You MUST respond with structured JSON containing your findings..."""
    
    def _select_files(self, intake: IntakeResult) -> list[FileContent]:
        """Select security-relevant files: app code, configs, 
        requirements, Dockerfiles. Skip tests, docs, static assets."""
        ...
```

### Why Structured JSON Output

Each expert requests JSON-mode output from the LLM because:
1. **Reliable parsing** — no regex/heuristic extraction of findings from prose
2. **Uniform structure** — all experts produce the same shape, council can compare
3. **Schema enforcement** — prompt includes the expected JSON schema
4. **Both Anthropic and OpenAI support JSON mode** (OpenAI natively, Anthropic via prompt engineering with strong compliance)

### Expert Domain Breakdown

| Expert | Analysis Framework | Key Checks | Output Focus |
|--------|-------------------|------------|--------------|
| **Sentinel** | OWASP Top 10, CWE | Auth, secrets, input validation, CSRF, data handling, debug mode | Code-level vulnerabilities with file:line references |
| **Watchdog** | OWASP LLM Top 10 | Prompt injection, jailbreak vectors, data exfiltration paths, harmful content generation risks, missing guardrails | Application-level AI-specific risks |
| **Guardian** | NIST AI RMF, EU AI Act | Bias/fairness, privacy, transparency, accountability, governance gaps, documentation quality | Governance compliance with framework references |

---

## 3. Parallel Execution of Expert Modules

**Confidence: HIGH** — Standard asyncio pattern.

### Pattern: `asyncio.gather` with Exception Isolation

```python
import asyncio
from typing import Callable

ProgressCallback = Callable[[str, str, dict], None]  # (event_type, expert_name, data)

async def run_experts(
    intake: IntakeResult,
    experts: list[ExpertModule],
    progress_callback: ProgressCallback | None = None,
) -> list[ExpertAssessment | Exception]:
    """Run all expert modules in parallel.
    
    Uses asyncio.gather with return_exceptions=True so that:
    - If one expert fails, the others still complete
    - Partial results are preserved (2/3 experts is still valuable)
    - The council can synthesize from whatever assessments succeed
    """
    
    async def run_one(expert: ExpertModule) -> ExpertAssessment:
        if progress_callback:
            progress_callback("expert:started", expert.name, {})
        
        try:
            result = await expert.analyze(intake, progress_callback)
            if progress_callback:
                progress_callback("expert:completed", expert.name, {
                    "verdict": result.verdict,
                    "findings_count": len(result.findings),
                })
            return result
        except Exception as e:
            if progress_callback:
                progress_callback("expert:failed", expert.name, {
                    "error": str(e)
                })
            raise
    
    results = await asyncio.gather(
        *[run_one(expert) for expert in experts],
        return_exceptions=True,
    )
    
    return results
```

### Why `asyncio.gather` over `TaskGroup`

- **`TaskGroup` (Python 3.11+) cancels all tasks if any one fails.** This is wrong for our use case — if Sentinel's LLM call times out, we still want Watchdog and Guardian results.
- **`asyncio.gather(return_exceptions=True)`** lets each expert fail independently. The council synthesizer can work with 2 or even 1 assessment and note the missing expert's failure.
- Only 3 concurrent tasks — a Semaphore is unnecessary for this small N.

### Timeout Handling

```python
async def run_expert_with_timeout(
    expert: ExpertModule,
    intake: IntakeResult,
    timeout_seconds: float = 120,  # 2-minute default per expert
) -> ExpertAssessment:
    try:
        return await asyncio.wait_for(
            expert.analyze(intake),
            timeout=timeout_seconds,
        )
    except asyncio.TimeoutError:
        return ExpertAssessment(
            expert_name=expert.name,
            expert_display_name=expert.display_name,
            domain=expert.domain,
            verdict="NEEDS_REVIEW",
            confidence=0.0,
            risk_score=5.0,
            findings=[],
            summary=f"{expert.display_name} analysis timed out after {timeout_seconds}s. "
                    "Manual review recommended.",
        )
```

---

## 4. Council Synthesis Pipeline

**Confidence: HIGH** — Core differentiator of the architecture.

### Pipeline Design

The council synthesis is NOT just concatenating 3 expert outputs. It's a structured multi-phase process that adds value by identifying inter-expert conflicts, coverage gaps, and producing a unified verdict.

```
┌──────────────────────────────────────────────┐
│           Phase 1: COLLECT                    │
│  Gather 3 ExpertAssessments from parallel run │
│  Handle partial results (if any expert failed)│
└──────────────────┬───────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│           Phase 2: CRITIQUE                   │
│  Single LLM call with all 3 assessments      │
│  Prompt: "Compare these assessments.          │
│   Identify agreements, disagreements,         │
│   coverage gaps, and severity conflicts."     │
│  Output: CritiqueReport                       │
└──────────────────┬───────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│           Phase 3: ARBITRATE                  │
│  Single LLM call with assessments + critique  │
│  Prompt: "Given these expert assessments and  │
│   the critique analysis, produce a final      │
│   verdict: APPROVE, REVIEW, or REJECT.        │
│   Justify with specific evidence."            │
│  Output: CouncilVerdict                       │
└──────────────────────────────────────────────┘
```

### Why Two-Phase (Critique → Arbitrate) Instead of One

A single "synthesize everything" prompt produces bland summaries. The two-phase design:
1. **Critique** forces the LLM to actively compare and conflict-check, not just summarize
2. **Arbitrate** receives the critique as input, so the final verdict explicitly addresses disagreements
3. If experts unanimously agree, the critique identifies this (increasing confidence)
4. If experts disagree (e.g., Sentinel says SAFE, Watchdog says UNSAFE), the critique surfaces this and the arbitration must resolve it with reasoning

### Data Structures

```python
@dataclass
class CritiqueReport:
    """Cross-expert comparison produced by the critique phase."""
    agreements: list[str]              # "All 3 experts flagged hardcoded secrets"
    disagreements: list[str]           # "Sentinel rates auth as high-risk, Guardian as medium"
    coverage_gaps: list[str]           # "No expert analyzed the Dockerfile"
    severity_conflicts: list[dict]     # Specific findings rated differently
    consensus_level: str               # "unanimous" | "majority" | "split"

@dataclass  
class CouncilVerdict:
    """Final synthesized verdict from the council."""
    verdict: str                       # "APPROVE" | "REVIEW" | "REJECT"
    confidence: float                  # 0.0 - 1.0
    consensus_level: str               # "unanimous" | "majority" | "split"
    executive_summary: str             # 3-5 sentences for non-technical reader
    key_findings: list[Finding]        # Top findings across all experts, deduplicated
    expert_verdicts: dict[str, str]    # {"sentinel": "SAFE", "watchdog": "UNSAFE", ...}
    reasoning: str                     # How the verdict was reached
    risk_score: float                  # Composite 0.0 - 10.0
    recommendations: list[str]        # Actionable next steps
    critique: CritiqueReport           # Full critique for transparency

class CouncilSynthesizer:
    def __init__(self, llm: LLMProvider):
        self.llm = llm
    
    async def synthesize(
        self,
        assessments: list[ExpertAssessment],
        progress_callback: ProgressCallback | None = None,
    ) -> CouncilVerdict:
        # Phase 1: Collect (already done — assessments param)
        
        # Phase 2: Critique
        critique = await self._run_critique(assessments)
        if progress_callback:
            progress_callback("critique:completed", "council", {
                "consensus": critique.consensus_level
            })
        
        # Phase 3: Arbitrate
        verdict = await self._run_arbitration(assessments, critique)
        if progress_callback:
            progress_callback("synthesis:completed", "council", {
                "verdict": verdict.verdict,
                "confidence": verdict.confidence,
            })
        
        return verdict
    
    async def _run_critique(self, assessments) -> CritiqueReport:
        prompt = self._build_critique_prompt(assessments)
        result = await self.llm.complete(
            messages=[
                Message(role="system", content=CRITIQUE_SYSTEM_PROMPT),
                Message(role="user", content=prompt),
            ],
            config=CompletionConfig(temperature=0.2, json_mode=True),
        )
        return self._parse_critique(result)
    
    async def _run_arbitration(self, assessments, critique) -> CouncilVerdict:
        prompt = self._build_arbitration_prompt(assessments, critique)
        result = await self.llm.complete(
            messages=[
                Message(role="system", content=ARBITRATION_SYSTEM_PROMPT),
                Message(role="user", content=prompt),
            ],
            config=CompletionConfig(temperature=0.2, json_mode=True),
        )
        return self._parse_verdict(result)
```

### Verdict Logic

```
REJECT:  Any expert says UNSAFE with high confidence AND critique confirms
         OR 2+ experts say UNSAFE
         OR any critical-severity finding confirmed by 2+ experts
         
REVIEW:  Mixed verdicts (some SAFE, some NEEDS_REVIEW)
         OR high-severity findings without critical
         OR single expert UNSAFE but others disagree
         
APPROVE: All experts SAFE or NEEDS_REVIEW with low-severity findings only
         AND no unresolved disagreements
```

The LLM synthesizer uses these as guidelines in its system prompt, but produces the actual verdict with natural language reasoning. The structured output includes both the verdict and the evidence chain.

---

## 5. SSE Progress Streaming Architecture

**Confidence: HIGH** — Well-established FastAPI pattern.

### Design: Event Bus with Async Queue Fan-Out

```python
import asyncio
import json
from dataclasses import dataclass, asdict
from typing import AsyncIterator

@dataclass
class SSEEvent:
    event_type: str     # "intake:progress", "expert:sentinel:started", etc.
    data: dict          # Arbitrary payload
    evaluation_id: str  # Which evaluation this belongs to


class EventBus:
    """In-process pub/sub for SSE events.
    
    Each SSE client subscribes with an asyncio.Queue.
    Pipeline stages publish events. The bus fans out to all subscribers.
    """
    
    def __init__(self):
        self._subscribers: dict[str, list[asyncio.Queue]] = {}  # eval_id → queues
    
    def subscribe(self, evaluation_id: str) -> asyncio.Queue:
        """Subscribe to events for an evaluation. Returns a Queue to read from."""
        queue: asyncio.Queue = asyncio.Queue()
        if evaluation_id not in self._subscribers:
            self._subscribers[evaluation_id] = []
        self._subscribers[evaluation_id].append(queue)
        return queue
    
    def unsubscribe(self, evaluation_id: str, queue: asyncio.Queue):
        """Remove a subscriber."""
        if evaluation_id in self._subscribers:
            self._subscribers[evaluation_id].remove(queue)
            if not self._subscribers[evaluation_id]:
                del self._subscribers[evaluation_id]
    
    async def publish(self, event: SSEEvent):
        """Publish an event to all subscribers of this evaluation."""
        queues = self._subscribers.get(event.evaluation_id, [])
        for queue in queues:
            await queue.put(event)
    
    async def publish_complete(self, evaluation_id: str):
        """Signal that the evaluation is done. Subscribers should close."""
        await self.publish(SSEEvent(
            event_type="evaluation:complete",
            data={},
            evaluation_id=evaluation_id,
        ))
```

### SSE Endpoint

```python
from starlette.responses import StreamingResponse

@router.get("/api/evaluations/{eval_id}/stream")
async def stream_progress(eval_id: str, event_bus: EventBus = Depends(get_event_bus)):
    queue = event_bus.subscribe(eval_id)
    
    async def event_generator():
        try:
            while True:
                event = await asyncio.wait_for(queue.get(), timeout=30)
                yield f"event: {event.event_type}\n"
                yield f"data: {json.dumps(event.data)}\n\n"
                
                if event.event_type == "evaluation:complete":
                    break
        except asyncio.TimeoutError:
            # Send keepalive comment to prevent connection timeout
            yield ": keepalive\n\n"
        finally:
            event_bus.unsubscribe(eval_id, queue)
    
    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no",  # Disable nginx buffering
        },
    )
```

### Event Types

| Event | When | Data |
|-------|------|------|
| `evaluation:started` | Evaluation kicks off | `{evaluation_id}` |
| `intake:started` | Repo cloning begins | `{repo_url}` |
| `intake:progress` | Cloning/parsing progress | `{step, detail}` |
| `intake:completed` | Intake finished | `{file_count, total_lines}` |
| `expert:started` | Expert begins analysis | `{expert_name, model}` |
| `expert:progress` | Expert partial progress | `{expert_name, step}` |
| `expert:completed` | Expert finished | `{expert_name, verdict, findings_count, summary}` |
| `expert:failed` | Expert errored | `{expert_name, error}` |
| `critique:started` | Cross-expert critique begins | `{}` |
| `critique:completed` | Critique done | `{consensus_level}` |
| `synthesis:started` | Final arbitration begins | `{}` |
| `synthesis:completed` | Final verdict produced | `{verdict, confidence}` |
| `report:generating` | Report being built | `{format}` |
| `evaluation:complete` | Everything done | `{verdict, report_url}` |

### Frontend SSE Consumption

```typescript
// hooks/useEvaluationStream.ts
function useEvaluationStream(evaluationId: string) {
  const [events, setEvents] = useState<EvalEvent[]>([]);
  const [status, setStatus] = useState<"connecting" | "streaming" | "complete">();

  useEffect(() => {
    const source = new EventSource(
      `${API_BASE}/api/evaluations/${evaluationId}/stream`
    );
    
    // Listen to all named events
    const eventTypes = [
      "intake:started", "intake:completed",
      "expert:started", "expert:completed",
      "critique:completed", "synthesis:completed",
      "evaluation:complete",
    ];
    
    for (const type of eventTypes) {
      source.addEventListener(type, (e) => {
        const data = JSON.parse(e.data);
        setEvents(prev => [...prev, { type, data, timestamp: Date.now() }]);
        if (type === "evaluation:complete") {
          setStatus("complete");
          source.close();
        }
      });
    }
    
    return () => source.close();
  }, [evaluationId]);

  return { events, status };
}
```

### Why Not WebSockets

SSE is strictly superior for this use case:
- **Unidirectional** — server pushes progress, client only reads (no client→server messages needed)
- **Auto-reconnection** built into `EventSource` browser API
- **Simpler** — no upgrade handshake, no ping/pong, no connection management
- **Works through proxies** better than WebSockets
- **Named events** map directly to our event type taxonomy

---

## 6. Intake Pipeline

**Confidence: HIGH** — Standard git + file parsing.

### Design

```python
@dataclass
class FileContent:
    path: str            # Relative path from repo root
    content: str         # File content (text only)
    language: str        # "python", "javascript", "yaml", etc.
    size_bytes: int
    line_count: int

@dataclass
class IntakeResult:
    repo_url: str
    repo_name: str
    file_tree: list[str]           # All file paths
    code_files: list[FileContent]  # Parsed code files
    config_files: list[FileContent]  # Config, .env.example, docker-compose, etc.
    readme_content: str | None
    metadata: dict                 # {language_breakdown, total_files, total_lines, etc.}
    clone_path: str                # Temp directory path


class IntakeService:
    async def process(self, repo_url: str, 
                      progress_callback=None) -> IntakeResult:
        # 1. Clone repo (shallow)
        clone_path = await self._clone_repo(repo_url)
        
        # 2. Walk file tree (skip .git, node_modules, __pycache__, venv, etc.)
        file_tree = self._walk_tree(clone_path)
        
        # 3. Read and classify files
        code_files, config_files = self._read_files(clone_path, file_tree)
        
        # 4. Build metadata
        metadata = self._build_metadata(code_files, config_files)
        
        return IntakeResult(...)
    
    async def _clone_repo(self, repo_url: str) -> str:
        """git clone --depth 1 --single-branch"""
        import tempfile, subprocess
        clone_dir = tempfile.mkdtemp(prefix="aegis-")
        proc = await asyncio.create_subprocess_exec(
            "git", "clone", "--depth", "1", "--single-branch", repo_url, clone_dir,
            stdout=subprocess.PIPE, stderr=subprocess.PIPE,
        )
        await proc.wait()
        return clone_dir
```

### File Size & Content Limits

Critical for LLM context window management:

| Limit | Value | Rationale |
|-------|-------|-----------|
| Max file size | 100 KB | Larger files are likely generated/vendor code |
| Max total context | 200 KB | Stay within ~50K token context budget |
| Skip patterns | `node_modules/`, `venv/`, `.git/`, `__pycache__/`, `*.min.js`, `*.lock` | Noise, not application code |
| Priority files | `*.py`, `*.js`, `*.ts`, `Dockerfile`, `docker-compose.*`, `*.yaml`, `*.toml`, `requirements.txt`, `package.json`, `.env.example` | Security-relevant files first |

Each expert module receives the full `IntakeResult` but selects relevant files for its domain (Sentinel cares about all code, Guardian prioritizes README/docs/config).

---

## 7. Monorepo Structure

**Confidence: HIGH** — Standard pattern for FastAPI + Next.js.

### Recommended Layout

```
aegis/
├── README.md                    # THE README — evaluator's entry point
├── docker-compose.yml           # One-command launch
├── .env.example                 # All configurable env vars with comments
├── Makefile                     # Convenience commands (make up, make dev, etc.)
│
├── backend/
│   ├── pyproject.toml           # Python project config (uv/pip)
│   ├── Dockerfile
│   ├── alembic.ini
│   └── src/
│       └── aegis/
│           ├── __init__.py
│           ├── main.py          # FastAPI app factory
│           ├── config.py        # Pydantic Settings (all env vars)
│           ├── dependencies.py  # FastAPI dependency injection
│           │
│           ├── api/             # FastAPI routers
│           │   ├── __init__.py
│           │   ├── evaluations.py   # POST/GET evaluations
│           │   ├── stream.py        # SSE endpoint
│           │   ├── reports.py       # Report download
│           │   └── health.py        # Health check
│           │
│           ├── llm/             # Multi-provider LLM abstraction
│           │   ├── __init__.py
│           │   ├── protocol.py      # LLMProvider Protocol + data types
│           │   ├── anthropic.py     # AnthropicProvider
│           │   ├── openai_compat.py # OpenAICompatibleProvider
│           │   ├── mock.py          # MockProvider
│           │   └── registry.py      # ProviderRegistry + auto-detection
│           │
│           ├── intake/          # Repository cloning + parsing
│           │   ├── __init__.py
│           │   ├── service.py       # IntakeService
│           │   ├── parser.py        # File classification + reading
│           │   └── types.py         # IntakeResult, FileContent
│           │
│           ├── experts/         # Expert modules
│           │   ├── __init__.py
│           │   ├── protocol.py      # ExpertModule Protocol + data types
│           │   ├── sentinel.py      # Sentinel: code & security
│           │   ├── watchdog.py      # Watchdog: adversarial & runtime
│           │   ├── guardian.py      # Guardian: governance & compliance
│           │   └── dispatch.py      # Parallel expert runner
│           │
│           ├── council/         # Synthesis pipeline
│           │   ├── __init__.py
│           │   ├── synthesizer.py   # CouncilSynthesizer
│           │   ├── prompts.py       # Critique + arbitration prompts
│           │   └── types.py         # CritiqueReport, CouncilVerdict
│           │
│           ├── reports/         # Report generation
│           │   ├── __init__.py
│           │   ├── generator.py     # ReportGenerator
│           │   ├── pdf.py           # WeasyPrint PDF renderer
│           │   └── templates/       # Jinja2 HTML templates
│           │       ├── base.html
│           │       ├── executive_summary.html
│           │       └── technical_detail.html
│           │
│           ├── events/          # SSE event bus
│           │   ├── __init__.py
│           │   └── bus.py           # EventBus class
│           │
│           └── db/              # Database
│               ├── __init__.py
│               ├── models.py        # SQLAlchemy models
│               ├── session.py       # Async session factory
│               └── migrations/      # Alembic migrations
│                   └── versions/
│
├── frontend/
│   ├── package.json
│   ├── Dockerfile
│   ├── next.config.ts
│   ├── tsconfig.json
│   ├── tailwind.config.ts
│   └── src/
│       ├── app/
│       │   ├── layout.tsx
│       │   ├── page.tsx             # Landing / submit page
│       │   └── evaluations/
│       │       └── [id]/
│       │           └── page.tsx     # Live progress + results
│       ├── components/
│       │   ├── ui/                  # Shared UI primitives
│       │   ├── SubmitForm.tsx
│       │   ├── ProgressTracker.tsx
│       │   ├── ExpertCard.tsx
│       │   ├── VerdictBanner.tsx
│       │   ├── FindingsTable.tsx
│       │   └── ReportDownload.tsx
│       ├── hooks/
│       │   ├── useEvaluationStream.ts  # SSE hook
│       │   └── useApi.ts
│       └── lib/
│           ├── types.ts             # Shared TypeScript types
│           ├── api.ts               # API client
│           └── constants.ts
│
├── data/                        # Static data files
│   └── mock_responses/          # Mock LLM responses for MOCK_MODE
│       ├── sentinel_mock.json
│       ├── watchdog_mock.json
│       └── guardian_mock.json
│
└── tests/
    ├── conftest.py
    ├── test_llm_providers.py
    ├── test_intake.py
    ├── test_experts.py
    ├── test_council.py
    └── test_api.py
```

### Why This Layout

| Decision | Rationale |
|----------|-----------|
| `backend/src/aegis/` nested layout | Proper Python package; importable as `from aegis.llm import ...` |
| `llm/` as its own package | Clean boundary; every module depends on it but it depends on nothing |
| `experts/` with one file per expert | Each expert is 100-200 lines (system prompt + prompt builder + parser); separate files prevent merge conflicts |
| `council/` separate from `experts/` | Council has different concerns (synthesis, not analysis); different build phase |
| `events/` as a service | Decouples progress tracking from business logic; any component can emit events |
| `data/mock_responses/` at root | Shared between backend tests and MOCK_MODE; not buried in backend |
| `tests/` at root level | Quick to run; not nested deeply |

### Shared Types Strategy

**Do NOT create a shared types package.** The backend is Python, the frontend is TypeScript — they can't share code directly. Instead:

1. **Backend defines the canonical types** via Pydantic models in `api/` schemas
2. **FastAPI auto-generates OpenAPI spec** from these models
3. **Frontend types are manually authored** in `lib/types.ts` matching the API spec
4. For a 6-day timeline, manual TypeScript types are faster than setting up code generation

If types drift, the SSE event payloads will fail to parse on the frontend — a fast, obvious failure mode.

---

## 8. Config Management

**Confidence: HIGH** — Pydantic Settings is the standard FastAPI approach.

### Design: Single Settings Class with Hierarchical Resolution

```python
from pydantic_settings import BaseSettings
from pydantic import Field

class Settings(BaseSettings):
    """All configuration via env vars or .env file."""
    
    # ── Application ──────────────────────────────────────────────
    app_name: str = "AEGIS"
    debug: bool = False
    host: str = "0.0.0.0"
    port: int = 8000
    
    # ── Database ─────────────────────────────────────────────────
    database_url: str = "sqlite+aiosqlite:///./aegis.db"
    
    # ── LLM API Keys ────────────────────────────────────────────
    anthropic_api_key: str | None = None
    openai_api_key: str | None = None
    github_token: str | None = None
    
    # ── Custom Endpoints ─────────────────────────────────────────
    ollama_base_url: str | None = None
    custom_llm_base_url: str | None = None
    custom_llm_api_key: str | None = None
    
    # ── Per-Agent Model Config ───────────────────────────────────
    # Format: "provider:model" e.g., "anthropic:claude-sonnet-4-20250514"
    sentinel_model: str | None = None
    watchdog_model: str | None = None
    guardian_model: str | None = None
    synthesizer_model: str | None = None
    default_model: str | None = None
    
    # ── Mock Mode ────────────────────────────────────────────────
    mock_mode: bool = Field(default=False, alias="MOCK_MODE")
    
    # ── Analysis Config ──────────────────────────────────────────
    max_file_size_kb: int = 100
    max_total_context_kb: int = 200
    expert_timeout_seconds: int = 120
    
    # ── Report Config ────────────────────────────────────────────
    reports_dir: str = "./reports"
    
    model_config = {
        "env_file": ".env",
        "env_file_encoding": "utf-8",
        "extra": "ignore",
    }
```

### .env.example

```bash
# ═══════════════════════════════════════════════════════════════════
# AEGIS Configuration
# Copy to .env and fill in your values
# ═══════════════════════════════════════════════════════════════════

# ── LLM API Keys (at least one required, or use MOCK_MODE) ──────
ANTHROPIC_API_KEY=           # Claude models
OPENAI_API_KEY=              # GPT models
GITHUB_TOKEN=                # GitHub Models (free tier)

# ── Custom LLM Endpoints (optional) ─────────────────────────────
# OLLAMA_BASE_URL=http://localhost:11434/v1    # Local Ollama
# CUSTOM_LLM_BASE_URL=                         # Any OpenAI-compatible endpoint
# CUSTOM_LLM_API_KEY=                          # API key for custom endpoint

# ── Per-Agent Model Selection (optional) ─────────────────────────
# Format: provider:model
# Omit to use DEFAULT_MODEL or auto-detect from available keys
# SENTINEL_MODEL=openai:gpt-4o
# WATCHDOG_MODEL=anthropic:claude-sonnet-4-20250514
# GUARDIAN_MODEL=github:meta-llama-3.1-70b-instruct
# SYNTHESIZER_MODEL=anthropic:claude-sonnet-4-20250514
# DEFAULT_MODEL=anthropic:claude-sonnet-4-20250514

# ── Mock Mode ────────────────────────────────────────────────────
# Set to 1 to run without any API keys (returns mock analysis)
# MOCK_MODE=1

# ── Application ──────────────────────────────────────────────────
# DEBUG=false
# DATABASE_URL=sqlite+aiosqlite:///./aegis.db
```

### Resolution Order

For any given agent (e.g., Sentinel):

```
1. SENTINEL_MODEL env var set?
   → Parse "provider:model", create that specific provider
   
2. DEFAULT_MODEL env var set?
   → Parse "provider:model", create that provider
   
3. Auto-detect from available keys:
   → ANTHROPIC_API_KEY present? → Use anthropic:claude-sonnet-4-20250514
   → OPENAI_API_KEY present? → Use openai:gpt-4o
   → GITHUB_TOKEN present? → Use github:gpt-4o  
   → OLLAMA_BASE_URL present? → Use ollama:llama3.1
   
4. MOCK_MODE=1?
   → Use MockProvider
   
5. None available → Error on startup with clear message
```

---

## 9. Database Schema (SQLite)

**Confidence: HIGH** — Simplified from the original PostgreSQL design.

```python
# db/models.py
from sqlalchemy import Column, String, Float, Integer, Text, Boolean, DateTime, JSON
from sqlalchemy.orm import DeclarativeBase
from datetime import datetime
import uuid

class Base(DeclarativeBase):
    pass

class Evaluation(Base):
    __tablename__ = "evaluations"
    
    id = Column(String, primary_key=True, default=lambda: str(uuid.uuid4()))
    repo_url = Column(String, nullable=False)
    repo_name = Column(String)
    status = Column(String, default="pending")  # pending|intake|analyzing|synthesizing|complete|failed
    
    # Final verdict
    verdict = Column(String)            # APPROVE | REVIEW | REJECT
    confidence = Column(Float)
    risk_score = Column(Float)
    consensus_level = Column(String)    # unanimous | majority | split
    executive_summary = Column(Text)
    
    # Per-expert results stored as JSON
    sentinel_assessment = Column(JSON)
    watchdog_assessment = Column(JSON)
    guardian_assessment = Column(JSON)
    critique_report = Column(JSON)
    council_verdict = Column(JSON)      # Full verdict with reasoning
    
    # Metadata
    intake_metadata = Column(JSON)      # File counts, language breakdown, etc.
    models_used = Column(JSON)          # Which model each agent used
    
    # Timing
    created_at = Column(DateTime, default=datetime.utcnow)
    started_at = Column(DateTime)
    completed_at = Column(DateTime)
    duration_seconds = Column(Float)
    
    # Report paths
    report_pdf_path = Column(String)
    report_json_path = Column(String)
```

### Why Single Table with JSON Columns

For a solo-developer 6-day build with SQLite:
- **One table is queryable.** `SELECT * FROM evaluations WHERE verdict = 'REJECT'` just works.
- **JSON columns store the complex nested data** (assessments, findings, critique). SQLite supports JSON functions for querying if needed.
- **No joins needed** for the primary use case (view one evaluation's full results).
- **Migration is trivial** — one table to manage.

This is NOT the right design for a production multi-tenant system, but it's perfect for a solo-evaluator tool with a 6-day deadline.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Synchronous Evaluation in Request Handler
**What:** Running the full evaluation pipeline inside the POST handler, making the client wait 2-5 minutes for a response.
**Why bad:** HTTP timeouts, no progress visibility, terrible UX.
**Instead:** POST creates the evaluation record and spawns a `BackgroundTask`. Client polls via SSE stream.

```python
@router.post("/api/evaluations")
async def create_evaluation(
    request: EvaluationRequest,
    background_tasks: BackgroundTasks,
):
    evaluation = await create_evaluation_record(request.repo_url)
    background_tasks.add_task(run_evaluation_pipeline, evaluation.id)
    return {"evaluation_id": evaluation.id, "status": "pending"}
```

### Anti-Pattern 2: Expert Modules Sharing State
**What:** Experts writing to shared dictionaries, global variables, or the same database rows during analysis.
**Why bad:** Race conditions, non-deterministic results, impossible to debug.
**Instead:** Each expert receives an immutable `IntakeResult` and returns a new `ExpertAssessment`. No shared mutable state. The council synthesizer is the only component that reads multiple assessments.

### Anti-Pattern 3: Hardcoding LLM Prompts in Business Logic
**What:** System prompts and analysis prompts scattered through expert module code.
**Why bad:** Prompt iteration is the #1 tuning activity; buried prompts are hard to find and test.
**Instead:** Prompts live in dedicated files or constants modules. Each expert module has a `prompts.py` or stores prompts as module-level constants at the top of the file.

### Anti-Pattern 4: Catching All Exceptions Silently in Expert Modules
**What:** `except Exception: pass` or swallowing errors to avoid crashes.
**Why bad:** A failing expert produces no output, and no one knows why. The council can't account for it.
**Instead:** Let exceptions propagate. `asyncio.gather(return_exceptions=True)` captures them. The council explicitly notes "Sentinel failed: [error]" in its synthesis.

### Anti-Pattern 5: Building PDF Reports Before Getting the Architecture Right
**What:** Starting with WeasyPrint/Jinja2 PDF templating before the data pipeline works.
**Why bad:** Report format changes every time the data shape changes. WeasyPrint has system-level dependencies (cairo, pango) that eat time.
**Instead:** Build JSON output first. The JSON report IS the report for v1. PDF is a stretch goal — the evaluator (Claude Sonnet) can read JSON. Add PDF only if time permits.

---

## Scalability Considerations

| Concern | At 1 user (competition) | At 10 users | At 100+ users |
|---------|------------------------|-------------|---------------|
| **Database** | SQLite — perfect | SQLite still fine (WAL mode) | Migrate to PostgreSQL |
| **Concurrency** | Single eval at a time | Queue with `asyncio.Semaphore(3)` | Celery + Redis task queue |
| **LLM Rate Limits** | Not an issue | Per-provider rate limiting | Token bucket + retry with backoff |
| **File Storage** | Local filesystem | Local filesystem | S3/MinIO object storage |
| **Auth** | None needed | API key per user | JWT + user accounts |

---

## Patterns to Follow

### Pattern 1: Protocol-Based Dependency Injection
**What:** Define interfaces as Python Protocols, inject concrete implementations via FastAPI's dependency system.
**When:** Always — for LLM providers, expert modules, services.

```python
# In dependencies.py
from functools import lru_cache

@lru_cache
def get_settings() -> Settings:
    return Settings()

@lru_cache  
def get_provider_registry() -> ProviderRegistry:
    return ProviderRegistry(get_settings())

@lru_cache
def get_event_bus() -> EventBus:
    return EventBus()

def get_evaluation_service(
    registry: ProviderRegistry = Depends(get_provider_registry),
    event_bus: EventBus = Depends(get_event_bus),
) -> EvaluationService:
    return EvaluationService(registry, event_bus)
```

### Pattern 2: Background Task for Long-Running Pipeline
**What:** Use FastAPI's `BackgroundTasks` to spawn the evaluation pipeline.
**When:** Always for the main evaluation flow.

```python
async def run_evaluation_pipeline(evaluation_id: str):
    """The main pipeline — runs as a background task."""
    try:
        # Update status
        await update_status(evaluation_id, "intake")
        
        # 1. Intake
        intake = await intake_service.process(repo_url)
        await event_bus.publish(SSEEvent("intake:completed", ...))
        
        # 2. Expert analysis (parallel)
        await update_status(evaluation_id, "analyzing")
        assessments = await run_experts(intake, experts)
        
        # 3. Council synthesis
        await update_status(evaluation_id, "synthesizing")
        verdict = await council.synthesize(assessments)
        
        # 4. Report generation
        report = await report_generator.generate(verdict, assessments)
        
        # 5. Save results
        await save_results(evaluation_id, assessments, verdict, report)
        await update_status(evaluation_id, "complete")
        
    except Exception as e:
        await update_status(evaluation_id, "failed")
        await event_bus.publish(SSEEvent("evaluation:error", {"error": str(e)}))
```

### Pattern 3: Structured JSON LLM Output with Fallback Parsing
**What:** Request JSON mode from the LLM, but have fallback parsing if the response isn't valid JSON.
**When:** Every LLM call that expects structured output.

```python
import json

async def call_llm_structured(
    llm: LLMProvider,
    messages: list[Message],
    expected_keys: list[str],
) -> dict:
    """Call LLM with JSON mode, with fallback extraction."""
    result = await llm.complete(
        messages,
        config=CompletionConfig(json_mode=True, temperature=0.2),
    )
    
    try:
        parsed = json.loads(result.content)
        # Validate expected keys exist
        for key in expected_keys:
            if key not in parsed:
                raise ValueError(f"Missing key: {key}")
        return parsed
    except (json.JSONDecodeError, ValueError):
        # Fallback: try to extract JSON from markdown code blocks
        import re
        match = re.search(r'```(?:json)?\s*(\{.*?\})\s*```', result.content, re.DOTALL)
        if match:
            return json.loads(match.group(1))
        raise
```

---

## Suggested Build Order

Based on dependency analysis, the recommended implementation order:

```
Phase 1: Foundation (Day 1-2)
├── 1. Settings / Config (everything depends on this)
├── 2. LLM abstraction layer + MockProvider (experts depend on this)
├── 3. Database models + session (persistence layer)
├── 4. Event Bus skeleton (SSE infrastructure)
└── 5. FastAPI app shell + health endpoint

Phase 2: Core Pipeline (Day 2-3)
├── 6. Intake service (clone + parse)
├── 7. Expert module protocol + Sentinel (first real expert)
├── 8. API: POST /evaluations + background task wiring
├── 9. SSE streaming endpoint
└── 10. Integration: intake → sentinel → save to DB

Phase 3: Full Expert Panel (Day 3-4)
├── 11. Watchdog expert module
├── 12. Guardian expert module
├── 13. Parallel dispatch (asyncio.gather for all 3)
└── 14. Test with VeriMedia repo

Phase 4: Council & Synthesis (Day 4)
├── 15. Council critique phase
├── 16. Council arbitration phase
├── 17. Full pipeline: intake → 3 experts → council → verdict
└── 18. JSON report generation

Phase 5: Frontend (Day 4-5)
├── 19. Submit form (GitHub URL input)
├── 20. SSE progress tracker (live updates)
├── 21. Results page (verdict + per-expert details)
└── 22. Reuse design patterns from Project-Aegis demo

Phase 6: Polish & Deploy (Day 5-6)
├── 23. Docker Compose (backend + frontend)
├── 24. PDF report generation (stretch goal)
├── 25. README (bulletproof evaluator guide)
└── 26. Test full flow on clean machine
```

### Critical Path

The **critical path** is: Config → LLM Layer → One Expert → API → SSE → Frontend Submit+Progress. Everything else can be built incrementally around this spine. If you have a working single-expert evaluation with live progress by end of Day 2, you're on track.

### Dependency Graph

```
Settings ──────► LLM Layer ──────► Expert Modules ──► Expert Dispatch
    │                │                                      │
    │                │                                      ▼
    ▼                ▼                              Council Synthesizer
  Database       Event Bus                                  │
    │                │                                      ▼
    ▼                ▼                              Report Generator
  API Routes ◄── SSE Endpoint                              │
    │                                                       │
    ▼                                                       ▼
  Frontend ◄──── evaluations/{id}/stream ◄──── Background Pipeline
```

**No circular dependencies.** Every arrow points one direction. The LLM layer is the foundational dependency — build and test it first.

---

## Sources

- FastAPI documentation: BackgroundTasks, StreamingResponse, dependency injection (HIGH confidence — standard framework features)
- Anthropic Python SDK: async client, Messages API (HIGH confidence — well-documented)
- OpenAI Python SDK: async client, Chat Completions API, base_url parameterization (HIGH confidence)
- GitHub Models documentation: OpenAI-compatible endpoint at `models.inference.ai.azure.com` (MEDIUM confidence — from training data, verify current endpoint)
- Python asyncio documentation: `asyncio.gather`, `return_exceptions`, `wait_for` (HIGH confidence)
- SQLAlchemy 2.0: async session, declarative models (HIGH confidence)
- Pydantic Settings: env var parsing, .env file support (HIGH confidence)
- SSE (Server-Sent Events): W3C spec, `EventSource` browser API (HIGH confidence)
- Project-Aegis frontend demo: existing type definitions, simulation hook patterns (HIGH confidence — read from codebase)
- AEGIS design document (docs/plans/2026-03-07): original architecture vision (HIGH confidence — read from codebase)
