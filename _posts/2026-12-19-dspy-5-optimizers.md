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

This is the last lesson of [the DSPy course]({{ '/courses/dspy/' | relative_url }}). You have a signature, a module, some examples and a metric. Now comes the part that makes DSPy different from other frameworks: an optimizer that improves your prompts for you.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What does an optimizer do? | It tries new prompts for your program and keeps the one that scores best. |
| What does it need? | Your program, your examples and your metric. |
| Which one do I start with? | `dspy.GEPA`, the one the docs teach first. |
| What do I get? | An improved program that you save to a file and load later. |

## What "optimize" means here

When you tune a prompt by hand, you do four things again and again: run it, look at what went wrong, rewrite the instructions, and check whether the new version is better. An optimizer does the same four things, on many examples, without getting tired.

Nothing about the model changes. The optimizer changes the text of the prompt: the instructions, and in some optimizers the worked examples shown to the model.

{% include dspy-gepa-loop.html %}

## Give the optimizer feedback, not only a score

GEPA learns faster when the metric says *why* an answer was wrong. So a GEPA metric can return a score together with a short note.

```python
import dspy

def urgency_feedback(example, prediction, trace=None, pred_name=None, pred_trace=None):
    if example.urgency == prediction.urgency:
        return dspy.Prediction(score=1.0, feedback=None)
    return dspy.Prediction(
        score=0.0,
        feedback=f"Expected {example.urgency}. High means the customer cannot use the product.",
    )
```

The function takes five parameters. You use the first two. GEPA fills in the others when it needs them.

Think of the feedback as the comment a teacher writes next to a wrong answer. "Wrong" teaches little. "Wrong: a billing question with no deadline is not urgent" teaches a rule.

## Run GEPA

```python
program = dspy.Predict(Triage)

optimizer = dspy.GEPA(
    metric=urgency_feedback,
    reflection_lm=dspy.LM("openai/gpt-5.4"),
    auto="light",
    num_threads=2,
)

optimized = optimizer.compile(program, trainset=train, valset=val)
```

What each part means:

| Argument | Meaning |
|---|---|
| `metric` | Your scoring function, with feedback. |
| `reflection_lm` | The model that reads the failures and writes new instructions. The docs suggest a stronger model here than the one your program runs on. |
| `auto` | How hard to try: `"light"`, `"medium"` or `"heavy"`. Light tries only a few candidate prompts and is the cheapest. |
| `num_threads` | How many calls run at the same time. Lower it if you hit rate limits. |
| `trainset` | The examples GEPA learns from. |
| `valset` | The examples GEPA uses to pick the best candidate. If you leave it out, GEPA reuses the training set, and the result can fit those examples too closely. |

An optimizer run costs money, because it calls the model many times. Start with `auto="light"` and a small number of examples to see what a run costs you.

## Check that it helped

Never trust an optimizer without a test. Use the test set from lesson 4, which the optimizer has not seen.

```python
evaluate = dspy.Evaluate(devset=test, metric=urgency_match)

print("before:", evaluate(program))
print("after: ", evaluate(optimized))
```

In the docs' own tutorial, a small model goes from 78.1% to 90.1% after optimization, which is above the 82.4% that a larger model scores with no optimization. Those are their numbers on their task. Yours will differ, and sometimes the gain is small. That is still useful to know.

## Read what changed

```python
optimized(email="Checkout is down!")
dspy.inspect_history(n=1)
```

You will see longer and more exact instructions than your one-line docstring. Often they contain rules that the optimizer learned from your feedback. Reading them is a good way to learn what your task really needed.

## Save and load

```python
optimized.save("triage_v1.json")
```

This writes a small, readable JSON file with the tuned instructions. Keep it in version control next to your code. To use it later, build the same program and load the file into it:

```python
program = dspy.Predict(Triage)
program.load("triage_v1.json")
```

Two details:

- The file holds no API key and no model settings. Call `dspy.configure` before you use the loaded program.
- There is a second mode, `save("triage/", save_program=True)`, that saves the whole program to a directory, and `dspy.load("triage/")` reads it back. It uses Python's pickle, so load only files that you trust.

## Other optimizers

| Optimizer | What it changes | When to look at it |
|---|---|---|
| `GEPA` | Instructions, using feedback from failures | A good default |
| `MIPROv2` | Instructions and worked examples together | When you have more data |
| `BootstrapFewShot` | Adds worked examples taken from good runs | When you have very few examples |
| `BootstrapFinetune` | The model's weights | When you want a small model to copy a large one |

The docs have a page called "Choosing an optimizer" that goes deeper.

## The whole workflow

1. Write a signature (lesson 2).
2. Pick a module (lesson 3).
3. Collect examples, write a metric and split the data (lesson 4).
4. Measure the baseline.
5. Optimize, then measure again on the test set.
6. Save the result and ship it.
7. When the model or the task changes, run steps 4 to 6 again.

Step 7 is the reward. With hand-written prompts, a new model means days of rewriting. With DSPy it means running a script.

## Common mistakes

- **Optimizing before measuring.** Get a baseline score first, or you cannot tell what the optimizer gave you.
- **A weak metric.** The optimizer improves exactly what the metric rewards. If the metric is wrong, the program gets better at the wrong thing.
- **No validation set.** The program may learn your training examples by heart.
- **Reporting the validation score.** The optimizer chose its winner on that set. Report the test score.

## Exercise

1. Write `urgency_feedback` for your own examples, with a helpful message for each kind of mistake.
2. Run `dspy.GEPA` with `auto="light"`.
3. Compare the scores before and after on the test set.
4. Read the new instructions with `dspy.inspect_history`. Which rule did the optimizer find that you had not written?

## Where to go next

- [Getting Started](https://dspy.ai/current/getting-started/program-dont-prompt/) in the official docs goes through one project from start to finish.
- [Tutorials](https://dspy.ai/current/tutorials/) cover RAG, agents, classification and more.
- The [cheatsheet](https://dspy.ai/current/cheatsheet/) and the [API reference](https://dspy.ai/current/api/) are for when you know what you are looking for.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspy-5" %}

## Summary

- An optimizer runs your program, studies the failures, rewrites the prompt and keeps the best version.
- GEPA needs a metric, a reflection model, a training set and a validation set.
- Measure before and after on a test set, then save the result as JSON.
- When the model changes, you optimize again and do not rewrite prompts by hand.
