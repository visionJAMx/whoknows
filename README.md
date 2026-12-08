# visionJAMx – WhoKnows

WhoKnows is a small search engine web app, rebuilt from a legacy codebase as a DevOps semester project by the visionJAMx group.

You can search a collection of wiki pages, register an account, log in, and see a weather forecast for Copenhagen.

## Tech stack

| Part | Technology |
|---|---|
| Web server | [Go](https://go.dev/) with [Gin](https://gin-gonic.com/) |
| Database | PostgreSQL 17 |
| Database migrations | [Alembic](https://alembic.sqlalchemy.org/) (Python) |
| Containers | Docker and Docker Compose |
| CI/CD | GitHub Actions, deployed with [Coolify](https://coolify.io/) |
| Linting | [golangci-lint](https://golangci-lint.run/) run through [prek](https://github.com/j178/prek) |

## Project structure

```text
.
├── src/                The Go web server
│   ├── web/                HTTP routes and handlers
│   ├── service/            Business logic
│   ├── repositories/       SQL queries
│   ├── external/           Clients for third-party APIs (weather)
│   ├── models/             Shared data structures
│   ├── templates/          HTML templates
│   └── static/             CSS and images
├── migrations/         Alembic migrations that define the database schema
├── docs/               Extra documentation
├── compose.dev.yaml    Docker Compose setup for local development
└── compose.yaml        Docker Compose setup for production
```

The code follows a layered architecture: web → service → repositories → database. See [docs/architecture.md](docs/architecture.md) for a diagram.

## Getting started

### What you need

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose
- [Python 3](https://www.python.org/downloads/), for running the database migrations
- [Go](https://go.dev/dl/) (optional, only if you want to run the app outside Docker. The version is set in [src/go.mod](src/go.mod))

### 1. Set up your environment variables

Copy the example file to `.env` in the project root and fill it in:

```bash
cp .env.example .env
```

| Variable | What it is |
|---|---|
| `SESSION_SECRET` | Secret used to sign login cookies. Must be at least 32 characters. Generate one with `openssl rand -hex 32` |
| `GIN_MODE` | `debug` for local development, `release` in production |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Credentials for the local Postgres database. Pick anything you like |
| `DATABASE_URL` | Only used when you run the app with `go run`. Must use the same user, password and database name as above |
| `POSTGRES_VOLUME_NAME` | Optional. Name of the Docker volume that stores the database. Defaults to `who_knows_data` |

The `.env` file is ignored by git. Never commit it.

### 2. Start the database

The database is stored in an *external* Docker volume, which you create once yourself. Because Docker doesn't manage it, your data survives even if you run `docker compose down -v`.

```bash
docker volume create who_knows_data
docker compose -f compose.dev.yaml up -d postgres
```

Postgres now runs on `localhost:5432`.

### 3. Create the database tables

```bash
pip install -r migrations/alembic/requirements.txt
cd migrations/alembic
alembic upgrade head
cd ../..
```

You only need to do this the first time, and again whenever someone adds a new migration.

### 4. Run the app

```bash
docker compose -f compose.dev.yaml up --watch
```

Open <http://localhost:8080> in your browser.

While it runs, Docker watches your files:

- Changes to `src/templates` and `src/static` show up right away. Just reload the page.
- Changes to Go code make Docker rebuild and restart the app automatically.

Press `Ctrl+C` to stop.

#### Without Docker

You can also run the app directly with Go while Postgres runs in Docker (step 2):

```bash
cd src
go run .
```

Run it from inside `src/`, because it looks for templates and static files relative to the folder it was started in.

## Routes

| Method | Route | What it does |
|---|---|---|
| GET | `/` | Search page |
| GET | `/login` | Login page |
| GET | `/register` | Registration page |
| GET | `/weather` | Weather forecast page |
| GET | `/api/search?q=...` | Search pages, returns JSON |
| POST | `/api/login` | Log in (form-encoded) |
| POST | `/api/register` | Create an account (form-encoded) |
| GET | `/api/logout` | Log out |
| GET | `/api/weather` | Weather forecast, returns JSON |
| GET | `/health` | Health check |

## Deployment

Deployment is fully automatic. You never deploy by hand.

| Push to branch | What happens |
|---|---|
| `prod` | [deploy.yml](.github/workflows/deploy.yml) builds the app image, pushes it to GitHub Container Registry, and tells Coolify to redeploy |
| `DB-prod` | [migrate.yml](.github/workflows/migrate.yml) builds the migrations image and tells Coolify to run `alembic upgrade head` against the production database |

Production uses [compose.yaml](compose.yaml). See [docs/migration-state.md](docs/migration-state.md) for how the database and its volume are set up.

## Contributing

Read the [contribution guidelines](CONTRIBUTING.md) before you open a pull request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
