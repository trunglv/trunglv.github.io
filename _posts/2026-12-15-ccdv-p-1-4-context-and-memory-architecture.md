---
title: "CCDV-P 1.4: Context and memory architecture"
date: 2026-12-15 10:30:00 +0700
categories: [ai]
lang: en
series: ccdv-p
course_section: "1. Advanced Agent Architecture and Orchestration"
permalink: /courses/ccdv-p/1-4-context-and-memory-architecture/
series_order: 4
description: "A tutor's walk through sub-skill 1.4 of the Claude Certified Developer (Professional) exam: context limits against cost ceilings, matching the technique to where the tokens are, tool search, cache-safe changes, the prefix check, context editing, compaction and memory."
---

Sit down, and let us do sub-skill 1.4. This is the fourth article in [my series for the Claude Certified Developer (Professional) exam]({{ '/courses/ccdv-p/' | relative_url }}), code CCDV-P. The sub-skill is Context and Memory Architecture, in the domain Advanced Agent Architecture and Orchestration.

You already know the Developer (Foundations) basics: tool result clearing and its parameters, both forms of compaction and the preservation contract, the memory tool, subagent isolation, mid-conversation system messages and where they go, cache economics, `defer_loading` and programmatic tool calling. I will not teach those again. Here we work on choosing and combining them, and on what each one does to the cache and to earlier thinking.

Three honest notes before we start. These are study notes built from course material, not an official guide. Limits, versions and strings change, so learn what a mechanism does, not its number. And the model lists, beta headers and type strings in this article are as of 2 December 2026. Do not memorise a string.

Throughout, you will meet boxes titled "From the incident channel". Each one is an illustrative case that I made up: a long-running agent already in production, with evidence such as input tokens by part of the request, cache read counts, a 400 error or a short trace. Each asks the same question: what should the team change? Answer in your head before you read mine.

{% include youtube.html id="-C2gdg0QauA" title="CCDV-P 1.4 - Context and Memory Architecture: the Lesson, 8 Cases and the Exam Traps" %}

{% include toc.html %}

## At a glance

| Question | Short answer |
|---|---|
| Does prompt caching fix a full window? | No. It lowers the price of the tokens and leaves every token in the window. It can fix a cost ceiling only. |
| Does a larger window fix a cost ceiling? | No. It moves the limit, and it does not cut the tokens that you pay for. |
| How do I choose a technique? | Split the input of a real request into parts. The cookbook advises starting with the technique that matches the observed bottleneck. |
| What keeps tool definitions out of the window? | Tool search, and code execution with MCP. Programmatic tool calling keeps intermediate results out, not definitions. |
| Are deferred definitions still sent? | Yes. `defer_loading` decides what enters the window. It does not change what you send. |
| What does a change to tools or system cost? | A tools change invalidates the entire cache. A system change misses the cache for the system prompt and every cached message after it. |
| How do I change an instruction mid-conversation? | Append a system message at the end. Never edit what you already sent. |
| Is my own trimming the same as context editing? | No. Context editing runs on the server and never invalidates thinking blocks. Your own trimming makes the thinking after it invalid. |
| Does a mid-conversation instruction survive compaction? | No. It is summarised and stops applying. State it again right after the next new user turn. |

## What the exam guide asks for

The exam guide's line for this skill reads:

> "Evaluating context-policy options for long-running agents approaching context limits or cost ceilings, including context compaction and editing, persistent memory, cache-safe instruction changes mid-conversation, and tool-use techniques that keep large tool catalogs out of the context window."

Six terms carry the weight.

| Term | Meaning |
|---|---|
| Context limit | The context window is the most tokens that the model can read on one request. |
| Cost ceiling | The most that a team will spend on one task, session or customer. |
| Context policy | The rules that the harness applies as the conversation grows. The harness is the code that sends the requests and runs the tools. |
| Prefix | The start of a request, in the order tools, system, messages. A cache hit needs it to match a recent request byte for byte, up to the cache breakpoint. |
| Preserved thinking | On some models, earlier thinking blocks stay in the conversation, each tied to system, tools and every message before it. If one of them changes, the block fails the prefix check. |
| Cache-safe | A change that leaves every byte already sent as it was. |

The exam guide does not define "cache-safe". The Claude Code docs call a permission mode change cache-safe, because it leaves the system prompt and tool definitions as they were.

As of 2 December 2026, the models with preserved thinking are Claude Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.5, Sonnet 5.5 and Haiku 5.5.

## Limit or ceiling: two different problems

