---
name: get-started
description: Orient a user in their Posttu workspace by listing connected social channels, inspecting the upcoming 7-day publishing schedule, and summarizing workspace tags or active workflows. Use when the user sets up Posttu for the first time, asks what accounts are connected, or wants a quick workspace status overview. Do not use for general social media advice unrelated to an authenticated Posttu workspace.
---

# Posttu Workspace Orientation

When introducing Posttu, offer to write from a brief, check a connected workspace or review a workflow. For writing alone, use multi-platform-adapt, thread-architect, campaign-planner or brand-voice-polish. Skip sign-in and workspace calls for these tasks.

Use the steps below only for a requested workspace overview. For a narrower request, fetch only the data needed. An inbox question or a run investigation does not require a calendar check.

## Steps

1. **Discover connected channels first**: Call `list_channels` (with `onlySocialChannels: true` unless the user asks for all channel types) to retrieve authorized social accounts, channel IDs, platforms, and connection statuses.
   - If authentication fails or no workspace is connected, explain clearly that the user needs to sign in to Posttu through the plugin's connector/authentication settings, and stop without inventing data.
   - If zero channels are connected, tell the user that no social channels are linked yet and direct them to connect an account in their Posttu dashboard.
2. **Check the upcoming schedule**: Call `get_schedule` for the next 7 days (ISO-8601 `from` = current UTC timestamp, `to` = 7 days later) unless the user requested a different date range.
3. **Optional context when asked**: Only call `list_tags`, `list_inbox` (`isRead: false`, `limit: 10`), or `list_workflows` if the user asks for a full workspace snapshot or specifically mentions tags, inbox, or workflows.
4. **Present a concise summary**:
   - Connected channels grouped by platform (display handle/name, platform, status; omit opaque internal fields unless needed).
   - Upcoming scheduled posts count and chronological highlights (date/time, channel, snippet, status).
   - Concrete next actions the user can try (draft a post, review unread inbox items, audit the calendar, or build an automation workflow).

## Guardrails

- Never invent channel IDs, handles, post counts, or timestamps; report only data returned by Posttu tools.
- Never create, edit, publish, reply, or delete anything during workspace orientation.
