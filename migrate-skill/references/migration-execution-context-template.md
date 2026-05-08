# Migration Execution Context Template

This file stores the **current checkpoint and recovery context**.

It answers the following questions: **Where is the work currently paused, what was validated most recently, which blockers are still open, and where should work resume next?**

## Maintenance rules

- Keep this file as the “current truth,” not as a history log.
- Refresh it before pausing work at the end of any phase.
- During recovery, read this file first and only then go back to `migration-process.md` if needed.
- The content should be specific enough for a new owner to resume work within minutes.

## Recommended filename

- `migration-execution-context.md`

## Template

### 1. Current status

- Current phase:
- Current module / working set:
- Current branch (if applicable):
- Last updated:

### 2. Recently completed

- 
- 

### 3. Latest validation results

| Validation item | Result | Evidence |
| --- | --- | --- |
| build | ... | ... |
| diff | ... | ... |
| tests | ... | ... |

### 4. Current blockers

| Blocker | Impact scope | Blocked / missing? | Notes |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

### 5. Next recovery order

1. 
2. 
3. 

### 6. Materials to open first during recovery

- `migration-roadmap.md`
- `migration-process.md`
- Relevant diff / report:
- Relevant source implementation entry points:
- Relevant target implementation entry points:

## Minimum usable standard

At minimum, this file should let the person recovering the work know quickly:

- which layer is currently in progress
- how far validation has progressed
- which items are still blocked / missing
- what the next 1–3 steps should be
