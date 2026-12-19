---
title: "DSPy Advanced 1: Signatures in depth"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "1. Signatures and modules"
permalink: /courses/dspy-advanced/1-signatures-in-depth/
series_order: 1
description: "What a signature is underneath, how to read and change it in code, and which part an optimizer rewrites."
---

Welcome to the advanced course. It follows the "Diving Deeper" part of the [DSPy docs](https://dspy.ai/current/diving-deeper/signatures-in-depth/), one lesson per page. You should know the [basic course]({{ '/courses/dspy/' | relative_url }}) first: signatures, modules, metrics and optimizers. We keep the same running example, sorting customer support emails.

This first lesson opens up the signature. You will learn what it is underneath, how to read it and change it in code, and which part an optimizer is allowed to touch.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is a signature underneath? | A Pydantic model. Every field is a Pydantic field. |
| Are the string form and the class form different? | No. Both give you the same kind of class. |
| What does an optimizer rewrite? | Only the instructions, which come from the docstring. |
| How do I change a signature in code? | With methods such as `with_instructions`. Each returns a new class. |

## A signature has three parts

{% include dspya-signature-parts.html %}

The picture holds the main rule of this lesson. Instructions are the part that optimizers rewrite. Field names, types and descriptions are yours, and no optimizer changes them.

This tells you where to put your effort. Spend it on clear field names and correct types, because nothing will fix those for you. Keep the docstring short and honest, because the optimizer will improve its wording later.

## It is Pydantic underneath

`dspy.Signature` extends Pydantic's `BaseModel`. So Pydantic constraints work on fields, and DSPy tells the model about them in the prompt.

```python
from typing import Literal
import dspy

class Triage(dspy.Signature):
    """Classify a customer support email."""

    email: str = dspy.InputField()
    urgency: Literal["low", "high"] = dspy.OutputField()
    priority: int = dspy.OutputField(gt=0, lt=6, desc="1 is lowest, 5 is highest")
```

`gt=0, lt=6` says the number must be from 1 to 5. Other constraints, such as `min_length`, work the same way.

## Two ways to write, one result

The string form and the class form build the same kind of object.

```python
A = dspy.Signature("email -> urgency")
B = dspy.make_signature("email -> urgency", instructions="Classify a support email.")
```

You never create an instance of a signature. You pass the class to a module. When a string signature has no instructions, DSPy writes a default sentence from the field names.

## Read a signature

```python
print(Triage.instructions)      # "Classify a customer support email."
print(Triage.input_fields)      # the email field
print(Triage.output_fields)     # urgency and priority
print(Triage.signature)         # a short display string
```

`Triage.fields` lists every field, inputs first and then outputs. The order matters, because the prompt shows the fields in that order.

## Change a signature

Signatures are treated as fixed. Every change method leaves the original alone and returns a **new** class.

```python
Strict = Triage.with_instructions(
    "Classify a customer support email. High means the customer cannot use the product."
)
Longer = Triage.append_instructions("Answer for a European customer base.")

WithReason = Triage.append("reason", dspy.OutputField(desc="one short sentence"), type_=str)
NoPriority = Triage.delete("priority")
Better     = Triage.with_updated_fields("urgency", desc="high only for outages")
```

| Method | What it does |
|---|---|
| `with_instructions(text)` | Replaces the instructions |
| `append_instructions(text)` | Adds a paragraph to the instructions |
| `with_updated_fields(name, ...)` | Changes one field's `desc`, `prefix` or type |
| `prepend`, `append`, `insert` | Adds a field, inside the input group or the output group |
| `delete(name)` | Removes a field |

This is how the built-in modules work. `ChainOfThought`, for example, takes your signature and adds a reasoning output to it.

## Where should a piece of advice go?

| The advice is about | Put it in |
|---|---|
| What the task is | The docstring |
| What one field means | That field's `desc` |
| How to work: steps, retries, tools | The module, not the signature |

A good test from the docs: if you rewrite the docstring every time you switch modules, then it holds details that belong in the module.

## Common mistakes

- **Forgetting that changes return a new class.** `Triage.delete("priority")` alone does nothing useful. Keep the result.
- **Trusting `delete` to complain.** It does nothing, silently, when the field does not exist. Check `"priority" in Triage.fields` first.
- **Comparing with `==`.** That compares class identity. Use `A.equals(B)` to compare content.
- **Editing `Triage.fields` directly.** Use the methods above.
- **Custom types in string signatures.** DSPy looks for your type in the calling code, and it can fail to find it. If you get a warning, use the class form, or pass `custom_types={...}` to `dspy.make_signature`.

## Exercise

1. Add a `reason` output to `Triage` with `append`, and run both versions on one email.
2. Print `.instructions` for both. Are they equal? Check with `equals`.
3. Give `priority` an impossible range, such as `gt=10, lt=5`, and look at the prompt with `dspy.inspect_history(n=1)`. Where does the constraint appear?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-1" %}

## Summary

- A signature is a Pydantic model with instructions, input fields and output fields.
- Optimizers rewrite the instructions only. Names, types and descriptions are your job.
- Change methods return a new class and never alter the original.

Next: [lesson 2, modules in depth]({{ '/courses/dspy-advanced/2-modules-in-depth/' | relative_url }}).
