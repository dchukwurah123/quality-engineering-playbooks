# Quality Gates

Quality gates are decision policies. They should increase release confidence without creating avoidable delivery drag.

## Why this matters

If gates are too weak, defects escape. If gates are too rigid or noisy, teams bypass them and trust collapses. Effective gates are risk-aligned, measurable, and owned.

## Good pattern

Define gates by decision point:
- merge gate for code integration confidence
- release gate for production readiness
- post-release gate for early signal monitoring

For each gate, define:
- required signals
- pass/fail thresholds
- allowed exceptions and approval path
- ownership and response-time expectations

Revisit thresholds with defect escape and lead-time data, not intuition.

## Anti-pattern

Binary pass/fail based on a single unstable suite, or adding more checks without removing low-value ones. Another anti-pattern is allowing undocumented exceptions that weaken gate integrity.

## Practical examples

### Java/Selenium-style framework

Use a small, stable UI smoke set for merge gates. Keep broader UI regression outside merge-critical path unless risk profile requires it.

### Playwright

Run deterministic smoke checks in parallel for speed, and enforce trace-on-failure for actionable diagnostics. Gate merges on stable tests only, with explicit quarantine handling.

### API testing

Gate on contract compatibility, critical workflow tests, and key negative-path validations. Include backward-compatibility checks for versioned endpoints.

### CI

Implement staged gates:
1. compile/lint/unit
2. API critical path
3. UI smoke
4. optional extended suites by branch policy

Expose gate outcomes in a single report so engineers can identify blocking signal quickly.

## When to automate vs when not to automate

Automate gates where rules are explicit, measurable, and consistently enforceable by pipeline systems.

Do not automate exception approval logic that requires product or risk context beyond available telemetry. Keep exception handling lightweight but auditable with human accountability.
