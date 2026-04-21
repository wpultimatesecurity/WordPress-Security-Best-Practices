# Core Hardening

Last reviewed: 2026-04-21

Start here if you want to reduce attack surface fast.

## Keep WordPress core updated

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Apply security and minor releases promptly.
- **Better**: Test major updates in staging before production rollout.
- **Advanced**: Track update ownership and document rollback steps.
- **How to verify**: In the dashboard or WP-CLI, confirm core is on the latest supported version.
- **Common mistake**: Delaying updates until several releases accumulate.
- **References**:
  - https://wordpress.org/documentation/article/updating-wordpress/

## Remove unused themes and plugins

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Delete anything inactive that has no current purpose.
- **Better**: Keep only one fallback theme and a documented plugin inventory.
- **Advanced**: Review extension ownership and maintenance status on a schedule.
- **How to verify**: Check that inactive components are removed, not just deactivated.
- **Common mistake**: Treating inactive code as harmless.
- **References**:
  - https://wordpress.org/documentation/article/manage-wordpress-widgets-themes-and-plugins/

## Harden file permissions and ownership

- **Who it is for**: Admin, Host/Infra
- **Priority**: Essential
- **Minimum**: Avoid world-writable files and directories.
- **Better**: Limit write access to only the paths WordPress truly needs.
- **Advanced**: Separate deployment and runtime users so the web tier has less power.
- **How to verify**: Review file ownership and confirm the web server cannot write to the full web root.
- **Common mistake**: Using `777` to solve permission problems quickly.
- **References**:
  - https://developer.wordpress.org/advanced-administration/server/file-permissions/

## Protect configuration secrets

- **Who it is for**: Admin, Developer
- **Priority**: Essential
- **Minimum**: Keep `wp-config.php` out of public exposure and restrict access.
- **Better**: Rotate any leaked database credentials or salts immediately.
- **Advanced**: Inject secrets from the environment or deployment platform instead of storing them in code.
- **How to verify**: Confirm secrets are not in Git, tickets, shared docs, or public backups.
- **Common mistake**: Reusing long-lived credentials after staff or vendor changes.
- **References**:
  - https://developer.wordpress.org/apis/wp-config-php/

## Disable risky behavior you do not need

- **Who it is for**: Admin, Developer
- **Priority**: Recommended
- **Minimum**: Turn off in-dashboard file editing and keep debug mode off in production.
- **Better**: Review whether XML-RPC is needed before leaving it exposed.
- **Advanced**: Document approved admin and integration entry points and disable the rest.
- **How to verify**: Confirm debug output is off and file editing is unavailable to admins in production.
- **Common mistake**: Breaking legitimate integrations while disabling features blindly.
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/hardening/

## Separate environments

- **Who it is for**: Admin, Developer
- **Priority**: Recommended
- **Minimum**: Use a staging environment for risky changes.
- **Better**: Use separate credentials and restrict indexing for non-production environments.
- **Advanced**: Add a repeatable promotion path from development to staging to production.
- **How to verify**: Confirm staging has different credentials, a separate URL, and no public indexing.
- **Common mistake**: Testing directly in production because a change “looks small.”
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/

## Next Step

After hardening the base installation, continue with [Access & Authentication](access-authentication.md) and [Backups & Recovery](backups-recovery.md).
