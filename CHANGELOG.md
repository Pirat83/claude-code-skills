# Changelog

## Unreleased

### Changed
- `dependency-migration-triage`: the level of check comes from the bump's effort and risk rating by a review bot (the higher of the two); the light/standard/deep table is gone. The rating counts only from the record right after the review's marker, on the pull request's current head; without one, or when the review was incomplete, every phase runs. Upstream parts the review left unread are read first and raise the level to High when they show more. The repo checks the review cannot make (coupled pins, the old-version search, the tree delta, proof that CI ran the new version, the check after the merge) run at every level.
- `dependency-migration-triage`: every rated bump still gets the checks no bot or review does (stale file, governing lockfile, bot visibility, held and late bumps).

### Removed
- `dependency-migration-triage`: identifying the bump and listing the open and pending updates (the bot's pull request and dashboard show them), and reading the release notes of a bump a review has read and rated.

### Added
- `dependency-migration-triage`: goal "triage each bump safely and keep the dependency tree as small and healthy as possible":
  - tree delta of every bump (lockfile diff, multi-parent transitives with the binding constraint, vulnerabilities on the new lock) and an optional tree note; `references/tree-health.md`, `references/scripts/{uvlockdiff.py,npmlockdiff.sh}`
  - bot visibility (Renovate / Dependabot / invisible to both), holds and labels; `references/bots.md`
  - semver release level for the user's own project and the release-please recipe; `references/releases.md`
  - local environment follows the merge; `references/local-env.md`, case study 8
  - recorded level of check for every merged PR; merge intent and alerts trigger the skill
  - Poetry, Kustomize, CRD and Ansible coverage in `references/ecosystems.md`
  - `evals/evals.json`: 12 no-post cases, plus trigger cases
- `dependency-migration-triage` (ea24e75): batches, bot mechanics, case studies 5-7

## v1.0.0 (2026-04-09)

### Added
- `matplotlib-render-review` — Render-Review-Refine workflow for matplotlib charts with visual feedback loop
- `gws-sheets-verify` — Playwright screenshot verification for Google Sheets operations
- `tune-up` — 6-phase Claude Code workflow audit with concrete commands and structured output
