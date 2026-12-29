# pgast OpenSpec

`specs/` says what this module does today, and each requirement names the target or
file that shows it. `changes/` holds proposed work. A change is a plan, not a
capability: nothing in it is true until its tasks are done and it is archived.

## Specs

| Spec | Covers |
| --- | --- |
| [statement-surface](specs/statement-surface/spec.md) | Which statements exist as values |
| [printer](specs/printer/spec.md) | Printing and pins |
| [exhaustiveness-lock](specs/exhaustiveness-lock/spec.md) | The lock on PL/pgSQL constructors |

## Open changes

| Change | What it closes |
| --- | --- |
| [gate-printer-against-postgres-parser](changes/gate-printer-against-postgres-parser/proposal.md) | Printed SQL is never given to Postgres's parser |
| [close-ddl-statement-surface](changes/close-ddl-statement-surface/proposal.md) | DDL that migrations use and `Stmt` lacks |
| [add-dml-tower](changes/add-dml-tower/proposal.md) | Sub-queries, common table expressions, `MERGE` |
| [restore-unbuilt-modules](changes/restore-unbuilt-modules/proposal.md) | Ten Lean files are in no target |

Start with the parse gate. The two changes that add statements rely on it.

## Commands

```sh
npm install -g @fission-ai/openspec@2.4.2
openspec list
openspec status --change NAME
openspec validate --all --strict --no-interactive
```

CI runs the last command on every pull request. The `openspec-*` skills in
`.agents/skills` are OpenSpec 2.4.2's own output. Refresh them with `openspec update`
instead of editing them.
