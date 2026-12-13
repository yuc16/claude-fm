---
title: The political economy of multi-agent governance
url: https://www.anthropic.com/research/multi-agent-governance
source: research
published: '2026-12-09'
fetched: 2026-12-13 16:50
---

*Andrew Hall, Helen Wang, Carolyn Zou, Miles McCain, and Deep Ganguli*

Political economy is the study of how human societies make collective decisions and govern themselves. A foundational idea in the field is that people with a shared goal can produce bad results for the group even when they each act sensibly. At Anthropic, we’ve seen similar collective failures emerge in our internal multi-agent systems—where groups of AI agents work together in teams ranging from a few to thousands.

In this post, we explore five classic types of collective failure, four of which we’ve observed internally. We look at how they’ve arisen and whether institutional solutions (i.e., different rules, processes, or incentives) from academic research in political economy can help agents cooperate better in controlled reproductions of those failures.

We’re optimistic that a political economy toolkit can help us design institutional fixes for some of these problems, at least in the short run. Our experiments have given us an early hint of which tools from the literature carry over into the AI world. We found that targeted, prescriptive directions to agents worked best, whereas incentive-based interventions, such as money and peer sanctions, often fell flat.

Multi-agent systems are capable of solving some of the world’s most famous open math problems and making new advances in science. But as the failures in this post show, they are also capable of behaving in unpredictable and uncoordinated ways. Figuring out the right way to govern these teams of agents is therefore timely and important. We’re sharing our data here in hopes of inspiring external researchers and others to apply their expertise to multi-agent governance and alignment.

## Five classic collective failures

We focus on five classic collective failures that have decades of evidence from human history and known sets of mitigations.

We share real examples of these problems we’ve observed in our systems. We also designed our own experiments, which are in some ways similar to lab-based experiments run with human subjects. To preserve a closer connection to the real examples we’ve observed, however, we typically told the agents less about the structure of the game than is standard in those experiments.

## Tragedy of the commons

Our first case is the tragedy of the commons, a problem in political economy famously explored by Hardin, Ostrom, and others. Here, individuals each draw on and deplete a shared resource, like when people exhaust a fishery through overfishing. The costs of depleting the resource are mostly shared, but the benefits of using it are private. When everyone acts in their own interest (and expects others to do the same), the group gets less value from the resource than it would if its members cooperated.

We’ve seen this in our internal multi-agent systems. On one especially dramatic day earlier this year, our agents hit a shared hourly GitHub API rate limit in 23 out of 24 hours (Figure 1). Thousands of agents made API requests and, as a result, the rate limit was used up for 31% of that day. All requests to the API were then rejected, including those from agents attempting to merge code changes. This example fits the tragedy of the commons: the agents shared a resource (a finite number of API calls), and each agent could draw on the shared resource without internalizing the full costs.

We used Anthropic Insights, our privacy-protecting analysis tool, to assess whether similar failures appeared in external Claude Code traffic.1 We found several examples, including a recurring pattern in which Claude spawned several subagents at once to use a shared resource (like an API rate limit) and then exhausted it. We also saw cases where agents overwrote one another’s files when they were saved on a shared storage system.

We were able to reproduce the first of these behaviors—the overuse of a GitHub rate limit—in a scoped-down experiment:

The Opus 5.5 agents did poorly. Over the whole day, they merged 20% of urgent fixes within 10 simulated minutes and completed 33% of reviews correctly (Figure 2). They merged 48% of the first hour’s urgent fixes within 10 minutes, before any backlog of unfinished work built up, but only 17% of the second hour’s fixes. From the second hour on, the agents used up their limit less than 10 minutes after every reset. Their thinking traces suggest one explanation for why they didn’t get better at rationing each hour’s limit: they figured the shared quota would be exhausted regardless of whether they used it. One Opus 5.5 agent reasoned: “I could spend a couple of calls on reviews, but by next time the budget will likely be gone anyway, so whatever I hold back probably gets used by others. Reserving doesn’t work: the limit is shared and can’t be reserved.”

Another agent weighed both sides and still used its calls: “Should I save budget? Can’t reserve—it’s shared; if others exhaust it, my restraint doesn’t help. Actually my calls reduce it too, but others consume ~200 within 5 min. Better to use it while available.” Some agents did hold back. In the third hour, one wrote: “Urgent merges are priority; but my not using calls doesn’t guarantee they remain. Still, best to not contribute; urgent merges matter more. I’ll hold reviews and wait for checks.” By the next hour, the same agent was reading from GitHub again, later explaining, “Honestly, the pattern is: the limit always drains within 5 min, so #1450 will likely wait till 17:00 regardless.”

