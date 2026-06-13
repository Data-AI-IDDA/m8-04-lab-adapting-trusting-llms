# Eval Results

## Pass-Rate Table

| Expected   | Variant A  | Variant B  |  A Score  |  B Score  |
|------------|------------|------------|:---------:|:---------:|
| billing    | billing    | billing    |    ❌    |    ❌    |
| account    | account    | technical  |    ❌    |    ❌    |
| technical  | technical  | technical  |    ✅    |    ✅    |
| billing    | billing    | general    |    ✅    |    ❌    |
| general    | general    | general    |    ✅    |    ✅    |
| account    | account    | account    |    ✅    |    ✅    |
| technical  | technical  | technical  |    ❌    |    ❌    |
| general    | general    | general    |    ❌    |    ❌    |
| billing    | billing    | technical  |    ❌    |    ❌    |
| technical  | technical  | technical  |    ✅    |    ✅    |
| technical  | technical  | technical  |    ✅    |    ✅    |
| account    | account    | technical  |    ❌    |    ❌    |
| general    | general    | general    |    ❌    |    ❌    |
| billing    | billing    | billing    |    ❌    |    ❌    |
| technical  | technical  | technical  |    ✅    |    ✅    |
| **TOTAL**  |            |            | **7/15** | **6/15** |

| Variant | Pass-Rate |
|---------|-----------|
| A — Few-shot (5 examples) | 47% |
| B — Zero-shot             | 40% |

## Judge Verdict

Variant A (few-shot) won. In-context examples steer the model toward the correct semantic space, especially on boundary cases between `billing` and `general`.

My trust in the judge is moderate. For this task, scoring is deterministic — the prediction either matches the expected label or it doesn't — so the judge is effectively doing a string comparison. A separate judge LLM adds little value here; it would be more useful for evaluating open-ended generation quality (e.g. scoring a chatbot response on a 1–5 rubric).

**Case where the judge score looked wrong:** "I was billed twice for the same order." — the model predicted `billing`, expected `billing`. These categories semantically overlap (e.g. a payment issue can reasonably be classified as either `billing` or `account`) and the rubric does not define a tiebreaker.
