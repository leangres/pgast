## ADDED Requirements

### Requirement: Common table expressions
Data statements SHALL carry common table expressions whose bodies may themselves modify data.

#### Scenario: Move rows
- **WHEN** an insert reads from a delete that returns rows
- **THEN** it prints as one statement

### Requirement: Sub-queries
Expressions SHALL allow `EXISTS`, `IN` and scalar sub-queries, and `FROM` SHALL allow sub-queries.

#### Scenario: Backfill from another table
- **WHEN** an update sets a column from a scalar sub-query
- **THEN** the value is typed and holds no raw SQL

### Requirement: Select and merge statements
`Stmt` SHALL cover `SELECT` and `MERGE` at the top level.

#### Scenario: Merge
- **WHEN** a merge has matched and unmatched branches
- **THEN** it prints as one `MERGE` statement
