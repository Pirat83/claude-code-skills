# Claude Code Skills

Reusable, production-tested skills for [Claude Code](https://claude.ai/code) — Anthropic's CLI coding agent. Each skill adds a visual feedback loop or structured workflow that Claude Code can't do out of the box.

**Core idea:** Claude Code is multimodal. It can render output to PNG or take screenshots, then `Read` the image back to review its own work. These skills formalize that into structured verify-and-iterate workflows.

## Quick Start

Copy any skill directory into your project's `.claude/skills/`:

```bash
# Clone the repo
git clone https://github.com/Pirat83/claude-code-skills.git

# Copy the skill you want
cp -r claude-code-skills/matplotlib-render-review/ /path/to/your/project/.claude/skills/
```

That's it. Claude Code auto-discovers skills in `.claude/skills/`.

## Skills

| Skill | Description | Use case |
|-------|-------------|----------|
| [`matplotlib-render-review`](matplotlib-render-review/) | Render charts to PNG, read back with vision, iterate | Any matplotlib visualization work |
| [`gws-sheets-verify`](gws-sheets-verify/) | Screenshot Google Sheets via Playwright, verify visually | Google Sheets automation (sorting, formatting, borders) |
| [`tune-up`](tune-up/) | Twelve-phase audit of your Claude Code setup | Permissions bloat, stale agents, skill quality |
| [`stack-it`](stack-it/) | Keep a stack of paused work (plans, progress, loose ends) and resume it in a later conversation | Pausing a task to handle an interruption |
| [`dependency-migration-triage`](dependency-migration-triage/) | Triage Renovate/Dependabot bumps so merges are safe and the dependency tree stays small and healthy; recommends the release level | Merging bot PRs without merging blindly |

## Features

- **Visual feedback loops** — Claude Code generates output, sees it, and iterates. No more blind code generation.
- **Structured self-review checklists** — each skill includes domain-specific items to check (chart readability, spreadsheet data integrity, permission hygiene).
- **Render-Review-Refine pattern** — max 3 cycles, then report to user. Prevents infinite loops.
- **Multimodal `Read` tool** — Claude Code can read PNG/JPEG files natively. These skills leverage that for visual verification.

## Detailed Installation

### matplotlib-render-review

Adds a render-review-refine workflow for matplotlib charts. After generating chart code, Claude renders it to PNG, reads the image back, and checks layout, data correctness, colors, and axes.

```bash
cp -r matplotlib-render-review/ /path/to/project/.claude/skills/
```

**Requirements:** Python with matplotlib, Poetry (for `poetry run`)

**How it works:**
1. Claude writes chart code as a standalone `.py` script
2. Executes via the included `render_review.py` harness
3. Reads the rendered PNG with the multimodal `Read` tool
4. Applies a self-review checklist (layout, data, colors, axes)
5. Iterates up to 2 more times if issues found

### gws-sheets-verify

Adds a visual feedback loop for Google Sheets operations. After any write (sort, format, insert rows), Claude takes a Playwright screenshot and verifies the result.

```bash
cp -r gws-sheets-verify/ /path/to/project/.claude/skills/
```

**Requirements:** [Playwright MCP server](https://github.com/anthropics/claude-code/tree/main/plugins/playwright), Google Sheets API access, browser authenticated with Google

**How it works:**
1. Claude executes a Sheets API command
2. Opens the spreadsheet in Playwright, takes a screenshot
3. Reads the screenshot, checks data integrity, sort order, borders
4. Fixes and re-verifies if issues found

**Key rules enforced:**
- Sort entire rows, never individual columns
- Use `copyPaste PASTE_FORMAT` for borders (not `updateBorders`)
- Always verify the last data row after bulk operations

### tune-up

Audits your Claude Code workflow in twelve phases: drift setup, permissions, agents, skills, plugins, MCP servers, hooks, rules, CLAUDE.md/coordinators/notification sinks, summary, apply, and a post-apply quality gate. Each phase has concrete commands and structured output templates.

```bash
cp -r tune-up/ ~/.claude/skills/  # Install globally
# or
cp -r tune-up/ /path/to/project/.claude/skills/  # Install per-project
```

**Requirements:** None beyond Claude Code itself

**How it works:**
1. Loads the project's last snapshot and reports what changed since, locally and upstream (`--offline` skips the network)
2. Audits permissions, agents, skills, plugins, MCP servers, hooks, rules and CLAUDE.md
3. Presents a severity-ranked summary
4. Applies only the fixes you approve and saves the new snapshot
5. Validates the applied diff with read-only quality skills

### dependency-migration-triage

Goal: triage each bump safely and keep the dependency tree as small and healthy as possible. Triages Renovate and Dependabot version-bump PRs on evidence rather than a green check: the real changelog, the source diff between the two tags, the repo's actual usage, the tree delta of the bump (every transitive that moved, with all its parents), which bot can see which dependency, and proof that the checks ran the new version at all. Where a review bot has rated the bump's effort and risk, the higher of the two decides how deep it checks and it reads only what the review left unread; without a current rating it does everything. Ends with a recorded level of check, the semver level for your own release (where the repo uses release-please), and bringing the local environment in line after the merge. Covers Python (uv/Poetry/pip/conda), npm, Helm under Flux, Kustomize, container images, GitHub Actions, Ansible and stateful components, and handles batches and one shared change fanned out as many PRs.

```bash
cp -r dependency-migration-triage/ ~/.claude/skills/
```

**Requirements:** `gh` CLI authenticated; ecosystem tools as needed (`helm` or `podman`, `uv`, `npm`)

**How it works:**
1. Takes the level of check from the review bot's rating of the bump, or runs every phase when there is no current one (or groups a batch — see `references/batches.md`)
2. Finds what the bot's PR does not show (stale files, invisible pins, holds); it also reads the upstream parts the review left unread, or without a current rating the whole changelog range and the source diff between the tags
3. Maps changes to real usage sites and co-declared values (checksums, version files), then computes the tree delta of the bump
4. Classifies interface vs behavioural changes, and checks whether existing gates actually exercised the new version
5. Fixes what is fixable on the bot's branch, with a regression test when there is a real finding
6. Reports on the PR with evidence tiers, the level of check and the release level, then returns after the merge to settle what could not be verified before it and to bring the local environment in line

Evals live in `dependency-migration-triage/evals/evals.json` (no-post cases).

## Contributing

To add a new skill:

1. Create a directory with a descriptive name (e.g., `docker-compose-verify/`)
2. Add a `SKILL.md` with [Claude Code skill frontmatter](https://docs.anthropic.com/en/docs/claude-code/skills)
3. Include a self-review checklist specific to your domain
4. Test it in a real project
5. Open a PR

## License

MIT
