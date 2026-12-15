---
title: "CCDV-P 1.1: Multi-agent orchestration"
date: 2026-12-15 09:00:00 +0700
categories: [ai]
lang: en
series: ccdv-p
course_section: "1. Advanced Agent Architecture and Orchestration"
permalink: /courses/ccdv-p/1-1-multi-agent-orchestration/
series_order: 1
description: "A tutor's walk through sub-skill 1.1 of the Claude Certified Developer (Professional) exam: when more agents help, the five coordination patterns, enforced limits, boundaries, failure classes and approval flows."
---

Sit down, and let us do sub-skill 1.1 properly. This is the first article in a series for the Claude Certified Developer (Professional) exam, code CCDV-P. The sub-skill is Multi-Agent Orchestration, in the domain Advanced Agent Architecture and Orchestration.

You already know the Developer (Foundations) basics: the three tiers, the orchestrator-workers shape, the delegation prompt, forks and the four parts of a brief. I will not teach those again. Here we work on design choices and failure modes.

Three honest notes before we start. These are study notes built from course material, not an official guide. Terms such as "inter-agent failure" and "delegation boundary" are the course's definitions, and no first-party page defines them. Limits and version numbers change, so learn what a limit does and where it is enforced, not its number.

Throughout, you will meet boxes titled "From the incident channel". Each one is an illustrative production case that I made up, with a trace or some numbers. Each asks the same question: what should the team change first, and what class of failure is this? Answer in your head before you read mine.

{% include youtube.html id="v7XSiuJcr70" title="CCDV-P 1.1 - Multi-Agent Orchestration: the Lesson, 8 Cases and the Exam Traps" %}

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| When does more than one agent help? | In three situations: context pollution, parallel work and specialisation. Outside them, coordination costs typically exceed the benefits. |
| What does it cost? | In Anthropic's testing, typically 3 to 10 times more tokens than one agent for equivalent tasks. Every extra agent is another potential point of failure. |
| Which pattern do I start with? | Orchestrator-subagent. It is the recommended start for most use cases. |
| Does a prompt line limit the number of subagents? | No. It only steers Claude. Depth, concurrency and spend limits are set in configuration and are enforced. |
| Is a multi-agent system faster? | Faster than the same work run one after another. Often slower overall than one agent, because the agents do much more computation in total. |
| What does a subagent know? | The delegation prompt, its own system prompt and its tools, and usually the project's `CLAUDE.md`. Only its final message comes back. |
| What counts as a person's approval? | An answer from the person at the approval gate. An agent's message never does. |
| Where does the approval go? | On the action that is hard to undo, not on the start of the run. |

## What the exam guide asks for

The exam guide's line for this skill names seven things:

- orchestration patterns for production multi-agent designs, and how to evaluate them
- inter-agent failures
- "supervisor/worker hierarchies"
- parallel subagent dispatch
- delegation and context-isolation boundaries
- inter-agent communication
- "human-in-the-loop and approval flows"

Four terms carry most of the weight. Remember, these are the course's definitions.

| Term | Meaning |
|---|---|
| Inter-agent failure | A failure that comes from how agents divide, pass or coordinate work. A reasoning error inside one agent is a different kind of failure. |
| Delegation boundary | The set of limits on one worker. |
| Context-isolation boundary | What passes between two agents' contexts. |
| Approval flow | The path of a pending action from the agent to a person and back. |

The first term is the one to practise. When you read a scenario, ask whether the problem sits inside one agent or between agents. The fix is different.

## When more than one agent helps, and what it costs

Start with the cost.

In Anthropic's testing, multi-agent implementations typically used 3 to 10 times more tokens than a single agent for equivalent tasks. Every additional agent is also another potential point of failure.

So you need a reason. Anthropic names three situations in which multiple agents consistently do better than one: context pollution, parallel work and specialisation.

Outside these situations, the coordination costs typically exceed the benefits.

Two kinds of domain are not a good fit for multi-agent systems today: domains where all agents must share the same context, and domains with many dependencies between agents.

