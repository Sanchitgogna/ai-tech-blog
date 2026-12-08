---
title: "Your AI agent's skills can finally move house. Its memory stays behind."
date: 2026-12-09
subtitle: "OpenAI, Microsoft, NVIDIA and Notion just promised portable context — the most valuable part of the deal is the part they left out."
tags: AI news, AI agents, interoperability
excerpt: "On December 7, four of the biggest names in AI signed a joint letter promising that the skills, instructions and knowledge you build into one agent will work in another. It's the right promise — and it carefully excludes the one thing that actually locks you in."
disclosure: false
sources:
- [PYMNTS — Tech Giants Team Up to Make AI Data Portable](https://www.pymnts.com/news/artificial-intelligence/2026/tech-giants-team-up-to-make-ai-data-portable/)
- [CIO — OpenAI, Microsoft, Nvidia push standards to let enterprises switch AI agents more easily](https://www.cio.com/article/4257901/openai-microsoft-nvidia-push-standards-to-let-enterprises-switch-ai-agents-more-easily.html)
- [Neowin — OpenAI, Microsoft, and NVIDIA want to make it easier for users to switch between AI agents](https://www.neowin.net/news/openai-microsoft-and-nvidia-want-to-make-it-easier-for-users-to-switch-between-ai-agents/)
- [AI Magazine — Microsoft, NVIDIA & OpenAI: Interoperable AI Agents](https://aimagazine.com/artificial-intelligence-ai/articles/microsoft-nvidia-openai-interoperable-ai-agents)
---

Everyone compares AI agents on the wrong thing. Which model is smarter, which is cheaper, which one wrote the better poem. Then they quietly stay put — because switching to a better agent means teaching it everything from scratch: your house style, your rules, your files, the weird shorthand your team uses. The model is the easy part. The context is the prison.

On Monday, December 7, four of the biggest names in AI — OpenAI, Microsoft, NVIDIA and Notion — signed a joint open letter promising to fix that. The initiative is called Interoperable Context, and it's a pledge to build standards so the context you build inside one agent can travel to another. The letter's own framing is hard to argue with: customers should be able to adopt a new agent "without recreating their instructions, skills, documents, and artifacts."

## What actually moves

The portable list is the stuff you build *around* an agent: the knowledge base it draws on, the plugins and skills you've connected, the instructions that shape how it works, and the documents and artifacts one agent creates that another should be able to read. Microsoft's Charles Lamanna put it in ownership terms: "Customers should own and control the data that powers their agents and be able to use it across the AI tools they choose." Notion's Ivan Zhao said the same thing more bluntly: "Customers' context belongs to customers, and it should work across every model and every agent."

There's one decision here that deserves credit. Instead of inventing a brand-new format, the initiative builds on standards developers already use — MCP, AGENTS.md, Agent Skills and Agent Plugins. That's the fastest way for a standards push to survive: the graveyard is full of beautiful formats nobody adopted. And the context layer is already becoming infrastructure regardless — Google is pushing all agent access to Workspace data through its own MCP servers from February 1, 2027. The plumbing is being laid whether or not anyone signs a letter.

## What doesn't move — and why it matters

Here's the part worth reading carefully, because it's where the honest limits live. The letter explicitly says conversation histories, memories, personalization and other internal states "need not be made interoperable." They may reasonably stay private inside one platform.

Fair on its face. Also, the part that does the actual locking in. The files are the luggage; the memory is the relationship. Counterpoint Research's Neil Shah put it to CIO with admirable bluntness: "You might be able to port your files to a rival agent, but leaving behind two years of learned behavioral memory will still feel like starting from scratch."

That is the test this initiative will eventually be judged against. Portable skills are a genuine improvement. But if the agent that knows how you work can't come with you, switching is still a rebuild — just a slightly cheaper one.

## The missing signature

There's one name absent from the letter that tells you a lot about how this coalition was assembled. Anthropic — the company that created MCP, the protocol the whole thing is built on — is not among the four signatories.

That doesn't doom the effort. MCP is open, and you don't need its author in the room to build on it. But the incentives explain the guest list. Microsoft sells the platform agents run on, and NVIDIA sells the chips underneath them; both win when agents are interchangeable, because interchangeable agents still need Azure, Windows and GPUs. For a model lab, portability cuts the other way — it makes switching models cheap. Every company in this letter benefits from context being portable. The one that benefits most from it staying put didn't sign.

## A letter is not a product

And that is the other honest caveat: nothing ships today. No new technical specification, no timeline, no governing body. What exists is a letter, a working group, a website, and an invitation for other companies to join.

CIO's reporting also flags the escape hatches, and they're worth keeping in mind. Vendors can build proprietary extensions on top of open standards, and premium features can quietly depend on metadata that only works with their own models. Shah again: "Every vendor loves open standards when they are trying to commoditize a rival's advantage, but that approach changes the moment it threatens their own margins."

There's a governance wrinkle too. Once agents start passing context across platforms, the old security boundary — one company, one system — starts fading. Gartner's Sumit Agarwal noted that a common data format may not be enough: payloads may also need to carry source details and identity and access controls, so each system can enforce the boundaries correctly. Portability without that is just a faster way to leak.

## The takeaway

This is the third interoperability move in two months on this blog's beat. Poppy, the agent-to-business handshake we covered in October and again in November, gave agents a way to talk to shops. Interoperable Context gives them a shared language with each other. The direction is real, and it's moving fast.

But judge it by the memory test, not the press release. When you can move your agent's memory — not just its filing cabinet — then switching is genuinely free, and the best agent wins on merit. Until then, this is a promise about the luggage. Useful, overdue, and not yet the whole story.
