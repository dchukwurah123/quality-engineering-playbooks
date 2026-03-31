# Risk-Based Test Planning

Risk-based planning keeps test effort proportional to customer and business impact.

## Risk model

Score each story on:
- impact if failure escapes
- likelihood of failure
- detectability before release

Use High/Medium/Low or numeric scoring. Keep it simple and consistent.

## Sprint planning workflow

1. rank stories by risk during planning/refinement
2. assign test depth by risk tier
3. reserve automation health capacity
4. validate time budget against sprint scope

## Example planning matrix

| Story | Risk tier | Planned checks | Gate level |
|---|---|---|---|
| Payment retry logic | High | unit + API + UI smoke + exploratory | required |
| Profile avatar update | Medium | unit + API + targeted UI | required |
| Non-critical admin label text | Low | unit + manual spot check | informational |

## Handling incomplete stories in planning

If risk is high and requirements are incomplete:
- mark as "not planning-ready"
- create clarification action
- avoid over-committing test coverage that depends on unknown behavior

## Lightweight template: risk-based sprint test plan

```md
Risk-Based Sprint Test Plan

Sprint:
Stories reviewed:

High risk:
- Story:
  Failure impact:
  Planned checks:

Medium risk:
- Story:
  Planned checks:

Low risk:
- Story:
  Planned checks:

Automation health tasks:
- 
```
