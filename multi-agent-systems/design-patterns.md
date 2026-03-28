# Multi-Agent System Design — Notes & Patterns

From building the Odoo pre-sales multi-agent system and related agentic workflows.

---

## Core Principle

> A multi-agent system is only as good as its weakest handoff.

Most complexity in agentic systems isn't in the individual agents — it's in the coordination layer. Where does one agent's responsibility end? How are failures handled? What does the human review point look like?

---

## Architecture Pattern I Use

```
User Input
    │
    ▼
┌─────────────┐
│  Coordinator │  ← Orchestrates sequence, handles retries
└──────┬──────┘
       │
   ┌───┴────────────────────┐
   │                        │
   ▼                        ▼
┌──────────┐         ┌──────────────┐
│ Agent A  │         │   Agent B    │
│ (parse)  │ ──────► │  (classify)  │
└──────────┘         └──────┬───────┘
                            │
                     ┌──────▼───────┐
                     │   Agent C    │
                     │   (enrich)   │
                     └──────┬───────┘
                            │
                     ┌──────▼───────┐
                     │   Agent D    │
                     │   (output)   │
                     └──────┬───────┘
                            │
                     ┌──────▼───────┐
                     │  QA Agent    │
                     │  (validate)  │
                     └──────┬───────┘
                            │
                     ┌──────▼───────┐
                     │  Human Review│  ← Only on flagged items
                     └─────────────┘
```

---

## Key Design Decisions

### 1. Always include a QA agent
Don't let outputs go to users without a validation step. The QA agent checks:
- Are all required fields populated?
- Are there low-confidence estimates that need flagging?
- Does the output make sense given the inputs?

### 2. Confidence scoring is a product feature
Surface confidence scores in the UI. Users trust outputs more when they understand where the system is uncertain — and they catch errors faster.

### 3. Design the rejection path first
Before building the happy path, design what happens when:
- An agent returns an error
- Confidence is below threshold
- The user rejects the output

Most agentic systems fail in production because rejection paths were an afterthought.

### 4. Structured outputs, always
Unstructured LLM outputs between agents create fragile handoffs. Use JSON schemas or Pydantic models to validate each agent's output before passing downstream.

### 5. Feedback loops are a product investment
Every time a user corrects an agent's output, that's a signal. Build capture mechanisms from day one — even if it's just a "this was wrong" flag with a text input. This data will drive your prompt improvements.

---

## Prompt Pattern for Specialist Agents

```
You are an [ROLE] agent in a multi-step workflow.

Your job is specifically to [SPECIFIC TASK]. You are NOT responsible for [WHAT OTHERS DO].

Input you will receive:
[SCHEMA]

Output you must produce:
[SCHEMA]

Rules:
- If you cannot complete the task with high confidence, set confidence: "low" and explain why
- Do not invent information that wasn't in the input
- [DOMAIN-SPECIFIC RULES]
```

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails |
|---|---|
| One giant agent that does everything | Poor debuggability, hard to improve, fails at scale |
| No human review point | Users lose trust when errors aren't catchable |
| Prompt chaining without validation | Errors compound silently across the chain |
| Optimizing for demo, not for production | Edge cases destroy trust at the worst moments |
| No observability | You can't improve what you can't see |

---

## Tools & Libraries (explored)

- **LangChain / LangGraph** — agent orchestration
- **Pydantic** — structured output validation
- **OpenAI function calling** — reliable structured outputs from GPT models
- **Anthropic tool use** — Claude-based agent tasks
- **Helicone / LangSmith** — LLM observability
