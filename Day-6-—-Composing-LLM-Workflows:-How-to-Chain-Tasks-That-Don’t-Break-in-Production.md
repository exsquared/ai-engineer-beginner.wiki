## 🎯 Learning Outcome

By the end of this lesson, you’ll:
- ✅ Learn how to decompose large goals into reliable LLM subtasks.
- ✅ Know when to reuse one agent vs split into multiple steps.
- ✅ Understand how to pass context between chained LLM calls.
- ✅ See how to catch and recover from failures mid-chain.
- ✅ Use control logic to orchestrate LLMs, tools, and APIs together.
- ✅ Build real-world flows that mix summarization, classification, and generation.

---

## 📚 1. Why Compose Workflows?

LLMs are great at one thing at a time:
- Summarize
- Rephrase
- Extract
- Answer

But real use cases often need **sequences** of steps:
- “Summarize this email → write a reply → classify tone → save response”

Trying to do this in one prompt leads to:
- Long, brittle prompts
- Confusing logs
- Harder debugging

✅ Composing small, clear steps = testable, cheap, explainable

---

## 🧩 2. From Task → Chain

Break big tasks like:
> “Turn this interview transcript into a summary + 3 insights + draft tweet thread.”

Into:
1. Summarize the transcript
2. Extract 3 key insights
3. Generate a tweet thread from insights

Each step has:
- Its own prompt
- Output format
- Test suite
- Retry logic

---

## ⚙️ 3. Designing the Chain

Ask:
- 🔹 Does this step need to read what came before?
- 🔹 Will the output be reused elsewhere?
- 🔹 Can I cache intermediate results?
- 🔹 Can I rerun only part of the chain?

This lets you optimize:
- Cost
- Latency
- Failure recovery

---

## 🧠 4. Memory: Passing Context Between Steps

Each LLM call is stateless — you pass the full input every time.

If Step 2 needs Step 1’s output:
- Save it
- Clean it
- Pass it back in as input

```js
const summary = runPrompt("summarize", transcript);
const insights = runPrompt("extract_insights", summary);
const tweets = runPrompt("write_tweets", insights);
```

✅ Clean output → clean input → better generation

---

## 🔌 5. Mixing Prompts, Tools, and APIs

Not everything needs to be an LLM call.

If Step 3 is “fetch real-time stock price” → call an API, not GPT.

Use logic like:
```js
if (intent === 'summarize') runPrompt('summarizer', input);
else if (intent === 'get_stock_price') callStockAPI(input);
```

✅ Smart chains blend AI + code.

---

## ⚠️ 6. Failure Recovery

Things break:
- Bad prompt output → invalid format
- Latency timeout
- LLM drift → weird answer shape

Add:
- Try/catch or error logs
- Schema validation
- Fallbacks: “Sorry, that part failed. Here’s what we have so far.”
- Logs for input/output of every step

---

## 🔍 7. Chain Composition Patterns

| Pattern | Example |
|--------|---------|
| Linear | A → B → C (summarize → rephrase → generate) |
| Forked | A → B1 + B2 (summarize → title + tweet + summary) |
| Conditional | If X → A else B (intent → route) |
| Retry | A → validate → retry if fail |

✅ Use the pattern that matches your user flow.

---

## 🔬 8. Mini Lab: Build a Feedback Processor

Input: *“Here’s 100 customer reviews.”*

Goal:
- Step 1: Summarize main themes
- Step 2: Classify sentiment
- Step 3: Draft 2-line reply to negative feedback

Use:
- JSON outputs
- Retry on invalid parse
- Save intermediate steps

---

## ✅ Key Takeaways

- Don’t shove everything into one prompt.
- Split work into reusable, clean, testable LLM calls.
- Control flow = flexibility + debuggability.
- Blend LLMs + tools + APIs for reliability.
- Log every step. Fail predictably. Retry safely.

---

## 🗂️ Your Day 5 Task

1. Pick a multi-step task you’ve done manually (e.g. reply to customer complaints).
2. Break it into 2–4 steps.
3. Write prompts for each step.
4. Chain them with memory passing and logging.
5. Add 1 failure path with retry logic.
6. Save your chain to `/chains/feedback_processor.js`

✅ Up next: Challenge Lab — test your real-world readiness.
