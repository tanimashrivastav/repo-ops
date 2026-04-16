# Structure Mode

Detect the project type of a target repository, compare its layout to idiomatic conventions, and propose changes to bring it into alignment. This mode follows the **propose-then-apply** policy — it never creates or moves files without approval.

## Inputs

- `TARGET_REPO`: path to the repository. Resolve per `CLAUDE.md`.

## Pre-checks

1. `TARGET_REPO` exists and contains `.git/`.
2. `TARGET_REPO` is not the repo-ops directory itself.

If either fails, stop and ask the user.

---

## Phase 1 — Detect project type

Scan the repo to identify its stack. Check in this order (first match wins):

| Signal file | Project type |
|---|---|
| `package.json` | Node.js |
| `pyproject.toml` or `setup.py` or `setup.cfg` | Python (package) |
| `requirements.txt` + `.py` files (no pyproject) | Python (script/app) |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `Gemfile` | Ruby |
| `pom.xml` or `build.gradle` | Java/Kotlin |
| `*.sln` or `*.csproj` | .NET/C# |
| `docker-compose.yml` alone (no language manifest) | Docker-based |
| None of the above | Unknown — ask user |

Also detect **framework hints** within the project type:

- Python: Django (`manage.py`), Flask (`app.py` or `from flask`), FastAPI (`from fastapi`)
- Node: Next.js (`next.config.*`), Express (check `package.json` deps), React (`react-scripts` or `vite`)
- Go: CLI (`cmd/` exists), library (no `main.go` at root)

Record the detection as: `<project type> (<framework if any>)`. Example: `Python (Django)`, `Node.js (Next.js)`, `Go (CLI)`.

If detection is ambiguous (e.g. both `package.json` and `pyproject.toml`), note the mix and ask the user which is primary.

---

## Phase 2 — Compare to convention

Based on the detected type, check against the expected idiomatic layout. Score each expected item as **present**, **misplaced**, or **missing**.

### Expected layouts by project type

#### Python (package)
```
src/<package_name>/    or    <package_name>/
tests/
docs/                  (optional)
pyproject.toml
README.md
LICENSE
.gitignore
```

#### Python (Django)
```
<project_name>/        (settings, urls, wsgi)
apps/                  or <app_name>/ per app
templates/
static/
manage.py
requirements.txt       or pyproject.toml
README.md
LICENSE
.gitignore
```

#### Python (script/app)
```
src/                   or scripts/
tests/                 (optional for small scripts)
requirements.txt
README.md
LICENSE
.gitignore
```

#### Node.js (general)
```
src/
tests/                 or __tests__/
package.json
package-lock.json      or yarn.lock or pnpm-lock.yaml
README.md
LICENSE
.gitignore
.nvmrc                 (optional)
```

#### Node.js (Next.js)
```
app/                   or pages/
public/
next.config.*
package.json
README.md
LICENSE
.gitignore
```

#### Go (CLI)
```
cmd/<binary_name>/
internal/
pkg/                   (optional, for public library code)
go.mod
go.sum
README.md
LICENSE
.gitignore
```

#### Go (library)
```
<package>.go           (root level)
*_test.go
go.mod
go.sum
README.md
LICENSE
.gitignore
```

#### Rust
```
src/
  main.rs              or lib.rs
Cargo.toml
Cargo.lock
README.md
LICENSE
.gitignore
```

#### Unknown / other
Fall back to checking **universal expectations** only:
- `README.md`
- `LICENSE`
- `.gitignore`
- At least one source directory (not everything flat at root)

---

## Phase 3 — Propose changes

Build a proposal with these categories:

### 1. Missing essential files
For each missing file, propose creating it:

- **`.gitignore`**: generate one appropriate for the detected project type. Use a well-known template (GitHub's `gitignore` templates are the reference).
- **`LICENSE`**: ask the user which license they want (offer MIT, Apache-2.0, GPL-3.0 as defaults). Then generate the file with the correct year and author.
- **`README.md`**: if missing, note it and suggest running `/readme` mode to generate one.
- **Dependency lockfile**: if manifest exists but lockfile doesn't, note it as a warning.

### 2. Missing directories
For each expected directory that doesn't exist, propose creating it with a minimal placeholder `README.md` inside (e.g. `tests/README.md` containing "# Tests\n\nTest files go here."). This establishes the structure without creating empty dirs that git would ignore.

### 3. Misplaced files
If files are in unexpected locations (e.g. source files at root instead of `src/`, tests mixed with source), propose moves. Show as a list:
```
Move: utils.py → src/utils.py
Move: test_utils.py → tests/test_utils.py
```

### 4. Unnecessary files at root
Flag files that probably don't belong at the repo root: editor configs, OS files, build artifacts. Don't propose deletion — just flag them.

---

## Presenting the proposal

Show the full proposal grouped by category. For each item, indicate the action:

```
Structure proposal for <repo-name> (detected: Python / Django)

Create:
  + .gitignore               (Python template)
  + LICENSE                   (MIT — confirm?)
  + tests/README.md           (placeholder)
  + docs/README.md            (placeholder)

Move:
  utils.py → src/utils.py
  helpers.py → src/helpers.py

Warnings:
  ⚠ No lockfile (requirements.txt exists but no lock)
  ⚠ .DS_Store at root (should be gitignored)

Missing README — run /readme after applying this.

Apply all? [y / pick individually / skip]
```

Wait for explicit approval before making any changes. If the user says "pick individually", walk through each item.

---

## Applying changes

On approval:

1. Create files in the proposed order (directories first, then files).
2. For moves, use `git mv` so history is preserved.
3. Add new files to staging (`git add`).
4. **Do not commit.** Let the user review the staged changes and commit when ready (or suggest they run `/commit` mode).

After applying, re-run the structure check silently and confirm all items are resolved.

---

## Output

Write a report to `reports/structure-<YYYY-MM-DD>.md` with:
- Detected project type
- Full proposal (as shown above)
- What was applied vs. skipped
- Any remaining warnings

Summarize to the user in 2–3 lines: what was detected, how many items proposed, how many applied.
