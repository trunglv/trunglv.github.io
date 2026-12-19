---
title: "DSPy Advanced 14: Saving and loading"
date: 2026-12-19 12:00:00 +0700
categories: [ai]
lang: en
series: dspy-advanced
course_section: "4. Running in production"
permalink: /courses/dspy-advanced/14-saving-and-loading/
series_order: 14
description: "The two ways to save a DSPy program, what the file contains, and the safety switches on loading."
---

An optimizer run can take hours and cost real money. The result is some text: better instructions and chosen demos. Saving puts that text in a file so you never pay for it twice. This last lesson covers the two ways to save, what is in the file, and the safety switches on loading.

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What is the normal way to save? | `program.save("name.json")`. |
| What is in the file? | Instructions, demos and model settings. No API key. |
| How do I load it? | Build the same program, then `program.load("name.json")`. |
| When do I save the whole program? | Only when the loader does not have your code. |

## Two paths

{% include dspya-saving-paths.html %}

## Path 1: save the state

```python
optimized.save("triage_v2.json")
```

The file is readable JSON. Open it. For each predictor you will find:

- the **instructions**, after the optimizer rewrote them;
- the **demos**;
- the **model settings**, such as the model name and temperature.

Your Python classes are not in the file. So to load, you first build the program the same way as before, and then fill it:

```python
program = SupportDesk()            # the same class as when you saved
program.load("triage_v2.json")
```

Use this path by default, for three reasons:

- It is safe. Loading JSON cannot run code.
- You can read it, and compare two versions in a pull request.
- It is small.

A `.pkl` file name saves the same state as a pickle. You need it only when a demo contains an object that cannot be written as JSON.

## Path 2: save the whole program

```python
optimized.save("triage_v2/", save_program=True)
```

This writes a directory with `program.pkl` and `metadata.json`. The pickle contains the program object itself, so the loader needs no class definition:

```python
program = dspy.load("triage_v2/", allow_pickle=True)
```

Note that the path must be a directory. A name with a file extension is an error here.

If your class is defined in a script and not in an installed package, the loader may fail to import it. Tell DSPy to store the class inside the file:

```python
optimized.save("triage_v2/", save_program=True, modules_to_serialize=[SupportDesk.__module__])
```

## Why pickle needs a switch

A pickle file can run code while it is being loaded. A pickle from someone you do not trust can do anything on your machine that you can do.

So DSPy refuses to load any pickle until you pass `allow_pickle=True`. The switch does not make the file safe. It makes you stop and decide. Load a pickle only when you know who made it.

## What is never saved

| Thing | Saved? | What to do |
|---|---|---|
| API keys | Never. No option turns this on. | Call `dspy.configure` before you use the program |
| Callbacks | No | Register them again after loading |
| Call history | No | It starts empty |
| The sandbox for `RLM` and `Flex` | No | It is created again at run time |

## The endpoint switch

A saved model setting can include an address, such as `api_base`. Picture a file from someone else that points your program at their server. Every prompt, with your customers' data, would go there.

So on load, DSPy **drops** `api_base`, `base_url` and `model_list` from the saved model settings. To keep them, you must say so:

```python
program.load("triage_v2.json", allow_unsafe_lm_state=True)
```

Do this only for files you made yourself.

## Loading is all or nothing

`load` first tries the new state on a copy of your program. Only when that works does it change the real one. A broken file cannot leave your program half-loaded.

## Versions

Each save records the versions of Python, DSPy and cloudpickle. If the versions differ at load time, DSPy logs a warning and continues.

Treat that warning seriously after a large upgrade. Lesson 7 gave an example: a ReAct program optimized before 3.5 must be optimized again, because the inner structure of the module changed.

## A workflow that works

1. Optimize in a script or a notebook.
2. Evaluate on the test set, and write down the score.
3. Save as JSON, with a version in the file name, such as `triage_v2.json`.
4. Commit the JSON file next to the code that builds the program.
5. In production: configure the model, build the program, load the JSON.
6. When you change the signature, the module or the model, optimize and save again as `v3`.

Step 4 matters more than it looks. The JSON only fits the code that produced it. Keeping them in the same commit means they always match.

## Common mistakes

- **Loading before configuring a model.** The file has no API key.
- **Changing the program's structure and loading an old file.** The saved state no longer matches the predictors.
- **Using pickle because it seems easier.** JSON is safer and easier to review.
- **Passing `allow_pickle=True` for a file from the internet.**
- **Overwriting one file.** Keep versions, so you can go back.

## Exercise

1. Save your optimized program as JSON and read the file. Find the rewritten instructions.
2. Change one word in the instructions by hand, load the file and run the program. You have just edited a prompt without touching code.
3. Save with `save_program=True` and load it in a fresh Python session without importing your class.

## Quiz

Five questions on this lesson. Pick an answer to see whether it is right and why.

{% include dspy-quiz.html id="dspya-14" %}

## Summary

- Save state as JSON by default, and load it into a program you build the same way.
- Save the whole program only when the loader lacks your code, and only load pickles you trust.
- Keys, callbacks and history are never saved, and saved endpoints are dropped unless you allow them.

## The end of the course

You have now gone through all fourteen "Diving Deeper" topics: signatures and modules, the built-in variants with RLM and Flex, tools and agents, evaluation and the optimizers, and the runtime pieces. From here, the [tutorials](https://dspy.ai/current/tutorials/) in the official docs show complete projects, and the [API reference](https://dspy.ai/current/api/) has every argument.

Back to [the course page]({{ '/courses/dspy-advanced/' | relative_url }}).
