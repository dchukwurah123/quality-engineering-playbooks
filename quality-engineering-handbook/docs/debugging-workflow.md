# Debugging Workflow

A consistent debugging workflow turns test failures into engineering learning instead of repeated firefighting.

## Why this matters

Without a standard workflow, teams lose time on ad hoc investigations, duplicate effort, and inconsistent fixes. Structured triage improves mean time to resolution and reduces recurring incidents.

## Good pattern

Use a staged workflow:

1. Classify failure type (product defect, test defect, environment defect, data defect).
2. Reproduce with minimal scope (single test, deterministic setup, fixed build artifact).
3. Gather diagnostics (logs, traces, network events, screenshots, API payloads).
4. Isolate root cause and apply the smallest durable fix.
5. Add prevention action (new guardrail, assertion, health check, or coding standard).

Track failure taxonomy trends to drive framework and process improvements.

## Anti-pattern

Immediate reruns without triage, issue closure without root cause, and one-off fixes that do not update standards. Another anti-pattern is fixing symptoms in test code when the root cause is environment or product behavior.

## Practical examples

### Java/Selenium-style framework

On UI failure, capture browser console, network logs, and DOM snapshots at failure point. Reproduce with isolated driver session and explicit environment version pinning.

### Playwright

Use trace viewer and video artifacts to reconstruct timing and action sequence. Compare passing and failing traces to identify race conditions or hidden navigation changes.

### API testing

Record request/response pairs with correlation IDs, contract versions, and dependency status. Validate whether failure is payload contract drift, auth policy change, or downstream service instability.

### CI

Create a failure triage lane that automatically attaches artifacts and tags likely failure class. Route incidents to owning team with service-level objectives for acknowledgment and resolution.

## When to automate vs when not to automate

Automate failure classification and artifact collection wherever possible so engineers can focus on analysis, not evidence gathering.

Do not automate root-cause judgment entirely. Human review is still necessary for ambiguous cross-system failures and for prioritizing systemic corrective actions.
