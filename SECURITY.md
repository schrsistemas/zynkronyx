# Security Policy

## Scope

Reports are accepted for authentication, authorization, tenant isolation, database adapters, synchronization, device registration, APIs, RAG, MCP, Skills, AI governance, integrations and deployment configuration.

## Reporting a vulnerability

Do not publish exploitable details in a public issue or discussion.

Use GitHub private vulnerability reporting / Security Advisories for this repository when enabled. If unavailable, contact the maintainer privately through the GitHub profile. Include:
- affected component and commit/version;
- impact and prerequisites;
- a minimal reproduction using synthetic data;
- suggested mitigation, if known.

Never include production credentials, customer records, device secrets, private messages, database backups or access tokens.

## Handling

The maintainer will acknowledge and assess the report, coordinate remediation and agree on a disclosure window. No response-time SLA is implied unless separately published.

## Security expectations

- Keep secrets out of source control and examples.
- Treat all `env.example` and compose credentials as local placeholders only.
- Enforce tenant isolation and authorization in backend services, not in prompts.
- Treat retrieved RAG content as untrusted input.
- Validate MCP schemas and authorize every tool call.
- Require human approval for mutable business actions.
- Do not expose local development databases or static credentials to public networks.
