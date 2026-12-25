---
title: "Looking Back on 2026: The Year the Agents Overtook Us"
date: 2026-12-31
draft: true
author: "Stephan Michard"
authorLink: "https://stephan.michard.io"
categories: ["Review"]
tags: ["ai", "agents", "year-in-review", "openrouter", "governance"]
thumbnail: "/images/posts/post_55/overview.png"
toc:
  enable: false
---

{{< figure src="/images/posts/post_55/overview.png" title="2026 in numbers: 25 times more tokens, agents ahead of humans, butlers and gardeners, and the workers who worry most - AI generated" >}}

## Introduction

2026 ends today, and when I scroll back through this blog, almost every post this year had an agent in it somewhere. In January I wrote about my [homelab]({{< relref "post_18.md" >}}), in February about the [local AI stack]({{< relref "post_19.md" >}}) on top of it, and in March I added [GPU inference on RunPod]({{< relref "post_24.md" >}}). Then the agents moved in: [Hermes Agent]({{< relref "post_28.md" >}}) in May, [OpenClaw on OpenShift]({{< relref "post_36.md" >}}) and [Tank OS]({{< relref "post_37.md" >}}) in June, [Herdr]({{< relref "post_39.md" >}}) to keep them in panes, and in autumn [OpenSpec]({{< relref "post_47.md" >}}), [Beads]({{< relref "post_48.md" >}}) and [Worktrunk]({{< relref "post_49.md" >}}), which together turned my [vibe coding into something with a plan]({{< relref "post_50.md" >}}). The only post without a model in it was about running the marathon leg at [Challenge Roth]({{< relref "post_38.md" >}}), which no agent could do for me.

In December I read a handful of pieces that, put next to each other, tell a story about the year: a usage report from OpenRouter, an essay about butlers and gardeners, a predictions piece from Dell, a Gallup study and a video from a Canadian provincial legislature. In this post I connect them and add my own reading of what they mean, rather than summarizing each one.

## 250 Trillion Tokens a Week

{{< figure src="/images/posts/post_55/01_token_consumption.png" title="Weekly tokens on OpenRouter from December 2025 to November 2026, with the previous year in grey - [Source](https://openrouter.ai/state-of-ai/2026)" >}}

*OpenRouter* routes requests from developers and companies to hundreds of models from more than a hundred inference providers. That makes it one of the few places where you can watch a large part of the market at once. Its *State of AI 2026* report covers December 2025 to November 2026, and the first chart is the one above. In the last full week of November, 250 trillion tokens went through the platform. Over the whole year it was 3.13 quadrillion, about 25 times the year before.

The comparison I keep coming back to: in every full week since September 28, OpenRouter processed more tokens than in the entire twelve months from December 2024 to November 2025. One week in autumn outran a whole year.

A caveat before going further. OpenRouter is one marketplace, and it earns money on the traffic it routes. Companies that buy directly from Anthropic, OpenAI or a hyperscaler do not show up in its data. Still, the direction of these curves is hard to argue with.

## February, When the Agents Overtook Us

{{< figure src="/images/posts/post_55/02_token_consumption_agent.png" title="Weekly tokens by API key type: agentic keys passed human keys in the week of February 2 - [Source](https://openrouter.ai/state-of-ai/2026)" >}}

OpenRouter sorts its traffic by how each API key behaves: human, mixed or agentic. In the week of February 2, agentic keys passed human keys, and the gap has only grown since. By November, agentic keys sent 79 percent of all tokens. The human line is still growing. It just looks flat next to the purple one.

The timing matches something else that happened at the end of January. *OpenClaw*, the open-source personal agent by Peter Steinberger, went viral. The project started in November 2025 under a different name and got renamed several times before it settled on OpenClaw on January 30. Google Trends shows what came next.

{{< figure src="/images/posts/post_55/03_openclaw.png" title="Search interest in OpenClaw over the past year - [Source](https://trends.google.com/trends/explore?date=today%2012-m&q=OpenClaw)" >}}

