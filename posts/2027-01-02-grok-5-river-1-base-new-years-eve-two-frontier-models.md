---
title: Grok 5 trained on 220,000 GPUs. A four-person team answered the same day — and gave its model away.
date: 2027-01-02
subtitle: Two frontier models landed on New Year's Eve. One is a closed beta behind a US$200 subscription. The other is a 5-terabyte download anyone can take.
tags: AI news, comparison, open source, Grok, AI models
excerpt: SpaceX Super Intelligence opened Grok 5 in beta on 31 December: 1.8 trillion parameters, 100 trillion tokens, 220,000 GPUs for 11 days. The same day, River AI — founded by an xAI co-founder — published River-1-Base, a 2.66-trillion-parameter open-weight model it says four people built in about 60 days for roughly US$7.5 million. The gap between those two sentences is where AI competition now lives.
disclosure: false
sources:
- [TechPastWeek](https://techpastweek.com/blog/spacexsi-grok-5-beta-1-8-trillion-looped-transformer)
- [Supercharged Daily](https://superchargeddaily.com/dispatch/spacexsi-publishes-grok-5-benchmarks-and-pricing-as-beta-opens-to-applicants.html)
- [Dealroom](https://dealroom.co/news/186100-river-ai-s-2-66t-parameter-open-model-built-by-four-people-in-60-days/)
- [AI Frontier Post](http://aifrontierpost.com/articles/river-1-base-2-66t-open-weights-dec31/)
---

New Year's Eve is normally when tech companies go quiet. This year, two of them dropped frontier models on the same day, and the contrast is almost too neat.

On one side: SpaceX Super Intelligence opened [Grok 5 in beta](https://techpastweek.com/blog/spacexsi-grok-5-beta-1-8-trillion-looped-transformer) on 31 December. It is a 1.8-trillion-parameter "looped transformer" — tokens run through a shared block of layers several times, buying depth without as many parameters. SpaceXSI says it trained on 100 trillion tokens using 220,000 Nvidia GPUs in 11 days. Access is limited to Ultra subscribers at US$200 a month, invited testers, and a small set of enterprise API customers, with no general release date.

On the other side: River AI published [River-1-Base](https://dealroom.co/news/186100-river-ai-s-2-66t-parameter-open-model-built-by-four-people-in-60-days/) the same day. River was founded by Igor Babuschkin, a co-founder of xAI — the company that became SpaceXSI. Its model is bigger on paper, 2.66 trillion parameters, and the complete weights are sitting on Hugging Face for anyone to download. River says a team of four built it end to end in roughly 60 days, training on 2,304 Nvidia GB300 GPUs and 15.42 trillion tokens.

Do the arithmetic on the two training runs and the story sharpens. Grok 5's claimed run is about 58 million GPU-hours. River puts its run at roughly 1.38 million GPU-hours, which it prices at about US$7.5 million at an example market rate. That is a roughly 42-to-1 difference in compute, for models released within hours of each other, by people who used to work at the same company.

## What each side is actually selling

Grok 5 is a product, pitched at coding, engineering and knowledge work. SpaceXSI's headline claim is that it beats every public model on real-world SpaceX and Tesla engineering tests, including a rocket guidance suite where it scored 94.8% against Grok 4.7's 33.1%. Those are the company's own tests. The independent scoreboard is more measured: Artificial Analysis puts Grok 5 fourth on its Intelligence Index at 60, behind Claude Opus 5.6 at 65, Claude Fable 5.2 at 62 and GPT-6.3 Astra at 61. It does lead the AA-Briefcase test of long-running agentic work. API list pricing is US$2 per million input tokens and US$6 per million output, halved during the beta.

River-1-Base is not a product. It is a base model: it completes text and code, does not follow instructions, and has no chat behaviour until someone post-trains it. Its trick is sparsity. All 62 layers route each token to just 16 of 1,536 experts, so only 52.8 billion of its 2.66 trillion parameters are active per token — a 50-to-1 ratio River calls the highest of any public model of its kind — plus 235 billion parameters of "Engram" lookup memory in ordinary RAM. The context window is one million tokens. The licence allows unrestricted commercial use and redistribution, with one string: any distributed derivative must carry "River" in its name.

## The honest caveats, both ways

Neither set of numbers should be taken at face value, and both companies' figures are self-reported.

For Grok 5, the training claims come from SpaceXSI and are unverified. Its engineering benchmarks are its own, its model card is still promised rather than published, and even the context window is described inconsistently: 576,000 tokens in the developer docs, a one-million-token option after the beta in the launch post. Fourth place independently is a credible opening, not the broad lead the launch post implies.

For River, every benchmark is River's own: 59.91% on SWE-bench Verified Func against 44.40% for DeepSeek-V4-Pro-Base, 82.18% on MATH against 71.24%, on roughly half DeepSeek's token count. Impressive — and unreproduced. River is candid about weaknesses: a quarter of the expert units in its first twenty layers stayed dormant, and closed-book trivia and non-English recall trail DeepSeek. Verification is expensive, too: at about five tebibytes across 254 files, checking the claims belongs to labs with serious racks. [AI Frontier Post noted](http://aifrontierpost.com/articles/river-1-base-2-66t-open-weights-dec31/) that r/LocalLLaMA's top response was a demand for independent benchmarks. Healthy, and so far unanswered.

## Why the pairing matters

The easy reading is "open beats closed" or the reverse. The real one is about what is scarce.

SpaceXSI's moat is scale and distribution: a gigantic training fleet, proprietary SpaceX and Tesla engineering tasks, and products waiting to absorb the model. River's bet is that efficiency has compressed frontier training costs so far that four people and a US$7.5 million run can produce a base model worth building on — and that giving it away beats gating it. [Dealroom's framing](https://dealroom.co/news/186100-river-ai-s-2-66t-parameter-open-model-built-by-four-people-in-60-days/) is that the edge is shifting from raw compute budgets toward how much a model learns per token.

Both can be true at once, because they are selling different things. Grok 5 sells a finished, opinionated worker you rent by the token. River-1-Base sells — well, gives away — a foundation you own and finish yourself. The first suits anyone who wants capability today. The second suits anyone who does not want their core system to be someone else's pricing decision.

What to watch in January is not another launch post. It is whether independent evaluators reproduce River's scores, whether anyone ships a post-trained derivative with "River" in the name, and whether Grok 5's engineering edge survives contact with customers' actual codebases. Two models, one day, opposite theories of how AI gets built. 2027 gets to grade both.
