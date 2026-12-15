---
title: "CCDV-P 1.2: Durable execution and state management"
date: 2026-12-15 09:30:00 +0700
categories: [ai]
lang: en
series: ccdv-p
course_section: "1. Advanced Agent Architecture and Orchestration"
permalink: /courses/ccdv-p/1-2-durable-execution-state-management/
series_order: 2
description: "A tutor's walk through sub-skill 1.2 of the Claude Certified Developer (Professional) exam: the four kinds of state, the SessionStore mirror, checkpoints, resumability, side effects on recovery, memory patterns and model version change."
---

Welcome back. Last time we did [sub-skill 1.1, multi-agent orchestration]({% post_url 2026-12-15-ccdv-p-1-1-multi-agent-orchestration %}). Today we do sub-skill 1.2 of the Claude Certified Developer (Professional) exam, code CCDV-P: Durable Execution and State Management. It sits in the same domain, Advanced Agent Architecture and Orchestration. The whole series is listed on the [series page]({{ '/courses/ccdv-p/' | relative_url }}).

You already know the Developer (Foundations) basics: capturing `session_id`, resuming after `error_max_turns`, what a SessionStore is for, and the memory tool. I will not teach those again. Here we work on failure modes and design choices.

Three honest notes before we start. These are study notes built from course material, not an official guide. "Durable execution" and "state management" are the course's definitions, and no Anthropic page defines them. Limits and versions change, so learn what a limit does and where it bites, not its number.

As before, you will meet boxes titled "From the incident channel". Each one is an illustrative production case that I made up: a long-running agent, and some evidence that something went wrong. Each asks the same question: what should the team do first? Answer in your head before you read mine.

{% include youtube.html id="IxR1mndffEk" title="CCDV-P 1.2 - Durable Execution and State Management: 8 Cases and the Exam Traps" %}

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| What does a session persist? | The conversation. The Agent SDK docs: "Sessions persist the conversation, not the filesystem." |
| Where does everything live by default? | On the container's disk. Nothing there survives a container restart, a scale-down or a move to a different node. |
| Is a SessionStore a backup of everything? | No. It is a mirror of transcripts only, and its writes are best effort. |
| Does `rewind_files()` undo everything? | No. It restores files changed by `Write`, `Edit` and `NotebookEdit`. It does not rewind the conversation, and no checkpoint undoes an outside action. |
| Continue or resume after a restart? | Resume, with a session ID, wherever there are several sessions. Continue takes the most recent session in the directory. |
| How long does a Managed Agents sandbox last? | Sandbox state is kept for only 30 days after the sandbox was created. Activity does not extend it. |
| How do I stop a restarted worker repeating an outside action? | An idempotency key that is the same on every attempt, enforced outside the model. A prompt rule is not a guard. |
| What do I do after a `max_tokens` stop or a refusal? | Branch on the stop condition. Do not send the same request again. |
| What survives a model change? | The whole transcript, kept in one history. A resumed run keeps the system prompt and tools it started with. |

## What the exam guide asks for

The exam guide's line for this skill is one sentence:

> "Applying session persistence, checkpointing, resumability, and memory architecture patterns to long-running agents that must survive interruption, restart, and model version change."

Read it as two lists. Four things you apply: session persistence, checkpointing, resumability and memory architecture patterns. Three things the agent must survive: interruption, restart and model version change. This article follows that order.

Two terms sit in the title of the sub-skill. Remember, these are the course's definitions.

| Term | Meaning |
|---|---|
| Durable execution | The agent run records its progress outside the process that runs it, so another process can carry on after a crash, a restart or a redeploy. |
| State management | Deciding where each piece of state lives and who may change it. |

## Four kinds of state, and what keeps each

An agent does not have one state. It has four, and each has a different keeper.

| Kind of state | What keeps it |
|---|---|
| The conversation | The Agent SDK session transcript, or the Managed Agents session event log. |
| The working files | Git, a mounted volume or object-store sync, file checkpoints, or the Managed Agents sandbox. |
| Knowledge for later sessions | Memory files or memory stores. |
| Business progress | Your own systems. An example is which applications have a posted decision. |

The line to remember comes from the Agent SDK docs: "Sessions persist the conversation, not the filesystem."

In the picture below, look at the four columns, and at what keeps each kind of state.

{% include ccdp12-four-states.html %}

### The default: everything on the container's disk

By default, three things live on the container's disk: transcripts, `CLAUDE.md` memory files and working-directory files.

