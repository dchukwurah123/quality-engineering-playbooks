# API Assertion Design Prompts

## Concise prompt

### Prompt

```text
Design robust API assertions for this endpoint/flow. Include status, schema/contract, business rules, side effects, and idempotency where relevant. Return assertions grouped by must-have vs nice-to-have.
```

### Inputs

- endpoint spec or OpenAPI fragment
- business rules
- sample request/response

### Expected output

- layered assertion checklist with clear expected behavior

### When not to use

- endpoint behavior is undocumented
- no known expected response contract

### Human review responsibilities

Confirm assertions reflect true business intent and avoid over-coupling to incidental response fields.

## Structured prompt

### Prompt

```text
Act as a senior API test engineer. Build an assertion design blueprint.

Input:
1) Endpoint details (method, path, auth)
2) Request rules and constraints
3) Response contract and version notes
4) Business outcomes and side effects

Output:
1) Assertion layers:
   - transport (status, headers, latency budget)
   - contract (required fields, types, enums)
   - business logic (rule outcomes)
   - side effects (db/event/state changes)
   - resilience (idempotency/retry behavior if applicable)
2) Assertion examples for success, validation failure, and auth failure
3) Anti-flake guidance for async or eventually consistent behavior
4) Minimal assertion set for PR CI and expanded set for scheduled CI
```

### Inputs

- API contract + behavior notes + downstream dependencies

### Expected output

- test-ready assertion design grouped by confidence level and run frequency

### When not to use

- request is for implementation code only
- no side-effect visibility exists and cannot be instrumented

### Human review responsibilities

Validate critical business assertions first; ensure latency and side-effect checks fit environment variability.

## Strict prompt

### Prompt

```text
Produce only contract-backed API assertions with explicit traceability.

Constraints:
- Every assertion must cite contract or requirement reference.
- Distinguish hard guarantees vs best-effort telemetry checks.
- Identify assumptions and unknowns before assertions.
- Include failure diagnostics to capture per assertion.
- No invented fields or status codes.

Return:
1) Unknowns/blockers
2) Assertion matrix:
   assertion_id | source_ref | assertion_type | check_expression | expected | severity | diagnostics_to_capture
3) PR required assertion subset
4) Non-blocking observability assertions
```

### Inputs

- requirement references, contract versions, environment assumptions

### Expected output

- auditable assertion matrix suitable for regulated or high-risk contexts

### When not to use

- quick ideation where contract traceability is not needed

### Human review responsibilities

Approve source references, calibrate severity assignments, and ensure observability checks do not cause false failures.
