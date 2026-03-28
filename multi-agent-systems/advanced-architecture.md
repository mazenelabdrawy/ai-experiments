# Advanced Agentic System Architecture

> For PMs who need to design, spec, and evaluate complex agentic systems — not just use them.

---

## Beyond Simple Chains: When You Need Real Architecture

A simple LLM call is not an agentic system. A chain of two prompts is not an agentic system. You need real architecture when:

- The task requires **dynamic decision-making** (the next step depends on the output of the current step)
- The task requires **tool use** (reading databases, calling APIs, writing to systems)
- The task requires **memory** (context that persists across interactions or sessions)
- Multiple **specialized capabilities** need to work in coordination
- **Reliability and auditability** matter at the output level

---

## Core Architecture Patterns

### Pattern 1: Orchestrator-Worker

The most common pattern. One orchestrator plans and delegates; workers execute.

```
User Request
     │
     ▼
┌─────────────────┐
│  ORCHESTRATOR   │
│                 │
│  - Breaks task  │
│  - Routes work  │
│  - Assembles    │
│    final output │
└────────┬────────┘
         │
    ┌────┼────┐
    ▼    ▼    ▼
 Worker Worker Worker
 (spec) (exec) (review)
```

**Best for:** Multi-step tasks with predictable structure (document generation, analysis pipelines, pre-sales systems).

**PM design considerations:**
- The orchestrator needs clear delegation rules — ambiguity in routing produces unpredictable behavior
- Workers should be single-purpose — resist the urge to make workers "smart"
- Build retry logic at the orchestrator level, not inside workers

---

### Pattern 2: Planner-Executor with Reflection

Extends the orchestrator pattern with a reflection loop — the system evaluates its own output and iterates.

```
Input
  │
  ▼
PLANNER ──► EXECUTOR ──► REFLECTOR
  ▲                          │
  └──── (revise plan) ───────┘
                │
           (accept) ──► Output
```

**Best for:** Tasks where quality matters more than speed (research synthesis, complex analysis, content generation with high standards).

**When to use reflection:** When the first-pass output will frequently need revision, and the revision criteria are definable. If they're not definable, reflection loops produce circular behavior.

**PM design consideration:** Define a max iteration count. Without it, reflection loops can run indefinitely on edge cases — burning tokens and time with no convergence.

---

### Pattern 3: RAG-Augmented Agents (Retrieval-Augmented Generation)

Agents that can query a knowledge base before acting. The retrieval step grounds the agent in your specific data.

```
User Query
     │
     ▼
┌──────────────┐     ┌─────────────────┐
│    AGENT     │────►│  VECTOR STORE   │
│              │◄────│  (your data)    │
│  - Retrieves │     └─────────────────┘
│  - Reasons   │
│  - Responds  │
└──────────────┘
```

**Best for:** Enterprise knowledge assistants, support bots, internal documentation Q&A, any use case where the answer must come from your proprietary data, not the model's training.

**Critical design decisions:**
- **Chunking strategy** — how you split documents determines retrieval quality. Semantic chunking (by meaning) outperforms fixed-length chunking for most product use cases.
- **Retrieval threshold** — what confidence score triggers "I don't know" vs. a response? Answering with low-confidence retrieval is worse than not answering.
- **Hybrid search** — combine semantic (vector) search with keyword search. Semantic alone misses exact-match queries; keyword alone misses conceptual queries.
- **Re-ranking** — initial retrieval gives you candidates. A re-ranker scores them for the specific query. Always re-rank before presenting results to the model.

---

### Pattern 4: Memory-Augmented Agents

Agents with persistent memory — they accumulate context across sessions and users.

**Memory types to design for:**

| Memory Type | What It Stores | Persistence | Example |
|---|---|---|---|
| **Working memory** | Current session context | Session-scoped | "User mentioned their company is in logistics" |
| **Episodic memory** | Past interactions | User-scoped | "This user rejected ROI analyses, prefers narrative summaries" |
| **Semantic memory** | Facts about the domain | Global | "Odoo module X integrates with Y via Z API" |
| **Procedural memory** | How to do things | Global | "Standard format for a pre-sales brief" |

**PM design questions:**
- What should the agent remember across sessions? (Not everything — memory noise is real)
- Who controls memory? Can users view and delete their memory?
- How do you handle memory staleness? (A fact that was true 6 months ago may not be true today)
- What are the privacy implications of persistent memory for enterprise users?

