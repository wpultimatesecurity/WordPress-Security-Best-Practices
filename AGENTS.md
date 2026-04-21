# Repository Guidelines

## Project Structure & Module Organization

This repository is documentation-first. `README.md` is the main entry point and should stay useful on its own. Topic-specific guidance lives in `docs/`:

- `quickstart.md`
- `by-role.md`
- `glossary.md`
- `checklists.md`
- `core-hardening.md`
- `access-authentication.md`
- `plugins-themes-supply-chain.md`
- `hosting-server-network.md`
- `backups-recovery.md`
- `monitoring-incident-response.md`
- `developer-workflow-deployment.md`
- `tools-references.md`
- `hacked-site-triage.md`

Community and policy files live at the repo root (`CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`). GitHub templates are under `.github/`.

## Build, Test, and Development Commands

There is no build system or automated test suite in this repository. Use lightweight checks before opening a PR:

- `git diff --check` verifies there is no trailing whitespace or malformed patch output.
- `rg -n "TODO|FIXME" README.md docs .github` finds unfinished placeholders.
- `sed -n '1,200p' README.md` or `sed -n '1,200p' docs/<file>.md` previews rendered section flow in the terminal.

If you have a local Markdown linter, run it, but no repo-managed linter is currently required.

## Coding Style & Naming Conventions

Write in clear, direct Markdown with short sections and scannable bullets. Use sentence case for prose and concise heading names. Keep filenames lowercase with hyphens, matching the existing pattern in `docs/`. Prefer practical wording over marketing language, and structure guidance so basic users can act first and advanced users can keep reading.

## Testing Guidelines

Testing here means content verification:

- check internal links and referenced paths
- confirm new guidance fits the existing section pattern
- preserve the beginner-to-advanced flow used in the current guides
- verify commands are safe, realistic, and clearly scoped
- review for duplicated or contradictory advice across docs

## Commit & Pull Request Guidelines

Current Git history is minimal (`Initial commit`), so use short, imperative commit messages such as `Add backup recovery checklist` or `Refine access authentication guidance`.

PRs should include:

- a brief summary of what changed
- the reason for the change
- supporting references for security guidance
- any affected files or sections

Keep PRs focused. For large restructures, open an issue first.
