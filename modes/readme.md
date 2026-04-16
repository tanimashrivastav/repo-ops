# README Mode

Analyze a target repository's codebase and generate (or rewrite) its README. Produces a README that accurately reflects what the code actually does — not what someone wishes it did. Follows **propose-then-apply**.

## Inputs

- `TARGET_REPO`: path to the repository. Resolve per `CLAUDE.md`.

## Pre-checks

1. `TARGET_REPO` exists and contains `.git/`.
2. `TARGET_REPO` is not the repo-ops directory itself.

---

## Phase 1 — Understand the project

Before writing a single word, build a thorough understanding of the project. Read, don't assume.

### Steps

1. **Read the existing README** (if any) to understand what the author intended to communicate. Note what's accurate, what's stale, and what's missing.
2. **Read the dependency manifest** (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) to identify:
   - Project name and version
   - Dependencies (what the project uses)
   - Scripts/commands (how to run, build, test)
   - Entry points
3. **Scan the directory structure** — `ls -R` the top two levels. Identify source dirs, test dirs, config files, docs.
4. **Read 3–5 key source files**:
   - The main entry point (`main.py`, `index.js`, `main.go`, `src/lib.rs`, etc.)
   - The most-changed file recently (`git log --format='' --name-only -20 | sort | uniq -c | sort -rn | head -5`)
   - Any file named `app`, `server`, `cli`, `api`, or similar
5. **Check for existing docs**: `docs/`, `CONTRIBUTING.md`, `CHANGELOG.md`, `LICENSE`.
6. **Read git log** (`git log --oneline -20`) to understand recent activity.
7. **Check CI/CD config** (`.github/workflows/`, `.gitlab-ci.yml`, `Dockerfile`, etc.) for build/test/deploy commands.

### Output of Phase 1

An internal summary (not written to the report) covering:
- What the project is (one sentence)
- What stack it uses
- How to install and run it
- How to test it
- What the main entry points are
- What's missing from the existing README (if any)

---

## Phase 2 — Draft the README

Write a README that answers these questions in order. A reader should be able to go from "what is this?" to "I'm running it" in under 5 minutes.

### Required sections

#### 1. Title + one-liner
```markdown
# <project-name>

<One sentence: what this is and who it's for.>
```

Keep the one-liner concrete. Not "A powerful tool for..." — instead "CLI that converts Markdown files to PDF with syntax highlighting."

#### 2. What it does
2–4 sentences or a short bullet list expanding on the one-liner. Answer: **what problem does this solve?**

Only include this section if the one-liner isn't sufficient. For simple projects, skip it.

#### 3. Getting started

```markdown
## Getting started

### Prerequisites
- <runtime> (e.g. Node 18+, Python 3.10+, Go 1.21+)
- <other requirements>

### Installation
\`\`\`bash
<exact commands to install>
\`\`\`

### Usage
\`\`\`bash
<exact commands to run the main use case>
\`\`\`
```

**Every command must be verified.** Check that:
- Install commands reference files that exist (`pip install -r requirements.txt` → does `requirements.txt` exist?)
- Run commands reference scripts that exist (`npm start` → is there a `start` script in `package.json`?)
- Environment variables referenced are documented
- Paths referenced are correct

If you cannot verify a command, add a note: `<!-- TODO: verify this command -->` and flag it in the report.

#### 4. Project structure (optional)
Only include if the structure is non-obvious or the project has more than ~10 top-level items. Keep it to one level deep.

#### 5. Development
How to set up a dev environment, run tests, and contribute. Pull from CI/CD config and manifest scripts.

```markdown
## Development

\`\`\`bash
<setup commands>
<test commands>
<lint commands>
\`\`\`
```

#### 6. License
One line: `MIT` / `Apache-2.0` / etc. with a link to the LICENSE file if it exists.

### Optional sections (include only if relevant)

- **API reference**: if it's a library with a public API, document key exports.
- **Configuration**: if there's a config file, document its options.
- **Deployment**: if CI/CD exists, briefly describe how deploys work.
- **Acknowledgments**: if the project builds on something notable.

### What NOT to include

- Badges (unless the user asks) — they clutter and often break.
- Verbose changelogs — that's what `CHANGELOG.md` and `git log` are for.
- Marketing language ("blazing fast", "lightweight", "powerful").
- Sections with no content ("## Contributing\n\nTBD").
- The project's entire history or motivation essay.

---

## Phase 3 — Present the proposal

### If no README exists
Show the full draft and ask for approval:
```
No README.md found. Here's a draft:

---
<full README content>
---

Write this as README.md? [y / edit / skip]
```

### If a README exists
Show a **diff** between the existing README and the proposed rewrite:
```
Proposed README rewrite:

- Rewrote one-liner to match what the code actually does
- Added installation commands (verified against package.json)
- Removed stale "API endpoints" section (those routes no longer exist)
- Added test commands from CI config

<show unified diff>

Apply? [y / edit / keep original / skip]
```

Highlight specifically:
- What was **removed** and why (stale, inaccurate)
- What was **added** and where it came from (manifest, CI, code)
- What was **reworded** and why (clarity, accuracy)

---

## Applying changes

On approval:

1. Write `README.md` to `TARGET_REPO`.
2. Stage it: `git add README.md`.
3. **Do not commit.** The user can review and commit via `/commit` or manually.

---

## Output

Write to `reports/readme-<YYYY-MM-DD>.md` in the repo-ops directory with:
- Project summary from Phase 1
- What sections were written/rewritten
- Any unverified commands flagged with TODOs
- Diff summary if rewriting an existing README

Summarize to the user in 2–3 lines: what was generated, what to double-check.
