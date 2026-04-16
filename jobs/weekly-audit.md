# Weekly Audit Job

Recurring health check. Runs `modes/audit.md` against the target repo, then **compares to the previous week's report** to surface regressions.

## Schedule

Default: every Monday at 09:00 local time. Configurable in `config.yml` under `jobs.weekly-audit.schedule`.

## Steps

1. Run `modes/audit.md` against `TARGET_REPO`. This writes `reports/audit-<today>.md`.
2. Find the most recent prior audit report in `reports/` (file with date before today matching `audit-*.md`).
3. If a prior report exists, produce a **diff summary**:
   - Which dimension scores changed (up or down)
   - Which findings are new
   - Which prior findings are resolved
4. Append the diff summary to today's report under a `## Week-over-week changes` section.
5. If the overall grade dropped by one or more letters, flag it at the top of the report as a **regression**.

## Output

- Updated `reports/audit-<today>.md` with week-over-week section.
- A short chat summary: grade, delta from last week, biggest regression (if any).

## Why this job matters

Repos decay silently. One-off audits catch a snapshot; weekly audits reveal **trends**. A B that drifts to a D over six weeks is a more actionable signal than a single D reading.
