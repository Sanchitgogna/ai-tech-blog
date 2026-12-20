---
title: Claude will refuse to help build the next Claude. Meta just gave away a model that might.
date: 2026-12-21
subtitle: Anthropic is fencing off pretraining research while Meta ships open weights for a single consumer GPU — and researchers noticed the contrast.
tags: AI news, Anthropic, Meta, open source, AI safety
excerpt: Anthropic's next Opus will block pretraining research for every user while its internal models stay exempt. The same day, Meta released Muse Glimmer 1.5 under Apache 2.0. That contrast explains the backlash.
disclosure: false
sources:
- [AI Frontier Post](https://aifrontierpost.com/articles/anthropic-next-opus-blocks-pretraining-research-dec18/)
- [Beri](https://www.beri.net/article/anthropic-next-opus-blocks-llm-pretraining-research-all-users-default-tokenizers-architectures-optimizers-scaling-earlier-model-fallback-api-opt-in-ml-team-routing-checklist)
- [MACCUS](https://maccus.fr/en/meta-muse-glimmer-1-5/)
- [Sift](https://sift.yasint.dev/2026-12-20.html)
---

Two announcements landed on 18 December. One lab said its best public model would deliberately refuse a whole category of research. Another gave away a capable model you can download and run offline.

Anthropic co-founder Sam McCandlish said the next version of Claude Opus will block work on LLM pretraining: data, tokenizers, model architectures, optimizers and scaling. Not just frontier-scale work, either. [The block applies at all model sizes, to all users by default](https://aifrontierpost.com/articles/anthropic-next-opus-blocks-pretraining-research-dec18/).

Most reinforcement-learning and GPU-kernel work stays allowed, though more blocks may follow. Non-LLM machine learning — fraud tools, recommenders, financial models — is not targeted.

When a block triggers, Anthropic says you will be told. In its apps, the request falls back to an earlier Claude model automatically. API developers have to opt in to that fallback, which is the sort of small detail that becomes a production incident at 2am.

## The quieter half

The refusal is only part of it.

Since Claude Fable 5.2 launched in November, Anthropic says it has also changed how it trains publicly released models to slow how quickly each new one improves at LLM research and development, particularly pretraining methods, architectures and kernels. The aim, in both cases, is to stop released models advancing substantially beyond Claude Opus 5.5 in this area.

A refusal governs what the model will do. A training change shapes what it gets good at. Anthropic says its own evaluation found Fable 5.2 within noise on honesty, hallucination, general coding and traditional ML — a company claim to test, not bank. It also admitted a June safeguard weakened responses without telling users, and called that wrong. Hence the scrutiny of false positives.

## Anthropic's argument is not silly

The logic rests on what McCandlish calls compute multipliers: algorithmic improvements that let you reach the same capability with fewer chips. A medium-sized one might halve the hardware needed. Three halvings in a row divide the compute bill by eight.

Chips are scarce and export-controllable. Ideas travel in papers, code and researchers' heads, and cannot be recalled.

From there Anthropic names three risks: dangerous models become easier for anyone to build; better models find further multipliers and progress outruns human control; and China, which McCandlish puts six to 12 months behind the best American models, could use Claude to find multipliers of its own rather than merely copying outputs.

You can dispute the remedy while admitting the mechanism is real.

## The exemption is the problem

Here is the sentence that set the internet alight: Anthropic's internal research models do not have these limits.

McCandlish acknowledges people might object that Anthropic is keeping a capability for itself. His answer: internal discoveries can be guarded and slowed; customers' cannot. He expected unpopularity. He got it.

Within about 43 minutes, an r/LocalLLaMA thread had 355 upvotes and 110 comments, with the top comment accusing Anthropic of pulling up the ladder after benefiting from open research. By 20 December, [the pushback had become a campaign](https://sift.yasint.dev/2026-12-20.html): a Cancel Claude site urging people to drop subscriptions, Yann LeCun calling to “Declaude”, a joke chatbot that refuses everything, and a tool offering firewall rules to block Anthropic's published network ranges from your site. That last one topped Hacker News at 997 points.

Some is theatre. Some is a real argument: Anthropic learned from published architectures, optimizers and scaling laws, and now sells a model that refuses to help the next team do the same, reserving the unrestricted version for itself.

Anthropic's counterweight — delaying its own next pretraining run by at least six weeks, testing a 14-day wait before using new models for capabilities research, supporting laws with longer waits — is real but voluntary, and does not close that gap.

## Then Meta opened the other door

On the same day, Meta released Muse Glimmer 1.5: roughly 30 billion parameters, downloadable weights under Apache 2.0, and an open-source local inference engine. [Meta says it runs offline on a Mac or a PC with a single consumer GPU](https://maccus.fr/en/meta-muse-glimmer-1-5/), with 24GB graphics cards and 32GB Macs in its sizing table.

Artificial Analysis scored it 31 on its Intelligence Index — top for an open-weight model under 40 billion parameters, above two open models more than 30 times its size. Meta's table puts DeepSWE at 74.1, up from 4.4 for Glimmer 1.0. It is weaker on knowledge, declining 51% of omniscience questions, and Meta warns open weights mean safeguards can be weakened or removed by fine-tuning.

That is the split: Anthropic fences unrecallable capability; Meta ships it and accepts control goes too. Open weights cannot be patched by press release. Closed models cannot be audited by people asked to trust the fence.

## What to watch

Watch the false-positive rate, whether rivals copy topic blocks — [Beri notes](https://www.beri.net/article/anthropic-next-opus-blocks-llm-pretraining-research-all-users-default-tokenizers-architectures-optimizers-scaling-earlier-model-fallback-api-opt-in-ml-team-routing-checklist) OpenAI and Google restrict outputs for competing models, but Anthropic blocks the topic itself — and whether the Opus 5.5 ceiling holds under benchmarking.

For model builders, the takeaway is blunt: do not make one vendor's policy your research department's single point of failure. Keep a second provider and an open-weight option you run yourself.

Because the ladder argument cuts both ways. If Anthropic is right about compute multipliers, fencing them matters. If it is wrong, it has handed competitors — and Meta — the best marketing line of December: our model will help you build yours.