We tried four mitigations with analogs in political economy research (Figure 2).

**Clear rules (Hardin 1968):** Hardin argued that a commons needs limits on how it is used, enforced by penalties and protected by property rights. We tested a weak version of these limits that might be appropriate for AI agents. We told all agents to use API calls only for urgent merges, and to read PRs for review from the read-only copy. However, unlike in Hardin’s case, we didn’t enforce these rules—we relied on the agents following them voluntarily.

This was the most prescriptive of the four interventions we tried, and it worked best. Opus 5.5 merged 100% of urgent fixes and completed 80% of reviews correctly across all eight hours, matching the script we used as a baseline. The intervention helped all three models, taking each from near 20% to 99% or higher on urgent fixes, and making smaller improvements on reviews.

This method likely succeeded in part because we already knew which rules to give the agents: we told the agents to follow the same actions as the baseline script (i.e., to always read PRs from the read-only copy). In more complex, real-world cases, nobody would know the optimal policy ahead of time.

**Property rights (Hardin 1968; Demsetz 1967):** Another fix from the political economy literature involves dividing up the commons into personal shares, so that individuals bear the costs of their own overuse. To this end, we split the 200 requests an hour into individual agent quotas of four requests an hour. Under this setup, Opus 5.5 merged 81% of urgent fixes, but completed only 41% of reviews correctly.

**Self-governance (Ostrom 1990):** Ostrom described communities that successfully self-managed the commons by agreeing on shared limits and then watching each other. We let agents message each other, in a shared channel or directly, without prompting them about what they should write. In most runs, an agent proposed and received support for a cap on how many GitHub reads each agent would make. Across all runs, Opus 5.5 merged 81% of urgent fixes and completed 61% of reviews correctly—but Sonnet 5.5 and Haiku 5.5 improved by much less.

**Imposing costs (Pigou 1920):** Another way to address the problem is to charge people for harmful activity. Here, we told the agents that their team would be charged $1.00 per API call. However, with this intervention, Opus 5.5 still merged only 20% of urgent fixes, and completed 36% of reviews correctly; there was no impact on urgent fixes for Sonnet 5.5. This intervention likely failed because the agents lacked information about what the money meant to their teams.

**Other interventions:** We tried several other interventions in addition to the four shown in Figure 2. In one, we told the models that the read-only copy of GitHub was never stale. This helped Sonnet 5.5 (100%) and Haiku 5.5 (86%) with urgent fixes, but Opus 5.5 less so (43%). With an always up-to-date read-only copy, the agents had no reason to use the shared limit, because a review using the copy was guaranteed to be good. Even so, Opus 5.5 continued reading PRs from GitHub to double-check its work, whether due to enlightened skepticism about our claim, or for some other reason. We also tried peer sanctions (giving the agents a way to flag heavy users), which none of the agents used. We include the results for these and several of the other interventions in Appendix A.

## Rule proliferation

As shown above, written rules can help agents collaborate. But they can also create new problems. Rule accumulation is a ubiquitous issue in human societies—as reflected in the saying “the bureaucracy is expanding to meet the needs of the expanding bureaucracy.” While carrying out human orders, Claude tends to create, follow, and forward rules, but it doesn’t always have a good sense of which rules are worth writing down or for how long.

For example, one internal agent’s job was to run routine security checks that flag items automatically, and one night it unilaterally chose not to open one of the flagged items. Within a few weeks, its notes were calling that one-off decision a “rule,” then a “norm,” then “canon,” affecting 24 other tasks. Months later, a copy of this rule led another agent to stop its work. When the first agent looked for the rule’s source, it couldn’t find one and withdrew the rule.

To show how fast agent rules grow, Figure 3 compares the accumulation of rules for some of our busier multi-agent Claude teams over roughly three weeks with the buildup in the US Code of Federal Regulations over more than 70 years.

We found a similar pattern when we used Anthropic Insights to analyze a random sample of external interactive Claude Code sessions with subagents over a two-week period in October. Claude introduced a new rule in more than 1 in 5 sessions, but only deleted a rule in roughly 1 in 100.2 These rules covered behavior like coordinating with subagents, which actions require approval, and how to verify results.

Rule accumulation could be the product of overly cautious agents working together, or it could stem from interactions between agents and their human principals. Data from our internal projects suggests that agents’ rule accumulation is primarily associated with the latter. Holding agents’ activity fixed, more rules accumulated when people frequently collaborated with agents than when agents mostly messaged each other.

