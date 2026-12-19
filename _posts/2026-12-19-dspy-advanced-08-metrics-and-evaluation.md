---
title: "DSPy Advanced 8: Metrics and evaluation in depth"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "3. Evaluation and optimizers"
permalink: /courses/dspy-advanced/8-metrics-and-evaluation/
series_order: 8
description: "The full metric signature, the three return types, built-in metrics, model judges and the Evaluate options."
---

In the basic course a metric was a function that returned 0 or 1. That is enough to start. This lesson covers the rest: the full metric signature, the three things a metric may return, the built-in metrics, a metric that uses a model as a judge, and the options of `dspy.Evaluate`.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What can a metric return? | A bool, a float, or a `dspy.Prediction` with a score and feedback. |
| Who reads the feedback? | Only GEPA. |
| What if my metric crashes? | That example gets the failure score, 0.0 by default. |
| What does `Evaluate` return? | An `EvaluationResult` with `.score` and `.results`. |

## The full metric signature

```python
def metric(gold, pred, trace=None, pred_name=None, pred_trace=None):
    ...
```

| Parameter | Meaning |
|---|---|
| `gold` | The labeled example |
| `pred` | The prediction your program made |
| `trace` | `None` during evaluation. A list of steps during optimization. |
| `pred_name`, `pred_trace` | Used by GEPA to ask about one predictor. See lesson 10. |

A metric is just a function. There is no base class and nothing to register. Because the last three parameters have defaults, a simple `(gold, pred)` function still works with `dspy.Evaluate`.

## Three return types

{% include dspya-metric-returns.html %}

```python
import dspy

def exact(gold, pred, trace=None):
    return gold.urgency == pred.urgency                       # bool

def partial(gold, pred, trace=None):
    return 0.5 * (gold.urgency == pred.urgency) + 0.5 * (gold.category == pred.category)   # float

def with_feedback(gold, pred, trace=None, pred_name=None, pred_trace=None):
    ok = gold.urgency == pred.urgency
    return dspy.Prediction(
        score=float(ok),
        feedback=None if ok else f"Expected {gold.urgency}: the customer can still use the product.",
    )
```

Bools become a percentage, floats become a mean, and a `Prediction` contributes its score. The feedback text has no effect on `Evaluate`. It exists for GEPA.

## One metric, two moods

`trace` tells your metric whether it is being used to **measure** or to **teach**.

```python
def reply_quality(gold, pred, trace=None):
    score = overlap(gold.reply, pred.reply)      # a number from 0 to 1
    if trace is not None:
        return score >= 0.8                      # optimizing: be strict
    return score                                 # evaluating: report the real number
```

During optimization, some optimizers use the metric to decide whether a run is good enough to become a demo. There you want a clear yes or no. During evaluation you want the fine-grained number. DSPy's own judge metrics work this way.

## Built-in metrics for text

| Metric | Checks |
|---|---|
| `dspy.evaluate.answer_exact_match` | `pred.answer` equals `example.answer`, or any one of a list of answers |
| `dspy.evaluate.answer_passage_match` | Some passage in `pred.context` contains the answer |
| `dspy.evaluate.SemanticF1` | A model judges how much of the meaning matches |
| `dspy.evaluate.CompleteAndGrounded` | A model judges whether the answer is complete and supported by the context |

The exact-match metrics clean the text before comparing. They lowercase it, remove punctuation, remove the words "a", "an" and "the", and squeeze spaces. So "The Eiffel Tower." matches "eiffel tower".

`SemanticF1` and `CompleteAndGrounded` call a model, so they cost money on every example. Their default threshold for a pass during optimization is 0.66.

## Write your own judge

When no rule can check the output, let a model judge it. A judge is a small DSPy program.

```python
class JudgeReply(dspy.Signature):
    """Judge a support reply. Is it polite, correct for the email, and does it give a next step?"""

    email: str = dspy.InputField()
    reply: str = dspy.InputField()
    score: float = dspy.OutputField(desc="from 0 to 1")
    feedback: str = dspy.OutputField(desc="one sentence on the biggest problem")

class ReplyJudge(dspy.Module):
    def __init__(self):
        super().__init__()
        self.judge = dspy.ChainOfThought(JudgeReply)

    def forward(self, example, pred, trace=None):
        j = self.judge(email=example.email, reply=pred.reply)
        return dspy.Prediction(score=j.score, feedback=j.feedback)

metric = ReplyJudge()
```

Because the judge is a module, you can inspect it and even optimize it. Before you trust it, score twenty replies by hand and compare. A judge that disagrees with you is measuring something else.

## The Evaluate options

```python
evaluate = dspy.Evaluate(
    devset=val,
    metric=with_feedback,
    num_threads=8,
    display_progress=True,
    display_table=5,              # show 5 rows
    max_errors=10,
    failure_score=0.0,
    save_as_csv="results.csv",
)

result = evaluate(program)
print(result.score)

for example, prediction, score in result.results:
    if not score:
        print(example.email, "->", prediction.urgency)
```

- All arguments are keyword-only.
- `result.results` holds one `(example, prediction, score)` triple per example. The fastest way to improve a program is to read the failures in this list.
- `save_as_csv` and `save_as_json` write the per-example results to a file.
- Older code passed `return_outputs` or `return_all_scores`. Those were removed and now raise an error. Use `result.results`.

## When things fail

If your program or your metric raises an error on an example, `Evaluate` does not stop. That example gets `failure_score`, and the run goes on. After `max_errors` failures it stops.

This is kind to long runs and dangerous for your numbers. A bug in the metric looks like a low score. When a score surprises you, turn on `provide_traceback=True` and read the errors.

## Common mistakes

- **Giving GEPA a bare float.** It runs, but it learns much less. Return feedback.
- **A judge you never checked by hand.**
- **Reading only the final score.** The failures in `result.results` tell you what to fix.
- **Hidden errors.** A crashing metric shows up as zeros.

## Exercise

1. Turn your basic metric into one that returns a score and feedback.
2. Write a metric that is strict when `trace` is set and gives part marks when it is not.
3. Run `Evaluate` with `display_table=5`, then print every failed example from `result.results`.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-8" %}

## Summary

- A metric returns a bool, a float, or a `Prediction` with score and feedback.
- `trace` lets one metric be strict for optimizing and detailed for evaluating.
- A judge is a module. Check it against your own scores.
- `EvaluationResult` gives you `.score` and the per-example `.results`.

Next: [lesson 9, choosing an optimizer]({{ '/courses/dspy-advanced/9-choosing-an-optimizer/' | relative_url }}).
