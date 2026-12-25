# Posttu

Turn a brief into social posts, review your publishing calendar and manage automations in one plugin.

## Install in Claude Code

Run this command in Claude Code to install Posttu from its public marketplace.

```text
/plugin install posttu --marketplace posttu/plugins
```

## Write in chat

Ask for platform-specific copy, a thread, a campaign plan or a brand voice edit. These four skills use the brief you provide. They do not call Posttu or save drafts.

> Turn this announcement into a LinkedIn post and a four-part X thread. Our shared calendar now supports team approvals.

## Connect your workspace

Sign in with OAuth when your client requests access. Check the selected workspace and permissions. The same connection supports publishing, inbox management, listening and automation.

| Goal | Try asking |
| --- | --- |
| Check accounts | Which of my connected channels need attention? |
| Save drafts | Save the Facebook and Instagram versions as Posttu drafts only. |
| Review the calendar | Find gaps in next week’s schedule by channel. |
| Verify an upload | Check whether this library file is ready for a post and a direct message. |
| Review conversations | Prioritize unread messages and suggest replies in chat. |
| Check listening | Compare positive and negative mentions over the last month. |
| Explore workflow templates | Show how an RSS digest would work. Keep it in chat. |
| Preview a social rule | Preview a private reply saying “Which plan interests you?” when someone comments “pricing” on my Instagram channel. |
| Inspect a workflow | Explain the trigger and steps of my weekly digest. |
| Investigate a failure | Find the failed step in the latest digest run and explain the error. |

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