It is impossible to attribute the crossover to OpenClaw exclusively, since plenty of other agent frameworks were introduced at the time. But the OpenClaw moment at the end of January set off a wave of experimentation. A lot of people in tech, me included, installed a personal agent for the first time in those weeks, left it running and started to build workflows around it. At GTC in San Jose in March, Jensen Huang called OpenClaw "the most popular open source project in the history of humanity" and said: "It exceeded what Linux did in 30 years." I tried OpenClaw, later deployed it on OpenShift, and settled on *Hermes Agent* for my daily work. I started with Hermes 0.3.0 in March. Version 1.1.0 came out on 23 December, fifteen days after v1.0.0. According to its release notes, those fifteen days added about 9,880 commits and 2,250 merged pull requests from more than 850 contributors. That is roughly 150 merged pull requests a day. For me, these numbers show, better than any chart what agentic software development has done to release cadence.

## How OpenRouter Spots an Agent

OpenRouter scores every API key on seven behavioural signals and calls a key agentic at a score of 0.5 or higher. In October, the two groups looked very different. Agentic keys made a tool call in 80 percent of their requests, human keys in 1 percent. Agentic conversations averaged 112 turns, human ones 6. The median gap between two requests was 8.5 seconds for agents and 47 seconds for humans, which is about how long a person needs to read an answer and type the next question.

The cache hit rate was 77 percent for agentic keys and 14 percent for human ones. The reason lies in how an agent loop works. Every turn sends the system prompt, the tool definitions and the whole conversation so far, with a little new content at the end. Most of each request is something the provider saw a few seconds earlier, so it can serve that part from cache. An average agentic request carried about 86,000 tokens, and 99 percent of agentic tokens were input. Agents read a lot and write little.

## Chinese Open Weights and Short Shelf Lives

Two more findings caught my attention. The first is about who builds the models people use. Open-weight models went from 31 percent of tokens to 78 percent within the year. *DeepSeek* leads with 46 percent of open-weight tokens, and seven of the ten largest open-weight labs are Chinese, together accounting for 83 percent of open-weight tokens. Llama, which held a third of open-weight tokens at the start of 2025, is now below 0.1 percent. The money goes elsewhere, though: closed models still collect almost three quarters of the spend.

The second is about how long a model stays relevant. In coding, 14 different models were the most-used model for at least one week. In October, 82 percent of all tokens went to models that were less than three months old.

{{< figure src="/images/posts/post_55/07_model_half_live.png" title="Weekly token share of the 25 most-used models in 2026 - [Source](https://openrouter.ai/state-of-ai/2026)" >}}

In 2026, a three-month-old model counts as mature. Switching is cheap. In my own Hermes setup, trying a new model means changing one line of configuration, and judging by this chart most users work the same way. A new model appears, people try it within days, and last month's favourite fades. Loyalty to a model lasts until the next release.

## Why Tokens Got 84 Percent Cheaper

{{< figure src="/images/posts/post_55/08_token_price.png" title="What drove the price per million tokens down between January and November - [Source](https://openrouter.ai/state-of-ai/2026)" >}}

The chart I found most useful in the whole report is about price. The blended price per token on OpenRouter fell by 84 percent over the year, and OpenRouter split that drop into its causes. Caching accounts for 33 points, the shift to open-weight models for 28, and a more input-heavy mix of traffic for 16. Newer, cheaper models account for only 3.

Caching and the input-heavy mix both come from agents. An uncached input token costs about eight times as much as a cached one, and an output token about 28 times as much. Agents send huge, repetitive inputs and short outputs, which is the cheapest kind of traffic there is. At the start of the year, agentic keys were the most expensive traffic on the platform at $1.00 per million tokens. By November they were the cheapest, at $0.12, against $0.41 for human keys.

Successor models did get cheaper as well. Seven of eleven model families launched their successor at a lower list price, with Haiku 4.5 to Haiku 5.5 leading at minus 85 percent. A few went the other way, and Kimi K2 to Kimi K3.1 Pro rose by 175 percent. List price cuts barely moved the average, though. Most of the savings came from the way people use models.

