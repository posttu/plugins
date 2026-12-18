# Workflow Construction Checklist

## Required Discovery Calls Before Authoring

1. `list_pieces` with `search` and `includeProps: true` → locate exact `pieceName` and action/trigger `name`.
2. `get_piece` with `pieceName` in lowercase snake_case (e.g. `ai`, `x`, `linkedin`, `rss_feed`, `slack`) → inspect full input properties.
3. `list_channels` → obtain real `channel` IDs for Posttu social actions.
4. `list_workflow_connections` → obtain real `__connectionId` values for third-party pieces.

## Critical Configuration Rules

- **Schedule triggers**: Always set `settings.scheduleType` (`"cron"` | `"interval"` | `"preset"`) alongside `settings.cronExpression` (or `intervalValue`/`intervalUnit` or `preset`) and `settings.timezone`. Omitting `settings.scheduleType` falls back to daily 9:00 AM UTC.
- **Webhook test payloads**: When calling `test_workflow` on a webhook workflow referencing `{{trigger.body.title}}`, pass `triggerPayload: { body: { title: "Example" } }`.
- **Condition rules**: Pass `field` as a raw dot-path string (e.g. `"trigger.body.priority"` or `"steps.step_ai.sentiment"`), never wrapped in `{{...}}`.
- **Ancestor-only references**: `{{steps.<stepId>.<field>}}` can only reference steps that execute strictly before the current node in the graph path.
- **Publishing vs activating**:
  - `publish_workflow` promotes the current draft to an immutable production version AND activates triggers automatically.
  - `activate_workflow` (`isActive: false` or `true`) pauses or resumes an already-published workflow without promoting draft edits.
