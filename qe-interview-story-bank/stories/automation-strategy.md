# Automation Strategy

## Short version (STAR)

### Situation
The team had high automation volume but low confidence because effort was concentrated in brittle end-to-end tests.

### Task
I needed to redesign strategy to improve confidence-per-minute and reduce maintenance cost.

### Action
I moved strategy to risk-based layering: more unit/API coverage, focused UI smoke, and targeted E2E for critical flows.

### Result
Feedback became faster, flaky noise dropped, and release confidence increased.

## Detailed version (STAR)

### Situation
Automation had grown with no clear strategy. Most failures came from expensive UI suites, while API and contract gaps caused escaped issues.

### Task
I was responsible for defining a practical automation strategy aligned with sprint delivery and release risk.

### Action
- Built a risk map of critical business flows and failure impact.
- Rebalanced test pyramid:
  - strengthen service-level checks for business rules
  - keep UI tests focused on critical user journeys
  - reserve full E2E coverage for highest-risk transitions
- Defined PR vs post-merge vs release test scopes.
- Introduced acceptance-criteria-to-test traceability to avoid redundant tests.
- Added quarterly strategy review using defect escape and flaky trends.

### Result
- PR feedback cycle time reduced by roughly 30%.
- Escaped defects in critical API workflows dropped quarter-over-quarter.
- UI suite volume reduced while confidence improved.
- Team estimation became more accurate due to clearer strategy boundaries.

## Measurable outcomes

- PR cycle time: down ~30%
- critical workflow escapes: down over subsequent quarters
- UI automation footprint: reduced with higher signal quality

## Likely follow-up questions

- How did you choose what to remove from UI tests?
- What resistance did you get from stakeholders?
- How did you prove reduced test count did not reduce confidence?
- How did strategy differ for high-risk vs low-risk domains?
