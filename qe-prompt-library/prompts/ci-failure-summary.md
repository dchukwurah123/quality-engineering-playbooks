# CI Failure Summary Prompts

## Concise prompt

### Prompt

```text
Summarize this CI failure for engineers: failing stage, likely cause, affected scope, immediate next steps, and merge risk. Keep it concise and actionable.
```

### Inputs

- CI logs and stage outcomes
- changed files/commits
- test/report artifacts

### Expected output

- short failure brief ready for team channel or ticket update

### When not to use

- incident requires deep root-cause analysis document

### Human review responsibilities

Confirm summary does not hide uncertainty and correctly reflects gate impact.

## Structured prompt

### Prompt

```text
Act as a QE release engineer. Build a CI failure summary for rapid triage.

Input:
1) Workflow/job/stage results
2) Key log excerpts
3) Artifact links
4) Recent changes and suspected components

Output:
1) Incident header (run id, branch, SHA, trigger)
2) Failure classification:
   - build/config
   - test flake
   - product regression
   - infra/transient
3) Impact:
   - blocked gates
   - teams/services affected
4) Evidence bullets with confidence indicators
5) Recommended actions by priority (now/next/later)
6) Owner suggestions and escalation criteria
```

### Inputs

- CI metadata and artifact links with timestamps

### Expected output

- operational triage summary with traceable evidence

### When not to use

- only a pass/fail notification is needed

### Human review responsibilities

Verify owner assignments and ensure recommended actions match policy for required checks.

## Strict prompt

### Prompt

```text
Generate a strict CI failure report with no unsupported claims.

Constraints:
- Cite evidence source for each conclusion.
- Mark unknowns explicitly.
- Separate observed facts from inferred causes.
- Include merge decision recommendation: block / allow with exception / rerun with guardrails.

Return:
1) Facts
2) Inferences
3) Unknowns
4) Risk-based merge recommendation
5) Action list with owner and due time
```

### Inputs

- full job logs, artifacts, policy for merge gates

### Expected output

- evidence-backed failure report suitable for audit and release decisions

### When not to use

- low-stakes dev-only pipeline where strict reporting overhead is unnecessary

### Human review responsibilities

Approve merge recommendation and verify policy alignment before execution.
