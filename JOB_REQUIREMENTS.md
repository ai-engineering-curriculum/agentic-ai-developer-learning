# Job Requirements — Agentic AI Developer

**Role level:** 20 (entry rung, Agentic track)
**Track:** `agentic-ai-developer-learning`
**Research window:** 2026-09-02 → 2026-12-01 (last 90 days)
**Today:** 2026-12-01
**Previous cycle:** 2026-11 (see `git log` for the superseded file)

This file maps verbatim requirements from current Agentic AI Developer / AI Engineer / LLM Application Developer / Generative AI Developer / Applied AI Developer / AI Application Engineer job postings to the existing curriculum. Raw normalized data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the strictly-additive proposal lives in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Summary

- Fresh postings sampled this cycle: **25** entry-to-mid, observed live on 2026-12-01, plus **6** senior/staff/principal postings retained as reinforcing evidence only. Zero employer overlap with the Nov 2026 denominator — third consecutive cycle of fully independent employer samples.
- **Proposed delta this cycle: 0 modules, 0 exercises, 0 projects.** Three themes crossed or regained the ≥30% threshold: **T14 Guardrails/prompt-injection (24% → 32%)**, **T15 Observability (28% → 40%)**, and **T16 Cost/latency (12% → 36%)**; a fourth, **T13 Docker (28% → 40%)**, newly crossed but is unambiguously owned at level 20 by `mod-106/06`. **T05 Structured output (16% → 28%)** climbed sharply but remains BELOW 30%. None of the crossing themes survives all three continuity-bias preconditions at level 20; see the Delta recommendation section for the specific rejection reason per theme.
- Between the Nov and Dec cycles, **mod-107-streaming-async-and-orchestration**, **mod-108-model-selection-cost-and-prompt-caching**, and **mod-109-minimal-eval-and-regression-checks** shipped. The coverage mapping in this file reflects the post-shipment state; three themes (T11 Eval, T16 Cost/latency, T17 Streaming) now have concrete module ownership they lacked in the Nov file.
- The 2026-10 cycle's proposed exercise (`mod-106-llm-app-deployment` / `exercise-04` Prompt-injection awareness) **remains unmerged after four cycles**. This cycle's T14 climb back above 30% reinforces the Oct proposal's framing without adding a duplicate.
- Sub-threshold / watch-list signals for next cycle: **T15 Observability** (40%, cycle 1 of a renewed 3-consecutive-cycle count after Nov dip) is now the strongest promotion candidate; **T05 Structured output** (28%, climbing but fully covered already); **T18 MCP** level-20 share (12%, unchanged); **T19 Multi-agent orchestration** dropped sharply (32% → 16%) as the pattern moved into senior/staff/principal postings.

## Methodology

- Sources: `job-boards.greenhouse.io` (direct WebFetch, primary), `jobs.lever.co` + `jobs.eu.lever.co` (direct WebFetch), `builtin.com` (direct WebFetch), WebSearch across title variants scoped to 2026-Q3/Q4. Ashby (`jobs.ashbyhq.com`) was excluded because it renders client-side and WebFetch gets a title-only shell.
- Per-posting capture: employer, verbatim title, URL, `date_observed` (2026-12-01), `date_posted` (`est:2026-Q3/Q4` or `est:2026-Q4` when the fetched body did not expose an exact date), location, seniority, and 5–10 verbatim technical requirement quotes.
- Frequency = distinct in-scope postings citing the theme ÷ 25 in-scope postings.
- In-scope filter: entry-to-mid altitude. Postings with explicit **Senior / Staff / Principal / Lead / Architect** modifiers in the title are excluded from the denominator (they inherit upward). Six senior/staff/principal postings are retained as **reinforcing** evidence only; they are NOT counted in any frequency. Edge cases: p307 BLEN asks for '5+ years' but title is 'AI Engineer' (no senior modifier) — kept in the denominator per the title-based rule; p405 Schonfeld is listed as 'AI Engineer (Junior/Senior)' — the junior half is in-scope; p406 WITHIN 'Member of Technical Staff' is a common title for small-startup entry-mid roles — content classification wins.
- Overlap with the 2026-11 denominator: **zero**. All 25 postings this cycle are distinct employers from the 25 captured in Nov. Third consecutive cycle (Oct → Nov → Dec) of fully independent employer samples. This gives maximally independent evidence that the structural shape of entry-to-mid Agentic-AI-Developer hiring has only shifted meaningfully in Dec on four themes (T05, T14, T15, T16) — none of which warrants a level-20 addition.
- Source caveats: no captured posting exposed a visible `date_posted` on the fetched body (all flagged `est:2026-Q3/Q4` or `est:2026-Q4`). All listings were observed live on 2026-12-01. Many Greenhouse employer-landing pages returned an index instead of the per-job body and were dropped (see `.aicg/job-requirements.json` → `sample.exclusion_summary`).

