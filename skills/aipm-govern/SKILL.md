---
name: aipm-govern
description: Maintain documentation and project rules, organize test layers, or inventory branches and worktrees. Use for repository governance and scripting, not individual feature development or defect diagnosis.
license: MIT
metadata:
  version: "0.6.0"
---

# Address specific repository governance problems

Collect objective facts first, then read targeted files to assess them. Use the relevant scope of [audit_repo.py](scripts/audit_repo.py), not a whole-repository checkup by default. Scripts collect facts; the model interprets their impact. Execute clearly authorized remediation and request only decisions still missing.

## Choose a mode by task

| Problem | Collection scope | Read when needed |
| --- | --- | --- |
| Overlong, duplicate, or outdated rules; broken resource links | docs | [Documentation governance](references/governance-guide.md#文档治理) |
| Frequent retesting, orphaned/ineffective tests, or test side effects | tests | [Test governance](references/governance-guide.md#测试治理) |
| Unpushed branches, merge status, or disposition choices | board | [Branch board](references/branch-board.md) |
| Worktree hygiene, isolation, and cleanup | worktrees | [Worktree governance](references/governance-guide.md#工作树治理) |
| Project-specific quick checks, gates, and protected scopes | docs | [Development conventions](references/dev-profile.md) |

## Execution boundaries

- Keep `AGENTS.md` to concise routing, global boundaries, and common entry points. Maintain each topic's rules in one place and reference them on demand. Do not copy the same rule into every Skill or turn a project example into a general requirement. Do not split documents mechanically to meet a uniform length.
- Inspect only files/scripts relevant to the current problem. Use project-local checks for constraints that can be assessed statically, then remove duplicate reminders. Do not load temporary process records persistently.
- Select tests by speed and affected scope. Run quick checks after related changes and run required gates afresh at batch completion or before release. Verify callers and assertions when investigating orphaned or apparently meaningless tests; do not delete useful tests or weaken assertions to save time.
- Do not open windows that steal focus or write to the user's real configuration or production data. Before worktree cleanup, confirm uncommitted changes, where commits are retained, and actual evidence of merging. Identify candidates only; an ancestor relationship or a deleted remote branch does not authorize automatic deletion.
- Follow existing authorization and host permissions for deletion, merging, and remote operations. If they do not cover the action, present a concrete list and obtain confirmation; do not dispose of unmerged work on the user's behalf.

## Deliver

Report findings, changes, evidence, and unresolved items. Complete only the authorized scope. Configuring CI does not mean it passed; passing checks does not mean required checks are enabled.

The references above cover collection commands, test frequency, and CI deduplication. Read the [context guide](../aipm-plan/references/context-handoff.md) only for execution-budget or handoff questions. See SOURCE-NOTICE.md in this directory for provenance and licensing.
