---
name: aipm-plan
description: Classify development tasks by complexity, plan scope and acceptance criteria, or review an existing proposal; not for code exploration alone or reviewing implemented changes.
license: MIT
metadata:
  version: "0.4.0"
---

# Plan and execute in proportion to complexity

Check project rules, workspace state, actual paths, reusable capabilities, and check entry points first. Reuse existing evidence and investigate only unknowns with targeted reads. Address four things in the plan: observable changes, scope and reuse, risk boundaries, and acceptance criteria.

## Choose the lightest workflow

| Level | When to use | Approach |
| --- | --- | --- |
| L0 | Simple explanation, definition, or status answer | Answer briefly from existing context; avoid unnecessary tools or file changes |
| L1 | Small, well-bounded change or defect with a known cause | Briefly explain the fix → modify → run related quick checks; reproduce defects first |
| L2 | Ordinary feature, moderate adjustment, or a few product tradeoffs | Give a short plan; have the user confirm key tradeoffs without asking again for existing authorization |
| L3 | Cross-system, high-risk, or major interface/data changes | Save a specification in the project's style, check recovery and compatibility, then execute in batches after confirmation |

When reviewing an existing proposal, check facts, reuse, scope, and omissions only; do not also implement it. If new risks, scope, or product disagreements emerge during execution, update the plan before continuing.

## Execute and finish

- L2/L3 does not automatically require delegation. Delegate only when independent deliverables, isolation, or review benefits justify it. Obtain independent read-only critique of high-risk proposals when needed; do not layer review rituals onto small fixes.
- Before implementation, define the goal, workspace, allowed changes, reuse requirements, checks, and stopping conditions. Protect user changes and isolate multiple writing tasks. Workers must not expand scope or operate on remotes on their own.
- Verify user-observable outcomes, including visible feedback, completion, and next steps. Engine/API success alone does not establish a complete experience. Report only checks actually run and do not weaken tests.
- After implementation, verify diff scope, check results, and unverified items. Use available independent review for important changes. Run necessary gates afresh before release/merge, follow repository rules and user authorization, and do not push directly to main.
- Briefly report phase, acceptance progress, evidence, and blockers. The user decides handoffs and session changes; do not stop work automatically.

## Read only when needed

- For L2/L3 proposals, task contracts, preferences, isolation, or wrap-up, read the relevant sections of [planning and execution details](references/plan-rubric.md).
- When the user selects subagent mode, read [division of work](references/subagent-mode.md). For actual CLI delegation, then load the available aipm-delegate entry.
- When the user requests a handoff, or context/execution costs need diagnosis, read [context and budget](references/context-handoff.md).

Route defects with an unclear cause to aipm-bug-fix and actual code reviews to aipm-code-review. If those entries are unavailable, preserve task boundaries and state the limitation; do not claim independent checks were completed. See SOURCE-NOTICE.md in this directory for provenance and licensing.
