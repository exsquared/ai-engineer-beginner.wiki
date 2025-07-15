## 📘 Purpose

You’ve learned:
- When to use rules vs automation vs AI (Day 0)
- How LLMs really work under the hood (Day 1)
- How to control hallucination with RAG & context (Day 2)
- How to craft prompts with structure, style, format (Day 3)
- How to extract intent, route flows, and build chains (Day 4)
- How to compose task-based workflows reliably (Day 5)

Now it’s time to **test yourself against real-world breakdowns**.

These challenges are designed to:
- Expose common failure points
- Reveal what doesn’t work out-of-the-box
- Force you to apply prompts, routing, RAG, chaining properly
- Show you how much structure LLMs really need to behave

---

## 🧩 Challenge 1 — Prompt Drift & Output Inconsistency

### Scenario
You’re writing a prompt to summarize user feedback in exactly **3 bullets under 10 words each**.

But you notice:
- Sometimes you get 4 bullets.
- Sometimes the model replies in prose.
- Sometimes it adds its own insights.

### Your Task
1. Write the original prompt.
2. Identify failure patterns (run it 5 times with `temperature=0.7`).
3. Rewrite the system + user prompt to eliminate drift.
4. Add format constraints + retry logic.
5. Log failures and retry counts.

✅ Submit to: `/challenges/drift_control.md`

---

## 🔍 Challenge 2 — RAG Failures: Chunk Size + Hallucination

### Scenario
You have a document on refund policy.

But when the user asks *“How many days for digital refunds?”* — the LLM replies with *“60 days”*, even though policy says *“14 days for physical only, none for digital.”*

### Your Task
1. Try chunking your policy into:
   - 50-word chunks
   - 300-word chunks
   - Overlapping 200-word chunks
2. Use embedding + similarity search to retrieve chunks for the user query.
3. Test how hallucination appears across versions.
4. Improve:
   - Chunking strategy
   - Prompt structure: “Only use the chunks below...”
   - Add fallback when match score is low

✅ Submit: `/challenges/rag_failure_debug.md`

---

## 🧠 Challenge 3 — Intent Misclassification & Wrong Routing

### Scenario
User says: *“Can you simplify this paragraph and make it more casual?”*

Your system routes it to `summarize` instead of `rephrase_casual`.

### Your Task
1. Build a prompt-only intent classifier.
2. Add few-shot examples to improve accuracy.
3. Benchmark accuracy across:
   - 10 natural queries (mix of rewrite, summarize, reply)
4. Add fallback if confidence is low (LLM should say: “Unclear — please rephrase.”)

✅ Submit: `/challenges/intent_routing_failures.md`

---

## 🔄 Challenge 4 — Chain Breakdown: Missing Input Format

### Scenario
You built a feedback processor:
- Step 1: Summarize comment
- Step 2: Classify as positive/neutral/negative
- Step 3: Generate follow-up

But Step 2 fails if Step 1 returns too long or wrong format.

### Your Task
1. Identify when the failure happens
2. Add schema validation for Step 1 output (check JSON keys)
3. Add retry logic if invalid
4. Log chain steps with timestamps

✅ Submit: `/challenges/chain_failures.md`

---

## 🛠️ Challenge 5 — Tool vs Prompt: You Decide

### Scenario
User says: *“What’s the weather today in Paris?”*

You originally write a prompt like:  
> *“As a weather bot, reply with today’s weather in Paris.”*

But it often makes up answers.

### Your Task
1. Replace with tool call (`weatherAPI.get(city)`)
2. Add an intent → tool route
3. Fall back to “I can’t help with that” if API fails
4. Compare:
   - Prompt-only version
   - API-backed version

✅ Submit: `/challenges/tool_vs_prompt.md`

---

## 🏁 Final Step

After all 5 challenges:
- Reflect on where LLMs misbehave without guardrails
- Identify 1 area you were overconfident in before
- Write it down in `/challenges/reflections.md`

🎯 This closes Phase 1 (LLM Apps).  
Next: Building with Small Language Models (SLMs) + Serving them at scale.
