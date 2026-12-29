# Finish the DDL statements migrations use

## Why

`Stmt` can create 13 kinds of thing, alter tables and drop objects. Common migrations still
need statements it cannot express: adding an enum value, views, sequences, extensions, grants,
comments, building an index concurrently, an index on an expression, and types with modifiers
such as `VARCHAR(64)`. The hazard rules planned in pgmigrate depend on the last three.

## What Changes

- Add `ALTER TYPE … ADD VALUE`, views and materialized views, sequences, extensions, `GRANT`/`REVOKE`, `COMMENT ON` and `TRUNCATE`.
- Add `CONCURRENTLY` to index creation, expression elements to index columns, and type modifiers to `PgType`.
- Extend the exhaustiveness lock from `BodyStmt` to `Stmt`.
- Leave out multi-object `DROP`, multi-action `ALTER TABLE`, roles, tablespaces, inheritance, foreign data wrappers and publications.

## Capabilities

### New Capabilities
None.

### Modified Capabilities
- `statement-surface`: Adds the missing DDL
- `exhaustiveness-lock`: Covers `Stmt`

## Impact

- `Ty.lean`, `Stmt.lean`, `Pretty.lean`, `ProceduralSurface.lean`.
- **BREAKING** for consumers that match on `Stmt` or `PgType` without a catchall. pgmigrate's `stmtKeyword` breaks on purpose.
- Do `gate-printer-against-postgres-parser` first, so that each new form is parsed when it lands.
