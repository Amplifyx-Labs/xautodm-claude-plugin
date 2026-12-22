# XAutoDM Reports by AmplifyX Labs

Reporting for [XAutoDM](https://xautodm.com) users. It lets Claude read the results in your own XAutoDM account, and
pause a campaign. Made by AmplifyX Labs, the company behind XAutoDM. Not affiliated with X Corp. or Telegram.

## What Claude can do

- Read your analytics: messages sent, replies, reply rate and calls booked, with progress per campaign and messages
  sent per account
- Read the status, daily limit and messages sent today of your connected accounts
- Read the names and sizes of your lead lists, and your campaigns with their settings and progress
- Pause a campaign when you ask

## What it can't do

- Send a message or a reply, or launch or resume a campaign
- Read your conversations, or see who is on a lead list or received a message
- Collect leads, or search or scrape anything on X or Telegram
- See or change billing, settings or connected accounts

These limits are enforced by XAutoDM's server: the sign-in for this plugin gives a reporting-only key, which every
other endpoint refuses.

## About XAutoDM

XAutoDM itself is an outreach product: in its own app, customers set up direct message campaigns on X and Telegram.
None of that is available through this plugin. The plugin talks only to XAutoDM's own API, about data already in your
XAutoDM account, and makes no requests to X or Telegram.

## Install

```
/plugin install amplifyx-xautodm-reports --marketplace Amplifyx-Labs/xautodm-claude-plugin
```

You need an XAutoDM account. The first time a tool runs, Claude opens XAutoDM to sign in and asks you to allow the
connection. Disconnect it any time in XAutoDM under Settings, API, Connected apps.

To add only the connector, use this MCP server URL in Claude: `https://new-api.xautodm.com/reports/mcp`

## Try asking

- "How did my campaigns do? Which one has the best reply rate?"
- "Do any of my accounts or campaigns need attention?"
- "Pause the campaign called Founders October."

## Skills

- `/amplifyx-xautodm-reports:report`: overall results and results by campaign
- `/amplifyx-xautodm-reports:check`: accounts and campaigns that need attention

## Data

Claude receives the figures and names listed above, and your campaigns' settings, which include the message you wrote
and the source you chose, such as a profile or keyword. It doesn't receive leads, recipients or conversations. The
connection's key is stored as a one-way hash. Privacy policy: https://xautodm.com/privacy. Terms: https://xautodm.com/terms.

## Troubleshooting and support

If Claude says the connection is not valid, disconnect it in XAutoDM and connect again. For anything else,
[open an issue](https://github.com/Amplifyx-Labs/xautodm-claude-plugin/issues) or email xautodm@amplifyxlabs.com.
