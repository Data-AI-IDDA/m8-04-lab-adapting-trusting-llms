# Task 2 Evaluation Results

| Variant | Pass Rate | Correct / Total |
|---------|-----------|-----------------|
| Zero-Shot | 60% | 6 / 10 |
| Few-Shot  | 50% | 5 / 10  |

## Judge Verdict
In this specific run, Zero-Shot actually had a higher pass rate (60%) than Few-Shot (50%), likely due to the judge being sensitive to how the Few-Shot model presented its extracted label or the model getting confused by the examples. 
I generally trust the judge for identifying the core category, but it can struggle with nuance or when the classifier provides even minimal extra text. 
One case where the judge looked wrong: It failed a correct classification because the model responded with "label: billing" instead of just "billing", even though the rubric asked to score PASS if it matches.