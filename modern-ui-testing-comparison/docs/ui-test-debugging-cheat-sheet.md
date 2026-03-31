# UI Test Debugging Cheat Sheet

Use this flow to reduce investigation time and avoid guess-driven reruns.

## Fast triage flow

1. classify failure: product bug, test bug, data/state issue, infra issue
2. reproduce once with diagnostics enabled
3. compare passing vs failing evidence
4. choose action: fix now, quarantine with expiry, or escalate product defect

## Tool-specific debugging strengths

- **Playwright:** trace viewer, screenshots/video, network and console capture.
- **Cypress:** interactive runner and command timeline are excellent for local diagnosis.
- **Selenium:** debugging quality depends on framework artifacts (logs, screenshots, network hooks, wait telemetry).

## CI behavior and flake notes

- flaky tests often correlate with data contamination and timing drift
- retry is containment, not cure
- upload artifacts on every failure path (`if: always()` in CI workflows)

## Short TypeScript snippets

### Playwright diagnostics

```ts
test.use({ trace: "retain-on-failure", screenshot: "only-on-failure" });
```

### Cypress diagnostics pattern

```ts
afterEach(function () {
  if (this.currentTest?.state === "failed") {
    cy.task("log", `Failed test: ${this.currentTest.title}`);
  }
});
```

## Common root causes and fixes

- **Locator drift:** move to role/label/test-id selectors.
- **Async race:** replace sleeps with state-based waits.
- **State contamination:** isolate test data/session and avoid shared mutable accounts.
- **Environment instability:** track host/resource metrics and separate infra failures from product defects.

## When to quarantine

Quarantine only if:
- test is high-value but currently unstable
- owner and expiration date are defined
- exit criteria for restoration are documented

Delete or redesign if:
- signal is low-value and duplicated elsewhere
- maintenance cost consistently exceeds risk reduction
