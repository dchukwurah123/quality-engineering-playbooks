# Test Demo and Signoff Template

Use this template in sprint demo and release checkpoints to keep signoff evidence lightweight and reusable.

## Demo structure

1. Story objective and risk summary
2. What was tested (unit/API/UI/manual)
3. What was intentionally not tested and why
4. Failure handling and known limitations
5. Signoff recommendation

## Example demo narrative

Story: "Order cancellation window."
- tested API transition rules and UI cancellation flow
- validated audit event visibility in history endpoint
- deferred one low-impact localization check
- no critical defects open; recommend signoff

## Signoff template

```md
Test Demo and Signoff

Story/Feature:
Demo date:

Scope tested:
- 

Evidence:
- CI runs:
- Report links:
- Manual notes:

Known limitations:
- 

Open issues and risk:
- 

Recommendation:
- Sign off / Sign off with conditions / Do not sign off

Approvals:
- QE:
- Dev lead:
- PM:
```

## Practical guidance

- keep notes factual and concise
- include enough evidence to support a future audit/review
- ensure deferred items are tracked with owner and due sprint
