# XAutoDM Claude plugin

The Claude plugin for [XAutoDM](https://xautodm.com): work your X and Telegram cold DM outreach from Claude, with
lead lists, campaigns, Telegram group leads and one inbox for replies.

```
/plugin install xautodm --marketplace Amplifyx-Labs/xautodm-claude-plugin
```

Or from a terminal: `claude plugin marketplace add Amplifyx-Labs/xautodm-claude-plugin`, then
`claude plugin install xautodm@xautodm`.

It connects to XAutoDM's hosted MCP server (`https://new-api.xautodm.com/mcp`) and signs in with OAuth: no API key to
paste. See [plugins/xautodm](plugins/xautodm/README.md) for what it can do.

There is also a reporting-only plugin, [XAutoDM Reports](plugins/xautodm-reports/README.md), which reads results and can
pause a campaign but cannot send, launch or read messages.

MIT licensed.
