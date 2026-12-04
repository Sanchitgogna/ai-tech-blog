---
title: "Microsoft just built a coding agent that beats Claude Code by doing almost nothing"
date: 2026-12-05
subtitle: "Freehand hands the model a shell, its own memory and a bill — and wins in all 11 settings."
tags: AI news, AI tools, coding, AI agents
excerpt: "A Microsoft Research paper shows a stripped-down harness called Freehand outscoring Codex, Claude Code and Gemini CLI in all 11 benchmark settings — by 5.1 points on average, at 49% lower cost. The trick: it decides almost nothing, and lets the frontier model decide the rest."
disclosure: false
sources:
- [Freehand project page](https://microsoft.github.io/FreeHand/)
- [i10X News — analysis of the Freehand paper](http://i10x.ai/news/freehand-agent-harness-codex-claude-code-cost-study)
- [Medium — Sajjad Pakdamansavoji on Freehand](https://medium.com/@sajjadpakdamansavoji/freehand-beats-codex-claude-code-and-gemini-cli-by-letting-frontier-models-decide-8b8b851bf5d6)
---

Every coding agent you have used lately is, under the hood, a very expensive babysitter. The model does the thinking, and then a thick layer of software — the harness — tells it how to think: which tools exist, what order to work in, how long a command may run. A new paper from Microsoft Research and three Chinese universities asks a rude question: what if that layer is now doing more harm than good?

Their answer is a harness called Freehand. It is built on one rule: give the model a shell, its own memory, and a meter — and let it decide everything else. The prompt describing the runtime is about 200 words and prescribes nothing. There is exactly one tool: `bash`, where the model sets the timeout of each command itself. The conversation history lives in a file the model can edit and prune itself. A one-line footer after every turn reports tokens, cost and elapsed time. Permissions and budgets stay with the host. That is the whole harness, and the code is public under an MIT licence.

## The numbers that got everyone's attention

Across five benchmarks and three frontier model families (GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon), Freehand outscored each model's own first-party harness in all 11 settings: by 5.1 points on average, at 49% lower cost per task. It was also fastest on average. The paper, "Freehand: The Bitter Lesson Comes to Agent Harnesses", was submitted to arXiv on 1 December and became the week's top paper on Hugging Face Daily Papers.

To understand why, look at what the incumbents carry. Codex starts every session with about 15,100 tokens of fixed instructions and 23 tools. Claude Code carries about 8,500 tokens and 22 tools. Gemini CLI is around 9,500 tokens and 16 tools. Freehand's fixed prefix is about 350 tokens — and every token is re-sent on every turn, so the overhead compounds for the whole session.

On OSWorld 2.1, a desktop benchmark, Freehand with GPT-6-astra scored 76.2% at $3.96 per task; Codex scored 68.3% at $14.94. On Terminal-Bench 4 with Opus 5.5, Freehand scored 61.9% against Claude Code's 54.9%.

## Four ways the scaffolding gets in the way

First, the click tax. Asked to book two rail tickets in a desktop app, Codex spent a separate tool call on every action, screen capture and image view: 430 calls, $57.45 — and the booking failed. Freehand wrote scripts that batched clicks, typing and screenshots into single bash calls and booked the tickets for $9.95.

Second, the context tax. OpenCode's read tool loaded a 78-page financial filing into context, and because context is re-sent on every call, the run burned 9.09 million input tokens and $13.09. Freehand converted the filings to text on disk and grepped for the lines it needed: 1.16 million tokens, $2.66, same final score.

Third, the timeout tax. A bash-only harness called mini-swe-agent hard-codes a 30-second command timeout, so one long job became 334 polling steps across 403 calls, costing $70.77. Freehand set its own timeout, waited up to 24 minutes in a single call, and finished in 42 calls for $2.28.

Fourth — and strangest — the refusal tax. On a benign task, scoring and ranking ten protein-docking poses, swapping in only Codex's system prompt made the model refuse on the first turn in 10 of 10 runs. With Freehand's 200-word prompt, the same model completed the task in 10 of 10. Nothing in the Codex prompt mentions biosecurity — a long prescriptive prompt can trip a model's caution in ways nobody intended.

## The result that keeps it honest

Here is the twist. On cheaper, weaker models, the vendor harnesses still win. On Terminal-Bench 4, Codex beat Freehand by 5.7 points with GPT-6 Sol, Claude Code led by 6.7 points with Claude Sonnet 5.5, and DeepSeek's harness led by 5.1 points with DeepSeek V4.1 Flash. The same DeepSeek harness trailed Freehand by 5.8 points on average across the frontier settings.

The authors' line: for weaker models the presets are a crutch; for frontier models they have become a cage. Where exactly a model gets strong enough that the scaffolding starts costing more than it saves is unknown.

## What to actually do with this

A few caveats before anyone deletes their harness on Monday. This is a preprint, not peer-reviewed, and the authors built the thing they are testing — though the code is public, and nobody outside the team has rerun the claims yet. Benchmarks are not your codebase: every task ends with an automatic verifier, and Freehand ran in isolated sandboxes. A raw shell with no per-tool approval prompts puts all the weight on the host's permissions and sandboxing. And some margins are thin — on Terminal-Bench Science with Opus, Freehand scored 55.2% against Claude Code's 54.3%.

The practical takeaway is cheap to test. If you build agents on a flagship model, audit what your harness adds on every turn: tokens of fixed instructions, tools, timeouts, compaction rules. Run a handful of your own tasks through a stripped-down loop and compare. If you run smaller or cheaper models, keep the presets — the paper says they still help there.

For two years the agent conversation has been about what to add next. Freehand asks what you can take away. As models get stronger, the best harness may be the one that decides the least.
