---
name: workflow-automation
description: Inspect saved Posttu workflows, trace steps, review execution history, list simple automations or pause one specific simple automation. Route new social rules to design-workflow, ideas to workflow-templates and failed runs to debug-workflow-runs.
---

# Inspect a workflow or pause a rule

For a saved workflow, match its name or ID with `list_workflows`, then use `get_workflow`. Explain its trigger, branching and effects with [the inspection guide](references/workflow-protocol.md). Use `get_workflow_runs` for status and timestamps. State what the data establishes about live and draft versions.

For simple automations, use `list_automations` and `get_automation`. Inspect the channel, scope, timing, message and status. Stop after answering inspection requests.

To pause a simple automation, resolve one ID and confirm the name and destination. Explain that in-progress actions might finish. If already paused, report that state. Otherwise call `pause_automation` with the ID only. Check its returned state or refetch after an uncertain response. Never pause a different rule because a name is similar.

Use the dashboard for resuming, editing, testing, publishing, deleting, converting or cancelling existing workflows and rules. Do not create a replacement to simulate any of those actions.
