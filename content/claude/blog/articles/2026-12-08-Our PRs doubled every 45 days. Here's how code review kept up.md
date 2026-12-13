---
title: Our PRs doubled every 45 days. Here's how code review kept up.
url: https://claude.dev/blog/our-prs-doubled-every-45-days/
source: blog
published: '2026-12-08'
fetched: 2026-12-13 18:00
---

Engineering# Our PRs doubled every 45 days. Here's how code review kept up.

From June to October, across the Claude Code CLI and the Claude web, desktop, and mobile apps, the rate at which we revert changes went down by about two thirds, while we landed more than seven times as many changes.

We were opening PRs faster than we could clear them. Changes were piling up.

We saw people develop one of two patterns to address this challenge:

- **Some teams started stamping changes for each other.**We had stamp channels on Slack, where people would post their PRs and unblock each other.
- **Other teams held the line on review**. They had weeks of backlog, and it wasn't sustainable.

This is not a problem unique to Anthropic. Our customers have been running into it, even with AI code review in place.

A Harvard study of 655 firms found that coding agents raised the number of pull requests while the time from submission to approval went up. And 79% of those firms had already adopted AI code review tools.

In my experience, adding an AI reviewer alone is not enough. If a person still has to approve every change, people are still the limit.

PRs for Claude Code and the Claude apps were doubling roughly every 45 days. At that rate, any approach that relies on humans looking at everything will not keep up.

In October, we shared how the Claude Code team does code review. This is the next chapter: how we decide which changes need a human, what worked, and what did not.

The first thing we wanted was a way to control the PR approval policy automatically.

Having humans look at every change was not sustainable. But we also did not feel that we were ready to have no humans look at the code at all. We were worried about our outcomes. What would this change mean for reliability? For the quality of the product? For user satisfaction? For performance?

We had previously built a collection of GitHub workflows and bots, each looking at a different aspect of the PR. But we realized the interaction between them was making it harder for our engineers to know what was happening, and for central DevEx teams to know which areas needed attention.

So we needed a policy that was adaptable and could let us extract signal from noise.

What we ended up creating became Claude Approvals, now in beta. It is a deterministic system that runs a certain set of checks on every change and defines who should approve it. That could be a human approval, code review, or any other signal we care about.

The part that matters is that it is fine-grained. Instead of just saying “this file is sensitive,” we can talk about what kind of changes are allowed to be made to this file. We built classifiers to detect specific changes, and then applied an approval policy on top.

One of the common problems we had early on with this is that the same PR would go through multiple iterations of review, which meant a person would have to approve the same PR multiple times.

So we made it simpler. Claude Approvals can detect whether the intent or the shape of the PR has changed enough to require a reapproval, rather than blindly asking for one after every push.

That has improved the quality of life of our engineers significantly. You can approve a PR, leave a comment with the changes you want, and trust that the PR will land without you having to take another look, as long as the changes that follow stay within your comments and do not add risk or scope.

Once we had that in place, we started trying to identify what is a safe change and what is not.

We originally looked at code review comments. That did not turn out to be useful because code review comments can be subjective. They also tend to not be consistent or exhaustive, so it is hard to build an eval on top of them.

What we did instead is look at outcomes: issues that had user impact. The nice quality of these is that they usually have a single source of truth. We can tell whether a change was safe or not.

So we went through all of our activity over the last 12 months and collected:

- **Incidents.**Every incident that impacted users, tracked down to the changes that caused it.
- **Public issues.**What users reported on GitHub that was trending, or got reactions from multiple users.
- **Reverts.**All of them.
- **Fix-forwards.**Changes that fixed regressions we had introduced.
- **App-specific signals.**For the Claude Code CLI we have a canary release. Every time we failed to promote a canary to stable, we took that as a data point and looked at the changes that blocked it.

Once we had this data set, we started building our eval to test whether our pipeline was catching the right things or not.

With our eval set in hand, we wanted code review to catch the majority of these issues. If it was green on a PR, we wanted to be confident there was a high probability that the PR was bug free.

So we built Code Review and optimized it on that data set. We also built other public data sets, and tested against the benchmarks that are available in the industry. By the end of September, Code Review was catching close to 80% of the real incidents in our eval.

