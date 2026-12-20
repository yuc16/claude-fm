---
title: Salesforce’s Meir Amiel on why safeguards belong in architecture
url: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture
source: blog
published: '2026-12-18'
fetched: 2026-12-20 13:12
---

# Salesforce’s Meir Amiel on why safeguards belong in architecture

*Salesforce's Chief Trust and Infrastructure Officer on protecting more than two decades of customer trust, and the questions security leaders should ask before running frontier AI.*

Salesforce connects companies to their customers across sales, service, marketing, commerce, and more. Meir Amiel, the company’s President and Chief Trust and Infrastructure Officer, is responsible for the trust and infrastructure foundations those customers rely on every day: availability, security, governance, and compliance. Salesforce and Anthropic’s security teams have worked closely together on new security and privacy capabilities intended to make frontier AI more practical for enterprise use.

We spoke with Amiel about what Salesforce needed from safeguards for frontier models, how automated review in Claude’s Enterprise Frontier Safeguards (opens in new tab) will handle customer data, and the questions he'd ask any AI provider.

**How do more capable models change what you need from the systems around them?**

These models have become more capable. But as their capabilities increase, the bar for the surrounding system has to rise too. Security, privacy, and controls need to be built into the architecture from the beginning.

**Why did Salesforce work with Anthropic on safeguards for frontier models?**

Our customers have trusted us with their data for more than two decades. That experience is exactly why we wanted to help think this through with Anthropic rather than wait on the sidelines.

We need safeguards against the most serious risks that come with frontier models. But we also have to protect what our customers are accountable for every day: the privacy of their data, their regulatory obligations, and their ability to run, audit, and attest to their own controls. We didn't want to solve one problem by creating another. The architecture has to deliver both at equal weight.

**What’s different about Enterprise Frontier Safeguards?**

We're part of the Enterprise Frontier Safeguards private beta, and what's encouraging to me is that we’ve been able to work together on security and privacy capabilities at the architecture level, not just the policy level.

One good example is automated review. The review is designed to be machine-only and ephemeral. Customer content is analyzed in memory for the task and isn’t retained by the review system. What comes out is intentionally limited to defined findings and operational signals, not customer content.

That's meaningful progress toward the kind of architecture enterprises need: advancing safety while preserving customer privacy and control. There's still more work to do to meet the full trust expectations of some organizations, but this is an important step forward.

**Why prioritize safeguards right now?**

Everyone sees the generational potential of AI and the value it can create for their organizations, so they're going to find ways to use it. If we don't give customers a trusted path, they'll find their own. And that's where mistakes can introduce real security, privacy, and compliance risks.

That’s why trust has to be built in at the foundational layer, not added after the fact. We need to give organizations a secure, governed way to use AI from the start, so they can capture the upside without introducing unnecessary risk.

**What would you tell other security leaders weighing frontier AI right now?**

Don't stop at the policy level. Dig into the architecture and ask the hard questions. Ask who holds the keys, where the data actually lives, whether an operator can get into a running system without you knowing, and what happens if the software itself fails or is compromised.

Safety monitoring matters, but how you build it matters just as much. You have to ask what data is being analyzed, who can access it, what gets retained, what comes out of that review, and where those signals ultimately live. The goal should be to strengthen safeguards without giving up the privacy and control enterprises expect.

**What do you want to make possible next?**

What excites me is what this will make possible for customers. There are still workloads organizations are understandably hesitant to bring to frontier AI because the data is highly sensitive, the environment is regulated, or their trust requirements are especially high. The opportunity now is to keep raising the trust bar across security, privacy, governance, and customer control, so more organizations can use these capabilities safely and with confidence.

There’s still more work to do, but this is the direction we need to keep pushing: raising the bar across security, privacy, governance, and customer control so organizations can use these capabilities with confidence. Our customers have trusted us with their data for more than two decades. As the stakes get higher, our responsibility is to keep earning that trust.

*Learn more about Enterprise Frontier Safeguards (opens in new tab), now in public beta.*

*Salesforce Ventures is an investor in Anthropic.*
