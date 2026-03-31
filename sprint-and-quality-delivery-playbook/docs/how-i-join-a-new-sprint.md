# How I Join a New Sprint

This is a practical onboarding approach I use as a senior/principal QE when joining a product squad.

## Objectives in the first sprint

- understand product risk and release pressure
- establish quality collaboration model with PM and developers
- create a realistic verification and automation plan

## Day 1-2: align with PM and engineering lead

Discuss:
- sprint goals and release date constraints
- highest-risk stories and customer-visible flows
- expected quality gates for merge and release

Example questions:
- Which stories are release-critical vs deferrable?
- What failures are most expensive if missed?
- Which existing tests are trusted and which are noisy?

## Day 3-5: review story pipeline and technical health

- inspect upcoming stories for readiness and acceptance clarity
- map test levels: unit, API, UI, exploratory
- identify automation debt that can break sprint predictability

## Ceremony participation model

- **Planning:** confirm risk-based test approach and estimation impact.
- **Refinement:** challenge ambiguous acceptance criteria early.
- **Daily standup:** surface verification blockers and flaky test risk.
- **Demo and retro:** show evidence quality, not only pass/fail counts.

## Handling incomplete stories

When stories are incomplete, avoid silent assumptions. Use a quick triage:

1. classify missing details (business rule, error handling, data edge case)
2. assign owner (PM, dev, architecture, external dependency)
3. choose path:
   - block implementation if core behavior is undefined
   - proceed with explicit assumption + dated follow-up ticket

## Lightweight template: sprint quality kickoff note

```md
Sprint Quality Kickoff

Sprint Goal:
Top 3 quality risks:
1)
2)
3)

Critical stories:
- Story ID:
  Risk:
  Test approach:

Known blockers:
Assumptions made:
Owners and follow-up dates:
```

## Balancing short-term and long-term work

Reserve explicit capacity each sprint:
- 70-85% feature verification and automation for current scope
- 15-30% automation health (flake fixes, framework cleanup, data stability)

This protects delivery while preventing quality debt accumulation.
