# Agents and long-running tasks: context engineering

> The English blocks in this file are **verbatim official wording** from Anthropic (sources in `SOURCES.md`). The API details here matter only when you build requests yourself: if you use Claude Code, claude.ai, Claude Managed Agents or the Claude Agent SDK, they manage the conversation history.

## Contents

- Context is a finite resource
- Multi-window workflows
- State management
- Compaction awareness
- Complex research
- Let the model orchestrate itself
- Design context to maximize cache hits
- When to promote a bash action to a dedicated tool
- Tool design

## Context is a finite resource

Performance degrades as the context fills — context rot. The target is not telling it everything you know but **the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome**.

## Multi-window workflows

1. **Use a different prompt for the very first window.** Use it to set up the framework — write tests, create setup scripts — and use later windows to iterate on a todo list
2. **Have the model write tests in a structured format** (for example `tests.json`), and remind it: `It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality.`
3. **Set up quality-of-life scripts** (`init.sh`) that start servers, run the test suite, and run linters — this prevents repeated work at the start of each fresh window
4. **When a context window is cleared, consider starting fresh instead of compacting.** Current models are extremely effective at discovering state from the local filesystem, and **in some cases** you might want to take advantage of that over compaction (the official wording is "consider" and "in some cases," not always). When you do, be prescriptive about the opening:
   - `Call pwd; you can only read and write files in this directory.`
   - `Review progress.txt, tests.json, and the git logs.`
   - `Manually run through a fundamental integration test before moving on to implementing new features.`
5. **Provide verification tools** (browser automation, computer use). The longer and more autonomous the task, the more the model needs to verify correctness without continuous human feedback
6. **Encourage complete use of the context:**
```
This is a very long task, so it may be beneficial to plan out your work clearly. It's encouraged to spend your entire output context working on the task - just make sure you don't run out of context with significant uncommitted work. Continue working systematically until you have completed this task.
```

## State management

