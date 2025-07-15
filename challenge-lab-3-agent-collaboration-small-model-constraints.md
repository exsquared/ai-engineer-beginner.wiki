## 🎯 Purpose

You've now learned how to:
- Build multi-agent systems that delegate and collaborate (Day 6)
- Run SLMs locally and blend them with orchestration logic (Day 7)

This challenge lab will:
- Revisit earlier problems and apply A2A + SLM skills
- Test your ability to design fallback strategies
- Surface SLM edge cases
- Force you to debug inter-agent failures

---

## 🤖 Challenge 1 — A2A Agent Relay with Guardrails

### Scenario
You are building a 3-agent feedback flow:
1. Agent A: Summarizes user feedback
2. Agent B: Extracts themes
3. Agent C: Writes a thank-you note

Sometimes:
- Agent A adds unrelated info
- Agent B extracts weak signals
- Agent C fails due to long inputs

### Your Task
1. Write system role + prompt for each agent
2. Enforce structure in A’s output (e.g., 3 JSON bullets)
3. Validate Agent A output before calling B
4. Log agent trace: which agent ran, success/fail
5. Add fallback behavior if C crashes

✅ Submit: `/challenges/a2a_feedback_flow.md`

---

## ⚖️ Challenge 2 — SLM vs LLM for Narrow Tasks

### Scenario
You want to replace expensive GPT-4 calls with a local SLM.

You test:
- `phi-3` for summarizing 5–10 sentence paragraphs
- `mistral-7b` for rephrasing in formal tone

Sometimes:
- Outputs are incomplete or slightly noisy
- Formatting breaks (e.g., missed bullets)

### Your Task
1. Run same input on SLM + GPT-4
2. Compare quality, format, latency
3. Log “pass/fail” per test case
4. Route through:
   - If SLM passes → done
   - If SLM fails → use LLM fallback

✅ Submit: `/challenges/slm_fallback_report.md`

---

## 🧠 Challenge 3 — Upgrade Earlier Challenge with A2A + SLM

### Scenario
Revisit Challenge 2 from earlier: *"How many days for digital refunds?"*

This time:
- Use `phi-3` or `mistral` for first-pass RAG answer
- Let a second agent verify if the chunk supports the answer
- If SLM answer is hallucinated or unsupported → escalate to GPT-4

### Your Task
1. Embed and store refund policy chunks
2. Retrieve top 2 for SLM
3. Agent A (SLM): generate answer
4. Agent B (verifier): confirm if policy chunk supports it
5. If B fails → call GPT-4 with same chunks

✅ Submit: `/challenges/rag_upgrade_a2a_slm.md`

---

## 🔌 Challenge 4 — Build Your Own Agent Router

### Scenario
You are building an orchestration layer where agents may be:
- Local (SLM)
- Remote (LLM via API)

### Your Task
1. Create a YAML or JSON agent registry:
```json
{
  "summarizer": "local:phi3",
  "rephraser": "remote:gpt-4",
  "faq_answer": "local:mistral"
}
```
2. Write an intent → agent router
3. Log which model was used per request
4. Add audit logs: input, agent used, output, fallback if any

✅ Submit: `/challenges/agent_registry_router.md`

---

## 🧭 Final Reflection

Write 1-page doc:
- Which tasks worked well on SLMs?
- Where did you fall back to LLMs — and why?
- What did agent tracing and logging reveal?
- What will you design differently now?

✅ Submit: `/challenges/slm_vs_llm_reflection.md`

---

🎯 These challenges simulate real tradeoffs: control, cost, quality, complexity.
