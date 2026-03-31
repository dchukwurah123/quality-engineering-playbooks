# Acceptance Criteria to Tests Prompts

## Concise prompt

### Prompt

```text
Convert these acceptance criteria into a traceable test set. Include test level recommendation (unit/api/ui), priority, and explicit criterion mapping for each test.
```

### Inputs

- acceptance criteria list with IDs
- feature context and constraints

### Expected output

- mapped test list with priorities and coverage notes

### When not to use

- criteria are missing IDs or are too vague to test

### Human review responsibilities

Confirm each test verifies an actual criterion and remove redundant overlaps.

## Structured prompt

### Prompt

```text
Act as a senior QE translating acceptance criteria into implementation-ready tests.

Input:
1) Story/feature description
2) Acceptance criteria with identifiers
3) Non-functional constraints
4) Known integration risks

Output:
1) Scope assumptions
2) Criterion-to-test mapping table:
   criterion_id | test_id | level | scenario | key assertions | priority | automate_now
3) Coverage gaps and unclear criteria
4) PR-gate subset vs regression subset
5) Suggested test data and environment needs
```

### Inputs

- full criteria package and risk context

### Expected output

- traceable and executable test mapping with risk-aware split

### When not to use

- team needs finalized coded tests immediately without planning step

### Human review responsibilities

Resolve ambiguous criteria before implementation and confirm gating split fits CI time budget.

## Strict prompt

### Prompt

```text
Convert acceptance criteria to tests with strict traceability and no assumptions.

Rules:
- If a criterion is untestable as written, flag it as blocker.
- No generated test without criterion reference.
- Mark whether each test is deterministic in CI.
- Include negative checks where criterion implies validation/error handling.

Return:
1) Blockers
2) Mapping table:
   criterion_id | test_id | test_type | deterministic_in_ci (yes/no) | assertions | priority | gate_recommendation
3) Missing criteria that need product clarification
4) Human validation checklist before coding
```

### Inputs

- criterion IDs, expected behavior, and CI constraints

### Expected output

- audit-ready traceability matrix

### When not to use

- ideation sessions without formal criteria

### Human review responsibilities

Verify blocker list with product owner and confirm deterministic-in-CI judgments are realistic.