Start every scenario with one question. Is the agent approaching a context limit or a cost ceiling?

They are different problems, and a fix for one can do nothing for the other.

| Proposed fix | Context limit | Cost ceiling |
|---|---|---|
| Prompt caching | Does nothing. Every token stays in the window. | Can fix it. You pay less for the same tokens. |
| A model with a larger window | Moves the limit, and the conversation fills it just as fast. | Does nothing. It does not cut the tokens that you pay for. |

The docs put the caching half plainly: prompt caching does not reduce the tokens in context, but it reduces what you pay for them.

Two more terms belong here.

- **Context rot** is the drop in accuracy and recall as the token count grows.
- **Prefill latency** is the time that the model takes to read the input before it starts to write.

Both scale with how much is in the window.

One more reading rule, from the lesson. A cost problem with caching on points at cache misses. In the lesson's example, cache writes were 37,500 of the 41,100 base-input units that one request cost, because the first harness changed content that it had already sent.

In the picture below, look at the two columns, and at which fix lands in which column.

{% include ccdp14-limit-vs-ceiling.html %}

> **From the incident channel (illustrative).** A migration agent runs for hours on one conversation. Evidence: the last request held 94 percent of the model's window, and the count rises by about 2 percent on each turn. An engineer proposes: "Turn on prompt caching. Most of that input is the same on every turn."
>
> What should the team change?

**Tutor's answer.** Not caching. This is a context limit, and caching does nothing for a limit: it lowers the price of the tokens and leaves every token in the window. Which technique the team needs depends on where the tokens are, and that is the next section.

## Match the technique to where the tokens are

Do not choose a technique by name. Take a real request, split its input into parts, and see which part is large.

| Where the tokens are | Technique |
|---|---|
| Tool definitions, most of them unused | Tool search |
| Results of chains of small calls | Programmatic tool calling. The intermediate results never enter the conversation. |
| Old tool results | Context editing |
| The whole conversation | Compaction |
| Facts that must outlive a summary or a session | Memory |
| A stable prefix sent again on every request | Prompt caching |

The docs' table in Manage tool context does the same thing: it matches each approach to the part of the context that it reduces. The cookbook advises starting with the technique that matches the observed bottleneck.

In the picture below, look at one request cut into its parts, and at the technique that sits against each part.

{% include ccdp14-where-the-tokens-are.html %}

### When to leave a technique out

Leave a technique out when it buys nothing.

| Technique | Skip it when |
|---|---|
| Memory | Each session should start fresh. |
| Compaction | Sessions stay under the limit. A summary loses details. |
| Clearing | The agent must see past results in full, for example to compare them. |

### The docs' starting point for a high-volume agent

The docs give a starting point for a high-volume agent.

1. Cache the tool definitions from the start. A 5-minute cache write costs 25 percent more than base input and pays back on the second request that hits the cache.
2. Add tool search at 10 or more tools, or when the tokens that every request starts with become noticeable.
3. Add context editing when early results become irrelevant.
4. Consider programmatic tool calling for repetitive chains of small calls.

## Tool search, and keeping a large catalogue out of the window

The docs describe four approaches to tool context. Only one of them, tool search, keeps the definitions out of the window.

### How it works

- You send every definition on every request, and you mark the tools that can wait with `defer_loading: true`.
- `defer_loading` decides what enters the window. It does not change what you send.
- At least one tool stays non-deferred, normally the search tool.
- Matches come back as `tool_reference` blocks, up to 5 by default.

The next request still reads the prefix from the cache: deferred tools are outside the system-prompt prefix, and found tools are added inside the conversation. A deferred tool cannot carry `cache_control`.

In the picture below, look at what you send, what enters the window, and where a found tool lands.

{% include ccdp14-tool-search.html %}

### When to use it, and when plain tool calling fits

| Use tool search in any of these cases | Plain tool calling fits better when |
|---|---|
| 10 or more tools | Fewer than 10 tools |
| Definitions over 10k tokens | Every tool is used in every request |
| Falling selection accuracy. It degrades past 30 to 50 tools. | The definitions are under 100 tokens in total |
| Several MCP servers (200 or more tools) | |
| A tool library that grows over time | |

Tool search is not free. Each search costs one extra turn.

### Ways to run it

| Way | Note |
|---|---|
| Regex patterns or BM25 natural-language queries | BM25 is a ranking method that matches the words of a query. |
| Your own search | It returns `tool_reference` blocks. |
| MCP | `defer_loading` on an `mcp_toolset`'s `default_config`, or for each tool in `configs`. |
| Agent SDK and Claude Code | On by default. A found tool drops out when the SDK compacts the messages where it was found. |

