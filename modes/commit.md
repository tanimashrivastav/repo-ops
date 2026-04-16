# Commit Mode

Analyze uncommitted changes in a target repository, group them into logical commit units, draft meaningful messages, and apply them with user approval. Follows **propose-then-apply**.

## Inputs

- `TARGET_REPO`: path to the repository. Resolve per `CLAUDE.md`.

## Pre-checks

1. `TARGET_REPO` exists and contains `.git/`.
2. `TARGET_REPO` is not the repo-ops directory itself.
3. There are uncommitted changes (`git status --porcelain` is non-empty). If clean, tell the user and exit.
4. No merge, rebase, or cherry-pick is in progress. If one is, warn and exit — don't interfere with in-flight operations.

---

## Phase 1 — Understand what changed

1. Run `git status --porcelain` to see all changed, staged, and untracked files.
2. Run `git diff` (unstaged) and `git diff --staged` (staged) to see the actual changes.
3. Run `git log --oneline -10` to detect the project's existing commit message convention:
   - **Conventional commits**: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, etc.
   - **Descriptive**: full sentences like "Add retry logic to API client"
   - **No pattern**: mixed styles or mostly lazy messages
4. Skim the changed files to understand the semantic intent — what feature, fix, or refactor do these changes represent?

---

## Phase 2 — Group into commit units

A **commit unit** is a set of changes that belong together — they represent one logical action. Good commit units:

- Can be described in a single sentence
- Could be reverted independently without breaking other changes
- Touch related files (same feature, same module, same concern)

### Grouping rules

1. **Already-staged changes** are treated as the user's first intended commit unit. Respect their staging — don't re-sort staged files unless they explicitly ask.
2. For unstaged changes, group by semantic relationship:
   - Same feature or bug fix → one unit
   - Refactoring that spans multiple files but serves one purpose → one unit
   - Unrelated changes (e.g. a typo fix + a new feature) → separate units
3. New untracked files go with the unit they relate to (a new test file goes with the feature it tests).
4. Config or dependency changes go in their own unit unless they're directly required by a feature in another unit.
5. If everything is one cohesive change, propose one commit. Don't split artificially.

### What NOT to do

- Don't create a separate commit for every file.
- Don't group by file type ("all .py files in one commit").
- Don't mix unrelated fixes into a single "various fixes" commit.
- Don't split a feature from its tests — they're one unit.

---

## Phase 3 — Draft messages

For each commit unit, write a message following the detected convention (or conventional commits if no pattern exists).

### Message format

```
<type>: <short summary, imperative mood, max 72 chars>

<optional body — what and why, not how. Wrap at 72 chars.>
```

**Types** (conventional commits):
- `feat`: new feature or capability
- `fix`: bug fix
- `docs`: documentation only
- `refactor`: code change that neither fixes a bug nor adds a feature
- `test`: adding or updating tests
- `chore`: build, config, dependency, or tooling changes
- `style`: formatting, whitespace, semicolons (no logic change)

### Writing good summaries

- Use imperative mood: "add", "fix", "update", "remove" — not "added", "fixes", "updating"
- Focus on **why** over **what** when the what is obvious from the diff
- Be specific: "fix timeout in retry loop" not "fix bug"
- Don't reference issue numbers unless the user mentions them

### Examples

```
feat: add rate limiting to API client

Prevents hitting the upstream 429 limit during batch operations.
Configurable via RATE_LIMIT_RPS in .env (default: 10).
```

```
fix: handle null response in user lookup

The /users endpoint returns null (not 404) for deactivated accounts.
This caused a TypeError downstream in the profile renderer.
```

```
chore: update dependencies and regenerate lockfile
```

---

## Presenting the proposal

Show the plan clearly, with files listed per unit:

```
Proposed commits (3):

1. feat: add email verification flow
   Files: src/auth/verify.py, src/auth/templates/verify_email.html,
          tests/auth/test_verify.py
   +142 -3

2. fix: correct timezone handling in scheduler
   Files: src/jobs/scheduler.py
   +8 -4

3. chore: update .gitignore for coverage reports
   Files: .gitignore
   +2 -0

Apply all? [y / edit messages / reorder / pick individually / skip]
```

If the user picks "edit messages", let them modify each message before applying.
If they pick "reorder", let them change the commit sequence.
If they pick "pick individually", walk through each unit.

---

## Applying commits

On approval, for each unit in order:

1. Stage the files for that unit: `git add <files>`.
2. Commit with the approved message: `git commit -m "<message>"`.
3. Move to the next unit.

After all commits:
- Run `git log --oneline -N` (where N = number of new commits) to show the result.
- Run `git status` to confirm the working tree is clean (or show what remains).

If any commit fails (e.g. pre-commit hook), stop and report the failure. Do not skip hooks (`--no-verify`). Fix the issue or ask the user.

---

## Special cases

### Single file, single change
Don't over-engineer it. One commit, short message, done.

### Massive uncommitted changes (>20 files)
Warn the user that this many changes may need manual review. Propose groups but emphasize that you may have gotten the grouping wrong. Suggest they review each unit.

### Amending the last commit
Only if the user explicitly asks. Never amend pushed commits. Use `git commit --amend` only for the most recent local-only commit.

### Interactive staging (partial file commits)
If a single file has changes that belong to different commit units, note this and suggest using `git add -p` manually — don't try to automate partial staging as it's error-prone.

---

## Output

Write to `reports/commit-<YYYY-MM-DD>.md` with:
- Number of commits proposed vs. applied
- Each commit's hash, message, and files
- Any remaining uncommitted changes

Summarize to the user in 1–2 lines: how many commits created, what they cover.
