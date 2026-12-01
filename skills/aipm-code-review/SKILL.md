---
name: aipm-code-review
description: Review implemented code changes for correctness, actual acceptance criteria, security, and compatibility in proportion to risk; not for reviewing development proposals.
license: MIT
metadata:
  version: "0.4.0"
---

# Review code in proportion to risk

Read-only by default. Confirm the commit/branch to review, workspace, and project constraints, then obtain the actual diff. Finding an issue does not authorize changing application code or expanding the task.

## The shortest path

1. Use existing collection scripts to identify additions, deletions, renames, and changed hunks. Check allowed scope, protected directories, and required reuse. Verify the actual baseline even when all changes are committed and the working tree is clean.
2. Use lightweight checks for styling, copy, and ordinary helper scripts. For core logic, concurrency, permissions, data migration, external contracts, or releases/upgrades, use an authorized independent read-only context for deeper review. State the limitation if independent execution is unavailable.
3. Read the relevant changes and their callers, checking the dimensions below. Do not report issues based on file length, personal style, or model confidence.

## Five review dimensions

- **Delivery and tests:** Actual user journeys, release artifacts, meaningful assertions, and test isolation. Passing tests do not establish that the experience is complete.
- **Reuse and responsibilities:** Missed opportunities to reuse existing components/functions, mixed responsibilities, or unnecessary dependencies.
- **Complexity:** Actual dead code, redundant branches, and high-maintenance implementations that have a simpler viable alternative.
- **Runtime errors:** Nulls, out-of-bounds access, races, cancellation, swallowed errors, blocking, and stale references after deletion.
- **Security and compatibility:** External input, permissions, secrets, resource paths, existing data/interfaces, and failure recovery.

For each finding, give priority, precise `file:line`, trigger conditions, impact, and evidence. Keep only actionable issues. The lead coordinator verifies blockers from independent review before arranging the smallest fix; do not copy a reviewer's self-reported conclusions uncritically.

## Verification and result

Check the evidence from relevant quick tests and run them once yourself if necessary. Do not rerun already-verified checks with identical inputs/versions without a reason. Reserve full-suite, end-to-end, and packaging gates for merge/release; do not delete or weaken tests. After fixes, review only the findings and related effects again.

Return `PASS` or `NEEDS_CHANGES`, listing blockers, important improvements, and verification limits. Propose a reusable rule only for recurring defects across modules, preferring checks within the project; do not automatically add persistent reminders. Merging/releasing still follows user authorization.

## Resources on demand

- Run [review_helper.py](scripts/review_helper.py) to collect the change scope. For commands, deep-review criteria, and independent-review prompts, read only the relevant parts of the [review playbook](references/review-playbook.md).
- Route rule/test governance to aipm-govern and fixes with an unclear cause to aipm-bug-fix. State the limitation if the relevant entry is unavailable. See SOURCE-NOTICE.md in this directory for provenance and licensing.
