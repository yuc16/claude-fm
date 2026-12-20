---
title: 'Anthropic Economic Index data release: December 2026'
url: https://www.anthropic.com/research/economic-index-data-release-december-2026
source: research
published: '2026-12-15'
fetched: 2026-12-20 12:40
---

We launched the Anthropic Economic Index in February 2025 to help us understand how AI is changing the economy. The Index tracks how people and businesses use Claude across occupations, industries, and geographies. We publish the underlying data so researchers and policymakers can build on our findings.

**Starting with this release, we’ll publish Anthropic Economic Index data monthly. **Improvements to the systems behind the Index now let us track usage changes in near-real time, so we can share fresher data more often. We’ll continue to publish full Anthropic Economic Index reports periodically.

This release covers data through October 2026, with standardized monthly datasets for Chat and Cowork, the first-party (1P) API, and Claude Code. For Chat, we provide monthly time series data going back to April 2024. Data for 1P API and Claude Code starts in April 2026.

## What’s changing

**Data will be released monthly.** We will publish monthly data about 45 days after the month ends. You can download the datasets and their documentation from Hugging Face or the Economic Index website, where you can also review how the data changes over time.

**Past data may be revised, and each revision will be documented.** As we improve how we classify usage, we may update past data. Each new version will come with a changelog.

## A note on comparing new and past reports

We rebuilt our data pipelines to support publishing data more frequently, as described in the appendix to our previous report. As a result, some metrics may differ from figures published in past reports. There are four main differences:

- **Sampling:**Past reports drew a sample from about one week. We now sample a fixed number of conversations each hour for each product and aggregate them by month.
- **Classification:**- Past reports each used the latest Claude Sonnet model available at the time of classification. This release uses Sonnet 4.6 to classify data from every month. We plan to move to newer models over time, with each change and its effects on the data documented in the changelog.
- The classifiers now see more of each transcript, including the start of the conversation. This is where the main user request is typically made, giving classifiers more context on the task’s intent.
- We now use newer versions of the O*NET database and the Standard Occupational Classification (SOC). The classifier follows O*NET’s own hierarchy, which lets us publish broader categories (generalized, intermediate, and detailed work activities) alongside individual tasks for economic analysis.

- **Filtering:**Over time, we’ve updated how we exclude traffic that may violate our usage policy. We now apply the same rules across the full history.
- **Geography:**We’re using a newer version of the location database to assign conversations to countries and subregions.

With these changes, this release’s data should be treated as a fresh baseline rather than a continuation of earlier reports. To look at trends over time, it’s best to compare months within this series, rather than against figures from past reports.

## How has Claude usage changed over time?

Four patterns stand out in the new data.

**Usage of Claude has spread to a broader range of tasks, as measured by conversation share**. In October 2024, the most common 1% of tasks accounted for about 32% of conversations. Two years later, the most common 1% accounted for only 26%. Over the same period, the share accounted for by the most common 10% of tasks fell from 79% to 68%. Since October 2025, more than 200 tasks have gone from little or no measurable share of conversations to a steady one. These tasks include editing photos, maintaining client databases, and checking source documents against data for errors (Figure 1).

**Claude is used for a growing share of a given occupation’s tasks**. We measure the share of occupations in which at least 25% of tasks have appeared in Chat and Cowork conversations at any point since April 2024. That share more than doubled, from 4.6% in April 2024 to 10.5% in October 2026 (Figure 2). Counting only the tasks seen in a given month, it rose from 4.6% to 7.7%. This trend holds when we exclude Computer and Mathematical occupations, where programming tasks have declined as more coding work moves to Claude Code. Since May 2026, jobs in mechanical engineering, computer hardware engineering, and film and video editing have crossed into 25% coverage or more.

**Usage gaps between countries narrowed slightly, even as income became a better predictor of use**. The relationship between income and the Anthropic AI Usage Index (AUI), which measures a country’s share of Claude usage relative to its share of the working-age population, has held steady since late 2024, with usage rising about 0.7% for each 1% increase in income. Countries now follow this pattern more closely: differences in income explained 66% of the variation in usage in October 2024 and 85% in October 2026 (Figure 3).

**The distribution of artifacts people produce differs by product and is shifting over time**. Claude Code is increasingly used for more than writing code. The share of sessions related to fixing, building, or configuring software fell from 56% in May 2026 to 45% in October, while the share producing documents, reports, and analysis rose from 19% to 23% over the same period (Figure 4).

## Looking ahead

Claude usage across countries increasingly tracks income, rather than where or how it was first adopted, and continues to spread across tasks and occupations. It remains concentrated in a small share of tasks and in the kinds of artifacts each product is used to produce. Future releases will track how these patterns evolve, and highlight new ones as they emerge.
