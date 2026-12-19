---
title: "DSPy 5: Optimizers: compile against a metric"
date: 2026-12-19 10:00:00 +0700
categories: [ai]
lang: en
series: dspy
permalink: /courses/dspy/5-optimizers/
series_order: 5
description: "Let GEPA tune your prompts against a metric, save the result, and know where to go next."
---

This is the last lesson of [the course]({{ '/courses/dspy/' | relative_url }}). You have a signature, a module and a metric, so now you can let DSPy do the tuning.

## What an optimizer does

An optimizer takes your program, your examples and your metric. It tries changes to the prompts and the demonstrations, keeps what scores higher, and returns a better program. The landing page of the docs features **GEPA**:

```python
optimizer = dspy.GEPA(metric=accuracy, auto="medium")
optimized = optimizer.compile(dspy.Predict(Extract), trainset=trainset)
```

The `auto` setting trades cost for effort. The docs' own demo goes from 62% to 89% on 200 examples for about $2. Those numbers are theirs, and yours will differ.

## Save and load

```python
optimized.save("extract_v2.json")

prog = dspy.Predict(Extract)
prog.load("extract_v2.json")
```

The saved file holds the tuned prompts. Keep it in version control with your code.

## Other optimizers

| Optimizer | Idea |
|---|---|
| `GEPA` | Reflects on failures and rewrites instructions |
| `MIPROv2` | Searches over instructions and demonstrations |
| `BootstrapFewShot` | Builds demonstrations from your own successful runs |
| `BootstrapFinetune` | Fine-tunes model weights from those runs |

The docs have a page, "Choosing an optimizer", that helps you pick.

## The whole workflow

1. Write a signature.
2. Pick a module.
3. Collect examples and a metric.
4. Optimize.
5. Save and deploy. When the model changes, optimize again.

## Where to go next

- [Getting Started](https://dspy.ai/current/getting-started/program-dont-prompt/)
- [Tutorials](https://dspy.ai/current/tutorials/) on RAG, agents, classification and more
- [API reference](https://dspy.ai/current/api/)
- [Cheatsheet](https://dspy.ai/current/cheatsheet/)

## Exercise

Run `dspy.GEPA` on your 10 examples from lesson 4, with `auto="light"` if your version offers it. Evaluate before and after on examples the optimizer did not see.
