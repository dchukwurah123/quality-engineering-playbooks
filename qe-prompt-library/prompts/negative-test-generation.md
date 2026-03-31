# Negative Test Generation Prompts

## Concise prompt

### Prompt

```text
Generate negative test scenarios for the provided feature/API flow. Focus on invalid input, authorization failures, state violations, and dependency failures. Return tests with: scenario, invalid condition, expected error behavior, and assertion points.
```

### Inputs

- happy-path flow
- validation rules and error contracts
- auth and permission model

### Expected output

- prioritized negative test set tied to concrete failure behaviors

### When not to use

- error behavior is undefined
- validation rules are still being negotiated

### Human review responsibilities

Confirm each negative case reflects real product policy, not hypothetical constraints.

## Structured prompt

### Prompt

```text
Act as a QE engineer designing robust negative coverage.

Use this input:
1) Feature/API behavior
2) Validation and business rules
3) Security and authorization constraints
4) Data model and state transitions

Produce:
1) Negative scenario categories:
   - input validation
   - auth/authz
   - state transition violations
   - dependency and timeout faults
2) For each category, provide test cases with:
   - case id
   - trigger condition
   - expected status/error contract
   - required assertions (response, logs, side effects)
   - recommended layer (unit/api/ui)
3) A minimal PR-gate negative smoke subset
4) Risks not covered due to missing information
```

### Inputs

- feature specs, API contracts, and system error handling expectations

### Expected output

- category-based negative coverage plan with test-level recommendations

### When not to use

- request is for happy-path coverage only
- team has no stable error contract baseline

### Human review responsibilities

Verify expected error contract details and ensure tests do not leak sensitive internal messages.

## Strict prompt

### Prompt

```text
Generate strictly evidence-based negative tests only.

Rules:
- Do not create cases without source rule references.
- Every test must include source reference (criterion, API contract clause, security requirement).
- Include expected code/message contract and side-effect expectations.
- Flag all missing error-contract details as blockers.
- Mark each case as automate-now or manual-now with reason.

Output format:
1) Blockers
2) Negative test matrix:
   id | source_ref | category | invalid_input_or_state | expected_error | side_effect_assertion | level | priority | automate_now
3) PR-gate subset
4) Release-gate subset
```

### Inputs

- explicit rules, contract docs, compliance/security constraints

### Expected output

- traceable negative coverage matrix with gating recommendations

### When not to use

- exploratory fuzzing ideation without strict traceability requirements

### Human review responsibilities

Review source references, verify side-effect assertions, and confirm priority aligns with threat and business impact.
