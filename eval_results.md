# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set of 10 support tickets.

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| Variant A (simple prompt) | 10 | 10 | 100% |
| Variant B (detailed prompt) | 10 | 8 | 80% |

**Rubric used by the judge:**

> Direct label comparison — predicted label must exactly match the expected label.

**Verdict:**

> Variant A (simple prompt) won with a perfect 10/10 pass rate against Variant B's 8/10.
> Surprisingly, adding more detail to the prompt hurt performance — the extra label definitions
> confused the model on borderline cases. For small models like llama3.2:3b, simpler prompts
> tend to be more reliable.

**A case where the judge looked wrong:**

> "Just wanted to say the new UI looks really clean!" — Variant B predicted "feature_request"
> which the judge marked as FAIL. However, a human could argue this is borderline:
> it mentions the UI, which could imply a feature-related comment. The true label "general"
> is correct, but the judge's FAIL here feels harsh.