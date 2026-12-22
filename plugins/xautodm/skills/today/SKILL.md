---
name: today
description: "Your XAutoDM outreach today: replies waiting on X and Telegram, how campaigns are doing, and what needs you."
argument-hint: "[account handle, or blank for all]"
---

Give the user their XAutoDM outreach plan for today. Read only: change nothing without asking.

1. `whoami`, `list_accounts` and `get_dashboard`. Note accounts that are disconnected or at their daily cap.
2. `list_campaigns`: say which are running, paused or finished, with progress. Flag a paused campaign with leads left.
3. Replies: `list_x_conversations` for X accounts and `telegram_inbox` for Telegram accounts. List who replied, newest first, with one line on what they said.
4. Suggest the next three things to do, such as answering a reply or resuming a campaign.

Offer to draft replies (the `inbox` skill). Never send, launch or resume without the user's clear yes.
