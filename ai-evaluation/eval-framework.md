# AI Evaluation Framework for Product Teams

> Evaluation is not a QA step. It is product design.

Most AI features fail in production not because the model is wrong, but because the team didn't define what "right" looks like before shipping. This framework is for PMs and teams who own AI features and need to evaluate them systematically — before launch, during rollout, and in production.

---

## Why PMs Need to Own Eval

Evaluation is typically treated as an engineering concern. It shouldn't be.

The PM defines what success looks like for the user. The eval framework operationalizes that definition into measurable criteria. Without PM ownership:
- Engineers optimize for model accuracy on a benchmark that doesn't reflect real usage
- "The model is 94% accurate" doesn't tell you whether users trust the output
- Quality regressions go unnoticed until they become customer complaints

---

## The 4-Layer Eval Model

### Layer 1: Technical Correctness
*Does the model output what it was asked to output?*

This is table stakes — handled by engineering. Metrics: accuracy, precision/recall, BLEU/ROUGE for generation tasks, latency, error rate.

**PM's role:** Define the acceptable threshold for each metric *relative to the use case*. 94% accuracy is excellent for a recommendation system; it's catastrophic for a compliance document generator.

---

### Layer 2: Output Quality
*Is the output actually useful to the user?*

Technical correctness ≠ usefulness. A model can produce grammatically perfect, factually accurate text that is completely unhelpful.

**Dimensions to evaluate:**

| Dimension | Question to Ask | How to Test |
|---|---|---|
| Completeness | Does the output cover everything the user needed? | Rubric scoring by domain expert |
| Relevance | Is it focused on what was asked, or does it drift? | Annotator agreement rate |
| Tone | Does the output match the context (formal vs. casual)? | Human review panel |
| Actionability | Can the user do something with this output immediately? | User task completion rate |
| Conciseness | Is there unnecessary content that dilutes the signal? | Length-to-value ratio review |

**Scoring approach:** Build a 5-point rubric for each dimension. Score 20–30 representative outputs per week. Track trend, not just snapshot.

---

### Layer 3: User Trust
*Does the user believe the output enough to act on it?*

A technically correct output that users ignore or override is a failed product. Trust is built through:

1. **Accuracy history** — users calibrate trust based on past experience. Instrument how often users accept, edit, or reject AI outputs.
2. **Transparency** — does the system explain where its output came from? Confidence scores, source citations, and uncertainty flags all increase trust calibration.
3. **Failure mode clarity** — when the AI is wrong, is it obviously wrong, or subtly wrong? Subtle errors erode trust faster than obvious ones.

**Metric to track:** Output acceptance rate — what % of AI-generated outputs do users use without modification?

| Acceptance Rate | Signal |
|---|---|
| > 80% | Strong trust and relevance |
| 60–80% | Useful but users are editing frequently — investigate what they change |
| 40–60% | The AI is a starting point, not an answer — manage expectations accordingly |
| < 40% | Either a quality problem or a trust/UX problem — diagnose before iterating |

---

### Layer 4: Business Impact
*Is the AI feature moving the metrics we built it for?*

Every AI feature should be tied to a primary business metric. Common patterns:

| AI Feature Type | Primary Business Metric |
|---|---|
| Automation (replaces manual work) | Time saved, headcount leverage |
| Recommendation (helps users choose) | Conversion rate, average order value |
| Generation (produces content/docs) | Output volume, time-to-publish |
| Analysis (surfaces insights) | Decision speed, data utilization rate |
| Prediction (forecasts outcomes) | Forecast accuracy, early warning catch rate |

**Guardrail metrics** (what you won't sacrifice): user satisfaction score, error escalation rate, human override rate.

---

## Pre-Launch Eval Checklist

Before any AI feature goes live:

- [ ] **Ground truth dataset exists** — 100+ labeled examples covering edge cases, not just happy paths
- [ ] **Failure mode taxonomy defined** — what types of failures are acceptable (user corrects), recoverable (system flags), or catastrophic (do not ship)
- [ ] **Baseline established** — what does the current non-AI experience produce? You can't measure improvement without a baseline
- [ ] **Human-in-the-loop points identified** — where does a human need to review before the output reaches the end user?
- [ ] **Rollback criteria defined** — at what error rate or user rejection rate do you turn off or roll back the feature?
- [ ] **Monitoring in place** — latency, error rate, and output acceptance rate tracked from day one

---

## In-Production Eval: The Weekly Cadence

| Frequency | Activity |
|---|---|
| Daily | Automated: error rate, latency, output volume |
| Weekly | Manual: sample 20–30 outputs, score against rubric, review user edits |
| Monthly | Trend analysis: acceptance rate, task completion rate, NPS impact |
| Quarterly | Comprehensive eval: ground truth re-scoring, model version comparison, user interview round |

---

## Eval Anti-Patterns

| Anti-Pattern | Why It Fails |
|---|---|
| Evaluating only on benchmark datasets | Benchmarks don't reflect your users' actual inputs |
| Using the same model to evaluate its own outputs | Circular validation — the model inherits its own biases |
| Treating high accuracy as sufficient | Accuracy on the wrong distribution is meaningless |
| Skipping human eval to save time | Human eval catches failure modes automated metrics miss |
| Only measuring before launch | Model behavior drifts as real-world inputs diverge from training distribution |
| Confusing user satisfaction with output quality | Users can be satisfied with low-quality outputs (they don't know what good looks like) and dissatisfied with high-quality outputs (UX, not AI quality) |

---

## Eval for Agentic Systems (Special Considerations)

Standard eval assumes a single input → output. Agentic systems have chains of decisions. Additional eval dimensions:

- **Step-level accuracy** — is each agent step correct, independent of the final output?
- **Error propagation** — how far does an error in step 2 degrade the final output?
- **Hallucination in tool use** — does the agent fabricate tool parameters or API calls?
- **Goal adherence** — does the agent accomplish the stated goal without taking unintended side actions?
- **Latency distribution** — p50/p95/p99 latency across the full chain, not just the final response

For agentic systems, build eval at the chain level AND at individual agent level. You need to know whether a bad output is a prompt problem, an orchestration problem, or a model problem.