## Requirement themes → curriculum ownership

Every requirement observed, its in-scope frequency, the role that owns it per the level hierarchy, and the curriculum coverage path. Frequencies ≥30% are **bolded** — those are the themes the continuity-bias rule treats as load-bearing. The `Δ vs 2026-11` column shows the point-change from the previous cycle (same methodology, same N=25 denominator).

| # | Theme | Freq | Δ vs 2026-11 | Owner role | Coverage |
|---|---|---|---|---|---|
| T01 | Python + software-engineering habits (Git, testing, packaging, HTTP/JSON, async) | **92%** | +2pp | `agentic-ai-developer` (prerequisite tier) | [`PREREQUISITES.md`](PREREQUISITES.md) — assumed at entry; not re-taught |
| T02 | LLM APIs (OpenAI, Anthropic, Google/Gemini, Azure OpenAI, Bedrock, Mistral, xAI) — tokens, context, streaming, cost, errors, retries | **88%** | +8pp | `agentic-ai-developer` | [`mod-101-llm-fundamentals`](lessons/mod-101-llm-fundamentals) — 8 chapters + 3 exercises |
| T03 | Prompt engineering (system prompts, few-shot, chain-of-thought, context management, context engineering) | **60%** | +4pp | `agentic-ai-developer` | [`mod-102-prompt-engineering`](lessons/mod-102-prompt-engineering) — 7 chapters + 3 exercises |
| T04 | Tool / function calling (define tools, call/result loop, when-to-call, malformed args) | **56%** | ±0pp | `agentic-ai-developer` | [`mod-103-tool-and-function-calling`](lessons/mod-103-tool-and-function-calling) — 6 chapters + 3 exercises |
| T05 | Structured output (JSON mode, schema-constrained, Pydantic / JSON Schema validation) | 28% | +12pp | `agentic-ai-developer` | [`mod-102-prompt-engineering/exercises/exercise-02-structured-json-output.md`](lessons/mod-102-prompt-engineering/exercises/exercise-02-structured-json-output.md), [`exercise-03-output-validation.md`](lessons/mod-102-prompt-engineering/exercises/exercise-03-output-validation.md); Pydantic-validated requests in [`mod-106-llm-app-deployment/02-fastapi-and-input-validation.md`](lessons/mod-106-llm-app-deployment/02-fastapi-and-input-validation.md) |
| T06 | Retrieval-Augmented Generation (RAG) — embeddings, similarity search, chunking, indexing, grounded generation | **72%** | +12pp | `agentic-ai-developer` | [`mod-104-retrieval-basics`](lessons/mod-104-retrieval-basics) — 7 chapters + 3 exercises |
| T07 | Vector databases (Pinecone, Weaviate, Chroma, pgvector, FAISS, Milvus, Qdrant, Bedrock KB) | **40%** | −12pp | `agentic-ai-developer` (basics) → [`rag-engineer`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) (depth) | [`mod-104-retrieval-basics/03-similarity-search-and-indexes.md`](lessons/mod-104-retrieval-basics/03-similarity-search-and-indexes.md), [`exercise-01-embeddings-similarity.md`](lessons/mod-104-retrieval-basics/exercises/exercise-01-embeddings-similarity.md); rerankers / hybrid / GraphRAG deferred to `rag-engineer` |
| T08 | First agent (ReAct / reason-act loop, tool loop, retrieval-as-tool, conversation memory, agentic workflow) | **96%** | +20pp | `agentic-ai-developer` | [`mod-105-first-agent`](lessons/mod-105-first-agent) — 6 chapters + 3 exercises |
| T09 | Agent frameworks / SDKs — LangChain, LangGraph, LlamaIndex, CrewAI, PydanticAI, Google ADK, Semantic Kernel, strands-agents, OpenAI Agents SDK, Anthropic Claude Agent SDK, Microsoft Agent Framework, AutoGen (basic use) | **52%** | −4pp | `agentic-ai-developer` (awareness) → [`agentic-ai-engineer`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) (bake-off depth) | [`mod-105-first-agent/06-limits-of-a-single-agent.md`](lessons/mod-105-first-agent/06-limits-of-a-single-agent.md) handoff; framework/SDK bake-off owned by `agentic-ai-engineer` `mod-202-frameworks` |
| T10 | Deploy an LLM app behind an API (FastAPI, REST, containerization, secrets, structured logging, cost/usage guardrail) | **64%** | +24pp | `agentic-ai-developer` | [`mod-106-llm-app-deployment`](lessons/mod-106-llm-app-deployment) — 7 chapters + 3 exercises |
| T11 | Basic evaluation of LLM outputs (rubrics, offline benchmarks, retrieval quality, LLM-as-judge, golden sets, regression) | **64%** | +4pp | `agentic-ai-developer` (basics) → [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (program depth) | [`mod-102-prompt-engineering/07-iterating-with-evals.md`](lessons/mod-102-prompt-engineering/07-iterating-with-evals.md), [`mod-104-retrieval-basics/07-evaluating-retrieval-quality.md`](lessons/mod-104-retrieval-basics/07-evaluating-retrieval-quality.md), [`mod-109-minimal-eval-and-regression-checks`](lessons/mod-109-minimal-eval-and-regression-checks) *(shipped since Nov)*; judge-tier eval programs deferred to `ai-eval-engineer` |
| T12 | Cloud platform basics (AWS / Azure / GCP) for LLM app hosting | **52%** | ±0pp | `agentic-ai-developer` (basics) → ai-infra tracks (depth) | [`mod-106-llm-app-deployment`](lessons/mod-106-llm-app-deployment) covers Docker + local run; deep cloud is out-of-scope link-out |
| T13 | Docker / containerization (and Kubernetes mention) | **40%** | +12pp | `agentic-ai-developer` (Docker) → ai-infra tracks (Kubernetes depth) | [`mod-106-llm-app-deployment/06-containerizing-with-docker.md`](lessons/mod-106-llm-app-deployment/06-containerizing-with-docker.md); Kubernetes deferred to ai-infra tracks |
| T14 | Guardrails / prompt-injection defense / input+output filtering / hallucination mitigation | **32%** | +8pp (CROSSED BACK) | `agentic-ai-developer` (awareness) → `agentic-ai-engineer` `mod-206-guardrails-implementation` → `agentic-safety-engineer` | Awareness: [`mod-103/06-tool-errors-and-malformed-arguments.md`](lessons/mod-103-tool-and-function-calling/06-tool-errors-and-malformed-arguments.md) + [`mod-106/05-cost-and-usage-guardrails.md`](lessons/mod-106-llm-app-deployment/05-cost-and-usage-guardrails.md). The 2026-10 cycle's proposed `mod-106/exercise-04-prompt-injection-and-input-output-filtering` **remains unmerged** across four cycles — it is the designated hands-on home for T14 when it merges. GitLab (p116) explicitly lists prompt-injection defenses and data-leakage prevention as level-20 skills. |
| T15 | Observability / tracing (Langfuse, OpenTelemetry Gen-AI conventions, Datadog, LangSmith / Langtrace / AgentOps / Phoenix / Weave) for LLM apps | **40%** | **+12pp (CROSSED, cycle 1 of renewed 3-cycle count)** | `ai-eval-engineer` / `agentic-ai-engineer` `mod-205-evaluation-observability` | Awareness only via [`mod-106-llm-app-deployment/04-logging-llm-requests.md`](lessons/mod-106-llm-app-deployment/04-logging-llm-requests.md); depth link-out. See Delta recommendation for why promotion is deferred to 2027-02. |
| T16 | Cost / latency depth (prompt caching, token budgets, model routing, semantic caching, cost attribution) | **36%** | **+24pp (CROSSED, newly covered by mod-108)** | `agentic-ai-developer` (prompt caching + model selection) → `agentic-ai-engineer` `mod-207-productionizing-agents` (deep model routing / semantic caching) | [`mod-108-model-selection-cost-and-prompt-caching`](lessons/mod-108-model-selection-cost-and-prompt-caching) *(shipped since Nov)* + [`mod-101/07-cost-and-latency.md`](lessons/mod-101-llm-fundamentals/07-cost-and-latency.md) + [`mod-106/05-cost-and-usage-guardrails.md`](lessons/mod-106-llm-app-deployment/05-cost-and-usage-guardrails.md); deep model-routing / semantic-caching stays upstream |
| T17 | Streaming responses (SSE, WebSockets, chunked transfer, cancellation) + async / orchestration | 12% | +12pp | `agentic-ai-developer` | [`mod-101-llm-fundamentals/06-streaming-responses.md`](lessons/mod-101-llm-fundamentals/06-streaming-responses.md) + [`mod-107-streaming-async-and-orchestration`](lessons/mod-107-streaming-async-and-orchestration) *(shipped since Nov)* — over-covered relative to demand |
| T18 | Model Context Protocol (MCP) — server implementation AND client-side tool consumption | **32%** | ±0pp (L20 share: 12%, unchanged) | `agentic-ai-engineer` `mod-202-frameworks/exercise-04-mcp-tool-server` (depth) — level-20 share is "familiarity" only | Server-build depth stays upstream. Entry-tier awareness appropriately covered by editorial pointers in [`mod-103/06-tool-errors-and-malformed-arguments.md`](lessons/mod-103-tool-and-function-calling/06-tool-errors-and-malformed-arguments.md) and [`mod-105/06-limits-of-a-single-agent.md`](lessons/mod-105-first-agent/06-limits-of-a-single-agent.md) rather than a new exercise. |
| T19 | Multi-agent orchestration / planners / handoffs / sub-agents / A2A protocols | 16% | **−16pp (DROPPED BELOW)** | `agentic-ai-engineer` `mod-204-multi-agent-implementation` | Explicit handoff at [`mod-105-first-agent/06-limits-of-a-single-agent.md`](lessons/mod-105-first-agent/06-limits-of-a-single-agent.md); depth owned upstream. Multi-agent framing concentrated in senior/staff/principal postings this cycle. |
| T20 | Fine-tuning depth (SFT, LoRA, RLHF, DPO) | 16% | ±0pp | [`fine-tuning-engineer`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) | Out of scope. Link-out only. |
| T21 | AI-assisted developer tools (Cursor, Claude Code, Codex, Gemini CLI, GitHub Copilot) as workflow | 12% | −12pp | workflow / not-a-curriculum-topic | Not a curriculum-owned skill — a workflow signal. Dropped from 24% to 12% in-scope this cycle, though still ubiquitous in reinforcing senior/staff postings. |
| T22 | Human-in-the-loop / approval checkpoints | 8% | ±0pp | `agentic-ai-engineer` `mod-206-guardrails-implementation` (depth) | Below threshold. Awareness naturally sits inside the pending `mod-106 exercise-04`. |

## Posting evidence

Every posting below was observed live on **2026-12-01**. Denominator postings are entry-to-mid altitude; the six senior/staff/principal postings at the bottom are retained as **reinforcing** evidence only (not counted toward any frequency).

### In-scope postings (denominator = 25)

| # | Employer | Title | URL | Location | Seniority |
|---|---|---|---|---|---|
| p101 | Impiricus | AI Engineer | https://job-boards.greenhouse.io/impiricus/jobs/5427769008 | NY / ATL / Remote USA | mid |
| p102 | Sporty Group | Applied AI Engineer (LLM) | https://job-boards.greenhouse.io/sportygroup/jobs/5030656101 | EMEA | mid |
| p103 | Particle41 | AI Engineer | https://job-boards.greenhouse.io/particle41llc/jobs/5284201008 | USA - Remote | mid |
| p104 | BPD Healthcare | AI Engineer | https://job-boards.greenhouse.io/bpd/jobs/5386839008 | Boca Raton / Nashville / Remote | entry-mid |
| p105 | Implicit | AI Engineer (US-Based / Part-Time) | https://job-boards.greenhouse.io/implicit/jobs/8039713 | Remote / US-Based | mid |
| p106 | NewsBreak | Applied AI Engineer, Advertising Agents (New Grad) | https://job-boards.greenhouse.io/newsbreak/jobs/4700278006 | Mountain View, CA | entry |
| p107 | Figure | Associate AI Engineer | https://builtin.com/job/associate-ai-engineer/11580923 | Remote (USA) | entry |
| p108 | Auction.com | AI Application Engineer | https://builtin.com/job/ai-application-engineer/11653059 | Irvine, CA | mid |
| p109 | Flatworld Solutions | Agentic AI Engineer | https://builtin.com/job/agentic-ai-engineer/11892617 | Bengaluru, IN | entry |
| p110 | Capco | Junior AI Engineer | https://builtin.com/job/junior-ai-engineer/9299832 | Baltimore, MD | entry |
| p111 | 100ms | AI Engineer – AI Agents (Healthcare) | https://jobs.lever.co/100ms/4c9f19c7-4432-4394-ba93-167319c68adc | Bengaluru, IN | entry-mid |
| p112 | TribalScale | AI Engineer - Agent Infrastructure & AI Workflow | https://job-boards.greenhouse.io/tribalscale/jobs/4731215006 | Miami | mid |
| p113 | EvolutionIQ | AI Engineer (CCC Auto / Agentic) | https://job-boards.greenhouse.io/evolutioniq/jobs/6242824004 | Chicago / Remote | mid |
| p114 | TTEC Digital | Agentic AI Engineer (Google ADK) | https://jobs.lever.co/ttecdigital/17d3f799-6f51-47d1-bffc-79dd970a2577 | Manila (Remote) | entry-mid |
| p115 | Backblaze | AI Workflow Engineer \| LATAM | https://job-boards.greenhouse.io/backblaze/jobs/5287532008 | LatAm (Remote) | entry-mid |
| p116 | GitLab | Applied AI Engineer, Enterprise AI | https://job-boards.greenhouse.io/gitlab/jobs/8940982002 | Bangalore, IN | mid |
| p117 | Betsson Group | AI Engineer | https://job-boards.greenhouse.io/betsson/jobs/8161410 | Stockholm | mid |
| p118 | BLEN | AI Engineer | https://jobs.lever.co/blencorp/4b2e3689-9720-4785-b0fe-d09bd5325f74 | US (Remote) | mid |
| p119 | Samba TV | AI Product Engineer | https://jobs.lever.co/sambatv/a0a1f3cc-9b2e-4440-b5c1-45ea050cf0b1 | San Francisco | entry-mid |
| p120 | Quadcode | AI Engineer | https://jobs.eu.lever.co/quadcode/1898251f-ba5d-4dda-b069-ea0ca770b88b | Cyprus / Belarus | entry-mid |
| p121 | MaintainX | Applied AI Engineer | https://builtin.com/job/applied-ai-engineer/10773704 | Canada (Remote / Hybrid) | entry |
| p122 | Qualysoft | Python Developer – Generative AI / RAG (m/f/d) | https://jobs.lever.co/qualysoft/9d3399bb-9622-441d-8a89-5e4abe789f64 | Vienna, AT | mid |
| p123 | Schonfeld | AI Engineer (Junior/Senior) | https://job-boards.greenhouse.io/schonfeld/jobs/7843962 | New York, NY | entry-mid |
| p124 | WITHIN | Member of Technical Staff, AI | https://job-boards.greenhouse.io/agencywithin/jobs/5056863007 | Long Island City, NY | entry-mid |
| p125 | Wolters Kluwer | Enterprise Software Engineer (Artificial Intelligence) | https://builtin.com/job/enterprise-software-engineer-artificial-intelligence/10822737 | Chennai, IN | entry |

### Reinforcing postings (not in denominator — senior / staff / principal tier)

| # | Employer | Title | URL | Reason excluded |
|---|---|---|---|---|
| p201 | Extend | Senior AI Software Engineer, AI Enablement | https://job-boards.greenhouse.io/extend/jobs/6265688004 | Senior — inherits upward. Reinforces MCP connectors, A2A, agent harness selection, OTel instrumentation, credential scoping. |
| p202 | Basis Technologies | Staff Software Engineer, AI | https://jobs.lever.co/basis/edae0098-def4-4b91-b8a3-212244439120 | Staff — inherits upward. Reinforces MCP + A2A + AG-UI protocol integration, LangChain/Strands depth, Langfuse / LangSmith eval & observability strategy. |
| p203 | Maple | Staff AI Engineer | https://jobs.lever.co/getmaple/9afd7825-1bec-4b11-a5c4-34bdc377076c | Staff — inherits upward. Reinforces org-wide agent execution architecture, LangSmith / Langfuse telemetry standards, SLOs on quality/safety/cost/latency. |
| p204 | Amtech Software | Senior AI Engineer – Agentic Platform | https://job-boards.greenhouse.io/amtechsoftware/jobs/4387878009 | Senior — inherits upward. Reinforces MCP-described tools, LLM orchestration layer, approval gates, agent audit trails. |
| p205 | Shift Technology | Lead AI Engineer - ML/LLM Ops & Agentic AI | https://job-boards.greenhouse.io/shifttechnology/jobs/8044723003 | Lead — inherits upward. Reinforces LLMOps: eval harnesses, OTel tracing, token/cost governance, agent-vs-deterministic-code split. |
| p206 | Robots and Pencils | Principal AI Engineering Architect | https://job-boards.greenhouse.io/robotsandpencils/jobs/5373864008 | Principal — inherits upward. Reinforces Bedrock AgentCore, multi-agent orchestration, prompt-injection defense, token economics / caching / routing / quantization. |

### Representative quotes anchoring the shifts this cycle

**Theme T15 — Observability crossed 30% with a sharp +12pp jump (strongest promotion candidate on the watch list):**
> *"Build and maintain observability, dry-run safeguards, and offline/online evaluation pipelines."* — NewsBreak (p106)
> *"Provide shared evaluation and tracing hooks so Model Delivery can measure each pipeline stage ... Knowledge of observability tools like Datadog and log aggregation strategies."* — TribalScale (p112)
> *"Trace every model call and agent step so a recommendation can be reconstructed and audited."* — EvolutionIQ (p113)
> *"Deploy and manage agents in cloud environments with proper monitoring, error handling, and cost controls."* — Samba TV (p119)
> *"LLM observability / cost awareness, or experience with an eval platform."* — MaintainX (p121)
> *"Implementation of logging, monitoring, error handling and observability mechanisms."* — Qualysoft (p122)
> *"Build the evaluation and observability tooling that makes agents testable and safe to release ... Experience with observability tooling such as DataDog."* — Schonfeld (p123)
> *"Experience tracing and debugging behavior across model calls, application code, tools, and external systems ... Observability, model routing, latency management, and cost control for AI systems."* — WITHIN (p124)
> *"Support deployment, monitoring, and continuous improvement of AI applications in production environments."* — Wolters Kluwer (p125)

**Theme T16 — Cost/latency crossed 30% via +24pp jump (newly owned by mod-108 since Nov):**
> *"Compare internal models with existing providers through repeatable quality, latency and cost evaluations."* — Sporty Group (p102)
> *"Build evaluation suites for agent behaviour: task success rate, tool-selection accuracy, step count, cost per task."* — Flatworld Solutions (p109)
> *"Model selection and cost-performance trade-offs: developing judgment on when a smaller fine-tuned model outperforms a general-purpose large one."* — GitLab (p116)
> *"Optimize LLM costs and performance through prompt engineering, caching, and smart model selection."* — Samba TV (p119)
> *"Monitor and manage LLM cost, latency, and reliability trade-offs across pipelines."* — Quadcode (p120)
> *"Observability, model routing, latency management, and cost control for AI systems."* — WITHIN (p124)

**Theme T14 — Guardrails / prompt injection back above threshold (24% → 32%):**
> *"evaluation, guardrails, and hallucination checks — accuracy on domain data is non-negotiable ... data-governance and compliance controls in the AI layer (derived-insights-only, no PHI/PII exposure)."* — BPD Healthcare (p104)
> *"Establish appropriate permissions, audit trails, monitoring, and safeguards for AI-enabled processes."* — Auction.com (p108)
> *"Define and implement LLM performance metrics (e.g., correctness, latency, hallucination control, safety)."* — 100ms (p111)
> *"Design privacy and security in from the start: tenant isolation, least-privilege access."* — EvolutionIQ (p113)
> *"Design appropriate guardrails (input validation, output filtering, access controls, prompt injection defenses, and data leakage prevention)."* — GitLab (p116)
> *"Implement AI guardrails, evaluation frameworks, hallucination mitigation, and responsible AI practices."* — Wolters Kluwer (p125)

**Theme T18 — MCP held at 32% aggregate, level-20 "familiarity" share held at 12%:**

*Server-build (level-30 upstream — owned by agentic-ai-engineer mod-202):*
> *"Build generative-AI solutions (RAG, Agentic Workflows, MCP Servers, Conversation AI Agents)."* — Particle41 (p103)
> *"Develop Model Context Protocol (MCP) servers that expose client systems to agents in a secure, reusable way."* — Flatworld Solutions (p109)
> *"Experience with GenAI infrastructure: LLM integration, agent frameworks, MCP, semantic caching."* — TribalScale (p112)
> *"Hands-on experience building multi-agent systems or workflows and working with MCP servers."* — Quadcode (p120)
> *"Experience developing agentic AI applications, harnesses, MCP servers, and workflows ... the MCP server and gateway estate."* — Schonfeld (p123)

*Familiarity / client-side (level-20 share, 3/25 = 12% — identical to Nov):*
> *"Familiarity with Model Context Protocol (MCP) and integrating external tools seamlessly into LLM context windows."* — TTEC Digital (p114)
> *"Experience building context systems using RAG, Vector Stores and MCP."* — Betsson Group (p117)
> *"Working knowledge of the Model Context Protocol (MCP) — or demonstrated ability to pick it up quickly."* — BLEN (p118)

**Theme T19 — Multi-agent orchestration dropped 32% → 16% as pattern moved to senior tier:**

*Remaining in-scope (entry-to-mid):*
> *"Deep understanding of multi-agent orchestration patterns, state graph architectures, and deterministic routing."* — TTEC Digital (p114)
> *"Agentic architecture patterns: tool use, multi-agent orchestration, human-in-the-loop designs, guardrails, evaluation frameworks."* — GitLab (p116)
> *"Hands-on experience building multi-agent systems or workflows."* — Quadcode (p120)
> *"Experience building RAG, Agentic AI, and Multi-Agent applications."* — Wolters Kluwer (p125)

*Reinforcing senior/staff/principal (not in denominator):*
> *"Lead the design and evolution of the MCP servers, A2A integrations, and APIs that connect internal and external agents."* — Basis Technologies (p202, staff)
> *"Architect and ship production-grade multi-agent agentic AI systems, including agent orchestration, tool use, memory, and inter-agent communication patterns."* — Robots and Pencils (p206, principal)

**Theme T05 — Structured output climbing (16% → 28%, still below threshold):**
> *"Implement output validation, access controls, failure handling and fallback."* — Sporty Group (p102)
> *"Some hands-on experience with structured/schema-validated LLM outputs."* — NewsBreak (p106)
> *"LLM Tool Calling: Hands-on experience building applications with LLM tool/function calling and structured outputs."* — Flatworld Solutions (p109)
> *"Build solutions using LLMs, APIs, RAG, structured outputs, tool/function calling, and agentic workflows."* — Auction.com (p108)
> *"Comfort with prompt engineering, structured outputs (JSON mode, schemas), and tool/function calling."* — BLEN (p118)
> *"Understanding of context management, token limits, multi-turn conversations, tool calling, structured outputs, prompt design."* — WITHIN (p124)

## Out-of-scope requirements — link-outs

Requirements that appear in postings but belong to a peer or upward role per the ownership rule:

- **MCP server implementation depth** (T18) → [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) `mod-202-frameworks/exercise-04-mcp-tool-server`
- **Multi-agent orchestration depth** (T19), **agent-framework bake-off** (LangGraph / CrewAI / AutoGen / OpenAI Agents SDK / Anthropic Claude Agent SDK / Microsoft Agent Framework / Strands / Google ADK — depth), **deep guardrails** (T14 depth), **durable execution** (Temporal / Airflow), **deep cost/latency** (model routing / semantic caching — T16 depth) → [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning)
- **AI-application evaluation program depth** (trajectory eval, LLM-as-judge programs, OTel Gen-AI conventions, trace warehouses like Langfuse / Phoenix / Weave / Braintrust / LangSmith / Langtrace / AgentOps) (T15, T11 depth) → [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
- **RAG systems engineering depth** (rerankers, hybrid search, GraphRAG, agentic RAG) (T07 depth) → [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning)
- **Applied AI production integration** (feature flags, canary rollouts, incident response for LLM features) → [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)
- **Fine-tuning depth** (SFT, PEFT, RLHF, DPO) (T20) → [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning)
- **Deep prompt-injection defence, OWASP LLM Top 10 program, model extraction, LLM security** → `agentic-ai-engineer` `mod-206` → `agentic-safety-engineer` / `ai-infra-security`
- **Kubernetes / cloud platform depth** → `ai-infra-junior-engineer` / `ai-infra-mlops`

## Delta recommendation

**Zero additions this cycle.** Four themes crossed or regained the ≥30% threshold; none survives all three continuity-bias preconditions at level 20.

- **T05 Structured output (16% → 28%, +12pp; still below 30%):** Below threshold. Regardless of threshold, three existing exercises cover this: [`mod-102/exercise-02-structured-json-output.md`](lessons/mod-102-prompt-engineering/exercises/exercise-02-structured-json-output.md), [`mod-102/exercise-03-output-validation.md`](lessons/mod-102-prompt-engineering/exercises/exercise-03-output-validation.md), and [`mod-106/02-fastapi-and-input-validation.md`](lessons/mod-106-llm-app-deployment/02-fastapi-and-input-validation.md). Precondition (c) fails regardless.

- **T14 Guardrails / prompt-injection (24% → 32%, +8pp — crossed back):** Precondition (c) fails via a pending proposal, not via existing content. The 2026-10 cycle's proposed `mod-106/exercise-04-prompt-injection-and-input-output-filtering` **remains unmerged across four cycles**. A duplicate proposal this cycle would compound review backlog with no corresponding merge upside, consistent with the Nov cycle's stated reasoning. Appropriate action is reinforcing pressure on the pending proposal — the strongest standout quote this cycle is GitLab (p116) explicitly listing *"prompt injection defenses"* and *"data leakage prevention"* as level-20 skills. Merge the Oct proposal.

- **T15 Observability (28% → 40%, +12pp — crossed):** The strongest promotion candidate on the watch list. The 2026-11 watch rule said: *"T15 Observability — if ≥30% holds for a THIRD consecutive cycle, the awareness-only coverage in `mod-106/04` is no longer defensible; propose a `mod-106 exercise-05` (basic LLM-call trace with Langfuse / OTel Gen-AI conventions)."* Consecutive-cycle count: Oct 30% → Nov 28% (DIPPED BELOW THRESHOLD) → Dec 40%. The Nov dip broke consecutive counting. Dec is cycle 1 of a renewed count under that watch rule. If **both** Jan 2027 and Feb 2027 hold ≥30%, promotion to `mod-106 exercise-05` is warranted at that point — NOT this cycle. The signal strength and its alignment with the explicit watch rule mean this is the first exercise to propose if the signal persists.

- **T16 Cost / latency (12% → 36%, +24pp — crossed):** Precondition (c) fails via newly shipped content. [`mod-108-model-selection-cost-and-prompt-caching`](lessons/mod-108-model-selection-cost-and-prompt-caching) **SHIPPED between the Nov and Dec cycles** and directly covers prompt caching, token budgets, model selection, and cost-performance trade-offs at level 20. The Nov file classified T16 as "awareness only" because mod-108 was still being authored at the time; the Dec file correctly reflects the post-shipment state.

Secondary movements worth noting:
- **T13 Docker (28% → 40%, +12pp, newly above threshold):** Already owned at level 20 by [`mod-106/06-containerizing-with-docker.md`](lessons/mod-106-llm-app-deployment/06-containerizing-with-docker.md); Kubernetes stays upstream.
- **T10 Deploy (40% → 64%, +24pp):** Fully owned by [`mod-106`](lessons/mod-106-llm-app-deployment).
- **T08 First agent (76% → 96%, +20pp):** Fully owned by [`mod-105`](lessons/mod-105-first-agent).
- **T19 Multi-agent (32% → 16%, −16pp):** Pattern moved into senior/staff/principal postings; structural handoff at [`mod-105/06-limits-of-a-single-agent.md`](lessons/mod-105-first-agent/06-limits-of-a-single-agent.md) remains correct.
- **T21 AI-assisted dev tools (24% → 12%, −12pp):** Dropped from climbing-watch list; still not a curriculum-owned skill.

Watch list for the 2027-01 cycle:
- **T15 Observability** — cycle 2 of a renewed 3-consecutive-cycle count. If ≥30% holds in Jan AND in Feb, promote `mod-106 exercise-05` (basic LLM-call trace with Langfuse / OTel Gen-AI conventions).
- **T14 Guardrails** — the Oct-proposed `mod-106 exercise-04` is now **four cycles unmerged** with ≥24% signal in every cycle. Flag for human reviewer attention: this proposal has sustained evidence and needs a merge decision.
- **T05 Structured output** — climbing (16% → 28%); if it crosses 30% next cycle, the existing exercises remain correct coverage per the ownership rule — no action needed unless a market-wide expectation emerges beyond schema-constrained output + Pydantic validation.
- **T18 MCP level-20 share** — held at 12% for two consecutive cycles; promote to a `mod-103` exercise only if level-20 share climbs to ≥30% independently of server-build mentions.

See [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) for the (empty) delta.
