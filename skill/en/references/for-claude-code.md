# Scenario A: task prompts destined for Claude Code

The user describes work in Claude desktop; you produce a prompt they paste into Claude Code (the terminal, the VS Code extension's graphical window, or the Code tab of the Claude Desktop app).

**When the user runs it in the Desktop app** (the Claude Code Desktop page): the Code tab is interactive only. It has no `claude -p` and none of the flags designed for scripting, such as `--max-turns` and `--max-budget-usd`; the `dontAsk` permission mode is available only in the CLI, and so are agent teams (for multi-agent work in Desktop the docs point to dynamic workflows). Model and effort are chosen in the model picker in the row under the prompt box (in the current layout). Where the advice below relies on any of these, give a Desktop user the equivalent that works there, and do not send them to a command they cannot run in the delivery note.

The main basis here is four pages of the Claude Code docs: Best practices, Create custom subagents, Model configuration, and Manage costs effectively. Anything that comes from elsewhere is cited inline. The Claude Code behavior described in this file is that of version 2.1.286 or later; behavior that arrived after that carries its own version floor where it is stated.

## Contents

- Tell it only what it can't see
- First priority: give it a check it can run
- How hard the check gates the stop
- Say it all at once
- How specific to be
- Requirements not thought through: have it interview the user into a SPEC
- Ask for a plan before large changes
- Subagents: model, effort, concurrency, and errors
- This prompt versus project configuration
- Deterministic and non-deterministic instructions
- Where project configuration goes: the seven methods
- Turning manual checks into verification loops
- Four kinds of loops
- Five questions before an unattended run
- Old habits you can drop
- When a session doesn't go as expected

---

## Tell it only what it can't see

When Claude starts a task, it reads the code first. It finds the file layout, the conventions, the test framework, and how existing components are built on its own, usually faster than you could explain them. What it can't find is information that was never in the repo: a decision the team made in a meeting, a deploy process that lives in one person's head, the environment variable the integration tests need.

The official test is two questions to ask before you write anything down: could it find this by reading the code? Would it actually go and look? If both answers are yes, leave it out.

This rule covers the prompt, CLAUDE.md, and skills alike.

## First priority: give it a check it can run

The Claude Code best practices, reworded as if said to your user: Claude stops when the work looks done. If it has nothing to run that tells it whether the work is really done, that is all it has to go on, and in practice the user becomes the test suite, with every mistake waiting until they happen to notice it. Give it something that comes back pass or fail, and it can close the loop itself: make the change, run the check, read the output, fix it, run the check again.

The check can be almost anything whose result Claude can read: a test file, a build's exit code, a linter, a script that diffs output against a fixture, a browser screenshot next to the mockup. If the repo already has one of these, the single most useful line in CLAUDE.md is the command that runs it.

Also have it **show evidence**: the command it ran and its output, or a screenshot. In the official words, `"All tests pass" on its own tells you very little`; reading the output is faster than rerunning the check yourself, and for a session the user wasn't watching, it is the only evidence there is.

After Claude says it is done, `/verify` can also be run in the session: it has Claude build and run the app and look at the result, which catches the kind of problem that tests and type checks miss.

## How hard the check gates the stop

The docs give four levels, from Claude deciding for itself to Claude Code enforcing it:

| Level | What it is | What the docs say |
|---|---|---|
| **In the prompt** | `run the auth tests after, and keep going until they pass` | Claude decides for itself when it is satisfied. Works for any task, with no setup |
| **As a goal** | `/goal all tests in tests/auth pass and lint is clean`: after every turn, a separate model checks the condition against the conversation. The evaluator judges only what has appeared in the conversation and does not run commands or read files itself, so write the condition as something Claude's own output can demonstrate; a goal does not change the permission mode, so run it in auto mode to let it go unattended | Rarely needed when you are watching the session yourself. It matters for long background runs: Claude sometimes ends a turn with a progress summary while items are still open, and the goal sends it back |
| **A `Stop` hook** | Runs your script when Claude tries to end its turn, and sends Claude back to work if the script exits with code 2 | Enforced by Claude Code. If the hook blocks eight times in a row with no tool call in between, Claude Code lets the next stop through; `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` changes this cap |
| **Review by someone who didn't write the code** | In the terminal, `/code-review` reviews the diff in a fresh subagent that never saw your conversation | The reviewer is not the one that wrote the code |

When the user describes a long run that nobody will be watching, tell them in the delivery note what the docs say: a run like that is enforced with `/goal` or a `Stop` hook.

To have the review check the work against the plan rather than hunt for bugs in general, write the review prompt yourself. The official example:

```text
use a subagent to review the rate limiter diff against SPEC.md, check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style
```

The docs specifically warn against dropping `skip style`: `A reviewer that's asked to find problems will always find something.` If you fix every finding, you end up with extra abstraction layers and tests for cases that can't happen. In this official example the subagent reviews and reports straight back to you. Snippet 4.16 comes from the Sonnet 5 page's "Code review harnesses" section and goes the other way: have the reviewer report everything, and move filtering by confidence and severity out of the finding step. That page says the prompt can be used without an actual second step, and that if you do want the model to filter in a single pass you should make the reporting threshold concrete. The Opus 5 page also warns that when a review prompt sets a severity bar, the model `might follow that instruction literally and report less` (a statement on the Opus 5 page; the Opus 5.5 pages neither restate nor retract it; see `models.md`).

---

## Say it all at once

The Claude Code best practices: name the file, describe the symptom, and say up front what "fixed" looks like, and `you usually save yourself a round of corrections later`. The same goes for a preference between two reasonable approaches — Claude can't read your preference from the code, so if you care, say so up front.

Two predecessor pages put it more directly, and both of their successor pages say the predecessor's patterns remain a reasonable starting point. The Opus 5 page says the model `performs best when given the complete task specification up front and left to run`. The Sonnet 5 page says `Providing well-specified, clear, and accurate task descriptions upfront can help maximize autonomy and intelligence while minimizing extra token usage after user turns`, whereas `ambiguous or underspecified prompts conveyed progressively over multiple user turns tend to relatively reduce token efficiency and sometimes performance`.

Opus 5.5 has an official article of its own that says the same (Anthropic, 2026-09-22, "Getting the most out of Opus 5.5 in Claude and Claude Code"): give the whole task in one message and name the finish line, for example "the tests pass" or "every endpoint is migrated". The article also gives a rule to put in CLAUDE.md, for when a long Opus 5.5 task keeps stopping to report and ask whether to continue, and says to edit it to fit your project:

```text
When a step doesn't need my input, keep going. Put status notes in the same message as your next action.
Stop and ask only when you can't continue without me, or before anything destructive: deleting data, force-pushing, or changing anything outside this repository.
```

The article's notes on it: if a run stops to ask whether to continue, reply continue; if that happens often, the rule helps. The last line of the rule keeps your own check before anything risky or hard to undo, and permission prompts for destructive commands should stay on too. For pair programming you may want the opposite, a one-line plan before it starts and a short recap at the end, also written in CLAUDE.md.

The same article gives two more tips for long Opus 5.5 runs. First, ask it to keep its task list in a file and update it as it goes; the article's wording is `Keep a checklist in TASKS.md. Tick each item when it's done, and add anything new you find.` The reason given is that a long run fills the context window, Claude Code then summarizes older turns, and a list in a file survives that. Second, for an audit, a migration or a review across a large codebase, ask it to split the work across subagents and check each result; the article's example:

```text
Audit every service in services/ for the retry bug in the linked issue.
Give each service to its own subagent. When a subagent reports back, check its evidence before you accept it.
Finish with one table: service, affected yes or no, and the evidence.
```

Be just as clear when you tell Fable 5.2 to keep going or approve a step: the Fable 5.2 page asks you to say what you want it to do rather than send a bare continue. Its example is replying `Yes, run the migration on the staging database` where you might have replied "go" or sent a thumbs-up.

---

## How specific to be

The official contrast (Claude Code best practices):

| Instead of | Try |
|---|---|
| `fix the login bug` | `users report login fails after the session times out. look at token refresh in src/auth/, write a failing test that reproduces it, then fix it` |
| `add a calendar widget` | `follow the pattern in HotDogWidget.php and build a calendar widget that lets you pick a month and page between years. no new libraries` |

**If you already have what it needs, hand it over instead of describing it**: `@` plus a path brings a file's contents into the message; a screenshot can be pasted straight into the prompt; command output can be piped in from the shell, for example `cat error.log | claude -p "what's going on here"`. The support site's Claude Code guide adds a note on usage: the `@` prefix injects the entire file plus its CLAUDE.md tree into context, whereas a bare path lets Claude open the file and read selectively; trim logs and stack traces to the relevant 20 or 30 lines before pasting.

**Three official notes on wording**:

- Phrases like `think step by step` and `be thorough` are ordinary prompt text, not keywords. Effort is the main control for how hard it thinks; such wording can only nudge it within the current level
- One phrase that still helps is `be ambitious`: Claude tends to read a request conservatively and build the smallest thing that satisfies it. If you want the fuller version, say so. That tells it about **scope**, which only you know. The official example:

```text
build the settings page from the mockup. be ambitious: empty and error states, the save flow wired up, keyboard navigation, not just the layout
```

- When you are exploring rather than fixing something specific, a vague prompt like `what would you improve in this file?` is completely fine; the cost is a few more corrections along the way

## Requirements not thought through: have it interview the user into a SPEC

When the user hasn't fully thought it through either, there is no need to work it all out before writing the prompt. The official example:

```text
I want to add rate limiting to the public API but haven't thought it through yet. Interview me until you could write the spec, then write it to SPEC.md.
```

Claude asks multiple-choice questions about the parts that aren't pinned down, and keeps asking until the answers add up to a spec. Once `SPEC.md` exists, **start a fresh session** to build from it: the context is clean, and there is a written definition of done. It is also the file to point the reviewer at later.

## Ask for a plan before large changes

The support site's Claude Code guide: for any change that touches more than two or three files, switch to Plan Mode, or just ask `Before changing anything, list the files you'll touch and what you'll do in each.` Read the list, correct it in plain language, then let it execute. The reason is cost: a plan costs a few hundred tokens, while a wrong 400-line diff that you revert and regenerate costs thousands, twice, plus the turns spent explaining what went wrong. The Claude Code costs page says the same: use plan mode first for complex tasks, because rework after a wrong start is expensive.

The same guide's model pairing: write the plan with Opus and execute it with Sonnet, built in as `/model opusplan`. Anthropic's article "What a task costs on Opus 5.5" (2026-09-25, written before Sonnet 5.5 shipped) adds a caution: `opusplan` puts the code edits on Sonnet, the opposite of the advice to keep code edits on the main model, so `Measure it on your own tasks before you make it a default`. The Claude Code prompt caching page also states that with `opusplan` each plan-mode toggle is a model switch and starts a fresh cache.

---

## Subagents: model, effort, concurrency, and errors

This section has two halves. The first two subsections cover which model and level the dispatched subagents run on: the official options, what user rule 3 takes among them, and the three-step table for batch work. The second half covers the mechanics the Claude Code docs state. How to choose the main session's own model and effort, and the text of the three user rules, are in SKILL.md Section 2.

### Which model: choose by task

In Claude Code, a subagent with no model specified uses the same model as the main session, so when the main session is on Fable 5.2, subagents also run on Fable 5.2 by default (for the exceptions see "Which model the built-in subagents use" below: several built-in subagents have their own model, and setting `CLAUDE_CODE_SUBAGENT_MODEL` changes the default too). The Fable 5.2 page's words: `subagents can account for a large part of what a session costs, so check which model your subagents use by default`. For the resolution order, the parameters each call can pass, concurrency, and behavior on errors, see "Mechanics" in the second half of this section.

| What the subagent does | Model | Official basis |
|---|---|---|
| Searching files, reading logs, summarizing, checking documentation links | `haiku` or `sonnet`, with effort at the model's default | The model-selection article's task table; Claude Code best practices: `Set model: haiku in a subagent's definition if its work is simple` |
| High-volume batch work with outputs you can check | Try `haiku` first | Cost page: `High-volume work with outputs you can check` → `Try Claude Haiku 5.5 first` |
| Work that exceeds one context window, split into one subagent per part | A model cheaper than the main session's; with an Opus 5.5 orchestrator, `sonnet` was measured at about the same score as Opus 5.5 alone at `medium`; `haiku` was measured too and scored clearly lower; for a Fable 5.2 orchestrator see the numbers below | Cost page: `Split the work and hand the parts to lower-cost models`. Measurement below |
| Teammates in an agent team | `sonnet` | Claude Code cost page: `Use Sonnet for teammates` |

**The official division of labor** (model-selection article): `Keep small models on work where a mistake is cheap to spot, like finding files, running tests and reading logs. Keep code edits and judgment calls on the main model.` The bigger the main model, the more a lean main context matters: `Keep the expensive model's context for the decisions, and let cheaper subagents do the verbose reading.`

**How user rule 3 reads this table** (User rule, not official guidance; confirmed 2026-11-10. The user is on the Ultra plan and wants dependable quality with weekly usage that lasts. The table above lists the official options; this table says which one to take):

| What the subagent does | Pass on dispatch | Basis for this choice |
|---|---|---|
| Searching files, reading logs, summarizing, checking documentation links | `model: "sonnet"`, at its Claude Code default effort, `medium` | Of the official `haiku` or `sonnet`, take `sonnet`. No higher: the official reason for giving this work to a small model is that a mistake is easy to spot and the judgment stays with the main model |
| Batch work where each output can be checked item by item (extraction, labeling, checking) | Step 1 of the "Bulk processing" table; items that fail the check go to step 2 | The official `Try Claude Haiku 5.5 first` is not taken here; the official figures for both steps are in that table |
| Batch work where each item needs a judgment and no item-by-item check can be written (file-by-file review, defect search) | Step 1 of the "Bulk processing" table; step 3 when the user says they want more accuracy and the main session is on Fable 5.2. With no failure signal, step 2 does not apply | The cost page's defect-search benchmark measured this kind of work: Fable 5.2 with Sonnet 5.5 subagents scored 3.2 to 7.5 points lower than Fable 5.2 working part by part on its own, for 54% to 71% less. Mention these figures in the delivery note |
| Code edits, judgment calls, the final independent review | No `model` (the subagent follows the main session); for the review also pass `effort: "high"` | The selection article's division of labor: `Keep code edits and judgment calls on the main model` |
| Teammates in an agent team | `sonnet` | Same as the official guidance |

**What has officially been measured** (cost page, internal defect-search benchmark, work that exceeds one context window): Opus 5.5 with Sonnet 5.5 subagents cost about a third less than one Opus 5.5 session per part at its default effort, with about the same score; with Haiku 5.5 subagents the score was clearly lower; with Fable 5.2 as the orchestrator instead, cost was 19% higher at about the same score. Fable 5.2 working alone (`low` to `high`) scored 3.2 to 7.5 points higher than it did with Sonnet 5.5 subagents, at 2.2 to 3.4 times the cost. For Haiku 5.5 subagents on coding tasks, the cost page's conclusion is `an alternative to lowering effort, not better`.

**When delegating is worth it**: official measurements found delegation pays off in only two cases: routine work with a long cost tail (for this case the official material says to measure accuracy and cost first), and work that exceeds one context window. When the work is one dependent chain, or fits in one context without a long cost tail, the orchestrator's model on its own at lower effort comes out ahead (in every case measured, on earlier models); the model-selection article's way of putting it is that there the planning and merging cost more than they save. The Claude Code docs: subagents bring parallelism, keep long output out of the main session, and give a fresh pair of eyes that has not seen the process, `but not a smarter answer`. The cost page's test for adding a second model at all: sweep effort on your current model first, and `Build a pairing only if it beats the single model's whole curve of score against spend`. "Unhobbling agent harnesses" measured mandatory delegation on its toy support-desk benchmark: requiring fact-finding to go to a specialist subagent, rather than just making one available, raised cost per ticket by about 55%; its advice is `Avoid mandatory delegation`.

**Subagent effort**: for subagents that search, read logs or summarize, the model-selection article sets the starting level at the model's default. The effort page lists subagents as an example for `low`, and the Fable 5.2 page says `low` suits fast, intelligent subagents in high-volume work. Measure before you lower it: on the defect-search benchmark, Opus 5.5 working alone scored 34 points lower at `low` than at `medium`, and Fable 5.2 working alone scored 4.3 points lower at `low` than at `high`, at 37% less cost.

### Bulk processing: model and level for the batch subagents

**When to use it** (the scope of user rule 3, which the user set; it is not an official trigger): Scenario A, the main session is on Fable 5.2 or Opus 5.5, and before drafting you can already foresee that the task will dispatch many subagents in parallel to do bulk work to one shared set of criteria: reading dozens of files or reading packets, or extracting / labeling / checking hundreds or thousands of items. For such a task, write this straight into the prompt, and mention it in one line in the delivery note.

**What the official material says about this kind of work** (cost page, "Orchestrator strategy"): what suits orchestration is `Work that fans out across genuinely independent files, documents, or cases, especially more than one context window of it`; the approach is to split the work and hand the parts to cheaper models, and the orchestrating model `Plans, dispatches, and synthesizes`. The selection article's wording is to keep code edits and judgment calls on the main model. The official material also measured two things; mention in the delivery note whichever applies to the user's task: for work that fits in one context without a long cost tail, the orchestrator's model alone at lower effort came out ahead (measured on earlier models); and Fable 5.2 working alone scored higher than the setup with Sonnet 5.5 subagents (see the numbers in the previous subsection), so what splitting buys is lower cost.

**Which model and level for batch subagents** (user rule 3, set 2026-11-10. The figures come from the cost page's internal defect-search benchmark: a corpus of about 22 million tokens in 201 parts, run on Claude Managed Agents, with the orchestrator at `high` and each subagent at its model's default effort. Figures are mean F1 and cost per run):

| Step | Pass when dispatching | What was officially measured | When to use it |
|---|---|---|---|
| 1 | `model: "sonnet"`, `effort: "high"` | Fable 5.2 orchestrating Sonnet 5.5 subagents: 0.833, $165. In the measurement Sonnet 5.5 ran at its default on that platform, `high`; in Claude Code its default is `medium`, so pass the level explicitly | **Default**: run the whole batch at this step first |
| 2 | no `model` (the subagent follows the main session); `effort: "medium"` under a Fable 5.2 main session, `effort: "high"` under an Opus 5.5 one | One session per part: Fable 5.2 at `medium` 0.877, $378; Opus 5.5 at `high` 0.850, $236. This benchmark did not measure a configuration where the subagents run on the orchestrator's own model | Re-run only the items that failed the check in step 1. Under a Fable 5.2 main session it draws on the weekly Fable allowance |
| 3 | no `model` for the whole batch (every subagent follows the Fable 5.2 main session), `effort: "medium"`, or `"high"` when the user wants the highest score | Fable 5.2 itself with one session per part (not with Fable 5.2 subagents): `medium` 0.877, $378; `high` 0.909, $563 | Only when the user says this batch needs more accuracy than the first two steps give and enough of the weekly Fable allowance is left. It draws on the weekly Fable allowance |

- Step 2 follows the cost page's "Re-run failures at higher effort": when the outcome is checkable, run everything at a low setting and re-run only the failures at a higher one; here the same policy is applied to the model. Two conditions apply: you need a failure signal (`a checker that passes bad work lets those failures through`), so the prompt must include a check that passes or fails each item; and each failure takes two runs' worth of time
- `haiku`, Fable 5.2 at `low` and `opus` at `medium` are not in this table; use one when the user names it. Why each was not taken, why the re-run goes back to the main session's model and not to `opus`, which allowance each step draws on under Ultra, and two further ways to save are in `models.md`, "Batch subagents: why each step is what it is", with the official figures; read it when the user asks, or when the task sits on the boundary between two configurations
- Under an Opus 5.5 main session: step 1 is the same (on the same benchmark Opus 5.5 orchestrating Sonnet 5.5 subagents scored 0.831, $139, which is 1.9 points below Opus 5.5 working part by part on its own at `high` (0.850, $236)); step 2 follows the Opus 5.5 main session, at `high`; there is no step 3
- The figures in the table come from one benchmark, a defect search in code, and the cost page calls its measurements `directional, not guarantees`. When the user's task is far from that, run a few items at two neighbouring steps before settling (on research tasks the official measurement points the other way; see "Research tasks" in SKILL.md Section 2)
- The final independent review is verification work: pass no `model`, so it follows the main session, with `effort: "high"` (the Claude Code docs describe `high` as `Work where verification matters or edge cases are likely`)
- Use `xhigh` only where a quality gain has been measured; do not drop Sonnet 5.5 to `medium` to save: the cost page measured it about 7 points lower than at `high` on the SWE-bench Pro subset

The `model` and `effort` parameters apply only to non-fork subagents: a fork runs on the main session's model, and fork mode is on by default, so the prompt should say that this batch goes to non-fork subagents (see the fork item below). If this batch runs as a dynamic workflow instead, have the script name the model chosen from the table for the batch stage (nothing for step 3, which follows the session's model): the workflows page says a model the script names for a stage counts as the per-invocation model; for a workflow agent's effort, the environment variables page states that `CLAUDE_CODE_SUBAGENT_EFFORT` sets the default level for subagents and workflow agents (2.1.315 or later), and the workflows page does not say how a script sets a level per stage. Passing `effort` per call requires Claude Code 2.1.292 or later; for the concurrency limit, and for how results come back when a subagent errors or hits a usage limit, see "Mechanics" in the second half of this section.

### Mechanics: how the model is resolved, effort, concurrency, and errors

**The model is resolved in this order** (subagents page, "Choose a model"):

1. The `model` parameter passed on this invocation
2. The `model` field in the subagent's definition, where `inherit` means the main conversation's model (for a nested subagent, the model of the subagent that spawned it)
3. The `CLAUDE_CODE_SUBAGENT_MODEL` environment variable
4. The main conversation's model, or the spawning subagent's model for a nested subagent

Key points:

- The `model` on each Agent tool call accepts only aliases: `sonnet`, `opus`, `haiku`, `fable`. It can't take a full model ID or `inherit`. The `model` field in a definition file can be an alias, a full ID, or `inherit`
- By default an alias resolves to the version it points to. A family alias (such as `opus`) passed on the invocation or written in the definition's `model` field runs on the parent conversation's model in two cases: the parent's model belongs to the same family (with the main conversation on `claude-opus-4-7`, a subagent with `model: opus` runs on that version too; to run another version, set a full model ID in the `model` field); or Claude Code can't tell the parent model's family (this applies only to the `opus` alias on a provider other than the Anthropic API)
- Which version an alias points to depends on the provider (the table on the Model configuration page): on the Anthropic API, `opus`, `sonnet`, and `haiku` are Opus 5.5, Sonnet 5.5, and Haiku 5.5; on Claude Platform on AWS they are Opus 5.5, Sonnet 4.6, and Haiku 4.5; on Claude Models on Google Cloud (Anthropic managed), Google Cloud's Agent Platform and Microsoft Foundry they are Opus 5.5, Sonnet 5.5, and Haiku 4.5; on Amazon Bedrock they are Opus 5.5, Sonnet 4.5, and Haiku 4.5 (with Mantle alone, `sonnet` is Sonnet 5). Unless `ANTHROPIC_DEFAULT_FABLE_MODEL` is set, the `fable` alias resolves to Fable 5 in Claude apps gateway sessions and to Fable 5.2 everywhere else
- A `model` passed on the invocation still applies when that subagent is resumed or sent a follow-up message
- This order holds from v2.1.251; in earlier versions the environment variable came first. In three cases the `model` passed on the invocation doesn't count: with `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` on, Claude can't pass a model when it starts a subagent, and the `model` field in definitions is ignored as well; a value that the organization's `availableModels` allowlist blocks is replaced with another model; and when an installed mod sets a model in its `agent.spawn` hook, the mod's model is used
- Switching the main conversation's model with `/model` also affects subagents started afterward that inherit the main conversation's model
- To see which model a subagent actually runs on, use `/tasks`: it shows the model on the subagent's row, and the effort level if one is set
- **Forks don't follow this order**. A fork inherits the whole conversation, runs on its parent conversation's model (the main conversation's when the main conversation forks, the spawning subagent's when a subagent does), and shares the prompt cache with that parent; the docs say it costs less than a fresh subagent on tasks that need the same context. Fork mode is on by default (from v2.1.302; in interactive terminal sessions from v2.1.232), and while it is on, Claude can fork side tasks off on its own. So when the main conversation is on Fable, the forked tasks run on Fable too. To keep Claude from forking on its own, add `"Agent(fork)"` to `permissions.deny`, or set `CLAUDE_CODE_FORK_SUBAGENT` to `0`

**Which model the built-in subagents use**:

| Subagent | Model |
|---|---|
| Explore | The parent conversation's model (the spawning subagent's when nested). **When the parent conversation runs Fable**: if you connect through a subscription, a Console account, or a gateway reached through `ANTHROPIC_BASE_URL`, it runs on the model the `opus` alias points to; on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, Claude Platform on AWS, or a Claude apps gateway, Explore stays on Fable |
| Plan | Inherits from the parent conversation, unless you set `CLAUDE_CODE_SUBAGENT_MODEL` and force it onto every subagent |
| general-purpose | `CLAUDE_CODE_SUBAGENT_MODEL` when it is set and no other source names a model; otherwise the parent conversation's model |
| statusline-setup / claude-code-guide | Sonnet / Haiku |
| claude | No model of its own; when Claude spawns it as a subagent, it follows the order above |

Setting `CLAUDE_CODE_SUBAGENT_MODEL` alone does not change the model of Explore and Plan. To put Explore on a cheaper model, the official approach is to define a subagent with the same name, `Explore`, and give it `model: haiku`.

**effort** (subagents page, "Choose an effort level"):

- A definition file can set an `effort` field (`low`, `medium`, `high`, `xhigh`, `max`; which levels are available depends on the model)
- When you ask Claude to run a non-fork subagent at a specific level, it can pass an `effort` parameter on that invocation, which overrides the field in the definition and stays in effect when the subagent is resumed (requires Claude Code 2.1.292 or later). The `CLAUDE_CODE_EFFORT_LEVEL` environment variable takes precedence over both
- When it has no `effort` field or parameter (forks, forked skills and teammates aside), a subagent runs at the first of these that applies: `CLAUDE_CODE_EFFORT_LEVEL`; the `effort` set for the subagent that spawned it, or a level set only for the current turn (such as a skill's `effort`); `CLAUDE_CODE_SUBAGENT_EFFORT`. With none of these, a subagent on the main conversation's model runs at the level you pick in the session; on another model that level doesn't apply, and to choose its level you set the `effort` field in its definition

**When changes to a definition file take effect**: Claude Code watches `~/.claude/agents/` and `.claude/agents/`; in the docs' words, `Claude Code detects the change within a few seconds and the next delegation uses the updated definition, with no restart needed`. Three cases still need a restart: the first file in an `agents` directory created after the session started; `.claude/agents/` inside a directory added with `--add-dir` or `/add-dir`; and a session started with `--disable-slash-commands`.

**Concurrency** (subagents page, "Concurrent subagent limit"): by default at least 20 subagents can run at once in a session; at the limit, spawning another with the Agent tool fails with `Concurrent subagent limit reached`, and spawning works again only once the running count drops. `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` changes this limit (any positive whole number; it can be changed but not turned off). Sessions with ultracode active are not bound by it. There is no limit on how many subagents a session can spawn in total. Nesting depth defaults to three levels; change it with `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`.

The docs give no recommended number for how many to run at once. What they give is a split by scale: subagents suit `A few delegated tasks per turn`; to coordinate dozens to hundreds of agents, use a dynamic workflow, which has its own limits (16 at once by default, at most 1,000 `agent()` calls per run) and shows a `Large workflow` warning when it schedules more than 25 agents or its projected token total passes 1.5 million. Sixteen at once is the default, and fewer when Claude Code has fewer CPUs available; change it with `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` (1 to 256).

Each agent in a workflow gets its model in the same order as a subagent: a model the script names for a stage counts as the first item, the one passed on this invocation, and when nothing names one, the agent runs on the session's model. The Dynamic workflows page gives two ways to control model cost: if you usually switch to a smaller model for routine work, check `/model` before a large run; and when you describe the task, ask Claude to use a smaller model for stages that don't need the strongest one. To estimate the spend before a large task, run it on a small slice first, for example one directory instead of the whole repo. The same page also states that a session with ultracode on uses more tokens on each request, and on a subscription reaches a session or weekly limit sooner.

**How a prompt asks for a workflow** (same page): include the keyword `ultracode` in the prompt, or write "use a workflow" or "run a workflow" in your own words; Claude treats a direct request as the same opt-in. The keyword counts only in a prompt the user types: a prompt passed with `-p` or a scheduled task prompt does not start a workflow this way. The size guideline is advice to Claude, not a cap, so a prompt that calls for a different scale overrides it. One of the page's example prompts:

```text
use a workflow to audit every route handler under src/routes/ for missing authentication checks, and adversarially verify each finding before reporting it
```

The Claude Code best practices give two more ways to run bulk work. For one big mechanical change across many files, use `/batch`; the page's example is `/batch migrate every handler to the v2 response helpers`, which splits the work into 5 to 30 units and shows you the plan, and once you approve it each unit gets its own worktree and opens a PR or reports what happened. When you loop over `claude -p` from a script: `Try it on three files first, see what goes wrong, fix the prompt, then run the rest.` When the script adds `--bare` (the Headless page calls it the recommended mode for scripted and SDK calls that don't need hooks, and says it will become the default for `-p`), Claude Code skips auto-discovery of hooks, skills, custom commands, subagents, MCP servers, auto memory and CLAUDE.md (it still reads settings files and their permission rules), so anything you need has to be passed explicitly on the command line, and hooks never run in bare mode; it also cannot run background subagents. So such a prompt has to carry its own check command and the rules that must hold.

**How results come back**: subagents the main conversation starts run in the background by default, and their results arrive as completion notices on a later turn. While fork mode is on (the default), Claude can't wait for a subagent in interactive terminal, VS Code or desktop sessions on your machine; to let it wait, turn fork mode off first (`CLAUDE_CODE_FORK_SUBAGENT=0`). The result a subagent returns when it finishes goes into the main conversation's context. The official caution: `Running many subagents that each return detailed results can consume significant context, and each subagent spends tokens of its own while it runs.` So the brief should ask them to report back short summaries.

**What to put in the brief**: a non-fork subagent starts from a fresh context and doesn't see the conversation history, the skills already invoked, or the files Claude has read. It does load CLAUDE.md; the built-in Explore and Plan skip the levels the main conversation loads, and a subagent whose definition sets `omitClaudeMd` loads only the managed policy files (or none at all when the definition comes from managed settings). In these cases a subdirectory's CLAUDE.md still loads when the subagent works with files there. The subagents page puts it this way: the main conversation still has the full CLAUDE.md when it reads these subagents' results, so most rules don't need to reach the subagent; a rule that must reach it (the page's example is ignoring the `vendor/` directory) should be restated in the prompt that asks Claude to delegate. The Agent SDK's subagents page: `The only content you pass from parent to subagent is the Agent tool's prompt string, so include any file paths, error messages, or decisions the subagent needs directly in that prompt.`

**Errors and usage limits** (subagents page, "API errors in subagents"): a subagent whose run ends on an API error (the docs' examples are a usage limit or a repeated server error) reports the failure back to Claude. If a foreground subagent already produced text, the Agent tool returns that partial output with a note that it was cut off and didn't finish; one that produced nothing, or only tool calls, fails with `Agent terminated early due to an API error`. A background subagent is marked failed, and the message Claude receives names the API error and includes the subagent's last output. Once the error clears, ask Claude to retry, or resume that subagent with `SendMessage`; a resumed subagent keeps its full conversation history. The built-in Explore and Plan agents can finish without giving Claude an ID to resume them with, so use `general-purpose` or a custom subagent for work you will continue later. Subagent transcripts are saved separately from the main conversation, so a subagent can still be resumed after you restart Claude Code and resume the same session.

**When a subagent switches models partway**: a report that opens with `⚠ This agent switched to <model> because its earlier model could not be used.` means the subagent finished on a fallback model (this happens when a fallback model chain is configured and the subagent hits a failure the chain covers, such as its model being unavailable). When a safety classifier flags a request, the subagent doesn't stop to ask. When a fallback model is available: if `/config` is set to switch automatically, or no choice has been made yet, the request reruns on the fallback model and the main conversation's model stays the same; if it is set to ask each time, the subagent fails with `Agent terminated early due to an API error` and the refusal message (before 2.1.318 the request re-ran on an available fallback model whichever you chose). When no fallback model is available, the subagent fails the same way with either choice. From 2.1.319, after safeguards stop a subagent, Claude is told to retry with a narrower prompt or tell you, instead of doing the work itself (changelog).

A dynamic workflow is different: when one of its agents hits the claude.ai usage limit, the run pauses instead of failing that agent: the agents that hit the limit wait for the reset, no new agents start, and the run continues on its own after the reset (for the conditions, see "What happens at the limit" in `models.md`).

**When to delegate, per the docs** (Claude Code best practices, "Know what subagents cost"). It pays in four situations: running independent pieces of work at the same time; keeping long output (a full test run, a wide search) out of the main conversation; getting a reviewer that hasn't seen how the code was written; giving a task fewer tools than the main session has. The cost is mostly tokens, and sometimes time as well: a fresh subagent first has to gather context the main conversation already had. From the same page: `by default it's the same model (or a smaller one) on the same task. You get parallelism or a fresh pair of eyes out of it, but not a smarter answer.`

The cache counts toward the cost too: the prompt cache lasts about an hour on a subscription and five minutes on an API key, a cloud provider, or usage credits, while `Subagents get five minutes unless you change it`. Workflow agents also default to five minutes, on a subscription as well. Setting `subagentPromptCacheTtl` to `1h` keeps the cache for an hour, and 1-hour cache writes are billed at a higher rate.

What the Fable 5.2 page asks of prompts: first review the lines in system prompts, skills, and agent files that tell it to delegate; if it delegates more than the task needs, remove the lines you no longer need.

**When writing a subagent definition** (sub-agents page): Claude uses each subagent's `description` to decide when to delegate, so say clearly when it should be used, specifically enough to tell it apart from your other subagents. Keep descriptions short: when the combined descriptions of your custom subagents exceed 15,000 tokens, Claude Code shows a warning at startup; move the detail into the subagent's own system prompt, which loads only when that subagent runs. The same page says that phrases like "use proactively" in the description encourage Claude to delegate proactively; when the target is Fable 5.2, read that together with the previous paragraph, because the Fable 5.2 page says it delegates readily in a coding product whose prompts invite delegation. To have a given subagent run for a task, @-mention it, which tells Claude to run it; naming it in plain language leaves the decision to delegate with Claude.

---

## This prompt versus project configuration

The test is simple: **information specific to this task goes in the prompt; conventions that hold every time get sedimented into project configuration.**

If you find yourself writing "we use pnpm, not npm" or "run lint before committing" — things that have to be said **every single time** — recommend the user move them into CLAUDE.md or a hook rather than pasting them again.

## Deterministic and non-deterministic instructions

The Claude Code best practices split every instruction into two kinds. A non-deterministic instruction is one the model reads and then decides what to do with (the prompt, CLAUDE.md, a skill); it usually follows it, but there is no guarantee. A deterministic instruction is one Claude Code, the harness, executes (a hook, a deny rule, a managed setting); it applies no matter what the model decides.

| | Non-deterministic (Claude decides) | Deterministic (Claude Code enforces) |
|---|---|---|
| What to do | The prompt, CLAUDE.md, skills Claude picks up itself | Hooks, skills only you can start |
| What it can touch | Auto mode's classifier | Deny rules, the sandbox in strict mode, managed settings |
| When it's done | A request for evidence, `/goal`, `/code-review` | Tests, type checks, a `Stop` hook, CI |
| How much it spends | Effort level, Claude's own pace | `--max-turns` or `--max-budget-usd` with `-p`, a spend limit you set |
| Who has the last word | Claude's summary of what it did | Branch protection, the person who approves the merge |

The official trade-off: most of the time, let Claude decide. Almost every guideline has exceptions, and with the actual code in front of it, Claude usually judges better than a rule you wrote in advance. Keep the deterministic kind for things with **zero exceptions**: `a hook is for a rule with zero exceptions`, and a preference that has exceptions (the official example is `Prefer named exports`) stays in CLAUDE.md. The other way round: if you have a hook for something that is only a preference, delete it and let Claude decide.

---

## Where project configuration goes: the seven methods

Anthropic's "Steering Claude Code" article lists seven methods; CLAUDE.md takes two rows here (root and subdirectory).

| Mechanism | Loaded | Context cost | Best for |
|---|---|---|---|
| **CLAUDE.md (root)** | Session start, stays throughout, re-read after compaction | **High** (always loaded) | The commands that confirm work (tests, type check, lint, how to run a single test file), places where the code is misleading, decisions that aren't in the repo, anything already corrected twice. **Keep under 200 lines** |
| **CLAUDE.md (subdirectory)** | On demand when that directory is touched | Low | Directory-specific conventions |
| **Rules** | Session start (unscoped) or on file access (scoped) | Medium | Rules that only matter in one part of the codebase. **Add a `paths:` filter** so they load only when Claude is actually working there |
| **Skills** | Name and description at start, body on invocation | Low | Team procedures and knowledge: the release process, the incident runbook, how API docs are written. For a workflow with side effects, add `disable-model-invocation: true` so it runs only when you type the command yourself |
| **Subagents** | Name and description at start, body when called; only the final message returns | Low for the main context; its own requests still count toward usage | Side tasks where you only want the conclusion |
| **Hooks** | Fire on lifecycle events | Low (outside main context) | Zero-exception rules and deterministic automation: formatting, blocking edits to a directory. For real enforcement, use a `command`, `http` or `mcp_tool` hook; on most events, when the hook itself fails or times out the action still goes through, so set `onFailure: "block"` (2.1.295 or later; 2.1.328 or later on `mcp_tool` hooks) if it should be stopped then too. A hook that enforces a policy should exit with code 2: exit code 1 without valid JSON output is a non-blocking error |
| **Output styles** | Session start; still in effect after compaction | **High** | Tone, length, or format you want on every reply, or having Claude work in a role other than software engineer |
| **Appending the system prompt** | Passed as a CLI flag at startup | Moderate | Instructions in scripts and automation that need to sit at the system prompt level (`--append-system-prompt`) |

**What belongs in CLAUDE.md** (best practices, "Keep CLAUDE.md short"): how to confirm work in this repo — the exact test, type check, and lint commands, and how to run a single test file; places where the code is misleading — an old pattern that's everywhere but that new code must not copy, a directory that looks unused but isn't; decisions that aren't in the repo; anything you've already had to correct twice.

**How to write it** (Memory page): Claude treats CLAUDE.md as context, not enforced configuration, so how you write an instruction affects how reliably it is followed. Make instructions concrete enough to verify: write "Use 2-space indentation", not "Format code properly". If two instructions contradict each other, Claude may pick one arbitrarily, so remove outdated and conflicting ones from time to time. CLAUDE.md content is delivered as a user message after the system prompt, not as part of the system prompt.

**What does not**: anything Claude can work out by reading the code. The docs list describing architecture and file layout in CLAUDE.md among the old habits you can drop. Personal preferences go in `CLAUDE.local.md`, which you add to `.gitignore`. Take care when the repository uses `AGENTS.md` as its project instructions (Memory page): once there is a `CLAUDE.md` or `CLAUDE.local.md` in the working directory or above it, Claude by default reads the CLAUDE.md files only and no longer reads `AGENTS.md`; to have both apply, import it from CLAUDE.md.

**When one line keeps getting ignored**: adding IMPORTANT probably won't help (SKILL.md 3.3). Either the file is too long and the line gets lost, so shorten the file; or it is a rule that can't have exceptions, so make it a hook.

**Tools**: `/init` generates a starting version from the codebase, after which the work is mostly removing lines; `/doctor` suggests cutting what Claude can work out from the code; `/doctor prompt-audit` flags instructions that were written for older models, point at files that no longer exist, or contradict each other; in a session, `/context all` confirms the file was loaded.

**How to write a skill** (three-tier progressive disclosure, from Anthropic's Agent Skills article):

| Tier | Content | Loaded |
|---|---|---|
| Metadata | YAML frontmatter, only `name` and `description` | Preloaded into the system prompt at startup |
| Primary instructions | The `SKILL.md` body | When Claude judges the skill relevant |
| Bundled files | Files referenced from SKILL.md | Only when that specific scenario arises |

The CLAUDE.md rule applies to skills too: only write down what Claude can't find on its own. For the body, the Skills page says `State what to do rather than narrating how or why`, because once a skill loads it stays in context and every line is a recurring token cost; this points a different way from attaching a reason to each constraint in a prompt (SKILL.md 3.5), and for a skill body the Skills page is the one to follow. When you migrate to Fable 5.2, skills and agent files are also within what the Fable 5.2 page asks you to review (SKILL.md 3.13).

Two writing tips from the Claude Code docs that concern truncation: in the skill listing, the combined `description` and `when_to_use` text is cut off past 1,536 characters, so put the main use case first (Skills page); after compaction, large skill bodies that are re-injected get truncated to a per-skill cap that keeps the start of the file, so put the most important instructions near the top of `SKILL.md` (Context window page).

---

## Turning manual checks into verification loops

From Anthropic's "Building verification loops in Claude Code with skills" article. The test: any check the user keeps having to run by hand is a candidate for a verification loop, especially a deterministic rule that a generic linter won't catch; the article's example is `Reject any migration that drops a column without a backfill step`.

| Mode | Trigger | Best for |
|---|---|---|
| **Standalone** | Invoked deliberately | Cross-cutting checks that do not apply universally: security scans, accessibility audits, license-header verification across a repo |
| **Embedded** | Fires automatically inside the producing skill | Checks that belong to one specific task |
| **Chained** | One skill calls another on completion | End-to-end handoff; also how you add verification to a **skill you cannot modify** |
| **On every PR** | CI | Turns a personal habit into team infrastructure, removing dependence on author diligence |

Embedding only works on editable skills. Built-in or plugin-managed skills update automatically and would overwrite your change; for those, use chaining.

## Four kinds of loops

From Anthropic's "Getting started with loops" article.

| Type | Command | Best for |
|---|---|---|
| **Turn-based** | Manual, turn by turn | Short tasks |
| **Goal-based** | `/goal get the homepage Lighthouse score to 90 or above, stop after 5 tries` | Tasks with a **verifiable exit criterion** where one turn is not enough |
| **Time-based** | `/loop 5m check my PR, address review comments, and fix failing CI` | Recurring work, interfacing with external systems |
| **Proactive** | `/schedule every hour: check #project-feedback for bug reports` | Well-defined recurring streams: bug reports, issue triage, migrations |

Cost control: do deterministic work with scripts, match the interval to how often things actually change, and pilot before running at scale. In the article's words: `Your model and effort level choices are among the biggest levers on what a loop costs.` For proactive loops, the way it gives to manage usage is `Routing routines to smaller, faster models and using the most capable model for judgment calls`. The Claude Code best practices add that each `/loop` run is another turn in the same session, so don't leave one going in a long conversation.

## Five questions before an unattended run

Claude Code best practices, "Let Claude run without you". Before you let a task run on its own, go through these with that specific task in mind:

1. Does it know what done looks like? A goal condition, a spec file, or a failing test it has to turn green
2. Can it check its own work? The test suite, a `Stop` hook, some kind of review step
3. What is it allowed to touch? Permission rules, `dontAsk`, the sandbox, a worktree, the one branch it may push to
4. What stops it? `--max-turns`, `--max-budget-usd`, a spend limit
5. Where does the result go, and who signs off? A PR, a comment, or a summary, and then a person approving the merge, the deploy, or anything else that can't be taken back

A background session (started from agent view, `claude --bg` or `/bg`) that has changed code in a worktree Claude entered itself will by default commit without asking, push the branch when the repository has a remote, and open a draft PR when the task calls for it; it never pushes to `main` or `master`, force-pushes or merges. If the task, CLAUDE.md or memory says you handle committing or pushing yourself, your instruction takes precedence; a session that started inside an existing worktree, or that is not isolated, still asks before committing (Agent view page). So a prompt written for such a session should state the git end state.

The official reasoning: while you are watching, Claude missing some context doesn't matter much, because you notice within a message or two and tell it. In a run started before bed, nobody tells it, and you find out the next morning that it spent the whole night building on the wrong assumption.

## Old habits you can drop

Claude Code best practices, "What you can stop doing". When you review a user's Claude Code prompt or CLAUDE.md, check it against this table:

| Old habit | What the docs say now |
|---|---|
| Treating the context window as the main constraint and managing it aggressively | Most current models have a 1M-token window and auto-compaction runs before it fills, so running out is rare. `/clear` between tasks is still worth doing: a focused context gives better answers and costs less. The Model configuration page: on current models with a native 1M window, a session compacts near 400K tokens by default, or later in some cases (for example when each request carries more than about 180K tokens of system prompt, tools and instruction files, or on a Claude Code version before 2.1.334); `/autocompact 1M` opts back into the full 1M |
| Adding IMPORTANT or ALL CAPS to instructions it keeps missing | Current models follow a plainly worded line, and piling on emphasis mostly makes them over-apply the rule. Make a rule that can't have exceptions a hook or a deny rule; if the line is lost in a long file, shorten the file |
| Using subagents to protect the context window | Running out of context is rarely a problem anymore. Subagents still suit parallel work, keeping noisy output out of the way, and independent review, but each of those costs extra tokens |
| Delegating to a subagent for a better answer | Handing the same task to a subagent doesn't make the answer better. A fresh reviewer helps because it hasn't seen your reasoning, and that is a different thing |
| `think hard`, `think harder`, `be thorough` in the prompt | That is effort's job. These are ordinary prompt text. `ultrathink` still works: it asks for deeper reasoning on that one turn |
| Telling it to keep going, loop until done, don't be lazy | Current models usually carry an agreed task through without being told, and lines like that are more likely to cause over-work. Giving it a check to pass is different, and still worth doing. If a run really does stop early, say `continue`; for runs nobody is watching, enforce it with `/goal` or a `Stop` hook. When the target is Fable 5.2, also see what the Fable 5.2 page asks: when you tell it to keep going, say what you want it to do rather than send a bare continue (see "Say it all at once") |
| Describing architecture and file layout in CLAUDE.md | Claude reads the repo itself. Only write down what isn't in there |

## When a session doesn't go as expected

The diagnosis at the top of the Claude Code best practices, for when the user reports that a session did not go as expected:

| Symptom | Most likely cause | Section to read |
|---|---|---|
| It built something different from what you had in mind, or every session has to rediscover the same fact | It is missing information it can't get by reading the repo | Tell it only what it can't see |
| It said it was done, and it wasn't quite | It had no way to check its own work | First priority: give it a check it can run |
| It did something that must never happen in this repo, or skipped a step that must always happen | A prompt alone can't guarantee either | Deterministic and non-deterministic instructions |
| It got it right, but took more time, tokens, or permission prompts than the task was worth | A default doesn't fit | `/usage` to see where it went; SKILL.md section 2 |

Three controls inside a session ("Steer the session"): `Esc` stops it mid-action and keeps everything up to that point; `/rewind` rolls the code, the conversation, or both back to an earlier prompt; if you've corrected the same thing twice and it's still wrong, run `/clear` and fold what you learned into one new prompt — a third correction mostly adds to a conversation that already contains two failed attempts.
