# Hacked-Site Triage

Last reviewed: 2026-04-21

Use this page if you think the site may already be compromised.

## First 15 Minutes

1. Stop non-essential changes so evidence is not destroyed.
2. Record what you noticed: strange users, redirects, file changes, alerts, or payment issues.
3. Preserve logs, recent admin activity, and hosting events.
4. Check whether privileged accounts or credentials may be exposed.
5. Decide whether the site should stay online, enter maintenance mode, or be isolated.

## First Recovery Decisions

1. Rotate privileged passwords and access where compromise is plausible.
2. Review recent changes to users, plugins, themes, and core files.
3. Decide whether restore, rebuild, or targeted cleanup is the safest path.
4. Restore only from a backup you trust.
5. Do not treat the site as fixed until you understand how the compromise happened.

## Common Mistakes

- Deleting evidence too early.
- Restoring from a backup without checking whether it predates the compromise.
- Changing many things at once and losing track of what solved the problem.
- Returning the site to service without closing the original weakness.

## Next Reads

- [Monitoring & Incident Response](monitoring-incident-response.md)
- [Backups & Recovery](backups-recovery.md)
- [Checklists](checklists.md)
