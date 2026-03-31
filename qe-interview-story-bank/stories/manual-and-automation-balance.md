# Manual and Automation Balance

## Short version (STAR)

### Situation
A squad attempted to automate everything immediately, creating delivery friction and brittle tests for still-evolving features.

### Task
I needed to create a practical split between manual and automation work per sprint.

### Action
I introduced a risk/stability decision model for automate-now vs manual-now vs defer, tied to story readiness.

### Result
Sprint predictability improved and automation debt became controlled rather than hidden.

## Detailed version (STAR)

### Situation
The team had strong automation intent but no criteria for sequencing. Volatile stories were over-automated early, causing refactor churn and recurring flaky behavior.

### Task
My objective was to keep release confidence high while avoiding long-term automation debt.

### Action
- Established three-way split for each story:
  - automate now (high value + stable behavior)
  - manual now, automate later (high volatility)
  - manual only (low recurrence/low ROI)
- Required explicit automation trigger conditions for deferred cases.
- Added sprint capacity guardrail to reserve time for framework and flaky fixes.
- Reviewed split decisions with PM and tech lead during planning.

### Result
- Lower rework from prematurely automated volatile flows.
- Better sprint completion rate due to clearer quality scope.
- Improved automation health because maintenance work was planned, not postponed indefinitely.
- More credible release signoff because manual and automated evidence were intentional.

## Measurable outcomes

- automation rework: decreased noticeably
- sprint completion predictability: improved
- planned automation-health work: consistently included each sprint

## Likely follow-up questions

- How did you decide when a manual test should become automated?
- How did PM react to deferred automation?
- What metrics showed the split model worked?
- How did this approach change release confidence?
