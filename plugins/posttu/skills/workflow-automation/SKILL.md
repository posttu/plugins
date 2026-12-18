---
name: workflow-automation
description: Create, configure, test, debug, publish, pause, and monitor Posttu automation workflows using triggers, AI steps, social actions, conditions, loops, and connected integrations. Use when the user wants to automate social posting, RSS-to-social feeds, webhook publishing, inbox alerts, or troubleshoot workflow runs in Posttu. Do not use for GitHub Actions, Zapier, or unrelated CI/CD pipelines.
---

# Posttu Workflow Automation

Before calling `test_workflow`, inspect the current draft with `get_workflow`. A simulated trigger can still run external actions. If a step could publish, send, spend credits or change external data, explain its effects and require explicit confirmation for the exact test targets. Prefer a test workspace and local transformations.

Follow this protocol to build, test, debug, and publish reliable automation workflows in Posttu. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/workflow-protocol.md](references/workflow-protocol.md) for the exact step construction rules, `{{...}}` template expression namespaces, schedule trigger settings, and condition/loop nesting syntax.

## Workflow

1. **Discover real pieces, channels, and connections first**:
   - Call `list_pieces` (`search`, `includeProps: true`) and `get_piece` (`pieceName` in lowercase snake_case such as `ai`, `x`, `slack`, `rss_feed`) to inspect exact action names and required settings before creating steps.
   - Call `list_channels` for social channel IDs and `list_workflow_connections` for third-party app `__connectionId` values. Never guess piece names, action names, or connection IDs.
2. **Build the draft workflow**:
   - Create a container with `create_workflow` (`name`, optional `description`), or inspect an existing workflow with `get_workflow`.
   - Configure the trigger with `set_workflow_trigger`. For `schedule` triggers, always populate `settings.scheduleType` (`"cron"`, `"interval"`, or `"preset"`) along with the matching schedule field (`cronExpression`, `intervalValue`/`intervalUnit`, or `preset`) and optional `timezone`.
   - Add steps in execution order via `upsert_workflow_step`, wiring `afterStepId` / `previousStepId` for sequential steps, `parentStepId` + `branchId` for conditional branches, and `parentStepId` for loop bodies.
3. **Test before publishing**:
   - Run a draft test with `test_workflow` (supplying realistic sample `triggerPayload`; nest webhook payloads under `{ "body": { ... } }`).
   - Inspect execution results via `get_workflow_run_details` (or `get_workflow_runs` for history) and fix any expression or setting errors before proposing publication.
4. **Publish or modify production state with confirmation**:
   - Always summarize the trigger, step chain, external side effects, and test-run outcome and ask for explicit user confirmation before calling `publish_workflow` (which creates a release snapshot and activates production runs), `activate_workflow`, or `delete_workflow`.

## Guardrails

- Never publish a workflow without running or offering a draft `test_workflow` check first.
- Never hardcode secrets or API tokens inside workflow step settings; rely on workspace connections discovered via `list_workflow_connections`.
- Never delete a workflow (`delete_workflow`) without explicit user confirmation naming the workflow ID and name.
