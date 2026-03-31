# Page Object Review Prompts

## Concise prompt

### Prompt

```text
Review this page object implementation for maintainability and flake risk. Return concrete issues, severity, and recommended refactors with example method boundaries.
```

### Inputs

- page object code
- failing tests or flaky symptoms
- selector strategy notes

### Expected output

- focused review findings with practical refactor steps

### When not to use

- no code available
- request is for greenfield page object generation only

### Human review responsibilities

Validate whether proposed abstractions match team architecture and naming conventions.

## Structured prompt

### Prompt

```text
Act as a senior QE reviewer. Evaluate this page object/component object design.

Assess:
1) Abstraction boundaries (page vs component vs workflow)
2) Selector robustness and stability
3) Wait/synchronization strategy
4) Assertion placement (inside vs outside page objects)
5) Reusability and duplication

Output:
1) Findings list with severity (critical/high/medium/low)
2) Anti-patterns detected
3) Recommended target structure
4) Incremental refactor plan with lowest-risk first steps
5) Example updated method signatures
```

### Inputs

- source files, coding standards, and sample failing tests

### Expected output

- actionable code review report and refactor roadmap

### When not to use

- complete framework rewrite decision (use broader architecture planning)

### Human review responsibilities

Prioritize fixes by impact and confirm no behavior regressions after refactor.

## Strict prompt

### Prompt

```text
Perform strict page object review with evidence-based recommendations only.

Rules:
- No stylistic nitpicks unless they impact reliability/maintainability.
- Every finding must reference exact code location and risk.
- Distinguish mandatory fixes from optional improvements.
- Include migration safety checks.

Return:
1) Mandatory findings table:
   file | symbol | issue | risk | required change
2) Optional improvements
3) Safe migration sequence
4) Validation checklist (tests to run, artifacts to capture)
```

### Inputs

- full relevant code snippets and existing test run outcomes

### Expected output

- high-signal review output fit for implementation planning

### When not to use

- early brainstorming without concrete code context

### Human review responsibilities

Approve mandatory findings list and verify migration checklist before merge.
