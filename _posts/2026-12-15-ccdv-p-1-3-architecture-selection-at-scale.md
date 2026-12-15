---
title: "CCDV-P 1.3: Architecture selection at scale"
date: 2026-12-15 10:00:00 +0700
categories: [ai]
lang: en
series: ccdv-p
course_section: "1. Advanced Agent Architecture and Orchestration"
permalink: /courses/ccdv-p/1-3-architecture-selection-at-scale/
series_order: 3
description: "A tutor's walk through sub-skill 1.3 of the Claude Certified Developer (Professional) exam: the evidence for each path, pass^k, who holds the plan, folding subagents one at a time, and choosing a harness, a framework and team standards."
---

Sit down, and let us do sub-skill 1.3 properly. This is the third article in [the series]({{ '/courses/ccdv-p/' | relative_url }}) for the Claude Certified Developer (Professional) exam, code CCDV-P. The sub-skill is Architecture Selection at Scale, in the domain Advanced Agent Architecture and Orchestration.

You already know how to place a new task as a single request, a workflow or an agent, and you know the five workflow patterns, the bare agent loop and the Agent SDK basics, so I will not teach those again. Here the system already runs in production. We work on two things: decisions about a running system, and the standards a team builds from.

Three honest notes before we start. These are study notes built from course material, not an official guide. Where I say "the course's reading", the statement is the course's interpretation and not an Anthropic statement. Limits, versions and strings change, so learn what a rule does and why it holds, not its exact wording on one day.

Throughout, you will meet boxes titled "From the incident channel". Each one is an illustrative production case, with a few numbers or a short description of a trace. Each asks the same question: what should the team do? Answer in your head before you read mine. The numbers in those boxes are examples, never thresholds. The sources give no score, cost or share of traces at which a team must change its architecture.

{% include youtube.html id="XXkMimfpCWg" title="CCDV-P 1.3 - Architecture Selection at Scale: the Lesson, 8 Cases and the Exam Traps" %}

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What evidence do I collect? | Cost, reliability, quality and latency, for each path. A path is one kind of request and the steps that serve it. |
| How do I compare two designs? | Run the same tasks before and after. The harness and the model are evaluated together, so a change of either changes what you measure. |
| Is 75% of single trials reliable? | Not for a customer-facing agent. Report pass^k. At 75% per trial, three trials all pass about 42% of the time. |
| When does a path move towards code? | When it takes the same steps on most inputs, when code does a step for less money or more reliably, when you need to see what comes out between steps, or when a single request keeps trading one fix for another. |
| When does a path move towards the model? | When a fixed workflow is too general for the task, or when the current model no longer needs the structure. |
| How do I fold subagents into one loop? | One at a time, against a small end-to-end eval. Keep a subagent only if the folded version scores worse. |
| Is a higher total eval score enough to approve a change? | No. List which tasks flipped, and run each task more than once. |
| How do I choose a harness? | Hard requirements first, then the eval. A general harness is the default in the course's reading. |
| What stops a rule from being broken? | Something deterministic, such as a tool or a hook that blocks the action. A skill only advises the model. |

## What the exam guide asks for

The exam guide's line for this skill reads:

> "Evaluating production cost, reliability, and quality data to decide whether to evolve a running system between workflow and agentic patterns, and selecting the agent harness, framework, and reusable-pattern standards a team should adopt."

Read it as two jobs: a decision from data about a system that already runs, and a selection of a harness, a framework and standards for a team. Four terms carry the line. Two of them are the course's reading.

| Term | Meaning | Whose wording |
|---|---|---|
| Agent harness | The software around a model that makes it work as an agent: the loop, tools, context management and guardrails. | Anthropic's definition |
| Framework | A library with ready-made code for calling the model, defining and parsing tools and chaining calls. Anthropic's list includes the Claude Agent SDK, Strands Agents SDK by AWS, Rivet and Vellum, as examples. | The list of examples is Anthropic's |
| Evolve a running system | Move one path of a running system into code, or give it to the model, in measured steps. | The course's reading |
| Reusable-pattern standards | The patterns, packaged parts (skills, tools, plugins, saved workflows) and harness and framework defaults that a team agrees to build from, with an owner and an eval for each part. | The course's reading |

## The evidence, collected for each path

A path is one kind of request and the steps that serve it. You collect evidence for each path, because you will decide for each path.

There are four kinds of evidence.