Three habits go with it:

- Keep the 3 to 5 most-used tools non-deferred.
- Name the tool categories in the system prompt.
- Monitor which tools Claude discovers.

### Code execution with MCP

There is a second technique that keeps definitions out of the window: code execution with MCP. It presents MCP servers as code APIs. The agent lists a directory of tool files and reads only the ones it needs, or it calls a `search_tools` tool on the server.

It uses no `defer_loading` and no `tool_reference` blocks. Do not reject it for that.

### Programmatic tool calling, and when it does not save

Programmatic tool calling keeps the intermediate results out of the conversation. Every definition still loads on every turn, so it does not fix a definitions problem.

It also does not always save.

| Measurement | Result |
|---|---|
| A 75-tool benchmark | Billed input tokens fell by about 38 percent. |
| τ²-bench (airline, retail and telecom tasks), where each turn makes one or two sequential calls | It cost about 8 percent more. |

If you are unsure, measure with and without `allowed_callers` on a representative sample.

> **From the incident channel (illustrative).** A support agent connects to six MCP servers with 240 tools in total. Evidence from one typical request: tool definitions are 71 percent of the input tokens, the conversation is 18 percent, and a typical task calls four of the tools. Each turn makes one or two calls. The proposed fix is programmatic tool calling.
>
> What should the team change?

**Tutor's answer.** Add tool search. The tokens are in the definitions, most of them unused, and that row of the table points at tool search. Programmatic tool calling keeps intermediate results out, and every definition would still load on every turn. On τ²-bench, where each turn makes one or two sequential calls, it cost more.

## What a change costs

The prefix has an order: tools, system, messages. A change at one level invalidates that level and every level after it.

| What you change | What it invalidates |
|---|---|
| tools | Any change to a definition invalidates the entire cache. |
| system | Any change, even appending a sentence, misses the cache for the system prompt and every cached message after it. |
| `tool_choice` | Only the messages. |

Read "even appending a sentence" twice. Appending to the top-level system prompt feels like adding. To the cache it is a change.

In the picture below, look at the three levels in order, and at how far the damage runs from each one.

{% include ccdp14-prefix-levels.html %}

> **From the incident channel (illustrative).** A harness "saves tokens" by removing from the tools array, on each turn, every tool that the agent has not used in the last ten turns. Evidence: the cache read count is zero on most requests, the cache creation count is high on almost every request, and the cost per task rose after the change shipped. The model has preserved thinking.
>
> What should the team change?

**Tutor's answer.** Stop changing the tools array. Any change to tools invalidates the whole cache, and on a model with preserved thinking it also invalidates the thinking already in the conversation. Recall the lesson's example, where cache writes were 37,500 of the 41,100 base-input units that one request cost because the harness changed content that it had already sent. Declare every tool up front and send the same copy every time. To keep unused definitions out of the window, use tool search. To withdraw a tool mid-conversation, use a `tool_removal` block, which we meet next.

## Cache-safe changes and the append-only rule

So how do you change anything in a long conversation? You append.

### Cache-safe changes

| You want to | The cache-safe way |
|---|---|
| Add an instruction | Append a mid-conversation system message at the end, after the newest user message, even one with only tool results. |
| Change an instruction you sent | Do not edit or remove the sent system message. Append a new one. |
| Offer a tool only later | Declare every tool up front. Declare the late one with `defer_loading: true`, and offer it with a `tool_addition` block. |
| Offer or withdraw tools | Use `tool_addition` and `tool_removal` blocks (beta). |

Why does the appended system message work? The prefix stays the same, and the text still applies as a system instruction. Once sent, the message is itself cacheable.

Two cases return a 400 error:

- A system message with text or tool blocks gets a 400 error right after Claude's turn or right before a user message.
- A `tool_addition` or `tool_removal` block that names an undeclared tool gets a 400 error.

### The prefix check, and who gets a 400

On models with preserved thinking, there is a second reason to leave old bytes alone. The prefix check is similar to prompt caching, except that a change makes the thinking after it invalid.

What happens when a block fails the check depends on the account and the model. On the Claude API, with `prefix_mismatch_behavior` not set, and as of 2 December 2026:

| Account | Result |
|---|---|
| Created on or after 31 August 2026 | A 400 error on every model with preserved thinking. A Message Batches item does not get the error. |
| Older | A 400 error on Fable 5.2, Mythos 5.2 and Mythos 5.1. No error on Fable 5.1, Opus 5.5, Sonnet 5.5 and Haiku 5.5. |