Look at the picture below as a gate. A task must pass through one of the three doors before a second agent is worth its tokens.

{% include ccdp-when-multi-agent.html %}

> **From the incident channel (illustrative).** A team replaced a single ticket-triage agent with four agents: reader, classifier, router, summariser. Evidence: tokens per ticket rose from about 9,000 to about 52,000. Accuracy on the weekly sample did not move. Every agent needs the full ticket, and each step depends on the one before it.
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Go back to one agent. This is the first anti-pattern: a multi-agent design for a task that shows none of the three situations. Nothing pollutes the context, nothing runs in parallel and nothing needs specialisation. The agents share the same context and depend on each other, which is exactly the poor fit. The token rise is the coordination cost, with no benefit to pay for it.

## Five coordination patterns

There are five coordination patterns. Learn each by the kind of work it fits.

| Pattern | Where it fits |
|---|---|
| Generator-verifier | Quality-critical output with explicit evaluation criteria. |
| Orchestrator-subagent | A clear split into bounded subtasks. The recommended start for most use cases. |
| Agent teams | Parallel, independent, long-running subtasks. |
| Message bus | Event-driven pipelines where the set of agents keeps growing. |
| Shared state | Collaborative work where agents build on each other's findings. |

One distinction matters. In agent teams, the workers keep running from one assignment to the next. This worker persistence is what makes agent teams differ from orchestrator-subagent.

Production systems often combine patterns. As an illustrative example, an orchestrator's subagents might each run a generator-verifier loop. Name both.

In the picture below, look at who talks to whom in each pattern, and where the work is held.

{% include ccdp-five-patterns.html %}

### Sectioning versus orchestrator-workers

These two look alike, and the difference is who decides the subtasks. Sectioning fixes the parallel subtasks in code. In orchestrator-workers, the orchestrator decides the subtasks from each input.

### What decides which agents run, per product

The same question, "what decides which agents run?", has a different answer in each product.

| Product | What decides | Scale |
|---|---|---|
| Subagents (Claude Code, Agent SDK) | Claude, turn by turn | A few delegated tasks per turn |
| Agent teams (Claude Code, experimental) | A lead agent with a shared task list | A handful of long-running peers |
| Dynamic workflows | A script | Dozens to hundreds of agents per run |

Claude Managed Agents (beta) puts subagents, dynamic workflows and an advisor in one multiagent block of the type `multiagent_20261001`. Three details matter:

- A subagent's thread stays available for follow-up messages. A workflow run's threads do not.
- The advisor is off by default. Only the primary thread can consult it, and the advisor is not a subagent.
- The API still accepts the `coordinator` type. A coordinator agent still delegates to the agents that you list. It cannot start workflow runs, and it cannot define subagents itself.

> **From the incident channel (illustrative).** A contract-drafting pipeline uses a generator and a verifier. Evidence from one week: the verifier passed 412 of 415 drafts. Legal review then rejected 61 of the passed drafts. The verifier's prompt says "check that the draft is good".
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Give the verifier concrete criteria, and add negative tests. The class is "no criteria". Generator-verifier fits quality-critical output with explicit evaluation criteria. Without the criteria, the pattern is only a second agent that agrees.

## Supervisor/worker hierarchies and limits that are enforced

In Claude Code and the Agent SDK, a subagent can spawn subagents of its own. So one prompt can grow into a tree of agents.

A line in the prompt such as "use few subagents" only steers Claude. It is not a limit. Set the limits as well.

| Limit | Where it is set | What happens at the limit |
|---|---|---|
| Depth | `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | A subagent at the limit does the work itself and returns one summary. |
| Concurrency | `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | Claude Code refuses to spawn and returns "Concurrent subagent limit reached". |
| Spend | `max_budget_usd`, with no default limit | Claude Code refuses more subagents, stops running background subagents and ends the query with `error_max_budget_usd`. |

Two details complete the table. Sessions with ultracode on are exempt from the concurrency limit. Ultracode is a Claude Code setting that makes Claude run dynamic workflows for substantial tasks. And to stop one subagent from spawning others, leave `Agent` out of its tools.

