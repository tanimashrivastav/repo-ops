# Daily Commit Nudge Job

End-of-day check for uncommitted work. If the target repo has unstaged or staged-but-uncommitted changes, propose a logical commit breakdown.

## Schedule

Default: every day at 18:00 local time. Configurable in `config.yml` under `jobs.daily-commit-nudge.schedule`.

## Steps

1. Run `git status --porcelain` in `TARGET_REPO`.
2. If the output is empty, exit silently — no nudge needed.
3. If changes exist, run `git diff` (and `git diff --staged`) and group the changes into **coherent commit units**. A commit unit is a set of changes that belong together semantically (same feature, same fix, same refactor).
4. For each unit, draft a commit message following the convention detected in `git log` (or conventional commits if no pattern is detected).
5. Present the proposal to the user:

   ```
   You have N uncommitted changes. I'd split them into M commits:

   1. <message> — <files>
   2. <message> — <files>
   ...

   Apply? [y/n/edit]
   ```

6. **Do not commit automatically.** Wait for explicit approval per the propose-then-apply policy in `CLAUDE.md`.

## Edge cases

- **Merge in progress** (`git status` shows `MERGING`): skip the nudge entirely — user is mid-operation.
- **Rebase in progress**: same, skip.
- **Detached HEAD**: warn the user and skip.
- **Single trivial change** (e.g. one-line tweak): propose one commit, don't try to split.

## Why this job matters

Regular commits come from habit, not willpower. A daily nudge at a consistent time builds the habit without being annoying. The "propose-then-apply" flow means the user stays in control while the cognitive load of "what should this commit be?" is handled for them.
