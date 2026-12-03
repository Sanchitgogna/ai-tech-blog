---
title: "The NSA just told America to change its locks — and AI is the reason"
date: 2026-12-04
subtitle: "Nothing is broken yet. That's exactly why the rush matters."
tags: AI news, AI safety, cybersecurity, post-quantum
excerpt: "On 2 December the NSA told national security systems to accelerate their move to post-quantum cryptography, after frontier AI labs disclosed findings that affect 'some cryptography currently in use'. Cloudflare pulled its deadline forward two years. Nothing is broken — yet."
disclosure: false
sources:
- [NSA / ONCD / CISA joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [Cloudflare blog](https://blog.cloudflare.com/project-quantum-leap)
- [Infosecurity Magazine](https://www.infosecurity-magazine.com/news/nsa-immediate-postquantum/)
- [Panorays](https://panorays.com/blog/nsa-cisa-post-quantum-advisories/)
---

On Tuesday, the US National Security Agency told the operators of America's most sensitive systems to start changing their locks. Not someday. Now.

The advisory — "Immediate Actions to Push Toward Post-Quantum" — tells operators of National Security Systems to prioritise the government's approved post-quantum suite, CNSA 2.0, map their quantum-vulnerable dependencies and write modernisation plans. From 1 January 2027, new purchases for those systems generally have to support it. Equipment that can't will be phased out by the end of 2030.

That alone would be routine. Post-quantum migration has been on the calendar for years. What made this week different is the sentence underneath it.

## The disclosure nobody will describe

In a joint statement the same day, the NSA, the Cybersecurity and Infrastructure Security Agency and the Office of the National Cyber Director said American frontier AI companies have disclosed discoveries that "impact the security of some cryptography currently in use."

The government won't say what, or which labs, or which cryptography — the NSA has not identified the companies, the affected algorithms or the details.

The same statement calms the room down: the agencies' current assessment, reached with the companies, is that recent advances "do not present an immediate and widespread threat" to that cryptography. So: something real enough to disclose, not dangerous enough to panic about. The gap between those two clauses is where this whole story lives.

Eight of the biggest names in tech — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle — issued their own joint statement the same day, backing the guidance and urging organisations to accelerate.

## Why AI, and why now

For a decade, the post-quantum argument was about quantum computers. A machine big enough to break today's public-key encryption doesn't exist yet, but encrypted traffic can be recorded now and decrypted later — the "harvest now, decrypt later" problem the NSA cites. So you migrate before the machine arrives, because the data is already being collected.

AI has added a second reason. The same frontier models that are solving open problems in mathematics — we wrote two weeks ago about Claude's claimed proof of the Riemann Hypothesis — are now probing the structures that cryptography is built on. The joint statement is explicit about the link: frontier models have "demonstrated the capability to solve some of the most complex and previously unsolved problems in the field of mathematics," and those capabilities "have real implications" for the cryptographic systems securing our infrastructure.

## Cloudflare just moved two years

The clearest signal came the next day. Cloudflare announced it will be fully post-quantum in 2027, pulling its deadline forward from 2029. It cited its own risk analysis, the government's joint statement, and — in its own words — "AI-accelerated research" as the second reason to move faster.

The new timeline: key systems post-quantum-ready by the end of 2026, the first post-quantum Merkle Tree Certificates in Q1 2027, post-quantum JWT tokens and authenticated TLS and SSH by Q2, and everything fully post-quantum by the end of 2027, with critical vendors mandated to follow. Some 73% of human connections to its network already use post-quantum encryption.

Cloudflare has been doing this longer than almost anyone, and its reasoning is candid: encryption first, because recorded traffic can be decrypted later; authentication second, because breaking it later doesn't expose conversations that already happened. AI-accelerated research changed that ordering: if the maths under the certificates starts looking shakier, the second half of the job stops being something you can leave for later.

## The honest version of the story

Here's what the week actually adds up to, stripped of the alarm and the reassurance:

The standards exist — NIST finalised ML-KEM, ML-DSA and SLH-DSA in August 2024. The Cryptography Incident Review Group assessed the recent lattice findings on 30 November and concluded the attack is "galactic" in scale — it needs large-scale quantum computation and falls far short of breaking ML-KEM and ML-DSA today. It also expects the attacks to improve, and calls that the key open question. The rumour mill went further this week — claims that AI had cracked RSA-2048 — and nobody has substantiated those.

The threat is not a single event but a curve: AI getting better at the maths, and quantum computers getting bigger, on converging timelines. The migration will take years, not weeks — the UK's National Cyber Security Centre urges large organisations to have a plan by 2028 and finish by 2035 — and the hardest parts are the ones you can't patch: firmware signatures and hardware roots of trust baked into long-lived devices.

For most people reading this, there is nothing to do today. Your bank, your email, your messages — none of that changes this week. The action is upstream: vendors, procurement, the unglamorous inventory work of figuring out where your cryptography actually lives, including inside other people's products. The NSA's checklist starts there for a reason.

But the framing has shifted. For years, post-quantum was a quantum-computer problem with a date nobody could set. Now it's an AI problem with a trend line you can watch. The government isn't saying the locks are broken. It's saying the people who pick locks just got a lot better at maths.

The NSA's word for the timeline was "immediate." Cloudflare's answer was two years early. Everyone else gets to decide how long "eventually" is allowed to mean.
