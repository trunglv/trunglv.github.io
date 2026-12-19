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

This is lesson 2 of [the DSPy course]({{ '/courses/dspy/' | relative_url }}). In lesson 1 you ran `"question -> answer"`. That small string is a signature, and it is the most important idea in DSPy, so this lesson stays on it.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is a signature? | A description of one task: its inputs and its outputs. |
| How do I write one? | As a short string, or as a Python class. |
| Why add types? | So that the answer comes back as real Python values, not loose text. |
| Does a signature contain a prompt? | No. DSPy builds the prompt from it. |

## A signature is a contract

Think of a function in Python:

```python
def triage(email: str) -> str: ...
```

The first line tells you what goes in and what comes out. It does not tell you how the work is done. A signature is the same thing for a language model task.

When you call a signature, DSPy does the rest: it builds a prompt from your fields, calls the model, and reads the reply back into Python values.

{% include dspy-signature-flow.html %}

The part of DSPy that builds the prompt and reads the reply is called an adapter. You do not need to touch it in this course. It is enough to know it is there.

## The short form: a string

Put inputs on the left of the arrow and outputs on the right. Separate several fields with commas.

```python
import dspy

qa      = dspy.Predict("question -> answer")
summary = dspy.Predict("article -> summary")
triage  = dspy.Predict("email -> category, urgency")
```

You can add a type after a colon:

```python
claims = dspy.Predict("article -> claims: list[str]")
result = claims(article="The Earth is round. The Moon is made of cheese.")
print(result.claims)        # a real Python list of strings
```

Field names matter. The model reads them, so `email -> urgency` works better than `text -> output`. Pick names a new teammate would understand.

## The class form

The string form is good for quick tests. For real work, write a class. You get three more things: a description of the task, a description for each field, and stricter types.

```python
from typing import Literal

class Triage(dspy.Signature):
    """Classify a customer support email."""

    email: str = dspy.InputField()
    category: Literal["billing", "bug", "question"] = dspy.OutputField()
    urgency: Literal["low", "high"] = dspy.OutputField(
        desc="high only if the customer cannot use the product"
    )
```

Three things to notice:

- The **docstring** is the task description. One clear sentence is enough.
- `dspy.InputField()` and `dspy.OutputField()` mark each field as an input or an output.
- `desc=` adds a short hint for one field. Use it only where the name is not enough.

Use it like the string form:

```python
triage = dspy.Predict(Triage)
result = triage(email="I was charged twice this month. Please refund one payment.")

print(result.category)   # billing
print(result.urgency)    # low
```

## Types do real work

A type is not decoration. It tells DSPy what shape the answer must have, and DSPy gives you a value of that shape.

| Type | Use it for | Example |
|---|---|---|
| `str` | Free text | A summary |
| `int`, `float`, `bool` | Numbers and yes/no | A score from 1 to 5 |
| `Literal["a", "b"]` | A fixed set of labels | `"low"` or `"high"` |
| `Optional[str]` | A value that may be missing | A phone number in an email |
| `list[str]` | Several items | Claims in an article |
| `dspy.Image` | A picture as input | A chart to read |

`Literal` is the one you will use most. With `Literal["low", "high"]` the answer is one of those two strings, so your `if result.urgency == "high":` is safe. With a hand-written prompt you would write code to clean up replies such as "High." or "Urgency: high".

## Why this is better than a prompt

- **It is short.** The class above replaces a paragraph of prompt text.
- **It is stable.** Change the model in `dspy.configure`, and the signature stays the same.
- **It can be improved by a machine.** The optimizer in lesson 5 rewrites the instructions for you. It can do that because the task is described separately from the wording.

## Common mistakes

- **Writing a long prompt in the docstring.** Keep it to a sentence or two. Let the optimizer find the detailed wording.
- **Vague field names.** `input` and `output` tell the model nothing.
- **Using `str` for labels.** If there are only a few valid answers, use `Literal`.
- **One giant signature.** If a task has two clear steps, write two signatures. Lesson 3 shows how to join them.

## Exercise

Write a class signature called `ExtractContact`. It takes an `email` and returns:

- `name`, a string;
- `email_address`, which may be missing, so use `Optional[str]`;
- `intent`, one of `"meeting"`, `"intro"` or `"follow-up"`.

Run it on two emails you make up, one with an address in the text and one without. Then call `dspy.inspect_history(n=1)` and find where your docstring and field names appear in the prompt.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspy-2" %}

## Summary

- A signature says what goes in and what comes out. It contains no prompt text.
- Use the string form for quick tests and the class form for real work.
- Types, and `Literal` most of all, give you clean values that your code can trust.

Next: [lesson 3, modules]({{ '/courses/dspy/3-modules/' | relative_url }}).
