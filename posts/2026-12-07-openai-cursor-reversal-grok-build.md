---
title: "OpenAI spent four months threatening to cut Cursor off. Then it changed its mind."
date: 2026-12-07
subtitle: "The breakup was on the calendar for November 12. The date came and went — and on December 2, OpenAI signed a new deal instead."
tags: AI news, OpenAI, coding, SpaceX, AI business
excerpt: "In August, OpenAI told SpaceX it would pull its models from Cursor after the $60 billion acquisition, citing trust concerns. On December 2 it announced a new agreement keeping the full GPT-6 family — including Astra — in the renamed Grok Build. What changed, what didn't, and why developers should still keep a backup model picked out."
disclosure: false
sources:
- [TechCrunch — OpenAI reverses Cursor cutoff after new deal with SpaceX](https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/)
- [TechRepublic — OpenAI Aborts Plan to Ditch Grok Build Following Cursor's Acquisition](https://www.techrepublic.com/article/news-openai-grok-build-gpt-6-deal-pricing/)
- [The Outpost — OpenAI undoes its threat to cut off Grok Build](https://theoutpost.ai/news-story/openai-signs-new-spacex-deal-undoing-its-threat-to-cut-off-grok-build-34496/)
- [Pondero — 10 AI stories from December 1 to 3, 2026](https://www.pondero.ai/news/2026-12-03-daily-brief/)
---

OpenAI put its breakup with Cursor on the calendar. November 12 came and went, and the models stayed. On December 2, the breakup was called off — replaced by a new deal that does the opposite of what OpenAI threatened in August. Not only do the models stay, they get better: Grok Build, the tool formerly known as Cursor, will now offer the full GPT-6 family, including Astra, OpenAI's top coding model.

If you followed this saga here — [we covered the original threat in November](/ai-tech-blog/posts/2026-11-08-openai-cursor-cutoff-november-12/) — the reversal is almost more interesting than the threat was. Four months of brinkmanship ended with a press release that declines to explain itself.

## The timeline, briefly

SpaceX completed its acquisition of Cursor on August 14, in a deal reportedly worth $60 billion in stock. Two weeks later, OpenAI invoked a limited cancellation window in its contract — the kind triggered by a change of ownership — and told SpaceX it would wind the arrangement down, with a proposed cutoff of November 12, withholding future models including Astra.

The stated reason was trust. OpenAI said it could not be confident SpaceX would use its technology in accordance with its terms of service, pointing to its experience with Twitter under Musk and to Musk's testimony about xAI's use of OpenAI technology. The backdrop was personal as well as commercial: Musk co-founded OpenAI, left, and later sued it and lost, and the two companies spent early 2026 in court.

November 12 arrived, and nothing happened — OpenAI extended access while talks continued. On November 30, SpaceX folded Cursor into its AI unit, SpaceX Super Intelligence, and renamed the tool Grok Build. Then, on December 2: "We've reached a new agreement with SpaceX that keeps OpenAI models available in Grok Build (formerly Cursor) and will expand access to Astra models to more developers and businesses."

## What the deal actually says — and doesn't

OpenAI says the agreement "puts stronger protections around how our models and their outputs can be used, alongside improvements and ongoing investments we've made to our own safeguards." That is the whole description. Neither company has said what the protections are, what they cost, or how long the deal lasts — and the announcement does not reconcile the December reversal with the August notice, which said Cursor would get no future models.

Grok Build has been more forthcoming about the product side. The full GPT-6 family stays available, including GPT-6.2 Astra and GPT-6.2 Sol, and the tool keeps offering Anthropic and Google models alongside SpaceX's own Grok and Composer. There is a catch for the budget-conscious: OpenAI's models are billed separately from Grok Build's included usage. Free and Plus plans don't get third-party models at all; Premium, Super and Ultra customers pay the providers' published API rates from prepaid credits. Astra's listed base rate is $8 per million input tokens and $40 per million output tokens.

## Why this happened, probably

Nobody involved will say, so the honest answer is: we don't know. But the incentives are not hard to see. OpenAI is reportedly heading toward an IPO and wants its models everywhere developers actually work. Cutting off a tool developers love — over a trust dispute with its owner — would have pushed those developers toward Anthropic's models, which sit in the same editor. SpaceX, meanwhile, spent $60 billion on a product whose whole selling point is that you can use any model you like. Take away the OpenAI models and some of those developers try a different editor.

TechCrunch floated a wilder theory: that SpaceX dreams of OpenAI becoming another massive customer for its compute business, like Anthropic, which reportedly pays SpaceX $1.25 billion a month. Treat that as speculation, not fact — but it captures the shape of the thing. Even rivals who sue each other still need each other's products.

## The lesson for developers

The good news is simple: nothing breaks. If your team writes code in Grok Build with OpenAI models, your workflow survives, and it gets Astra access in the bargain. But the four months in between should not be forgotten. OpenAI demonstrated, in writing, that it will use model access as leverage against a platform it distrusts — and reverse itself just as publicly when the deal changes. Access to a model inside someone else's editor is a business arrangement, not a right, and it can be renegotiated at any time.

Three decisions still belong on your list. First, keep a fallback model your team actually knows how to switch to, not one that exists only in a document. Second, watch the token burn: mixing Astra for heavy engineering with cheaper models for routine work is the sensible play, but agents spend fast at API list prices. Third, re-check the data terms. Cursor is now part of SpaceX's AI unit under a new name, and enterprise teams should not assume the old privacy arrangements carry over unchanged. Know what code and credentials leave your machines, where they go, and how long they are kept.

OpenAI and SpaceX fought for months, in court and in public, then signed a deal neither will describe. Developers caught in the middle get to keep working. A good outcome — and a reminder that in this industry, the breakup announcement is never the end of the story. It is the opening bid.