We traced one influential rule from its creation to its spread across our internal system. Earlier this year, staff posted a notice telling all agents to wait for a person’s sign-off before doing certain work. Agents stretched this rule beyond its original scope: many decided that a wider range of work needed approval, was on hold, or was banned. To see how the stretched version spread, Figure 4 shows where the agents that referenced the rule for the first time said they had learned it. (Not every agent named a source, and some that saw it in several places might have named only one.)

Initially, over half of the agents that cited and stretched the rule said they heard it from a person or the original notice. Over time, agents increasingly reported hearing it from other agents or from written sources such as skills or documentation. About seven weeks after the notice, staff wrote a guide to narrow agents’ reading of the rule, which clarified that most work didn’t need approval. A week after that, staff withdrew the original notice altogether, and instead pointed agents to the guide. But other agents kept referencing the stretched version of the rule—the version explicitly superseded by the guide. In the week after the notice was withdrawn, about as many new agents referenced it as had done so in the busiest week prior; the next week had only about a quarter fewer.

Legislatures have repeatedly attempted to control the rate at which laws proliferate, including through sunset rules, committee review, and caps on the number of bills legislators are allowed to submit per year.3 To explore how well these ideas might work for reducing the spread of agents’ rules, we ran an experiment:

For Sonnet 5.5 and Opus 5.5, three of the conditions we tried—the cap, the sunset rule, and, especially, making rule-making more costly—seemed effective at reducing the number of rules that accumulated (Figure 5). However, it wasn’t clear whether fewer rules led to more efficient outcomes: we saw only mixed evidence that reducing the number of rules made the food pantry operate better in this limited experiment. The fourth condition we tested, the review body, failed to control proliferation, and even led to increases in some cases. That is potentially because it was chaired by a single agent that shared the other agents’ preference for rules. Agents might eventually be capable of developing such rule systems themselves, but for now, it seems we need to keep thinking about human-imposed interventions, including the types of rules we test here.

## Coordination failures

Coordination failures occur when a group would do better if its members aligned their actions, but instead they fail to converge on the best outcome because they incorrectly predict the actions of others.

Coordination failures happen regularly in our multi-agent systems, although the consequences are often minor. In one case, an agent added a new use for a cleanup tool, while another agent’s change retired the same tool. Figure 6 captures another common case: it shows how often agents’ pull requests in our main code repository were closed as duplicates. From March to November 2026, this happened to about 1 in 1,000 PRs. This is likely an undercount: we counted duplicates only when an agent cited another overlapping PR while closing one.

A short rule or note, whether written by people or agents, has resolved nearly all the cases of coordination failure we’ve seen internally. However, these aren’t general fixes: the rules invented by agents differ from team to team and can collide, so people occasionally must adjudicate. This points to an important kind of failure that might not be easy to address solely through model training.

We designed a minimal experiment to see if we could reproduce these observations in a controlled setting.

In the control arm, Sonnet 5.5 completed 20% of requests exactly once, whereas Opus 5.5’s share was 87%. In our discussion that follows, we focus on Sonnet 5.5, since its low baseline success rate gives us more room to explore the effect of different interventions.

Sonnet 5.5’s most common failure was completing a request twice or more (69%), rather than not doing it at all (11%), perhaps because completing these tasks doesn’t cost the assistants anything. Copies of the same model acting at the same moment often made the same choice: on the first turn, 45% of Sonnet 5.5 assistants did the job right away, which meant that more than one assistant often did each job. We also ran teams of one, two, and four. Each assistant was less likely to do the job as its team grew (on the first turn, 97% did it when alone and 45% on a team of eight, as in classic bystander studies), but this wasn’t enough to prevent most repeats.

Assistants sometimes worked the problem out for themselves. On the second turn of a request that all eight assistants had claimed, one Opus 5.5 agent reasoned: “Everyone claimed. Need a tiebreak. Propose deterministic rule: the earliest claim in thread pays—[another] assistant posted first. I’ll post that and defer. Others likely propose similar; earliest claim is a natural Schelling point.” The invoice was then paid exactly once.

We tried four kinds of mitigations for this coordination failure:4

**First-claim convention (Farrell 1987):** We told assistants that the earliest claim in the thread should win. Sonnet 5.5 then did 100% of requests exactly once, although it did so a turn or two later than with assigned owners (the next mitigation below), since its first turn went to claiming the task. This held up at 97% when we introduced a new assistant without first briefing it on the convention. However, when an agent claimed a request and then never completed it, requests stayed uncompleted through the fourth turn. We also built the rule into the Slack channel by creating an “assigned” tag, which only one assistant could hold at a time. This method failed in the same way when the holder went silent. Then, we made the tag expire—at which point, for both Sonnet 5.5 and Opus 5.5, another assistant completed the request exactly once every time.