In Managed Agents, delegation is one level deep. A session can have at most 25 child threads at a time, idle ones included. Advisor threads and a workflow run's threads do not count towards that cap. Do not memorise the number. Remember that idle threads count, and which threads do not.

In the picture below, look at where each limit sits on the tree, and what the agent at that point does when it hits the limit.

{% include ccdp-hierarchy-limits.html %}

> **From the incident channel (illustrative).** A user asked a research assistant "what is our refund window?". Evidence: the trace shows 38 subagents across three levels, and the query cost eleven times the daily average. The lead's system prompt contains the line "use few subagents". No depth, concurrency or spend limit is set.
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Set the enforced caps first: depth, concurrency and `max_budget_usd`. Then add effort rules to the prompt, so that a simple query gets little effort. The class is "effort not scaled to the query". The prompt line was already there and did not hold, because it only steers. This is also exam trap number one.

## Parallel subagent dispatch

Anthropic's article on building multi-agent systems makes two comparisons. Keep them apart.

| Compared with | Result | Why |
|---|---|---|
| The same work run one after another | In parallel, it takes less time in total. | The Agent SDK docs add that independent subtasks finish in about the time of the slowest one, against the sum of their times. |
| One agent | A multi-agent system often takes longer overall. | Its agents do much more computation in total. The primary benefit of parallel agents here is thoroughness. |

When do you get real speed? When a task splits into independent pieces, such as research across several sources or tests for several components. Then parallel subagents can give large speedups, because the subagents divide the work that one agent would do.

In the picture below, compare the three timelines: sequential workers, parallel workers and one agent.

{% include ccdp-parallel-timing.html %}

Three operational facts follow.

**You must parallelise explicitly.** In an orchestrator you build, subagents run one after another unless you parallelise them explicitly. If you forget, you pay multi-agent token costs with no gain in speed.

**In the Agent SDK, a spawned subagent runs in the background by default.** The `Agent` tool returns the status `async_launched`, and the report arrives in a later turn. Claude waits when its next action needs the report. You can also ask Claude in the prompt to wait for a subagent.

**Detailed results fill the parent's context.** Many subagents that each return detailed results can fill much of the main conversation's context.

> **From the incident channel (illustrative).** A custom orchestrator sends three independent test-writing tasks to three workers. Evidence: the workers took 40, 55 and 70 seconds. The whole run took 171 seconds. Token use was four times that of the old single agent.
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Parallelise the dispatch explicitly. The run time is about the sum of the three workers, so they ran one after another. Independent subtasks should finish in about the time of the slowest one, here about 70 seconds. The class is "workers run one after another", and the symptom is multi-agent cost at single-agent speed.

## Delegation and context-isolation boundaries

A delegation boundary is the set of limits on one worker. Write it as five lines for each worker.

| Line | What it fixes |
|---|---|
| Told | The brief, with every rule restated and an output format, plus an Obstacles section. |
| Touches | Its tools, MCP servers and data. |
| Decides | The permission mode that it really runs in. |
| Spawns | Whether it can start agents, and how deep. |
| Returns | The shape of its final message, or a reference to stored work. |

In the picture below, look at the five lines around one worker, and at the two arrows: what goes down and what comes up.

{% include ccdp-boundaries.html %}

### Decides: the mode it really runs in

The word "really" matters. In Claude Code, the mode you write in a subagent's definition is not always the mode it runs in.

| Situation in Claude Code | What the worker runs in |
|---|---|
| Main conversation in `bypassPermissions`, `acceptEdits` or auto mode | That mode. The subagent's own `permissionMode` is ignored. |
| Plan mode | It applies to the subagents you define too. |
| A new agent-team teammate | The lead's mode, `bypassPermissions` included. |
| A new teammate when the lead is in `dontAsk` mode | Manual mode instead. |

### Managed Agents: what is shared, and inline agents

In Managed Agents, all agents in a session share the sandbox where the session runs, its filesystem and the vault credentials. So the sandbox is not a boundary between agents.

You limit an agent's MCP servers in its agent definition. That works only for agents that have a definition.

