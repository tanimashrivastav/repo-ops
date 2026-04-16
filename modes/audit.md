# Audit Mode

Scan a target repository and produce a **health report** scoring it across eight dimensions. This mode is **read-only** — it never modifies the target repo.

## Inputs

- `TARGET_REPO`: path to the repository being audited. Resolve per `CLAUDE.md`.

## Pre-checks

Before scoring, confirm:

1. `TARGET_REPO` exists and contains `.git/`.
2. `TARGET_REPO` is not the repo-ops directory itself.

If either check fails, stop and ask the user.

## Scoring dimensions

Score each dimension 0–10. Collect evidence (file paths, counts, examples) for each score so the report is verifiable.

### 1. README
- **10**: README exists, explains what the project is, how to install, how to run, and has a license reference.
- **5**: README exists but is missing install or run instructions.
- **0**: No README, or README is the default template/placeholder.

### 2. .gitignore
- **10**: `.gitignore` exists and is appropriate for the detected project type (Python, Node, Go, etc.).
- **5**: Exists but misses obvious entries (e.g. `node_modules`, `__pycache__`, `.env`).
- **0**: Missing entirely, or build artifacts are checked in.

### 3. Commit quality (last 20 commits)
Run `git log -20 --pretty=format:"%s"` in `TARGET_REPO`. Score based on:
- **10**: Most commits follow a clear convention (conventional commits, or consistently descriptive).
- **5**: Mixed — some descriptive, some lazy ("fix", "wip", "update").
- **0**: Majority are single-word or meaningless.

### 4. Secrets hygiene
Grep the repo for common secret patterns: `API_KEY`, `SECRET`, `PASSWORD`, `BEGIN RSA PRIVATE KEY`, `.env` files tracked by git, tokens matching `sk-`, `ghp_`, `AKIA`, etc.
- **10**: No matches in tracked files. `.env` is gitignored.
- **5**: Suspicious strings in tracked files that may be placeholders.
- **0**: Real-looking secrets in tracked files or in git history.

Flag any hit prominently — this is the most important dimension.

### 5. Tests present
- **10**: Test directory exists (`tests/`, `test/`, `__tests__/`, `*_test.go`, `*.test.ts`, etc.) with non-trivial files.
- **5**: Test directory exists but is empty or nearly so.
- **0**: No test files at all.

### 6. Large/binary files
Run `git ls-files | xargs -I{} du -k "{}" 2>/dev/null | sort -rn | head -20` to find largest tracked files.
- **10**: Nothing over 1 MB tracked.
- **5**: A few files between 1–10 MB (likely intentional — images, fixtures).
- **0**: Files over 10 MB tracked, or binaries that should be in Git LFS / gitignored.

### 7. Branch hygiene
Run `git for-each-ref --format='%(refname:short) %(committerdate:iso)' refs/heads` and find branches with no commits in the last 90 days.
- **10**: No stale branches, or only `main`/`master`.
- **5**: 1–3 stale branches.
- **0**: Many stale branches, or merged branches that were never cleaned up.

### 8. Dependency manifest
Check for a dependency file appropriate to the project: `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, etc.
- **10**: Present, with a lockfile if applicable.
- **5**: Manifest present but no lockfile.
- **0**: No manifest at all, or dependencies managed ad-hoc.

## Letter grade

Sum the 8 scores (max 80) and assign:

- **A**: 72–80
- **B**: 64–71
- **C**: 56–63
- **D**: 48–55
- **F**: 0–47

## Output

Write the report to `reports/audit-<YYYY-MM-DD>.md` in the repo-ops directory. Use this structure:

```markdown
# Audit Report — <target repo name>

**Target:** <absolute path to TARGET_REPO>
**Date:** <YYYY-MM-DD>
**Overall:** <letter grade> (<sum>/80)

## Scores

| Dimension | Score | Notes |
|---|---|---|
| README | X/10 | <one-line note> |
| .gitignore | X/10 | ... |
| Commit quality | X/10 | ... |
| Secrets hygiene | X/10 | ... |
| Tests | X/10 | ... |
| Large files | X/10 | ... |
| Branch hygiene | X/10 | ... |
| Dependency manifest | X/10 | ... |

## Findings

<For each dimension that scored under 8, a short paragraph with evidence — file paths, counts, examples. Cite as path:line where applicable.>

## Recommended next actions

<Ordered list, most impactful first. Each item should name the mode to run: e.g. "Run /readme to generate a proper README" or "Run /cleanup to remove the 3 stale branches".>
```

## After writing the report

Summarize the report back to the user in 3–5 lines: grade, biggest issue, recommended next mode. Don't repeat the full report in chat — point the user at the file.
