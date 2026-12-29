# Working on pgast

The writing side: a small, closed Postgres AST and the printer that turns it into SQL.

[README.md](README.md) explains the module. [openspec/README.md](openspec/README.md) lists what it does today and what is planned.

## Skill routing

| Task | Skill |
| --- | --- |
| Add or change a statement, action, type or expression | [pgast-add-statement](.agents/skills/pgast-add-statement/SKILL.md) |
| Edit or review any `.lean` file | [leangres-proof](.agents/skills/leangres-proof/SKILL.md) |
| Bump, tag, publish, or move a pin | [leangres-release](.agents/skills/leangres-release/SKILL.md) |
| Think through an idea, or write a change | [openspec-explore](.agents/skills/openspec-explore/SKILL.md), [openspec-propose](.agents/skills/openspec-propose/SKILL.md) |
| Implement a change | [openspec-apply-change](.agents/skills/openspec-apply-change/SKILL.md) |
| Revise, sync or archive a change | [openspec-update-change](.agents/skills/openspec-update-change/SKILL.md), [openspec-sync-specs](.agents/skills/openspec-sync-specs/SKILL.md), [openspec-archive-change](.agents/skills/openspec-archive-change/SKILL.md) |

Small fixes need no OpenSpec change. Write one when behavior, a public type or another module changes.

## Decisions

- Never add a constructor that carries raw SQL, or a `DO` block. Either makes theorems over the AST vacuous.
- A pin shows that output did not change. It does not show that Postgres accepts it, and nothing in CI checks that yet.
- The AST is incomplete on purpose. Add what a consumer needs and nothing more.
- Ten Lean files are in no build target. See the change `restore-unbuilt-modules` before relying on `Schema`, `Spec` or `Typing`.
- State what supports a claim: proven for all inputs, checked on concrete data, pinned output, compared with Postgres, assumed, or planned.
- Lean core only. No mathlib, batteries or cslib.
- Published registry versions are immutable. Ask before pushing a tag or a registry entry.
- This repository is public. Do not name private consumers or describe unfixed problems in live systems.
- Use American English. Update the skill or spec when a workflow changes, instead of adding notes here.

## Commands

```sh
bazel test //lean/...
bazel build //lean:pgast_oleans
openspec validate --all --strict --no-interactive
```

CI decides. If the Bazel registry is not reachable, `leangres-proof` has a way to compile the Lean files without Bazel.
