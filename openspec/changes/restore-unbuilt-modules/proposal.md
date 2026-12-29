# Build or remove the modules no target covers

## Why

Ten Lean files are in no build target: `Schema`, `Spec`, `Typing`, `Smoke`, `TyExtTest`,
`RegexAstMatch` and `RegexAstMatchSemantics` under `Pg/`, and `JsonReader`, `JsonReaderTest` and
`RoundTrip` under `Pg/Plpgsql/`. `lean/pg_ast_smoke.bzl` loads a repository that is not a
dependency. On 2026-12-29 all ten files compiled with the pinned toolchain, but nothing keeps it that
way. `Spec.lean` also declares 13 axioms, and a reader could take its results as proven.

## What Changes

- Give each file a target, or delete it.
- List the axioms that remain, with what each one assumes.
- Fail CI when a Lean file is in no target.

## Capabilities

### New Capabilities
- `build-coverage`: Every Lean file is built, and every axiom is listed

### Modified Capabilities
None.

## Impact

- `lean/BUILD.bazel`, the ten files, `pg_ast_smoke.bzl` and CI.
- Schema predicates and `Spec` may belong in pgmigrate. Decide that per file.
