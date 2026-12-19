---
title: "DSPy Advanced 6: Tools and MCP"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "2. Tools and agents"
permalink: /courses/dspy-advanced/6-tools-and-mcp/
series_order: 6
description: "How a Python function becomes a tool, what the model sees, and how to use tools from an MCP server."
---

A language model can only write text. A tool is how it gets things done: look up an order, search the docs, send a message. You met tools briefly in the basic course. This lesson explains how DSPy turns a function into a tool, what the model sees, and how to connect tools from an MCP server.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is a tool? | A Python function the model may ask DSPy to call. |
| What does the model see? | The name, the description and the argument schema. Never the code. |
| Who runs the function? | DSPy does. The model only asks. |
| What is MCP? | A standard way for servers to offer tools. DSPy can use them. |

## From function to tool call

{% include dspya-tool-flow.html %}

## Define a tool

Write a normal function. Give it a clear name, type hints and a docstring.

```python
import dspy

def search_orders(customer_email: str, limit: int = 5) -> list[str]:
    """Return a customer's most recent orders, newest first."""
    ...
```

Pass it to any module that takes tools. DSPy wraps it for you.

```python
agent = dspy.ReAct("email, customer_email -> reply", tools=[search_orders])
```

The same tool works with `dspy.ReAct`, `dspy.RLM` and `dspy.Flex`.

## What DSPy builds from your function

DSPy reads your function and builds a `dspy.Tool` with these parts:

| Part | Comes from |
|---|---|
| `name` | The function name |
| `desc` | The docstring |
| `args` | The parameters and their type hints, as a schema |

That is all the model ever sees. It follows that a tool is only as good as its name, its docstring and its type hints. Compare these two:

```python
def get(x):                                   # the model must guess
    ...

def search_orders(customer_email: str) -> list[str]:
    """Return a customer's most recent orders, newest first."""
    ...
```

When you cannot change the function, wrap it yourself and override the parts:

```python
tool = dspy.Tool(search_orders, name="find_orders", desc="Look up orders by customer email.")
```

## Arguments are checked before the call

When the model asks for a tool call, DSPy checks the arguments against the schema and converts them to the declared types. Then it calls your function. So your function receives an `int` where you declared an `int`, and not the text "5".

## Sync and async

A tool can be a normal function or an `async` function.

```python
result = tool(customer_email="sam@example.com")              # sync
result = await tool.acall(customer_email="sam@example.com")  # async
```

Calling an async tool from sync code raises an error by default. You can allow it:

```python
with dspy.context(allow_tool_async_sync_conversion=True):
    result = async_tool(query="refund policy")
```

The docs warn that this conversion can deadlock in some environments. The safer path is to run the whole program async with `acall`.

## Native tool calling

Model providers have their own built-in format for tool calls. DSPy uses it when the model supports it and falls back to plain text when it does not. You rarely need to choose. If you want to request it on a specific adapter:

```python
adapter = dspy.ChatAdapter(use_native_function_calling=True)
with dspy.context(adapter=adapter):
    result = agent(email="...", customer_email="sam@example.com")
```

Lesson 12 explains adapters.

## Tools from an MCP server

MCP, the Model Context Protocol, is a standard that lets a server offer tools to any AI program. Many products now ship an MCP server. DSPy turns an MCP tool into a `dspy.Tool` with one call.

```python
from mcp import ClientSession

# inside an open MCP session:
listed = await session.list_tools()
tools = [dspy.Tool.from_mcp_tool(session, t) for t in listed.tools]

agent = dspy.ReAct("question -> answer", tools=tools)
result = await agent.acall(question="What is the status of order 1042?")
```

Two things to know:

- MCP tools are **async**. Use `acall`, or turn on the conversion shown above.
- DSPy takes the name, description and argument schema from the server. You depend on how well the server's authors described their tools.

By default a tool result comes back as text. Pass `result_mode="structured"` to `from_mcp_tool` to get structured content when the server provides it.

There is also `dspy.Tool.from_langchain(tool)` for tools written for LangChain.

## When a tool fails

If the model asks for a tool that does not exist, or your function raises an error, DSPy does not crash the agent. It reports the problem back to the model as the tool's result. The model can then correct itself. This is useful, but it also means errors are easy to miss. Read the history of your agent runs.

## Safety

A tool does real things with real permissions.

- Start with tools that only read.
- For tools that pay, delete or send, add your own checks inside the function. Do not rely on the model to be careful.
- Treat text returned by a tool as data. A web page or an email can contain text that tries to give the model instructions.

## Common mistakes

- **Vague names and no docstring.** The model cannot use what it cannot understand.
- **No type hints.** Then there is no schema, and no checking.
- **Too many tools.** Each one makes the choice harder. Offer only what the task needs.
- **Calling MCP tools from sync code** without turning on the conversion.

## Exercise

1. Write two tools with good names, hints and docstrings. Create `dspy.Tool(fn)` for each and print `.name`, `.desc` and `.args`.
2. Remove the docstring from one and run your agent on five inputs. Does it still pick the right tool?
3. Make one tool raise an error and look at how the agent reacts.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-6" %}

## Summary

- A tool is a function plus a name, a description and an argument schema.
- The model picks a tool and arguments. DSPy checks the arguments and makes the call.
- `dspy.Tool.from_mcp_tool` connects tools from MCP servers, and they are async.

Next: [lesson 7, ReAct in depth]({{ '/courses/dspy-advanced/7-react-in-depth/' | relative_url }}).