The "no error" cell is the dangerous one. There Claude reads the failing blocks like any other input, they are billed, and Claude works from reasoning about content that has since changed. So do not treat a failed prefix check as always a 400 error.

### The append-only rule

One rule serves both the cache and the thinking: append only.

- Send each response back exactly as you received it, thinking blocks with empty text included.
- Build system and tools once for each conversation, and send that copy every time.
- Put a new instruction in a `role: "system"` message at the end, only when something changed, and leave it there.
- Put a changing value, such as the date, in its own text block of the user message.

How strict is it? One reworded sentence in a tool description is enough to invalidate the thinking.

In the picture below, look at which parts of the request are built once and frozen, and at the one place where new things go.

{% include ccdp14-append-only.html %}

> **From the incident channel (illustrative).** An overnight reconciliation agent starts at 21:00. Its system prompt begins "Today's date is" followed by the current date, rebuilt on every request. Evidence: the first request after 00:00 returns a 400 error. The account was created in October 2026, and the model has preserved thinking. On the team's previous model, the same request only showed a cache read count of zero.
>
> What should the team change?

**Tutor's answer.** Move the date out of the system prompt and into its own text block of the user message. The prefix changes when the date does, so the cache misses, and on models with preserved thinking the earlier thinking fails the prefix check. This account was created after 31 August 2026, so it gets a 400 on every model with preserved thinking. Then build system and tools once for each conversation and send that copy every time.

### Releases

When your team ships a new system prompt or new tools while conversations are running:

- Keep each running conversation on its last successful system and tools.
- Use the new ones in new conversations.
- Apply a safety change to running conversations too, with a `tool_removal` block or a system message.

Safety and privacy come before keeping thinking valid.

### A system message does not guarantee compliance

A system message does not guarantee compliance. So apply limits such as read-only mode in the code that runs the tools.

## Context editing compared with your own trimming

Both remove old content. They are not the same, and the difference is where they run.

| | Context editing | Your own trimming |
|---|---|---|
| Where it runs | On the server. The client keeps the full history. | In your code, on content already sent. |
| Effect on preserved thinking | Server-side context management never invalidates thinking blocks. | If your code clears, shortens or re-encodes something already sent, the thinking after it becomes invalid. |

In the picture below, compare the two lanes, and follow what happens to the thinking blocks in each.

{% include ccdp14-editing-vs-trimming.html %}

### If your code must cut turns

Sometimes your own code has to cut turns. Then you have two choices for the kept turns:

- remove the thinking from the kept turns, or
- set `prefix_mismatch_behavior` to `"drop_block"`.

Each cut makes that thinking invalid again. So cut rarely, in large steps.

> **From the incident channel (illustrative).** A harness shortens every tool result older than 20 turns to its first 300 characters before each request. The model is Opus 5.5, on an account from 2025. Evidence: no errors at all. Input tokens include the full thinking blocks on every request. In several traces the agent acts on a value that is no longer in the shortened result. The team says: "This is just context editing, done by us."
>
> What should the team change?

**Tutor's answer.** Move the clearing to server-side context editing. The two are not the same. The team's code shortens content that it already sent, so the thinking after it becomes invalid. On an older account with Opus 5.5 there is no 400 error. Claude reads the failing blocks like any other input, they are billed, and Claude works from reasoning about content that has since changed. Context editing runs on the server, the client keeps the full history, and it never invalidates thinking blocks.

### clear_at_least and the lesson's payback arithmetic

| Strategy | Effect on the cache |
|---|---|
| Tool result clearing | Invalidates the cached prefix each time it clears. |
| Thinking block clearing | Keeps the cache while thinking is kept. |

So each tool result clearing pays a cache write on everything after the clearing point. Set `clear_at_least` to make each cache write worthwhile.

The lesson works one example. With 20,000 tokens cleared, 60,000 written again and reads at 0.1 times base input, one clearing pays back after 33.5 requests. That figure is the lesson's own arithmetic.

Compare the payback with the number of requests between two clearings. If the next clearing comes sooner, each clearing pays a new write before the last one has paid back. That is why a small `clear_at_least` is wasteful.

### Results that cannot be fetched again

Clearing loses nothing that the agent cannot fetch again with the same tool. It pays for another call, and that call costs more on a slow or rate-limited API.

