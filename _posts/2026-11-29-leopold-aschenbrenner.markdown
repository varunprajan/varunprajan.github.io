---
layout: post
title:  "On Leopold Aschenbrenner"
date:   2026-11-29 05:07:59 -0500
categories: jekyll update
---

## Introduction

Leopold Aschenbrenner is best known for topping the list of [largest trading losses in history](https://en.wikipedia.org/wiki/List_of_trading_losses). His fund, Situational Awareness, lost something like 35 billion dollars in July 2026 — an event that nearly drove it out of business.

Situational Awareness is still around, though, and boasts an 88.5% year-to-date gain, despite these massive losses. Its historical returns are equally eye-popping: 67% in Q2 2025, 33% in Q3 2025, 56% in Q4 2025, and, before the Q3 2026 crash, another 439% in 2026.

Why was Aschenbrenner so successful — at least, before he wasn't? Mostly because he was right about AI well before others were. In 2024, Aschenbrenner published his famous essay: “Situational Awareness: The Decade Ahead”. Stephen Witt in the New Yorker [explains](https://www.newyorker.com/magazine/2026/11/30/after-a-record-loss-leopold-aschenbrenner-is-still-betting-everything-on-ai)

>
> He predicted that by 2027 spending on A.I. infrastructure would rival the entire U.S. defense budget, that A.I. companies would find themselves targeted by Chinese spies, that traditional software firms would struggle as A.I. automated their work, and that A.I. would outperform even Ph.D.s at intellectual tasks.
> 
> All this has occurred, and what in financial circles has become known as the “Leopold trade”—buying shares in data-center suppliers and betting against vulnerable software stocks—has been profitable.
> 

Let’s set aside, for now, Aschenbrenner’s trading knowledge, or risk controls, or lack thereof. (He claims to be chastened by the July incident, stating, “We had an arrogant West Coast attitude of “we know better, we can just ignore these East Coast people who have insane views about AI”. But the market humbled us.”)

Instead, let’s focus on what Aschenbrenner got right: predicting the future of AI. In this respect, Aschenbrenner is a stand-in for an entire philosophy — a “West Coast attitude”, as he put it. Aschenbrenner used to work at OpenAI. His wife, Avital Balwit, is chief of staff to Dario Amodei, the CEO of Anthropic. (Oddly, Amodei only has one direct report, Balwit, and the rest of the company reports to his sister, Daniela Amodei.) Aschenbrenner shares office space with Dwarkesh Patel, a podcaster who has 3-5 hour podcasts, largely rapturous about AI, with figures like Amodei, Aschenbrenner, and Mark Zuckerberg. (Thumbnail from a [recent episode](https://www.youtube.com/watch?v=TbKkN1cesTo&pp=ugUEEgJlbg%3D%3D): “People are just in complete denial of the situation”)

You might think all of this stuff is stupid (and, to some extent, I do too). But, just as much of our politics is downstream of a few billionaire group chats, much of our technology development is downstream of a small number of AI true believers. Aschenbrenner is interesting, to me, in that his views are probably representative of this cadre.

I don’t mean to underplay the intellectual divides in Silicon Valley — for more on that, read [this post](https://www.patreon.com/MaxRead/posts/between-5-and-14-169906024) by Max Read. I’d say Aschenbrenner’s views, as I’m exploring them here, exemplify those of “[AGI/ASI true believers](https://www.patreon.com/MaxRead/posts/between-5-and-14-169906024)”, regardless of whether those individuals believe that this is good for society (”accelerationists”) or bad (“doomers”, like Amodei). In other words, AGI is coming, and whether we’re headed for the apocalypse or not, Aschenbrenner believes that he can make a lot of money in the interim.

## The thesis

Aschenbrenner’s basic thesis is that “line goes up”. I know that sounds like a caricature, but it’s truly what he believes, and it has propelled him to great success, at least so far.

Most of [his leaked investor letter](https://bsky.app/profile/carlquintanilla.bsky.social/post/3n3f226ry3s2s) consists of graphs where he plots various quantities on a log scale with time, shows that the trends are roughly linear, and then extrapolates that linear fit into the future. Even in his [original essay](https://situational-awareness.ai/from-gpt-4-to-agi/), he wrote, “But situational awareness on AI isn’t actually that hard, once you step back and look at the trends. If you keep being surprised by AI capabilities, just start counting the OOMs [orders of magnitude]”. And, in his investor letter, he gloats about past prognostications, titling one section “The straight lines held”.

What are these quantities that increase linearly on a log scale, or, in other words, grow exponentially with time, and, moreover, seem to do so over orders of magnitude?

He identifies a few broad categories: capabilities, efficiency, and spending. All of these are interconnected, of course. The more capabilities of LLMs and AI agents improve, the more money you make. The more money you make, the more you can spend on compute. The more you spend on compute, the more efficiency and capabilities improve.

Here’s one example. METR (a research organization that has [close ties to Anthropic](https://www.lesswrong.com/posts/eeJB8x2pK8injCuBN/is-metr-a-meaningful-check-on-anthropic)) has published a “[task completion time horizon chart](https://metr.org/time-horizons/)”, reproduced below. It shows “the length of software tasks that different LLMs can complete 50% of the time”.

![Task-completion time horizons of frontier AI models](/assets/img/task_completion_time_horizons.png "Task completion time horizons of frontier AI models")

It’s quite striking how linear the trend appears to be, on a log scale. In 2022, the 50% task length for GPT-3.5 was 36 seconds. (Note: this means it would take a human professional 36 seconds to do, not that it takes an AI agent 36 seconds.) In 2023, for GPT-4, it was 4 minutes. In 2025, for GPT-5, it was 3.5 hours. If you extrapolate out, you’d predict that in 2027 or 2028, AI models would be able to accomplish tasks of weeks or even months at relatively decent accuracy. To be fair, this evaluation is limited to “software engineering, machine learning, or cybersecurity tasks”. But there are a lot of software engineering, machine learning, and cybersecurity jobs, and it’s shocking to think that weeks or months-long coding tasks might be automated within just a couple of years.

Aschenbrenner writes

> As with every generation before them, every new generation of models will dumbfound most onlookers; they’ll be incredulous when, very soon, models solve incredibly difficult science problems that would take PhDs days, when they’re whizzing around your computer doing your job, when they’re writing codebases with millions of lines of code from scratch, when every year or two the economic value generated by these models 10xs.

Aschenbrenner shows that the same trends appear to be holding not just for AI capabilities, but also for efficiency, compute, revenue, capex, and so on. He writes that, extrapolating out, he expects Anthropic’s annualized revenue to approach $1 trillion in 2027, and many trillions of dollars in the years following. Quite similarly, the amount of money being poured into AI (data centers, chips, etc.) will only continue to increase exponentially, not to mention the concomitant resources (electricity usage, etc.)

## What should we make of this?

If Aschenbrenner is right, my job is fucked. Yours probably is too. We have perhaps one or two years before most coding and data science jobs are eliminated, and just a short while after that until most white-collar workers become useless. (At the beginning of the investor letter, Aschenbrenner quotes Twitter pundit and OpenAI employee “roon”, who wrote, “not enough people are emotionally prepared for if it’s not a bubble”.)

It’s actually remarkable how blithely and drily Aschenbrenner mentions all of this. (In his New Yorker profile, “[Aschenbrenner] asked me to consider the employees of Anthropic. 'These are wonderful people. They are noble, and earnest, and they have great minds,'' he said. 'And all of them believe that in a few years they will be replaced.'”).

One of his charts is titled “Remote Work Automated” and shows an extrapolation to “98%” of such work being automated around late 2027/early 2028. Another one depicts the future of work, with an employee managing a “virtual department” of AI agents: an AI agent manager and many AI agent employees, all talking to one another and buzzing around, incessantly. He writes, “It does the work of a department on its own, and coordinates with your colleagues' agents across functions. You set direction and make the hardest calls.” And yet another chart has a line extending into the future, labeled “Rest of white-collar work”. (You might have guessed that it refers to what AI will subsume.)

It’s all a little bleak. He predicts that, as robot capabilities improve, AI will also come for physical, blue collar work. He forecasts that, in 2028, AI will use 20% of US electricity (up from its current 5%), and, by 2030, it will use 100%. He claims that not only will well-paid American workers lose their jobs, but so will global workers. (In fact, they will probably be the first to go: “IT outsourcing companies are still priced for reasonably steady earnings; obviously AI will be a far superior and cheaper replacement for their services.”). He foresees most companies today losing value, including AI companies like Nvidia. Most “safe” assets, including cash, nominal bonds, inflation-linked bonds, gold, and real estate, will, in his view, lose value as real interest rates spike higher. He sees a future in which intelligence is simply a matter of paying for energy, and, if it’s cheaper to power a chip for knowledge work than to pay a human, so be it. (“In the next couple of years, we expect AI models to become as good as the smartest humans at turning FLOPS into economic value. We think that revenue per kWh could continue to go up—in an extreme case, this could go to $1000s/kWh”)

## Is he wrong?

I certainly hope so, as a matter of self-interest! (roon is right that I’m not “emotionally prepared” to lose my career.)

One argument against Aschenbrenner’s thesis is that lines simply cannot go up indefinitely, at least as such a rapid pace. There are real, physical constraints. It seems hard to imagine that we’ll build enough data centers such that AI energy consumption reaches 100% of US electricity consumption by 2030, for example. Or that mass job loss wouldn't cause equally massive political backlash. Or that society would countenance the hoovering up of all value generated by white collar labor by a vanishingly small number of tech bros.

One particularly interesting chart in Aschenbrenner’s investor letter was the one showing that the average Anthropic employee spends ~$1M/month on AI (at listed API prices) and that “token spend by employees at the [frontier] labs is roughly doubling every month”. How long can this line go up? Every 3-4 months, there is an order of magnitude increase, so every 12 months, there is a 3-4 OOM increase — 1000-10000x. Do we seriously envision every frontier lab employee spending ~$1-10B per month late next year? (Even accounting for the large discounts they get, relative to listed prices.)

Aschenbrenner contends that frontier lab AI usage is a leading indicator to general usage. In many respects, he has been right so far. Anthropic developed Claude Code; now everyone uses it. [Boris Cherny stopped writing code](https://dev.to/emperorakashi20/anthropics-engineers-have-stopped-writing-code-heres-what-that-actually-means-5d4p) by hand in November 2025; now hardly anyone in big tech does. Anthropic now does [most of their coding in Slack channels](https://www.anthropic.com/news/introducing-claude-tag); this innovation is also percolating through the industry. 

But to expect that employees at, say, Slack would (or should) spend ~$1M (let alone $1B) per month on Claude is almost laughable. What value would be produced by such expenditure? There are only two possibilities: each company generates much more “output” than before (more on that later), or each company has far fewer employees. Either AI pays for itself through increased revenue or by saving labor cost. The former seems doubtful, to say the least. Anthropic can grow AI spending at such a rapid rate because its revenue is increasing equally rapidly. The same is not true for most companies.

Aschenbrenner envisages the latter, I think. Each company’s workforce is many times smaller, and each employee’s “virtual department” does the work of their departed coworkers. So far, that future hasn’t arrived, yet, although it is what companies [like Block imagine](https://fortune.com/2026/02/27/block-jack-dorsey-ceo-xyz-stock-square-4000-ai-layoffs/) when they lay off 40% of their workforce.

(As a somewhat-related aside, I chuckled at some of Aschenbrenner’s attempts to quantify the “output” and productivity gains from AI. He reports that Anthropic employees are committing 5 times as much code as one year ago, running 3 times as many SQL queries, closing 70% more deals per salesperson, and 40% more hires per recruiter. I can’t speak to most of those figures, but the idea of quantifying data scientist or analyst productivity in terms of SQL queries is pretty funny. I probably generate 5-10 times as many queries as I used to, with the help of Codex, but I’m certainly not 5-10 times more valuable to my company than I was before.)

I think this is the key question at the heart of Aschenbrenner’s essay and, indeed, at the heart of frontier lab economics. Large companies are spending tens or hundreds of millions of dollars on AI tools. Are they realizing corresponding gains — not just to lines of code, but to features shipped, and to revenue? (This is [a topic I’ve written about](https://varunprajan.github.io/blog/productivity-growth-barriers/) before.) Or can they survive with far fewer workers than before? (Do they have the stomach for massive layoffs?) And, if not, when do they start imposing spending caps and/or opting for cheaper models?

But, for the sake of argument, let’s suppose every company’s payroll shrinks drastically, and that AI becomes a “drop-in” replacement for knowledge work, as Aschenbrenner predicts. What then? It seems hard to believe that, in such a scenario, the economy keeps puttering along as usual. Employees represent costs, but if everyone cuts costs at the same time, demand also goes down. Aschenbrenner seems to imagine a future in which we can redistribute from labor to capital without any spillover effects on anything else. I’m doubtful. One counterargument here is that laid-off employees can take up other careers, and continue to spend (sort of the inverse of [coal miner to coder](https://www.npr.org/sections/alltechconsidered/2016/05/06/477033781/from-coal-to-code-a-new-path-for-laid-off-miners-in-kentucky)), but Aschenbrenner imagines an intelligence that grows so rapidly that there simply won’t be other jobs to take up.

## Closing thoughts

Situational Awareness lost $35B because the correlations they’d been relying on for trading, particularly for short positions, broke down. (“We knew our long book was very risky, so it was the dominant focus in our risk modeling. We underrated the severity of the short moves in a crash and the correlations we modeled shifted rapidly.”) Sometimes the best-fit lines of scatterplot data don’t simply extrapolate, blithely, into the future. Correlations break down, and regimes change. We should hope the rest of his scatterplots suffer the same fate.

Thankfully, we will find out shortly — at the latest by the end of next year — who is right. Aschenbrenner admits that “Either we or the market will have an extraordinary amount of egg on the face in a year.”