| Evidence | What you collect |
|---|---|
| Cost | The billed cost of the path divided by the tasks that completed. Failed runs stay in the cost and out of the count. |
| Reliability | Completion, error and escalation rates in production, and pass^k for customer-facing agents. |
| Quality | The score on an end-to-end task-completion eval, which tasks flipped, and the transcripts. |
| Latency | p50 and p95 per task. |

Look at the cost row again. As an illustrative example, suppose a path was billed 200 dollars in a week, 400 tasks completed and 100 runs failed. The cost per completed task is 200 divided by 400, not by 500.

Now the quality row. A transcript, also called a trace, is the full record of one run: its outputs, tool calls, reasoning and intermediate results. Anthropic does not take eval scores at face value until someone reads transcripts.

In the picture below, look at the four columns of evidence that sit under each path, and at the same set of tasks run on both sides of a change.

{% include ccdp13-evidence.html %}

### The harness and the model are measured together

When you evaluate an agent, you evaluate the harness and the model together. So a change of harness, framework or split between code and model changes the thing that you measure.

The rule that follows: run the same tasks before and after.

### Cost data: an estimate is not the bill

The Agent SDK reports cost in the `total_cost_usd` and `costUSD` fields. These are client-side estimates, not authoritative billing data. They can drift from the bill, for example when prices change.

The docs say to use them for development insight and approximate budgeting, for example to compare runs. They also say not to bill end users or trigger financial decisions from them.

Billed history comes from the Usage and Cost API, which is a legacy API. For a new integration, it comes from the Usage and Cost Analytics API.

> **From the incident channel (illustrative).** A team resells an agent to its customers and charges each customer for usage. Evidence: the invoices are built from the sum of `total_cost_usd` over each customer's runs. Last month, the sum across all customers did not match the team's own bill. The team is about to use the same field for the cost row of an architecture review.
>
> What should the team do?

**Tutor's answer.** Stop billing from the field, and take billed history from the Usage and Cost API, or from the Usage and Cost Analytics API for a new integration. `total_cost_usd` is a client-side estimate that can drift from the bill, and the docs say not to bill end users or trigger financial decisions from it. The cost row needs the billed cost of the path divided by the tasks that completed. Keep the estimate for comparing runs during development.

## pass^k: reliable every time

pass^k is the probability that all k trials of a task succeed. Anthropic says it matters for customer-facing agents, where users expect reliable behaviour every time.

The arithmetic is short. At 75% per trial, three trials all pass about 42% of the time. That is 0.75 cubed.

In the picture below, compare the two bars: one trial at 75%, and three trials that must all pass.

{% include ccdp13-pass-k.html %}

> **From the incident channel (illustrative).** A customer-facing agent changes delivery addresses. Evidence: the team's report says "reliable: 75% of single trials pass on the eval". Customers who make the same kind of request several times report that it sometimes fails. The team wants to mark the path as reliable.
>
> What should the team do?

**Tutor's answer.** Report pass^k, and do not call the agent reliable on the single-trial figure. This is a customer-facing agent, so users expect reliable behaviour every time, and pass^k is the metric Anthropic names for that case. At 75% per trial, three trials all pass about 42% of the time. This is exam trap number four.

## Token figures, each with its own baseline

Anthropic gives two sets of token figures. They are easy to mix up, because each has a different baseline.

| Compared with | Figure | Source of the figure |
|---|---|---|
| Chat | Agents typically use about 4 times the tokens. Multi-agent systems use about 15 times. | Anthropic's data |
| A single agent on the same task | Multi-agent implementations typically use 3 to 10 times the tokens, and they often take longer overall. | Anthropic's testing |

Anthropic adds a note on economic viability: a multi-agent system needs tasks whose value is high enough to pay for the extra performance.

## Who holds the plan

The Claude Code workflows docs compare subagents, skills, agent teams and workflows, and say that the difference "is who holds the plan". The lesson turns that question into three answers. This is the course's reading.

| Who holds the plan | What the lesson calls it |
|---|---|
| Your code | A workflow |
| A script that Claude wrote | A dynamic workflow. The script holds the loop, the branching and the intermediate results. |
| Claude, turn by turn | An agent |

In the picture below, look at where the plan sits in each of the three columns, and at the two arrows that move a path towards code or towards the model.

{% include ccdp13-who-holds-the-plan.html %}

### Two uses of the word workflow

Be careful here. In the Claude Code docs, a workflow is the script that Claude writes, which the lesson calls a dynamic workflow. Do not confuse the two uses of the word. When you read "workflow", ask who wrote the plan.

### Move a path towards code when

