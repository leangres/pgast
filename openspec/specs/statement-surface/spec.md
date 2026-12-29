# Statement surface

## Purpose
Say which Postgres statements can be written as typed Lean values, and keep that set closed.

## Requirements

### Requirement: Closed statement type
`Stmt` SHALL have no constructor that carries raw SQL, and no anonymous `DO` block. One such constructor would make every theorem over the type vacuous.

#### Scenario: A statement is not modeled
- **WHEN** a caller needs a statement that has no constructor
- **THEN** the caller cannot express it, and the gap is visible as a missing constructor

### Requirement: Schema creation
`Stmt` SHALL cover creation of schemas, tables, indexes, functions, triggers, domains, types and policies. Evidence: `lean/Pg/Stmt.lean`.

#### Scenario: Create a table
- **WHEN** a table with constraints is built as a value
- **THEN** it prints as one `CREATE TABLE` statement

### Requirement: Schema mutation
`Stmt` SHALL cover 17 `ALTER TABLE` actions and a `DROP` of 11 kinds of object with `RESTRICT` or `CASCADE`. Each statement carries one action or one target. Evidence: `//lean:astdropalter_test`.

#### Scenario: Add a constraint without scanning
- **WHEN** a constraint is added as `NOT VALID`
- **THEN** the value records it, and the statement prints with `NOT VALID`

### Requirement: Top-level data changes
`Stmt` SHALL cover `INSERT`, `UPDATE` and `DELETE`. Common table expressions and sub-queries in expressions are not modeled, and the types have no field for them. Evidence: `//lean:astdml_test`.

#### Scenario: Insert with conflict handling
- **WHEN** an insert carries an `ON CONFLICT` action
- **THEN** it prints as one `INSERT` statement with that clause
