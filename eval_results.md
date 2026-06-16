# Eval Results

Support-ticket classification (billing / bug / feature_request / other).
Two adaptation variants scored on 12 held-out tickets, judged by a local
`llama3.2:3b` LLM with an explicit 1-5 rubric (pass = score >= 4).

## Comparison

| Variant | Exact-match accuracy | Judge pass rate | Average judge score |
|---------|----------------------|-----------------|---------------------|
| few_shot | 75.0% | 50.0% | 3.83 |
| embeddings | 66.7% | 33.3% | 3.25 |

## Verdict

**few_shot** won on the judge with a 50.0% pass rate (avg score 3.83) versus **embeddings** at 33.3% (avg score 3.25).

## Do we trust the judge?

An LLM judge is a useful, fast proxy but it is **not ground truth**. It can
be confidently wrong, and here the judge is the same local model family as
the classifier, so it may share the same blind spots. Treat judge pass rate
as a signal to read alongside exact-match accuracy, not as a final score.

## Judge disagreement

The judge failed a prediction equal to the expected label:

- **few_shot**, ticket id 2: prediction `billing`, expected `billing`, score 3.
  Judge reason: plausible but not the best category for a billing issue