- Structured data (test results, task status) → JSON
- Progress notes → freeform text
- Versions and checkpoints → git. Current models are especially effective at using git to track state across sessions
- Ask explicitly for incremental progress
- Give an unattended run a tool for reporting problems. Anthropic's article "Unhobbling agent harnesses" (2026-12-08): `In unattended runs, give Claude a tool to report problems with its task or environment, such as a missing file, a credential that doesn't work, or a tool that fails without an error`
- When you write memory instructions, say what memory is for, not how to use it. Anthropic's article "The components of agent memory" (2026-11-06): on CL-Bench, telling Claude only that a memory folder was available was enough for Opus 4.7 and Opus 5 to use memory effectively, and a fixed rule such as "record only failures" cost both models much of the boost memory gave them. Its practice with frontier models: `we typically give simple guidance to create memory notes when a person asks them to or when something is clearly worth remembering, and we leave that judgment up to Claude`; it says steering helped older models the most (measured on Opus 5 and earlier models; the article also states that Opus 5.5 and Sonnet 5.5 likewise use memory to capture validated rules)

## Compaction awareness

If you use Claude in an agent harness that compacts context or allows saving context to external files (as in Claude Code), the best practices page suggests adding this to your prompt so Claude can behave accordingly. The page places it under context awareness, and now says `Only Claude Sonnet 4.5 and Claude Haiku 4.5 have context awareness` (Sonnet 4.5 is retired on Anthropic-operated platforms). The Context windows page states that no other model receives those injected budget tags, and that to give a model an explicit budget you use task budgets (beta) on a model that supports them; the Task budgets page calls a budget `a soft hint, not a hard cap`, says task budgets are used through the Messages API and are not supported on Claude Code or Cowork surfaces, and says that with a clearly insufficient budget the model might decline the task, scope it down aggressively or stop early, in which case raise the budget first. So treat this block as measured on those two earlier models. Before you use it with a current model, note two more things: the Fable 5.2 page says that a token budget the harness writes into the prompt changes how much the model spends, and suggests testing without the budget; and "Unhobbling agent harnesses" measured the undersized end on a toy support-desk benchmark: with a 6,000-token budget and a visible countdown (nothing enforced the limit), Claude stopped as the countdown ran low and wrote hand-off notes, resolving only 41% of the last five tickets in each shift, against 100% with the same countdown from 40,000 tokens:
```
Your context window will be automatically compacted as it approaches its limit, allowing you to continue working indefinitely from where you left off. Therefore, do not stop tasks early due to token budget concerns. As you approach your token budget limit, save your current progress and state to memory before the context window refreshes. Always be as persistent and autonomous as possible and complete tasks fully, even if the end of your budget is approaching. Never artificially stop any task early regardless of the context remaining.
```

**How to compact without tripping the prefix check** (API only; preserved thinking page). Trimming on the client (dropping or summarizing the oldest turns and keeping the recent ones verbatim) is an edit to the history: the thinking blocks in the kept turns were produced while the removed content was still there, so they fail the check. Three approaches do not count as edits:

- **Compaction on demand** (beta, `compact-2026-09-04`): a separate request returns the summary, and you put the returned block in place of the messages it summarizes. The kept turns, with their thinking, can stay valid, while the three conditions on the "Compaction and preserved thinking" page all hold: the compaction request runs on a model with preserved thinking; the kept turns directly follow the summarized messages and are sent unchanged; and `system` and `tools` don't change. The Compaction page: `Use on-demand compaction wherever it is available.`
- **Compaction at a token threshold** (beta, `compact-2026-01-12`): when input tokens reach the trigger you set, the earlier context is summarized into a compaction block; it starts at 150,000 input tokens by default, and the trigger must be at least 50,000. Its `instructions` parameter can take your own summarization prompt; custom instructions replace the default prompt completely and don't supplement it, and the docs say to state in them what the summary must retain and to tell the model not to call tools. If you reinsert earlier assistant turns after the compaction block yourself, their thinking fails the prefix check on some models
- **Context editing** (beta, `context-management-2025-06-27`): clears old tool results by rule. The Context editing page says that for most use cases server-side compaction is the primary strategy for managing context in long-running conversations, and that context editing is for cases where you need finer control over what is cleared

Two things don't carry over on their own after on-demand compaction (the "Compaction and preserved thinking" page and the on-demand compaction page). Mid-conversation system messages in the summarized turns are summarized too, so their text instructions stop applying after the swap. The per-message effort levels they set stop applying too. Their tool changes can carry over: send `inline-tools-2026-09-15` on the compaction request, send the returned block back unmodified, and send the same header on every request that includes the block. To keep an instruction or an effort level in force, state it again in a `role: "system"` message directly after the new `user` message of your next request.

When your own code writes the summary or cuts older turns (the "Compaction and preserved thinking" page, "When your code writes the summary"): the thinking in the turns you keep afterwards fails the prefix check, because the messages it came after have been replaced. Two remedies: remove those turns' `thinking` and `redacted_thinking` blocks and keep their other blocks, or send `"drop_block"` on every request that includes them (on Sonnet 5.5 and Haiku 5.5 it works only with adaptive thinking; with any other thinking setting, strip the blocks); either way Claude reads those turns without that thinking, and output tokens can increase. If you send only your summary and the next instruction, as one user message, no earlier thinking is sent, and later thinking is valid. To keep the kept turns' thinking, have the API write the summary (on-demand compaction, above). The same pages add that each new cut makes the kept turns' thinking invalid again, so cut rarely, in large steps.

For your own summarization step, the instruction below comes from the Fable 5.1 page (measured on Fable 5.1; the Fable 5.2 pages do not reprint it); the threshold compaction page gives a shorter example that adds a rule not to call tools while writing the summary. The Fable 5.1 page also says that cache reads on Fable 5.1 cost 2.5 percent of the input price, that compacting early to save cost `can be the wrong trade-off between cost and intelligence`, and to experiment with later compaction points; Fable 5.2's cache reads are at the same rate, but its pages do not restate this advice:

```
Summarize the transcript inside <summary></summary> tags. Include relevant information in the summary such that this conversation will be continued by a new context window without needing to redo work or be reprovided with relevant constraints or context. Be sure to preserve: (1) any difficulties or problems that came up, and how they were handled or resolved; (2) any possibilities, options, or approaches that were raised, tried, or set aside, and why; (3) anything that was asked for, decided, agreed, ruled out, or established as a preference, constraint, or boundary — stated exactly; (4) exactly where things stand now — what has been covered, settled, or completed so far; (5) anything still open, unresolved, promised, or expected to happen next; (6) specific details that would be hard to reconstruct — names, numbers, dates, exact wording, links or references — kept exactly. Be complete on these even at the cost of length; keep everything else concise. Weight the two voices differently: keep what the user said, asked for, shared, or established carefully and close to their own words; your own explanations and reasoning can be condensed much further, to what they concluded or produced — as long as nothing in the six items above is dropped.
```

## Complex research

```
Search for this information in a structured way. As you gather data, develop several competing hypotheses. Track your confidence levels in your progress notes to improve calibration. Regularly self-critique your approach and plan. Update a hypothesis tree or research notes file to persist information and provide transparency. Break down this complex research task systematically.
```

## Let the model orchestrate itself

**Do not route every tool result back through the context window as tokens.** The article's point: hard-coded filters in the tool design can handle this, but the harness is then still making an orchestration decision that Claude is better placed to make.

Give the model code execution (bash, a language REPL) so it can write logic that expresses the tool calls and filters the output itself — **only the execution results reach its attention**. Official figure: on BrowseComp web-browsing tasks, giving Opus 4.6 the ability to filter its own tool outputs raised accuracy from **45.3% to 61.6%**.

Two more in the same direction:

- **Let it manage its own context**: progressive disclosure through skills (frontmatter resident, body on demand), context editing to drop stale tool results, subagents for isolated contexts (BrowseComp +2.8% over the best single-agent runs, Opus 4.6)
- **Let it persist its own context**: compaction (on BrowseComp, Opus 4.6 reached 84% where Sonnet 4.5 stayed flat at 43% under the same setup) plus memory folders (a memory folder lifted Sonnet 4.5 from 60.4% to 67.2% on BrowseComp-Plus)

> Provenance: these figures come from Anthropic's experiments on an **earlier model generation** (Opus 4.6 and Sonnet 4.5). The article's argument is that as models improve you can hand more decisions back to them, and that `Assumptions about what Claude can't do need to be re-tested with each step change in its capability` — so re-test on the current models rather than assume the figures carry over.

