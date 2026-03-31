# Release Quality Gates Checklist

This checklist is designed for real release decisions, not documentation theater. It helps teams make fast, evidence-based go/no-go calls with clear accountability.

## How to use this checklist

- Run this in release readiness review with QE, engineering, and product owners.
- Capture status as `Green`, `Amber`, or `Red` per section.
- Any `Red` in critical-path gates requires explicit decision and owner action before release.

## Lightweight RAG status model

| Status | Meaning | Release guidance |
|---|---|---|
| Green | Evidence complete, no critical unresolved risk | Proceed |
| Amber | Known risk exists, mitigations in place, acceptance documented | Proceed with conditions |
| Red | Critical risk unresolved or evidence missing for critical path | No-go until resolved or formally accepted by release authority |

## 1) Pre-merge gates

- required CI checks are passing (build, lint, unit, critical API/UI checks)
- branch protection rules are enforced
- no unresolved high/critical defects linked to release scope
- flaky tests in required gate are tagged and dispositioned (not ignored)

## 2) Pre-deploy gates

- deployment artifact is immutable and traceable to approved commit SHA
- environment configuration and secrets are validated
- DB migration/backward-compatibility checks complete
- release notes and known risk register updated

## 3) Smoke test gates

- smoke suite covers top business-critical journeys only
- smoke run is executed against release target environment
- failures are triaged as product bug, test bug, or environment issue before decision
- smoke evidence is stored and linkable from signoff note

## 4) Regression decision rules

Use regression depth based on release risk, not calendar habit:

- **High-risk release:** run full regression (or risk-equivalent suite) pre-release
- **Medium-risk release:** run targeted regression for impacted domains + critical dependencies
- **Low-risk release:** run smoke + impacted-area regression subset

Decision inputs:
- change scope
- touched services/components
- defect trend
- production incident history for impacted domains

## 5) Rollback indicators

Trigger rollback decision if one or more are true:

- critical customer path fails with no immediate mitigation
- error rate or latency breaches agreed threshold post-deploy
- data integrity risk detected (incorrect writes, missing events, reconciliation drift)
- auth/access control behavior regresses

Rollback readiness check:
- rollback steps validated
- owner and communication path confirmed
- recovery time objective understood by stakeholders

## 6) Observability checks

- dashboards for release scope are live and reviewed
- alerts for key SLO/SLI thresholds are active
- logs/traces include correlation IDs for changed flows
- on-call and release owner can access telemetry immediately

## 7) Test-data and environment checks

- test data is current, representative, and non-contaminated
- environment-dependent flags/config toggles verified
- external dependency stubs/mocks are in expected mode
- parallel execution isolation is confirmed for critical suites

## 8) Evidence required for signoff

Minimum evidence pack:
- CI run links for required gates
- smoke execution report (pass/fail + triage notes)
- defect summary with disposition and accepted risks
- observability readiness confirmation
- rollback readiness confirmation

If evidence is missing for critical-path behavior, status is `Red` by default.

## 9) Post-release monitoring checklist

First 30-120 minutes after release:

- monitor key business transactions and error rates
- monitor auth failures and permission-denied anomalies
- review latency and saturation for impacted services
- confirm audit/history endpoints are recording expected events
- track support/customer incident signals
- run targeted post-release sanity checks

## What to do when one critical test is flaky near release time

1. Classify quickly: product defect risk vs test reliability issue.
2. Re-run once in same environment with full diagnostics.
3. Compare with independent signals (API checks, telemetry, manual validation of critical flow).
4. Decide with RAG:
   - `Green`: flake disproven by stable independent evidence
   - `Amber`: likely test flake, release with explicit condition and immediate follow-up ticket
   - `Red`: product risk cannot be ruled out; do not release
5. If proceeding on `Amber`, require:
   - named owner
   - fix deadline
   - temporary quarantine expiry
   - post-release monitoring focus on impacted path

## What not to block release on

Do not block release solely on:

- non-critical flaky tests with no evidence of user-impacting regression
- low-severity cosmetic defects outside release objectives
- known low-risk issues with approved workaround and documented owner
- informational checks that are noisy and not required by gate policy

Do block when uncertainty touches critical customer outcomes, data integrity, security, or compliance.

## Example signoff wording

### Green signoff

```md
Release Signoff: GREEN

Required pre-merge and pre-deploy gates passed.
Smoke tests for critical user journeys passed in target environment.
No unresolved critical defects in release scope.
Observability and rollback readiness confirmed.
Recommendation: Proceed with release.
```

### Amber signoff (conditional)

```md
Release Signoff: AMBER (Proceed with conditions)

One critical-path UI test is flaky; independent API validation and manual verification passed.
No telemetry indicators suggest product regression at this time.
Condition: flaky test owner assigned, fix due within 2 business days, quarantine expires on <date>.
Enhanced post-release monitoring enabled for checkout and payment flows.
Recommendation: Proceed with conditional release approval.
```

### Red signoff

```md
Release Signoff: RED (No-go)

Critical release-path behavior failed and product risk cannot be ruled out.
Evidence is incomplete for rollback-safe release decision.
Recommendation: Hold release until defect triage and verification are complete.
```

## Reusable release review template

```md
Release Quality Gate Review

Release:
Date:
QE lead:

RAG status:
- Pre-merge:
- Pre-deploy:
- Smoke:
- Regression:
- Observability:
- Data/environment:

Open critical risks:
- 

Accepted amber conditions:
- 

Rollback readiness:
- 

Decision:
- Go / Go with conditions / No-go

Approvers:
- QE:
- Engineering:
- Product:
```
