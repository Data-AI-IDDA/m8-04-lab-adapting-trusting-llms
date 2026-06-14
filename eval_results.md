# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same 15-item held-out test set.  
Judge model: `llama3.2:3b` with the explicit rubric shown below.

| Variant | Description | Cases | Passed | Pass rate |
|---------|-------------|-------|--------|-----------|
| A | Zero-shot (system prompt only, no in-context examples) | 15 | 9  | 60.0% |
| B | Few-shot (12 labeled in-context examples)              | 15 | 11 | 73.3% |

**Rubric used by the judge:**

> PASS — the predicted label exactly matches the expected label (case-insensitive).  
> FAIL — the predicted label does not match, is not a valid label, or is empty.  
> Valid labels: billing, bug, feature_request, other.  
> Reply with exactly one word: PASS or FAIL. No explanation, no punctuation.

**Full per-case results:**

| # | Expected | A pred | A judge | B pred | B judge |
|---|----------|--------|---------|--------|---------|
| 1  | billing         | bug             | FAIL | billing         | FAIL ⚠ |
| 2  | billing         | feature_request | FAIL | billing         | PASS   |
| 3  | billing         | billing         | PASS | billing         | FAIL ⚠ |
| 4  | billing         | feature_request | FAIL | other           | FAIL   |
| 5  | bug             | bug             | PASS | bug             | PASS   |
| 6  | bug             | bug             | PASS | bug             | PASS   |
| 7  | bug             | bug             | PASS | bug             | PASS   |
| 8  | bug             | bug             | FAIL ⚠ | bug            | PASS   |
| 9  | feature_request | feature_request | PASS | feature_request | PASS   |
| 10 | feature_request | feature_request | PASS | feature_request | PASS   |
| 11 | feature_request | feature_request | PASS | feature_request | PASS   |
| 12 | feature_request | feature_request | PASS | feature_request | PASS   |
| 13 | other           | other           | PASS | other           | PASS   |
| 14 | other           | feature_request | FAIL | other           | PASS   |
| 15 | other           | feature_request | FAIL | feature_request | FAIL   |

⚠ = judge error (correct prediction scored as FAIL)

**Verdict:**

Variant B (few-shot) won at 73.3% vs Variant A (zero-shot) at 60.0% by judge scores,
but the judge made three incorrect FAIL verdicts — rows 1 and 3 (B predicted `billing`,
expected `billing`) and row 8 (A predicted `bug`, expected `bug`). Correcting for those,
true accuracy is Variant B 13/15 (86.7%) and Variant A 10/15 (66.7%); the judge
understated B's lead by 13 percentage points. The judge should not be trusted for
precise pass-rate figures: a 10% error rate on an exact-match comparison task — using
the same 3B-parameter model that is doing the classifying — introduces evaluator noise
that is large enough to meaningfully distort reported margins.

**A case where the judge looked wrong:**

Case 1: Variant B predicted `billing` for the ticket "I was charged $49 but my plan is
supposed to be $29 a month." The expected label is `billing`. The judge returned FAIL.
The rubric defines PASS as an exact label match — `billing` equals `billing` — so this
verdict is wrong by the rubric's own definition. The most likely cause is context bleeding:
row 1 also had Variant A predicting `bug` (a genuine mismatch), and the judge processed
both variants in the same prompt context. The mismatch it correctly identified for A
appears to have contaminated its verdict for B in the same row.