# HTTP Status and Error Handling Checklist

Use this checklist to validate status codes and error semantics consistently.

## Status code checks

- success responses use expected 2xx codes by operation type
- validation failures return 4xx with clear field-level messages
- auth failures distinguish unauthenticated (401) and unauthorized (403)
- missing resources return 404 consistently
- conflict/state violations use 409 (or agreed alternative) consistently

## Error payload checks

- stable machine-readable error code present
- human-readable message is clear and safe
- correlation/request ID included where platform supports it
- no sensitive internals exposed in production responses

## Validation and business-rule examples

- invalid email format -> 400 with field error
- duplicate unique value -> 409 with conflict code
- invalid state transition -> 409 with transition rule detail

## Negative-path assertions

- verify no side effects occurred on failed operations
- verify response schema for error body remains stable
- verify retry behavior and idempotency rules where relevant

## Reusable mini-template

```md
Status/Error Check

Endpoint:
Scenario:
Expected status:
Expected error code/message pattern:
No-side-effect verification:
Traceability ref:
```