But some results cannot be fetched again, such as uploads. For those, the cookbook suggests compaction, and it warns you to check that the summary keeps their details. The cookbook calls its table of what to try first hypotheses to test.

Compaction has its own loss here. Images, documents, `container_upload` blocks and fetched URLs inside the summarised messages are gone after compaction. So send again what a later turn needs.

> **From the incident channel (illustrative).** A claims agent works from three scanned forms that the customer uploaded at the start of the session. Tool result clearing is on. Evidence: at turn 60 the agent asks the customer to upload the forms again. The trace shows that the results holding the extracted form fields were cleared at turn 45, and no tool can fetch them.
>
> What should the team change?

**Tutor's answer.** Do not rely on clearing for these results. Clearing loses nothing that the agent cannot fetch again with the same tool, and here no tool can fetch them. For results that cannot be fetched again, the cookbook suggests compaction, with a check that the summary keeps their details. Documents inside the summarised messages are gone after compaction, so send again what a later turn needs.

### The warning near the threshold

Near the clearing threshold, Claude gets a warning to preserve important information in memory. The cookbook excludes the memory tool from clearing.

## Compaction beyond the basics

You know both forms of compaction. These are the choices on top.

### On-demand compaction

Use on-demand compaction wherever it is available. It is the right form when the application:

- must control the timing,
- cannot pause for the summary, or
- must keep recent turns and their thinking.

### Keeping recent turns, and compacting in the background

| Choice | The rule |
|---|---|
| Keep recent turns | You choose the cut, where no tool call is open. Kept turns go back at full length. |
| Compact in the background | One compaction request at a time, and you swap out exactly the messages you sent. |

### Billing and timing

The summarisation call is billed and rate-limited like any other request. Sum `usage.iterations`.

The Claude Code docs say that compaction invalidates the conversation layer of the cache. So compact at a natural break.

### Estimating the next request

Your compaction trigger needs an estimate of the next request:

1. Add `input_tokens` and `output_tokens`.
2. With caching on, `input_tokens` counts only the tokens after the last breakpoint. So add the cache read and cache creation counts too.
3. Compare the total with your limit.

That is four usage counts, not one.

In the picture below, look at the four counts stacked into one estimate, and at the cut between the summarised range and the kept turns.

{% include ccdp14-compaction.html %}

> **From the incident channel (illustrative).** An agent with caching on compacts when `input_tokens` passes a threshold. Evidence, using the lesson's figures: the last response reported `input_tokens` of 3,000, so the trigger stayed quiet. The next request held about 156,500 tokens. Compaction has never run in production, and long sessions fail at the window.
>
> What should the team change?

**Tutor's answer.** Fix the trigger to add all four usage counts. With caching on, `input_tokens` counts only the tokens after the last breakpoint. So on a cached conversation it may show 3,000 when the next request holds about 156,500 tokens, which is the lesson's example. Add `input_tokens` and `output_tokens`, then the cache read and cache creation counts, and compare that total with the limit.

### What compaction changes

| What | What happens | What to do |
|---|---|---|
| System messages inside the summarised range | They are summarised, so their instructions stop applying. | State a needed instruction again right after the next new user turn. |
| Tool changes | They carry over only when the compaction request sends `inline-tools-2026-09-15` and the block has a `tool_changes` field. | Send the same header on every request that includes the block. |
| A change to system or tools | It would invalidate kept thinking. | Compact the whole conversation first, then change them. |
| A restated instruction | Before or between the kept turns, it invalidates every kept thinking block after it. | Put it after your new user turn. |

The header string is as of 2 December 2026. Learn what it is for, not how it is spelt.

Look at the first and last rows together. The instruction must come back, and in one place: after the new user turn.

> **From the incident channel (illustrative).** At turn 30, an operator's harness appended a system message: "Do not modify files under the billing directory." Evidence: the agent complied for 90 turns. Compaction ran at turn 120 and kept the last ten turns. At turn 131 the agent edited a billing file. The proposed fix is to insert the instruction again before the kept turns.
>
> What should the team change?

**Tutor's answer.** Restate the instruction, in the right place. The system message was inside the summarised range, so it was summarised and its instruction stopped applying. State it again right after the next new user turn. Do not put it before or between the kept turns, because there it invalidates every kept thinking block after it. And a system message does not guarantee compliance, so apply the limit in the code that runs the tools as well.

## Persistent memory

Memory is the technique for facts that must outlive a summary or a session.

### Just-in-time retrieval

Memory supports just-in-time retrieval: the agent records what it learns in files and reads them back when needed.

