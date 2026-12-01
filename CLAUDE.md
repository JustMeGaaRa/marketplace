# Guidelines

## Commits

Always use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `<type>[optional scope]: <description>`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Mark a breaking change with `!` after the type or scope, and explain it in a `BREAKING CHANGE:` footer.
- Example: `feat(marketplace): add librarian plugin`

## Branches

Always use [Conventional Branch](https://conventional-branch.github.io/) names: `<type>/<description>`.

- Types: `feature/` (or `feat/`), `bugfix/` (or `fix/`), `hotfix/`, `release/`, `chore/`.
- Write the description in lowercase letters, numbers and hyphens. Dots are allowed only in release versions.
- Example: `feat/add-librarian-plugin`
