# How to Split Manual vs Automation Work

Use manual and automation together based on risk, stability, and return on effort.

## Choosing what to automate first

Automate first when a scenario is:
- high business impact if broken
- repeated often (PR, regression, release)
- stable enough to avoid churn-heavy maintenance

Keep manual first when:
- requirement is still changing rapidly
- UX discovery is in progress
- setup complexity is high and short-lived

## Practical split model

- **Automate now:** stable critical paths, contract checks, core workflows
- **Manual now, automate later:** volatile UI branches, low-frequency edge cases
- **Manual only:** one-off checks, highly exploratory behavior

## Example

Feature: returns workflow
- automate API contract and state transitions now
- automate core UI happy path once design stabilizes
- keep rare exception handling manual for first sprint

## Aligning with developers and PM

Make split decisions visible in planning:
- PM sees risk and release impact
- Devs understand what test hooks/data setup are needed
- QE can estimate automation health work explicitly

## Balancing short-term vs long-term automation health

If sprint pressure is high, do not skip all automation health tasks. Keep at least one of:
- flaky suite cleanup
- shared fixture hardening
- page object/API client refactor with highest reuse

## Lightweight template: test split card

```md
Test Split Card

Story:
Automate now:
- Scenario:
  Reason:

Manual now:
- Scenario:
  Reason:
  Automation trigger:

Deferred:
- Scenario:
  Owner:
  Target sprint:
```
