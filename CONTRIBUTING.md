# Contributing to Parc Fermé Lab

Thank you for helping out! This guide applies to all of our repositories. If a repository has its own instructions in its README, follow those first.

By taking part, you agree to follow our [Code of Conduct](https://github.com/Parc-Ferme-Lab/.github/blob/main/CODE_OF_CONDUCT.md).

## Ways to contribute

- Report a bug
- Suggest a feature
- Improve the documentation
- Fix an issue or build something new

**Found a security problem?** Do not open an issue. Follow our [Security Policy](https://github.com/Parc-Ferme-Lab/.github/blob/main/SECURITY.md).

## Before you start

- Search the existing issues to see if someone has already raised it.
- For anything bigger than a small fix, open an issue first so we can agree on the approach.
- Comment on an issue before you work on it, so two people don't do the same work.

## Reporting a bug

Please include:

- What you expected and what happened instead
- Steps to reproduce it
- Your browser, operating system or version, if relevant
- Screenshots or error messages, with any private information removed

## Making a change

1. Clone the repository. If you don't have write access, fork it first.
2. Create a branch from `main`:

   ```
   git checkout -b feature/short-description
   ```

3. Make your change and keep it focused on one thing.
4. Add or update tests when you change how something works.
5. Run the tests listed in the repository's README.
6. Push your branch and open a pull request.

### Branch names

| Prefix | Use it for |
| --- | --- |
| `feature/` | A new feature |
| `fix/` | A bug fix |
| `docs/` | Documentation only |
| `chore/` | Maintenance, dependencies or cleanup |

### Commit messages

Start with a type (`feat`, `fix`, `docs` or `chore`), then say what the commit does:

```
feat: add lap time comparison
fix: correct sector times for wet races
docs: explain how to run the tests
```

## Pull requests

- Fill in the pull request template.
- Link the issue it solves, for example `Closes #12`.
- Add screenshots for anything that changes how a page looks.
- Make sure all checks pass.
- Get at least one approval before merging.

## Changes that affect several repositories

Our repositories depend on each other through the API and versioned releases.

- Open one pull request in each affected repository and link them together.
- Release the API change first, and keep the old behavior working until the sites are updated.
- To use a new model, dataset or 3D file, publish a new release and then update the version in the repository that uses it.
- Never replace the files in an existing release.

## Data, models and 3D files

- Only add material we have the right to use, and say where it came from.
- Do not add team, series or sponsor logos without permission.
- Ask before you add large files.

## Keep secrets out

Never commit passwords, API keys, tokens or `.env` files. If you commit one by accident, tell a maintainer right away so it can be replaced. Deleting the file is not enough, because it stays in the Git history.

## Questions

Open an issue in the repository your question is about.
