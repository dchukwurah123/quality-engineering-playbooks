# Flaky Test Reduction

## Short version (STAR)

### Situation
Release confidence was low because required CI checks failed intermittently due to flaky tests.

### Task
I needed to reduce flakiness quickly without weakening quality gates.

### Action
I implemented a triage taxonomy, quarantine policy with expiry, and root-cause fixes focused on locator quality, test data isolation, and timing synchronization.

### Result
Flaky failure rate dropped significantly and teams trusted CI signals again.

## Detailed version (STAR)

### Situation
Multiple squads were rerunning pipelines frequently. Engineers could not tell if failures were product regressions or test instability, and release meetings spent too much time on uncertainty.

### Task
My goal was to restore trust in CI while preserving release protection.

### Action
- Introduced severity-based flaky triage with ownership SLAs.
- Required root-cause tags: locator, async timing, state contamination, infra.
- Added quarantine guardrails:
  - owner
  - expiry date
  - clear exit criteria
- Improved framework defaults:
  - stable locator strategy
  - API-based deterministic data setup
  - explicit waits for business-ready states
- Added weekly flaky metrics review with engineering leads.

### Result
- Pass-on-rerun rate decreased by 50% in two release cycles.
- Quarantine inventory reduced steadily due to enforced expiry rules.
- Mean time to triage dropped from days to same-day for high-severity cases.
- Required gate reliability improved, reducing release decision noise.

## Measurable outcomes

- pass-on-rerun rate: down 50%
- high-severity flaky triage time: reduced to same-day
- required gate stability: improved across releases

## Likely follow-up questions

- How did you avoid abusing retries?
- What did you do when teams resisted quarantine discipline?
- How did you separate product bugs from test bugs quickly?
- Which flake category gave the biggest improvement first?
