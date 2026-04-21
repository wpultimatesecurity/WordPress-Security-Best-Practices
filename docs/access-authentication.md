# Access & Authentication

Last reviewed: 2026-04-21

Protecting identities is one of the fastest ways to reduce real-world risk.

## Use strong, unique passwords

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Require unique passwords for every privileged account.
- **Better**: Use a password manager for admins and editors.
- **Advanced**: Add a documented password reset and offboarding process.
- **How to verify**: Review administrator accounts and confirm no password sharing is allowed.
- **Common mistake**: Reusing one “team admin” login.
- **References**:
  - https://wordpress.org/documentation/article/password-best-practices/

## Enable MFA for privileged accounts

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Enforce MFA for administrators.
- **Better**: Include editors or other elevated users as well.
- **Advanced**: Document recovery codes, backup factors, and lockout handling.
- **How to verify**: Test login for a privileged account and confirm a second factor is required.
- **Common mistake**: Enabling MFA without planning account recovery.
- **References**:
  - https://wordpress.org/documentation/article/security/
  - https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html

## Reduce administrator access

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Give users the lowest role that still lets them do their job.
- **Better**: Remove unnecessary admin access after short-term projects finish.
- **Advanced**: Review roles and capabilities on a fixed schedule.
- **How to verify**: List all administrator accounts and confirm each one still has a valid reason to exist.
- **Common mistake**: Giving administrator access to everyone who needs to “help with the site.”
- **References**:
  - https://wordpress.org/documentation/article/roles-and-capabilities/

## Remove dormant and shared accounts

- **Who it is for**: Owner/Admin
- **Priority**: Essential
- **Minimum**: Delete or disable unused accounts.
- **Better**: Replace shared logins with named users.
- **Advanced**: Add account reviews to monthly operations.
- **How to verify**: Confirm there are no old contractor accounts and no shared admin usernames.
- **Common mistake**: Keeping old agency accounts active just in case they are needed later.
- **References**:
  - https://wordpress.org/documentation/article/users-your-profile-screen/

## Protect login and reset flows

- **Who it is for**: Owner/Admin
- **Priority**: Recommended
- **Minimum**: Pair strong passwords with MFA and basic login abuse protection.
- **Better**: Add rate limiting, bot filtering, and better email hygiene for reset flows.
- **Advanced**: Monitor suspicious login behavior and privileged account changes continuously.
- **How to verify**: Confirm repeated failed logins are handled and password resets follow a trusted email path.
- **Common mistake**: Treating rate limiting as a substitute for strong authentication.
- **References**:
  - https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

## Use Ultimate Security deliberately

- **Who it is for**: Owner/Admin
- **Priority**: Recommended
- **Minimum**: Map the features you enable to actual risks such as MFA, login protection, or alerts.
- **Better**: Document which controls the plugin is responsible for and which ones are handled elsewhere.
- **Advanced**: Review feature overlap so controls are not duplicated in conflicting ways.
- **How to verify**: Check that enabled features match a written access-control and monitoring plan.
- **Common mistake**: Turning on many settings at once without testing logins, caching, or recovery flows.
- **References**:
  - https://wordpress.org/plugins/ultimate-security/

## Next Step

Continue with [Hosting, Server & Network](hosting-server-network.md) if you manage infrastructure, or [Checklists](checklists.md) if you want a simpler recurring workflow.