None of them survive a container restart, a scale-down or a move to a different node.

> **From the incident channel (illustrative).** A research agent runs for hours in one container. Evidence from the platform timeline: at 02:14 the node was drained and the container moved to a different node. At 02:15 the service tried to carry on. The transcript was gone, the `CLAUDE.md` memory files were gone and the working directory was empty. No store, volume or sync is configured.
>
> What should the team do first?

**Tutor's answer.** Give each kind of state a home outside the container. This is the first anti-pattern: the only copy of a session, its files and its memory on the container's disk. Local disk does not survive a restart, a scale-down or a move, and this was a move. The conversation needs a store. The working files and the memory files need their own storage, such as a mounted volume or an object-store sync. Business progress belongs in the team's own systems.

## Session persistence: the SessionStore is a mirror

You know what a SessionStore is for. Now learn how it writes.

### The write path

The subprocess writes each batch to local disk first. The SDK then sends the same batch to `append()`. So the store is a mirror.

One case changes that. On a run resumed from the store, the local copy is deleted at the end of the run. After that, the store holds the only durable copy.

In the picture below, follow one batch from the subprocess to local disk and then to the store, and note which copy is left when a resumed run ends.

{% include ccdp12-sessionstore-mirror.html %}

### Mirror writes are best effort

A mirror write can fail, and the SDK does not stop the run for it.

| Situation | What the SDK does | What you do |
|---|---|---|
| `append()` is rejected | It tries up to two more times. | Nothing yet. |
| `append()` times out | It does not retry, because the call may still land. | Nothing yet. |
| A retried batch arrives twice | Nothing. This can happen. | Deduplicate by `entry.uuid`, and keep entries that have no uuid. |
| The batch still fails | It emits `mirror_error`, drops the batch and carries on. | Alert on `mirror_error` if store durability matters. |

On a run resumed from the store, the dropped batch has no other copy once the run ends. Until then, the local transcript still holds it.

> **From the incident channel (illustrative).** An overnight run was resumed from the store on a new host. Evidence from the logs: 14 `mirror_error` lines between 01:40 and 01:52, during a storage outage. The run then carried on for three more hours and is still going. A team member writes: "The session never stopped, so the store has everything."
>
> What should the team do first?

**Tutor's answer.** Treat the store as incomplete. Each `mirror_error` is a batch that the SDK dropped before it carried on, so a session that kept running proves nothing about the store. This run was resumed from the store, so its local copy is deleted when the run ends. Until then the local transcript still holds those 14 batches. After that they have no other copy. Then add the missing alert on `mirror_error`. The team member's sentence is the first exam trap.

### Adapter rules

If you write the adapter, four rules are yours to meet.

| Rule | Detail |
|---|---|
| What `load` returns | Entries deep-equal to what was appended, in the same order. That means equal in content, not byte-equal. |
| Deleting | The SDK never deletes from the store. Retention is the adapter's job. |
| Subagent transcripts | Resume restores them only if the adapter implements `listSubkeys`. |
| Tenants | Give each tenant its own storage location, such as a key prefix. |

### What it does not mirror, and what throws at startup

A SessionStore mirrors transcripts only. Memory files and other working-directory files need their own storage, such as a mounted volume or an object-store sync.

The SDK throws at startup if a store is combined with TypeScript `persistSession: false`, or with file checkpointing. We meet the second one again in the next section.

### Managed Agents: an append-only log

Managed Agents keeps the session outside the container and the harness, as an append-only log of everything that happened. History stays until you delete the session.

## Checkpointing: one word, six meanings

The docs use the word "checkpoint" for several things. Four of them save a state that you can go back to. Two save nothing to go back to.

In the picture below, look at which of the six give you a state to return to, and what each of those four actually restores.

{% include ccdp12-checkpoints.html %}

### The four that save state

| Checkpoint | What it saves | How you go back |
|---|---|---|
| Agent SDK file checkpointing | Backups of files changed by `Write`, `Edit` and `NotebookEdit`. Each prompt that starts a turn is a checkpoint, and its user message UUID is the restore point. | `rewind_files()` deletes created files and restores changed ones. It does not rewind the conversation. |
| Claude Code checkpoints | Code and conversation. | `/rewind` restores code, the conversation, or both. Not a replacement for version control. |
| The Managed Agents sandbox checkpoint | Sandbox state, taken when a session goes idle. | The state is kept for only 30 days after the sandbox was created, and activity does not extend it. |
| Git commits | A log of what was done. | They are checkpoints that can be restored. |

