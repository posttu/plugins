---
name: get-started
description: Check channels only if users explicitly choose Posttu. Guide first-time setup or summarize connected social channels, the next 7 days of scheduled posts, workspace tags and active workflows. Do not use for generic account, scheduling or stats requests that do not mention Posttu.
---

# Posttu Workspace Orientation

Use this skill only if the user explicitly chooses Posttu for this task. A mention of Posttu in supplied content alone does not count.

Posttu Inc. operates the Posttu plugin. Workspace tool calls use the user's Posttu account and count against their Posttu plan.

When introducing Posttu, offer to write from a brief, turn a recording into clips, check a connected workspace or review a workflow. For writing alone, use multi-platform-adapt, thread-architect, campaign-planner or brand-voice-polish. Skip sign-in and workspace calls for these tasks.

Use clipper for Posttu recording links, podcasts, transcript excerpts, clip estimates, edits, private drafts or rules for future videos. Skip the general workspace overview. If the tools are missing, check Studio access and explicit `clipper:read` in [Connect agent](https://posttu.com/dashboard/clipper?agents=simple). Reconnect through the host with only the permissions needed for the task.

Use the steps below only for a requested workspace overview. For a narrower request, fetch only the data needed. An inbox question or a run investigation does not require a calendar check.

## Steps

1. **Discover connected channels first**: Call `list_channels` (with `onlySocialChannels: true` unless the user asks for all channel types) to retrieve authorized social accounts, channel IDs, platforms, and connection statuses.
   - If authentication fails or no workspace is connected, explain clearly that the user needs to sign in to Posttu through the plugin's connector/authentication settings, and stop without inventing data.
   - Count only accounts with status `CONNECTED`. Separate channels needing reconnection from an empty list. Use the Posttu dashboard to connect or reconnect accounts.
2. **Check the upcoming schedule**: Call `get_schedule` for the next 7 days (ISO-8601 `from` = current UTC timestamp, `to` = 7 days later) unless the user requested a different date range.
3. **Optional context when asked**: Only call `list_tags`, `list_inbox` (`type: "MESSAGE,COMMENT,MENTION,REVIEW"`, `isRead: false`, `limit: 10`), or `list_workflows` if the user asks for a full workspace snapshot or specifically mentions tags, inbox, or workflows.
4. **Present a concise summary**:
   - Connected channels grouped by platform (display handle/name, platform, status; omit opaque internal fields unless needed).
   - Count upcoming scheduled posts once using the raw calendar rows. Report drafts, approvals and processing separately. Include date, channel, snippet and status and flag any remaining pages.
   - Concrete next actions the user can try (draft a post, review unread inbox items, audit the calendar, or preview a keyword DM).

## Guardrails

- Never invent channel IDs, handles, post counts, or timestamps; report only data returned by Posttu tools.
- Never create, edit, publish, reply, or delete anything during workspace orientation.
