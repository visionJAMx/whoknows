# Contributing to WhoKnows

Thanks for helping out! This guide explains how we work together on the code. If something here is unclear, ask in the group.

To get the project running on your machine first, follow [Getting started](README.md#getting-started) in the README.

## Overview

1. Pick or create a GitHub issue.
2. Create a branch from `dev`.
3. Make your changes and commit them.
4. Check that your code passes the linter.
5. Open a pull request into `dev`.
6. Get a review from a teammate, then merge.

## Branches

We use feature branches. Every change starts on its own branch and ends up in `dev` through a pull request.

| Branch | Purpose |
|---|---|
| `dev` | The main development branch. All feature branches start here and merge back here |
| `prod` | What runs in production. Every push is deployed automatically |
| `DB-prod` | Database schema changes. Every push runs the migrations on the production database |
| your feature branch | Your work in progress |

Never commit directly to `dev`, `prod` or `DB-prod`.

```mermaid
gitGraph
  commit id: "start"
  branch dev
  checkout dev
  commit id: "dev"
  branch feature-a
  checkout feature-a
  commit id: "work on A"
  checkout dev
  branch feature-b
  checkout feature-b
  commit id: "work on B"
  checkout dev
  merge feature-a id: "PR (closes #10)"
  checkout feature-b
  commit id: "more work on B"
  checkout dev
  merge feature-b id: "PR (closes #11)"
  checkout main
  merge dev id: "release to prod"
```

### Creating a branch

Start from the newest version of `dev`, and name your branch after the issue it solves:

```bash
git checkout dev
git pull
git checkout -b 42-short-description
```

## Commit messages

Start every commit message with a prefix that says what kind of change it is:

| Prefix | Use it for |
|---|---|
| `feat:` | A new feature |
| `fix:` | A bug fix |
| `refactor:` | Changing code without changing what it does |
| `docs:` | Documentation only |

Describe *what* changed and *why*. You don't need to list the files, since the diff already shows them.

```text
feat: show an error message when login fails
```

## Linting

Every pull request is checked by `golangci-lint`. A pull request that fails the check can't be merged, so run the linter yourself before you push.

### Set up prek (recommended)

We use [prek](https://github.com/j178/prek) to run the linter automatically every time you commit. It uses the same linter version as the CI check (set in [prek.toml](prek.toml)), so if it passes on your machine, it passes in CI.

1. [Install prek](https://github.com/j178/prek#installation).
2. In the project folder, run:

   ```bash
   prek install
   ```

That's it. The linter now runs on every `git commit`.

You can also run it by hand:

```bash
prek run              # check the files you have staged
prek run --all-files  # check the whole project
```

> **Windows:** these commands may not work in PowerShell. Use Git Bash instead.

## Changing the database

The database schema is managed with Alembic in [migrations/alembic](migrations/alembic). Don't change tables by hand.

1. Update the models in [migrations/alembic/models.py](migrations/alembic/models.py).
2. Generate a migration from inside `migrations/alembic`:

   ```bash
   alembic revision --autogenerate -m "describe your change"
   ```

3. Read the generated file in `versions/` carefully. Autogenerate can miss things, for example changes to default values (`server_default`).
4. Test it locally with `alembic upgrade head`.
5. Commit both `models.py` and the new file in `versions/`, and open a pull request into `DB-prod`.

Never delete or edit a migration that has already been run in production. Add a new one instead.

See [docs/migration-state.md](docs/migration-state.md) for more details.

## Pull requests

When your branch is ready:

1. Make sure it is up to date with `dev`:

   ```bash
   git pull origin dev
   ```

2. Test your change locally. Check that the app starts and that your feature works.
3. Run the linter (see [Linting](#linting)).
4. Push your branch and open a pull request into `dev`.
5. Fill out the pull request template:
   - Link the issue it closes (`Closes #42`).
   - Explain *why* the change is needed and *what* you changed.
   - Tick any boxes under "Obs" that apply, so the reviewer knows what to look out for.
6. Ask at least one teammate to review it. Don't merge your own pull request without a review.

CodeRabbit also reviews pull requests automatically. Treat its comments as suggestions, not rules.

## Code style

The Go code is split into layers. Each layer only talks to the one below it:

| Layer | Folder | Responsibility |
|---|---|---|
| Web | `src/web` | Reading requests, choosing status codes, sending responses |
| Service | `src/service` | Business logic, like validation and password checks |
| Repository | `src/repositories` | SQL queries |
| External | `src/external` | Calls to outside APIs |
| Models | `src/models` | Plain data structs shared by all layers |

A few rules of thumb:

- Keep business logic out of `web`, and keep HTTP details (Gin, status codes) out of `service`.
- `web` must never import `repositories` directly. Go through a service.
- Pass dependencies in through constructors, like `NewUserService(repo)`.
- Prefer simple, readable code over clever code.

See [docs/architecture.md](docs/architecture.md) for a diagram.
