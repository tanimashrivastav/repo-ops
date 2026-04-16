# Cleanup Mode

Scan a target repository for clutter — dead code, stale branches, large tracked files, build artifacts, and unnecessary files. Propose removal with evidence. Follows **propose-then-apply**.

## Inputs

- `TARGET_REPO`: path to the repository. Resolve per `CLAUDE.md`.

## Pre-checks

1. `TARGET_REPO` exists and contains `.git/`.
2. `TARGET_REPO` is not the repo-ops directory itself.

---

## What cleanup looks for

### 1. Build artifacts and generated files

Scan for files that should not be tracked:

- `node_modules/`, `vendor/`, `__pycache__/`, `.pyc` files
- `dist/`, `build/`, `out/`, `.next/`, `.nuxt/`
- `.egg-info/`, `*.egg`, `*.whl`
- `target/` (Rust/Java)
- Coverage reports: `coverage/`, `.coverage`, `htmlcov/`
- Editor/IDE: `.idea/`, `.vscode/` (unless project config), `*.swp`, `*.swo`
- OS files: `.DS_Store`, `Thumbs.db`, `desktop.ini`

Check these against `.gitignore`. If tracked but should be ignored, flag them.

### 2. Large tracked files

Run:
```
git ls-files | xargs -I{} du -k "{}" 2>/dev/null | sort -rn | head -30
```

Flag files by severity:
- **Critical (>10 MB)**: almost certainly shouldn't be tracked. Propose removal + `.gitignore` entry.
- **Warning (1–10 MB)**: may be intentional (images, fixtures). Ask user.
- **Info (<1 MB)**: only mention if binary and unexpected.

For critical files, suggest `git rm --cached` (removes from tracking without deleting the local file) and adding to `.gitignore`.

### 3. Dead code files

Look for source files with **no inbound references**:

1. List all source files by extension (`.py`, `.js`, `.ts`, `.go`, `.rs`, `.rb`, etc.).
2. For each file, extract its module/export name.
3. Grep the rest of the codebase for imports or references to that name.
4. Files with zero references are candidates.

**Be conservative.** False positives are worse than false negatives here. Mark as "likely dead" not "definitely dead" and always ask before removing. Skip:
- Entry points (`main.py`, `index.js`, `main.go`, files referenced in `package.json` scripts, etc.)
- Config files
- Test files (they reference source, not the other way around)
- Files that match patterns in CI/CD configs

### 4. Stale branches

Run:
```
git for-each-ref --format='%(refname:short)|%(committerdate:iso)|%(authorname)|%(upstream:trackshort)' refs/heads
```

Classify each branch:
- **Merged**: fully merged into default branch. Safe to delete.
- **Stale unmerged**: no commits in 90+ days, has unmerged work. Flag for review.
- **Gone**: tracks a remote that no longer exists. Safe to delete locally.
- **Active**: skip.

Never touch branches listed in `config.yml` `protected_branches`.

### 5. Duplicate and near-duplicate files

Check for:
- Files with identical content (compare hashes): `git ls-files | xargs md5 | sort`
- Files with very similar names that might be copies (`utils.js` + `utils.old.js`, `config.bak`)

Flag duplicates but don't auto-propose deletion — the user knows which is canonical.

### 6. Empty directories and placeholder files

After other cleanup, check for directories that would become empty. Git doesn't track empty dirs, so if they contain only a `.gitkeep` or similar and nothing else, flag them.

---

## Presenting the proposal

Group findings by category and severity:

```
Cleanup proposal for <repo-name>

Critical (should fix):
  ✗ node_modules/ tracked (4,382 files, 312 MB) → git rm --cached + add to .gitignore
  ✗ data/model.h5 tracked (47 MB) → git rm --cached + add to .gitignore

Stale branches:
  ✗ feature/old-login (merged, last commit 2025-06-12) → delete
  ✗ wip/experiment (gone — remote deleted) → delete local
  ? hotfix/retry-logic (unmerged, last commit 2025-08-30, 3 commits) → review

Likely dead code:
  ? src/helpers/legacy_auth.py — no imports found (0 references)
  ? src/utils/old_format.py — no imports found (0 references)

Duplicates:
  ? config.json and config.json.bak — identical content

Warnings:
  ⚠ .DS_Store tracked — add to .gitignore
  ⚠ coverage/ tracked — add to .gitignore

Total: N items (X critical, Y review, Z warnings)
Apply all critical? Review others individually? Skip?
```

---

## Applying changes

On approval, execute in this order:

1. Add entries to `.gitignore` first (so re-adding is prevented).
2. Run `git rm --cached <file>` for files to untrack (keeps local copy).
3. Run `git branch -d <branch>` for merged/gone branches.
4. For unmerged branches the user approved: `git branch -D <branch>`.
5. Stage `.gitignore` changes.
6. **Do not commit.** Let the user review staging and commit via `/commit` or manually.

For dead code files the user confirms: `git rm <file>` (fully removes).

---

## Output

Write to `reports/cleanup-<YYYY-MM-DD>.md` with:
- Full proposal as shown above
- What was applied vs. skipped
- Disk space recovered (approximate, from large file removal)
- Remaining items the user deferred

Summarize to the user in 2–3 lines: items found, items fixed, biggest win.
