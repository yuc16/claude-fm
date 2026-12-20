---
title: How the Claude Code team uses Artifacts
url: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts
source: blog
published: '2026-12-16'
fetched: 2026-12-20 13:48
---

# How the Claude Code team uses Artifacts

*Some artifacts serve a purpose for a short period of time, others become lasting tools a team comes back to. This is how the Claude Code team tells them apart and keeps the lasting ones up to date.*

In October, the Claude Code team created and shared a "Project Tracker" artifact that held the team's overarching goals, milestones, owners, and rules. That same day, we asked Claude for another artifact, a meeting brief to help us prepare for the first phase of the project. We haven't opened the meeting brief since the meeting, but we continue to update and reference the tracker. It's a living source of truth.

Before Claude builds an artifact for us, we ask how long it will stay relevant. A living artifact, one a team depends on, needs an owner and upkeep, which we often delegate to Claude through a routine (a task Claude runs on a schedule). An ephemeral artifact, which nobody will open next week, doesn't need that level of attention.

This post covers the two kinds of artifacts our teams make, examples of each, how routines and live data keep living artifacts current, and what to save from ephemeral ones before you discard them.

## Ask how long an artifact will stay relevant

An artifact (opens in new tab) is anything Claude makes for you. It can be a document, a dashboard, a prototype, or a small interactive tool. While there are many different types of artifacts you can create, we find that they typically fall into two buckets:

- **Ephemeral artifacts**are useful for a short period of time, not maintained, disregarded as time marches forward.
- **Living artifacts**provide lasting value over long periods of time, are frequently maintained or connected to live data, and are referenced or viewed often.

To quickly identify which bucket an artifact falls into, simply ask "How long will this artifact remain relevant?"

We make plenty of both kinds of artifacts, and sometimes they start as one kind and drift into the other. The table below shows where they differ:

| Ephemeral | Living | |
|---|---|---|
| Job | Supports one moment, like a meeting or review | Supports ongoing work, like a project or a product launch | 
| Who opens it | You and a few others, for that point in time | Someone comes back on an ongoing basis, even if only you | 
| Data | A snapshot | Live through Claude Data or refreshed by a routine, with the last refresh time shown | 
| Upkeep | None | A named owner, or a routine | 
| Ends when | Someone has acted on it | The initiative the artifact was supporting ends | 
| Examples | Meeting brief or page, rollout timeline, review brief, mockup | Program or project tracker, standing dashboard, reference page |

## Ephemeral artifacts serve a short-term purpose

We create ephemeral artifacts for a single, typically short-lived purpose, like testing a hypothesis or briefing a reviewer. Here are a few examples:

### Testing a hypothesis

One engineer on our team wanted to see where time goes when products are rolling out. Claude built a timeline artifact to help them visualize that. Some bars ran much longer than others, which led the engineer to hypothesize, but when they asked Claude to check their hypothesis, it turned out to be false.

The artifact got one refresh when Claude checked the hypothesis and that was it.

### A temporary catch-all

In October, we hosted some members of the Claude Code community at our office. We wanted to hear from our users directly on how they were leveraging Claude Code and in what ways that the product could improve. When the guests provided feedback, we had Claude add it to one artifact. By the end of the night, it was all in one place, organized by category, so we could identify the common themes and start acting on them.

We do the same with whiteboards in Claude Meetings (beta). When we join a call with Claude, we ask it to start a whiteboard so that we can visualize the discussion we're having and track our collective thoughts. Often the whiteboard becomes raw input for another working session, and we discard it once it's been processed.

### Review briefs

Sometimes we have Claude build an artifact that explains a batch of changes posted for review. It introduces those changes from first principles, for a reviewer who often has little or no context. Once that batch merges, the artifact is discarded.

### Midputs, between an input and output

Our user research (UXR) team calls the half-finished work Claude makes between the inputs and the outputs "midputs."

In software development, the input is often an idea or hypothesis, the midput is a prototype artifact, and the output is a formal CR, assuming the prototype holds up.

Before building something with a lot of open design choices, an engineer on our team asked Claude to put every design decision on one artifact. Each had a description, a diagram, an example, and Claude's recommendation with supporting evidence.

The next morning that engineer submitted their picks, overruled Claude on a couple, and Claude started building it in the repo. The midput had done its job and the engineer liked the format enough to have Claude save it as a skill they could rerun later.

## Living artifacts give people a reason to come back

Some artifacts remain useful for as long as the work they support. Each example below stays current through a routine or live data from connectors.

### An up-to-date document

When the team discusses where a project or program stands, they point to its tracker. They refer to action items by number and link back to it in every weekly recap. Routines in Claude Tag keep it up to date and we log each change, so we have a history of how things shift over time.

### A standing dashboard

When we launch a product, our Data Science team creates a dashboard artifact with Claude Data. The dashboard pulls live data through connectors, so we can track KPIs and trend lines. This dashboard artifact becomes the team's reference for what it knows about the product, and we keep coming back to it. When we want to track another metric, we ask Claude to add it.

### A personal review queue

One of our engineers who reviews a lot of critical changes keeps an artifact that lists every change waiting for their review. The artifact shows each change's before-and-after states, including small videos of the UX flows. Claude keeps it current with scheduled tasks (formerly routines, in research preview).

### Keeping a living artifact current

- **One link.**Each published update (opens in new tab) becomes a new version at the same URL, and a fresh session can update an existing artifact.
- **Live data.**An artifact can call connectors (opens in new tab) each time someone visits it. By default, these calls use each viewer's own connectors, not the publisher's.
- **Stored data.**Artifacts can save information between visits (opens in new tab), either personal to each viewer or shared across teammates. Storage is capped at 100MB by default. If you need more room, we encourage you to use a separate backend and expose it through a connector.
- **A scheduled task (formerly routine).**You can point a scheduled task (opens in new tab) at an artifact you've already published to keep it up to date. Run the routine in the cloud (opens in new tab) so it keeps running when the owner's laptop is closed.

Most of these work in both Claude Code and the Claude app on web and desktop, on paid plans.

## Before you discard an ephemeral artifact, save the prompt or layout

In several of the examples we listed above, the artifacts had a limited shelf life, but we kept parts of them to reuse in the future.

The engineer who had Claude put every design decision on one artifact (see "Midputs") kept the format as a skill they can rerun. A user researcher built an artifact to explore free-text survey answers. It started as a snapshot, but the topic list and filters were worth keeping, so the next day they moved into the team's permanent research tool.

Before you let an ephemeral artifact go, check whether the prompt or the layout are worth keeping.

## Getting started

To make an artifact, ask Claude for one and describe what you want to see. Once you get the first version, you can ask for changes in plain language.

If you've never made one, start here:

`Make an artifact that shows [what you want to see].`Living artifacts also need upkeep. You can set that up in two ways:

- **Connectors**bring in live data (opens in new tab) each time someone opens the artifact.
- **Scheduled tasks**have Claude update the artifact (opens in new tab) on a cadence.

Asking for a living artifact looks like this:

`Make an artifact my team can use daily. Pull live data from [connector], and show when the data was last refreshed.`If your team makes artifacts, tell us which ones you kept or threw away, and what we can do to make artifacts better for you and your team.

*With thanks to Erik Olesund, Jane Leibrock, Celeste Ridlen, JB Lau, Euan Lau, and Lily Zhao for letting me describe their work, and to Aleksandra Todorova, Addy Osmani, and Lydia Hallie for their reviews.*

*All images in this blog are illustrative only and do not contain real data or information.*
