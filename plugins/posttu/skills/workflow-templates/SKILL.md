---
name: workflow-templates
description: Instantiate proven Posttu social media automation blueprints such as RSS-to-social digests, webhook release announcers, inbox sentiment escalations, and weekly AI content recaps. Use when the user asks for workflow ideas, starter templates, or common social automation recipes in Posttu. Do not use for non-Posttu automation tools.
---

# Posttu Workflow Blueprints

Before calling `test_workflow`, inspect the current draft with `get_workflow`. A simulated trigger can still run external actions. If a step could publish, send, spend credits or change external data, explain its effects and require explicit confirmation for the exact test targets. Prefer a test workspace and local transformations.

Use this skill when the user wants a ready-to-customize Posttu automation blueprint or asks for proven social workflow patterns. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/blueprints.md](references/blueprints.md) to select and adapt one of the four curated Posttu workflow blueprints.
- Read [references/expression-reference.md](references/expression-reference.md) for verified `{{...}}` trigger, step, condition, and loop syntax.

## Workflow

1. **Match the user's goal to a blueprint** from `references/blueprints.md` (or combine elements cleanly if their goal spans two patterns).
   - For advice or examples, present the recipe in chat and stop. Continue only when the user requests a saved workflow.
2. **Verify live workspace IDs**: Call `list_channels`, `list_workflow_connections`, and `get_piece` for every integration in the chosen blueprint before instantiating nodes.
3. **Build in draft mode and test**:
   - Create the workflow (`create_workflow`), configure the trigger (`set_workflow_trigger`), and add steps (`upsert_workflow_step`).
   - When a test is requested and its effects are approved, run `test_workflow` with a realistic sample payload and inspect `get_workflow_run_details`.
4. **Confirm before publishing**: Present the blueprint summary and test results; ask for explicit confirmation before calling `publish_workflow`.
