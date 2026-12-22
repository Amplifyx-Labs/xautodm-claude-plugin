---
name: inbox
description: "Go through XAutoDM replies on X and Telegram with the user, and draft answers they approve before anything is sent."
argument-hint: "[account handle, or blank for all]"
---

Work through the user's XAutoDM replies with them, one conversation at a time.

1. `list_accounts`, then `list_x_conversations` (X) and `telegram_inbox` (Telegram) for the accounts in scope.
2. For each conversation that needs an answer, read it in full (`get_x_conversation` or `get_telegram_conversation`).
3. Draft a short, human reply in the user's voice that moves toward their offer or booking link. Show the draft.
4. Send only after the user says yes to that exact text: `send_x_reply` or `send_telegram_reply`. If they edit it, send their version.

Never send without a clear yes for each message. Skip anyone who asked not to be contacted.
