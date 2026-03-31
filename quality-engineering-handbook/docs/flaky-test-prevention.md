# Flaky Test Prevention

Flaky tests are reliability defects in the engineering feedback system and should be managed with the same urgency as product defects.

## Why this matters

Unstable tests erode trust, slow delivery, and train teams to ignore failures. Once confidence in CI declines, teams either rerun blindly or bypass gates, increasing escaped defects and release risk.

## Good pattern

Prevent flakiness through design, then detect and remove it quickly. Establish a flake policy with:
- owner per suite
- maximum tolerated flaky rate
- quarantine workflow with expiry
- root-cause tagging and trend review

Use deterministic state control, explicit synchronization, and isolated test data to remove nondeterministic behavior.

## Anti-pattern

Masking instability with blanket retries and random sleeps. Retries can be useful for transient infrastructure issues, but using them as a default stability strategy hides product or test design defects and inflates pipeline cost.

## Practical examples

### Java/Selenium-style framework

Replace fixed sleeps with condition-based waits tied to visible readiness states. Ensure each test owns its session and test data footprint to avoid shared-state collisions.

### Playwright

Use auto-waiting intentionally and avoid race-prone patterns such as detached locators reused after navigation. Capture traces and videos on failure, then enforce triage within a defined service-level objective.

### API testing

Avoid tests that rely on eventually consistent side effects without bounded polling rules. Use deterministic fixtures and idempotent cleanup to prevent cross-test contamination.

### CI

Publish flaky rate by suite and by owner in every pipeline run. Automatically quarantine newly flaky tests after threshold breach, create an issue, and require cleanup before release sign-off.

## When to automate vs when not to automate

Automate checks that can be made deterministic with controlled dependencies and stable assertions.

Do not automate scenarios that require uncontrolled external timing, unbounded asynchronous propagation, or dependencies your team cannot stabilize. In these cases, validate via targeted observability or contract checks at a lower layer.
