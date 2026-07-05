# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set (12 support tickets with
known labels) by a judge LLM with an explicit rubric. The judge is
**`llama3.2:3b` running locally via Ollama** — deliberately a *different* model
from the `gemini-2.5-flash` being evaluated, and local because this key's
Gemini free tier caps out at 20 requests/day/model, which cannot fit 24 judge
calls.

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| few-shot (gemini-2.5-flash)      | 12 | 12 | 100% |
| embeddings + 1-NN (all-MiniLM-L6-v2) | 12 | 10 | 83% |

**Rubric used by the judge:**

> You are grading a support-ticket classifier.
> You get a ticket, the expected label, and the label the system produced.
> PASS if the produced label identifies the same category of request as the
> expected label. FAIL otherwise, including empty or multi-label answers.
> Reply with exactly one word: PASS or FAIL.

**Verdict (2–3 sentences):**

> Few-shot won cleanly, 100% vs 83%. I trust the judge *on this task* — its 24
> verdicts agreed with exact-match ground truth 24/24 times — but that says
> little, because comparing two short label strings is nearly a string
> comparison, and a `==` check would have scored the same for free. An
> LLM judge earns its keep on open-ended outputs (summaries, explanations)
> where no exact match exists; using one here was for the exercise, not
> because the task needed it.

**A case where the judge looked wrong:**

> Honestly: none occurred in this run — all 24 verdicts matched ground truth,
> so I have no real disagreement to report. The closest borderline was
> *"Can I write a guest post for your blog?"* (expected `other`, embeddings
> predicted `feature_request`): the judge correctly said FAIL, but a request
> *to the company* to add a guest post is arguably a feature-of-the-relationship
> ask, and a rubric scoring "same category of request *in meaning*" could
> defensibly have passed it. A judge that never disagrees with a trivial
> exact-match check is also a warning sign in itself: it means the eval didn't
> stress the judge, not that the judge is reliable in general.
