---
name: pgast-add-statement
description: Add or change a statement, ALTER TABLE action, DROP target, type or expression in pgast, with its printer, pins and parse evidence.
---

# Add a statement

1. Check the grammar in `src/backend/parser/gram.y` of Postgres 17, and write down where a name may be qualified. A pin cannot tell you that the SQL is valid.
2. Add the constructor to `lean/Pg/Stmt.lean`, or to the nested type for its family: `AlterTableAction`, `DropTarget`, `ExprExt`, `BodyStmt`. Prefer one verb with a target over one constructor for each kind of object.
3. Model every clause that you accept. If a clause is not supported, leave the field out; do not accept it and ignore it.
4. Add the printer case in `Pretty.lean`. The printer is plain string concatenation, so its output is the same on every run.
5. Add a test file or extend one, and list new files in `lean/BUILD.bazel`. Copy the expected text from the real printer and then check it against the grammar.
6. Give the printed text to Postgres's parser. There is no target for this yet; see the OpenSpec change `gate-printer-against-postgres-parser`. Until it lands, say in the pull request how you checked.
7. Remove the printer case, confirm that the build fails, and restore it.

Never add a constructor that carries raw SQL, or a `DO` block.

## What breaks downstream

pgmigrate matches on `Stmt` with no catchall, so a new constructor stops its build until someone decides what it does to the catalog. That is intended. Name each new constructor in `CHANGELOG.md`.

## Existing pins

Refactors must leave every pin as it is. If a pin changes, the output changed: explain why in the changelog.