There are four signs.

- **It takes the same steps on most inputs, read from traces.** This is the course's reading. The Academy's rule is to move to a workflow when you can list the steps.
- **Code does the step for less money or more reliably.** Sorting by token generation is far more expensive than a sorting algorithm.
- **You need to see what comes out between the steps.**
- **A single request keeps trading one fix for another.** The Academy gives one sign that a single request is not enough: a fix for one kind of request makes another kind worse. When that keeps happening, it says to try a workflow.

The fourth sign is easy to read the wrong way. It points towards code, not towards the model.

> **From the incident channel (illustrative).** A single request answers all inbound messages for a clinic's booking line. Evidence from the prompt's change history: a fix that made rescheduling replies correct made cancellation replies worse. The next fix repaired cancellations and broke rescheduling again, and the cycle keeps repeating. The team's proposal is to hand the path to an agent, "so that the model can work it out for itself".
>
> What should the team do?

**Tutor's answer.** Try a workflow, not an agent. A fix for one kind of request that makes another kind worse is the Academy's sign that a single request is not enough, and when it keeps happening the Academy says to try a workflow. The sign points towards code. Taking it as a reason to hand the path to an agent is exam trap number two.

### Move a path towards the model when

There are two signs.

**A fixed workflow is too general for the task.** Anthropic writes that a static workflow must work for all edge cases, so it is usually more generic. The fix named here is a dynamic workflow, which Claude writes for the task in front of it.

**The current model no longer needs the structure.** Anthropic's Applied AI team often sees proposed designs with an intent classifier, a fixed reasoning pipeline and an orchestrator. Its feedback on these designs is often that most of this structure was doing work the model no longer needed done for it.

### Decide for each path

You do not have to give one answer for the whole system. Decide for each path. A workflow can keep the inputs whose steps you can list, while the rest go to an agent or a person.

### When a dynamic workflow is worth its extra tokens

A dynamic workflow costs extra tokens. It is worth them in three cases:

- when a task outgrows one context window
- when verification has to be enforced by structure
- when the orchestration is worth keeping

## Folding subagents into one loop

Start with what Anthropic's Applied AI team saw. Across several enterprise deployments, a single agent with skills frequently outperformed both the one-prompt design and the subagent design on quality, often at a lower cost and latency per task.

Note the wording: "frequently" and "often", not "always".

### Keep subagents if any one of three holds

Keep subagents if any one of these holds.

| Condition | What you would see |
|---|---|
| The context holds too much | One agent loop shows a measurable drop in performance because its context holds too much. |
| Parallel work in fresh contexts | Several tasks must run in parallel, each in a new context window that you discard afterwards. |
| Tool choice or conflicting instructions | One agent struggles to choose the right tools, or its system prompt has conflicting instructions. |

One condition is enough, and the first one asks for a measurable drop.

### The target design

The target design is one loop with four parts.

| Part | What it holds |
|---|---|
| Loop | One model and one context window run an open-ended tool loop. |
| Harness | The limits: turn budgets, cost budgets and write gates. A write gate is a check before the agent writes or changes data. |
| Skills | Ordering and domain procedure. |
| Tools | Hard limits, such as validation and approval gates. |

In the picture below, look at what each layer holds: budgets and write gates in the harness, procedure in the skills and hard limits in the tools.

{% include ccdp13-target-design.html %}

## The staged migration

Anthropic's Applied AI article describes how to reach that target in stages. In the picture below, follow the three steps from left to right, then read the lesson's example underneath.

{% include ccdp13-staged-migration.html %}

### The eval comes first

First, build a small end-to-end eval before the first merge. Even 10 golden examples are enough to start.

Before each change, make sure that the eval has two kinds of task:

- a task for every chain of agents that runs together in production
- a task for every rule the agent must not break

And while a router exists, track routing accuracy.

### Three ways to reduce the subagents

Then reduce the subagents. The article names three ways. They are not a fixed order.

| Way | When and how |
|---|---|
| Merge domain subagents | Merge specialists that use each other's output, touch the same data or are often called together. Group them by shared context, and start with the subagents that have the most use. |
| Call a subagent as a tool | When you keep a subagent, it can help to have the main agent call it as a tool, so that the main agent keeps the conversation with the user. This also gives a baseline on the eval before you fold any subagent. |
| Fold a subagent into the main agent | Its prompts become skills, and its API calls become MCP tools. |

One reading aid for the first row: if a large share of production traffic is one specialist followed by a second, the two are a tightly coupled pair and a candidate to merge.

