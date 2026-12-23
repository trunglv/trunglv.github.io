---
title: "DSPy 1: What DSPy is and why it exists"
date: 2026-12-19 10:00:00 +0700
categories: [ai]
lang: en
series: dspy
permalink: /courses/dspy/1-what-is-dspy/
series_order: 1
description: "Why hand-written prompts break, and how DSPy replaces them with signatures, modules and optimizers."
---

Welcome. This is the first of five lessons on [DSPy](https://dspy.ai/current/), a Python framework for building things with language models. You need basic Python and nothing else. I will go slowly, show a picture for each main idea, and give you a small exercise at the end of every lesson.

One note before we start. The course follows the official docs for DSPy 3.5. Libraries change, so if some code here does not run, check the docs for the current syntax.

If you prefer to watch first, this video walks through the whole course: signatures, modules, metrics and optimizers.

{% include youtube.html id="VMH8Ou0wk8Y" title="DSPy Tutorial for Beginners: Signatures, Modules, Metrics, Optimizers" %}

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is DSPy? | A Python framework where you describe a task in code and DSPy writes the prompt. |
| What problem does it solve? | Hand-written prompts are hard to test, reuse and keep working. |
| What are its main parts? | Signatures, modules and optimizers. |
| What do I need? | Python 3.10 or later and an API key for a model. |

## The problem: prompts are fragile

Say you want a model to read support emails and tell you which ones are urgent. The usual way is to write a prompt:

```text
You are a helpful support assistant. Read the email below and reply
with exactly one word, "high" or "low", for how urgent it is...
```

You try it on three emails and it works. Then real life happens:

- You switch to a cheaper model, and it starts to reply "High urgency." where you expected "high".
- Your manager wants a category as well, so you rewrite the prompt and break the urgency part.
- A teammate copies the prompt into another project and changes it. Now there are two versions.

Each fix is a small change to a string. Nobody can tell whether a change made things better or worse, because nothing measures it. That is the loop on the left of the picture.

{% include dspy-prompt-vs-program.html %}

## The idea: program, don't prompt

DSPy's own tagline is "Program, don't prompt, your LLMs." You stop writing the prompt text. You write three small things in Python:

1. A **signature** says what the task is: what goes in and what comes out.
2. A **module** says how the model should work on it: answer directly, reason first, or use tools.
3. An **optimizer** improves the program. You give it examples and a way to score answers, and it rewrites the prompt until the score goes up.

A comparison may help. With SQL, you say which rows you want and the database decides how to fetch them. With DSPy, you say what answer you want and DSPy decides how to ask the model.

| | Prompting by hand | DSPy |
|---|---|---|
| What you write | A long string | A small Python class |
| Changing the model | Rewrite and re-test the prompt by hand | Change one line, then optimize again |
| Knowing whether it got better | A feeling | A score on your examples |
| Reuse | Copy and paste | Import the module |

## Install it

```bash
pip install -U dspy
```

DSPy needs Python 3.10 or later. It is open source under the MIT license and comes from Stanford NLP.

## Connect a model

DSPy does not include a model. You connect one that you have a key for. The model name has the form `provider/model`.

```python
import dspy

lm = dspy.LM("openai/gpt-5-nano", api_key="YOUR_OPENAI_API_KEY")
dspy.configure(lm=lm)
```

`dspy.LM` creates the connection. `dspy.configure` makes it the default for the whole program. Other providers work the same way, for example a name that starts with `anthropic/` or `gemini/`. For real projects, keep the key in an environment variable and not in the code.

## Your first program

```python
qa = dspy.Predict("question -> answer")

result = qa(question="What is the capital of Vietnam?")
print(result.answer)
```

Read it line by line:

- `"question -> answer"` is a signature. It says: one input called `question`, one output called `answer`.
- `dspy.Predict` is a module. It runs the signature with one call to the model.
- `result` is a `Prediction`. Each output is an attribute, so the answer is `result.answer`.

You did not write a prompt. DSPy wrote one from the two field names.

## See the prompt DSPy wrote

You can look at what DSPy sent at any time:

```python
dspy.inspect_history(n=1)
```

This prints the last call: the instructions, your input and the model's raw reply. Use it whenever a result surprises you. Nothing in DSPy is hidden.

## Common mistakes

- **Thinking DSPy is a model.** It is a framework. Quality still depends on the model you connect.
- **Skipping the examples.** The optimizer in lesson 5 needs examples with correct answers. Start to collect them now.
- **Mixing old tutorials with new code.** DSPy 3.5 changed some details. Prefer the current docs.

## Exercise

1. Install DSPy and connect a model.
2. Run the first program with two questions of your own.
3. Call `dspy.inspect_history(n=1)` and read the prompt. Which parts came from your field names?

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspy-1" %}

## Summary

- Hand-written prompts break when the model or the task changes, and you cannot measure them.
- In DSPy you write a signature, pick a module and let an optimizer improve the result.
- `dspy.LM` and `dspy.configure` connect a model, and `dspy.inspect_history` shows you the real prompt.

Next: [lesson 2, signatures]({{ '/courses/dspy/2-signatures/' | relative_url }}).
