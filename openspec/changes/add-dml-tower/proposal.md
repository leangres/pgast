# Sub-queries, common table expressions and MERGE

## Why

`INSERT`, `UPDATE` and `DELETE` exist at the top level, but without common table expressions,
sub-queries in expressions, or sub-queries in `FROM`. `SELECT` is not a statement and `MERGE` does
not exist. Real backfills use all of these. PL/pgSQL bodies also keep their own copies of the data
statements, in qualified and unqualified pairs.

## What Changes

- Add common table expressions, including ones that modify data.
- Add `EXISTS`, `IN` and scalar sub-queries, and sub-queries in `FROM`.
- Add `SELECT` and `MERGE` as statements.
- Let PL/pgSQL bodies reuse the top-level data statements.

## Capabilities

### New Capabilities
None.

### Modified Capabilities
- `statement-surface`: Data statements accept sub-queries and common table expressions

## Impact

- `Ast.lean`, `Stmt.lean`, `Pretty.lean`, `AstSmart.lean`. sqlast is not changed.
- **BREAKING** for exhaustive matches over `ExprExt`.
- Every existing pin must pass with no edit.
