---
title: Looking back on the 2026 midterms
url: https://www.anthropic.com/research/2026-midterms
source: research
published: '2026-12-03'
fetched: 2026-12-06 13:20
---

More people used Claude during the 2026 US midterms than during any previous US election. On Election Day, about 10% of US Claude.ai conversations touched on politics, broadly defined, and more than 5% were specifically about elections or voting. In this post, we look at what people asked and how that changed as Election Day approached.

Most people came to Claude for information, such as how to register to vote or where candidates stood on an issue, rather than asking it to make a choice for them. But in lower-profile contests, such as judicial races and ballot measures, people were much more likely to ask Claude to help them weigh their options or decide whom or what to vote for. Looking at these patterns can help Anthropic and the broader industry understand how people turn to AI during an election, and how we can best help them reach their own conclusions.

Earlier this year, we wrote about our election safeguards and how we were preparing for the 2026 midterms. During the midterms, we also found that our safeguards pointed people to reliable sources of voting information, and that election-related misuse was extremely rare.

## How people used Claude during the midterms

To understand how people used Claude during the midterm elections, we used Anthropic Insights, a privacy-preserving analysis method, to study random samples of US Claude.ai consumer conversations—about 1 million per week from October 12 to November 8, and 125,000 per day from October 31 to November 6. Because one person can have many conversations with Claude, our conversation samples can’t tell us how many different people had political conversations. To estimate this, we also used a separate random sample of about 250,000 US Claude.ai consumer accounts active between October 29 and November 5. The sample included up to 40 chats from each account.1 Claude classified these conversations and we looked only at aggregated results, never at the conversations themselves.

We analyzed conversations at three levels. *Political* conversations were defined as those that touched on politics, government, public policy, or social issues. *Election* conversations were the subset of those conversations that addressed something specific to elections, such as voting or how elections are run. *Voting *conversations were those that involved requests for help with voting, such as where, when, and how to vote, or weighing the options on whom or what to vote for.

### Political conversations peaked on Election Day

In the week before the midterm elections, about 5.9% of US consumer Claude.ai conversations touched on politics. Over the same time period, about 1.4% of conversations concerned elections, up from about 0.8% two weeks earlier. On Election Day, the share of political conversations rose to about 9.6%, and the share of election-specific conversations rose to about 5.3%. By November 6, these shares returned to roughly their October 31 levels.

We also looked at how many people had these conversations. Of people in the US who used Claude.ai between October 29 and November 5, about 21% had at least one conversation that touched on politics, about 10% had at least one related to elections, and about 3.4% asked for help with voting.

### Most election conversations sought information

During the week of the election, about 70% of election conversations came from people looking for information, such as what the results meant, how specific races turned out, or which party would control Congress, rather than, for example, asking Claude to write or analyze election-related material.

Most requests for help with voting sought information or a comparison of options. About 4 in 5 of those conversations asked for facts, such as how to register or whether the user needed an ID to vote, or for a side-by-side look at their options, such as where candidates stood on an issue or what was on the ballot in the user’s area.

People were more likely to ask Claude for help weighing their options, such as comparing the choices on their ballot or asking Claude which to pick, when discussing lower-profile contests, which tend to get less media attention. From October 31 through Election Day, this occurred in about 11% of conversations about Senate races, but in about 52% of conversations about ballot measures, 53% of conversations about local offices, and 73% of conversations about judicial contests.

Very few people asked Claude to make a decision for them. Requests about whom or what to vote for rose from about 0.05% of conversations in the week before the election to about 0.2% on Election Day. These requests were more common in conversations about lower-profile contests.

We designed Claude to help people reach their own conclusions. By default, Claude’s constitution asks it to offer balanced information on contested questions and not to volunteer its own opinions on hot-button issues. We continue to refine how Claude responds to these requests.

During the week of the election, the share of conversations about elections rose compared to the previous week in every state where we had reliable location data and a large enough sample to measure the change. In Washington, DC, about 5.9% of conversations that week were about elections or voting, the highest share of any location with sufficient data, compared with about 3.5% of all US conversations with reliable location data.

## Our safeguards pointed people to reliable sources, and misuse remained rare

As we’ve described in earlier posts, there are several ways we help people get reliable information about elections in their conversations with Claude. Our efforts during the 2026 midterms drew on previous partnerships and safeguards we implemented for the 2024 US presidential election. From March 2026 until after the midterms, when a user asked Claude about registration, polling places, or election dates, a banner linked them to TurboVote, a nonpartisan resource from Democracy Works. From October until after the midterms, Claude also shared reliable, state-specific voting details from Democracy Works in its conversations, such as where to vote and what ID requirements applied. And on election night and in the days after, Claude showed live results from the Associated Press.

About 0.002% of all conversations we analyzed in the week before the election were flagged as violations of our election integrity policies. This reflects what people tried to do, not whether they succeeded, and includes attempts Claude refused.

Throughout this cycle, our safety teams also detected and disrupted election-related abuse quickly. We banned hundreds of accounts for attempted policy violations related to the US midterms. This abuse largely fell into one of the following four categories. In most cases, these activities appeared to have limited reach:

- **Fake local news sites:**Bad actors used Claude to write articles for websites that were presented as independent outlets, but were in fact run for campaigns or paying clients.
- **Content for ad revenue:**Claude was used to write fabricated news stories and video scripts, including false claims about voting and election results. These were then published on monetized social media channels and websites.
- **Inauthentic social media accounts:**Claude was asked to invent social media personas and generate posts for these fake accounts, with the aim of simulating grassroots support and influencing political discourse.
- **Undisclosed paid promotion:**Claude was used to write scripts for campaigns in which real people (such as streamers and influencers) were paid to deliver political messages without disclosing who was behind them.

Around Election Day, we had a dedicated team who monitored for misuse and were ready to respond to election-related incidents. They also worked with others in the industry to detect and act on activity that spanned multiple platforms.

## Looking ahead

The 2026 midterms gave us our clearest look yet at how people use Claude during elections. These findings suggest that AI is an increasingly important tool for people seeking election information. People turned to Claude to navigate the voting process, make sense of their choices, and follow the results. Asking AI for help weighing the options was more common in lower-profile contests, like judicial contests and ballot measures, which tend to get less media attention.

This underscores just how important it is for AI systems to provide accurate, even-handed, and timely information. We’ll keep working to make sure Claude meets that standard. We’ll also continue to share the usage patterns and emerging threats we observe, so that researchers, policymakers, and industry partners can work from evidence as we all build stronger protections for future elections.
