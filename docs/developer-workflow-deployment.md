# Developer Workflow & Deployment

Last reviewed: 2026-04-21

This guide is for developers, agencies, and technical teams shipping changes to WordPress sites.

## Keep code in version control

- **Who it is for**: Developer
- **Priority**: Essential
- **Minimum**: Track custom code and deployment scripts in Git.
- **Better**: Protect main branches and require review before merge.
- **Advanced**: Treat production as a deployment target, not the source of truth.
- **How to verify**: Confirm live code changes map back to committed and reviewable history.
- **Common mistake**: Editing production theme files directly.
- **References**:
  - https://developer.wordpress.org/advanced-administration/security/

## Use staging for risky changes

- **Who it is for**: Developer, Admin
- **Priority**: Essential
- **Minimum**: Test updates and custom code outside production first.
- **Better**: Validate authentication, checkout, forms, and critical user journeys before release.
- **Advanced**: Make staging part of a repeatable release path.
- **How to verify**: Confirm releases pass through staging before production deployment.
- **Common mistake**: Skipping staging because an update “looks routine.”
- **References**:
  - https://wordpress.org/documentation/article/updating-wordpress/

## Separate secrets from code

- **Who it is for**: Developer
- **Priority**: Essential
- **Minimum**: Do not commit production secrets.
- **Better**: Inject secrets through the environment or deployment tooling.
- **Advanced**: Rotate any credential that was ever committed or broadly shared.
- **How to verify**: Scan recent history and deployment configs for exposed credentials.
- **Common mistake**: Hiding secrets in copied sample files and assuming that is safe.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html

## Add security checks to release workflow

- **Who it is for**: Developer
- **Priority**: Recommended
- **Minimum**: Check updates, backups, and privileged users before deployment.
- **Better**: Use a written pre-release checklist.
- **Advanced**: Add repeatable checks for rollback readiness and environment drift.
- **How to verify**: Confirm release work follows a checklist instead of memory alone.
- **Common mistake**: Letting the release process exist only in one senior engineer’s head.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html

## Review custom code for common web risks

- **Who it is for**: Developer
- **Priority**: Recommended
- **Minimum**: Review inputs, outputs, permissions, and file handling.
- **Better**: Check nonce use, validation, escaping, and authorization on every custom admin action.
- **Advanced**: Bake secure review points into code review and release practices.
- **How to verify**: Confirm custom features have a review path for access control and data handling before deployment.
- **Common mistake**: Assuming admin-only code is automatically safe.
- **References**:
  - https://developer.wordpress.org/apis/security/

## Quick Validation Commands

```bash
wp core verify-checksums
wp transient delete --all
wp cache flush
```

Use commands like these only as part of a documented deployment or validation workflow.

## Next Step

Continue with [Plugins, Themes & Supply Chain](plugins-themes-supply-chain.md) for dependency risk and [Checklists](checklists.md) for recurring release hygiene.
