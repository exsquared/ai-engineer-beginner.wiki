## 🎯 Learning Outcome

By the end of this lesson, you’ll:
- ✅ Understand what a “small AI agent” actually is — no hype.
- ✅ Know why intent extraction is the **first step** to routing any natural user input.
- ✅ Be able to classify vague queries like “Can you rewrite this?” into structured actions.
- ✅ Learn how to build intent-to-action routers with LLMs or rules.
- ✅ Design prompt templates dynamically using slot-filling and context.
- ✅ Chain tasks: classification → generation → format.
- ✅ Use function calling (tool use) to enhance LLM capabilities.
- ✅ Avoid common mistakes when chaining LLMs in orchestration flows.

---

## 📚 1. What Is an “Agent”?

An agent is not a single LLM call. It’s a **system** that:
- Listens to input
- Interprets intent
- Chooses the right tools or actions
- Runs one or more LLM calls
- Returns the result

Think of it as:
> *LLM + memory + control logic + tool routing*

✅ You already built most parts — now we’ll wire them together.

---

## 🔍 2. Why Chaining Exists

Real tasks aren’t one step.

Example:
- “Can you summarize this email and reply politely?” →
  - Step 1: Classify → needs summary + reply
  - Step 2: Summarize email
  - Step 3: Generate reply from summary

Putting all this in one prompt = bloated, brittle, hard to debug.

👉 Chaining = breaking large prompts into reusable, traceable components.

---

## 🧠 3. Intent Extraction — The First Step

Before chaining, you must ask: *What is the user trying to do?*

This is **intent classification**.

Examples:
| User Says | Intent |
|-----------|--------|
| “What’s your refund policy?” | faq_refund_policy |
| “Can you rewrite this to sound legal?” | rewrite_formal |
| “Summarize this paragraph.” | summarize |
| “Extract action items from this.” | extract_actions |

This intent becomes your key to route to:
- A prompt template
- A generation step
- A retrieval flow

---

### ✅ How to Extract Intent

There are 3 strategies:

1️⃣ **Rule-based matching** (keywords, regex)  
- Fast, easy for known tasks  
- Brittle, fails for rewording or nuance

2️⃣ **LLM-based zero-shot classification**  
Ask GPT:  
> “What is the user trying to do?
Query: ‘Can you rewrite this to sound legal?’
Intent:”

3️⃣ **Fine-tuned classifier** (for large volumes)  
Train a simple model on labeled intents (e.g. with spaCy, sklearn, or BERT) — best for high-traffic use.

---

### ⚙️ Mini Intent Extractor in Node.js (LLM-based)
```js
const classifyIntent = async (query) => {
  const prompt = `What is the user trying to do?
Query: "${query}"
Intent:`;
  const response = await callLLM(prompt, { temperature: 0 });
  return response.trim();
};
```

---

## 📦 4. From Intent to Action: Prompt Routing

Once you have the intent, route it:

```js
switch(intent) {
  case 'summarize':
    runPrompt('summarizer', inputText);
    break;
  case 'rewrite_formal':
    runPrompt('rephraser_formal', inputText);
    break;
  default:
    runFallback(inputText);
}
```

This structure lets you:
- Version prompts independently
- Add fallback logic
- Handle failure gracefully

---

## 🧩 5. Prompt Slot Filling

Your prompts can be templates:

```js
const template = `You are a summarizer.
Summarize this:
---
{input}
---
Use plain English.`;
const filled = template.replace("{input}", userText);
```

✅ This makes your prompts modular, testable, and easy to scale.

---

## 🔌 6. Function Calling: When LLMs Trigger Tools

Sometimes the LLM’s job is just to **decide which tool to run**.

Example:
> User: “What’s the latest exchange rate?”  
LLM → detects intent = `call_api(exchange_rate)`  
→ your system fetches it from an external source

You can either:
- Use OpenAI’s function calling structure
- Or roll your own with tool routing

✅ This unlocks hybrid apps → LLM for parsing, APIs for data

---

## ⚠️ 7. Guardrails for Multi-Step Chains

Things go wrong when:
- Intent classification is vague → wrong tool runs
- Prompt parameters are sloppy → hallucinations increase
- One step fails silently → user gets bad result

✅ Add:
- Logging for each stage: input, intent, output
- Fallbacks: *“I didn’t understand. Can you rephrase?”*
- Timeouts and retry logic

---

## 🔬 8. Mini Lab: Your First Chain

1. Input: “Can you summarize this and draft a polite reply?”
2. Step 1: Intent → classify as `summarize_then_reply`
3. Step 2a: Run summarizer template → get bullet points
4. Step 2b: Run reply generator using summary
5. Step 3: Output JSON with both sections

✅ Prove: Chaining = clarity, composability, control

---

## ✅ Key Takeaways

- **Intent** is the first control point of any LLM-based app.
- Chaining beats monolithic prompts: more control, better debugging.
- Slot-filling makes prompt management sane.
- Function calling lets you mix AI with APIs.
- Good orchestration = fast, cheap, safe.

---

## 🗂️ Your Day 4 Task

1. Write 5 user queries with different intents.  
2. Run them through an intent extractor (LLM or rules).  
3. Map each intent to a prompt template.  
4. Build a router function → input → intent → action.  
5. Save your code and templates to `/labs/agent_router.js` and `/prompts/templates/`.

✅ Up next: **Day 5 — A2A + Complex Workflows + Safety Nets**
