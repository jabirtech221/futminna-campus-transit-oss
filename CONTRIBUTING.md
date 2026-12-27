# Contributing

Thanks for helping improve FUTMinna Campus Transit. Contributions include code, documentation, design, testing, translations, and thoughtful issue reports.

## Before you start

- Search existing issues and pull requests to avoid duplicate work.
- For substantial changes, open an issue first and describe the campus problem it solves.
- Keep changes focused. Never add real student, driver, or vehicle location data to the repository or test fixtures.
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Branch names

Create branches from the default branch. Use a prefix and a short lowercase kebab-case description:

- `feature/add-route-alerts`
- `fix/stale-shuttle-position`
- `docs/deployment-guide`
- `refactor/location-service`
- `test/api-authentication`
- `chore/dependency-update`

Add an issue number when useful, for example `fix/42-expired-location-cache`.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) in the form `type(scope): summary`. Keep the summary clear and imperative, and do not end it with a period. Examples: `feat(api): add route arrival endpoint`, `fix(mobile): show offline state`, `docs: explain campus deployment`.

Common types include `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, and `chore`. Add `!` after the type or scope for a breaking change and explain it in the commit body.

## Pull request criteria

1. Link the issue it addresses, or explain why an issue is unnecessary.
2. Explain the problem, approach, and user-visible or API changes.
3. Include focused tests or explain why tests are not applicable; update relevant documentation.
4. Avoid secrets and personal or precise location data. Describe privacy, security, and accessibility implications where relevant.
5. Keep unrelated formatting or refactoring out of the change.
6. Resolve review conversations and keep the branch current with the default branch.

Maintainers review correctness, maintainability, security, accessibility, privacy, and fit with project goals. Changes may be requested before merge. Do not merge your own pull request unless a maintainer explicitly grants permission.

## Reporting issues

Use the bug report or feature request form. Include reproducible details, expected behavior, and project version or commit when possible. Never put credentials, personal information, or live location coordinates in an issue. Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
