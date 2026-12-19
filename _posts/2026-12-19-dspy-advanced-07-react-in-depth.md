---
title: "DSPy Advanced 7: ReAct in depth"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "2. Tools and agents"
permalink: /courses/dspy-advanced/7-react-in-depth/
series_order: 7
description: "One run of the DSPy 3.5 ReAct loop: typed submit, the turn budget, history, and what changed from older versions."
---

`dspy.ReAct` is the general agent loop in DSPy: the model thinks, asks for tools, reads the results and repeats until it can answer. DSPy 3.5 rebuilt this loop. This lesson walks through one run step by step, then lists what changed for people who learned an older version.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| How does a run end? | The model calls a built-in `submit` tool with the typed outputs. |
| What does `max_iters` count? | Model turns, not tool calls. The default is 20. |
| Can it call two tools in one turn? | Yes. DSPy runs them one after another. |
| How do I continue a conversation? | Pass `result.history` into the next call. |

## One run, step by step

{% include dspya-react-loop.html %}

```python
import dspy

def search_orders(customer_email: str) -> list[str]:
    """Return a customer's most recent orders, newest first."""
    ...

agent = dspy.ReAct(
    "email, customer_email -> reply, refund_due: bool",
    tools=[search_orders],
    max_iters=6,
)

result = agent(email="I think I was charged twice.", customer_email="sam@example.com")
print(result.reply, result.refund_due)
print(result.termination_reason)       # "submit"
```

## Typed submit

ReAct adds one tool of its own, called `submit`. Its arguments are your output fields. To finish, the model calls `submit(reply=..., refund_due=True)`, and DSPy checks the types.

So the outputs come straight from the agent, with the types you declared. There is no second "extract the answer" call after the loop, as there was in older versions.

One consequence: ReAct does not add a `reasoning` output for you. If you want an explanation in the result, declare it:

```python
agent = dspy.ReAct("email -> reply, reasoning", tools=[search_orders])
```

## The turn budget

`max_iters` limits how many times the model gets to speak. One turn may contain several tool calls.

In every turn, DSPy tells the model where it stands, with a line like "Turn 3 of 6 (3 more after this one)". A model that knows its budget plans better. It does not start a long search on its last turn.

You can change the budget for one call:

```python
result = agent(email="...", customer_email="...", max_iters=3)
```

## When the budget runs out

Three things trigger the same fallback: the turns run out, the model makes no tool call, or its reply cannot be parsed. ReAct then makes **one more call** that asks for `submit` and nothing else.

| What happens | `termination_reason` |
|---|---|
| The model called `submit` by itself | `"submit"` |
| The forced call worked | `"forced_submit"` |
| The forced call failed | No result. ReAct raises an error. |

The last row is important. ReAct never hands you half-finished outputs. Wrap agent calls in `try`/`except` in production, and log `termination_reason`. If you see `forced_submit` often, the task needs more turns or better tools.

## Several tools in one turn

When two lookups do not depend on each other, the model can ask for both in one turn. DSPy runs them in order and attaches each result to its call. This saves turns. It is still sequential, so it does not save the time of the tool calls themselves.

## History

Each run records a `dspy.History`: your inputs, then for every turn the model's thought, its tool calls and their results, and at the end the submitted outputs.

```python
for message in result.history.messages:
    print(message)
```

To continue the conversation, pass the history back:

```python
first = agent(email="I think I was charged twice.", customer_email="sam@example.com")
second = agent(
    email="Thanks. Can you also cancel my plan?",
    customer_email="sam@example.com",
    history=first.history,
)
```

One warning: ReAct does not shorten the history when it gets too long for the model. If your conversations run long, you must trim or summarise the history yourself.

## Tool errors

An unknown tool name or a tool that raises an error becomes an error result in the history. The model reads it and can try something else. The run goes on.

## Async

```python
result = await agent.acall(email="...", customer_email="...")
```

Async tools and MCP tools work here. They are awaited one after another.

## Prompt caching

An agent sends its growing history to the model on every turn, so the same text is paid for again and again. Some providers can cache the repeated start of a prompt. DSPy lets you mark the history as that reusable part when you create the model:

```python
lm = dspy.LM(
    "anthropic/claude-sonnet-4-5-20250929",
    prompt_cache=dspy.lm15.CacheConfig(prefix="history"),
)
```

Whether this saves money depends on the provider's rules, such as a minimum size for cached text. The DSPy docs report up to 50% lower cost in their own tests and say it is not guaranteed.

## Moving from an older DSPy

| Before 3.5 | In 3.5 |
|---|---|
| `result.trajectory` | `result.history.messages` |
| One tool call per turn | Several calls per turn |
| `max_iters` limited tool calls | `max_iters` limits model turns |
| A `finish` tool and a separate extract step | A typed `submit` tool |
| Returned a best-effort answer at the limit | Forces one `submit`, and raises if that fails |
| `dspy.ReActV2` | Deprecated. Use `dspy.ReAct`. |

Two more points. These names are now reserved: the inputs `history`, `tools` and `turn_budget`, the outputs `history` and `termination_reason`, and the tool name `submit`. And a ReAct program that was optimized and saved before 3.5 must be optimized again. Do not load the old file.

## Common mistakes

- **Reading `result.trajectory`.** It is gone. Use `result.history`.
- **Expecting a partial answer at the limit.** You get an error when the forced submit fails.
- **Expecting `reasoning` for free.** Declare it as an output.
- **Letting history grow without limit** in a long chat.

## Exercise

1. Build an agent with two tools and `max_iters=2`. Give it a task that needs three lookups. What is `termination_reason`?
2. Print `result.history.messages` and find a turn with two tool calls.
3. Run a follow-up question with `history=` and check that the agent remembers the first answer.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-7" %}

## Summary

- A ReAct run ends with a typed `submit` call.
- `max_iters` counts model turns, and the model is told its remaining budget.
- At the limit, ReAct forces one `submit` and raises an error if that fails.
- `result.history` records the run and lets you continue it.

Next: [lesson 8, metrics and evaluation in depth]({{ '/courses/dspy-advanced/8-metrics-and-evaluation/' | relative_url }}).
