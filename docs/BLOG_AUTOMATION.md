# AI-Assisted Blog Automation

## Initial operating mode
Draft-only. Every generated article requires human review and explicit publishing action.

## Pipeline
1. Scheduler triggers protected internal job endpoint.
2. Endpoint authenticates, validates, enqueues a durable job, and returns quickly.
3. Worker selects a topic and gathers trustworthy source references.
4. Worker creates an outline and original draft.
5. Worker checks factual claims against sources, detects duplication, validates links, reviews readability, and prepares SEO metadata.
6. Draft and source records are saved for admin review.
7. Admin edits, approves, schedules, publishes, or rejects the draft.
8. System records job status, sources, model/provider metadata where appropriate, errors, cost estimates, and audit events.

## Reliability and safety
Use a queue with retries and idempotency, bounded concurrency, timeouts, per-run and daily cost limits, deduplication, source requirements, error handling, alerting, and a global kill switch. Never auto-publish by default. Do not scrape sites in ways that violate access terms; honor robots and provider terms where applicable. Prefer primary sources and accurately attribute external information.

## Scheduling
On the eventual VPS, system cron can call the protected API endpoint. Long-running tasks belong in a separate worker process. Queue technology remains a decision pending compatibility review; PostgreSQL-backed pg-boss is an initial candidate, not a committed dependency.
