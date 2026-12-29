## MODIFIED Requirements

### Requirement: Pins are not proof of validity
A pin SHALL be read as evidence that the output did not change. Validity comes from the parse gate, and meaning comes from the round trip.

#### Scenario: A pin holds invalid SQL
- **WHEN** a pinned text is not valid Postgres SQL
- **THEN** the parse gate fails
