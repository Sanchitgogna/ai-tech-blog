---
title: Anthropic hid a device check in Claude Desktop. Enterprise users were exempt. You weren't.
date: 2026-12-30
subtitle: The anti-fraud test is off and the data is being deleted. The encrypted file, the missing off switch and who got left out are the story.
tags: AI news, Anthropic, Claude, privacy, AI tools, how-to
excerpt: For twelve days, Claude Desktop quietly inspected some people's computers for signs of account fraud. Anthropic has switched it off — but how it was shipped tells you whose trust the company protects first.
disclosure: false
sources:
- [gHacks](https://www.ghacks.net/2026/12/29/claude-desktop-umber-finch-device-check/)
- [Sulat](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)
- [AI Tools This Week](https://aitoolsthisweek.com/claude-desktop-device-check)
---

The worst software updates are the ones you learn about because a stranger took the app apart. That happened to Claude Desktop this week. Developers found an encrypted file in the app called `umber-finch.bin`, opened it, and published what it could do. Anthropic confirmed it was real, turned the test off, and shipped updates on 28 December with the module removed. The short version is reassuring. The longer version is not.

## What Anthropic says happened

According to [Anthropic's own explanation, summarised by AI Tools This Week](https://aitoolsthisweek.com/claude-desktop-device-check), this was a fraud-prevention test that ran from 15 to 27 December on fewer than 10% of Free, Pro, Max and Ultra accounts. The target was account abuse: fake accounts created in bulk and resold to banned users, or to people in regions Anthropic does not support.

It did not, Anthropic says, read chats, documents or anything typed. It collected device-level material: hashed machine identifiers and security-chip keys, hardware details, operating system, disk-encryption and antivirus status, network type including VPN or proxy use, time zone, language and country, and whether the computer was accessed remotely or managed by an employer or school.

The test is off and the data is being deleted, except where the law requires Anthropic to keep it. Similar code in the iOS and Android apps is also off. So far, so ordinary: device fingerprinting for fraud is standard practice. If that were the whole story, there would be no story.

## What the file could do is wider than what Anthropic says it did

Researchers who opened the module ran it offline and got 136 fields from 153 system queries, [gHacks reports](https://www.ghacks.net/2026/12/29/claude-desktop-umber-finch-device-check/). That list reached further: debugger and virtual-machine indicators, loaded modules compared against injection tools, Secure Boot, TPM and BitLocker status, hosts-file changes, proxy and remote-access settings, and counts of keyboard and mouse activity over five seconds — counts only, not which keys were pressed.

Two caveats cut in Anthropic's favour. Capability is not collection: in the one real server exchange made public, captured on 25 December, Anthropic asked for 26 checks, not 136, and [Sulat](https://news.sulat.com/2026/12/28/claude-desktop-device-check/) found no capture showing all 136 sent. And having the file does not mean the check ran; it needed a server key, and only some accounts were selected.

But Anthropic wrote the sentence it cannot walk back: the code "was broader than the test required, and could have allowed for access to data that we did not collect."

Users were asked to trust not just what was collected, but what encrypted code *could* have collected, from a server-side list that could change each run.

## No notice, no switch

The check had no user-facing off switch, and turning off analytics did not stop it. Sulat searched Anthropic's privacy policy for keyboard, mouse, hardware, antivirus and fingerprinting; none of those words appear. The policy covers device type, operating system, time zone, internet address and "probabilistic identifiers", and says data is used to investigate fraud — a general umbrella under which a 136-field device inspection apparently fits.

Addy Osmani, who works on Claude Code at Anthropic and confirmed the test on 27 December, said he was not involved in shipping it, pushed for it to be turned off once he learned of it, and felt it was "overzealous in what was being collected". George Kurtz, who runs CrowdStrike — which announced a security add-on for Claude Cowork, part of this same app, in November — put it this way: "Trust. Earned in drips. Lost in buckets. That's one big bucket."

## Notice who was exempt

Read who was *not* in the test: Team and Enterprise accounts, API accounts, Claude Code in the terminal, Claude for Government, and Claude on third-party platforms.

Every customer with a contract or compliance team was left alone. The experiment ran on personal accounts. A personal plan on a work computer may have been included, so your employer's machine could have been inspected because you signed in with your own account.

That is not a conspiracy; it is the path of least resistance. Enterprise customers would have noticed and had contractual grounds to act. Individuals mostly would not notice — and didn't. For a company that built its brand on being the careful, safety-first lab, care apparently scales with contract size.

## What to do

Update the app: stable channel 20.3155.2 or later, latest 20.9373.0 or later, staggered 19.39161.8 or later. Version 20.3155.1 still has it. Check the About screen rather than trusting the auto-updater, especially on Linux or a work-managed machine.

Claude in a browser cannot read your machine ID or security chip, though websites can still fingerprint a browser. If your account was suspended this month, appeal: Anthropic has acknowledged some legitimate accounts were caught in its anti-abuse push, though it has not said whether this test caused any bans. Nor is it clear whether a more transparent version returns, though Osmani's promise to share more if this becomes part of abuse prevention suggests one probably will.

Fine. Fraud is real, account farms are real, and no company must let resellers strip-mine its service. But there is a version of this that starts with a public explanation, a privacy policy naming what is collected, and a switch for people who would rather not. Anthropic skipped all three, encrypted the evidence, and exempted the customers who could have pushed back.

The test is off. That lesson is still running.
