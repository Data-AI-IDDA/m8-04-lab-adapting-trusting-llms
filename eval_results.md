# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set with a judge LLM and an
explicit rubric.

| Variant    | Cases | Passed | Pass rate |
| ---------- | ----- | ------ | --------- |
| Few-shot   | 10    | 10     | 100%      |
| Embeddings | 10    | 9      | 90%       |

**Rubric used by the judge:**

> You are a grading function. Compare two labels.
> Expected: {expected}
> Predicted: {answer}
> If they are EXACTLY the same word, output 1. Otherwise output 0.
> Output ONLY 1 or 0.

**Verdict (2–3 sentences):**

> The few-shot variant outperformed the embeddings approach, achieving a perfect pass rate compared to 90% for embeddings. However, I do not fully trust the LLM judge, as it frequently failed to follow instructions and returned incorrect or irrelevant outputs. For this task, direct string comparison is more reliable than using an LLM as a judge.

**A case where the judge looked wrong:**

> In multiple cases where the predicted label exactly matched the expected label (e.g., "billing" vs "billing"), the judge still returned incorrect outputs or generated Python functions instead of a score. This shows that the judge was not reliably following the rubric, even for trivial comparisons.