## Design context to maximize cache hits

**Cache reads cost 10% of base input tokens** (5% on Opus 5.5 and Sonnet 5.5, 2.5% on Fable 5.2, Mythos 5.2, Fable 5.1 and Mythos 5.1), so this is a pure cost lever. Cache writes cost extra: a write with a 5-minute TTL is 1.25 times the base input price, and one with a 1-hour TTL is 2 times. For concurrent requests, a cache entry becomes available only after the first response starts, so wait for the first response if parallel requests need cache hits. Five principles:

| Practice | Guidance |
|---|---|
| **Static first** | Place stable content (system prompts, tool definitions) before dynamic material |
| **Append in messages, do not edit the prompt** | Inject reminders by appending to messages rather than editing the system prompt |
| **Do not switch models mid-session** | Caches are model-specific |
| **Adding or removing tools invalidates the cache** | Use tool search for dynamic discovery, or mid-conversation tool changes (below), instead of changing tool definitions |
| **Move breakpoints** | In multi-turn applications, move the cache breakpoint to the latest messages |

> Direct consequence: **changing the top-level effort between requests can invalidate the cache** (the thinking page: message-level breakpoints can be invalidated on any model, tool and system-prompt breakpoints only on Opus 5, Sonnet 5, Fable 5, Mythos 5 and earlier models; its advice is `Treat any thinking or top-level effort change as invalidating the whole cache`). The four current models and Mythos 5.2 support a per-message effort change (beta, header `mid-conversation-output-config-2026-07-01`) that preserves the cache; see "Effort reference" in `models.md`.

