## ADDED Requirements

### Requirement: Printed SQL parses
CI SHALL give a printed example of every `Stmt` constructor, `ALTER TABLE` action and `DROP` target to Postgres's parser.

#### Scenario: Invalid output
- **WHEN** the printer emits text that Postgres's grammar refuses
- **THEN** the parse test fails and names the statement

### Requirement: Every constructor has an example
The set of parsed examples SHALL be checked against the constructors.

#### Scenario: A constructor without an example
- **WHEN** a constructor is added with a pin but no parsed example
- **THEN** the build fails

### Requirement: Meaning survives a round trip
A printed statement that is parsed and read back SHALL equal the original for every form the reader covers.

#### Scenario: A dropped keyword
- **WHEN** the printer loses `NOT VALID`
- **THEN** the SQL still parses and the round trip fails
