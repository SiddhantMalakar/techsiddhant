# VPS Deployment Plan

## Status
VPS has not yet been purchased. This document is preparation only; no production resources should be provisioned without explicit approval.

## Proposed topology
Internet → Nginx reverse proxy/TLS → Next.js web container. PostgreSQL and a separate worker run on a private Docker network. Persistent volumes hold database and approved media. VPS cron invokes the protected job trigger. Logs and health checks cover web, database, and worker.

## Production requirements
- Pinned and reproducible images/dependencies.
- Non-root containers where practical and least-privilege networking.
- Firewall with only necessary public ports.
- TLS certificate renewal.
- Environment-based secrets and secure permissions.
- Database/media backup schedule and off-host backup destination.
- Tested restoration and migration procedure.
- Health checks, resource monitoring, log rotation, and alerting.
- Rollback plan and release checklist.

Actual provider, VPS size, domain/DNS, costs, and deployment approach require review and approval.
