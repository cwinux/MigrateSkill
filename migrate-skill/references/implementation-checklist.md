# Cross-Language Parity Rebuild: Implementation Checklist

This file provides the **practical execution checklist** and **trace-artifact guidance** for cross-language parity rebuild work.

## 1. Startup checks

Confirm the following before implementation starts:

1. What is the source implementation scope?
2. What are the target language and target runtime?
3. Is this a full rebuild, a long-term dual-stack migration, or a full replacement?
4. Which public surfaces must have zero drift?
5. Which surfaces may remain temporarily blocked / missing as long as they are documented?
6. Where will `roadmap`, `process`, and `execution context` live, and who maintains them?
7. How will temporary placeholders (`TODO`-backed stubs / fake empty implementations) be tracked and revisited?

If any of these are unclear, report the missing information first.

## 1.1 Checkpoint recovery preparation

If the migration will span multiple rounds, multiple days, or multiple contributors, create these three files before starting large-scale implementation:

1. `migration-roadmap.md`
2. `migration-process.md`
3. `migration-execution-context.md`

Responsibilities:

- `roadmap`: fixed route and phase order, without day-to-day status chatter
- `process`: append-only log of each implementation round, evidence, blockers, and next steps
- `execution context`: current checkpoint, working set, latest validation conclusions, and recovery order

Reference templates:

- `./migration-roadmap-template.md`
- `./migration-process-template.md`
- `./migration-execution-context-template.md`

## 2. Source truth inventory checklist

At a minimum, inventory the following:

### 2.1 Structure

- repository root structure
- subsystem and package boundaries
- entry files
- build and run scripts

### 2.2 Public contracts

- OpenAPI / RPC / CLI commands
- DTOs / schemas / enums
- DSL / workflow JSON shapes
- output fields / error structures / event structures

### 2.3 Configuration and environment

- `.env` / process environment / config files
- default precedence
- path resolution rules
- differences between local / test / production environments

### 2.4 Data and persistence

- database table structure
- indexes / unique constraints / foreign keys
- persisted enum values
- cache keys / TTL / invalidation conditions

### 2.5 Runtime semantics

- lifecycle
- input parsing
- execution flow
- failure behavior
- retry / timeout / concurrency / streaming output

### 2.6 Tests and samples

- unit test baseline
- golden cases
- fixtures / sample input and output
- known behavioral boundaries

## 3. Recommended target-language layers

Recommended split:

1. extraction / diff / reporting tools layer
2. protocol truth layer
3. runtime support layer
4. business module layer
5. integration and external exposure layer

### 3.1 Common contents of the protocol truth layer

- contracts
- schemas
- graph / DSL
- I/O / serialization
- shared constants

### 3.2 Common contents of the runtime support layer

- input system
- loader
- executor / runtime
- events
- exceptions
- output handling

### 3.3 Common contents of the business module layer

- services
- controllers / routers
- components / plugins
- providers / adapters
- stores / repositories

## 4. General implementation order

### Phase A: Build extraction and comparison tools first

At a minimum, produce:

- migration roadmap
- migration process
- migration execution context
- file inventory
- file map
- contract extraction
- diff reports
- missing list

### Phase B: Implement the protocol truth layer

Make the target language express the public shapes first instead of jumping into business logic.

### Phase C: Implement the runtime support layer

Give the protocol layer an actual execution host.

### Phase D: Implement the business module layer

Expand module by module, one stable boundary at a time.

### Phase E: Implement the external exposure layer

Including:

- backend / API
- CLI
- SDK
- integration endpoints
- deployment runtime

## 5. Trace artifacts required at every step

Maintain at least the following artifacts:

1. **roadmap**: fixed route, no live status noise
2. **process**: append-only process record preserving implementation history and evidence
3. **execution context**: current checkpoint, next step, recovery order
4. **missing list**: unimplemented target-language capabilities
5. **decision log**: confirmed replacement, retention, and blocking decisions
6. **diff reports**: structure, contract, schema, and behavior differences

Important: `process` and `execution context` are not interchangeable.

- `process` records history and answers “what happened?”
- `execution context` records current state and answers “what should happen next?”

### 5.1 Rule for temporary placeholders

If a feature cannot be implemented yet and a temporary stub, fake empty implementation, placeholder return value, or disabled path is required, the placeholder must be:

1. marked with a `TODO` at the implementation site
2. explained in plain language
3. linked to the current blocker or missing prerequisite
4. connected to a future replacement trigger, such as a dependency, milestone, or infrastructure capability becoming available

A temporary placeholder is acceptable only as a traceable, explicitly temporary decision. It must never look like a finished implementation.

## 6. General table templates

### 6.1 Parity surface matrix

| Surface | Source truth entry | Target landing point | Validation method | Current status |
| --- | --- | --- | --- | --- |
| OpenAPI | ... | ... | openapi diff | ... |
| DSL | ... | ... | schema / DSL diff | ... |
| DB schema | ... | ... | schema drift | ... |
| Runtime behavior | ... | ... | golden cases | ... |

### 6.2 Missing item template

| ID | Source capability | Target status | Reason | Impact | Decision | TODO / replacement trigger |
| --- | --- | --- | --- | --- | --- | --- |
| ... | ... | blocked / missing | ... | ... | ... | ... |

### 6.3 Progress entry template

| Date | Phase / Step | Completed | Current blocker | Next step |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |

### 6.4 Minimum execution context template

| Field | Content |
| --- | --- |
| Current phase | ... |
| Current working set | ... |
| Recently completed | ... |
| Latest validation | ... |
| Current blocker | ... |
| Next step | ... |
| Recovery order | ... |

### 6.5 Temporary placeholder template

| Field | Content |
| --- | --- |
| Code location | ... |
| TODO marker text | ... |
| Placeholder type | stub / fake empty implementation / placeholder return / disabled path |
| Current blocker | ... |
| Expected real behavior | ... |
| Replacement trigger | ... |

## 7. Common mistakes

### Mistake 1: Write the target implementation first and build tooling later

Consequences:

- diffs can only be checked manually
- accumulated drift becomes harder to reverse

### Mistake 2: Treat “similar behavior” as “matching protocol”

Consequences:

- external systems or frontend consumers break unexpectedly
- golden cases expose the drift later, when it is more expensive to fix

### Mistake 3: Quietly rewrite defaults and optional semantics to fit the target language

Consequences:

- the most subtle and hardest-to-debug regressions often come from here

### Mistake 4: Use empty implementations or success placeholders when capabilities are missing

Consequences:

- the migration appears to “work” on the surface while already diverging from the rebuild goal
- if no `TODO` is left behind, the team may never rediscover the missing real implementation

### Mistake 5: Missing checkpoint recovery materials

Consequences:

- multi-round work loses context after interruptions
- restarting the work repeats inventory and judgment effort
- the team cannot reliably tell the current checkpoint, the latest validation status, or the next priority