After those 30 days, a resumed session has its history but a fresh sandbox. So have the agent write important files to its outputs.

### The two that do not

| Checkpoint | What it is | Where it is taught |
|---|---|---|
| Prompt-cache checkpoints | Not a state to go back to. | Developer (Foundations) lesson 5.4 |
| Human checkpoints | An agent pauses until a person answers. | CCDV-P lesson 1.1 |

### Limits of file checkpointing

**Bash changes are not undone.** There is one exception: files that the main conversation had already edited with `Write` or `Edit`.

**Some edits are not covered.** Most subagent edits are not covered, and the docs say to use git for these. Directory changes and remote files are not covered either.

**Checkpoints are tied to their session.** They cannot run with a SessionStore. The course's rule: an agent on many hosts rolls back files with git commits.

**No checkpoint undoes an outside action.** Examples are an email or a posted decision.

> **From the incident channel (illustrative).** An agent ran a clean-up turn. Evidence from the trace: two new files created with `Write`, one Bash script that rewrote 40 configuration files, and one notification email sent through a tool. The operator called `rewind_files()` with that turn's user message UUID. The two new files are gone. The 40 files are still rewritten. The customer has the email.
>
> What should the team do first?

**Tutor's answer.** Restore the 40 files from a git commit. `rewind_files()` did exactly what it does: it deleted the created files. It does not undo Bash changes, except in files the main conversation had already edited with `Write` or `Edit`, and these 40 were not. Git commits are checkpoints that can be restored. As for the email, no checkpoint undoes an outside action. Calling `rewind_files` to undo a Bash change or an outside action is the second exam trap.

## Resumability on the Agent SDK

There are three ways to carry on from an existing session.

| Option | What it does | What to watch |
|---|---|---|
| Continue | Takes the most recent session in the directory. | Where one directory serves many users, that can be another user's session. |
| Resume | Takes a session ID. | Required with several sessions, for example one per user. |
| Fork | Copies the history into a new session and leaves the original unchanged. | It copies the conversation only. |

In the picture below, compare which session each of the three lands on, and look at what fork does and does not copy.

{% include ccdp12-continue-resume-fork.html %}

### Fork copies the conversation, not the files

A fork leaves the original conversation unchanged. But a forked agent's file edits are real, and they are visible to any session in the same directory.

To branch and revert file changes, the docs point to file checkpointing.

### Where the ID appears

The ID is available early, on the init system message. In TypeScript it is a direct field. In Python it is inside `SystemMessage.data`.

The result message also carries `session_id`, on success and on error. But a crashed process gives no result message.

So the course's rule: record the ID when the run starts.

### An empty store with continue

When the store has nothing for a session, TypeScript `continue: true` starts a fresh session with no error. So do not wait for an error to tell you that the history was missing.

### Resuming on another host

There are three ways to resume on a different host:

- a store with a matching working directory
- moving the session file
- passing the results you need into a fresh session as application state

The docs call the third one often more robust.

> **From the incident channel (illustrative).** A support assistant runs one service for all customers, in one working directory. After each restart, the service calls continue. Evidence: at 10:02 the service restarted. At 10:03 a customer opened a chat and the assistant greeted her with a summary of a different customer's billing dispute. The session list shows that the other customer's session was the most recent one in the directory.
>
> What should the team do first?

**Tutor's answer.** Replace continue with resume and a session ID per user. Continue takes the most recent session in the directory. Where one directory serves many users, that can be another user's session, and here it was. Resume is required with several sessions. Follow the course's rule too, and record each ID when its run starts. Using continue after a restart where one directory serves many users is the fifth exam trap.

## Resumability on Managed Agents

| Situation | What it means | What resumes it |
|---|---|---|
| The session finished its work | It goes idle. | A `user.message`. |
| The session is paused at its budget | No event that you send resumes it. | The work resumes by itself when you raise the budget above the cost so far, or remove the budget. |
| `rescheduling` | A transient error. | Nothing from you. It is retried automatically. |
| You need to reconnect | You may have seen some events already. | Open a new stream, list the event history and skip events already seen. |

Look at the second row again. For a session paused at its budget, one more `user.message` is not the fix. The budget is.

### Waiting for a person

To wait for a person, use a webhook on `session.status_idled`. A held connection does not survive a restart of your process.

### The sandbox on resume

Remember the sandbox checkpoint from the last section, and its 30 days.

