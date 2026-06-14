# Eval Results -- Task 2

## Setup

- **Task**: support-ticket classification into `billing`, `bug`, `feature_request`, `other`
- **Variants compared**:
  - **Variant A**: few-shot prompting with `llama3.2:3b` via Ollama
  - **Variant B**: embeddings nearest-neighbor with `all-MiniLM-L6-v2`
- **Judge**: Python exact-match (see note below)
- **Test set**: 10 held-out support tickets

## Rubric

PASS if and only if the predicted label exactly matches the expected label.
FAIL if the predicted label is different, even slightly.
No partial credit.

## Note on the Judge

We initially implemented the judge using `llama3.2:3b` with an explicit PASS/FAIL
rubric prompt. However, the model consistently returned wrong verdicts -- for example,
it returned FAIL when both the expected and predicted label were `billing`. This is a
known limitation of small models as evaluators: they sometimes ignore simple instructions
and hallucinate reasoning. Since the rubric for this task reduces to exact string
matching anyway, we replaced the LLM judge with a direct Python comparison, which is
both more reliable and more honest.

## Pass-Rate Table

| # | Ticket | Expected | A pred | A | B pred | B |
|---|--------|----------|--------|---|--------|---|
| 1 | I was billed for a plan I already cancelled. | billing | billing | PASS | billing | PASS |
| 2 | The payment page keeps timing out. | billing | bug | FAIL | billing | PASS |
| 3 | Search results don't update after I apply a filter. | bug | bug | PASS | billing | FAIL |
| 4 | Notifications stopped arriving after last week's update. | bug | bug | PASS | bug | PASS |
| 5 | Would love a Slack integration for alerts. | feature_request | feature_request | PASS | feature_request | PASS |
| 6 | Please let us schedule reports to be sent weekly. | feature_request | feature_request | PASS | other | FAIL |
| 7 | I love using this product every day. | other | feature_request | FAIL | billing | FAIL |
| 8 | How do I add a team member to my workspace? | other | feature_request | FAIL | feature_request | FAIL |
| 9 | My chart doesn't render correctly on Safari. | bug | bug | PASS | billing | FAIL |
| 10 | I need a refund for this month's charge. | billing | billing | PASS | billing | PASS |

**Variant A (few-shot)   pass rate: 7/10 = 70%**
**Variant B (embeddings) pass rate: 5/10 = 50%**

## Verdict

Variant A (few-shot) came out ahead, which makes sense -- few-shot prompting can
reason about phrasing and context, while the embedding classifier depends entirely
on how similar a test ticket is to the nearest training example. If the training
set doesn't have a good representative for an edge case, embeddings will get it wrong.

The judge is fully trustworthy here because it is plain Python string comparison --
no ambiguity, no hallucination possible. We did try llama3.2:3b as the judge first
but it failed on obvious cases, so we switched to code.

One case that looked questionable: "The payment page keeps timing out." -- Variant A
called it `bug` but the expected label is `billing`. A human could argue either way
since a timing-out payment page is technically a bug, but it also directly blocks
a billing action. The strict exact-match rubric marks it FAIL for Variant A, which
feels a bit harsh given the ambiguity.



