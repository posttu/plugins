---
name: debug-workflow-runs
description: Diagnose failed, stuck, or misbehaving Posttu automation workflow runs by inspecting execution history, per-step inputs and outputs, graph structure, and template expressions, then proposing verified fixes. Use when a Posttu workflow fails, produces empty fields, triggers on the wrong schedule, or hangs. Do not use for debugging application code outside Posttu workflows.
---

# Debug Posttu Workflow Runs

Before calling `test_workflow`, inspect the current draft with `get_workflow`. A simulated trigger can still run external actions. If a step could publish, send, spend credits or change external data, explain its effects and require explicit confirmation for the exact test targets. Prefer a test workspace and local transformations.

Follow this diagnostic workflow whenever troubleshooting a Posttu automation workflow or inspecting run failures. Explicit user instructions always take priority over these defaults.

## Diagnostic Steps

1. **Locate the workflow and recent runs**:
   - Call `list_workflows` if the workflow ID is not provided.
   - Call `get_workflow` (`id`) to inspect the full trigger definition, step graph, expressions, and active/draft state.
   - Call `get_workflow_runs` (`id`, `limit: 10`) to identify failed, cancelled, or stalled executions.
2. **Inspect exact step-level logs**:
   - Call `get_workflow_run_details` (`runId`) for the failing or suspect run.
   - Identify the exact failing `stepId`, error message, resolved inputs, and predecessor outputs.
3. **Check the top root causes**:
   - **Schedule fallback**: `schedule` trigger missing `settings.scheduleType` (causing default 9 AM UTC runs).
   - **Broken expression path**: `{{steps.<stepId>.<field>}}` referencing a non-ancestor step, wrong step ID, or misspelled output key; or `condition` rule wrapping `field` in `{{...}}`.
   - **Webhook payload shape**: Trigger reading `{{trigger.body.x}}` while test payload omitted the `body` wrapper.
   - **Missing or expired connection/channel**: Referenced `channel` ID or `__connectionId` disconnected (verify via `list_channels` / `list_workflow_connections`).
   - **Unpublished draft edits**: Draft was updated via `upsert_workflow_step` but never promoted with `publish_workflow`.
4. **Propose and validate the fix**:
   - Explain the root cause concisely with the exact failing step and evidence from `get_workflow_run_details`.
   - For diagnosis only, stop after explaining the failure and proposed fix. Omit credentials and sensitive payloads from the response.
   - Only when the user requests a repair and test, apply draft repairs (`set_workflow_trigger` / `upsert_workflow_step`), run `test_workflow`, and confirm the fix passes in `get_workflow_run_details`.
   - If an active run is stuck, ask before calling `cancel_workflow_run`. Ask before calling `publish_workflow` to ship the repaired draft.

## Guardrails

- Never guess why a run failed without reading `get_workflow_run_details` first.
- Never silently republish or delete a workflow during debugging; require explicit confirmation before production state changes.
