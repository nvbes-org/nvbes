# Start with Nvbes Dev Container

This Dev Container gives you the full Nvbes local stack without installing the project toolchain on the host.

## First Start

Start local infrastructure, run migrations, then the API and the worker:

```bash
pnpm dev
```

## Useful Commands

```bash
pnpm dev:api
pnpm dev:worker
pnpm dev:identity-web
pnpm dev:account-web
pnpm check
pnpm test
pnpm verify
```

## Local URLs

- API: http://localhost:8080
- Worker health: http://localhost:8081/health/ready
- Identity web: http://localhost:4200
- Account web: http://localhost:4201
- Mailpit: http://localhost:8025
- Grafana: http://localhost:3000 (`pnpm dev:infra:obs`)

For the full setup notes, see `docs/development/devcontainer.md`.
