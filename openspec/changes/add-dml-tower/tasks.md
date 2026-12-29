# Tasks

## 1. Types

- [ ] 1.1 Move the data statements into the `Pg.Ast` mutual block with the new forms. Verify that every existing pin passes with no edit.
- [ ] 1.2 Add printer cases, pins and parsed examples for each new form.

## 2. Bodies

- [ ] 2.1 Add one `BodyStmt` case that carries a data statement, and keep the old constructors as deprecated wrappers. Verify with the existing body pins.

## 3. Release

- [ ] 3.1 List the breaking matches in `CHANGELOG.md` and release with the `leangres-release` skill.
