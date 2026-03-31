# Flaky Test Triage Playbook

This playbook is a practical operating guide for identifying, triaging, and fixing flaky tests in automation systems. It is designed for cross-stack quality engineering teams running Selenium/TestBench-style suites, Playwright suites, API tests, and CI pipelines.

## What I would do in the first 30 minutes of investigation

1. Confirm the failure pattern:
   - single test or cluster
   - one environment or many
   - first-time failure or recurring signature
2. Pull the latest failing run artifacts:
   - logs, screenshots/video, traces, request/response logs, CI job metadata
3. Re-run once in the same environment and once locally (if possible) with diagnostic flags enabled.
4. Classify probable bucket quickly:
   - locator/sync issue
   - data/state contamination
   - environment/infrastructure instability
   - product behavior regression
5. Decide immediate action:
   - fix now if root cause is obvious and low-risk
   - quarantine with owner + expiry if blocking and unclear
   - escalate as product bug if reproducible behavior defect

Goal in 30 minutes: convert uncertainty into a bounded hypothesis and a clear ownership path.

## Severity model for flaky tests

Use severity to prioritize engineering effort, not just incident noise.

| Severity | Operational impact | Typical action window | Default action |
|---|---|---|---|
| S0 Critical | Blocks releases or invalidates required merge gate | Same day | Immediate triage, assign incident owner, fix or quarantine within SLA |
| S1 High | Frequent PR noise, reruns common, slows team | 1-2 days | Root-cause within 24h, remediation sprint priority |
| S2 Medium | Intermittent failures in non-blocking suites | 1 week | Batch triage, fix in planned maintenance |
| S3 Low | Rare or low-value test instability | Backlog | Reassess test value; fix, demote, or delete |

Severity factors:
- business criticality of covered scenario
- gate criticality (required vs informational)
- failure frequency trend
- mean reruns needed to pass
- blast radius (single team vs org-wide)

## Triage decision tree

```text
Failure detected
  -> Is this a required gate?
      -> Yes: Is failure reproducible in rerun + local/isolated run?
          -> Yes: Product behavior changed?
              -> Yes: Log product defect, keep test as signal, coordinate fix
              -> No: Test/system issue -> classify root cause and fix
          -> No: Infra/transient signal?
              -> Yes: Apply bounded retry + infra follow-up
              -> No: Quarantine with owner + expiry, continue investigation
      -> No: Is this test high-value and stable historically?
          -> Yes: Investigate and fix within normal SLA
          -> No: Consider delete or redesign after value review
```

## Root-cause taxonomy

Tag each flaky incident with one primary cause and optional secondary cause.

### 1) Synchronization and timing

Symptoms: timeout drift, race conditions, element not ready, eventual consistency gaps.

### 2) Locator and UI contract drift

Symptoms: stale selectors, unstable attributes, dynamic IDs, DOM redesign impact.

### 3) State and data contamination

Symptoms: order-dependent failures, cross-test interference, polluted shared accounts/data.

### 4) Environment and infrastructure

Symptoms: test host resource starvation, network jitter, DNS/dependency instability, clock skew.

### 5) Product behavior defects

Symptoms: deterministic failure with valid test expectation, API/UI contract break, regression.

### 6) Test design and assertion defects

Symptoms: over-broad assertions, hidden assumptions, side effects in setup/teardown.

## How to gather evidence

Collect evidence once, in a repeatable bundle:

- **Execution context:** commit SHA, branch, CI run ID, environment, container/image versions.
- **Test diagnostics:** test name, parameters, retry index, timing breakdown.
- **UI evidence:** screenshot/video, DOM snapshot, console logs, network HAR/trace.
- **API evidence:** request/response pairs, status codes, payload diffs, correlation IDs.
- **System evidence:** service logs, dependency health, resource metrics around failure window.

Framework-specific hints:
- **Selenium/TestBench-style:** capture browser console logs, page source, and explicit wait telemetry.
- **Playwright:** store trace zip on failure and include step timeline.
- **API suites:** attach contract/schema validation report and endpoint latency percentiles.
- **CI:** attach worker type, queue time, and parallel shard metadata.

## How to distinguish product bugs from test bugs

Use this practical check:

Product bug indicators:
- failure reproduces consistently with valid user flow or API call
- behavior violates explicit acceptance criteria or contract
- same issue appears in manual run or telemetry

Test bug indicators:
- assertion expects outdated behavior
- selector or setup logic fails while product still behaves correctly
- failure disappears after isolated environment reset with no code change

If unclear, open dual-track tickets:
- one for product investigation
- one for test reliability hardening

Close the non-causal ticket once evidence converges.

## How to handle retries responsibly

Retries are a temporary risk-control tool, not a quality strategy.

Rules:
- allow retries only where transient instability is known and measurable
- cap retries (typically 1-2), never unbounded
- log retry count and pass-on-retry rate
- fail workflow if retry budget is exceeded over a rolling window

Good practice:
- retry at the smallest unit (test case or request), not whole pipeline
- pair retries with root-cause ticket and expiration date

Anti-pattern:
- increasing retries to force green pipelines without stabilization work

## How to fix locator problems

### Practical fixes

1. Prefer stable test IDs or accessibility-based selectors.
2. Avoid brittle CSS/XPath chains tied to layout hierarchy.
3. Encapsulate selectors in page/component objects, not test cases.
4. Add readiness checks tied to user-visible state before interaction.

