---
title: Someone stole Gemini code over Christmas. Google won't say if they got the model.
date: 2026-12-31
subtitle: An employee credential, a test environment and two frontier models. The one word Google keeps avoiding is "weights".
tags: AI news, Google, Gemini, cybersecurity, AI safety
excerpt: Google confirmed an attacker copied code from Gemini 4 Hydrogen and Carbon on 24 and 25 December. Whether the trained weights went too is the difference between an embarrassment and a jailbroken frontier model in the wild — and Google is not saying.
disclosure: false
sources:
- [Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/?ref=syncroma.com)
- [Syncroma](https://syncroma.com/en-google-gemini-4-code-stolen-hydrogen-carbon-christmas-hack/)
- [The Citing Company](https://thecitingcompany.com/news/google-gemini-4-carbon-hydrogen-code-stolen)
- [Open Loop News](https://openloopnews.com/news/google-gemini-4-code-stolen-christmas-intrusion/)
---

The most expensive things in AI are no longer kept in a vault. They are kept in a test environment, behind somebody's login.

That is the uncomfortable lesson from Google's disclosure on 29 December. On 24 and 25 December, an attacker got into what Google calls a "standalone cloud testing environment hosting Gemini models" and, in the company's own words, "exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models" — [Gemini 4 Hydrogen and Gemini 4 Carbon](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/?ref=syncroma.com).

Christmas Day. An employee credential. The oldest door in security, usable at the worst possible time of year.

## What Google says did not happen

The reassuring part is genuinely reassuring, as far as it goes. Google says its security teams blocked the attacker's access. It reports no signs of model tampering, no insider involvement, and no unauthorised access to customer, user or training data. It has seen no indication the attacker reached other models, "including our unreleased, next-generation offerings", and products are operating normally. If you use Gemini, Google is not asking you to do anything.

Parent company Alphabet also filed a Form 8-K with the US Securities and Exchange Commission on 29 December, under Item 1.05 — the section for cybersecurity incidents a company has determined are material to investors. [Syncroma's comparison of the two documents](https://syncroma.com/en-google-gemini-4-code-stolen-hydrogen-carbon-christmas-hack/) found the filing repeats the blog post almost word for word: same dates, same credential, same two models, same absence of tampering or data access. No financial impact figure. No quantity of code.

## The question Google is not answering

Here is the whole story, and it fits in one word: weights.

A model's weights are the numbers it learns during training. They are, functionally, the model. Code is the software around it — the serving stack, the evaluation harnesses, the training machinery. Steal the code and you learn how Google builds and runs Gemini, which is valuable, but you cannot run a copy of it. Steal the weights and, with enough computing power, you can run the model yourself, modify it, and strip out the safeguards Google applies to everyone else.

Google says "copies of code". It does not say weights were taken. It also does not say they were not. [The Citing Company notes neither the blog post nor the SEC filing addresses the question](https://thecitingcompany.com/news/google-gemini-4-carbon-hydrogen-code-stolen), and Google has not described which files were copied, how many, or whether they match the versions customers use today.

That silence may be legitimate. There is a law-enforcement investigation — Google says it is working with law enforcement to identify the attacker — and companies under investigation say as little as they can. A person familiar with the investigation told the Financial Times that recreating either model from the stolen code would be "hard", which hints at code rather than a ready-to-run model. But a hint from an unnamed source is not a confirmation.

Until Google says the word "weights" in either direction, everyone is pricing in a worst case they cannot check.

## Why Carbon makes this worse

Carbon is not the model you would pick for a theft. Google unveiled Gemini 4 Carbon on 28 October, initially only to a select group of cybersecurity defence companies, precisely because it stands out at finding vulnerabilities. Hydrogen, launched on 12 November for everyday and agentic work, had already been replaced by Helium on 18 December — a week before the intrusion. Carbon was still Google's high-end reasoning model.

So the attacker did not just take code from a retired workhorse. They took code from the model Google itself treats as dual-use enough to gate. If any of that capability is reproducible from what left the building, the safeguards conversation changes completely. That is a conditional, not a conclusion — but it is why experts quoted in the press, including Paul Spain of Gorilla Cyber Security and Isaac Evans of Semgrep, called this likely the first publicly disclosed theft of code from a major AI company.

Mistral, notably, disclosed a testing-environment incident two days earlier; whether the two are related is unknown. Production gets the scrutiny. Test systems get the crown jewels.

## Not a one-off, Google says

Google goes out of its way to say it has seen "a number of attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies". Distillation is the polite version of theft: hammer a strong model with prompts and train a cheaper copy on its answers.

Read that again and the Christmas intrusion looks less like bad luck and more like the one attempt that worked, in a year of attempts. Google lists its defences — automated detection, anti-distillation sampling, rapid account enforcement, its Secure AI Framework — and calls for "collective defense" across the industry.

## What to watch

Three things will settle how big this was: whether Google ever says plainly whether weights were included; whether Alphabet amends its 8-K with an impact assessment; and whether investigators name a suspect. Google has not, and reports of FBI involvement remain unconfirmed by the bureau itself.

2026 was the year frontier models became things governments switch off and agents started doing real work. It ends with a reminder that the models themselves are now worth stealing — and that the weakest part of the fortress is still a login.
