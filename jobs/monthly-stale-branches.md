# Monthly Stale Branch Sweep Job

Finds branches with no activity beyond a threshold and proposes cleanup. Never deletes automatically.

## Schedule

Default: first of each month at 09:00 local time. Configurable in `config.yml` under `jobs.monthly-stale-branches.schedule`.

## Config

- `stale_days`: branches with no commits in this many days are considered stale. Default: 90.
- `protected_branches`: branches never flagged, regardless of age. Default: `[main, master, develop, release/*]`.

## Steps

1. Run `git fetch --prune` to sync with remote.
2. List all local and remote branches with their last commit date:
   ```
   git for-each-ref --format='%(refname:short)|%(committerdate:iso)|%(authorname)' refs/heads refs/remotes
   ```
3. Filter:
   - Exclude `protected_branches`
   - Keep only branches with last commit older than `stale_days`
4. For each stale branch, determine its status:
   - **Merged**: branch is fully merged into `main` (or configured default). Safe to delete.
   - **Unmerged**: has commits not present in `main`. Flag for review.
   - **Gone**: tracks a remote branch that no longer exists. Safe to delete locally.
5. Produce a proposal:

   ```
   Found N stale branches (>X days inactive):

   Merged (safe to delete):
     - feature/old-experiment (last: 2025-11-12, by Alice) — 42 commits merged
     - fix/typo-docs (last: 2025-09-03, by Bob)

   Unmerged (review before deleting):
     - wip/refactor-auth (last: 2025-08-20, by Alice) — 7 unmerged commits

   Gone (remote deleted):
     - feature/killed-idea (last: 2025-07-15)

   Delete all safe ones? Review unmerged? Skip?
   ```

6. Wait for explicit approval before deleting anything.
7. On approval, run `git branch -d <branch>` for merged/gone, or `git branch -D <branch>` only for ones the user has explicitly approved from the unmerged list.

## Hard rule

**Never delete a branch that exists only on a remote** (e.g. `origin/something` without a local counterpart). That requires `git push origin --delete`, which is destructive to shared state and requires separate, explicit consent per the `CLAUDE.md` policy.

## Output

Report written to `reports/stale-branches-<YYYY-MM-DD>.md` with the proposal and the user's decision.

## Why this job matters

Stale branches hide unfinished work, confuse new contributors about what's active, and slow down `git` operations in large repos. A monthly sweep surfaces them without being pushy.