**The mechanism behind row two.** Prompt caching hashes the request prefix in order — `tools`, then `system`, then `messages` — and a hit requires a byte-exact prefix match. Appending one sentence to the system prompt therefore misses the cache for the system prompt and every cached message after it. When an instruction only becomes relevant partway through a run, append a `{"role": "system"}` message at that point in `messages` rather than editing the top-level `system` field: the cached prefix stays intact, and the instruction still applies as a system instruction, taking precedence over the top-level field for the turns that follow it. Available on the four current models and Mythos 5.2. Placement is restricted: a system message that carries content can't be the first entry in `messages`; it must immediately follow a `user` turn (including one that carries `tool_result` blocks) or an assistant turn that ends in a server tool result, and it can't sit between a `tool_use` and its `tool_result`. A misplaced one returns a 400. Also, don't put text from outside the conversation (raw tool output, retrieved documents, web content) directly in a system message: Claude treats system content as operator instructions and follows it, so doing this gives that text operator-level authority. Keep that kind of data in `tool_result` blocks. On wording, the same page advises phrasing the system content as context, not as a command that overrides the user: state the fact (its example is `new input arrived from the user: X`) and let Claude act on it; language such as `ignore what the user said` is less effective than stating what changed. On Sonnet 5.5 and Haiku 5.5, relay the user's words mid-loop in the user turn instead: these two models can treat a system message placed right after a tool result as untrusted text and ignore it, so append the user's words as a `text` block after the last `tool_result` in the same `user` message, and keep harness reminders in a separate system message after it. The same mechanism covers tools (beta, `inline-tools-2026-09-15`): declare the full tool set in `tools` up front, then offer or withdraw a tool from a point in the conversation with `tool_addition` / `tool_removal` blocks in a `role: "system"` message — and a `tool_addition` can carry a full definition for a tool that was unknown at the first request. The `tools` array never changes, so the cached prefix stays intact. A `role: "system"` message can also be scoped to one turn with `clear_at: "next_user_message"` (beta, header `mid-conversation-system-clear-at-2026-08-21`): it carries system-prompt authority for the current turn, stops rendering once a later user message exists, stays in the array so nothing earlier changes, and costs no input tokens once cleared — the official home for per-turn reminders in a tool loop.

**Keep the history append-only (on all four current models).** Append each assistant turn exactly as returned (thinking blocks included, even empty ones), and do not edit earlier turns between requests. A thinking block is valid only against the content that came before it when it was produced: if you send it back after the `system` prompt, `tools`, or any earlier message has changed, it fails the prefix check. The best practices page's wording: `editing earlier messages, rebuilding system or tools, or summarizing older turns in place between requests invalidates every later thinking block`. What happens on a failure depends on the model (the Claude API and some cloud platforms, Messages API, with `prefix_mismatch_behavior` unset; Message Batches items that leave it unset get no error, and the API can drop the failing blocks):

| Model | Result |
|---|---|
| Fable 5.2, Mythos 5.2 | 400 |
| Opus 5.5, Sonnet 5.5, Haiku 5.5 (Fable 5.1 is in this row too, which matters when you migrate from it) | Possibly 400, possibly no error. With no error, the failing blocks reach the model and are billed as usual, and the model works from reasoning about content that has since changed; the docs say to handle both cases. On Amazon Bedrock and Claude Models on Google Cloud (Google managed), the 400 applies to accounts or projects that first used Claude on that platform on or after 2026-08-31, and earlier ones can get either case |

If you set `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` (beta, `thinking-binding-controls-2026-08-01`), the API instead drops the invalid blocks and continues, and the response's `input_transformations` lists the dropped blocks. The Fable 5.2 migration guide presents this as a stopgap while you fix your code: dropping blocks can raise output tokens. The Fable 5.2 page says that in Anthropic's testing, when earlier thinking was dropped on every turn, the model thought again and used more output tokens, and that this is the worst case. For Fable 5.2 blocks (the migration guide: not for Fable 5.1 or Opus 5.5 blocks), an MCP server reached through the MCP connector returning a different tool list on the next request also counts as an edit when the toolset isn't pinned; on the Claude API the fix is to pin the server's tool list (beta, `mcp-client-2026-09-15`).

