# Framework Ownership

## Short version (STAR)

### Situation
A squad had fast feature delivery but unstable UI/API automation with duplicated utilities and unclear ownership.

### Task
I was asked to stabilize the framework and make test additions predictable across multiple contributors.

### Action
I defined framework ownership boundaries, introduced a layered architecture (core utilities, domain workflows, test specs), and added contribution standards with review gates for selectors, fixtures, and assertions.

### Result
Framework change failure rate dropped, onboarding speed improved, and feature teams could add tests with less rework.

## Detailed version (STAR)

### Situation
The team had grown quickly and the test framework evolved organically. We had inconsistent naming, mixed concerns in helper classes, and frequent regressions caused by framework-level changes.

### Task
As QE owner, I needed to turn the framework into an internal product: stable interfaces, clear extension patterns, and measurable health.

### Action
- Created a framework ownership model with maintainer rotation and PR standards.
- Split shared code into clear layers:
  - execution/core setup
  - data/fixture provisioning
  - UI/API abstractions
  - scenario-level tests
- Added CI checks for linting, smoke suite, and architecture rule validation.
- Introduced a small migration backlog to remove high-churn legacy helpers.
- Published a short contributor guide with examples of approved patterns.

### Result
- 35% reduction in test maintenance PR churn over two quarters.
- 40% faster average onboarding for engineers adding first automated test.
- Significant drop in framework-related flaky incidents in required CI checks.
- More predictable sprint estimates due to reduced automation rework.

## Measurable outcomes

- maintenance PR churn: down 35%
- first-test onboarding cycle time: down 40%
- framework-caused CI failures: down materially quarter-over-quarter

## Likely follow-up questions

- How did you decide what to refactor first?
- What governance did you add without slowing teams down?
- How did you handle disagreement on framework patterns?
- What metrics proved the framework changes were worth it?
