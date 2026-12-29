# Design

## Context

Expressions, select sources and data statements become mutually recursive once a sub-query can
appear in an expression. Lean requires mutual inductives to share their parameters.

## Decisions

**Grow the existing `Pg.Ast` mutual block.** `ExprExt` already nests the generic `Expr ExprExt`.
The same pattern reaches the data statements and leaves sqlast's type parameters alone. Putting the
generic `Expr` in the block would add a parameter to it and break every use.

**No default values on fields whose type mentions a block member.** The kernel refuses them.
Provide smart constructors outside the block.

**Derive nothing on the block.** `DecidableEq` or `Repr` over a large nested block fails or costs
minutes. The theorems compare printed text and catalog states, not syntax trees.

## Must stay unchanged

Every existing printer pin, byte for byte, and sqlast's public types.

## Risks

- `Expr` is a nested inductive. Any evaluator over it must be indexed by fuel, and needs a fuel-monotonicity lemma before a theorem over all expressions.
