# Audit Mode

Scan a target repository and produce a **health report**. This mode runs in two phases: **understand** the repo first, then **score** it. Read-only — it never modifies the target repo.

## Inputs

- `TARGET_REPO`: path to the repository being audited. Resolve per `CLAUDE.md`.

## Pre-checks

Before starting, confirm:

1. `TARGET_REPO` exists and contains `.git/`.
2. `TARGET_REPO` is not the repo-ops directory itself.

If either check fails, stop and ask the user.

---

## Phase 1 — Understand the repo

Before scoring anything, form a mental model of what the project actually is. This phase is interpretive, not mechanical.

### Steps

1. Read the README (all of it, not just the top).
2. Read the dependency manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, etc.) to see what the project depends on and what it exposes.
3. List top-level files and directories. Look for signal: `src/`, `cmd/`, `app/`, `lib/`, `api/`, `web/`, entry points like `main.py`, `index.js`, `main.go`.
4. Skim 2–3 of the most likely "entry point" files to see what the code actually does.
5. Check `git log --oneline -20` to see what recent work looks like.

### Output of Phase 1

Write a 2–4 sentence **project summary**:

> *"This repo is `<name>`. It is a `<project type — CLI tool / web app / library / framework / data pipeline / etc.>` that `<does what>` for `<who>`. The main entry point is `<path>` and it is built in `<language/stack>`."*

**Record your confidence.** If you cannot produce this summary from the repo alone (without asking the user), that is a major finding and feeds directly into the "Clarity of purpose" score below.

Include the summary at the top of the report. The rest of the audit scores are interpreted **in the context of this summary** — e.g., structure is judged against the detected project type, not a universal template.

---

## Phase 2 — Score

Score each dimension 0–10. Total out of 100. Collect evidence (file paths, examples) for every score.

### 1. Clarity of purpose *(new)*
Can a newcomer tell what this project is from the repo alone?
- **10**: Purpose is obvious within 30 seconds. README opens with a clear one-liner; repo name matches; code structure reinforces it.
- **5**: Purpose is inferrable but takes digging. README buries the "what" or conflates it with the "how".
- **0**: You couldn't confidently write the Phase 1 summary without guessing.

### 2. README quality *(upgraded — semantic, not just presence)*
Does the README actually communicate the project to a new reader?
Check for: **What is this? Why does it exist? How do I install it? How do I run it? How do I contribute? What's the license?**
- **10**: All six questions answered clearly. Examples included. No broken commands or stale instructions.
- **5**: Exists and covers 2–3 questions. Missing install, contribution, or license info. Examples may be stale.
- **0**: No README, or README is the default template / a single line / clearly not written for a reader.

If the README references commands or file paths, **spot-check** that they still exist. A README that lies is worse than no README.

### 3. Structure fit *(new — judged in context of Phase 1)*
Does the folder layout match the conventions of the detected project type?
- **10**: Layout is idiomatic for this kind of project (e.g. a Python package has `src/<pkg>/`, a Go CLI has `cmd/`, a Django app has `apps/` + `templates/`).
- **5**: Mostly sensible but has oddities: misplaced config, tests scattered, mixed concerns in one folder.
- **0**: Flat dump of files, unclear ownership, or structure actively contradicts the project type.

If the project type is too unusual to have a convention, note that and score based on *internal* consistency instead.

### 4. .gitignore
- **10**: Exists and is appropriate for the stack (e.g. `node_modules` for Node, `__pycache__` for Python).
- **5**: Exists but misses obvious entries.
- **0**: Missing, or build artifacts / `.env` are tracked.

### 5. Commit quality (last 20 commits)
Run `git log -20 --pretty=format:"%s"` in `TARGET_REPO`.
- **10**: Most commits follow a clear convention (conventional commits, or consistently descriptive).
- **5**: Mixed — some descriptive, some lazy ("fix", "wip", "update").
- **0**: Majority are single-word or meaningless.

### 6. Secrets hygiene
Grep tracked files for common patterns: `API_KEY`, `SECRET`, `PASSWORD`, `BEGIN RSA PRIVATE KEY`, tokens matching `sk-`, `ghp_`, `AKIA`, plus any tracked `.env` files.
- **10**: No matches. `.env` is gitignored.
- **5**: Suspicious strings that may be placeholders.
- **0**: Real-looking secrets in tracked files.

**Flag any hit prominently** — this is the most important dimension.

### 7. Tests present
- **10**: Test directory exists (`tests/`, `test/`, `__tests__/`, `*_test.go`, `*.test.ts`) with non-trivial content.
- **5**: Test directory exists but is nearly empty.
- **0**: No test files.

### 8. Large/binary files
Run `git ls-files | xargs -I{} du -k "{}" 2>/dev/null | sort -rn | head -20`.
- **10**: Nothing over 1 MB tracked.
- **5**: A few files 1–10 MB (likely intentional).
- **0**: Files >10 MB tracked, or large binaries that belong in LFS / should be gitignored.

### 9. Branch hygiene
Run `git for-each-ref --format='%(refname:short) %(committerdate:iso)' refs/heads` and find branches with no activity in 90+ days.
- **10**: No stale branches.
- **5**: 1–3 stale branches.
- **0**: Many stale branches or unmerged experiments.

### 10. Dependency manifest
- **10**: Present with a lockfile.
- **5**: Manifest present, no lockfile.
- **0**: No manifest.

---

## Letter grade

Sum of 10 dimensions (max 100):

- **A**: 90–100
- **B**: 80–89
- **C**: 70–79
- **D**: 60–69
- **F**: 0–59

## Output

Write to `reports/audit-<YYYY-MM-DD>.md` in the repo-ops directory. Structure:

```markdown
# Audit Report — <target repo name>

**Target:** <absolute path>
**Date:** <YYYY-MM-DD>
**Overall:** <letter grade> (<sum>/100)

## Project summary (Phase 1)

<2–4 sentences from Phase 1. If confidence was low, say so.>

## Scores (Phase 2)

| Dimension | Score | Notes |
|---|---|---|
| Clarity of purpose | X/10 | ... |
| README quality | X/10 | ... |
| Structure fit | X/10 | ... |
| .gitignore | X/10 | ... |
| Commit quality | X/10 | ... |
| Secrets hygiene | X/10 | ... |
| Tests | X/10 | ... |
| Large files | X/10 | ... |
| Branch hygiene | X/10 | ... |
| Dependency manifest | X/10 | ... |

## Findings

<For each dimension under 8, a short paragraph with evidence. Cite paths with line numbers where applicable.>

## Recommended next actions

<Ordered list, most impactful first. Each item should name the mode to run: "Run /readme to rewrite the README" or "Run /structure to reorganize misplaced config".>
```

## After writing the report

Summarize back to the user in 3–5 lines: project summary, grade, biggest issue, recommended next mode. Don't repeat the full report in chat — point the user at the file.
