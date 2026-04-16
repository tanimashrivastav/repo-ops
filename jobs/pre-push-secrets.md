# Pre-Push Secret Scan Job

Blocks `git push` if new secrets are detected in commits about to be pushed. Runs as a git hook, **not** on a schedule.

## Trigger

Git `pre-push` hook in the target repo. Install via:

```
repo-ops install-hook pre-push-secrets <TARGET_REPO>
```

(The installer copies a small shell script to `TARGET_REPO/.git/hooks/pre-push` that invokes this job.)

## Steps

1. Determine the commit range being pushed: from the current remote tip to the local tip (`git rev-list <remote>..<local>`).
2. For each commit in range, get the diff (`git show --format= <sha>`).
3. Scan the diffs for secret patterns:
   - Token prefixes: `sk-`, `ghp_`, `gho_`, `github_pat_`, `AKIA`, `ASIA`, `xoxb-`, `xoxp-`
   - Key headers: `-----BEGIN RSA PRIVATE KEY-----`, `-----BEGIN OPENSSH PRIVATE KEY-----`, `-----BEGIN PGP PRIVATE KEY-----`
   - Suspicious assignments: `API_KEY\s*=\s*["'][^"']{8,}`, `PASSWORD\s*=\s*["'][^"']{6,}`, `SECRET\s*=\s*["'][^"']{8,}`
   - Tracked `.env` files
4. If any match is found, **exit with code 1** (blocks the push) and print:

   ```
   repo-ops: blocked push — possible secret in commit <sha>
     file: <path>:<line>
     match: <redacted snippet>
   Fix with: git reset HEAD~ and rewrite the commit without the secret.
   Or override (dangerous) with: git push --no-verify
   ```

5. If no match, exit 0 and let the push proceed.

## Important

- **Never log the matched value** — redact to first 4 chars + `...` + last 2 chars.
- If the match looks like a placeholder (`your-api-key-here`, `xxxxx`, `CHANGEME`), still warn but allow the push with a yellow message rather than blocking.
- The hook must be fast (<2s for typical pushes). Use `git log --all -S<pattern>` only for scheduled jobs, not hooks.

## Why this job matters

Once a secret is pushed to a shared remote, it is effectively leaked — even if force-pushed later, clones and caches retain it. The only safe secret is one that never left your machine.
