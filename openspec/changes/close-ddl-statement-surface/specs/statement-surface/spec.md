## ADDED Requirements

### Requirement: Enum values
`Stmt` SHALL express adding a value to an enum type, including its position.

#### Scenario: Add a value before another
- **WHEN** a value is added with a position
- **THEN** the printed statement keeps the position

### Requirement: Views, sequences and extensions
`Stmt` SHALL express creation of views, materialized views, sequences and extensions.

#### Scenario: Create a view
- **WHEN** a view is built from a typed query
- **THEN** it prints as one `CREATE VIEW` statement

### Requirement: Grants and comments
`Stmt` SHALL express grants and revokes to existing roles, and comments on objects.

#### Scenario: Grant on a table
- **WHEN** select is granted to a role
- **THEN** it prints as one `GRANT` statement

### Requirement: Concurrent and expression indexes
Index creation SHALL record whether it is concurrent, and an index element SHALL be a column or an expression.

#### Scenario: Index on a lowercased column
- **WHEN** an index element is `lower(external_id)`
- **THEN** it prints in parentheses where Postgres requires them

### Requirement: Type modifiers
`PgType` SHALL carry length, precision and scale where Postgres allows them.

#### Scenario: Widen a column
- **WHEN** a column type changes from `varchar(10)` to `varchar(20)`
- **THEN** both lengths are in the value
