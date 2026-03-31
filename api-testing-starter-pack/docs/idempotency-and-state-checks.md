# Idempotency and State Checks

Idempotency and state transition checks prevent subtle production defects in distributed systems.

## Idempotency checks

Validate operations expected to be idempotent:

- repeated identical request returns stable outcome
- duplicate requests do not create duplicate side effects
- idempotency key behavior is consistent where supported

## State transition checks

For workflow endpoints, verify:

- allowed transitions succeed with expected side effects
- forbidden transitions fail with rule-specific error
- transition history is recorded correctly

## Example scenarios

- `POST /payments/{id}/capture` called twice with same idempotency key:
  - first call succeeds
  - second call returns same canonical outcome (not duplicate capture)
- `POST /orders/{id}/ship` before payment:
  - returns rule violation
  - order remains unchanged

## Audit/history alignment checks

- each successful transition adds history record
- actor/source metadata is present
- timestamps are ordered and consistent

## Reusable mini-template

```md
Idempotency/State Check

Endpoint:
Initial state:
Action:
Repeat/invalid action:
Expected state after each action:
History/audit expectation:
```
