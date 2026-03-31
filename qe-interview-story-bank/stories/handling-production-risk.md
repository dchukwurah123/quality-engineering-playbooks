# Handling Production Risk

## Short version (STAR)

### Situation
A high-visibility release had one critical-path test instability near go-live, creating uncertainty about product risk.

### Task
I needed to lead a disciplined go/no-go decision with limited time and incomplete certainty.

### Action
I used a RAG-based decision model, validated independent signals, and set conditional release controls with accountable follow-up.

### Result
The team made a defensible release decision, avoided panic reruns, and improved future release governance.

## Detailed version (STAR)

### Situation
Near release cutoff, a critical checkout test intermittently failed in CI. Leadership needed a decision quickly, but we had to distinguish test instability from potential product regression.

### Task
I was responsible for ensuring release quality risk was assessed with evidence and not intuition.

### Action
- Ran focused triage:
  - one controlled rerun with full diagnostics
  - cross-check with API validations and targeted manual verification
  - telemetry review for error and latency anomalies
- Applied lightweight RAG model:
  - Green if independent evidence confirmed behavior
  - Amber if likely test flake with mitigation and owner
  - Red if product risk could not be ruled out
- Proposed conditional release criteria for Amber:
  - named owner
  - quarantine expiry
  - post-release monitoring emphasis
  - fix deadline with escalation path
- Captured signoff wording and risk acceptance explicitly.

### Result
- Release decision was transparent and audit-friendly.
- No critical customer incident observed post-release.
- Team adopted the same risk model for future releases.
- Time spent in release-call debate decreased due to clearer evidence expectations.

## Measurable outcomes

- release decision time under uncertainty: improved
- post-release critical incidents for this path: none
- repeatability of release governance: increased across subsequent cycles

## Likely follow-up questions

- When would you force a no-go despite schedule pressure?
- How do you avoid normalizing flaky critical tests?
- What independent signals do you trust most under time pressure?
- How do you communicate conditional risk to non-technical stakeholders?
