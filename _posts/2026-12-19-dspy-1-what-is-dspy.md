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

Welcome to the first of five short lessons on [DSPy](https://dspy.ai/current/). This course is built from the official docs. Check them for exact syntax, because versions change.

## The problem with prompts

You write a prompt, test it on three examples, and it works. Then you change the model, or the task grows a new field, and it breaks. You tweak the wording until it works again. The prompt is a pile of string edits that nobody can test or reuse.

DSPy's tagline is "Program, don't prompt, your LLMs." You describe the task as a structured **signature**. DSPy turns it into prompts, and an **optimizer** can improve them for you.

## The three parts

| Part | Question it answers |
|---|---|
| Signature | What is the task? Which inputs go in and which outputs come out? |
| Module | How should the model run it? Directly, with reasoning, or with tools? |
| Optimizer | How do I make it score higher on my examples? |

The rest of the course takes one part per lesson, and lesson 4 covers the metric an optimizer needs.

## Install

```bash
pip install -U dspy
```

DSPy needs Python 3.10 or later and uses the MIT license. It comes from Stanford NLP, and the docs list Databricks, Shopify, Dropbox, AWS and others as users.

## Your first program

```python
import dspy

lm = dspy.LM("openai/gpt-5.4-nano")   # any supported model name
dspy.configure(lm=lm)

qa = dspy.Predict("question -> answer")
print(qa(question="What is the capital of Vietnam?").answer)
```

There is no prompt text here. `"question -> answer"` is the whole task description.

## Exercise

Install DSPy, configure a model you have a key for, and run the program above with two questions of your own. Print the whole result, not only `.answer`, and see what else comes back.
