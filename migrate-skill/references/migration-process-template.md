# Migration Process Template

This file records the **append-only process log for a cross-language migration**.

It answers the following questions: **What has already been done, what evidence exists, what blockers were encountered, and what should happen next?**

## Maintenance rules

- Append only. Do not rewrite history.
- Add at least one entry for each round of work.
- Attach evidence wherever possible, such as diffs, tests, reports, screenshots, or links.
- This file records implementation history, not the single current truth; use `migration-execution-context.md` for the current checkpoint.

## Recommended filename

- `migration-process.md`

## Template

| Date | Phase / Step | Scope | Completed | Evidence | Blockers | Next step |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-05-08 | Phase A | contract extraction | created file inventory | diff-report v1 | none | start schema diff |

## Suggested entry format

### Entry N

- Time:
- Current phase:
- Goal for this round:
- Actual completion:
- Evidence:
- Newly discovered missing / blocked items:
- Impact on roadmap:
- Next step:

## Common mistakes

- Turning `process` into a todo list instead of a record of actual results
- Failing to record evidence, which makes it impossible to confirm whether work was actually done
- Using `process` as a substitute for `execution context`, which forces recovery to reread the entire history
