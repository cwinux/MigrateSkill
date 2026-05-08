# Migration Roadmap Template

This file records the **fixed roadmap for a cross-language migration**.

It answers the following questions: **What is being migrated, in what order, which dependencies must be completed first, and what counts as done?**

## Maintenance rules

- Record the phase route, not day-to-day status noise.
- If the roadmap changes, document why.
- Use it together with `migration-process.md` and `migration-execution-context.md`; they do not replace one another.

## Recommended filename

- `migration-roadmap.md`

## Template

### 1. Migration target

- Source implementation scope:
- Target language / runtime:
- Migration parity goal:
- Replacement strategy:
- Definition of done:

### 2. Parity surface list

| Surface | Must be 1:1? | Source truth entry | Target landing point | Validation method |
| --- | --- | --- | --- | --- |
| API | yes/no | ... | ... | ... |
| Schema | yes/no | ... | ... | ... |
| Runtime | yes/no | ... | ... | ... |

### 3. Phase roadmap

| Phase | Goal | Inputs | Outputs | Dependencies | Completion criteria |
| --- | --- | --- | --- | --- | --- |
| A | Source truth inventory | ... | ... | ... | ... |
| B | Protocol layer rebuild | ... | ... | ... | ... |
| C | Runtime rebuild | ... | ... | ... | ... |
| D | Business module rebuild | ... | ... | ... | ... |
| E | Integration and acceptance | ... | ... | ... | ... |

### 4. Risks and blockers

| Risk / blocker | Impact scope | Current status | Mitigation strategy |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

### 5. Explicitly out of scope

- 
- 

### 6. Milestones

| Milestone | Completion condition | Current status |
| --- | --- | --- |
| ... | ... | ... |
