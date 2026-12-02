# Claude Code Project Instructions

Read `SPEC.md` and the relevant files under `docs/` before making changes.

## Operating rules
1. Inspect the real repository, package scripts, dependencies, Git status, history, and existing implementation before planning.
2. Work only on the explicitly requested milestone. Do not silently begin later milestones.
3. Do not ask for approval for routine reading, editing, coding, local testing, or documentation within the approved scope.
4. Ask for explicit approval before purchases, paid usage beyond the agreed budget, production credentials/data, destructive operations, external live integrations, DNS changes, public deployment, or publishing sensitive information.
5. Preserve user changes and Git history. Never force-push, reset, or overwrite unreviewed work.
6. Do not fabricate personal claims, project results, metrics, testimonials, clients, certifications, or content sources.
7. Never commit secrets, API keys, tokens, private data, or production environment files.
8. If network, URL fetching, GitHub search, or an external service is unavailable, use accessible local evidence, record the gap in `docs/CONTENT_VERIFICATION.md`, and continue safely where possible. Do not pretend an external review occurred.
9. Prefer simple, maintainable, well-supported solutions. Do not add frameworks, queues, MCP servers, or dependencies without a clear need and documented reason.
10. For AI blog content, preserve source links, distinguish facts from opinions, check originality and duplication, and save drafts for human review by default.

## Required feature workflow
For every feature: **Inspect → Plan → Protect → Implement → Test → Fix → Document → Report.**

Before implementation:
- Identify affected files, data, interfaces, risks, and acceptance criteria.
- Check the current working tree and relevant tests.
- Plan migrations and rollback for schema changes.

After implementation:
- Run relevant formatting, lint, type-check, unit, integration, build, and end-to-end checks that are available and relevant.
- Fix failures caused by the changes.
- Update docs and changelog.
- State clearly which checks were not available or not run.

## Documentation map
- `SPEC.md`: product scope and governing requirements.
- `docs/PRD.md`: user stories, scope, acceptance criteria.
- `docs/DESIGN.md`: brand, visual system, responsive and accessibility rules.
- `docs/ARCHITECTURE.md`: system boundaries, deployment topology, decisions.
- `docs/DATABASE.md`: entities, relationships, migrations, retention.
- `docs/API.md`: endpoints, contracts, auth, errors.
- `docs/PROJECT_IMPLEMENTATION.md`: milestone plan and status.
- `docs/SETUP.md`: local setup and developer commands.
- `docs/FEATURE_DEVELOPMENT.md`: feature workflow and coding conventions.
- `docs/AUTHENTICATION_SECURITY.md`: threat model and security controls.
- `docs/INTEGRATIONS.md`: external services and data flow.
- `docs/BLOG_AUTOMATION.md`: editorial pipeline, queue, scheduler, safeguards.
- `docs/TESTING_QA.md`: test strategy and recorded results.
- `docs/DEBUGGING.md`: troubleshooting and known issues.
- `docs/VPS_DEPLOYMENT.md`: self-hosted deployment and recovery.
- `docs/CONTENT_VERIFICATION.md`: evidence, source references, and unverified claims.
- `docs/CHANGELOG.md`: significant changes.

Avoid empty, redundant, or speculative documents. `docs/AGENTS.md` may hold scoped instructions if a subdirectory genuinely needs them; this root `CLAUDE.md` remains authoritative.

## Milestone execution contract
When asked to execute a milestone, execute that milestone only. At the end, report completed work, changed files, test commands/results, outstanding issues, pending decisions, acceptance criteria, and stop. Wait for explicit instruction before starting another milestone.
