# Contributing to SouthForge Labs

Thank you for your interest in contributing! This guide applies to all SouthForge Labs repositories that do not provide their own `CONTRIBUTING.md`.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Check whether the repository accepts external contributions (see its README). Some projects are proprietary and only accept contributions from members.
- Search existing issues and pull requests to avoid duplicates.
- For large changes, open an issue first to discuss the approach.

## Workflow

1. Fork the repository (external contributors) or create a branch (members).
2. Name branches with a prefix: `feat/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/` — e.g. `feat/inventory-ui`.
3. Keep changes small and focused on a single concern.
4. Follow [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat: add save slot selection
   fix(api): handle empty payload
   docs: update setup instructions
   ```
5. Run the project's tests, linters and type checks before opening a pull request.
6. Open a pull request using the template and link related issues (`Closes #123`).

## Pull request review

- At least one approval is required before merging.
- Address review comments with new commits; squash on merge when appropriate.
- CI must pass.

## Code standards

- Follow the existing style and conventions of each repository.
- Explain *why* in comments, not *what*.
- Never commit secrets, credentials, `.env` files or personal data.
- Do not add new dependencies without a clear justification.

## AI-assisted contributions

AI tools are welcome, but the contributor is fully responsible for the submitted code: review it, test it and make sure it respects licenses and confidentiality.

## Licensing

Each repository defines its own license. There is **no organization-wide license**. By contributing, you agree that your contribution is licensed under the license of the repository you contribute to. If a repository has no license file, it is proprietary — do not contribute without prior agreement.

## Questions

See [SUPPORT.md](SUPPORT.md).
