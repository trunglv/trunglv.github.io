---
title: "DSPy Advanced 12: Adapters: how signatures become prompts"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "4. Running in production"
permalink: /courses/dspy-advanced/12-adapters/
series_order: 12
description: "The five steps of an adapter, the XML, JSON and chat layouts, and when to switch."
---

You write a signature. The model receives text. Something has to translate between the two, in both directions. That something is the adapter. Most days you never think about it. You need this lesson on the day a model returns something DSPy cannot read, or when you want to know exactly what was sent.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What does an adapter do? | It turns a signature and inputs into a prompt, and the reply into typed values. |
| Which one is the default? | `XMLAdapter`. |
| When do I change it? | When the model supports structured JSON output, or when parsing keeps failing. |
| Does my signature change? | No. Only the layout of the prompt changes. |

## Five steps

{% include dspya-adapter-lifecycle.html %}

Every adapter runs these five steps. When a call goes wrong, ask at which step:

| Symptom | Likely step |
|---|---|
| The prompt looks wrong | 2, format |
| The model replied well, but a field is missing or has the wrong type | 5, parse |
| A tool call was not recognised | 1 or 4 |

`dspy.inspect_history(n=1)` shows you steps 2 and 3: the exact messages sent and the raw reply.

## The same signature, three layouts

For the signature `email -> urgency`, the three main adapters ask the model to reply in different shapes.

With `XMLAdapter`, fields are wrapped in tags:

```text
<urgency>high</urgency>
```

With `ChatAdapter`, each field has a marker:

```text
[[ ## urgency ## ]]
high
```

With `JSONAdapter`, the reply is one JSON object:

```text
{"urgency": "high"}
```

Your program reads `result.urgency` in all three cases.

## The adapters

| Adapter | How the reply is shaped | Notes |
|---|---|---|
| `dspy.XMLAdapter` | XML tags, one per field | The default. DSPy checks the structure. The provider does not enforce it. |
| `dspy.JSONAdapter` | A JSON object | Uses the provider's structured output mode when the model has one. |
| `dspy.ChatAdapter` | `[[ ## field ## ]]` markers | The older style. The docs say it will be deprecated later. |
| `dspy.BAMLAdapter` | JSON, with the schema shown in a compact form | For deeply nested output types. |
| `dspy.TwoStepAdapter` | Free text, then a second call to extract | Deprecated in 3.5. Use JSON or XML. |

## Why JSONAdapter can be more reliable

`JSONAdapter` asks the provider for the strongest guarantee the model offers. It tries three levels in order:

1. A full JSON schema. The provider forces the reply to match your fields. This is the most reliable, because the model cannot produce anything else.
2. "Any JSON object".
3. Plain text that should contain JSON.

So with a model that supports structured output, a missing field becomes nearly impossible. With the XML default, DSPy asks politely and then checks.

## Choose an adapter

Set it for the whole program:

```python
import dspy

dspy.configure(lm=lm, adapter=dspy.JSONAdapter())
```

Or for one block of code:

```python
with dspy.context(adapter=dspy.JSONAdapter()):
    result = triage(email="Checkout is down!")
```

DSPy does not pick an adapter for you from the model name. A simple rule:

| Your situation | Use |
|---|---|
| No problems | The default |
| The model supports structured JSON output, and you have complex output types | `JSONAdapter` |
| Very nested types and a long schema | `BAMLAdapter` |
| You will fine-tune with `BootstrapFinetune` | `ChatAdapter`, the one that can export training data |

## How text becomes a typed value

The model always returns text. Step 5 turns each field into the type you declared.

- For `str`, the text is used as it is.
- For `Literal` and enums, the text is matched against the allowed values.
- For anything else, DSPy tries to read the text as JSON, then as a Python literal, and then validates the result with Pydantic.

This is why `urgency: Literal["low", "high"]` gives you one of two strings and `tags: list[str]` gives you a real list.

## Special types

Some types know how to place themselves in a prompt. Use them as field types.

| Type | For |
|---|---|
| `dspy.Image` | A picture as input |
| `dspy.Audio` | Sound as input |
| `dspy.File` | A document |
| `dspy.History` | Earlier turns of a conversation |
| `dspy.Code` | Source code, for example `dspy.Code["python"]` |
| `dspy.Reasoning` | The model's own reasoning, where the provider exposes it |

Loading changed in recent versions, and old tutorials are wrong on this point:

```python
image = dspy.Image("https://example.com/chart.png")        # only a reference to the URL
image = dspy.Image.from_path("chart.png")                  # reads a local file
image = dspy.Image.from_url("https://example.com/chart.png")   # downloads it now
```

The constructor never touches the disk or the network. Reading a file or downloading is always a `from_path` or `from_url` call that you can see. `Audio` and `File` follow the same pattern.

A safety note: `from_url` downloads whatever address it is given and follows redirects. If the URL comes from a user, check it first. Otherwise a user could make your server fetch an internal address.

## A fallback that can hide problems

By default, when `ChatAdapter` cannot parse a reply, it quietly tries again with `JSONAdapter`. That is helpful in production. It can also hide a prompt that is failing half the time. In tests, switch it off so that failures are visible:

```python
adapter = dspy.ChatAdapter(use_json_adapter_fallback=False)
```

## Common mistakes

- **Blaming the model first.** Look at `inspect_history`. Often the reply is fine and the layout or the type is the problem.
- **Switching adapters at random.** Each switch changes the prompt, so measure again after it.
- **Using an old loading style** such as `dspy.Image(path)`. Use `from_path`.
- **Trying to fine-tune with `JSONAdapter`.** It cannot export fine-tuning data.

## Exercise

1. Run one call with the default adapter and one with `JSONAdapter`. Compare the two prompts with `inspect_history`.
2. Add an output of type `list[dict]` and see how each adapter describes it to the model.
3. Evaluate your program under both adapters. Does the score change?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-12" %}

## Summary

- An adapter formats the prompt and parses the reply, in five steps.
- The default is `XMLAdapter`. `JSONAdapter` can make the provider enforce the structure.
- Changing the adapter never changes your signature, but it does change the prompt, so measure again.

Next: [lesson 13, settings and context]({{ '/courses/dspy-advanced/13-settings-and-context/' | relative_url }}).