### Two rules for every fold

**Fold one subagent at a time.** Read which tasks flipped as well as the final score. Run each task more than once: one fold broke a passing process in only one run of two.

**Keep a subagent only if the folded version scores worse.** The method in three verbs: measure, change one thing at a time, keep what holds up.

### The lesson's worked example

The lesson's example shows why the folds go one at a time. The numbers are the lesson's own.

| Step | Effect on the eval | Decision |
|---|---|---|
| Merge the conflicts and deadlines specialists | It fixes the conflict-then-deadline task and breaks nothing. Passing runs go from 10 of 12 to 12 of 12. | Keep the merge. |
| Fold billing in too | It breaks the log-then-total task in one run of two. Passing runs go from 12 of 12 to 11 of 12. | Keep billing as its own specialist. |

### Why the total score is not enough

> **From the incident channel (illustrative, with the lesson's own example numbers).** A team has replaced its original router design with a single loop in one release and wants approval to ship. Evidence: the pass rate per run rose from 10 of 12 to 11 of 12. The pull request says "eval improved, ready to merge". Nobody has listed the tasks one by one.
>
> What should the team do?

**Tutor's answer.** Do not approve on the total. List which tasks flipped. In the lesson's example, a task that passed before now failed in one run of two. The total rose from 10 of 12 to 11 of 12 and hid that break. Approving a change because its total eval score went up is exam trap number three. The incident also carries exam trap number one, because the team replaced the router and all its specialists in a single release. Fold one subagent at a time, run each task more than once, and keep a subagent only if the folded version scores worse.

### Why perfect routing accuracy can still fail

> **From the incident channel (illustrative).** A legal-operations assistant uses a router with three specialists. Evidence: routing accuracy on the eval is 100%. Production escalations are concentrated in one kind of question, such as "is this filing late, and does it conflict with the hearing?". In the traces, the router picks one specialist, and that specialist answers half of the question. The team says the architecture is fine, because routing accuracy is perfect.
>
> What should the team do?

**Tutor's answer.** Look at the split, not the router. A question that needs two specialists has no right single route, so the split between specialists is the fault. Routing accuracy measures the router, and these failures come from the split. Add an eval task for every chain of agents that runs together in production, then treat the two specialists as a candidate to merge.

## Re-examining the harness when the model changes

Every harness component encodes an assumption about what the model cannot do on its own. Assumptions go stale as models improve. Anthropic gives an example: context resets added for Claude Sonnet 4.5 became dead weight on Claude Opus 4.5.

So when a new model lands, it is generally good practice to do two things:

- remove the pieces that no longer help performance
- add pieces for what the model can now do

How you remove them matters. Remove one component at a time and review the effect. A radical cut could not match the original's performance and made it hard to tell which pieces mattered.

An evaluator is not a fixed yes-or-no decision either. It is worth its cost when the task is beyond what the current model does reliably on its own.

> **From the incident channel (illustrative).** A team has moved its coding agent to a newer model. Evidence: the harness still has the context resets, the evaluator and the fixed planning step that were added for the older model. Cost per completed task did not fall after the upgrade. Two proposals are on the table. The first: change nothing, "because it works". The second: delete all three components in one release.
>
> What should the team do?

**Tutor's answer.** Neither. Remove one component at a time, and review the effect on the same tasks after each removal. Every component encodes an assumption about what the model cannot do on its own, and those assumptions go stale, so keeping everything is wrong. A radical cut is wrong too: it could not match the original's performance and made it hard to tell which pieces mattered. The two proposals are the two halves of exam trap number seven.

## Selecting the harness

### Three options

| Option | What it is |
|---|---|
| A client SDK | You write the loop, or use the beta tool runner. |
| The Agent SDK | Claude Code's tools, loop and context management in a Python or TypeScript process that you operate. |
| Claude Managed Agents | A pre-built, configurable harness in managed infrastructure, best for long-running tasks and asynchronous work. |

In the picture below, look at the order of the checks: the hard requirements come before any comparison of cost or score.

{% include ccdp13-harness-selection.html %}

### Hard requirements first

A hard requirement is a condition that the harness must meet, whatever it costs or scores. So check these first. Here is the case to know.

- Managed Agents is not currently eligible for Zero Data Retention or HIPAA BAA coverage.
- The ZDR exception is self-hosted Managed Agents, where you store the data, under Legacy ZDR.
- Anthropic's docs now describe two ZDR arrangements: Legacy ZDR, and Enterprise Frontier Safeguards ZDR, which is in beta.
- A self-hosted sandbox alone does not count. This last point is the course's reading: the docs list self-hosted execution and the self-hosted service as two options, and give the exception for the service.

> **From the incident channel (illustrative).** A team's contract requires zero data retention. Evidence: the design document chooses Claude Managed Agents, and under "data retention" it says "covered, because the sandbox is self-hosted". The eval results for the design are good, and the team wants to start the build.
>
> What should the team do?

**Tutor's answer.** Stop the build and check the hard requirement again, because the eval score cannot settle it. Managed Agents is not currently eligible for Zero Data Retention. The exception covers the self-hosted Managed Agents service under Legacy ZDR, where you store the data. A self-hosted sandbox is a different option, and in the course's reading it does not count on its own. So this design does not meet the requirement as written. This is exam trap number five.

### Managed Agents is in beta

Managed Agents is in beta. It needs the `managed-agents-2026-04-01` header, and Anthropic might refine behaviours between releases.

The course's reading: a team that builds on it should run its eval on each release.

### General versus task-specific

Claude Code is a general harness that Anthropic uses widely. Task-specific harnesses excel in narrow domains.

The course's rule: make a general harness the default, and use a task-specific harness only if it scores better on the eval. Again, this is the course's reading.

### Three patterns from the harness design article

Anthropic's harness design article names three patterns that teams should use.

| Pattern | What it means |
|---|---|
| Use what Claude already knows | Build with tools that Claude understands well, such as bash and a text editor. |
| Ask what you can stop doing | A harness encodes assumptions about what Claude cannot do on its own, and those assumptions should be tested as Claude gets more capable. |
| Set boundaries carefully | Make an action a dedicated tool when the harness must intercept, gate, render or audit it, and check that choice again over time. |

The third pattern carries one more instruction: keep one model for a whole session. Caches are model-specific, so a switch breaks them.

## Selecting the framework

A framework simplifies three things: calling the model, defining and parsing tools, and chaining calls.

It also has costs. Frameworks often add layers of abstraction that can hide prompts and responses, making them harder to debug. They can also tempt you to add complexity when a simpler setup would suffice.

From that, three pieces of advice:

- Start with the APIs directly.
- If you use a framework, understand its underlying code. Wrong assumptions about it are a common source of customer error.
- As you move to production, do not hesitate to reduce abstraction layers and build with basic components.

What if you already run on another framework? Anthropic's cookbook moves an agent from the OpenAI Agents SDK to the Claude Agent SDK one primitive at a time, without rewriting the business logic.

### Five checks before a framework becomes the standard

The course gives a team five checks to run before a framework becomes the standard. These are the course's reading.

| Check | What the team must have |
|---|---|
| Traces | Traces show what each step sent and received. |
| Cost | Cost and tokens for each run. |
| Tool schemas | Tool schemas that the team writes itself. |
| Guardrails | Guardrails in the team's own code. |
| The next model | The design moves easily to the next model. Rigid multi-agent structures often stopped a new model from doing more of the work. |

## Reusable-pattern standards

Remember the course's reading of the term: the patterns, packaged parts and harness and framework defaults that a team agrees to build from, with an owner and an eval for each part.

### Without standards

The course material describes what happens without them:

- hundreds of overlapping subagents with no standards and no owner
- every team adds a sentence to the system prompt, so rules conflict
- local evals that nobody owns as a set

### Patterns are not fixed rules

Anthropic's patterns are not fixed rules. Developers shape and combine them for their own use.

The same care applies to sample code. The cookbook's pattern notebooks are sample implementations, not production code. Add your own limits, tests and telemetry.

### Components, each for its job

A standard says which component a team reaches for.

| Component | Its job |
|---|---|
| Tools | To act, read live data or return a fixed shape. Group them by user intent. |
| Skills | How a team does its work. |
| Knowledge bases | Reference material needed some of the time. |
| Scripts | Deterministic operations. |

### Packaging

- Agent Skills is an open standard.
- Custom Skills do not sync across surfaces, such as claude.ai, the Claude API and Claude Code.
- A plugin packages several skills, subagents, hooks or MCP servers as one unit, and you can publish it in versioned releases.

### Ownership

Ownership has two levels.

| Who | Owns |
|---|---|
| One central team | End-to-end quality and the system prompt. It checks every new tool and eval. |
| Other teams | Skills and tools, each with a named owner and its own eval. |

Measure what each skill costs and how often it is used, and delete the ones nobody uses.

In the picture below, look at the centre and the edges: what the central team holds, and what each other team owns with its name and its eval on it.

{% include ccdp13-standards.html %}

### A skill only advises

A skill only advises the model. A policy that must always hold needs something deterministic behind it, such as a hook that blocks the action. A rule in a tool or a hook holds whatever the model decides.

> **From the incident channel (illustrative).** Seven product teams build on one shared support agent. Evidence: each team has shipped its own subagent, and each has added a sentence to the system prompt. Two of those sentences now disagree: one says to keep every reply to one short paragraph, and another says to always include the full fee breakdown. Each team's local eval passes. No one runs them as a set. A rule that says "never issue a refund above the limit without approval" lives in a skill, and last week the agent broke it once.
>
> What should the team do?

**Tutor's answer.** Set the ownership, then move the rule. One central team should own end-to-end quality and the system prompt, and check every new tool and eval. The other teams should own skills and tools, each with a named owner and its own eval, in place of a subagent and a prompt sentence each. The refund rule is a policy that must always hold, and a skill only advises the model. Put something deterministic behind it, such as a hook that blocks the action or an approval gate in the tool. Letting each product team ship its own subagent and add its own sentence is exam trap number six.

## Exam traps

These eight are the most likely to appear as wrong options. For each, know why it is wrong and what the right move is.

| Trap | Why it is wrong | The right move |
|---|---|---|
| Replacing a router and all its specialist subagents with one agent loop in a single release | In the lesson's example, one change held up and the next one broke a passing task. | Fold one at a time against an end-to-end eval. |
| Taking "a fix for one kind of request makes another kind worse" as a reason to hand a path to an agent | The Academy gives it as the sign to try a workflow. It points towards code. | Try a workflow. |
| Approving a change because its total eval score went up | A total can hide a task that passed before and now fails. | List which tasks flipped, and run each task more than once. |
| Calling a customer-facing agent reliable because 75% of single trials pass | Users expect reliable behaviour every time. At 75% per trial, three trials all pass about 42% of the time. | Report pass^k. |
| Choosing Managed Agents under zero data retention because the sandbox is self-hosted | The exception covers the self-hosted Managed Agents service under Legacy ZDR, a different option. | Check hard requirements first, against the option that the exception names. |
| Letting each product team ship its own subagent and add its own sentence to the system prompt | Subagents overlap with no owner, and rules in the prompt conflict. | One central team owns the system prompt and end-to-end quality. Other teams own skills and tools, each with an owner and an eval. |
| Keeping every harness component after a model upgrade, or removing them all at once | Assumptions go stale as models improve. A radical cut makes it hard to tell which pieces mattered. | Remove one component at a time and review the effect. |
| Adding subagents or a new framework because the design looks more advanced | Anthropic's aim is the right system for your needs. | Choose from the evidence for each path. |

### The three anti-patterns

**A path that takes the same steps on almost every input, left in the agent.** It is wrong because it pays for flexibility it does not use.

**A coded split that fails on questions crossing two specialists, kept because routing accuracy is high.** It is wrong because routing accuracy measures the router, and the failures come from the split.

**A framework chosen for its feature list when traces cannot show what each step sent.** It is wrong because hidden prompts and responses make production failures harder to debug.

## Test yourself

Now close the tables and try the drill below. For each question, find the evidence in the scenario first, then decide what the team should do before you look at the options.

{% include ccdp-quiz-1-3.html %}

## Revision checklist

Tick each line only when you can explain it without looking.

- The exam guide's line, the four terms, and which two are the course's reading.
- The four kinds of evidence for a path, why you run the same tasks before and after, and where billed history comes from.
- What pass^k is, who it matters for, and the 75% example.
- The two sets of token figures, each with its baseline.
- The three answers to "who holds the plan", the two uses of the word workflow, and the signs that move a path towards code or towards the model.
- The three conditions for keeping subagents, and the four parts of the target design.
- What the eval needs before each change, the three ways to reduce subagents, and the two rules for every fold.
- Why a total score can hide a break, and why perfect routing accuracy can still fail.
- What to do with harness components when a new model lands.
- The three harness options, the hard requirement about Managed Agents and ZDR, and the three patterns from the harness design article.
- What frameworks give and hide, and the five checks.
- Which component does which job, the packaging facts, the two levels of ownership, and why a skill only advises.
- Why each of the eight traps and three anti-patterns is wrong.

When every line is ticked, you are ready for the next sub-skill.
