---
title: "DSPy Advanced 2: Modules in depth"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "1. Signatures and modules"
permalink: /courses/dspy-advanced/2-modules-in-depth/
series_order: 2
description: "How DSPy finds the steps of a module, what happens when you call it, and how to run it in batch or async."
---

In the basic course you built a `SupportDesk` module with two steps. This lesson explains what DSPy does with a module behind the scenes: how it finds the steps, what happens when you call it, and how to run it on many inputs.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| How do I register a step? | Assign it to `self`. There is nothing else to do. |
| Do I call `forward` myself? | No. Call the module: `desk(email=...)`. |
| How do I set a model for one module? | `module.set_lm(lm)`. |
| How do I run many inputs? | `module.batch([...])`. |

## A module, again

```python
import dspy

class SupportDesk(dspy.Module):
    def __init__(self):
        super().__init__()
        self.triage = dspy.Predict("email -> urgency, category")
        self.draft = dspy.ChainOfThought("email, category -> reply")
        self.max_words = 120          # a plain setting

    def forward(self, email):
        t = self.triage(email=email)
        d = self.draft(email=email, category=t.category)
        return dspy.Prediction(urgency=t.urgency, reply=d.reply)
```

## How DSPy finds your steps

{% include dspya-module-tree.html %}

DSPy walks the attributes of your module. It looks inside lists and dicts too. Every predictor it finds becomes something an optimizer can tune and `save` can store.

```python
desk = SupportDesk()
for name, predictor in desk.named_predictors():
    print(name)      # one name for each predictor DSPy found, starting with triage
```

The rule that follows: **if a predictor is not reachable from `self`, DSPy does not know it exists.** A predictor created inside `forward`, or kept in a closure, will run, but no optimizer will improve it and no save file will contain it.

Plain values such as `self.max_words` are skipped. That is what you want.

## Call the module, not forward

```python
result = desk(email="Checkout is down!")       # right
result = desk.forward(email="Checkout is down!")   # wrong
```

Calling the module does more than run `forward`. It records the call for tracing, tracks token usage when that is switched on, and runs your callbacks. Calling `forward` directly skips all of this, and DSPy logs a warning.

Return a `dspy.Prediction` from `forward`. Usage tracking depends on that type, and DSPy warns when you return something else.

## Settings are read when you call

A module does not store "the model" when you create it. It asks for the current model at the moment of each call. So this works even though `desk` was created earlier:

```python
strong = dspy.LM("openai/gpt-5.4")

with dspy.context(lm=strong):
    result = desk(email="Checkout is down!")   # both steps use the strong model
```

For the same reason, do not read `dspy.settings` inside `__init__`. Read it inside `forward` if you need it. Lesson 13 covers settings in full.

To pin a model to one module for good, use `set_lm`:

```python
desk.triage.set_lm(dspy.LM("openai/gpt-5-nano"))   # cheap model for the easy step
desk.draft.set_lm(strong)                          # strong model for writing
```

`desk.get_lm()` returns the model, and raises `ValueError` when the predictors do not agree on one.

## Run many inputs with batch

```python
emails = [{"email": "Checkout is down!"}, {"email": "How do I change my avatar?"}]
results = desk.batch(emails, num_threads=4)
```

Each dict becomes one call. The results come back in the same order as the inputs. Add `return_failed_examples=True` when you want the failures back instead of an error.

## Async

```python
result = await desk.acall(email="Checkout is down!")
```

If you write an `aforward` method, `acall` uses it. If you do not, DSPy runs your normal `forward` in a worker thread, so `acall` works on any module.

## Copies and the compiled flag

- `desk.deepcopy()` makes a full copy.
- `desk.reset_copy()` makes a copy and clears what was learned. Optimizers start from this, which is why they never change your original program.
- After an optimizer finishes, it marks the result as compiled. A later optimizer run on a bigger program **skips** compiled parts. So you can optimize one piece, place it in a larger program, and optimize the rest without losing the first result.

## Look inside

```python
desk.inspect_history(n=2)    # the last two model calls made by this module
```

This is the per-module form of `dspy.inspect_history`.

## Common mistakes

- **Creating predictors inside `forward`.** They are rebuilt on every call and are invisible to optimizers.
- **Calling `.forward()`.** You lose tracing, usage tracking and callbacks.
- **Returning a dict or a string.** Return a `dspy.Prediction`.
- **Reading settings in `__init__`.** The value may be different by the time the module runs.

## Exercise

1. Add a third step to `SupportDesk` and print `named_predictors()`.
2. Move one predictor into `forward`. Print `named_predictors()` again. What is missing?
3. Give the two steps different models with `set_lm`, then call `desk.get_lm()` and read the error.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-2" %}

## Summary

- Assigning a predictor to `self` registers it. Anything not reachable from `self` is invisible.
- Call the module itself, and return a `dspy.Prediction`.
- Settings are read at call time, so `dspy.context` and `set_lm` control which model runs.
- `batch` runs many inputs in parallel, and `acall` gives you async.

Next: [lesson 3, built-in module variants]({{ '/courses/dspy-advanced/3-built-in-module-variants/' | relative_url }}).
