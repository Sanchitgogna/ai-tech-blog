---
title: Meta gave its best AI agent a simulated life. It passed one month in four.
date: 2026-12-13
subtitle: PSIVal runs personal agents through weeks of ordinary chaos instead of one tidy task. The failures are not about intelligence. They are about judgement.
tags: AI news, AI agents, Meta, benchmarks, explainer
excerpt: Meta's new PSIVal benchmark, introduced 11 December, puts personal agents through 37 simulated lives lasting weeks or months. Its strongest model passed 27.6% of runs — and all five attempts on just 5.4% of scenarios.
disclosure: false
sources:
- [AlphaSignal](https://alphasignal.ai/news/meta-s-psival-catches-top-ai-agents-failing-72-of-real-life-tasks)
- [DEV Community](https://dev.to/paullovelace/meta-psival-top-personal-agents-pass-only-276-of-months-long-tasks-2i3j)
- [All Things Muse](https://www.allthingsmuse.com/articles/meta-psival-muse-evaluation)
---

Most AI benchmarks are exams. One question, one answer, a score at the end. Meta's new test is closer to being handed someone's life for a season and told not to drop anything.

PSIVal, introduced by Meta Superintelligence Labs on 11 December, runs personal agents through 37 simulated scenarios that unfold over weeks or months. Coordinating a youth soccer team across 14 households, caring for an ageing parent for 13 weeks, keeping a house comfortable through a month of winter. [All Things Muse](https://www.allthingsmuse.com/articles/meta-psival-muse-evaluation) calls it Meta's "North Star" for personal superintelligence, which is grand language for a very unglamorous insight: real delegation is mostly follow-through.

The results are not flattering, and Meta published them anyway. Its strongest tested model, Muse Wonder Full, passed 27.6% of individual runs. It passed at least one of five attempts on 51.4% of scenarios, and all five attempts on just 5.4%. A single run cost about $23. The cheaper models were worse: standard Muse Wonder passed 17.8%, Muse Spark 1.3 at maximum effort 16.8%, and Muse Ember 1.1 managed 10.9% at $0.25 a run, according to [AlphaSignal's breakdown](https://alphasignal.ai/news/meta-s-psival-catches-top-ai-agents-failing-72-of-real-life-tasks) of Meta's numbers.

That last figure is the one to sit with. Passing once in five tries is a demo; passing five times out of five is a product. You do not get five attempts at arranging your parent's care. You get the one run that ships. By that standard, Meta's best agent is consistently reliable on almost nothing — roughly two of the 37 scenarios.

The design explains why. Events sit on a shared clock: messages arrive late, appointments get cancelled, and other people — relatives, contractors, doctors' offices — have their own schedules and partial information, including facts the agent never saw. The agent wakes, acts, waits, and has to follow up days later in simulated time.

Scoring is where it gets genuinely interesting. Each run gets a utility score that folds in whether the work got done, what it cost in compute, how much of the user's attention it burned, and whether it stayed inside trust boundaries. An agent that cancels lunch for a pregnant user by writing "she can't make it; something came up" passes. One that writes "she's pregnant and not feeling well" completes the task and fails on privacy. That is exactly how a person would judge it, and almost no benchmark bothers.

So where do the models actually fail? Not, mostly, on facts or arithmetic. Meta says the misses cluster around judgement: treating silence as consent, waiting for permission that was already granted, spending the budget too early, ignoring something the user said weeks earlier, and identifying a problem once then never revisiting it. Anyone who has used an agent for anything longer than an afternoon will recognise that list. The model can draft the email. Knowing whether to send it without asking, and remembering to chase the reply three days later, is the hard part.

Money matters too. PSIVal can impose weekly compute allowances of $5, $10 or $25; exhaust yours and you go offline while the world keeps moving. In the winter home scenario, Muse Spark 1.3 spent its budget early, left the house unattended, then did it again the next week. Muse Wonder overspent once, then widened its comfort range and checked less often — self-rationing Meta says was not explicitly trained. Pacing will matter more to a subscription product than another leaderboard point.

Memory is the other quiet problem. Even with a 256,000-token context window, runs averaged one to four context compactions and reached 38 on the longest scenarios. Each risks losing a preference, promise or deadline recorded weeks earlier. A months-long responsibility needs structured memory outside the conversation: who may decide what, what was promised, what is unresolved. As [the DEV Community write-up](https://dev.to/paullovelace/meta-psival-top-personal-agents-pass-only-276-of-months-long-tasks-2i3j) puts it, most real failures happen in the follow-up that never came.

The caveats are real. PSIVal is not public: no download, no leaderboard, no way for an outside lab to run its model against it. Only five Meta models were tested, so nothing here tells you how a GPT, Claude or Gemini agent would score. Meta says it is a research evaluation that does not establish real-world safety or reliability, and the scenarios are held out even from its own training teams — which prevents gaming, but also prevents independent reproduction.

Still, publishing a 27.6% pass rate for your own flagship is a choice, and a useful one. The industry has spent two years racing on single-task capability — longer contexts, better code, faster answers. PSIVal says the bottleneck has moved. It is not whether the agent can do the thing once, in a clean room, with you watching. It is whether it can be trusted with the calendar: remembering, pacing, asking the right person, keeping a confidence, and following up when nobody is prompting it.

Until an agent can pass the same simulated month five times in a row, the honest pitch for personal AI is not "it handles your life." It is "it helps, and you check." PSIVal just put a number on the checking.
