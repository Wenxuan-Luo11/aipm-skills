# aipm-dev-skills

Load one relevant entry for the task, then read its references only as needed; do not preload the whole collection. Define → plan → build → verify → review → release provides orientation, not a mandatory sequence.

| Task | Entry |
| --- | --- |
| Product discovery | [product-discovery](skills/product-discovery/SKILL.md) |
| Locate code | [aipm-explore](skills/aipm-explore/SKILL.md) |
| Plan in proportion to complexity | [aipm-plan](skills/aipm-plan/SKILL.md) |
| Independent delegation | [aipm-delegate](skills/aipm-delegate/SKILL.md) |
| Fix defects | [aipm-bug-fix](skills/aipm-bug-fix/SKILL.md) |
| Review code changes | [aipm-code-review](skills/aipm-code-review/SKILL.md) |
| Experience and release acceptance | [delivery-check](skills/delivery-check/SKILL.md) |
| Telemetry evidence | [telemetry-audit](skills/telemetry-audit/SKILL.md) |
| Documentation, tests, and branch governance | [aipm-govern](skills/aipm-govern/SKILL.md) |

## Working conventions

- The user's latest decisions take precedence. Do not turn a case study's product, platform, deadline, or model into a general constraint. Continue under existing authorization; revisit unresolved tradeoffs or added scope.
- Check the workspace and user changes first. Develop on feature branches and merge through PRs; do not push directly to main. Follow host permissions for external actions and do not bypass rejections.
- Use existing scripts/CLIs first for deterministic facts. Make small fixes directly and run checks appropriate to risk; do not default to delegation, repository-wide scans, or repeated testing. Model switches and delegation require evidence of actual execution.
- Batch independent reads, keep logs in files, and return only necessary summaries. Reuse successful evidence for matching inputs/versions; run CI/release gates afresh and diagnose failures first. Read the [context guide](skills/aipm-plan/references/context-handoff.md) only when detailed budgeting is needed.
- For each batch, briefly report the current phase, acceptance items, tool-call complexity, and sources of waiting. During execution, report accepted item counts, evidence, and the next item. Estimate time only with a basis; label unmeasured estimates as rough.
- The user decides handoffs and session changes. Continue prototypes and successive small fixes by default; do not interrupt automatically when phases change.
- Preserve provenance and licenses; do not modify `upstream/`. Keep raw prompts, credentials, and event logs in the ignored `.aipm/` directory, without committing or sharing them externally.

## Package checks

`python scripts/check.py` runs the combined local checks; `--force` forces a fresh run. `python scripts/validate.py` separately checks the manifest, resources, licenses, and upstream hashes. Do not report unrun checks as passing; a dry run is not actual delegation.
