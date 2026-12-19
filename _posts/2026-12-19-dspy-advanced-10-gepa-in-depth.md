---
title: "DSPy Advanced 10: GEPA in depth"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "3. Evaluation and optimizers"
permalink: /courses/dspy-advanced/10-gepa-in-depth/
series_order: 10
description: "How GEPA spends its budget, why it keeps a frontier of candidates, and how to inspect a run."
---

The basic course showed GEPA as a loop: run, read the failures, rewrite the instructions, keep the best. This lesson opens the loop. You will learn how GEPA spends its budget, how it decides which candidate to improve next, and how to see what it did.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What makes GEPA different? | It reads written feedback, and it keeps a whole set of candidates. |
| Which model writes new prompts? | The reflection model, `reflection_lm`. |
| How do I limit cost? | Set exactly one of `auto`, `max_full_evals` or `max_metric_calls`. |
| How do I inspect a run? | `track_stats=True`, then `program.detailed_results`. |

## Two models, two jobs

| Model | Job | How often it is called |
|---|---|---|
| The task model, set in `dspy.configure` | Runs your program on the examples | Very often |
| The reflection model, `reflection_lm` | Reads failures and writes a new instruction | Once per attempt, or a few times |

The usual setup is a cheap task model and a strong reflection model. If you leave `reflection_lm` out, GEPA uses your configured model for both jobs.

Do not assume the reflection model is the cheap part. It is called rarely, but it is a costly model and reads long traces. The docs note that reflection often costs more than evaluation.

## The metric is the teacher

GEPA calls your metric with five arguments and expects a score and feedback.

```python
import dspy

def metric(gold, pred, trace=None, pred_name=None, pred_trace=None):
    if gold.urgency == pred.urgency:
        return dspy.Prediction(score=1.0, feedback="Correct.")
    return dspy.Prediction(
        score=0.0,
        feedback=f"Expected {gold.urgency}. The customer says they can still log in, so it is not an outage.",
    )
```

The feedback string goes into the reflection prompt exactly as you wrote it. If you return a bare number, GEPA does not complain. It tells the reflection model only "this run got a score of 0", and learns far less.

For a program with several predictors, GEPA calls the metric once for the whole program and once for each predictor it is working on, with `pred_name` set. Most people return the same score both times. When you can, use `pred_name` to say which step was at fault:

```python
    if pred_name == "triage":
        feedback = "The urgency was wrong."
    elif pred_name == "draft":
        feedback = "The reply did not mention the refund."
```

## Three ways to set the budget

You must choose one, and only one.

| Argument | Meaning | Use it when |
|---|---|---|
| `auto="light"`, `"medium"` or `"heavy"` | A preset. They try about 6, 12 or 18 candidates. | You are starting |
| `max_full_evals=N` | N full passes over the training and validation sets | You think in passes |
| `max_metric_calls=N` | A hard limit on metric calls | You need a firm cost limit |

To get a sense of scale: for a program with 2 predictors and 100 examples, the docs give about 1,330 metric calls for light, 1,740 for medium and 2,045 for heavy. Each metric call is one run of your program. Multiply by what one run costs you before you start.

## Which candidate gets improved next?

A simple optimizer would always improve its best candidate. GEPA does something smarter.

{% include dspya-gepa-pareto.html %}

GEPA remembers the score of every candidate on **every validation example**. A candidate is on the frontier when it is the best on at least one example. GEPA picks the next candidate to improve from that frontier, at random.

Why keep candidate A, whose average is lower than C's? Because A gets example 1 right and C does not. A knows something C is missing. If GEPA threw A away, that knowledge would be lost.

There is one more step, called **merge**. When two candidates win on different examples, GEPA can build a new candidate that takes instructions from both. In the picture, a merge of A and C might get all four examples right.

At the end, the winner is the candidate with the best average.

## A full run

```python
optimizer = dspy.GEPA(
    metric=metric,
    reflection_lm=dspy.LM("openai/gpt-5.4"),
    auto="light",
    num_threads=4,
    track_stats=True,
    log_dir="gepa_logs",
)

optimized = optimizer.compile(program, trainset=train, valset=val)
```

Always pass a `valset`. Without one, GEPA uses the training set to pick its winner, and the winner may only have learned those examples by heart.

## The settings worth knowing

| Setting | Default | What it does |
|---|---|---|
| `reflection_minibatch_size` | 3 | How many failed examples the reflection model reads at a time. Larger gives better proposals and costs more tokens. |
| `skip_perfect_score` | `True` | Examples that already score perfectly are left out of reflection, so it sees failures only. |
| `perfect_score` | 1.0 | Lower it when your metric never reaches 1.0. |
| `candidate_selection_strategy` | `"pareto"` | `"current_best"` always improves the leader. It is faster on simple tasks and explores less. |
| `component_selector` | `"round_robin"` | Which predictor to rewrite next. `"all"` rewrites every one together. |
| `use_merge` | `True` | Allows merging two candidates. |
| `max_merge_invocations` | 5 | The most merges in one run. |
| `num_threads` | `None` | Runs metric calls in parallel. |
| `failure_score` | 0.0 | The score when the metric raises an error. |

`num_threads` speeds up the evaluation part only. The reflect-and-rewrite steps happen one at a time. If the reflection model is the slow part, more threads will not help.

## Look at what happened

With `track_stats=True`, the result carries a full record.

```python
r = optimized.detailed_results

print(len(r.candidates))            # how many candidates were tried
print(r.val_aggregate_scores)       # the average score of each
print(r.best_idx)                   # which one won
print(r.parents)                    # which candidate each one came from
```

`log_dir` writes the proposed instructions and scores for each step to disk. Reading how a prompt grew step by step is the best way to understand your own task. `use_wandb=True` and `use_mlflow=True` send progress to those tools.

## What you get back

`compile` returns a new program. The winning instructions are written into each predictor's signature. Demos and the rest of your program are untouched. Save it:

```python
optimized.save("triage_gepa.json")
```

## Common mistakes

- **A bare number as the metric.** The feedback is the point of GEPA.
- **Setting two budget arguments.** GEPA refuses.
- **No validation set.**
- **Starting with a heavy run.** Check the cost of a light one first.
- **Generic feedback** such as "wrong answer". Say what the right answer was and why.

## Exercise

1. Write feedback for three different kinds of mistake in your task.
2. Run GEPA with `auto="light"` and `track_stats=True`.
3. Print `val_aggregate_scores` and `parents`. Draw the family tree of the winning candidate.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-10" %}

## Summary

- GEPA uses a task model to run and a reflection model to rewrite.
- The feedback in your metric goes straight into the reflection prompt.
- It keeps every candidate that is best on some example, and can merge two of them.
- Set one budget argument, pass a validation set, and use `track_stats` to see the run.

Next: [lesson 11, the BootstrapFewShot family]({{ '/courses/dspy-advanced/11-bootstrap-fewshot-family/' | relative_url }}).
