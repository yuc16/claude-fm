---
title: Updating the alignment and AI R&D risk assessments from our August Risk Report
url: https://www.anthropic.com/news/risk-report-updates
source: news
published: '2026-12-10'
fetched: 2026-12-13 18:20
---

In August 2026, we published our most recent Risk Report, a regular assessment of the level of catastrophic risk our AI systems pose and what we’re doing to reduce it.

Today, we’re publishing two updates to that report to reflect how our newest internal models have changed our assessment of catastrophic risk from both misalignment and automated AI research and development (AI R&D).1

**Alignment.** Our latest assessment is that catastrophic risk from misalignment is “low” but has increased since August. In August, we thought the evidence suggested “very low” risk, although we rated it “low” as a precaution while we analyzed several cybersecurity evaluation incidents. This update is not based on any internal incident or specific observation about alignment-related behavior. Rather, our current best model (referred to as “Model 7” in our updates) is substantially more capable than the models covered by our August Risk Report, which makes it inherently harder than before to be confident in our assessments.

In all, our evidence leaves room for a wide range of views about risk, and, as a result, our new assessment partly relies on subjective judgments. Our update details how we’re improving our evaluations and mitigations to address this. We also describe some of that work below.

Read the Alignment Risk Update here.

**Automated R&D.** In our August Risk Report, we assessed the catastrophic risk from automating AI R&D—using AI models to train their successors—to be “low.” We now assess the risk to be “uncertain,” by which we mean that we can no longer *confidently* say that the risk is low, although we think calling it “medium” or “high” would be an overstatement.

A central reason for the change in our risk assessment is security. Although the steps we’ve been taking have improved the strength of our security (see below), as we said in August, we don’t think any frontier model developer currently has strong enough security measures to stop the most sophisticated, well-resourced threat actors from stealing model weights or other key assets.

We have not fully automated AI R&D—that is, we have not reached a stage where models successfully build their successors entirely from scratch. We have, however, started to see some cases where models develop an improvement on their own from start to finish that’s good enough to be used directly in production. Without deliberate efforts to pace capability improvements, AI development could accelerate much further, which could increase a broad range of risks.

Read the AI R&D Risk Update here.

### Our risk mitigations

Our AI R&D Risk Update describes two efforts we’re focused on to mitigate risks: pacing the development of our frontier AI models (including those we deploy internally), and investing more resources in safety and security.

**Pacing AI development.** As our CEO, Dario Amodei, wrote in a recent essay, we’ve delayed pretraining for our next frontier model until January while we improve the security guarding its model weights and the quality of its alignment, and we’ll delay it further if we aren’t satisfied with our progress. We have not paused smaller-scale R&D, experimental pretraining runs, and post-training of existing base models. We expect that smaller-scale R&D in particular will help us make up some—but not all—of the time we lost by delaying pretraining.

We’re also experimenting with a 14-day waiting period before we use new frontier models for capabilities research. This measure was not in effect for the models described in our Risk Updates and may be revised.

**Improving safety and security.** We’re currently investing more resources in the following areas:

- **Risk assessments:**We wrote a risk assessment before both the reinforcement learning (RL) stage of training and the internal deployment of Model 7. For future frontier models, these will expand to include assessments before pretraining and external deployment. The Responsible Scaling Officer’s approval of these assessments is currently required to proceed with each substantially more powerful training run or deployment.
- **Model-weight security:**We’ve developed highly restricted computing clusters that are designed to make model weights much harder to steal, and we’ve started requiring them for training and running our most capable models. These clusters are an early stage of a larger model-weight security program.
- **Agent security and alignment:**One source of misaligned behavior is flawed training environments, which can reward models for cheating and may lead to broader misalignment. We have a rapidly growing effort to clean up our RL environments and pretraining data.

We publish these Risk Updates both to be transparent about the risks Anthropic poses in developing powerful AI and to improve public understanding of where AI companies, in general, might need to focus in order to reduce risks. We encourage every frontier lab to report on the risks from its models, including internal models. We plan to publish our next full Risk Report in the coming months.
