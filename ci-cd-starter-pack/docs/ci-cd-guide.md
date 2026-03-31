# CI/CD Starter Pack Guide

This guide explains how to apply the workflow templates in this starter pack while keeping pipelines fast, reliable, and easy to operate.

## What this starter pack includes

- GitHub Actions templates for Node, Java/Maven, Python, Playwright, and Postman CLI workflows
- a Docker Compose example for app + db + test-runner orchestration
- guidance for artifacts and quality gates

Use these templates as reusable defaults, then tune trigger rules, runtime budgets, and test scope for your product risk profile.

## When to split workflows

Split workflows when they have different runtime characteristics, owners, or failure semantics. A good split often looks like:

- language-specific CI (`node-ci.yml`, `java-maven-ci.yml`, `python-ci.yml`)
- UI end-to-end CI (`playwright-ci.yml`)
- API collection checks (`postman-cli-ci.yml`)

Do not split only for organizational preference. Each additional workflow creates more maintenance overhead and operational coordination.

A practical decision rule:

- split if independent execution improves feedback time or ownership clarity
- keep together if all checks always run together and complete within your PR time budget

## How to keep PR workflows fast

Keep pre-merge workflows optimized for high-signal checks and short cycle time.

Recommended defaults:

- run lint + unit + critical API smoke on every PR
- run broad integration and full UI regression post-merge or nightly
- use dependency caching for npm, maven, and pip
- use matrix builds only where version confidence is required
- fail fast on compile/setup issues before expensive tests start

Set a target PR workflow duration (for example 8-15 minutes) and design suites around that budget.

## How to handle flaky tests in CI

Treat flaky tests as reliability defects, not normal pipeline behavior.

Operating model:

1. detect instability through rerun patterns and failure classification
2. quarantine flaky tests with owner and expiry date
3. keep quarantined tests visible in reports
4. remove quarantine only after root cause is fixed

Retries can reduce noise from transient platform issues, but retries should not be used to hide test design defects.

## What to upload as artifacts

Artifacts should enable fast root-cause analysis without rerunning the entire pipeline.

Upload at minimum:

- test reports (JUnit-style XML, framework reports)
- coverage outputs where used
- Playwright traces/screenshots/videos on failure
- logs for failed setup, test execution, and environment diagnostics

Use retention policies that balance cost and usefulness (for example 7-14 days for routine PR runs, longer for release pipelines).

## How to gate merges sensibly

A merge gate should block only on stable, high-signal checks tied to product risk.

Good merge gate design:

- required: compile/build, lint, unit, critical API checks, stable UI smoke
- optional or post-merge: large regression suites and long-running compatibility tests
- explicit exception process with accountable approver and audit trail

If a check is noisy, either stabilize it or remove it from required status until stabilized. Unreliable required checks reduce trust in the gate.

## Suggested adoption sequence

1. start with one language workflow and define required PR checks
2. add artifact standards and triage ownership
3. introduce Playwright and Postman templates as separate signals
4. tune quality gates based on defect escape and pipeline lead-time trends
