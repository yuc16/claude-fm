---
title: Unhobbling agent harnesses
url: https://claude.dev/blog/unhobbling-agent-harnesses/
source: blog
published: '2026-12-08'
fetched: 2026-12-13 18:09
---

Playbooks# Unhobbling agent harnesses

Common anti-patterns to avoid.

Agent harnesses need to balance *adding structure* with *getting out of Claude’s way*.

Harness engineering often involves *adding structure*, such as prescriptive instructions, to patch model limitations or fix observed agent failures. But, as Claude gets more capable, it’s important to *get out of Claude’s way* by removing structure that is no longer helpful (Figure 1).

This article identifies several harness anti-patterns that hobble frontier models. We also share two commands, harness-audit and prompt-audit, in the claude-api skill to help you find and fix them.

Claude has gotten better at checking its work and longer-horizon tasks, which has turned yesterday’s best practices into today’s anti-patterns. The patches below now often add cost without adding any performance gains.

Earlier Claude models would call work completed without checking it. To address this, harnesses added structure in the form of prescriptive instructions like “double-check your work.”

More advanced models, starting with the Opus 5 release, began to check their own work without being asked. We now recommend in our documentation to remove these types of verification ritual instructions.

To demonstrate the negative effects, we used a verification ritual on a toy support-desk benchmark. When we injected a ritual telling Claude Opus 5.5 to look an order up again after any refund or escalation, we saw cost increase ~23% due to unnecessary lookups without any gain in performance (Figure 2).

Earlier Claude models were less reliable at long-horizon tasks. This could be mitigated with harnesses that added structure such as prompting Claude to review *intermediate* actions or work stages to steer its next decision. For example, when building a game maker with Claude Opus 4.5, we added an evaluator agent to test the app after each build stage.

With Claude Opus 4.6, we moved this evaluator from the intermediate build stages to a single work completion check of the final application. Now you can use harness features, such as `/goal` in Claude Code and dynamic workflows in Claude Managed Agents (beta), to do those final completion checks.

On our support-desk benchmark, a reviewer that checks every tool call raised cost per ticket by ~89% and didn’t improve accuracy (Figure 3).

Before built-in thinking, Claude could only reason in its visible output. Harnesses added structure that told Claude to think out loud or brainstorm in specific `<brainstorm>` tags. Later, harnesses also could use dedicated “think” tools to enable thinking between tool calls.

Starting with Claude 4 models, interleaved thinking let Claude reason between tool calls natively, and dedicated think tools became unnecessary in most cases. With Opus 5.5, instructions that ask Claude to write out its reasoning may even cause a request to be declined.

Structure can prescribe how Claude solves a problem, but now Claude can often find a better solution on its own (Figure 4).

Earlier Claude models often needed guidance on how to do a task. Harnesses added this structure in code, such as a workflow with a fixed order of steps, or as rules. In our game maker, Claude Opus 4.5 needed long builds split into sprints to stay coherent, and Claude Code used rules to prevent mistakes such as deleting files.

For models like Claude Opus 5 and Claude Fable 5, Claude Code removed over 80% of its system prompt, including many fixed rules, with no measurable loss on coding evaluations. The change moved judgment from the prompt to Claude.

For example, the old Claude Code system prompt told Claude to avoid comments by default. That rule was decided in advance, so it could be wrong for a codebase with detailed docstrings. The prompt that replaced it told Claude to match the surrounding code’s “comment density, naming, and idiom,” so Claude decided based on the codebase context.

Our formalizations of Fermat’s Last Theorem (FLT) show a similar shift. In our first formalization, agents lost track of the project in several early attempts. We added structure by switching to Prove2Me, a platform that organized how agents split and tracked the work. An internal research model roughly comparable to Claude Fable 5.1 then completed the proof. In a later run, we replaced Prove2Me with general tools, like git and a SQL database. An early version of Fable 5.2 chose how to coordinate the team (Figure 5). Starting with parts of the earlier proof, the team finished faster and used one-third of the output tokens.

Tools shape how Claude solves a problem by determining which actions it can take. Narrow tools can help less capable models by making a specific action easy to find and use. For example, a messaging tool gives agents a clear way to communicate.

But as Claude gets more capable, a narrow tool can become a ceiling because its author decides in advance what it can do. More capable models can make better use of general tools, which often pair a simple interface Claude understands well with a wide range of uses.

In our FLT work, we gave agents a shared SQL database instead of a messaging tool. Claude created database tables for announcements, assignments, notes, subtasks, and finished work (Figure 5).

Harnesses can also shape how Claude solves problems by dividing the work. With earlier models, harnesses sometimes added structure that split context across pre-defined sub-agent roles and enforced sub-agent delegation decisions.

Claude has gotten better at context management and delegates to sub-agents without being told. Across several enterprise deployments, we found that a single agent using skills to manage its context often outperformed a pre-defined team of specialist sub-agents.

On our support-desk benchmark, requiring Claude to send fact-finding to a specialist, rather than just making one available, raised cost per ticket by ~55%. The specialist ran its own lookups, and Claude often looked up the same order anyway (Figure 6).