The other thing we worked on is how many rounds of review and fixes a PR goes through before it can land. We spent a lot of time on that, and our October post covers a lot of it.

This was a two-way street. We changed our coding standards to be more clear about what we expect to help Claude get it right the first time, and we optimized the reviewer to give fewer, more useful comments.

The changes to the reviewer are part of the product. For example, Code Review skips drafts by default. It also gives feedback on the pattern, instead of on every instance of it. We also had Code Review focus on important issues rather than nits or pre-existing issues. And later rounds focus on the new changes, without reopening findings that were already closed.

With fewer rounds, our engineers do not have to babysit a PR, or keep checking on what is blocking it. Ultimately, they wait less for a PR to land.

Once we had metrics that convinced us Code Review was a good building block, the next question was: which changes are safe for us to land without additional humans looking at them, and which are not?

Some background to keep in mind: we run an additional security scan on changes, which captures some of the deeper issues that are not typically caught by our bug finder. We also built a set of classifiers that identify the risk and the scope of impact of any change.

Our first attempt was too complicated. We had a multi-vector decision tree. It looked at which files were risky, a general risk analysis, the change itself, the size of the change, and tried to use all of these to lead to a decision. The recall was fine. The problem was the precision: we were flagging too many safe changes as issues. It was too strict.

What worked best, interestingly, was a much simpler solution. We describe our system: what kind of product it is, where the risks are, and where we feel the cost of fixing is high. And then we had a classifier ask the model to help us figure out if this change needs additional human input or not.

Because we tuned and tested our classifiers on historic data, with a set held out, we had a lot of confidence before enabling any of this in production. We could run the same classifier on the PRs from the last year, and the output was a good indicator of what it would do.

That allowed us to split changes into two sets, high risk and lower risk.

For the lower risk ones we relied on our signals. If they are green, the change goes in with one human in the loop, which means it has been looked at by just one person. Usually that is the person who instructed Claude to build the change in the first place. Once all the signals are green, they look at the code, decide that it is safe to land, and click merge.

We kept the other parts of the code so changes require two humans in the loop.

The next step was: how can we get review down to zero human approvals for the majority of the code? We started looking at where we were requiring human approvals, and why. Why did we have these risk levels?

Some of it made sense. Some risks are inherent because of the scope of impact: anything that has to do with billing, handling user data, security, logging in, or managing credentials.

Some of it is also compliance. Like many of our customers, we have industry regulations we must follow, and some paths always need a person.

Our observation was that the vast majority of changes do not touch these parts. So we focused on everything else, and set out on a path to minimize human review time without raising the incident rate.

Where the risk was low, we allowed it, **while still having a monitor that goes off whenever our target metrics go off the rails.** Where we couldn't make that decision, it got us to look at the design of the system. Why is this change riskier than we thought? Usually it meant that our design needed to be revisited.

An example is the Claude Code CLI startup sequence. The cost of recovering from a crash on startup, before auto-update kicks in, is significantly higher than recovering from a bug later on.

But loading most of our components in the startup path made other code risky too. Every exception in most of your code can result in a crash on startup.

So the solution is to revisit the startup path, tie it down to the smallest set of pieces that are required to start the application, and handle exceptions normally after that. We embarked on some of these design changes, and that allowed us to isolate the risk into significantly smaller components.

The other part that was helpful in getting us to more automated approvals was gaining user trust. Once we enabled Claude Approvals to allow PRs with zero human approvals, we still saw people requesting code reviews, and blocking their own changes until someone had reviewed them. What we learned is that the tools to enable the policy were only part of the puzzle.

The rest was the team building trust in the system, and that took time. The next section on the outer loop explains how we built that trust.

By early November, 96% of our changes across our web and desktop, mobile and CLI repos went in with one human or fewer, and about a third went in with no human review at all, where policy allows.

The most important questions in all of this are: how do we make sure that we are not causing degradation in quality, reliability, and user satisfaction? And how does that work over time?

So we built a loop on top of our loop, as you can see below.

Every day we look at data we care about: reliability, incidents, bugs, reverts, all of the outcomes I mentioned earlier. We use that data to guide our classifiers that decide what changes are safe to land without additional human oversight and what is not, and we keep iterating on them.

