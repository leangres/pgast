## ADDED Requirements

### Requirement: Statements are classified
Every `Stmt` constructor SHALL be classified by a match with no catchall case.

#### Scenario: A statement is added
- **WHEN** a new `Stmt` constructor is not classified
- **THEN** the library does not build
