---
title: "DSPy Advanced 13: Settings and context"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "4. Running in production"
permalink: /courses/dspy-advanced/13-settings-and-context/
series_order: 13
description: "How dspy.configure and dspy.context decide which model each call uses, and what threads inherit."
---

Every DSPy program starts with `dspy.configure(lm=...)`. That one line hides a small system that decides which model, which adapter and which options each call uses. You need to understand it as soon as your program uses two models, runs in parallel or serves web requests.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| How do I set a default? | `dspy.configure(...)`, once, at startup. |
| How do I override it for some code? | `with dspy.context(...):` |
| Do my own threads see an override? | No. DSPy's own parallel tools do. |
| Where is `temperature` set? | On the model, `dspy.LM(...)`, not in settings. |

## Two layers

{% include dspya-settings-layers.html %}

`dspy.configure` writes to a global layer. `dspy.context` puts a temporary layer on top, for the code inside the `with` block. Every read checks the temporary layer first and then the global one.

```python
import dspy

cheap = dspy.LM("openai/gpt-5-nano")
strong = dspy.LM("openai/gpt-5.4")

dspy.configure(lm=cheap)                    # the default for everything

triage = dspy.Predict("email -> urgency")
draft = dspy.ChainOfThought("email -> reply")

u = triage(email="Checkout is down!")       # uses cheap

with dspy.context(lm=strong):
    r = draft(email="Checkout is down!")    # uses strong

u2 = triage(email="How do I log in?")       # cheap again
```

Blocks can sit inside other blocks. Each block restores the previous values when it ends.

## Settings are read at call time

Modules do not keep a copy of the settings. They look them up at each call. That is why `draft` above used the strong model, even though it was created before the `with` block.

The same holds for the adapter:

```python
with dspy.context(adapter=dspy.JSONAdapter()):
    r = draft(email="...")
```

## configure belongs to one thread

The first thread that calls `dspy.configure` owns it. A call from any other thread raises `RuntimeError`. Notebooks are an exception, so you can configure again while you experiment.

The practical rule:

- Call `dspy.configure` **once**, when your program starts.
- Anywhere else, use `dspy.context`. It is safe from any thread and any async task.

In a web server, this means you configure at startup, and a request handler that needs a different model wraps its work in `with dspy.context(...)`. The override then applies to that request only.

## Who inherits an override?

This is the part that causes bugs.

| Code that runs your module | Sees the `with` block's override? |
|---|---|
| `await`, `asyncio.create_task`, `asyncio.gather` | Yes |
| `dspy.Parallel`, `Module.batch`, `dspy.asyncify` | Yes |
| `threading.Thread`, a plain `ThreadPoolExecutor` | **No** |

DSPy's own tools copy the override into each worker. A plain thread starts without it, and falls back to the global setting. Your program does not crash. It runs on the wrong model with no warning.

```python
with dspy.context(lm=strong):
    results = draft.batch([{"email": e} for e in emails])     # every worker uses strong
```

If you must use your own threads, copy the override by hand:

```python
overrides = dspy.settings.thread_local_overrides.get()

def worker(email):
    dspy.settings.thread_local_overrides.set(overrides)
    return draft(email=email)
```

Using `Module.batch` or `dspy.Parallel` is simpler and safer.

## What you can set

| Key | Default | Meaning |
|---|---|---|
| `lm` | `None` | The default model |
| `adapter` | `None`, which means `XMLAdapter` | How prompts are formatted and parsed |
| `callbacks` | `[]` | Functions that run around each call |
| `track_usage` | `False` | Count the tokens used |
| `num_threads` | 8 | Threads for `Parallel` and `batch` |
| `async_max_workers` | 8 | The limit for `asyncify` |
| `max_errors` | 10 | Errors allowed in a parallel job before it stops |
| `provide_traceback` | `False` | Show full error details in parallel jobs |
| `allow_tool_async_sync_conversion` | `False` | Let sync code call async tools |
| `interpreter_factory` | `None`, which means `PythonInterpreter` | The sandbox for `RLM` and `Flex` |

## Track token usage

```python
dspy.configure(lm=cheap, track_usage=True)

result = draft(email="Checkout is down!")
print(result.get_lm_usage())
```

This shows the tokens that one call used, across all the steps inside it. It is the simplest way to learn what a pipeline costs.

## What is not in settings

Options that belong to one model live on that model:

```python
lm = dspy.LM("openai/gpt-5-nano", temperature=0.2, max_tokens=800)
```

Settings holds only the options that span the whole program. API keys are not in settings either.

## Read the current value

```python
print(dspy.settings.lm)
print(dspy.settings.adapter)
```

Each read returns the value in effect at that point, with overrides applied.

## Common mistakes

- **Calling `configure` inside a request handler or a worker.** Use `context`.
- **Plain threads inside a `with dspy.context` block.** They use the global model and say nothing.
- **Reading settings in `__init__`.** Read them when the module runs.
- **Looking for `temperature` in settings.** It is an option of `dspy.LM`.

## Exercise

1. Configure a cheap model. Run one step inside `with dspy.context(lm=strong)` and confirm the model with `inspect_history`.
2. Inside that block, start a plain `threading.Thread` that calls your module. Which model did it use?
3. Turn on `track_usage` and compare the tokens of `Predict` and `ChainOfThought` on the same input.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-13" %}

## Summary

- `configure` sets global defaults once. `context` overrides them for a block.
- A read checks the override first and then the global value, at call time.
- Async code and DSPy's parallel tools inherit an override. Plain threads do not.

Next: [lesson 14, saving and loading]({{ '/courses/dspy-advanced/14-saving-and-loading/' | relative_url }}).
