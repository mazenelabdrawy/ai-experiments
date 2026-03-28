# Prompt Engineering Templates — Product PM Use Cases

Tested prompts for common product management + AI tasks. Each includes the template, usage notes, and what to watch out for.

---

## 1. User Feedback Synthesis

**Use case:** Summarize a batch of user feedback into themes with evidence.

```
You are analyzing user feedback for a product team.

Below is a set of user feedback items. Your job is to:
1. Identify the top 3-5 themes present in the feedback
2. For each theme, provide 2-3 direct quotes as evidence
3. Rate each theme by frequency (how many items relate to it)
4. Identify any themes that seem urgent or involve strong negative emotion

Format your output as structured JSON.

Feedback items:
[FEEDBACK]
```

**Notes:**
- Works best with 20–100 items. Below 20, themes are unreliable. Above 100, chunk and merge.
- Always include "Urgency signals" in your review of the output — the model underweights emotional intensity.

---

## 2. PRD First Draft from Bullet Points

**Use case:** Turn rough notes into a structured PRD skeleton.

```
You are a senior product manager. Convert the following notes into a structured PRD skeleton.

Notes:
[NOTES]

Output the following sections:
1. Problem Statement (1 paragraph, focused on user/business impact)
2. Goals & Success Metrics (3-5 measurable outcomes)
3. User Stories (in "As a [user], I want to [action] so that [benefit]" format)
4. Out of Scope (explicit exclusions)
5. Open Questions (what needs to be answered before this can be built)

Be concise. Flag any gaps in the input with [NEEDS CLARIFICATION].
```

**Notes:**
- The "Out of Scope" section is the most valuable — it forces you to make decisions you were avoiding.
- "Open Questions" often surfaces misalignment with engineering that would have otherwise surfaced in sprint planning.

---

## 3. Competitor Feature Analysis

**Use case:** Analyze a competitor's feature from a screenshot/description and extract strategic implications.

```
You are a product strategist analyzing a competitor feature.

Feature description / screenshot context:
[DESCRIPTION]

Analyze this feature from the following angles:
1. What user problem does this solve?
2. What assumptions about user behavior does this reflect?
3. What does this signal about the competitor's product strategy?
4. What are the potential weaknesses or trade-offs of this approach?
5. What would a stronger version of this feature look like?

Avoid obvious observations. Focus on non-surface-level insights.
```

---

## 4. ROI Analysis Framing (B2B)

**Use case:** Structure the value narrative for an enterprise feature or product.

```
You are helping a B2B product manager build an ROI case for an internal feature or product.

Context:
- Product/Feature: [NAME]
- Target buyer persona: [PERSONA]
- Current state (without the feature): [CURRENT STATE]
- Proposed state (with the feature): [FUTURE STATE]

Build an ROI narrative that covers:
1. Quantified efficiency gains (time saved, errors reduced, cycle time improvement)
2. Revenue impact (if applicable — new revenue, reduced churn, faster sales cycles)
3. Risk reduction (compliance, operational risk, dependency reduction)
4. Intangible benefits (morale, retention, strategic positioning)

For each section, suggest what data you would need to make the case credible.
Format as a narrative, not a list.
```

---

## 5. Sprint Retrospective Summarizer

**Use case:** Summarize raw retrospective notes into an actionable format.

```
You are summarizing a sprint retrospective for a product team.

Raw notes from the retro:
[NOTES]

Produce a summary with:
1. Top 3 things that went well (with why they worked)
2. Top 3 things to improve (with a concrete proposed action for each)
3. One team health observation (morale, collaboration, communication)
4. Action items with owners (extract from the notes if mentioned)

Keep the tone constructive. Don't editorialize — stay close to what was actually said.
```

---

## General Principles

- **Specificity beats cleverness.** Clear role + task + format beats a clever framing.
- **Constrain the output format.** Ask for JSON, tables, or numbered sections — it makes outputs usable, not just readable.
- **Flag gaps explicitly.** Ask the model to mark what's missing with `[NEEDS CLARIFICATION]` or `[LOW CONFIDENCE]`.
- **Separate reasoning from output.** If you need reasoning, ask for it separately before the final output. Mixing them usually degrades the output quality.
