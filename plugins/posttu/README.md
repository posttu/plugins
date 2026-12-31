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
/plugin marketplace add posttu/plugins
/plugin install posttu@posttu-plugins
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

## Turn a recording into drafts

1. Ask “Use Posttu Clipper to list recent workspace recordings. Show titles and durations only.” Choose the right episode before requesting an estimate.
2. Ask “Use Posttu to estimate three vertical clips from that episode. Show the credit estimate and maximum hold. Stop before processing.” Starting a paid job requires a valid approval or an applicable spending allowance.
3. To proceed, ask “Use Posttu to start those three clips within the quoted maximum.” Approve the matching estimate in Posttu if your existing allowance does not cover it.
4. Once the project is ready, ask “Use Posttu to show my strongest cuts and their timestamps. Prepare draft previews for the two I keep.” Review the destinations and copy before saving. Saving drafts does not schedule or publish them.

See the [Clipper guide](https://docs.posttu.com/guides/clipper) for scopes, estimates and safe retries.

## Hosted tools

The [Simple MCP connector](https://docs.posttu.com/mcp-reference/simple) offers up to 80 tools, including 28 for Clipper. Your client lists the tools available to the selected workspace and OAuth grants. Hermes may prefix tool names with the server name. The table uses their original MCP names.

| Task | Tools |
| --- | --- |
| Channels and calendar | `list_channels`, `get_schedule` |
| Posts | `list_posts`, `get_post`, `create_post`, `update_post`, `delete_post` |
| Imports and review | `bulk_upload_posts`, `get_bulk_upload_status`, `approve_posts`, `reject_posts`, `move_post_to_draft` |
| Uploads | `get_media_status`, `finalize_media` |
| Tags | `list_tags`, `create_tag`, `update_tag`, `delete_tag`, `tag_item` |
| Clipper projects | `list_clipper_sources`, `list_clipper_projects`, `get_clipper_project`, `read_clipper_excerpt`, `list_clipper_presets` |
| Receipts, edits and rendering | `get_clipper_operation`, `find_clipper_operation`, `edit_clipper_project`, `render_clipper_cut`, `cancel_clipper_job` |
| Estimates and processing | `estimate_clipper`, `get_clipper_estimate`, `start_clipper` |
| Variants and drafts | `prepare_clipper_variants`, `apply_clipper_variants`, `list_clipper_draft_channels`, `prepare_clipper_drafts`, `create_clipper_drafts` |
| Performance, search and captions | `get_clipper_performance`, `search_clipper_moments`, `get_clipper_translation`, `update_clipper_translation`, `get_clipper_visual_matches`, `read_clipper_source_map` |
| Clipper rules | `list_clipper_rules`, `preview_clipper_rule`, `save_clipper_rule`, `pause_clipper_rule` |
| Inbox and replies | `list_inbox`, `get_message_history`, `send_message`, `send_comment` |
| Conversation status | `mark_thread_read`, `update_thread_pin`, `update_thread_priority`, `update_thread_archived` |
| Moderation | `delete_inbox_item`, `hide_inbox_item`, `like_inbox_item`, `unlike_inbox_item`, `report_inbox_item` |
| Listening | `list_tracked_keywords`, `create_tracked_keyword`, `get_listening_analytics` |
| Workflows | `list_workflows`, `get_workflow`, `get_workflow_runs`, `get_workflow_run_details`, `list_workflow_connections` |
| Keyword replies | `preview_comment_to_dm`, `create_comment_to_dm`, `start_comment_to_dm` |
| Like thresholds | `preview_auto_plug`, `create_auto_plug`, `start_auto_plug` |
| Delayed comments | `preview_delayed_comment`, `create_delayed_comment`, `start_delayed_comment` |
| Automation management | `pause_automation`, `list_automations`, `get_automation` |

## Advanced MCP access

If you need platform-specific actions or data extraction beyond this plugin’s tools, you can use Posttu’s full MCP server.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[Simplified connector setup](https://docs.posttu.com/mcp-simple) · [Full MCP server](https://docs.posttu.com/mcp-server)

## What leaves your device

Workspace calls send the requested arguments to Posttu Inc. at `https://posttu.com/api/v1/mcp/simple` and count against your plan. Private post content, media details, transcript excerpts, inbox messages and analytics returned by tools may reach your model provider. Use the smallest necessary grants. Your MCP client handles sign-in and credential storage.

Depending on permissions, tools can create drafts, publish, approve or delete posts, finalize uploads, send messages, moderate conversations, change tags, enable ongoing rules and spend credits on background video processing. The hosted tool catalog can change independently of the plugin version. This package installs no local hooks, shell commands, telemetry or background processes.

[Privacy](https://posttu.com/privacy) · [Terms](https://posttu.com/terms) · [Support](mailto:support@posttu.com)
