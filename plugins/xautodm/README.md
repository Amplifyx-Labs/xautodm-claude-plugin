# XAutoDM for Claude

[XAutoDM](https://xautodm.com) sends personalised cold DMs on X (Twitter) and Telegram from your own accounts, with
follow-ups, and keeps the replies in one inbox. This plugin connects Claude to your XAutoDM account.

## What Claude can do

- Read your dashboard, analytics, connected accounts, lead lists and campaigns
- Read your X and Telegram inboxes, and reply in existing conversations when you approve the exact text
- Create lead lists from handles, or from Telegram groups (keyword search or member scrape)
- Launch, pause and resume campaigns when you ask

Claude can't see or change billing, your plan or settings, connect or delete accounts, or make API keys. Daily caps,
Do-Not-Contact and no-repeat rules always apply.

## Install

```
/plugin install xautodm --marketplace Amplifyx-Labs/xautodm-claude-plugin
```

The first time a tool runs, Claude opens XAutoDM to sign in and asks you to allow the connection. You can disconnect
it any time in XAutoDM under Settings, API, Connected apps.

To add only the connector, without the skills, use this MCP server URL in Claude (Settings, Connectors):
`https://new-api.xautodm.com/mcp`

## Skills

- `/xautodm:today`: replies waiting, campaign progress and what needs you
- `/xautodm:inbox`: go through replies and send answers you approve
- `/xautodm:telegram-leads`: build a Telegram lead list from your groups

## Support

[Open an issue](https://github.com/Amplifyx-Labs/xautodm-claude-plugin/issues). Privacy policy:
https://xautodm.com/privacy. Terms: https://xautodm.com/terms.
