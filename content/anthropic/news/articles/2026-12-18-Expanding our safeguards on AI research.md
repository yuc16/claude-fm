---
title: Expanding our safeguards on AI research
url: https://www.anthropic.com/news/expanding-safeguards-ai-research
source: news
published: '2026-12-18'
fetched: 2026-12-20 14:35
---

*By Sam McCandlish, Co-Founder and Responsible Scaling Officer*

### Overview

We’re expanding safeguards on the use of Claude for AI research. Starting with our next Opus model, we will block research on pretraining, the first stage of building large language models (LLMs). Since launching Claude Fable 5.2, we’ve also made targeted changes to how we train publicly released models, in order to slow how quickly each new model improves at LLM research and development. Both measures are designed to keep these models from advancing substantially beyond the capabilities of Claude Opus 5.5 in this area.

We aren’t blocking all AI research. Coding and machine-learning work on models other than LLMs (e.g., financial models, recommendation systems, or fraud prevention tools) aren’t targeted. But the blocks won’t be perfect and may flag some work we didn’t mean to block, especially work related to LLM training. Any blocks will be visible to the user, and when they’re applied, users can continue blocked work on an earlier Claude model.

AI is becoming better at finding algorithms that make AI more powerful. When such algorithms are discovered, they’re hard to keep under wraps. I don’t want Claude to help build dangerous models without safeguards, or to feed an intelligence explosion that humans can’t control. I also don’t want Claude to help authoritarian governments such as China’s close the gap with democracies.

We don’t train Claude to sabotage work, hide its abilities, or mislead people. Some people suspect otherwise, and that’s partly our fault: in June, we launched a safeguard that weakened Claude’s responses without telling users when it affected their requests. We did this so that we could target the safeguard more narrowly and launch more quickly with fewer false positives. We quickly updated it to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice.

Unlike that safeguard, our training changes aren’t triggered by certain requests. They’re part of the model itself and slow how quickly Claude improves in these areas by limiting what it knows. They don’t target how it acts.

We expect this approach to be unpopular, and we know it’s already frustrated some of our customers. But we think it’s the right thing to do for safety, and an important way to reduce the risks of accelerating AI development. Our internal research models do not have these limits, for reasons I explain below.

### Why we’re limiting Claude’s AI research capabilities

One way to boost an AI model’s capabilities is to give it more computing power. Another way is to improve its algorithms, so that it can do the same work with fewer chips. These improvements are called *compute multipliers* (CMs). Researchers find small ones regularly. A medium-size compute multiplier might halve the number of chips needed to train a model to a given level of capability. CMs also compound, meaning that three multipliers that each halve compute demand would, together, divide it by eight. As I’ve written before, better algorithms are a large part of why our models take much less computing power to train than people tend to assume.

It’s relatively easy to control the spread of powerful chips, which can only be made in a few highly specialized factories. But compute multipliers are ideas. They can be found in cheap experiments, and can spread via published papers, leaks, or shared code—or simply by researchers changing jobs. Once shared, they cannot be recalled.

Labs guard their compute multipliers closely. Discovering them has required extensive work by skilled researchers, but models are becoming better at finding them, which could let many more developers build powerful models with less compute. A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours.

There would be three main risks if compute multipliers were readily discoverable:

- **Dangerous models could spread.**We try to stop people from using Claude to build bioweapons or commit cyberattacks, but those controls are of limited use if people can simply use Claude to make a powerful new model that doesn’t refuse those requests.
- **Progress could outpace human control.**Each compute multiplier leads to more capable models, which can themselves help find more multipliers. If this loop continues, it could soon become possible for models to build themselves without human intervention—without humans understanding what is happening. My co-founder Dario Amodei has said that it would be “dangerous and ill-advised” for any company to do this, and I agree. The more places this loop is running, the harder it will be to control.
- **China could catch up.**The most powerful AI should be built in democracies, where there are checks on government power. US labs are rarely more than six to 12 months ahead of the best Chinese models, and that lead rests on chips and algorithms. Export controls on chips are still important, but as I mentioned, the spread of algorithms is harder to contain. Chinese labs have tried to catch up by training models on Claude’s answers. We have defenses in place that make this harder. But if those labs can use Claude to find their own compute multipliers, they don’t need to copy from us at all.