> **From the incident channel (illustrative).** A Managed Agents session builds a quarterly report in stages. Evidence from the timeline: session and sandbox created on 3 March. The team sent messages every few days, the last on 7 April. On 9 April they resumed the session. The event history is complete back to 3 March. The sandbox has none of the draft files. The agent had kept every draft in the sandbox only.
>
> What should the team do first?

**Tutor's answer.** Have the agent write important files to its outputs. Sandbox state is kept for only 30 days after the sandbox was created, and 9 April is past that. Activity does not extend it, so the message on 7 April made no difference. After that point a resumed session has its history but a fresh sandbox, which is what the team sees. Expecting the sandbox files to still be there is the fourth exam trap.

## Interruption and restart

The exam guide says the agent "must survive interruption, restart, and model version change". We take the first two here.

### Three things that interrupt an agent

Three things can interrupt an agent. The grouping is the course's.

| Interrupter | What happens | What you must do |
|---|---|---|
| An operator | The operator sends `user.interrupt`, then a `user.message`. The turn ends with `stop_reason.type` `end_turn`, the same as a normal finish. | The client must record that it sent the interrupt. |
| A context window reset | The memory protocol tells Claude to ASSUME INTERRUPTION. | You know the memory tool already. |
| A limit | A limit stops the run. | See Developer (Foundations) lesson 1.2. |

The first row carries the surprise. The stop reason does not tell an interrupted turn from a finished one.

> **From the incident channel (illustrative).** A dashboard marks each Managed Agents turn "completed" when its `stop_reason.type` is `end_turn`. Evidence for last week: 212 turns, all marked completed. The operator log shows six `user.interrupt` events in the same week. Six delivered reports stop halfway through their analysis.
>
> What should the team do first?

**Tutor's answer.** Make the client record every interrupt it sends, and make the dashboard read that record. An interrupted turn ends with `stop_reason.type` `end_turn`, the same as a normal finish. So the dashboard's rule cannot separate the six from the other 206. Telling an interrupted Managed Agents turn from a finished one by `stop_reason` is the seventh exam trap.

### Restart

Managed Agents keeps the log outside the harness. So a new harness reads the log and resumes from the last event.

The sandbox is a separate matter. A dead sandbox container reaches Claude as a tool-call error.

## Side effects and stop reasons on recovery

### Side effects: the idempotency key

A restarted worker can repeat an outside action whose result was not recorded.

The fix: give each tool that changes an outside system an idempotency key that is the same on every attempt.

Be careful about where this answer comes from. The Architect (Professional) exam guide, December 2026 edition, gives it in its second sample question, for client retries of a payments tool. That guide also says a prompt instruction relies on model behaviour rather than an enforceable guard. Treating recovery after a crash as such a retry is the course's reading.

The key is a deterministic control enforced outside the model.

In the picture below, follow the same action through a first attempt and a second attempt after the restart, and look at what the key does on the second.

{% include ccdp12-idempotency.html %}

> **From the incident channel (illustrative).** An agent posts decisions on loan applications through a tool. Evidence: the worker was restarted at 03:12 during a deploy. By morning, 17 applications each had two posted decisions, with timestamps a few minutes either side of 03:12. The tool's description says "never post a decision twice". The tool takes no key.
>
> What should the team do first?

**Tutor's answer.** Give the decision tool an idempotency key that is the same on every attempt. The restarted worker repeated outside actions whose results were not recorded, and nothing outside the model stopped it. The line in the tool's description relies on model behaviour. It is not an enforceable guard. Note also that which applications have a posted decision is business progress, and that lives in your own systems. A prompt rule against repeating an action where an idempotency key is needed is the ninth exam trap.

### Stop reasons on recovery

A response that stopped for any reason other than `tool_use` or `end_turn` stays out of the conversation.

Do not send the same request again. It reproduces the truncation or repeats the refusal.

The CCDV-P exam guide's first sample question gives the right move: branch on the stop condition.

| Stop | What the docs say to do |
|---|---|
| `max_tokens` | Raise `max_tokens`, or continue the response. |
| `refusal` | Read `stop_details`, and retry on a fallback model. |

One more detail from the guide's sample: it routes declined requests to a safety-handling path.

### One worker per run

This is the course's rule. Here is why. Two workers on one run append different uuids. So the log holds two versions of the conversation.

There are two ways to prevent it:

- a lease on the run
- an append that fails when the log changed after the worker read it

## Memory architecture patterns

