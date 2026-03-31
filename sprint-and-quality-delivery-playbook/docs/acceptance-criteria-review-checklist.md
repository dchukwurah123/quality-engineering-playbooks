# Acceptance Criteria Review Checklist

Use this checklist in refinement to prevent downstream rework.

## Core checklist

- Criteria describe observable outcomes, not implementation details.
- Success and failure behavior are both defined.
- Data and permission constraints are explicit.
- State transitions are clear (before/after expectations).
- Non-functional expectations are stated where relevant (latency, audit, security).

## Alignment checks with PM and developers

- PM confirms business priority and acceptable tradeoffs.
- Developers confirm feasibility and dependency assumptions.
- QE confirms testability at unit/API/UI levels.

## Handling incomplete criteria

If any critical criterion is missing:
- log blocker explicitly
- assign owner (PM/dev)
- add due date before sprint commit when possible

## Realistic examples of weak vs strong criteria

Weak: "System validates coupon codes."

Strong:
- invalid coupon returns user-facing validation message
- expired coupon returns code-specific error
- valid coupon updates order total and audit event

## Lightweight template: AC review note

```md
AC Review Note

Story:
Checklist status:
- Success path defined: yes/no
- Failure path defined: yes/no
- Data constraints defined: yes/no
- State transitions defined: yes/no

Gaps:
- 

Owners and due dates:
- 
```
