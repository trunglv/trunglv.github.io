---
title: "DSPy Advanced 3: Built-in module variants"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "1. Signatures and modules"
permalink: /courses/dspy-advanced/3-built-in-module-variants/
series_order: 3
description: "BestOfN, Refine, majority, MultiChainComparison and Parallel: modules that retry, vote and fan out."
---

`Predict`, `ChainOfThought` and `ReAct` cover most work. DSPy ships a few more modules that wrap those three and add one extra ability each. This lesson covers the ones that try again, the one that votes, and the one that runs things in parallel.

{% include toc.html %}

## At a glance

| Module | What it adds |
|---|---|
| `dspy.BestOfN` | Runs a module up to N times and keeps the best answer |
| `dspy.Refine` | Like `BestOfN`, and it gives each new attempt advice |
| `dspy.majority` | Picks the most common answer from several samples |
| `dspy.MultiChainComparison` | Compares several drafts and writes a final answer |
| `dspy.Parallel` | Runs many (module, input) pairs at once |

## Reward functions

`BestOfN` and `Refine` need a way to judge an answer **while the program runs**. That is a reward function.

```python
def short_and_polite(args, pred):
    words = len(pred.reply.split())
    return 1.0 if words <= 80 and "sorry" in pred.reply.lower() else 0.0
```

Compare it with a metric from the basic course:

| | Metric | Reward function |
|---|---|---|
| Signature | `(example, prediction)` | `(args, pred)` |
| Knows the right answer? | Yes, from the label | No. It sees only the inputs and the output |
| When it runs | Later, on a dataset | During the call |
| What it picks | The best program | The best sample |

A reward cannot check correctness against a label, because there is no label when a real user is waiting. It checks things you can verify on the spot: length, format, a required phrase, valid JSON.

## BestOfN and Refine

{% include dspya-bestofn-refine.html %}

```python
import dspy

draft = dspy.ChainOfThought("email -> reply")

best = dspy.BestOfN(module=draft, N=3, reward_fn=short_and_polite, threshold=1.0)
result = best(email="I was charged twice this month.")
```

`BestOfN` runs `draft` up to 3 times. It stops as soon as one answer reaches the `threshold`. If none does, it returns the highest-scoring one.

You may wonder how the same call can give three different answers when DSPy caches model calls. Each attempt uses a different rollout ID, which is part of the cache key, and a temperature of 1.0. So each attempt is a fresh sample.

`Refine` has the same arguments:

```python
refine = dspy.Refine(module=draft, N=3, reward_fn=short_and_polite, threshold=1.0)
```

The difference is what happens after a failed attempt. `Refine` asks the model to look at the attempt and the reward function and write advice. The next attempt receives that advice as a hint. Use `Refine` when failures have a cause the model can fix, such as "too long". Use `BestOfN` when you only need another roll of the dice.

Both cost up to N times as much as one call. Set N low.

## majority: a vote with no extra model call

Ask for several samples in one call, then take the most common answer.

```python
triage = dspy.Predict("email -> urgency", n=5)
samples = triage(email="Third time I ask. Fix this today or we cancel.")

final = dspy.majority(samples, field="urgency")
print(final.urgency)
```

`dspy.majority` is a plain function. It lowercases and trims the answers, counts them, and returns the winner. On a tie, the earlier answer wins. It suits short answers such as labels. It does not suit free text, where no two answers match.

## MultiChainComparison: let the model choose

When the answers are free text, a vote cannot work. `dspy.MultiChainComparison(signature, M=3)` takes M drafts that you produced earlier, shows all of them to the model, and asks for one final answer with a rationale. You must pass exactly M drafts.

## Parallel: many pairs at once

`Module.batch` from lesson 2 runs **one** module on many inputs. `dspy.Parallel` runs many **(module, input) pairs**, so the modules can differ.

```python
pairs = [
    (triage, {"email": "Checkout is down!"}),
    (draft,  {"email": "I was charged twice."}),
]
results = dspy.Parallel(num_threads=4)(pairs)
```

`Parallel` is a runner and not a module. It has no predictors, optimizers ignore it, and it is not saved. Use it inside `forward` to fan work out.

## Two more, with their own lessons

`dspy.RLM` (lesson 4) and `dspy.Flex` (lesson 5) are also built-in variants. They are large enough to need a lesson each.

## Common mistakes

- **A reward function that needs the right answer.** It only gets inputs and the output.
- **A high N "to be safe".** The cost multiplies.
- **A threshold nothing can reach.** Then every call uses all N attempts.
- **Voting on free text.** Use `majority` for labels only.

## Exercise

1. Wrap your reply-writing step in `BestOfN` with N=3 and a reward that checks length.
2. Change it to `Refine`. Use `inspect_history` to find the hint that DSPy added.
3. Ask for `n=5` urgency samples on a tricky email and print all five before you call `majority`.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-3" %}

## Summary

- A reward function judges one answer at run time, with no label.
- `BestOfN` resamples. `Refine` resamples with advice.
- `majority` votes on short answers at no extra cost, and `Parallel` runs different modules at once.

Next: [lesson 4, RLM]({{ '/courses/dspy-advanced/4-rlm/' | relative_url }}).
