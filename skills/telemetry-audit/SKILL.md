---
name: telemetry-audit
description: Define product event semantics and audit triggering, deduplication, test isolation, and evidence of actual ingestion. Analyze funnels when data is available and state limitations when it is not; do not present local logs as real user feedback.
license: MIT
---

# Event contracts and evidence audits

First establish what product question needs answering, then select the minimum set of events. Do not inherit a predefined four-event set or funnel from another project. Record the business fact each event represents, its trigger, actor/session/object identifiers, allowed fields, conditions that could produce duplicates, and failure handling.

Distinguish page entry, actual start, resume, retry, completion, and restart; a generic button click cannot stand in for all of them. Completion facts, such as settlement or payment, should come from valid state transitions; rendering, component remounts, and retries must not count them again. Specify the denominator, ordering, and time window for each count.

Check existing analytics SDKs/APIs first. Do not enable full autocapture, session recording, or persistent identity by default for a small number of events. Do not upload secrets, full debug logs, or unrelated sensitive content. Keep public ingestion tokens separate from personal management API keys; verify configuration and permissions against the project's actual needs.

## Verification levels

1. Local checks: verify normal-path event order, no resending on resume, completion deduplication, identifier handling on restart, field scope, and that sending failures do not break the product.
2. Runtime checks: perform actions in an actual browser/client and inspect the records; do not rely solely on a mock sender.
3. Production checks: configure the correct project and region, then verify events, fields, timestamps, and deduplication in the analytics backend. An HTTP acknowledgment does not necessarily mean the event has been ingested into the backend.

Isolate development activity and predefined test cases from the point of entry. Enabling debug mode during a run cannot retract data already sent. If complete exclusion is not possible, state the boundary and give acceptance testers a way to mark their activity as testing from entry onward.

## Analysis and stopping conditions

Without real data, deliver only the event contract, configuration status, verification results, and collection plan. For small datasets, state the sample size and observation scope; dividing repeated completion events by page views does not yield a user conversion rate. Without exit events or heartbeats, do not claim to know exactly when users left. Without an experiment, do not present correlation as causation or as benefits caused by a revision.

Insufficient real feedback does not block a retrospective on the engineering process. Mark user-feedback analysis capability as unverified; do not invent user data to demonstrate that the Skill is effective.