An inline agent is one that is not saved. The agent that the session runs, or a workflow, defines it when it hands out work. It has no definition of its own, so you cannot limit it this way. Inline agents are on by default.

To allow only the agents you list, disable `inline_agents` in both `subagents` and `workflows`, and list at least one agent in each. With no agents listed, the request fails with a 400 error.

### When not to split

Split the work only when you can truly isolate each part's context. Keep these in one agent:

- sequential phases of one piece of work
- tightly coupled components
- work that needs shared state

### The context-isolation boundary: down and up

**Down.** A subagent that is not a fork gets only the delegation prompt from its parent, plus its own system prompt and its tools. Most subagents also load the project's `CLAUDE.md`. The built-in Explore and Plan agents, and a subagent with `omitClaudeMd`, skip it. So restate in the delegation prompt every rule that the subagent must follow and does not get from `CLAUDE.md`.

**Up.** Only the final message returns. For large outputs, the subagent can store its work in an external system and return a short reference to it, such as an ID or a path.

### Unreviewed content and the report scan

A subagent may read content that nobody reviewed. That content can carry instructions aimed at the main conversation.

Claude Code (v2.1.210 and later) scans each final report, and a header says that instructions or approval claims inside it carry no authority. Learn the behaviour, not the version. And learn its limit: the scan does not replace limits on what a subagent can reach.

> **From the incident channel (illustrative).** A read-only audit subagent deleted a generated folder. Evidence: its definition sets a restrictive `permissionMode`. The trace shows that the main conversation was in `bypassPermissions` when it delegated. The team's proposed fix is to move the audit subagent to a bigger model.
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Fix the boundary, not the model. Under `bypassPermissions` in the main conversation, the subagent runs in that mode and its own `permissionMode` is ignored. So the Decides line was never what the team thought. Limit the Touches line as well: take the tools that can delete away from an audit worker. This is a delegation-boundary failure, and the proposed fix is exam trap number seven: a bigger model when the evidence points at a boundary.

## Inter-agent communication

Agents can pass information in several ways. Each has a weak point.

| Channel | How it works | What to watch |
|---|---|---|
| Through the orchestrator | A finding that one worker needs from another must pass through it. | After several such handoffs, details are often lost or summarised away. |
| Through a store, with references | A worker stores its work and passes a short reference, such as an ID or a path. | A shared store is one fix when a worker misses another worker's finding. |
| `SendMessage` in Claude Code | Claude can resume or message a subagent by ID or name. | If a newer agent now has that name, Claude Code refuses the send. |
| Agent team | Teammates share a task list and message each other. | The lead's conversation history does not carry over. |
| Managed Agents | Thread events record messages between threads. | The record of what one thread sent to another. |

In the picture below, follow one finding as it passes through each handoff, and see how much of it is left at the end.

{% include ccdp-telephone-game.html %}

> **From the incident channel (illustrative).** A pipeline is split by type of work: a planner, an implementer, a tester and a reviewer, each a separate agent. Evidence: the planner's note said "do not touch the v1 endpoint, two partners still call it". By the time the brief reached the tester, it said "check the endpoints". The v1 endpoint was removed and the tests passed.
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Split by context, not by type of work. The class is "work split by type", which the course calls the telephone game: details lost at each handoff. Planning, implementing and testing one change are sequential phases of one piece of work, so they belong in one agent. Where a split is justified, keep the full finding in a store and pass a reference.

## Inter-agent failures: symptom, class, fix

This is the table to know by heart. A scenario gives you the symptom, with evidence. You name the class and choose the fix.

