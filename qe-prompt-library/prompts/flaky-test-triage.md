# Flaky Test Triage Prompts

## Concise prompt

### Prompt

```text
Analyze this flaky test failure and return: probable root cause, confidence level, evidence gaps, immediate containment action, and permanent fix options. Distinguish product bug risk from test bug risk.
```

### Inputs

- failure logs/artifacts
- test code snippet
- recent code changes

### Expected output

- triage summary with actionable next steps and ownership hint

### When not to use

- no failure evidence is available
- issue is deterministic and already known as product bug

### Human review responsibilities

Validate containment choice (retry/quarantine/fix) against release risk and team policy.

## Structured prompt

### Prompt

```text
Act as a QE incident triage lead. Diagnose this flaky test event.

Input:
1) Failure artifacts (logs, screenshots, traces, CI metadata)
2) Test implementation details
3) Environment and timing context
4) Recent product/framework changes

Output:
1) Severity classification (S0-S3) with rationale
2) Root-cause taxonomy classification:
   - locator/sync
   - data/state contamination
   - infra/environment
   - product regression
   - test design defect
3) Evidence quality score and missing evidence
4) Recommended immediate action:
   - fix now
   - quarantine with expiry
   - retry policy adjustment
   - product defect escalation
5) 24-hour remediation plan and owner checklist
```

### Inputs

- CI run data, stack traces, and reproducibility notes

### Expected output

- incident-quality triage note ready for ticketing

### When not to use

- broad framework redesign request (use maintainability/refactor prompts)

### Human review responsibilities

Approve severity and root-cause labels, then ensure remediation plan has an accountable owner and due date.

## Strict prompt

### Prompt

```text
Perform strict flaky triage with evidence-first rules.

Rules:
- No conclusion without evidence line-items.
- Separate hypotheses from confirmed findings.
- Provide confidence score (0-100) per hypothesis.
- Recommend quarantine only with owner + expiry + exit criteria.
- Retry recommendations must include measurable guardrails.

Return exactly:
1) Confirmed findings
2) Hypotheses with confidence and required validating steps
3) Product bug vs test bug decision table
4) Immediate action and risk impact
5) Done criteria for closure
```

### Inputs

- artifact links, reproducibility steps, failure frequency trend

### Expected output

- auditable triage package with explicit uncertainty handling

### When not to use

- quick informal debugging with no need for traceable decision records

### Human review responsibilities

Challenge weak evidence chains and verify closure criteria actually prove flake removal.
