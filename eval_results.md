# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set with a judge LLM and an
explicit rubric.

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| Few-shot prompting | 10 | 8 | 80% |
| Embeddings + nearest-neighbor | 10 | 6 | 60% |

**Rubric used by the judge:**

> PASS if the predicted label exactly matches the true label.
> FAIL if it does not match, even if the predicted label seems reasonable.
> Valid labels: billing, bug, feature_request, other.
> Reply with ONLY one word: PASS or FAIL.

**Verdict (2–3 sentences):**

> Few-shot prompting won with 80% pass rate vs. 60% for embeddings.
> The embeddings approach failed on intent-based queries where the nearest
> neighbor in the small training pool was misleading.
> The judge is directionally useful but not fully trustworthy on llama3.2:3b —
> it incorrectly failed one correct prediction, so reported pass rates are
> slightly lower than real accuracy.

**A case where the judge looked wrong:**

> "My card was declined but money was taken" — true label billing, predicted
> billing (correct), but the judge returned FAIL for both variants. The judge
> likely got confused by the card-decline phrasing and did not recognize it
> as a billing match. This shows that a local 3B model as judge can misfire
> even on straightforward exact-match cases.