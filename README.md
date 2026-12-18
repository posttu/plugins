# Posttu plugins

Use Posttu in your AI assistant to plan social content, manage a publishing calendar and work with automations.

| Plugin | What you can do | Access |
| --- | --- | --- |
| [Posttu](plugins/posttu/) | Manage channels, posts, inbox and listening | Posttu account |
| [Posttu Workflows](plugins/posttu-workflows/) | Inspect, draft and test automations | Posttu account |
| [Posttu Content Studio](plugins/posttu-content-studio/) | Write platform-specific content and accessible captions | No sign-in |

## Use a local checkout

Clone this repository and open its root in a compatible client. The [Codex](.agents/plugins/marketplace.json), [Claude Code](.claude-plugin/marketplace.json) and [Grok](.grok-plugin/marketplace.json) catalogs use paths relative to that root.

For Claude Code, run these commands from the repository root.

```sh
claude plugin marketplace add .
claude plugin install posttu@posttu-plugins
```

To try the skills without connecting a workspace, install `posttu-content-studio@posttu-plugins` instead.

## Connect a workspace

Posttu and Posttu Workflows are preconfigured to use `https://posttu.com/api/v1/mcp/public`. Sign in through OAuth, select your workspace and review requested access. Start with a read-only request such as “Show my scheduled posts for next week.” Review destinations and content before approving changes.

## Advanced MCP access

For platform-specific actions, data extraction, or custom AI workflows, you can connect an MCP client directly to Posttu’s full tool catalog.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[See the MCP setup guide](https://docs.posttu.com/mcp-server)

[Privacy](https://posttu.com/privacy) · [Terms](https://posttu.com/terms) · [Support](mailto:support@posttu.com)
