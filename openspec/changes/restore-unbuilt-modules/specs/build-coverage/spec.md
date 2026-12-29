## ADDED Requirements

### Requirement: No unbuilt sources
Every `.lean` file in the repository SHALL be in at least one target that CI builds.

#### Scenario: An orphan file
- **WHEN** a Lean file is added and listed in no target
- **THEN** CI fails and names the file

### Requirement: Axioms are listed
The repository SHALL list every axiom in its Lean sources and what it assumes.

#### Scenario: A new axiom
- **WHEN** a pull request adds an axiom that is not listed
- **THEN** CI fails
