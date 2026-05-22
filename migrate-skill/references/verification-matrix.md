# Cross-Language Parity Rebuild: Verification Matrix

This file defines the **checks, tests, diffs, and acceptance gates** for cross-language parity rebuild work.

## 1. Validation principles

1. **Validate small before validating broad**
2. **Structure and behavior both require validation**
3. **The source language is the truth; the target must not validate only itself**
4. **Blocked / missing is a valid outcome, but it must be documented**
5. **Checkpoint recovery is as important as structural and behavioral validation**
6. **Temporary placeholders are valid only when they are explicitly discoverable**

## 2. Validation levels

### 2.1 Basic quality gates

Every target-language package / subproject should support at least:

- build / compile
- lint
- format (if the project uses formatting)
- typecheck (if the target language supports it)

### 2.2 Structural parity gates

Used to validate whether the shapes still match:

- file map
- contract extraction
- OpenAPI diff
- schema drift
- DSL diff
- component / plugin / workflow contract diff

### 2.3 Behavioral parity gates

Used to validate whether the results still match:

- unit tests
- golden cases
- fixture replay
- endpoint behavior replay
- error-path replay
- serialization / deserialization roundtrips

### 2.4 Operational and runtime gates

Used to validate whether runtime behavior still matches:

- environment / configuration parsing parity
- logging / telemetry shape parity
- timeout / retry / concurrency behavior
- streaming / async output behavior
- startup / shutdown lifecycle parity

### 2.5 Checkpoint recovery gates

Used to validate whether the work can continue after interruption:

- `migration-roadmap` exists and clearly defines phase order
- `migration-process` is appendable and can trace the latest rounds of work
- `migration-execution-context` explains the current checkpoint, latest validation, and next step
- recovery does not require re-inventorying most of the project context

### 2.6 Placeholder traceability gates

Used to validate whether temporary stubs or fake empty implementations remain safely discoverable:

- every temporary placeholder has a nearby `TODO`
- the `TODO` explains the blocker or missing prerequisite
- the expected real behavior is documented somewhere discoverable
- the replacement trigger or milestone is documented

## 3. Recommended checks

### 3.1 Interface surface

Check:

- path / method / operation id
- parameter names / types / required / nullable
- response structures
- error codes and error bodies

Recommended validation:

- OpenAPI diff
- endpoint smoke tests
- golden request / response cases

### 3.2 Database surface

Check:

- table names / column names / types
- nullable / default
- indexes / unique constraints / foreign keys
- persisted enum values

Recommended validation:

- schema drift report
- migration diff
- roundtrip CRUD tests

### 3.3 DSL / schema surface

Check:

- top-level fields
- nested object shapes
- list / map / enum semantics
- required / optional boundaries

Recommended validation:

- DSL diff
- schema extraction diff
- fixture replay

### 3.4 Output surface

Check:

- output name
- output method / route / command binding
- output fields
- structured output vs text fallback

Recommended validation:

- contract diff
- golden output fixtures
- consumer-side assertions

### 3.5 Configuration surface

Check:

- whether the same environment variable names are reused
- whether default chains match
- whether path resolution matches
- whether local / test / production semantics still match

Recommended validation:

- configuration parsing tests
- environment matrix tests
- startup smoke tests

## 4. Common validation bundles

Recommended minimum bundles:

### 4.1 Minimum health bundle

- build / lint / typecheck
- minimum unit tests for the target module
- basic diff reports can be generated

### 4.2 Contract stability bundle

- OpenAPI / DSL / schema / contract diffs
- output field validation
- missing list updates

### 4.3 Behavioral regression bundle

- normal paths
- boundary paths
- error paths
- invalid input paths
- empty input / empty result paths

### 4.4 Recovery and continuity bundle

- migration process is appendable
- migration execution context is recoverable
- migration roadmap is not polluted by live status noise
- the recovery entry point can identify current phase, blockers, and next step within five minutes

### 4.5 Placeholder safety bundle

- temporary stubs / fake empty implementations are discoverable through `TODO` markers
- placeholder locations are reflected in process, execution context, or missing-item tracking
- no placeholder is mistaken for finished behavior during review or acceptance

## 5. Acceptance criteria templates

### 5.1 Structural acceptance

Example pass conditions:

- OpenAPI diff = 0
- DSL diff = 0
- schema drift = 0
- implemented-object contract diff = 0
- missing list is complete

### 5.2 Behavioral acceptance

Example pass conditions:

- all golden cases pass
- error-path messages and structures match
- output structures match consumer expectations
- configuration behavior matches the source implementation

### 5.3 Engineering acceptance

Example pass conditions:

- each package can build / test independently
- the target directory structure is stable
- `migration-roadmap`, `migration-process`, and `migration-execution-context` are present
- every temporary stub / fake empty implementation has a `TODO` and a documented replacement trigger
- key design decisions are traceable

## 6. When the work is still incomplete

Do not claim completion if any of the following is still true:

1. key parity surfaces are undefined
2. non-zero diffs are being ignored informally
3. missing capabilities are not explicitly documented
4. only structure has been validated but behavior has not
5. only the target implementation validates itself without comparing against the source
6. the next step cannot be recovered from the written artifacts after interruption
7. any of roadmap / process / execution context is missing
8. a temporary stub / fake empty implementation exists without a clear `TODO` and explanation

## 7. Final pre-delivery checklist

Before delivery, confirm at least the following:

- [ ] the target scope is clear
- [ ] the parity surfaces are clear
- [ ] the implementation order is clear
- [ ] diff reports are complete
- [ ] missing / blocked lists are complete
- [ ] build / lint / typecheck pass
- [ ] unit / golden / fixture regression checks pass
- [ ] migration roadmap / process / execution context can recover the checkpoint
- [ ] all temporary placeholders are marked with `TODO` and documented replacement triggers
- [ ] unfinished work is not being disguised as complete
