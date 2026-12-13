---
title: Understanding the acceleration in AI capabilities
url: https://www.anthropic.com/research/acceleration-in-ai-capabilities
source: research
published: '2026-12-10'
fetched: 2026-12-13 16:46
---

*Charles I. Jones, Johannes Hermle, Benjamin F. Jones, Anton Korinek, Christopher Tonetti, Peter McCrory*

*The views expressed here are those of the authors and do not necessarily represent the views of Anthropic or The Anthropic Institute.*

Demis Hassabis has argued recently that humanity is in the “foothills of the singularity”—that we’re likely only a few years away from AI systems that match the full range of human cognitive abilities. Dario Amodei recently warned, along similar lines, that “the rate of improvement [in AI capabilities] may become staggeringly fast,” at least in the absence of substantial interventions to “pace the frontier.”

This language captures the idea that the world is getting closer to what is called “recursive self-improvement” (RSI), in which AI models autonomously build their own successors. In line with these statements, the evidence indicates that Claude is increasingly speeding up AI research. The latest estimates suggest that AI may now be doubling Anthropic’s overall rate of capabilities progress.

Under what circumstances should we expect the acceleration in AI progress to continue, and where might it take the world if it does? To answer these questions, we use a state-of-the-art model of AI and R&D.

The model features four channels that influence the evolution of AI capabilities:

- **Research inputs:**The key inputs that push AI capabilities forward are researchers and the quantity of computing resources (or “compute”). At any given time, however, these inputs might run into diminishing returns, which would mean that doubling them would result in less than a doubling of AI progress.
- **Ideas get harder to find:**Progress, generally speaking, tends to get harder over time as the low-hanging fruit is picked first. Our model allows this to be true for AI as well.
- **Automation:**Frontier AI models improve over time and take over a rising share of the AI research tasks previously performed by human researchers. This is the key positive feedback loop of AI development: as AI models become more capable, they do more of the work of building better AI.
- **Weak links:**Research tasks are heterogeneous. Some, like coding and mathematics, have turned out to be relatively easy to improve. But it may be harder to make gains on others, such as those involving “research taste” (i.e., good judgment about which new ideas are promising). The overall rate of AI progress is ultimately limited by the “weakest link,” the research task that is hardest to improve.

In our model, the extent to which AI progress speeds up depends on the relative strength of these forces. The feedback from AI automation is dampened by diminishing returns to research inputs and by weak links. The key question is whether this dampened feedback is strong enough to outweigh ideas getting harder to find.

To answer this question, we use a combination of measurement and scenario analysis. Our key outcome measure is the Anthropic Epoch Capabilities Index (AECI), our version of an index originally developed by Epoch AI, a non-profit AI research institute. For channels that we cannot yet quantify precisely, we explore a range of plausible parameter values.

All our numbers are uncertain and, as we explain below, our model could be wrong in various ways. But after studying a wide range of potential scenarios, we find suggestive evidence that humanity could indeed be in the foothills of a dramatic acceleration in AI capabilities. A “country of geniuses in a datacenter” could be coming soon, perhaps much sooner than many authors of this model initially expected.

The chart below shows three sets of possible outcomes from our model, all consistent with past data. The first, *constant compute elasticity*, shows 108 scenarios that assume compute accounts for a stable share of AI research spending. The second, *rising compute elasticity*, shows a further 108 scenarios in which compute becomes more important over time. The third, *uneven progress*, shows three scenarios in which AI research is held back by the tasks that are hardest to improve.

In the 219 scenarios shown in the chart above, AI capabilities improve more rapidly over the next two years than in 2026. But the scenarios vary in how soon and how abruptly humanity develops far more capable AI systems. The majority of the scenarios feature an AECI that exceeds 300 by the end of December 2028, more than 110 points above the current frontier. This rate of progress is double the pace we’ve seen in the past two years.

What would an AECI of 300 mean? Here are two ways to think about it. First, it is at least as far above today’s frontier as today’s frontier is above GPT-2, a 2019 model that could barely string together a few coherent sentences. Second, consider the length of software tasks that AI models can complete with 50 percent success. Historically, each additional 5 points has roughly doubled that time horizon. At 300, it would rise from about a week of human work today to more than 100,000 years by around the end of 2028. This number is obviously so far outside the range of current benchmarks as to be almost meaningless. But that is in some sense the point: 300 AECI points corresponds to a level of intelligence that is plausibly beyond even the best human experts and is hard to comprehend.

There are various ways in which this analysis could prove to be incorrect or misleading. First, the AECI metric itself is a combination of different benchmarks, and the process by which they are combined could result in an inaccurate measure of overall capabilities. Second, progress on past capabilities related to coding and math may not translate well to future capabilities in other domains. Third, the model could provide a misleading impression of the likely effects of this transformation, since intelligence is not GDP. The AECI might imperfectly track the real-world outcomes that people ultimately care about: it’s possible to have rapid improvements in AI without correspondingly rapid, near-term improvements in economy-wide productivity or life expectancy. AI geniuses may come up with ideas for curing cancer, but we’ll still need to run experiments in the real world, prove that the cures work, and obtain regulatory approval. AI will help us overcome bottlenecks and weak links, but how long this will take is a separate question. Finally, our analysis describes what would happen in the absence of measures to pace the frontier. Such efforts could change these dynamics. Anthropic, for example, recently announced that it has delayed the pretraining of its next frontier model, among several other steps that the company is taking to pace the frontier.

Informed by this research, the authors’ subjective guess is that, absent further efforts to pace AI progress, there is a better than even chance that by the end of 2028—roughly two years from now—AI will be vastly more capable than the best humans at most cognitive tasks. That includes not only coding and mathematics, but also cognitive work in biology, medicine, physics, materials science, chip design, robotics, chemistry, and economics. Beyond science, models could be superhuman at creating entertainment, advising on business decisions, managing our finances, helping with our mental health, and providing everyone with an astoundingly good and personalized tutor and life coach. Yet in the wrong hands, these same capabilities could be turned to cyberattacks, designing bioweapons, autonomous drone attacks, and social manipulation. Ensuring that society realizes the benefits of AI while avoiding the harms is of paramount importance.

Our analysis builds on data that Anthropic has already released publicly, and it joins a growing literature that uses such data to study the pace of AI progress. We hope other researchers will test our assumptions, challenge our conclusions, and help identify what further data would be most valuable for us to produce.

For the full paper, read here.