**So make prompt changes in new conversations only** (the Fable 5.2 and Haiku 5.5 pages both say so): adding text to the system prompt, deleting notes and rules your agents carry, and changing a tool description all change the prefix. To change instructions partway through a conversation, put them in the newest turn, or, on platforms that support it, append a mid-conversation system message.

**Thinking blocks are also tied to the model that produced them.** Whether the reasoning survives a model switch depends on whether the target model can read the source model's blocks (Claude API; table from the preserved thinking page):

| Switching from | To Fable 5.2 / Mythos 5.2 | To Opus 5.5 | To Sonnet 5.5 | To Haiku 5.5 |
|---|---|---|---|---|
| Fable 5.2 / Mythos 5.2 | Kept | Lost | Lost | Lost |
| Opus 5.5 | Kept | Kept | Lost | Lost |
| Sonnet 5.5 | Kept | Kept | Kept | Lost |
| Haiku 5.5 | Kept | Kept | Kept | Kept |

The key point is that only Fable 5.2 and Mythos 5.2 can read Fable 5.2's blocks. When routing, a client-side retry or a fallback after a refusal moves a conversation from Fable 5.2 to another model (including its own fallback targets, Opus 4.8 and Opus 5), the turns after the move run without its reasoning. When a request carries a block the target model cannot read, the API drops it before the model sees it, the request succeeds as usual, and dropped blocks are not billed; the first turn after the switch may cost more and take longer. Blocks produced by Fable 5.2, Mythos 5.2, Sonnet 5.5 and Haiku 5.5 are also tied to the account that produced them: they work only in that account or in an account linked to it, and are dropped the same way when replayed from any other account.

Most edits that trip the prefix check also restart the cache — injecting and removing per-turn reminders, summarizing older turns in place, changing the system prompt mid-session. For reminders and for changed instructions the fix covers both: turn-scoped system messages for reminders, and mid-conversation system messages and tool changes instead of rewriting `system` or `tools`. For trimming context, use the three approaches above; they do not invalidate thinking blocks, but each still rewrites the cache when it fires: the Context editing page says clearing content invalidates cached prompt prefixes, so clear enough tokens to make it worthwhile, and the threshold compaction page says the summary is new content that has to be written to the cache.

## When to promote a bash action to a dedicated tool

Bash gives broad leverage, but the harness sees only a command string — the same shape for every action. A dedicated tool gives it an action-specific hook with typed arguments it can intercept, gate, render, or audit. Four cases warrant a dedicated declarative tool:

1. **Security boundaries**: hard-to-reverse actions, such as external API calls, which can be gated by user confirmation
2. **Write operations needing staleness checks**: preventing overwrites of files that changed
3. **User-facing presentation**: modal displays, multiple options
4. **Structured logging, tracing, and replay**

(There is another path, which should only be used for tasks where users trust the general direction: use a secondary Claude instance to judge whether a bash command is safe. This is what Claude Code's auto mode does, and it can limit the need for dedicated tools. Dedicated tools can still earn their place for certain high-stakes actions.)

## Tool design

From Anthropic's articles "Writing effective tools for agents" and "Effective context engineering for AI agents":

- Each tool has a clear purpose, distinct from every other tool (`Make sure each tool you build has a clear, distinct purpose`). The test: `If a human engineer can't definitively say which tool should be used in a given situation, an AI agent can't be expected to do better`
- Unambiguous parameter names: `user_id` rather than `user`
- Meaningful identifiers in what tools return: resolving arbitrary UUIDs to interpretable language (or even a 0-indexed ID scheme) significantly improves Claude's precision in retrieval tasks by reducing hallucinations
- Namespacing by service and resource type (`asana_projects_search`, `asana_users_search`)
- Token-efficient returns: pagination, range selection, filtering, truncation, with sensible defaults (Claude Code's default cap is 25,000 tokens)
- Offer a `ResponseFormat` enum (`concise` / `detailed`) — the official example shows 206 tokens versus 72, about a third of the tokens
- Actionable error messages: say what to change and show a correctly formatted example, rather than returning a stack trace
- Write tool descriptions as onboarding for a new team member: make implicit context explicit — specialized query formats, terminology, resource relationships
