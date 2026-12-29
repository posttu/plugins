# Posttu

Turn a brief into social posts, review your publishing calendar and manage automations in one plugin.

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

## Install in Claude Code

Run this command in Claude Code to install Posttu from its public marketplace.

```text
/plugin install posttu --marketplace posttu/plugins
```

## Write in chat

Explicitly choose Posttu in your request, even for writing in chat. Mentioning Posttu only in the text you supply does not select the plugin. The four editorial skills use your brief to adapt copy, write threads, plan campaigns or polish brand voice. They do not call Posttu or save drafts.

> Use Posttu to turn this announcement into a LinkedIn post and a four-part X thread. Our shared calendar now supports team approvals.

## Connect your workspace

Sign in with OAuth when your client requests access. Check the selected workspace and permissions. The same connection supports publishing, inbox management, listening and automation.

| Goal | Try asking |
| --- | --- |
| Check accounts | Which of my connected channels in Posttu need attention? |
| Save drafts | Save the Facebook and Instagram versions as Posttu drafts only. |
| Review the calendar | Find gaps in next week’s Posttu schedule by channel. |
| Verify an upload | Check whether this file in my Posttu library is ready for a post and a direct message. |
| Review conversations | Prioritize unread messages in my Posttu inbox and suggest replies in chat. |
| Check listening | Use Posttu to compare positive and negative mentions over the last month. |
| Explore workflow templates | Show how an RSS digest would work in Posttu. Keep it in chat. |
| Preview a social rule | In Posttu, preview a private reply saying “Which plan interests you?” when someone comments “pricing” on my Instagram channel. |
| Inspect a workflow | Explain the trigger and steps of my weekly digest in Posttu. |
| Investigate a failure | Find the failed step in the latest Posttu digest run and explain the error. |

Supported hosts can display interactive channels, posts, calendar, inbox, listening, workflow and automation views. Review the content, destination and timing before publishing. Preview a keyword DM, a public comment at a like threshold or a delayed comment. Save paused or confirm a new active rule. Each choice creates a separate rule. Manage existing rules and custom graphs in the dashboard.

## Media and delivery

Upload new files in Posttu first. The plugin can finalize a completed upload and check its status. A verified file can be attached to a post during processing. A direct message must wait until every attachment is ready. If a send appears incomplete, check the conversation before retrying. Manage broadcasts in the Posttu inbox.

[Upload guide](https://docs.posttu.com/guides/media-uploads) · [Messages with media](https://docs.posttu.com/guides/sending-messages-with-media)

## Advanced MCP access

If you need platform-specific actions or data extraction beyond this plugin’s tools, you can use Posttu’s full MCP server.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[Simplified connector setup](https://docs.posttu.com/mcp-simple) · [Full MCP server](https://docs.posttu.com/mcp-server)

## Data and privacy

When you invoke a Posttu tool, this plugin sends only the parameters needed to fulfill your request to Posttu's authenticated API at `https://posttu.com/api/v1/mcp/simple` using your authorized OAuth 2.1 session. Access is strictly limited to your authenticated workspace and the permission scopes you approve during sign-in. This plugin stores no credentials or workspace data locally.

For full details, review the [Posttu Privacy Policy](https://posttu.com/privacy) and [Terms of Service](https://posttu.com/terms).
