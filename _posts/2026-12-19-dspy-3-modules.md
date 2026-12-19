---
title: "DSPy 3: Modules: choose the strategy"
date: 2026-12-19 10:00:00 +0700
categories: [ai]
lang: en
series: dspy
permalink: /courses/dspy/3-modules/
series_order: 3
description: "Run one signature with Predict, ChainOfThought or ReAct, and compose modules into a pipeline."
---

This is lesson 3 of [the DSPy course]({{ '/courses/dspy/' | relative_url }}). A signature says what the task is. A module says how the model should work on it. In this lesson you meet the three modules you will use most, and then you build your own.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is a module? | A strategy for running a signature. |
| Which one do I start with? | `dspy.Predict`. Move up only when you need to. |
| When do I need `ReAct`? | When the model must look something up or do something. |
| Can I join modules? | Yes. Subclass `dspy.Module` and call them in order. |

## One signature, three strategies

Take the `Triage` signature from lesson 2. You can run it in three ways, and you change only one word.

```python
direct = dspy.Predict(Triage)
reason = dspy.ChainOfThought(Triage)
agent  = dspy.ReAct(Triage, tools=[search_orders])
```

{% include dspy-modules.html %}

## Predict: ask directly

`dspy.Predict` makes one call to the model and returns the outputs. It is the fastest and the cheapest. Use it for simple tasks such as sorting, extracting a name, or a short rewrite.

```python
result = direct(email="Our checkout page is down and customers cannot pay!")
print(result.urgency)    # high
```

## ChainOfThought: reason first

Some questions need a few steps of thinking. `dspy.ChainOfThought` asks the model to reason before it answers. On harder tasks this often gives better answers. It also costs more, because the model writes more.

```python
result = reason(email="Third time I ask. If this is not fixed today we cancel.")
print(result.urgency)
print(result.reasoning)
```

The result has one more field, `reasoning`. Read it when you debug. It is a help, not a guarantee: with some models it can be empty, and it does not always explain the answer fully.

## ReAct: think, use a tool, repeat

Sometimes the model cannot answer from the email alone. It may need to check an order or search a help page. `dspy.ReAct` gives the model tools and lets it work in a loop: think, call a tool, read what came back, and go on until it is ready to answer.

A tool is a normal Python function. DSPy shows the model three things about it: the name, the typed parameters and the docstring. So write all three with care.

```python
def search_orders(customer_email: str) -> list[str]:
    """Return the recent orders for a customer, newest first."""
    return ["#1042 paid twice on 3 Dec", "#1021 delivered 20 Nov"]   # a fake result for this lesson

agent = dspy.ReAct(
    "email, customer_email -> reply",
    tools=[search_orders],
    max_iters=4,
)

result = agent(
    email="I think I was charged twice.",
    customer_email="sam@example.com",
)
print(result.reply)
```

Things to know:

- `max_iters` limits how many turns the model gets. It stops a confused agent from running forever and spending your money.
- In DSPy 3.5 the result also has `history`, which is the list of steps the agent took, and `termination_reason`. Read `result.history` to see which tools it called.
- Tools can do real things. Be careful with tools that write, pay or delete. Start with tools that only read.

## How to choose

| Your task | Start with |
|---|---|
| Sort, tag or extract from a text | `Predict` |
| Needs a few steps of reasoning, such as math or a judgment with rules | `ChainOfThought` |
| Needs outside facts or actions | `ReAct` |

Start with the simplest one. In lesson 4 you learn to measure, and then you can check whether a heavier module is worth its cost.

## Build your own module

Real systems have more than one step. To join steps, write a class that subclasses `dspy.Module`. Create the steps in `__init__` and call them in `forward`. The control flow is plain Python, so you can use `if`, `for` and anything else.

This module handles a support email in two steps. It sorts the email first, and it writes a reply only for urgent ones.

```python
class SupportDesk(dspy.Module):
    def __init__(self):
        self.triage = dspy.Predict(Triage)
        self.draft = dspy.ChainOfThought("email, category -> reply")

    def forward(self, email):
        t = self.triage(email=email)
        if t.urgency == "low":
            return dspy.Prediction(urgency="low", reply=None)
        d = self.draft(email=email, category=t.category)
        return dspy.Prediction(urgency="high", reply=d.reply)

desk = SupportDesk()
print(desk(email="Our checkout page is down!").reply)
```

A custom module is used like any built-in one: you call it. And because each step is a DSPy module, the optimizer in lesson 5 can improve all the steps together.

### A module joins steps that can vary

Here is a useful way to think about what you just built. A module composes **stochastic** steps. Stochastic means that the result can vary: a language model can give a different output for the same input.

| Part of the module | Does it vary? |
|---|---|
| `Predict`, `ChainOfThought`, `ReAct` | Yes. Each one calls the model. |
| A tool or a search, taken alone | Usually not. The same call returns the same result. |
| A tool or a search inside an agent | Yes, because the model decides when to call it and with which arguments. |
| The Python in `forward`: `if`, `for`, function calls | No. It is ordinary code. |

So a module is fixed Python logic wrapped around steps that can vary. Two things follow from this:

- **One run proves little.** A program that answered well once may answer badly on the next email. You need a score over many examples, which is lesson 4.
- **Errors add up.** If each of three steps is right 90% of the time, all three are right together only about 73% of the time. Keep pipelines short, and measure the whole pipeline and not only each step.

One detail can hide this from you. DSPy caches model calls by default, so when you repeat the exact same call you get the saved answer back. The variation shows up across different inputs, and whenever you change the model or the prompt.

## Common mistakes

- **Starting with an agent.** `ReAct` is slower, costs more and is harder to debug. Use it only when the task needs tools.
- **Tools with no docstring.** The model then has to guess what the tool does.
- **No limit on the loop.** Always set `max_iters`.
- **Running model output as code.** Never pass model text to `eval`. DSPy has `dspy.PythonInterpreter` for a safer way to run code.

## Exercise

1. Run `Triage` with `Predict` and with `ChainOfThought` on five emails that you write. Make two of them tricky.
2. Compare the answers. Where do they differ? Read `result.reasoning` for those.
3. Add a third step to `SupportDesk` that translates the reply into Vietnamese.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspy-3" %}

## Summary

- A module is a strategy. The signature stays the same when you change it.
- `Predict` asks directly, `ChainOfThought` reasons first, and `ReAct` uses tools in a loop.
- To build a pipeline, subclass `dspy.Module` and write plain Python in `forward`.

Next: [lesson 4, metrics and evaluation]({{ '/courses/dspy/4-metrics-and-evaluation/' | relative_url }}).
