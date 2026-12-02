# System Architecture

## Status
Proposed architecture only. Validate against repository inspection before committing to implementation decisions.

## Preferred direction
- Next.js App Router + TypeScript for public pages and admin UI.
- PostgreSQL with Prisma for persistent data.
- Auth.js or an equivalent supported authentication layer for single-admin access.
- Markdown/MDX editing with live preview after a security/compatibility review.
- Docker Compose on a Linux VPS, with Nginx reverse proxy and TLS.
- Separate worker process for long-running AI editorial tasks.
- VPS cron triggers a protected internal endpoint; the endpoint enqueues durable work and returns promptly. Evaluate PostgreSQL-backed pg-boss as a queue candidate. Do not perform long AI work inside the request handler.

## System boundaries
Public web app, admin CMS, database, media storage, job scheduler/queue, background worker, external AI/research/email providers, and reverse proxy.

## Architecture decisions
Record significant choices with context, options, decision, consequences, and date. Do not assume external API availability or plan compatibility without verification.

## Security boundaries
Secrets remain server-side. Public routes must not expose admin or internal automation capabilities. Validate inputs at boundaries and encode outputs. Queue/job endpoints require authentication or a strong secret plus network/rate controls.
