---
name: workflow-automation
description: Inspect existing Posttu workflows and manage their lifecycle. Use to explain a saved graph, review recent run status, test an existing draft, publish a version, pause, resume or delete a workflow. Route new designs to design-workflow, recipe requests to workflow-templates and failure investigations to debug-workflow-runs.
---

# Manage an existing Posttu workflow

1. Resolve the workflow by ID or match the name with `list_workflows`. If several match, clarify before changing anything. Use `get_workflow` to inspect its trigger, steps and publication state. Distinguish draft changes from active behavior.
2. For a walkthrough, describe the trigger, order, branches and external actions. Read [the workflow reference](references/workflow-protocol.md) for expression and branch semantics. For status, call `get_workflow_runs` and report the latest returned status and timestamp. Stop after answering read-only requests.
3. Before a requested test, inspect the draft again. Simulated triggers can send messages, publish posts, consume credits or change external data. Explain those effects and obtain confirmation for the exact targets before running a test with such steps. Use `test_workflow` with representative input, nesting webhook data under `body`. Inspect `get_workflow_run_details` and report failures without revealing secrets.
4. Before publishing, offer a draft test. Summarize the trigger, actions, destinations and test evidence or any untested steps. Require explicit confirmation for the named workflow before `publish_workflow`, `activate_workflow` or `delete_workflow`. Publishing activates a version. Use `activate_workflow` with `isActive: false` to pause and `true` to resume.
5. Report the returned state. After a timeout, check the workflow before retrying a change.