Write what must survive before clearing or compaction removes it.

### Judgment

The cookbook names the weak point: memory is only as good as the agent's judgment about what to save.

### Where each kind of text goes

| Kind of text | Where it goes |
|---|---|
| Text that a user would not expect Claude to trust, such as stored memory or a file that other people can edit | Only in a `tool_result` block |
| A file that the user expects Claude to follow | It can go in a user message. |
| An instruction file that only you control | It can go in a system message: load it once and append each update. |

## Exam traps

These fourteen are the most likely to appear as wrong options. For each, know why it is wrong and what the right move is.

| Trap | Why it is wrong | The right move |
|---|---|---|
| Prompt caching offered as the fix for an agent that is about to exceed its context window | Caching lowers the price of the tokens and leaves every token in the window. | Remove tokens with the technique that matches where they are. |
| Code execution with MCP rejected as a way to keep a tool catalogue out of the window | It is a second technique that keeps definitions out. The agent reads only the tool files it needs, or calls `search_tools`. | Count it as a second technique next to tool search. |
| Programmatic tool calling offered when the tool definitions take most of each request | It keeps intermediate results out. Every definition still loads on every turn. | Tool search. |
| A model with a larger window offered as the fix for a cost ceiling | A larger window moves the limit. It does not cut the tokens that you pay for. | Reduce what you pay. Caching can fix a cost ceiling. |
| One sentence appended to the top-level system prompt described as a harmless change | Any system change misses the cache for the system prompt and every cached message after it. | Append a system message at the end of the conversation. |
| Unused tools removed from the tools array on each turn to save tokens | Any change to tools invalidates the whole cache and, on models with preserved thinking, the thinking already there. | Declare every tool up front. Defer what can wait. |
| Assuming that deferred definitions are no longer sent | `defer_loading` decides what enters the window. You still send every definition on every request. | Remember that it changes what enters the window, not what you send. |
| Assuming that a mid-conversation instruction survives a later compaction | System messages inside the summarised range are summarised, so their instructions stop applying. | State it again right after the next new user turn. |
| Trimming tool results in your own code described as the same as context editing | Context editing runs on the server and never invalidates thinking blocks. Your own trimming makes the thinking after it invalid. | Use context editing. |
| Cutting turns in your own code without removing the kept turns' thinking or setting `drop_block` | Each cut makes that thinking invalid. | Remove the thinking from the kept turns, or set `prefix_mismatch_behavior` to `"drop_block"`. Cut rarely, in large steps. |
| A compaction trigger computed from `input_tokens` alone with caching on | With caching on, `input_tokens` counts only the tokens after the last breakpoint. | Add `input_tokens`, `output_tokens` and the cache read and creation counts. |
| Treating a failed prefix check as always a 400 error | On older accounts, some models give no error. The blocks are read as input and billed, and Claude works from reasoning about changed content. | Follow the append-only rule. Do not wait for an error. |
| Context editing chosen for results that cannot be fetched again | Clearing loses nothing only when the agent can fetch the result again with the same tool. | Compaction, with a check that the summary keeps the details. Send again what a later turn needs. |
| A system prompt instruction as the only control for a limit that must hold | A system message does not guarantee compliance. | Apply the limit in the code that runs the tools. |

## Test yourself

Now close the tables and try the drill below. For each question, decide first whether it is a limit or a ceiling, and where the tokens are, before you look at the options.

{% include ccdp-quiz-1-4.html %}

## Revision checklist

Tick each line only when you can explain it in your own words.

- What caching and a larger window each do for a context limit and for a cost ceiling.
- The six parts of a request and the technique for each, and when to leave a technique out.
- The docs' starting point for a high-volume agent.
- What `defer_loading` changes and what it does not, and when plain tool calling fits better.
- The two techniques that keep definitions out of the window, and why programmatic tool calling is not one of them.
- What a change to tools, system and `tool_choice` each invalidates.
- The cache-safe changes, the append-only rule, the release rule and the safety exception.
- Who gets a 400 from the prefix check, who gets none, and what happens then.
- Why your own trimming is not context editing, and the two choices when your code must cut turns.
- Why a small `clear_at_least` is wasteful, and what to do with results that cannot be fetched again.
- The four usage counts in the estimate of the next request.
- What compaction does to system messages and tool changes, and where a restated instruction goes.
- When to write to memory, and where each kind of stored text goes.
- Why each of the fourteen traps is wrong.

When every line is ticked, you are ready for the next sub-skill.
