---
title: An AI attack just shut down the help desk. The keys it stole never needed a password.
date: 2026-12-24
subtitle: Ivanti took its cloud service desk offline with no return date after attackers harvested customer integration credentials and walked into Microsoft 365.
tags: AI news, AI safety, cybersecurity, AI agents
excerpt: Ivanti suspended all its cloud ITSM environments after an automated, AI-driven attack stole customer integration credentials. The stolen keys sign in as applications, so there was no password to guess and no MFA prompt to stop them.
disclosure: false
sources:
- [Help Net Security](https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/)
- [The Hacker News](http://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)
- [ITdaily](https://itdaily.com/news/security/ivanti-itsm-cloud-shutdown-ai-attack/)
---

The help desk is down because the help desk was the way in.

Ivanti has suspended all of its commercial cloud IT Service Management environments — the platform companies use to run support desks and handle tickets — after attackers got into a database of credentials customers had shared with it. [Help Net Security](https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/) reports that 13 environments were listed under "Major Outage" on 23 December, the asset-management service built on the same platform is offline too, and there is no date for bringing any of it back.

Vendors hate saying "we don't know." Ivanti said it anyway: it does not want to give customers a date it cannot stand behind, according to [The Hacker News](http://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html). Disaster recovery was not an option because of the nature of the attack, and customers cannot even export their open tickets, [ITdaily](https://itdaily.com/news/security/ivanti-itsm-cloud-shutdown-ai-attack/) reports. When the tool you use to track incidents becomes the incident, you track it in a spreadsheet. It is always a spreadsheet.

## No password, no prompt, no problem — for the attacker

A service desk is only useful if it connects to everything else: email, directories, login systems, business applications. Those connections run on integration credentials — application secrets that let software sign in as itself, without a human typing anything.

That is what was in the database. And an application secret is a wonderful thing to steal, because whoever holds a valid one can authenticate with no user password and no multi-factor prompt. The front door has a guard. The loading dock just has a keypad, and the code was in a filing cabinet that just got emptied.

Microsoft, which is tracking the campaign as Storm-3429, says the earliest successful sign-in it observed was on 18 December, followed by a larger wave from 19 December. Most of the sign-ins worked first try, which in Microsoft's view strongly suggests the attackers already held valid client secrets before they started. They signed in through the applications linking Ivanti to Microsoft 365, then moved fast: looking up users, administrator roles and other applications through Microsoft Graph within minutes, searching mailboxes in some tenants for words including "password", "secret" and "VPN", and retrieving selected messages. In a smaller group of tenants with Azure access, they obtained storage account keys. They also tried to add their own secrets and certificates to other applications — mostly failing, sometimes succeeding, and later signing in with credentials they had added themselves.

The attackers were not just using stolen keys. They were cutting new ones.

## The AI part, with the caveat attached

Ivanti calls this "an automated attack originating from AI tooling, including at least ARTEX, that has abused legitimate functionality", and says it does not currently believe a zero-day vulnerability was used. ARTEX is described in reporting as an open-source framework that lets AI agents break into systems on their own. Microsoft's threat intelligence team assesses that the actor used an agentic offensive framework to automate the activity, combining compromised application credentials with AI-enabled tooling to accelerate reconnaissance and access without interactive user sign-ins.

The honest caveat: how the attackers got into Ivanti is not established in the reporting so far, and Ivanti has not published evidence for the AI attribution. "AI did it" is also a more flattering story than "our credential database was reachable." Both can be partly true. The automation is the accelerant; the credential store was the fuel. An agent cannot search a mailbox for "password" until somebody hands it a key that opens the mailbox.

The timeline is ugly. Suspicious activity surfaced on 17 December in one environment. By 20 December it was in more, with logins initially from Hong Kong, China and Singapore. Ivanti suspended the service on 21 December; on 22 December every commercial customer was told to consider shared credentials compromised. Hundreds reported exploitation attempts. Ivanti says credentials were used against a limited number of environments, and one customer's data, including tickets, may have been affected. Whether data was taken is not established.

## What customers are being told to do

The advice is unglamorous and correct. Treat every shared credential as leaked and rotate it now, starting with email and identity, without waiting for the service to return. Ivanti's list covers 30 credential types, from SMTP and LDAP passwords to keys for SAP, Salesforce and GitHub. Block any traffic that appears to come from the platform. Review sign-in logs from 20 December onward, and check every application in the tenant — including ones unrelated to Ivanti — for credentials added since 17 December that nobody authorised. Rotating the stolen key does nothing about the spare key added to a different door.

## The takeaway

For years the security pitch has been about the human: stronger passwords, MFA everywhere, train staff not to click. None of it was in the room here. The weak point was machine-to-machine trust — quiet, over-permissioned integration accounts nobody reviews because they never complain and never trigger a login prompt.

AI did not invent that weakness. Agentic tooling changes the speed and scale: hundreds of customers probed, mailboxes searched, persistence attempted, in days, over Christmas, when half of every IT team is on leave.

So the January question, whatever you run: which applications can sign in as themselves, what can they reach, and when did anyone last look at the list? If the answer is a shrug, you have found your loading dock.
