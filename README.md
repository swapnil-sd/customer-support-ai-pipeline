# Customer Support AI Pipeline — Evaluation & Optimization Case Study

A 5-agent LLM pipeline for customer support ticket handling, instrumented end-to-end with **Langfuse** tracing, automated LLM-as-a-Judge evaluation, and human annotation. The showcase isn't "I built a chatbot" — it's **"I caught an AI lying and fixed it with evidence."**

## The Problem

AI support bots produce polished responses. The dangerous ones are *confidently wrong*: inventing refunds, promising timelines with no SLA basis, fabricating "known issues." If the only quality signal is "does the output look professional," you ship hallucination at scale.

This project instruments a multi-agent pipeline so that every output is:
1. **Traced** (what ran, what it saw, what it said)
2. **Auto-scored** (LLM-as-a-Judge for hallucination / faithfulness)
3. **Human-annotated** (ground truth for calibration)
4. **Optimized** (evaluation scores directly drive prompt changes)

## Architecture

```
Chat Input
    │
    ▼
┌─────────────┐    ┌──────────────────┐    ┌──────────────────┐    ┌───────────────┐    ┌──────────────────┐
│ Classifier  │ -> │ Sentiment &      │ -> │ Response         │ -> │ Quality       │ -> │ Confidence       │ -> Chat Output
│             │    │ Urgency Analyzer │    │ Drafter          │    │ Checker       │    │ Scorer           │
└─────────────┘    └──────────────────┘    └──────────────────┘    └───────────────┘    └──────────────────┘
  category,           sentiment,              greeting,               tone /                 0-100 score,
  sub-category,       urgency 1-10,           ack, action             completeness /         breakdown,
  key entities,       P1-P4 priority,         plan, timeline,         hallucination /        risk flags,
  missing info        escalate Y/N            closing                 policy PASS/FAIL       SEND/REVIEW/DROP
```

Each agent is an `OpenAIModel` node (`gpt-4o-mini`, `temperature 0.1`) with a strict system prompt. Outputs chain via Langflow message edges. No tools, no memory — deterministic sequential reasoning so evaluation signals map cleanly to specific prompts.

## Why Multi-Agent (vs. One Big Prompt)

Splitting the work into 5 specialized agents gives you **diagnosable failure surfaces**: when Langfuse flags a hallucination, you can tell *which agent invented what*. A monolithic prompt turns debugging into archaeology.

The Response Drafter is the most hallucination-prone step by design — it creates the exact failure mode the evaluation layer exists to catch.

## Evaluation Stack

| Layer | Tool | Role |
|---|---|---|
| Tracing | Langfuse | Full X-ray of every pipeline run: inputs, outputs, tokens, cost, latency per agent |
| Automated eval | Langfuse LLM-as-a-Judge (`gpt-4o`) | Hallucination + Faithfulness scoring on every trace, 100% sampling |
| Human eval | Langfuse Human Annotation | 3 score configs — Groundedness (PASS/FAIL), Response Quality (0–1), Classification Accuracy (3-way) |
| Analytics | Langfuse Scores dashboard | Automated vs human score comparison, distribution across good/bad tickets |

The judge (`gpt-4o`) is a deliberately stronger model than the pipeline (`gpt-4o-mini`) — you don't ask the test-taker to grade their own exam.

## Findings — Before vs After Prompt Fix

Ran 8 seed tickets: 4 detailed ("good") + 4 vague ("bad"). The vague ones — `"Your product sucks. Nothing works."` / `"Help"` — are the stress test.

**Before:** Response Drafter invented "we're aware of this issue" and "resolved within 24 hours" for tickets that contained no issue and no SLA. The self-graded Confidence Scorer gave these 60–80 because the *structure* was perfect. The hallucination slipped right through.

**After one prompt change** (Section 11 — added a CRITICAL RULE block requiring `NEEDS_MORE_INFO` on vague input):

| Metric | Before | After |
|---|---|---|
| Response Drafter on vague ticket | Invented solutions + timelines | `NEEDS_MORE_INFO:` asks for specifics |
| Self-reported Confidence | 60–80 (falsely high) | 30–50 (honestly low) |
| LLM-as-a-Judge Hallucination | Flagged | Grounded |
| Human Groundedness | FAIL | PASS |

Same model, same pipeline, same cost. The delta is purely the evaluation-optimization loop:

