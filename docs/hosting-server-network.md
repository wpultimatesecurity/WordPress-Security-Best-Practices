# Hosting, Server & Network

Last reviewed: 2026-04-21

This guide matters most for self-managed hosting, VPS setups, agencies, and higher-risk business sites.

## Enforce HTTPS everywhere

- **Who it is for**: Owner/Admin, Host/Infra
- **Priority**: Essential
- **Minimum**: Redirect all HTTP traffic to HTTPS.
- **Better**: Fix mixed-content issues and keep certificates current.
- **Advanced**: Review admin, API, and proxy paths to confirm TLS is consistent end to end.
- **How to verify**: Visit the site and admin over HTTP and confirm both redirect cleanly to HTTPS.
- **Common mistake**: Protecting the homepage but leaving admin or asset paths inconsistent.
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/https/

## Restrict network exposure

- **Who it is for**: Host/Infra
- **Priority**: Essential
- **Minimum**: Expose only the web tier publicly.
- **Better**: Keep databases, admin tools, and internal services private.
- **Advanced**: Restrict sensitive access through VPN, bastion, or approved IP ranges.
- **How to verify**: Confirm the database and admin utilities are not publicly reachable.
- **Common mistake**: Leaving management interfaces open to the internet for convenience.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Network_Segmentation_Cheat_Sheet.html

## Keep the server runtime supported

- **Who it is for**: Host/Infra
- **Priority**: Essential
- **Minimum**: Use supported versions of PHP, the database, and the operating system.
- **Better**: Track support windows before they expire.
- **Advanced**: Schedule upgrade windows before end-of-life creates emergency work.
- **How to verify**: Check runtime versions against current support guidance.
- **Common mistake**: Leaving PHP outdated because “the site still works.”
- **References**:
  - https://wordpress.org/about/requirements/

## Add edge filtering where justified

- **Who it is for**: Owner/Admin, Host/Infra
- **Priority**: Recommended
- **Minimum**: Use basic traffic filtering or rate limiting where your platform supports it.
- **Better**: Protect login and admin paths from abusive traffic.
- **Advanced**: Tune rules for APIs, webhooks, and trusted admin workflows so protection does not break real traffic.
- **How to verify**: Confirm abusive patterns are blocked or slowed without breaking normal admin access.
- **Common mistake**: Deploying filters without testing legitimate workflows.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Web_Application_Firewall_Cheat_Sheet.html

## Protect file execution paths

- **Who it is for**: Host/Infra, Developer
- **Priority**: Recommended
- **Minimum**: Review how uploads and writable paths are served.
- **Better**: Prevent user-controlled upload locations from becoming arbitrary code execution paths.
- **Advanced**: Align web server and PHP handling rules with a least-privilege file model.
- **How to verify**: Confirm writable content paths are not treated like general executable application code.
- **Common mistake**: Focusing only on permissions while ignoring execution behavior.
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/hardening/

## Limit administrative access by source and path

- **Who it is for**: Host/Infra
- **Priority**: Advanced
- **Minimum**: Restrict the most sensitive admin paths where feasible.
- **Better**: Allow access from approved sources only.
- **Advanced**: Place admin access behind identity-aware gateways or equivalent controls.
- **How to verify**: Test access from approved and unapproved paths and confirm the restriction works as intended.
- **Common mistake**: Locking out legitimate maintainers without a fallback route.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html

## Next Step

Continue with [Monitoring & Incident Response](monitoring-incident-response.md) so hosting controls are backed by visibility and response planning.
