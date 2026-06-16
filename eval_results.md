# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set with a judge LLM and an explicit rubric.

| Variant | Cases | Passed | Pass rate |
| :--- | :--- | :--- | :--- |
| Few-Shot Prompting | 10 | 7 | 70.0% |
| Embeddings + Nearest-Neighbor | 10 | 7 | 70.0% |

**Rubric used by the judge:**
> Is the predicted answer correct or logically equivalent based on the expected true label? Respond with exactly one word, either 'PASS' or 'FAIL'. Do not include any other text.

**Verdict (2–3 sentences):**
> Both variants achieved an equal pass rate of 70.0%, making this a tie rather than a clear winner. We can generally trust the judge LLM for this task because it consistently enforces label format and rejects noisy or malformed outputs. However, since both the classifier and the judge run on the same llama3.2 model, there is a risk of correlated errors — the judge may be lenient toward outputs that share its own generation patterns.

**A case where the judge looked wrong:**
> During the Few-Shot evaluation on one ticket, the local model generated extra words alongside the correct label (e.g., "Billing department" instead of "Billing"). The judge marked this as FAIL, which correctly enforces strict formatting, but the underlying prediction was semantically right — this reveals that the judge conflates formatting errors with reasoning errors.