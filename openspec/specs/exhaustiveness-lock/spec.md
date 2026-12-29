# Exhaustiveness lock

## Purpose
Make a new PL/pgSQL constructor impossible to add by accident.

## Requirements

### Requirement: Function bodies are classified
Every `BodyStmt` constructor SHALL be classified by a match with no catchall case. The lock covers `BodyStmt` only. Evidence: `lean/Pg/ProceduralSurface.lean`.

#### Scenario: A body statement is added
- **WHEN** a new `BodyStmt` constructor is not classified
- **THEN** the library does not build
