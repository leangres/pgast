# Tasks

## 1. Triage

- [ ] 1.1 Decide for each file: build it here, move it to pgmigrate, or delete it. Record the decision in this change.

## 2. Apply

- [ ] 2.1 Add targets for the files that stay. Verify with `bazel test //lean/...`.
- [ ] 2.2 Delete `pg_ast_smoke.bzl` and the files that go.
- [ ] 2.3 Add the orphan and axiom checks to CI. Verify that each fails when broken on purpose.
