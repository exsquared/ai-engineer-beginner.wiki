## 🎯 Learning Outcome

By the end of this lesson, you’ll:
- ✅ Understand why prompt design is the main lever to control LLMs.
- ✅ Learn the building blocks of a good prompt: system roles, instructions, examples, output constraints.
- ✅ Know how small prompt tweaks radically change cost, tone, and hallucination risk.
- ✅ See how to structure prompts for different tasks: classification, generation, summarization.
- ✅ Apply formatting constraints, retry logic, and evaluation patterns.

---

## 📚 1. Why Prompt Crafting Exists

LLMs predict the next token based on everything they’ve seen in the prompt.

Your prompt is the **entire brief**. If the brief is vague → so is the answer.

> Prompting is the API contract between your app and the model.

---

## 🧩 2. Anatomy of a Good Prompt

1. **System Role** — Sets the persona and tone.
2. **Clear Task** — Step-by-step instructions.
3. **Constraints** — Output length, format, structure.
4. **Context** — Optional injected facts or reference data.
5. **Examples** — For few-shot or consistency.

---

## 🧠 3. System Roles

Examples:
- “You are a legal writing assistant.”
- “You are a helpful customer support bot.”
- “You are a JSON-only classification tool.”

This is your “mode switch” for the model.

---

## 📏 4. Instructions and Constraints

Examples:
- “Summarize in 3 bullets, each under 10 words.”
- “Output JSON with keys: `summary`, `tone`, `sentiment`.”
- “Only use the provided context. If unsure, say ‘I don’t know.’”

---

## 🔄 5. Prompt Patterns by Task

### Classification
```
System: You are a JSON-only classifier.
User: Classify the following as [Positive, Neutral, Negative]. Output one label.
```

### Summarization
```
System: You are a summarizer.
User: Summarize this in 2 short bullets under 12 words.
```

### Generation
```
System: You are an email assistant.
User: Draft a polite 2-sentence thank-you note.
```

---

## 🔬 6. Prompt Failures and Recovery

- Prompt drift: add too much flexibility → style or format changes
- Hallucination: vague instructions → model guesses
- Retry logic: validate outputs, rerun if broken

Use:
- `temperature = 0` for consistency
- Output validators (JSON schema)

---

## 🧠 7. Builder Mini Lab

Write a prompt that:
- Asks the model to summarize feedback
- Limits it to 3 bullets, plain English, under 10 words each
- Forces JSON format

Run it with and without constraints. Observe differences.

---

## ✅ Key Takeaways

- Prompt = code. Version it. Test it.
- System role, structure, constraints are your guardrails.
- Don’t overspecify — don’t underguide.
- Every AI system starts with a prompt pattern.

---

## 🗂️ Your Day 3 Task

1. Write 3 prompts (summarize, classify, generate) with full system + user block.
2. Run them at temp 0 and 1.
3. Log when results change.
4. Add validation wrapper around output parser.
5. Save to `/prompts/prompt_testing_lab.md`

Next: Agent chaining and dynamic prompt routing.