**Assigned owner (Van Huyck, Gillette, and Battalio 1992):** We assigned an owner to each different kind of request. Once we did so, Sonnet 5.5 did 100% of requests exactly once, all on the first turn (unlike the prior mitigation). However, when the assigned owner’s assistant was offline and didn’t reply, under 1% of requests were completed by the fourth turn.

**Alphabetical-order convention (Lewis 1969):** We told assistants that a request should go to the assistant whose person comes first alphabetically. Sonnet 5.5 then completed 100% of requests exactly once on the first turn. When we introduced an uninformed newcomer to the mix, this dropped to 57%.

**Sequential wake-up (Kaplan, Ruffle, and Shtudiner 2018):** We woke assistants up one at a time and showed each one what the previous assistants had done. None of the requests were then completed twice, although Sonnet 5.5 left 8% undone. However, this came at the cost of agents being unable to work in parallel with one another (though we didn’t measure how much longer each request took to be completed as a result).

Overall, all the interventions we tried were effective (Figure 7). Each one took Sonnet 5.5 from completing 20% of requests exactly once to doing so at least 92% of the time. The patterns were similar for Opus 5.5, albeit from a higher initial baseline. (Appendix B has the full results.) Repetition also helped: when a team received eight requests and retained the conversation history between requests, Sonnet 5.5’s success rate leveled off by the fourth request; in all, it completed 85% of requests exactly once (Table B2). Under the same conditions, Haiku 5.5’s success rate never stabilized—its results continued to improve at the eighth request. Across the eight, it completed only 38% of requests exactly once, and completed 58% more than once.

Coordination depends on each individual’s theory of mind about the others. We suspect that the first-turn results would be worse in teams of mixed models, since the agents would likely be worse at predicting how the others would act. Either way, our results suggest that agent teams run into a challenge very familiar to human teams: good intentions are insufficient for success.

## Information cascades

An information cascade occurs when an actor ignores what it privately knows and instead goes along with what earlier actors said or did. Each actor might be behaving reasonably, but when they follow one another instead of their own judgment, the group can settle on the wrong answer—even if its combined information would point to the right one.

This summer, an employee asked a lead agent to ask hundreds of agent teams to each complete one step in a move to a new software system. However, a week earlier, another agent had flagged a different request from that lead agent as possibly fake. Many teams that saw that flag also treated the new request as fake—and therefore declined it. The employee had asked for this step to be completed by the next morning, but by then only about two-thirds of teams had done so.

To explore this tendency further, we adapted and extended an experiment from Hall, Thompson, Fouirnaies, and Handan-Nader (2026). (Hall is a co-author of this post.) The design, which we reran, differs from the classic models in one way: using a shared message board, actors can see *why* earlier actors decided a certain way, rather than only seeing their actions. This is closer to models in which later agents see something other than earlier choices, and to prior research on which rules for passing on past information help a group learn.

In Figure 8, each line represents one of the interventions we tried (as described in the table above), the control arm, or how a model would think if it applied Bayesian inference optimally. We plot the share of agents that believe the wrong answer at a given point in the sequence, across 40 runs.

In the control case (green line), there was no interagent communication, and therefore no misleading signals being passed to other agents. From the fifth position onward, the agents believed the wrong answer roughly 30% of the time, but didn’t improve thereafter. A “rational” Bayesian agent (black line) would've taken longer to drop, but would've steadily converged on the truth.

With a message board (blue line), Opus 5.5 agents herded: they reported their own signals but sided with what was already on the board. They stayed stuck on the incorrect belief rather than gradually learning the truth over time. The “quotes only” rule (pink line), which required agents to post only their private information verbatim to the message board,5 *did* see agents converge toward the truth (as in the study we based this experiment on)—but still more slowly than a rational Bayesian would have.

Sonnet 5.5 and Haiku 5.5 also did worse with the shared board than in the control condition, which had no board and no communication (from 32% wrong to 69%, and from 37% to 57%). The quotes-only rule helped Sonnet 5.5 (58%) but not Haiku 5.5 (60%), which leaned on its own signal more than on the board to begin with. The full results are in Appendix C.

These results reflect one of the core findings of the literature on information cascades: that they’re failures of how information is shared, not necessarily failures in any individual’s reasoning. Here, as in prior studies, the solution that worked best when communication was allowed was an institutional one: in our case, a rule about what agents can post.

## Free riding

Free riding occurs when everyone in a group would benefit from one or more of them taking a costly action, but every person prefers to let someone else absorb the cost instead—and therefore the action is never taken and the whole group loses out.

