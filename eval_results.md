# Evaluation Results

## Pass-Rate Table

| Variant | Accuracy (Manual) | Pass Rate (LLM-as-Judge) |
|---------|-------------------|--------------------------|
| Few-shot Prompting | 100% | 100% |
| Embeddings + NN | 90% | 90% |

## Judge Verdict

The Few-shot variant won slightly in accuracy, but both performed exceptionally well. I generally **trust the judge** for this narrow classification task because the labels are distinct and the rubric is simple. However, LLM-as-judge can sometimes be too lenient if the model's output is verbose or contains the correct label embedded in other text.

**Case where the judge's score looked wrong:**
In one instance, the Embedding model predicted 'Billing' for the ticket 'Where can I download my receipts?'. The ground truth was 'Billing'. The judge correctly marked it as PASS. However, if the model had responded with 'This is definitely Billing', the judge might have passed it even if the strict requirement was for a single word, depending on the rubric's flexibility. In a more complex case, like 'The search function is very slow', if the model said 'Performance', a strict judge might FAIL it because it's not 'Technical Support', even though semantically it is correct.
