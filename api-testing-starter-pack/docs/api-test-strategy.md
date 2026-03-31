# API Test Strategy

This strategy is a reusable baseline for service-layer validation across squads.

## Goals

- catch high-impact regressions early at API layer
- validate behavior and contracts before UI tests
- provide reliable CI signals with maintainable suites

## Coverage model

Plan tests across these categories:

- auth and authorization
- CRUD operations
- validation errors
- business-rule failures
- workflow/state transitions
- audit/history endpoints

## Practical layering

- **Fast PR checks:** auth smoke, critical CRUD happy path, key validation checks
- **Post-merge checks:** expanded negative tests, workflow transitions
- **Scheduled/release checks:** broad matrix including role/permission and history/audit consistency

## Example scope by endpoint type

- `/auth/token`: token issuance, invalid credentials, token expiry behavior
- `/orders`: create/update/read/delete plus invalid payload handling
- `/orders/{id}/approve`: transition rules and forbidden transitions
- `/orders/{id}/history`: timeline completeness and actor attribution

## Data and environment strategy

- use isolated data where possible
- avoid shared mutable records across parallel tests
- control environment variables by stage (local, qa, staging)

## CI guidance

- fail fast on critical API checks in PR
- publish JUnit/HTML artifacts for failed API runs
- track flaky API cases separately from product regressions
