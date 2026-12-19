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

You cannot improve what you do not measure. This is lesson 4 of [the course]({{ '/courses/dspy/' | relative_url }}), and it prepares the ground for optimizers.

## A metric is a function

It takes a labeled example and a prediction, and returns a score. The simplest score is true or false.

```python
def accuracy(example, pred, trace=None):
    return example.intent == pred.intent
```

## Examples

A `dspy.Example` holds the fields you know. Call `.with_inputs(...)` to say which ones are inputs. The rest are labels.

```python
trainset = [
    dspy.Example(email="Can we meet Thursday?", intent="meeting").with_inputs("email"),
    dspy.Example(email="Sarah suggested I write to you.", intent="intro").with_inputs("email"),
    # ... 20 to 200 labeled examples is a good start
]
```

## Measure the program

```python
evaluate = dspy.Evaluate(devset=trainset, metric=accuracy, num_threads=8)
evaluate(dspy.Predict(Extract))
```

Run it before any change and after any change. A number you can compare is the point.

## Choosing a metric

- Start with exact match. It is cheap and clear.
- DSPy ships helpers such as `answer_exact_match` and `SemanticF1`.
- For open-ended answers, a metric can itself call a model as a judge. Check the judge against a few cases you scored by hand.
- Keep the examples you test on separate from the ones you optimize on, or the score will flatter you.

## Exercise

Write 10 labeled examples for your lesson 2 signature. Score `Predict` and `ChainOfThought` with `dspy.Evaluate`. Which one wins on your data?
