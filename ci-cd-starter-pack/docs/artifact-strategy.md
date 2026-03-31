# Artifact Strategy

Artifacts are operational evidence. A strong artifact strategy shortens time-to-diagnosis and preserves release confidence under failure.

## Why artifacts matter

Without artifacts, teams rely on reruns and guesswork. With artifacts, failures become reproducible investigations with objective evidence.

A useful artifact policy answers:

- what should be captured
- when it should be captured
- how long it should be retained
- who owns review and cleanup

## Baseline artifact set by test type

### Node, Java, Python test workflows

Capture:

- machine-readable test reports (JUnit XML or equivalent)
- coverage reports where available
- framework logs and failure summaries

These artifacts support trend analysis and quick PR-level triage.

### Playwright workflows

Capture:

- HTML report
- per-test trace on failure
- screenshots and video where enabled

These artifacts are high-value for race conditions and environment-specific UI failures.

### Postman/Newman workflows

Capture:

- Newman JUnit report
- optional raw run log for failed collections

This gives a clean signal for API collection pass/fail and contract drift review.

## Artifact retention and storage

Retention should match operational need and storage budget.

Recommended starting point:

- PR artifacts: 7-14 days
- release candidate artifacts: 30+ days
- compliance-critical evidence: align with policy requirements

Avoid long retention for low-value artifacts that are rarely inspected.

## Naming and discoverability

Use consistent artifact naming that encodes workflow and scope. Example:

- `node-20-reports`
- `python-3.11-reports`
- `playwright-reports`
- `postman-newman-reports`

Consistent names reduce lookup friction and simplify automation for downstream processing.

## Anti-patterns to avoid

- uploading everything by default, creating noisy and expensive archives
- uploading nothing on failure, forcing expensive reruns
- changing artifact paths without updating documentation and triage playbooks

## Practical checklist

Before enabling a workflow in required checks:

1. confirm failure artifacts are uploaded on `if: always()`
2. verify report files are parseable by your reporting tools
3. validate retention aligns with incident triage timelines
4. confirm owners know where artifacts are and how to use them
