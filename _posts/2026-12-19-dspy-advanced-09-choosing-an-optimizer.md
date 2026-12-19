---
title: "DSPy Advanced 9: Choosing an optimizer"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "3. Evaluation and optimizers"
permalink: /courses/dspy-advanced/9-choosing-an-optimizer/
series_order: 9
description: "A way to choose among the DSPy optimizers: find the bottleneck, check the budget, then pick."
---

DSPy ships about a dozen optimizers, and the names do not tell you much. This lesson gives you a way to choose. It rests on one idea: every optimizer tunes one or more of three things.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What can an optimizer tune? | Instructions, demos, or model weights. |
| Where do I start? | `BootstrapFewShot` for a cheap first result, or `GEPA` when you can write feedback. |
| Does optimizing change my program? | No. `compile` returns a new one. |
| Is there an automatic chooser? | No. You pick. |

## The three knobs

{% include dspya-optimizer-map.html %}

- **Instructions** are the task description in each signature. Tuning them means finding better wording and better rules.
- **Demos** are worked examples shown to the model inside the prompt. Tuning them means choosing which examples to show.
- **Weights** are the model's own parameters. Tuning them means fine-tuning, which needs a model you are allowed to train.

## Step 1: what is your bottleneck?

Read some failures from `result.results` (lesson 8) and ask what went wrong.

| What you see | The bottleneck | Look at |
|---|---|---|
| The model misunderstands the task or misses a rule | Instructions | `GEPA`, `COPRO` |
| It understands, but the format or style is off | Demos | `BootstrapFewShot`, `BootstrapRS` |
| Both | Instructions and demos | `MIPROv2`, `GEPA` |
| Prompts are as good as they get, and you can train the model | Weights | `BootstrapFinetune` |

## Step 2: what is your budget?

| Cost | Optimizers |
|---|---|
| Almost nothing | `LabeledFewShot`, `BootstrapFewShot` |
| Real money | `BootstrapRS`, `MIPROv2`, `GEPA` |
| Both bills | `BetterTogether`, which tunes prompts and weights |

The docs say plainly that a single `GEPA` or `MIPROv2` run can cost hundreds of dollars in model calls on a large task. The plan is to compile once, save the result, and serve the saved program many times.

## The optimizers in one table

| Optimizer | Tunes | In one sentence |
|---|---|---|
| `LabeledFewShot` | Demos | Picks some training examples as demos. No model calls. |
| `BootstrapFewShot` | Demos | Runs your program and keeps the runs that pass the metric as demos. |
| `BootstrapRS` | Demos | Does that many times with different picks and keeps the best set. |
| `KNNFewShot` | Demos | Picks the demos most similar to each input, at call time. |
| `COPRO` | Instructions | Proposes several instructions, scores them, and repeats. |
| `GEPA` | Instructions | Reads feedback on failures and rewrites the instructions. |
| `MIPROv2` | Both | Searches instructions and demos together. |
| `SIMBA` | Both | Finds the hardest examples and adds a rule or a demo for them. |
| `InferRules` | Both | Bootstraps demos, then turns them into written rules. |
| `BootstrapFinetune` | Weights | Turns good runs into training data and fine-tunes the model. |
| `BetterTogether` | Prompt + weights | Runs a prompt optimizer and a fine-tuner in a sequence you choose. |
| `Ensemble` | None | Combines several programs and takes a vote. |

Lesson 10 covers GEPA and lesson 11 covers the demo family.

## Facts that hold for every optimizer

**Your program is never changed.** `compile` starts by making a clean copy. So you can run two optimizers on the same starting program and compare them fairly.

```python
a = dspy.BootstrapFewShot(metric=exact).compile(program, trainset=train)
b = dspy.GEPA(metric=with_feedback, reflection_lm=strong, auto="light").compile(
    program, trainset=train, valset=val
)

print(evaluate(program).score, evaluate(a).score, evaluate(b).score)
```

**The metric must have the right shape.** Most optimizers accept a bool or a float. GEPA wants a `dspy.Prediction` with a score and feedback. The docs call the wrong metric shape the most common setup mistake.

**Only GEPA reads feedback.** `COPRO` and `MIPROv2` see a number and nothing else. So if you cannot write useful feedback, GEPA loses its advantage, and one of those two may do better for the same money.

**Compiled parts are frozen.** A compiled module is marked, and a later optimizer run on a bigger program skips it. The pattern is: optimize the inner part, place it in the outer program, optimize the outer program.

**Most optimizers work with any model.** Only `BootstrapFinetune` needs a model with a fine-tuning API.

## Two warnings from the docs

- **Demos tend to overfit, and instructions tend to generalize.** A set of demos learned from 50 examples can be tied closely to those 50. A rule in the instructions usually carries over to new inputs. This is not a law. But with a small or one-sided dataset, lean towards instruction optimizers.
- **Fine-tune last.** The gain from fine-tuning after a good prompt optimizer is, in the docs' words, usually small and sometimes negative. Try prompts first.

## A cheat sheet

| Your situation | Try |
|---|---|
| Just starting | `BootstrapFewShot` |
| Results change a lot between runs | `BootstrapRS` |
| Large training set, and different inputs need different demos | `KNNFewShot` |
| The instructions are wrong, and the demos are fine | `GEPA` or `COPRO` |
| Both are weak, and you have budget | `MIPROv2` or `GEPA` |
| Failures share a pattern you can name | `SIMBA` or `InferRules` |
| Prompts have stopped improving, and the model can be trained | `BootstrapFinetune` |
| An agent with tools | `GEPA` |

## Common mistakes

- **Picking by name or by fashion.** Find the bottleneck first.
- **Comparing optimizers on the training set.** Use held-out data.
- **Paying for a heavy run before a cheap baseline.** A baseline tells you how much there is to gain.
- **Not saving the result.** Then you pay again.

## Exercise

1. Read ten failures of your program. Is the bottleneck instructions, demos or both?
2. Run `LabeledFewShot` and `BootstrapFewShot` and compare both with the unoptimized program on your test set.
3. Write down what each run cost in model calls. Was the gain worth it?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-9" %}

## Summary

- Optimizers tune instructions, demos or weights.
- Choose by bottleneck first and by budget second.
- `compile` returns a new program, so comparisons are easy and safe.
- Try prompt optimizers before fine-tuning, and save every result.

Next: [lesson 10, GEPA in depth]({{ '/courses/dspy-advanced/10-gepa-in-depth/' | relative_url }}).
