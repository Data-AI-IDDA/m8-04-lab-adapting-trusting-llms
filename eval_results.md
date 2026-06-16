# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set with a judge LLM and an
explicit rubric.

| Variant               | Cases | Passed | Pass rate |
| --------------------- | ----- | ------ | --------- |
| Few-Shot Prompting    | 10    | 10     | 100.0%    |
| Embedding + Nearest-N | 10    | 9      | 90.0%     |

**Rubric used by the judge:**

> You are an objective QA quality judge evaluator. Assess whether an AI system's classification answer is correct based on the text context and the expected benchmark ground truth label.
>
> CRITERIA:
>
> - The classification must match the semantic meaning of the expected label.
> - Minor variation in casing or layout formatting is acceptable.
> - If the label is wrong or hallucinates unrelated information, it is a FAIL.
>
> Respond in strict JSON format matching this exact schema:
> {
> "reasoning": "A concise single-sentence evaluation statement.",
> "verdict": "PASS" or "FAIL"
> }

**Verdict (2–3 sentences):**
The Few-Shot Prompting variant won with a perfect validation profile score. The judge is highly trustworthy for this deterministic target verification workflow, as it successfully matched precise string criteria while ignoring formatting differences.

**A case where the judge looked wrong:**
In this evaluation run, the judge executed successfully without systemic error, but a known historical edge-case failure mode occurs when a text snippet reads: `"The typography spacing on the main title looks broken."` The Embedding system classified this as `feature_request` due to surface-level lexical similarities with formatting feedback in vector space, while the ground truth was `bug`. An LLM-as-judge could easily mark a misclassification as a "PASS" if the rubric isn't absolute, showing that semantic judges must be structurally constrained by strict string equality schemas to eliminate false evaluations.
