---
name: check
description: "Check the health of an XAutoDM account: accounts that need attention, stalled or paused campaigns, and campaigns worth pausing."
argument-hint: "[campaign or account name, or blank for everything]"
---

Check the user's XAutoDM account.

1. `list_accounts`: list accounts that are paused, need reconnecting or have reached their daily limit.
2. `list_campaigns`: list campaigns that are paused with people left, have many failures, or are nearly finished.
3. If a running campaign has a problem, offer to pause it. Call `pause_campaign` only after the user says yes to that campaign.

Reconnecting an account and launching or resuming a campaign are done in the XAutoDM app, not here.
