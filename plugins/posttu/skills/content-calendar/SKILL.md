---
name: content-calendar
description: Inspect, audit, reorganize, and tag Posttu content calendars across connected social channels. Use when the user asks what is scheduled, wants to spot calendar gaps or channel imbalances, reschedule posts into open slots, or create and apply workspace tags to posts, inbox threads, workflows, or media. Do not use for personal calendar apps like Google Calendar or Outlook.
---

# Posttu Content Calendar & Tag Management

Follow this workflow to audit schedules, identify publishing gaps, reschedule posts, and maintain clean campaign taxonomy in Posttu. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/calendar-and-tags.md](references/calendar-and-tags.md) for exact parameter schemas for `get_schedule`, `list_tags`, `create_tag`, `update_tag`, `delete_tag`, and `tag_item`.

## Workflow

1. **Fetch schedule and channel context**:
   - Call `list_channels` (`onlySocialChannels: true`) if channel names or IDs are not already in context.
   - Call `get_schedule` with explicit ISO-8601 `from` and `to` boundaries matching the requested window (default to the next 14 days if the user does not specify a range). Pass `channelId` when filtering to one account.
2. **Audit cadence and surface insights**:
   - Page through `nextCursor` using the same filters and `cursor`. Stop on a missing or repeated cursor. Count one representation of the results, because `data.raw` and `data.grouped` contain the same posts.
   - Group scheduled posts chronologically by day and channel. Separate drafts, pending approvals, processing and failures from confirmed scheduled posts. Verify uncertain states with `get_post` when available.
   - Highlight empty days, back-to-back collisions on the same channel, pending approval items, and channels with zero upcoming posts.
3. **Reschedule cleanly when requested**:
   - Propose specific open time slots before mutating the calendar if the user asks to rebalance or shift posts.
   - Require a future time with a timezone. Apply approved time changes with `update_post` (`id`, `timestamp`), or revert items to drafts via `move_post_to_draft`.
4. **Organize with workspace tags**:
   - Call `list_tags` first to avoid creating duplicate tags.
   - Create missing campaign/pillar tags with `create_tag` (`name`, optional accessible hex `color` and `textColor`).
   - Attach or detach tags using `tag_item` (`tagId`, `action: "add" | "remove"`, `item: { id, type }` where `type` is `"post"`, `"inboxItem"`, `"conversation"`, `"workflow"`, or `"media"`).
   - Always confirm before calling `delete_tag`.

## Guardrails

- Never invent scheduled posts or dates that are not present in `get_schedule` or `list_posts` output.
- Preserve existing post copy and media when rescheduling via `update_post`.
- Confirm before deleting tags or bulk-rescheduling multiple published/scheduled posts.
