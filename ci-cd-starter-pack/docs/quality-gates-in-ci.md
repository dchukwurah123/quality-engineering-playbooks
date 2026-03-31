# Quality Gates in CI

Quality gates should enforce release confidence while preserving delivery flow.

## Gate design principles

A gate is effective when it is:

- risk-aligned to critical product behavior
- stable enough to trust
- fast enough for intended decision point
- owned, with clear remediation expectations

Gate definitions should be versioned and reviewed as part of engineering standards.

## Gate types and recommended scope

### PR merge gate

Purpose: decide if code can be integrated safely.

Common required checks:

- build and static analysis
- unit tests
- critical API checks
- small, stable UI smoke suite

Keep this gate fast and deterministic.

### Post-merge gate

Purpose: detect broader integration issues quickly after merge.

Common checks:

- expanded integration suites
- broader API scenario coverage
- environment readiness checks

### Release gate

Purpose: decide production readiness.

Common checks:

- full regression (or risk-prioritized equivalent)
- security and compliance checks as applicable
- release environment validation

## How to handle flaky tests in gates

Do not let known flaky tests hold merge-critical gates hostage. Instead:

- quarantine flaky tests with owner + expiry date
- keep quarantine visible in reports and dashboards
- track flaky rate as a quality KPI
- require a stabilization plan before reintroducing as required checks

Use temporary retries only for narrowly defined infrastructure instability.

## Sensible merge gating strategy

A practical strategy for most teams:

1. required on PR: fast, high-signal, stable checks
2. required on default branch/release: broader and longer-running checks
3. documented exception path with accountable approval

If required checks are consistently slow or noisy, refine suite scope and test architecture before adding more gates.

## Metrics to review monthly

Track these metrics to keep gates healthy:

- PR gate median and p95 duration
- false failure rate
- flaky test rate by suite
- defect escape rate after merge and release
- rerun frequency per workflow

Use metrics to tune scope, not to justify permanent gate bypasses.