To decide how to solve a problem, Claude often benefits from knowing how much time it has, how much it can spend, and how hard to work. Harnesses can hide or distort these signals (Figure 7).

Harnesses can add structure that limits Claude’s work output, such as a fixed token budget. Token use varies by model and a budget sized for one model may be too small for another.

For example, thinking, which can increase output tokens per request, was off by default with Claude Opus 4.8 and earlier Opus models. With Opus 5.5, it’s always on.

When a budget is too small for the task, Claude may stop before the work is done. On our support-desk benchmark, we gave Claude a 6,000-token budget for a shift of 12 tickets and showed it a countdown.

Nothing enforced the limit, but as the countdown ran low, Claude stopped and wrote hand-off notes that nothing picked up. It resolved only 41% of the last five tickets in each shift, compared with 100% for a 40,000-token budget (Figure 8).

Harnesses can add structure that limits how long Claude can work, such as a timeout. Without a clock that shows elapsed time against that limit, Claude can misjudge how long it has worked. It may start work it can’t finish before the timeout, or stop when it still has time to check its work.

Opus 5.5 is highly responsive to elapsed time when a harness shows it. This is useful for managing sub-agents, where Claude has to make decisions about how to use its allotted time. With a time budget, Claude can pace its work and keep more sub-agents working in parallel to finish sooner.

Earlier models were less responsive to instructions. Harnesses added structure to elicit effort from Claude, including instruction boosters like IMPORTANT, MUST, or CRITICAL.

Claude has since become more responsive to the system prompt, and you can use the effort parameter to control how much work it does. Boosters are now a secondary, uncalibrated effort signal. In our support-desk benchmark, “be extra careful on every ticket” added a check of the customer’s refund history on refund tickets, raising cost about 11% (Figure 9).

Here is our current guidance for how to resolve and avoid these anti-patterns.

**Verification**

- Run checks on finished work against clear completion criteria.
- Send specific verification failures back to Claude, and limit retries.
- Avoid redundant verification instructions or intermediate quality review steps.

**Effort**

- Control how hard Claude works with effort.
- Avoid boosters (IMPORTANT, MUST, CRITICAL) and scripted reasoning.
- If work looks shallow, try higher effort before adding instructions.

**Process guidance**

- Give Claude the goal, the reasons behind it, and completion criteria.
- Avoid prescribing steps unless their order or completeness matters.
- Remove outdated rules.
- For the rules you keep, say when they apply and why.

**Tool design**

- Give Claude general tools with simple interfaces (e.g., shell or SQL).
- Avoid overlapping, single-purpose tools.
- Keep narrow tools that enforce a boundary or that testing shows are useful.

**Multi-agent**

- Tell Claude when sub-agent delegation is worthwhile.
- Avoid mandatory delegation.
- Let Claude divide work by the context each part needs.
- Avoid fixed sub-agent roles (e.g., roles that mirror your org chart).

**Resource signals and persistence**

- Show Claude the real time and token limits it should plan around.
- Say whether to finish quickly or use the resources available.
- If Claude stops early, name the kinds of stops to avoid, but keep required approvals.
- Avoid resource limits that are too small for the task, but keep hard limits as backstops.

We also capture this guidance in a skill that can be run in Claude Code. To audit your Claude Code instructions, such as `CLAUDE.md` and skills, update in your terminal, run this in a session:

CODEText

```
$ claude update
$ claude
> /doctor prompt-audit
```
For custom harnesses built on Claude Platform, run the following commands in your agent’s working directory to check prompts, tool descriptions, or skills:

CODEText

```
$ claude update
$ claude
> /claude-api prompt-audit
```
You can also check the harness code itself for anti-patterns:

CODEText

`> /claude-api harness-audit`We planted eight anti-patterns in our support-desk benchmark one at a time and ran the matching audit on each. On average, the audit commands reduced cost per ticket by about 23% (Figure 10). We planted these patterns ourselves, so treat this as illustrative.

We’ve found these guidelines to be generally useful, but they may not apply to every harness. To measure the effect on your own harness, run evals before and after applying the audits’ suggested changes, and compare score and cost. To find problems with your harness outside the scope of the guidance here, let Claude tell you.

In unattended runs, give Claude a tool to report problems with its task or environment, such as a missing file, a credential that doesn’t work, or a tool that fails without an error. These reports can reveal harness problems you might otherwise miss. `/claude-api harness-audit` suggests adding this tool to unattended harnesses that don’t have one. If your project keeps the reports, the audit uses them as evidence.

Over time, this guidance and the “goldilocks” zone of harness structure change as Claude gets more capable. These commands are updated to capture our best, current guidance, so you can continue to use these commands to calibrate your prompts and harnesses to Claude’s capabilities.

Related posts

Dec 08, 2026Our PRs doubled every 45 days. Here's how code review kept up.13 minutesNov 24, 2026A practical guide to shipping with Claude Code16 minutesNov 17, 2026Using a "chaos loop" to harden the Claude Docs launch: 60 server errors across billions of requests9 minutesNov 16, 2026How the Claude Code team thinks about verification10 minutesNov 09, 2026Safely scaling multi-agent teams with Claude Fable 5.212 minutes

LOAD MORE
