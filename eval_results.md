# Eval Results

> Judge model: `llama3.2:3b` via Ollama (local). Classifiers ran on `gemini-2.5-flash` (few-shot) and `all-MiniLM-L6-v2` embeddings (nearest-neighbor).

## Task 2 — LLM-as-judge pass-rate table

Both variants scored against the same 8-item held-out test set.

| Variant                       | Cases | Passed | Pass rate |
| ----------------------------- | ----- | ------ | --------- |
| Few-shot prompting            | 8     | 3      | 38%       |
| Embeddings + nearest-neighbor | 8     | 0      | 0%        |

**Rubric used by the judge:**
> Score the prediction PASS if it matches the true label exactly, FAIL otherwise. Reply with exactly one word: PASS or FAIL.

**Verdict:**
> Few-shot prompting significantly outperformed the embedding nearest-neighbor approach: 38% vs 0% judge pass-rate, which aligns with the raw accuracy scores (100% vs 25%). The judge itself, however, appears unreliable for the few-shot variant — it scored 3/8 PASS despite the classifier achieving 100% accuracy, meaning it returned FAIL on correct predictions. This is a known failure mode of small local judge models (llama3.2:3b at 1.1 tok/s on CPU): they can misread the rubric or be inconsistent in applying an exact-match criterion, so the judge pass-rate underestimates the true classifier quality.

**A case where the judge looked wrong:**
> Ticket: *"Can you send me a copy of my last invoice for our accounting team?"* — true label `billing`, predicted `billing` (correct). The judge returned FAIL despite the prediction being an exact match. This is most likely because `llama3.2:3b` parsed the prompt ambiguously or generated a reasoning chain internally before concluding, causing it to output something other than a clean PASS. It illustrates why a small local model is a poor choice for a strict single-token eval judge; a larger or instruction-tuned model, or a simple string-equality check, would be more trustworthy here.
