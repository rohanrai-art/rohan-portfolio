# Deployment, Backup & Uptime Pipeline

## Architecture
- **CI/CD Deploy (`deploy.yml`)**: Triggered on pushes to `main`. Packages the site and deploys to GitHub Pages.
- **Scheduled Backups (`backup.yml`)**: Runs daily at `02:00 UTC`. Creates a compressed archive + SHA-256 checksum and attaches them to a GitHub Release (`backup-YYYY-MM-DD`).
- **Uptime Alerts (`uptime.yml`)**: Runs every 15 minutes via `curl` against `vars.SITE_URL`. Any non-`200` response fails the job and opens/appends to an open `uptime-incident` issue.

## Recovery Procedure
1. Download the latest `site-backup-YYYY-MM-DD.tar.gz` and `.sha256` from **Releases**.
2. Verify integrity: `sha256sum -c site-backup-YYYY-MM-DD.tar.gz.sha256`.
3. Extract into a clean branch, verify locally, and merge to `main` to trigger `deploy.yml`.
