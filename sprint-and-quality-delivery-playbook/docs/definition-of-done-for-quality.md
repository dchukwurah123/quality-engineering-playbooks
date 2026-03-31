# Definition of Done for Quality

Definition of Done (DoD) should make quality expectations explicit and enforceable.

## Squad-level quality DoD

A story is quality-done when:
- acceptance criteria are verified with evidence
- required automated checks pass in CI
- critical defects are resolved or explicitly accepted by product owner
- test artifacts and notes are traceable to story ID

## Engineering alignment points

- **With developers:** agree required unit/API/UI checks and testability hooks.
- **With PM:** agree acceptable risk and deferred test items.
- **With release owner:** ensure gate status and exceptions are documented.

## Balancing short-term and long-term health

Add at least one maintainability criterion:
- no new flaky tests introduced
- test code follows agreed abstractions
- automation debt ticket created for deferred hardening work

## Example DoD extension for high-risk stories

- negative-path checks included
- audit/history validation completed
- rollback behavior tested or simulated

## Lightweight template: quality DoD checklist

```md
Quality DoD Checklist

Story:
AC verified:
Required CI checks passed:
Known defects and disposition:
Traceability links (tests/reports):
Automation health impact:
Deferred quality debt (if any):
PO/QE/Dev signoff:
```
