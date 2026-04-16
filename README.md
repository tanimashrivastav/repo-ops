# repo-ops

An agentic workflow built on [Claude Code](https://docs.claude.com/en/docs/claude-code) that helps developers keep their repositories clean, well-structured, and properly committed.

Point it at any repo. It audits, proposes fixes, and applies them with your approval.

---

## Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code) (CLI or IDE extension)
- `git`
- [`gh` CLI](https://cli.github.com/) (authenticated via `gh auth login`) — needed for cloning private repos and creating PRs

## Getting started

```bash
# 1. Clone repo-ops
gh repo clone tanimashrivastav/repo-ops
cd repo-ops

# 2. Open Claude Code
claude

# 3. Audit a repo (local path or GitHub URL)
/audit ~/code/my-project
/audit https://github.com/owner/repo
```

On first run with a URL, repo-ops will ask where to clone target repos and save the answer to `config.yml`.

## Modes

Modes are on-demand operations you invoke directly.

| Mode | What it does |
|---|---|
| `/audit` | Two-phase health check: understand the repo's purpose, then score it across 10 dimensions (clarity, README, structure, .gitignore, commits, secrets, tests, large files, branches, dependencies). Outputs a letter grade A–F. |
| `/structure` | Detect project type, compare layout to idiomatic conventions, propose missing files (.gitignore, LICENSE, folders), fix misplaced files. |
| `/cleanup` | Find and remove build artifacts, large tracked files, dead code, stale branches, duplicates. Categorizes by severity. |
| `/commit` | Analyze uncommitted changes, group into logical commit units, draft meaningful messages following the repo's commit convention. |
| `/readme` | Read the codebase and generate (or rewrite) a README that accurately reflects what the code does. Verifies every command it writes. |

## Default jobs

Jobs are recurring or event-triggered operations configured in `config.yml`.

| Job | Frequency | What it does |
|---|---|---|
| Weekly audit | Every Monday | Runs `/audit` and diffs against last week's report to surface regressions |
| Daily commit nudge | Every evening | Checks for uncommitted work and proposes logical commit groupings |
| Pre-push secret scan | On `git push` | Blocks pushes containing likely API keys, tokens, or credentials |
| Monthly stale branch sweep | First of month | Finds branches inactive for 90+ days and proposes cleanup |

All jobs follow **propose-then-apply** — nothing is changed without your explicit approval.

## Configuration

Edit `config.yml` to customize:

```yaml
target: "."                                    # Default target repo
clone_root: "~/Projects/repo-ops-targets/"     # Where to clone remote URLs
jobs:
  weekly-audit:        { enabled: true }
  daily-commit-nudge:  { enabled: true }
  pre-push-secrets:    { enabled: true }
  monthly-stale-branches: { enabled: true, stale_days: 90 }
```

Additional opt-in jobs (README drift, TODO aging, dependency freshness, dead code, large file scan, secret history scan) can be enabled by uncommenting them in `config.yml`.

## How it works

repo-ops is not a traditional CLI tool — it's a set of structured prompts that Claude Code executes. Each mode (`modes/*.md`) and job (`jobs/*.md`) is a self-contained prompt defining what to check, how to score, and what to propose.

The safety model is **propose-then-apply**: every change is shown as a diff or plan before anything is modified. Destructive operations (force-push, branch deletion, history rewrite) require explicit, in-the-moment consent.

Reports are written to `reports/` for durable reference.

## Project structure

```
repo-ops/
├── CLAUDE.md          # System prompt — routing, safety rules, config
├── config.yml         # User preferences and job toggles
├── modes/
│   ├── audit.md       # Two-phase repo health audit
│   └── structure.md   # Project layout detection and enforcement
├── jobs/
│   ├── weekly-audit.md
│   ├── daily-commit-nudge.md
│   ├── pre-push-secrets.md
│   └── monthly-stale-branches.md
└── reports/           # Generated audit and operation reports
```

## License

MIT
