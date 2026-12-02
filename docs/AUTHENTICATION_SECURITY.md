# Authentication and Security

## MVP identity model
Single administrator. Select a supported authentication implementation after validating current framework/library compatibility. A credentials-based flow may be appropriate for MVP when it includes strong password hashing, rate limiting, secure sessions/cookies, CSRF protections where applicable, safe recovery, and audit logging. Do not mandate experimental passkey support.

## Security baseline
- HTTPS in production and secure headers.
- Server-side authorization for every admin and automation action.
- Strong password hashing; never store or log plaintext credentials.
- Session rotation/expiry and secure cookie flags.
- Rate limits and abuse protection for login, contact, uploads, and job triggers.
- Input validation, parameterized database access, output encoding, and safe Markdown/MDX rendering.
- File upload allowlists, size limits, MIME/content validation, and safe storage.
- Secrets in environment variables/secret manager; redact logs.
- Dependency review, backups, restore tests, audit trail, and incident response notes.

## Threat review
Document trust boundaries, assets, threats, mitigations, and residual risks before production readiness.