We have established eval baselines that tell us when there is a problem. When there is, we go look at the problem and update our classifiers.

**From June to October, the rate at which we revert changes went down by about two thirds, while we landed more than seven times as many changes.**

Over the last three months, availability of the Claude chat API went from 99.76% to 99.988%, and the Claude Code API from 99.82% to 99.985%. A lot of work from a lot of teams went into that, but the key point is that landing more changes did not get in the way of that work.

The outer loop is what allowed us to maintain the invariants around quality and user experience while we were optimizing our internal pipeline. It is also what built trust with our internal users.

We started with a single policy and a single set of classifiers that covered our web and desktop, mobile and CLI repos. Then we discovered that cross-cutting risk classification does not work, especially when the product is different, e.g. a CLI or a desktop app, an API or a backend service. It is either too strict or too loose.

So we changed it. Now we have a default policy that covers most of our code. Projects and teams then override some of these risk classifications, based on what they ship and how they ship it. And since our central policy is still in place, we can ensure that changes to a policy or a classifier follow the same process across all projects.

Having a system that lets us quickly define policies, per folder, per product, or for the whole org, was a great boon. It let teams build their own insights into their systems and decide their own policies.

We have seen people build custom classifiers for:

- **Risk.**How bad could it be if this change is wrong?
- **Architecture.**What are the invariants that this system, or this part of it, needs to maintain?
- **Decisions.**Is there a decision being made in this PR that needs a human?
- **Break glass.**Is this PR part of an ongoing incident response? If so, we can relax some of the rules that apply before landing.

It also lets us federate. Claude Approvals supports nested policy files, so there is no single policy that everybody has to abide by, but there is an existing default top-level policy.

Our security team uses a variation of this that allows them to set Approval policies to get large swath of vulnerability fixes in quickly.

This is helpful because without a way to quickly review and merge fixes, those fixes can stack up, and our engineering teams can get bogged down processing them.

Getting a PR approved is not the end of the process of course. The next step is to get from approval to merge.

For that, we built a tool we call PR Steward, now in beta. Its job is to get a PR ready to land without a human having to babysit it.

If there is a merge conflict, it works on it for you. If a test failed, it works on it for you. It is designed not to approve or merge anything itself.

It also coordinates around main. If main happens to be broken by a change, it waits until main is fixed and then updates the rest of the branches, instead of every branch trying to figure out how to fix it.

And landing is only half of the story. Keeping main healthy and getting tens of thousands of changes a week out to production pushed us to optimize our land and release flows too. That is a big story by itself, and we will share how we did it in a follow-up post.

People trust the system to land changes, and they are involved when they have to do actual code review. Questions like: is this the right problem to solve? Is this the right approach? What are the constraints and the trade-offs?

They do not have to go ask for code reviews, argue for some of these reviews, babysit the fixes until they are done, and keep waiting until tests are green to land. A lot of that process is now managed for them, when it is safe and when it makes sense.

Here is what that looks like for claude.ai on the web:

| Median time | About three months ago | Early November | 
|---|---|---|
| Waiting for approval | 5 hours | 2 hours | 
| Landing to production | 11 hours | 4 hours | 
| First push to production | 21 hours | 8 hours |

Approvals is one part of that. Continuous deployment and faster, more reliable review are in there too.

We achieved these results in part by taking an empirical approach to the developer experience. We looked at the problem in terms of outcomes, and in terms of numbers.

We are not trusting any single piece of the system to do everything, or to just work. We built confidence in these pieces by testing them through evals and tuning them against historic data. And then we make sure that every part has some sort of guard around it, so that we know the whole system is moving in the right direction.

Related posts

Dec 08, 2026Unhobbling agent harnesses8 minutesNov 24, 2026A practical guide to shipping with Claude Code16 minutesNov 17, 2026Using a "chaos loop" to harden the Claude Docs launch: 60 server errors across billions of requests9 minutesNov 16, 2026How the Claude Code team thinks about verification10 minutesNov 09, 2026Safely scaling multi-agent teams with Claude Fable 5.212 minutes

LOAD MORE
