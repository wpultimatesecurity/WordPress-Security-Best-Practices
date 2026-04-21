# Monitoring & Incident Response

Last reviewed: 2026-04-21

Security controls fail quietly when nobody is watching.

## Log security-relevant events

- **Who it is for**: Owner/Admin, Host/Infra
- **Priority**: Essential
- **Minimum**: Capture login activity, admin changes, and code change events.
- **Better**: Retain logs long enough to investigate real incidents.
- **Advanced**: Centralize or export logs so they survive host compromise.
- **How to verify**: Confirm you can review recent admin logins, role changes, and plugin or theme changes.
- **Common mistake**: Keeping logs only on the same server that may be compromised.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html

## Alert on meaningful change

- **Who it is for**: Owner/Admin
- **Priority**: Recommended
- **Minimum**: Alert on new administrators, suspicious login bursts, and backup failures.
- **Better**: Separate urgent alerts from low-priority operational noise.
- **Advanced**: Tune alerting so high-risk events are actionable and assigned.
- **How to verify**: Trigger a safe test event and confirm the right person receives the alert.
- **Common mistake**: Sending everything to one noisy channel until nobody reads it.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html

## Prepare an incident runbook

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Write down who to contact and the first containment steps.
- **Better**: Include evidence handling, recovery order, and communication notes.
- **Advanced**: Practice the runbook during restore drills or tabletop exercises.
- **How to verify**: Confirm the runbook exists in a place maintainers can access during an outage.
- **Common mistake**: Writing a plan after the incident starts.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Incident_Response_Cheat_Sheet.html

## Preserve evidence before cleanup

- **Who it is for**: Owner/Admin, Host/Infra
- **Priority**: Recommended
- **Minimum**: Record timestamps, recent changes, and relevant logs before broad cleanup.
- **Better**: Snapshot affected systems where feasible.
- **Advanced**: Capture indicators of compromise in a repeatable format for future comparison.
- **How to verify**: Confirm incident notes and evidence are collected before accounts, files, or services are reset.
- **Common mistake**: Deleting suspicious artifacts before understanding what happened.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Incident_Response_Cheat_Sheet.html

## Review after every incident or near miss

- **Who it is for**: Owner/Admin, Developer
- **Priority**: Recommended
- **Minimum**: Capture what happened and what was missing.
- **Better**: Turn lessons into checklist or process changes.
- **Advanced**: Feed findings into hardening, release, and access reviews across all sites you manage.
- **How to verify**: Confirm incidents produce concrete follow-up actions, not just cleanup.
- **Common mistake**: Treating a site restore as the end of the work.
- **References**:
  - https://owasp.org/www-project-top-ten/

## Useful Checks

```bash
wp core verify-checksums
wp plugin list --update=available
wp user list --role=administrator
```

## Next Step

If you are responding to a live problem, use [Hacked-Site Triage](hacked-site-triage.md). Otherwise continue with [Checklists](checklists.md).
