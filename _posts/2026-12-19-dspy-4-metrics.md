---
title: "DSPy 4: Metrics and evaluation"
date: 2026-12-19 10:00:00 +0700
categories: [ai]
lang: en
series: dspy
permalink: /courses/dspy/4-metrics-and-evaluation/
series_order: 4
description: "Score predictions with a metric function and measure a program with dspy.Evaluate."
---

This is lesson 4 of [the DSPy course]({{ '/courses/dspy/' | relative_url }}). So far you have judged your program by looking at a few answers. That does not scale, and it cannot tell you whether a change helped. In this lesson you learn to give your program a score. The optimizer in lesson 5 cannot work without one.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is an example? | One input together with the correct answer for it. |
| What is a metric? | A Python function that gives one prediction a score. |
| What does `dspy.Evaluate` do? | It runs your program on every example and reports the average score. |
| Why split the examples? | So that the final score is honest. |

## The idea in one picture

{% include dspy-evaluation.html %}

There are three pieces: examples, a metric, and the evaluator that joins them. We take them in order.

## Step 1: write examples

An example is an input with the answer you expect. In DSPy it is a `dspy.Example`.

```python
import dspy

examples = [
    dspy.Example(email="Checkout is down, nobody can pay!", urgency="high").with_inputs("email"),
    dspy.Example(email="How do I change my avatar?", urgency="low").with_inputs("email"),
    dspy.Example(email="I was charged twice. No rush.", urgency="low").with_inputs("email"),
    # ... add more
]
```

`.with_inputs("email")` matters. It tells DSPy that `email` is given to the program. Every other field, here `urgency`, is a **label**: the program never sees it, and only the metric does. It is like an exam where the student gets the questions and the teacher keeps the answer sheet.

Where do examples come from? The best ones are real cases from your own work: old emails, old tickets, old answers that a person checked. Twenty good examples are enough to start learning. More is better, and the docs' own tutorial uses 800.

## Step 2: write a metric

A metric is a function. It takes one example and the prediction for it, and returns a score. By convention the score runs from 0 to 1, and higher is better.

```python
def urgency_match(example, prediction, trace=None):
    return float(example.urgency == prediction.urgency)
```

That is a complete metric. It returns 1.0 when the program's answer equals the label and 0.0 when it does not. You can leave the `trace` parameter alone for now. DSPy uses it during optimization.

A metric can check several things and give part marks:

```python
def triage_score(example, prediction, trace=None):
    score = 0.0
    if example.urgency == prediction.urgency:
        score += 0.5
    if example.category == prediction.category:
        score += 0.5
    return score
```

## Step 3: run the evaluation

```python
evaluate = dspy.Evaluate(devset=examples, metric=urgency_match)

score = evaluate(dspy.Predict(Triage))
print(score)
```

`dspy.Evaluate` calls your program once for each example, calls the metric each time, and reports the average. Now you have a number. Change something, run it again, and compare.

Here is a fair test of lesson 3's question, "is `ChainOfThought` worth it?":

```python
print(evaluate(dspy.Predict(Triage)))
print(evaluate(dspy.ChainOfThought(Triage)))
```

If the two scores are close, keep `Predict`. It is cheaper.

## Split your examples

If you tune a program on some examples and then test it on the same ones, the score looks better than it really is. The program has seen the exam before. So split your examples into three groups before you start:

| Set | Who uses it | Share in the docs' tutorial |
|---|---|---|
| Training | The optimizer learns from it | 75% |
| Validation | The optimizer uses it to pick its best attempt | 12.5% |
| Test | You use it once at the end, for the score you report | 12.5% |

```python
import random

random.seed(0)
random.shuffle(examples)
n = len(examples)
train = examples[: int(n * 0.75)]
val   = examples[int(n * 0.75) : int(n * 0.875)]
test  = examples[int(n * 0.875) :]
```

Do not look at the test set while you work. It is your one honest check.

## When exact match is not enough

Exact match works for labels. It does not work for free text, because two good replies never use the same words. You have three choices:

- **Check a property with code.** Is the reply under 100 words? Does it contain the order number? Does it avoid a banned phrase?
- **Use a built-in metric.** DSPy has some, such as `dspy.SemanticF1`, for comparing the meaning of two texts.
- **Use a model as a judge.** Your metric can call another DSPy module that scores the answer. Check the judge by hand on a few cases first, because a judge can be wrong too.

Start with the simplest metric that catches your real failures. You can make it stricter later.

## Common mistakes

- **Forgetting `.with_inputs(...)`.** Then DSPy does not know which fields to pass to the program.
- **Too few or too easy examples.** If every example is easy, every program scores 100% and you learn nothing. Add the hard cases that worry you.
- **Testing on the training data.** The score will flatter you.
- **A metric that does not match your goal.** If users care about tone and your metric checks only length, you will optimize length.

## Exercise

1. Write 20 examples for `Triage` with `urgency` and `category` labels. Include five hard ones.
2. Split them into train, validation and test.
3. Score `Predict` and `ChainOfThought` on the validation set with `triage_score`. Which is better, and by how much?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspy-4" %}

## Summary

- An example is an input plus a label, and `.with_inputs` says which is which.
- A metric is a function that returns a score for one prediction.
- `dspy.Evaluate` gives you the average score, so every change can be measured.
- Keep a test set that you use only once.

Next: [lesson 5, optimizers]({{ '/courses/dspy/5-optimizers/' | relative_url }}).