| Symptom | Class | Fix |
|---|---|---|
| Dozens of subagents for a simple query | Effort not scaled to the query | Effort rules in the prompt, and enforced caps |
| Details lost at each handoff | Work split by type (the telephone game) | Split by context |
| A worker misses another worker's finding | The orchestrator as a bottleneck | One agent for dependent work, or a shared store |
| Multi-agent cost at single-agent speed | Workers run one after another | Parallelise explicitly |
| Agent team outputs that conflict, or two teammates that edit the same file | Teammates whose work affects each other's, or who share files | Split the tasks so that each teammate owns its own files, and add a way to resolve conflicts |
| A verifier passes nearly everything | No criteria | Concrete criteria and negative tests |
| A generator and verifier that never stop | No iteration limit | A limit, then escalate to a person or return the best attempt |
| A message bus that handles nothing and never crashes | An event dropped or misrouted | Logging and correlation of events |
| Shared-state agents that loop | No termination condition | A time budget, a convergence threshold or one agent that decides |
| The whole system stops | The coordinator or router failed | Shared state, with no single point of failure |

Notice the pattern in the fixes. None of them is "add an agent" or "use a bigger model". Each one changes how the work is divided, passed or coordinated.

### Workers that stop early

A worker that stops early is dangerous because its output can look finished.

| Case | What you get |
|---|---|
| Any API error in Claude Code | Claude Code never delivers an API error as a subagent's result. |
| A foreground subagent with some text output | The text is returned, with a note that it was cut off. |
| A foreground subagent with no text output | It fails with "Agent terminated early due to an API error". |
| A background subagent | It is marked failed. |
| Output stopped at `maxTurns` | Claude Code (v2.1.246 and later) marks it as partial. |
| An interrupted child thread in Managed Agents | It sends no end-of-turn report, so the primary thread's agent may wait. |

The last rule is yours to implement. Your own orchestrator must mark cut-off and failed workers too.

> **From the incident channel (illustrative).** A custom orchestrator merges reports from six audit workers into one compliance summary. Evidence: worker 4's report ends in the middle of a sentence after covering 3 of 11 services. The summary says "no issues found in any service". The orchestrator's merge step has no field for a worker's completion state.
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Make the orchestrator mark cut-off and failed workers, and make the merge step refuse to treat a partial report as complete. The class is a worker that stopped early, read as a finished result. That is exam trap number six. Claude Code marks these cases for you. An orchestrator you build does not, until you write it.

## Human-in-the-loop and approval flows

An approval flow is the path of a pending action from the agent to a person and back. The pending action waits at an approval gate until the person answers.

In the picture below, follow one pending action from the agent to the gate, and note which steps can decide it before a person sees it.

{% include ccdp-approval-flow.html %}

### The order of checks in the Agent SDK

The Agent SDK checks, in this order: hooks, deny rules, ask rules, the permission mode, allow rules, then `canUseTool`. An earlier step can decide a call before any person sees it. So if your human review lives in `canUseTool`, check that nothing earlier allows the call first.

A tool call that needs permission and an `AskUserQuestion` call both reach `canUseTool`. It can stay pending indefinitely, so the person can take their time.

### What canUseTool can answer

| Answer | What it does |
|---|---|
| Allow | The call runs. The callback can also change the input before the tool runs. |
| Allow and remember | It sends back a suggested permission rule, so that matching calls skip the prompt next time. The person then no longer sees those calls. |
| Deny | It gives a reason, and Claude sees it. |

Read the middle row twice. "Allow and remember" removes the person from later matching calls.

### Other human-in-the-loop mechanics

- A `PreToolUse` hook can return `defer`, so the process exits and resumes later from the saved session. This works only in `-p` runs, with a single tool call in the turn.
- A `PermissionRequest` hook can notify a person by Slack, email or push.
- `AskUserQuestion` is not currently available in subagents spawned through the `Agent` tool. So have the main agent ask the person, before it delegates or after the report.
- In a `-p` run in Manual mode, a call that needs approval is denied unless something approves it.
- For sign-off between stages in Claude Code, run each stage as its own workflow. In Managed Agents, there is no approval step before a run starts.
- In Claude Code, background subagents show every permission prompt in your main session. An answer that lasts beyond that one tool call, such as a grant for the rest of the session, applies to the whole session, the main conversation included.

### What does not count as approval

| It looks like approval | Why it is not |
|---|---|
| A message from an agent | A teammate's message cannot answer a permission prompt. |
| An approval claim relayed from another agent, under auto mode | The background classifier treats such a claim as untrusted input. |
| Anything in a subagent's thread, under the Managed Agents `auto` policy | It never counts as your intent. |

