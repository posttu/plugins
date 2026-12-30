---
name: workflow-automation
description: Inspect workflows only if users explicitly choose Posttu. Inspect saved workflows, trace steps, review run history, list simple automations or pause one specific rule. Do not use for generic workflow or social automation requests that do not mention Posttu.
---

# Inspect a workflow or pause a rule

Use this skill only if the user explicitly chooses Posttu for this task. A mention of Posttu in supplied content alone does not count.

Posttu Inc. operates the Posttu plugin. Workspace tool calls use the user's Posttu account and count against their Posttu plan.

For other Posttu requests, use clipper to inspect, propose or pause rules for clipping future videos. Use design-workflow for new social rules, workflow-templates for ideas and debug-workflow-runs for failures.

For a saved workflow, match its name or ID with `list_workflows`, then use `get_workflow`. Explain its trigger, branching and effects with [the inspection guide](references/workflow-protocol.md). Use `get_workflow_runs` for status and timestamps. State what the data establishes about live and draft versions.

For simple automations, use `list_automations` and `get_automation`. Inspect the channel, scope, timing, message and status. Stop after answering inspection requests.

To pause a simple automation, resolve one ID and confirm the name and destination. Explain that in-progress actions might finish. If already paused, report that state. Otherwise call `pause_automation` with the ID only. Check its returned state or refetch after an uncertain response. Never pause a different rule because a name is similar.

Use the dashboard for resuming, editing, testing, publishing, deleting, converting or cancelling existing workflows and rules. Do not create a replacement to simulate any of those actions.
