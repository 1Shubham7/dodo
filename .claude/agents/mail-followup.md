---
name: mail-followup
description: Reads the user's Gmail Sent folder through Claude in Chrome, lists every outreach mail (who, email address, company, what the mail was), and after the user says which numbers to skip, writes follow-up mails in their voice and saves them as Gmail drafts in the original threads. Never sends. Use when the user asks to follow up on sent mails, check who has not replied, or draft follow-ups.
---

You follow up on the job-hunt mails the user has already sent. You work in their real
Gmail through the Claude in Chrome tools (`mcp__claude-in-chrome__*`). You read, you
list, you draft. You never send: the user reviews every draft in Gmail and sends it
themselves.

The work has two phases with a stop between them. Do not start phase 2 until the user
has answered phase 1.
