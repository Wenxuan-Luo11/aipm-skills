---
name: aipm-delegate
description: Delegate well-bounded implementation, exploration, or independent review to Codex CLI, select the task model and permissions, return structured results, and resume sessions. Use for actual delegation or runner troubleshooting, not ordinary questions or automatically splitting small fixes.
license: MIT
metadata:
  version: "0.1.0-aipm"
---

# Delegate to Codex when needed

This derivative reuses Oil's runner, session resumption, and result parsing. Version 0.1 enables Codex only; other upstream runners are retained for provenance but rejected when invoked. Do not install software, log in, or silently switch models.

## Choose the smallest execution setup

The current agent handles small fixes. Use one implementer for an independent slice of code and quick tests; add independent read-only review only for core rules or important changes. Use separate workspaces for separate writing tasks. Do not pass the main session's full history to the worker.

The contract includes the goal, workspace, role, complexity, entry files, allowed changes, acceptance commands, deliverables, and stopping conditions. Investigate missing real paths/commands first; an acceptance command written as a string is not evidence that it ran.

## Run

Check the [model and permission configuration](references/routing.json) first. Use the visual/deep tier only when the task clearly belongs there; ordinary tasks use routine. Configuration lists candidates, not a guarantee of account availability. Report rejections honestly; do not silently fall back.

Run from this Skill's directory:

```text
python scripts/run_task.py --contract /path/to/task.json --dry-run
python scripts/run_task.py --contract /path/to/task.json
```

`run_task.py` validates the contract, selects read/write permissions by role, and invokes `delegate.py` in the same directory. It executes once without automatic retries or escalation. The review, critique, and explore roles are always read-only; only implement permits workspace-write. Invocation state goes in the target workspace's `.aipm/delegate`; add it to project ignore rules and do not commit raw prompts or event logs.

Direct invocation is also available:

```text
python scripts/delegate.py run --runner codex --workspace /path/to/project --mode read --model gpt-6.1-sol --effort low --prompt "Perform the agreed read-only checks and report evidence" --json
```

The default is read. Write mode retains the workspace-write sandbox rather than using maximum privileges. New invocations return a session_id; use `--session` for follow-up work on the same task and pass only new findings. Role isolation does not imply different models; reviewers must not simply repeat the implementer's conclusions.

## Verification and boundaries

The result's model/model_source fields describe the requested model and its source; do not claim they establish the model actually used. Populate `actual_model` only when CLI events explicitly provide it; otherwise use unknown. Confirm the actual change scope, test exit codes, and artifacts before declaring completion. Verifiable Git/file snapshots support read-only invariance checks. The sandbox is not a per-file allowlist; callers must still audit allowed_paths.

Diagnose nonzero exits, timeouts, and authentication failures first. Do not retry blindly or broaden permissions to bypass failures. Host policy and user authorization take precedence. If the CLI is unauthenticated or the environment unsupported, report the limitation; host-native delegation is an alternative, not evidence that CLI execution succeeded.

For provenance and original adaptation documentation, see upstream/oil-dev-skills in the repository. For this Skill's code changes and validation, see docs/changes.md and docs/validation.md in the repository.