This section covers three things: the multisession pattern, memory stores, and what is worth remembering.

### The multisession pattern

The first session sets up four things:

- a progress log
- a feature list in JSON
- an `init.sh` script
- a first git commit

Why JSON for the feature list? The model is less likely to inappropriately change or overwrite JSON than Markdown.

Each later session does four steps, in this order:

1. It reads the git log and the progress log.
2. It runs a basic end-to-end test.
3. It works on one feature, and marks it complete only after end-to-end verification.
4. It updates the progress log.

In the picture below, look at what the first session leaves behind, and how each later session reads it before it touches any feature.

{% include ccdp12-multisession.html %}

### Memory stores

Memory stores are a Managed Agents feature, in beta.

| Aspect | What to know |
|---|---|
| Attaching | Only at session creation, up to 8. |
| Access | Read-write by default. Use `read_only` for reference material. |
| Versions | Every change creates an immutable version. Versions show who changed what and when, and let you get back earlier content. |
| Retention | Versions are kept for 30 days after they are written, but the recent versions of a live memory are always kept. |
| Rolling back | Write an old version's content back. |
| Concurrent edits | A `content_sha256` precondition makes them safe. |
| Layout | Many small files. One store per user, team or project. |

Why `read_only` for reference material? Because an injected write can be trusted by later sessions.

One boundary to keep clear: memory stores belong to Managed Agents. An agent that calls the Messages API directly keeps its own log and storage.

### What to remember

This part comes from Anthropic's memory article.

**Store what Claude works out, not what it can read.** In Anthropic's Pokémon test, facts that Claude could read off the screen every turn were not worth storing. Plans, strategy and tested rules are different. They exist only if Claude works them out, and they are lost unless Claude writes them down. Turning this into a general rule about the environment is the course's reading.

**A wrong note is trusted later.** A wrong note can be read, and trusted, by Claude in a later session. So keep transcripts to check notes against.

**Stronger models do better with purpose than with fixed rules.** For stronger models such as Opus 4.7 and Opus 5, telling Claude what memory is for and letting it judge what to save worked better than fixed rules. A rule to record only failures cost both much of the gain from memory. Steering helped older models the most.

**Keep the always-loaded set small.** Keep the set of notes loaded into every session small. Each note uses tokens every session, and a wrong one can reach every session.

## Model version change

This is the third thing the agent must survive.

In the picture below, look at what must stay the same across the change, and what is allowed to differ for new runs.

{% include ccdp12-model-change.html %}

### What a model ID guarantees

| Fact | Detail |
|---|---|
| What an ID names | One fixed version. Updates ship under a new ID. |
| What the guarantee covers | Model IDs, not the aliases of earlier models. A 4.5 alias such as `claude-haiku-4-5` points to the most recent dated snapshot of its minor version. |
| What can still differ | Serving infrastructure updates can cause minor differences in behaviour on an unchanged ID. |
| Retirement | Each ID retires on its own date, after which requests fail. Publicly released models get at least 60 days' notice. |

A router or a fallback can also switch models for you.

### Managed Agents: pinning and changing

In Managed Agents, pass an object to pin a session to an agent version.

After a session is created, only `tools` and `mcp_servers` can change. The model cannot.

To run one session on another model, pass an agent configuration override when you create it. For every new session, save a new agent version.

### What the switch does to cache and thinking

**Cache.** Claude Code's docs say each model has its own prompt cache. So the first request after a switch recomputes the whole request.

**Thinking blocks the new model cannot use.** Such a block is dropped for that request. It is not billed, and there is no error. Reasoning is lost permanently only if your code removes it.

So keep the whole transcript. Do not keep a separate history per model.

**Preserved thinking and the prefix check.** On models with preserved thinking, a thinking block is tied to the system prompt, the tools and every earlier message. If any of them changes, the block fails the prefix check and the request can get a 400 error.

So a resumed run must send the same system prompt and tools as its stored turns. CCDV-P lesson 1.4 covers changing instructions mid-conversation.

**The thinking setting.** Models with preserved thinking reject thinking type `enabled` with a 400 error. Send `adaptive`.

### The harness encodes assumptions about the model

Every harness component encodes an assumption about what the model cannot do. Sonnet 4.5 finished tasks too early as it sensed its context limit, so Anthropic added context resets. On Opus 4.5 the behaviour was gone, and the resets no longer did anything useful.

The course's rule has two halves:

