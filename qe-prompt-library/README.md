# QE Prompt Library

Reusable prompt templates for quality engineering and SDET workflows in Cursor or coding-focused LLMs.

This library is designed for day-to-day engineering work, not generic AI ideation. Each prompt file provides three versions:

- concise version
- structured version
- strict version

All prompts emphasize:

- engineering judgment over blind generation
- traceability to requirements, risks, and code context
- verifiable outputs that can be reviewed and tested

## Who this is for

- Senior QEs and SDETs
- Automation engineers
- QE tech leads supporting CI quality gates and test architecture

## How to use

1. Start with the concise prompt for quick exploration.
2. Use the structured prompt for normal delivery work.
3. Use the strict prompt for high-risk changes, regulated contexts, or merge-critical outputs.

## Prompt files

- `prompts/test-case-generation.md`
- `prompts/negative-test-generation.md`
- `prompts/api-assertion-design.md`
- `prompts/flaky-test-triage.md`
- `prompts/ci-failure-summary.md`
- `prompts/page-object-review.md`
- `prompts/refactor-for-maintainability.md`
- `prompts/acceptance-criteria-to-tests.md`
- `prompts/interview-story-extraction.md`

## Human review responsibilities

Before using generated output:

- confirm assumptions and constraints match the real system
- validate technical correctness against code and requirements
- remove low-value or redundant outputs
- verify traceability links (requirement -> test/assertion -> evidence)
- run and observe results in CI or local reproducible setup

No prompt in this library replaces accountable engineering review.
