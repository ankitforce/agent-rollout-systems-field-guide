# Agent Tasks

## Review Rollout Readiness

Input: a completed rollout decision record.

Output:

- Verdict: ready, needs evidence, or blocked.
- Top 3 risks.
- Missing entitlement decisions.
- Missing review evidence.
- Metrics that are proxies rather than direct value.
- Smallest next action.

## Validate Decision Record

Input: JSON matching `schemas/agent-rollout-decision-record.schema.json`.

Output:

- Schema validity.
- Missing or weak fields.
- Any metric without an owner.
- Any capability without a review expectation.

## Identify Measurement Bias

Input: current dashboard metric list.

Output:

- What each metric can see.
- What each metric misses.
- Suggested companion metric.
