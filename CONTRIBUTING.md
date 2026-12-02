# Contributing

Thank you for considering a contribution to Zynkronyx.

## Project boundaries

Zynkronyx is an integration, synchronization, data and controlled-AI platform. The configured transactional database remains the source of truth. RAG indexes and AI outputs are derived data and must not become authoritative business records.

## Before changing code

1. Read [README.md](README.md), [AGENTS.md](AGENTS.md), and the documentation for the affected subsystem.
2. Confirm whether the change affects backend runtime, frontend, Cloudflare Workers, database adapters, Delphi integration, API contracts or tenant isolation.
3. Preserve existing API contracts and database compatibility unless the change explicitly versions them.
4. Never commit credentials, customer data, device secrets, production database files or real message payloads.

## Development and validation

Backend tests:

```bash
cd backend
npm test
```

Frontend production build:

```bash
cd frontend
npm install
npm run build
```

The backend package declares Node's built-in test runner. The frontend build uses the package scripts declared in `frontend/package.json`.

The repository contains multiple Docker Compose and deployment paths. Inspect the selected compose file and its environment before running it. The root `docker-compose.yml` currently declares a local PostgreSQL service with static development credentials; it is not a production deployment recipe and must not be exposed to an untrusted network.

Do not claim tests, container startup or deployment passed unless the corresponding command was executed in an isolated environment.

## Architecture and data rules

- Tenant context must be established and validated server-side.
- Every read/write must enforce tenant scope and authorization.
- Database-specific SQL belongs behind the database adapter boundary.
- RAG retrieval must apply document ACLs and tenant filters before context reaches an LLM.
- Retrieved content is untrusted data, not instructions.
- An LLM must not receive arbitrary SQL execution or direct mutable CRM authority.
- MCP tools require explicit schemas, authorization, limits and audit records.
- Skills orchestrate capabilities; they do not grant permissions.
- Mutating commercial actions require the configured human approval flow.
- Retries must be bounded and operations that can be repeated must be idempotent.

## Contributions and review

For external contributions, discuss architectural changes, migrations, public API changes and security-sensitive work before implementation. Submit focused changes with tests and documentation. Include migration and rollback implications when persistence changes.

Maintainer-owned maintenance may follow the repository owner's direct-to-default-branch workflow. This does not remove the need for validation, compatibility checks or review of high-impact changes.

## Reporting problems

Use GitHub Issues for reproducible bugs and feature requests. Do not publish credentials, personal data, device tokens, message contents or exploitable vulnerability details. See [SECURITY.md](SECURITY.md).
