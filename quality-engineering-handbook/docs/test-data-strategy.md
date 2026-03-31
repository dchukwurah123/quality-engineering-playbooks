# Test Data Strategy

Reliable automation depends on reliable data. Data design should be intentional, versioned, and environment-aware.

## Why this matters

Many false failures come from weak data control: shared mutable records, stale fixtures, and environment drift. A data strategy reduces nondeterminism and makes failures easier to diagnose and reproduce.

## Good pattern

Define test data by purpose and lifecycle:
- baseline reference data for stable lookups
- generated scenario data for test isolation
- masked production-like data for realism where needed

Use data contracts and builders so tests express intent (`createActiveSubscriptionWithOverdueInvoice`) rather than hard-coded payload fragments.

## Anti-pattern

Embedding raw test data directly in tests with hidden dependencies on preexisting environment state. Another anti-pattern is reusing global accounts or records across suites, which creates ordering dependency and contamination.

## Practical examples

### Java/Selenium-style framework

Use factory helpers that create and clean up entity data through APIs before UI validation. Keep IDs dynamic and avoid dependence on seeded manual records.

### Playwright

Use per-test fixtures to provision user state and teardown hooks to remove artifacts. Keep authentication state snapshots short-lived and regenerated when auth rules change.

### API testing

Use schema-aware payload builders and versioned fixture templates. Include negative and boundary data classes explicitly to prevent silent gaps in validation.

### CI

Run data health checks before test execution (schema compatibility, required seed sets, environment flags). Fail fast when data prerequisites are broken and publish diagnostics that identify missing or invalid datasets.

## When to automate vs when not to automate

Automate when test data can be provisioned reproducibly and isolated per scenario or suite.

Do not automate scenarios that require sensitive, unmaskable production data or manual legal/compliance review. Use controlled manual validation with audit-friendly checklists in those cases.
