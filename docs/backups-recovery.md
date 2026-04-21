# Backups & Recovery

Last reviewed: 2026-04-21

Backups are part of security because recovery is part of security.

## Back up both files and database

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Include database and uploaded files.
- **Better**: Include themes, plugins, configuration, and other site-specific assets.
- **Advanced**: Define the full recovery set, including secrets and operational dependencies when required.
- **How to verify**: Confirm a backup contains the data needed to rebuild a working site, not just one part of it.
- **Common mistake**: Backing up only the database and assuming everything else can be recreated.
- **References**:
  - https://wordpress.org/documentation/article/wordpress-backups/

## Store backups off-site

- **Who it is for**: Owner/Admin, Host/Infra
- **Priority**: Essential
- **Minimum**: Keep at least one copy outside the production environment.
- **Better**: Separate backup access from normal site administration.
- **Advanced**: Add retention and immutability controls appropriate to ransomware and accidental deletion risks.
- **How to verify**: Confirm a backup can still be reached if the production server or hosting account is unavailable.
- **Common mistake**: Keeping the only backup on the same server as the site.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Backup_Storage_Cheat_Sheet.html

## Test restores on a schedule

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Restore into staging or an isolated environment at least occasionally.
- **Better**: Record how long recovery takes and what was missing.
- **Advanced**: Turn restore drills into a repeatable runbook with assigned owners.
- **How to verify**: Confirm a restored site boots, loads the expected URL, and includes the expected active components.
- **Common mistake**: Assuming successful backup jobs mean recoverability.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Incident_Response_Cheat_Sheet.html

## Define recovery objectives

- **Who it is for**: Owner/Admin
- **Priority**: Recommended
- **Minimum**: Decide how much data loss and downtime are acceptable.
- **Better**: Match backup frequency to business impact.
- **Advanced**: Align backup and recovery targets with incident response and release planning.
- **How to verify**: Confirm your backup schedule actually supports the recovery expectations you claim.
- **Common mistake**: Promising near-zero downtime without the systems to support it.
- **References**:
  - https://owasp.org/www-project-top-ten/

## Protect backup access

- **Who it is for**: Owner/Admin, Host/Infra
- **Priority**: Recommended
- **Minimum**: Limit who can read or delete backups.
- **Better**: Require MFA and access logging for backup systems.
- **Advanced**: Separate backup administrators from day-to-day production users when possible.
- **How to verify**: Review who can access backup storage and confirm it is not broadly shared.
- **Common mistake**: Giving every site admin full backup access.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html

## Quick Verification Commands

```bash
wp core version
wp plugin list --status=active
wp option get siteurl
```

Use these after a test restore to confirm the application boots and the expected components are present.

## Next Step

Pair this guide with [Checklists](checklists.md) for recurring reviews and [Hacked-Site Triage](hacked-site-triage.md) for incident recovery order.
