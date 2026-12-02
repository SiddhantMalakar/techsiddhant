# International Portfolio — Product Specification

**Owner:** Siddhant Malakar  
**Repository:** https://github.com/SiddhantMalakar/techsiddhant  
**Status:** Baseline specification; implementation begins milestone by milestone.

## 1. Product vision

Build a premium, responsive, English-first personal portfolio and professional brand platform for an international audience. The site should clearly communicate Siddhant's work across AI automation, technical project coordination, operations, and digital product development.

Primary audiences:
- International remote employers and recruiters
- Overseas employers and relocation opportunities
- International freelance clients
- Potential business and technology partners

Primary outcomes:
- Help visitors understand the owner's professional value quickly.
- Provide verifiable evidence through detailed project case studies.
- Make it easy to contact the owner or access professional profiles.
- Publish useful technical and professional articles through a secure blog CMS.
- Support carefully governed AI-assisted blog research and drafting, with human approval before publication in the initial release.

## 2. Positioning and content principles

Working positioning: **AI Automation + Technical Project & Operations**.

Working headline direction: "Building Intelligent Automation Systems. Delivering Digital Products. Improving Business Operations."

Content must be accurate, evidence-based, professional, and understandable to international readers. Do not invent employers, clients, qualifications, certifications, testimonials, dates, project outcomes, performance metrics, revenue figures, or technical capabilities. Treat unverified details as pending and record them in `docs/CONTENT_VERIFICATION.md`.

Do not publish confidential company information, private student/customer data, credentials, private video URLs, internal records, or proprietary implementation details without explicit authorization. Use sanitized descriptions and synthetic examples where appropriate.

## 3. Product scope

### Public website
- Home page with clear positioning, selected proof, featured projects, and contact calls to action.
- About page with verified professional background.
- Experience timeline.
- Projects index and individual case-study pages.
- Skills and tools grouped by demonstrated capability.
- Education and certifications, only when verified.
- Services / collaboration page, framed honestly.
- Resume page with a downloadable current resume when supplied and verified.
- Blog index, article pages, categories, tags, search, and RSS.
- Contact page and privacy notice; terms only where applicable.

### Project case studies
Each case study should use only known facts and may include: context, problem, objectives, role, constraints, solution, architecture, implementation, tools, testing, results, lessons, images, repository, and live demo. Omit sections that lack evidence rather than filling them with invented details.

### Blog and editorial CMS
- Admin-only authentication.
- Create, edit, preview, save drafts, schedule, publish, unpublish, and archive articles.
- Markdown/MDX authoring with preview, selected after compatibility and security review.
- Categories, tags, SEO metadata, canonical URL, cover image, author, publication/update dates.
- RSS feed, sitemap integration, social metadata, and structured article data.
- Safe image/file upload handling and strict validation.
- Draft/review/published states and audit trail.

### AI-assisted daily blog workflow
The system may research relevant topics, propose an outline, draft original content, attach source references, run factual/editorial/duplicate/SEO checks, and save a draft for admin review. Initial production mode is **draft-only with human approval**. Automatic publishing is out of scope until the workflow has demonstrated reliability and is explicitly enabled with safeguards, quality thresholds, duplicate checks, source requirements, cost limits, rate limits, logging, retry limits, and a global kill switch.

A VPS scheduler should trigger a short protected internal job endpoint. The endpoint should enqueue durable work and return quickly; long-running research/generation must run in a worker process, not in the web request. Evaluate a PostgreSQL-backed job queue such as pg-boss before selecting a queue. Do not add Redis or MCP servers without a demonstrated need.

## 4. Quality attributes

- Responsive from small mobile screens to wide desktop.
- Strong keyboard navigation, semantic HTML, visible focus, reduced-motion support, and accessible contrast.
- Fast loading, optimized images/fonts, minimal client-side JavaScript, caching, and sensible bundle sizes.
- Search-friendly URLs, metadata, canonical tags, sitemap, robots, RSS, and appropriate structured data.
- Secure admin access, server-side validation, output encoding, upload restrictions, rate limiting, secure headers, secrets management, audit events, and tested backups.
- Maintainable code, clear documentation, automated checks, and reproducible deployment.

Proposed Lighthouse targets (targets, not claims): Performance 90+, Accessibility 95+, SEO 95+, Best Practices 95+. Measure on representative routes and devices; record actual results.

## 5. Preferred technical direction

Start by inspecting the repository and selecting a stack that fits the current ecosystem. Preferred direction, subject to validation:
- Next.js App Router, React, TypeScript
- Tailwind CSS and a restrained component system
- PostgreSQL and Prisma
- Auth.js or a well-supported equivalent for admin authentication; secure single-admin credentials flow for MVP, with appropriate password hashing, session protection, rate limits, and recovery controls. Do not depend on an experimental passkey provider as a production requirement.
- Markdown/MDX editor with live preview, selected after compatibility and XSS/JSX safety review.
- Docker Compose, Linux VPS, Nginx reverse proxy, TLS, process health checks, persistent data volumes, backups, and rollback.
- GitHub Actions for automated quality checks and deployment preparation.

Do not install dependencies or choose major infrastructure without inspecting current compatibility and documenting the rationale.

## 6. Data and integrations

Potential data domains: admin user, profile, experience, education, skill, project, project technology, project media, certification, blog post, category, tag, media asset, contact inquiry, automation setting, automation job, research source, editorial review, execution log, site settings, and audit log.

Define the actual schema in `docs/DATABASE.md` after validating requirements. Store secrets only in environment variables or an approved secret manager. Never commit real secrets.

External integrations (email, analytics, AI provider, search/research sources, social platforms) must be selected and documented before implementation. Make integrations optional/configurable where possible. Do not make paid purchases or incur external charges without explicit approval.

## 7. Self-hosted production

Production is intended for a Linux VPS that has not yet been purchased. Do not buy a VPS, register a domain, change DNS, provision paid resources, expose production services, or deploy publicly without explicit approval.

Prepare a Docker-based deployment design with Nginx, TLS, health checks, structured logs, persistent database/media storage, automated backups, tested restoration, migration strategy, and rollback instructions. Document minimum resource sizing only after measuring the application.

## 8. Governance and approval boundaries

Work autonomously for normal repository inspection, local coding, refactoring, tests, documentation, and local development setup.

Explicit approval is required before:
- Purchasing a VPS/domain or paid services, or triggering billable API usage beyond an agreed budget.
- Using or changing production credentials, production data, or live external integrations.
- Destructive database/data operations or irreversible infrastructure changes.
- Public deployment, DNS changes, or production release.
- Publishing private/sensitive/confidential information.
- Enabling AI auto-publication.

Preserve existing user changes, Git history, and configuration. Never silently delete files or overwrite unreviewed work.

## 9. Delivery and acceptance

Deliver incrementally by milestone. For each milestone: inspect, plan, protect, implement, test, fix, document, and report. Report actual commands and outcomes. Do not claim tests, security checks, performance results, or deployments that were not performed.

Each milestone must stop after its scope is complete and provide:
- Scope completed and acceptance criteria status
- Files changed
- Tests/checks run and actual results
- Known defects, limitations, and external blockers
- Decisions made and decisions still pending
- Evidence and exact next milestone

Do not start the next milestone until the owner explicitly instructs you to continue.
