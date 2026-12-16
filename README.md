# Prompt Engineering & AI Productivity

A practical toolkit for writing clear prompts, generating structured outputs, and using AI to support coding and research. Created for the Prompt Engineering & AI Productivity internship module.

## Learning objectives

- Apply zero-shot and few-shot prompting with roles, context, instructions, and constraints.
- Request structured output such as JSON.
- Use AI assistance for coding and debugging, then verify suggestions.
- Reuse prompts for summarization, email, resumes, coding, and research.

## Prompt formula

Specify **Role + Task + Context + Inputs + Constraints + Output format + Quality checks**. Replace bracketed fields before use. Avoid including passwords, API keys, private records, or confidential information in prompts.

## Reusable prompt toolkit

### 1. Zero-shot summary

> **Role:** You are a careful editor.  
> **Task:** Summarize the text below for [audience].  
> **Context:** The reader needs to decide [decision or use].  
> **Constraints:** Use plain language, preserve important facts and uncertainty, and do not add claims. Maximum [N] words.  
> **Output:** Three bullet points, followed by one sentence with the main takeaway.  
> **Text:** [paste source text]

### 2. Few-shot classification

> Label each message as `billing`, `technical`, or `other`. Return JSON with `label` and `reason`.  
> Examples: “I was charged twice” → `billing`; “The app crashes on login” → `technical`; “Thanks for the update” → `other`.  
> Classify this message: [message]

### 3. Structured extraction

> Extract the requested fields from the source. Do not infer missing values; use `null`. Return valid JSON only, matching this schema: `{"name":"string|null","date":"YYYY-MM-DD|null","action_items":[{"task":"string","owner":"string|null","due_date":"YYYY-MM-DD|null"}]}`. Check that the JSON is parseable.  
> Source: [text]

### 4. Email draft

> Draft a [tone] email to [recipient role] about [purpose]. Include [key facts]. Keep it under [N] words. Do not invent dates, promises, or attachments. Return a subject line and body; mark missing facts as `[confirm]`.

### 5. Resume tailoring

> Compare my resume [paste] with this role [paste]. Identify up to five relevant skills supported by my resume. Suggest truthful bullet rewrites using action + method + result. Do not invent metrics or experience; list missing evidence as questions.

### 6. Coding assistant

> **Task:** [feature or bug].  
> **Environment:** [language, version, framework].  
> **Relevant code or error:** [minimal reproducible snippet].  
> **Constraints:** Keep the change small, explain assumptions, and do not add dependencies unless necessary. First explain the cause and proposed approach, then show a patch and how to verify it. Flag uncertainty.

### 7. Research helper

> Research [question] for [audience and purpose]. Separate established facts from interpretation. For each factual claim, provide a source title, direct URL, and publication date. Prefer primary sources. If evidence is missing or conflicting, say so; do not fabricate citations.

## Example: structured task list

**Input:** “Maya will send the draft by 2026-12-20. Arun may review it next week.”

**Output:**

```json
{
  "action_items": [
    {"task": "Send the draft", "owner": "Maya", "due_date": "2026-12-20"},
    {"task": "Review the draft", "owner": "Arun", "due_date": null}
  ]
}
```

The second due date stays `null` because “next week” is ambiguous without a reference date.

## AI-assisted coding and debugging workflow

1. Reproduce the issue and record the exact error and expected behavior.
2. Share only the smallest relevant code sample; remove secrets and personal data.
3. Ask the assistant to explain the likely cause before suggesting a minimal patch.
4. Review the patch for correctness, security, and compatibility.
5. Run relevant checks yourself and compare actual results with expected results.
6. Record the prompt, change, check performed, and outcome.

**Debug prompt:**

> Given this error [error] and minimal code [snippet], list the most likely cause first. Explain why, suggest the smallest safe change, and give one focused check that would confirm the fix. Do not assume unshown files or dependencies.

## Prompt evaluation template

| Criterion | Score (1–5) | Notes |
|---|---:|---|
| Follows the requested task | | |
| Accurate; no unsupported claims | | |
| Output matches the requested format | | |
| Clear and useful for its audience | | |
| Respects constraints and privacy | | |

Test each prompt with at least three varied inputs. Save the input, output, score, and one improvement. For JSON, parse the result and check required keys and types. For summaries, compare claims with the source. For code, run relevant checks.

## Reusable workflow checklist

- [ ] State the task, audience, and context.
- [ ] Specify constraints and output format.
- [ ] Provide examples when consistency matters.
- [ ] Test normal, edge, and ambiguous inputs.
- [ ] Verify facts, formatting, and code independently.
- [ ] Remove sensitive data before using an AI tool.

