---
name: telegram-leads
description: "Build a Telegram lead list in XAutoDM from the groups an account is in: keyword search or a member scrape."
argument-hint: "[keywords or group name]"
---

Help the user turn Telegram groups into an XAutoDM lead list.

1. `list_accounts` and pick a connected Telegram account; then `list_telegram_groups`.
2. Ask what they want:
   - People talking about a topic: `search_telegram_groups` with their keywords over 1, 6, 12 or 24 hours. Show a few matches first.
   - Everyone in a group: `scrape_telegram_group_members` without `saveAs` as a preview.
3. When the user is happy, run it again with `saveAs` set to the list name they choose, and report how many leads were saved.
4. Point out that messaging them needs a campaign, which the user sets up in XAutoDM. Never launch one without a clear yes.
