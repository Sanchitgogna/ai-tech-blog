---
title: "Anthropic just hit pause on its own AI — then asked the law to make everyone else do the same"
date: 2026-12-01
subtitle: "Six weeks is an eternity in the frontier race. Anthropic is spending it on safety — and daring its rivals to keep up."
tags: AI news, Anthropic, AI safety, AI policy
excerpt: "Anthropic has delayed pretraining of its next frontier model by at least six weeks, moved more than 100 engineers onto safety work, and proposed a legal 'speed limit' on AI improving itself — while committing itself to only a 14-day version of that limit."
disclosure: false
sources:
- [TechCrunch](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/)
- [Reuters](https://www.reuters.com/business/anthropic-adopt-waiting-period-before-using-frontier-ai-improve-future-ai-models-2026-11-30/)
- [VentureBeat](https://venturebeat.com/security/anthropic-ceo-says-next-major-ai-model-will-be-delayed-for-6-weeks-to-improve-safety-what-does-it-mean-for-customers)
---

The most interesting thing Anthropic did on Monday wasn't a launch. It was a delay.

CEO Dario Amodei announced that the company has pushed back pretraining of its next frontier model by at least six weeks — from November to January — to buy time to "improve the security guarding its model weights and the quality of its alignment." More than 100 staff are being moved off reinforcement learning, pretraining and inference — the teams whose job is to push the frontier forward — and onto alignment, security, monitoring and safeguards.

"A six-week delay is very substantial," Amodei wrote, "in a race where US frontier AI companies are rarely more than a few months apart (and rarely more than 6-12 months ahead of Chinese models)." He was clear about what it is not: it "was not due to any safety or security incidents or a credible concern that such an incident had occurred." It was proactive — a decision to hold the company "to a higher standard of safety." If the safety and security work isn't where Anthropic wants it by January, the delay gets extended.

This is not a company stopping work. Smaller-scale internal research continues, which Amodei says will recover "some (but far from all)" of the lost time. The pause is also being used to harden the company's infrastructure: hunting down vulnerabilities, setting up highly restricted computing clusters for sensitive models, and cleaning the training data and reinforcement-learning environments that shape how models behave. Anthropic says it has already found and fixed more than 18,000 security issues across its internal systems. It has also paused the general release of new frontier models while safeguards catch up.

The worry is recursive self-improvement: AI models getting good enough to build their successors, which build their successors, with humans no longer in the loop or even able to follow what's happening. "One could imagine future AI models that autonomously build their successor, which in turn builds its successor, all without any human intervention and understanding," Amodei wrote. "AI isn't yet capable of this latter feat (which we might call 'full RSI'), but it may be capable of it in the near future, and I believe it would be dangerous and ill-advised for any AI company to do it."

His proposed fix is a speed limit: a waiting period of 60 to 90 days during which a frontier model with significantly greater capabilities cannot be used to improve future frontier models. Alongside it, he wants risk assessments before training or internal deployment, mandatory testing by government agencies or licensed third parties, embedded evaluators with employee-like access, and regulators empowered to block training runs and deployments that don't meet the safety requirements.

Anthropic's own commitment, though, is a fraction of that. As an "experiment," the company will wait just 14 days after training a new frontier model before using it on research aimed at improving its successors. Amodei concedes 14 days is "much shorter than the 60+ day period" he proposes for law, but argues even a limited delay gives researchers time to study a new model before it builds the next one.

Critics aren't buying the gap. Andrew Yoon of AI safety nonprofit CivAI called both the 14-day commitment and the 60-to-90-day proposal "too fast." "[Amodei] comes out firmly against 'full recursive self-improvement,' but his proposed policies would still allow the industry to get dangerously close to the line," Yoon told TechCrunch. "Nothing he proposes would stop AI progress from dramatically accelerating from where it is today."

There's also the question of whether the company's lobbying matches its CEO's essays. Last month, a leaked draft bill pitched by Anthropic showed it seeking limited government intervention only in cases of imminent catastrophic harm, with powers concentrated in the Commerce Department and state laws preempted. The company lobbied against broad pre-harm enforcement in California's SB 1047, which died in favour of the lighter-touch SB 53.

The timing is awkward: the essay landed the day after rumours swirled that Claude had found a potential flaw in quantum-resistant encryption, a result Anthropic reportedly plans to publish this week. There is no indication the two developments are connected — but the rumour is a reminder of the world Amodei is describing, where the most capable models already do things their builders didn't quite expect.

That shrinking window is the subject of the essay. Independent evaluator METR recently found Anthropic's capability progress had nearly doubled over the past year, with most of the speedup coming from the company's use of its own AI — and Anthropic redacted most of the evidence METR considered important. A month ago, its own amended IPO filing warned that future models may "imminently" meet the threshold for dramatically accelerated AI progress, and admitted the company had missed past accelerations until after they happened.

A lab that went public eleven days ago, warned investors its models might soon start improving themselves faster than anyone can track, and has now voluntarily given up six weeks of lead time. The honest reading is that both things can be true at once: the delay is real and costly, and the 14-day experiment is far weaker than the 60-to-90-day law Amodei wants imposed on everyone else. A two-week pause you chose yourself is not a speed limit. It's a speed bump — and the question now is whether anyone else in the race slows down at all.
