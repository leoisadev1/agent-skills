---
name: code-review-checklist
description: "A short checklist for reviewing a pull request: correctness, edge cases, tests, naming and security. Use before approving any change."
---

# Code review checklist

Read the description first, then the diff.

## Check

- Does it do what the description says?
- Edge cases: empty input, nulls, errors, timeouts.
- Tests cover the new behavior and fail without the fix.
- Names say what things are. No dead code left behind.
- No secrets, no unsafe input handling, no new permissions without a reason.
- Small enough to review. If not, ask to split it.

## Comments

- Point to the line and say why it matters.
- Suggest a fix, don't just flag it.
- Mark nitpicks as nitpicks.