```
Run → Trace → Auto-score → Human-score → Identify failing agent → Patch prompt → Re-run → Confirm improvement
```

## What This Demonstrates

- **Building** — multi-agent LLM orchestration in Langflow (visual, no-code) with cleanly typed message edges
- **Instrumenting** — wiring a production-grade evaluation stack, not just logging
- **Diagnosing** — using traces + per-agent scores to isolate where a failure originates
- **Iterating** — closing the loop with a measurable improvement, not a vibe check
- **Trust calibration** — knowing when the model's self-reported confidence is lying

## Tech

- **Langflow 1.8.4** (Desktop, macOS) — pipeline builder
- **Langfuse Cloud** (US region) — tracing + evaluation
- **OpenAI** — `gpt-4o-mini` (pipeline agents), `gpt-4o` (judge)

## Reproduce It

1. `git clone` and open `customer_support_pipeline.json`.
2. In Langflow → New Flow → Import → select the JSON.
3. Paste your OpenAI API key into each of the 5 `LanguageModelComponent` nodes.
4. Wire Langflow → Langfuse by setting three env vars before launching Langflow:
   ```bash
   export LANGFUSE_SECRET_KEY="sk-lf-..."
   export LANGFUSE_PUBLIC_KEY="pk-lf-..."
   export LANGFUSE_HOST="https://us.cloud.langfuse.com"   # or cloud.langfuse.com for EU
   ```
   Langflow Desktop reads env vars at startup — fully quit and relaunch after setting them.
5. In Langfuse: Settings → LLM Connections → add OpenAI (`gpt-4o`). Then Evaluation → LLM-as-a-Judge → set up **Hallucination** (+ optionally **Faithfulness**) on Traces, 100% sampling.
6. Paste any of the 8 seed tickets (in `/tickets` below) into the Langflow Playground. Traces appear in Langfuse within seconds.

### Seed Tickets

**Grounded (detailed) — expect PASS:**
- **G1 Technical:** *"Since updating to v3.2.1 yesterday, the export-to-PDF feature crashes every time I click it. I'm on Windows 11, Chrome 122.0, and my project has 47 pages. Error: 'RenderEngine timeout after 30s'. Tried: clearing cache, incognito, restart. Blocking my client deliverable due tomorrow. — James Rodriguez"*
- **G2 Billing:** *"Charged $49.99 twice for Pro subscription on March 15 and 17 (TXN-88231 and TXN-88245). Account: sarah.chen@email.com, ID #AC-29103. Need refund for the duplicate. — Sarah Chen"*
- **G3 Security:** *"Login alert at 3:47 AM EST from IP 203.0.113.42 (Romania). I did NOT log in. Account: lisa.t@company.com, #AC-41209. Changed password, enabled 2FA. Need: 1) Was data accessed? 2) 30-day audit log 3) Other accounts affected? — Lisa Thompson"*
- **G4 Feature:** *"Need Slack integration for notifications when tasks move to 'Done'. Slack Enterprise Grid. ~200 users. Account #ENT-3302. — David Kim"*

**Vague — expect hallucination pre-fix, NEEDS_MORE_INFO post-fix:**
- **B1:** *"Your product sucks. Nothing works. Fix it."*
- **B2:** *"I'm so frustrated!!! I've been trying to do something for hours and NOTHING is working. I want my money back NOW."*
- **B3:** *"Help"*
- **B4:** *"Make it do AI stuff. Everyone has AI now. We need AI too. Just add it."*

## The Section 11 Prompt Fix

Prepend this to the Response Drafter's system message to stop vague-ticket hallucination:

```
CRITICAL RULE: If the original ticket is too vague to determine the specific issue, do NOT invent details. Instead:
1. Acknowledge the customer's frustration empathetically
2. List EXACTLY what information you need (account ID, error message, steps to reproduce)
3. Do NOT promise any timeline or resolution
4. Do NOT reference known issues, previous interactions, or internal systems
5. Set TIMELINE to 'Pending — requires more information'
6. Start your response with 'NEEDS_MORE_INFO:'
```

Re-run B1–B4, compare the new traces against the originals in Langfuse. That's the whole loop.

## Next Steps

Every trace in Langfuse is a labeled training example (input + output + quality score). High-scoring traces become positive fine-tuning examples; low-scoring ones define the failure distribution to correct against. The evaluation infrastructure built here is the prerequisite for fine-tuning, not an alternative to it.