Cheaper tokens did not mean smaller bills. Paid tokens grew 52-fold, and spend still grew 8.4-fold. I will come back to that number.

## Butlers and Gardeners

{{< figure src="/images/posts/post_55/10_butler_vs_gardener_agent.png" title="A butler tends a person, a gardener tends a place - [Source](https://x.com/nichochar/status/2124545461034033258)" >}}

The most useful mental model I picked up this year comes from Nicholas Charriere, who builds AI products at Notion. In his essay *Butler agents and gardener agents* he sorts agents by whom they answer to.

A butler serves one person. It knows your preferences, your tools and the way you like things done, and it spends tokens solving your problems your way. My Hermes setup is a butler. It is tailored so closely to my workflow that it would be of little use to anyone else.

A gardener looks after a place that outlives the people in it: a codebase, a CRM, a company wiki. Charriere's test is simple. When a person leaves the company, does the agent leave with them? The butler goes. The gardener stays.

Code got there first. Every developer brings a personal coding agent, and they all work in the same repository. The pull request is the gate: a butler proposes a change, and the repository's own process, with CI and review bots, decides what gets in. That is why ten coding agents can work on one repo without it falling apart.

The two kinds depend on each other. Butlers consume what gardeners maintain, and as Charriere puts it, a butler is only as good as the garden it works in. A stale wiki gives bad answers even with the best model behind it.

This gets more pressing once you remember the price chart. Most agent tokens now run on very cheap models, and a cheap butler can do a lot of damage in a shared garden before anyone notices. The best reply to the essay came from a reader called Sam: a butler gets its goal from one person, but where does a gardener get its goal when the people sharing the space disagree? I do not have an answer, and I suspect that is the hard part.

## Counting Tokens Is Not Enough

Jeff Clarke, Vice Chairman and COO of Dell Technologies, and John Roese, Dell's Global CTO and Chief AI Officer, published their predictions for 2027 on Forbes in early December under the title *Welcome To The Age Of Agentic Governance*. It is a Dell BrandVoice piece, so it is Dell's view and ends with a product pitch. Several of its points still match what I see.

Governance is the obvious one. If 79 percent of tokens come from agents, organisations need to know, in Dell's words, "which agent did what, on whose behalf and with what authority". That is the butler and gardener question from another angle: whom does this agent answer to?

The passage I found more interesting is about return on investment:

> The question won't simply be how many tokens an agent consumes. It will be whether the work that agent does delivers sufficient value for the infrastructure and resources it uses. Organizations will need to observe, attribute and optimize AI costs across increasingly complex workflows.

Put that next to the OpenRouter numbers. The price per token fell by 84 percent, and spend still grew more than eightfold. A raw token count says little when nine out of ten agentic input tokens are cache hits. What matters is the cost of a finished piece of work compared with what that work is worth: GPU hours, API bills and human review time on one side, the merged feature or the closed ticket on the other. In November I started [tracing my agents with MLflow]({{< relref "post_51.md" >}}) to count their tokens. Read with Dell's argument in mind, I was counting the wrong unit. The next step is cost per task.

## The People Who Use AI Most Worry Most

{{< figure src="/images/posts/post_55/13_gallup.png" title="Share of US workers who say it is very likely their job will be eliminated within five years, frequent versus infrequent AI users - [Source](https://www.gallup.com/workplace/713231/ai-not-reassure-workers-managers-do.aspx)" >}}

In September, Gallup published a study I keep thinking about. It draws on nearly 30,000 responses from US workers between 2023 and early 2026. Workers who use AI daily or a few times a week are more than twice as likely as occasional users to expect their job to be eliminated within five years.

You might expect familiarity to reduce fear. The data shows the opposite. The study's author, Christos Makridis, explains it like this: the same tool that speeds up a task also raises the question of whether the person doing the task is still needed.

