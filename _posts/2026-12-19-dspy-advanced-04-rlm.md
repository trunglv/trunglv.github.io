---
title: "DSPy Advanced 4: RLM: exploring large inputs with code"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "1. Signatures and modules"
permalink: /courses/dspy-advanced/4-rlm/
series_order: 4
description: "How dspy.RLM keeps a huge input in a sandbox and lets the model explore it by writing code."
---

Sometimes the input is too big. A year of support tickets, a 500-page contract or a large log file will not fit in a prompt. Even when it fits, models answer worse as the prompt grows. `dspy.RLM` is the DSPy module for this. RLM stands for recursive language model.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What problem does RLM solve? | Inputs that are too large or too messy to put in a prompt. |
| What is the trick? | The input stays in a code sandbox. The model writes code to explore it. |
| What does the model see? | Only metadata, and whatever its code prints. |
| How do I limit cost? | `max_iters` and `max_llm_calls`. |

## The idea

Think of how you would handle a 500-page report. You would not read every page. You would search for keywords, open the sections that matter, take notes, and then write your answer. RLM lets the model work the same way.

{% include dspya-rlm-loop.html %}

The input becomes a Python variable inside a sandbox. The model is told only its name, type, length and a short preview. Then the model works in a loop: it writes Python code, the code runs, and the model reads what the code printed. When it has the answer, it calls `SUBMIT`.

## A first RLM

RLM takes the same signature as any other module, so you can swap it in by changing one line.

```python
import dspy

rlm = dspy.RLM("tickets, question -> answer")

result = rlm(
    tickets=all_tickets_text,       # could be millions of characters
    question="Which three problems were reported most often in March?",
)
print(result.answer)
```

Inputs become variables in the sandbox. Outputs define what `SUBMIT` must provide, and DSPy checks their types. If the model submits the wrong type or misses a field, it gets an error message and can try again.

## What the model can do in the sandbox

| Function | What it does |
|---|---|
| `print(...)` | The only way the model sees a result |
| `llm_query(prompt)` | Asks a sub-model one question, for example about one chunk |
| `llm_query_batched(prompts)` | Asks many questions at the same time |
| `SUBMIT(...)` | Returns the final outputs and ends the loop |

`llm_query` is where the word "recursive" comes from. The model can cut the big input into pieces with code and ask another model about each piece. A typical run searches with plain code first, then sends only the interesting pieces to `llm_query_batched`, then combines the answers.

If the code computes something and does not print it, the model sees a note that there was no output. Printed output is cut at `max_output_chars`, so the model learns to print small, exact things.

## Limits you control

```python
rlm = dspy.RLM(
    "tickets, question -> answer",
    max_iters=20,           # turns of the loop
    max_llm_calls=50,       # sub-model calls for one run
    max_output_chars=10_000,
    sub_lm=dspy.LM("openai/gpt-5-nano"),
)
```

Those are the default values, except `sub_lm`, which defaults to your configured model.

- `max_iters` limits the turns. If the turns run out with no `SUBMIT`, RLM does one extra pass that reads the whole history and produces the outputs, so you still get an answer.
- `max_llm_calls` is shared by `llm_query` and `llm_query_batched`. Every prompt in a batch counts. When the budget is spent, the model gets an error and must finish with what it has.
- `sub_lm` lets you pair a strong model that plans with a cheap model that reads the pieces. This is the usual way to keep cost down.

## The sandbox

By default the code runs in `dspy.PythonInterpreter`, a sandbox with no access to your files or your network. Each call to the module gets a fresh sandbox, and it is shut down afterwards.

DSPy also has `dspy.LocalInterpreter`, which runs normal Python in a local process. It can reach your files, your environment variables and your network. Use it only with code you trust. Model-written code is not code you trust.

You can give the sandbox your own tools:

```python
def customer_plan(customer_id: str) -> str:
    """Return the subscription plan of a customer."""
    ...

rlm = dspy.RLM("tickets, question -> answer", tools=[customer_plan])
```

## See what it did

```python
for step in result.trajectory:
    print(step["code"])
    print(step["output"])
```

`result.trajectory` has one entry per turn, with the reasoning, the code and the output. Read it. You learn a lot about your data from the way the model chose to search it.

## RLM or something simpler?

| Situation | Use |
|---|---|
| The input fits easily in a prompt | `Predict` or `ChainOfThought` |
| You need a few lookups in an outside system | `ReAct` |
| The input is huge, or the model must decide how to split the work | `RLM` |

RLM makes many model calls. Do not use it for small inputs.

## Common mistakes

- **Using RLM for small inputs.** It is slower and costs more than one call.
- **No budget.** Set `max_llm_calls` to what you are willing to pay for one run.
- **Switching to `LocalInterpreter` for convenience.** That gives model-written code access to your machine.
- **Ignoring the trajectory.** It is your best debugging tool.

## Exercise

1. Load a long text file, such as a book from Project Gutenberg, and ask an RLM a question that needs the whole text.
2. Print `result.trajectory`. How did the model search?
3. Set `max_llm_calls=3` and run again. What changes?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-4" %}

## Summary

- RLM keeps a big input in a sandbox variable and lets the model explore it with code.
- `llm_query` lets the code ask a sub-model about small pieces.
- `max_iters`, `max_llm_calls` and `sub_lm` control the cost.

Next: [lesson 5, Flex]({{ '/courses/dspy-advanced/5-flex/' | relative_url }}).
