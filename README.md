# Parallel

Parallel is an evolving personal intelligence platform: a web app backed by a set of focused services for identity, planning, personal context, and connected activity. The goal is to help people keep their work and life organized through a companion that can understand requests, maintain context, and surface useful next steps.

The repository currently contains a Next.js web app, FastAPI services, a shared Python domain library, and Docker Compose configuration for local development.

## What’s in the repository

| Component | Responsibility |
| --- | --- |
| `parallel/apps/web` | Next.js interface for account access and chat |
| `parallel/services/gateway` | API entry point; authenticates and routes requests to services |
| `parallel/services/identity` | Accounts, authentication, email verification, and session management |
| `parallel/services/context` | User context, request understanding, and briefings |
| `parallel/services/projects` | Project records and membership |
| `parallel/services/spaces` | Workspaces and life-domain spaces |
| `parallel/services/goals` | User goals |
| `parallel/services/habits` | Habit records |
| `parallel/services/reminders` | Reminders and a background worker |
| `parallel/services/notifications` | Notifications |
| `parallel/services/github` | Encrypted GitHub connection and activity signals |
| `parallel/pios_kernel` | Shared domain models, enums, value objects, and constants |

Services are independently organized and generally use FastAPI, SQLAlchemy, PostgreSQL, and Alembic. The web app uses Next.js, React, and TypeScript. The exact integrations available through the gateway are evolving; see the service and API documentation for current details.

## Architecture

```text
Browser
   │
   ▼
Next.js web app ──► API Gateway ──► Identity, Context, Projects,
                                     Spaces, and GitHub services
   │
   └── Local development uses PostgreSQL and Redis

Other domain services include Habits, Reminders, and Notifications.
```

The gateway is the intended entry point for the web app. Services own their domain APIs and persistence; `pios_kernel` provides shared domain concepts without depending on the web framework or database layer.

## Run locally with Docker Compose

### Prerequisites

- Docker with the Compose plugin
- Python 3 (to generate the local GitHub connector key)
- Node.js 18 or newer and pnpm 9 (to run the web app)

From the repository root, create a Fernet-compatible key for the GitHub connector and start the backend stack:

```bash
cd parallel
export CONNECTOR_VAULT_KEY="$(python -c 'import base64, secrets; print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())')"
docker compose up --build
```

Keep the generated key stable while using the local database: changing it makes previously stored GitHub credentials unreadable. The Compose file is for development only; configure real secrets and service credentials before any non-local deployment.

The Compose stack publishes the gateway on `http://localhost:8000`, identity on `http://localhost:8001`, projects on `http://localhost:8002`, spaces on `http://localhost:8003`, and context on `http://localhost:8004`. PostgreSQL and Redis are available on ports `5432` and `6379`. Goals, the GitHub connector, and several supporting services are internal to the Compose network.

### Run the web app

In a second terminal:

```bash
cd parallel
pnpm install
pnpm --filter web dev
```

Open [http://localhost:3000](http://localhost:3000). The app uses `http://localhost:8000` as its default gateway URL. To override it, set `NEXT_PUBLIC_GATEWAY_URL` in `parallel/apps/web/.env.local`, for example:

```env
NEXT_PUBLIC_GATEWAY_URL=http://localhost:8000
```

The Compose configuration uses development SMTP placeholders, so email verification and password-reset flows require valid SMTP settings to deliver email.

To stop the Compose stack, press `Ctrl+C` in its terminal or run `docker compose down` from `parallel`. Add `--volumes` only if you also want to remove the local database data.

## Develop an individual service

Python services use [uv](https://docs.astral.sh/uv/). Each service has its own `pyproject.toml`, lockfile, environment example where applicable, migrations, and tests. For example, to work on Identity:

```bash
cd parallel/services/identity
cp .env.example .env
uv sync
uv run alembic upgrade head
uv run fastapi dev app/main.py
```

Set the required values in `.env` before starting the service; do not commit credentials. For other services, use their own README and `.env.example` rather than assuming Identity's settings apply.

On Windows, `parallel/scripts/dev.ps1` provides a helper for starting the local API services and reminder worker. Review its configuration and ensure the required service dependencies and environment variables are available before running it.

## Tests and quality checks

Run Python tests from the service directory:

```bash
cd parallel/services/identity
uv run pytest
```

Each service has its own test suite and tool configuration. The web workspace provides these root-level scripts:

```bash
cd parallel
pnpm --filter web lint
pnpm --filter web check-types
pnpm --filter web build
```

## Documentation

- [Architecture](parallel/docs/architecture.md)
- [Development guide](parallel/docs/development.md)
- [API documentation](parallel/docs/api.md)
- [Testing guide](parallel/docs/testing.md)
- [Product direction](parallel/docs/product/digital-twin-plan.md)

Individual service READMEs contain service-specific endpoints, environment settings, and workflows.

## Contributing

Contributions and bug reports are welcome. Keep changes focused on the relevant app, service, or shared package; add or update tests and documentation when behavior changes; and never include secrets in commits. Run the checks for the component you changed before opening a pull request.
