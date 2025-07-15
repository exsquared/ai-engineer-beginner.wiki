## 🎯 Learning Outcome

By the end of this lesson, you’ll:
- ✅ Understand the bottlenecks in naive RAG pipelines.
- ✅ Improve chunk selection with re-ranking and query rewriting.
- ✅ Design tighter context packs to avoid token bloat.
- ✅ Handle multiple retrieved chunks with conflict or overlap.
- ✅ Control hallucination with better grounding and verification agents.
- ✅ Prepare context inputs differently for SLMs vs LLMs.

---

## 📚 1. Why Naive RAG Starts to Fail

In basic RAG setups:
- You split docs into chunks
- Store embeddings
- Retrieve top 3-5 based on cosine similarity
- Inject all into the prompt

❌ But this often causes:
- Token bloat (too many chunks)
- Irrelevant or semi-relevant matches
- Conflict between retrieved chunks
- Poorly compressed facts

---

## 🧠 2. The RAG Stack (Advanced)

Upgrade your RAG with:
1. **Query rewriting**
   - Rewrite vague query into richer search intent
2. **Chunk re-ranking**
   - Use LLM to rank retrieved chunks by helpfulness
3. **Compression**
   - Summarize chunks before injecting them
4. **Verification**
   - Let an agent check whether the answer is supported

---

## 🔍 3. Query Rewriting

Raw query:
> “Can I get a refund?”

Better rewritten:
> “Company refund policy for digital purchases timeframe”

✅ Use LLM to rewrite queries before embedding:
```js
callLLM("Rewrite user query for better doc search: " + input);
```

---

## 📏 4. Chunk Re-Ranking

After retrieving 5 chunks:
- Ask LLM:
> “Which of these best answer the user’s query?”

Filter top 2 based on:
- Overlap
- Specificity
- Keyword match

✅ This filters out “technically close but useless” chunks

---

## 🧩 5. Chunk Compression

Injecting full 300-word chunks = expensive

Solution:
- Use summarizer agent to compress into 1–2 bullet points
- Store compressed + original for use in different models

✅ SLMs benefit even more from pre-compressed input

---

## ⚖️ 6. Chunk Conflict Resolution

What if retrieved chunks say:
- Chunk A: “Refunds allowed within 14 days”
- Chunk B: “Refunds not allowed for digital items”

You need:
- Agent to compare & merge answer OR
- Reranker to pick based on question type

✅ LLM chaining works best: Retriever → Reasoner → Formatter

---

## 🔄 7. Context Design for SLMs vs LLMs

| Concern | LLM | SLM |
|--------|-----|-----|
| Max context | 8K–32K+ | 2K–4K |
| Token cost | High | Low |
| Tolerance to noise | Higher | Lower |
| Needs compression | Sometimes | Almost always |

✅ SLMs need:
- Shorter context
- More compressed, coherent chunks
- Explicit formatting

---

## 🔬 8. Mini Lab: Query Rewrite + Chunk Filter + Verifier

Task:
1. Take a vague query (e.g., “Can I return a download?”)
2. Rewrite query with LLM
3. Retrieve 5 chunks from doc store
4. Re-rank with LLM → pick top 2
5. Compress → inject into prompt
6. Run answer agent
7. Run verifier agent to check: “Did this answer use context?”

✅ Save pipeline to `/labs/advanced_rag_pipeline.js`

---

## ✅ Key Takeaways

- Great RAG ≠ more chunks — it’s about better chunks.
- Rewrite vague queries before retrieval.
- Re-rank and compress chunks to reduce hallucination risk.
- Use verification agents to ensure answers are grounded.
- Design smaller, sharper context packs for SLMs.

---

## 🗂️ Your Day 8 Task

1. Pick a weak RAG flow from earlier (e.g., refund policy).
2. Add:
   - Query rewrite step
   - Reranker agent
   - Chunk compression
   - Verifier step
3. Compare:
   - Naive RAG vs Advanced RAG output
   - Cost and context token use
4. Save to `/labs/advanced_rag_upgrade_report.md`

✅ Next: MLOps, Model Serving, and Scaling to Production
