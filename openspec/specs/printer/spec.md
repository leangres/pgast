# Printer

## Purpose
Turn a typed statement into SQL text, the same way every time.

## Requirements

### Requirement: Every statement prints
The statement printer SHALL match on every `Stmt` constructor with no catchall case. Evidence: `printStmt` in `lean/Pg/Pretty.lean`.

#### Scenario: A constructor is added
- **WHEN** a new `Stmt` constructor has no printer case
- **THEN** the build fails

### Requirement: Pinned output
Each constructor family SHALL have tests that compare its exact printed text. Evidence: the 18 test targets in `lean/BUILD.bazel`.

#### Scenario: The printer changes a byte
- **WHEN** a change alters printed text
- **THEN** the matching pin fails

### Requirement: Pins are not proof of validity
A pin SHALL be read as evidence that the output did not change. No target in this repository gives printed SQL to Postgres's parser. The change `gate-printer-against-postgres-parser` adds one.

#### Scenario: A pin holds invalid SQL
- **WHEN** the pinned text for a qualified `RENAME TO` target is checked
- **THEN** the pin passes although Postgres's grammar does not accept a schema in that position
