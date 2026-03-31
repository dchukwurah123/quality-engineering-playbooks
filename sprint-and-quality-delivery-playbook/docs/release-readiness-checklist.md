# Release Readiness Checklist

This checklist helps squads make release decisions with evidence, not optimism.

## Required readiness checks

- critical user journeys validated in current release build
- merge/release gates green or exceptions documented
- critical and high defects triaged with clear disposition
- rollback or mitigation plan confirmed
- monitoring and alerting coverage ready for changed paths

## Quality evidence pack

Collect before signoff:
- test execution summary by risk tier
- failed tests and disposition notes
- flaky test status and quarantine list
- outstanding known risks accepted by PM/engineering

## Handling incomplete stories at release time

If a story shipped with accepted gaps:
- ensure scope reduction is documented
- verify customer impact is understood
- carry forward explicit quality debt items into next sprint

## Example release call discussion

Feature set includes payment retry change and account profile edits.
- payment retry tests fully green across API + UI smoke
- profile edit has one deferred low-risk edge case with manual fallback
- decision: release approved with documented follow-up in next sprint

## Lightweight template: release readiness note

```md
Release Readiness Note

Release version:
Date:

Critical checks status:
Open defects:
Flaky/quarantine status:
Known accepted risks:
Rollback/mitigation:

Decision:
- Go / No-go
Approvers:
```
