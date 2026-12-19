---
name: design-workflow
description: Architect, create, configure, and test new multi-step automation workflows in Posttu from scratch using live piece schemas, triggers, AI steps, conditions, loops, and connected channels. Use when the user wants to design or build an automation workflow in Posttu. Do not use for third-party CI/CD pipelines or non-Posttu automation platforms.
---

# Design & Build a Posttu Workflow

Before calling `test_workflow`, inspect the current draft with `get_workflow`. A simulated trigger can still run external actions. If a step could publish, send, spend credits or change external data, explain its effects and require explicit confirmation for the exact test targets. Prefer a test workspace and local transformations.

Follow this disciplined 6-step protocol whenever creating or re-architecting an automation workflow in Posttu. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/construction-checklist.md](references/construction-checklist.md) for exact parameter conventions for triggers, step ordering, condition branches, loops, and connections.

## Webhook direction

An inbound workflow webhook starts a workflow when another service posts to it. An outbound event subscription sends workspace events to a separate destination. The public plugin can configure an available workflow trigger. It has no standalone event subscription management tools. For outbound subscriptions, explain the distinction and refer to [webhook subscriptions](https://docs.posttu.com/webhooks/subscriptions). Do not create an inbound trigger as a substitute or expose signing credentials.

## Protocol

1. **Clarify the automation contract** (only ask if genuinely ambiguous):
   - Trigger event (schedule cron/interval, inbound webhook, RSS feed URL, or inbox comment/mention/DM event).
   - Target channels or downstream integrations (for example X, LinkedIn, Slack, HTTP webhook).
   - Whether social actions should save drafts or publish live.
   - If the user asks for an outline, provide it in chat. Create or edit a draft only when requested.
2. **Discover schemas and IDs before writing**:
   - Call `list_pieces` (`search`, `includeProps: true`) and `get_piece` (`pieceName` in lowercase snake_case such as `ai`, `x`, `linkedin`, `slack`, `rss_feed`, `http`) to confirm exact trigger/action identifiers and required property keys.
   - Call `list_channels` for social channel IDs and `list_workflow_connections` for third-party app `__connectionId` values.
   - If a required third-party connection or social channel is missing, tell the user which integration to connect in Posttu instead of fabricating an ID.
3. **Create the container and trigger**:
   - Call `create_workflow` (`name`, concise `description`).
   - Call `set_workflow_trigger`. For `schedule` triggers, ALWAYS set `settings.scheduleType` (`"cron"`, `"interval"`, or `"preset"`) plus the corresponding schedule fields (`cronExpression`, `intervalValue`/`intervalUnit`, or `preset`) and `timezone`.
4. **Construct the step graph cleanly**:
   - Add each node sequentially using `upsert_workflow_step` with `afterStepId` / `previousStepId`.
   - For `condition` nodes, write rule `field` values as raw dot-paths without `{{...}}` (for example `"trigger.body.category"`), and place branch steps using `parentStepId` + `branchId`.
   - For `loop` nodes, place body steps using `parentStepId` and reference `{{loop.item}}` / `{{loop.index}}`.
   - Never hardcode API keys or secrets inside step settings.
5. **Offer a draft test**. For draft-only requests, stop after checking the saved graph. For an authorized test, follow the safety checks above.
   - Call `test_workflow` with a realistic `triggerPayload` (for webhook workflows referencing `trigger.body.*`, wrap fields inside `{ "body": { ... } }`).
   - Call `get_workflow_run_details` on the returned run ID to verify every step succeeded and check actual outputs.
6. **Summarize and await confirmation to publish**:
   - Present the workflow ID, trigger summary, ordered step graph, and test-run verification results.
   - Ask for explicit confirmation before calling `publish_workflow` (which activates production triggers) or `activate_workflow`.
