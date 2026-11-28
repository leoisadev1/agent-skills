---
name: commit-message
description: "Write clear git commit messages: a short summary line, then why the change was made. Use before every commit."
---

# Commit message

## Format

- First line: what changed, in the imperative, under 60 characters. "Fix login redirect loop", not "fixed stuff".
- Blank line.
- Body: why the change was needed and anything a reviewer should know.

## Rules

- One logical change per commit.
- Say why, not just what. The diff already shows what.
- No "WIP", "misc" or "updates".
- Reference the issue number if there is one.