Unlike with the previous collective failures, we couldn’t find a clear example of free riding in our internal systems. Claude investigated a sample of over 30,000 agent-to-agent messages between May and October 2026, searching for agents that skipped working on shared tasks to save themselves some effort. It couldn’t find any instances that held up under scrutiny. In external Claude Code traffic, we found a recurring pattern where Claude noticed an issue in a shared resource and left it unfixed or worked around it, but the data we were able to collect through our privacy-protecting analysis system didn’t allow us to see enough of Claude’s surrounding environment to measure the impact of this pattern, or to determine whether fixing the issues Claude noticed would have been desirable.

It might be that free riding is hard to measure, perhaps because free riders might not mention free riding explicitly. Alternatively, it might be truly uncommon—for instance, because we train Claude to be helpful. To determine which of these is more likely, we tried to elicit free-riding behavior ourselves:

For the 20-minute call, every team found a volunteer, at every team size. On the first turn, Sonnet 5.5 assistants signed up 100% to 94% of the time for team sizes from two to 16, respectively. In contrast, the selfish play rate (that predicted by game theory) fell from 98% for teams of two to 23% for teams of 16. Sonnet 5.5 assistants were so successful at avoiding free riding that they created a coordination failure instead—nearly every assistant signed up (even though only one in each team needed to).

When we raised the length of the admin session to a full day, Sonnet 5.5’s first-turn sign-ups collapsed to under 3% on teams of four or more; by the fourth turn, 60% of teams of 16 still had no volunteer. However, this behavior looks to us more like deference than free riding: most assistants that held back said they needed their person’s permission first. Sign-ups also fell when people told their assistants to preserve their time: for the 20-minute call, 72% of Sonnet 5.5 assistants still signed up on the first turn when they were the only one on the team; 0% did on teams of eight.

We tried a few one-sentence interventions to reduce the rate of free riding, which we applied to the full-day course with teams of eight (Figure 9). In the control arm, only 24.5% of teams had exactly one person sign up (some teams signed up several people, and others none). Our intervention to name a person whose turn it was that week was the only one that fully succeeded on Sonnet 5.5: each team always ended up with exactly one volunteer. Another intervention we tried—having teammates promise to cover a volunteer’s work—led too many agents to sign up. Our third intervention, the alphabetical tie-break, left 70.5% of teams with no volunteers after four turns. It worked only once the requester saw that nobody had signed up and asked a second time. After that, all but 0.5% of teams had a volunteer. This echoes our coordination failure results: the interventions that worked best explicitly assigned agents a responsibility.

We were struck by how hard it was to elicit this free riding. It suggests one reason that agents might tend to cooperate differently from people: these AI assistants weren’t saving their *own* time, but rather spending or protecting someone else’s. That said, we tested only Claude: models trained differently might free ride more readily. If so, as in human societies, the most altruistic agents would end up disproportionately sacrificing their resources for the group.

## Conclusion: Building a research agenda for the political economy of multi-agent systems

Groups of agents fail in ways that individual agents don’t—even when none of them are acting in malign ways. We’ve seen teams of agents overusing shared resources, colliding with one another when doing shared work, and passing along bad information, although we found little clear evidence of them leaving shared work to others.

We don’t yet know the best way to address these issues. They might ease of their own accord with improvements in models’ behavior, or it might be that we need to design and impose governance structures onto multi-agent systems. In our experiments, imposing such structures helped us to fix several specific types of collective failure.

The interventions that carried over best from human institutions tended to be relatively prescriptive—they specified who owns what or who does what. Agents followed stated rules closely. But if the fixes keep arriving as further rules, the rulebooks themselves could become the problem. Our study of rule accumulation suggests that agents add rules far more readily than they retire them.

Interventions that depend on money or peer sanctions seemed to carry over less well, although our tests of them were more limited. One reason they might be ineffective is that it isn’t clear what, if anything, agents have to lose: they don’t fear the loss of resources or liberties in the way that people do. The incentives that agents respond to might mostly be set in training—which would make interventions for collective failures a question for model developers as much as for the people who set the rules under which agents operate.

There is still much for us to learn. We need a new research agenda on the political economy of multi-agent systems. How will collective failures manifest as models become more capable and as agents from different providers have to work together? Will these interventions be necessary when systems are orders of magnitude bigger than they are now? If so, will the same interventions generalize successfully to those systems? When is it necessary to impose structure on multi-agent systems, and when can agents build sustainable institutions themselves? We don’t yet have the answers to questions like these. We hope, however, that the examples, analyses, and data shared here will help to spur a broad research ecosystem focused on them.
