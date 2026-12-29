# Check printed SQL with Postgres's own parser

## Why

The README said printed output is gated against Postgres's parser. In this repository it is
not: there is no parse target and no dependency on libpg_query. The pins compare the printer
with itself.

One pin already holds invalid SQL. `AstDropAlterTest.lean` expects
`ALTER TABLE graph.resource RENAME TO graph.entity`, and Postgres's grammar takes an
unqualified name after `RENAME TO`.

## What Changes

- Parse a rendered example of every constructor with libpg_query, in CI.
- Fix `renameTable` so that it cannot carry a schema.
- Add a round trip for `Stmt`: print, parse, read back, compare.
- Fail the build when a constructor has no parsed example.

## Capabilities

### New Capabilities
- `postgres-parse-gate`: Printed SQL is accepted by Postgres's parser and means the same thing

### Modified Capabilities
- `printer`: Pins are backed by the parse gate

## Impact

- Adds `rules_postgres` (`pg_parse_valid_test`) as a development-only dependency.
- **BREAKING**: `renameTable` takes a plain name.
- The reading half needs pgquery. The round-trip test sits in pgmigrate, which already depends on both, so that pgast gains no new edge.
