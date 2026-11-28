---
title: "Google asked AI the easy questions. The best model failed 1 in 13."
date: 2026-11-29
subtitle: "Humanity's First Exam measures the floor, not the ceiling — and the floor is where the rest of us live."
tags: AI news, benchmarks, Google, explainer
excerpt: "Google DeepMind's new Humanity's First Exam asks frontier models questions a teenager could answer — then asks them again, and again. The best model on Earth, GPT-6.2 Astra, keeps a perfect record on just 92.4% of question families."
disclosure: false
sources:
- [Google DeepMind blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/)
- [TechRepublic](https://www.techrepublic.com/article/news-google-humanitys-first-exam-ai-benchmark/)
- [MLQ](https://mlq.ai/news/deepminds-humanitys-first-exam-top-ai-models-stumble-on-easy-tasks/)
---

There's a joke in AI circles that the models can prove theorems and still can't count the mugs in a photo. Google DeepMind just turned that joke into a benchmark — and the punchline is worse than you'd think.

[Humanity's First Exam](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/), launched on November 24, is deliberately the opposite of the famous Humanity's Last Exam, the 2,500-question gauntlet of expert-level maths and science. HFE asks questions a bored teenager could answer: which mugs in a photo have no steam rising from them, what colour is the third letter of each word on a neon sign. The catch is that it asks them again, and again, and again — and then asks a slightly different version of the same question, and counts you out the moment you slip once.

That's the point. Every mainstream benchmark measures whether a model *can* solve a problem. HFE measures whether it will solve it *every time*. In real life, that's the only version of the question that matters. Nobody cares that your AI counted the invoices correctly on Monday if it counts them wrong on Tuesday.

The test is built from 544 text and image prompts, grouped into 136 families of four: one seed question plus three variations that change the wording, the objects, or the layout. Each prompt was checked by human raters first — a question only made the cut if at least three of four people answered it correctly. The headline score, family pass^4, only credits a family when all 16 sampled answers — four attempts on each of four related prompts — are correct.

The results should end the argument about whether benchmark scores mean anything. Ask a frontier model once and the top five look nearly identical: 96 to 98 percent correct. Ask them to do it every time and the picture splinters. OpenAI's GPT-6.2 Astra, the best of the 18 models tested, kept a perfect record on 92.4 percent of families. Its stablemate GPT-6.2 Sol managed 86.9 percent. Google's own Gemini 4 Neon scored 85.8 percent — beating its flagship sibling Gemini 4 Carbon, which managed 80.5 percent. Anthropic's Claude Fable 5.2 came in ninth at 73.7 percent, and Claude Opus 5.5 dropped to 63.0 percent despite getting 91.2 percent right on a single attempt. The cheapest model in the test, Gemini 3.5 Flash-Lite, scored 18.6 percent.

DeepMind calls the spread between "can do it once" and "does it every time" the Family Reliability Gap, and across the 18 models it ran from 7.6 to 80.1 percentage points. About half of the shortfall, the researchers say, comes from prompts a model always gets wrong; the other half is pure flakiness — right answer on Monday, wrong answer on Tuesday, same question.

So what actually goes wrong? Mostly, the eyes. About 73 percent of wrong answers were visual perception errors: misjudging positions, directions or paths in an image (31 percent) and miscounting objects (23 percent). More thinking time helped with maths and text, but barely moved the needle on vision — a model that can't see the overlapping mug doesn't learn to see it by thinking harder. And in 8 percent of wrong answers, the model answered the famous version of a puzzle instead of the one in front of it, or accepted a false premise rather than pushing back.

There are caveats, and DeepMind is upfront about them. The questions were deliberately picked to expose weak spots, so these scores are a stress test, not an estimate of how often your chatbot fails on an ordinary Tuesday. The tests were single-turn, with no tools or multi-step workflows — things that in practice help a system recover from a mistake. And the error labels were assigned by an AI judge (Claude Fable 5.2, ironically) and spot-checked by hand, so the breakdowns are approximate.

But the direction of travel is what matters, and it's awkward for the whole industry. The last month of AI news has been a parade of ceiling-raising: a model that proves theorems, one that designs proteins. HFE is the first widely watched test that measures the floor instead — and the floor is where normal people actually live. Counting items in a photo, reading a sign, following a list of instructions: these are the jobs AI gets handed millions of times a day, usually without a human double-checking.

The practical takeaway is almost embarrassingly simple, and DeepMind's own write-up more or less says it: treat a single confident answer as a sample, not a verdict. Ask important questions twice. Rephrase them and see if the answer holds. Check counts and positions against the original image yourself.

Google is keeping the test alive: 112 of the 544 prompts are public and 432 are held back for private scoring, and a three-week Kaggle competition running until December 15 invites anyone to submit everyday questions that today's models still get wrong. A benchmark that measures reliability only works if the models can't cram for it.

The deeper lesson is for the people buying and building with these models. A leaderboard that ranks models by their best day is a marketing chart. The number worth shopping on is the worst day — how often the model gets the easy stuff right when nobody's watching. On that test, right now, the best AI on Earth fails about once in thirteen tries. Impressive, and nowhere near good enough.
