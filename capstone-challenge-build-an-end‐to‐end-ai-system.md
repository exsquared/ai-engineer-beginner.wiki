## 🎓 Final Challenge Overview

This is it — your chance to show what you’ve built over the past 9 days.

You’ve explored:
- When to apply AI and when not to (Day 0)
- How LLMs and SLMs work under the hood (Days 1, 7)
- Prompting, orchestration, chaining, agents (Days 3–6)
- Context engineering and RAG (Days 2, 8)
- Deployment and monitoring (Day 9)

Now it’s time to **design, implement, and ship** a production-quality system.

---

## 🧩 Problem Scenario

Your company wants to automate **policy Q&A support** using:
- Internal HR and refund policies (PDFs, web pages, FAQ docs)
- Agents that can summarize, extract, and format
- A fallback to LLMs for edge cases
- Fully observable and deployable infrastructure

---

## ✅ Your Deliverables

### 1. Ingestion + RAG
- Chunk and embed 2 policy docs
- Store embeddings in vector DB
- Add query rewrite + reranker agent
- Add verifier agent before sending answer

### 2. Agent Chain
- Summarizer agent
- Insight extractor agent
- Formatter agent
- Logs + trace for each step

### 3. SLM + LLM Hybrid
- First try with local model (`phi3`, `mistral`)
- If answer is low confidence → use GPT-4
- Log fallback rate and token savings

### 4. Prompt + Fallback Patterns
- At least 3 prompt templates with system role + JSON output
- Retry and validation built-in

### 5. Deployment + Monitoring
- Containerize pipeline (FastAPI, LangServe, etc.)
- Deploy via Helm
- Track requests, latency, and failures via MLflow or logging

---

## 🗂️ Folder Structure

```
/capstone/
├── chains/
│   └── rag_pipeline.js
├── agents/
│   ├── summarizer.js
│   ├── rephraser.js
│   └── verifier.js
├── prompts/
│   └── templates/
├── logs/
│   └── prompt_traces.jsonl
├── deployments/
│   ├── docker/
│   └── helm/
└── report/
    └── system_design.md
```

---

## 📊 Evaluation Criteria

| Area | Description |
|------|-------------|
| ✅ Agent Modularity | Can you test each in isolation? |
| ✅ Context Craft | Good chunking, compression, reranking? |
| ✅ Prompt Quality | Structured, reusable, guarded |
| ✅ Recovery Logic | What happens when things fail? |
| ✅ SLM Usage | Deployed, validated, cost-controlled |
| ✅ MLOps | Helm chart, Dockerfile, logging in place |
| ✅ Insight | Your final doc explains design decisions clearly |

---

## 📝 Final Reflection

Write a 1-page system_design.md that includes:
- What surprised you during chaining
- Where SLMs broke down — and how you handled it
- Which part would you replace with hardcoded logic in prod
- What you’d teach a junior dev from this experience

🎯 Due in `/capstone/report/system_design.md`

---

🏁 This is your graduation challenge.  
Build it like it’s going into production.
