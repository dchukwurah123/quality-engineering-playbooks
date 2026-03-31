# Test Case Generation Prompts

## Concise prompt

### Prompt

```text
Generate practical test cases from the provided feature context. Prioritize high-risk user flows, boundary behavior, and integration points. Return a compact table with: test id, scenario, test level (unit/api/ui), priority, preconditions, steps, expected result, and traceability link to requirement.
```

### Inputs

- feature description or ticket
- acceptance criteria
- known risks and dependencies

### Expected output

- prioritized test case list with clear pass/fail expectations
- explicit mapping to requirements

### When not to use

- requirements are incomplete or ambiguous
- architecture is actively changing and scope is unstable

### Human review responsibilities

Validate risk prioritization, remove duplicates, and confirm each test is executable in your current environment.

## Structured prompt

### Prompt

```text
Act as a senior SDET. Create a test design package from this feature input.

Input:
1) Feature summary
2) Acceptance criteria
3) Technical notes (services, UI modules, data constraints)
4) Known risks

Output sections:
1) Test scope statement (in/out)
2) Risk-ranked scenarios
3) Detailed test cases table with:
   - id
   - objective
   - level (unit/api/ui/e2e)
   - setup/data needs
   - execution steps
   - expected assertions
   - failure diagnostics to capture
   - requirement traceability
4) Candidate automation vs manual split with rationale
5) Gaps/questions requiring clarification

Keep it practical and avoid academic language.
```

### Inputs

- same as concise, plus architecture notes and non-functional constraints

### Expected output

- implementation-ready test plan draft with clear prioritization and traceability

### When not to use

- you need finalized test scripts, not test design
- product owner has not approved acceptance criteria

### Human review responsibilities

Approve scope boundaries, verify requirement mapping, and ensure automation recommendations align with team velocity and CI budget.

## Strict prompt

### Prompt

```text
Generate only high-confidence test cases from the provided requirement package.

Hard rules:
- Do not invent requirements.
- If input is missing, list blockers first.
- Each test must map to at least one explicit acceptance criterion ID.
- Include negative and boundary cases for every critical path.
- Separate deterministic checks from exploratory checks.
- Mark uncertain assumptions clearly.

Return exactly:
1) Blockers and missing information
2) Risk matrix (risk, impact, likelihood, detection level)
3) Test case set in markdown table:
   id | criterion_id | level | scenario | setup | steps | expected_result | priority | automate_now (yes/no) | reason
4) Minimal smoke subset for PR CI
5) Full regression subset for scheduled CI
```

### Inputs

- criterion IDs, acceptance criteria, risk list, system constraints, and release context

### Expected output

- auditable and traceable test design with explicit confidence boundaries

### When not to use

- early discovery sessions where brainstorming is the goal
- missing criterion identifiers and no traceability requirement

### Human review responsibilities

Check each criterion mapping, verify smoke/regression split, and reject any case with invented behavior or unclear assertion logic.
