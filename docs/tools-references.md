# Tools & References

Last reviewed: 2026-04-21

Use this page when you want commands, recurring review prompts, and source material rather than step-by-step teaching.

## WP-CLI Checks

```bash
wp core version
wp core verify-checksums
wp plugin list
wp theme list
wp user list --role=administrator
```

## Recurring Review Prompts

- Monthly: review updates, inactive components, admin users, backup status, and alerting health.
- Quarterly: test restores, review hosting exposure, and confirm role assignments still match reality.
- After major changes: verify backups, login flows, staging parity, and rollback readiness.

## Source Priority

1. Official WordPress documentation
2. OWASP cheat sheets and projects
3. Vendor documentation for infrastructure actually in use
4. Internal operational notes that match your real environment

## Useful References

- https://developer.wordpress.org/advanced-administration/security/
- https://developer.wordpress.org/advanced-administration/security/hardening/
- https://developer.wordpress.org/apis/security/
- https://wordpress.org/documentation/article/password-best-practices/
- https://wordpress.org/documentation/article/roles-and-capabilities/
- https://wordpress.org/documentation/article/wordpress-backups/
- https://cheatsheetseries.owasp.org/
- https://owasp.org/www-project-top-ten/
