## 🎯 Learning Outcome

By the end of this lesson, you’ll:

- ✅ Understand what really happens when an LLM generates text — no magic.
- ✅ Know how tokens, transformers, and self-attention create coherent language.
- ✅ See how sampling settings shape creativity vs repeatability.
- ✅ Grasp why hallucinations happen — and why they can’t be eliminated by code alone.
- ✅ Learn where your real control levers are as a developer.
- ✅ Be able to explain these ideas to a PM, a client, or a skeptical architect.

---

## 📚 1. The Core Mental Model: Next Token Prediction

At the simplest level, an LLM is just a powerful next-token guesser.
It doesn’t store facts. It doesn’t reason like a human. It sees your prompt → slices it into tokens → then, word by word, it picks the next likely token based on statistical patterns it learned during training.

**Mini-Lab Example:**

Prompt: “The capital of France is ___”

90% of the time, the next token will be “Paris.”

If you add noise — “The capital of France is a beautiful city called ___” — the model might still say “Paris.”

But with more temperature, you might get “the City of Light” or “Paris, known for the Eiffel Tower.”

**Why It Matters:**

If your question is vague or has multiple “right-sounding” endings → the model might produce plausible nonsense.

---

## ⚙️ 2. Transformers & Self-Attention: The Secret Sauce

So how does the LLM “see” the whole prompt?

Older NLP models, like RNNs, read text step by step — like reading with a blindfold, word by word.

Transformers introduced self-attention, which changed the game:

- The model can look at every word in the prompt at the same time.
- It figures out how each word relates to every other word.
- It weighs these relationships to predict the next token with richer context.

**Mental Picture:**

Picture an orchestra: each word is an instrument. Self-attention is the conductor, balancing how loudly each word “plays” as the model figures out the next word.

Transformers have many self-attention heads, each attending to different patterns. These heads stack in layers. Each layer refines the understanding of meaning.

**Mini-Lab Example:**

Prompt: “The book that the professor assigned was challenging.”

Old models struggled with “what was challenging?” — the book or the professor?

Self-attention resolves this: it learns “book” and “challenging” are linked more than “professor.”

---

## 🗂️ 3. Tokens: The True Cost Unit

Your code doesn’t send whole sentences — it sends tokens.

A token is a chunk: a word, part of a word, or punctuation.

- “dog” → 1 token
- “dogs” → 2 tokens (root + suffix)
- “internationalization” → 4–5 tokens

**Why It Matters:**

- Every call: input tokens + output tokens = cost.
- More tokens → bigger context → more cost → more latency.
- For a high-volume app, sloppy token usage can kill your budget.

**Mini-Lab Example:**

Prompt 1: “Summarize this text in 2 lines.”

Prompt 2: “Please provide a detailed and clear summary of the following input in exactly two concise sentences.”

Same task → Prompt 2 uses more tokens → same outcome → higher cost.

---

## 📏 4. Context Window: Where Memory Ends

Transformers are powerful — but they have limits:

- GPT-4 Turbo: ~128K tokens
- Claude 3: ~200K tokens

This context window is the total budget for input + output.

If you go past it → oldest tokens get cut. Lose key context → output drifts.

**Production Slip Example:**

A real team built a knowledge bot for policies. They stuffed the entire policy manual in every prompt. As conversations grew, the beginning got trimmed. The chunk defining “Refunds must be under 30 days” got cut. The LLM happily approved 60-day refunds. Expensive mistake.

✅ Lesson: Chunk wisely. Keep relevant context in the window. Monitor token usage.

---

## 🔀 5. Sampling, Temperature, Top-p: Tuning Creativity vs Consistency

The LLM’s next token prediction can be:

- **Strict:** always pick the top option.
- **Flexible:** sample from top choices for variety.

You tune this with:

- **Temperature:** Higher temp = more randomness (0 = strict, 1 = creative).
- **Top-p (nucleus sampling):** Picks from the smallest set of tokens whose total probability adds up to p.

**Mini-Lab Example:**

Prompt: “Write a slogan for our new AI assistant.”

- Temp 0: “Your Smart AI Partner.”
- Temp 1: “Unlock Brilliance with AI — Your Digital Sidekick!”

Same prompt → different tone.

For legal or factual output, use temp near 0. For brainstorming, go higher.

---

## ⚠️ 6. Hallucinations: The Known Hazard

An LLM doesn’t know facts. It fills gaps with the most probable text. This can look impressively fluent — but be totally false.

**Mini-Lab Example:**

Prompt: “Who invented the holographic shoe cleaner in 1992?”

No such thing? The model might invent “Dr. Alan Brinley, a pioneer in digital footwear tech.” Totally fake — sounds real.

**Why It Happens:**

- The model only sees patterns.
- If no context grounds it, it guesses.
- If your question implies an answer exists, the model obliges.

**How to Reduce It:**

- Provide relevant facts (RAG).
- Use stricter prompts: “If unknown, say ‘I don’t know.’”
- Monitor output. Add disclaimers.

---

## 🔌 7. Hosted vs OSS Models: Control vs Convenience

**Hosted (OpenAI, Anthropic):**

- No infra. Just call the API.
- Scale instantly.
- Less tuning. Faster to ship.

**OSS (Llama 3, Mistral, Ollama):**

- More privacy.
- Total control.
- More MLOps work.

✅ Many real teams blend both: Hosted for general tasks, OSS for sensitive data.

---

## ⚙️ 8. Cost & Latency: Real-World Builder’s Check

Your PM might not care about tokens — your infra bill will.

- Token-heavy prompts = $$$
- Long outputs = $$$
- High temp + verbose = $$$
- Large models = slower responses

✅ Best practice:

- Limit output length.
- Keep prompts tight.
- Cache frequent calls.
- Use cheaper models when possible.

---

## 🎯 9. The Builder’s Control Levers

**What you *can* control:**

- Prompt structure.
- How you chunk context.
- How you inject relevant facts.
- How you tune temp/top-p.
- How you constrain output.
- How you log and monitor drift.

**What you *can’t* control:**

- The weights inside the model.
- Hallucinations in zero-context cases.
- Vendor-side model updates.

---

## ✅ Key Takeaway

An LLM is predictably unpredictable.

Your job isn’t to change the model — it’s to:

- Feed it smart prompts.
- Give it real context.
- Limit randomness when needed.
- Catch mistakes.

---

## 🗂️ Your Day 1 Task

1. Run a small test:
    - Call GPT-4 with `temp = 0` — same prompt 3 times → see consistency.
    - Change to `temp = 1` — same prompt → watch drift.
2. Measure token counts:
    - Write a short prompt → note input tokens.
    - Add filler words → note cost increase.
3. Summarize:
    - What do you see that confirms how sampling and tokens change cost + output?

✅ Store results in `/docs/llm-under-hood.md`.

---