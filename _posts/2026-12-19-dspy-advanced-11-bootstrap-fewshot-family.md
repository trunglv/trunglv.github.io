---
title: "DSPy Advanced 11: The BootstrapFewShot family"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "3. Evaluation and optimizers"
permalink: /courses/dspy-advanced/11-bootstrap-fewshot-family/
series_order: 11
description: "Five optimizers that choose demos: LabeledFewShot, BootstrapFewShot, BootstrapRS, KNNFewShot and InferRules."
---

A demo is a worked example placed inside the prompt: here is an input, and here is the right output. Demos are the oldest trick for improving a model's answers, and they still work well for format and style. DSPy has a family of five optimizers that do nothing but choose demos. This lesson explains how each one chooses.

{% include toc.html %}

## At a glance

| Optimizer | How it picks demos | Model calls at compile time |
|---|---|---|
| `LabeledFewShot` | Takes some training examples | None |
| `BootstrapFewShot` | Keeps the runs that pass your metric | A few |
| `BootstrapRS` | Tries many demo sets and keeps the best | Many |
| `KNNFewShot` | Picks the examples most similar to each input | At every call |
| `InferRules` | Turns the demos into written rules | Many |

## Where demos live

Every predictor has a plain list called `demos`.

```python
print(program.triage.demos)     # [] before optimization
```

All five optimizers fill this list. When you save the program, the demos are saved with it. So the optimizer only loads the list, and the saved program carries the result.

## LabeledFewShot: the honest baseline

```python
import dspy

baseline = dspy.LabeledFewShot(k=8).compile(program, trainset=train)
```

It takes up to `k` training examples and attaches them to every predictor. There are no model calls and no metric. It is very cheap, and it tells you how far plain examples get you. Run it first so that you have a number to beat.

## BootstrapFewShot: demos that passed the test

A labeled example has an input and a final answer. But a program with several steps needs demos for **each step**, and your data does not contain the outputs of the middle steps. Bootstrapping solves this.

{% include dspya-bootstrap.html %}

```python
optimizer = dspy.BootstrapFewShot(
    metric=exact,
    max_bootstrapped_demos=4,
    max_labeled_demos=16,
)
compiled = optimizer.compile(program, trainset=train)
```

Here is what happens:

1. DSPy makes a **teacher**, which by default is a copy of your own program.
2. The teacher runs on each training example.
3. Your metric checks the final result. If it passes, DSPy keeps the whole run, with the input and output of **every step**.
4. Those kept runs become demos for each predictor.

So a bootstrapped demo is a full worked run that is known to end well. That is the meaning of "bootstrap": the program produces its own teaching material.

With the defaults, each predictor gets up to 4 bootstrapped demos. The remaining places, up to 16 in total, are filled with plain labeled examples.

**The metric is the lever.** A strict metric gives you a few very good demos. A loose metric gives you many weaker ones. For a metric that returns a number, set the pass mark with `metric_threshold=0.8`.

**A stronger teacher is the standard upgrade.** Let a strong model produce the demos, and let a cheap model learn from them:

```python
optimizer = dspy.BootstrapFewShot(metric=exact, teacher_settings={"lm": dspy.LM("openai/gpt-5.4")})
```

One detail shows the care in the design. Before the teacher runs on an example, DSPy removes that same example from the teacher's own demos. Otherwise the teacher could copy the answer and learn nothing.

## BootstrapRS: try many sets

Which demos you end up with depends partly on luck. `BootstrapFewShotWithRandomSearch`, also named `dspy.BootstrapRS`, removes the luck by trying many sets.

```python
optimizer = dspy.BootstrapRS(metric=exact, num_candidate_programs=16, num_threads=8)
compiled = optimizer.compile(program, trainset=train, valset=val)
```

It builds many candidate programs with different shuffles and different demo counts, scores each on the validation set, and returns the best. Three of the candidates are fixed baselines: no demos, labeled demos only, and a plain bootstrap. So you can see at once whether the search beat the simple options.

Use `stop_at_score=0.9` to stop as soon as one candidate is good enough. The cost is about `num_candidate_programs` times the cost of one evaluation.

## KNNFewShot: different demos for each input

The optimizers above pick one fixed set of demos. But a billing email is best served by billing demos, and a bug report by bug demos.

```python
optimizer = dspy.KNNFewShot(k=3, trainset=train, vectorizer=dspy.Embedder("openai/text-embedding-3-small"))
compiled = optimizer.compile(program)
```

It turns every training example into an embedding once. Then, for each call, it finds the `k` training examples nearest to the input and uses them as demos.

The price is high: every call does a small bootstrap of its own, so every call makes extra model calls. Use it when you have a large training set and very different kinds of input.

## InferRules: from examples to rules

Demos are long. A rule is short. `InferRules` bootstraps demos and then asks a model to write general rules from them. The rules are added to the instructions.

```python
optimizer = dspy.InferRules(metric=exact, num_rules=10)
compiled = optimizer.compile(program, trainset=train, valset=val)
```

The good part is that you can read the rules, edit them and remove the wrong ones before you save.

## Two warnings

- **A metric that gives different answers for the same input corrupts everything here.** The demos are chosen by the metric. If the metric is random, your demos are a product of chance. Make the metric deterministic where you can. Where you cannot, use `BootstrapRS` with a validation set to average the noise out.
- **Demos can overfit.** Check the result on test data the optimizer never saw.

## Demos and instructions together

Demos and instructions fix different problems, and you can use both. One way is to run `GEPA` for the instructions and a bootstrap optimizer for the demos. `dspy.BetterTogether` exists to run optimizers in a sequence, and `MIPROv2` searches both at once.

## Common mistakes

- **Skipping the baseline.** Without `LabeledFewShot` you do not know what bootstrapping added.
- **A metric that passes everything.** Then weak runs become demos.
- **`KNNFewShot` on a high-traffic path.** Each call pays for a bootstrap.
- **Many rounds.** `max_rounds` above 2 or 3 costs more and rarely helps.

## Exercise

1. Compile with `LabeledFewShot(k=8)` and with `BootstrapFewShot`. Compare both on your test set.
2. Print `compiled.triage.demos`. Which are bootstrapped and which are plain?
3. Run `BootstrapRS` with 8 candidates. Did the search beat its three built-in baselines?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-11" %}

## Summary

- All five optimizers fill the `demos` list of each predictor.
- A bootstrapped demo is a full run that passed your metric, so the metric decides the quality.
- `BootstrapRS` searches many sets, `KNNFewShot` picks per input, and `InferRules` writes rules you can read.

Next: [lesson 12, adapters]({{ '/courses/dspy-advanced/12-adapters/' | relative_url }}).
