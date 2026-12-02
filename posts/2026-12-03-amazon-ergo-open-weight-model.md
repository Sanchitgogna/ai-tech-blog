---
title: "Amazon just gave away a 1.1-trillion-parameter model. The giveaway is the business model."
date: 2026-12-03
subtitle: "Ergo is Amazon's first open-weights frontier model — and the cheapest way to run it is on Amazon's own chips."
tags: AI news, open source, Amazon, AI tools
excerpt: "At re:Invent, Amazon released Ergo, a 1.1-trillion-parameter open-weights model built for coding agents, at $1/$3 per million tokens — and the real product may be the silicon underneath it."
disclosure: false
sources:
- [WIRED](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date)
- [HackerNoon](https://hackernoon.com/amazon-ergo-inside-the-11-trillion-parameter-open-model-and-amazons-foundation-model-bet)
- [SXF Brief](https://sxf.si/brief/)
- [dev.to](https://dev.to/hassan_devs/amazon-ergo-the-cloud-giant-built-its-own-model-and-gave-away-the-keys-4b91)
---

For years, Amazon has been the shop that sells everyone else's models. Bedrock is a shelf: Anthropic, Meta, Mistral, Cohere, whoever's hot this quarter. Amazon rents the shelf space and takes a cut.

On Tuesday at re:Invent in Las Vegas, Amazon put its own product on the shelf — then gave the recipe away. Ergo is the company's first in-house open-weights frontier model, and it's a serious one: 1.1 trillion parameters in a mixture-of-experts design, with 55 billion active per token and a one-million-token context window, built for coding and long-running agent work.

The weights are downloadable from Hugging Face under Amazon's own open-weights licence. You can fine-tune it, modify it, and build it into commercial products. That is the headline. But the headline isn't the whole story. The giveaway is the business model.

## The price is the pitch

Ergo costs $1 per million input tokens and $3 per million output tokens on Bedrock's global routing. Amazon says it runs at more than 400 output tokens per second there, and up to 2,200 tokens per second on a new chip configuration called Trainium3SR, pairing its Trainium3 chip with a dedicated token-generation chip. That faster mode is still in limited preview, with pricing to be announced later.

Those numbers put Ergo squarely in the cheap tier of the market we wrote about last month, when Meta's 10-cent model and Anthropic's $8 one launched on the same day. Amazon claims Ergo is 10 percent cheaper to run than Kimi K3.1 Pro — currently the strongest open model — and a tenth of the cost of Claude Opus 5.5 on one public coding benchmark.

The benchmarking needs a careful read, as ever. Amazon says Ergo ranks first among *American* open-weight models on all seven coding benchmarks it reports, and first among *all* open-weight models on four of the seven. That careful wording is doing real work: on the head-to-heads that matter, Moonshot's Kimi K3.1 Pro still wins most of them. Peter DeSantis, the executive leading Amazon's AI efforts, was candid about the remaining gap in his briefing with WIRED: Ergo is "not quite as good as the latest generation of closed-weight models, but it's close." His other line — "we think this is the most capable open-weight model on day one" — is the one Amazon will put on the slides.

## The chip underneath is the point

Here's the part worth paying attention to. Ergo was pretrained on GPU clusters — Nvidia hardware, in other words — and only partly post-trained on Trainium. But it is *designed* to run on Trainium. The 2,200-tokens-per-second figure, the $1/$3 pricing, the whole economics of the thing: they only work on Amazon's own silicon.

This is the mirror image of the story we covered in October, when AWS launched TorchNeuron to let PyTorch code migrate to Trainium with a single line. Then, the pitch was "your code can run on our chips." Now the pitch is "our best model runs fastest on our chips." Amazon spent years building the chip business quietly — Jeff Bezos told reporters this week that people are "sleeping" on it — and Ergo is the first model that makes the chip strategy visible to developers.

It also arrives at a useful political moment. Chinese companies — DeepSeek, Alibaba, Moonshot — have dominated the open-weight space for two years. Just as Washington starts scrutinising access to Chinese-made models, Amazon is offering an American-built open alternative that runs on American-designed silicon. That is not a coincidence. It is positioning, and it's smart positioning.

## "Open" with an asterisk

Before anyone plans a business on Ergo, read the licence. It is Amazon's own, not Apache or MIT, and the training data and pipeline stay proprietary — open weights, not open source. Coverage of the launch has also flagged a condition worth knowing: providers whose combined trailing-twelve-month gross revenue exceeds $20 million reportedly need to negotiate a separate written agreement with Amazon rather than relying on the licence terms alone.

And then there's the small matter of size. The smallest download is 626 GB. The higher-precision versions run to 1.17 TB and 2.22 TB. This is a server-room model, not something you run on your laptop over the weekend. "Downloadable" is true. "Democratised" is a stretch — at least for self-hosting. For most developers, Ergo will be a Bedrock API call, which is exactly where Amazon wants you.

## The takeaway

Ergo is genuinely good news for anyone building coding agents: a strong, cheap, openly downloadable model from a company with the infrastructure to keep it running. The open-weight race now has an American contender that isn't a lab begging for compute — it's the compute landlord itself.

But the story isn't really about a model. It's about a cloud provider deciding that the cheapest way to sell you its chips is to give you the model that runs best on them. The weights are free. The inference, at scale, is not — and Amazon owns the checkout.

That's not a criticism. It's the deal, stated plainly. Take the model, test it against your own pull requests, and check whether the 10-percent saving survives contact with your real workload. Just don't mistake the giveaway for charity. Amazon didn't join the open-weight race out of generosity. It joined because it finally has a chip worth running it on.