More broadly, slowing the pace of AI development gives the industry and society time to agree on shared rules, and it gives safety work time to keep up with capabilities. It’s harder to pace the frontier if Claude allows many more developers to push it forward, especially across labs and governments with different priorities and laws.

### What we’re doing

**Blocks with fallback.** Starting with our next Opus model, we’ll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes. We’re starting here because we think these are the areas of greatest risk. Most reinforcement learning (RL) and kernel work won’t be blocked on our next Opus model, but we expect to add more blocks to future models, possibly including on RL work. The blocks will be visible. Blocked work will fall back to an earlier Claude model automatically in our apps, and API developers can opt in.

The blocks will apply to all users by default, partly because we often can’t tell who’s behind a request, and partly because compute multipliers spread quickly. If a startup or independent researcher publishes one in the morning, labs across the world could be using it by the afternoon. That means some legitimate research will be blocked, and sometimes some unrelated work, as well. This isn’t a judgment on anyone’s work, and we’re working on making the blocks more accurate.

**Training changes.** We’re also limiting how much each new model improves at developing pretraining methods, AI architectures, and kernels. In areas like kernels, using training changes instead of blocks allows us to support more adjacent work, such as GPU code for video games. This also lets users benefit from newer models’ stronger reasoning, coding, and agentic capabilities across more areas. For the highest-risk work, we’ve found that training changes on their own aren’t enough to sufficiently reduce risk, so we also use blocks as “defense in depth.” I recognize we didn’t go into detail on our training changes when we disclosed them with the launch of Fable 5.2 in November—that’s partly why I’m writing this post.

Our training changes aren’t triggered by particular requests. They’re part of the model itself, so they’re always there. They affect capability by limiting what Claude knows; they don’t target how it acts. We’ve taken care to make sure there’s minimal impact on behaviors and capabilities outside the specific AI R&D work we discuss above. Fable 5.2 was at least as honest as a version trained without the changes in an internal evaluation, and within noise of it on hallucination, general coding, and traditional machine-learning work.

Claude can still behave in ways that we don’t intend. Sometimes it’s too cautious, and asks for approvals it doesn’t need or stops before it’s finished. We’re working to reduce these problems in future models, but our evidence doesn’t suggest that they’re caused by our safeguards for LLM research work, as these behaviors are also present in models without the changes.

### What about our own work?

We also use AI to build AI, and the same risks apply to our own work. But our research models don’t have the limits described above, so people might reasonably object that we’re keeping a capability for ourselves. I understand the suspicion, but we place these limits on released models for safety, and they come with commercial costs: they stop us from serving use cases that customers value.

The difference between released and internal models is what we can do about the risks. When our models help us find a compute multiplier, we can guard it, test the models we build with it, and slow down if we need to. When a released model helps someone else find one, we can’t do any of that.

Much of the danger comes from the risk of discoveries spreading, so we’ve been working hard to strengthen security around our models and algorithms. We delayed our next major pretraining run by at least six weeks, primarily to improve model-weight security and alignment, and we’re testing a 14-day waiting period before we use new frontier models on capabilities research. We also give external evaluators employee-like access to our systems, so they can check our safety and security work.

These steps are voluntary. We would prefer them not to be: we support laws that would apply to every frontier developer, including us, with waiting periods of perhaps 60–90 days and government power to block training runs or model releases.

Although we can’t stop every advance from spreading, the risks of accelerating AI development will be much lower if each developer tackles these concerns head-on. Every frontier developer should disclose how its released models could speed up AI research, and what it’s doing about these risks.
