# Tasks

## 1. Parse gate

- [ ] 1.1 Emit one file of printed examples that covers every constructor. Verify that a coverage check fails when one is removed.
- [ ] 1.2 Run `pg_parse_valid_test` over it. Verify that it fails on the current `RENAME TO` output.
- [ ] 1.3 Change `renameTable` to take a plain name and update the pin. Verify that the parse test passes.
- [ ] 1.4 Add the target to CI. Verify in the pull request's run.

## 2. Round trip

- [ ] 2.1 Write the reader from pgquery's `TopStmt` to `Stmt` in pgmigrate, returning an error for forms it does not cover.
- [ ] 2.2 Add the round-trip test. Verify that it fails when the printer drops `NOT VALID`.
