---
title: "DSPy 2: Signatures: declare the task"
date: 2026-12-19 10:00:00 +0700
categories: [ai]
lang: en
series: dspy
permalink: /courses/dspy/2-signatures/
series_order: 2
description: "Describe a task as typed inputs and outputs, as a short string or a class."
---

A signature is the contract for one task: what goes in, and what must come out. This is lesson 2 of [the course]({{ '/courses/dspy/' | relative_url }}).

## The short form

A string names the fields, with an arrow between inputs and outputs:

```python
qa = dspy.Predict("question -> answer")
extract = dspy.Predict("email -> name, intent")
```

You can add types after a colon, for example `"article -> claims: list[str]"`.

## The class form

When you want a description or stricter types, write a class. The docstring becomes the task description.

```python
from typing import Literal

class Triage(dspy.Signature):
    """Classify how urgent a support email is."""
    email: str = dspy.InputField()
    urgency: Literal["low", "high"] = dspy.OutputField()
```

Use it like any other signature:

```python
triage = dspy.Predict(Triage)
print(triage(email="Our checkout is down!").urgency)
```

## Types do real work

The output type tells DSPy what shape the answer must have, so you do not parse free text yourself.

- `str` for plain text.
- `Optional[str]` for a value that may be missing.
- `Literal["a", "b"]` for a fixed set of labels.
- `list[str]` and `list[dict]` for several items.
- `dspy.Image` as an input, for pictures.

## Why this is better than a prompt

The signature says what the task is, not how to ask for it. You can change the model, or switch the module in the next lesson, and the signature stays the same.

## Exercise

Write a class signature that takes an `email` and returns `name`, an optional `email_address`, and an `intent` that is one of `"meeting"`, `"intro"` or `"follow-up"`. Run it on two emails.
