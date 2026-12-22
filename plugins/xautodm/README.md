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

## Messages, data and opt-out

- **It sends real messages.** Launching or resuming a campaign, and replying in an inbox, message people from your own
  X or Telegram account. The skills ask for your clear yes first. You are responsible for having a lawful reason to
  contact people and for following each platform's rules.
- **How it reaches X and Telegram.** This plugin only talks to XAutoDM's own API. XAutoDM works through the accounts you
  connected, using integration providers and not X's official API. X can limit accounts that automate; XAutoDM is not
  affiliated with X or Telegram.
- **Where lead data comes from.** Handles you provide, public X profiles, and Telegram groups your own account is in.
  Only members with a public @username are saved from a group. Your other private Telegram chats are never read.
- **How people are told, and how they opt out.** They get a normal DM from your named account, and can ignore or block
  you. Anyone can ask you, or xautodm@amplifyxlabs.com, to delete their data; they are removed from your lists and
  added to Do-Not-Contact.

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
