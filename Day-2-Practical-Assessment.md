## 🎯 Purpose

You’ve now learned:
1️⃣ When to *not* jump straight to AI.  
2️⃣ Why we *layer* rules, automation, ML, and generative AI for real-world efficiency.  
3️⃣ How an LLM really works under the hood — next-token prediction, tokens/cost, context window, hallucinations, sampling.  
4️⃣ The basic levers you *control* as a builder.

This assessment tests:
- 🧩 Can you *analyze* a realistic scenario?  
- ⚙️ Can you *design* a practical solution that uses these layers wisely?  
- ✅ Can you *justify* why you’d use automation, prediction, or generation — and *not overcomplicate*?

---

## 🗂️ Scenario 1 — Smart FAQ & Triage System

### Background

Your company’s customer support gets **5,000 FAQ-type tickets a month**.  
90% are simple: *“How do I reset my password?”* or *“What’s your refund policy?”*  
The other 10% need human nuance: *“I’m traveling internationally and my refund window expired, can you help?”*

Right now, all tickets go to human agents.

### ✅ Your Task

1️⃣ Design how you’d **evolve** this flow:
- What parts stay simple rules?  
- Where would you use classic keyword or classification ML?  
- Where would you inject an LLM?  
- How would you *keep cost under control* while still giving good human-like answers when needed?

2️⃣ Explain **where hallucinations might happen** — and how you’d guardrail them.

3️⃣ Draft a **simple context plan**:
- What facts would you *retrieve* or *inject* into your LLM prompt to stop it guessing wrong policies?

4️⃣ Stretch goal: Write a *pseudo-API flow* for the final call chain:
- User message → rules → classifier → retrieval → LLM → reply

### ✅ Deliverable

- `faq-triage-assessment.md`:
  - Diagram or bullets of your layered flow  
  - Guardrail notes  
  - API flow or pseudo-code snippet

---

## 🗂️ Scenario 2 — Expense Report Auditor

### Background

Your finance team wants to spot suspicious expense claims.  
Today, it’s all manual.  
You’re tasked with:
- Automating the “clear-cut” approvals/denials.
- Adding *some AI/ML* to detect subtle anomalies.
- Using an LLM to produce *human-like summaries* that explain why something was flagged.

### ✅ Your Task

1️⃣ Describe a **progressive design**:
- Rules: e.g., *If claim < $20 → auto-approve*
- Classic ML: e.g., *Predict anomaly score*
- LLM: *Draft a polite rejection or escalation note*

2️⃣ Explain **token cost choices**:
- How would you keep your LLM calls *lean*?  
- How would you keep your prompt short but grounded?

3️⃣ Identify **failure modes**:
- Where could the LLM hallucinate or drift?  
- How would you constrain it?

4️⃣ Bonus: Provide a **tiny sample prompt** you’d send to the LLM with:
- Context chunk
- Temperature setting
- Instructions to force a specific output format

### ✅ Deliverable

- `expense-audit-assessment.md`:
  - Layers diagram
  - Cost controls & constraints
  - Sample LLM prompt

---

## 🗂️ Scenario 3 — Knowledge Assistant for Internal Policies

### Background

Your team wants to build an internal tool:
- Employees type questions like *“Can I carry over my vacation days?”*
- The answer should pull *only* from HR policy docs — no hallucinations.
- Users trust the tool because it shows sources.

### ✅ Your Task

1️⃣ Design a **mini RAG (retrieval-augmented generation)** flow:
- How do you store your policy chunks?  
- How do you pick relevant chunks?  
- How do you inject them into the LLM call?

2️⃣ Explain:
- Why you wouldn’t just prompt the LLM raw.
- How you’d handle context window size vs cost.
- How you’d *force* the LLM to cite which chunk it used.

3️⃣ Identify:
- What happens if you retrieve irrelevant chunks?  
- How could that cause the LLM to hallucinate anyway?

4️⃣ Suggest:
- Any simple post-check or guardrail you’d add before the final answer goes to the user.

### ✅ Deliverable

- `policy-assistant-assessment.md`:
  - RAG diagram or flow
  - Cost/context guardrails
  - Short JSON output example with source references

---

## 📌 General Instructions

- These aren’t code-heavy builds — focus on **clear, practical reasoning**.
- Use plain markdown, simple pseudo-code, or Node.js snippets if you want.
- Show that you know:
  - *When rules beat AI*
  - *When classic prediction beats brute-forcing an LLM*
  - *When an LLM adds unique value — but how you keep it under control*

✅ Push all three deliverables to your internal `/assessments/` folder.

---

🏆 **Goal:** Prove you can *apply the principles*, not just repeat them.
