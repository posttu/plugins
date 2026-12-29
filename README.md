# Posttu

Install [Posttu](plugins/posttu/) once to write social copy, plan campaigns, schedule posts, manage conversations, monitor mentions and set up single-channel social rules and diagnose workflow runs. The plugin includes 12 skills. Four editorial skills work from your brief without calling the workspace.

Posttu is a hosted service operated by Posttu Inc. Workspace access requires a Posttu account and may require a paid plan. Workspace calls go to `https://posttu.com/api/v1/mcp/simple` and count against your Posttu plan. Results can include private workspace data and may be shared with your model provider.

## Install in Hermes Agent

With Hermes 1.0.0 or later, install Posttu from the [Hermes catalog](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/posttu.yaml).

```sh
hermes plugins install posttu
```

Choose **Yes** when Hermes asks to enable Posttu. If you skipped the prompt, run `hermes plugins enable posttu`.

You can now ask “Use Posttu to turn this launch note into three posts” without signing in. To work with your calendar, inbox or connected channels, sign in with OAuth.

```sh
hermes mcp login posttu
```

Select your workspace. For a read-only test, grant **Channels Read** and **Calendar Read**, then ask “Which channels are connected in Posttu and what’s scheduled for the next seven days?” Hermes may ask you to approve each read.

The plugin uses the [simplified connector](https://docs.posttu.com/mcp-simple). For platform-specific tools or scraping, see [Advanced MCP access](#advanced-mcp-access).

## Use a local checkout

Clone this repository and open its root in a compatible client. The [Claude Code](.claude-plugin/marketplace.json) and [Grok](.grok-plugin/marketplace.json) catalogs use paths relative to that root.

For Claude Code, run these commands from the repository root.

```sh
claude plugin marketplace add "$PWD"
claude plugin install posttu@posttu-plugins
```

Explicitly choose Posttu in your request, even for writing in chat. Try “Use Posttu to turn this launch note into an X thread and a LinkedIn post.” Ask to save a draft only when you want to write to Posttu.

## Connect a workspace

Sign in through OAuth, select your workspace and review requested access. Start with a read-only request such as “Show my scheduled posts in Posttu for next week.” Review destinations and content before approving changes.

## Advanced MCP access

For platform-specific actions, data extraction, or custom AI workflows, you can connect an MCP client directly to Posttu’s full tool catalog.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[Simplified connector setup](https://docs.posttu.com/mcp-simple) · [Full MCP server](https://docs.posttu.com/mcp-server)

[Privacy](https://posttu.com/privacy) · [Terms](https://posttu.com/terms) · [Support](mailto:support@posttu.com)
