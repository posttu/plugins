# Posttu Workflow Protocol & Expressions Reference

## Core Tools

- **Discovery**: `list_pieces`, `get_piece`, `list_workflow_connections`, `list_channels`
- **CRUD**: `list_workflows`, `create_workflow`, `get_workflow`, `update_workflow`, `delete_workflow`
- **Canvas**: `set_workflow_trigger`, `upsert_workflow_step`, `delete_workflow_step`
- **Testing & Runs**: `test_workflow`, `get_workflow_runs`, `get_workflow_run_details`, `cancel_workflow_run`
- **Release Lifecycle**: `publish_workflow` (creates immutable version and activates production trigger), `activate_workflow` (`isActive: true | false` to resume or pause)

## Schedule Trigger Settings

Always set `settings.scheduleType` explicitly so the schedule does not fall back to the default daily 9:00 AM UTC slot:

```json
{
  "name": "schedule",
  "displayName": "Every Monday at 9 AM UTC",
  "cronExpression": "0 9 * * 1",
  "settings": {
    "scheduleType": "cron",
    "cronExpression": "0 9 * * 1",
    "timezone": "UTC"
  }
}
```

## Template Expression Namespaces (`{{...}}`)

- **Schedule trigger**: `{{trigger.scheduledTime}}`, `{{trigger.timezone}}`, `{{trigger.executionCount}}`
- **Webhook trigger**: `{{trigger.body.<field>}}`, `{{trigger.headers.<name>}}`, `{{trigger.query.<param>}}`, `{{trigger.method}}`, `{{trigger.timestamp}}`
- **RSS trigger (`rss_new_item`)**: `{{trigger.title}}`, `{{trigger.link}}`, `{{trigger.description}}`, `{{trigger.summary}}`, `{{trigger.pubDate}}`
- **Inbox triggers**:
  - `channel_new_comment`: `{{trigger.payload.text}}`, `{{trigger.payload.postId}}`, `{{trigger.commentId}}`, `{{trigger.channelId}}`
  - `channel_new_mention`: `{{trigger.payload.text}}`, `{{trigger.payload.sourceUrl}}`, `{{trigger.mentionId}}`
  - `channel_new_conversation_message`: `{{trigger.payload.contentPreview}}`, `{{trigger.payload.senderId}}`, `{{trigger.payload.senderName}}`, `{{trigger.conversationId}}`
- **Previous step output**: `{{steps.<stepId>.<field>}}` (only ancestor steps in the execution path are valid)
- **Condition convergence**: `{{steps.<conditionStepId>.mergedData.<branchId>}}`
- **Loop context**: `{{loop.item}}` and `{{loop.index}}` (valid only inside descendants of a `loop` step)
- **Variables**: `{{variables.<key>}}`

## Condition & Loop Nesting

- In `condition` rules, write `field` as a raw dot-path string without curly braces (for example `"trigger.body.priority"`).
- Place steps inside a branch with `parentStepId: "<conditionStepId>"` and `branchId: "<branchId>"`.
- Place steps inside a loop with `parentStepId: "<loopStepId>"`.
