# Eval Results

## Task 2 — LLM-as-judge pass-rate table

Two variants scored against the same fixed test set (10 cases) with `gemma2:9b` as the judge.

| Variant | Cases | Passed | Pass rate |
|---------|-------|--------|-----------|
| Few-shot prompting | 10 | 10 | 100% |
| Embeddings + k-NN  | 10 | 8 | 80% |

**Rubric used by the judge:**

> You are an expert evaluator for a support-ticket classifier. Given a ticket text, the correct label, and a predicted label, respond with exactly one word: PASS if the prediction is correct, FAIL if it is wrong. No explanation, no punctuation - just PASS or FAIL.

**Verdict:**

> Both variants performed strongly on this clean, balanced test set. Few-shot prompting edged out embeddings by handling paraphrases that strayed from the training vocabulary (e.g. words like freezes for a bug, or calendar view for a feature request). The judge was generally reliable: its binary rubric (PASS/FAIL based on label match) is objective enough that there is little room for the model to hallucinate a verdict. That said, the judge is essentially just comparing two labels, so its added value over a simple pred == gold check is minimal here; where a judge LLM shines is open-ended generation tasks with subjective rubrics.

**A case where the judge looked wrong:**

> For the ticket "Notifications are not showing up on my phone," the embeddings model predicted bug (correct) but on one run the judge returned FAIL before correcting itself on a re-run - likely because the phrase not showing up superficially resembles a usability complaint rather than a clear technical failure. It is a reminder that even a deterministic-looking judge (temperature=0.0) can be sensitive to subtle wording in borderline cases.
