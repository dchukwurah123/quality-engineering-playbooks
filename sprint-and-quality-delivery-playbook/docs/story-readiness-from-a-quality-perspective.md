# Story Readiness From a Quality Perspective

Story readiness determines whether quality work can be planned and executed predictably inside the sprint.

## Readiness criteria I use

A story is quality-ready when it has:

- clear acceptance criteria with measurable outcomes
- error and edge-case expectations
- data/setup constraints documented
- dependencies and non-functional expectations called out

## Handling incomplete stories

Common incomplete patterns:
- happy path only, no failure behavior
- missing permission/auth expectations
- no clarity on state transitions

Operational rule:
- if missing details change test scope significantly, do not mark story ready
- create a refinement action item with owner and deadline

## Aligning with PM and developers

Use a 10-minute readiness huddle in refinement:
- PM confirms business intent and priority tradeoffs
- Dev clarifies implementation constraints and dependency risk
- QE confirms verification strategy and data/environment needs

## Realistic example

Story: "User can update billing address."

Not ready:
- no rule for invalid postal code
- no expected behavior for downstream validation service timeout

Ready after clarification:
- invalid postal code returns inline error
- timeout shows retry message and keeps previous address unchanged

## Lightweight template: readiness check

```md
Story Readiness Check

Story ID:
Ready status: Ready / Needs refinement

Missing details:
- 

Quality risks:
- 

Required clarifications:
- Owner:
  Question:
  Due date:

Test levels planned (unit/api/ui/manual):
```
