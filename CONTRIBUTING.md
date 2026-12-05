# Contributing

Thank you for helping. This is the default contribution guide for every public `arkwarden-io` repository that doesn't have its own `CONTRIBUTING.md`: a repository's own guide takes precedence, and covers its setup, checks and licensing in detail (for example [arkwarden-import](https://github.com/arkwarden-io/arkwarden-import/blob/main/CONTRIBUTING.md)).

## Reporting a problem

- Search the repository's issues first, then open one with the issue form that fits: a bug report or a feature request.
- Report security vulnerabilities privately, never in an issue: see [SECURITY.md](SECURITY.md).
- Remove what you don't want public before pasting output: account, subscription and project IDs, resource names and secrets.

## Workflow

- Branch from `main` and open the pull request against it.
- Name the branch after the change's type: `fix/sqs-pagination`, `feat/azure-scope`, `docs/readme`.
- Keep pull requests focused: one logical change each. A bug fix includes a test that fails without the fix.
- Pull requests are squash-merged, so the title becomes the commit on `main`: write it as a [Conventional Commit](#commit-messages).
- Say in the description what changes and why, and how you tested it.
- A pull request merges once every check is green.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
fix(aws): paginate ListQueues
feat(selection): add tag filters
ci: pin actions to commit SHAs
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `ci`, `build`, `chore`, `revert`. A breaking change takes `!` and a `BREAKING CHANGE:` footer saying what users must change.

## Licence

By contributing, you agree that your contributions are licensed under the repository's licence (see its `LICENSE`). Some repositories also ask you to sign a Contributor License Agreement on your first pull request: if one does, it says so in its own `CONTRIBUTING.md`.
