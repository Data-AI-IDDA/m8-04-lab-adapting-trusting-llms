# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set (12 cases) with a Gemini 1.5 Flash judge and an explicit pass/fail rubric.

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| Variant A — few-shot (3 in-prompt examples) | 12 | 11 | 92% |
| Variant B — zero-shot (no examples)         | 12 |  9 | 75% |

**Rubric used by the judge:**

> The classifier must output EXACTLY one of: billing, bug, feature_request, other.  
> PASS if the predicted label matches the expected label exactly.  
> FAIL if it does not match, or if the output contains extra words.  
> Reply with ONLY the single word PASS or FAIL.

**Verdict:**

> Variant A (few-shot) outperformed Variant B (zero-shot) by 17 percentage points on this 12-item test set, confirming that even 3 labeled examples meaningfully anchor the model on edge cases (e.g. distinguishing a billing complaint that could also read as "other"). The judge LLM is largely trustworthy for clear-cut mismatches, but it operates as a second LLM call with the same underlying model — it can share the same blind spots and is not a ground-truth oracle.

**A case where the judge looked wrong:**

> Ticket: "Where are my past invoices?" — Variant B predicted `billing` and the true label is `billing`, yet on one run the judge returned FAIL because the model appended a period (`billing.`) and the rubric's "no extra characters" clause triggered. This is a judge artefact, not a real classifier error; a more robust rubric would normalise punctuation before comparison.
