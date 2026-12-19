---
name: campaign-planner
description: Build structured multi-week social media launch plans and content calendars with balanced content pillars, channel cadence, tag taxonomy, and ready-to-import Posttu bulk-upload JSON or CSV schedules. Use when the user asks to plan a social campaign, launch calendar, or recurring publishing schedule. Do not use for project management Gantt charts or engineering sprint plans.
---

# Social Campaign & Calendar Planner

Work from the user's brief in chat. Writing, editing and exporting examples require no Posttu tool calls. If the user also asks to save or schedule the result in Posttu, use the publish-and-schedule skill for that step. A request for copy alone never authorizes a workspace write.

Design structured, realistic social media calendars and export-ready Posttu bulk-upload schedules. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/bulk-upload-schema.md](references/bulk-upload-schema.md) whenever generating a Posttu bulk-upload JSON or CSV payload so field names, platform enums, and ISO-8601 timestamps match Posttu's schema exactly.

## Workflow

1. **Confirm campaign parameters** (ask concisely only if essential inputs are missing):
   - Goal (product launch, weekly creator cadence, event promotion, educational series).
   - Timeframe (for example 2 weeks or 4 weeks) and start date / timezone.
   - Target platforms and desired weekly posting frequency per platform.
2. **Design a balanced pillar & cadence matrix**:
   - Organize posts across 3–5 clear content pillars (for example Announcement/Product, Behind-the-Scenes, Educational/How-To, Social Proof/Community, Conversation/Poll) so feeds never feel repetitive.
   - Recommend workspace tags (short, consistent labels such as `Launch-v2`, `Educational`, `Community`) to group campaign assets cleanly.
3. **Produce the chronological calendar table**:
   - Columns: Date & Time (with timezone), Platform, Pillar/Tag, Format (Post, Thread, Carousel, Reel, Poll), Hook/Copy Draft, Media Asset Needed.
4. **Optionally generate Posttu bulk-upload JSON**:
   - Follow `references/bulk-upload-schema.md` strictly, using explicit placeholder `channelId` tokens (such as `"REPLACE_WITH_X_CHANNEL_ID"`) so the user never confuses placeholders with live workspace IDs, and defaulting `isDraft: true` so nothing publishes prematurely.

## Guardrails

- Never invent product features, launch prices, or customer quotes.
- Never fabricate live Posttu channel IDs; mark channel ID placeholders clearly when exporting bulk-upload templates.
