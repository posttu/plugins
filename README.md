# Posttu

Plan campaigns, draft and schedule posts across channels, manage your inbox, follow brand mentions and automate replies. Posttu includes 13 skills and a hosted MCP connector. Four writing skills work in chat without an account.

Posttu Inc. operates the hosted service. Workspace tools require a Posttu account and may require a paid plan. OAuth grants and workspace permissions determine which tools you can use.

## Install in Hermes Agent

With Hermes 1.0.0 or later, install [Posttu from the community catalog](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/posttu.yaml). Check the version shown by Hermes. The catalog pins a reviewed release and may lag behind this repository.

```sh
hermes plugins install posttu
hermes plugins enable posttu
hermes mcp login posttu
```

Select a workspace. For a read-only test, grant **Channels Read** and **Calendar Read** and ask “Which channels are connected in Posttu and what’s scheduled for the next seven days?” To inspect recordings, grant **Clipper Read**. Keep the MCP server’s trust setting at `untrusted`. Hermes may prompt for individual reads or writes. Run `hermes plugins update posttu` when a newer catalog version is available.

## Explore the tools

[See all 80 hosted tools](plugins/posttu/README.md#hosted-tools), for publishing, calendars, media, conversations, listening and workflows. Start with `list_channels`, `get_schedule` and `list_inbox`. For video work, use `list_clipper_projects` to find a recording and `prepare_clipper_drafts` to preview channel drafts.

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

## What leaves your device

Workspace calls send the requested arguments to Posttu Inc. at `https://posttu.com/api/v1/mcp/simple` and count against your plan. Private post content, media details, transcript excerpts, inbox messages and analytics returned by tools may reach your model provider. Use the smallest necessary grants. Your MCP client handles sign-in and credential storage.

Depending on permissions, tools can create drafts, publish, approve or delete posts, finalize uploads, send messages, moderate conversations, change tags, enable ongoing rules and spend credits on background video processing. The hosted tool catalog can change independently of the plugin version. This package installs no local hooks, shell commands, telemetry or background processes.

## Advanced MCP access

For platform-specific actions, data extraction, or custom AI workflows, you can connect an MCP client directly to Posttu’s full tool catalog.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[Simplified connector setup](https://docs.posttu.com/mcp-simple) · [Full MCP server](https://docs.posttu.com/mcp-server)

[Privacy](https://posttu.com/privacy) · [Terms](https://posttu.com/terms) · [Support](mailto:support@posttu.com)
