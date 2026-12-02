# Database Design

No production schema is approved yet. Derive the schema from verified requirements and document migrations before implementation.

## Candidate domains
- AdminUser and session/account data
- Profile, Experience, Education, Skill, Certification
- Project, ProjectTechnology, ProjectMedia
- BlogPost, BlogCategory, BlogTag, BlogPostTag
- MediaAsset
- ContactInquiry
- AutomationSetting, AutomationJob, ResearchSource, EditorialReview, ExecutionLog
- SiteSetting and AuditLog

## Design rules
Use stable primary keys, explicit foreign keys, suitable unique constraints and indexes, timestamps, and clear deletion/retention behavior. Store password hashes only, never plaintext passwords. Avoid collecting unnecessary personal data. Keep contact form retention and deletion policy documented.

## Migration safety
Use versioned migrations, backup before risky production migrations, test rollback/recovery, and never run destructive operations against production without explicit approval.
