---
name: aipm-bug-fix
description: Diagnose errors or unexpected behavior with an unclear cause and apply the smallest fix. Make small changes directly when the cause and remedy are already known; not for developing new features.
license: MIT
metadata:
  version: "0.1.1"
---

# Reproduce first, then fix the root cause

Check project rules, relevant checks, and user changes first. When the problem and remedy are clear, make the small fix directly rather than forcing a full diagnosis. Revisit the plan if scope, interfaces, or risk changes.

## The shortest complete cycle

1. **Reproduce:** Prefer adding a regression test that fails, and confirm the failure. When automation is unsuitable, retain repeatable steps. If a production or intermittent issue cannot be reproduced, record the supporting logs and unconfirmed hypotheses; do not claim to have found the root cause.
2. **Locate:** During diagnosis, add only what is needed to reproduce the issue and temporary logging; do not mix in product changes. Trace the incorrect value, compare good and bad versions, or use a working control to find where the error first arises. The causal explanation must account for the observed behavior and its boundaries.
3. **Set scope:** Distinguish an isolated case from a wider issue with the same root cause; confirm with targeted searches. For changes across modules, high-risk work, interface/data changes, or work beyond existing authorization, explain the fix and impact first rather than changing the whole repository along the way.
4. **Apply the smallest fix:** Fix the point where the error originates. Do not mask the cause with special cases, swallowed exceptions, unjustified retries/sleeps, or longer timeouts. Do not delete, skip, or weaken failing tests.
5. **Verify:** The same reproduction case should fail before the fix and pass afterward; then run related quick checks. Remove temporary logs and state which runtime environments remain unverified. For an isolated case, retaining a regression test is usually enough; do not add a general rule.

## When to stop

If two repair attempts fail, successive hypotheses are disproved, or evidence conflicts, stop guessing and summarize known facts, ruled-out explanations, and how to reproduce the issue. Request independent read-only diagnosis only when useful and authorized; do not automatically start a fixed number or model of subagents. If unresolved, report the blocker or propose an optional simplification.

## Reporting and references

Briefly report the root cause/location, fix, before-and-after checks, and limitations. Identify the introducing commit only after checking history. For a widespread issue, state the affected scope. Check existing authorization before adding automated checks or persistent rules; do not repeatedly seek approval or expand scope on your own.

Read [root-cause methods](references/root-cause-methods.md) only when you need details on history bisection, value tracing, controlled comparisons, intermittent issues, or limiting losses. Use the available aipm-code-review, aipm-plan, or aipm-govern entry for code review, cross-module planning, or governance respectively; do not load every entry to complete a small fix. See SOURCE-NOTICE.md in this directory for provenance and licensing.
