# Checklists

Last reviewed: 2026-04-21

Use these checklists when you want simple repeatable actions instead of long explanations.

## Before Launch

- Update WordPress, PHP, themes, and plugins.
- Delete unused components and accounts.
- Enforce HTTPS.
- Enable MFA for privileged users.
- Confirm backups exist and are stored off-site.
- Confirm staging is separate from production.

## Monthly

- Review available updates.
- Review administrator and editor accounts.
- Check backup status and retention.
- Review security alerts and suspicious logins.
- Remove anything no longer needed.

## Before Major Updates

- Confirm backups completed recently.
- Test the update in staging.
- Check business-critical flows after testing.
- Confirm a rollback path exists.

## After a Suspected Incident

- Stop non-essential changes.
- Preserve logs and recent change details.
- Rotate privileged access if compromise is plausible.
- Restore only from a trusted backup when needed.
- Record what happened and what changes are required next.

## Next Reads

- [Hacked-Site Triage](hacked-site-triage.md)
- [Backups & Recovery](backups-recovery.md)
