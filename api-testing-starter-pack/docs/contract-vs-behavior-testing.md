# Contract vs Behavior Testing

Both contract and behavior testing are needed for reliable API quality signals.

## Contract testing

Focus: schema, required fields, types, enums, status code contract.

Best for:
- catching breaking API shape changes early
- enforcing compatibility across service consumers

Limitation:
- can pass even when business behavior is wrong

## Behavior testing

Focus: business rules, state transitions, side effects, cross-endpoint workflows.

Best for:
- validating real user/business outcomes
- detecting rule regressions beyond schema

Limitation:
- often slower and requires richer test data/setup

## Practical balance

- PR: key contract checks + critical behavior smoke flows
- Post-merge: expanded behavior transitions and negative paths
- Release: full workflow and history/audit coverage

## Example

Endpoint returns expected schema for order approval (contract passes), but allows approval from invalid state (behavior fails). This is why both layers are required.

## Reusable mini-template

```md
Contract vs Behavior Plan

Endpoint/Flow:
Contract checks:
Behavior checks:
Execution stage (PR/post-merge/release):
Risk if omitted:
```