### Stack-specific examples

- **Selenium/TestBench-style:** move fragile locators into page objects and enforce explicit waits for actionable state.
- **Playwright:** prefer `getByRole`, `getByLabel`, `getByTestId`; avoid nth-child style locators unless contractually stable.
- **CI impact:** track selector-change incident count per release.

## How to fix state/data contamination

### Practical fixes

1. Create isolated test data per test or shard.
2. Enforce deterministic teardown and idempotent cleanup.
3. Remove shared mutable accounts unless explicitly serialized.
4. Use immutable seed data for reference-only lookups.

### Stack-specific examples

- **Selenium/TestBench-style:** provision entities via API before UI checks; avoid reusing admin session state.
- **Playwright:** use per-test fixtures and isolated browser contexts.
- **API suites:** generate unique resource IDs and clean via tagged teardown jobs.
- **CI:** avoid running stateful suites in parallel without data partition strategy.

## How to fix async timing problems

### Practical fixes

1. Replace fixed sleeps with condition-based waits.
2. Wait on business-ready states, not only DOM presence.
3. For eventual consistency, use bounded polling with clear timeout contracts.
4. Capture step-level timing metrics to detect drift trends.

### Stack-specific examples

- **Selenium/TestBench-style:** explicit waits for visibility/clickability plus post-action state assertions.
- **Playwright:** leverage auto-waiting correctly; avoid reusing stale handles after navigation.
- **API suites:** poll for terminal state with max attempts and jittered intervals.
- **CI:** separate test timeout from job timeout; keep both intentional and documented.

## How to decide whether to quarantine or delete a test

Quarantine when:
- business value is high
- failure is real but root cause needs deeper investigation
- you have an owner, expiry date, and remediation ticket

Delete (or redesign) when:
- scenario has low value and duplicates stronger signals
- maintenance cost exceeds risk reduction
- requirement is obsolete or better covered at a lower layer

Mandatory quarantine policy:
- owner assigned
- reason tagged with taxonomy
- target exit date
- status reviewed at least weekly

## Metrics to track over time

Track reliability as a product metric:

- flaky failure rate by suite and by owner
- pass-on-retry rate
- mean time to triage (MTTT)
- mean time to fix (MTTFix)
- quarantine count and quarantine aging
- % of required-gate failures caused by flaky tests
- defect escape rate correlation vs flaky trend

Use trends for action, not reporting only. Set threshold-based alerts for S0/S1 patterns.

## Example bug templates

### Template: flaky test issue

```md
Title: [Flaky][S1] Checkout tax calculation intermittently fails in PR gate

Environment:
- CI run: <run-url>
- Branch/SHA: <sha>
- Suite: <suite-name>

Observed behavior:
- Fails ~3/10 runs with timeout waiting for total update
- Passes on immediate rerun

Evidence:
- Playwright trace: <artifact-link>
- Screenshot/log bundle: <artifact-link>
- API latency spike seen in dependency service

Root-cause hypothesis:
- Async timing race between cart update and UI total rendering

Immediate action:
- Quarantined test with expiry <date>
- Owner assigned: <name>

Planned fix:
- Add business-state wait + instrument response timing
```

### Template: product bug discovered via flaky triage

```md
Title: [Product Regression] Order summary total not updated after discount apply

Reproduction:
1. Create order with item X
2. Apply discount code Y
3. Observe summary total

Expected:
- Total reflects discounted amount consistently

Actual:
- Total intermittently shows stale pre-discount value

Evidence:
- UI trace/screenshot: <artifact-link>
- API response confirms updated total while UI remains stale

Impact:
- User-visible inconsistency in checkout flow
```

## Example triage notes

```md
Triage Note - 2026-03-31

Test: checkout_total_updates_after_coupon
Severity: S1
Gate: Required PR gate
Primary taxonomy: Synchronization and timing
Secondary taxonomy: Locator/UI contract drift

Findings:
- Failure occurs on slower CI workers only
- Element is present but value not yet updated
- Selector currently points to container, not resolved total value node

Decision:
- Quarantine for max 5 days
- Fix in progress: stable selector + explicit wait for updated value state

Owner:
- QE Platform Team
```

## Example "done" criteria for a flaky fix

A flaky fix is done when all criteria are met:

1. Root cause is documented and tagged in taxonomy.
2. Fix is merged with evidence of deterministic behavior.
3. Test passes N consecutive runs in CI (team standard, for example 30+).
4. Pass-on-retry rate drops to target threshold.
5. Quarantine removed (if applied) and ticket closed with verification notes.
6. Preventive guardrail added where appropriate (selector standard, fixture rule, timeout policy, or CI health check).

## Practical operating model by stack

### Selenium/TestBench-style suites

- enforce page/component abstraction and selector contracts
- standardize explicit waits for business states
- centralize driver/session diagnostics

### Playwright

- use role/label/test-id locators by default
- capture traces on failure automatically
- keep fixtures isolated and deterministic

### API test suites

- separate transport concerns from business assertions
- version contracts and fixtures
- use bounded polling for async workflows

### CI pipelines

- keep required gates stable and fast
- quarantine with accountability, not silently
- publish flaky metrics and remediation SLAs

## Final guidance

The goal is not only to make tests pass. The goal is to build a trustworthy feedback system that helps engineers ship with confidence. Every flaky triage should end with either a durable fix, a deliberate de-scope decision, or a clearer signal design.
