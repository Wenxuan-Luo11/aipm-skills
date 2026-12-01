---
name: delivery-check
description: Before feature completion, release, or handoff, map requirements to actual user journeys, verification evidence, and the release version. Use to catch passing tests that still leave the product unusable, not to impose a full audit on unrelated small fixes.
license: MIT
---

# From implementation to verifiable delivery

Use the project's confirmed scope. If current-state evidence is missing, inspect run entry points, branches, artifacts, and deployment first; do not infer a live release from old plans. Review major directions that remain undecided, but do not seek approval again for small implementations already authorized.

## Completion criteria for one slice

Describe the task as a user-observable change and list relevant normal, failure, and completion paths. Reuse existing components first. Experiment only on unknowns that could change a decision. For small fixes, verify related behavior without forcing a full lifecycle for the sake of format.

Run actual checks in proportion to risk: syntax/type checks while coding and related tests when a slice is complete; run necessary regressions and builds before merge or release. Do not repeatedly rerun expensive tests without new changes or failures. Checks must match the current code/artifact version; old results cannot validate a new version.

For frontend delivery, perform at least the actual user journey: entry → start → key action → visible feedback → completion → continue or restart. An internal terminal state does not establish that the UI communicates completion; an attractive screenshot does not establish that buttons work. Add relevant verification when pause, focus loss, or a low update rate affects key interactions. One green test count does not establish that the whole experience is complete.

## Release and handoff

Distinguish local build, deployment creation, successful public access, complete-journey verification, and ingestion by the analytics service. Report completion only at levels supported by evidence. Pin the version and provenance and inspect the actual release artifact. Confirm the user entry point with a fresh browser or an unauthenticated request; a developer's logged-in page does not establish public availability.

Record the artifact/commit, check commands and results, actual access URL, rollback entry point, and unfinished work. CI files do not establish that cloud checks ran; event logs do not establish receipt by the service. Follow current official platform guidance for adaptations. Do not create multiple projects with the same name for repeated deployments.

Summarize the process immediately after release if useful; do not wait for user feedback. When feedback is absent, state that user validation is still missing. Do not invent funnel, conversion, or enjoyment findings.

## External reporting

Present the result the user can experience first, followed by evidence and remaining limits. Express progress through the current phase, accepted tasks, next evidence, and blockers; task counts are not percentages of elapsed or remaining time. Give rolling time ranges only when supported by comparable measured tasks.

Method references include Addy's shipping-and-launch and Superpowers' verification-before-completion. This workflow adapts their guidance to the task; it does not reuse their full runners.