- Keep durable state in forms any model can read.
- Keep model-specific behaviour in versioned harness configuration that applies to new runs.

A resumed run keeps the system prompt and tools it started with.

> **From the incident channel (illustrative).** A team moved its long-running agent to a newer model that has preserved thinking. In the same deploy they edited the system prompt and added one tool. Evidence from the next hour: 31 runs started fresh and all succeeded. 9 runs were resumed from stored turns, and all 9 got a 400 error on their first request. The proposed fix in the channel: "Strip the thinking blocks from the stored transcripts and try again."
>
> What should the team do first?

**Tutor's answer.** Send the nine resumed runs the same system prompt and tools as their stored turns. On a model with preserved thinking, a thinking block is tied to the system prompt, the tools and every earlier message. The deploy changed two of those under conversations that were already running. By the course's rule, the new prompt and the new tool belong in versioned harness configuration that applies to new runs. Check the thinking setting too: these models reject type `enabled` with a 400 error, so send `adaptive`. And do not strip the transcripts. A block the new model cannot use is dropped for that request with no error, and reasoning is lost permanently only if your code removes it. This incident holds the eighth and the eleventh exam traps.

## Exam traps

These eleven are the most likely to appear as wrong options. For each, know why it is wrong and what the right move is.

| Trap | Why it is wrong | The right move |
|---|---|---|
| Reading a session that kept running as proof that its SessionStore holds every entry, while `mirror_error` messages appear | After `mirror_error` the SDK drops the batch and carries on. | Alert on `mirror_error` if store durability matters. |
| Calling `rewind_files` to undo a Bash change or an outside action | Bash changes are not undone, except in files the main conversation had already edited with `Write` or `Edit`. No checkpoint undoes an outside action. | Roll back files with git commits. |
| Combining file checkpointing with a SessionStore | The SDK throws at startup. | The course's rule: an agent on many hosts rolls back files with git commits. |
| Expecting a Managed Agents session resumed after 30 days to still have its sandbox files | Sandbox state is kept for only 30 days after the sandbox was created, and activity does not extend it. | Have the agent write important files to its outputs. |
| Using continue after a restart where one directory serves many users | Continue takes the most recent session in the directory, which can be another user's. | Resume with a session ID, recorded when the run starts. |
| Forking a session to keep the original's files safe | Fork copies the conversation only. A forked agent's file edits are real and visible to any session in the same directory. | To branch and revert file changes, the docs point to file checkpointing. |
| Telling an interrupted Managed Agents turn from a finished one by `stop_reason` | Both end with `stop_reason.type` `end_turn`. | The client records that it sent the interrupt. |
| Stripping thinking blocks from the stored transcript before a model change | A block the new model cannot use is dropped for that request, with no error. Reasoning is lost permanently only if your code removes it. | Keep the whole transcript, in one history. |
| A prompt rule against repeating an action where an idempotency key is needed | A prompt instruction relies on model behaviour rather than an enforceable guard. | An idempotency key that is the same on every attempt. |
| Sending the same request again after a `max_tokens` stop or a refusal | It reproduces the truncation or repeats the refusal. | Branch on the stop condition. |
| Changing the system prompt or tools of a running conversation on a model with preserved thinking | The thinking blocks fail the prefix check, and the request can get a 400 error. | A resumed run sends the same system prompt and tools as its stored turns. |

### The two anti-patterns

**The only copy of a session, its files and its memory on the container's disk.** It is wrong because local disk does not survive a restart, a scale-down or a move.

**A SessionStore as the backup of everything.** It is wrong because it mirrors transcripts only.

## Test yourself

Now close the tables and try the drill below. For each question, decide which kind of state is at risk before you look at the options.

{% include ccdp-quiz-1-2.html %}

## Revision checklist

Tick each line only when you can say it aloud without looking.

- The exam guide's line, and the course's two definitions.
- The four kinds of state, and what keeps each.
- The SessionStore write path, what `mirror_error` means, and what the store does not mirror.
- The six meanings of checkpoint, and the four limits of file checkpointing.
- Continue, resume and fork, and when to record the ID.
- What resumes an idle session and a budget pause, and how to reconnect.
- The three interrupters, and what a new harness reads after a restart.
- Where the idempotency-key answer comes from, and what to do after each stop reason.
- The multisession pattern, the memory store rules, and what is worth remembering.
- What a model ID guarantees, and what a resumed run must keep.
- Why each of the eleven traps is wrong.

When every line is ticked, you are ready for the next sub-skill.
