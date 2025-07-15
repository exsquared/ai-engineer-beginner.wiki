## 🎯 Learning Outcome

By the end of this lesson, you’ll:
- ✅ Understand what SLMs are and how they differ from LLM APIs.
- ✅ Know where SLMs work well (and where they don’t).
- ✅ Be able to serve your own models locally with tools like Ollama and vLLM.
- ✅ Quantize and optimize models to reduce memory and latency.
- ✅ Understand how to design fallback strategies between SLMs and LLMs.
- ✅ Build real flows that combine SLMs, RAG, and orchestration.

---

## 📚 1. What Is a Small Language Model (SLM)?

An SLM is a smaller, often open-source model that:
- You can run locally or on your own infra
- Typically ranges from 1B to 13B parameters
- Has faster inference, lower memory, and predictable cost

Examples:
- `phi-2`, `phi-3-mini`, `Mistral-7B`, `LLaMA-3 8B`, `TinyLlama`, `Gemma-2B`, `Nous-Hermes-2`

✅ These models are fast, affordable, and transparent.

---

## ⚖️ 2. SLMs vs LLMs

| Feature | SLM | LLM (GPT-4, Claude) |
|--------|-----|---------------------|
| Size | 1–13B | 70B+ |
| Cost | Free or infra-only | API-based billing |
| Accuracy | Good for narrow tasks | Great for fuzzy tasks |
| Control | Full | None |
| Memory req | 4–16GB VRAM | 40–80GB (not self-hostable) |
| Latency | Fast | Variable |

---

## 🧠 3. Where SLMs Work Great

- Summarization
- Text classification
- RAG-based Q&A (with tight grounding)
- Paraphrasing, reformatting
- Title/tag generation
- Reasoning over short context

SLMs **struggle** with:
- Open-ended generation (e.g., creative writing)
- Long documents (limited context window)
- Ambiguous prompts

---

## 🧩 4. How to Serve SLMs Locally

Tools:
- **Ollama** — simplest, local dev (`ollama run phi3`)
- **vLLM** — fast inference server, scalable
- **LangChain Serve / LangServe** — serve as HTTP API
- **HuggingFace Transformers + PEFT** — full control, best for finetuning

✅ You can run these on your dev machine (8GB+) or scale on GPU-backed nodes.

---

## ⚙️ 5. How to Use SLMs in Practice

1. Run the SLM (e.g., Ollama, vLLM)
2. Send prompt from your app (same as with LLM API)
3. Add guardrails:
   - max tokens
   - structure prompts carefully (SLMs are sensitive to noise)
4. Validate outputs:
   - Use JSON schema
   - Add fallback if incomplete

```bash
ollama run phi3
```

```js
const result = await callLocalModel("phi3", "Summarize this...");
```

---

## 🧠 6. Quantization, Speed & Cost

Use:
- `GGUF`, `GGML`, or `AWQ` models to compress size
- 4-bit or 8-bit precision
- Reduce memory from 16GB → 4GB

✅ Tradeoffs:
- Lower precision = slightly less accuracy
- But enables inference on CPUs or low-end GPUs

---

## 🔁 7. SLM + LLM Fallback Strategy

Example:
- Step 1: Run with Phi-3 or Mistral
- Step 2: Validate result (format, completeness)
- Step 3: If broken → fall back to GPT-4

Use this to:
- Reduce cost
- Speed up responses
- Keep GPT-4 for the hard parts

---

## 🔬 8. Mini Lab: RAG with Phi-3 + LLM Fallback

Task:
- Use `phi-3` via Ollama to answer a question using RAG
- Chunk a doc → store in vector store (e.g. Chroma)
- Retrieve top 2 chunks → feed to Phi-3
- If output is incomplete or wrong → re-run with GPT-4

✅ Save flow to `/labs/slm_rag_fallback.js`

---

## ✅ Key Takeaways

- SLMs are fast, cheap, and under your control.
- Use them for narrow tasks with clear prompts.
- Serve locally using Ollama, vLLM, or LangServe.
- Quantize to save memory and deploy anywhere.
- Design fallback flows to handle edge cases via LLMs.

---

## 🗂️ Your Day 7 Task

1. Install and run `phi-3` or `mistral-7b` via Ollama or HuggingFace.
2. Create 3 small prompt templates (e.g., summarize, rephrase, label).
3. Run same prompts on GPT-4 → compare quality.
4. Build fallback if SLM output fails format check.
5. Save comparison to `/docs/slm_vs_llm_tests.md`

✅ Next up: Challenge Labs (Part 2) — Apply A2A + SLM to real problems.