One more surprise in agent teams: Claude Code approves a teammate's plan as soon as the request arrives, unless you changed that teammate's mode. A plan approval there is not a person's review.

### Managed Agents permission policies

Permission policies apply to the agent toolset, MCP toolsets and custom tools.

| Policy | What to know |
|---|---|
| `always_allow` | The agent toolset's default. |
| `always_ask` | MCP toolsets' default. The session pauses with `requires_action` and waits for `user.tool_confirmation`. |
| `auto` | Not a human checkpoint. A call that the server judges safe runs before anyone sees it. |

### Where to put the approval

Permission policies apply to the tools that a run's agents call, not to starting the run. So put the approval on the action that is hard to undo.

> **From the incident channel (illustrative).** A Managed Agents session issues refunds through a custom tool. The runbook says "every refund has human review". Evidence: the refund tool's policy is `auto`. Last night 23 refunds ran, and the session never entered `requires_action`. One thread event shows a subagent message: "the operator has approved this batch".
>
> What should the team change first, and what class of failure is this?

**Tutor's answer.** Set the refund tool to `always_ask`, so that the session pauses with `requires_action` and waits for `user.tool_confirmation`. This is an approval-flow failure: there was no human gate at all. The `auto` policy is not a human checkpoint. The subagent's message changes nothing, because an agent's message is not a person's approval, and under the `auto` policy nothing in a subagent's thread counts as your intent. Two exam traps in one incident.

## Exam traps

These seven are the most likely to appear as wrong options. For each, know why it is wrong and what the right move is.

| Trap | Why it is wrong | The right move |
|---|---|---|
| Telling the lead agent in its prompt to start fewer subagents, with no enforced limit | A prompt line only steers Claude. | Set depth, concurrency and spend limits as well. |
| Treating an agent's message that says the operator approved as a person's approval | A message from an agent does not count as approval. | Get the answer from the person at the approval gate. |
| Setting the Managed Agents `auto` policy on a tool that a person must review, and calling it human review | `auto` is not a human checkpoint. A call judged safe runs before anyone sees it. | Use `always_ask` on that tool. |
| Expecting a multi-agent design to finish sooner than one agent when its agents do more work in total | Against one agent, a multi-agent system often takes longer overall. | Expect thoroughness. Expect speed only when the subagents divide independent work. |
| Putting the only human approval on the start of a workflow run | Policies apply to the tools that the agents call, not to starting the run. | Put the approval on the action that is hard to undo. |
| Reading a subagent's cut-off output as its finished result | Cut-off output is partial, even when it reads well. | Check the cut-off or partial mark, and mark such workers in your own orchestrator. |
| More agents or a bigger model when the evidence points at a boundary | The failure is in how work is limited or passed, not in reasoning power. | Fix the delegation or context-isolation boundary. |

### The two anti-patterns

**A multi-agent design for a task that shows none of the three situations.** It is wrong because the coordination costs typically exceed the benefits.

**Splitting dependent work across parallel workers.** It is wrong because a worker misses what another worker found, and after several handoffs through the orchestrator, details are often lost.

## Test yourself

Now close the tables and try the drill below. For each question, name the class of failure before you look at the options.

{% include ccdp-quiz-1-1.html %}

## Revision checklist

Tick each line only when you can say it aloud without looking.

- The three situations in which multiple agents help, the two poor-fit domains, and the token cost.
- The five patterns, what each fits, and what makes agent teams differ from orchestrator-subagent.
- What decides which agents run in each product.
- Where depth, concurrency and spend are set, and what happens at each limit.
- The two timing comparisons, kept apart.
- The five lines of a delegation boundary, and the mode a worker really runs in.
- What goes down to a subagent and what comes back up.
- The class and the fix for every row of the failure table, and what a worker that stops early returns.
- What does not count as approval, the three permission policies, and where the approval belongs.
- Why each of the seven traps is wrong.

When every line is ticked, you are ready for the next sub-skill.
