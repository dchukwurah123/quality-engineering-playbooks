# Refactor for Maintainability Prompts

## Concise prompt

### Prompt

```text
Propose a maintainability-focused refactor for this test automation code. Keep behavior unchanged. Return hotspots, refactor steps, and validation checks.
```

### Inputs

- existing code and pain points
- current flaky/failure patterns
- test runtime constraints

### Expected output

- prioritized refactor plan with low-risk sequence

### When not to use

- objective is feature expansion, not maintainability

### Human review responsibilities

Ensure proposed changes preserve behavior and do not hide product issues.

## Structured prompt

### Prompt

```text
Act as a QE codebase maintainer. Design an incremental refactor plan.

Input:
1) Current implementation snippets
2) Pain points (duplication, brittle selectors, hidden waits, mixed concerns)
3) Constraints (timeline, release window, CI budget)

Output:
1) Maintainability diagnosis by category:
   - complexity
   - coupling
   - duplication
   - observability gaps
2) Proposed target structure
3) Step-by-step refactor plan (small, reversible steps)
4) Risk controls (feature flags, branch strategy, test gates)
5) Validation matrix (what to run after each step)
```

### Inputs

- code samples, architecture notes, and constraints

### Expected output

- practical roadmap for safe refactoring in active delivery

### When not to use

- no ability to run validation tests after changes

### Human review responsibilities

Approve step order, confirm rollback strategy, and track regression signals during rollout.

## Strict prompt

### Prompt

```text
Generate a strict refactor plan with behavior-preservation guarantees.

Constraints:
- No broad rewrites.
- Each step must be independently testable and reversible.
- Include explicit "definition of safe" checks per step.
- Mark assumptions and unknowns.

Return:
1) Assumptions/unknowns
2) Refactor steps table:
   step | change | expected benefit | risk | validation check | rollback action
3) Required CI checks for merge gating
4) Post-merge monitoring plan
```

### Inputs

- current code baseline, test suite health, rollback constraints

### Expected output

- controlled refactor sequence suitable for production teams

### When not to use

- greenfield implementation with no legacy constraints

### Human review responsibilities

Verify safety checks are realistic and ensure rollback actions are executable.
