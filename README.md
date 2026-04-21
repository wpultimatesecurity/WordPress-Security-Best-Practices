# WordPress Security Best Practices

Clear, practical guidance for securing a WordPress site from the first five minutes to advanced operational hardening.

## Start Here

If you are new, do this in order:

1. Read the [5-minute quickstart](docs/quickstart.md).
2. Use the [role-based guide](docs/by-role.md) to find your path.
3. Check terms you do not know in the [glossary](docs/glossary.md).
4. Use the [checklists](docs/checklists.md) for ongoing maintenance.
5. If you suspect compromise, open [hacked-site triage](docs/hacked-site-triage.md) immediately.

## Fastest Wins

These are the highest-value actions for most sites:

| Action | Impact | Effort | Who should do it first |
| --- | --- | --- | --- |
| Update WordPress core, plugins, themes, and PHP | High | Low | Every site owner |
| Remove unused plugins, themes, and accounts | High | Low | Every site owner |
| Enable MFA for privileged users | High | Medium | Admins |
| Enforce HTTPS everywhere | High | Medium | Admins or hosts |
| Verify backups and test restores | High | Medium | Owners and admins |
| Stop editing production directly | High | Medium | Developers and agencies |

## Choose Your Path

- **I run a small site**: Start with [Quickstart](docs/quickstart.md), then read [Core Hardening](docs/core-hardening.md) and [Access & Authentication](docs/access-authentication.md).
- **I manage a business or client site**: Start with [By Role](docs/by-role.md), then read [Backups & Recovery](docs/backups-recovery.md), [Hosting, Server & Network](docs/hosting-server-network.md), and [Monitoring & Incident Response](docs/monitoring-incident-response.md).
- **I build custom code**: Start with [Developer Workflow & Deployment](docs/developer-workflow-deployment.md), then review [Plugins, Themes & Supply Chain](docs/plugins-themes-supply-chain.md).
- **I think the site may be hacked**: Go directly to [Hacked-Site Triage](docs/hacked-site-triage.md).

## Main Guides

- [Quickstart](docs/quickstart.md)
- [By Role](docs/by-role.md)
- [Glossary](docs/glossary.md)
- [Checklists](docs/checklists.md)
- [Core Hardening](docs/core-hardening.md)
- [Access & Authentication](docs/access-authentication.md)
- [Plugins, Themes & Supply Chain](docs/plugins-themes-supply-chain.md)
- [Hosting, Server & Network](docs/hosting-server-network.md)
- [Backups & Recovery](docs/backups-recovery.md)
- [Monitoring & Incident Response](docs/monitoring-incident-response.md)
- [Developer Workflow & Deployment](docs/developer-workflow-deployment.md)
- [Tools & References](docs/tools-references.md)
- [Hacked-Site Triage](docs/hacked-site-triage.md)

## How To Read This Repo

Most recommendations use the same pattern:

- **Minimum**: the basic version most sites should do
- **Better**: the stronger setup for sites with moderate effort available
- **Advanced**: the more mature control for higher-risk or more complex environments
- **How to verify**: a simple way to confirm the change is real

This structure is meant to help basic users take action quickly without blocking advanced users from going deeper.

## Contributing

To improve the repo, read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md). Keep changes practical, source-backed, and easy to understand for a non-expert reader.

## License

[MIT](LICENSE)
