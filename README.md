# Posttu

Install [Posttu](plugins/posttu/) once to write social copy, plan campaigns, schedule posts, manage conversations, monitor mentions and build or debug workflows. The plugin includes 12 skills. Four editorial skills work from your brief without calling the workspace.

## Use a local checkout

Clone this repository and open its root in a compatible client. The [Codex](.agents/plugins/marketplace.json), [Claude Code](.claude-plugin/marketplace.json) and [Grok](.grok-plugin/marketplace.json) catalogs use paths relative to that root.

For Claude Code, run these commands from the repository root.

```sh
claude plugin marketplace add "$PWD"
claude plugin install posttu@posttu-plugins
```

Try “Turn this launch note into an X thread and a LinkedIn post.” Ask to save a draft only when you want to write to Posttu.

## Connect a workspace

Posttu is configured to use `https://posttu.com/api/v1/mcp/simple`. Sign in through OAuth, select your workspace and review requested access. Start with a read-only request such as “Show my scheduled posts for next week.” Review destinations and content before approving changes.

## Advanced MCP access

For platform-specific actions, data extraction, or custom AI workflows, you can connect an MCP client directly to Posttu’s full tool catalog.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[Simplified connector setup](https://docs.posttu.com/mcp-simple) · [Full MCP server](https://docs.posttu.com/mcp-server)

[Privacy](https://posttu.com/privacy) · [Terms](https://posttu.com/terms) · [Support](mailto:support@posttu.com)