---

### Pattern 5: Multi-Agent Debate / Consensus

Multiple agents with different "perspectives" or constraints evaluate the same problem and produce a consensus output.

```
Input
  │
  ├──► Agent A (optimistic framing)  ─┐
  ├──► Agent B (critical framing)    ─┼──► SYNTHESIZER ──► Output
  └──► Agent C (data-focused framing) ┘
```

**Best for:** High-stakes decisions, content that needs to balance multiple perspectives, risk assessment.

**PM consideration:** This pattern is expensive (3x the token cost). Reserve it for decisions where the cost of a bad output exceeds the cost of the extra computation.

---

## System Architecture Considerations

### State Management

Agentic systems need state. Design state explicitly:

```
Session State (ephemeral):
  - current_task
  - completed_steps
  - pending_steps
  - intermediate_outputs
  - error_log

User State (persistent):
  - preferences
  - history
  - permissions
  - memory_bank

System State (global):
  - tool_availability
  - rate_limits
  - model_versions
```

Never let agents infer state from conversation history alone. Explicit state makes systems debuggable.

---

### Tool Design Principles

Tools are how agents affect the world. Bad tool design is the most common source of agentic system failures.

**Rules for tool design:**

1. **One tool, one responsibility.** A `search_and_summarize` tool is two tools pretending to be one. Split them.
2. **Idempotent where possible.** Tools that can be safely called twice produce more reliable systems.
3. **Explicit failure modes.** Return structured errors, not empty results. The agent needs to know *why* a tool failed, not just that it did.
4. **Input validation at the tool level.** Don't trust the agent to pass well-formed inputs. Validate and return a useful error if invalid.
5. **Rate limit awareness.** Tools that call external APIs should surface rate limit status — the orchestrator needs to know when to back off.

---

### Observability Stack

You cannot debug what you cannot see. Build this before you ship:

| Layer | What to Instrument | Tool |
|---|---|---|
| Input | Raw user query, session ID, user context | Logging |
| Agent decisions | What the agent decided to do and why | Trace logging |
| Tool calls | Input, output, latency, errors | Span tracing |
| Output | Final response, confidence, sources used | Logging |
| User behavior | Accept/edit/reject, follow-up queries | Product analytics |

Recommended: LangSmith, Helicone, or Langfuse for LLM-specific observability. Pair with standard APM (Datadog, Grafana) for infrastructure metrics.

---

## Failure Mode Taxonomy for Agentic Systems

| Failure Mode | Description | Mitigation |
|---|---|---|
| **Goal drift** | Agent pursues a sub-goal and loses sight of the original task | Clear goal anchoring in system prompt; re-injection of original goal at each step |
| **Tool hallucination** | Agent invents tool parameters or API endpoints that don't exist | Strict output validation before tool execution |
| **Context window overflow** | Long chains exceed the model's context window, causing truncation and coherence loss | Summarization agents at context boundaries; explicit state management |
| **Compounding errors** | An error in step 2 gets amplified through steps 3, 4, 5 | Validation checkpoints between steps; fail-fast design |
| **Infinite loops** | Agent retries indefinitely on an unresolvable task | Hard iteration limits; explicit "give up" conditions |
| **Over-delegation** | Orchestrator offloads reasoning it should do itself, producing fragmented outputs | Clear responsibility boundaries per agent |
| **Prompt injection** | Malicious input in retrieved content hijacks agent behavior | Input sanitization on all retrieved content before injection into prompts |

---

## When NOT to Build an Agentic System

Agentic systems are powerful but expensive to build and maintain. Default to simpler architectures unless you genuinely need:

- Dynamic routing (a fixed chain won't work because you don't know the steps upfront)
- Long-horizon tasks (the task takes minutes, not seconds, and requires real-world state changes)
- Tool use (reading/writing to external systems)
- Adaptation (the system needs to learn from feedback over time)

If your use case is "generate a report given these inputs" — a well-crafted single prompt chain is faster to build, easier to debug, and often produces better results than an over-engineered multi-agent system.

**The test:** Could you describe the exact sequence of steps upfront? If yes, a chain is probably enough. If the sequence depends on what you find along the way, you need an agent.
