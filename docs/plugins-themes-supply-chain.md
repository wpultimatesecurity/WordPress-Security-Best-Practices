# Plugins, Themes & Supply Chain

Last reviewed: 2026-04-21

Most WordPress sites depend on third-party code. Treat that as a security decision, not just a feature decision.

## Install only what you can justify

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Keep only the extensions you truly need.
- **Better**: Record the purpose of each plugin and theme.
- **Advanced**: Assign an owner for each extension on business or client sites.
- **How to verify**: Review installed components and confirm each one has a clear purpose.
- **Common mistake**: Leaving “temporary” plugins active forever.
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/hardening/

## Prefer maintained components

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Check that the plugin or theme is still maintained.
- **Better**: Review update frequency, compatibility, and support responsiveness before adoption.
- **Advanced**: Add maintenance reviews to procurement or launch checklists.
- **How to verify**: Confirm each important extension shows recent maintenance activity and current compatibility signals.
- **Common mistake**: Choosing software only by install count or aesthetics.
- **References**:
  - https://wordpress.org/documentation/article/manage-wordpress-widgets-themes-and-plugins/

## Update dependencies on a schedule

- **Who it is for**: Admin, Developer
- **Priority**: Essential
- **Minimum**: Review updates regularly instead of waiting for a crisis.
- **Better**: Test critical flows in staging before deployment.
- **Advanced**: Use a release checklist that includes update review, backup status, and rollback readiness.
- **How to verify**: Confirm there is no growing backlog of known pending updates.
- **Common mistake**: Applying large batches of updates without testing or rollback planning.
- **References**:
  - https://wordpress.org/documentation/article/updating-wordpress/

## Avoid untrusted distribution channels

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Download code only from trusted official sources.
- **Better**: Keep purchase or source records for premium components.
- **Advanced**: Review code provenance as part of procurement and onboarding.
- **How to verify**: Confirm every premium or custom asset has a known source and acquisition path.
- **Common mistake**: Installing nulled or redistributed code to save time or money.
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/hardening/

## Review custom code like production software

- **Who it is for**: Developer
- **Priority**: Recommended
- **Minimum**: Keep custom snippets and mu-plugins in version control.
- **Better**: Require review before deployment.
- **Advanced**: Check capability enforcement, nonce usage, validation, escaping, and file handling before release.
- **How to verify**: Confirm custom code changes can be traced to commits and reviewed before deployment.
- **Common mistake**: Copy-pasting code into production without ownership or testing.
- **References**:
  - https://developer.wordpress.org/coding-standards/wordpress-coding-standards/

## Keep a plugin inventory

- **Who it is for**: Owner/Admin
- **Priority**: Recommended
- **Minimum**: Track what is installed and why.
- **Better**: Add owner, renewal, and decommission notes.
- **Advanced**: Use the inventory during audits, launches, and incident response.
- **How to verify**: Confirm the inventory matches the actual installed plugin and theme list.
- **Common mistake**: Discovering old client-site dependencies only after something breaks.
- **References**:
  - https://owasp.org/www-project-top-ten/

## Next Step

If you build or deploy custom changes, continue with [Developer Workflow & Deployment](developer-workflow-deployment.md).
