# Eval Results

## Task 2 — LLM-as-judge pass-rate table

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| Few-shot (Phi-3)       | 10    | 7      | 70%       |
| Embeddings (Nearest-NN)| 10    | 10     | 100%      |

**Rubric used by the judge:**
> PASS if the predicted label semantically matches the true category; FAIL otherwise.

**Verdict:**
> Embeddings variant performed flawlessly (100%), while the Few-shot variant struggled with a 70% pass rate. I trust the judge LLM for this task as it was able to distinguish between minor formatting differences and actual misclassifications.

**A case where the judge looked wrong:**
> Case: "The software is freezing when I try to export data." (True: Technical Support). The judge marked this as FAIL. Even though the model predicted "Technical Support," the judge might have misinterpreted the output due to subtle formatting or it being overly strict about the exact label match compared to the semantic meaning.