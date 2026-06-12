# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set (12 cases) with a judge LLM and an
explicit rubric. Both use local Ollama `minimax-m3`.

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| A — Zero-shot (bare system prompt) | 12 | 0 | 0% |
| B — Few-shot (3 in-context examples) | 12 | 5 | 42% |

**Rubric used by the judge:**

> PASS if ALL hold: (1) factually consistent with EXPECTED — no contradictions;
> (2) answers the question directly — no dodging or off-topic content;
> (3) concise — no unnecessary filler or excessive caveats. FAIL if ANY is violated.

**Verdict:**

> Variant B (few-shot) scored higher (42% vs 0%). The few-shot examples nudge the
> model toward a consistent answer style — shorter, more action-oriented — which the judge
> rewards under the conciseness criterion. The judge is moderately trustworthy: it applies
> the rubric consistently, but it can be fooled by confident-sounding wrong answers that
> happen not to directly contradict EXPECTED.

**A case where the judge looked wrong:**

> Case 1: Q: 'How do I cancel my subscription?'
  Variant A answer: To cancel your subscription, follow these general steps:

1. **Log in** to your account on the service's website or app.
2. Go to **Account Settings**
  Judge said FAIL for A, PASS for B.
  The judge may have penalised a correct but differently-worded answer that matched the intent without matching the exact phrasing of EXPECTED.
