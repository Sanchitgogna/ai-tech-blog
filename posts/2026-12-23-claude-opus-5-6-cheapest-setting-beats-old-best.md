---
title: Claude's cheapest setting now beats its old best. The expensive one is the trap.
date: 2026-12-23
subtitle: Opus 5.6 and Sonnet 5.6 cost the same per token as the models they replace. The real price is hiding in a dial most people will leave on the wrong setting.
tags: AI news, AI tools, Anthropic, Claude, comparison
excerpt: Anthropic's new Claude models are stronger at unchanged token prices, and Sonnet 5.6 is now the free-plan default. But independent testing shows the effort setting can multiply the cost of a task roughly eightfold for a much smaller gain in score.
disclosure: false
sources:
- [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)
- [LATENT](https://latent.tokyo/en/articles/2026-12-22-claude-opus-sonnet-5-6)
---

The most useful number in Anthropic's Claude launch is not at the top of the chart. It is at the bottom of the settings menu.

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on 21 December at exactly the token prices of the models they replace. Opus is US$4 per million input tokens and US$20 per million output tokens. Sonnet is half that, at US$2 and US$10. Sonnet 5.6 is also now the default model on Claude's free plan, which is the part most people will actually feel: a stronger model, in the account they already have, without a new subscription. [Anthropic's announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) puts both models on all paid plans too, with usage limits up to doubled on eligible paid plans until 3 January.


## Low is the new max

Claude runs at five effort levels, from low to max. Higher effort means more thinking, tool use, tokens and waiting. The token price does not change. The bill for the job does.

[Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6), which tests models independently, put Opus 5.6 at 65 on its Intelligence Index at max effort, up 10 points from Opus 5.5 and three points clear of the previous leader. That is the headline Anthropic would like you to remember.

The more interesting result sits underneath it. Opus 5.6 on low scores 59, which is already four points ahead of Opus 5.5 running at max. And it does that for about US$1.42 per benchmark task, against US$12.22 for the older model at max — roughly 12% of the cost. The savings, Artificial Analysis notes, do not come from a price cut. They come from the new model using fewer tokens to get the job done.

Yesterday's best Claude, pushed as hard as it would go, is now beaten by today's Claude barely trying.

## The last six points cost eight times as much

Max is a specialist tool sitting in the same menu as the everyday one.

Going from low to max on Opus 5.6 lifts the index score from 59 to 65. Six points is a real gain, especially on the hardest coding and science tasks, where Artificial Analysis found the biggest improvements over Opus 5.5. But the cost per task climbs from about US$1.42 to more than US$11. The last stretch of intelligence is by far the most expensive, and it is bought with time as well as money.

The token price is the sticker on the pump. Effort decides how much fuel the car burns. Default to maximum for routine work — summarising, tidying code, drafting emails — and you pay frontier prices for jobs a cheaper setting already handles better than last month's flagship.

So start low. Move up when the task is genuinely hard, when a wrong answer is expensive, or when the cheaper run has visibly failed. Treat max like a senior specialist's hourly rate: worth it, occasionally, and a strange choice for making tea.

Sonnet 5.6 makes the same point from the other direction. At high effort it scored 54 for about US$1.40 a task, and its xhigh setting beat Opus 5.5 at max for roughly 23% of that model's cost per task. For high-volume work, the smaller model at a sensible setting is often simply the correct one.

## Stronger, but not stronger at everything

Nor is it a clean sweep. Artificial Analysis found both new models scoring below their predecessors on AA-Briefcase, its agentic knowledge-work evaluation, with mixed results on another document task. Opus 5.6 still hallucinated on 31% of questions in its factual-recall test at max effort, even though that is a large improvement on Opus 5.5's 50%. Better is not the same as trustworthy. If the answer matters, you still check it.

New guardrails will also occasionally block legitimate work. Anthropic says its safeguards across biology, cybersecurity, cryptography and a narrow slice of AI research are deliberately conservative at launch, with some requests redirected to an earlier model. If Claude suddenly feels like an older, weaker model mid-conversation, it may literally be one.

## The 3D party trick has fine print

The showpiece is Claude 3D Builds, a beta that turns a description into an editable 3D model you can refine and export for building or 3D printing. It sits on the Pro, Max and Ultra plans, not the free tier that just got Sonnet 5.6. On BenchCAD 2.1 with tools, Anthropic reports Opus 5.6 at 91.4%, up from 65.3% for Opus 5.5.

But [LATENT's close reading of the documentation](https://latent.tokyo/en/articles/2026-12-22-claude-opus-sonnet-5-6) is a useful cold shower: the stress test covers one part at a time, and leaves out joints, tipping and sudden impacts. Anthropic advises testing load-bearing parts in real life and getting a qualified person to review anything whose failure could hurt someone. Claude can sketch the bracket. It cannot certify the bracket.

## What to actually do with this

If you use Claude for free, you have already been upgraded. Try the task that used to disappoint you.

If you pay, or build on the API, audit your effort settings before anything else. That dial now matters more than the choice between last month's model and this month's.

The frontier did not just get smarter this week. It got cheaper to use well, and more expensive to use lazily. Which of those you experience is, for once, mostly up to you.
