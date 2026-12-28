# Security Policy

Supported version: v0.1.0, the initial public release.

Known limits: the service account JSON key is stored as plain text in the options table and displayed in full on the settings screen. Treat database backups as credential bearing, restrict administrator access, and rotate the key if a backup or database copy may have been exposed. Uninstall currently leaves logs, counter, date and the queue table behind.

Report vulnerabilities through the repository issue tracker without sensitive details, or contact the maintainer through his public profile. Never paste a service account key into an issue.
