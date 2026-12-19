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

A signature says what to do. A module says how to run it. This is lesson 3 of [the course]({{ '/courses/dspy/' | relative_url }}).

## Same signature, different strategy

```python
direct = dspy.Predict(Triage)          # ask for the answer directly
reason = dspy.ChainOfThought(Triage)   # think step by step first
agent  = dspy.ReAct(Triage, tools=[search])  # reason and call tools in a loop
```

Switching strategy is a one-word change. Nothing else in your program moves.

## Tools are plain functions

`ReAct` takes ordinary Python functions. The name, the type hints and the docstring tell the model what each tool does.

```python
def calc(expr: str) -> str:
    """Evaluate a math expression."""
    return str(eval(expr))   # demo only; use a sandboxed interpreter for real work

agent = dspy.ReAct("question -> answer", tools=[calc])
print(agent(question="What is 1234 * 37?").answer)
```

Never run `eval` on model output in real code. The docs use `dspy.PythonInterpreter` for this.

## Your own modules

For a pipeline, subclass `dspy.Module`. Put the steps in `__init__` and the control flow in `forward`, as plain Python.

```python
class FactCheck(dspy.Module):
    def __init__(self):
        self.extract = dspy.ChainOfThought("article -> claims: list[str]")
        self.verify  = dspy.ChainOfThought("claim, source -> verdict")

    def forward(self, article, source):
        claims = self.extract(article=article).claims
        return [self.verify(claim=c, source=source).verdict for c in claims]
```

Because each step is a module, an optimizer can later tune all of them together.

## Exercise

Take your signature from lesson 2 and run it with `Predict` and with `ChainOfThought` on five emails. Do the answers differ? Does the extra reasoning help, or only cost more?
