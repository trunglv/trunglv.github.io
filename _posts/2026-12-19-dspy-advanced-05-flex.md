---
title: "DSPy Advanced 5: Flex: module code that an optimizer rewrites"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "1. Signatures and modules"
permalink: /courses/dspy-advanced/5-flex/
series_order: 5
description: "How dspy.Flex stores a module as source code that GEPA can rewrite, and how the sandbox keeps it safe."
---

So far, an optimizer changed the text of a prompt, and your module's code stayed the same. `dspy.Flex` goes one step further: the optimizer rewrites the **code** of the module. This lesson explains what that means, when it helps and how to stay safe.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is Flex? | A module whose implementation is a piece of source code that GEPA can rewrite. |
| When do I use it? | When you know the inputs and outputs but not the best steps in between. |
| What does it start as? | A plain `Predict`, or an `RLM` when you give it tools. |
| What is saved? | The source code. |

## The problem Flex solves

When you write a module, you choose its shape. One step or three? Sort first and then answer, or answer and then check? Usually you guess, measure and try again.

With Flex you do not choose. You give the signature and a metric, and GEPA searches for a good shape.

{% include dspya-flex-loop.html %}

## A first Flex

```python
import dspy

flex = dspy.Flex("email -> urgency, reply")

result = flex(email="Checkout is down!")     # works at once
print(flex.module_src)                       # the current code
```

A new Flex runs immediately. Its starting code is the simplest thing possible: one `dspy.Predict` over your signature. You can print that code with `module_src`. It is a normal DSPy module class, with an `__init__` that builds predictors and a `forward` that returns a `dspy.Prediction`.

## Optimize it

You optimize a Flex with GEPA, the same way as any other program. Lesson 10 covers GEPA in depth.

```python
def metric(example, prediction, trace=None, pred_name=None, pred_trace=None):
    ok = example.urgency == prediction.urgency
    return dspy.Prediction(
        score=1.0 if ok else 0.0,
        feedback=None if ok else f"Expected urgency {example.urgency}.",
    )

optimizer = dspy.GEPA(metric=metric, reflection_lm=dspy.LM("openai/gpt-5.4"), auto="light")
better = optimizer.compile(flex, trainset=train, valset=val)

print(better.module_src)      # read what GEPA wrote
```

GEPA finds the Flex inside your program by its type. For a Flex it does not propose a new instruction. It proposes a whole new module class. It might add a reasoning step, split the task in two, or add a check before the answer.

Always read the final `module_src`. It is ordinary code, and it will run in your product.

## What if the new code is broken?

It often is, and that is fine. A candidate that does not parse, or that crashes on an example, is not an error for you. It receives the failure score, GEPA sees that it scored badly, and the search continues. Bad code loses the way a bad prompt loses.

Output types are enforced too. A Flex must return the fields and types that your signature declares, the same as `Predict` would. A candidate that returns the wrong shape gets the failure score.

## Where the code runs

Model-written code runs in a sandbox, by default `dspy.PythonInterpreter`. That sandbox has no file system, no network and no threads. Inside it, the generated code can use DSPy modules. The model calls themselves go back out to your process, which makes them with your configured model.

Rules the generated code must follow:

- It cannot create its own model connections or change settings.
- It may set only `temperature`, `max_tokens` and `n`. Options such as `api_key`, `api_base` and `model` are rejected.
- Its model calls are counted. `max_predictor_calls` is 100 for each call of the module by default, so runaway code stops.

```python
flex = dspy.Flex("email -> urgency, reply", max_predictor_calls=20)
```

As with RLM, an in-process or local interpreter does not isolate the code from your machine. Keep the default unless you fully trust the code.

## Flex with tools

```python
flex = dspy.Flex("email, customer_email -> reply", tools=[search_orders])
```

With tools, the starting point is an `RLM` and not a `Predict`. Tool names must be valid Python names, because the generated code calls them as functions.

## One thing that is different

A Flex is one unit. The predictors inside its code are rebuilt on every call, so other optimizers cannot see them. `flex.named_predictors()` is empty, and `BootstrapFewShot` cannot add demos inside a Flex. Only GEPA optimizes it.

## Save and load

```python
better.save("flex_triage.json")

fresh = dspy.Flex("email -> urgency, reply")
fresh.load("flex_triage.json")
```

The saved state is the source code and the model settings. The interpreter is not saved. It is needed again at run time.

## Flex or your own module?

| Situation | Use |
|---|---|
| You know the steps | Your own `dspy.Module` |
| You must review and own every line | Your own `dspy.Module` |
| You do not know the best steps, and you have a good metric | `Flex` |

Flex needs a metric you trust even more than usual, because the optimizer has more freedom.

## Common mistakes

- **Not reading the result.** Review `module_src` like a pull request from a new teammate.
- **A weak metric.** Code that games a weak metric is easy to find.
- **Expecting other optimizers to work on it.** Only GEPA changes a Flex.
- **Running generated code outside the sandbox.**

## Exercise

1. Create a Flex for your triage task and print the starting `module_src`.
2. Run GEPA with `auto="light"` and print the new `module_src`.
3. Explain in two sentences what the new code does differently.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-5" %}

## Summary

- A Flex stores its implementation as source code, and GEPA rewrites that code.
- Broken candidates only score badly. They do not crash the run.
- Generated code runs in a sandbox with a limit on model calls.
- Read the final code before you ship it.

Next: [lesson 6, tools and MCP]({{ '/courses/dspy-advanced/6-tools-and-mcp/' | relative_url }}).