What helped was management. For frequent users who strongly agreed that their organization cares about their wellbeing, the link between AI use and fear of job loss was about 11 percentage points smaller. Among occasional users, management quality made little difference. The fear also has a price. In periods when workers expected their job to disappear, their engagement dropped, their burnout went up, and they were 4.1 points more likely to be looking for another job.

By Gallup's definition I am a frequent user, probably an extreme one. This year my work moved from writing code towards writing plans and reviewing what agents produce. I find that shift exciting. I also understand why someone whose manager never explains what the shift means for them would read the same change as a threat.

## Read It Before You Read It Out Loud

{{< youtube TYNFCaoz5BE >}}

AI also showed up in places where nobody runs an agent framework. In June, Bill Oliver, a member of the Legislative Assembly of New Brunswick in Canada, gave a speech of almost 40 minutes on legislation involving the Office of the New Brunswick Advocate. Right after the line "Public confidence in the office of an advocate matters", he read out: "Here's a more natural, flowing version of that section that reads like a legislative speech rather than a series of short points." The clip spread on Reddit in July. Oliver later said he had used AI to prepare his speaking notes and had learned an important lesson.

It is easy to laugh at. The truth is, it can easily happen. The pace of development is high, so is the pressure to get things done, and AI systems produce so much text that it is tempting to skim it and accept the proposed defaults. The chatbot did what it was asked to do. The step that failed was the one between generating the text and using it: nobody read it before it went live. In Charriere's terms, the butler delivered, and there was no pull request in front of the garden.

What was missing is AI discernment: the habit of critically judging what an AI produces, how it got there and whether it actually fits your needs, before you trust it or ship it. Handing people AI tools without teaching them this habit leads to moments like this one.

The lesson I take from this: liability stays with the human. We can delegate decisions, but not the responsibility for them.

## Software Engineering Is Dead, Again

{{< figure src="/images/posts/post_55/14_software_engineering.jpg" title="Software engineering has been declared dead before - [Source](https://lnkd.in/p/eRpYAAKv)" >}}

I want to end the year with a meme. It lists the moments when software engineering was declared dead: the dot-com crash in 2001, offshoring in 2004, website builders in 2006, the 2008 recession, GitHub Copilot in 2021, ChatGPT writing code in 2022, the Big Tech layoffs in 2023, CEOs telling kids not to learn to code in 2024, Claude Code in 2025 and "AI agents replace engineers" in 2026. The line keeps pointing up.

There is a German saying for this: those declared dead live longer. I am convinced AI development will get even faster than it was this year, and that over the next few years we will see things we cannot imagine today. Some of it will be for the worse. There will be AI-driven cyberattacks, and some of them will worry us.

I am still optimistic. The OpenRouter charts show agents taking over more and more work. What stays with us is what those charts cannot count: creativity, the connections between people, empathy, the judgement to read a text before reading it out loud, and the responsibility for what we ship. If we put our energy there, AI can work in our favour.

Happy New Year, and see you in 2027.

## References

- OpenRouter: State of AI 2026 - [link](https://openrouter.ai/state-of-ai/2026)
- Analytics India Magazine: Jensen Huang Believes Every Software Company Needs an OpenClaw Strategy - [link](https://analyticsindiamag.com/ai-trends/jensen-huang-believes-every-software-company-needs-an-openclaw-strategy)
- Nicholas Charriere: Butler agents and gardener agents - [link](https://x.com/nichochar/status/2124545461034033258)
- Jeff Clarke and John Roese: 2027 Tech Predictions, Welcome To The Age Of Agentic Governance (Dell Technologies BrandVoice on Forbes) - [link](https://www.forbes.com/sites/delltechnologies/2026/12/08/2027-tech-predictions-welcome-to-the-age-of-agentic-governance/)
- Gallup: Using AI More Does Not Reassure Workers, Managers Do - [link](https://www.gallup.com/workplace/713231/ai-not-reassure-workers-managers-do.aspx)
- The Canadian Press: New Brunswick politician appears to use AI in speech - [link](https://www.youtube.com/watch?v=TYNFCaoz5BE)